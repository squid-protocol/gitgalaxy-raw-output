# ARCHITECTURAL_BRIEF: mypy
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/python/mypy.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 707 analyzed artifact(s), 147561 LOC.
- **Load-bearing artifact:** `test-data/unit/lib-stub/typing.pyi` -- 259 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `mypy/build.py` -- pulls in 59 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `mypy/checker.py` at magnitude 10032.88 (structural weight, not risk).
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
| Total Artifacts | 1866 |
| Analyzed Artifacts (Scanned) | 707 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1159 |
| Total LOC | 147561 |
| Volatility Index | 0.003 |
| % Scanned of codebase = | 37.9% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5107 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2356 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 11.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.8766 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 37 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 545 | 127520 | 77.1% |
| C | 102 | 15752 | 14.4% |
| MARKDOWN | 15 | 0 | 2.1% |
| PLAINTEXT | 15 | 0 | 2.1% |
| YAML | 9 | 614 | 1.3% |
| SHELL | 6 | 70 | 0.8% |
| XML | 4 | 0 | 0.6% |
| CPP | 4 | 3124 | 0.6% |
| MAKEFILE | 2 | 152 | 0.3% |
| BATCH | 2 | 238 | 0.3% |
| DOCKERFILE | 1 | 8 | 0.1% |
| CSS | 1 | 70 | 0.1% |
| M4 | 1 | 13 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 707 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 22%, Parameter Forwarders Files 17%, Large Core Modules (3) 14%, Large Core Modules (2) 14%, Generic / Templated Code Files 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 677 | 95.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 30 | 4.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1159*

**Composition by Extension & Reason:**
- `.pyi`: 750x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.test`: 261x Excluded (Unsupported Extension: '.test')
- `.rst`: 58x Excluded (Unsupported Extension: '.rst')
- `.h`: 25x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Embedded Hex Payload: 8192 hex tokens in 1032 LOC)
- `.typed`: 15x Excluded (Unsupported Extension: '.typed')
- `no_extension`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable)
- `.cc`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.patch`: 8x Excluded (Unsupported Extension: '.patch')
- `.pump`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yaml`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 4772 LOC)
- `.ini`: 3x Excluded (Unsupported Extension: '.ini')
- `.toml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.txt`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 76 LOC)
- `.tmpl`: 2x Excluded (Unsupported Extension: '.tmpl')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 96.0 | 22.7 | 8.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 95.6 | 47.2 | 54.5 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 20.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 21.3 | 2.4 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 25.1 | 9.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 47.0 | 31.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 80.2 | 0.6 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 3.5 | 0.5 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 7.6 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 66.9 | 94.4 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1840 | 270 | 6 | `mypy/test/testtypes.py` |
| cleanup | 686 | 133 | 2 | `mypy/checker.py` |
| guards | 10670 | 439 | 33 | `mypy/checker.py` |
| danger | 3495 | 330 | 14 | `mypy/build.py` |
| concurrency | 849 | 94 | 2 | `mypy/test/teststubtest.py` |
| connectivity | 11310 | 524 | 40 | `mypy/semanal.py` |
| io | 801 | 99 | 2 | `mypy/build.py` |
| crypto | 3 | 3 | 0 | `mypy/util.py` |
| ipc | 131 | 34 | 0 | `misc/sync-typeshed.py` |
| time | 116 | 20 | 0 | `mypy/build.py` |
| serialization | 49 | 23 | 0 | `mypy/build.py` |
| regex | 166 | 43 | 0 | `misc/gen_blog_post_html.py` |
| events | 27 | 15 | 0 | `mypy/build_worker/worker.py` |
| tests | 1067 | 64 | 0 | `mypyc/lib-rt/test_capi.cc` |
| docs | 2855 | 303 | 10 | `mypy/checker.py` |
| debt | 2294 | 254 | 6 | `mypy/test/teststubtest.py` |
| mutation | 55906 | 537 | 208 | `mypy/checker.py` |
| dead_code | 1445 | 244 | 4 | `mypy/test/testtypes.py` |
| credential | 1 | 1 | 0 | `misc/sync-typeshed.py` |
| threat | 11 | 4 | 0 | `mypyc/lib-rt/base64/librt_base64.c` |
| ml_ai | 6 | 1 | 0 | `mypyc/lib-rt/float_ops.c` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.7143**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `mypy/build.py` (Hits: 54)
- `mypy/types.py` (Hits: 53)
- `mypy/nodes.py` (Hits: 47)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **typing.pyi** (`test-data/unit/lib-stub/typing.pyi`) — 259 inbound connections
2. **ir.py** (`mypyc/test-data/fixtures/ir.py`) — 152 inbound connections
3. **nodes.py** (`mypy/nodes.py`) — 137 inbound connections
4. **types.py** (`mypy/types.py`) — 126 inbound connections
5. **sys.pyi** (`test-data/unit/lib-stub/sys.pyi`) — 91 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **build.py** (`mypy/build.py`) — 59 outbound dependencies
2. **checker.py** (`mypy/checker.py`) — 47 outbound dependencies
3. **checkexpr.py** (`mypy/checkexpr.py`) — 43 outbound dependencies
4. **emitmodule.py** (`mypyc/codegen/emitmodule.py`) — 40 outbound dependencies
5. **stubtest.py** (`mypy/stubtest.py`) — 38 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `vgetargskeywords` **(Many-Argument Workhorses)** (@ `mypyc/lib-rt/getargs.c`) -> Impact: **284.4** | LOC: 343
- `vgetargskeywordsfast_impl` **(Many-Argument Workhorses)** (@ `mypyc/lib-rt/getargsfast.c`) -> Impact: **267.8** | LOC: 276
- `format_type_inner` **(Many-Argument Workhorses)** (@ `mypy/messages.py`) -> Impact: **262.9** | LOC: 231
- `emit_cast` **(Many-Argument Workhorses)** (@ `mypyc/codegen/emit.py`) -> Impact: **240.0** | LOC: 224
- `is_overlapping_types` **(Many-Argument Workhorses)** (@ `mypy/meet.py`) -> Impact: **231.3** | LOC: 314
- `check_assignment` **(Many-Argument Workhorses)** (@ `mypy/checker.py`) -> Impact: **215.9** | LOC: 202
- `analyze_class_attribute_access` **(Many-Argument Workhorses)** (@ `mypy/checkmember.py`) -> Impact: **198.0** | LOC: 203
- `check_callable_call` **(Many-Argument Workhorses)** (@ `mypy/checkexpr.py`) -> Impact: **194.4** | LOC: 220
- `check_func_def` **(Many-Argument Workhorses)** (@ `mypy/checker.py`) -> Impact: **185.6** | LOC: 233
- `expr_to_unanalyzed_type` **(Many-Argument Workhorses)** (@ `mypy/exprtotype.py`) -> Impact: **180.6** | LOC: 226

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `mypy` | 114 | 94469.68 | 42.62% | 14.95% |
| `mypyc/irbuild` | 28 | 15697.38 | 44.14% | 17.1% |
| `mypy/test` | 47 | 7682.16 | 19.29% | 0.0% |
| `mypyc/lib-rt` | 37 | 7637.38 | 31.87% | 37.41% |
| `mypyc/codegen` | 8 | 5641.78 | 44.01% | 7.62% |
| `mypy/plugins` | 11 | 4020.7 | 37.41% | 13.88% |
| `mypyc/ir` | 8 | 3716.28 | 41.86% | 28.31% |
| `mypy/server` | 11 | 3620.54 | 39.69% | 9.73% |
| `mypyc/lib-rt/vecs` | 12 | 2607.22 | 24.64% | 6.19% |
| `mypyc/test` | 32 | 2527.36 | 14.98% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `mypyc/ir/ops.py` -> **100.0%** Exposure
- `mypyc/test-data/fixtures/ir.py` -> **100.0%** Exposure
- `mypyc/test-data/fixtures/typing-full.pyi` -> **100.0%** Exposure
- `test-data/pybind11_fixtures/expected_stubs_no_docs/pybind11_fixtures/__init__.pyi` -> **100.0%** Exposure
- `test-data/pybind11_fixtures/expected_stubs_no_docs/pybind11_fixtures/demo.pyi` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `misc/analyze_cache.py` -> **100.0%** Exposure
- `misc/apply-cache-diff.py` -> **100.0%** Exposure
- `misc/diff-cache.py` -> **100.0%** Exposure
- `misc/docker/build.py` -> **100.0%** Exposure
- `misc/find_type.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `mypyc/test-data/fixtures/ir.py` -> **76** Orphaned Functions | **32** Duplicates
- `mypy/test/testtypes.py` -> **92** Orphaned Functions | **13** Duplicates
- `mypy/test/teststubgen.py` -> **83** Orphaned Functions | **15** Duplicates
- `mypyc/ir/ops.py` -> **0** Orphaned Functions | **75** Duplicates
- `mypyc/test/test_emitfunc.py` -> **72** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3810` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `mypy/checker.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.772)
- **Top Global Matches:** file_cluster_6: 7.772, file_cluster_4: 8.377, file_cluster_12: 15.487
- **Magnitude:** 10032.88 | **LOC:** 9583 | **CtrlFlow:** 33.7% | **Authorship Centralization:** 64.8%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **47**; blast radius 1.029; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Connectivity (formerly Api Exposure) (84.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 67.4208% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_assignment` **(Many-Argument Workhorses)** (Impact: 215.9)
  * `check_func_def` **(Many-Argument Workhorses)** (Impact: 185.6)
  * `check_override` **(Many-Argument Workhorses)** (Impact: 176.3)
  * `narrow_type_by_identity_equality` **(Many-Argument Workhorses)** (Impact: 166.6)
  * `check_method_override_for_base_with_name` **(Many-Argument Workhorses)** (Impact: 145.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1137 instances
* *State Mutation (weighted view):* 3710
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1619`, Structural Keywords (return/def/void/export) `structural_boundaries: 1559`, Calls & Signatures With Arguments `args: 346`, Function Declarations `func_start: 341`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 92`, State Mutation `state_mutation: 1436`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 68`, FIXME / HACK Markers `fragile_debt: 9`
* *Architecture:* Public / Exported Surface `api: 331`, Imports & Includes `import: 47`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 682`, Documentation Blocks `doc: 167`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 67`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.029
  * `Betweenness (structural):` 0.003878 | `Closeness (structural):` 0.054005
  * `Imports (Out-Degree: 47):` __future__, collections, collections.abc, contextlib, itertools, mypy, mypy.binder, mypy.checker_shared...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `mypy/semanal.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.138)
- **Top Global Matches:** file_cluster_4: 7.138, file_cluster_6: 7.708, file_cluster_12: 14.694
- **Magnitude:** 9137.66 | **LOC:** 8436 | **CtrlFlow:** 33.3% | **Authorship Centralization:** 47.6%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **34**; blast radius 0.912; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (84.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (77.1%), Guard Balance (formerly Safety Score) (69.2%)
- **Documentation Coverage:** 71.3864% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_and_set_up_type_alias` **(Many-Argument Workhorses)** (Impact: 124.6)
    * *Intent:* """Check if assignment creates a type alias and set it up as needed. Return True if it is a type ali...
  * `visit_call_expr` **(Many-Argument Workhorses)** (Impact: 103.6)
    * *Intent:* """Analyze a call expression. Some call expressions are recognized as special forms, including cast(...
  * `analyze_member_lvalue` **(Many-Argument Workhorses)** (Impact: 79.6)
  * `visit_decorator` **(Many-Argument Workhorses)** (Impact: 76.1)
  * `_lookup` **(Many-Argument Workhorses)** (Impact: 75.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1141 instances
* *State Mutation (weighted view):* 3656
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1519`, Structural Keywords (return/def/void/export) `structural_boundaries: 1334`, Calls & Signatures With Arguments `args: 346`, Function Declarations `func_start: 342`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 54`, State Mutation `state_mutation: 1374`, Commented-Out Code `dead_code: 8`, TODO / Stub Markers `planned_debt: 38`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 338`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 629`, Documentation Blocks `doc: 138`, Test Assertions `test: 2`, Immutability (const/readonly/final) `immutability_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 50`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.912
  * `Betweenness (structural):` 0.00287 | `Closeness (structural):` 0.058833
  * `Imports (Out-Degree: 32):` __future__, collections.abc, contextlib, mypy, mypy.constant_fold, mypy.errorcodes, mypy.errors, mypy.exprtotype...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `mypy/checkexpr.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.995)
- **Top Global Matches:** file_cluster_6: 6.995, file_cluster_4: 9.351, file_cluster_12: 16.709
- **Magnitude:** 7014.58 | **LOC:** 6998 | **CtrlFlow:** 29.3% | **Authorship Centralization:** 52.4%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **43**; blast radius 0.668; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (77.1%), Connectivity (formerly Api Exposure) (73.8%)
- **Documentation Coverage:** 68.8406% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_callable_call` **(Many-Argument Workhorses)** (Impact: 194.4)
  * `visit_call_expr_inner` **(Many-Argument Workhorses)** (Impact: 129.5)
  * `dangerous_comparison` **(Many-Argument Workhorses)** (Impact: 125.3)
  * `accept` **(Many-Argument Workhorses)** (Impact: 114.2)
    * *Intent:* # # Helpers #
  * `check_argument_count` **(Many-Argument Workhorses)** (Impact: 98.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 815 instances
* *State Mutation (weighted view):* 2596
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1084`, Structural Keywords (return/def/void/export) `structural_boundaries: 1048`, Calls & Signatures With Arguments `args: 223`, Function Declarations `func_start: 212`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 69`, State Mutation `state_mutation: 966`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 36`, FIXME / HACK Markers `fragile_debt: 5`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 211`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 477`, Documentation Blocks `doc: 128`, Immutability (const/readonly/final) `immutability_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 37`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.668
  * `Betweenness (structural):` 0.000512 | `Closeness (structural):` 0.041224
  * `Imports (Out-Degree: 43):` __future__, collections, collections.abc, contextlib, enum, itertools, mypy, mypy.argmap...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `mypy/build.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.344)
- **Top Global Matches:** file_cluster_4: 8.344, file_cluster_12: 10.169, file_cluster_5: 10.202
- **Magnitude:** 4284.4 | **LOC:** 4822 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 55.0%
- **Blast Radius:** changing it is visible to **31** in-repo importer(s); it depends on **59**; blast radius 2.086; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (92.7%), Connectivity (formerly Api Exposure) (90.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 64.1196% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new_state` **(Many-Argument Workhorses)** (Impact: 128.1)
  * `validate_meta` **(Many-Argument Workhorses)** (Impact: 89.9)
  * `process_stale_scc` **(Many-Argument Workhorses)** (Impact: 89.8)
  * `find_module_and_diagnose` **(Many-Argument Workhorses)** (Impact: 89.1)
    * *Intent:* # Module import and diagnostic glue
  * `load_graph` **(Many-Argument Workhorses)** (Impact: 86.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 604 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 1946
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 650`, Structural Keywords (return/def/void/export) `structural_boundaries: 591`, Calls & Signatures With Arguments `args: 162`, Function Declarations `func_start: 157`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 101`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 738`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 35`, FIXME / HACK Markers `fragile_debt: 6`
* *Architecture:* File & Network I/O `io: 54`, Public / Exported Surface `api: 157`, Imports & Includes `import: 68`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 134`, Documentation Blocks `doc: 86`, Immutability (const/readonly/final) `immutability_locks: 23`, Resource Cleanup (close/free/dispose) `cleanup: 31`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.086
  * `Betweenness (structural):` 0.013089 | `Closeness (structural):` 0.068593
  * `Imports (Out-Degree: 43):` __future__, collections, collections.abc, contextlib, gc, heapq, importlib, json...
  * `Imported By (In-Degree: 31):` (Excluded from Brief to save tokens)

### `mypy/messages.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.89)
- **Top Global Matches:** file_cluster_4: 7.89, file_cluster_12: 8.722, file_cluster_15: 8.945
- **Magnitude:** 3556.06 | **LOC:** 3428 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 46.2%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **20**; blast radius 1.814; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.9%)
- **Documentation Coverage:** 88.3905% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `format_type_inner` **(Many-Argument Workhorses)** (Impact: 262.9)
  * `incompatible_argument` **(Many-Argument Workhorses)** (Impact: 178.8)
  * `report_protocol_problems` **(Many-Argument Workhorses)** (Impact: 165.7)
  * `has_no_attr` **(Many-Argument Workhorses)** (Impact: 129.4)
    * *Intent:* # # Specific operations # # The following operations are for generating specific error messages. The...
  * `pretty_callable` **(Many-Argument Workhorses)** (Impact: 110.0)
    * *Intent:* """Return a nice easily-readable representation of a callable type. For example: def [T <: int] f(se...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 368 instances
* *State Mutation (weighted view):* 1174
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 507`, Structural Keywords (return/def/void/export) `structural_boundaries: 497`, Calls & Signatures With Arguments `args: 193`, Function Declarations `func_start: 191`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 438`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 190`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 123`, Documentation Blocks `doc: 45`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.814
  * `Betweenness (structural):` 0.002201 | `Closeness (structural):` 0.100252
  * `Imports (Out-Degree: 16):` __future__, collections.abc, contextlib, difflib, itertools, mypy, mypy.erasetype, mypy.errorcodes...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `mypy/types.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.572)
- **Top Global Matches:** file_cluster_12: 8.572, file_cluster_15: 9.498, file_cluster_5: 9.74
- **Magnitude:** 3510.14 | **LOC:** 4453 | **CtrlFlow:** 19.3% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **126** in-repo importer(s); it depends on **15**; blast radius 16.89; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (77.1%), Complexity Load (formerly Cognitive Load) (71.0%)
- **Documentation Coverage:** 93.0576% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `copy_modified` **(Many-Argument Workhorses)** (Impact: 101.3)
  * `slice` **(Many-Argument Workhorses)** (Impact: 88.5)
  * `visit_callable_type` **(Many-Argument Workhorses)** (Impact: 71.5)
  * `read_type` **(Compute Cores)** (Impact: 38.5)
  * `flatten_nested_unions` **(Defensive Guards)** (Impact: 31.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 328 instances
* *State Mutation (weighted view):* 1147
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 487`, Structural Keywords (return/def/void/export) `structural_boundaries: 1077`, Calls & Signatures With Arguments `args: 385`, Function Declarations `func_start: 385`, Class / Struct Declarations `class_start: 45`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 491`, TODO / Stub Markers `planned_debt: 16`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 26`
* *Architecture:* File & Network I/O `io: 53`, Public / Exported Surface `api: 337`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 189`, Documentation Blocks `doc: 65`, Immutability (const/readonly/final) `immutability_locks: 99`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.89
  * `Betweenness (structural):` 0.003739 | `Closeness (structural):` 0.205034
  * `Imports (Out-Degree: 13):` __future__, abc, collections.abc, librt.internal, mypy.bogus_type, mypy.cache, mypy.expandtype, mypy.nodes...
  * `Imported By (In-Degree: 126):` (Excluded from Brief to save tokens)

### `mypyc/irbuild/ll_builder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.77)
- **Top Global Matches:** file_cluster_4: 5.77, file_cluster_6: 9.213, file_cluster_12: 12.459
- **Magnitude:** 3189.78 | **LOC:** 3067 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 80.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **32**; blast radius 1.889; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (83.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.9%)
- **Documentation Coverage:** 59.5918% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_construct_varargs` **(Many-Argument Workhorses)** (Impact: 158.7)
    * *Intent:* # Calls
  * `binary_op` **(Many-Argument Workhorses)** (Impact: 138.1)
    * *Intent:* # Other primitive operations """Perform a binary operation. Generate specialized operations based on...
  * `coerce` **(Many-Argument Workhorses)** (Impact: 129.7)
  * `native_args_to_positional` **(Many-Argument Workhorses)** (Impact: 86.7)
  * `gen_method_call` **(Many-Argument Workhorses)** (Impact: 63.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 361 instances
* *State Mutation (weighted view):* 1219
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 426`, Structural Keywords (return/def/void/export) `structural_boundaries: 643`, Calls & Signatures With Arguments `args: 131`, Function Declarations `func_start: 128`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 497`, TODO / Stub Markers `planned_debt: 17`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 119`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 107`, Documentation Blocks `doc: 77`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.889
  * `Betweenness (structural):` 0.002704 | `Closeness (structural):` 0.029242
  * `Imports (Out-Degree: 31):` __future__, collections.abc, mypy.argmap, mypy.nodes, mypy.operators, mypy.types, mypyc.common, mypyc.errors...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `mypy/nodes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.19)
- **Top Global Matches:** file_cluster_12: 8.19, file_cluster_0: 8.57, file_cluster_5: 8.866
- **Magnitude:** 3106.56 | **LOC:** 5368 | **CtrlFlow:** 9.5% | **Authorship Centralization:** 58.3%
- **Blast Radius:** changing it is visible to **137** in-repo importer(s); it depends on **17**; blast radius 18.46; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (83.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 93.2981% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_arg_kinds` **(Compute Cores)** (Impact: 41.8)
  * `serialize` **(Defensive Guards)** (Impact: 25.7)
    * *Intent:* """Serialize a SymbolTableNode. Args: prefix: full name of the containing module or class; or None n...
  * `enum_members` **(Defensive Guards)** (Impact: 25.1)
    * *Intent:* # TODO: cache the results? members = [] for name, sym in self.names.items(): # Case 1: # # class MyE...
  * `deserialize` **(Many-Argument Workhorses)** (Impact: 24.0)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 23.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 281 instances
* *State Mutation (weighted view):* 1403
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 279`, Structural Keywords (return/def/void/export) `structural_boundaries: 883`, Calls & Signatures With Arguments `args: 329`, Function Declarations `func_start: 328`, Class / Struct Declarations `class_start: 99`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, State Mutation `state_mutation: 841`, Commented-Out Code `dead_code: 9`, TODO / Stub Markers `planned_debt: 25`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 32`
* *Architecture:* File & Network I/O `io: 47`, Public / Exported Surface `api: 336`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 122`, Documentation Blocks `doc: 101`, Immutability (const/readonly/final) `immutability_locks: 134`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.46
  * `Betweenness (structural):` 0.004543 | `Closeness (structural):` 0.232642
  * `Imports (Out-Degree: 13):` __future__, abc, collections, collections.abc, contextlib, enum, librt.internal, mypy.cache...
  * `Imported By (In-Degree: 137):` (Excluded from Brief to save tokens)

### `mypy/typeanal.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.482)
- **Top Global Matches:** file_cluster_4: 6.482, file_cluster_6: 9.598, file_cluster_12: 12.555
- **Magnitude:** 2889.64 | **LOC:** 2804 | **CtrlFlow:** 26.2% | **Authorship Centralization:** 28.6%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **20**; blast radius 0.805; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (84.4%), Complexity Load (formerly Cognitive Load) (83.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 92.7126% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_unbound_type_nonoptional` **(Many-Argument Workhorses)** (Impact: 159.2)
  * `instantiate_type_alias` **(Many-Argument Workhorses)** (Impact: 153.6)
  * `try_analyze_special_unbound_type` **(Many-Argument Workhorses)** (Impact: 138.8)
    * *Intent:* """Bind special type that is recognized through magic name such as 'typing.Any'. Return the bound ty...
  * `analyze_unbound_type_without_type_info` **(Many-Argument Workhorses)** (Impact: 70.9)
  * `set_any_tvars` **(Many-Argument Workhorses)** (Impact: 62.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 331 instances
* *State Mutation (weighted view):* 1083
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 451`, Structural Keywords (return/def/void/export) `structural_boundaries: 540`, Calls & Signatures With Arguments `args: 128`, Function Declarations `func_start: 127`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 421`, TODO / Stub Markers `planned_debt: 24`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 128`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 160`, Documentation Blocks `doc: 25`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.805
  * `Betweenness (structural):` 0.000129 | `Closeness (structural):` 0.047523
  * `Imports (Out-Degree: 18):` __future__, collections.abc, contextlib, itertools, mypy, mypy.errorcodes, mypy.errors, mypy.expandtype...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `mypy/nativeparse.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.365)
- **Top Global Matches:** file_cluster_6: 8.365, file_cluster_8: 12.162, file_cluster_4: 15.142
- **Magnitude:** 2783.96 | **LOC:** 2095 | **CtrlFlow:** 23.3% | **Authorship Centralization:** 83.3%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **14**; blast radius 0.732; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.7%)
- **Documentation Coverage:** 64.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read_expression` **(Many-Argument Workhorses)** (Impact: 152.3)
  * `read_statement` **(Many-Argument Workhorses)** (Impact: 116.5)
  * `fix_function_overloads` **(Many-Argument Workhorses)** (Impact: 87.1)
    * *Intent:* """Merge consecutive function overloads into OverloadedFuncDef nodes. This function processes a list...
  * `read_type` **(Many-Argument Workhorses)** (Impact: 73.0)
  * `read_pattern` **(Many-Argument Workhorses)** (Impact: 48.4)
    * *Intent:* """Read a pattern node from the buffer."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 603 instances
* *State Mutation (weighted view):* 1874
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 363`, Structural Keywords (return/def/void/export) `structural_boundaries: 217`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 58`, State Mutation `state_mutation: 668`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 38`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 53`, Documentation Blocks `doc: 19`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.732
  * `Betweenness (structural):` 3.6e-05 | `Closeness (structural):` 0.037892
  * `Imports (Out-Degree: 11):` __future__, ast_serialize, librt.internal, mypy, mypy.cache, mypy.nodes, mypy.options, mypy.patterns...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `mypy/fastparse.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.364)
- **Top Global Matches:** file_cluster_12: 7.364, file_cluster_5: 8.385, file_cluster_4: 10.152
- **Magnitude:** 2459.14 | **LOC:** 2257 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 20.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **18**; blast radius 0.924; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (77.9%)
- **Documentation Coverage:** 93.5018% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_func_def` **(Many-Argument Workhorses)** (Impact: 104.0)
  * `fix_function_overloads` **(Many-Argument Workhorses)** (Impact: 87.0)
  * `translate_stmt_list` **(Many-Argument Workhorses)** (Impact: 64.9)
  * `parse` **(Many-Argument Workhorses)** (Impact: 38.6)
  * `_check_ifstmt_for_overloads` **(Stateful Encapsulated Methods)** (Impact: 32.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 354 instances
* *State Mutation (weighted view):* 1172
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 345`, Structural Keywords (return/def/void/export) `structural_boundaries: 405`, Calls & Signatures With Arguments `args: 142`, Function Declarations `func_start: 141`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 52`, State Mutation `state_mutation: 464`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 136`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 117`, Documentation Blocks `doc: 17`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.924
  * `Betweenness (structural):` 0.000151 | `Closeness (structural):` 0.046954
  * `Imports (Out-Degree: 15):` __future__, ast, collections.abc, mypy, mypy.errors, mypy.message_registry, mypy.nodes, mypy.options...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `mypy/subtypes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.66)
- **Top Global Matches:** file_cluster_8: 6.66, file_cluster_6: 10.694, file_cluster_4: 19.237
- **Magnitude:** 2368.62 | **LOC:** 2319 | **CtrlFlow:** 38.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **20**; blast radius 2.115; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (80.1%), Complexity Load (formerly Cognitive Load) (72.0%), Guard Balance (formerly Safety Score) (63.0%)
- **Documentation Coverage:** 83.6066% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `are_parameters_compatible` **(Many-Argument Workhorses)** (Impact: 165.3)
  * `visit_instance` **(Many-Argument Workhorses)** (Impact: 124.4)
  * `is_protocol_implementation` **(Many-Argument Workhorses)** (Impact: 101.2)
  * `find_node_type` **(Many-Argument Workhorses)** (Impact: 69.2)
  * `find_member_simple` **(Many-Argument Workhorses)** (Impact: 66.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 229 instances
* *State Mutation (weighted view):* 724
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 442`, Structural Keywords (return/def/void/export) `structural_boundaries: 520`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 266`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 21`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 60`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 156`, Documentation Blocks `doc: 20`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.115
  * `Betweenness (structural):` 0.002478 | `Closeness (structural):` 0.089538
  * `Imports (Out-Degree: 19):` __future__, collections.abc, contextlib, mypy.applytype, mypy.checker_state, mypy.checkmember, mypy.constraints, mypy.erasetype...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `mypy/stubtest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.961)
- **Top Global Matches:** file_cluster_6: 8.961, file_cluster_4: 10.281, file_cluster_12: 16.042
- **Magnitude:** 2313.24 | **LOC:** 2591 | **CtrlFlow:** 29.8% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **38**; blast radius 0.65; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.0%), Complexity Load (formerly Cognitive Load) (74.7%), Guard Balance (formerly Safety Score) (67.3%)
- **Documentation Coverage:** 83.9286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_verify_signature` **(Many-Argument Workhorses)** (Impact: 133.3)
  * `get_mypy_type_of_runtime_value` **(Defensive Guards)** (Impact: 75.8)
  * `verify_mypyfile` **(Many-Argument Workhorses)** (Impact: 75.5)
  * `verify_typeinfo` **(Many-Argument Workhorses)** (Impact: 72.3)
  * `test_stubs` **(Many-Argument Workhorses)** (Impact: 64.1)
    * *Intent:* """This is stubtest! It's time to test the stubs!"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 264 instances
* *State Mutation (weighted view):* 833
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 413`, Structural Keywords (return/def/void/export) `structural_boundaries: 434`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 86`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 63`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 305`, TODO / Stub Markers `planned_debt: 266`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 63`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 164`, Documentation Blocks `doc: 29`, Test Assertions `test: 2`, Immutability (const/readonly/final) `immutability_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.65
  * `Betweenness (structural):` 5.5e-05 | `Closeness (structural):` 0.001416
  * `Imports (Out-Degree: 25):` __future__, argparse, collections, collections.abc, contextlib, copy, enum, functools...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `mypy/stubgen.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.454)
- **Top Global Matches:** file_cluster_4: 6.454, file_cluster_12: 10.864, file_cluster_6: 10.901
- **Magnitude:** 2199.16 | **LOC:** 2056 | **CtrlFlow:** 28.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **29**; blast radius 0.647; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (78.2%), Guard Balance (formerly Safety Score) (72.0%), Connectivity (formerly Api Exposure) (58.2%)
- **Documentation Coverage:** 87.156% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `is_alias_expression` **(Defensive Guards)** (Impact: 64.7)
    * *Intent:* """Return True for things that look like target for an alias. Used to know if assignments look like ...
  * `_get_func_args` **(Many-Argument Workhorses)** (Impact: 59.2)
  * `process_typeddict` **(Stateful Encapsulated Methods)** (Impact: 52.7)
  * `get_str_default_of_node` **(Defensive Guards)** (Impact: 51.6)
    * *Intent:* """Get a string representation of the default value of a node. Returns a 2-tuple of the default and ...
  * `_get_func_return` **(Stateful Encapsulated Methods)** (Impact: 48.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 282 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 914
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 366`, Structural Keywords (return/def/void/export) `structural_boundaries: 373`, Calls & Signatures With Arguments `args: 116`, Function Declarations `func_start: 116`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 350`, TODO / Stub Markers `planned_debt: 15`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 108`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 106`, Documentation Blocks `doc: 27`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.647
  * `Betweenness (structural):` 0.000175 | `Closeness (structural):` 0.001416
  * `Imports (Out-Degree: 25):` __future__, argparse, collections.abc, keyword, mypy.build, mypy.errors, mypy.find_sources, mypy.mixedtraverser...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `mypy/constraints.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.17)
- **Top Global Matches:** file_cluster_6: 8.17, file_cluster_4: 10.381, file_cluster_12: 16.838
- **Magnitude:** 1791.56 | **LOC:** 1688 | **CtrlFlow:** 33.3% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **13**; blast radius 1.182; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (75.8%), Guard Balance (formerly Safety Score) (70.4%), Connectivity (formerly Api Exposure) (68.1%)
- **Documentation Coverage:** 75.4902% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_instance` **(Many-Argument Workhorses)** (Impact: 155.7)
    * *Intent:* # Non-leaf types
  * `infer_constraints_for_callable` **(Many-Argument Workhorses)** (Impact: 111.5)
  * `visit_callable_type` **(Many-Argument Workhorses)** (Impact: 75.5)
    * *Intent:* # Normalize callables before matching against each other. # Note that non-normalized callables can b...
  * `_infer_constraints` **(Many-Argument Workhorses)** (Impact: 72.4)
  * `build_constraints_for_simple_unpack` **(Many-Argument Workhorses)** (Impact: 54.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 246 instances
* *State Mutation (weighted view):* 791
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 306`, Structural Keywords (return/def/void/export) `structural_boundaries: 320`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 299`, TODO / Stub Markers `planned_debt: 15`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 50`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 168`, Documentation Blocks `doc: 24`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.182
  * `Betweenness (structural):` 0.000258 | `Closeness (structural):` 0.07471
  * `Imports (Out-Degree: 12):` __future__, collections.abc, mypy.argmap, mypy.erasetype, mypy.infer, mypy.maptype, mypy.nodes, mypy.subtypes...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `mypy/checkmember.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.183)
- **Top Global Matches:** file_cluster_6: 7.183, file_cluster_8: 9.689, file_cluster_4: 15.222
- **Magnitude:** 1762.44 | **LOC:** 1589 | **CtrlFlow:** 33.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **15**; blast radius 0.753; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.4%), Complexity Load (formerly Cognitive Load) (67.3%)
- **Documentation Coverage:** 82.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `analyze_class_attribute_access` **(Many-Argument Workhorses)** (Impact: 198.0)
  * `analyze_var` **(Many-Argument Workhorses)** (Impact: 131.7)
  * `analyze_member_var_access` **(Many-Argument Workhorses)** (Impact: 91.6)
  * `analyze_instance_member_access` **(Many-Argument Workhorses)** (Impact: 72.8)
    * *Intent:* # The several functions that follow implement analyze_member_access for various # types and aren't d...
  * `check_self_arg` **(Many-Argument Workhorses)** (Impact: 59.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 207 instances
* *State Mutation (weighted view):* 654
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 263`, Structural Keywords (return/def/void/export) `structural_boundaries: 251`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 240`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 7`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 131`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.753
  * `Betweenness (structural):` 0.000307 | `Closeness (structural):` 0.074237
  * `Imports (Out-Degree: 15):` __future__, collections.abc, mypy, mypy.checker_shared, mypy.erasetype, mypy.expandtype, mypy.maptype, mypy.meet...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `mypyc/codegen/emit.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.5)
- **Top Global Matches:** file_cluster_4: 5.5, file_cluster_15: 9.191, file_cluster_12: 10.124
- **Magnitude:** 1499.96 | **LOC:** 1440 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **16**; blast radius 1.009; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (77.6%), Complexity Load (formerly Cognitive Load) (64.5%)
- **Documentation Coverage:** 73.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emit_cast` **(Many-Argument Workhorses)** (Impact: 240.0)
  * `emit_unbox` **(Many-Argument Workhorses)** (Impact: 164.5)
  * `emit_box` **(Many-Argument Workhorses)** (Impact: 69.7)
  * `emit_dec_ref` **(Many-Argument Workhorses)** (Impact: 43.5)
    * *Intent:* # Otherwise assume it's an unboxed, pointerless value and do nothing.
  * `tuple_undefined_check_cond` **(Many-Argument Workhorses)** (Impact: 33.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 134 instances
* *State Mutation (weighted view):* 442
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 256`, Structural Keywords (return/def/void/export) `structural_boundaries: 184`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 174`, TODO / Stub Markers `planned_debt: 9`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 64`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 33`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.009
  * `Betweenness (structural):` 0.000265 | `Closeness (structural):` 0.011105
  * `Imports (Out-Degree: 13):` __future__, collections.abc, mypyc.codegen.cstring, mypyc.codegen.literals, mypyc.common, mypyc.ir.class_ir, mypyc.ir.func_ir, mypyc.ir.ops...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `mypyc/irbuild/builder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.802)
- **Top Global Matches:** file_cluster_12: 6.802, file_cluster_15: 8.083, file_cluster_5: 8.466
- **Magnitude:** 1474.3 | **LOC:** 1738 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **36**; blast radius 1.525; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.4%)
- **Documentation Coverage:** 78.0392% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_assignment_target` **(Many-Argument Workhorses)** (Impact: 59.7)
  * `assign` **(Defensive Guards)** (Impact: 46.9)
  * `call_refexpr_with_args` **(Many-Argument Workhorses)** (Impact: 31.2)
  * `read` **(Defensive Guards)** (Impact: 26.2)
  * `get_dict_base_type_from_type` **(Defensive Guards)** (Impact: 22.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 151 instances
* *State Mutation (weighted view):* 568
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 172`, Structural Keywords (return/def/void/export) `structural_boundaries: 412`, Calls & Signatures With Arguments `args: 127`, Function Declarations `func_start: 126`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 266`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 129`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 103`, Documentation Blocks `doc: 38`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.525
  * `Betweenness (structural):` 0.003504 | `Closeness (structural):` 0.023769
  * `Imports (Out-Degree: 35):` __future__, collections.abc, contextlib, mypy.build, mypy.join, mypy.maptype, mypy.nodes, mypy.types...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `mypyc/irbuild/specialize.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.784)
- **Top Global Matches:** file_cluster_4: 5.784, file_cluster_6: 10.184, file_cluster_15: 11.718
- **Magnitude:** 1438.74 | **LOC:** 1549 | **CtrlFlow:** 27.3% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **25**; blast radius 0.659; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.7%), Connectivity (formerly Api Exposure) (66.0%)
- **Documentation Coverage:** 80.531% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `translate_fstring` **(Defensive Guards)** (Impact: 63.2)
    * *Intent:* """Special case for f-string, which is translated into str.join() in mypy AST. This specializer opti...
  * `specialize_int_to_bytes` **(Many-Argument Workhorses)** (Impact: 59.4)
    * *Intent:* # int.to_bytes(length, byteorder, signed=False) if any(kind not in (ARG_POS, ARG_NAMED) for kind in ...
  * `bytes_decode_fast_path` **(Many-Argument Workhorses)** (Impact: 50.9)
    * *Intent:* """Specialize common cases of obj.decode for most used encodings and strict errors."""
  * `str_encode_fast_path` **(Defensive Guards)** (Impact: 50.5)
    * *Intent:* """Specialize common cases of str.encode for most used encodings and strict errors."""
  * `translate_isinstance` **(Many-Argument Workhorses)** (Impact: 50.3)
    * *Intent:* """Special case for builtins.isinstance. Prevent coercions on the thing we are checking the instance...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 180 instances
* *State Mutation (weighted view):* 566
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 209`, Structural Keywords (return/def/void/export) `structural_boundaries: 283`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 57`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 206`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 56`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 65`, Documentation Blocks `doc: 27`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.659
  * `Betweenness (structural):` 8.5e-05 | `Closeness (structural):` 0.007921
  * `Imports (Out-Degree: 24):` __future__, collections.abc, mypy.nodes, mypy.types, mypyc.ir.ops, mypyc.ir.rtypes, mypyc.irbuild.builder, mypyc.irbuild.constant_fold...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `mypy/errors.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.561)
- **Top Global Matches:** file_cluster_4: 7.561, file_cluster_6: 11.119, file_cluster_5: 11.628
- **Magnitude:** 1375.1 | **LOC:** 1472 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **52** in-repo importer(s); it depends on **21**; blast radius 4.598; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (90.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.9%)
- **Documentation Coverage:** 58.1967% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `report` **(Many-Argument Workhorses)** (Impact: 75.5)
  * `add_error_info` **(Many-Argument Workhorses)** (Impact: 53.5)
  * `report_internal_error` **(Many-Argument Workhorses)** (Impact: 52.1)
  * `format_messages_default` **(Many-Argument Workhorses)** (Impact: 50.9)
  * `render_messages` **(Many-Argument Workhorses)** (Impact: 45.5)
    * *Intent:* """Translate the messages into a sequence of tuples. Each tuple is of form (path, line, col, severit...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 162 instances
* *State Mutation (weighted view):* 587
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 193`, Structural Keywords (return/def/void/export) `structural_boundaries: 225`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 263`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 64`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 40`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.598
  * `Betweenness (structural):` 0.002211 | `Closeness (structural):` 0.131194
  * `Imports (Out-Degree: 16):` __future__, collections, collections.abc, itertools, librt.internal, mypy, mypy.cache, mypy.error_formatter...
  * `Imported By (In-Degree: 52):` (Excluded from Brief to save tokens)

### `mypyc/irbuild/expression.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.48)
- **Top Global Matches:** file_cluster_6: 6.48, file_cluster_4: 7.07, file_cluster_12: 14.796
- **Magnitude:** 1372.62 | **LOC:** 1303 | **CtrlFlow:** 29.1% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **28**; blast radius 0.702; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.8%), Complexity Load (formerly Cognitive Load) (65.8%)
- **Documentation Coverage:** 85.1485% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `try_specialize_in_expr` **(Many-Argument Workhorses)** (Impact: 60.2)
  * `translate_super_method_call` **(Many-Argument Workhorses)** (Impact: 59.5)
  * `transform_name_expr` **(Many-Argument Workhorses)** (Impact: 56.5)
    * *Intent:* # Name and attribute references
  * `translate_method_call` **(Defensive Guards)** (Impact: 44.9)
    * *Intent:* """Generate IR for an arbitrary call of form e.m(...). This can also deal with calls to module-level...
  * `transform_basic_comparison` **(Many-Argument Workhorses)** (Impact: 44.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 188 instances
* *State Mutation (weighted view):* 603
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 212`, Structural Keywords (return/def/void/export) `structural_boundaries: 282`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 53`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 227`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 48`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 13`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.702
  * `Betweenness (structural):` 0.000258 | `Closeness (structural):` 0.009713
  * `Imports (Out-Degree: 27):` __future__, collections.abc, math, mypy.nodes, mypy.types, mypyc.common, mypyc.ir.class_ir, mypyc.ir.func_ir...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `mypy/meet.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.5)
- **Top Global Matches:** file_cluster_6: 6.5, file_cluster_4: 9.348, file_cluster_8: 16.728
- **Magnitude:** 1339.2 | **LOC:** 1276 | **CtrlFlow:** 42.7% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **10**; blast radius 1.142; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (77.2%), Complexity Load (formerly Cognitive Load) (69.4%), Guard Balance (formerly Safety Score) (52.1%)
- **Documentation Coverage:** 78.2609% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `is_overlapping_types` **(Many-Argument Workhorses)** (Impact: 231.3)
  * `narrow_declared_type` **(Defensive Guards)** (Impact: 84.2)
    * *Intent:* """Return the declared type narrowed down to another type."""
  * `visit_instance` **(Defensive Guards)** (Impact: 64.8)
  * `meet_tuples` **(Many-Argument Workhorses)** (Impact: 47.9)
    * *Intent:* """Meet two tuple types while handling variadic entries. This is surprisingly tricky, and we don't h...
  * `typed_dict_mapping_overlap` **(Defensive Guards)** (Impact: 39.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 120 instances
* *State Mutation (weighted view):* 389
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 277`, Structural Keywords (return/def/void/export) `structural_boundaries: 364`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 149`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 11`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 46`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 187`, Documentation Blocks `doc: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.142
  * `Betweenness (structural):` 0.000118 | `Closeness (structural):` 0.078196
  * `Imports (Out-Degree: 8):` __future__, collections.abc, mypy, mypy.erasetype, mypy.join, mypy.maptype, mypy.state, mypy.subtypes...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `mypyc/lib-rt/pythoncapi_compat.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.568)
- **Top Global Matches:** file_cluster_15: 6.568, file_cluster_12: 7.765, file_cluster_16: 8.511
- **Magnitude:** 1257.02 | **LOC:** 2595 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **4**; blast radius 6.743; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.3%), Connectivity (formerly Api Exposure) (83.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PyConfig_Get` **(Compute Cores)** (Impact: 39.3)
  * `PyObject_Vectorcall` **(Many-Argument Workhorses)** (Impact: 37.0)
  * `_PyBytesWriter_Resize_impl` **(Many-Argument Workhorses)** (Impact: 22.3)
  * `PyDict_SetDefaultRef` **(Many-Argument Workhorses)** (Impact: 21.9)
  * `PyTime_PerfCounter` **(Compute Cores)** (Impact: 21.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 133 instances
* *State Mutation (weighted view):* 415
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 196`, Structural Keywords (return/def/void/export) `structural_boundaries: 464`, Calls & Signatures With Arguments `args: 285`, Function Declarations `func_start: 136`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 149`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 97`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Immutability (const/readonly/final) `immutability_locks: 60`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.743
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.022476
  * `Imports (Out-Degree: 0):` Python.h, frameobject.h, stddef.h, structmember.h
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `mypy/typeops.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.346)
- **Top Global Matches:** file_cluster_4: 8.346, file_cluster_6: 9.119, file_cluster_12: 14.096
- **Magnitude:** 1244.64 | **LOC:** 1345 | **CtrlFlow:** 38.9% | **Authorship Centralization:** 83.3%
- **Blast Radius:** changing it is visible to **30** in-repo importer(s); it depends on **16**; blast radius 2.763; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (84.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.1%)
- **Documentation Coverage:** 52.5253% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make_simplified_union` **(Many-Argument Workhorses)** (Impact: 65.3)
  * `bind_self` **(Many-Argument Workhorses)** (Impact: 54.1)
  * `type_object_type` **(Many-Argument Workhorses)** (Impact: 46.5)
    * *Intent:* """Return the type of a type object. For a generic type G with type variables T and S the type is ge...
  * `_remove_redundant_union_items` **(Many-Argument Workhorses)** (Impact: 45.4)
  * `false_only` **(Defensive Guards)** (Impact: 36.1)
    * *Intent:* """ Restricted version of t with only False-ish values """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 148 instances
* *State Mutation (weighted view):* 454
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 237`, Structural Keywords (return/def/void/export) `structural_boundaries: 304`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 158`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 10`
* *Architecture:* Public / Exported Surface `api: 49`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 114`, Documentation Blocks `doc: 31`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.763
  * `Betweenness (structural):` 0.001779 | `Closeness (structural):` 0.091103
  * `Imports (Out-Degree: 15):` __future__, collections.abc, itertools, mypy.checker_state, mypy.copytype, mypy.expandtype, mypy.infer, mypy.maptype...
  * `Imported By (In-Degree: 30):` (Excluded from Brief to save tokens)

### `mypyc/ir/ops.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.494)
- **Top Global Matches:** file_cluster_0: 7.494, file_cluster_15: 9.637, file_cluster_13: 9.8
- **Magnitude:** 1237.64 | **LOC:** 2107 | **CtrlFlow:** 5.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **73** in-repo importer(s); it depends on **11**; blast radius 12.913; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 96.861% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 14.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 12.6)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 11.7)
  * `__init__` **(Compute Cores)** (Impact: 9.3)
  * `stolen` **(Defensive Guards)** (Impact: 8.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 375
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 575`, Calls & Signatures With Arguments `args: 250`, Function Declarations `func_start: 250`, Class / Struct Declarations `class_start: 54`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 265`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 75`
* *Architecture:* Public / Exported Surface `api: 250`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 52`, Documentation Blocks `doc: 61`, Immutability (const/readonly/final) `immutability_locks: 73`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.913
  * `Betweenness (structural):` 0.001636 | `Closeness (structural):` 0.109204
  * `Imports (Out-Degree: 10):` __future__, abc, collections.abc, mypy_extensions, mypyc.codegen.literals, mypyc.common, mypyc.ir.class_ir, mypyc.ir.deps...
  * `Imported By (In-Degree: 73):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `mypyc/ir/func_ir.py` (PYTHON) | Magnitude: 374.06 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 330), Structural Keywords (return/def/void/export) (structural_boundaries: 124), State Mutation (state_mutation: 58), Branches & Conditionals (branch: 57)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `mypy/test/testdiff.py` (PYTHON) | Magnitude: 59.82 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 30), State Mutation (state_mutation: 21), Variable Declarations (core_var_decl: 16)
- `mypy/find_sources.py` (PYTHON) | Magnitude: 231.22 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 127), Structural Keywords (return/def/void/export) (structural_boundaries: 57), State Mutation (state_mutation: 41), Branches & Conditionals (branch: 33)
- `mypyc/transform/exceptions.py` (PYTHON) | Magnitude: 195.34 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 128), State Mutation (state_mutation: 47), Variable Declarations (core_var_decl: 36), snake_case Names (design_snake_case: 34)
- `mypyc/lib-rt/int_ops.c` (C) | Magnitude: 522.54 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 476), Branches & Conditionals (branch: 116), Structural Keywords (return/def/void/export) (structural_boundaries: 98), Pointers & Addressing (pointers: 91)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `mypyc/irbuild/context.py` (PYTHON) | Magnitude: 109.68 | Delta: **0.143** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 115), Structural Keywords (return/def/void/export) (structural_boundaries: 61), Calls & Signatures With Arguments (args: 24), Function Declarations (func_start: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `mypyc/test/test_namegen.py` (PYTHON) | Magnitude: 20.86 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Defensive Checks (assert/try/guards) (safety: 24), Test Assertions (test: 7)
- `test-data/packages/typedpkg/typedpkg/sample.py` (PYTHON) | Magnitude: 2.66 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Public / Exported Surface (api: 1)
- `misc/find_type.py` (PYTHON) | Magnitude: 60.6 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 23), State Mutation (state_mutation: 17), Variable Declarations (core_var_decl: 15)
- `mypy/stubinfo.py` (PYTHON) | Magnitude: 41.12 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 292), Structural Keywords (return/def/void/export) (structural_boundaries: 9), State Mutation (state_mutation: 8), Variable Declarations (core_var_decl: 8)
- `mypyc/test/test_struct.py` (PYTHON) | Magnitude: 38.86 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Defensive Checks (assert/try/guards) (safety: 35), State Mutation (state_mutation: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `mypyc/lib-rt/base64/arch/ssse3/enc_loop.c` (C) | Magnitude: 41.7 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 42), Pointers & Addressing (pointers: 13), State Mutation (state_mutation: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `mypyc/test/test_literals.py` (PYTHON) | Magnitude: 22.48 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Defensive Checks (assert/try/guards) (safety: 29), Test Assertions (test: 8)
- `misc/cherry-pick-typeshed.py` (PYTHON) | Magnitude: 25.82 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `mypyc/lib-rt/vecs/librt_vecs.h` (C) | Magnitude: 424.78 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 341), Pointers & Addressing (pointers: 295), Structural Keywords (return/def/void/export) (structural_boundaries: 163), Public / Exported Surface (api: 160)
- `mypy/server/update.py` (PYTHON) | Magnitude: 1167.1 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 708), State Mutation (state_mutation: 221), Variable Declarations (core_var_decl: 164), snake_case Names (design_snake_case: 153)
- `mypyc/build.py` (PYTHON) | Magnitude: 593.6 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 483), Variable Declarations (core_var_decl: 137), snake_case Names (design_snake_case: 124), Structural Keywords (return/def/void/export) (structural_boundaries: 107)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `mypyc/test/test_pprint.py` (PYTHON) | Magnitude: 30.42 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 22), State Mutation (state_mutation: 13), Variable Declarations (core_var_decl: 13)
- `mypy/renaming.py` (PYTHON) | Magnitude: 461.54 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 333), Structural Keywords (return/def/void/export) (structural_boundaries: 84), Branches & Conditionals (branch: 76), State Mutation (state_mutation: 74)
- `mypy/test/testdaemon.py` (PYTHON) | Magnitude: 105.46 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 41), State Mutation (state_mutation: 25), Variable Declarations (core_var_decl: 25)
- `mypyc/doc/conf.py` (PYTHON) | Magnitude: 25.3 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: State Mutation (state_mutation: 10), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7)
- `mypy/test/teststubgen.py` (PYTHON) | Magnitude: 663.96 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1162), Structural Keywords (return/def/void/export) (structural_boundaries: 343), Variable Declarations (core_var_decl: 228), snake_case Names (design_snake_case: 223)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `mypy/types_utils.py` (PYTHON) | Magnitude: 166.48 | Delta: **0.156** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 117), Structural Keywords (return/def/void/export) (structural_boundaries: 54), Branches & Conditionals (branch: 42), Defensive Checks (assert/try/guards) (safety: 30)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `mypy/checker.py` -> Churn: **100.0%** | Cog Load: 59.6483% | Debt: 14.3283%
- `mypy/build.py` -> Churn: **92.67%** | Cog Load: 52.9613% | Debt: 15.8347%
- `mypy/checkexpr.py` -> Churn: **77.13%** | Cog Load: 57.1916% | Debt: 18.9287%
- `mypy/semanal.py` -> Churn: **77.13%** | Cog Load: 61.6279% | Debt: 13.1776%
- `mypy/options.py` -> Churn: **57.66%** | Cog Load: 53.7786% | Debt: 14.6473%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `mypy/nativeparse.py` -> **Ivan Levkivskyi** (83.3% isolated ownership) | Magnitude: 2783.96
- `mypy/subtypes.py` -> **Ivan Levkivskyi** (100.0% isolated ownership) | Magnitude: 2368.62
- `mypy/typeops.py` -> **Shantanu** (83.3% isolated ownership) | Magnitude: 1244.64
- `mypy/dmypy_server.py` -> **Ivan Levkivskyi** (100.0% isolated ownership) | Magnitude: 1222.24
- `mypy/server/update.py` -> **Ivan Levkivskyi** (100.0% isolated ownership) | Magnitude: 1167.1

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `mypy/build.py` -> **Severity: 1.309** (Bridge: 0.0131 * Flux: 100.0%)
- `mypy/main.py` -> **Severity: 0.472** (Bridge: 0.0047 * Flux: 99.9673%)
- `mypy/nodes.py` -> **Severity: 0.454** (Bridge: 0.0045 * Flux: 99.9996%)
- `mypy/checker.py` -> **Severity: 0.388** (Bridge: 0.0039 * Flux: 100.0%)
- `mypy/types.py` -> **Severity: 0.374** (Bridge: 0.0037 * Flux: 99.9991%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `test-data/unit/lib-stub/typing.pyi` -> **Severity: 31.901** (Embedded: 0.4298 * Error Risk: 74.2144%)
- `mypyc/test-data/fixtures/ir.py` -> **Severity: 24.17** (Embedded: 0.3021 * Error Risk: 80.0%)
- `mypy/util.py` -> **Severity: 16.554** (Embedded: 0.2091 * Error Risk: 79.1784%)
- `mypy/options.py` -> **Severity: 15.995** (Embedded: 0.1944 * Error Risk: 82.2792%)
- `mypy/nodes.py` -> **Severity: 15.525** (Embedded: 0.2326 * Error Risk: 66.7327%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `test-data/unit/lib-stub/typing.pyi` -> **Severity: 14497.7** (Blast Radius: 144.977 * Doc Risk: 100.0%)
- `mypyc/test-data/fixtures/ir.py` -> **Severity: 3340.9** (Blast Radius: 33.409 * Doc Risk: 100.0%)
- `test-data/unit/lib-stub/_typeshed.pyi` -> **Severity: 1902.1** (Blast Radius: 19.021 * Doc Risk: 100.0%)
- `mypy/nodes.py` -> **Severity: 1722.283** (Blast Radius: 18.46 * Doc Risk: 93.2981%)
- `mypy/types.py` -> **Severity: 1571.743** (Blast Radius: 16.89 * Doc Risk: 93.0576%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 397 literal sites + 53 sites through wrappers = 450
- **`panics_and_aborts`:** 588 literal sites + 48 sites through wrappers = 636

- `CPyError_OutOfMemory` (function, debug_prints, primitive): 20 call sites in 4 files -- `mypyc/lib-rt/exc_ops.c`
- `CPyError_OutOfMemory` (function, panics_and_aborts, primitive): 20 call sites in 4 files -- `mypyc/lib-rt/exc_ops.c`
- `fail` (function, panics_and_aborts, primitive): 10 call sites in 1 files -- `mypy/main.py`
- `fail` (function, debug_prints, primitive): 8 call sites in 1 files -- `mypy/dmypy/client.py`
- `fail` (function, panics_and_aborts, primitive): 8 call sites in 1 files -- `mypy/dmypy/client.py`
- `print_offset` (function, debug_prints, primitive): 5 call sites in 1 files -- `misc/incremental_checker.py`
- `heading` (function, debug_prints, primitive): 4 call sites in 1 files -- `misc/perf_compare.py`
- `complain` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `mypy/config_parser.py`
- `report` (function, debug_prints, primitive): 3 call sites in 1 files -- `misc/perf_checker.py`
- `error_callback` (function, debug_prints, primitive): 2 call sites in 1 files -- `mypy/stubtest.py`
- `error_callback` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `mypy/stubtest.py`
- `fail` (function, debug_prints, primitive): 2 call sites in 1 files -- `mypyc/lib-rt/test_capi.cc`
*(+10 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 35048 call pairs -- scoped 55.8%, unique 0.4%, ambiguous 28.7%, external 15.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 31431 | 59.5% | 0.0% | 32.0% | 8.4% |
| c | 2939 | 22.2% | 4.4% | 0.1% | 73.3% |
| cpp | 656 | 26.5% | 0.8% | 0.0% | 72.7% |
| shell | 22 | 4.5% | 0.0% | 0.0% | 95.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 510 source files by call graph, 24 headers by include count, 173 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `mypyc/test-data/fixtures/ir.py` | 208 (+43 possible) | 889 | 1029 |
| `mypy/types.py` | 93 (+14 possible) | 968 | 1117 |
| `mypy/nodes.py` | 68 (+35 possible) | 424 | 471 |
| `mypy/util.py` | 42 (+4 possible) | 139 | 188 |
| `mypyc/ir/ops.py` | 40 (+1 possible) | 383 | 298 |

| Header | Files that include it |
|---|---|
| `mypyc/lib-rt/CPy.h` | 20 |
| `mypyc/lib-rt/base64/libbase64.h` | 13 |
| `mypyc/lib-rt/base64/env.h` | 12 |
| `mypyc/lib-rt/base64/codecs.h` | 11 |
| `mypyc/lib-rt/base64/tables/tables.h` | 11 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| librt | 15 | 19 | 0 |
| pytest | 14 | 14 | 0 |
| setuptools | 7 | 9 | 0 |
| lxml | 4 | 5 | 0 |
| filelock | 2 | 2 | 0 |
| pkg_resources | 2 | 2 | 0 |
| pybind11 | 2 | 4 | 0 |
| tomli | 2 | 2 | 0 |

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
