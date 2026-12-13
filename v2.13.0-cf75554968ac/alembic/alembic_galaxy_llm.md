# ARCHITECTURAL_BRIEF: alembic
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
- **Scope:** 129 analyzed artifact(s), 43104 LOC.
- **Load-bearing artifact:** `alembic-1.18.4/alembic/util/__init__.py` -- 51 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `alembic-1.18.4/alembic/ddl/postgresql.py` -- pulls in 26 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `alembic-1.18.4/alembic/script/revision.py` at magnitude 1341.22 (structural weight, not risk).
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
| Total Artifacts | 151 |
| Analyzed Artifacts (Scanned) | 129 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 22 |
| Total LOC | 43104 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 85.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3043 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0933 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 36.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.9969 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 3 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 117 | 43104 | 90.7% |
| PLAINTEXT | 7 | 0 | 5.4% |
| MARKDOWN | 5 | 0 | 3.9% |

## 4.1 SOURCE ENCODINGS
All 129 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Parameter Forwarders Files 24%, Data / Markup / Trivial 21%, Large Core Modules (3) 19%, Generic / Templated Code Files 8%, Many-Argument Workhorses Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 117 | 90.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 12 | 9.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 22*

**Composition by Extension & Reason:**
- `.mako`: 12x Excluded (Unsupported Extension: '.mako')
- `no_extension`: 3x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rst`: 2x Excluded (Unsupported Extension: '.rst')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 91.1 | 24.2 | 16.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 86.5 | 54.7 | 57.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 39.5 | 2.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 17.7 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 87.3 | 27.2 | 13.8 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 3.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 39.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 18.4 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 70.5 | 91.4 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 449 | 58 | 10 | `alembic-1.18.4/alembic/script/revision.py` |
| cleanup | 505 | 58 | 9 | `alembic-1.18.4/tests/test_batch.py` |
| guards | 1305 | 84 | 25 | `alembic-1.18.4/alembic/script/revision.py` |
| danger | 1094 | 78 | 26 | `alembic-1.18.4/alembic/operations/base.py` |
| concurrency | 121 | 30 | 4 | `alembic-1.18.4/alembic/testing/fixtures.py` |
| connectivity | 3226 | 99 | 65 | `alembic-1.18.4/tests/test_autogen_render.py` |
| io | 181 | 23 | 2 | `alembic-1.18.4/tests/test_config.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 7 | 3 | 0 | `alembic-1.18.4/alembic/script/write_hooks.py` |
| time | 26 | 5 | 0 | `alembic-1.18.4/tests/test_script_production.py` |
| serialization | 0 | 0 | 0 | - |
| regex | 135 | 28 | 4 | `alembic-1.18.4/tests/test_autogen_render.py` |
| events | 98 | 25 | 1 | `alembic-1.18.4/tests/test_dispatch.py` |
| tests | 1917 | 43 | 56 | `alembic-1.18.4/tests/test_batch.py` |
| docs | 751 | 71 | 19 | `alembic-1.18.4/alembic/runtime/environment.py` |
| debt | 200 | 42 | 4 | `alembic-1.18.4/tests/test_command.py` |
| mutation | 13808 | 100 | 280 | `alembic-1.18.4/tests/test_autogen_render.py` |
| dead_code | 1240 | 32 | 31 | `alembic-1.18.4/tests/test_autogen_render.py` |
| credential | 1 | 1 | 0 | `alembic-1.18.4/tests/test_autogen_render.py` |
| threat | 1 | 1 | 0 | `alembic-1.18.4/tests/test_autogen_render.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 100 | 8 | 0 | `alembic-1.18.4/tests/test_autogen_render.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.619**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `alembic-1.18.4/tests/test_config.py` (Hits: 30)
- `alembic-1.18.4/tests/test_command.py` (Hits: 27)
- `alembic-1.18.4/tools/write_pyi.py` (Hits: 21)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`alembic-1.18.4/alembic/util/__init__.py`) — 51 inbound connections
2. **__init__.py** (`alembic-1.18.4/alembic/testing/__init__.py`) — 39 inbound connections
3. **assertions.py** (`alembic-1.18.4/alembic/testing/assertions.py`) — 30 inbound connections
4. **sqla_compat.py** (`alembic-1.18.4/alembic/util/sqla_compat.py`) — 29 inbound connections
5. **fixtures.py** (`alembic-1.18.4/alembic/testing/fixtures.py`) — 28 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **postgresql.py** (`alembic-1.18.4/alembic/ddl/postgresql.py`) — 26 outbound dependencies
2. **base.py** (`alembic-1.18.4/alembic/operations/base.py`) — 23 outbound dependencies
3. **fixtures.py** (`alembic-1.18.4/alembic/testing/fixtures.py`) — 22 outbound dependencies
4. **write_pyi.py** (`alembic-1.18.4/tools/write_pyi.py`) — 22 outbound dependencies
5. **api.py** (`alembic-1.18.4/alembic/autogenerate/api.py`) — 19 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_compare_indexes_and_uniques` **(Many-Argument Workhorses)** (@ `alembic-1.18.4/alembic/autogenerate/compare/constraints.py`) -> Impact: **231.1** | LOC: 389
- `generate_revision` **(Many-Argument Workhorses)** (@ `alembic-1.18.4/alembic/script/base.py`) -> Impact: **110.4** | LOC: 151
- `alter_column` **(Many-Argument Workhorses)** (@ `alembic-1.18.4/alembic/ddl/mysql.py`) -> Impact: **109.0** | LOC: 119
- `tox_parameters` **(Many-Argument Workhorses)** (@ `alembic-1.18.4/tools/toxnox.py`) -> Impact: **103.1** | LOC: 151
- `_generate_stub_for_meth` **(Many-Argument Workhorses)** (@ `alembic-1.18.4/tools/write_pyi.py`) -> Impact: **99.2** | LOC: 123
- `_compare_foreign_keys` **(Many-Argument Workhorses)** (@ `alembic-1.18.4/alembic/autogenerate/compare/constraints.py`) -> Impact: **93.6** | LOC: 125
- `configure` **(Many-Argument Workhorses)** (@ `alembic-1.18.4/alembic/runtime/environment.py`) -> Impact: **80.7** | LOC: 532
- `alter_column` **(Many-Argument Workhorses)** (@ `alembic-1.18.4/alembic/ddl/mssql.py`) -> Impact: **66.4** | LOC: 102
- `_recur_param` **(Many-Argument Workhorses)** (@ `alembic-1.18.4/tools/toxnox.py`) -> Impact: **65.7** | LOC: 74
- `_collect_upgrade_revisions` **(Many-Argument Workhorses)** (@ `alembic-1.18.4/alembic/script/revision.py`) -> Impact: **60.6** | LOC: 100

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `alembic-1.18.4/tests` | 35 | 11943.38 | 11.51% | 0.0% |
| `alembic-1.18.4/alembic/ddl` | 9 | 2547.1 | 32.43% | 7.48% |
| `alembic-1.18.4/alembic/operations` | 6 | 2444.72 | 46.13% | 6.82% |
| `alembic-1.18.4/alembic/script` | 4 | 2258.94 | 43.18% | 2.86% |
| `alembic-1.18.4/alembic/autogenerate/compare` | 8 | 1691.3 | 48.47% | 1.02% |
| `alembic-1.18.4/alembic/autogenerate` | 4 | 1589.16 | 36.99% | 2.09% |
| `alembic-1.18.4/alembic` | 10 | 1314.86 | 7.84% | 2.68% |
| `alembic-1.18.4/alembic/runtime` | 4 | 1131.72 | 28.47% | 2.0% |
| `alembic-1.18.4/alembic/testing/suite` | 9 | 1085.6 | 13.03% | 0.0% |
| `alembic-1.18.4/alembic/util` | 8 | 1049.5 | 39.46% | 5.48% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `alembic-1.18.4/alembic/ddl/_autogen.py` -> **39.5247%** Exposure
- `alembic-1.18.4/alembic/util/compat.py` -> **32.4034%** Exposure
- `alembic-1.18.4/noxfile.py` -> **27.657%** Exposure
- `alembic-1.18.4/alembic/command.py` -> **17.6491%** Exposure
- `alembic-1.18.4/alembic/operations/ops.py` -> **12.0649%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `alembic-1.18.4/alembic/autogenerate/compare/constraints.py` -> **100.0%** Exposure
- `alembic-1.18.4/alembic/autogenerate/compare/tables.py` -> **100.0%** Exposure
- `alembic-1.18.4/alembic/autogenerate/render.py` -> **100.0%** Exposure
- `alembic-1.18.4/alembic/operations/batch.py` -> **100.0%** Exposure
- `alembic-1.18.4/alembic/operations/schemaobj.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `alembic-1.18.4/tests/test_autogen_render.py` -> **153** Orphaned Functions | **3** Duplicates
- `alembic-1.18.4/tests/test_revision.py` -> **123** Orphaned Functions | **0** Duplicates
- `alembic-1.18.4/tests/test_batch.py` -> **100** Orphaned Functions | **12** Duplicates
- `alembic-1.18.4/tests/test_postgresql.py` -> **108** Orphaned Functions | **4** Duplicates
- `alembic-1.18.4/tests/test_command.py` -> **96** Orphaned Functions | **15** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `796` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `alembic-1.18.4/alembic/script/revision.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.133)
- **Top Global Matches:** file_cluster_4: 9.133, file_cluster_6: 9.566, file_cluster_5: 14.366
- **Magnitude:** 1341.22 | **LOC:** 1729 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **6**; blast radius 16.15; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.3%), Complexity Load (formerly Cognitive Load) (66.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 75.2688% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_collect_upgrade_revisions` **(Many-Argument Workhorses)** (Impact: 60.6)
  * `_collect_downgrade_revisions` **(Many-Argument Workhorses)** (Impact: 58.0)
  * `_parse_downgrade_target` **(Many-Argument Workhorses)** (Impact: 50.7)
  * `_parse_upgrade_target` **(Many-Argument Workhorses)** (Impact: 47.9)
  * `_topological_sort` **(Many-Argument Workhorses)** (Impact: 47.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 151 instances
* *State Mutation (weighted view):* 496
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 240`, Structural Keywords (return/def/void/export) `structural_boundaries: 219`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 194`, TODO / Stub Markers `planned_debt: 11`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 33`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.15
  * `Betweenness (structural):` 0.003393 | `Closeness (structural):` 0.320184
  * `Imports (Out-Degree: 3):` ..util, __future__, collections, re, sqlalchemy, typing
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `alembic-1.18.4/tests/test_autogen_diffs.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.453)
- **Top Global Matches:** file_cluster_12: 6.453, file_cluster_15: 7.414, file_cluster_16: 7.922
- **Magnitude:** 1229.7 | **LOC:** 2686 | **CtrlFlow:** 4.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 2.415; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (63.2%), Guard Balance (formerly Safety Score) (58.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (15.8%)
- **Documentation Coverage:** 90.5882% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_drop_fk_with_mixed_case_name` **(Many-Argument Workhorses)** (Impact: 24.2)
    * *Intent:* """Test #1743"""
  * `test_include_object` **(Defensive Guards)** (Impact: 22.3)
  * `include_object` **(Defensive Guards)** (Impact: 20.4)
  * `test_include_name` **(Compute Cores)** (Impact: 17.5)
  * `test_fk_to_different_columns_in_filtered_table` **(Compute Cores)** (Impact: 13.9)
    * *Intent:* """Test multiple FKs referencing different columns in same filtered table. This tests that the place...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 407
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 89`, Structural Keywords (return/def/void/export) `structural_boundaries: 405`, Calls & Signatures With Arguments `args: 138`, Function Declarations `func_start: 138`, Class / Struct Declarations `class_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 305`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 148`, Imports & Includes `import: 67`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 16`, Test Assertions `test: 89`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.415
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 16):` alembic, alembic.autogenerate, alembic.autogenerate.compare.tables, alembic.autogenerate.compare.types, alembic.autogenerate.compare.util, alembic.ddl, alembic.migration, alembic.operations...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `alembic-1.18.4/alembic/autogenerate/render.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.176)
- **Top Global Matches:** file_cluster_12: 8.176, file_cluster_4: 8.696, file_cluster_5: 8.774
- **Magnitude:** 1166.12 | **LOC:** 1173 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **16**; blast radius 13.899; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.0%), Complexity Load (formerly Cognitive Load) (70.3%)
- **Documentation Coverage:** 98.7342% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_alter_column` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `_uq_constraint` **(Stateful Encapsulated Methods)** (Impact: 32.1)
  * `_repr_type` **(Stateful Encapsulated Methods)** (Impact: 32.1)
  * `_add_table` **(Many-Argument Workhorses)** (Impact: 30.5)
  * `_render_column` **(Many-Argument Workhorses)** (Impact: 28.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 188 instances
* *State Mutation (weighted view):* 593
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 188`, Structural Keywords (return/def/void/export) `structural_boundaries: 227`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 217`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.899
  * `Betweenness (structural):` 0.00433 | `Closeness (structural):` 0.248806
  * `Imports (Out-Degree: 8):` ..operations, ..util, __future__, alembic.autogenerate.api, alembic.config, alembic.operations.ops, io, mako.pygen...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `alembic-1.18.4/tests/test_autogen_render.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.064)
- **Top Global Matches:** file_cluster_15: 6.064, file_cluster_13: 7.873, file_cluster_11: 8.001
- **Magnitude:** 1074.68 | **LOC:** 2723 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 2.415; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (13.8%), Connectivity (formerly Api Exposure) (13.0%)
- **Documentation Coverage:** 83.6364% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_repr_custom_type` **(Many-Argument Workhorses)** (Impact: 17.6)
    * *Intent:* """test #1167 as well as other user defined type variations"""
  * `render` **(Defensive Guards)** (Impact: 16.8)
  * `test_render_custom` **(Compute Cores)** (Impact: 13.7)
  * `test_render_create_table_with_user_module_type` **(Compute Cores)** (Impact: 11.7)
  * `test_render_create_table_comment_op_batch` **(Compute Cores)** (Impact: 8.4)
    * *Intent:* """test #1361"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *Api Near Db Sink:* 1 instances
* *State Mutation (weighted view):* 428
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 311`, Calls & Signatures With Arguments `args: 169`, Function Declarations `func_start: 166`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 402`, Duplicated Logic `duplicate_logic: 3`, Unreferenced Definitions `unreferenced_by_name: 153`
* *Architecture:* Public / Exported Surface `api: 174`, Imports & Includes `import: 54`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 28`, Test Assertions `test: 157`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.415
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` alembic, alembic.autogenerate, alembic.migration, alembic.operations, alembic.testing, alembic.testing.fixtures, alembic.util, re...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `alembic-1.18.4/tests/test_batch.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.275)
- **Top Global Matches:** file_cluster_12: 8.275, file_cluster_15: 9.082, file_cluster_16: 9.399
- **Magnitude:** 1035.7 | **LOC:** 2580 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 2.415; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (13.1%), Connectivity (formerly Api Exposure) (10.2%)
- **Documentation Coverage:** 96.2264% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_assert_impl` **(Many-Argument Workhorses)** (Impact: 47.2)
  * `test_change_type_int_to_boolean` **(Compute Cores)** (Impact: 11.2)
  * `test_add_col_table_has_native_boolean` **(Compute Cores)** (Impact: 10.4)
  * `_multi_fk_fixture` **(Stateful Encapsulated Methods)** (Impact: 7.9)
  * `_literal_ck_fixture` **(Stateful Encapsulated Methods)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 40 instances
* *State Mutation (weighted view):* 341
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 513`, Calls & Signatures With Arguments `args: 177`, Function Declarations `func_start: 177`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 261`, Duplicated Logic `duplicate_logic: 12`, Unreferenced Definitions `unreferenced_by_name: 100`
* *Architecture:* Public / Exported Surface `api: 148`, Imports & Includes `import: 55`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 8`, Test Assertions `test: 137`, Resource Cleanup (close/free/dispose) `cleanup: 96`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.415
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 16):` alembic, alembic.ddl, alembic.operations, alembic.operations.batch, alembic.runtime.migration, alembic.script, alembic.testing, alembic.testing.env...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `alembic-1.18.4/alembic/operations/ops.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.192)
- **Top Global Matches:** file_cluster_5: 6.192, file_cluster_12: 9.283, file_cluster_7: 10.313
- **Magnitude:** 956.52 | **LOC:** 2919 | **CtrlFlow:** 4.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **19**; blast radius 24.399; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Connectivity (formerly Api Exposure) (87.3%), Guard Balance (formerly Safety Score) (66.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 93.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `reverse` **(Compute Cores)** (Impact: 15.7)
  * `from_constraint` **(Many-Argument Workhorses)** (Impact: 14.1)
  * `has_changes` **(Compute Cores)** (Impact: 12.0)
  * `to_table` **(Compute Cores)** (Impact: 11.5)
  * `to_diff_tuple` **(I/O & Config Routines)** (Impact: 11.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 325
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 349`, Calls & Signatures With Arguments `args: 124`, Function Declarations `func_start: 124`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 85`, State Mutation `state_mutation: 223`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 125`, Imports & Includes `import: 49`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 55`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 24.399
  * `Betweenness (structural):` 0.017549 | `Closeness (structural):` 0.332447
  * `Imports (Out-Degree: 9):` ..autogenerate.rewriter, ..ddl.base, ..runtime.migration, ..script.revision, ..util, .base, .schemaobj, __future__...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `alembic-1.18.4/tests/test_autogen_indexes.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.571)
- **Top Global Matches:** file_cluster_15: 6.571, file_cluster_10: 7.087, file_cluster_13: 7.698
- **Magnitude:** 863.14 | **LOC:** 2135 | **CtrlFlow:** 4.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 2.415; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (15.0%), Connectivity (formerly Api Exposure) (11.3%)
- **Documentation Coverage:** 96.319% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_remove_connection_uq` **(Many-Argument Workhorses)** (Impact: 18.9)
  * `test_remove_connection_index` **(Compute Cores)** (Impact: 18.5)
  * `include_object` **(Defensive Guards)** (Impact: 15.2)
  * `test_drop_table_w_uq_constraint` **(Defensive Guards)** (Impact: 13.2)
  * `include_object` **(Defensive Guards)** (Impact: 12.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 326
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 199`, Calls & Signatures With Arguments `args: 161`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 256`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 57`
* *Architecture:* Public / Exported Surface `api: 88`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 8`, Test Assertions `test: 63`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.415
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` alembic, alembic.operations.base, alembic.testing, alembic.testing.assertions, alembic.testing.env, alembic.testing.suite._autogen_fixtures, alembic.util, contextlib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `alembic-1.18.4/tests/test_op.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.074)
- **Top Global Matches:** file_cluster_15: 6.074, file_cluster_13: 7.344, file_cluster_10: 7.769
- **Magnitude:** 806.9 | **LOC:** 1770 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 2.415; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (77.9%), Guard Balance (formerly Safety Score) (52.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (21.2%)
- **Documentation Coverage:** 95.0311% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_generic_alter_column_type_and_nullability` **(Many-Argument Workhorses)** (Impact: 11.1)
  * `test_add_column_primary_key` **(Compute Cores)** (Impact: 9.9)
  * `test_alter_column_schema_type_unnamed` **(Compute Cores)** (Impact: 8.3)
  * `test_add_foreign_key_dialect_kw` **(I/O & Config Routines)** (Impact: 6.2)
  * `test_create_table_with_check_constraint_with_expr` **(Defensive Guards)** (Impact: 5.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 11 instances
* *Api Near Db Sink:* 7 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 242
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 274`, Calls & Signatures With Arguments `args: 175`, Function Declarations `func_start: 162`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 220`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 166`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 11`, Test Assertions `test: 155`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.415
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` alembic, alembic.operations, alembic.operations.toimpl, alembic.testing, alembic.testing.assertions, alembic.testing.fixtures, alembic.util, sqlalchemy...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `alembic-1.18.4/alembic/script/base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.364)
- **Top Global Matches:** file_cluster_5: 8.364, file_cluster_12: 9.235, file_cluster_4: 9.497
- **Magnitude:** 799.08 | **LOC:** 1053 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **18**; blast radius 14.008; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (70.1%), Complexity Load (formerly Cognitive Load) (66.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 67.1642% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generate_revision` **(Many-Argument Workhorses)** (Impact: 110.4)
  * `_head_only` **(Many-Argument Workhorses)** (Impact: 44.3)
  * `_stamp_revs` **(Many-Argument Workhorses)** (Impact: 32.6)
  * `_from_path` **(Many-Argument Workhorses)** (Impact: 32.6)
  * `_list_py_dir` **(Stateful Encapsulated Methods)** (Impact: 21.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 99 instances
* *State Mutation (weighted view):* 315
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 130`, Structural Keywords (return/def/void/export) `structural_boundaries: 193`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 117`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 27`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 20`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.008
  * `Betweenness (structural):` 0.015271 | `Closeness (structural):` 0.3125
  * `Imports (Out-Degree: 11):` ..config, ..runtime, ..runtime.migration, ..util, ..util.pyfiles, .revision, .write_hooks, __future__...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `alembic-1.18.4/alembic/autogenerate/compare/constraints.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.0)
- **Top Global Matches:** file_cluster_6: 9.0, file_cluster_8: 9.904, file_cluster_4: 16.854
- **Magnitude:** 790.9 | **LOC:** 813 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **16**; blast radius 3.607; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.0%), Guard Balance (formerly Safety Score) (70.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_compare_indexes_and_uniques` **(Many-Argument Workhorses)** (Impact: 231.1)
  * `_compare_foreign_keys` **(Many-Argument Workhorses)** (Impact: 93.6)
  * `_correct_for_uq_duplicates_uix` **(Many-Argument Workhorses)** (Impact: 45.4)
  * `_compare_nullable` **(Many-Argument Workhorses)** (Impact: 21.9)
  * `_make_foreign_key` **(Many-Argument Workhorses)** (Impact: 20.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 89 instances
* *State Mutation (weighted view):* 277
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 140`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 99`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.607
  * `Betweenness (structural):` 0.004349 | `Closeness (structural):` 0.190085
  * `Imports (Out-Degree: 9):` ...autogenerate.api, ...ddl._autogen, ...ddl.impl, ...operations, ...operations.ops, ...runtime.plugins, ...util, .util...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `alembic-1.18.4/alembic/runtime/migration.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.148)
- **Top Global Matches:** file_cluster_5: 6.148, file_cluster_12: 7.952, file_cluster_0: 9.473
- **Magnitude:** 761.66 | **LOC:** 1347 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **19**; blast radius 27.847; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (69.3%), Guard Balance (formerly Safety Score) (63.7%)
- **Documentation Coverage:** 79.1667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_migrations` **(Many-Argument Workhorses)** (Impact: 27.8)
  * `configure` **(Many-Argument Workhorses)** (Impact: 26.7)
  * `begin_transaction` **(Many-Argument Workhorses)** (Impact: 25.7)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 24.0)
  * `autocommit_block` **(Stateful Encapsulated Methods)** (Impact: 20.2)
    * *Intent:* """Enter an "autocommit" block, for databases that support AUTOCOMMIT isolation levels. This special...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 70 instances
* *State Mutation (weighted view):* 242
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 285`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 102`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 69`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 26`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 27.847
  * `Betweenness (structural):` 0.054624 | `Closeness (structural):` 0.363372
  * `Imports (Out-Degree: 12):` ..config, ..ddl, ..script.base, ..script.revision, ..util, ..util.compat, .environment, __future__...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `alembic-1.18.4/tests/test_command.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.449)
- **Top Global Matches:** file_cluster_15: 7.449, file_cluster_12: 8.527, file_cluster_16: 8.62
- **Magnitude:** 747.62 | **LOC:** 1709 | **CtrlFlow:** 2.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 2.415; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.6%), Complexity Load (formerly Cognitive Load) (14.0%), Connectivity (formerly Api Exposure) (12.4%)
- **Documentation Coverage:** 96.0432% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_assert_sql` **(Stateful Encapsulated Methods)** (Impact: 16.8)
  * `test_help_text` **(Defensive Guards)** (Impact: 16.0)
  * `_eq_cmd_output` **(Stateful Encapsulated Methods)** (Impact: 11.2)
  * `test_init_file_exists_and_is_empty` **(Type Conversions)** (Impact: 9.7)
  * `test_init_custom_template_location` **(Many-Argument Workhorses)** (Impact: 9.1)
    * *Intent:* """test #1660"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *Api Near Db Sink:* 1 instances
* *State Mutation (weighted view):* 216
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 423`, Calls & Signatures With Arguments `args: 142`, Function Declarations `func_start: 142`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 162`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 15`, Unreferenced Definitions `unreferenced_by_name: 96`
* *Architecture:* File & Network I/O `io: 27`, Public / Exported Surface `api: 146`, Imports & Includes `import: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 58`, Documentation Blocks `doc: 13`, Test Assertions `test: 120`, Resource Cleanup (close/free/dispose) `cleanup: 67`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.415
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` alembic, alembic.script, alembic.testing, alembic.testing.env, alembic.testing.fixtures, alembic.util, alembic.util.sqla_compat, configparser...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `alembic-1.18.4/tests/test_postgresql.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.578)
- **Top Global Matches:** file_cluster_15: 6.578, file_cluster_10: 7.371, file_cluster_13: 7.477
- **Magnitude:** 736.88 | **LOC:** 1894 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 2.415; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (12.2%), Complexity Load (formerly Cognitive Load) (11.6%)
- **Documentation Coverage:** 94.5312% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_compare_default_roundtrip` **(Many-Argument Workhorses)** (Impact: 9.6)
  * `test_expression_indexes_warn_operator` **(Many-Argument Workhorses)** (Impact: 8.5)
  * `repr_type` **(Defensive Guards)** (Impact: 8.2)
  * `_expect_default` **(Many-Argument Workhorses)** (Impact: 7.0)
  * `_lots_of_indexes` **(Callbacks & Closures)** (Impact: 6.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *Api Near Db Sink:* 6 instances
* *State Mutation (weighted view):* 246
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 311`, Calls & Signatures With Arguments `args: 180`, Function Declarations `func_start: 132`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 206`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 108`
* *Architecture:* Public / Exported Surface `api: 134`, Imports & Includes `import: 65`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 11`, Test Assertions `test: 106`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.415
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 21):` alembic, alembic.autogenerate, alembic.autogenerate.compare.server_defaults, alembic.autogenerate.compare.tables, alembic.migration, alembic.operations, alembic.script, alembic.testing...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `alembic-1.18.4/alembic/operations/batch.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.59)
- **Top Global Matches:** file_cluster_5: 8.59, file_cluster_12: 8.979, file_cluster_4: 10.086
- **Magnitude:** 667.02 | **LOC:** 721 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **12**; blast radius 6.904; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.9%), Guard Balance (formerly Safety Score) (76.0%), Connectivity (formerly Api Exposure) (53.1%)
- **Documentation Coverage:** 91.3043% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `alter_column` **(Many-Argument Workhorses)** (Impact: 50.2)
  * `_setup_dependencies_for_add_column` **(Many-Argument Workhorses)** (Impact: 47.1)
  * `_grab_table_elements` **(Stateful Encapsulated Methods)** (Impact: 24.9)
  * `_setup_referent` **(Stateful Encapsulated Methods)** (Impact: 21.8)
  * `drop_constraint` **(Defensive Guards)** (Impact: 20.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 83 instances
* *State Mutation (weighted view):* 286
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 113`, Structural Keywords (return/def/void/export) `structural_boundaries: 153`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 120`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.904
  * `Betweenness (structural):` 0.000821 | `Closeness (structural):` 0.242624
  * `Imports (Out-Degree: 5):` ..ddl.base, ..ddl.impl, ..util, ..util.sqla_compat, __future__, sqlalchemy, sqlalchemy.engine, sqlalchemy.sql.elements...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `alembic-1.18.4/alembic/ddl/impl.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.126)
- **Top Global Matches:** file_cluster_5: 6.126, file_cluster_12: 8.424, file_cluster_7: 9.733
- **Magnitude:** 605.94 | **LOC:** 922 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **19**; blast radius 19.103; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.6%), Connectivity (formerly Api Exposure) (64.1%)
- **Documentation Coverage:** 91.3978% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `alter_column` **(Many-Argument Workhorses)** (Impact: 51.2)
  * `_exec` **(Many-Argument Workhorses)** (Impact: 38.9)
  * `bulk_insert` **(Many-Argument Workhorses)** (Impact: 30.9)
  * `_column_args_match` **(Stateful Encapsulated Methods)** (Impact: 19.6)
  * `create_table` **(Many-Argument Workhorses)** (Impact: 17.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 52 instances
* *State Mutation (weighted view):* 177
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 208`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, State Mutation `state_mutation: 73`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 42`, Imports & Includes `import: 54`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.103
  * `Betweenness (structural):` 0.026685 | `Closeness (structural):` 0.292603
  * `Imports (Out-Degree: 8):` ..autogenerate.api, ..operations.batch, ..util, ._autogen, .base, __future__, logging, re...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `alembic-1.18.4/tests/test_revision.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.558)
- **Top Global Matches:** file_cluster_10: 7.558, file_cluster_15: 7.661, file_cluster_11: 8.647
- **Magnitude:** 605.86 | **LOC:** 1684 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 2.415; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.9%), Connectivity (formerly Api Exposure) (13.3%), Complexity Load (formerly Cognitive Load) (5.2%)
- **Documentation Coverage:** 99.3311% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_assert_iteration` **(Many-Argument Workhorses)** (Impact: 19.8)
  * `test_all` **(Type Conversions)** (Impact: 9.5)
  * `test_ancestor_nodes` **(I/O & Config Routines)** (Impact: 3.9)
  * `test_iterate_tolerates_dupe_targets` **(Callbacks & Closures)** (Impact: 3.8)
  * `test_invalid_datatype` **(Callbacks & Closures)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 93
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 208`, Calls & Signatures With Arguments `args: 200`, Function Declarations `func_start: 152`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 75`, Unreferenced Definitions `unreferenced_by_name: 123`
* *Architecture:* Public / Exported Surface `api: 165`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`, Test Assertions `test: 130`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.415
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` ._large_map, alembic.script.revision, alembic.testing, alembic.testing.fixtures, sqlalchemy.testing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `alembic-1.18.4/alembic/ddl/postgresql.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.715)
- **Top Global Matches:** file_cluster_5: 6.715, file_cluster_12: 7.094, file_cluster_7: 8.93
- **Magnitude:** 604.06 | **LOC:** 865 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **26**; blast radius 3.516; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.1%), Complexity Load (formerly Cognitive Load) (60.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_exclude_constraint` **(Many-Argument Workhorses)** (Impact: 33.0)
  * `compare_indexes` **(Many-Argument Workhorses)** (Impact: 30.9)
  * `_cleanup_index_expr` **(Stateful Encapsulated Methods)** (Impact: 25.6)
  * `compare_server_default` **(Many-Argument Workhorses)** (Impact: 24.5)
  * `alter_column` **(Many-Argument Workhorses)** (Impact: 18.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 77 instances
* *State Mutation (weighted view):* 260
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 219`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 106`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 66`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.516
  * `Betweenness (structural):` 0.002892 | `Closeness (structural):` 0.200835
  * `Imports (Out-Degree: 15):` ..autogenerate, ..autogenerate.api, ..autogenerate.render, ..operations, ..operations.base, ..runtime.migration, ..util, ..util.sqla_compat...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `alembic-1.18.4/alembic/config.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.217)
- **Top Global Matches:** file_cluster_5: 6.217, file_cluster_12: 8.058, file_cluster_7: 10.042
- **Magnitude:** 566.48 | **LOC:** 1052 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **16**; blast radius 14.862; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.1%), Connectivity (formerly Api Exposure) (61.9%)
- **Documentation Coverage:** 68.8312% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_toml_config_value` **(Stateful Encapsulated Methods)** (Impact: 31.8)
  * `_inis_from_config` **(Stateful Encapsulated Methods)** (Impact: 24.5)
  * `_inspect_function` **(Stateful Encapsulated Methods)** (Impact: 18.8)
  * `_generate_args` **(Many-Argument Workhorses)** (Impact: 15.0)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 13.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 76 instances
* *State Mutation (weighted view):* 238
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 97`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 86`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 34`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 23`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.862
  * `Betweenness (structural):` 0.022092 | `Closeness (structural):` 0.31502
  * `Imports (Out-Degree: 7):` .__version__, .command, .util, .util.pyfiles, __future__, alembic, argparse, configparser...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `alembic-1.18.4/tests/test_version_traversal.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.833)
- **Top Global Matches:** file_cluster_15: 6.833, file_cluster_13: 7.37, file_cluster_11: 8.198
- **Magnitude:** 565.38 | **LOC:** 1526 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 2.415; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (12.9%), Complexity Load (formerly Cognitive Load) (10.9%)
- **Documentation Coverage:** 82.0755% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_downgrade_branch_dependency` **(Defensive Guards)** (Impact: 5.6)
    * *Intent:* """c2branch depends on c1branch so taking down c1branch requires taking down both"""
  * `_assert_downgrade` **(Stateful Encapsulated Methods)** (Impact: 5.3)
  * `_assert_upgrade` **(Stateful Encapsulated Methods)** (Impact: 5.3)
  * `test_upgrade` **(I/O & Config Routines)** (Impact: 4.1)
  * `test_upgrade` **(Type Conversions)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 193
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 107`, Function Declarations `func_start: 107`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* State Mutation `state_mutation: 171`, Duplicated Logic `duplicate_logic: 16`, Unreferenced Definitions `unreferenced_by_name: 63`
* *Architecture:* Public / Exported Surface `api: 122`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 24`, Test Assertions `test: 78`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.415
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` alembic, alembic.migration, alembic.testing, alembic.testing.env, alembic.testing.fixtures
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `alembic-1.18.4/tests/test_script_production.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.803)
- **Top Global Matches:** file_cluster_12: 6.803, file_cluster_15: 7.253, file_cluster_16: 7.991
- **Magnitude:** 555.8 | **LOC:** 1593 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 2.415; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (10.9%), Complexity Load (formerly Cognitive Load) (10.2%)
- **Documentation Coverage:** 97.7011% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_file_template_with_directory_path` **(Defensive Guards)** (Impact: 11.0)
  * `test_reordering_example_wo_copy` **(I/O & Config Routines)** (Impact: 9.7)
    * *Intent:* """test related to #1692 in that we identified the recipe for rewriting column ordering was using co...
  * `order_columns` **(Many-Argument Workhorses)** (Impact: 9.3)
  * `test_chained_ops` **(Annotated & Test Methods)** (Impact: 7.9)
  * `add_column_nullable` **(Compute Cores)** (Impact: 6.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 186
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 273`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 158`, Duplicated Logic `duplicate_logic: 12`, Unreferenced Definitions `unreferenced_by_name: 47`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 93`, Imports & Includes `import: 49`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 13`, Test Assertions `test: 67`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.415
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 16):` alembic, alembic.environment, alembic.operations, alembic.script, alembic.testing, alembic.testing.env, alembic.testing.fixtures, alembic.util...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `alembic-1.18.4/alembic/command.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.84)
- **Top Global Matches:** file_cluster_4: 5.84, file_cluster_15: 9.695, file_cluster_12: 10.196
- **Magnitude:** 520.42 | **LOC:** 849 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **11**; blast radius 6.857; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.2%), Connectivity (formerly Api Exposure) (53.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 78.1818% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init` **(Many-Argument Workhorses)** (Impact: 58.9)
  * `history` **(Stateful Encapsulated Methods)** (Impact: 39.1)
  * `revision` **(Many-Argument Workhorses)** (Impact: 37.5)
  * `stamp` **(Many-Argument Workhorses)** (Impact: 25.3)
  * `edit` **(Compute Cores)** (Impact: 13.7)
    * *Intent:* """Edit revision script(s) using $EDITOR. :param config: a :class:`.Config` instance. :param rev: ta...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 50 instances
* *State Mutation (weighted view):* 160
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 77`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 60`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 26`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.857
  * `Betweenness (structural):` 0.022466 | `Closeness (structural):` 0.259551
  * `Imports (Out-Degree: 14):` .autogenerate, .runtime.environment, .script, .util, __future__, alembic.config, alembic.script.base, alembic.script.revision...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `alembic-1.18.4/tests/test_script_consumption.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.093)
- **Top Global Matches:** file_cluster_15: 6.093, file_cluster_16: 6.707, file_cluster_12: 8.068
- **Magnitude:** 475.68 | **LOC:** 1221 | **CtrlFlow:** 4.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 2.415; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (21.7%), Connectivity (formerly Api Exposure) (9.0%)
- **Documentation Coverage:** 96.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_setup_revision_files` **(Stateful Encapsulated Methods)** (Impact: 19.0)
  * `_assert_setup` **(Many-Argument Workhorses)** (Impact: 16.6)
  * `test_steps` **(Defensive Guards)** (Impact: 11.7)
  * `_opened_transaction_fixture` **(Many-Argument Workhorses)** (Impact: 10.9)
  * `_setup_for_fixture` **(Stateful Encapsulated Methods)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 193
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 238`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 129`, Duplicated Logic `duplicate_logic: 7`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 65`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 58`, Documentation Blocks `doc: 17`, Test Assertions `test: 35`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.415
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` __future__, alembic, alembic.config, alembic.environment, alembic.script, alembic.testing, alembic.testing.env, alembic.testing.fixtures...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `alembic-1.18.4/alembic/ddl/mysql.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.761)
- **Top Global Matches:** file_cluster_6: 7.761, file_cluster_4: 8.817, file_cluster_16: 15.786
- **Magnitude:** 389.4 | **LOC:** 527 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 3.516; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `alter_column` **(Many-Argument Workhorses)** (Impact: 109.0)
  * `compare_server_default` **(Many-Argument Workhorses)** (Impact: 44.9)
  * `correct_for_autogen_constraints` **(Many-Argument Workhorses)** (Impact: 26.3)
  * `correct_for_autogen_foreignkeys` **(Many-Argument Workhorses)** (Impact: 21.4)
  * `_mysql_colspec` **(Stateful Encapsulated Methods)** (Impact: 17.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 80
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 36`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.516
  * `Betweenness (structural):` 7.8e-05 | `Closeness (structural):` 0.201873
  * `Imports (Out-Degree: 5):` ..util, ..util.sqla_compat, .base, .impl, __future__, re, sqlalchemy, sqlalchemy.dialects.mysql.base...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `alembic-1.18.4/tests/test_config.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.66)
- **Top Global Matches:** file_cluster_15: 5.66, file_cluster_12: 8.127, file_cluster_13: 8.155
- **Magnitude:** 373.98 | **LOC:** 779 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 2.415; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (57.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (35.2%), Connectivity (formerly Api Exposure) (11.5%)
- **Documentation Coverage:** 97.8495% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_bool` **(Many-Argument Workhorses)** (Impact: 22.1)
  * `test_truncate_slug_length_types` **(Many-Argument Workhorses)** (Impact: 22.1)
  * `test_prepend_sys_path_locations` **(Many-Argument Workhorses)** (Impact: 15.1)
  * `test_version_locations` **(Many-Argument Workhorses)** (Impact: 14.7)
  * `test_write_hooks` **(Compute Cores)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 161
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 127`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 97`, Duplicated Logic `duplicate_logic: 3`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* File & Network I/O `io: 30`, Public / Exported Surface `api: 45`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 3`, Test Assertions `test: 47`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.415
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` alembic, alembic.migration, alembic.operations, alembic.script, alembic.testing, alembic.testing.assertions, alembic.testing.env, alembic.testing.fixtures...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `alembic-1.18.4/alembic/util/sqla_compat.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.269)
- **Top Global Matches:** file_cluster_5: 6.269, file_cluster_12: 8.809, file_cluster_7: 9.131
- **Magnitude:** 366.98 | **LOC:** 511 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **29** in-repo importer(s); it depends on **17**; blast radius 40.516; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.9%), Complexity Load (formerly Cognitive Load) (66.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 98.8095% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_identity_options_dict` **(Stateful Encapsulated Methods)** (Impact: 17.5)
  * `_copy_expression` **(Stateful Encapsulated Methods)** (Impact: 13.1)
  * `_textual_index_column` **(Stateful Encapsulated Methods)** (Impact: 11.2)
  * `replace` **(Defensive Guards)** (Impact: 10.6)
  * `_ensure_scope_for_ddl` **(Stateful Encapsulated Methods)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *State Mutation (weighted view):* 139
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 215`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 53`
* *Architecture:* Public / Exported Surface `api: 36`, Imports & Includes `import: 47`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 40.516
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.406609
  * `Imports (Out-Degree: 0):` __future__, contextlib, re, sqlalchemy, sqlalchemy.engine, sqlalchemy.ext.compiler, sqlalchemy.schema, sqlalchemy.sql...
  * `Imported By (In-Degree: 29):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `alembic-1.18.4/tests/test_revision.py` (PYTHON) | Magnitude: 605.86 | Delta: **0.103** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1375), Structural Keywords (return/def/void/export) (structural_boundaries: 208), Calls & Signatures With Arguments (args: 200), Public / Exported Surface (api: 165)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `alembic-1.18.4/tests/test_external_dialect.py` (PYTHON) | Magnitude: 73.22 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 97), Structural Keywords (return/def/void/export) (structural_boundaries: 43), State Mutation (state_mutation: 13), Variable Declarations (core_var_decl: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `alembic-1.18.4/alembic/testing/suite/test_autogen_fks.py` (PYTHON) | Magnitude: 324.7 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1005), Variable Declarations (core_var_decl: 242), snake_case Names (design_snake_case: 242), Structural Keywords (return/def/void/export) (structural_boundaries: 77)
- `alembic-1.18.4/alembic/testing/requirements.py` (PYTHON) | Magnitude: 102.48 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 135), Structural Keywords (return/def/void/export) (structural_boundaries: 86), Calls & Signatures With Arguments (args: 41), Public / Exported Surface (api: 37)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `alembic-1.18.4/tests/test_stubs.py` (PYTHON) | Magnitude: 32.64 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Variable Declarations (core_var_decl: 21), snake_case Names (design_snake_case: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `alembic-1.18.4/alembic/util/__init__.py` (PYTHON) | Magnitude: 15.66 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 99), Imports & Includes (import: 33)
- `alembic-1.18.4/alembic/ddl/__init__.py` (PYTHON) | Magnitude: 13.12 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `alembic-1.18.4/alembic/autogenerate/compare/comments.py` (PYTHON) | Magnitude: 67.78 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Imports & Includes (import: 15), Branches & Conditionals (branch: 10)
- `alembic-1.18.4/alembic/util/editor.py` (PYTHON) | Magnitude: 54.16 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 35), Space Indentation (indent_spaces: 35), Branches & Conditionals (branch: 12), Imports & Includes (import: 12)
- `alembic-1.18.4/alembic/testing/fixtures.py` (PYTHON) | Magnitude: 321.6 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 245), Structural Keywords (return/def/void/export) (structural_boundaries: 136), State Mutation (state_mutation: 73), Variable Declarations (core_var_decl: 64)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `alembic-1.18.4/alembic/autogenerate/api.py` -> **Severity: 6.327** (Bridge: 0.0633 * Flux: 99.9992%)
- `alembic-1.18.4/alembic/runtime/migration.py` -> **Severity: 5.462** (Bridge: 0.0546 * Flux: 99.9894%)
- `alembic-1.18.4/alembic/runtime/environment.py` -> **Severity: 3.864** (Bridge: 0.0386 * Flux: 99.9979%)
- `alembic-1.18.4/alembic/autogenerate/compare/__init__.py` -> **Severity: 3.06** (Bridge: 0.0444 * Flux: 68.9974%)
- `alembic-1.18.4/alembic/ddl/impl.py` -> **Severity: 2.667** (Bridge: 0.0267 * Flux: 99.9603%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `alembic-1.18.4/alembic/util/langhelpers.py` -> **Severity: 32.668** (Embedded: 0.3777 * Error Risk: 86.4912%)
- `alembic-1.18.4/alembic/util/sqla_compat.py` -> **Severity: 27.195** (Embedded: 0.4066 * Error Risk: 66.8831%)
- `alembic-1.18.4/alembic/operations/base.py` -> **Severity: 24.131** (Embedded: 0.3016 * Error Risk: 80.0%)
- `alembic-1.18.4/alembic/runtime/migration.py` -> **Severity: 23.157** (Embedded: 0.3634 * Error Risk: 63.7294%)
- `alembic-1.18.4/alembic/util/pyfiles.py` -> **Severity: 22.714** (Embedded: 0.315 * Error Risk: 72.1038%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `alembic-1.18.4/alembic/util/exc.py` -> **Severity: 4307.8** (Blast Radius: 43.078 * Doc Risk: 100.0%)
- `alembic-1.18.4/alembic/util/sqla_compat.py` -> **Severity: 4003.366** (Blast Radius: 40.516 * Doc Risk: 98.8095%)
- `alembic-1.18.4/alembic/util/compat.py` -> **Severity: 4002.53** (Blast Radius: 45.362 * Doc Risk: 88.2353%)
- `alembic-1.18.4/alembic/util/langhelpers.py` -> **Severity: 3149.82** (Blast Radius: 34.873 * Doc Risk: 90.3226%)
- `alembic-1.18.4/alembic/util/messaging.py` -> **Severity: 2634.1** (Blast Radius: 26.341 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 166 literal sites + 3 sites through wrappers = 169

- `_get_required_option` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `alembic-1.18.4/alembic/script/write_hooks.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 11711 call pairs -- scoped 45.1%, unique 0.0%, ambiguous 7.0%, external 48.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 11711 | 45.1% | 0.0% | 7.0% | 48.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 97 source files by call graph, 0 headers by include count, 32 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `alembic-1.18.4/alembic/testing/assertions.py` | 29 | 310 | 441 |
| `alembic-1.18.4/alembic/util/langhelpers.py` | 26 | 113 | 270 |
| `alembic-1.18.4/alembic/util/sqla_compat.py` | 22 | 56 | 110 |
| `alembic-1.18.4/alembic/runtime/plugins.py` | 20 | 42 | 50 |
| `alembic-1.18.4/alembic/testing/env.py` | 18 | 231 | 253 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| sqlalchemy | 74 | 259 | 0 |
| typing_extensions | 7 | 7 | 0 |
| mako | 2 | 3 | 0 |
| nox | 2 | 2 | 0 |
| pytest | 2 | 2 | 0 |
| backports | 1 | 1 | 0 |
| black | 1 | 1 | 0 |
| greenlet | 1 | 1 | 0 |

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
