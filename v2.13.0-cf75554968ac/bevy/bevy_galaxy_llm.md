# ARCHITECTURAL_BRIEF: bevy
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/bevyengine/bevy.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2177 analyzed artifact(s), 398512 LOC.
- **Load-bearing artifact:** `crates/bevy_app/src/app.rs` -- 638 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `examples/README.md` -- pulls in 404 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `crates/bevy_pbr/src/render/mesh.rs` at magnitude 1870.14 (structural weight, not risk).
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
| Total Artifacts | 2899 |
| Analyzed Artifacts (Scanned) | 2177 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 722 |
| Total LOC | 398512 |
| Volatility Index | 0.003 |
| % Scanned of codebase = | 75.1% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5474 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1649 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 46.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.8188 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 29 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUST | 1744 | 395489 | 80.1% |
| MARKDOWN | 194 | 0 | 8.9% |
| PLAINTEXT | 144 | 0 | 6.6% |
| XML | 53 | 2 | 2.4% |
| YAML | 18 | 1988 | 0.8% |
| GROOVY | 6 | 140 | 0.3% |
| SHELL | 3 | 288 | 0.1% |
| JAVASCRIPT | 2 | 36 | 0.1% |
| TYPESCRIPT | 2 | 83 | 0.1% |
| GLSL | 2 | 43 | 0.1% |
| HTML | 2 | 144 | 0.1% |
| MAKEFILE | 2 | 21 | 0.1% |
| JAVA | 2 | 52 | 0.1% |
| BATCH | 2 | 132 | 0.1% |
| JSON | 1 | 94 | 0.0% |

## 4.1 SOURCE ENCODINGS
All 2177 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Generic / Templated Code Files 24%, Data / Markup / Trivial 22%, State Mutators Files 17%, Large Core Modules (3) 15%, Declarative / Non-Code 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1837 | 84.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 338 | 15.5% |
| Static: Minified & Vendor Opaque Mass | 2 | 0.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 722*

**Composition by Extension & Reason:**
- `.png`: 237x Excluded (Explicitly Denied Extension: '.png')
- `.wgsl`: 155x Unsupported Format (.wgsl), 37x Excluded (Unsupported Extension: '.wgsl')
- `.toml`: 90x Unsupported Format (.toml), 8x Excluded (Unsupported Extension: '.toml'), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.stderr`: 41x Excluded (Unsupported Extension: '.stderr'), 3x Unsupported Format (.stderr)
- `.ktx2`: 20x Excluded (Unsupported Extension: '.ktx2'), 6x Excluded (Binary Format Detected)
- `no_extension`: 13x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Unsupported Format (.undeterminable)
- `.glb`: 14x Excluded (Unsupported Extension: '.glb')
- `.gltf`: 14x Excluded (Explicitly Denied Extension: '.gltf')
- `.ron`: 12x Excluded (Unsupported Extension: '.ron')
- `.bin`: 11x Excluded (Unsupported Extension: '.bin')
- `.ttf`: 9x Excluded (Explicitly Denied Extension: '.ttf')
- `.jpg`: 8x Excluded (Explicitly Denied Extension: '.jpg')
- `.patch`: 7x Unsupported Format (.patch)
- `.md`: 5x Excluded (ignored directory: docs)
- `.ogg`: 4x Excluded (Explicitly Denied Extension: '.ogg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 80.8 | 7.8 | 5.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 92.0 | 34.9 | 48.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 11.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 18.3 | 2.4 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 99.5 | 32.2 | 29.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 21.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 17.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 18.3 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 4.7 | 1.0 | 0.2 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 90.7 | 12.6 | 6.9 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 54.6 | 57.1 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 3438 | 628 | 4 | `crates/bevy_image/src/image.rs` |
| cleanup | 128 | 57 | 0 | `examples/math/render_primitives.rs` |
| guards | 7865 | 1113 | 10 | `crates/bevy_color/src/palettes/tailwind.rs` |
| danger | 5611 | 765 | 6 | `crates/bevy_reflect/src/lib.rs` |
| concurrency | 5650 | 727 | 6 | `crates/bevy_asset/src/processor/mod.rs` |
| connectivity | 22320 | 1615 | 28 | `crates/bevy_ui/src/ui_node.rs` |
| io | 130 | 47 | 0 | `tools/example-showcase/src/main.rs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 12 | 9 | 0 | `crates/bevy_pbr/src/render/mesh.rs` |
| time | 394 | 91 | 0 | `crates/bevy_time/src/virt.rs` |
| serialization | 18 | 9 | 0 | `crates/bevy_remote/src/http.rs` |
| regex | 9 | 5 | 0 | `examples/mobile/android_example/gradlew` |
| events | 1019 | 280 | 1 | `crates/bevy_asset/src/processor/mod.rs` |
| tests | 9777 | 386 | 7 | `crates/bevy_reflect/src/lib.rs` |
| docs | 94992 | 1477 | 116 | `crates/bevy_ecs/src/system/query.rs` |
| debt | 2795 | 501 | 3 | `crates/bevy_ecs/src/query/fetch.rs` |
| mutation | 41674 | 1532 | 51 | `crates/bevy_pbr/src/render/mesh.rs` |
| dead_code | 1184 | 222 | 1 | `crates/bevy_ecs/src/system/mod.rs` |
| credential | 8 | 3 | 0 | `.github/start-wasm-example/package-lock.json` |
| threat | 127 | 95 | 0 | `examples/stress_tests/many_buttons.rs` |
| ml_ai | 5506 | 602 | 6 | `crates/bevy_math/src/ops.rs` |
| ui | 5 | 1 | 0 | `docs-rs/trait-tags.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.1111**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tools/example-showcase/src/main.rs` (Hits: 30)
- `crates/bevy_asset/src/io/file/sync_file_asset.rs` (Hits: 17)
- `crates/bevy_settings/src/store_fs.rs` (Hits: 5)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **app.rs** (`crates/bevy_app/src/app.rs`) — 638 inbound connections
2. **mod.rs** (`crates/bevy_ecs/src/system/commands/mod.rs`) — 547 inbound connections
3. **lib.rs** (`crates/bevy_internal/src/lib.rs`) — 434 inbound connections
4. **mod.rs** (`crates/bevy_ecs/src/schedule/mod.rs`) — 407 inbound connections
5. **mod.rs** (`crates/bevy_ecs/src/world/mod.rs`) — 316 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **README.md** (`examples/README.md`) — 404 outbound dependencies
2. **lib.rs** (`crates/bevy_ecs/src/lib.rs`) — 164 outbound dependencies
3. **mesh.rs** (`crates/bevy_pbr/src/render/mesh.rs`) — 162 outbound dependencies
4. **mod.rs** (`crates/bevy_render/src/render_resource/mod.rs`) — 161 outbound dependencies
5. **mod.rs** (`crates/bevy_ecs/src/world/mod.rs`) — 151 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `prepare_lights` **(Many-Argument Workhorses)** (@ `crates/bevy_pbr/src/render/light.rs`) -> Impact: **323.3** | LOC: 986
- `assign_objects_to_clusters` **(Many-Argument Workhorses)** (@ `crates/bevy_light/src/cluster/assign.rs`) -> Impact: **313.4** | LOC: 640
  * *Intent:* /// Clusters point lights, spot lights, light probes, and decals. /// /// NOTE: Run this before `update_point_light_frusta`!
- `ktx2_dfd_header_to_texture_format` **(Many-Argument Workhorses)** (@ `crates/bevy_image/src/ktx2.rs`) -> Impact: **312.1** | LOC: 721
  * *Intent:* /// Reads the [`TextureFormat`] from a KTX2 data format descriptor header. /// /// # Errors /// /// Returns an error for invalid or unsupported textur...
- `load_gltf` **(Many-Argument Workhorses)** (@ `crates/bevy_gltf/src/loader/mod.rs`) -> Impact: **298.6** | LOC: 918
  * *Intent:* /// Loads an entire glTF file.
- `load_node` **(Many-Argument Workhorses)** (@ `crates/bevy_gltf/src/loader/mod.rs`) -> Impact: **219.9** | LOC: 399
  * *Intent:* /// Loads a glTF node.
- `example_control_system` **(Many-Argument Workhorses)** (@ `examples/3d/transmission.rs`) -> Impact: **205.9** | LOC: 218
- `derive_as_bind_group` **(Many-Argument Workhorses)** (@ `crates/bevy_render/macros/src/as_bind_group.rs`) -> Impact: **198.3** | LOC: 1082
- `prepare_uinodes` **(Many-Argument Workhorses)** (@ `crates/bevy_ui_render/src/lib.rs`) -> Impact: **196.1** | LOC: 404
- `changed_windows` **(Many-Argument Workhorses)** (@ `crates/bevy_winit/src/system.rs`) -> Impact: **181.3** | LOC: 295
  * *Intent:* /// Propagates changes from [`Window`] entities to the [`winit`] backend. /// /// # Notes /// /// - [`Window::present_mode`] and [`Window::composite_a...
- `specialize` **(Many-Argument Workhorses)** (@ `crates/bevy_pbr/src/render/mesh.rs`) -> Impact: **178.5** | LOC: 370

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `examples/3d` | 66 | 7357.12 | 15.86% | 0.0% |
| `crates/bevy_pbr/src/render` | 9 | 4857.94 | 7.87% | 6.05% |
| `crates/bevy_ecs/src/query` | 11 | 3669.76 | 6.62% | 36.52% |
| `crates/bevy_reflect/src` | 24 | 3292.72 | 4.55% | 35.45% |
| `crates/bevy_ecs/src/entity` | 13 | 3093.04 | 5.13% | 68.93% |
| `crates/bevy_asset/src` | 16 | 2938.36 | 6.04% | 19.39% |
| `crates/bevy_ecs/src/system` | 15 | 2858.68 | 6.69% | 44.67% |
| `crates/bevy_pbr/src` | 13 | 2761.34 | 5.75% | 3.68% |
| `crates/bevy_ecs/src/schedule` | 10 | 2642.76 | 6.97% | 34.87% |
| `crates/bevy_ui_render/src` | 10 | 2472.78 | 11.99% | 14.73% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `crates/bevy_audio/src/sinks.rs` -> **100.0%** Exposure
- `crates/bevy_core_pipeline/src/deferred/mod.rs` -> **100.0%** Exposure
- `crates/bevy_core_pipeline/src/prepass/mod.rs` -> **100.0%** Exposure
- `crates/bevy_ecs/src/bundle/mod.rs` -> **100.0%** Exposure
- `crates/bevy_ecs/src/component/mod.rs` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `benches/benches/bevy_ecs/components/add_remove_big_sparse_set.rs` -> **100.0%** Exposure
- `benches/benches/bevy_ecs/components/add_remove_big_table.rs` -> **100.0%** Exposure
- `benches/benches/bevy_ecs/components/add_remove_sparse_set.rs` -> **100.0%** Exposure
- `benches/benches/bevy_ecs/components/add_remove_table.rs` -> **100.0%** Exposure
- `benches/benches/bevy_ecs/empty_archetypes.rs` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `crates/bevy_ecs/src/query/fetch.rs` -> **0** Orphaned Functions | **154** Duplicates
- `crates/bevy_ecs/src/system/mod.rs` -> **86** Orphaned Functions | **2** Duplicates
- `crates/bevy_ecs/src/schedule/executor/mod.rs` -> **50** Orphaned Functions | **18** Duplicates
- `crates/bevy_ecs/src/world/entity_access/mod.rs` -> **68** Orphaned Functions | **0** Duplicates
- `crates/bevy_ecs/src/world/mod.rs` -> **63** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `9` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `28020` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `crates/bevy_pbr/src/render/mesh.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.351)
- **Top Global Matches:** file_cluster_4: 8.351, file_cluster_0: 9.733, file_cluster_15: 10.865
- **Magnitude:** 1870.14 | **LOC:** 4764 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 31.4%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **162**; blast radius 0.137; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (90.7%), Connectivity (formerly Api Exposure) (80.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 52.7132% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `specialize` **(Many-Argument Workhorses)** (Impact: 178.5)
  * `collect_meshes_for_gpu_building` **(Many-Argument Workhorses)** (Impact: 91.4)
    * *Intent:* /// Creates the [`RenderMeshInstanceGpu`]s and [`MeshInputUniform`]s when GPU /// preprocessing is i...
  * `check_views_need_specialization` **(Many-Argument Workhorses)** (Impact: 53.1)
  * `render` **(Many-Argument Workhorses)** (Impact: 51.8)
  * `render` **(Many-Argument Workhorses)** (Impact: 51.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 174 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 588
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 322`, Structural Keywords (return/def/void/export) `structural_boundaries: 591`, Calls & Signatures With Arguments `args: 131`, Function Declarations `func_start: 86`, Class / Struct Declarations `class_start: 43`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 240`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 149`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 50`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`, Documentation Blocks `doc: 466`, Test Assertions `test: 9`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 108`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 0.000459 | `Closeness (structural):` 0.091391
  * `Imports (Out-Degree: 80):` alloc::sync::Arc, bevy_asset::AssetId, bevy_asset::AssetIndex, bevy_asset::AssetServer, bevy_asset::embedded_asset, bevy_asset::load_embedded_asset, bevy_asset::uuid::Uuid, bevy_camera::Camera...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `crates/bevy_pbr/src/render/light.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.3)
- **Top Global Matches:** file_cluster_6: 8.3, file_cluster_4: 9.642, file_cluster_0: 16.223
- **Magnitude:** 1211.86 | **LOC:** 2675 | **CtrlFlow:** 10.1% | **Authorship Centralization:** 43.5%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **101**; blast radius 0.123; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (84.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (80.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (62.8%)
- **Documentation Coverage:** 73.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prepare_lights` **(Many-Argument Workhorses)** (Impact: 323.3)
  * `extract_lights` **(Many-Argument Workhorses)** (Impact: 145.1)
  * `queue_shadows` **(Many-Argument Workhorses)** (Impact: 111.8)
    * *Intent:* /// For each shadow cascade, iterates over all the meshes "visible" from it and /// adds them to [`B...
  * `specialize_shadows` **(Many-Argument Workhorses)** (Impact: 105.6)
  * `check_views_lights_need_specialization` **(Many-Argument Workhorses)** (Impact: 26.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 64 instances
* *State Mutation (weighted view):* 237
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 204`, Structural Keywords (return/def/void/export) `structural_boundaries: 406`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 109`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* Public / Exported Surface `api: 100`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 53`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.123
  * `Betweenness (structural):` 8.8e-05 | `Closeness (structural):` 0.090798
  * `Imports (Out-Degree: 60):` alloc::sync::Arc, bevy_asset::UntypedAssetId, bevy_camera::Camera3d, bevy_camera::primitives::CUBE_MAP_FACES, bevy_camera::primitives::CascadesFrusta, bevy_camera::primitives::CubeMapFace, bevy_camera::primitives::CubemapFrusta, bevy_camera::primitives::Frustum...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `crates/bevy_gltf/src/loader/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.483)
- **Top Global Matches:** file_cluster_4: 8.483, file_cluster_12: 10.616, file_cluster_5: 11.075
- **Magnitude:** 972.22 | **LOC:** 2759 | **CtrlFlow:** 9.0% | **Authorship Centralization:** 36.4%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **138**; blast radius 0.257; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (79.3%), Mutation Surface (formerly State Flux) (57.2%), Guard Balance (formerly Safety Score) (50.8%)
- **Documentation Coverage:** 76.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load_gltf` **(Many-Argument Workhorses)** (Impact: 298.6)
    * *Intent:* /// Loads an entire glTF file.
  * `load_node` **(Many-Argument Workhorses)** (Impact: 219.9)
    * *Intent:* /// Loads a glTF node.
  * `load_image` **(Many-Argument Workhorses)** (Impact: 31.6)
    * *Intent:* /// Loads a glTF texture as a bevy [`Image`] and returns it together with its label.
  * `load_material` **(Many-Argument Workhorses)** (Impact: 25.9)
    * *Intent:* /// Loads a glTF material as a bevy [`GltfMaterial`] and returns the label and material.
  * `load_buffers` **(Compute Cores)** (Impact: 19.4)
    * *Intent:* /// Loads the raw glTF buffer data for a specific glTF file.
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 48 instances
* *Async & Concurrency (weighted view):* 31
* *State Mutation (weighted view):* 160
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 195`, Structural Keywords (return/def/void/export) `structural_boundaries: 503`, Calls & Signatures With Arguments `args: 103`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 64`, TODO / Stub Markers `planned_debt: 9`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 36`, Async & Concurrency `concurrency: 21`, Imports & Includes `import: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 86`, Documentation Blocks `doc: 94`, Test Assertions `test: 54`, Locks & Synchronization `sync_locks: 5`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.257
  * `Betweenness (structural):` 0.003998 | `Closeness (structural):` 0.102876
  * `Imports (Out-Degree: 69):` extensions, gltf_ext, alloc::sync::Arc, async_lock::RwLock, bevy_animation::AnimatedBy, bevy_animation::AnimationTargetId, bevy_animation::VariableCurve, bevy_animation::animated_field...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `crates/bevy_asset/src/processor/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.56)
- **Top Global Matches:** file_cluster_4: 8.56, file_cluster_5: 9.178, file_cluster_12: 9.253
- **Magnitude:** 950.32 | **LOC:** 1865 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 83.3%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **63**; blast radius 0.421; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (61.3%), Guard Balance (formerly Safety Score) (52.9%)
- **Documentation Coverage:** 20.5128% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_asset_internal` **(Many-Argument Workhorses)** (Impact: 72.7)
  * `initialize` **(Compute Cores)** (Impact: 44.9)
    * *Intent:* /// Populates the initial view of each asset by scanning the unprocessed and processed asset folders...
  * `handle_asset_source_event` **(Many-Argument Workhorses)** (Impact: 36.5)
  * `validate_transaction_log_and_recover` **(Defensive Guards)** (Impact: 35.8)
  * `rename` **(Many-Argument Workhorses)** (Impact: 25.7)
    * *Intent:* /// Remove the info for the old path, and move over its info to the new path. This should only /// h...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 29 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 268
* *State Mutation (weighted view):* 102
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 173`, Structural Keywords (return/def/void/export) `structural_boundaries: 457`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 44`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 39`, Async & Concurrency `concurrency: 173`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 184`, Test Assertions `test: 1`, Locks & Synchronization `sync_locks: 23`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.421
  * `Betweenness (structural):` 0.09765 | `Closeness (structural):` 0.182907
  * `Imports (Out-Degree: 19):` log, process, tests, alloc::borrow::ToOwned, alloc::boxed::Box, alloc::string::String, alloc::string::ToString, alloc::sync::Arc...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `crates/bevy_mesh/src/mesh.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.245)
- **Top Global Matches:** file_cluster_5: 6.245, file_cluster_12: 8.066, file_cluster_7: 10.109
- **Magnitude:** 929.52 | **LOC:** 3198 | **CtrlFlow:** 9.3% | **Authorship Centralization:** 11.1%
- **Blast Radius:** changing it is visible to **67** in-repo importer(s); it depends on **50**; blast radius 1.063; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (84.2%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (55.4%), Guard Balance (formerly Safety Score) (51.3%)
- **Documentation Coverage:** 17.77% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `triangles` **(Compute Cores)** (Impact: 28.2)
    * *Intent:* /// Get a list of this Mesh's [triangles] as an iterator if possible. /// /// Returns an error if an...
  * `merge_duplicate_vertices` **(Generic / Templated Code)** (Impact: 25.9)
    * *Intent:* /// Remove duplicate vertices and create the index pointing to the unique vertices. /// /// Returns ...
  * `merge` **(Many-Argument Workhorses)** (Impact: 22.7)
    * *Intent:* /// /// Note that attributes of `other` that don't exist on `self` will be ignored. /// /// `Aabb` o...
  * `try_transform_by` **(Defensive Guards)** (Impact: 19.9)
    * *Intent:* /// Transforms the vertex positions, normals, and tangents of the mesh in place by the given [`Trans...
  * `try_scale_by` **(Defensive Guards)** (Impact: 17.9)
    * *Intent:* /// Scales the vertex positions, normals, and tangents of the mesh in place by the given [`Vec3`]. /...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 24 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 119
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 172`, Structural Keywords (return/def/void/export) `structural_boundaries: 370`, Calls & Signatures With Arguments `args: 193`, Function Declarations `func_start: 151`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 70`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 71`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Public / Exported Surface `api: 158`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 950`, Test Assertions `test: 59`, Immutability (const/readonly/final) `immutability_locks: 17`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.063
  * `Betweenness (structural):` 0.003463 | `Closeness (structural):` 0.117322
  * `Imports (Out-Degree: 16):` VertexAttributeValues::*, alloc::collections::BTreeMap, bevy_asset::Asset, bevy_asset::RenderAssetUsages, bevy_math::*, bevy_math::Vec3, bevy_math::bounding::Aabb3d, bevy_math::primitives::Triangle3d...
  * `Imported By (In-Degree: 67):` (Excluded from Brief to save tokens)

### `crates/bevy_ecs/src/query/fetch.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.978)
- **Top Global Matches:** file_cluster_0: 7.978, file_cluster_5: 10.069, file_cluster_12: 11.635
- **Magnitude:** 908.8 | **LOC:** 4326 | **CtrlFlow:** 7.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **49** in-repo importer(s); it depends on **57**; blast radius 1.724; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (54.8%), Guard Balance (formerly Safety Score) (49.8%)
- **Documentation Coverage:** 93.4579% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `derive_release_state` **(Generic / Templated Code)** (Impact: 12.2)
  * `test_contiguous_query_data` **(Annotated & Test Methods)** (Impact: 10.1)
  * `fetch` **(Generic / Templated Code)** (Impact: 8.0)
  * `any_of_contiguous_test` **(Annotated & Test Methods)** (Impact: 7.9)
  * `system` **(Defensive Guards)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 13 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 71
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 196`, Structural Keywords (return/def/void/export) `structural_boundaries: 686`, Calls & Signatures With Arguments `args: 335`, Function Declarations `func_start: 304`, Class / Struct Declarations `class_start: 44`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 45`, TODO / Stub Markers `planned_debt: 7`, Duplicated Logic `duplicate_logic: 154`
* *Architecture:* Public / Exported Surface `api: 63`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 620`, Test Assertions `test: 40`, Immutability (const/readonly/final) `immutability_locks: 67`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.724
  * `Betweenness (structural):` 0.000643 | `Closeness (structural):` 0.232159
  * `Imports (Out-Degree: 30):` bevy_ecs::prelude::Schedule, bevy_ecs_macros::QueryData, bevy_ptr::ThinSlicePtr, bevy_ptr::UnsafeCellDeref, bevy_utils::prelude::DebugName, core::cell::UnsafeCell, core::iter, core::marker::PhantomData...
  * `Imported By (In-Degree: 49):` (Excluded from Brief to save tokens)

### `crates/bevy_ecs/src/world/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.825)
- **Top Global Matches:** file_cluster_5: 7.825, file_cluster_0: 8.845, file_cluster_12: 9.702
- **Magnitude:** 907.18 | **LOC:** 4643 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 13.3%
- **Blast Radius:** changing it is visible to **316** in-repo importer(s); it depends on **151**; blast radius 11.368; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (87.1%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (70.2%), Guard Balance (formerly Safety Score) (43.0%)
- **Documentation Coverage:** 14.0401% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `try_insert_batch_with_caller` **(Many-Argument Workhorses)** (Impact: 37.0)
    * *Intent:* /// Split into a new function so we can differentiate the calling location. /// /// This can be call...
  * `try_resource_scope` **(Generic / Templated Code)** (Impact: 26.5)
    * *Intent:* /// Temporarily removes the requested resource from this [`World`] if it exists, runs custom user co...
  * `insert_batch_with_caller` **(Many-Argument Workhorses)** (Impact: 18.0)
    * *Intent:* /// Split into a new function so we can differentiate the calling location. /// /// This can be call...
  * `drop` **(Compute Cores)** (Impact: 10.4)
  * `remove_resource_by_id` **(Defensive Guards)** (Impact: 9.2)
    * *Intent:* /// Removes the resource of a given type, if it exists. /// Returns `true` if the resource is succes...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 8 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 11 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 8
* *Async & Concurrency (weighted view):* 29
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 103`, Structural Keywords (return/def/void/export) `structural_boundaries: 552`, Calls & Signatures With Arguments `args: 246`, Function Declarations `func_start: 191`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, Process Exit, Eval & Shell Execution `high_risk_execution: 16`, State Mutation `state_mutation: 31`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 63`
* *Architecture:* Public / Exported Surface `api: 187`, Async & Concurrency `concurrency: 24`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 1921`, Test Assertions `test: 117`, Locks & Synchronization `sync_locks: 10`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.368
  * `Betweenness (structural):` 0.027459 | `Closeness (structural):` 0.34355
  * `Imports (Out-Degree: 60):` command_queue, deferred_world, entity_access, entity_fetch, error, filtered_resource, identifier, reflect...
  * `Imported By (In-Degree: 316):` (Excluded from Brief to save tokens)

### `crates/bevy_pbr/src/prepass/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.122)
- **Top Global Matches:** file_cluster_6: 8.122, file_cluster_4: 11.0, file_cluster_8: 16.82
- **Magnitude:** 884.46 | **LOC:** 1504 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **120**; blast radius 0.145; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (67.2%), Guard Balance (formerly Safety Score) (58.5%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `specialize_prepass_material_meshes` **(Many-Argument Workhorses)** (Impact: 164.3)
  * `queue_prepass_material_meshes` **(Many-Argument Workhorses)** (Impact: 149.3)
  * `specialize` **(Many-Argument Workhorses)** (Impact: 142.8)
  * `check_prepass_views_need_specialization` **(Many-Argument Workhorses)** (Impact: 17.9)
  * `prepare_previous_view_uniforms` **(Many-Argument Workhorses)** (Impact: 11.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 74 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 237
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 168`, Structural Keywords (return/def/void/export) `structural_boundaries: 217`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 89`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 46`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 19`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.145
  * `Betweenness (structural):` 0.001271 | `Closeness (structural):` 0.103648
  * `Imports (Out-Degree: 69):` prepass_bindings, alloc::sync::Arc, bevy_app::App, bevy_app::Plugin, bevy_app::PreUpdate, bevy_asset::AssetServer, bevy_asset::Handle, bevy_asset::embedded_asset...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `crates/bevy_render/src/batching/gpu_preprocessing.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.637)
- **Top Global Matches:** file_cluster_0: 7.637, file_cluster_4: 9.193, file_cluster_15: 9.446
- **Magnitude:** 875.6 | **LOC:** 2732 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 41.2%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **88**; blast radius 0.261; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (73.2%), Connectivity (formerly Api Exposure) (70.5%), Mutation Surface (formerly State Flux) (70.0%)
- **Documentation Coverage:** 14.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `batch_and_prepare_binned_render_phase` **(Many-Argument Workhorses)** (Impact: 80.0)
    * *Intent:* /// Creates batches for a render phase that uses bins.
  * `batch_and_prepare_sorted_render_phase` **(Many-Argument Workhorses)** (Impact: 61.7)
    * *Intent:* /// Batch the items in a sorted render phase, when GPU instance buffer building /// is in use. This ...
  * `write_binned_instance_buffers` **(Many-Argument Workhorses)** (Impact: 60.6)
    * *Intent:* /// Writes the bin data for each render phase to the GPU. /// /// The bin data consists of the IDs o...
  * `write_batched_instance_buffers` **(Many-Argument Workhorses)** (Impact: 25.9)
    * *Intent:* /// A system that writes all instance buffers to the GPU.
  * `from_world` **(Compute Cores)** (Impact: 21.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 32 instances
* *Async & Concurrency (weighted view):* 62
* *State Mutation (weighted view):* 147
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 133`, Structural Keywords (return/def/void/export) `structural_boundaries: 408`, Calls & Signatures With Arguments `args: 86`, Function Declarations `func_start: 76`, Class / Struct Declarations `class_start: 33`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 83`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* Public / Exported Surface `api: 133`, Async & Concurrency `concurrency: 42`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 537`, Test Assertions `test: 8`, Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.261
  * `Betweenness (structural):` 0.000222 | `Closeness (structural):` 0.110572
  * `Imports (Out-Degree: 37):` alloc::sync::Arc, bevy_app::App, bevy_app::Plugin, bevy_derive::Deref, bevy_derive::DerefMut, bevy_ecs::prelude::Entity, bevy_ecs::query::Has, bevy_ecs::query::With...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `crates/bevy_ui_render/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.568)
- **Top Global Matches:** file_cluster_6: 7.568, file_cluster_4: 12.361, file_cluster_8: 14.757
- **Magnitude:** 863.52 | **LOC:** 1845 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **112**; blast radius 0.5; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (76.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.5%), Concurrency Surface (formerly Concurrency) (73.0%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prepare_uinodes` **(Many-Argument Workhorses)** (Impact: 196.1)
  * `extract_text_shadows` **(Many-Argument Workhorses)** (Impact: 49.2)
  * `extract_uinode_borders` **(Many-Argument Workhorses)** (Impact: 44.7)
  * `extract_text_decorations` **(Many-Argument Workhorses)** (Impact: 41.2)
  * `extract_uinode_images` **(Many-Argument Workhorses)** (Impact: 38.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 37 instances
* *Async & Concurrency (weighted view):* 59
* *State Mutation (weighted view):* 154
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 130`, Structural Keywords (return/def/void/export) `structural_boundaries: 236`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 80`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 96`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 108`, Immutability (const/readonly/final) `immutability_locks: 30`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.5
  * `Betweenness (structural):` 0.007921 | `Closeness (structural):` 0.117175
  * `Imports (Out-Degree: 61):` box_shadow, debug_overlay, gradient, pipeline, render_pass, text, ui_material, ui_material_pipeline...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `crates/bevy_pbr/src/render/gpu_preprocess.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.729)
- **Top Global Matches:** file_cluster_0: 7.729, file_cluster_15: 9.084, file_cluster_4: 9.621
- **Magnitude:** 829.4 | **LOC:** 2947 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 41.7%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **120**; blast radius 0.122; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (64.9%), Connectivity (formerly Api Exposure) (58.3%), Guard Balance (formerly Safety Score) (49.6%)
- **Documentation Coverage:** 50.8475% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `early_gpu_preprocess` **(Many-Argument Workhorses)** (Impact: 96.7)
  * `prepare_preprocess_bind_groups` **(Many-Argument Workhorses)** (Impact: 66.2)
    * *Intent:* /// A system that attaches buffers to bind groups for the variants of the /// compute shaders relati...
  * `create_bin_unpacking_bind_groups` **(Many-Argument Workhorses)** (Impact: 43.9)
    * *Intent:* /// Creates all bind groups needed to run the `unpack_bins` shader for all the /// phases for a sing...
  * `run_build_indirect_parameters` **(Many-Argument Workhorses)** (Impact: 43.3)
  * `unpack_bins` **(Many-Argument Workhorses)** (Impact: 34.8)
    * *Intent:* /// A rendering system that invokes a compute shader for each batch set in order /// to generate pre...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 174`, Structural Keywords (return/def/void/export) `structural_boundaries: 319`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 25`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 63`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 263`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.122
  * `Betweenness (structural):` 4.9e-05 | `Closeness (structural):` 0.090764
  * `Imports (Out-Degree: 53):` bevy_app::App, bevy_app::Plugin, bevy_asset::Handle, bevy_asset::embedded_asset, bevy_asset::load_embedded_asset, bevy_core_pipeline::deferred::node::late_deferred_prepass, bevy_core_pipeline::mip_generation::experimental::depth::ViewDepthPyramid, bevy_core_pipeline::mip_generation::experimental::depth::early_downsample_depth...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `crates/bevy_ecs/src/schedule/schedule.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.071)
- **Top Global Matches:** file_cluster_0: 8.071, file_cluster_5: 8.378, file_cluster_12: 9.035
- **Magnitude:** 819.48 | **LOC:** 2665 | **CtrlFlow:** 6.3% | **Authorship Centralization:** 28.6%
- **Blast Radius:** changing it is visible to **58** in-repo importer(s); it depends on **56**; blast radius 3.864; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (78.0%), Mutation Surface (formerly State Flux) (54.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (52.6%)
- **Documentation Coverage:** 45.9574% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_schedule` **(Many-Argument Workhorses)** (Impact: 39.3)
    * *Intent:* /// Builds an execution-optimized [`SystemSchedule`] from the current state /// of the graph. Also r...
  * `process_configs` **(Many-Argument Workhorses)** (Impact: 38.3)
    * *Intent:* /// Adds the config nodes to the graph. /// /// `collect_nodes` controls whether the `NodeId`s of th...
  * `update_schedule` **(Many-Argument Workhorses)** (Impact: 32.5)
    * *Intent:* /// Updates the `SystemSchedule` from the `ScheduleGraph`.
  * `get_node_name_inner` **(Compute Cores)** (Impact: 25.6)
  * `build_schedule_inner` **(Many-Argument Workhorses)** (Impact: 20.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 31 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 116`, Structural Keywords (return/def/void/export) `structural_boundaries: 547`, Calls & Signatures With Arguments `args: 259`, Function Declarations `func_start: 140`, Class / Struct Declarations `class_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 65`, Duplicated Logic `duplicate_logic: 14`
* *Architecture:* Public / Exported Surface `api: 113`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 322`, Test Assertions `test: 119`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.864
  * `Betweenness (structural):` 0.002795 | `Closeness (structural):` 0.283635
  * `Imports (Out-Degree: 22):` Direction::Incoming, Direction::Outgoing, alloc::boxed::Box, alloc::collections::BTreeSet, alloc::format, alloc::string::String, alloc::string::ToString, alloc::vec...
  * `Imported By (In-Degree: 58):` (Excluded from Brief to save tokens)

### `crates/bevy_pbr/src/wireframe.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.899)
- **Top Global Matches:** file_cluster_4: 8.899, file_cluster_0: 9.674, file_cluster_15: 11.976
- **Magnitude:** 800.04 | **LOC:** 1647 | **CtrlFlow:** 11.3% | **Authorship Centralization:** 28.6%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **119**; blast radius 0.115; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (80.3%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (68.5%), Connectivity (formerly Api Exposure) (68.1%)
- **Documentation Coverage:** 78.9474% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `specialize_wireframes` **(Many-Argument Workhorses)** (Impact: 136.8)
  * `queue_wireframes` **(Many-Argument Workhorses)** (Impact: 92.7)
  * `prepare_wireframe_wide_bind_groups` **(Many-Argument Workhorses)** (Impact: 71.9)
  * `render` **(Many-Argument Workhorses)** (Impact: 34.4)
  * `specialize` **(Many-Argument Workhorses)** (Impact: 18.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 129
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 146`, Structural Keywords (return/def/void/export) `structural_boundaries: 278`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 51`
* *Architecture:* Public / Exported Surface `api: 83`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 81`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.115
  * `Betweenness (structural):` 0.000361 | `Closeness (structural):` 0.103243
  * `Imports (Out-Degree: 58):` bevy_app::App, bevy_app::Plugin, bevy_app::PostUpdate, bevy_app::Startup, bevy_asset::AsAssetId, bevy_asset::Asset, bevy_asset::AssetApp, bevy_asset::AssetEventSystems...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `crates/bevy_asset/src/server/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.091)
- **Top Global Matches:** file_cluster_0: 8.091, file_cluster_5: 8.364, file_cluster_12: 9.719
- **Magnitude:** 793.1 | **LOC:** 2255 | **CtrlFlow:** 7.4% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **85** in-repo importer(s); it depends on **77**; blast radius 0.999; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (94.9%), Concurrency Surface (formerly Concurrency) (92.7%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (57.9%)
- **Documentation Coverage:** 19.186% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load_internal` **(Many-Argument Workhorses)** (Impact: 64.1)
    * *Intent:* /// Performs an async asset load. /// /// `input_handle` must only be [`Some`] if `should_load` was ...
  * `get_meta_loader_and_reader` **(Many-Argument Workhorses)** (Impact: 41.5)
  * `handle_internal_asset_events` **(Defensive Guards)** (Impact: 34.4)
    * *Intent:* /// A system that manages internal [`AssetServer`] events, such as finalizing asset loads.
  * `load_folder_internal` **(Many-Argument Workhorses)** (Impact: 32.2)
  * `load_folder` **(Many-Argument Workhorses)** (Impact: 26.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 101
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 115`, Structural Keywords (return/def/void/export) `structural_boundaries: 363`, Calls & Signatures With Arguments `args: 131`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 32`, TODO / Stub Markers `planned_debt: 6`, Duplicated Logic `duplicate_logic: 9`, Unreferenced Definitions `unreferenced_by_name: 33`
* *Architecture:* Public / Exported Surface `api: 101`, Async & Concurrency `concurrency: 86`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 349`, Locks & Synchronization `sync_locks: 5`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.999
  * `Betweenness (structural):` 0.005755 | `Closeness (structural):` 0.173589
  * `Imports (Out-Degree: 21):` info, loaders, alloc::borrow::ToOwned, alloc::boxed::Box, alloc::format, alloc::string::String, alloc::string::ToString, alloc::sync::Arc...
  * `Imported By (In-Degree: 85):` (Excluded from Brief to save tokens)

### `crates/bevy_render/src/render_phase/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.863)
- **Top Global Matches:** file_cluster_0: 7.863, file_cluster_12: 8.756, file_cluster_5: 8.914
- **Magnitude:** 785.54 | **LOC:** 2669 | **CtrlFlow:** 7.9% | **Authorship Centralization:** 62.5%
- **Blast Radius:** changing it is visible to **40** in-repo importer(s); it depends on **77**; blast radius 0.583; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (59.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (55.6%), Guard Balance (formerly Safety Score) (53.0%)
- **Documentation Coverage:** 30.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `render_multidrawable_batch_set` **(I/O & Config Routines)** (Impact: 50.2)
    * *Intent:* /// A `proptest`-based randomized test for `RenderMultidrawableBatchSet`. /// /// `proptest` works b...
  * `render_batchable_meshes` **(Many-Argument Workhorses)** (Impact: 48.5)
    * *Intent:* /// Renders all batchable meshes queued in this phase.
  * `remove_entity_from_bin` **(Many-Argument Workhorses)** (Impact: 30.0)
    * *Intent:* /// Removes an entity from a bin. /// /// If this makes the bin empty, this function removes the bin...
  * `add` **(Many-Argument Workhorses)** (Impact: 25.8)
    * *Intent:* /// Bins a new entity. /// /// The `phase_type` parameter specifies whether the entity is a /// prep...
  * `render_unbatchable_meshes` **(Many-Argument Workhorses)** (Impact: 23.2)
    * *Intent:* /// Renders all unbatchable meshes queued in this phase.
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 25 instances
* *Async & Concurrency (weighted view):* 15
* *State Mutation (weighted view):* 121
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 126`, Structural Keywords (return/def/void/export) `structural_boundaries: 346`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 37`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, Process Exit, Eval & Shell Execution `high_risk_execution: 13`, State Mutation `state_mutation: 71`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 105`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 602`, Test Assertions `test: 17`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.583
  * `Betweenness (structural):` 0.000902 | `Closeness (structural):` 0.110743
  * `Imports (Out-Degree: 28):` draw, draw_state, rangefinder, bevy_app::App, bevy_app::Plugin, bevy_derive::Deref, bevy_derive::DerefMut, bevy_ecs::entity::Entity...
  * `Imported By (In-Degree: 40):` (Excluded from Brief to save tokens)

### `crates/bevy_remote/src/builtin_methods.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.063)
- **Top Global Matches:** file_cluster_4: 9.063, file_cluster_5: 9.405, file_cluster_0: 9.868
- **Magnitude:** 782.5 | **LOC:** 2235 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 22.2%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **64**; blast radius 0.123; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (72.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (58.3%), Guard Balance (formerly Safety Score) (49.7%)
- **Documentation Coverage:** 26.4368% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_remote_get_components_watching_request` **(Many-Argument Workhorses)** (Impact: 54.9)
    * *Intent:* /// Handles a `world.get_components+watch` request coming from a client.
  * `process_remote_query_request` **(Many-Argument Workhorses)** (Impact: 46.2)
    * *Intent:* /// Handles a `world.query` request coming from a client.
  * `process_remote_list_components_watching_request` **(Many-Argument Workhorses)** (Impact: 36.2)
    * *Intent:* /// Handles a `world.list_components+watch` request coming from a client.
  * `serialize_components` **(Defensive Guards)** (Impact: 23.7)
    * *Intent:* /// Serializes the specified components for an entity. /// The iterator yields ([`TypeId`], Option<[...
  * `export_registry_types` **(Callbacks & Closures)** (Impact: 23.4)
    * *Intent:* /// Handles a `registry.schema` request (list all registry types in form of schema) coming from a cl...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 199`, Structural Keywords (return/def/void/export) `structural_boundaries: 399`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 45`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 28`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 132`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 329`, Test Assertions `test: 23`, Immutability (const/readonly/final) `immutability_locks: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.123
  * `Betweenness (structural):` 0.000384 | `Closeness (structural):` 0.101123
  * `Imports (Out-Degree: 50):` anyhow::Result, anyhow::anyhow, bevy_ecs::component::Component, bevy_ecs::component::ComponentId, bevy_ecs::entity::Entity, bevy_ecs::event::Event, bevy_ecs::hierarchy::ChildOf, bevy_ecs::lifecycle::RemovedComponentEntity...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `crates/bevy_image/src/ktx2.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.289)
- **Top Global Matches:** file_cluster_3: 7.289, file_cluster_8: 27.38, file_cluster_6: 40.461
- **Magnitude:** 717.12 | **LOC:** 1542 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **29**; blast radius 0.2; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.5%), Mutation Surface (formerly State Flux) (41.4%), Connectivity (formerly Api Exposure) (30.2%)
- **Documentation Coverage:** 23.0769% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ktx2_dfd_header_to_texture_format` **(Many-Argument Workhorses)** (Impact: 312.1)
    * *Intent:* /// Reads the [`TextureFormat`] from a KTX2 data format descriptor header. /// /// # Errors /// /// ...
  * `ktx2_buffer_to_image` **(Many-Argument Workhorses)** (Impact: 107.8)
    * *Intent:* /// Converts KTX2 bytes to a bevy [`Image`] using the given compressed format support. /// /// # Err...
  * `ktx2_format_to_texture_format` **(Many-Argument Workhorses)** (Impact: 101.4)
    * *Intent:* /// Converts a KTX2 texture format identifier to a [`TextureFormat`]. /// /// # Errors /// /// Retur...
  * `get_transcoded_formats` **(Many-Argument Workhorses)** (Impact: 52.0)
    * *Intent:* /// Determines an appropriate wgpu-compatible format based on compressed format support, and a /// b...
  * `sample_information_to_data_type` **(Compute Cores)** (Impact: 22.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 74
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 231`, Structural Keywords (return/def/void/export) `structural_boundaries: 154`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 32`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 6`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 23`, Test Assertions `test: 23`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.2
  * `Betweenness (structural):` 9e-06 | `Closeness (structural):` 0.115627
  * `Imports (Out-Degree: 4):` basis_universal::DecodeFlags, basis_universal::LowLevelUastcTranscoder, basis_universal::SliceParametersUastc, basis_universal::TranscoderBlockFormat, bevy_color::Srgba, bevy_utils::default, crate::CompressedImageFormats, ktx2::ChannelTypeQualifiers...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `crates/bevy_ui/src/ui_node.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.949)
- **Top Global Matches:** file_cluster_0: 7.949, file_cluster_12: 9.118, file_cluster_5: 9.168
- **Magnitude:** 716.22 | **LOC:** 3236 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 70.0%
- **Blast Radius:** changing it is visible to **91** in-repo importer(s); it depends on **34**; blast radius 1.242; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (77.4%), Debt Markers (formerly Tech Debt) (62.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (60.7%)
- **Documentation Coverage:** 26.2411% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `contains_point` **(Compute Cores)** (Impact: 13.1)
    * *Intent:* // Returns true if `point` within the node. // // Matches the sdf function in `ui.wgsl` that is used...
  * `resolve_clip_rect` **(Many-Argument Workhorses)** (Impact: 9.3)
    * *Intent:* /// Resolve the node's clipping rect in local space
  * `resolve_single_corner` **(Defensive Guards)** (Impact: 7.3)
    * *Intent:* /// Resolve the border radius for a single corner from the given context values. /// Returns the rad...
  * `is_fully_transparent` **(State Mutators)** (Impact: 6.0)
    * *Intent:* /// Check if all contained border colors are transparent
  * `compute_radius` **(State Mutators)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 229`, Calls & Signatures With Arguments `args: 188`, Function Declarations `func_start: 168`, Class / Struct Declarations `class_start: 46`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 34`, Duplicated Logic `duplicate_logic: 24`
* *Architecture:* Public / Exported Surface `api: 293`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 949`, Test Assertions `test: 47`, Immutability (const/readonly/final) `immutability_locks: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.242
  * `Betweenness (structural):` 0.002771 | `Closeness (structural):` 0.117164
  * `Imports (Out-Degree: 18):` bevy_camera::Camera, bevy_camera::RenderTarget, bevy_camera::visibility::Visibility, bevy_color::Alpha, bevy_color::Color, bevy_derive::Deref, bevy_derive::DerefMut, bevy_ecs::prelude::*...
  * `Imported By (In-Degree: 91):` (Excluded from Brief to save tokens)

### `crates/bevy_input/src/gamepad.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.814)
- **Top Global Matches:** file_cluster_0: 7.814, file_cluster_15: 8.744, file_cluster_12: 8.786
- **Magnitude:** 708.98 | **LOC:** 2979 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **53**; blast radius 0.527; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (70.2%), Guard Balance (formerly Safety Score) (47.0%), Mutation Surface (formerly State Flux) (13.6%)
- **Documentation Coverage:** 30.9859% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `gamepad_event_processing_system` **(Many-Argument Workhorses)** (Impact: 55.2)
    * *Intent:* /// Consumes [`RawGamepadEvent`] events, filters them using their [`GamepadSettings`] and if success...
  * `new` **(Many-Argument Workhorses)** (Impact: 39.2)
    * *Intent:* /// + `livezone_upperbound` - the value above which inputs will be rounded up to 1.0. /// + `thresho...
  * `get_axis_position_from_value` **(Compute Cores)** (Impact: 22.0)
  * `clamp` **(Compute Cores)** (Impact: 14.4)
    * *Intent:* /// Clamps the `raw_value` according to the `AxisSettings`.
  * `gamepad_connection_system` **(Compute Cores)** (Impact: 14.1)
    * *Intent:* /// Handles [`GamepadConnectionEvent`]s events. /// /// On connection, adds the components represent...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 251`, Calls & Signatures With Arguments `args: 108`, Function Declarations `func_start: 115`, Class / Struct Declarations `class_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 13`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 156`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 538`, Test Assertions `test: 88`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.527
  * `Betweenness (structural):` 0.000429 | `Closeness (structural):` 0.107182
  * `Imports (Out-Degree: 25):` alloc::string::String, alloc::string::ToString, bevy_app::App, bevy_app::PreUpdate, bevy_ecs::change_detection::DetectChangesMut, bevy_ecs::component::Component, bevy_ecs::entity::Entity, bevy_ecs::message::Message...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `crates/bevy_ecs/src/query/access.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.176)
- **Top Global Matches:** file_cluster_0: 7.176, file_cluster_13: 7.919, file_cluster_15: 8.31
- **Magnitude:** 691.66 | **LOC:** 2033 | **CtrlFlow:** 5.2% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **32** in-repo importer(s); it depends on **28**; blast radius 1.382; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (75.6%), Mutation Surface (formerly State Flux) (56.2%), Guard Balance (formerly Safety Score) (47.6%)
- **Documentation Coverage:** 25.9615% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `is_compatible` **(Compute Cores)** (Impact: 12.6)
    * *Intent:* /// Returns `true` if the access and `other` can be active at the same time. /// /// [`Access`] inst...
  * `is_subset` **(Compute Cores)** (Impact: 12.6)
    * *Intent:* /// Returns `true` if the set is a subset of another, i.e. `other` contains /// at least all the val...
  * `extend` **(Compute Cores)** (Impact: 9.9)
    * *Intent:* /// Adds all access and filters from `other`. /// /// Corresponds to a conjunction operation (AND) f...
  * `is_compatible` **(Compute Cores)** (Impact: 9.3)
    * *Intent:* /// Returns `true` if this and `other` can be active at the same time. /// /// Access conflict resol...
  * `get_conflicts` **(Compute Cores)** (Impact: 7.5)
    * *Intent:* /// Returns a vector of elements that this set and `other` cannot access at the same time.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 324`, Calls & Signatures With Arguments `args: 181`, Function Declarations `func_start: 171`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 65`
* *Architecture:* Public / Exported Surface `api: 159`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 315`, Test Assertions `test: 98`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.382
  * `Betweenness (structural):` 0.000135 | `Closeness (structural):` 0.229098
  * `Imports (Out-Degree: 4):` alloc::format, alloc::string::String, alloc::vec, alloc::vec::Vec, core::fmt, core::fmt::Debug, core::iter::FusedIterator, crate::component::ComponentId...
  * `Imported By (In-Degree: 32):` (Excluded from Brief to save tokens)

### `crates/bevy_reflect/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.461)
- **Top Global Matches:** file_cluster_5: 6.461, file_cluster_7: 9.274, file_cluster_12: 9.405
- **Magnitude:** 691.34 | **LOC:** 4268 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 28.6%
- **Blast Radius:** changing it is visible to **131** in-repo importer(s); it depends on **141**; blast radius 5.385; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (71.3%), Guard Balance (formerly Safety Score) (58.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (41.5%), Mutation Surface (formerly State Flux) (30.7%)
- **Documentation Coverage:** 95.7627% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `reflect_type_info` **(Annotated & Test Methods)** (Impact: 15.4)
  * `reflect_complex_patch` **(Annotated & Test Methods)** (Impact: 7.7)
  * `should_reflect_debug` **(Annotated & Test Methods)** (Impact: 6.9)
  * `custom_cmp` **(Generic / Templated Code)** (Impact: 5.5)
  * `should_composite_reflect_clone` **(Annotated & Test Methods)** (Impact: 5.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 117
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 881`, Calls & Signatures With Arguments `args: 132`, Function Declarations `func_start: 129`, Class / Struct Declarations `class_start: 185`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 159`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 115`, TODO / Stub Markers `planned_debt: 10`
* *Architecture:* Public / Exported Surface `api: 186`, Imports & Includes `import: 73`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 635`, Test Assertions `test: 374`, Locks & Synchronization `sync_locks: 6`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.385
  * `Betweenness (structural):` 0.034787 | `Closeness (structural):` 0.277679
  * `Imports (Out-Degree: 40):` alloc, array, attributes, bevy_platform, core, enums, error, fields...
  * `Imported By (In-Degree: 131):` (Excluded from Brief to save tokens)

### `crates/bevy_ecs/src/entity/clone_entities.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.264)
- **Top Global Matches:** file_cluster_5: 7.264, file_cluster_0: 9.227, file_cluster_12: 9.341
- **Magnitude:** 683.64 | **LOC:** 2608 | **CtrlFlow:** 4.9% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **57**; blast radius 1.339; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (62.5%), Concurrency Surface (formerly Concurrency) (57.9%), Guard Balance (formerly Safety Score) (51.0%), Mutation Surface (formerly State Flux) (34.9%)
- **Documentation Coverage:** 46.1111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `clone_entity_internal` **(Many-Argument Workhorses)** (Impact: 52.2)
    * *Intent:* /// Clones and inserts components from the `source` entity into the entity mapped by `mapper` from `...
  * `clone_components` **(Many-Argument Workhorses)** (Impact: 37.0)
  * `filter_allow` **(Many-Argument Workhorses)** (Impact: 21.8)
    * *Intent:* /// Allows a component through the filter, also allow required components if /// [`Self::attach_requ...
  * `clone_entity_mapped_internal` **(Many-Argument Workhorses)** (Impact: 19.3)
  * `clone_components` **(Generic / Templated Code)** (Impact: 16.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 16 instances
* *Async & Concurrency (weighted view):* 54
* *State Mutation (weighted view):* 82
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 632`, Calls & Signatures With Arguments `args: 135`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 79`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 42`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 50`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 90`, Async & Concurrency `concurrency: 44`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 325`, Test Assertions `test: 134`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.339
  * `Betweenness (structural):` 0.000833 | `Closeness (structural):` 0.262632
  * `Imports (Out-Degree: 29):` alloc::boxed::Box, alloc::collections::VecDeque, alloc::vec, alloc::vec::Vec, bevy_platform::collections::HashMap, bevy_platform::collections::HashSet, bevy_platform::collections::hash_map::Entry, bevy_ptr::OwningPtr...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `crates/bevy_ecs/src/system/system_param.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.177)
- **Top Global Matches:** file_cluster_0: 7.177, file_cluster_5: 9.369, file_cluster_12: 10.718
- **Magnitude:** 656.68 | **LOC:** 3013 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 23.1%
- **Blast Radius:** changing it is visible to **82** in-repo importer(s); it depends on **58**; blast radius 4.234; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (66.8%), Connectivity (formerly Api Exposure) (64.4%)
- **Documentation Coverage:** 80.5195% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init_access` **(Generic / Templated Code)** (Impact: 9.9)
  * `get_param` **(Generic / Templated Code)** (Impact: 9.8)
  * `init_access` **(Many-Argument Workhorses)** (Impact: 7.9)
  * `init_access` **(Many-Argument Workhorses)** (Impact: 7.9)
  * `get_param` **(Generic / Templated Code)** (Impact: 7.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 3 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 7
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 100`, Structural Keywords (return/def/void/export) `structural_boundaries: 576`, Calls & Signatures With Arguments `args: 207`, Function Declarations `func_start: 196`, Class / Struct Declarations `class_start: 38`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 23`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 59`
* *Architecture:* Public / Exported Surface `api: 83`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 826`, Test Assertions `test: 23`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.234
  * `Betweenness (structural):` 0.002956 | `Closeness (structural):` 0.270276
  * `Imports (Out-Degree: 29):` alloc::borrow::Cow, alloc::boxed::Box, alloc::vec::Vec, bevy_ecs_macros::SystemParam, bevy_platform::cell::SyncCell, bevy_ptr::UnsafeCellDeref, bevy_utils::prelude::DebugName, core::any::Any...
  * `Imported By (In-Degree: 82):` (Excluded from Brief to save tokens)

### `crates/bevy_asset/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.392)
- **Top Global Matches:** file_cluster_5: 6.392, file_cluster_12: 9.006, file_cluster_0: 9.062
- **Magnitude:** 641.42 | **LOC:** 3087 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **147** in-repo importer(s); it depends on **127**; blast radius 3.235; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.7%), Connectivity (formerly Api Exposure) (63.0%), Guard Balance (formerly Safety Score) (51.0%), Concurrency Surface (formerly Concurrency) (30.3%)
- **Documentation Coverage:** 85.9259% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load_dependencies` **(I/O & Config Routines)** (Impact: 25.5)
  * `asset_load_error_event_handler` **(Many-Argument Workhorses)** (Impact: 18.6)
  * `load_error_events` **(I/O & Config Routines)** (Impact: 17.8)
    * *Intent:* /// Tests that `AssetLoadFailedEvent<A>` events are emitted and can be used to retry failed assets.
  * `load` **(Many-Argument Workhorses)** (Impact: 13.0)
  * `load_folder` **(I/O & Config Routines)** (Impact: 12.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 39
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 665`, Calls & Signatures With Arguments `args: 138`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 40`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 65`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 24`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* Public / Exported Surface `api: 97`, Async & Concurrency `concurrency: 29`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 264`, Test Assertions `test: 191`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.235
  * `Betweenness (structural):` 0.041808 | `Closeness (structural):` 0.188606
  * `Imports (Out-Degree: 47):` asset_changed, assets, direct_access_ext, event, folder, handle, id, io...
  * `Imported By (In-Degree: 147):` (Excluded from Brief to save tokens)

### `crates/bevy_math/src/primitives/dim2.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.965)
- **Top Global Matches:** file_cluster_0: 7.965, file_cluster_13: 8.361, file_cluster_15: 9.457
- **Magnitude:** 639.76 | **LOC:** 2638 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **59** in-repo importer(s); it depends on **29**; blast radius 1.776; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (94.3%), Connectivity (formerly Api Exposure) (85.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (45.7%)
- **Documentation Coverage:** 19.6481% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `closest_point` **(Compute Cores)** (Impact: 12.1)
    * *Intent:* /// Finds the point on the rhombus that is closest to the given `point`. /// /// If the point is out...
  * `closest_point` **(Compute Cores)** (Impact: 9.7)
    * *Intent:* /// Finds the point on the annulus that is closest to the given `point`: /// /// - If the point is o...
  * `winding_order` **(Annotated & Test Methods)** (Impact: 7.7)
    * *Intent:* /// Get the [`WindingOrder`] of the triangle
  * `perimeter` **(Compute Cores)** (Impact: 7.0)
  * `closest_point` **(Compute Cores)** (Impact: 6.7)
    * *Intent:* /// Returns the point on the [`Segment2d`] that is closest to the specified `point`.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 3 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 266`, Calls & Signatures With Arguments `args: 201`, Function Declarations `func_start: 196`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 9`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 26`
* *Architecture:* Public / Exported Surface `api: 190`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 419`, Test Assertions `test: 96`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.776
  * `Betweenness (structural):` 0.001033 | `Closeness (structural):` 0.169124
  * `Imports (Out-Degree: 14):` alloc::vec::Vec, approx::assert_abs_diff_eq, approx::assert_relative_eq, bevy_reflect::Reflect, bevy_reflect::ReflectDeserialize, bevy_reflect::ReflectSerialize, bevy_reflect::std_traits::ReflectDefault, core::f32::consts::FRAC_1_SQRT_2...
  * `Imported By (In-Degree: 59):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `tests/window/resizing.rs` (RUST) | Magnitude: 70.66 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 103), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Branches & Conditionals (branch: 11), Variable Declarations (core_var_decl: 11)
- `crates/bevy_sprite_render/src/texture_slice/computed_slices.rs` (RUST) | Magnitude: 75.76 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 107), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Documentation Blocks (doc: 21), Branches & Conditionals (branch: 19)
- `examples/3d/spherical_area_lights.rs` (RUST) | Magnitude: 13.2 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8)
- `crates/bevy_text/src/lib.rs` (RUST) | Magnitude: 26.78 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 42), Documentation Blocks (doc: 41), Space Indentation (indent_spaces: 35), Public / Exported Surface (api: 21)
- `examples/3d/shadow_caster_receiver.rs` (RUST) | Magnitude: 62.86 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 124), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Generics & Type Parameters (generics: 14), Branches & Conditionals (branch: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `crates/bevy_reflect/derive/src/generics.rs` (RUST) | Magnitude: 11.98 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9)
- `crates/bevy_ecs_serialization/src/reflect_utils.rs` (RUST) | Magnitude: 3.82 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Documentation Blocks (doc: 8), Calls & Signatures With Arguments (args: 4), Closures & Lambdas (closures: 3)
- `crates/bevy_text/src/font_atlas_set.rs` (RUST) | Magnitude: 15.18 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Documentation Blocks (doc: 12), Public / Exported Surface (api: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9)
- `examples/ui/scroll_and_overflow/scroll.rs` (RUST) | Magnitude: 108.98 | Delta: **0.122** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 372), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Calls & Signatures With Arguments (args: 20), Branches & Conditionals (branch: 18)
- `examples/ui/text/text_debug.rs` (RUST) | Magnitude: 73.68 | Delta: **0.154** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 283), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Async & Concurrency (concurrency: 19), Variable Declarations (core_var_decl: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `examples/stress_tests/transform_hierarchy.rs` (RUST) | Magnitude: 102.7 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 387), Structural Keywords (return/def/void/export) (structural_boundaries: 67), Documentation Blocks (doc: 52), Variable Declarations (core_var_decl: 23)
- `crates/bevy_app/src/lib.rs` (RUST) | Magnitude: 32.16 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 25), Space Indentation (indent_spaces: 18), Public / Exported Surface (api: 14), Imports & Includes (import: 12)
- `crates/bevy_render/src/diagnostic/tracy_gpu.rs` (RUST) | Magnitude: 11.6 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8)
- `examples/3d/atmospheric_fog.rs` (RUST) | Magnitude: 23.42 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Documentation Blocks (doc: 8), Calls & Signatures With Arguments (args: 5)
- `crates/bevy_material/macros/src/lib.rs` (RUST) | Magnitude: 12.48 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Variable Declarations (core_var_decl: 5), snake_case Names (design_snake_case: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `crates/bevy_color/src/srgba.rs` (RUST) | Magnitude: 140.98 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 312), Documentation Blocks (doc: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Calls & Signatures With Arguments (args: 45)
- `crates/bevy_pbr/src/parallax.rs` (RUST) | Magnitude: 6.48 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Documentation Blocks (doc: 25), Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 3)
- `crates/bevy_color/src/xyza.rs` (RUST) | Magnitude: 83.96 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 180), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Public / Exported Surface (api: 29), Documentation Blocks (doc: 28)
- `crates/bevy_text/src/bounds.rs` (RUST) | Magnitude: 18.46 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Documentation Blocks (doc: 16), Public / Exported Surface (api: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7)
- `crates/bevy_reflect/derive/src/impls/tuple_structs.rs` (RUST) | Magnitude: 62.74 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 121), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Variable Declarations (core_var_decl: 17), Calls & Signatures With Arguments (args: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `crates/bevy_ecs/compile_fail/tests/ui/system_state_get_lifetime_safety.rs` (RUST) | Magnitude: 2.88 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 9), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 4), Variable Declarations (core_var_decl: 4)
- `crates/bevy_ecs/compile_fail/tests/ui/system_query_iter_lifetime_safety.rs` (RUST) | Magnitude: 2.1 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Space Indentation (indent_spaces: 5), Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 3)
- `crates/bevy_ecs/compile_fail/tests/ui/query_lens_lifetime_safety.rs` (RUST) | Magnitude: 4.64 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 49), Space Indentation (indent_spaces: 29), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8)
- `crates/bevy_ecs/compile_fail/tests/ui/system_state_iter_lifetime_safety.rs` (RUST) | Magnitude: 2.58 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 9), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 4), Variable Declarations (core_var_decl: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `crates/bevy_reflect/derive/src/impls/structs.rs` (RUST) | Magnitude: 89.3 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 154), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Variable Declarations (core_var_decl: 22), Calls & Signatures With Arguments (args: 21)
- `crates/bevy_pbr/src/meshlet/visibility_buffer_raster_node.rs` (RUST) | Magnitude: 162.14 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 596), Structural Keywords (return/def/void/export) (structural_boundaries: 73), Branches & Conditionals (branch: 29), Variable Declarations (core_var_decl: 21)
- `crates/bevy_image/src/image_texture_conversion.rs` (RUST) | Magnitude: 125.5 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 176), Variable Declarations (core_var_decl: 66), snake_case Names (design_snake_case: 65), State Mutation (state_mutation: 45)
- `crates/bevy_color/src/color.rs` (RUST) | Magnitude: 218.42 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 580), Documentation Blocks (doc: 243), Math & Scientific Calls (scientific: 101), Calls & Signatures With Arguments (args: 54)
- `examples/large_scenes/mipmap_generator/examples/test_compression.rs` (RUST) | Magnitude: 64.64 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 106), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Variable Declarations (core_var_decl: 16), snake_case Names (design_snake_case: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `crates/bevy_gltf/src/loader/gltf_ext/scene.rs` (RUST) | Magnitude: 43.5 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Imports & Includes (import: 8), Documentation Blocks (doc: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `crates/bevy_platform/src/sync/mod.rs` (RUST) | Magnitude: 23.46 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Locks & Synchronization (sync_locks: 10), Imports & Includes (import: 9), Public / Exported Surface (api: 8)
- `crates/bevy_reflect/src/impls/core/mod.rs` (RUST) | Magnitude: 15.22 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11)
- `crates/bevy_log/src/once.rs` (RUST) | Magnitude: 15.6 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 15), Space Indentation (indent_spaces: 15), Decorators, Annotations & Attributes (decorators: 5), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 5)
- `benches/src/lib.rs` (RUST) | Magnitude: 13.12 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 38), Space Indentation (indent_spaces: 3), Decorators, Annotations & Attributes (decorators: 1), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 1)
- `tools/ci/src/commands/mod.rs` (RUST) | Magnitude: 0.03 | Delta: **0.201** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 32), Public / Exported Surface (api: 16), Imports & Includes (import: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `crates/bevy_reflect/src/func/args/mod.rs` (RUST) | Magnitude: 22.28 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Public / Exported Surface (api: 7), Imports & Includes (import: 7), Documentation Blocks (doc: 4)
- `examples/window/multiple_windows.rs` (RUST) | Magnitude: 14.8 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Async & Concurrency (concurrency: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Variable Declarations (core_var_decl: 4)
- `crates/bevy_color/src/color_difference.rs` (RUST) | Magnitude: 5.84 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Documentation Blocks (doc: 5), Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2)
- `examples/ui/text/font_weights.rs` (RUST) | Magnitude: 10.44 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 3), Async & Concurrency (concurrency: 3)
- `crates/bevy_ui/src/widget/mod.rs` (RUST) | Magnitude: 21.24 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 6), Imports & Includes (import: 6), Documentation Blocks (doc: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `crates/bevy_winit/src/state.rs` (RUST) | Magnitude: 368.5 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 845), Structural Keywords (return/def/void/export) (structural_boundaries: 173), Variable Declarations (core_var_decl: 65), snake_case Names (design_snake_case: 63)
- `examples/3d/anti_aliasing.rs` (RUST) | Magnitude: 292.02 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 433), Structural Keywords (return/def/void/export) (structural_boundaries: 63), State Mutation (state_mutation: 50), Branches & Conditionals (branch: 47)
- `crates/bevy_ecs/macros/src/query_data.rs` (RUST) | Magnitude: 200.64 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 552), Structural Keywords (return/def/void/export) (structural_boundaries: 115), Generics & Type Parameters (generics: 61), Branches & Conditionals (branch: 59)
- `examples/3d/tonemapping.rs` (RUST) | Magnitude: 444.56 | Delta: **0.159** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 489), Branches & Conditionals (branch: 85), Structural Keywords (return/def/void/export) (structural_boundaries: 71), State Mutation (state_mutation: 54)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `crates/bevy_audio/src/audio_source.rs` (RUST) | Magnitude: 28.88 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Documentation Blocks (doc: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Generics & Type Parameters (generics: 10)
- `crates/bevy_remote/src/schemas/json_schema.rs` (RUST) | Magnitude: 178.2 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 556), Structural Keywords (return/def/void/export) (structural_boundaries: 106), Documentation Blocks (doc: 88), Generics & Type Parameters (generics: 61)
- `crates/bevy_ecs/src/world/error.rs` (RUST) | Magnitude: 23.92 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Documentation Blocks (doc: 22), Decorators, Annotations & Attributes (decorators: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 18)
- `benches/benches/bevy_scene/spawn.rs` (RUST) | Magnitude: 33.06 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 172), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Calls & Signatures With Arguments (args: 16), Variable Declarations (core_var_decl: 13)
- `crates/bevy_ecs_serialization/src/dynamic_scene_builder.rs` (RUST) | Magnitude: 172.9 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 409), Documentation Blocks (doc: 188), Structural Keywords (return/def/void/export) (structural_boundaries: 147), Variable Declarations (core_var_decl: 78)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `crates/bevy_tasks/examples/busy_behavior.rs` (RUST) | Magnitude: 7.84 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Time & Date Logic (time_date_logic: 5), Variable Declarations (core_var_decl: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `examples/ui/ui_drag_and_drop.rs` (RUST) | Magnitude: 34.2 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Calls & Signatures With Arguments (args: 9), Branches & Conditionals (branch: 8)
- `crates/bevy_render/macros/src/extract_component.rs` (RUST) | Magnitude: 21.2 | Delta: **0.169** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 12), Branches & Conditionals (branch: 8)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `crates/bevy_text/src/text.rs` -> Churn: **80.43%** | Cog Load: 5.4219% | Debt: 69.2183%
- `crates/bevy_ecs/src/world/mod.rs` -> Churn: **70.17%** | Cog Load: 4.8734% | Debt: 87.0991%
- `crates/bevy_ecs/src/system/system_param.rs` -> Churn: **66.79%** | Cog Load: 4.8023% | Debt: 99.9977%
- `crates/bevy_core_pipeline/src/core_3d/mod.rs` -> Churn: **64.91%** | Cog Load: 7.6834% | Debt: 99.7109%
- `crates/bevy_ecs/src/system/combinator.rs` -> Churn: **60.69%** | Cog Load: 3.5164% | Debt: 99.9864%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `crates/bevy_asset/src/processor/mod.rs` -> **andriyDev** (83.3% isolated ownership) | Magnitude: 950.32
- `crates/bevy_math/src/primitives/dim2.rs` -> **Lynn** (100.0% isolated ownership) | Magnitude: 639.76
- `crates/bevy_tasks/src/task_pool.rs` -> **Gingeh** (100.0% isolated ownership) | Magnitude: 485.52
- `crates/bevy_asset/src/server/info.rs` -> **andriyDev** (100.0% isolated ownership) | Magnitude: 475.08
- `crates/bevy_ecs/src/schedule/stepping.rs` -> **Tauan Binato** (100.0% isolated ownership) | Magnitude: 461.1

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `crates/bevy_asset/src/processor/mod.rs` -> **Severity: 5.989** (Bridge: 0.0977 * Flux: 61.3287%)
- `crates/bevy_asset/src/io/source.rs` -> **Severity: 5.721** (Bridge: 0.1023 * Flux: 55.9374%)
- `crates/bevy_asset/src/path.rs` -> **Severity: 3.714** (Bridge: 0.1021 * Flux: 36.3661%)
- `crates/bevy_ecs/macros/src/lib.rs` -> **Severity: 2.897** (Bridge: 0.0384 * Flux: 75.4569%)
- `crates/bevy_internal/src/lib.rs` -> **Severity: 2.282** (Bridge: 0.1941 * Flux: 11.7597%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `crates/bevy_reflect/src/attributes.rs` -> **Severity: 17.542** (Embedded: 0.2193 * Error Risk: 80.0%)
- `crates/bevy_ecs/src/relationship/relationship_source_collection.rs` -> **Severity: 17.485** (Embedded: 0.318 * Error Risk: 54.9921%)
- `crates/bevy_reflect/src/serde/mod.rs` -> **Severity: 17.162** (Embedded: 0.2406 * Error Risk: 71.3437%)
- `crates/bevy_reflect/src/generics.rs` -> **Severity: 16.708** (Embedded: 0.2325 * Error Risk: 71.8719%)
- `crates/bevy_ecs/src/schedule/mod.rs` -> **Severity: 16.279** (Embedded: 0.3455 * Error Risk: 47.1167%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `crates/bevy_platform/src/hash.rs` -> **Severity: 2666.008** (Blast Radius: 39.206 * Doc Risk: 68.0%)
- `crates/bevy_utils/src/map.rs` -> **Severity: 2170.192** (Blast Radius: 34.103 * Doc Risk: 63.6364%)
- `crates/bevy_ecs/src/schedule/mod.rs` -> **Severity: 1858.158** (Blast Radius: 19.024 * Doc Risk: 97.6744%)
- `crates/bevy_reflect/src/kind.rs` -> **Severity: 868.364** (Blast Radius: 11.94 * Doc Risk: 72.7273%)
- `crates/bevy_reflect/src/reflect.rs` -> **Severity: 629.044** (Blast Radius: 28.122 * Doc Risk: 22.3684%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 91449 call pairs -- scoped 40.6%, unique 0.0%, ambiguous 29.7%, external 29.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 91372 | 40.7% | 0.0% | 29.7% | 29.6% |
| html | 24 | 12.5% | 0.0% | 0.0% | 87.5% |
| typescript | 23 | 8.7% | 0.0% | 0.0% | 91.3% |
| shell | 14 | 28.6% | 0.0% | 0.0% | 71.4% |
| java | 10 | 20.0% | 0.0% | 0.0% | 80.0% |
| javascript | 6 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1643 source files by call graph, 0 headers by include count, 534 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `crates/bevy_tasks/src/iter/mod.rs` | 381 (+7 possible) | 749 | 529 |
| `crates/bevy_transform/src/components/transform.rs` | 216 (+41 possible) | 338 | 271 |
| `crates/bevy_ecs/src/schedule/config.rs` | 205 (+22 possible) | 274 | 357 |
| `crates/bevy_color/src/color.rs` | 164 (+24 possible) | 217 | 25 |
| `crates/bevy_ecs/src/change_detection/maybe_location.rs` | 143 (+43 possible) | 209 | 225 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| bevy | 432 | 3052 | 0 |
| thiserror | 101 | 101 | 0 |
| tracing | 90 | 145 | 0 |
| rand | 62 | 124 | 0 |
| criterion | 54 | 116 | 0 |
| quote | 53 | 82 | 0 |
| syn | 50 | 337 | 0 |
| bevy_reflect_derive | 44 | 49 | 0 |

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
