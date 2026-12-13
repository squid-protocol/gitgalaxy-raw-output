# ARCHITECTURAL_BRIEF: wgpu
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/gfx-rs/wgpu.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 895 analyzed artifact(s), 270187 LOC.
- **Load-bearing artifact:** `tests/src/config.rs` -- 103 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `wgpu/src/backend/webgpu/webgpu_sys/mod.rs` -- pulls in 256 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `naga/src/back/msl/writer.rs` at magnitude 5373.02 (structural weight, not risk).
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
| Total Artifacts | 2230 |
| Analyzed Artifacts (Scanned) | 895 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1335 |
| Total LOC | 270187 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 40.1% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6892 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3109 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 50.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.8596 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 17 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUST | 761 | 266084 | 85.0% |
| MARKDOWN | 56 | 0 | 6.3% |
| GLSL | 54 | 1510 | 6.0% |
| YAML | 15 | 1287 | 1.7% |
| JAVASCRIPT | 4 | 1005 | 0.4% |
| HTML | 2 | 184 | 0.2% |
| PLAINTEXT | 1 | 0 | 0.1% |
| SHELL | 1 | 21 | 0.1% |
| JSON | 1 | 96 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 895 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 20%, Declarative / Non-Code 19%, Generic / Templated Code Files 14%, State Mutators Files 14%, Data / Markup / Trivial 12%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 838 | 93.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 57 | 6.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1335*

**Composition by Extension & Reason:**
- `.wgsl`: 201x Excluded (Unsupported Extension: '.wgsl'), 162x Excluded (ignored directory: out), 55x Unsupported Format (.wgsl)
- `.toml`: 170x Excluded (Unsupported Extension: '.toml'), 30x Unsupported Format (.toml), 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.spvasm`: 121x Excluded (ignored directory: out), 32x Excluded (Unsupported Extension: '.spvasm')
- `.ron`: 128x Excluded (ignored directory: out), 10x Excluded (Unsupported Extension: '.ron')
- `.metal`: 108x Excluded (ignored directory: out), 2x Excluded (Unsupported Extension: '.metal'), 1x Unsupported Format (.metal)
- `.glsl`: 109x Excluded (ignored directory: out)
- `.hlsl`: 89x Excluded (ignored directory: out), 1x Excluded (Unsupported Extension: '.hlsl')
- `.png`: 40x Excluded (Explicitly Denied Extension: '.png')
- `.apache`: 13x Excluded (Unsupported Extension: '.APACHE')
- `.mit`: 13x Excluded (Unsupported Extension: '.MIT')
- `.md`: 6x Excluded (ignored directory: docs), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ktx2`: 3x Excluded (Binary Format Detected), 1x Excluded (Monolithic Amalgamation: 185587 LOC exceeds the 150000 LOC backstop)
- `.slang`: 4x Excluded (Unsupported Extension: '.slang')
- `.bin`: 4x Excluded (Unsupported Extension: '.bin')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 63.8 | 5.2 | 3.4 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 91.9 | 31.3 | 49.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 8.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 19.8 | 2.4 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 95.3 | 31.2 | 26.8 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 9.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 14.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 15.4 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 9.7 | 0.7 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 74.8 | 10.4 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 54.1 | 53.9 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 3211 | 410 | 9 | `wgpu-hal/src/gles/queue.rs` |
| cleanup | 191 | 73 | 0 | `tests/tests/wgpu-gpu/render_pass_ownership.rs` |
| guards | 6061 | 513 | 17 | `naga/src/back/hlsl/writer.rs` |
| danger | 4238 | 367 | 11 | `wgpu-types/src/texture/format.rs` |
| concurrency | 1994 | 271 | 7 | `wgpu-core/src/device/resource.rs` |
| connectivity | 10811 | 737 | 32 | `wgpu-hal/src/lib.rs` |
| io | 100 | 43 | 0 | `naga-cli/src/bin/naga.rs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 12 | 7 | 0 | `tests/tests/wgpu-gpu/passthrough/mod.rs` |
| time | 57 | 26 | 0 | `benches/benches/wgpu-benchmark/computepass.rs` |
| serialization | 152 | 5 | 0 | `wgpu-types/src/texture/format.rs` |
| regex | 2 | 2 | 0 | `xtask/src/changelog.rs` |
| events | 637 | 122 | 2 | `wgpu-hal/src/gles/egl.rs` |
| tests | 1902 | 258 | 4 | `naga/tests/naga/wgsl_errors.rs` |
| docs | 32638 | 586 | 90 | `naga/src/ir/mod.rs` |
| debt | 982 | 252 | 3 | `wgpu/src/backend/webgpu.rs` |
| mutation | 30687 | 768 | 75 | `naga/src/front/spv/next_block.rs` |
| dead_code | 903 | 147 | 2 | `wgpu-hal/src/lib.rs` |
| credential | 6 | 6 | 0 | `.github/actions/install-mesa/action.yml` |
| threat | 9 | 3 | 0 | `naga/tests/naga/wgsl_errors.rs` |
| ml_ai | 1100 | 193 | 3 | `naga/src/proc/constant_evaluator.rs` |
| ui | 12 | 3 | 0 | `examples/features/web-static/index.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.4**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `naga-cli/src/bin/naga.rs` (Hits: 13)
- `naga-test/src/lib.rs` (Hits: 7)
- `tests/tests/wgpu-gpu/passthrough/mod.rs` (Hits: 6)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **config.rs** (`tests/src/config.rs`) — 103 inbound connections
2. **mod.rs** (`naga/src/ir/mod.rs`) — 102 inbound connections
3. **params.rs** (`tests/src/params.rs`) — 100 inbound connections
4. **lib.rs** (`wgpu-types/src/lib.rs`) — 99 inbound connections
5. **lib.rs** (`wgpu-macros/src/lib.rs`) — 98 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **mod.rs** (`wgpu/src/backend/webgpu/webgpu_sys/mod.rs`) — 256 outbound dependencies
2. **lib.rs** (`wgpu/src/lib.rs`) — 151 outbound dependencies
3. **mod.rs** (`wgpu-core/src/command/mod.rs`) — 134 outbound dependencies
4. **resource.rs** (`wgpu-core/src/device/resource.rs`) — 113 outbound dependencies
5. **render.rs** (`wgpu-core/src/command/render.rs`) — 104 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `next_block` **(Many-Argument Workhorses)** (@ `naga/src/front/spv/next_block.rs`) -> Impact: **1326.2** | LOC: 3083
  * *Intent:* /// Add the next SPIR-V block's contents to `block_ctx`. /// /// Except for the function's entry block, `block_id` should be the label of /// a block ...
- `write_expr` **(Many-Argument Workhorses)** (@ `naga/src/back/hlsl/writer.rs`) -> Impact: **1127.2** | LOC: 1436
  * *Intent:* /// Helper method to write expressions /// /// # Notes /// Doesn't add any newlines or leading/trailing spaces
- `write_functions` **(Many-Argument Workhorses)** (@ `naga/src/back/msl/writer.rs`) -> Impact: **768.9** | LOC: 1317
  * *Intent:* // Returns the array of mapped entry point names.
- `call_builtin` **(Many-Argument Workhorses)** (@ `naga/src/front/wgsl/lower/mod.rs`) -> Impact: **765.6** | LOC: 853
  * *Intent:* /// Generate Naga IR for a call to a WGSL builtin function.
- `put_expression` **(Many-Argument Workhorses)** (@ `naga/src/back/msl/writer.rs`) -> Impact: **752.0** | LOC: 998
  * *Intent:* /// Emit code for the expression `expr_handle`. /// /// The `is_scoped` argument is true if the surrounding operators have the /// precedence of the c...
- `write_stmt` **(Many-Argument Workhorses)** (@ `naga/src/back/hlsl/writer.rs`) -> Impact: **727.4** | LOC: 830
  * *Intent:* /// Helper method used to write statements /// /// # Notes /// Always adds a newline
- `put_block` **(Many-Argument Workhorses)** (@ `naga/src/back/msl/writer.rs`) -> Impact: **635.7** | LOC: 683
- `write_stmt` **(Many-Argument Workhorses)** (@ `naga/src/back/wgsl/writer.rs`) -> Impact: **542.0** | LOC: 503
  * *Intent:* /// Helper method used to write statements /// /// # Notes /// Always adds a newline
- `validate_expression` **(Many-Argument Workhorses)** (@ `naga/src/valid/expression.rs`) -> Impact: **523.5** | LOC: 1049
- `write_expr_plain_form` **(Many-Argument Workhorses)** (@ `naga/src/back/wgsl/writer.rs`) -> Impact: **435.1** | LOC: 520
  * *Intent:* /// Write the 'plain form' of `expr`. /// /// An expression's 'plain form' is the most general rendition of that /// expression into WGSL, lacking `&`...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `naga/src/back/hlsl` | 8 | 7150.22 | 12.63% | 7.47% |
| `naga/src/back/msl` | 4 | 5644.1 | 6.62% | 12.02% |
| `wgpu-core/src/command` | 20 | 5139.8 | 5.86% | 7.7% |
| `naga/src/back/spv` | 13 | 4926.28 | 11.18% | 20.25% |
| `wgpu-hal/src/vulkan` | 9 | 4701.42 | 17.95% | 12.76% |
| `naga/src/front/spv` | 7 | 4430.64 | 14.1% | 5.04% |
| `wgpu/src/backend/webgpu/webgpu_sys` | 128 | 4371.04 | 0.47% | 0.0% |
| `wgpu-core/src/device` | 8 | 4140.66 | 8.08% | 15.71% |
| `naga/src/front/glsl` | 13 | 3856.0 | 8.46% | 9.86% |
| `wgpu-hal/src/dx12` | 15 | 3801.66 | 13.51% | 7.58% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `naga/src/back/spv/reclaimable.rs` -> **100.0%** Exposure
- `naga/src/proc/overloads/mod.rs` -> **100.0%** Exposure
- `wgpu-core/src/lock/vanilla.rs` -> **100.0%** Exposure
- `wgpu-hal/src/vulkan/swapchain/mod.rs` -> **100.0%** Exposure
- `wgpu/src/dispatch.rs` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `wgpu/src/util/device.rs` -> **100.0%** Exposure
- `wgpu-hal/src/dx12/view.rs` -> **99.9998%** Exposure
- `wgpu-hal/src/vulkan/conv.rs` -> **99.997%** Exposure
- `naga/src/back/dot/mod.rs` -> **99.9939%** Exposure
- `wgpu-core/src/track/range.rs` -> **99.9924%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `wgpu-hal/src/lib.rs` -> **125** Orphaned Functions | **0** Duplicates
- `wgpu/src/backend/webgpu.rs` -> **0** Orphaned Functions | **66** Duplicates
- `wgpu-hal/src/noop/mod.rs` -> **60** Orphaned Functions | **0** Duplicates
- `wgpu/src/dispatch.rs` -> **0** Orphaned Functions | **60** Duplicates
- `wgpu-hal/src/dx12/mod.rs` -> **30** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `6` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `7962` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `naga/src/back/msl/writer.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.23)
- **Top Global Matches:** file_cluster_8: 8.23, file_cluster_6: 8.907, file_cluster_4: 17.205
- **Magnitude:** 5373.02 | **LOC:** 8257 | **CtrlFlow:** 27.4% | **Authorship Centralization:** 23.1%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **48**; blast radius 0.388; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (53.5%), Guard Balance (formerly Safety Score) (51.6%), Connectivity (formerly Api Exposure) (27.1%)
- **Documentation Coverage:** 62.7273% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write_functions` **(Many-Argument Workhorses)** (Impact: 768.9)
    * *Intent:* // Returns the array of mapped entry point names.
  * `put_expression` **(Many-Argument Workhorses)** (Impact: 752.0)
    * *Intent:* /// Emit code for the expression `expr_handle`. /// /// The `is_scoped` argument is true if the surr...
  * `put_block` **(Many-Argument Workhorses)** (Impact: 635.7)
  * `write_unpacking_function` **(Many-Argument Workhorses)** (Impact: 256.8)
  * `write_wrapped_image_sample` **(Many-Argument Workhorses)** (Impact: 147.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 11 instances
* *Amplified Cascading Flux:* 68 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 24
* *State Mutation (weighted view):* 227
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1856`, Structural Keywords (return/def/void/export) `structural_boundaries: 905`, Calls & Signatures With Arguments `args: 148`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, Process Exit, Eval & Shell Execution `high_risk_execution: 35`, State Mutation `state_mutation: 91`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 106`, Documentation Blocks `doc: 364`, Test Assertions `test: 9`, Locks & Synchronization `sync_locks: 12`, Immutability (const/readonly/final) `immutability_locks: 31`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.388
  * `Betweenness (structural):` 9.5e-05 | `Closeness (structural):` 0.097207
  * `Imports (Out-Degree: 15):` alloc::format, alloc::string::String, alloc::string::ToString, alloc::vec, alloc::vec::Vec, back::msl::VertexFormat, back::msl::VertexFormat::*, core::cmp::Ordering...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `naga/src/back/hlsl/writer.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.778)
- **Top Global Matches:** file_cluster_8: 7.778, file_cluster_6: 9.766, file_cluster_4: 18.227
- **Magnitude:** 3910.36 | **LOC:** 5021 | **CtrlFlow:** 32.7% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **44**; blast radius 0.929; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (46.7%), Connectivity (formerly Api Exposure) (34.1%)
- **Documentation Coverage:** 49.2063% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write_expr` **(Many-Argument Workhorses)** (Impact: 1127.2)
    * *Intent:* /// Helper method to write expressions /// /// # Notes /// Doesn't add any newlines or leading/trail...
  * `write_stmt` **(Many-Argument Workhorses)** (Impact: 727.4)
    * *Intent:* /// Helper method used to write statements /// /// # Notes /// Always adds a newline
  * `write_function` **(Many-Argument Workhorses)** (Impact: 306.3)
    * *Intent:* /// Helper method used to write functions /// # Notes /// Ends in a newline
  * `write` **(Many-Argument Workhorses)** (Impact: 175.9)
  * `write_switch` **(Many-Argument Workhorses)** (Impact: 134.1)
    * *Intent:* /// Helper method used to write switches
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Cascading Flux:* 48 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 22
* *State Mutation (weighted view):* 161
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1347`, Structural Keywords (return/def/void/export) `structural_boundaries: 615`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, Process Exit, Eval & Shell Execution `high_risk_execution: 28`, State Mutation `state_mutation: 65`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 59`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 138`, Documentation Blocks `doc: 96`, Test Assertions `test: 2`, Locks & Synchronization `sync_locks: 30`, Immutability (const/readonly/final) `immutability_locks: 26`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.929
  * `Betweenness (structural):` 0.001637 | `Closeness (structural):` 0.10526
  * `Imports (Out-Degree: 17):` alloc::format, alloc::string::String, alloc::string::ToString, alloc::vec::Vec, back::continue_forward::ExitControlFlow, core::fmt, core::fmt::Write, core::mem...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `naga/src/front/wgsl/lower/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.937)
- **Top Global Matches:** file_cluster_4: 8.937, file_cluster_6: 9.197, file_cluster_0: 15.331
- **Magnitude:** 2654.08 | **LOC:** 4879 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **39**; blast radius 0.768; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (81.1%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (67.5%), Guard Balance (formerly Safety Score) (53.4%)
- **Documentation Coverage:** 75.5319% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `call_builtin` **(Many-Argument Workhorses)** (Impact: 765.6)
    * *Intent:* /// Generate Naga IR for a call to a WGSL builtin function.
  * `statement` **(Many-Argument Workhorses)** (Impact: 191.8)
  * `texture_sample_helper` **(Many-Argument Workhorses)** (Impact: 105.9)
  * `expression_for_reference` **(Many-Argument Workhorses)** (Impact: 88.7)
  * `function` **(Many-Argument Workhorses)** (Impact: 81.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 109 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 10
* *State Mutation (weighted view):* 378
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 724`, Structural Keywords (return/def/void/export) `structural_boundaries: 1140`, Calls & Signatures With Arguments `args: 161`, Function Declarations `func_start: 86`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 160`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 71`, Documentation Blocks `doc: 321`, Test Assertions `test: 2`, Locks & Synchronization `sync_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.768
  * `Betweenness (structural):` 0.005138 | `Closeness (structural):` 0.118364
  * `Imports (Out-Degree: 28):` construction, conversion, template_list, ExpressionContextType, SubgroupGather, alloc::borrow::ToOwned, alloc::boxed::Box, alloc::format...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `wgpu-core/src/device/resource.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.427)
- **Top Global Matches:** file_cluster_6: 8.427, file_cluster_8: 9.845, file_cluster_4: 16.11
- **Magnitude:** 2119.1 | **LOC:** 5265 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 41.7%
- **Blast Radius:** changing it is visible to **36** in-repo importer(s); it depends on **113**; blast radius 2.135; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (73.2%), Guard Balance (formerly Safety Score) (51.3%), Connectivity (formerly Api Exposure) (42.3%)
- **Documentation Coverage:** 76.5766% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_render_pipeline` **(Many-Argument Workhorses)** (Impact: 324.5)
  * `create_texture_view` **(Many-Argument Workhorses)** (Impact: 125.2)
  * `create_texture` **(Many-Argument Workhorses)** (Impact: 121.5)
  * `configure_surface` **(Many-Argument Workhorses)** (Impact: 93.5)
  * `create_bind_group_layout_internal` **(Many-Argument Workhorses)** (Impact: 85.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 65 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Manual Memory Allocation (weighted view):* 29
* *State Mutation (weighted view):* 212
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 645`, Structural Keywords (return/def/void/export) `structural_boundaries: 781`, Calls & Signatures With Arguments `args: 174`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 82`, TODO / Stub Markers `planned_debt: 7`
* *Architecture:* Public / Exported Surface `api: 87`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 74`, Documentation Blocks `doc: 182`, Test Assertions `test: 4`, Locks & Synchronization `sync_locks: 46`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.135
  * `Betweenness (structural):` 0.023238 | `Closeness (structural):` 0.132728
  * `Imports (Out-Degree: 42):` alloc::borrow::Cow, alloc::boxed::Box, alloc::string::String, alloc::string::ToString, alloc::sync::Arc, alloc::sync::Weak, alloc::vec::Vec, arrayvec::ArrayVec...
  * `Imported By (In-Degree: 36):` (Excluded from Brief to save tokens)

### `naga/src/front/spv/next_block.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.295)
- **Top Global Matches:** file_cluster_8: 8.295, file_cluster_6: 17.818, file_cluster_3: 20.688
- **Magnitude:** 1723.68 | **LOC:** 3129 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **24**; blast radius 0.389; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (92.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.9%), Complexity Load (formerly Cognitive Load) (23.2%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `next_block` **(Many-Argument Workhorses)** (Impact: 1326.2)
    * *Intent:* /// Add the next SPIR-V block's contents to `block_ctx`. /// /// Except for the function's entry blo...
  * `make_index_literal` **(Many-Argument Workhorses)** (Impact: 6.8)
  * `merger` **(Parameter Forwarders)** (Impact: 4.1)
    * *Intent:* // Extend `body` with the correct form for a branch to `target`.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 70 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 331
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 583`, Structural Keywords (return/def/void/export) `structural_boundaries: 685`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 69`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 191`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 8`, Test Assertions `test: 3`, Locks & Synchronization `sync_locks: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.389
  * `Betweenness (structural):` 1e-05 | `Closeness (structural):` 0.099467
  * `Imports (Out-Degree: 11):` alloc::format, alloc::vec, alloc::vec::Vec, crate::Handle, crate::MathFunction, crate::SwizzleComponent, crate::front::spv::BlockContext, crate::front::spv::Body...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `naga/src/back/spv/writer.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 4.826)
- **Top Global Matches:** file_cluster_4: 4.826, file_cluster_6: 9.836, file_cluster_16: 10.917
- **Magnitude:** 1719.0 | **LOC:** 3849 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 28.6%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **58**; blast radius 0.604; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (88.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (48.4%)
- **Documentation Coverage:** 74.6032% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write_function` **(Many-Argument Workhorses)** (Impact: 243.0)
  * `write_logical_layout` **(Many-Argument Workhorses)** (Impact: 136.2)
  * `map_binding` **(Many-Argument Workhorses)** (Impact: 105.7)
  * `write_global_variable` **(Many-Argument Workhorses)** (Impact: 64.6)
  * `write_std140_compat_type_declaration` **(Many-Argument Workhorses)** (Impact: 62.2)
    * *Intent:* /// type declaration, if one is required. /// * Two-row matrix members will have each of their colum...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 84 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 15
* *State Mutation (weighted view):* 356
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 384`, Structural Keywords (return/def/void/export) `structural_boundaries: 685`, Calls & Signatures With Arguments `args: 130`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, Process Exit, Eval & Shell Execution `high_risk_execution: 17`, State Mutation `state_mutation: 188`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 55`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 73`, Documentation Blocks `doc: 162`, Test Assertions `test: 4`, Locks & Synchronization `sync_locks: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.604
  * `Betweenness (structural):` 0.001066 | `Closeness (structural):` 0.098858
  * `Imports (Out-Degree: 18):` alloc::format, alloc::string::String, alloc::vec, alloc::vec::Vec, arrayvec::ArrayVec, core::mem::take, crate::BuiltIn, crate::ScalarKind...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `wgpu-core/src/command/render.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.672)
- **Top Global Matches:** file_cluster_4: 6.672, file_cluster_15: 10.334, file_cluster_0: 10.436
- **Magnitude:** 1695.94 | **LOC:** 3865 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 45.5%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **104**; blast radius 1.196; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (59.1%), Guard Balance (formerly Safety Score) (51.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (50.4%)
- **Documentation Coverage:** 93.8931% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `start` **(Many-Argument Workhorses)** (Impact: 386.2)
  * `encode_render_pass` **(Many-Argument Workhorses)** (Impact: 136.4)
  * `fill_arc_desc` **(Many-Argument Workhorses)** (Impact: 85.3)
  * `command_encoder_begin_render_pass` **(Many-Argument Workhorses)** (Impact: 84.5)
    * *Intent:* /// Creates a render pass. /// /// If creation fails, an invalid pass is returned. Attempting to rec...
  * `multi_draw_indirect` **(Many-Argument Workhorses)** (Impact: 80.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 39 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 161
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 327`, Structural Keywords (return/def/void/export) `structural_boundaries: 506`, Calls & Signatures With Arguments `args: 142`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 83`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 86`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 90`, Test Assertions `test: 1`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.196
  * `Betweenness (structural):` 0.003073 | `Closeness (structural):` 0.117314
  * `Imports (Out-Degree: 28):` EncoderStateError, alloc::borrow::Cow, alloc::sync::Arc, alloc::vec::Vec, arrayvec::ArrayVec, core::convert::Infallible, core::fmt, core::num::NonZeroU32...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `naga/src/front/spv/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.804)
- **Top Global Matches:** file_cluster_4: 6.804, file_cluster_6: 8.89, file_cluster_12: 12.845
- **Magnitude:** 1686.24 | **LOC:** 3275 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **30**; blast radius 1.402; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (36.5%)
- **Documentation Coverage:** 85.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_global_variable` **(Many-Argument Workhorses)** (Impact: 74.8)
  * `parse` **(Compute Cores)** (Impact: 60.0)
  * `next_decoration` **(Many-Argument Workhorses)** (Impact: 58.7)
  * `parse_type_image` **(Many-Argument Workhorses)** (Impact: 56.8)
  * `parse_expr_binary_op_sign_adjusted` **(Many-Argument Workhorses)** (Impact: 42.7)
    * *Intent:* /// A more complicated version of the binary op, /// where we force the operand to have the same typ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 100 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 372
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 471`, Structural Keywords (return/def/void/export) `structural_boundaries: 686`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 76`, Class / Struct Declarations `class_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 42`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 172`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Documentation Blocks `doc: 241`, Test Assertions `test: 3`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.402
  * `Betweenness (structural):` 0.007724 | `Closeness (structural):` 0.120372
  * `Imports (Out-Degree: 18):` convert, error, function, image, next_block, null, alloc::borrow::ToOwned, alloc::string::String...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `naga/src/back/wgsl/writer.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.149)
- **Top Global Matches:** file_cluster_8: 6.149, file_cluster_6: 11.693, file_cluster_4: 20.324
- **Magnitude:** 1682.02 | **LOC:** 2170 | **CtrlFlow:** 33.7% | **Authorship Centralization:** 26.7%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **31**; blast radius 0.527; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (56.2%), Guard Balance (formerly Safety Score) (52.0%), Mutation Surface (formerly State Flux) (44.4%)
- **Documentation Coverage:** 64.8649% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write_stmt` **(Many-Argument Workhorses)** (Impact: 542.0)
    * *Intent:* /// Helper method used to write statements /// /// # Notes /// Always adds a newline
  * `write_expr_plain_form` **(Many-Argument Workhorses)** (Impact: 435.1)
    * *Intent:* /// Write the 'plain form' of `expr`. /// /// An expression's 'plain form' is the most general rendi...
  * `write_possibly_const_expression` **(Many-Argument Workhorses)** (Impact: 87.5)
  * `write` **(Many-Argument Workhorses)** (Impact: 75.2)
  * `write_function` **(Many-Argument Workhorses)** (Impact: 73.8)
    * *Intent:* /// Helper method used to write /// [functions](https://gpuweb.github.io/gpuweb/wgsl/#functions) ///...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 29 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 7
* *State Mutation (weighted view):* 97
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 589`, Structural Keywords (return/def/void/export) `structural_boundaries: 220`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 39`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Documentation Blocks `doc: 117`, Locks & Synchronization `sync_locks: 11`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.527
  * `Betweenness (structural):` 7.6e-05 | `Closeness (structural):` 0.094094
  * `Imports (Out-Degree: 14):` alloc::format, alloc::string::String, alloc::string::ToString, alloc::vec, alloc::vec::Vec, core::fmt::Write, crate::DerivativeAxis, crate::DerivativeControl...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `naga/src/proc/constant_evaluator.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.863)
- **Top Global Matches:** file_cluster_4: 8.863, file_cluster_12: 9.666, file_cluster_5: 10.147
- **Magnitude:** 1617.48 | **LOC:** 4774 | **CtrlFlow:** 12.0% | **Authorship Centralization:** 35.3%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **43**; blast radius 0.93; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (55.0%), Guard Balance (formerly Safety Score) (54.2%), Connectivity (formerly Api Exposure) (43.3%)
- **Documentation Coverage:** 65.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `math` **(Many-Argument Workhorses)** (Impact: 278.5)
  * `binary_op` **(Many-Argument Workhorses)** (Impact: 163.9)
  * `cast` **(Many-Argument Workhorses)** (Impact: 81.1)
    * *Intent:* /// Convert the scalar components of `expr` to `target`. /// /// Treat `span` as the location of the...
  * `try_eval_and_append_impl` **(Many-Argument Workhorses)** (Impact: 57.0)
  * `select` **(Many-Argument Workhorses)** (Impact: 44.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *State Mutation (weighted view):* 193
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 476`, Structural Keywords (return/def/void/export) `structural_boundaries: 749`, Calls & Signatures With Arguments `args: 246`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 66`, Process Exit, Eval & Shell Execution `high_risk_execution: 17`, State Mutation `state_mutation: 107`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 230`, Test Assertions `test: 55`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.93
  * `Betweenness (structural):` 0.000583 | `Closeness (structural):` 0.142898
  * `Imports (Out-Degree: 12):` Literal, alloc::format, alloc::string::String, alloc::string::ToString, alloc::vec, alloc::vec::Vec, arrayvec::ArrayVec, core::iter...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `naga/src/back/hlsl/help.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.334)
- **Top Global Matches:** file_cluster_8: 11.334, file_cluster_3: 12.822, file_cluster_6: 23.93
- **Magnitude:** 1593.58 | **LOC:** 2333 | **CtrlFlow:** 32.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **24**; blast radius 0.52; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.3%), Mutation Surface (formerly State Flux) (35.0%), Connectivity (formerly Api Exposure) (31.1%)
- **Documentation Coverage:** 55.2239% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write_wrapped_constructor_function` **(Many-Argument Workhorses)** (Impact: 117.4)
    * *Intent:* /// Helper function that write wrapped function for `Expression::Compose` for structures.
  * `write_wrapped_image_query_function` **(Many-Argument Workhorses)** (Impact: 114.8)
    * *Intent:* /// Helper function that write wrapped function for `Expression::ImageQuery` /// /// <https://docs.m...
  * `write_wrapped_image_sample_function` **(Many-Argument Workhorses)** (Impact: 111.3)
  * `write_wrapped_math_functions` **(Many-Argument Workhorses)** (Impact: 106.7)
  * `write_wrapped_binary_ops` **(Many-Argument Workhorses)** (Impact: 103.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 29 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 23
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 591`, Structural Keywords (return/def/void/export) `structural_boundaries: 242`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 26`, State Mutation `state_mutation: 33`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 68`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 73`, Test Assertions `test: 2`, Immutability (const/readonly/final) `immutability_locks: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.52
  * `Betweenness (structural):` 9.6e-05 | `Closeness (structural):` 0.099026
  * `Imports (Out-Degree: 11):` alloc::format, core::fmt::Write, crate::ImageDimension, crate::ImageQuery, crate::ScalarKind, crate::arena::Handle, crate::back::COMPONENTS, crate::back::INDENT...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `wgpu-hal/src/vulkan/adapter.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.273)
- **Top Global Matches:** file_cluster_6: 7.273, file_cluster_8: 12.054, file_cluster_4: 13.878
- **Magnitude:** 1512.38 | **LOC:** 3366 | **CtrlFlow:** 12.6% | **Authorship Centralization:** 22.6%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **20**; blast radius 0.562; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (70.2%), Guard Balance (formerly Safety Score) (56.6%)
- **Documentation Coverage:** 71.1864% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_extensions_and_requested_features` **(Many-Argument Workhorses)** (Impact: 187.4)
    * *Intent:* /// `private_caps`: /// /// - The given `enabled_extensions` set must include all the extensions ///...
  * `device_from_raw` **(Many-Argument Workhorses)** (Impact: 187.0)
    * *Intent:* /// # Safety /// /// - `raw_device` must be created from this adapter. /// - `raw_device` must be cr...
  * `to_wgpu` **(Many-Argument Workhorses)** (Impact: 111.6)
    * *Intent:* /// Compute the wgpu [`Features`] and [`DownlevelFlags`] supported by a physical device. /// /// Giv...
  * `inspect` **(Many-Argument Workhorses)** (Impact: 110.4)
  * `get_required_extensions` **(Many-Argument Workhorses)** (Impact: 80.1)
    * *Intent:* /// Map `requested_features` to the list of Vulkan extension strings required to create the logical ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 146 instances
* *State Mutation (weighted view):* 483
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 271`, Structural Keywords (return/def/void/export) `structural_boundaries: 393`, Calls & Signatures With Arguments `args: 140`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 191`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 9`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 69`, Documentation Blocks `doc: 196`, Test Assertions `test: 2`, Locks & Synchronization `sync_locks: 7`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.562
  * `Betweenness (structural):` 0.002813 | `Closeness (structural):` 0.113871
  * `Imports (Out-Degree: 9):` alloc::borrow::ToOwned, alloc::boxed::Box, alloc::collections::BTreeMap, alloc::sync::Arc, alloc::vec::Vec, ash::ext, ash::google, ash::khr...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `naga/src/front/wgsl/parse/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.596)
- **Top Global Matches:** file_cluster_6: 9.596, file_cluster_4: 12.827, file_cluster_8: 17.145
- **Magnitude:** 1360.28 | **LOC:** 2409 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **35**; blast radius 0.644; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.8%), Mutation Surface (formerly State Flux) (74.4%), Guard Balance (formerly Safety Score) (58.5%)
- **Documentation Coverage:** 75.4717% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `global_decl` **(Many-Argument Workhorses)** (Impact: 233.8)
  * `statement` **(Many-Argument Workhorses)** (Impact: 164.7)
  * `parse` **(Many-Argument Workhorses)** (Impact: 77.5)
  * `function_decl` **(Many-Argument Workhorses)** (Impact: 55.3)
  * `variable_or_value_or_func_call_or_variable_updating_statement` **(Many-Argument Workhorses)** (Impact: 54.4)
    * *Intent:* /// Parses variable_or_value_statement, func_call_statement and variable_updating_statement. /// ///...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 176
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 427`, Structural Keywords (return/def/void/export) `structural_boundaries: 530`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 71`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 74`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 90`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.644
  * `Betweenness (structural):` 0.005617 | `Closeness (structural):` 0.128564
  * `Imports (Out-Degree: 16):` ast, conv, directive, lexer, number, alloc::boxed::Box, alloc::vec::Vec, crate::Arena...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `naga/src/back/spv/block.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.393)
- **Top Global Matches:** file_cluster_6: 5.393, file_cluster_8: 11.405, file_cluster_4: 12.939
- **Magnitude:** 1307.36 | **LOC:** 4232 | **CtrlFlow:** 8.7% | **Authorship Centralization:** 28.6%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **29**; blast radius 0.594; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (70.3%), Guard Balance (formerly Safety Score) (57.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (34.4%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cache_expression_value` **(Many-Argument Workhorses)** (Impact: 290.6)
    * *Intent:* /// Cache an expression for a value.
  * `write_block` **(Many-Argument Workhorses)** (Impact: 221.5)
    * *Intent:* /// Use `label_id` as the label for the SPIR-V entry point block. /// /// If control reaches the end...
  * `write_as_expression` **(Many-Argument Workhorses)** (Impact: 76.8)
    * *Intent:* /// Helper which focuses on generating the `As` expressions and the various conversions /// that nee...
  * `write_access_chain` **(Many-Argument Workhorses)** (Impact: 58.4)
    * *Intent:* /// Build an `OpAccessChain` instruction. /// /// Emit any needed bounds-checking expressions to `bl...
  * `write_checked_load` **(Many-Argument Workhorses)** (Impact: 47.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 47 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 43
* *State Mutation (weighted view):* 283
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 294`, Structural Keywords (return/def/void/export) `structural_boundaries: 599`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, Process Exit, Eval & Shell Execution `high_risk_execution: 44`, State Mutation `state_mutation: 189`, Commented-Out Code `dead_code: 10`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Documentation Blocks `doc: 212`, Test Assertions `test: 1`, Locks & Synchronization `sync_locks: 5`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.594
  * `Betweenness (structural):` 0.000606 | `Closeness (structural):` 0.098724
  * `Imports (Out-Degree: 16):` alloc::vec::Vec, arrayvec::ArrayVec, crate::DerivativeAxis, crate::DerivativeControl, crate::MathFunction, crate::RelationalFunction, crate::ScalarKind, crate::Statement...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `naga/src/front/glsl/builtins.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 5.603)
- **Top Global Matches:** file_cluster_3: 5.603, file_cluster_8: 20.245, file_cluster_6: 33.238
- **Magnitude:** 1126.9 | **LOC:** 2376 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **32**; blast radius 0.411; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.0%), Connectivity (formerly Api Exposure) (28.5%)
- **Documentation Coverage:** 27.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `call` **(Many-Argument Workhorses)** (Impact: 192.7)
    * *Intent:* /// Adds the necessary expressions and statements to the passed body and /// finally returns the fin...
  * `inject_standard_builtins` **(Many-Argument Workhorses)** (Impact: 181.2)
    * *Intent:* /// Injects the builtins into declaration that don't need any special variations
  * `inject_builtin` **(Many-Argument Workhorses)** (Impact: 180.1)
    * *Intent:* /// Inject builtins into the declaration /// /// This is done to not add a large startup cost and no...
  * `inject_common_builtin` **(Many-Argument Workhorses)** (Impact: 100.7)
    * *Intent:* /// Injects the builtins into declaration that can used either float or doubles
  * `coordinate_components` **(Many-Argument Workhorses)** (Impact: 60.4)
    * *Intent:* /// Helper function for texture calls, splits the vector argument into it's components
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 9 instances
* *Amplified Cascading Flux:* 57 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 14
* *State Mutation (weighted view):* 211
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 301`, Structural Keywords (return/def/void/export) `structural_boundaries: 278`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 23`, State Mutation `state_mutation: 97`, Commented-Out Code `dead_code: 12`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 37`, Test Assertions `test: 2`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.411
  * `Betweenness (structural):` 0.000415 | `Closeness (structural):` 0.111685
  * `Imports (Out-Degree: 8):` alloc::vec, alloc::vec::Vec, crate::BinaryOperator, crate::DerivativeAxis, crate::DerivativeControl, crate::Expression, crate::Handle, crate::ImageClass...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `wgpu/src/backend/wgpu_core.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.009)
- **Top Global Matches:** file_cluster_0: 8.009, file_cluster_15: 8.954, file_cluster_10: 9.853
- **Magnitude:** 1104.6 | **LOC:** 4037 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 22.2%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **56**; blast radius 2.093; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (76.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (59.7%), Guard Balance (formerly Safety Score) (48.1%)
- **Documentation Coverage:** 97.205% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_bind_group` **(Many-Argument Workhorses)** (Impact: 29.1)
  * `pop_error_scope` **(Defensive Guards)** (Impact: 19.3)
  * `handle_error_or_return_handler` **(Defensive Guards)** (Impact: 11.8)
    * *Intent:* /// Deliver the error to /// /// * the innermost error scope, if any, or /// * the uncaptured error ...
  * `print_tree` **(Defensive Guards)** (Impact: 10.9)
  * `handle_error_inner` **(Many-Argument Workhorses)** (Impact: 10.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 7 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 213`, Structural Keywords (return/def/void/export) `structural_boundaries: 589`, Calls & Signatures With Arguments `args: 290`, Function Declarations `func_start: 212`, Class / Struct Declarations `class_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 15`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 164`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 106`, Documentation Blocks `doc: 23`, Test Assertions `test: 1`, Locks & Synchronization `sync_locks: 20`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.093
  * `Betweenness (structural):` 0.004353 | `Closeness (structural):` 0.128054
  * `Imports (Out-Degree: 17):` thread_id, alloc::borrow::Cow, alloc::borrow::Cow::Borrowed, alloc::boxed::Box, alloc::format, alloc::string::String, alloc::string::ToString, alloc::sync::Arc...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `wgpu/src/backend/webgpu.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.657)
- **Top Global Matches:** file_cluster_12: 7.657, file_cluster_15: 8.564, file_cluster_0: 8.933
- **Magnitude:** 1102.52 | **LOC:** 4059 | **CtrlFlow:** 6.9% | **Authorship Centralization:** 30.4%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **59**; blast radius 2.455; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.3%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (59.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (55.8%)
- **Documentation Coverage:** 96.9325% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `begin_render_pass` **(Defensive Guards)** (Impact: 29.9)
  * `create_render_pipeline` **(Defensive Guards)** (Impact: 21.1)
  * `create_bind_group_layout` **(Many-Argument Workhorses)** (Impact: 17.8)
  * `create_shader_module` **(Many-Argument Workhorses)** (Impact: 16.9)
  * `request_adapter` **(Defensive Guards)** (Impact: 12.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 7 instances
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 3 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 42
* *Manual Memory Allocation (weighted view):* 7
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 235`, Structural Keywords (return/def/void/export) `structural_boundaries: 587`, Calls & Signatures With Arguments `args: 277`, Function Declarations `func_start: 235`, Class / Struct Declarations `class_start: 34`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, Process Exit, Eval & Shell Execution `high_risk_execution: 49`, State Mutation `state_mutation: 12`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 11`, Duplicated Logic `duplicate_logic: 66`
* *Architecture:* Public / Exported Surface `api: 141`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 75`, Documentation Blocks `doc: 81`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.455
  * `Betweenness (structural):` 0.10091 | `Closeness (structural):` 0.128393
  * `Imports (Out-Degree: 65):` defined_non_null_js_value, ext_bindings, webgpu_sys, alloc::boxed::Box, alloc::format, alloc::rc::Rc, alloc::string::String, alloc::string::ToString...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `wgpu-hal/src/vulkan/device.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.378)
- **Top Global Matches:** file_cluster_4: 7.378, file_cluster_12: 8.039, file_cluster_15: 8.724
- **Magnitude:** 1058.46 | **LOC:** 2827 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **20**; blast radius 0.788; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (73.8%), Guard Balance (formerly Safety Score) (54.3%)
- **Documentation Coverage:** 91.8519% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_render_pipeline` **(Many-Argument Workhorses)** (Impact: 68.2)
  * `compile_stage` **(Many-Argument Workhorses)** (Impact: 57.0)
  * `create_bind_group_layout` **(Many-Argument Workhorses)** (Impact: 35.7)
  * `error_if_would_oom_on_resource_allocation` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `make_render_pass` **(Many-Argument Workhorses)** (Impact: 30.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 70 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 244
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 223`, Structural Keywords (return/def/void/export) `structural_boundaries: 481`, Calls & Signatures With Arguments `args: 115`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 104`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 58`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Documentation Blocks `doc: 48`, Locks & Synchronization `sync_locks: 20`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.788
  * `Betweenness (structural):` 0.00276 | `Closeness (structural):` 0.113915
  * `Imports (Out-Degree: 7):` alloc::borrow::ToOwned, alloc::collections::BTreeMap, alloc::ffi::CString, alloc::sync::Arc, alloc::vec::Vec, arrayvec::ArrayVec, ash::ext, ash::vk...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `wgpu-hal/src/dx12/device.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.342)
- **Top Global Matches:** file_cluster_4: 6.342, file_cluster_6: 8.356, file_cluster_12: 13.033
- **Magnitude:** 958.38 | **LOC:** 2655 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 22.2%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **37**; blast radius 0.522; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (74.8%), Connectivity (formerly Api Exposure) (72.5%), Guard Balance (formerly Safety Score) (54.2%)
- **Documentation Coverage:** 99.0291% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_pipeline_layout` **(Many-Argument Workhorses)** (Impact: 121.0)
  * `create_render_pipeline` **(Many-Argument Workhorses)** (Impact: 74.7)
  * `new` **(Many-Argument Workhorses)** (Impact: 67.3)
  * `create_bind_group` **(Many-Argument Workhorses)** (Impact: 52.8)
  * `load_shader` **(Many-Argument Workhorses)** (Impact: 52.6)
    * *Intent:* /// When generating the vertex shader, the fragment stage must be passed if it exists! /// Otherwise...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 52 instances
* *State Mutation (weighted view):* 201
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 218`, Structural Keywords (return/def/void/export) `structural_boundaries: 350`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 53`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 97`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 50`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Documentation Blocks `doc: 3`, Test Assertions `test: 6`, Locks & Synchronization `sync_locks: 15`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.522
  * `Betweenness (structural):` 0.004759 | `Closeness (structural):` 0.114498
  * `Imports (Out-Degree: 18):` alloc::borrow::Cow, alloc::borrow::ToOwned, alloc::string::String, alloc::string::ToString, alloc::sync::Arc, alloc::vec::Vec, arrayvec::ArrayVec, bytemuck::TransparentWrapper...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `naga/src/front/glsl/functions.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.435)
- **Top Global Matches:** file_cluster_8: 10.435, file_cluster_3: 14.938, file_cluster_6: 22.539
- **Magnitude:** 903.36 | **LOC:** 1624 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **38**; blast radius 0.368; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.6%), Complexity Load (formerly Cognitive Load) (14.3%)
- **Documentation Coverage:** 52.9412% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `function_call` **(Many-Argument Workhorses)** (Impact: 167.6)
  * `constructor_single` **(Many-Argument Workhorses)** (Impact: 95.6)
  * `process_lhs_argument` **(Many-Argument Workhorses)** (Impact: 80.5)
    * *Intent:* /// Processes a function call argument that appears in place of an output /// parameter.
  * `matrix_one_arg` **(Many-Argument Workhorses)** (Impact: 79.3)
  * `constructor_many` **(Many-Argument Workhorses)** (Impact: 46.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 59 instances
* *State Mutation (weighted view):* 204
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 205`, Structural Keywords (return/def/void/export) `structural_boundaries: 245`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 86`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 58`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.368
  * `Betweenness (structural):` 5.8e-05 | `Closeness (structural):` 0.110288
  * `Imports (Out-Degree: 13):` ScalarKind::*, alloc::format, alloc::string::String, alloc::string::ToString, alloc::vec, alloc::vec::Vec, core::cmp::Ordering, core::iter...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `wgpu-core/src/device/global.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.963)
- **Top Global Matches:** file_cluster_0: 7.963, file_cluster_15: 8.319, file_cluster_4: 9.083
- **Magnitude:** 832.68 | **LOC:** 2127 | **CtrlFlow:** 11.1% | **Authorship Centralization:** 38.5%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **57**; blast radius 0.477; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (53.5%), Guard Balance (formerly Safety Score) (47.9%)
- **Documentation Coverage:** 73.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `device_create_general_render_pipeline` **(Many-Argument Workhorses)** (Impact: 77.2)
  * `device_create_bind_group` **(Many-Argument Workhorses)** (Impact: 53.4)
  * `device_create_compute_pipeline` **(Many-Argument Workhorses)** (Impact: 38.1)
  * `resolve_entry` **(Many-Argument Workhorses)** (Impact: 33.8)
  * `device_create_pipeline_layout` **(Many-Argument Workhorses)** (Impact: 23.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 21 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 181`, Structural Keywords (return/def/void/export) `structural_boundaries: 453`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 72`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 27`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 68`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`, Documentation Blocks `doc: 106`, Test Assertions `test: 1`, Locks & Synchronization `sync_locks: 40`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.477
  * `Betweenness (structural):` 0.000488 | `Closeness (structural):` 0.116516
  * `Imports (Out-Degree: 21):` alloc::borrow::Cow, alloc::boxed::Box, alloc::string::String, alloc::sync::Arc, alloc::vec::Vec, core::ptr::NonNull, core::sync::atomic::Ordering, crate::Label...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `naga/src/front/glsl/context.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.109)
- **Top Global Matches:** file_cluster_0: 8.109, file_cluster_4: 8.672, file_cluster_15: 9.063
- **Magnitude:** 802.14 | **LOC:** 1550 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **37**; blast radius 0.53; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (60.6%), Mutation Surface (formerly State Flux) (60.4%), Guard Balance (formerly Safety Score) (51.9%)
- **Documentation Coverage:** 54.902% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lower_inner` **(Many-Argument Workhorses)** (Impact: 432.0)
    * *Intent:* /// Internal implementation of [`lower`](Self::lower)
  * `add_function_arg` **(Many-Argument Workhorses)** (Impact: 26.8)
    * *Intent:* /// Add function argument to current scope
  * `add_global` **(Many-Argument Workhorses)** (Impact: 23.8)
  * `binary_implicit_conversion` **(Many-Argument Workhorses)** (Impact: 23.4)
  * `lower_store` **(Many-Argument Workhorses)** (Impact: 20.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 30 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 102
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 211`, Structural Keywords (return/def/void/export) `structural_boundaries: 240`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 42`, Commented-Out Code `dead_code: 4`
* *Architecture:* Public / Exported Surface `api: 41`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 75`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.53
  * `Betweenness (structural):` 0.000825 | `Closeness (structural):` 0.111301
  * `Imports (Out-Degree: 17):` alloc::format, alloc::string::String, alloc::vec::Vec, core::ops::Index, crate::AddressSpace, crate::Arena, crate::BinaryOperator, crate::Block...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `wgpu-hal/src/gles/command.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.04)
- **Top Global Matches:** file_cluster_15: 8.04, file_cluster_4: 8.285, file_cluster_12: 8.293
- **Magnitude:** 780.42 | **LOC:** 1310 | **CtrlFlow:** 10.7% | **Authorship Centralization:** 16.7%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.391; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (75.6%), Guard Balance (formerly Safety Score) (65.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `begin_render_pass` **(Many-Argument Workhorses)** (Impact: 70.7)
    * *Intent:* // render
  * `set_render_pipeline` **(Many-Argument Workhorses)** (Impact: 47.1)
  * `rebind_vertex_data` **(Many-Argument Workhorses)** (Impact: 28.9)
  * `set_bind_group` **(Many-Argument Workhorses)** (Impact: 18.6)
  * `transition_textures` **(Generic / Templated Code)** (Impact: 11.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 82 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 12
* *State Mutation (weighted view):* 308
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 189`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 13`, State Mutation `state_mutation: 144`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 49`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.391
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.113648
  * `Imports (Out-Degree: 3):` alloc::string::String, arrayvec::ArrayVec, core::mem, core::ops::Range, crate::CommandEncoder, super::Command, super::conv
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `naga/src/valid/function.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.221)
- **Top Global Matches:** file_cluster_6: 7.221, file_cluster_4: 12.032, file_cluster_8: 14.62
- **Magnitude:** 765.24 | **LOC:** 1933 | **CtrlFlow:** 12.9% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **22**; blast radius 0.837; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.9%), Mutation Surface (formerly State Flux) (40.2%), Connectivity (formerly Api Exposure) (26.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validate_block_impl` **(Many-Argument Workhorses)** (Impact: 321.4)
  * `validate_atomic` **(Many-Argument Workhorses)** (Impact: 102.0)
  * `validate_function` **(Many-Argument Workhorses)** (Impact: 60.0)
  * `validate_call` **(Many-Argument Workhorses)** (Impact: 37.3)
  * `validate_subgroup_gather` **(Many-Argument Workhorses)** (Impact: 32.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 223`, Structural Keywords (return/def/void/export) `structural_boundaries: 249`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 35`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 3`, Locks & Synchronization `sync_locks: 9`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.837
  * `Betweenness (structural):` 5.1e-05 | `Closeness (structural):` 0.135826
  * `Imports (Out-Degree: 14):` alloc::format, alloc::string::String, crate::AddressSpace, crate::CollectiveOperation, crate::Expression, crate::ScalarKind, crate::Statement, crate::SubgroupOperation...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `wgpu-hal/src/metal/command.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.609)
- **Top Global Matches:** file_cluster_12: 7.609, file_cluster_5: 8.443, file_cluster_4: 10.113
- **Magnitude:** 751.98 | **LOC:** 1919 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 14.3%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **47**; blast radius 0.487; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (71.2%), Guard Balance (formerly Safety Score) (56.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (52.3%)
- **Documentation Coverage:** 99.1597% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `begin_render_pass` **(Many-Argument Workhorses)** (Impact: 75.3)
    * *Intent:* // render
  * `update_bind_group_state` **(Many-Argument Workhorses)** (Impact: 41.8)
    * *Intent:* /// Updates the bindings for a single shader stage, called in `set_bind_group`.
  * `set_render_pipeline` **(Many-Argument Workhorses)** (Impact: 37.1)
  * `set_immediates` **(Many-Argument Workhorses)** (Impact: 25.8)
  * `set_bind_group` **(Many-Argument Workhorses)** (Impact: 22.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 26 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 10
* *State Mutation (weighted view):* 101
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 175`, Structural Keywords (return/def/void/export) `structural_boundaries: 308`, Calls & Signatures With Arguments `args: 88`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 59`, Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 49`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 51`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 65`, Documentation Blocks `doc: 5`, Test Assertions `test: 16`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.487
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.113515
  * `Imports (Out-Degree: 5):` alloc::borrow::Cow, alloc::borrow::ToOwned, alloc::sync::Arc, alloc::vec::Vec, core::ops::Range, core::ptr::NonNull, core::sync::atomic, crate::CommandEncoder...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `wgpu-core/src/command/render_command.rs` (RUST) | Magnitude: 19.02 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 88), Documentation Blocks (doc: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Decorators, Annotations & Attributes (decorators: 5)
- `wgpu-core/src/command/allocator.rs` (RUST) | Magnitude: 16.4 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Documentation Blocks (doc: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Locks & Synchronization (sync_locks: 6)
- `tests/tests/wgpu-gpu/texture_view_creation.rs` (RUST) | Magnitude: 9.04 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Variable Declarations (core_var_decl: 9), Calls & Signatures With Arguments (args: 8)
- `wgpu-core/src/limits.rs` (RUST) | Magnitude: 74.96 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 368), Structural Keywords (return/def/void/export) (structural_boundaries: 90), Documentation Blocks (doc: 68), Variable Declarations (core_var_decl: 27)
- `deno_webgpu/buffer.rs` (RUST) | Magnitude: 133.06 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 197), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Decorators, Annotations & Attributes (decorators: 36), Public / Exported Surface (api: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `tests/tests/wgpu-gpu/image_atomics/mod.rs` (RUST) | Magnitude: 21.08 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 193), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Variable Declarations (core_var_decl: 24), snake_case Names (design_snake_case: 18)
- `tests/tests/wgpu-gpu/write_texture.rs` (RUST) | Magnitude: 17.06 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 301), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Variable Declarations (core_var_decl: 31), snake_case Names (design_snake_case: 27)
- `tests/tests/wgpu-gpu/oom.rs` (RUST) | Magnitude: 74.2 | Delta: **0.141** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 194), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Variable Declarations (core_var_decl: 33), snake_case Names (design_snake_case: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `wgpu-core/src/timestamp_normalization/mod.rs` (RUST) | Magnitude: 95.22 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 306), Structural Keywords (return/def/void/export) (structural_boundaries: 61), Documentation Blocks (doc: 42), Variable Declarations (core_var_decl: 28)
- `tests/tests/wgpu-gpu/oob_indexing.rs` (RUST) | Magnitude: 38.84 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 388), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Variable Declarations (core_var_decl: 39), snake_case Names (design_snake_case: 37)
- `wgpu-info/src/texture.rs` (RUST) | Magnitude: 18.18 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 81), Branches & Conditionals (branch: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Test Assertions (test: 5)
- `tests/tests/wgpu-validation/api/experimental.rs` (RUST) | Magnitude: 13.16 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9)
- `wgpu-core/src/command/bind.rs` (RUST) | Magnitude: 228.08 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 437), Structural Keywords (return/def/void/export) (structural_boundaries: 68), Branches & Conditionals (branch: 48), Calls & Signatures With Arguments (args: 33)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `deno_webgpu/device.rs` (RUST) | Magnitude: 222.6 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 854), Structural Keywords (return/def/void/export) (structural_boundaries: 129), Decorators, Annotations & Attributes (decorators: 84), Calls & Signatures With Arguments (args: 57)
- `tests/tests/wgpu-gpu/scissor_tests/mod.rs` (RUST) | Magnitude: 24.08 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 155), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 11)
- `examples/features/src/lib.rs` (RUST) | Magnitude: 42.26 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Public / Exported Surface (api: 36), Decorators, Annotations & Attributes (decorators: 6)
- `wgpu-hal/src/auxil/mod.rs` (RUST) | Magnitude: 91.14 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 147), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Public / Exported Surface (api: 33), Variable Declarations (core_var_decl: 26)
- `wgpu-types/src/assertions.rs` (RUST) | Magnitude: 15.84 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 18), Space Indentation (indent_spaces: 18), Decorators, Annotations & Attributes (decorators: 12), Test Assertions (test: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `wgpu-hal/src/gles/conv.rs` (RUST) | Magnitude: 89.78 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 371), Branches & Conditionals (branch: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Calls & Signatures With Arguments (args: 16)
- `naga/src/proc/overloads/constructor_set.rs` (RUST) | Magnitude: 30.3 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 126), Documentation Blocks (doc: 20), Variable Declarations (core_var_decl: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 14)
- `tests/tests/wgpu-gpu/primitive_index.rs` (RUST) | Magnitude: 36.8 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 114), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 9), Calls & Signatures With Arguments (args: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `naga/src/back/spv/layout.rs` (RUST) | Magnitude: 97.38 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 164), Structural Keywords (return/def/void/export) (structural_boundaries: 61), State Mutation (state_mutation: 32), Variable Declarations (core_var_decl: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `wgpu/src/backend/webgpu/webgpu_sys/mod.rs` (RUST) | Magnitude: 147.12 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 255), Imports & Includes (import: 128), Public / Exported Surface (api: 127), Documentation Blocks (doc: 3)
- `tests/tests/wgpu-validation/api/mod.rs` (RUST) | Magnitude: 15.26 | Delta: **0.188** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/tests/wgpu-gpu/external_texture/mod.rs` (RUST) | Magnitude: 55.32 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 898), Variable Declarations (core_var_decl: 118), Structural Keywords (return/def/void/export) (structural_boundaries: 113), snake_case Names (design_snake_case: 110)
- `tests/tests/wgpu-gpu/queue_transfer.rs` (RUST) | Magnitude: 6.64 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 132), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 9), Calls & Signatures With Arguments (args: 6)
- `wgpu/src/backend/webgpu/webgpu_sys/gen_GpuVertexFormat.rs` (RUST) | Magnitude: 17.08 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Variable Declarations (core_var_decl: 41), PascalCase Names (design_pascal_case: 41), Decorators, Annotations & Attributes (decorators: 10)
- `naga/src/front/type_gen.rs` (RUST) | Magnitude: 114.62 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 547), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Documentation Blocks (doc: 42), State Mutation (state_mutation: 35)
- `tests/tests/wgpu-gpu/occlusion_query/mod.rs` (RUST) | Magnitude: 7.94 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 111), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `wgpu-info/src/human.rs` (RUST) | Magnitude: 293.62 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 266), Branches & Conditionals (branch: 121), Documentation Blocks (doc: 76), Structural Keywords (return/def/void/export) (structural_boundaries: 39)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `tests/tests/wgpu-gpu/subgroup_operations/mod.rs` (RUST) | Magnitude: 6.0 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 112), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Variable Declarations (core_var_decl: 17), snake_case Names (design_snake_case: 16)
- `wgpu/src/util/spirv.rs` (RUST) | Magnitude: 61.58 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 112), Documentation Blocks (doc: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Decorators, Annotations & Attributes (decorators: 19)
- `examples/standalone/02_hello_window/src/main.rs` (RUST) | Magnitude: 35.18 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 140), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Variable Declarations (core_var_decl: 18), snake_case Names (design_snake_case: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `wgpu-core/src/command/transfer.rs` (RUST) | Magnitude: 533.48 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1161), Structural Keywords (return/def/void/export) (structural_boundaries: 181), Branches & Conditionals (branch: 133), Variable Declarations (core_var_decl: 91)
- `naga/src/back/spv/mesh_shader.rs` (RUST) | Magnitude: 357.02 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 898), Structural Keywords (return/def/void/export) (structural_boundaries: 180), Variable Declarations (core_var_decl: 117), snake_case Names (design_snake_case: 110)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `examples/standalone/custom_backend/src/main.rs` (RUST) | Magnitude: 7.38 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8)
- `tests/tests/wgpu-gpu/life_cycle.rs` (RUST) | Magnitude: 16.58 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 177), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Variable Declarations (core_var_decl: 24), snake_case Names (design_snake_case: 20)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `wgpu-hal/src/metal/mod.rs` -> Churn: **64.41%** | Cog Load: 8.8071% | Debt: 55.7689%
- `.github/workflows/ci.yml` -> Churn: **61.7%** | Cog Load: 4.6922% | Debt: 70.2941%
- `wgpu/src/backend/webgpu.rs` -> Churn: **55.75%** | Cog Load: 5.9391% | Debt: 99.2531%
- `wgpu-hal/src/noop/mod.rs` -> Churn: **52.34%** | Cog Load: 5.948% | Debt: 99.9997%
- `naga/src/back/spv/mod.rs` -> Churn: **50.9%** | Cog Load: 3.0255% | Debt: 91.1157%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `naga/src/back/hlsl/ray.rs` -> **Vecvec** (100.0% isolated ownership) | Magnitude: 667.32
- `wgpu-hal/src/gles/queue.rs` -> **Opstic** (100.0% isolated ownership) | Magnitude: 531.24
- `wgpu-core/src/track/texture.rs` -> **Niklas Eicker** (100.0% isolated ownership) | Magnitude: 495.02
- `naga/src/back/spv/ray/query.rs` -> **Vecvec** (100.0% isolated ownership) | Magnitude: 409.42
- `naga/src/front/glsl/parser/declarations.rs` -> **06wj** (100.0% isolated ownership) | Magnitude: 407.46

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `wgpu/src/api/instance.rs` -> **Severity: 7.29** (Bridge: 0.0777 * Flux: 93.8426%)
- `naga/src/span.rs` -> **Severity: 2.001** (Bridge: 0.0861 * Flux: 23.2334%)
- `naga/src/front/glsl/mod.rs` -> **Severity: 1.032** (Bridge: 0.0118 * Flux: 87.6926%)
- `wgpu/src/backend/webgpu.rs` -> **Severity: 1.009** (Bridge: 0.1009 * Flux: 9.9953%)
- `wgpu/src/api/device.rs` -> **Severity: 0.951** (Bridge: 0.0972 * Flux: 9.7878%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `wgpu/src/api/blas.rs` -> **Severity: 12.118** (Embedded: 0.1631 * Error Risk: 74.3038%)
- `wgpu-types/src/texture/format.rs` -> **Severity: 10.388** (Embedded: 0.1615 * Error Risk: 64.316%)
- `naga/src/arena/range.rs` -> **Severity: 10.007** (Embedded: 0.1893 * Error Risk: 52.8657%)
- `naga/src/arena/handle.rs` -> **Severity: 9.412** (Embedded: 0.1893 * Error Risk: 49.717%)
- `wgpu-types/src/transfers.rs` -> **Severity: 9.178** (Embedded: 0.1723 * Error Risk: 53.2686%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `naga/src/ir/mod.rs` -> **Severity: 2216.8** (Blast Radius: 22.168 * Doc Risk: 100.0%)
- `wgpu/src/api/mod.rs` -> **Severity: 1723.75** (Blast Radius: 34.475 * Doc Risk: 50.0%)
- `naga/src/arena/handle.rs` -> **Severity: 1450.527** (Blast Radius: 21.2 * Doc Risk: 68.4211%)
- `wgpu-hal/src/lib.rs` -> **Severity: 1005.176** (Blast Radius: 17.28 * Doc Risk: 58.1699%)
- `wgpu-core/src/resource.rs` -> **Severity: 764.362** (Blast Radius: 9.873 * Doc Risk: 77.4194%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 236 literal sites + 2 sites through wrappers = 238
- **`panics_and_aborts`:** 802 literal sites + 11 sites through wrappers = 813

- `get_unexpected_err` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `wgpu-hal/src/vulkan/mod.rs`
- `handle_unexpected` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `wgpu-hal/src/vulkan/device.rs`
- `exit_with_help` (function, debug_prints, primitive): 2 call sites in 1 files -- `wgpu-info/src/cli.rs`
- `exit_with_help` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `wgpu-info/src/cli.rs`
- `default_error_handler` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `wgpu/src/backend/wgpu_core.rs`
- `force_unlock_read` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `wgpu-core/src/snatch.rs`
- `get_lost_err` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `wgpu-hal/src/vulkan/mod.rs`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 43100 call pairs -- scoped 27.4%, unique 0.0%, ambiguous 23.3%, external 49.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 42943 | 27.5% | 0.0% | 23.4% | 49.1% |
| javascript | 142 | 0.7% | 0.0% | 0.0% | 99.3% |
| html | 10 | 0.0% | 0.0% | 0.0% | 100.0% |
| shell | 5 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 710 source files by call graph, 0 headers by include count, 185 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `wgpu-core/src/lib.rs` | 85 | 204 | 230 |
| `naga/src/span.rs` | 71 (+18 possible) | 130 | 156 |
| `wgpu-types/src/lib.rs` | 63 (+10 possible) | 86 | 19 |
| `naga/src/proc/constant_evaluator.rs` | 56 (+8 possible) | 117 | 291 |
| `wgpu/src/api/buffer.rs` | 50 (+110 possible) | 65 | 101 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| wasm_bindgen | 137 | 139 | 0 |
| wgpu_test | 104 | 485 | 0 |
| wgt | 64 | 365 | 0 |
| thiserror | 38 | 38 | 0 |
| serde | 29 | 56 | 0 |
| arrayvec | 26 | 26 | 0 |
| parking_lot | 25 | 36 | 0 |
| deno_core | 24 | 155 | 0 |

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
