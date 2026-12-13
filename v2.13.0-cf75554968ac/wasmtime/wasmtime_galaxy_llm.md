# ARCHITECTURAL_BRIEF: wasmtime
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/bytecodealliance/wasmtime.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2188 analyzed artifact(s), 486556 LOC.
- **Load-bearing artifact:** `crates/wasmtime/src/lib.rs` -- 431 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `crates/wasmtime/src/runtime/vm.rs` -- pulls in 124 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pulley/src/interp.rs` at magnitude 3201.1 (structural weight, not risk).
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
| Total Artifacts | 6447 |
| Analyzed Artifacts (Scanned) | 2188 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 4259 |
| Total LOC | 486556 |
| Volatility Index | 0.006 |
| % Scanned of codebase = | 33.9% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6714 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1223 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 46.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 6.395 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 61 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUST | 1767 | 465997 | 80.8% |
| MARKDOWN | 160 | 0 | 7.3% |
| CPP | 144 | 12035 | 6.6% |
| C | 29 | 2358 | 1.3% |
| YAML | 20 | 1872 | 0.9% |
| SHELL | 17 | 474 | 0.8% |
| PLAINTEXT | 14 | 0 | 0.6% |
| JAVASCRIPT | 10 | 3371 | 0.5% |
| DOCKERFILE | 8 | 58 | 0.4% |
| JSON | 7 | 49 | 0.3% |
| CSS | 2 | 155 | 0.1% |
| MAKEFILE | 2 | 36 | 0.1% |
| TYPESCRIPT | 2 | 22 | 0.1% |
| BINARY_THREAT | 2 | 2 | 0.1% |
| PYTHON | 1 | 14 | 0.0% |
| XML | 1 | 0 | 0.0% |
| OCAML | 1 | 96 | 0.0% |
| M4 | 1 | 17 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 2186 |
| unknown | unknown | 2 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** State Mutators Files 17%, Large Core Modules (3) 17%, Generic / Templated Code Files 14%, Data / Markup / Trivial 14%, Large Core Modules 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 2011 | 91.9% |
| Unknown | 2 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 174 | 8.0% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 4259*

**Composition by Extension & Reason:**
- `.wat`: 2249x Excluded (Unsupported Extension: '.wat'), 3x Unsupported Format (.wat)
- `.clif`: 1192x Excluded (Unsupported Extension: '.clif')
- `.wast`: 222x Excluded (Unsupported Extension: '.wast')
- `.rs`: 13x Excluded (ignored directory: debug), 8x Excluded (Machine-Generated Source Code Signature: 205 LOC), 5x Excluded (Machine-Generated Source Code Signature: 243 LOC)
- `.isle`: 115x Unsupported Format (.isle)
- `.toml`: 102x Unsupported Format (.toml), 6x Excluded (Unsupported Extension: '.toml')
- `.wit`: 72x Excluded (Unsupported Extension: '.wit'), 25x Unsupported Format (.wit)
- `no_extension`: 65x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: docs), 1x Unsupported Format (.undeterminable)
- `.witx`: 23x Excluded (Unsupported Extension: '.witx')
- `.png`: 8x Excluded (Explicitly Denied Extension: '.png')
- `.lock`: 7x Excluded (Unsupported Extension: '.lock')
- `.md`: 6x Excluded (ignored directory: docs), 1x Excluded (Machine-Generated Source Code Signature: 12 LOC)
- `.sh`: 1x Excluded (Machine-Generated Source Code Signature: 89 LOC), 1x Excluded (Machine-Generated Source Code Signature: 117 LOC)
- `.wxs`: 1x Excluded (Unsupported Extension: '.wxs')
- `.in`: 1x Excluded (Lexical Monotony: High structural repetition detected in 2590 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 9.5 | 5.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 98.8 | 38.7 | 50.2 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 16.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 20.3 | 2.4 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 30.4 | 27.8 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 15.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 19.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 54.0 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 4.0 | 0.4 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 9.1 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 64.5 | 84.1 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 5099 | 801 | 6 | `cranelift/codegen/src/opts/div_const.rs` |
| cleanup | 613 | 214 | 0 | `crates/wasi/src/p1.rs` |
| guards | 9608 | 1161 | 12 | `crates/c-api/include/wasm.hh` |
| danger | 15515 | 1176 | 19 | `cranelift/codegen/src/isa/s390x/inst/emit_tests.rs` |
| concurrency | 8065 | 545 | 8 | `tests/all/async_functions.rs` |
| connectivity | 23753 | 1475 | 28 | `pulley/src/interp.rs` |
| io | 1052 | 282 | 1 | `tests/all/cli_tests.rs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 70 | 45 | 0 | `crates/wasi-http/tests/all/p3/mod.rs` |
| time | 301 | 87 | 0 | `crates/cache/src/worker/tests.rs` |
| serialization | 25 | 11 | 0 | `crates/cli-flags/src/lib.rs` |
| regex | 14 | 11 | 0 | `ci/print-current-version.sh` |
| events | 1257 | 219 | 0 | `crates/wasmtime/src/runtime/component/concurrent.rs` |
| tests | 15788 | 981 | 17 | `tests/all/cli_tests.rs` |
| docs | 70291 | 1181 | 84 | `crates/wasmtime/src/config.rs` |
| debt | 3214 | 744 | 4 | `crates/environ/src/fact/trampoline.rs` |
| mutation | 64660 | 1648 | 72 | `cranelift/codegen/src/isa/s390x/inst/emit_tests.rs` |
| dead_code | 1963 | 581 | 1 | `cranelift/isle/veri/veri_engine/tests/veri.rs` |
| credential | 1 | 1 | 0 | `ci/build-release-artifacts.sh` |
| threat | 1 | 1 | 0 | `crates/wasi-preview1-component-adapter/byte-array-literals/src/lib.rs` |
| ml_ai | 1151 | 139 | 0 | `crates/fuzzing/src/generators/single_inst_module.rs` |
| ui | 19 | 5 | 0 | `docs/css/langtabs.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0681**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/all/cli_tests.rs` (Hits: 51)
- `src/commands/serve.rs` (Hits: 29)
- `crates/wasi-http/tests/all/p2.rs` (Hits: 28)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **lib.rs** (`crates/wasmtime/src/lib.rs`) — 431 inbound connections
2. **lib.rs** (`crates/environ/src/lib.rs`) — 304 inbound connections
3. **engine.rs** (`crates/wasmtime/src/engine.rs`) — 191 inbound connections
4. **prelude.rs** (`crates/environ/src/prelude.rs`) — 181 inbound connections
5. **store.rs** (`crates/wasmtime/src/runtime/store.rs`) — 160 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **vm.rs** (`crates/wasmtime/src/runtime/vm.rs`) — 124 outbound dependencies
2. **concurrent.rs** (`crates/wasmtime/src/runtime/component/concurrent.rs`) — 120 outbound dependencies
3. **mod.rs** (`cranelift/codegen/src/ir/mod.rs`) — 103 outbound dependencies
4. **mod.rs** (`crates/wasmtime/src/runtime/component/mod.rs`) — 100 outbound dependencies
5. **masm.rs** (`winch/codegen/src/isa/x64/masm.rs`) — 97 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `step` **(Many-Argument Workhorses)** (@ `cranelift/interpreter/src/step.rs`) -> Impact: **848.2** | LOC: 1306
  * *Intent:* /// Interpret a single Cranelift instruction. Note that program traps and interpreter errors are /// distinct: a program trap results in `Ok(Flow::Tra...
- `translate_operator` **(Many-Argument Workhorses)** (@ `crates/cranelift/src/translate/code_translator.rs`) -> Impact: **799.2** | LOC: 3197
  * *Intent:* /// Translates wasm operators into Cranelift IR instructions.
- `emit` **(Many-Argument Workhorses)** (@ `cranelift/codegen/src/isa/aarch64/inst/emit.rs`) -> Impact: **644.3** | LOC: 2913
- `emit_with_alloc_consumer` **(Many-Argument Workhorses)** (@ `cranelift/codegen/src/isa/s390x/inst/emit.rs`) -> Impact: **471.4** | LOC: 2227
- `print_with_state` **(Many-Argument Workhorses)** (@ `cranelift/codegen/src/isa/s390x/inst/mod.rs`) -> Impact: **412.9** | LOC: 2265
- `parse_inst_operands` **(Many-Argument Workhorses)** (@ `cranelift/reader/src/parser.rs`) -> Impact: **363.2** | LOC: 422
  * *Intent:* // Parse the operands following the instruction opcode. // This depends on the format of the opcode.
- `try_emit_compressed` **(Many-Argument Workhorses)** (@ `cranelift/codegen/src/isa/riscv64/inst/emit.rs`) -> Impact: **344.3** | LOC: 566
  * *Intent:* /// Tries to emit an instruction as compressed, if we can't return false.
- `emit_uncompressed` **(Many-Argument Workhorses)** (@ `cranelift/codegen/src/isa/riscv64/inst/emit.rs`) -> Impact: **263.0** | LOC: 1928
- `generate` **(Many-Argument Workhorses)** (@ `crates/fuzzing/src/generators/component_async.rs`) -> Impact: **253.8** | LOC: 694
- `emit` **(Many-Argument Workhorses)** (@ `cranelift/codegen/src/isa/x64/inst/emit.rs`) -> Impact: **247.6** | LOC: 1688
  * *Intent:* /// and sil. /// /// For all instructions, also add a test that uses only low-half registers /// (rax .. rdi, xmm0 .. xmm7) etc, so as to check that a...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `tests/all` | 56 | 8856.48 | 6.78% | 0.0% |
| `crates/wasmtime/src/runtime` | 31 | 6729.3 | 6.9% | 17.85% |
| `crates/wasmtime/src/runtime/component` | 15 | 5309.32 | 7.98% | 29.78% |
| `crates/wasmtime/src/runtime/vm` | 31 | 4578.24 | 7.24% | 10.99% |
| `pulley/src` | 11 | 4546.1 | 6.79% | 31.38% |
| `crates/test-programs/src/bin` | 264 | 4492.76 | 11.51% | 39.1% |
| `cranelift/codegen/src` | 31 | 4231.42 | 8.77% | 5.74% |
| `cranelift/codegen/src/machinst` | 12 | 4120.7 | 7.69% | 17.06% |
| `cranelift/codegen/src/ir` | 27 | 4077.92 | 6.17% | 15.18% |
| `cranelift/isle/isle/src` | 17 | 3851.4 | 13.36% | 7.23% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `cranelift/codegen/src/ir/builder.rs` -> **100.0%** Exposure
- `cranelift/codegen/src/ir/entities.rs` -> **100.0%** Exposure
- `cranelift/codegen/src/ir/sourceloc.rs` -> **100.0%** Exposure
- `cranelift/codegen/src/machinst/mod.rs` -> **100.0%** Exposure
- `cranelift/entity/src/iter.rs` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `cranelift/codegen/meta/src/pulley.rs` -> **100.0%** Exposure
- `cranelift/codegen/meta/src/shared/immediates.rs` -> **100.0%** Exposure
- `crates/environ/src/component/names.rs` -> **100.0%** Exposure
- `crates/environ/src/component/translate.rs` -> **100.0%** Exposure
- `crates/environ/src/component/translate/inline.rs` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `cranelift/isle/veri/veri_engine/tests/veri.rs` -> **197** Orphaned Functions | **0** Duplicates
- `crates/c-api/src/ref.rs` -> **60** Orphaned Functions | **0** Duplicates
- `cranelift/codegen/src/isa/x64/inst/mod.rs` -> **58** Orphaned Functions | **0** Duplicates
- `cranelift/codegen/src/machinst/mod.rs` -> **50** Orphaned Functions | **0** Duplicates
- `cranelift/module/src/module.rs` -> **0** Orphaned Functions | **40** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `3` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `20708` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pulley/src/interp.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.475)
- **Top Global Matches:** file_cluster_0: 6.475, file_cluster_5: 9.508, file_cluster_12: 10.092
- **Magnitude:** 3201.1 | **LOC:** 5631 | **CtrlFlow:** 8.9% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **28**; blast radius 0.426; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (93.6%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (72.4%), Guard Balance (formerly Safety Score) (54.1%)
- **Documentation Coverage:** 95.5409% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `push_frame_save` **(Many-Argument Workhorses)** (Impact: 14.3)
  * `call_start` **(Defensive Guards)** (Impact: 11.8)
    * *Intent:* /// Performs the initial part of [`Vm::call`] in setting up the `args` /// provided in registers acc...
  * `call_end` **(Generic / Templated Code)** (Impact: 11.6)
    * *Intent:* /// Performs the tail end of [`Vm::call`] by returning the values as /// determined by `rets` accord...
  * `xrem32_s` **(Generic / Templated Code)** (Impact: 9.5)
  * `xrem64_s` **(Generic / Templated Code)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 7 instances
* *Amplified Cascading Flux:* 118 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 392
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 407`, Structural Keywords (return/def/void/export) `structural_boundaries: 1748`, Calls & Signatures With Arguments `args: 738`, Function Declarations `func_start: 649`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, Process Exit, Eval & Shell Execution `high_risk_execution: 10`, State Mutation `state_mutation: 156`, TODO / Stub Markers `planned_debt: 6`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 573`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 227`, Test Assertions `test: 15`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.426
  * `Betweenness (structural):` 0.003332 | `Closeness (structural):` 0.130545
  * `Imports (Out-Degree: 13):` debug, match_loop, tail_loop, alloc::string::ToString, core::fmt, core::mem, core::ops::ControlFlow, core::ops::Index...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `crates/wasmtime/src/runtime/component/concurrent.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.317)
- **Top Global Matches:** file_cluster_4: 7.317, file_cluster_0: 10.15, file_cluster_16: 11.405
- **Magnitude:** 2519.82 | **LOC:** 5493 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 76.9%
- **Blast Radius:** changing it is visible to **37** in-repo importer(s); it depends on **120**; blast radius 0.431; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Concurrency Surface (formerly Concurrency) (92.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (48.6%)
- **Documentation Coverage:** 33.0579% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `queue_call` **(Many-Argument Workhorses)** (Impact: 138.9)
    * *Intent:* /// Add the specified guest call to the "high priority" work item queue, to /// be started as soon a...
  * `start_call` **(Many-Argument Workhorses)** (Impact: 124.8)
    * *Intent:* /// Start a guest->guest call previously prepared using /// `Self::prepare_call`. /// /// This is ca...
  * `prepare_call` **(Many-Argument Workhorses)** (Impact: 121.1)
    * *Intent:* /// Prepare (but do not start) a guest->guest call. /// /// This is called from fused adapter code g...
  * `subtask_cancel` **(Many-Argument Workhorses)** (Impact: 107.4)
    * *Intent:* /// Implements the `subtask.cancel` intrinsic.
  * `handle_callback_code` **(Many-Argument Workhorses)** (Impact: 72.2)
    * *Intent:* /// Handle the `CallbackCode` returned from an async-lifted export or its /// callback. /// /// If t...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 64 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *Async & Concurrency (weighted view):* 164
* *State Mutation (weighted view):* 200
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 619`, Structural Keywords (return/def/void/export) `structural_boundaries: 923`, Calls & Signatures With Arguments `args: 245`, Function Declarations `func_start: 182`, Class / Struct Declarations `class_start: 42`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 72`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 85`, Async & Concurrency `concurrency: 134`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 87`, Documentation Blocks `doc: 790`, Test Assertions `test: 30`, Immutability (const/readonly/final) `immutability_locks: 13`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.431
  * `Betweenness (structural):` 0.002567 | `Closeness (structural):` 0.130356
  * `Imports (Out-Degree: 29):` abort, error_contexts, future_stream_any, futures_and_streams, table, tls, abort::JoinHandle, crate::AsContext...
  * `Imported By (In-Degree: 37):` (Excluded from Brief to save tokens)

### `crates/wasmtime/src/runtime/component/concurrent/futures_and_streams.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.306)
- **Top Global Matches:** file_cluster_4: 8.306, file_cluster_0: 9.068, file_cluster_16: 10.777
- **Magnitude:** 2483.4 | **LOC:** 4944 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 72.7%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **93**; blast radius 0.538; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (94.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.4%)
- **Documentation Coverage:** 38.9121% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `copy` **(Many-Argument Workhorses)** (Impact: 179.4)
    * *Intent:* /// Copy `count` items from `read_address` to `write_address` for the /// specified stream or future...
  * `guest_read` **(Many-Argument Workhorses)** (Impact: 166.3)
    * *Intent:* /// Read from the specified stream or future from the guest.
  * `guest_write` **(Many-Argument Workhorses)** (Impact: 163.8)
    * *Intent:* /// Write to the specified stream or future from the guest.
  * `new_transmit` **(Many-Argument Workhorses)** (Impact: 99.0)
  * `set_consumer` **(Many-Argument Workhorses)** (Impact: 97.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 59 instances
* *Async & Concurrency (weighted view):* 194
* *Manual Memory Allocation (weighted view):* 8
* *State Mutation (weighted view):* 181
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 592`, Structural Keywords (return/def/void/export) `structural_boundaries: 903`, Calls & Signatures With Arguments `args: 250`, Function Declarations `func_start: 168`, Class / Struct Declarations `class_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 63`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 18`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 101`, Async & Concurrency `concurrency: 144`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 73`, Documentation Blocks `doc: 623`, Test Assertions `test: 20`, Locks & Synchronization `sync_locks: 7`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.538
  * `Betweenness (structural):` 0.001744 | `Closeness (structural):` 0.120321
  * `Imports (Out-Degree: 24):` buffers, buffers::Extender, buffers::ReadBuffer, buffers::SliceBuffer, buffers::UntypedWriteBuffer, buffers::VecBuffer, buffers::WriteBuffer, core::fmt...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `winch/codegen/src/visitor.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.638)
- **Top Global Matches:** file_cluster_15: 9.638, file_cluster_10: 9.649, file_cluster_0: 9.965
- **Magnitude:** 2207.16 | **LOC:** 4688 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **84**; blast radius 0.134; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (84.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (26.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_br_table` **(Many-Argument Workhorses)** (Impact: 41.2)
  * `visit_br_if` **(Compute Cores)** (Impact: 36.1)
  * `visit_table_set` **(Compute Cores)** (Impact: 17.3)
  * `visit_memory_copy` **(Compute Cores)** (Impact: 17.2)
  * `visit_call_indirect` **(Many-Argument Workhorses)** (Impact: 15.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 96
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 371`, Structural Keywords (return/def/void/export) `structural_boundaries: 873`, Calls & Signatures With Arguments `args: 759`, Function Declarations `func_start: 511`
* *Risk/State:* State Mutation `state_mutation: 36`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 508`, Imports & Includes `import: 62`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 11`, Locks & Synchronization `sync_locks: 14`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.134
  * `Betweenness (structural):` 2e-05 | `Closeness (structural):` 0.075466
  * `Imports (Out-Degree: 14):` DivKind::*, OperandSize::*, RemKind::*, ShiftKind::*, WasmValType::*, crate::Result, crate::abi::RetArea, crate::bail...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `crates/wit-bindgen/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.43)
- **Top Global Matches:** file_cluster_4: 6.43, file_cluster_12: 10.086, file_cluster_15: 10.536
- **Magnitude:** 1908.72 | **LOC:** 3556 | **CtrlFlow:** 11.7% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **34**; blast radius 1.017; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.6%)
- **Documentation Coverage:** 91.1111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generate_guest_import_closure` **(Many-Argument Workhorses)** (Impact: 106.7)
  * `generate_trait` **(Many-Argument Workhorses)** (Impact: 92.5)
  * `define_rust_guest_export` **(Many-Argument Workhorses)** (Impact: 62.8)
  * `world_add_to_linker` **(Many-Argument Workhorses)** (Impact: 55.8)
  * `export` **(Many-Argument Workhorses)** (Impact: 48.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 187 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 10
* *State Mutation (weighted view):* 709
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 341`, Structural Keywords (return/def/void/export) `structural_boundaries: 489`, Calls & Signatures With Arguments `args: 165`, Function Declarations `func_start: 109`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, Process Exit, Eval & Shell Execution `high_risk_execution: 13`, State Mutation `state_mutation: 335`, TODO / Stub Markers `planned_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 164`, Test Assertions `test: 5`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.017
  * `Betweenness (structural):` 0.001796 | `Closeness (structural):` 0.09695
  * `Imports (Out-Degree: 9):` config, rust, source, types, anyhow::bail, config::FunctionConfig, config::FunctionFilter, config::FunctionFlags...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `cranelift/reader/src/parser.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.671)
- **Top Global Matches:** file_cluster_4: 9.671, file_cluster_12: 10.306, file_cluster_5: 10.817
- **Magnitude:** 1781.1 | **LOC:** 3719 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **26** in-repo importer(s); it depends on **80**; blast radius 1.116; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (54.0%), Guard Balance (formerly Safety Score) (51.9%), Mutation Surface (formerly State Flux) (44.1%)
- **Documentation Coverage:** 80.6818% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_inst_operands` **(Many-Argument Workhorses)** (Impact: 363.2)
    * *Intent:* // Parse the operands following the instruction opcode. // This depends on the format of the opcode.
  * `parse_instruction` **(Many-Argument Workhorses)** (Impact: 98.7)
    * *Intent:* // Parse an instruction, append it to `block`. // // instruction ::= [inst-results "="] Opcode(opc) ...
  * `parse_exception_table` **(Compute Cores)** (Impact: 39.5)
    * *Intent:* // Parse an exception-table decl. // // exception-table ::= * SigRef(sig) "," BlockCall "," "[" (exc...
  * `parse_basic_block` **(Compute Cores)** (Impact: 37.9)
    * *Intent:* // Parse a basic block, add contents to `ctx`. // // extended-basic-block ::= * block-header { instr...
  * `parse_target_specs` **(Many-Argument Workhorses)** (Impact: 34.0)
    * *Intent:* /// Parse a list of target specs. /// /// Accept a mix of `target` and `set` command lines. The `set...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 160
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 616`, Structural Keywords (return/def/void/export) `structural_boundaries: 622`, Calls & Signatures With Arguments `args: 186`, Function Declarations `func_start: 142`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 82`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 66`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 63`, Documentation Blocks `doc: 83`, Test Assertions `test: 176`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.116
  * `Betweenness (structural):` 0.020167 | `Closeness (structural):` 0.151641
  * `Imports (Out-Degree: 33):` cranelift_codegen::data_value::DataValue, cranelift_codegen::entity::EntityRef, cranelift_codegen::entity::PrimaryMap, cranelift_codegen::ir, cranelift_codegen::ir::AbiParam, cranelift_codegen::ir::ArgumentExtension, cranelift_codegen::ir::ArgumentPurpose, cranelift_codegen::ir::Block...
  * `Imported By (In-Degree: 26):` (Excluded from Brief to save tokens)

### `crates/wasi/src/p1.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.93)
- **Top Global Matches:** file_cluster_4: 7.93, file_cluster_0: 9.439, file_cluster_15: 10.347
- **Magnitude:** 1508.34 | **LOC:** 2719 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **52**; blast radius 0.36; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (84.7%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (66.2%), Guard Balance (formerly Safety Score) (51.3%)
- **Documentation Coverage:** 55.2% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `poll_oneoff` **(Many-Argument Workhorses)** (Impact: 162.1)
  * `fd_read` **(Many-Argument Workhorses)** (Impact: 57.5)
    * *Intent:* /// Read from a file descriptor. /// NOTE: This is similar to `readv` in POSIX.
  * `fd_write_impl` **(Many-Argument Workhorses)** (Impact: 55.8)
    * *Intent:* /// Shared implementation of `fd_write` and `fd_pwrite`.
  * `path_open` **(Many-Argument Workhorses)** (Impact: 50.3)
    * *Intent:* /// Open a file or directory. /// NOTE: This is similar to `openat` in POSIX.
  * `fd_readdir` **(Many-Argument Workhorses)** (Impact: 49.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 53 instances
* *Async & Concurrency (weighted view):* 102
* *State Mutation (weighted view):* 165
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 406`, Structural Keywords (return/def/void/export) `structural_boundaries: 569`, Calls & Signatures With Arguments `args: 141`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 59`, TODO / Stub Markers `planned_debt: 9`
* *Architecture:* Public / Exported Surface `api: 28`, Async & Concurrency `concurrency: 77`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 343`, Test Assertions `test: 5`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.36
  * `Betweenness (structural):` 0.012286 | `Closeness (structural):` 0.090926
  * `Imports (Out-Degree: 24):` crate::ResourceTable, crate::WasiCtx, crate::WasiCtxView, crate::WasiView, crate::cli::WasiCliView, crate::clocks::WasiClocksView, crate::filesystem::WasiFilesystemView, crate::p2::FsError...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `cranelift/codegen/src/isa/s390x/inst/emit_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.158)
- **Top Global Matches:** file_cluster_12: 8.158, file_cluster_7: 9.251, file_cluster_2: 9.388
- **Magnitude:** 1493.44 | **LOC:** 13968 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.132; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (74.1%), Guard Balance (formerly Safety Score) (57.9%), Complexity Load (formerly Cognitive Load) (9.9%), Connectivity (formerly Api Exposure) (9.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_s390x_binemit` **(I/O & Config Routines)** (Impact: 15.5)
  * `simm20_zero` **(Annotated & Test Methods)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 338`, State Mutation `state_mutation: 1198`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.132
  * `Betweenness (structural):` 9e-05 | `Closeness (structural):` 0.093966
  * `Imports (Out-Degree: 12):` crate::ir::MemFlags, crate::ir::TrapCode, crate::isa::s390x::inst::*, crate::isa::s390x::settings, crate::settings::Configurable
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `crates/cranelift/src/func_environ.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.075)
- **Top Global Matches:** file_cluster_12: 7.075, file_cluster_15: 8.336, file_cluster_0: 8.447
- **Magnitude:** 1410.58 | **LOC:** 4333 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **87**; blast radius 0.256; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (97.2%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (55.1%), Guard Balance (formerly Safety Score) (52.5%)
- **Documentation Coverage:** 81.3889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_indirect_call_type_signature` **(Many-Argument Workhorses)** (Impact: 36.7)
  * `make_table` **(Many-Argument Workhorses)** (Impact: 21.7)
  * `translate_global_get` **(Many-Argument Workhorses)** (Impact: 19.1)
  * `translate_memory_size` **(Many-Argument Workhorses)** (Impact: 18.1)
  * `convert_pointer_to_index_type` **(Many-Argument Workhorses)** (Impact: 17.3)
    * *Intent:* /// Convert the target pointer-sized integer `val` into the memory/table's index type. /// /// For m...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 18 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 10
* *State Mutation (weighted view):* 79
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 207`, Structural Keywords (return/def/void/export) `structural_boundaries: 1018`, Calls & Signatures With Arguments `args: 242`, Function Declarations `func_start: 213`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, Process Exit, Eval & Shell Execution `high_risk_execution: 14`, State Mutation `state_mutation: 43`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 167`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 156`, Test Assertions `test: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.256
  * `Betweenness (structural):` 0.004557 | `Closeness (structural):` 0.116059
  * `Imports (Out-Degree: 46):` gc, stack_switching, cranelift_codegen::cursor::FuncCursor, cranelift_codegen::ir, cranelift_codegen::ir::ArgumentPurpose, cranelift_codegen::ir::Block, cranelift_codegen::ir::BlockArg, cranelift_codegen::ir::ConstantData...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `winch/codegen/src/isa/x64/masm.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.155)
- **Top Global Matches:** file_cluster_15: 7.155, file_cluster_0: 7.439, file_cluster_16: 8.712
- **Magnitude:** 1402.34 | **LOC:** 3598 | **CtrlFlow:** 11.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **97**; blast radius 0.133; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (71.4%), Guard Balance (formerly Safety Score) (51.5%), Mutation Surface (formerly State Flux) (15.2%)
- **Documentation Coverage:** 97.1774% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `v128_shift` **(Many-Argument Workhorses)** (Impact: 46.9)
  * `wasm_load` **(Many-Argument Workhorses)** (Impact: 41.1)
  * `splat` **(Many-Argument Workhorses)** (Impact: 37.5)
  * `atomic_rmw` **(Many-Argument Workhorses)** (Impact: 34.8)
  * `popcnt` **(Many-Argument Workhorses)** (Impact: 27.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 308`, Structural Keywords (return/def/void/export) `structural_boundaries: 336`, Calls & Signatures With Arguments `args: 243`, Function Declarations `func_start: 148`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 25`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 101`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 22`, Test Assertions `test: 8`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.133
  * `Betweenness (structural):` 8e-06 | `Closeness (structural):` 0.076681
  * `Imports (Out-Degree: 30):` IntCmpKind::*, cranelift_codegen::Final, cranelift_codegen::MachBufferFinalized, cranelift_codegen::MachLabel, cranelift_codegen::binemit::CodeOffset, cranelift_codegen::ir::MemFlags, cranelift_codegen::ir::RelSourceLoc, cranelift_codegen::ir::SourceLoc...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/all/component_model/func.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.925)
- **Top Global Matches:** file_cluster_4: 8.925, file_cluster_6: 9.541, file_cluster_12: 14.404
- **Magnitude:** 1240.84 | **LOC:** 4649 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 0.131; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (72.2%), Concurrency Surface (formerly Concurrency) (62.6%), Guard Balance (formerly Safety Score) (50.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (49.6%)
- **Documentation Coverage:** 91.8919% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `integers` **(I/O & Config Routines)** (Impact: 93.6)
  * `test_many_results` **(Many-Argument Workhorses)** (Impact: 92.3)
  * `test_many_parameters` **(Many-Argument Workhorses)** (Impact: 61.7)
  * `option` **(I/O & Config Routines)** (Impact: 42.6)
  * `some_traps` **(I/O & Config Routines)** (Impact: 39.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 19 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 17 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 13
* *Async & Concurrency (weighted view):* 133
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 509`, Structural Keywords (return/def/void/export) `structural_boundaries: 1028`, Calls & Signatures With Arguments `args: 144`, Function Declarations `func_start: 84`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 67`, Process Exit, Eval & Shell Execution `high_risk_execution: 32`, State Mutation `state_mutation: 19`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Public / Exported Surface `api: 64`, Async & Concurrency `concurrency: 123`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 12`, Test Assertions `test: 267`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.131
  * `Betweenness (structural):` 8e-06 | `Closeness (structural):` 0.076325
  * `Imports (Out-Degree: 15):` std::sync::Arc, std::sync::atomic::AtomicBool, std::sync::atomic::Ordering::SeqCst, super::ApiStyle, super::REALLOC_AND_FREE, wasmtime::Config, wasmtime::Engine, wasmtime::Result...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `crates/environ/src/fact/trampoline.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.997)
- **Top Global Matches:** file_cluster_12: 7.997, file_cluster_0: 8.396, file_cluster_15: 8.712
- **Magnitude:** 1239.84 | **LOC:** 4420 | **CtrlFlow:** 8.9% | **Authorship Centralization:** 80.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **56**; blast radius 0.21; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (67.9%), Guard Balance (formerly Safety Score) (61.5%), Debt Markers (formerly Tech Debt) (29.7%)
- **Documentation Coverage:** 78.626% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `translate_map` **(Many-Argument Workhorses)** (Impact: 49.0)
    * *Intent:* /// Translates a map from one component's memory to another. /// /// In the Component Model, a `map<...
  * `convert_variant` **(Many-Argument Workhorses)** (Impact: 48.8)
  * `compile_sync_to_sync_adapter` **(Many-Argument Workhorses)** (Impact: 45.7)
    * *Intent:* /// Compile an adapter function supporting a sync-lowered import to a /// sync-lifted export. /// //...
  * `translate` **(Many-Argument Workhorses)** (Impact: 41.1)
  * `begin_translate_sequence` **(Many-Argument Workhorses)** (Impact: 37.5)
    * *Intent:* /// Shared preamble for translating list-like sequences (lists and maps). /// /// Emits: load ptr/le...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Amplified Cascading Flux:* 13 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 92
* *State Mutation (weighted view):* 59
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 285`, Structural Keywords (return/def/void/export) `structural_boundaries: 537`, Calls & Signatures With Arguments `args: 180`, Function Declarations `func_start: 128`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 38`, Process Exit, Eval & Shell Execution `high_risk_execution: 97`, State Mutation `state_mutation: 33`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 101`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 198`, Test Assertions `test: 46`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.21
  * `Betweenness (structural):` 2e-05 | `Closeness (structural):` 0.146418
  * `Imports (Out-Degree: 11):` crate::FuncIndex, crate::GlobalIndex, crate::Trap, crate::component::CanonicalAbiInfo, crate::component::ComponentTypesBuilder, crate::component::FLAG_MAY_LEAVE, crate::component::FixedEncoding, crate::component::FlatType...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `crates/debugger/src/host/api.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.042)
- **Top Global Matches:** file_cluster_0: 6.042, file_cluster_5: 9.011, file_cluster_12: 9.842
- **Magnitude:** 1235.64 | **LOC:** 1056 | **CtrlFlow:** 27.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **26**; blast radius 0.385; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (96.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (74.4%)
- **Documentation Coverage:** 98.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make` **(Generic / Templated Code)** (Impact: 16.4)
  * `get_memory` **(Generic / Templated Code)** (Impact: 14.1)
  * `get_global` **(Generic / Templated Code)** (Impact: 14.1)
  * `get_table` **(Generic / Templated Code)** (Impact: 14.1)
  * `get_func` **(Generic / Templated Code)** (Impact: 14.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 34 instances
* *Amplified Cascading Flux:* 43 instances
* *Async & Concurrency (weighted view):* 320
* *State Mutation (weighted view):* 130
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 252`, Structural Keywords (return/def/void/export) `structural_boundaries: 343`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 97`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 44`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 61`, Async & Concurrency `concurrency: 150`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 33`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.385
  * `Betweenness (structural):` 0.003126 | `Closeness (structural):` 0.083724
  * `Imports (Out-Degree: 10):` crate::DebugRunResult, crate::host::bindings::wasm_type_to_val_type, crate::host::opaque::OpaqueDebugger, crate::host::wit, std::pin::Pin, std::sync::Arc, std::sync::atomic::AtomicBool, std::sync::atomic::Ordering...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `crates/cranelift/src/translate/code_translator.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.967)
- **Top Global Matches:** file_cluster_4: 7.967, file_cluster_15: 8.4, file_cluster_12: 9.115
- **Magnitude:** 1233.26 | **LOC:** 4498 | **CtrlFlow:** 8.7% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **54**; blast radius 0.147; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (67.9%), Guard Balance (formerly Safety Score) (53.2%), Mutation Surface (formerly State Flux) (23.3%)
- **Documentation Coverage:** 48.4848% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `translate_operator` **(Many-Argument Workhorses)** (Impact: 799.2)
    * *Intent:* /// Translates wasm operators into Cranelift IR instructions.
  * `translate_unreachable_operator` **(Many-Argument Workhorses)** (Impact: 31.9)
    * *Intent:* /// Deals with a Wasm instruction located in an unreachable portion of the code. Most of them /// ar...
  * `create_catch_block` **(Many-Argument Workhorses)** (Impact: 23.5)
  * `translate_atomic_cas` **(Many-Argument Workhorses)** (Impact: 22.2)
  * `translate_atomic_rmw` **(Many-Argument Workhorses)** (Impact: 21.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 32 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 17
* *State Mutation (weighted view):* 112
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 308`, Structural Keywords (return/def/void/export) `structural_boundaries: 959`, Calls & Signatures With Arguments `args: 176`, Function Declarations `func_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 18`, State Mutation `state_mutation: 48`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 124`, Test Assertions `test: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.147
  * `Betweenness (structural):` 5.7e-05 | `Closeness (structural):` 0.098815
  * `Imports (Out-Degree: 21):` cranelift_codegen::ir, cranelift_codegen::ir::AtomicRmwOp, cranelift_codegen::ir::BlockArg, cranelift_codegen::ir::ExceptionTag, cranelift_codegen::ir::InstBuilder, cranelift_codegen::ir::JumpTableData, cranelift_codegen::ir::MemFlags, cranelift_codegen::ir::Value...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `cranelift/interpreter/src/step.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 10.45)
- **Top Global Matches:** file_cluster_6: 10.45, file_cluster_4: 10.56, file_cluster_5: 15.006
- **Magnitude:** 1137.84 | **LOC:** 1656 | **CtrlFlow:** 35.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **36**; blast radius 0.233; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.0%), Mutation Surface (formerly State Flux) (41.6%), Complexity Load (formerly Cognitive Load) (31.2%)
- **Documentation Coverage:** 22.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `step` **(Many-Argument Workhorses)** (Impact: 848.2)
    * *Intent:* /// Interpret a single Cranelift instruction. Note that program traps and interpreter errors are ///...
  * `fcmp` **(Compute Cores)** (Impact: 38.9)
    * *Intent:* /// Compare two values using the given floating point condition `code`.
  * `icmp` **(Many-Argument Workhorses)** (Impact: 36.0)
    * *Intent:* /// Compare two values using the given integer condition `code`.
  * `extractlanes` **(Stateful Encapsulated Methods)** (Impact: 19.1)
    * *Intent:* /// Converts a SIMD vector value into a Rust array of [Value] for processing. /// If `x` is a scalar...
  * `binary_arith` **(Generic / Templated Code)** (Impact: 12.2)
    * *Intent:* /// Performs the supplied binary arithmetic `op` on two values, either vector or scalar.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 13 instances
* *Amplified Cascading Flux:* 25 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 27
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 500`, Structural Keywords (return/def/void/export) `structural_boundaries: 314`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 46`, Process Exit, Eval & Shell Execution `high_risk_execution: 40`, State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 35`, Test Assertions `test: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 0.000296 | `Closeness (structural):` 0.116801
  * `Imports (Out-Degree: 16):` cranelift_codegen::data_value::DataValue, cranelift_codegen::ir::AbiParam, cranelift_codegen::ir::AtomicRmwOp, cranelift_codegen::ir::Block, cranelift_codegen::ir::BlockArg, cranelift_codegen::ir::BlockCall, cranelift_codegen::ir::Endianness, cranelift_codegen::ir::ExternalName...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `winch/codegen/src/isa/x64/asm.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.0)
- **Top Global Matches:** file_cluster_12: 8.0, file_cluster_10: 8.577, file_cluster_15: 8.732
- **Magnitude:** 1128.4 | **LOC:** 2817 | **CtrlFlow:** 7.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **67**; blast radius 0.138; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (75.9%), Guard Balance (formerly Safety Score) (71.3%), Debt Markers (formerly Tech Debt) (9.7%)
- **Documentation Coverage:** 21.372% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `div` **(Many-Argument Workhorses)** (Impact: 12.5)
    * *Intent:* /// Signed/unsigned division. /// /// Emits a sequence of instructions to ensure the correctness of ...
  * `cmp_ir` **(Many-Argument Workhorses)** (Impact: 12.5)
  * `rem` **(Many-Argument Workhorses)** (Impact: 11.9)
    * *Intent:* /// Signed/unsigned remainder. /// /// Emits a sequence of instructions to ensure the correctness of...
  * `movzx_mr` **(Many-Argument Workhorses)** (Impact: 11.5)
    * *Intent:* /// Zero-extend memory-to-register load.
  * `cmov` **(Many-Argument Workhorses)** (Impact: 11.5)
    * *Intent:* /// Integer register conditional move.
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 167`, Structural Keywords (return/def/void/export) `structural_boundaries: 599`, Calls & Signatures With Arguments `args: 293`, Function Declarations `func_start: 202`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, Process Exit, Eval & Shell Execution `high_risk_execution: 130`, TODO / Stub Markers `planned_debt: 12`
* *Architecture:* Public / Exported Surface `api: 183`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 277`, Test Assertions `test: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.138
  * `Betweenness (structural):` 0.001536 | `Closeness (structural):` 0.085793
  * `Imports (Out-Degree: 29):` IntCmpKind::*, MulWideKind::*, OperandSize::*, cranelift_assembler_x64, cranelift_codegen::CallInfo, cranelift_codegen::Final, cranelift_codegen::MachBuffer, cranelift_codegen::MachBufferFinalized...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `cranelift/isle/veri/veri_engine/src/type_inference.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.209)
- **Top Global Matches:** file_cluster_6: 6.209, file_cluster_4: 12.484, file_cluster_8: 13.079
- **Magnitude:** 1111.62 | **LOC:** 2453 | **CtrlFlow:** 7.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **22**; blast radius 0.298; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.8%), Connectivity (formerly Api Exposure) (45.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_rule_constraints` **(Many-Argument Workhorses)** (Impact: 121.5)
  * `solve_constraints` **(Many-Argument Workhorses)** (Impact: 111.4)
    * *Intent:* // // t4 = bv // t1 = bv // t7 = bv // // would result in: // bv16 -> t2, t6, t1 // bv8 -> t3, t5, t...
  * `add_annotation_constraints` **(Many-Argument Workhorses)** (Impact: 69.6)
  * `type_annotations_using_rule` **(Many-Argument Workhorses)** (Impact: 57.4)
  * `create_parse_tree_pattern` **(Many-Argument Workhorses)** (Impact: 45.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 8 instances
* *Amplified Cascading Flux:* 82 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 5
* *State Mutation (weighted view):* 527
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 148`, Structural Keywords (return/def/void/export) `structural_boundaries: 415`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, Process Exit, Eval & Shell Execution `high_risk_execution: 13`, State Mutation `state_mutation: 363`, Commented-Out Code `dead_code: 9`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.298
  * `Betweenness (structural):` 0.001663 | `Closeness (structural):` 0.003678
  * `Imports (Out-Degree: 8):` cranelift_isle, crate::Config, crate::FLAGS_WIDTH, crate::REG_WIDTH, crate::annotations::AnnotationEnv, crate::termname::pattern_contains_termname, isle::sema::Pattern, isle::sema::TermEnv...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `tests/all/cli_tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.48)
- **Top Global Matches:** file_cluster_12: 7.48, file_cluster_5: 8.181, file_cluster_7: 8.668
- **Magnitude:** 1104.92 | **LOC:** 3329 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 88.9%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **28**; blast radius 0.21; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (87.2%), Concurrency Surface (formerly Concurrency) (73.7%), Connectivity (formerly Api Exposure) (68.5%), Guard Balance (formerly Safety Score) (50.7%)
- **Documentation Coverage:** 97.8723% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cli_serve_sleep` **(Many-Argument Workhorses)** (Impact: 24.9)
  * `cli_serve_hello_world` **(Many-Argument Workhorses)** (Impact: 24.7)
  * `preview2_stdin` **(I/O & Config Routines)** (Impact: 24.1)
  * `spawn` **(Callbacks & Closures)** (Impact: 17.2)
  * `config_cli_flag` **(I/O & Config Routines)** (Impact: 14.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 109
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 414`, Structural Keywords (return/def/void/export) `structural_boundaries: 488`, Calls & Signatures With Arguments `args: 192`, Function Declarations `func_start: 151`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 112`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 8`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 51`, Public / Exported Surface `api: 131`, Async & Concurrency `concurrency: 99`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 9`, Test Assertions `test: 337`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.21
  * `Betweenness (structural):` 0.000422 | `Closeness (structural):` 0.08616
  * `Imports (Out-Degree: 5):` http_body_util::BodyExt, hyper::header::HeaderValue, self::get_wasmtime_command, self::run_wasmtime, std::fs::File, std::io, std::io::BufRead, std::io::BufReader...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `crates/wasmtime/src/runtime/types.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.729)
- **Top Global Matches:** file_cluster_0: 8.729, file_cluster_12: 9.619, file_cluster_16: 9.774
- **Magnitude:** 1097.42 | **LOC:** 3654 | **CtrlFlow:** 8.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **71** in-repo importer(s); it depends on **41**; blast radius 2.077; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (97.4%), Connectivity (formerly Api Exposure) (85.9%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (67.9%)
- **Documentation Coverage:** 26.9147% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `with_finality_and_supertype` **(Many-Argument Workhorses)** (Impact: 51.6)
    * *Intent:* /// Create a new function type with the given finality, supertype, parameter /// types, and result t...
  * `fmt` **(Compute Cores)** (Impact: 21.7)
  * `with_finality_and_supertype` **(Many-Argument Workhorses)** (Impact: 16.3)
    * *Intent:* /// fields. /// /// The result will be associated with the given engine, and attempts to use /// it ...
  * `validate` **(Defensive Guards)** (Impact: 13.4)
  * `_new` **(Many-Argument Workhorses)** (Impact: 11.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 166`, Structural Keywords (return/def/void/export) `structural_boundaries: 218`, Calls & Signatures With Arguments `args: 309`, Function Declarations `func_start: 244`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 15`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 33`
* *Architecture:* Public / Exported Surface `api: 264`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 1016`, Test Assertions `test: 26`, Immutability (const/readonly/final) `immutability_locks: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.077
  * `Betweenness (structural):` 0.024165 | `Closeness (structural):` 0.176435
  * `Imports (Out-Degree: 17):` matching, HeapType::*, Mutability, core::fmt, core::fmt::Display, core::fmt::Write, crate::AsContextMut, crate::Engine...
  * `Imported By (In-Degree: 71):` (Excluded from Brief to save tokens)

### `crates/wasi-common/src/snapshots/preview_1.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.82)
- **Top Global Matches:** file_cluster_4: 7.82, file_cluster_12: 10.691, file_cluster_5: 10.852
- **Magnitude:** 1090.0 | **LOC:** 1571 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **41**; blast radius 1.713; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (95.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (57.7%), Guard Balance (formerly Safety Score) (53.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `poll_oneoff` **(Many-Argument Workhorses)** (Impact: 106.2)
  * `fd_pread` **(Many-Argument Workhorses)** (Impact: 49.9)
  * `fd_read` **(Many-Argument Workhorses)** (Impact: 45.9)
  * `sock_recv` **(Many-Argument Workhorses)** (Impact: 45.0)
  * `path_open` **(Many-Argument Workhorses)** (Impact: 43.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 24 instances
* *Async & Concurrency (weighted view):* 89
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 289`, Structural Keywords (return/def/void/export) `structural_boundaries: 407`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 61`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 25`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 51`, Async & Concurrency `concurrency: 84`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Test Assertions `test: 3`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.713
  * `Betweenness (structural):` 0.000918 | `Closeness (structural):` 0.07934
  * `Imports (Out-Degree: 13):` error, cap_std::time::Duration, cap_std::time::SystemClock, crate::EnvError, crate::I32Exit, crate::SystemTimeSpec, crate::WasiCtx, crate::dir::DirEntry...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `cranelift/codegen/src/isa/s390x/inst/emit.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.606)
- **Top Global Matches:** file_cluster_15: 8.606, file_cluster_4: 8.728, file_cluster_12: 9.019
- **Magnitude:** 1060.52 | **LOC:** 3707 | **CtrlFlow:** 7.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 0.152; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.4%), Mutation Surface (formerly State Flux) (50.6%), Connectivity (formerly Api Exposure) (42.9%)
- **Documentation Coverage:** 42.2535% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emit_with_alloc_consumer` **(Many-Argument Workhorses)** (Impact: 471.4)
  * `mem_finalize` **(Many-Argument Workhorses)** (Impact: 52.4)
    * *Intent:* /// Memory addressing mode finalization: convert "special" modes (e.g., /// generic arbitrary stack ...
  * `mem_emit` **(Many-Argument Workhorses)** (Impact: 22.6)
  * `mem_rs_emit` **(Many-Argument Workhorses)** (Impact: 18.4)
  * `mem_imm8_emit` **(Many-Argument Workhorses)** (Impact: 17.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 10 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 53
* *State Mutation (weighted view):* 193
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 182`, Structural Keywords (return/def/void/export) `structural_boundaries: 662`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, Process Exit, Eval & Shell Execution `high_risk_execution: 56`, State Mutation `state_mutation: 173`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 252`, Test Assertions `test: 48`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.152
  * `Betweenness (structural):` 0.000303 | `Closeness (structural):` 0.109185
  * `Imports (Out-Degree: 14):` cranelift_control::ControlPlane, crate::ir, crate::ir::LibCall, crate::ir::MemFlags, crate::ir::TrapCode, crate::isa::CallConv, crate::isa::s390x::abi::REG_SAVE_AREA_SIZE, crate::isa::s390x::inst::*...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `crates/wasmtime/src/runtime/component/func/typed.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.943)
- **Top Global Matches:** file_cluster_0: 6.943, file_cluster_5: 9.157, file_cluster_12: 9.997
- **Magnitude:** 993.56 | **LOC:** 3185 | **CtrlFlow:** 13.3% | **Authorship Centralization:** 85.7%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **38**; blast radius 0.159; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (78.8%), Debt Markers (formerly Tech Debt) (53.4%), Connectivity (formerly Api Exposure) (49.9%)
- **Documentation Coverage:** 67.7632% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lower_string` **(Many-Argument Workhorses)** (Impact: 43.9)
  * `lift_try_map` **(Many-Argument Workhorses)** (Impact: 31.0)
  * `prepare_call` **(Many-Argument Workhorses)** (Impact: 23.6)
    * *Intent:* /// Calls `concurrent::prepare_call` with monomorphized functions for /// lowering the parameters an...
  * `lower_map_iter` **(Generic / Templated Code)** (Impact: 21.7)
  * `call_async` **(Generic / Templated Code)** (Impact: 19.6)
    * *Intent:* /// Exactly like [`Self::call`], except for invoking WebAssembly /// [asynchronously](crate#async). ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 83
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 274`, Structural Keywords (return/def/void/export) `structural_boundaries: 469`, Calls & Signatures With Arguments `args: 156`, Function Declarations `func_start: 127`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 43`, TODO / Stub Markers `planned_debt: 12`, FIXME / HACK Markers `fragile_debt: 7`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 35`, Async & Concurrency `concurrency: 17`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 551`, Test Assertions `test: 57`, Immutability (const/readonly/final) `immutability_locks: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.159
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.116046
  * `Imports (Out-Degree: 14):` alloc::borrow::Cow, core::fmt, core::hash::Hash, core::iter, core::marker, core::mem, core::mem::MaybeUninit, core::ptr::NonNull...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `cranelift/codegen/src/verifier/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.114)
- **Top Global Matches:** file_cluster_4: 7.114, file_cluster_15: 9.496, file_cluster_0: 9.807
- **Magnitude:** 983.46 | **LOC:** 2313 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **55**; blast radius 0.988; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (26.3%), Mutation Surface (formerly State Flux) (19.8%)
- **Documentation Coverage:** 76.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `verify_entity_references` **(Many-Argument Workhorses)** (Impact: 117.3)
  * `typecheck_variable_args` **(Many-Argument Workhorses)** (Impact: 38.5)
    * *Intent:* /// Typecheck both instructions that contain variable arguments like calls, and those that /// inclu...
  * `block_call_arg_ty` **(Many-Argument Workhorses)** (Impact: 36.0)
  * `verify_global_values` **(Many-Argument Workhorses)** (Impact: 31.8)
    * *Intent:* // Check for: // - cycles in the global value declarations. // - use of 'vmctx' when no special para...
  * `verify_inst_arg` **(Many-Argument Workhorses)** (Impact: 31.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 7 instances
* *Amplified Cascading Flux:* 15 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 299`, Structural Keywords (return/def/void/export) `structural_boundaries: 354`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 78`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 19`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 113`, Test Assertions `test: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.988
  * `Betweenness (structural):` 0.001556 | `Closeness (structural):` 0.139877
  * `Imports (Out-Degree: 20):` alloc::collections::BTreeSet, alloc::string::String, alloc::string::ToString, alloc::vec::Vec, core::fmt, core::fmt::Display, core::fmt::Formatter, cranelift_entity::packed_option::ReservedValue...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `cranelift/codegen/src/isa/aarch64/inst/emit.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.74)
- **Top Global Matches:** file_cluster_15: 8.74, file_cluster_16: 8.939, file_cluster_12: 9.066
- **Magnitude:** 970.58 | **LOC:** 3699 | **CtrlFlow:** 7.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **6**; blast radius 0.208; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (41.6%), Connectivity (formerly Api Exposure) (35.0%)
- **Documentation Coverage:** 85.5422% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emit` **(Many-Argument Workhorses)** (Impact: 644.3)
  * `mem_finalize` **(Many-Argument Workhorses)** (Impact: 24.1)
    * *Intent:* /// Memory addressing mode finalization: convert "special" modes (e.g., /// generic arbitrary stack ...
  * `emit_return_call_common_sequence` **(Many-Argument Workhorses)** (Impact: 15.9)
  * `enc_ldst_reg` **(Many-Argument Workhorses)** (Impact: 11.8)
  * `enc_acq_rel` **(Many-Argument Workhorses)** (Impact: 11.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 10 instances
* *Amplified Cascading Flux:* 2 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 35
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 199`, Structural Keywords (return/def/void/export) `structural_boundaries: 398`, Calls & Signatures With Arguments `args: 224`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 45`, State Mutation `state_mutation: 9`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 16`, Test Assertions `test: 148`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.208
  * `Betweenness (structural):` 0.000499 | `Closeness (structural):` 0.127162
  * `Imports (Out-Degree: 13):` cranelift_control::ControlPlane, crate::ir, crate::ir::types::*, crate::isa::aarch64, crate::isa::aarch64::inst::*, crate::trace
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `cranelift/codegen/src/opts/div_const.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.282)
- **Top Global Matches:** file_cluster_4: 8.282, file_cluster_15: 9.603, file_cluster_9: 10.338
- **Magnitude:** 966.74 | **LOC:** 1215 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 0.131; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.2%), Complexity Load (formerly Cognitive Load) (55.2%)
- **Documentation Coverage:** 42.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_magic_generators_give_correct_numbers` **(I/O & Config Routines)** (Impact: 77.2)
  * `test_magic_generators_dont_panic` **(I/O & Config Routines)** (Impact: 37.4)
  * `test_magic_s32_inner` **(Compute Cores)** (Impact: 28.3)
    * *Intent:* // Compute the magic numbers for `d` and then use them to compute and // check `n / d` for around 10...
  * `test_magic_s64_inner` **(Compute Cores)** (Impact: 28.3)
    * *Intent:* // Compute the magic numbers for `d` and then use them to compute and // check `n / d` for around 10...
  * `magic_u32` **(Compute Cores)** (Impact: 20.6)
    * *Intent:* // The actual "magic number" generators follow.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 143 instances
* *State Mutation (weighted view):* 437
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 136`, Structural Keywords (return/def/void/export) `structural_boundaries: 224`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 151`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 17`, Test Assertions `test: 172`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.131
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.109759
  * `Imports (Out-Degree: 0):` proptest::strategy::Strategy, self::MS32, self::MS64, self::MU32, self::MU64, self::magic_s32, self::magic_s64, self::magic_u32...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `crates/wasmtime/src/runtime/vm/memory/static_.rs` (RUST) | Magnitude: 30.94 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Documentation Blocks (doc: 8), Calls & Signatures With Arguments (args: 7)
- `crates/wasmtime/src/runtime/values.rs` (RUST) | Magnitude: 355.12 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 676), Documentation Blocks (doc: 293), Generics & Type Parameters (generics: 122), Branches & Conditionals (branch: 105)
- `winch/codegen/src/isa/aarch64/address.rs` (RUST) | Magnitude: 60.48 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 132), Documentation Blocks (doc: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Branches & Conditionals (branch: 13)
- `crates/wasmtime/src/runtime/vm/mpk/disabled.rs` (RUST) | Magnitude: 28.42 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Decorators, Annotations & Attributes (decorators: 14), Public / Exported Surface (api: 11), Calls & Signatures With Arguments (args: 9)
- `cranelift/bforest/src/pool.rs` (RUST) | Magnitude: 85.96 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 144), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Variable Declarations (core_var_decl: 20), Generics & Type Parameters (generics: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `crates/wasmtime/src/runtime/vm/sys/miri/mod.rs` (RUST) | Magnitude: 9.08 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 6), Documentation Blocks (doc: 5), Pointers & Addressing (pointers: 5)
- `crates/c-api/src/types/export.rs` (RUST) | Magnitude: 15.2 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 6), Public / Exported Surface (api: 5)
- `cranelift/isle/fuzz/fuzz_targets/compile.rs` (RUST) | Magnitude: 15.6 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `crates/test-programs/src/bin/async_error_context.rs` (RUST) | Magnitude: 9.66 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Imports & Includes (import: 3), Calls & Signatures With Arguments (args: 2)
- `cranelift/codegen/src/isa/riscv64/inst/emit_tests.rs` (RUST) | Magnitude: 282.18 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2166), State Mutation (state_mutation: 202), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Locks & Synchronization (sync_locks: 22)
- `crates/c-api/include/wasmtime/component/types/component.hh` (CPP) | Magnitude: 73.88 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), Pointers & Addressing (pointers: 59), Immutability (const/readonly/final) (immutability_locks: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 50)
- `crates/test-programs/src/bin/async_error_context_caller.rs` (RUST) | Magnitude: 13.78 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Branches & Conditionals (branch: 2), Calls & Signatures With Arguments (args: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `crates/wasmtime/build.rs` (RUST) | Magnitude: 31.94 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 12)
- `cranelift/reader/src/sourcemap.rs` (RUST) | Magnitude: 111.2 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 149), Documentation Blocks (doc: 34), Calls & Signatures With Arguments (args: 32), Public / Exported Surface (api: 25)
- `cranelift/src/bugpoint.rs` (RUST) | Magnitude: 418.42 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 728), Structural Keywords (return/def/void/export) (structural_boundaries: 240), Branches & Conditionals (branch: 115), Variable Declarations (core_var_decl: 90)
- `crates/wizer/.github/workflows/release.yml` (YAML) | Magnitude: 29.98 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 113), Calls & Signatures With Arguments (args: 21), Imports & Includes (import: 13), Documentation Blocks (doc: 11)
- `cranelift/codegen/src/isa/aarch64/inst/emit_tests.rs` (RUST) | Magnitude: 863.96 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7541), State Mutation (state_mutation: 695), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 114), Variable Declarations (core_var_decl: 25)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `cranelift/assembler-x64/meta/src/instructions/atomic.rs` (RUST) | Magnitude: 3.44 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Bitwise Operations (bitwise_ops: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Imports & Includes (import: 2)
- `crates/jit-icache-coherence/src/lib.rs` (RUST) | Magnitude: 5.38 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 91), Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Branches & Conditionals (branch: 4)
- `tests/all/noextern.rs` (RUST) | Magnitude: 19.56 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 12)
- `crates/test-programs/src/bin/p2_cli_serve_sleep.rs` (RUST) | Magnitude: 4.22 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 4), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)
- `tests/all/missing_async.rs` (RUST) | Magnitude: 187.68 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 230), Structural Keywords (return/def/void/export) (structural_boundaries: 220), Variable Declarations (core_var_decl: 87), snake_case Names (design_snake_case: 86)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `crates/wasmtime/tests/unload-engine.rs` (RUST) | Magnitude: 5.48 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 5), Variable Declarations (core_var_decl: 5)
- `crates/test-programs/src/bin/p1_path_open_lots.rs` (RUST) | Magnitude: 17.98 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Variable Declarations (core_var_decl: 21), snake_case Names (design_snake_case: 21)
- `crates/wasi/tests/all/p1.rs` (RUST) | Magnitude: 242.38 | Delta: **0.136** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Async & Concurrency (concurrency: 107), Test Assertions (test: 104), Structural Keywords (return/def/void/export) (structural_boundaries: 76), Space Indentation (indent_spaces: 73)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `crates/c-api/tests/instance.cc` (CPP) | Magnitude: 8.64 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8)
- `winch/codegen/src/visitor.rs` (RUST) | Magnitude: 2207.16 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3927), Structural Keywords (return/def/void/export) (structural_boundaries: 873), Calls & Signatures With Arguments (args: 759), Pointers & Addressing (pointers: 512)
- `examples/fast_compilation.rs` (RUST) | Magnitude: 4.3 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Documentation Blocks (doc: 4), Variable Declarations (core_var_decl: 3)
- `cranelift/codegen/meta/src/cdsl/types.rs` (RUST) | Magnitude: 141.2 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 261), Structural Keywords (return/def/void/export) (structural_boundaries: 55), Documentation Blocks (doc: 52), Calls & Signatures With Arguments (args: 41)
- `crates/fuzzing/src/oom.rs` (RUST) | Magnitude: 100.02 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 155), Documentation Blocks (doc: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Calls & Signatures With Arguments (args: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `cranelift/codegen/meta/src/isa/pulley.rs` (RUST) | Magnitude: 3.28 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `crates/c-api/src/types/val.rs` (RUST) | Magnitude: 35.8 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Variable Declarations (core_var_decl: 26), Public / Exported Surface (api: 23), snake_case Names (design_snake_case: 17)
- `examples/hello.c` (C) | Magnitude: 43.62 | Delta: **0.146** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Pointers & Addressing (pointers: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Print / Console Output (debug_prints: 12)
- `tests/all/main.rs` (RUST) | Magnitude: 28.6 | Delta: **0.345** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 75), Space Indentation (indent_spaces: 41), Variable Declarations (core_var_decl: 9), Branches & Conditionals (branch: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `cranelift/interpreter/src/lib.rs` (RUST) | Magnitude: 22.16 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 8), Documentation Blocks (doc: 3)
- `crates/cranelift/src/translate/mod.rs` (RUST) | Magnitude: 21.26 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Documentation Blocks (doc: 11), Public / Exported Surface (api: 6), Imports & Includes (import: 6)
- `crates/wasmtime/src/runtime/gc/enabled.rs` (RUST) | Magnitude: 23.32 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Public / Exported Surface (api: 8), Imports & Includes (import: 8), Documentation Blocks (doc: 2)
- `cranelift/isle/isle/src/log.rs` (RUST) | Magnitude: 15.24 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Decorators, Annotations & Attributes (decorators: 4), Space Indentation (indent_spaces: 4), Documentation Blocks (doc: 3), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 2)
- `crates/wasi-preview1-component-adapter/provider/src/lib.rs` (RUST) | Magnitude: 17.64 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 40), Public / Exported Surface (api: 4), Global State (globals: 4), Immutability (const/readonly/final) (immutability_locks: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `crates/c-api/tests/memory.cc` (CPP) | Magnitude: 7.96 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Test Assertions (test: 19), Pointers & Addressing (pointers: 4), Imports & Includes (import: 3)
- `crates/c-api/tests/engine.cc` (CPP) | Magnitude: 4.42 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Variable Declarations (core_var_decl: 3), snake_case Names (design_snake_case: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `cranelift/assembler-x64/meta/src/instructions/unpack.rs` (RUST) | Magnitude: 3.08 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Bitwise Operations (bitwise_ops: 44), Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Imports & Includes (import: 2)
- `crates/wasi-tls/src/p3/util/mod.rs` (RUST) | Magnitude: 19.68 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 5), Private Scope (private/static/_name) (encapsulation: 5), Imports & Includes (import: 4)
- `crates/c-api/src/component/mod.rs` (RUST) | Magnitude: 21.24 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 6), Imports & Includes (import: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `cranelift/codegen/src/isa/s390x/abi.rs` (RUST) | Magnitude: 613.18 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1121), Documentation Blocks (doc: 146), Structural Keywords (return/def/void/export) (structural_boundaries: 134), Branches & Conditionals (branch: 109)
- `cranelift/isle/isle/src/sema.rs` (RUST) | Magnitude: 908.64 | Delta: **0.122** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2050), Structural Keywords (return/def/void/export) (structural_boundaries: 375), Documentation Blocks (doc: 289), Branches & Conditionals (branch: 198)
- `cranelift/codegen/src/isa/riscv64/inst/mod.rs` (RUST) | Magnitude: 496.2 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1597), Structural Keywords (return/def/void/export) (structural_boundaries: 319), Variable Declarations (core_var_decl: 227), snake_case Names (design_snake_case: 187)
- `crates/wiggle/generate/src/funcs.rs` (RUST) | Magnitude: 226.74 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 358), Structural Keywords (return/def/void/export) (structural_boundaries: 110), Variable Declarations (core_var_decl: 71), snake_case Names (design_snake_case: 66)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `src/commands/compile.rs` (RUST) | Magnitude: 79.44 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 201), Structural Keywords (return/def/void/export) (structural_boundaries: 54), Branches & Conditionals (branch: 42), Variable Declarations (core_var_decl: 26)
- `crates/wasmtime/src/runtime/vm/debug_builtins.rs` (RUST) | Magnitude: 11.62 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Pointers & Addressing (pointers: 9), Calls & Signatures With Arguments (args: 5)
- `crates/core/src/alloc/string.rs` (RUST) | Magnitude: 105.96 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 162), Structural Keywords (return/def/void/export) (structural_boundaries: 57), Calls & Signatures With Arguments (args: 27), Pointers & Addressing (pointers: 26)
- `crates/environ/src/trap_encoding.rs` (RUST) | Magnitude: 38.66 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 107), Documentation Blocks (doc: 80), Variable Declarations (core_var_decl: 55), PascalCase Names (design_pascal_case: 46)
- `tests/all/coredump.rs` (RUST) | Magnitude: 74.36 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 223), Structural Keywords (return/def/void/export) (structural_boundaries: 146), Variable Declarations (core_var_decl: 83), snake_case Names (design_snake_case: 75)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `cranelift/interpreter/src/step.rs` (RUST) | Magnitude: 1137.84 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1386), Branches & Conditionals (branch: 500), Structural Keywords (return/def/void/export) (structural_boundaries: 314), Variable Declarations (core_var_decl: 258)
- `crates/wasmtime/src/runtime/vm/gc/enabled/arrayref.rs` (RUST) | Magnitude: 157.14 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 261), Documentation Blocks (doc: 85), Structural Keywords (return/def/void/export) (structural_boundaries: 66), Variable Declarations (core_var_decl: 48)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `crates/wasi-preview1-component-adapter/byte-array-literals/src/lib.rs` (RUST) | Magnitude: 50.16 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 17), State Mutation (state_mutation: 15)
- `crates/test-programs/src/bin/p1_directory_seek.rs` (RUST) | Magnitude: 8.32 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 6), Variable Declarations (core_var_decl: 6)
- `crates/test-programs/src/bin/p3_http_proxy.rs` (RUST) | Magnitude: 15.72 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Calls & Signatures With Arguments (args: 9), Branches & Conditionals (branch: 5)
- `tests/all/structs.rs` (RUST) | Magnitude: 287.2 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 564), Structural Keywords (return/def/void/export) (structural_boundaries: 414), Variable Declarations (core_var_decl: 210), snake_case Names (design_snake_case: 207)
- `crates/wasi/tests/all/p2/async_.rs` (RUST) | Magnitude: 337.4 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Test Assertions (test: 151), Async & Concurrency (concurrency: 151), Space Indentation (indent_spaces: 132), Structural Keywords (return/def/void/export) (structural_boundaries: 98)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `crates/environ/fuzz/fuzz_targets/fact-valid-module.rs` (RUST) | Magnitude: 22.32 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 14)
- `crates/fuzzing/src/generators/memory.rs` (RUST) | Magnitude: 107.64 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 119), Branches & Conditionals (branch: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Generics & Type Parameters (generics: 20)
- `examples/fib-debug/main.c` (C) | Magnitude: 38.74 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Pointers & Addressing (pointers: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Print / Console Output (debug_prints: 14)
- `examples/gcd.c` (C) | Magnitude: 38.12 | Delta: **0.16** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Pointers & Addressing (pointers: 28), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `crates/environ/src/collections.rs` -> Churn: **81.31%** | Cog Load: 0.0% | Debt: 62.2459%
- `crates/wasmtime/src/runtime/component/func/typed.rs` -> Churn: **78.79%** | Cog Load: 6.7077% | Debt: 53.3635%
- `crates/wasi-http/tests/all/p3/mod.rs` -> Churn: **73.74%** | Cog Load: 69.2563% | Debt: 0.0%
- `crates/wasmtime/src/runtime/func.rs` -> Churn: **73.74%** | Cog Load: 11.3829% | Debt: 53.2273%
- `crates/wasmtime/src/runtime/types.rs` -> Churn: **67.89%** | Cog Load: 4.4233% | Debt: 97.3942%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `winch/codegen/src/visitor.rs` -> **r-near** (100.0% isolated ownership) | Magnitude: 2207.16
- `cranelift/reader/src/parser.rs` -> **Chris Fallin** (100.0% isolated ownership) | Magnitude: 1781.1
- `crates/wasi/src/p1.rs` -> **Alex Crichton** (100.0% isolated ownership) | Magnitude: 1508.34
- `crates/debugger/src/host/api.rs` -> **Chris Fallin** (100.0% isolated ownership) | Magnitude: 1235.64
- `tests/all/cli_tests.rs` -> **Alex Crichton** (88.9% isolated ownership) | Magnitude: 1104.92

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `crates/component-macro/src/component.rs` -> **Severity: 2.422** (Bridge: 0.0264 * Flux: 91.8671%)
- `crates/wasmtime/src/config.rs` -> **Severity: 2.019** (Bridge: 0.0231 * Flux: 87.6132%)
- `crates/wasmtime/src/runtime/store.rs` -> **Severity: 1.523** (Bridge: 0.0581 * Flux: 26.2324%)
- `crates/wasmtime/src/compile.rs` -> **Severity: 1.352** (Bridge: 0.0223 * Flux: 60.7475%)
- `cranelift/codegen/src/machinst/buffer.rs` -> **Severity: 1.33** (Bridge: 0.0259 * Flux: 51.2696%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `crates/environ/src/ext.rs` -> **Severity: 14.656** (Embedded: 0.1832 * Error Risk: 80.0%)
- `crates/cache/src/tests.rs` -> **Severity: 12.489** (Embedded: 0.1264 * Error Risk: 98.7707%)
- `crates/core/src/non_max.rs` -> **Severity: 12.29** (Embedded: 0.2626 * Error Risk: 46.7993%)
- `cranelift/entity/src/primary.rs` -> **Severity: 11.871** (Embedded: 0.1967 * Error Risk: 60.3606%)
- `cranelift/entity/src/boxed_slice.rs` -> **Severity: 11.335** (Embedded: 0.1675 * Error Risk: 67.656%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `crates/core/src/error/error.rs` -> **Severity: 2736.345** (Blast Radius: 39.749 * Doc Risk: 68.8406%)
- `crates/core/src/error/macros.rs` -> **Severity: 1437.083** (Blast Radius: 17.245 * Doc Risk: 83.3333%)
- `crates/core/src/error/oom.rs` -> **Severity: 1380.54** (Blast Radius: 23.009 * Doc Risk: 60.0%)
- `crates/wasmtime/src/lib.rs` -> **Severity: 1380.05** (Blast Radius: 27.601 * Doc Risk: 50.0%)
- `crates/test-programs/src/lib.rs` -> **Severity: 1319.9** (Blast Radius: 13.199 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1260 literal sites + 18 sites through wrappers = 1278
- **`panics_and_aborts`:** 2429 literal sites + 42 sites through wrappers = 2471

- `bad_type_info` (function, panics_and_aborts, primitive): 23 call sites in 4 files -- `crates/wasmtime/src/runtime/component/func/typed.rs`
- `connect` (function, debug_prints, primitive): 5 call sites in 1 files -- `crates/test-programs/src/bin/p3_sockets_udp_connect.rs`
- `drop` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `crates/wasmtime/tests/engine_across_forks.rs`
- `fail_at_runtime` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `crates/fuzzing/wasm-spec-interpreter/src/without_library.rs`
- `ptr_type_from_ptr_size` (function, panics_and_aborts, primitive): 4 call sites in 4 files -- `winch/codegen/src/codegen/env.rs`
- `overrun_the_stack` (function, debug_prints, primitive): 3 call sites in 1 files -- `crates/wasmtime/tests/host_segfault.rs`
- `run_instance` (function, debug_prints, primitive): 3 call sites in 1 files -- `tests/all/async_functions.rs`
- `segfault` (function, debug_prints, primitive): 3 call sites in 1 files -- `crates/wasmtime/tests/host_segfault.rs`
- `segfault` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `crates/wasmtime/tests/host_segfault.rs`
- `abort` (function, debug_prints, primitive): 1 call sites in 1 files -- `crates/c-api/src/lib.rs`
- `abort_stack_overflow` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `crates/wasmtime/src/runtime/vm/sys/unix/signals.rs`
- `get` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `cranelift/codegen/src/remove_constant_phis.rs`
*(+5 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 125586 call pairs -- scoped 37.2%, unique 0.0%, ambiguous 27.5%, external 35.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 121130 | 37.3% | 0.0% | 27.9% | 34.8% |
| cpp | 3503 | 41.3% | 0.1% | 19.0% | 39.5% |
| c | 637 | 11.3% | 0.0% | 0.3% | 88.4% |
| javascript | 147 | 24.5% | 0.0% | 2.7% | 72.8% |
| shell | 94 | 6.4% | 0.0% | 0.0% | 93.6% |
| ocaml | 53 | 15.1% | 0.0% | 0.0% | 84.9% |
| typescript | 18 | 5.6% | 0.0% | 0.0% | 94.4% |
| python | 4 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1775 source files by call graph, 87 headers by include count, 326 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `crates/core/src/error/mod.rs` | 918 | 5792 | 2757 |
| `cranelift/entity/src/packed_option.rs` | 824 (+96 possible) | 3216 | 1577 |
| `crates/wasmtime/src/runtime/vm/gc/gc_runtime.rs` | 296 (+15 possible) | 588 | 392 |
| `crates/wasmtime/src/config.rs` | 130 (+11 possible) | 445 | 391 |
| `crates/wiggle/src/lib.rs` | 80 (+95 possible) | 156 | 233 |

| Header | Files that include it |
|---|---|
| `crates/c-api/include/wasm.h` | 48 |
| `crates/c-api/include/wasmtime.hh` | 31 |
| `crates/c-api/include/wasmtime/store.hh` | 20 |
| `crates/c-api/include/wasmtime.h` | 17 |
| `crates/c-api/include/wasmtime/error.h` | 17 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| wasmtime_environ | 178 | 994 | 0 |
| cranelift_codegen | 103 | 796 | 0 |
| anyhow | 61 | 103 | 0 |
| wasmtime_wasi | 53 | 168 | 0 |
| serde_derive | 52 | 100 | 0 |
| smallvec | 49 | 68 | 0 |
| wasmparser | 44 | 151 | 0 |
| wasmtime_fuzzing | 43 | 61 | 0 |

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
