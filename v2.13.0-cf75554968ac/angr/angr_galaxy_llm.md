# ARCHITECTURAL_BRIEF: angr
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/angr/angr.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1807 analyzed artifact(s), 233738 LOC.
- **Load-bearing artifact:** `angr/__init__.py` -- 524 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `angr/analyses/decompiler/peephole_optimizations/__init__.py` -- pulls in 63 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `angr/analyses/cfg/cfg_fast.py` at magnitude 5780.68 (structural weight, not risk).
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
| Total Artifacts | 1930 |
| Analyzed Artifacts (Scanned) | 1807 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 123 |
| Total LOC | 233738 |
| Volatility Index | 0.002 |
| % Scanned of codebase = | 93.6% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5584 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2614 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 34.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.831 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 52 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 1427 | 200583 | 79.0% |
| JSON | 326 | 25080 | 18.0% |
| RUST | 15 | 2868 | 0.8% |
| YAML | 8 | 406 | 0.4% |
| SHELL | 6 | 706 | 0.3% |
| PLAINTEXT | 5 | 0 | 0.3% |
| PROTO | 5 | 336 | 0.3% |
| MARKDOWN | 4 | 0 | 0.2% |
| CPP | 4 | 3446 | 0.2% |
| MAKEFILE | 3 | 100 | 0.2% |
| C | 3 | 187 | 0.2% |
| BATCH | 1 | 26 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 1807 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 30%, Parameter Forwarders Files 17%, Large Core Modules (2) 17%, Encapsulated Accessors Files 9%, Large Core Modules (3) 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1798 | 99.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 9 | 0.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 123*

**Composition by Extension & Reason:**
- `.rst`: 50x Excluded (Unsupported Extension: '.rst')
- `.json`: 1x Excluded (Massive Static Asset Blob: 3523 LOC), 1x Excluded (Embedded Array/Matrix Payload: 6009 commas in 813 LOC), 1x Excluded (Embedded Array/Matrix Payload: 1739 commas in 528 LOC)
- `.h`: 12x Excluded (ignored directory: vendor)
- `no_extension`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Binary Format Detected), 1x Unsupported Format (.undeterminable)
- `.pickle`: 6x Excluded (Unsupported Extension: '.pickle')
- `.py`: 2x Excluded (Saturation: Line 27 exceeds 500 chars), 2x Excluded (Saturation: Line 26 exceeds 500 chars), 1x Excluded (Machine-Generated Source Code Signature: 37 LOC)
- `.toml`: 2x Unsupported Format (.toml), 1x Excluded (Unsupported Extension: '.toml')
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.ini`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 95.8 | 25.4 | 12.4 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 97.9 | 47.0 | 54.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 12.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 17.4 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 17.9 | 8.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 48.2 | 31.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 92.4 | 0.6 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.2 | 0.8 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 97.2 | 8.0 | 7.9 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 62.8 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 2866 | 471 | 4 | `angr/analyses/decompiler/structuring/phoenix.py` |
| cleanup | 657 | 195 | 1 | `native/unicornlib/sim_unicorn.cpp` |
| guards | 20446 | 946 | 29 | `tests/analyses/decompiler/test_decompiler.py` |
| danger | 7081 | 1071 | 10 | `angr/sim_type.py` |
| concurrency | 812 | 82 | 0 | `angr/analyses/decompiler/structured_codegen/c.py` |
| connectivity | 12298 | 1368 | 16 | `tests/analyses/decompiler/test_decompiler.py` |
| io | 268 | 80 | 0 | `angr/analyses/flirt/flirt_sig.py` |
| crypto | 1 | 1 | 0 | `angr/ailment/utils.py` |
| ipc | 73 | 12 | 0 | `tests/analyses/test_reassembler.py` |
| time | 61 | 33 | 0 | `angr/procedures/win32/sim_time.py` |
| serialization | 100 | 32 | 0 | `tests/serialization/test_serialization.py` |
| regex | 183 | 31 | 0 | `tests/analyses/decompiler/test_decompiler.py` |
| events | 203 | 47 | 0 | `tests/procedures/libc/test_string.py` |
| tests | 3089 | 270 | 4 | `tests/analyses/decompiler/test_decompiler.py` |
| docs | 4124 | 711 | 6 | `angr/analyses/cfg/cfg_emulated.py` |
| debt | 1720 | 406 | 2 | `angr/sim_type.py` |
| mutation | 103809 | 1324 | 147 | `tests/analyses/decompiler/test_decompiler.py` |
| dead_code | 2514 | 546 | 2 | `tests/analyses/decompiler/test_decompiler.py` |
| credential | 10 | 5 | 0 | `tests/analyses/decompiler/test_decompiler.py` |
| threat | 173 | 29 | 0 | `tests/analyses/reaching_definitions/test_regressions.py` |
| ml_ai | 45 | 9 | 0 | `angr/llm_client.py` |
| ui | 29 | 9 | 0 | `angr/analyses/disassembly.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.25**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `angr/analyses/flirt/flirt_sig.py` (Hits: 18)
- `corpus_tests/scripts/classify_diff.sh` (Hits: 17)
- `tests/analyses/test_reassembler.py` (Hits: 14)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`angr/__init__.py`) — 524 inbound connections
2. **project.py** (`angr/project.py`) — 259 inbound connections
3. **errors.py** (`angr/errors.py`) — 196 inbound connections
4. **common.py** (`tests/common.py`) — 184 inbound connections
5. **solver.py** (`angr/state_plugins/solver.py`) — 177 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **__init__.py** (`angr/analyses/decompiler/peephole_optimizations/__init__.py`) — 63 outbound dependencies
2. **__init__.py** (`angr/analyses/__init__.py`) — 52 outbound dependencies
3. **analysis.py** (`angr/analyses/analysis.py`) — 48 outbound dependencies
4. **clinic.py** (`angr/analyses/decompiler/clinic.py`) — 47 outbound dependencies
5. **__init__.py** (`angr/analyses/decompiler/optimization_passes/__init__.py`) — 41 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_try_resolve_targets_load` **(Many-Argument Workhorses)** (@ `angr/analyses/cfg/indirect_jump_resolvers/jumptable.py`) -> Impact: **317.0** | LOC: 371
- `lift_vex` **(Many-Argument Workhorses)** (@ `angr/engines/vex/lifter.py`) -> Impact: **287.9** | LOC: 213
- `_generate_cfgnode` **(Many-Argument Workhorses)** (@ `angr/analyses/cfg/cfg_fast.py`) -> Impact: **273.6** | LOC: 391
  * *Intent:* # # Other methods # """ Generate a CFGNode that starts at `cfg_job.addr`. Since lifting machine code to IRSBs is slow, self._nodes is used as a cache ...
- `_process_vex_irsb` **(Many-Argument Workhorses)** (@ `angr/analyses/stack_pointer_tracker.py`) -> Impact: **269.9** | LOC: 256
- `_make_switch_cases_core` **(Many-Argument Workhorses)** (@ `angr/analyses/decompiler/structuring/phoenix.py`) -> Impact: **268.7** | LOC: 183
- `lift_pcode` **(Many-Argument Workhorses)** (@ `angr/engines/pcode/lifter.py`) -> Impact: **263.5** | LOC: 214
- `_unify_local_variables` **(Many-Argument Workhorses)** (@ `angr/analyses/decompiler/ail_simplifier.py`) -> Impact: **257.2** | LOC: 449
  * *Intent:* # # Unifying local variables # """ Find variables that are definitely equivalent and then eliminate unnecessary copies. """
- `_resolve` **(Many-Argument Workhorses)** (@ `angr/analyses/cfg/indirect_jump_resolvers/jumptable.py`) -> Impact: **245.2** | LOC: 283
  * *Intent:* # # Private methods #
- `_process_block_arch_specific` **(Many-Argument Workhorses)** (@ `angr/analyses/cfg/cfg_fast.py`) -> Impact: **242.8** | LOC: 200
- `_determine` **(Many-Argument Workhorses)** (@ `angr/analyses/typehoon/simple_solver.py`) -> Impact: **237.4** | LOC: 251

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `angr/analyses` | 38 | 19797.4 | 58.78% | 26.67% |
| `angr/analyses/decompiler` | 28 | 16275.98 | 48.61% | 8.18% |
| `angr` | 31 | 16264.58 | 46.1% | 13.36% |
| `angr/analyses/cfg` | 10 | 13848.9 | 47.58% | 7.29% |
| `angr/analyses/decompiler/optimization_passes` | 39 | 10646.24 | 64.78% | 5.87% |
| `angr/state_plugins` | 29 | 8976.1 | 47.59% | 22.61% |
| `angr/analyses/decompiler/structuring` | 7 | 7875.12 | 59.37% | 17.97% |
| `angr/analyses/decompiler/peephole_optimizations` | 63 | 6895.58 | 54.61% | 3.28% |
| `angr/analyses/reaching_definitions` | 12 | 5772.34 | 49.89% | 7.17% |
| `angr/analyses/variable_recovery` | 9 | 5193.16 | 54.92% | 22.48% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/ISSUE_TEMPLATE/bug-report.yml` -> **100.0%** Exposure
- `angr/analyses/identifier/functions/memcmp.py` -> **100.0%** Exposure
- `angr/analyses/identifier/functions/memset.py` -> **100.0%** Exposure
- `angr/analyses/identifier/functions/recv_until.py` -> **100.0%** Exposure
- `angr/analyses/identifier/functions/skip_recv_n.py` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `angr/__main__.py` -> **100.0%** Exposure
- `angr/ailment/block_walker.py` -> **100.0%** Exposure
- `angr/ailment/converter_pcode.py` -> **100.0%** Exposure
- `angr/ailment/utils.py` -> **100.0%** Exposure
- `angr/analyses/analysis.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/analyses/decompiler/test_decompiler.py` -> **219** Orphaned Functions | **0** Duplicates
- `native/unicornlib/sim_unicorn.cpp` -> **97** Orphaned Functions | **0** Duplicates
- `angr/sim_type.py` -> **0** Orphaned Functions | **54** Duplicates
- `tests/analyses/cfg/test_cfgfast.py` -> **53** Orphaned Functions | **0** Duplicates
- `tests/analyses/decompiler/test_ccall_rewriter_arm.py` -> **50** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `7432` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `angr/analyses/cfg/cfg_fast.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.202)
- **Top Global Matches:** file_cluster_6: 8.202, file_cluster_8: 10.676, file_cluster_4: 15.675
- **Magnitude:** 5780.68 | **LOC:** 5547 | **CtrlFlow:** 32.9% | **Authorship Centralization:** 84.6%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **39**; blast radius 0.459; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.8%)
- **Documentation Coverage:** 68.6047% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_generate_cfgnode` **(Many-Argument Workhorses)** (Impact: 273.6)
    * *Intent:* # # Other methods # """ Generate a CFGNode that starts at `cfg_job.addr`. Since lifting machine code...
  * `_process_block_arch_specific` **(Many-Argument Workhorses)** (Impact: 242.8)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 225.5)
  * `_create_jobs` **(Many-Argument Workhorses)** (Impact: 172.2)
  * `_remove_redundant_overlapping_blocks` **(Many-Argument Workhorses)** (Impact: 126.0)
    * *Intent:* # Removers """ On some architectures there are sometimes garbage bytes (usually nops) between functi...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 803 instances
* *State Mutation (weighted view):* 2615
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 857`, Structural Keywords (return/def/void/export) `structural_boundaries: 517`, Calls & Signatures With Arguments `args: 130`, Function Declarations `func_start: 125`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 75`, State Mutation `state_mutation: 1009`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 17`, FIXME / HACK Markers `fragile_debt: 11`
* *Architecture:* Public / Exported Surface `api: 55`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 106`, Documentation Blocks `doc: 64`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.459
  * `Betweenness (structural):` 0.002944 | `Closeness (structural):` 0.143131
  * `Imports (Out-Degree: 31):` .cfg_arch_options, .cfg_base, .indirect_jump_resolvers.jumptable, .meta_structs, __future__, angr, angr.analyses, angr.analyses.decompiler.clinic...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `angr/analyses/decompiler/structured_codegen/c.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.679)
- **Top Global Matches:** file_cluster_4: 6.679, file_cluster_12: 8.784, file_cluster_16: 9.131
- **Magnitude:** 4595.16 | **LOC:** 4373 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 30.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **29**; blast radius 0.502; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.4%)
- **Documentation Coverage:** 95.0495% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_handle_Expr_Const` **(Many-Argument Workhorses)** (Impact: 130.2)
  * `_access` **(Many-Argument Workhorses)** (Impact: 125.1)
  * `full_c_repr_chunks` **(Many-Argument Workhorses)** (Impact: 116.3)
  * `_access_constant_offset` **(Many-Argument Workhorses)** (Impact: 105.9)
  * `c_repr` **(Many-Argument Workhorses)** (Impact: 84.8)
    * *Intent:* """ Creates the C representation of the code and displays it by constructing a large string. This fu...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 523 instances
* *State Mutation (weighted view):* 1805
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 651`, Structural Keywords (return/def/void/export) `structural_boundaries: 853`, Calls & Signatures With Arguments `args: 272`, Function Declarations `func_start: 264`, Class / Struct Declarations `class_start: 46`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 759`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 20`, FIXME / HACK Markers `fragile_debt: 8`, Duplicated Logic `duplicate_logic: 12`
* *Architecture:* Public / Exported Surface `api: 179`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 225`, Documentation Blocks `doc: 46`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.502
  * `Betweenness (structural):` 0.001796 | `Closeness (structural):` 0.133215
  * `Imports (Out-Degree: 25):` .base, __future__, angr, angr.ailment, angr.ailment.constant, angr.ailment.expression, angr.analyses, angr.analyses.decompiler.notes.deobfuscated_strings...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `angr/analyses/decompiler/structuring/phoenix.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.077)
- **Top Global Matches:** file_cluster_8: 7.077, file_cluster_6: 15.102, file_cluster_3: 22.901
- **Magnitude:** 4462.56 | **LOC:** 3648 | **CtrlFlow:** 35.0% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **21**; blast radius 0.616; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.6%), Complexity Load (formerly Cognitive Load) (76.7%)
- **Documentation Coverage:** 93.5897% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_make_switch_cases_core` **(Many-Argument Workhorses)** (Impact: 268.7)
  * `_match_acyclic_switch_cases_address_loaded_from_memory` **(Many-Argument Workhorses)** (Impact: 179.9)
  * `_refine_cyclic_core` **(Many-Argument Workhorses)** (Impact: 157.7)
  * `_match_acyclic_ite` **(Many-Argument Workhorses)** (Impact: 141.6)
    * *Intent:* """ Check if start_node is the beginning of an If-Then-Else region. Create a Condition node if it is...
  * `_find_node_going_to_dst` **(Stateful Encapsulated Methods)** (Impact: 121.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 571 instances
* *State Mutation (weighted view):* 1835
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 732`, Structural Keywords (return/def/void/export) `structural_boundaries: 421`, Calls & Signatures With Arguments `args: 86`, Function Declarations `func_start: 72`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 63`, State Mutation `state_mutation: 693`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 166`, Documentation Blocks `doc: 12`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.616
  * `Betweenness (structural):` 0.001044 | `Closeness (structural):` 0.12144
  * `Imports (Out-Degree: 15):` .structurer_base, .structurer_nodes, __future__, angr.ailment.block, angr.ailment.expression, angr.ailment.statement, angr.analyses.decompiler.counters.call_counter, angr.analyses.decompiler.node_replacer...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `angr/sim_type.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.868)
- **Top Global Matches:** file_cluster_12: 9.868, file_cluster_5: 10.048, file_cluster_4: 12.137
- **Magnitude:** 4120.46 | **LOC:** 4480 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **94** in-repo importer(s); it depends on **19**; blast radius 14.129; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.1%), Connectivity (formerly Api Exposure) (85.5%), Guard Balance (formerly Safety Score) (75.1%)
- **Documentation Coverage:** 90.297% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_decl_to_type` **(Many-Argument Workhorses)** (Impact: 210.6)
  * `_cpp_decl_to_type` **(Many-Argument Workhorses)** (Impact: 80.8)
  * `parse_file` **(Defensive Guards)** (Impact: 51.9)
  * `from_json` **(Defensive Guards)** (Impact: 50.4)
    * *Intent:* """ Deserialize a type class from a JSON-compatible dictionary. """
  * `__eq__` **(Defensive Guards)** (Impact: 39.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 542 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 9
* *State Mutation (weighted view):* 1807
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 557`, Structural Keywords (return/def/void/export) `structural_boundaries: 842`, Calls & Signatures With Arguments `args: 322`, Function Declarations `func_start: 317`, Class / Struct Declarations `class_start: 40`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 106`, Process Exit, Eval & Shell Execution `high_risk_execution: 13`, State Mutation `state_mutation: 723`, TODO / Stub Markers `planned_debt: 18`, FIXME / HACK Markers `fragile_debt: 14`, Duplicated Logic `duplicate_logic: 54`
* *Architecture:* Public / Exported Surface `api: 220`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 140`, Documentation Blocks `doc: 65`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 14.129
  * `Betweenness (structural):` 0.005935 | `Closeness (structural):` 0.278045
  * `Imports (Out-Degree: 4):` .state_plugins.view, __future__, angr.errors, angr.procedures.definitions, angr.sim_state, archinfo, claripy, collections...
  * `Imported By (In-Degree: 94):` (Excluded from Brief to save tokens)

### `angr/analyses/decompiler/clinic.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.245)
- **Top Global Matches:** file_cluster_6: 9.245, file_cluster_8: 9.303, file_cluster_4: 17.212
- **Magnitude:** 3956.8 | **LOC:** 3763 | **CtrlFlow:** 28.1% | **Authorship Centralization:** 57.1%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **47**; blast radius 0.899; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.6%), Complexity Load (formerly Cognitive Load) (68.1%)
- **Documentation Coverage:** 82.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_link_variables_on_expr` **(Many-Argument Workhorses)** (Impact: 178.7)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 145.0)
  * `_recover_and_link_variables` **(Many-Argument Workhorses)** (Impact: 110.7)
  * `_fix_abnormal_switch_case_heads_case2` **(Many-Argument Workhorses)** (Impact: 102.0)
  * `_recover_calling_conventions` **(Many-Argument Workhorses)** (Impact: 90.0)
    * *Intent:* """ Examine the calling convention and function prototype for each function called. For functions wi...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 495 instances
* *State Mutation (weighted view):* 1680
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 601`, Structural Keywords (return/def/void/export) `structural_boundaries: 396`, Calls & Signatures With Arguments `args: 105`, Function Declarations `func_start: 100`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 53`, State Mutation `state_mutation: 690`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 9`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 47`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 199`, Documentation Blocks `doc: 29`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.899
  * `Betweenness (structural):` 0.031401 | `Closeness (structural):` 0.167331
  * `Imports (Out-Degree: 49):` .ail_simplifier, .ailgraph_walker, .decompilation_cache, .notes, .optimization_passes, .peephole_optimizations, .return_maker, .semantic_naming...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `native/unicornlib/sim_unicorn.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.31)
- **Top Global Matches:** file_cluster_6: 6.31, file_cluster_4: 6.878, file_cluster_15: 14.657
- **Magnitude:** 3441.64 | **LOC:** 3270 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 0.259; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.7%), Complexity Load (formerly Cognitive Load) (93.8%), Guard Balance (formerly Safety Score) (80.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `State::process_vex_expr` **(Many-Argument Workhorses)** (Impact: 210.1)
  * `State::handle_write` **(Many-Argument Workhorses)** (Impact: 186.5)
  * `State::propagate_taint_of_mem_read_instr_and_continue` **(Many-Argument Workhorses)** (Impact: 131.4)
  * `State::process_vex_block` **(Many-Argument Workhorses)** (Impact: 126.9)
  * `State::propagate_taint_of_one_stmt` **(Compute Cores)** (Impact: 84.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 558 instances
* *Manual Memory Allocation (weighted view):* 7
* *State Mutation (weighted view):* 1814
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 617`, Structural Keywords (return/def/void/export) `structural_boundaries: 401`, Calls & Signatures With Arguments `args: 112`, Function Declarations `func_start: 105`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 698`, Commented-Out Code `dead_code: 24`, TODO / Stub Markers `planned_debt: 17`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 97`
* *Architecture:* Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Immutability (const/readonly/final) `immutability_locks: 20`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.259
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000554
  * `Imports (Out-Degree: 1):` algorithm, cassert, cinttypes, cstdint, cstring, libvex.h, map, memory...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/analyses/decompiler/test_decompiler.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.436)
- **Top Global Matches:** file_cluster_13: 7.436, file_cluster_15: 7.695, file_cluster_16: 8.235
- **Magnitude:** 3402.56 | **LOC:** 5443 | **CtrlFlow:** 8.8% | **Authorship Centralization:** 44.4%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **22**; blast radius 0.182; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.2%), Complexity Load (formerly Cognitive Load) (39.6%), Connectivity (formerly Api Exposure) (12.4%)
- **Documentation Coverage:** 93.6123% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_decompiling_rep_stosq` **(Many-Argument Workhorses)** (Impact: 29.3)
  * `test_decompiling_rust_fmt_main` **(Defensive Guards)** (Impact: 26.7)
  * `_check_rep_stosq` **(Stateful Encapsulated Methods)** (Impact: 26.1)
    * *Intent:* """ Example: for (v7 = 32; v7; v6 += 1) { v7 -= 1; *(v6) = 0; }
  * `test_decompiling_1after909_doit` **(Defensive Guards)** (Impact: 24.2)
    * *Intent:* """ The doit() function has an abnormal loop at 0x1d47 - 0x1da1 - 0x1d73. The original source code c...
  * `test_decompiling_1after909_verify_password` **(Defensive Guards)** (Impact: 23.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 143 instances
* *State Mutation (weighted view):* 1870
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 176`, Structural Keywords (return/def/void/export) `structural_boundaries: 1028`, Calls & Signatures With Arguments `args: 228`, Function Declarations `func_start: 228`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 1584`, Commented-Out Code `dead_code: 32`, TODO / Stub Markers `planned_debt: 18`, FIXME / HACK Markers `fragile_debt: 16`, Unreferenced Definitions `unreferenced_by_name: 219`
* *Architecture:* Public / Exported Surface `api: 226`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 762`, Documentation Blocks `doc: 17`, Test Assertions `test: 222`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.182
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 23):` __future__, angr, angr.ailment, angr.analyses, angr.analyses.complete_calling_conventions, angr.analyses.decompiler, angr.analyses.decompiler.decompilation_options, angr.analyses.decompiler.optimization_passes...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `angr/analyses/cfg/cfg_base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.703)
- **Top Global Matches:** file_cluster_6: 5.703, file_cluster_4: 9.906, file_cluster_8: 15.516
- **Magnitude:** 3298.4 | **LOC:** 3136 | **CtrlFlow:** 36.0% | **Authorship Centralization:** 82.4%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **28**; blast radius 0.766; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (83.0%), Guard Balance (formerly Safety Score) (80.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 35.5372% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_graph_traversal_handler` **(Many-Argument Workhorses)** (Impact: 194.9)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 179.8)
  * `_normalize_core` **(Many-Argument Workhorses)** (Impact: 155.3)
  * `_executable_memory_regions` **(Many-Argument Workhorses)** (Impact: 108.7)
    * *Intent:* """ Get all executable memory regions from the binaries :param objects: A collection of binary objec...
  * `_is_tail_call_optimization` **(Many-Argument Workhorses)** (Impact: 107.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 444 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 1388
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 550`, Structural Keywords (return/def/void/export) `structural_boundaries: 354`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 80`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 500`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`, Documentation Blocks `doc: 60`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.766
  * `Betweenness (structural):` 0.006082 | `Closeness (structural):` 0.147434
  * `Imports (Out-Degree: 21):` .indirect_jump_resolvers.default_resolvers, __future__, angr.analyses, angr.analyses.stack_pointer_tracker, angr.codenode, angr.engines.vex.lifter, angr.errors, angr.knowledge_plugins.cfg...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `angr/analyses/cfg/cfg_emulated.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.557)
- **Top Global Matches:** file_cluster_6: 6.557, file_cluster_4: 9.609, file_cluster_8: 16.633
- **Magnitude:** 3281.12 | **LOC:** 3454 | **CtrlFlow:** 30.2% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **34**; blast radius 0.465; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (49.3%)
- **Documentation Coverage:** 22.0472% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_try_resolving_indirect_jumps` **(Many-Argument Workhorses)** (Impact: 209.1)
    * *Intent:* """ Resolve indirect jumps specified by sim_successors.addr. :param SimSuccessors sim_successors: Th...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 102.9)
  * `_get_successors` **(Many-Argument Workhorses)** (Impact: 90.4)
    * *Intent:* """ Get a collection of successors out of the current job. :param CFGJob job: The CFGJob instance. :...
  * `_handle_successor` **(Many-Argument Workhorses)** (Impact: 89.9)
    * *Intent:* """ Returns a new CFGJob instance for further analysis, or None if there is no immediate state to pe...
  * `_backward_slice_indirect` **(Many-Argument Workhorses)** (Impact: 84.3)
    * *Intent:* """ Try to resolve an indirect jump by slicing backwards """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 468 instances
* *State Mutation (weighted view):* 1558
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 493`, Structural Keywords (return/def/void/export) `structural_boundaries: 281`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 85`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 622`, Commented-Out Code `dead_code: 10`, TODO / Stub Markers `planned_debt: 28`, FIXME / HACK Markers `fragile_debt: 12`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 72`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.465
  * `Betweenness (structural):` 0.000672 | `Closeness (structural):` 0.145196
  * `Imports (Out-Degree: 35):` .cfg_base, .cfg_job_base, __future__, angr, angr.analyses, angr.analyses.backward_slice, angr.analyses.cdg, angr.analyses.ddg...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `angr/calling_conventions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.633)
- **Top Global Matches:** file_cluster_4: 9.633, file_cluster_12: 9.767, file_cluster_5: 10.251
- **Magnitude:** 3256.0 | **LOC:** 2808 | **CtrlFlow:** 27.5% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **69** in-repo importer(s); it depends on **12**; blast radius 11.055; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.7%), Connectivity (formerly Api Exposure) (93.2%), Complexity Load (formerly Cognitive Load) (80.3%)
- **Documentation Coverage:** 89.6057% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_standardize_value` **(Many-Argument Workhorses)** (Impact: 129.1)
    * *Intent:* # # Helper functions #
  * `_classify` **(Defensive Guards)** (Impact: 54.1)
  * `setup_callsite` **(Many-Argument Workhorses)** (Impact: 53.4)
    * *Intent:* """ This function performs the actions of the caller getting ready to jump into a function. :param s...
  * `refine_locs_with_struct_type` **(Many-Argument Workhorses)** (Impact: 45.7)
  * `_match` **(Stateful Encapsulated Methods)** (Impact: 43.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 430 instances
* *State Mutation (weighted view):* 1508
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 497`, Structural Keywords (return/def/void/export) `structural_boundaries: 564`, Calls & Signatures With Arguments `args: 172`, Function Declarations `func_start: 170`, Class / Struct Declarations `class_start: 49`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 88`, State Mutation `state_mutation: 648`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 29`, FIXME / HACK Markers `fragile_debt: 10`, Duplicated Logic `duplicate_logic: 26`
* *Architecture:* Public / Exported Surface `api: 158`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 190`, Documentation Blocks `doc: 29`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.055
  * `Betweenness (structural):` 0.020201 | `Closeness (structural):` 0.27715
  * `Imports (Out-Degree: 6):` .errors, .sim_type, .state_plugins.sim_action_object, __future__, angr, archinfo, claripy, collections...
  * `Imported By (In-Degree: 69):` (Excluded from Brief to save tokens)

### `angr/analyses/reassembler.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.278)
- **Top Global Matches:** file_cluster_4: 7.278, file_cluster_12: 10.826, file_cluster_6: 11.568
- **Magnitude:** 3225.9 | **LOC:** 2905 | **CtrlFlow:** 34.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **22**; blast radius 0.477; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (66.3%)
- **Documentation Coverage:** 58.5227% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assembly` **(Many-Argument Workhorses)** (Impact: 189.2)
  * `_initialize` **(Compute Cores)** (Impact: 108.6)
    * *Intent:* # # Private methods # """ Initialize the binary. :return: None """
  * `new_label` **(Many-Argument Workhorses)** (Impact: 72.4)
  * `assembly` **(Many-Argument Workhorses)** (Impact: 61.8)
    * *Intent:* """ :return: """
  * `_initialize` **(Stateful Encapsulated Methods)** (Impact: 57.3)
    * *Intent:* # # Private methods #
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 543 instances
* *State Mutation (weighted view):* 1737
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 521`, Structural Keywords (return/def/void/export) `structural_boundaries: 361`, Calls & Signatures With Arguments `args: 117`, Function Declarations `func_start: 107`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 48`, State Mutation `state_mutation: 651`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 9`
* *Architecture:* Public / Exported Surface `api: 82`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 54`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.477
  * `Betweenness (structural):` 0.001641 | `Closeness (structural):` 0.182118
  * `Imports (Out-Degree: 13):` .Analysis, .cfg, .cfg.cfg_emulated, .cfg.cfg_fast, .ddg, __future__, angr.analyses, angr.codenode...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `angr/analyses/cfg/indirect_jump_resolvers/jumptable.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.66)
- **Top Global Matches:** file_cluster_4: 7.66, file_cluster_12: 10.016, file_cluster_5: 11.35
- **Magnitude:** 2552.18 | **LOC:** 2519 | **CtrlFlow:** 28.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **31**; blast radius 0.234; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.1%), Guard Balance (formerly Safety Score) (76.4%)
- **Documentation Coverage:** 90.2439% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_try_resolve_targets_load` **(Many-Argument Workhorses)** (Impact: 317.0)
  * `_resolve` **(Many-Argument Workhorses)** (Impact: 245.2)
    * *Intent:* # # Private methods #
  * `_find_load_statement` **(Many-Argument Workhorses)** (Impact: 108.8)
  * `_all_qualified_load_stmts_in_slice` **(Defensive Guards)** (Impact: 63.0)
    * *Intent:* """ Recognize all qualified load statements in a slice. A qualified load statements refers to those ...
  * `_handle_Comparison` **(Many-Argument Workhorses)** (Impact: 62.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Amplified Cascading Flux:* 329 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 5
* *State Mutation (weighted view):* 1095
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 373`, Structural Keywords (return/def/void/export) `structural_boundaries: 360`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 49`, Process Exit, Eval & Shell Execution `high_risk_execution: 10`, State Mutation `state_mutation: 437`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 6`
* *Architecture:* Public / Exported Surface `api: 60`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 152`, Documentation Blocks `doc: 30`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.234
  * `Betweenness (structural):` 0.001686 | `Closeness (structural):` 0.117803
  * `Imports (Out-Degree: 32):` .constant_value_manager, .resolver, __future__, angr, angr.analyses.propagator.top_checker_mixin, angr.annocfg, angr.blade, angr.concretization_strategies...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `angr/engines/vex/claripy/ccall.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.737)
- **Top Global Matches:** file_cluster_15: 5.737, file_cluster_16: 7.08, file_cluster_12: 7.725
- **Magnitude:** 2549.54 | **LOC:** 2110 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **8**; blast radius 0.551; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.2%), Complexity Load (formerly Cognitive Load) (87.0%), Connectivity (formerly Api Exposure) (81.9%)
- **Documentation Coverage:** 98.4925% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pc_calculate_rdata_all_WRK` **(Many-Argument Workhorses)** (Impact: 65.9)
    * *Intent:* # sanity check cc_op = op_concretize(cc_op) if cc_op == data[platform]["OpTypes"]["G_CC_OP_COPY"]: l...
  * `pc_calculate_condition` **(Many-Argument Workhorses)** (Impact: 62.1)
    * *Intent:* # This function takes a condition that is being checked (ie, zero bit), and basically # returns that...
  * `x86g_use_seg_selector` **(Many-Argument Workhorses)** (Impact: 41.2)
    * *Intent:* # TODO Read/write/exec bit handling def bad(msg): if msg: l.warning("x86g_use_seg_selector: %s", msg...
  * `arm64g_calculate_flag_n` **(Many-Argument Workhorses)** (Impact: 36.4)
  * `arm64g_calculate_flag_v` **(Many-Argument Workhorses)** (Impact: 32.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 371 instances
* *State Mutation (weighted view):* 1596
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 220`, Structural Keywords (return/def/void/export) `structural_boundaries: 281`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 101`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 854`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 99`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.551
  * `Betweenness (structural):` 0.000182 | `Closeness (structural):` 0.144979
  * `Imports (Out-Degree: 3):` __future__, angr, angr.errors, angr.sim_options, angr.state_plugins.sim_action_object, archinfo.arch_arm, claripy, logging
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `angr/analyses/decompiler/ail_simplifier.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.056)
- **Top Global Matches:** file_cluster_6: 9.056, file_cluster_8: 10.995, file_cluster_4: 16.331
- **Magnitude:** 2495.16 | **LOC:** 2274 | **CtrlFlow:** 36.5% | **Authorship Centralization:** 45.5%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **32**; blast radius 0.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.1%)
- **Documentation Coverage:** 88.5246% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_unify_local_variables` **(Many-Argument Workhorses)** (Impact: 257.2)
    * *Intent:* # # Unifying local variables # """ Find variables that are definitely equivalent and then eliminate ...
  * `_remove_dead_assignments` **(Defensive Guards)** (Impact: 128.9)
    * *Intent:* # keeping tracking of statements to remove and statements (as well as dead vvars) to keep allows us ...
  * `_narrowing_needed` **(Many-Argument Workhorses)** (Impact: 70.7)
  * `_fold_call_exprs` **(Defensive Guards)** (Impact: 61.6)
    * *Intent:* """ Fold a call expression (statement) into other statements if the return value of the call express...
  * `_find_cyclic_dependent_phis_and_dirty_vvars` **(Many-Argument Workhorses)** (Impact: 61.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 388 instances
* *State Mutation (weighted view):* 1231
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 464`, Structural Keywords (return/def/void/export) `structural_boundaries: 332`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 455`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 137`, Documentation Blocks `doc: 17`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.289
  * `Betweenness (structural):` 0.00417 | `Closeness (structural):` 0.14707
  * `Imports (Out-Degree: 28):` .ailgraph_walker, .block_simplifier, .ccall_rewriters, .counters.expression_counters, .dirty_rewriters, .expression_narrower, __future__, angr.ailment...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `angr/analyses/typehoon/simple_solver.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.98)
- **Top Global Matches:** file_cluster_6: 7.98, file_cluster_4: 11.182, file_cluster_8: 16.787
- **Magnitude:** 2423.8 | **LOC:** 2141 | **CtrlFlow:** 36.7% | **Authorship Centralization:** 77.8%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 0.234; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.5%), Complexity Load (formerly Cognitive Load) (64.9%)
- **Documentation Coverage:** 74.1573% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_determine` **(Many-Argument Workhorses)** (Impact: 237.4)
  * `solve` **(Many-Argument Workhorses)** (Impact: 60.1)
    * *Intent:* """ Steps: For each type variable, - Infer the shape in its sketch - Build the constraint graph - Co...
  * `compute_quotient_graph` **(Defensive Guards)** (Impact: 46.6)
    * *Intent:* """ Compute the quotient graph (the constraint graph modulo ~ in Algorithm E.1 in the retypd paper) ...
  * `_unify` **(Many-Argument Workhorses)** (Impact: 44.7)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 39.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 331 instances
* *State Mutation (weighted view):* 1067
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 442`, Structural Keywords (return/def/void/export) `structural_boundaries: 260`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, State Mutation `state_mutation: 405`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 207`, Documentation Blocks `doc: 32`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.234
  * `Betweenness (structural):` 0.000743 | `Closeness (structural):` 0.119089
  * `Imports (Out-Degree: 6):` .dfa, .typeconsts, .typevars, .variance, __future__, angr.utils.constants, collections, contextlib...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `angr/knowledge_plugins/functions/function.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.575)
- **Top Global Matches:** file_cluster_4: 7.575, file_cluster_12: 8.676, file_cluster_16: 10.027
- **Magnitude:** 1994.12 | **LOC:** 2086 | **CtrlFlow:** 29.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **43** in-repo importer(s); it depends on **31**; blast radius 3.458; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.6%), Complexity Load (formerly Cognitive Load) (58.7%)
- **Documentation Coverage:** 63.2743% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 89.7)
  * `find_declaration` **(Many-Argument Workhorses)** (Impact: 75.6)
    * *Intent:* """ Find the most likely function declaration from the embedded collection of prototypes, set it to ...
  * `normalize` **(Compute Cores)** (Impact: 63.3)
    * *Intent:* """ Make sure all basic blocks in the transition graph of this function do not overlap. You will end...
  * `local_runtime_values` **(Compute Cores)** (Impact: 37.4)
    * *Intent:* """ Tries to find all runtime values of this function which do not come from inputs. These values ar...
  * `_rust_fmt_node` **(Stateful Encapsulated Methods)** (Impact: 33.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Cascading Flux:* 264 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 888
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 316`, Structural Keywords (return/def/void/export) `structural_boundaries: 350`, Calls & Signatures With Arguments `args: 119`, Function Declarations `func_start: 118`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 360`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 108`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 49`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.458
  * `Betweenness (structural):` 0.003366 | `Closeness (structural):` 0.166899
  * `Imports (Out-Degree: 14):` .function_parser, __future__, angr.calling_conventions, angr.codenode, angr.errors, angr.knowledge_plugins.cfg.memory_data, angr.knowledge_plugins.functions.function_manager, angr.knowledge_plugins.xrefs.xref...
  * `Imported By (In-Degree: 43):` (Excluded from Brief to save tokens)

### `angr/analyses/bindiff.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.505)
- **Top Global Matches:** file_cluster_6: 9.505, file_cluster_4: 13.023, file_cluster_8: 16.945
- **Magnitude:** 1908.58 | **LOC:** 1512 | **CtrlFlow:** 34.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 0.49; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (55.4%)
- **Documentation Coverage:** 43.038% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_block_matches` **(Many-Argument Workhorses)** (Impact: 83.1)
  * `_get_approximate_matches_between_matched_pairs` **(Many-Argument Workhorses)** (Impact: 54.6)
  * `_compute_diff` **(Stateful Encapsulated Methods)** (Impact: 50.7)
    * *Intent:* # get the initial matches l.info("Getting PLT-based matches...") initial_matches = self._get_plt_mat...
  * `blocks_probably_identical` **(Many-Argument Workhorses)** (Impact: 41.3)
    * *Intent:* """ :param block_a: The first block address. :param block_b: The second block address. :param check_...
  * `block_similarity` **(Many-Argument Workhorses)** (Impact: 36.8)
    * *Intent:* """ :param block_a: The first block address. :param block_b: The second block address. :returns: The...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 318 instances
* *State Mutation (weighted view):* 1035
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 287`, Structural Keywords (return/def/void/export) `structural_boundaries: 191`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 58`, State Mutation `state_mutation: 399`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 32`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.49
  * `Betweenness (structural):` 0.000451 | `Closeness (structural):` 0.182118
  * `Imports (Out-Degree: 11):` __future__, angr.analyses, angr.errors, angr.knowledge_plugins, angr.knowledge_plugins.cfg.memory_data, collections, functools, logging...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `angr/ailment/expression.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.793)
- **Top Global Matches:** file_cluster_15: 6.793, file_cluster_12: 6.96, file_cluster_16: 7.676
- **Magnitude:** 1908.06 | **LOC:** 2015 | **CtrlFlow:** 22.8% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **159** in-repo importer(s); it depends on **13**; blast radius 14.84; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 47.8)
  * `has_atom` **(Defensive Guards)** (Impact: 37.0)
  * `replace` **(Many-Argument Workhorses)** (Impact: 29.7)
  * `matches` **(Compute Cores)** (Impact: 27.0)
  * `replace` **(Many-Argument Workhorses)** (Impact: 23.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 165 instances
* *State Mutation (weighted view):* 591
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 211`, Structural Keywords (return/def/void/export) `structural_boundaries: 536`, Calls & Signatures With Arguments `args: 202`, Function Declarations `func_start: 202`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 261`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 12`
* *Architecture:* Public / Exported Surface `api: 147`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 65`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 14.84
  * `Betweenness (structural):` 0.014506 | `Closeness (structural):` 0.183064
  * `Imports (Out-Degree: 7):` .statement, .tagged_object, .utils, __future__, abc, angr.calling_conventions, angr.sim_type, archinfo...
  * `Imported By (In-Degree: 159):` (Excluded from Brief to save tokens)

### `angr/state_plugins/unicorn_engine.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.504)
- **Top Global Matches:** file_cluster_4: 6.504, file_cluster_12: 9.809, file_cluster_16: 11.064
- **Magnitude:** 1813.4 | **LOC:** 1920 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **23**; blast radius 0.499; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.4%)
- **Documentation Coverage:** 90.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setup` **(Many-Argument Workhorses)** (Impact: 97.5)
  * `finish` **(Many-Argument Workhorses)** (Impact: 71.5)
    * *Intent:* # do the superficial synchronization # If succ_state is not None, synchronize it instead of self.sta...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 53.5)
  * `get_regs` **(Many-Argument Workhorses)** (Impact: 50.8)
    * *Intent:* """ loading registers from unicorn. If succ_state is not None, update it instead of self.state. Need...
  * `merge` **(Many-Argument Workhorses)** (Impact: 42.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 271 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 1017
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 240`, Structural Keywords (return/def/void/export) `structural_boundaries: 196`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, Process Exit, Eval & Shell Execution `high_risk_execution: 19`, State Mutation `state_mutation: 475`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 59`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 21`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.499
  * `Betweenness (structural):` 0.001237 | `Closeness (structural):` 0.178674
  * `Imports (Out-Degree: 16):` .plugin, __future__, angr, angr.engines.vex.claripy, angr.engines.vex.claripy.irop, angr.errors, angr.misc.testing, angr.sim_state...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `angr/analyses/disassembly.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.492)
- **Top Global Matches:** file_cluster_4: 8.492, file_cluster_12: 10.96, file_cluster_6: 12.079
- **Magnitude:** 1811.9 | **LOC:** 1351 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **19**; blast radius 0.813; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.0%), Guard Balance (formerly Safety Score) (87.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 96.124% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `render` **(Many-Argument Workhorses)** (Impact: 127.4)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 70.2)
  * `_render` **(Many-Argument Workhorses)** (Impact: 62.5)
  * `dissect_instruction_by_default` **(Compute Cores)** (Impact: 47.5)
    * *Intent:* # perform a "smart split" of an operands string into smaller pieces insn_pieces = self.split_op_stri...
  * `dissect_instruction_for_arm` **(Compute Cores)** (Impact: 36.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 294 instances
* *State Mutation (weighted view):* 969
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 238`, Structural Keywords (return/def/void/export) `structural_boundaries: 259`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 89`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 42`, State Mutation `state_mutation: 381`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 61`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 53`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.813
  * `Betweenness (structural):` 0.001816 | `Closeness (structural):` 0.186636
  * `Imports (Out-Degree: 14):` .Analysis, .disassembly_utils, __future__, angr.analyses, angr.block, angr.codenode, angr.engines, angr.errors...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `angr/knowledge_plugins/variables/variable_manager.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.771)
- **Top Global Matches:** file_cluster_4: 9.771, file_cluster_6: 11.12, file_cluster_5: 13.077
- **Magnitude:** 1710.9 | **LOC:** 1386 | **CtrlFlow:** 31.9% | **Authorship Centralization:** 62.5%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **24**; blast radius 0.899; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.1%)
- **Documentation Coverage:** 74.0741% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assign_unified_variable_names` **(Many-Argument Workhorses)** (Impact: 90.3)
  * `parse_from_cmessage` **(Many-Argument Workhorses)** (Impact: 67.8)
  * `set_variable_type` **(Many-Argument Workhorses)** (Impact: 50.3)
  * `assign_variable_names` **(Defensive Guards)** (Impact: 50.0)
    * *Intent:* """ Assign default names to all SSA variables. :param labels: Known labels in the binary. :return: N...
  * `record_variable` **(Many-Argument Workhorses)** (Impact: 44.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 233 instances
* *State Mutation (weighted view):* 742
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 280`, Structural Keywords (return/def/void/export) `structural_boundaries: 231`, Calls & Signatures With Arguments `args: 83`, Function Declarations `func_start: 72`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 45`, State Mutation `state_mutation: 276`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 66`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 23`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.899
  * `Betweenness (structural):` 0.001591 | `Closeness (structural):` 0.15082
  * `Imports (Out-Degree: 14):` .variable_access, __future__, angr, angr.analyses.decompiler.stack_item, angr.code_location, angr.keyed_region, angr.knowledge_plugins.plugin, angr.knowledge_plugins.types...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `angr/analyses/ddg.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.371)
- **Top Global Matches:** file_cluster_12: 7.371, file_cluster_4: 9.1, file_cluster_16: 9.776
- **Magnitude:** 1679.54 | **LOC:** 1671 | **CtrlFlow:** 33.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **10**; blast radius 0.604; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (39.8%)
- **Documentation Coverage:** 42.2018% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_construct` **(Compute Cores)** (Impact: 59.2)
    * *Intent:* # # Private methods # """ Construct the data dependence graph. We track the following types of depen...
  * `_handle_tmp_write` **(Many-Argument Workhorses)** (Impact: 59.1)
  * `data_sub_graph` **(Many-Argument Workhorses)** (Impact: 39.2)
    * *Intent:* """ Get a subgraph from the data graph or the simplified data graph that starts from node pv. :param...
  * `_handle_operation` **(Stateful Encapsulated Methods)** (Impact: 38.4)
  * `_track` **(Stateful Encapsulated Methods)** (Impact: 34.6)
    * *Intent:* """ Given all live definitions prior to this program point, track the changes, and return a new list...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 245 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 810
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 244`, Structural Keywords (return/def/void/export) `structural_boundaries: 199`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 320`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 41`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 46`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.604
  * `Betweenness (structural):` 0.002509 | `Closeness (structural):` 0.182633
  * `Imports (Out-Degree: 7):` __future__, angr.analyses, angr.code_location, angr.errors, angr.sim_variable, claripy, collections, logging...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `angr/analyses/reaching_definitions/engine_ail.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.597)
- **Top Global Matches:** file_cluster_6: 7.597, file_cluster_4: 12.075, file_cluster_8: 15.343
- **Magnitude:** 1640.16 | **LOC:** 1171 | **CtrlFlow:** 38.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **21**; blast radius 0.192; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.8%), Guard Balance (formerly Safety Score) (85.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 98.2906% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_handle_stmt_Return` **(Many-Argument Workhorses)** (Impact: 46.8)
  * `_handle_binop_Shr` **(Stateful Encapsulated Methods)** (Impact: 43.2)
  * `_handle_binop_Sar` **(Stateful Encapsulated Methods)** (Impact: 43.2)
  * `_handle_binop_Shl` **(Stateful Encapsulated Methods)** (Impact: 43.0)
  * `_handle_binop_Add` **(Stateful Encapsulated Methods)** (Impact: 41.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 231 instances
* *State Mutation (weighted view):* 808
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 236`, Structural Keywords (return/def/void/export) `structural_boundaries: 189`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 346`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 9`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 54`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.192
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.118163
  * `Imports (Out-Degree: 15):` .function_handler, .rd_state, .subject, __future__, angr.ailment, angr.calling_conventions, angr.code_location, angr.engines.light...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `angr/analyses/decompiler/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.861)
- **Top Global Matches:** file_cluster_4: 7.861, file_cluster_6: 10.46, file_cluster_12: 12.544
- **Magnitude:** 1620.06 | **LOC:** 1241 | **CtrlFlow:** 42.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **29** in-repo importer(s); it depends on **21**; blast radius 1.195; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (79.7%), Guard Balance (formerly Safety Score) (77.2%)
- **Documentation Coverage:** 79.3814% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decompile_functions` **(Many-Argument Workhorses)** (Impact: 117.2)
  * `insert_node` **(Many-Argument Workhorses)** (Impact: 99.7)
  * `switch_extract_bitwiseand_jumptable_info` **(Defensive Guards)** (Impact: 67.8)
    * *Intent:* """ Check the last statement of the switch-case header node (whose address is loaded from a jump tab...
  * `switch_extract_cmp_bounds_from_condition` **(Defensive Guards)** (Impact: 38.3)
    * *Intent:* # TODO: Add more operations if isinstance(cond, ailment.Expr.BinaryOp): op = cond.op op0, op1 = cond...
  * `switch_extract_switch_expr_from_jump_target` **(Defensive Guards)** (Impact: 36.9)
    * *Intent:* """ Extract the switch expression from the indirect jump target expression. :param target: The targe...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 235 instances
* *State Mutation (weighted view):* 720
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 304`, Structural Keywords (return/def/void/export) `structural_boundaries: 259`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 250`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 45`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 111`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.195
  * `Betweenness (structural):` 0.004799 | `Closeness (structural):` 0.137177
  * `Imports (Out-Degree: 13):` .seq_to_blocks, .structuring.structurer_nodes, __future__, angr, angr.ailment, angr.ailment.block, angr.analyses.decompiler.counters.call_counter, angr.analyses.decompiler.decompilation_options...
  * `Imported By (In-Degree: 29):` (Excluded from Brief to save tokens)

### `angr/analyses/variable_recovery/engine_base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.785)
- **Top Global Matches:** file_cluster_8: 10.785, file_cluster_3: 16.992, file_cluster_6: 21.823
- **Magnitude:** 1617.08 | **LOC:** 1305 | **CtrlFlow:** 31.3% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **16**; blast radius 0.206; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.4%)
- **Documentation Coverage:** 79.4872% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_load` **(Many-Argument Workhorses)** (Impact: 107.6)
    * *Intent:* """ :param RichR richr_addr: :param size: :return: """
  * `_read_from_vvar` **(Many-Argument Workhorses)** (Impact: 102.5)
  * `_store_to_global` **(Many-Argument Workhorses)** (Impact: 89.7)
    * *Intent:* # TODO: Create a tv_sp.store.<bits>@N <: typevar type constraint for the stack pointer
  * `_assign_to_vvar` **(Many-Argument Workhorses)** (Impact: 82.7)
  * `_read_from_register` **(Many-Argument Workhorses)** (Impact: 65.4)
    * *Intent:* """ :param offset: :param size: :return: """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 235 instances
* *State Mutation (weighted view):* 735
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 269`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 265`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 15`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.206
  * `Betweenness (structural):` 3.6e-05 | `Closeness (structural):` 0.099501
  * `Imports (Out-Degree: 12):` __future__, angr.ailment, angr.analyses.typehoon, angr.analyses.typehoon.typevars, angr.analyses.variable_recovery.variable_recovery_base, angr.code_location, angr.engines.light, angr.engines.light.engine...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `angr/knowledge_plugins/cfg/spilling_cfg.py` (PYTHON) | Magnitude: 1057.62 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 762), Structural Keywords (return/def/void/export) (structural_boundaries: 299), State Mutation (state_mutation: 168), Branches & Conditionals (branch: 146)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `tests/sim/test_emulator.py` (PYTHON) | Magnitude: 72.72 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 101), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Variable Declarations (core_var_decl: 48), snake_case Names (design_snake_case: 48)
- `angr/exploration_techniques/memory_watcher.py` (PYTHON) | Magnitude: 36.6 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Branches & Conditionals (branch: 5), State Mutation (state_mutation: 5)
- `tests/analyses/decompiler/test_structurer.py` (PYTHON) | Magnitude: 173.14 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 224), Variable Declarations (core_var_decl: 106), snake_case Names (design_snake_case: 104), State Mutation (state_mutation: 89)
- `angr/procedures/java_jni/field_access.py` (PYTHON) | Magnitude: 76.38 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Variable Declarations (core_var_decl: 48), snake_case Names (design_snake_case: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 47)
- `tests/factory/test_argc.py` (PYTHON) | Magnitude: 58.6 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), State Mutation (state_mutation: 38), Variable Declarations (core_var_decl: 38), snake_case Names (design_snake_case: 38)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `angr/angrdb/serializers/variables.py` (PYTHON) | Magnitude: 45.8 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9)
- `angr/knowledge_plugins/key_definitions/heap_address.py` (PYTHON) | Magnitude: 28.32 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 19), Space Indentation (indent_spaces: 18), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 7)
- `tests/exploration_techniques/test_threading.py` (PYTHON) | Magnitude: 21.78 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 11), Test Assertions (test: 6), Imports & Includes (import: 6)
- `angr/state_plugins/debug_variables.py` (PYTHON) | Magnitude: 168.62 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 113), Structural Keywords (return/def/void/export) (structural_boundaries: 91), State Mutation (state_mutation: 28), Variable Declarations (core_var_decl: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `angr/procedures/linux_kernel/sigaction.py` (PYTHON) | Magnitude: 11.82 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 6), Public / Exported Surface (api: 4), Imports & Includes (import: 3)
- `angr/procedures/linux_kernel/getegid.py` (PYTHON) | Magnitude: 9.42 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 6), Public / Exported Surface (api: 4), Imports & Includes (import: 3)
- `angr/procedures/linux_kernel/geteuid.py` (PYTHON) | Magnitude: 9.42 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 6), Public / Exported Surface (api: 4), Imports & Includes (import: 3)
- `angr/procedures/linux_kernel/getgid.py` (PYTHON) | Magnitude: 9.42 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 6), Public / Exported Surface (api: 4), Imports & Includes (import: 3)
- `angr/procedures/linux_kernel/getuid.py` (PYTHON) | Magnitude: 9.42 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 6), Public / Exported Surface (api: 4), Imports & Includes (import: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `angr/engines/soot/statements/return_.py` (PYTHON) | Magnitude: 12.48 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 10), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4)
- `angr/procedures/win32/is_bad_ptr.py` (PYTHON) | Magnitude: 13.0 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Space Indentation (indent_spaces: 15), Defensive Checks (assert/try/guards) (safety: 6), Public / Exported Surface (api: 6)
- `native/unicornlib/sim_unicorn.hpp` (CPP) | Magnitude: 253.52 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 563), Structural Keywords (return/def/void/export) (structural_boundaries: 153), Pointers & Addressing (pointers: 89), Variable Declarations (core_var_decl: 78)
- `angr/state_plugins/sim_action_object.py` (PYTHON) | Magnitude: 245.4 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 170), Structural Keywords (return/def/void/export) (structural_boundaries: 148), Calls & Signatures With Arguments (args: 61), Function Declarations (func_start: 61)
- `tests/storage/test_memory.py` (PYTHON) | Magnitude: 399.2 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 674), Variable Declarations (core_var_decl: 222), snake_case Names (design_snake_case: 217), Structural Keywords (return/def/void/export) (structural_boundaries: 204)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `angr/engines/soot/expressions/binop.py` (PYTHON) | Magnitude: 9.16 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 7), State Mutation (state_mutation: 5), Variable Declarations (core_var_decl: 4)
- `angr/storage/memory_object.py` (PYTHON) | Magnitude: 219.28 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 122), Structural Keywords (return/def/void/export) (structural_boundaries: 59), Branches & Conditionals (branch: 29), State Mutation (state_mutation: 26)
- `angr/analyses/forward_analysis/visitors/function_graph.py` (PYTHON) | Magnitude: 95.62 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Branches & Conditionals (branch: 17), State Mutation (state_mutation: 16)
- `angr/engines/soot/engine.py` (PYTHON) | Magnitude: 376.02 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 234), State Mutation (state_mutation: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 82), Variable Declarations (core_var_decl: 74)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `angr/storage/memory_mixins/paged_memory/pages/__init__.py` (PYTHON) | Magnitude: 17.46 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 20), Space Indentation (indent_spaces: 11), Imports & Includes (import: 10), Public / Exported Surface (api: 1)
- `angr/exploration_techniques/__init__.py` (PYTHON) | Magnitude: 19.02 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 48), Space Indentation (indent_spaces: 25), Imports & Includes (import: 24), Public / Exported Surface (api: 1)
- `angr/analyses/__init__.py` (PYTHON) | Magnitude: 19.28 | Delta: **0.155** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 104), Space Indentation (indent_spaces: 60), Imports & Includes (import: 52), Public / Exported Surface (api: 1)
- `angr/knowledge_plugins/__init__.py` (PYTHON) | Magnitude: 17.84 | Delta: **0.166** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 40), Imports & Includes (import: 20), Space Indentation (indent_spaces: 20), Public / Exported Surface (api: 1)
- `angr/analyses/cfg/indirect_jump_resolvers/__init__.py` (PYTHON) | Magnitude: 17.54 | Delta: **0.196** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 26), Imports & Includes (import: 13), Space Indentation (indent_spaces: 12), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `angr/utils/strings.py` (PYTHON) | Magnitude: 7.86 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Defensive Checks (assert/try/guards) (safety: 2), Branches & Conditionals (branch: 1)
- `tests/utils/test_balancer.py` (PYTHON) | Magnitude: 146.84 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 335), Structural Keywords (return/def/void/export) (structural_boundaries: 134), Defensive Checks (assert/try/guards) (safety: 109), State Mutation (state_mutation: 75)
- `angr/analyses/decompiler/peephole_optimizations/invert_negated_logical_conjuction_disjunction.py` (PYTHON) | Magnitude: 27.5 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 10)
- `angr/storage/memory_mixins/paged_memory/pages/base.py` (PYTHON) | Magnitude: 19.22 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 8), Public / Exported Surface (api: 2), State Mutation (state_mutation: 2)
- `angr/procedures/java_lang/double.py` (PYTHON) | Magnitude: 17.3 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Space Indentation (indent_spaces: 9), State Mutation (state_mutation: 5), Variable Declarations (core_var_decl: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `angr/analyses/analysis.py` (PYTHON) | Magnitude: 365.82 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 283), Structural Keywords (return/def/void/export) (structural_boundaries: 187), State Mutation (state_mutation: 80), Imports & Includes (import: 53)
- `angr/calling_conventions.py` (PYTHON) | Magnitude: 3256.0 | Delta: **0.134** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1982), State Mutation (state_mutation: 648), Variable Declarations (core_var_decl: 591), Structural Keywords (return/def/void/export) (structural_boundaries: 564)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `angr/analyses/decompiler/peephole_optimizations/__init__.py` (PYTHON) | Magnitude: 21.78 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 129), Space Indentation (indent_spaces: 66), Imports & Includes (import: 63), Branches & Conditionals (branch: 6)
- `angr/knowledge_plugins/cfg/cfg_model.py` (PYTHON) | Magnitude: 1403.92 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 719), State Mutation (state_mutation: 214), Variable Declarations (core_var_decl: 195), Branches & Conditionals (branch: 194)
- `angr/analyses/dominance_frontier.py` (PYTHON) | Magnitude: 69.52 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 23), State Mutation (state_mutation: 14), Branches & Conditionals (branch: 13)
- `angr/analyses/decompiler/ssailification/rewriting_state.py` (PYTHON) | Magnitude: 33.26 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 15), State Mutation (state_mutation: 11), Variable Declarations (core_var_decl: 6)
- `angr/analyses/decompiler/dephication/graph_dephication.py` (PYTHON) | Magnitude: 34.48 | Delta: **0.149** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Imports & Includes (import: 12), Variable Declarations (core_var_decl: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `angr/analyses/decompiler/optimization_passes/eager_std_string_eval.py` (PYTHON) | Magnitude: 233.74 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 131), Structural Keywords (return/def/void/export) (structural_boundaries: 46), State Mutation (state_mutation: 42), Variable Declarations (core_var_decl: 37)
- `angr/analyses/identifier/identify.py` (PYTHON) | Magnitude: 1136.94 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 629), State Mutation (state_mutation: 240), Branches & Conditionals (branch: 184), Variable Declarations (core_var_decl: 155)
- `angr/analyses/decompiler/clinic.py` (PYTHON) | Magnitude: 3956.8 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2866), Variable Declarations (core_var_decl: 829), snake_case Names (design_snake_case: 765), State Mutation (state_mutation: 690)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tests/analyses/test_fact_collector.py` (PYTHON) | Magnitude: 64.48 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Variable Declarations (core_var_decl: 23), snake_case Names (design_snake_case: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 22)
- `tests/procedures/posix/test_getenv.py` (PYTHON) | Magnitude: 64.38 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), State Mutation (state_mutation: 22), Variable Declarations (core_var_decl: 21), snake_case Names (design_snake_case: 20)
- `angr/storage/memory_mixins/regioned_memory/static_find_mixin.py` (PYTHON) | Magnitude: 74.26 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Variable Declarations (core_var_decl: 17), snake_case Names (design_snake_case: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 13)
- `angr/analyses/soot_class_hierarchy.py` (PYTHON) | Magnitude: 320.52 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 177), Structural Keywords (return/def/void/export) (structural_boundaries: 63), State Mutation (state_mutation: 62), Branches & Conditionals (branch: 45)
- `tests/analyses/decompiler/test_ssa_stack.py` (PYTHON) | Magnitude: 24.24 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 16), State Mutation (state_mutation: 13), Variable Declarations (core_var_decl: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `angr/analyses/decompiler/peephole_optimizations/rewrite_cxx_operator_calls.py` (PYTHON) | Magnitude: 116.94 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Variable Declarations (core_var_decl: 22), snake_case Names (design_snake_case: 21)
- `angr/procedures/posix/select.py` (PYTHON) | Magnitude: 58.76 | Delta: **0.203** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), State Mutation (state_mutation: 13), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 12)
- `angr/analyses/decompiler/optimization_passes/__init__.py` (PYTHON) | Magnitude: 65.32 | Delta: **0.207** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 97), Structural Keywords (return/def/void/export) (structural_boundaries: 87), Imports & Includes (import: 42), State Mutation (state_mutation: 12)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `.github/workflows/coverage.yml` -> Churn: **97.16%** | Cog Load: 5.8999% | Debt: 93.9456%
- `angr/analyses/cfg/cfg_base.py` -> Churn: **82.97%** | Cog Load: 64.4436% | Debt: 10.2118%
- `angr/analyses/cfg/cfg_fast.py` -> Churn: **75.72%** | Cog Load: 77.8304% | Debt: 14.1083%
- `angr/__main__.py` -> Churn: **67.23%** | Cog Load: 72.7233% | Debt: 0.0%
- `angr/analyses/decompiler/ail_simplifier.py` -> Churn: **63.57%** | Cog Load: 85.7756% | Debt: 15.1359%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `angr/analyses/cfg/cfg_fast.py` -> **Fish** (84.6% isolated ownership) | Magnitude: 5780.68
- `angr/analyses/cfg/cfg_base.py` -> **Fish** (82.4% isolated ownership) | Magnitude: 3298.4
- `angr/analyses/bindiff.py` -> **pre-commit-ci[bot]** (100.0% isolated ownership) | Magnitude: 1908.58
- `angr/analyses/decompiler/region_identifier.py` -> **Fish** (100.0% isolated ownership) | Magnitude: 1597.26
- `angr/analyses/reaching_definitions/engine_vex.py` -> **Fish** (100.0% isolated ownership) | Magnitude: 1567.18

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `angr/analyses/analysis.py` -> **Severity: 5.296** (Bridge: 0.053 * Flux: 100.0%)
- `angr/project.py` -> **Severity: 4.383** (Bridge: 0.0438 * Flux: 100.0%)
- `angr/analyses/decompiler/clinic.py` -> **Severity: 3.14** (Bridge: 0.0314 * Flux: 100.0%)
- `angr/__init__.py` -> **Severity: 2.287** (Bridge: 0.1447 * Flux: 15.8061%)
- `angr/calling_conventions.py` -> **Severity: 2.02** (Bridge: 0.0202 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `angr/sim_state.py` -> **Severity: 21.917** (Embedded: 0.2671 * Error Risk: 82.0497%)
- `angr/calling_conventions.py` -> **Severity: 21.902** (Embedded: 0.2772 * Error Risk: 79.0262%)
- `angr/project.py` -> **Severity: 21.075** (Embedded: 0.2959 * Error Risk: 71.227%)
- `angr/sim_type.py` -> **Severity: 20.892** (Embedded: 0.278 * Error Risk: 75.1385%)
- `angr/sim_procedure.py` -> **Severity: 20.479** (Embedded: 0.2477 * Error Risk: 82.666%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `angr/errors.py` -> **Severity: 5047.1** (Blast Radius: 50.471 * Doc Risk: 100.0%)
- `angr/sim_state.py` -> **Severity: 1519.038** (Blast Radius: 24.486 * Doc Risk: 62.037%)
- `angr/ailment/expression.py` -> **Severity: 1484.0** (Blast Radius: 14.84 * Doc Risk: 100.0%)
- `angr/knowledge_base.py` -> **Severity: 1326.295** (Blast Radius: 13.961 * Doc Risk: 95.0%)
- `angr/sim_type.py` -> **Severity: 1275.806** (Blast Radius: 14.129 * Doc Risk: 90.297%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 203 literal sites + 7 sites through wrappers = 210
- **`panics_and_aborts`:** 1623 literal sites + 13 sites through wrappers = 1636

- `_get_session` (function, panics_and_aborts, primitive): 11 call sites in 1 files -- `angr/mcp/server.py`
- `banner` (function, debug_prints, primitive): 6 call sites in 1 files -- `tests/analyses/decompiler/test_propagator_loops.py`
- `pc_actions_SMULQ` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `angr/engines/vex/claripy/ccall.py`
- `pc_actions_UMULQ` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `angr/engines/vex/claripy/ccall.py`
- `print_system_info` (function, debug_prints, primitive): 1 call sites in 1 files -- `angr/misc/bug_report.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 49929 call pairs -- scoped 38.8%, unique 0.0%, ambiguous 20.8%, external 40.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 48442 | 39.2% | 0.0% | 21.4% | 39.5% |
| rust | 939 | 25.8% | 0.0% | 5.8% | 68.5% |
| cpp | 431 | 28.3% | 0.0% | 0.9% | 70.8% |
| shell | 92 | 22.8% | 0.0% | 0.0% | 77.2% |
| c | 25 | 16.0% | 0.0% | 0.0% | 84.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1288 source files by call graph, 3 headers by include count, 516 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `angr/state_plugins/solver.py` | 290 (+5 possible) | 679 | 911 |
| `angr/analyses/typehoon/simple_solver.py` | 284 (+2 possible) | 926 | 1382 |
| `angr/project.py` | 261 (+11 possible) | 942 | 1208 |
| `angr/sim_manager.py` | 242 (+16 possible) | 505 | 461 |
| `angr/factory.py` | 119 (+4 possible) | 283 | 930 |

| Header | Files that include it |
|---|---|
| `native/unicornlib/sim_unicorn.hpp` | 2 |
| `native/unicornlib/log.h` | 1 |
| `native/unicornlib/uc_macro.h` | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| archinfo | 123 | 137 | 0 |
| networkx | 98 | 102 | 0 |
| cle | 59 | 75 | 0 |
| pyvex | 53 | 58 | 0 |
| sortedcontainers | 16 | 16 | 0 |
| typing_extensions | 16 | 16 | 0 |
| capstone | 12 | 12 | 0 |
| pyo3 | 9 | 23 | 0 |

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
