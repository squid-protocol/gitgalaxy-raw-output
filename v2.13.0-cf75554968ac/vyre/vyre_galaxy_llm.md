# ARCHITECTURAL_BRIEF: vyre
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/santhsecurity/vyre` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 4306 analyzed artifact(s), 755936 LOC.
- **Load-bearing artifact:** `vyre-foundation/src/lib.rs` -- 1319 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `vyre-driver-cuda/src/lib.rs` -- pulls in 230 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `xtask/src/release_completion_audit.rs` at magnitude 3490.22 (structural weight, not risk).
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
| Total Artifacts | 4674 |
| Analyzed Artifacts (Scanned) | 4306 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 368 |
| Total LOC | 755936 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 92.1% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6329 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1513 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 31.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 7.0638 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 189 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUST | 3685 | 722346 | 85.6% |
| MARKDOWN | 341 | 0 | 7.9% |
| SHELL | 118 | 5742 | 2.7% |
| C | 58 | 20369 | 1.3% |
| PLAINTEXT | 36 | 10 | 0.8% |
| YAML | 33 | 1471 | 0.8% |
| JSON | 24 | 4729 | 0.6% |
| PYTHON | 6 | 753 | 0.1% |
| GO | 4 | 515 | 0.1% |
| XML | 1 | 1 | 0.0% |

## 4.1 SOURCE ENCODINGS
All 4306 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 18%, Data / Markup / Trivial 17%, Large Core Modules (3) 14%, State Mutators Files 13%, Many-Argument Workhorses Files 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 3928 | 91.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 376 | 8.7% |
| Static: Minified & Vendor Opaque Mass | 2 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 368*

**Composition by Extension & Reason:**
- `.json`: 121x Excluded (ignored directory: release), 1x Excluded (Massive Static Asset Blob: 4672 LOC)
- `.md`: 32x Excluded (ignored directory: release), 5x Excluded (Machine-Generated Source Code Signature: 10 LOC), 3x Excluded (Machine-Generated Source Code Signature: 18 LOC)
- `.toml`: 41x Unsupported Format (.toml), 24x Excluded (Unsupported Extension: '.toml'), 2x Excluded (ignored directory: release)
- `.rs`: 12x Excluded (ignored directory: build), 10x Excluded (ignored directory: coverage), 8x Excluded (ignored directory: release)
- `.stderr`: 28x Excluded (Unsupported Extension: '.stderr')
- `no_extension`: 18x Excluded (Unsupported Extension: '.proptest-regressions'), 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.wgsl`: 10x Unsupported Format (.wgsl)
- `.lock`: 7x Excluded (Unsupported Extension: '.lock'), 1x Unsupported Format (.lock)
- `.tmpl`: 3x Excluded (Unsupported Extension: '.tmpl')
- `.txt`: 2x Excluded (ignored directory: release)
- `.cff`: 1x Excluded (Unsupported Extension: '.cff')
- `.tsv`: 1x Excluded (Static Asset Blob without Intent: 1835 LOC)
- `.sh`: 1x Zero-Density Threshold (LOC: 232, Signals: 0)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 7.2 | 3.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 88.9 | 34.1 | 47.5 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 2.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 11.7 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 22.9 | 11.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 19.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 90.4 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 100.0 | 41.9 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 14.1 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 57.8 | 64.7 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 12131 | 1647 | 9 | `vyre-driver-cuda/tests/int4_quantized_gpu_parity.rs` |
| cleanup | 291 | 90 | 0 | `vyre-libs/tests/fixtures/go/worker_pool.go` |
| guards | 16418 | 2306 | 10 | `xtask/src/vyre_weir_release_gate.rs` |
| danger | 13587 | 1814 | 9 | `vyre-driver-cuda/tests/resident_dispatch_contracts.rs` |
| concurrency | 1789 | 489 | 1 | `vyre-driver-wgpu/tests/__split/engine_cache_adversarial_part1.rs` |
| connectivity | 28550 | 2559 | 20 | `vyre-driver-cuda/src/egraph_kernel_plan.rs` |
| io | 1447 | 343 | 0 | `vyre-lints/tests/production_cpu_fallbacks.rs` |
| crypto | 1 | 1 | 0 | `benches/competition/scripts/check_corpora.py` |
| ipc | 86 | 55 | 0 | `tools/divergence-gate.py` |
| time | 416 | 159 | 0 | `vyre-frontend-c/tests/r2_corpus_measurement.rs` |
| serialization | 217 | 83 | 0 | `vyre-lower/src/descriptor.rs` |
| regex | 310 | 88 | 0 | `scripts/check_no_raw_unwrap.py` |
| events | 360 | 121 | 0 | `vyre-driver-cuda/src/backend/resident_dispatch.rs` |
| tests | 46980 | 2355 | 32 | `vyre-driver-cuda/tests/egraph_device_image_upload.rs` |
| docs | 61053 | 2955 | 43 | `vyre-driver/src/backend/vyre_backend.rs` |
| debt | 2756 | 457 | 1 | `vyre-frontend-c/tests/r2_corpus_measurement.rs` |
| mutation | 102561 | 3305 | 62 | `xtask/src/vyre_weir_release_gate.rs` |
| dead_code | 8362 | 1375 | 7 | `vyre-libs/tests/gpu_if_expression_roundtrip.rs` |
| credential | 21 | 9 | 0 | `vyre-libs/src/scan/test_fixtures.rs` |
| threat | 23 | 11 | 0 | `vyre-libs/src/decode/base64.rs` |
| ml_ai | 4164 | 441 | 1 | `vyre-self-substrate/src/math/scientific_kernel_pipeline.rs` |
| ui | 29 | 6 | 0 | `vyre-frontend-c/tests/corpus/r2_kernel_scripts/kconfig/gconf.c` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.2**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `vyre-lints/tests/production_cpu_fallbacks.rs` (Hits: 34)
- `vyre-self-substrate/tests/organization_contracts.rs` (Hits: 34)
- `vyre-frontend-c/tests/preprocessor_include_errors.rs` (Hits: 29)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **lib.rs** (`vyre-foundation/src/lib.rs`) — 1319 inbound connections
2. **expr.rs** (`vyre-foundation/src/ir_inner/model/expr.rs`) — 862 inbound connections
3. **impl_node.rs** (`vyre-foundation/src/ir_inner/model/node/impl_node.rs`) — 704 inbound connections
4. **builder.rs** (`vyre-foundation/src/ir_inner/model/program/builder.rs`) — 702 inbound connections
5. **buffer_decl.rs** (`vyre-foundation/src/ir_inner/model/program/buffer_decl.rs`) — 659 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **lib.rs** (`vyre-driver-cuda/src/lib.rs`) — 230 outbound dependencies
2. **lib.rs** (`vyre-driver/src/lib.rs`) — 197 outbound dependencies
3. **mod.rs** (`vyre-runtime/src/megakernel/mod.rs`) — 190 outbound dependencies
4. **mod.rs** (`vyre-libs/src/parsing/c/parse/vast/mod.rs`) — 161 outbound dependencies
5. **pipeline.rs** (`vyre-frontend-c/src/pipeline.rs`) — 160 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `run_semantic_requirement_checks` **(Many-Argument Workhorses)** (@ `xtask/src/vyre_weir_release_gate.rs`) -> Impact: **998.0** | LOC: 3360
- `simplify_binop` **(Many-Argument Workhorses)** (@ `vyre-foundation/src/optimizer/passes/algebraic/const_fold/binop_identities.rs`) -> Impact: **368.9** | LOC: 617
  * *Intent:* /// Algebraic identity simplifications for binary operators. /// These rewrites are always valid and don't require literal operands - /// they fire wh...
- `fill_upload_resident_many_repeated_sequence_read_ranges_borrowed_into` **(Many-Argument Workhorses)** (@ `vyre-driver-cuda/src/backend/resident_dispatch.rs`) -> Impact: **359.0** | LOC: 475
- `reference_typed_kind` **(Many-Argument Workhorses)** (@ `vyre-libs/src/parsing/c/parse/vast/ref_typedef/typed_kind.rs`) -> Impact: **344.9** | LOC: 351
- `flush_active_macro_segment_inner` **(Many-Argument Workhorses)** (@ `vyre-libs/src/parsing/c/preprocess/gpu_pipeline/macro_expansion/flush.rs`) -> Impact: **343.0** | LOC: 574
- `dispatch_resident_async_concrete_with_ptx_key` **(Many-Argument Workhorses)** (@ `vyre-driver-cuda/src/backend/resident_dispatch.rs`) -> Impact: **303.5** | LOC: 432
- `emit_op` **(Many-Argument Workhorses)** (@ `vyre-emit-ptx/src/emitter.rs`) -> Impact: **257.5** | LOC: 470
- `dispatch_borrowed_async_with_ptx_concrete` **(Many-Argument Workhorses)** (@ `vyre-driver-cuda/src/backend/host_dispatch.rs`) -> Impact: **246.1** | LOC: 339
- `record_macro_token_provenance` **(Many-Argument Workhorses)** (@ `vyre-libs/src/parsing/c/preprocess/gpu_pipeline/token_provenance/macro_record.rs`) -> Impact: **224.7** | LOC: 256
  * *Intent:* /// Records provenance for a segment after GPU macro materialization.
- `dialog_menu` **(Many-Argument Workhorses)** (@ `vyre-frontend-c/tests/corpus/r2_kernel_scripts/kconfig/lxdialog/menubox.c`) -> Impact: **216.2** | LOC: 254
  * *Intent:* /* * Display a menu for choosing among a number of options */

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `xtask/src` | 56 | 18373.28 | 14.36% | 1.16% |
| `vyre-primitives/src/graph` | 36 | 8721.58 | 5.95% | 1.23% |
| `vyre-driver/src` | 58 | 8638.86 | 6.2% | 0.94% |
| `vyre-frontend-c/tests/corpus/r2_kernel_scripts/kconfig` | 13 | 8260.38 | 73.26% | 0.0% |
| `vyre-driver-cuda/src/backend` | 25 | 6092.16 | 7.71% | 0.0% |
| `vyre-driver-cuda/src` | 33 | 5855.9 | 4.25% | 5.3% |
| `vyre-primitives/src/math` | 43 | 5538.48 | 7.87% | 0.0% |
| `vyre-frontend-c/tests/corpus/r2_kernel_scripts` | 11 | 5353.5 | 25.79% | 0.0% |
| `vyre-driver-wgpu/tests` | 166 | 4984.4 | 1.95% | 0.0% |
| `vyre-driver-wgpu/tests/__split` | 137 | 4201.38 | 2.31% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `vyre-emit-naga/src/program/mod_tests.rs` -> **100.0%** Exposure
- `vyre-self-substrate/src/graph/adaptive_traverse/resident.rs` -> **100.0%** Exposure
- `vyre-lints/src/lib.rs` -> **99.9991%** Exposure
- `.github/workflows/conform.yml` -> **99.9984%** Exposure
- `vyre-spec/src/extension.rs` -> **99.9885%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `scripts/check_no_raw_unwrap.py` -> **100.0%** Exposure
- `scripts/check_no_under_reserve.py` -> **100.0%** Exposure
- `scripts/check_self_consumer_coverage.py` -> **100.0%** Exposure
- `tools/divergence-gate.py` -> **100.0%** Exposure
- `vyre-driver-wgpu/tests/common/c_fixture.rs` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `vyre-libs/tests/gpu_if_expression_roundtrip.rs` -> **47** Orphaned Functions | **0** Duplicates
- `vyre-primitives/tests/__split/adversarial_graph_reachability_fixpoint_chunk1.rs` -> **45** Orphaned Functions | **0** Duplicates
- `vyre-lower/src/rewrites/descriptor_const_fold/mod.rs` -> **42** Orphaned Functions | **0** Duplicates
- `vyre-primitives/tests/__split/adversarial_boolean_packing_four_russians_readiness_chunk1.rs` -> **41** Orphaned Functions | **0** Duplicates
- `vyre-libs/tests/gpu_char_constant_scan_roundtrip.rs` -> **39** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `vyre-libs/src/scan/test_fixtures.rs` -> **100.0%** Exposure
- `vyre-libs/tests/cache_key_collision.rs` -> **99.9995%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `6` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `28942` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `xtask/src/release_completion_audit.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.457)
- **Top Global Matches:** file_cluster_6: 7.457, file_cluster_8: 11.59, file_cluster_4: 14.415
- **Magnitude:** 3490.22 | **LOC:** 6411 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 0.074; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.0%), Complexity Load (formerly Cognitive Load) (28.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inspect_json_evidence` **(Many-Argument Workhorses)** (Impact: 153.7)
  * `inspect_backend_suite_semantics` **(Many-Argument Workhorses)** (Impact: 93.2)
  * `inspect_pass_family_benchmark_manifest_semantics` **(Many-Argument Workhorses)** (Impact: 89.6)
  * `inspect_release_workload_matrix_semantics` **(Many-Argument Workhorses)** (Impact: 86.4)
  * `inspect_weir_matrix_semantics` **(Many-Argument Workhorses)** (Impact: 79.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 7 instances
* *Amplified Cascading Flux:* 385 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 1236
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 703`, Structural Keywords (return/def/void/export) `structural_boundaries: 486`, Calls & Signatures With Arguments `args: 334`, Function Declarations `func_start: 87`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 466`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 304`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.074
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000418
  * `Imports (Out-Degree: 0):` serde::Deserialize, serde::Serialize, std::collections::BTreeSet, std::fs, std::io, std::io::Read, std::path::Path, std::path::PathBuf
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `xtask/src/vyre_weir_release_gate.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.471)
- **Top Global Matches:** file_cluster_6: 7.471, file_cluster_8: 11.652, file_cluster_4: 14.354
- **Magnitude:** 3383.3 | **LOC:** 6940 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.074; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.9%), Complexity Load (formerly Cognitive Load) (35.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_semantic_requirement_checks` **(Many-Argument Workhorses)** (Impact: 998.0)
  * `check_backend_suite_report` **(Many-Argument Workhorses)** (Impact: 145.0)
  * `check_workload_matrix_artifact_coverage` **(Many-Argument Workhorses)** (Impact: 93.2)
  * `check_parser_contract_evidence` **(Many-Argument Workhorses)** (Impact: 68.5)
  * `check_single_benchmark_report` **(Many-Argument Workhorses)** (Impact: 61.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 310 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 1069
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 711`, Structural Keywords (return/def/void/export) `structural_boundaries: 548`, Calls & Signatures With Arguments `args: 280`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 449`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 340`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.074
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000418
  * `Imports (Out-Degree: 0):` serde::Deserialize, std::collections::BTreeSet, std::fs, std::io, std::io::Read, std::path::Path, std::path::PathBuf
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `vyre-driver-cuda/src/backend/resident_dispatch.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.165)
- **Top Global Matches:** file_cluster_4: 6.165, file_cluster_6: 9.326, file_cluster_16: 12.588
- **Magnitude:** 1438.46 | **LOC:** 2201 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **43**; blast radius 0.162; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (100.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (53.1%), Guard Balance (formerly Safety Score) (51.9%)
- **Documentation Coverage:** 91.1765% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fill_upload_resident_many_repeated_sequence_read_ranges_borrowed_into` **(Many-Argument Workhorses)** (Impact: 359.0)
  * `dispatch_resident_async_concrete_with_ptx_key` **(Many-Argument Workhorses)** (Impact: 303.5)
  * `dispatch_resident_batch_async_concrete_with_ptx_key` **(Many-Argument Workhorses)** (Impact: 207.4)
  * `dispatch_resident_via_borrowed_into` **(Many-Argument Workhorses)** (Impact: 50.4)
  * `dispatch_resident_timed` **(Many-Argument Workhorses)** (Impact: 34.0)
    * *Intent:* /// Dispatch with CUDA-resident buffers and return ordered output readbacks.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 132
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 344`, Structural Keywords (return/def/void/export) `structural_boundaries: 479`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 50`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 4`, Test Assertions `test: 32`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.162
  * `Betweenness (structural):` 0.000235 | `Closeness (structural):` 0.06119
  * `Imports (Out-Degree: 29):` crate::backend::resident::CudaResidentBuffer, rustc_hash::FxHashMap, rustc_hash::FxHashSet, self::borrow_resident_sequence_output_slots, self::prepare_resident_sequence_fills, self::stage_resident_fill_payload, smallvec::SmallVec, std::ffi::c_void...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `vyre-frontend-c/tests/corpus/r2_kernel_scripts/asn1_compiler.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.349)
- **Top Global Matches:** file_cluster_8: 6.349, file_cluster_6: 13.681, file_cluster_4: 22.313
- **Magnitude:** 1408.12 | **LOC:** 1612 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.071; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (82.5%), Complexity Load (formerly Cognitive Load) (38.8%), Dead Code Surface (formerly Dead Code) (5.9%), Connectivity (formerly Api Exposure) (0.7%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_type` **(Many-Argument Workhorses)** (Impact: 174.5)
    * *Intent:* /* * Parse one type definition statement */
  * `render_element` **(Many-Argument Workhorses)** (Impact: 142.7)
    * *Intent:* /* * Render an element. */
  * `tokenise` **(Many-Argument Workhorses)** (Impact: 77.8)
    * *Intent:* /* * Tokenise an ASN.1 grammar */
  * `main` **(Many-Argument Workhorses)** (Impact: 43.5)
    * *Intent:* /* * */
  * `dump_element` **(Stateful Encapsulated Methods)** (Impact: 34.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 257 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 36
* *Manual Memory Allocation (weighted view):* 6
* *State Mutation (weighted view):* 782
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 246`, Structural Keywords (return/def/void/export) `structural_boundaries: 166`, Calls & Signatures With Arguments `args: 118`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 43`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 41`, State Mutation `state_mutation: 268`, Commented-Out Code `dead_code: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 7`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Immutability (const/readonly/final) `immutability_locks: 37`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.071
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` ctype.h, fcntl.h, asn1_ber_bytecode.h, stdarg.h, stdbool.h, stdint.h, stdio.h, stdlib.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `vyre-driver-cuda/src/egraph_kernel_plan.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.532)
- **Top Global Matches:** file_cluster_4: 6.532, file_cluster_6: 10.303, file_cluster_15: 12.197
- **Magnitude:** 1268.18 | **LOC:** 2930 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **35**; blast radius 0.406; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (75.6%), Guard Balance (formerly Safety Score) (48.8%)
- **Documentation Coverage:** 24.5098% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_egraph_structural_canonicalization_fixed_point_with_readback` **(Many-Argument Workhorses)** (Impact: 91.1)
    * *Intent:* /// Iterate CUDA-resident structural canonicalization with explicit control /// over the final host ...
  * `plan_cuda_egraph_signature_buckets_from_column` **(Many-Argument Workhorses)** (Impact: 74.9)
  * `plan_cuda_egraph_union_compaction` **(Many-Argument Workhorses)** (Impact: 66.7)
    * *Intent:* /// Generate the concrete PTX kernel that compares packed e-graph rows inside /// one signature buck...
  * `run_egraph_canonical_rewrite_kernel_inner` **(Many-Argument Workhorses)** (Impact: 50.7)
  * `run_egraph_structural_equivalence_kernel_inner` **(Many-Argument Workhorses)** (Impact: 48.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 141
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 313`, Structural Keywords (return/def/void/export) `structural_boundaries: 446`, Calls & Signatures With Arguments `args: 141`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 30`
* *Risk/State:* State Mutation `state_mutation: 49`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 200`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 54`, Documentation Blocks `doc: 434`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.406
  * `Betweenness (structural):` 0.000431 | `Closeness (structural):` 0.06091
  * `Imports (Out-Degree: 17):` args, ptx, tests, args::EGraphCanonicalRewriteKernelArgs, args::EGraphSignatureRefreshKernelArgs, crate::CudaResidentEGraphDeviceImage, crate::backend::CudaBackend, crate::backend::CudaResidentBuffer...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `vyre-frontend-c/tests/corpus/r2_kernel_scripts/kconfig/symbol.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.373)
- **Top Global Matches:** file_cluster_6: 7.373, file_cluster_8: 10.374, file_cluster_4: 14.976
- **Magnitude:** 1268.04 | **LOC:** 1349 | **CtrlFlow:** 32.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **9**; blast radius 0.293; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (86.2%), Guard Balance (formerly Safety Score) (75.1%), Connectivity (formerly Api Exposure) (5.8%)
- **Documentation Coverage:** 92.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sym_calc_value` **(Compute Cores)** (Impact: 58.6)
  * `sym_string_valid` **(Compute Cores)** (Impact: 48.9)
  * `sym_set_string_value` **(Compute Cores)** (Impact: 40.5)
  * `sym_get_string_default` **(Compute Cores)** (Impact: 38.9)
    * *Intent:* /* * Find the default value associated to a symbol. * For tristate symbol handle the modules=n case ...
  * `sym_string_within_range` **(Compute Cores)** (Impact: 38.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 194 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 585
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 295`, Structural Keywords (return/def/void/export) `structural_boundaries: 335`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 68`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 197`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 28`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 26`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.293
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001626
  * `Imports (Out-Degree: 3):` ctype.h, hash.h, internal.h, lkc.h, regex.h, stdlib.h, string.h, types.h...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `vyre-frontend-c/tests/corpus/r2_kernel_scripts/kconfig/expr.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.02)
- **Top Global Matches:** file_cluster_8: 6.02, file_cluster_6: 15.973, file_cluster_3: 21.032
- **Magnitude:** 1221.9 | **LOC:** 1181 | **CtrlFlow:** 46.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 0.232; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (92.0%), Guard Balance (formerly Safety Score) (68.3%), Connectivity (formerly Api Exposure) (29.8%), Dead Code Surface (formerly Dead Code) (5.1%)
- **Documentation Coverage:** 90.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expr_join_and` **(Compute Cores)** (Impact: 144.9)
  * `expr_join_or` **(Compute Cores)** (Impact: 86.3)
    * *Intent:* /* * e1 || e2 -> ? */
  * `expr_print` **(Many-Argument Workhorses)** (Impact: 69.0)
  * `expr_transform` **(Compute Cores)** (Impact: 68.2)
    * *Intent:* * !(A<=B) -> A>B * !(A>=B) -> A<B * !(A<B) -> A>=B * !(A>B) -> A<=B * !(A || B) -> !A && !B * !(A &&...
  * `expr_trans_compare` **(Compute Cores)** (Impact: 65.2)
    * *Intent:* /* * Inserts explicit comparisons of type 'type' to symbol 'sym' into the * expression 'e'. * * Exam...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 116 instances
* *State Mutation (weighted view):* 351
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 312`, Structural Keywords (return/def/void/export) `structural_boundaries: 282`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 119`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.232
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001034
  * `Imports (Out-Degree: 2):` ctype.h, errno.h, hash.h, internal.h, lkc.h, stdio.h, stdlib.h, string.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `vyre-frontend-c/tests/corpus/r2_kernel_scripts/unifdef.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.651)
- **Top Global Matches:** file_cluster_4: 6.651, file_cluster_16: 7.853, file_cluster_15: 10.236
- **Magnitude:** 1150.2 | **LOC:** 1226 | **CtrlFlow:** 28.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.071; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (79.1%), Complexity Load (formerly Cognitive Load) (47.5%), Connectivity (formerly Api Exposure) (0.3%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `skipcomment` **(Compute Cores)** (Impact: 91.7)
    * *Intent:* /* * Skip over comments, strings, and character literals and stop at the * next character position t...
  * `main` **(Many-Argument Workhorses)** (Impact: 85.8)
    * *Intent:* /* * The main program. */
  * `eval_unary` **(Many-Argument Workhorses)** (Impact: 70.2)
    * *Intent:* /* * Function for evaluating the innermost parts of expressions, * viz. !expr (expr) number defined(...
  * `parseline` **(I/O & Config Routines)** (Impact: 52.1)
    * *Intent:* /* * Parse a line and determine its type. We keep the preprocessor line * parser state between calls...
  * `addsym` **(Stateful Encapsulated Methods)** (Impact: 23.6)
    * *Intent:* /* * Add a symbol to the symbol table. */
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 194 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 8
* *State Mutation (weighted view):* 585
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 236`, Structural Keywords (return/def/void/export) `structural_boundaries: 253`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 197`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 7`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 59`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.071
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` ctype.h, err.h, errno.h, stdarg.h, stdbool.h, stdio.h, stdlib.h, string.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `vyre-frontend-c/tests/corpus/r2_kernel_scripts/kconfig/nconf.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.692)
- **Top Global Matches:** file_cluster_4: 5.692, file_cluster_6: 8.742, file_cluster_16: 11.371
- **Magnitude:** 928.34 | **LOC:** 1558 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.071; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (86.4%), Guard Balance (formerly Safety Score) (63.2%), Connectivity (formerly Api Exposure) (1.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `selected_conf` **(Many-Argument Workhorses)** (Impact: 118.7)
  * `build_conf` **(Compute Cores)** (Impact: 83.5)
  * `conf_choice` **(Compute Cores)** (Impact: 68.1)
  * `do_match` **(Many-Argument Workhorses)** (Impact: 40.3)
    * *Intent:* /* Return 0 means I have handled the key. In such a case, ans should hold the * item to center, or -...
  * `main` **(Many-Argument Workhorses)** (Impact: 23.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 117 instances
* *State Mutation (weighted view):* 384
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 223`, Structural Keywords (return/def/void/export) `structural_boundaries: 252`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* State Mutation `state_mutation: 150`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Immutability (const/readonly/final) `immutability_locks: 17`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.071
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` ctype.h, list.h, lkc.h, mnconf-common.h, nconf.h, stdlib.h, string.h, strings.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `vyre-frontend-c/tests/corpus/r2_kernel_scripts/sorttable.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.037)
- **Top Global Matches:** file_cluster_4: 9.037, file_cluster_12: 9.741, file_cluster_7: 11.029
- **Magnitude:** 896.68 | **LOC:** 1415 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.071; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (72.4%), Complexity Load (formerly Cognitive Load) (46.5%), Concurrency Surface (formerly Concurrency) (13.4%), Connectivity (formerly Api Exposure) (0.5%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_sort` **(Many-Argument Workhorses)** (Impact: 87.6)
  * `do_file` **(Many-Argument Workhorses)** (Impact: 66.4)
  * `fill_relocs` **(Many-Argument Workhorses)** (Impact: 27.3)
    * *Intent:* /* Fill the array with the content of the relocs */
  * `sort_mcount_loc` **(Type Conversions)** (Impact: 26.1)
    * *Intent:* /* Sort the addresses stored between __start_mcount_loc to __stop_mcount_loc in vmlinux */
  * `replace_relocs` **(Many-Argument Workhorses)** (Impact: 22.0)
    * *Intent:* /* Put the sorted vals back into the relocation elements */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 143 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 432
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 148`, Structural Keywords (return/def/void/export) `structural_boundaries: 230`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 46`, State Mutation `state_mutation: 146`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Immutability (const/readonly/final) `immutability_locks: 55`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.071
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` orc_types.h, elf.h, errno.h, fcntl.h, getopt.h, pthread.h, stdbool.h, stdio.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `xtask/src/release_benchmarks.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.239)
- **Top Global Matches:** file_cluster_4: 8.239, file_cluster_6: 8.383, file_cluster_9: 15.042
- **Magnitude:** 886.06 | **LOC:** 2236 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 0.074; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.1%), Complexity Load (formerly Cognitive Load) (17.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inspect_backend_suite_artifact` **(Many-Argument Workhorses)** (Impact: 95.4)
  * `inspect_optimization_benchmark_artifact` **(Many-Argument Workhorses)** (Impact: 70.2)
  * `write_cpu_100x_proof` **(Many-Argument Workhorses)** (Impact: 53.2)
  * `run` **(Compute Cores)** (Impact: 48.9)
  * `benchmark_artifact_is_reusable` **(Many-Argument Workhorses)** (Impact: 37.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 10 instances
* *Amplified Cascading Flux:* 91 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 9
* *State Mutation (weighted view):* 297
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 196`, Structural Keywords (return/def/void/export) `structural_boundaries: 362`, Calls & Signatures With Arguments `args: 143`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 19`, State Mutation `state_mutation: 115`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.074
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000418
  * `Imports (Out-Degree: 0):` serde::Deserialize, serde::Serialize, serde_json::Value, serde_json::json, std::fs, std::io::Read, std::path::Path, std::path::PathBuf...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `vyre-frontend-c/tests/corpus/r2_kernel_scripts/kconfig/confdata.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.836)
- **Top Global Matches:** file_cluster_4: 5.836, file_cluster_6: 7.743, file_cluster_16: 12.921
- **Magnitude:** 866.8 | **LOC:** 1144 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **17**; blast radius 0.201; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (86.3%), Guard Balance (formerly Safety Score) (70.4%), Connectivity (formerly Api Exposure) (2.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `conf_read_simple` **(Many-Argument Workhorses)** (Impact: 72.5)
  * `conf_set_sym_val` **(Many-Argument Workhorses)** (Impact: 47.8)
  * `conf_write` **(Compute Cores)** (Impact: 46.7)
  * `print_symbol_for_c` **(Stateful Encapsulated Methods)** (Impact: 28.0)
  * `conf_touch_deps` **(I/O & Config Routines)** (Impact: 27.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 127 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 387
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 192`, Structural Keywords (return/def/void/export) `structural_boundaries: 207`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 133`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 14`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Immutability (const/readonly/final) `immutability_locks: 43`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.201
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001264
  * `Imports (Out-Degree: 4):` ctype.h, errno.h, fcntl.h, internal.h, limits.h, lkc.h, stdarg.h, stdbool.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `xtask/src/c_parser_bench.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.702)
- **Top Global Matches:** file_cluster_4: 6.702, file_cluster_6: 10.735, file_cluster_15: 12.111
- **Magnitude:** 861.78 | **LOC:** 1933 | **CtrlFlow:** 12.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **25**; blast radius 0.074; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (86.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.5%), Connectivity (formerly Api Exposure) (35.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `is_release_evidence_valid` **(Many-Argument Workhorses)** (Impact: 137.8)
  * `run_inner` **(Compute Cores)** (Impact: 79.7)
  * `parse_args` **(Compute Cores)** (Impact: 59.6)
  * `run_vyre_parser_file_range` **(Many-Argument Workhorses)** (Impact: 34.2)
  * `inspect_vyrecob2_sections` **(Type Conversions)** (Impact: 32.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 62 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 198
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 184`, Structural Keywords (return/def/void/export) `structural_boundaries: 278`, Calls & Signatures With Arguments `args: 104`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 74`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 12`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 1`, Test Assertions `test: 33`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.074
  * `Betweenness (structural):` 8e-05 | `Closeness (structural):` 0.000418
  * `Imports (Out-Degree: 9):` self::BenchOrder, self::SourceFile, self::is_release_evidence_valid, self::parse_args, self::parser_bench_source_text, self::repro_command, serde::Serialize, std::fs...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `vyre-primitives/src/graph/exploded.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.711)
- **Top Global Matches:** file_cluster_12: 7.711, file_cluster_15: 8.263, file_cluster_4: 8.972
- **Magnitude:** 850.08 | **LOC:** 2317 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **13**; blast radius 0.816; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (99.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (77.6%), Mutation Surface (formerly State Flux) (55.6%)
- **Documentation Coverage:** 36.3636% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `try_build_cpu_reference_into` **(Many-Argument Workhorses)** (Impact: 156.8)
    * *Intent:* /// Fallible CPU-reference CSR builder into caller-owned output and scratch. /// /// Validation happ...
  * `build_ifds_csr_program` **(Many-Argument Workhorses)** (Impact: 42.5)
    * *Intent:* /// Build a GPU Program that emits the exploded-supergraph CSR. /// /// This is a deterministic sing...
  * `validate_ifds_csr_inputs` **(Many-Argument Workhorses)** (Impact: 39.5)
    * *Intent:* /// Validate the full IFDS CSR dispatch contract from caller-owned rule slices. /// /// Returns the ...
  * `validate_ifds_csr_readback` **(Many-Argument Workhorses)** (Impact: 29.9)
    * *Intent:* /// Validate CSR data returned by an exploded IFDS backend. /// /// # Errors /// /// Returns an acti...
  * `validate_ifds_csr_layout` **(Many-Argument Workhorses)** (Impact: 26.8)
    * *Intent:* /// Validate dimensions/counts and return the exact dispatch buffer layout.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 41 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 143
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 132`, Structural Keywords (return/def/void/export) `structural_boundaries: 283`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 61`
* *Architecture:* Public / Exported Surface `api: 137`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 254`, Test Assertions `test: 116`, Immutability (const/readonly/final) `immutability_locks: 32`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.816
  * `Betweenness (structural):` 0.011007 | `Closeness (structural):` 0.095365
  * `Imports (Out-Degree: 10):` tests, self::*, std::sync::Arc, vyre_foundation::ir::BinOp, vyre_foundation::ir::BufferAccess, vyre_foundation::ir::BufferDecl, vyre_foundation::ir::DataType, vyre_foundation::ir::Expr...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `vyre-bench/src/cases/release_workloads.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.434)
- **Top Global Matches:** file_cluster_15: 7.434, file_cluster_0: 7.533, file_cluster_16: 8.715
- **Magnitude:** 825.6 | **LOC:** 2595 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **22**; blast radius 0.179; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (100.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (53.4%), Guard Balance (formerly Safety Score) (53.4%)
- **Documentation Coverage:** 89.7436% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `release_benchmark_csr_forward_baseline` **(Many-Argument Workhorses)** (Impact: 31.7)
  * `callgraph_witness_digest` **(Many-Argument Workhorses)** (Impact: 31.2)
  * `run` **(Many-Argument Workhorses)** (Impact: 26.7)
  * `run` **(Many-Argument Workhorses)** (Impact: 16.1)
  * `run_string_bitmap_scatter` **(Many-Argument Workhorses)** (Impact: 15.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 175
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 155`, Structural Keywords (return/def/void/export) `structural_boundaries: 254`, Calls & Signatures With Arguments `args: 127`, Function Declarations `func_start: 110`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 73`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 21`, Test Assertions `test: 4`, Immutability (const/readonly/final) `immutability_locks: 43`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.179
  * `Betweenness (structural):` 0.000105 | `Closeness (structural):` 0.000968
  * `Imports (Out-Degree: 11):` crate::api::case::BenchCase, crate::api::case::BenchContext, crate::api::case::BenchError, crate::api::case::BenchId, crate::api::case::BenchLayer, crate::api::case::BenchMetadata, crate::api::case::BenchRequirements, crate::api::case::BenchRun...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `vyre-lower/src/lower.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.314)
- **Top Global Matches:** file_cluster_12: 7.314, file_cluster_4: 9.254, file_cluster_5: 9.35
- **Magnitude:** 800.38 | **LOC:** 1928 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **31**; blast radius 0.245; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (92.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.0%), Connectivity (formerly Api Exposure) (49.8%)
- **Documentation Coverage:** 80.2469% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lower_node` **(Many-Argument Workhorses)** (Impact: 124.3)
  * `lower_expr` **(Many-Argument Workhorses)** (Impact: 78.6)
  * `walk` **(Many-Argument Workhorses)** (Impact: 35.5)
  * `collect_carrier_names` **(Many-Argument Workhorses)** (Impact: 28.8)
    * *Intent:* /// 1. Appears on the left of an `Assign` somewhere inside the body /// (including nested If/Block/R...
  * `lower_child_node` **(Many-Argument Workhorses)** (Impact: 26.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 59 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 201
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 159`, Structural Keywords (return/def/void/export) `structural_boundaries: 273`, Calls & Signatures With Arguments `args: 107`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 36`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 83`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 70`, Test Assertions `test: 62`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.245
  * `Betweenness (structural):` 0.000466 | `Closeness (structural):` 0.063187
  * `Imports (Out-Degree: 13):` scope, crate::descriptor::BindingLayout, crate::descriptor::BindingSlot, crate::descriptor::BindingVisibility, crate::descriptor::Dispatch, crate::descriptor::KernelBody, crate::descriptor::KernelDescriptor, crate::descriptor::KernelOp...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `conform/vyre-conform-runner/src/main.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.72)
- **Top Global Matches:** file_cluster_4: 7.72, file_cluster_0: 10.517, file_cluster_15: 10.973
- **Magnitude:** 765.6 | **LOC:** 1952 | **CtrlFlow:** 13.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **25**; blast radius 0.071; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (100.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (70.2%), Guard Balance (formerly Safety Score) (51.3%)
- **Documentation Coverage:** 97.8723% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `merge_certificates` **(Compute Cores)** (Impact: 53.7)
  * `read_and_verify_shard` **(Compute Cores)** (Impact: 50.2)
  * `prove` **(Compute Cores)** (Impact: 30.9)
  * `compare_backend_against_reference` **(Many-Argument Workhorses)** (Impact: 23.8)
  * `backend_dispatch_inputs_with_plan_into` **(Many-Argument Workhorses)** (Impact: 22.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 8 instances
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 45 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 38
* *State Mutation (weighted view):* 148
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 229`, Structural Keywords (return/def/void/export) `structural_boundaries: 392`, Calls & Signatures With Arguments `args: 147`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 58`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.071
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 19):` ed25519_dalek::Signature, ed25519_dalek::Signer, ed25519_dalek::SigningKey, ed25519_dalek::Verifier, ed25519_dalek::VerifyingKey, rand_core::RngCore, serde::Serialize, std::collections::BTreeMap...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `vyre-frontend-c/tests/corpus/r2_kernel_scripts/mod/file2alias.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.91)
- **Top Global Matches:** file_cluster_12: 6.91, file_cluster_7: 8.349, file_cluster_16: 8.509
- **Magnitude:** 756.06 | **LOC:** 1522 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.071; role: Isolated/Orphan
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (76.5%), Guard Balance (formerly Safety Score) (68.4%), Connectivity (formerly Api Exposure) (0.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_usb_entry` **(Many-Argument Workhorses)** (Impact: 37.2)
    * *Intent:* /* USB is special because the bcdDevice can be matched against a numeric range */ /* Looks like "usb...
  * `do_usb_entry_multi` **(Many-Argument Workhorses)** (Impact: 27.4)
  * `handle_moddevtable` **(Many-Argument Workhorses)** (Impact: 24.8)
    * *Intent:* /* Create MODULE_ALIAS() statements. * At this time, we cannot write the actual output C source yet,...
  * `do_pci_entry` **(Many-Argument Workhorses)** (Impact: 21.7)
    * *Intent:* /* Looks like: pci:vNdNsvNsdNbcNscNiN or <prefix>_pci:vNdNsvNsdNbcNscNiN. */
  * `do_input_entry` **(Many-Argument Workhorses)** (Impact: 20.1)
    * *Intent:* /* input:b0v0p0e0-eXkXrXaXmXlXsXfXwX where X is comma-separated %02X. */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 104 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 317
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 299`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, State Mutation `state_mutation: 109`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 15`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.071
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` mod_devicetable.h, ctype.h, devicetable-offsets.h, inttypes.h, list.h, modpost.h, stdarg.h, stdbool.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `vyre-frontend-c/tests/corpus/r2_kernel_scripts/kconfig/gconf.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.234)
- **Top Global Matches:** file_cluster_4: 6.234, file_cluster_16: 7.009, file_cluster_15: 9.614
- **Magnitude:** 747.5 | **LOC:** 1336 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.071; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (82.7%), Guard Balance (formerly Safety Score) (64.7%), Dead Code Surface (formerly Dead Code) (5.1%), Connectivity (formerly Api Exposure) (0.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_node` **(Many-Argument Workhorses)** (Impact: 62.9)
  * `on_treeview2_button_press_event` **(Many-Argument Workhorses)** (Impact: 34.5)
    * *Intent:* /* User click: update choice (full) or goes down (single) */
  * `change_sym_value` **(C Struct Operations)** (Impact: 29.3)
    * *Intent:* /* Change the value of a symbol and update the tree */
  * `main` **(Compute Cores)** (Impact: 25.1)
    * *Intent:* /* Main */
  * `on_treeview2_key_press_event` **(C Struct Operations)** (Impact: 23.9)
    * *Intent:* /* Key pressed: update choice */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 83 instances
* *State Mutation (weighted view):* 311
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 127`, Structural Keywords (return/def/void/export) `structural_boundaries: 126`, Calls & Signatures With Arguments `args: 126`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 145`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 9`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.071
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` gtk.h, images.h, lkc.h, stdio.h, stdlib.h, string.h, strings.h, time.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `vyre-frontend-c/tests/corpus/r2_kernel_scripts/kconfig/menu.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.015)
- **Top Global Matches:** file_cluster_4: 5.015, file_cluster_6: 10.0, file_cluster_16: 10.749
- **Magnitude:** 738.84 | **LOC:** 865 | **CtrlFlow:** 26.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **8**; blast radius 0.161; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (77.2%), Guard Balance (formerly Safety Score) (75.9%), Connectivity (formerly Api Exposure) (6.0%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_menu_finalize` **(Many-Argument Workhorses)** (Impact: 64.2)
  * `sym_check_prop` **(Compute Cores)** (Impact: 45.5)
  * `get_prompt_str` **(Many-Argument Workhorses)** (Impact: 30.9)
  * `menu_dump` **(I/O & Config Routines)** (Impact: 27.5)
    * *Intent:* /** * menu_dump - dump all menu entries in a tree-like format */
  * `get_symbol_str` **(C Struct Operations)** (Impact: 22.6)
    * *Intent:* /* * head is optional and may be NULL */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 114 instances
* *State Mutation (weighted view):* 358
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 134`, Structural Keywords (return/def/void/export) `structural_boundaries: 181`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 40`
* *Risk/State:* State Mutation `state_mutation: 130`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.161
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001138
  * `Imports (Out-Degree: 4):` ctype.h, internal.h, list.h, lkc.h, stdarg.h, stdlib.h, string.h, xalloc.h
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `xtask/src/lego_audit.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.001)
- **Top Global Matches:** file_cluster_4: 6.001, file_cluster_6: 10.903, file_cluster_9: 11.302
- **Magnitude:** 714.76 | **LOC:** 1352 | **CtrlFlow:** 19.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 0.137; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.5%), Connectivity (formerly Api Exposure) (23.5%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_1_no_reinvention` **(Compute Cores)** (Impact: 42.9)
    * *Intent:* /// Check 1: flag pairs of ops with near-identical fingerprints whose /// Region chains don't indica...
  * `check_10_operand_shape_duplicate` **(Compute Cores)** (Impact: 35.3)
  * `check_4_cross_dialect_reachthrough` **(I/O & Config Routines)** (Impact: 32.4)
    * *Intent:* /// path reaching into `vyre_libs::<other_dialect>::...` or /// `crate::<other_dialect>::...` across...
  * `walk` **(Many-Argument Workhorses)** (Impact: 26.4)
  * `check_9_name_stem_collision` **(Compute Cores)** (Impact: 20.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 66 instances
* *State Mutation (weighted view):* 249
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 214`, Structural Keywords (return/def/void/export) `structural_boundaries: 170`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 117`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 15`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 87`, Test Assertions `test: 7`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 5.7e-05 | `Closeness (structural):` 0.000619
  * `Imports (Out-Degree: 3):` self::*, std::collections::BTreeMap, std::collections::BTreeSet, std::collections::HashMap, std::io, std::io::Read, std::process, syn::spanned::Spanned...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `vyre-frontend-c/tests/corpus/r2_kernel_scripts/kconfig/conf.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.787)
- **Top Global Matches:** file_cluster_8: 6.787, file_cluster_6: 17.259, file_cluster_3: 20.0
- **Magnitude:** 705.68 | **LOC:** 870 | **CtrlFlow:** 31.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.071; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (84.3%), Guard Balance (formerly Safety Score) (71.4%), Dead Code Surface (formerly Dead Code) (5.2%), Connectivity (formerly Api Exposure) (0.4%)
- **Documentation Coverage:** 94.7368% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Many-Argument Workhorses)** (Impact: 152.5)
  * `conf_set_all_new_symbols` **(Compute Cores)** (Impact: 53.2)
  * `conf_sym` **(Compute Cores)** (Impact: 45.7)
  * `conf_choice` **(Compute Cores)** (Impact: 42.4)
  * `conf` **(Compute Cores)** (Impact: 31.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 89 instances
* *State Mutation (weighted view):* 268
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 205`, Structural Keywords (return/def/void/export) `structural_boundaries: 143`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 10`, State Mutation `state_mutation: 90`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 3`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.071
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` ctype.h, errno.h, getopt.h, internal.h, limits.h, lkc.h, stdio.h, stdlib.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `vyre-frontend-c/tests/corpus/r2_kernel_scripts/kconfig/nconf.gui.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.621)
- **Top Global Matches:** file_cluster_8: 6.621, file_cluster_6: 11.307, file_cluster_4: 19.735
- **Magnitude:** 668.48 | **LOC:** 653 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 0.148; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (78.8%), Guard Balance (formerly Safety Score) (75.1%), Connectivity (formerly Api Exposure) (6.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dialog_inputbox` **(Many-Argument Workhorses)** (Impact: 120.3)
  * `show_scroll_win_ext` **(Many-Argument Workhorses)** (Impact: 111.4)
    * *Intent:* /* layman's scrollable window... */
  * `btn_dialog` **(Many-Argument Workhorses)** (Impact: 64.3)
    * *Intent:* /* get the message, and buttons. * each button must be a char* * return the selected button * * this...
  * `get_line` **(Compute Cores)** (Impact: 9.3)
  * `get_line_no` **(Compute Cores)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 97 instances
* *State Mutation (weighted view):* 312
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 101`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 118`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.148
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000697
  * `Imports (Out-Degree: 0):` lkc.h, nconf.h, xalloc.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `vyre-driver-wgpu/src/backend_impl.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.968)
- **Top Global Matches:** file_cluster_0: 6.968, file_cluster_15: 7.63, file_cluster_16: 7.881
- **Magnitude:** 659.86 | **LOC:** 1354 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **81** in-repo importer(s); it depends on **18**; blast radius 0.971; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (100.0%), Mutation Surface (formerly State Flux) (89.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (60.3%)
- **Documentation Coverage:** 71.8121% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dispatch_with_device_buffers` **(Many-Argument Workhorses)** (Impact: 29.9)
  * `dispatch_borrowed_batch_into` **(Many-Argument Workhorses)** (Impact: 29.1)
    * *Intent:* /// Dispatch a borrowed batch and write each job's outputs into caller-owned per-job output buffers.
  * `dispatch_borrowed_batch` **(Compute Cores)** (Impact: 23.4)
    * *Intent:* /// Dispatch a batch of borrowed `(Program, inputs, config)` triples.
  * `record_borrowed_batch_job` **(Many-Argument Workhorses)** (Impact: 19.5)
  * `dispatch_borrowed_into` **(Many-Argument Workhorses)** (Impact: 18.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 141
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 174`, Calls & Signatures With Arguments `args: 106`, Function Declarations `func_start: 82`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 51`
* *Architecture:* Public / Exported Surface `api: 67`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 29`, Test Assertions `test: 13`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.971
  * `Betweenness (structural):` 0.004408 | `Closeness (structural):` 0.032687
  * `Imports (Out-Degree: 33):` crate::AdapterRecoveryTarget, crate::DispatchArena, crate::WgpuBackend, crate::staging_reserve::reserve_backend_vec, crate::staging_reserve::reserve_smallvec, crate::staging_reserve::reserve_vec, self::borrowed_slices_from_owned_inputs, self::empty_batch_result_slots...
  * `Imported By (In-Degree: 81):` (Excluded from Brief to save tokens)

### `vyre-primitives/src/graph/dominator_tree.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.404)
- **Top Global Matches:** file_cluster_4: 8.404, file_cluster_12: 8.72, file_cluster_5: 9.896
- **Magnitude:** 639.02 | **LOC:** 1306 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **9**; blast radius 0.288; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.5%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.8%), Guard Balance (formerly Safety Score) (54.8%)
- **Documentation Coverage:** 64.8649% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `try_lengauer_tarjan_idoms_into` **(Many-Argument Workhorses)** (Impact: 112.0)
    * *Intent:* /// Fallible Lengauer-Tarjan exact immediate dominators using caller-owned output and scratch.
  * `cooper_harvey_kennedy_idoms` **(Many-Argument Workhorses)** (Impact: 86.5)
    * *Intent:* /// Cooper–Harvey–Kennedy iterative immediate dominators (bitset formulation). /// /// Implements th...
  * `validate_dominator_tree_inputs` **(Many-Argument Workhorses)** (Impact: 38.8)
    * *Intent:* /// Validate dominator-tree CSR inputs. /// /// # Errors /// /// Returns [`DominatorTreeError`] when...
  * `try_compress_with_stack` **(Many-Argument Workhorses)** (Impact: 26.6)
  * `try_idoms_to_dominator_sets` **(Type Conversions)** (Impact: 17.1)
    * *Intent:* /// Fallible conversion of an idom array to per-node dominator sets (sorted).
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 58 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 177
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 123`, Structural Keywords (return/def/void/export) `structural_boundaries: 192`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 61`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 44`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 95`, Test Assertions `test: 76`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.288
  * `Betweenness (structural):` 0.000159 | `Closeness (structural):` 0.07061
  * `Imports (Out-Degree: 7):` self::*, std::sync::Arc, vyre_foundation::ir::BufferAccess, vyre_foundation::ir::BufferDecl, vyre_foundation::ir::DataType, vyre_foundation::ir::Expr, vyre_foundation::ir::Node, vyre_foundation::ir::Program...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `vyre-bench/src/cases/megakernel_condition.rs` (RUST) | Magnitude: 168.26 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 427), Structural Keywords (return/def/void/export) (structural_boundaries: 98), Variable Declarations (core_var_decl: 62), snake_case Names (design_snake_case: 62)
- `vyre-foundation/src/serial/text.rs` (RUST) | Magnitude: 120.66 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 209), Documentation Blocks (doc: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Branches & Conditionals (branch: 25)
- `vyre-foundation/src/serial/wire/tags/op_tag_decode.rs` (RUST) | Magnitude: 39.32 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 125), Calls & Signatures With Arguments (args: 18), Public / Exported Surface (api: 12), Function Declarations (func_start: 10)
- `vyre-self-substrate/src/hardware/dispatch_program_cache.rs` (RUST) | Magnitude: 61.82 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 148), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Calls & Signatures With Arguments (args: 30), Test Assertions (test: 27)
- `vyre-macros/tests/generated_metadata_matrix.rs` (RUST) | Magnitude: 39.96 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 197), Variable Declarations (core_var_decl: 43), snake_case Names (design_snake_case: 40), Test Assertions (test: 25)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `vyre-spec/src/data_type/layout.rs` (RUST) | Magnitude: 60.52 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 197), Documentation Blocks (doc: 38), Calls & Signatures With Arguments (args: 25), Branches & Conditionals (branch: 19)
- `vyre-foundation/src/optimizer/dsl.rs` (RUST) | Magnitude: 15.3 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 28), Space Indentation (indent_spaces: 12), Branches & Conditionals (branch: 6), Calls & Signatures With Arguments (args: 1)
- `vyre-libs/src/nn/quant/int6.rs` (RUST) | Magnitude: 11.32 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 81), Calls & Signatures With Arguments (args: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Closures & Lambdas (closures: 12)
- `vyre-primitives/src/parsing/core_delimiter_match.rs` (RUST) | Magnitude: 8.72 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), Documentation Blocks (doc: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 4)
- `vyre-foundation/src/optimizer/passes/memory/const_buffer_fold.rs` (RUST) | Magnitude: 42.16 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 263), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Calls & Signatures With Arguments (args: 16), Comprehensions & Collection Pipelines (comprehensions: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `vyre-lower/tests/dataflow_loop_rewrites.rs` (RUST) | Magnitude: 26.12 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 297), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Calls & Signatures With Arguments (args: 11), Function Declarations (func_start: 9)
- `vyre-driver-wgpu/tests/c_ast_string_init_e2e.rs` (RUST) | Magnitude: 42.76 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 238), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Test Assertions (test: 26), Variable Declarations (core_var_decl: 20)
- `vyre-frontend-c/src/megakernel_workspace/nodes.rs` (RUST) | Magnitude: 45.78 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 297), Documentation Blocks (doc: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 9)
- `vyre-libs/src/parsing/python/lex.rs` (RUST) | Magnitude: 81.04 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 540), Variable Declarations (core_var_decl: 39), snake_case Names (design_snake_case: 39), Documentation Blocks (doc: 33)
- `vyre-driver-wgpu/tests/__split/gemini_c_ast_contracts_chunk1.rs` (RUST) | Magnitude: 50.54 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 261), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Variable Declarations (core_var_decl: 33), snake_case Names (design_snake_case: 33)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `vyre-driver/src/launch.rs` (RUST) | Magnitude: 336.02 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 674), Structural Keywords (return/def/void/export) (structural_boundaries: 122), Calls & Signatures With Arguments (args: 70), Variable Declarations (core_var_decl: 66)
- `vyre-libs/src/math/broadcast/broadcast.rs` (RUST) | Magnitude: 13.44 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9)
- `vyre-libs/src/parsing/c/preprocess/gpu_pipeline/driver/active_segments.rs` (RUST) | Magnitude: 24.4 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Test Assertions (test: 5), Variable Declarations (core_var_decl: 5)
- `vyre-libs/src/security/flows_to.rs` (RUST) | Magnitude: 34.94 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 141), Documentation Blocks (doc: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Calls & Signatures With Arguments (args: 23)
- `vyre-driver-wgpu/tests/c_elf_object_writer_contract.rs` (RUST) | Magnitude: 7.38 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Test Assertions (test: 14), Variable Declarations (core_var_decl: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `vyre-self-substrate/src/math/fmm_polyhedral_compress.rs` (RUST) | Magnitude: 332.7 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 584), Structural Keywords (return/def/void/export) (structural_boundaries: 193), Documentation Blocks (doc: 116), Variable Declarations (core_var_decl: 89)
- `vyre-lower/src/rewrites/tail_mask.rs` (RUST) | Magnitude: 74.02 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 186), Structural Keywords (return/def/void/export) (structural_boundaries: 55), Variable Declarations (core_var_decl: 31), snake_case Names (design_snake_case: 30)
- `vyre-spec/tests/generated_surface_matrix.rs` (RUST) | Magnitude: 70.68 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 232), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Test Assertions (test: 34), Variable Declarations (core_var_decl: 28)
- `conform/vyre-conform-generate/src/minimizer.rs` (RUST) | Magnitude: 30.14 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Documentation Blocks (doc: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Variable Declarations (core_var_decl: 10)
- `vyre-libs/src/intern/perfect_hash.rs` (RUST) | Magnitude: 207.36 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 350), Structural Keywords (return/def/void/export) (structural_boundaries: 102), Variable Declarations (core_var_decl: 67), snake_case Names (design_snake_case: 66)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `vyre-driver/src/pipeline/cache.rs` (RUST) | Magnitude: 222.82 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 416), Documentation Blocks (doc: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 85), Variable Declarations (core_var_decl: 45)
- `vyre-foundation/src/lower/subgroup_lowering.rs` (RUST) | Magnitude: 128.58 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 355), Structural Keywords (return/def/void/export) (structural_boundaries: 67), Branches & Conditionals (branch: 44), Variable Declarations (core_var_decl: 41)
- `vyre-frontend-c/tests/corpus/r2_kernel_scripts/gendwarfksyms/die.c` (C) | Magnitude: 107.1 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 81), Pointers & Addressing (pointers: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 48), State Mutation (state_mutation: 24)
- `xtask/src/catalog.rs` (RUST) | Magnitude: 116.7 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 213), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Branches & Conditionals (branch: 31), Variable Declarations (core_var_decl: 31)
- `vyre-primitives/tests/sweep_graph_csr_bidirectional_oracle_matrix.rs` (RUST) | Magnitude: 87.4 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 110), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Variable Declarations (core_var_decl: 32), snake_case Names (design_snake_case: 31)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `vyre-driver-cuda/src/codegen/descriptor_gate.rs` (RUST) | Magnitude: 81.7 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 196), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Variable Declarations (core_var_decl: 32), snake_case Names (design_snake_case: 32)
- `xtask/src/quick_cache/nibble.rs` (RUST) | Magnitude: 2.82 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Explicit Casts & Conversions (explicit_casts: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `vyre-frontend-c/src/pipeline/semantic_features.rs` (RUST) | Magnitude: 8.58 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Public / Exported Surface (api: 5), Private Scope (private/static/_name) (encapsulation: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `vyre-libs/src/parsing/c/preprocess/expansion/objlike.rs` (RUST) | Magnitude: 5.78 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Imports & Includes (import: 2), Variable Declarations (core_var_decl: 2)
- `vyre-frontend-c/src/api/raw_syntax/lexer_stage.rs` (RUST) | Magnitude: 34.42 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Branches & Conditionals (branch: 6), State Mutation (state_mutation: 5), Calls & Signatures With Arguments (args: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `vyre-libs/src/math/linalg/matmul_tiled/mod.rs` (RUST) | Magnitude: 15.68 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 1), Imports & Includes (import: 1)
- `vyre-bench/src/api/mod.rs` (RUST) | Magnitude: 28.26 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Public / Exported Surface (api: 13), Imports & Includes (import: 6)
- `vyre-libs/src/parsing/c/parse/mod.rs` (RUST) | Magnitude: 20.16 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Documentation Blocks (doc: 7), Public / Exported Surface (api: 6)
- `vyre-libs/src/contracts.rs` (RUST) | Magnitude: 17.26 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Documentation Blocks (doc: 3), Public / Exported Surface (api: 2), Global State (globals: 2)
- `vyre-self-substrate/src/hardware/mod.rs` (RUST) | Magnitude: 20.64 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Private Scope (private/static/_name) (encapsulation: 3), Documentation Blocks (doc: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `vyre-libs/src/parsing/c/parse/vast/typedef_ann/annotate.rs` (RUST) | Magnitude: 116.86 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 451), Structural Keywords (return/def/void/export) (structural_boundaries: 19), State Mutation (state_mutation: 13), Variable Declarations (core_var_decl: 13)
- `vyre-libs/src/parsing/c/preprocess/gpu_pipeline/include_events.rs` (RUST) | Magnitude: 34.56 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Documentation Blocks (doc: 23), Public / Exported Surface (api: 19), Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `vyre-foundation/src/vast.rs` (RUST) | Magnitude: 21.26 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Public / Exported Surface (api: 6), Imports & Includes (import: 6), Documentation Blocks (doc: 5)
- `vyre-libs/src/nn/optim/mod.rs` (RUST) | Magnitude: 26.22 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Public / Exported Surface (api: 11), Imports & Includes (import: 5), Documentation Blocks (doc: 3)
- `xtask/src/quick_cache/mutation_cache_json.rs` (RUST) | Magnitude: 4.72 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Imports & Includes (import: 2), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `vyre-foundation/src/optimizer/passes/cleanup/empty_block_collapse.rs` (RUST) | Magnitude: 127.98 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 253), Structural Keywords (return/def/void/export) (structural_boundaries: 61), Variable Declarations (core_var_decl: 47), snake_case Names (design_snake_case: 45)
- `vyre-self-substrate/src/optimizer/expr_arena.rs` (RUST) | Magnitude: 224.24 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 598), Structural Keywords (return/def/void/export) (structural_boundaries: 102), Variable Declarations (core_var_decl: 88), snake_case Names (design_snake_case: 79)
- `vyre-libs/tests/gpu_ifdef_value_roundtrip.rs` (RUST) | Magnitude: 140.7 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 199), Structural Keywords (return/def/void/export) (structural_boundaries: 96), Variable Declarations (core_var_decl: 58), snake_case Names (design_snake_case: 58)
- `vyre-foundation/src/optimizer/passes/cleanup/region_fusion_hint.rs` (RUST) | Magnitude: 141.84 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 333), Structural Keywords (return/def/void/export) (structural_boundaries: 65), Documentation Blocks (doc: 46), Branches & Conditionals (branch: 37)
- `vyre-primitives/src/nfa/subgroup_nfa.rs` (RUST) | Magnitude: 201.42 | Delta: **0.143** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 378), Structural Keywords (return/def/void/export) (structural_boundaries: 87), Variable Declarations (core_var_decl: 72), snake_case Names (design_snake_case: 71)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `vyre-frontend-c/tests/object_section_table_bounds.rs` (RUST) | Magnitude: 14.6 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Variable Declarations (core_var_decl: 17), snake_case Names (design_snake_case: 17)
- `vyre-libs/src/parsing/c/parse/structure/caller_lookup.rs` (RUST) | Magnitude: 8.72 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Test Assertions (test: 3), Variable Declarations (core_var_decl: 3)
- `vyre-libs/tests/regex_compile_adversarial.rs` (RUST) | Magnitude: 68.4 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 160), Calls & Signatures With Arguments (args: 70), Test Assertions (test: 58), Function Declarations (func_start: 39)
- `vyre-libs/tests/hex_decode_scan_fused.rs` (RUST) | Magnitude: 15.0 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Variable Declarations (core_var_decl: 21), snake_case Names (design_snake_case: 20)
- `vyre-primitives/src/fixpoint/persistent_fixpoint.rs` (RUST) | Magnitude: 83.94 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 215), Documentation Blocks (doc: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 77), Variable Declarations (core_var_decl: 33)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `vyre-frontend-c/tests/r2_corpus_measurement.rs` (RUST) | Magnitude: 285.02 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 715), Structural Keywords (return/def/void/export) (structural_boundaries: 224), Variable Declarations (core_var_decl: 136), snake_case Names (design_snake_case: 119)
- `vyre-frontend-c/src/pipeline/backend_select/resident_dispatch.rs` (RUST) | Magnitude: 192.64 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 320), Structural Keywords (return/def/void/export) (structural_boundaries: 65), Branches & Conditionals (branch: 50), Variable Declarations (core_var_decl: 28)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `vyre-emit-ptx/tests/adversarial_emit_program_matrix.rs` (RUST) | Magnitude: 42.24 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 160), Test Assertions (test: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 15)
- `vyre-driver-cuda/tests/cooperative_launch_contracts.rs` (RUST) | Magnitude: 42.12 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 170), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Variable Declarations (core_var_decl: 27), snake_case Names (design_snake_case: 27)
- `vyre-debug/tests/generated_descriptor_diff_matrix.rs` (RUST) | Magnitude: 19.02 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 12)
- `vyre-reference/tests/__split/expr_adversarial_proptest_part2_chunk4.rs` (RUST) | Magnitude: 20.0 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 15)
- `vyre-driver-cuda/tests/capability_contracts.rs` (RUST) | Magnitude: 35.2 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 307), Test Assertions (test: 65), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Variable Declarations (core_var_decl: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `vyre-frontend-c/src/api/security_index/requirements.rs` (RUST) | Magnitude: 36.94 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Branches & Conditionals (branch: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 8), State Mutation (state_mutation: 6)
- `benches/competition/scripts/check_corpora.py` (PYTHON) | Magnitude: 21.72 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Branches & Conditionals (branch: 7), File & Network I/O (io: 5)
- `vyre-emit-ptx/src/emitter/names.rs` (RUST) | Magnitude: 18.46 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Branches & Conditionals (branch: 5), Calls & Signatures With Arguments (args: 3), Documentation Blocks (doc: 3)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `vyre-lints/src/lib.rs` -> Churn: **69.9%** | Cog Load: 29.4801% | Debt: 99.9991%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `vyre-driver-cuda/src/backend/resident_dispatch.rs` -> **Mukund Thiru** (100.0% isolated ownership) | Magnitude: 1438.46
- `vyre-driver-cuda/src/egraph_kernel_plan.rs` -> **Mukund Thiru** (100.0% isolated ownership) | Magnitude: 1268.18
- `vyre-primitives/src/graph/exploded.rs` -> **Mukund Thiru** (100.0% isolated ownership) | Magnitude: 850.08
- `vyre-bench/src/cases/release_workloads.rs` -> **Mukund Thiru** (100.0% isolated ownership) | Magnitude: 825.6
- `conform/vyre-conform-runner/src/main.rs` -> **Mukund Thiru** (100.0% isolated ownership) | Magnitude: 765.6

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `vyre-foundation/src/serial/wire/encode/error.rs` -> **Severity: 2.654** (Bridge: 0.0281 * Flux: 94.47%)
- `vyre-foundation/src/allocation.rs` -> **Severity: 2.388** (Bridge: 0.024 * Flux: 99.6692%)
- `vyre-reference/src/execution/mod.rs` -> **Severity: 1.316** (Bridge: 0.0181 * Flux: 72.772%)
- `vyre-driver/src/cache_invalidation.rs` -> **Severity: 1.264** (Bridge: 0.0433 * Flux: 29.1648%)
- `vyre-primitives/src/bitset/any.rs` -> **Severity: 1.222** (Bridge: 0.015 * Flux: 81.6578%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `vyre-foundation/src/lib.rs` -> **Severity: 16.913** (Embedded: 0.364 * Error Risk: 46.4693%)
- `vyre-foundation/src/validate/validate.rs` -> **Severity: 14.029** (Embedded: 0.2365 * Error Risk: 59.3155%)
- `vyre-foundation/src/optimizer/diff_compile.rs` -> **Severity: 13.507** (Embedded: 0.1753 * Error Risk: 77.0297%)
- `vyre-foundation/src/ir_inner/model/program/stats.rs` -> **Severity: 13.397** (Embedded: 0.2398 * Error Risk: 55.8747%)
- `vyre-foundation/src/allocation.rs` -> **Severity: 13.368** (Embedded: 0.2482 * Error Risk: 53.8613%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `vyre-foundation/src/ir_inner/model/program/stats.rs` -> **Severity: 1326.0** (Blast Radius: 17.68 * Doc Risk: 75.0%)
- `vyre-foundation/src/ir_inner/model/program/core.rs` -> **Severity: 707.734** (Blast Radius: 10.616 * Doc Risk: 66.6667%)
- `vyre-lower/src/descriptor.rs` -> **Severity: 553.425** (Blast Radius: 8.007 * Doc Risk: 69.1176%)
- `vyre-foundation/src/ir_inner/model/program/buffer_decl.rs` -> **Severity: 523.935** (Blast Radius: 13.512 * Doc Risk: 38.7755%)
- `vyre-foundation/src/error.rs` -> **Severity: 439.6** (Blast Radius: 5.652 * Doc Risk: 77.7778%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 2288 literal sites + 84 sites through wrappers = 2372
- **`memory_alloc`:** 4045 literal sites + 3 sites through wrappers = 4048
- **`panics_and_aborts`:** 2132 literal sites + 530 sites through wrappers = 2662

- `pack_i4x8_cpu` (function, panics_and_aborts, primitive): 43 call sites in 3 files -- `vyre-primitives/src/math/quantized/cpu.rs`
- `pop_owned_expr_result` (function, panics_and_aborts, primitive): 18 call sites in 1 files -- `vyre-foundation/src/optimizer/passes/algebraic/atomic_minimize.rs`
- `kernel_offset_usize_or_panic` (function, panics_and_aborts, primitive): 16 call sites in 1 files -- `vyre-runtime/src/uring/ring.rs`
- `finalize` (function, debug_prints, primitive): 15 call sites in 1 files -- `vyre-libs/tests/fixtures/go/pipeline.go`
- `build_chd` (function, panics_and_aborts, primitive): 14 call sites in 1 files -- `vyre-libs/src/intern/perfect_hash.rs`
- `flushStats` (function, debug_prints, primitive): 13 call sites in 1 files -- `vyre-libs/tests/fixtures/go/worker_pool.go`
- `logCall` (function, debug_prints, primitive): 12 call sites in 1 files -- `vyre-libs/tests/fixtures/go/storage.go`
- `checked_metric_add` (function, panics_and_aborts, primitive): 11 call sites in 1 files -- `vyre-runtime/src/pipeline_cache/metrics.rs`
- `checked_add_usize` (function, panics_and_aborts, primitive): 10 call sites in 4 files -- `vyre-runtime/src/megakernel/readback.rs`
- `json_usize` (function, panics_and_aborts, primitive): 10 call sites in 1 files -- `vyre-bench/tests/release_matrix_contracts.rs`
- `count_u64` (function, panics_and_aborts, primitive): 9 call sites in 1 files -- `vyre-frontend-c/src/api/security_index/common.rs`
- `detect_cross_arm_redundancy` (function, panics_and_aborts, primitive): 9 call sites in 1 files -- `vyre-runtime/src/megakernel/planner/whole_megakernel_opt.rs`
*(+135 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 205553 call pairs -- scoped 31.6%, unique 0.2%, ambiguous 20.2%, external 48.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 200869 | 31.8% | 0.0% | 20.7% | 47.5% |
| c | 3475 | 24.6% | 11.3% | 0.0% | 64.1% |
| shell | 811 | 12.6% | 0.0% | 0.0% | 87.4% |
| python | 251 | 16.3% | 0.0% | 0.0% | 83.7% |
| go | 147 | 78.9% | 0.0% | 0.0% | 21.1% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 3407 source files by call graph, 5 headers by include count, 894 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `vyre-libs/src/parsing/rust/parse/mod.rs` | 1165 (+3 possible) | 3476 | 4162 |
| `vyre-foundation/src/ir_inner/model/program/buffer_decl.rs` | 702 (+32 possible) | 1587 | 1412 |
| `vyre-foundation/src/ir_inner/model/node/impl_node.rs` | 599 (+122 possible) | 1399 | 1316 |
| `conform/vyre-conform-spec/src/witness.rs` | 530 | 796 | 1137 |
| `vyre-emit-spirv/src/patterns/subgroup_capabilities/mod.rs` | 356 (+207 possible) | 722 | 451 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| rustc_hash | 169 | 210 | 0 |
| proptest | 122 | 127 | 0 |
| smallvec | 96 | 104 | 0 |
| serde | 87 | 153 | 0 |
| naga | 24 | 117 | 0 |
| thiserror | 15 | 15 | 0 |
| dashmap | 13 | 15 | 0 |
| c_grammar_gen | 12 | 13 | 0 |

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
