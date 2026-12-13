# ARCHITECTURAL_BRIEF: substrate
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/paritytech/substrate.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2053 analyzed artifact(s), 410117 LOC.
- **Load-bearing artifact:** `primitives/runtime/src/traits.rs` -- 647 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `frame/support/src/lib.rs` -- pulls in 203 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `client/network/sync/src/lib.rs` at magnitude 1555.6 (structural weight, not risk).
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
| Total Artifacts | 2683 |
| Analyzed Artifacts (Scanned) | 2053 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 630 |
| Total LOC | 410117 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 76.5% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4638 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1494 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 53.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 6.1838 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 63 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUST | 1790 | 403775 | 87.2% |
| MARKDOWN | 199 | 0 | 9.7% |
| YAML | 22 | 1733 | 1.1% |
| JSON | 14 | 3601 | 0.7% |
| SHELL | 12 | 503 | 0.6% |
| PROTO | 5 | 142 | 0.2% |
| PLAINTEXT | 3 | 0 | 0.1% |
| DOCKERFILE | 3 | 73 | 0.1% |
| HTML | 3 | 220 | 0.1% |
| PYTHON | 1 | 27 | 0.0% |
| JAVASCRIPT | 1 | 43 | 0.0% |

## 4.1 SOURCE ENCODINGS
All 2053 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** State Mutators Files 27%, Generic / Templated Code Files 25%, Data / Markup / Trivial 16%, Large Core Modules (3) 12%, Declarative / Non-Code 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1847 | 90.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 202 | 9.8% |
| Static: Minified & Vendor Opaque Mass | 4 | 0.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 630*

**Composition by Extension & Reason:**
- `.toml`: 268x Unsupported Format (.toml), 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 6x Excluded (Unsupported Extension: '.toml')
- `.stderr`: 225x Excluded (Unsupported Extension: '.stderr')
- `.wat`: 49x Excluded (Unsupported Extension: '.wat'), 1x Excluded (Embedded Hex Payload: 4488 hex tokens in 2294 LOC)
- `no_extension`: 10x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 5x Excluded (Binary Format Detected), 3x Unsupported Format (.undeterminable)
- `.rs`: 15x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 3927 LOC), 1x Excluded (Machine-Generated Source Code Signature: 1461 LOC)
- `.sh`: 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.wasm`: 5x Excluded (Unsupported Extension: '.wasm')
- `.yml`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.dat`: 4x Excluded (Binary Format Detected)
- `.zndsl`: 4x Excluded (Unsupported Extension: '.zndsl')
- `.md`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.lock`: 1x Excluded (Unsupported Extension: '.lock'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ejs`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.hbs`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.py`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 76.4 | 5.6 | 4.4 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 90.6 | 29.1 | 44.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 6.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 16.7 | 2.4 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 39.9 | 42.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 9.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 15.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 37.4 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 56.7 | 62.5 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 3699 | 577 | 5 | `frame/contracts/src/benchmarking/mod.rs` |
| cleanup | 170 | 72 | 0 | `frame/collective/src/tests.rs` |
| guards | 7996 | 993 | 11 | `bin/node/runtime/src/lib.rs` |
| danger | 10645 | 783 | 12 | `client/db/src/lib.rs` |
| concurrency | 4999 | 357 | 4 | `client/rpc-spec-v2/src/chain_head/tests.rs` |
| connectivity | 24131 | 1643 | 33 | `bin/node/runtime/src/lib.rs` |
| io | 268 | 83 | 0 | `client/offchain/src/api/http.rs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 73 | 38 | 0 | `client/authority-discovery/src/worker/tests.rs` |
| time | 494 | 129 | 0 | `client/network/src/protocol/notifications/behaviour.rs` |
| serialization | 162 | 35 | 0 | `client/rpc-spec-v2/src/chain_head/event.rs` |
| regex | 28 | 14 | 0 | `scripts/ci/common/lib.sh` |
| events | 2020 | 332 | 2 | `client/network/src/protocol/notifications/behaviour.rs` |
| tests | 21571 | 793 | 23 | `frame/staking/src/tests.rs` |
| docs | 67695 | 1417 | 91 | `frame/support/src/lib.rs` |
| debt | 1258 | 357 | 2 | `frame/support/src/storage/mod.rs` |
| mutation | 51434 | 1370 | 71 | `bin/node/runtime/src/lib.rs` |
| dead_code | 921 | 383 | 1 | `frame/contracts/src/wasm/mod.rs` |
| credential | 34 | 8 | 0 | `client/chain-spec/res/chain_spec.json` |
| threat | 5 | 4 | 0 | `utils/frame/remote-externalities/src/lib.rs` |
| ml_ai | 269 | 58 | 0 | `frame/benchmarking/src/analysis.rs` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `client/offchain/src/api/http.rs` (Hits: 40)
- `client/network/src/protocol/notifications/upgrade/notifications.rs` (Hits: 11)
- `utils/wasm-builder/src/wasm_project.rs` (Hits: 11)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **traits.rs** (`primitives/runtime/src/traits.rs`) — 647 inbound connections
2. **lib.rs** (`primitives/std/src/lib.rs`) — 580 inbound connections
3. **lib.rs** (`frame/support/src/lib.rs`) — 463 inbound connections
4. **per_things.rs** (`primitives/arithmetic/src/per_things.rs`) — 438 inbound connections
5. **lib.rs** (`primitives/runtime/src/lib.rs`) — 341 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **lib.rs** (`frame/support/src/lib.rs`) — 203 outbound dependencies
2. **traits.rs** (`frame/support/src/traits.rs`) — 196 outbound dependencies
3. **lib.rs** (`bin/node/runtime/src/lib.rs`) — 154 outbound dependencies
4. **lib.rs** (`client/network/sync/src/lib.rs`) — 131 outbound dependencies
5. **client.rs** (`client/service/src/client/client.rs`) — 122 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `execute_and_import_block` **(Many-Argument Workhorses)** (@ `client/service/src/client/client.rs`) -> Impact: **248.1** | LOC: 248
- `on_connection_handler_event` **(Many-Argument Workhorses)** (@ `client/network/src/protocol/notifications/behaviour.rs`) -> Impact: **171.7** | LOC: 528
- `try_commit_operation` **(Many-Argument Workhorses)** (@ `client/db/src/lib.rs`) -> Impact: **134.0** | LOC: 325
- `on_swarm_event` **(Many-Argument Workhorses)** (@ `client/network/src/protocol/notifications/behaviour.rs`) -> Impact: **118.4** | LOC: 429
- `handle_swarm_event` **(Many-Argument Workhorses)** (@ `client/network/src/service.rs`) -> Impact: **113.1** | LOC: 426
  * *Intent:* /// Process the next event coming from `Swarm`.
- `parse` **(Compute Cores)** (@ `frame/support/procedural/src/storage_alias.rs`) -> Impact: **109.2** | LOC: 90
- `run` **(Many-Argument Workhorses)** (@ `utils/frame/benchmarking-cli/src/pallet/command.rs`) -> Impact: **104.7** | LOC: 362
  * *Intent:* /// Runs the command and benchmarks the chain.
- `reduce_all` **(Compute Cores)** (@ `primitives/npos-elections/src/reduce.rs`) -> Impact: **104.3** | LOC: 333
  * *Intent:* /// Reduce redundant edges from the edge weight graph, with all possible length. /// /// To get the best performance, this should be called after `red...
- `try_from` **(Many-Argument Workhorses)** (@ `frame/support/procedural/src/pallet/parse/call.rs`) -> Impact: **99.9** | LOC: 185
- `on_block_data` **(Many-Argument Workhorses)** (@ `client/network/sync/src/lib.rs`) -> Impact: **93.3** | LOC: 257

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `client/consensus/grandpa/src` | 13 | 3023.84 | 7.85% | 3.59% |
| `client/network/sync/src` | 11 | 3012.16 | 10.24% | 3.43% |
| `client/network/src` | 17 | 2787.3 | 6.86% | 6.76% |
| `client/db/src` | 10 | 2543.28 | 13.71% | 4.99% |
| `frame/contracts/src` | 10 | 2412.96 | 5.08% | 2.51% |
| `primitives/state-machine/src` | 11 | 2304.96 | 5.55% | 12.2% |
| `frame/support/procedural/src/pallet/parse` | 17 | 2183.34 | 8.56% | 3.6% |
| `primitives/arithmetic/src` | 7 | 1834.76 | 7.27% | 4.05% |
| `primitives/core/src` | 15 | 1786.72 | 6.07% | 33.02% |
| `frame/assets/src` | 11 | 1726.92 | 6.01% | 2.48% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `client/rpc-api/src/system/mod.rs` -> **100.0%** Exposure
- `frame/benchmarking/src/weights.rs` -> **100.0%** Exposure
- `frame/election-provider-support/src/weights.rs` -> **100.0%** Exposure
- `frame/society/src/weights.rs` -> **100.0%** Exposure
- `frame/support/src/traits/schedule.rs` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `utils/build-script-utils/src/git.rs` -> **100.0%** Exposure
- `utils/fork-tree/src/lib.rs` -> **100.0%** Exposure
- `utils/frame/benchmarking-cli/src/extrinsic/bench.rs` -> **100.0%** Exposure
- `utils/frame/benchmarking-cli/src/shared/record.rs` -> **100.0%** Exposure
- `utils/frame/benchmarking-cli/src/storage/read.rs` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `frame/contracts/src/wasm/mod.rs` -> **58** Orphaned Functions | **0** Duplicates
- `frame/support/src/storage/mod.rs` -> **14** Orphaned Functions | **33** Duplicates
- `frame/society/src/weights.rs` -> **0** Orphaned Functions | **40** Duplicates
- `primitives/api/test/tests/decl_and_impl.rs` -> **10** Orphaned Functions | **25** Duplicates
- `client/service/test/src/client/mod.rs` -> **30** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `scripts/ci/common/lib.sh` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `10` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `24857` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `client/network/sync/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.748)
- **Top Global Matches:** file_cluster_4: 8.748, file_cluster_5: 10.741, file_cluster_12: 10.825
- **Magnitude:** 1555.6 | **LOC:** 4192 | **CtrlFlow:** 11.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **131**; blast radius 0.204; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (68.4%), Connectivity (formerly Api Exposure) (55.0%), Guard Balance (formerly Safety Score) (53.7%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `on_block_data` **(Many-Argument Workhorses)** (Impact: 93.3)
  * `on_blocks_processed` **(Many-Argument Workhorses)** (Impact: 49.7)
    * *Intent:* /// A batch of blocks have been processed, with or without errors. /// /// Call this when a batch of...
  * `block_response_into_blocks` **(Many-Argument Workhorses)** (Impact: 47.2)
  * `block_requests` **(Compute Cores)** (Impact: 37.4)
  * `validate_blocks` **(Many-Argument Workhorses)** (Impact: 36.9)
    * *Intent:* /// Validate that the given `blocks` are correct. /// Returns the number of the first block in the s...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 81 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 87
* *State Mutation (weighted view):* 283
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 346`, Structural Keywords (return/def/void/export) `structural_boundaries: 662`, Calls & Signatures With Arguments `args: 199`, Function Declarations `func_start: 94`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 84`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 121`
* *Architecture:* Public / Exported Surface `api: 59`, Async & Concurrency `concurrency: 22`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 97`, Documentation Blocks `doc: 218`, Test Assertions `test: 54`, Immutability (const/readonly/final) `immutability_locks: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.204
  * `Betweenness (structural):` 0.002476 | `Closeness (structural):` 0.090861
  * `Imports (Out-Degree: 45):` block_request_handler, blocks, engine, extra_requests, mock, schema, service, state...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `client/db/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.688)
- **Top Global Matches:** file_cluster_5: 8.688, file_cluster_7: 11.355, file_cluster_12: 11.456
- **Magnitude:** 1475.22 | **LOC:** 4411 | **CtrlFlow:** 9.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **106**; blast radius 1.018; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Mutation Surface (formerly State Flux) (62.6%), Connectivity (formerly Api Exposure) (61.8%), Complexity Load (formerly Cognitive Load) (11.8%)
- **Documentation Coverage:** 89.0411% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `try_commit_operation` **(Many-Argument Workhorses)** (Impact: 134.0)
  * `revert` **(Many-Argument Workhorses)** (Impact: 57.0)
  * `prune_blocks` **(Many-Argument Workhorses)** (Impact: 33.8)
  * `set_head_with_transaction` **(Many-Argument Workhorses)** (Impact: 32.3)
    * *Intent:* /// Handle setting head within a transaction. `route_to` should be the last /// block that existed i...
  * `append_justification` **(Many-Argument Workhorses)** (Impact: 28.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 72 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 269
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 326`, Structural Keywords (return/def/void/export) `structural_boundaries: 883`, Calls & Signatures With Arguments `args: 212`, Function Declarations `func_start: 151`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 382`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 125`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 111`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 101`, Test Assertions `test: 233`, Locks & Synchronization `sync_locks: 24`, Immutability (const/readonly/final) `immutability_locks: 15`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.018
  * `Betweenness (structural):` 0.011826 | `Closeness (structural):` 0.147643
  * `Imports (Out-Degree: 39):` bench, children, offchain, parity_db, pinned_blocks_cache, record_stats_state, stats, upgrade...
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `client/network/src/protocol/notifications/behaviour.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.935)
- **Top Global Matches:** file_cluster_4: 8.935, file_cluster_12: 9.141, file_cluster_13: 9.221
- **Magnitude:** 1227.46 | **LOC:** 4568 | **CtrlFlow:** 7.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **60**; blast radius 0.284; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (63.1%), Concurrency Surface (formerly Concurrency) (55.6%), Mutation Surface (formerly State Flux) (49.3%), Guard Balance (formerly Safety Score) (46.9%)
- **Documentation Coverage:** 88.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `on_connection_handler_event` **(Many-Argument Workhorses)** (Impact: 171.7)
  * `on_swarm_event` **(Many-Argument Workhorses)** (Impact: 118.4)
  * `poll` **(Many-Argument Workhorses)** (Impact: 37.0)
  * `disconnect_peer_inner` **(Many-Argument Workhorses)** (Impact: 29.6)
    * *Intent:* /// Inner implementation of `disconnect_peer`.
  * `peerset_report_connect` **(Many-Argument Workhorses)** (Impact: 26.8)
    * *Intent:* /// Function that is called when the peerset wants us to connect to a peer.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 30 instances
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 58 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 107
* *State Mutation (weighted view):* 220
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 259`, Structural Keywords (return/def/void/export) `structural_boundaries: 675`, Calls & Signatures With Arguments `args: 141`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, Process Exit, Eval & Shell Execution `high_risk_execution: 31`, State Mutation `state_mutation: 104`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 77`, Async & Concurrency `concurrency: 32`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 92`, Documentation Blocks `doc: 180`, Test Assertions `test: 298`, Locks & Synchronization `sync_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.284
  * `Betweenness (structural):` 0.000325 | `Closeness (structural):` 0.094201
  * `Imports (Out-Degree: 7):` bytes::BytesMut, crate::mock::MockPeerStore, crate::protocol::notifications::handler, crate::protocol::notifications::handler::NotificationsSink, crate::protocol::notifications::handler::NotifsHandler, crate::protocol::notifications::handler::NotifsHandlerIn, crate::protocol::notifications::handler::NotifsHandlerOut, crate::protocol::notifications::handler::tests::*...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `client/service/src/client/client.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.143)
- **Top Global Matches:** file_cluster_0: 8.143, file_cluster_4: 10.515, file_cluster_15: 11.381
- **Magnitude:** 1060.08 | **LOC:** 2136 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **43** in-repo importer(s); it depends on **122**; blast radius 0.624; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (71.0%), Mutation Surface (formerly State Flux) (52.4%), Guard Balance (formerly Safety Score) (50.9%)
- **Documentation Coverage:** 68.3099% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `execute_and_import_block` **(Many-Argument Workhorses)** (Impact: 248.1)
  * `storage_collection` **(Many-Argument Workhorses)** (Impact: 83.8)
  * `apply_finality_with_block_hash` **(Many-Argument Workhorses)** (Impact: 52.3)
  * `new` **(Many-Argument Workhorses)** (Impact: 35.4)
    * *Intent:* /// Creates new Substrate Client with given blockchain and code executor.
  * `lock_import_and_run` **(Defensive Guards)** (Impact: 33.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 110
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 220`, Structural Keywords (return/def/void/export) `structural_boundaries: 323`, Calls & Signatures With Arguments `args: 150`, Function Declarations `func_start: 95`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 46`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 54`, Async & Concurrency `concurrency: 46`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 70`, Test Assertions `test: 3`, Locks & Synchronization `sync_locks: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.624
  * `Betweenness (structural):` 0.020985 | `Closeness (structural):` 0.149092
  * `Imports (Out-Degree: 42):` futures::FutureExt, futures::StreamExt, log::error, log::info, log::trace, log::warn, parking_lot::Mutex, parking_lot::RwLock...
  * `Imported By (In-Degree: 43):` (Excluded from Brief to save tokens)

### `frame/contracts/src/wasm/runtime.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.464)
- **Top Global Matches:** file_cluster_0: 7.464, file_cluster_15: 8.988, file_cluster_13: 9.801
- **Magnitude:** 914.68 | **LOC:** 2857 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **50**; blast radius 0.843; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (54.0%), Guard Balance (formerly Safety Score) (42.9%), Mutation Surface (formerly State Flux) (8.8%)
- **Documentation Coverage:** 14.9123% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `call` **(Many-Argument Workhorses)** (Impact: 81.8)
  * `instantiate` **(Many-Argument Workhorses)** (Impact: 64.7)
  * `write_sandbox_output` **(Many-Argument Workhorses)** (Impact: 24.0)
    * *Intent:* /// length of the buffer located at `out_ptr`. If that buffer is large enough the actual /// `buf.le...
  * `deposit_event` **(Many-Argument Workhorses)** (Impact: 22.8)
    * *Intent:* /// Deposit a contract event with the data buffer and optional list of topics. There is a limit /// ...
  * `take_storage` **(Many-Argument Workhorses)** (Impact: 22.6)
    * *Intent:* /// Retrieve and remove the value under the given key from storage. /// /// # Parameters /// /// - `...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 5
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 224`, Structural Keywords (return/def/void/export) `structural_boundaries: 206`, Calls & Signatures With Arguments `args: 110`, Function Declarations `func_start: 96`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 3`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 998`, Test Assertions `test: 2`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.843
  * `Betweenness (structural):` 0.007805 | `Closeness (structural):` 0.148353
  * `Imports (Out-Degree: 18):` ReturnCode::*, TrapReason::*, bitflags::bitflags, codec::Decode, codec::DecodeLimit, codec::Encode, codec::MaxEncodedLen, crate::BalanceOf...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `frame/nomination-pools/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.354)
- **Top Global Matches:** file_cluster_0: 6.354, file_cluster_5: 10.17, file_cluster_12: 10.77
- **Magnitude:** 891.28 | **LOC:** 3294 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **45**; blast radius 0.58; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (64.9%), Guard Balance (formerly Safety Score) (43.4%), Mutation Surface (formerly State Flux) (37.7%)
- **Documentation Coverage:** 22.5352% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `withdraw_unbonded` **(Many-Argument Workhorses)** (Impact: 39.4)
    * *Intent:* /// /// # Conditions for a permissionless dispatch /// /// * The pool is in destroy mode and the tar...
  * `unbond` **(Many-Argument Workhorses)** (Impact: 27.6)
    * *Intent:* /// /// * The caller is not the depositor. /// * The caller is the depositor, the pool is destroying...
  * `ok_to_unbond_with` **(Many-Argument Workhorses)** (Impact: 25.4)
  * `do_try_state` **(Generic / Templated Code)** (Impact: 23.8)
    * *Intent:* /// /// Then, considering unbonding members: /// /// for each pool: /// * sum of the balance that's ...
  * `do_bond_extra` **(Many-Argument Workhorses)** (Impact: 22.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 87
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 190`, Structural Keywords (return/def/void/export) `structural_boundaries: 318`, Calls & Signatures With Arguments `args: 142`, Function Declarations `func_start: 105`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 37`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 109`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 974`, Test Assertions `test: 9`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.58
  * `Betweenness (structural):` 0.001469 | `Closeness (structural):` 0.088949
  * `Imports (Out-Degree: 21):` migration, mock, tests, weights, codec::Codec, frame_support::DefaultNoBound, frame_support::PalletError, frame_support::defensive...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `frame/contracts/src/exec.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.352)
- **Top Global Matches:** file_cluster_5: 7.352, file_cluster_12: 9.762, file_cluster_0: 10.599
- **Magnitude:** 795.6 | **LOC:** 3885 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **96**; blast radius 0.675; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (58.1%), Guard Balance (formerly Safety Score) (50.5%), Mutation Surface (formerly State Flux) (13.0%), Complexity Load (formerly Cognitive Load) (3.5%)
- **Documentation Coverage:** 65.9292% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Many-Argument Workhorses)** (Impact: 44.2)
    * *Intent:* /// Run the current (top) frame. /// /// This can be either a call or an instantiate.
  * `new_frame` **(Many-Argument Workhorses)** (Impact: 40.2)
    * *Intent:* /// Construct a new frame. /// /// This does not take `self` because when constructing the first fra...
  * `pop_frame` **(Defensive Guards)** (Impact: 26.5)
    * *Intent:* /// Remove the current (top) frame from the stack. /// /// This is called after running the current ...
  * `call` **(Many-Argument Workhorses)** (Impact: 16.4)
  * `push_frame` **(Many-Argument Workhorses)** (Impact: 11.6)
    * *Intent:* /// Create a subsequent nested frame.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 11 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 775`, Calls & Signatures With Arguments `args: 310`, Function Declarations `func_start: 176`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 105`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 67`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 306`, Test Assertions `test: 162`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.675
  * `Betweenness (structural):` 0.028382 | `Closeness (structural):` 0.192731
  * `Imports (Out-Degree: 36):` assert_matches::assert_matches, codec::Decode, codec::Encode, crate::BalanceOf, crate::CodeHash, crate::CodeInfo, crate::CodeInfoOf, crate::Config...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `client/consensus/grandpa/src/communication/gossip.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.805)
- **Top Global Matches:** file_cluster_0: 7.805, file_cluster_12: 8.872, file_cluster_5: 9.099
- **Magnitude:** 751.58 | **LOC:** 2651 | **CtrlFlow:** 9.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **56**; blast radius 0.24; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (63.1%), Guard Balance (formerly Safety Score) (50.1%), Connectivity (formerly Api Exposure) (39.8%)
- **Documentation Coverage:** 76.9912% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `reshuffle` **(Compute Cores)** (Impact: 31.9)
  * `handle_catch_up_request` **(Many-Argument Workhorses)** (Impact: 26.8)
  * `message_allowed` **(Defensive Guards)** (Impact: 25.0)
  * `update_peer_state` **(Many-Argument Workhorses)** (Impact: 20.2)
    * *Intent:* // returns a reference to the new view, if the peer is known.
  * `validate_catch_up_message` **(Many-Argument Workhorses)** (Impact: 15.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Amplified Cascading Flux:* 39 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 139
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 155`, Structural Keywords (return/def/void/export) `structural_boundaries: 413`, Calls & Signatures With Arguments `args: 139`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 61`
* *Architecture:* Public / Exported Surface `api: 57`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 203`, Test Assertions `test: 102`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.24
  * `Betweenness (structural):` 8.8e-05 | `Closeness (structural):` 0.004664
  * `Imports (Out-Degree: 21):` Misbehavior::*, ahash::AHashMap, ahash::AHashSet, crate::CatchUp, crate::CompactCommit, crate::LOG_TARGET, crate::SignedMessage, crate::authorities::AuthoritySet...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `client/rpc-spec-v2/src/chain_head/tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 14.997)
- **Top Global Matches:** file_cluster_6: 14.997, file_cluster_4: 15.89, file_cluster_5: 16.131
- **Magnitude:** 705.38 | **LOC:** 2568 | **CtrlFlow:** 6.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **41**; blast radius 0.171; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (78.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_continue_operation` **(I/O & Config Routines)** (Impact: 29.9)
  * `get_storage_multi_query_iter` **(I/O & Config Routines)** (Impact: 26.9)
  * `get_storage_hash` **(I/O & Config Routines)** (Impact: 23.9)
  * `get_storage_value` **(I/O & Config Routines)** (Impact: 23.9)
  * `call_runtime` **(I/O & Config Routines)** (Impact: 15.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 331
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 78`, Structural Keywords (return/def/void/export) `structural_boundaries: 965`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 252`, Process Exit, Eval & Shell Execution `high_risk_execution: 26`, State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 24`, Async & Concurrency `concurrency: 301`, Imports & Includes `import: 17`
* *Defense:* Test Assertions `test: 85`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.171
  * `Betweenness (structural):` 0.000287 | `Closeness (structural):` 0.081141
  * `Imports (Out-Degree: 21):` assert_matches::assert_matches, codec::Decode, codec::Encode, crate::chain_head::event::MethodResponse, crate::chain_head::event::StorageQuery, crate::chain_head::event::StorageQueryType, crate::chain_head::event::StorageResultType, crate::chain_head::test_utils::ChainHeadMockClient...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `utils/fork-tree/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 11.264)
- **Top Global Matches:** file_cluster_5: 11.264, file_cluster_4: 12.202, file_cluster_12: 12.977
- **Magnitude:** 688.44 | **LOC:** 1610 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **12**; blast radius 0.293; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.7%), Connectivity (formerly Api Exposure) (59.7%)
- **Documentation Coverage:** 60.241% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `finalize_with_descendent_if` **(Many-Argument Workhorses)** (Impact: 62.4)
    * *Intent:* /// Finalize a root in the tree by either finalizing the node itself or a /// node's descendent that...
  * `prune` **(Many-Argument Workhorses)** (Impact: 47.5)
    * *Intent:* /// Prune the tree, removing all non-canonical nodes. /// /// We find the node in the tree that is t...
  * `find_node_index_where` **(Many-Argument Workhorses)** (Impact: 47.1)
    * *Intent:* /// Same as [`find_node_where`](ForkTree::find_node_where), but returns indices. /// /// The returne...
  * `finalize_with_ancestors` **(Many-Argument Workhorses)** (Impact: 46.0)
    * *Intent:* /// Finalize a node in the tree and all its ancestors. The given function /// `is_descendent_of` sho...
  * `finalize` **(Many-Argument Workhorses)** (Impact: 36.0)
    * *Intent:* /// Finalize a node in the tree. This method will make sure that the node /// being finalized is eit...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 60 instances
* *State Mutation (weighted view):* 189
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 119`, Structural Keywords (return/def/void/export) `structural_boundaries: 291`, Calls & Signatures With Arguments `args: 124`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 62`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 69`
* *Architecture:* Public / Exported Surface `api: 47`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 107`, Test Assertions `test: 115`, Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.293
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.082875
  * `Imports (Out-Degree: 1):` codec::Decode, codec::Encode, crate::FilterAction, node_implementation::Node, self::*, self::Error, self::FinalizationResult, self::ForkTree...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `frame/contracts/src/tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.154)
- **Top Global Matches:** file_cluster_5: 7.154, file_cluster_12: 9.349, file_cluster_7: 9.975
- **Magnitude:** 655.44 | **LOC:** 5894 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **102**; blast radius 0.412; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (55.2%), Mutation Surface (formerly State Flux) (9.3%), Debt Markers (formerly Tech Debt) (8.7%)
- **Documentation Coverage:** 98.6607% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `call` **(Generic / Templated Code)** (Impact: 14.1)
  * `lazy_removal_partial_remove_works` **(I/O & Config Routines)** (Impact: 10.6)
  * `add_remove_delegate_dependency_works` **(I/O & Config Routines)** (Impact: 8.7)
  * `lazy_removal_does_not_use_all_weight` **(I/O & Config Routines)** (Impact: 8.0)
  * `native_dependency_deposit_works` **(I/O & Config Routines)** (Impact: 7.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 3 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 678`, Calls & Signatures With Arguments `args: 238`, Function Declarations `func_start: 123`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 246`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 21`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 123`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 7`, Test Assertions `test: 227`, Immutability (const/readonly/final) `immutability_locks: 23`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.412
  * `Betweenness (structural):` 0.005725 | `Closeness (structural):` 0.16212
  * `Imports (Out-Degree: 35):` pallet_dummy, test_debug, assert_matches::assert_matches, codec::Decode, codec::Encode, codec::MaxEncodedLen, crate, crate::BalanceOf...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `client/network/test/src/sync.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.402)
- **Top Global Matches:** file_cluster_5: 7.402, file_cluster_7: 7.67, file_cluster_12: 8.801
- **Magnitude:** 633.24 | **LOC:** 1326 | **CtrlFlow:** 7.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 0.164; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (69.4%), Connectivity (formerly Api Exposure) (62.6%), Complexity Load (formerly Cognitive Load) (34.5%)
- **Documentation Coverage:** 87.0588% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sync_cycle_from_offline_to_syncing_to_offline` **(I/O & Config Routines)** (Impact: 13.8)
  * `block_announce_data_is_propagated` **(I/O & Config Routines)** (Impact: 13.2)
    * *Intent:* /// Ensures that when we receive a block announcement with some data attached, that we propagate ///...
  * `syncs_state` **(I/O & Config Routines)** (Impact: 11.7)
  * `can_sync_small_non_best_forks` **(Annotated & Test Methods)** (Impact: 9.2)
  * `can_sync_explicit_forks` **(Annotated & Test Methods)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 30 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 296
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 279`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 81`, State Mutation `state_mutation: 40`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 39`, Async & Concurrency `concurrency: 146`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 13`, Test Assertions `test: 107`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.164
  * `Betweenness (structural):` 0.001773 | `Closeness (structural):` 0.067915
  * `Imports (Out-Degree: 16):` futures::Future, sp_consensus::BlockOrigin, sp_consensus::block_validation::Validation, sp_core::storage::well_known_keys::HEAP_PAGES, sp_runtime::Justifications, sp_runtime::codec::Encode, sp_runtime::traits::Hash, substrate_test_runtime::Header...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `client/consensus/babe/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.109)
- **Top Global Matches:** file_cluster_0: 8.109, file_cluster_5: 10.461, file_cluster_4: 10.74
- **Magnitude:** 631.26 | **LOC:** 1940 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **108**; blast radius 0.321; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (96.6%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (64.7%), Guard Balance (formerly Safety Score) (49.1%)
- **Documentation Coverage:** 58.1081% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `import_block` **(Many-Argument Workhorses)** (Impact: 74.4)
  * `verify` **(Many-Argument Workhorses)** (Impact: 37.4)
  * `revert` **(Generic / Templated Code)** (Impact: 33.6)
    * *Intent:* /// Reverts protocol aux data to at most the last finalized block. /// In particular, epoch-changes ...
  * `check_and_report_equivocation` **(Many-Argument Workhorses)** (Impact: 30.9)
  * `check_inherents` **(Many-Argument Workhorses)** (Impact: 15.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 104
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 124`, Structural Keywords (return/def/void/export) `structural_boundaries: 294`, Calls & Signatures With Arguments `args: 107`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 25`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 73`, Async & Concurrency `concurrency: 84`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 191`, Test Assertions `test: 1`, Locks & Synchronization `sync_locks: 5`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.321
  * `Betweenness (structural):` 0.00833 | `Closeness (structural):` 0.092554
  * `Imports (Out-Degree: 46):` authorship, aux_schema, migration, tests, verification, aux_schema::load_block_weight, codec::Decode, codec::Encode...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `frame/staking/src/tests.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.298)
- **Top Global Matches:** file_cluster_5: 8.298, file_cluster_12: 9.098, file_cluster_7: 10.228
- **Magnitude:** 622.1 | **LOC:** 6127 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **41**; blast radius 0.174; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (45.8%), Mutation Surface (formerly State Flux) (12.7%), Complexity Load (formerly Cognitive Load) (5.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_payout_stakers` **(I/O & Config Routines)** (Impact: 14.7)
  * `proportional_ledger_slash_works` **(I/O & Config Routines)** (Impact: 9.5)
  * `payout_stakers_handles_weight_refund` **(I/O & Config Routines)** (Impact: 8.3)
  * `chill_other_works` **(I/O & Config Routines)** (Impact: 8.0)
  * `capped_stakers_works` **(I/O & Config Routines)** (Impact: 8.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 345`, Calls & Signatures With Arguments `args: 286`, Function Declarations `func_start: 123`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 148`, State Mutation `state_mutation: 45`
* *Architecture:* Public / Exported Surface `api: 123`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 867`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.174
  * `Betweenness (structural):` 0.000337 | `Closeness (structural):` 0.080284
  * `Imports (Out-Degree: 25):` frame_election_provider_support::ElectionDataProvider, frame_election_provider_support::ElectionProvider, frame_election_provider_support::SortedListProvider, frame_election_provider_support::Support, frame_election_provider_support::bounds::DataProviderBounds, frame_election_provider_support::bounds::ElectionBoundsBuilder, frame_support::assert_noop, frame_support::assert_ok...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `primitives/runtime/src/traits.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.079)
- **Top Global Matches:** file_cluster_0: 8.079, file_cluster_5: 10.966, file_cluster_13: 11.489
- **Magnitude:** 619.94 | **LOC:** 2457 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **647** in-repo importer(s); it depends on **98**; blast radius 27.05; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (88.7%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (68.0%), Guard Balance (formerly Safety Score) (47.0%)
- **Documentation Coverage:** 49.6% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read` **(Defensive Guards)** (Impact: 18.6)
  * `post_dispatch` **(Many-Argument Workhorses)** (Impact: 10.6)
  * `try_from_sub_account` **(Callbacks & Closures)** (Impact: 7.8)
  * `try_into_sub_account` **(Generic / Templated Code)** (Impact: 5.8)
    * *Intent:* // Same as `into_sub_account_truncating`, but returns `None` if any bytes would be truncated.
  * `get_raw` **(Compute Cores)** (Impact: 5.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 173`, Structural Keywords (return/def/void/export) `structural_boundaries: 425`, Calls & Signatures With Arguments `args: 245`, Function Declarations `func_start: 213`, Class / Struct Declarations `class_start: 67`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 6`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 12`
* *Architecture:* Public / Exported Surface `api: 122`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 501`, Test Assertions `test: 36`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 27.05
  * `Betweenness (structural):` 0.04685 | `Closeness (structural):` 0.353666
  * `Imports (Out-Degree: 21):` codec::Codec, codec::Decode, codec::Encode, codec::EncodeLike, codec::FullCodec, codec::MaxEncodedLen, crate::DispatchResult, crate::codec::Decode...
  * `Imported By (In-Degree: 647):` (Excluded from Brief to save tokens)

### `primitives/state-machine/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.167)
- **Top Global Matches:** file_cluster_5: 7.167, file_cluster_12: 9.201, file_cluster_0: 10.826
- **Magnitude:** 612.32 | **LOC:** 1965 | **CtrlFlow:** 7.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **92**; blast radius 0.988; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (62.2%), Guard Balance (formerly Safety Score) (55.4%), Mutation Surface (formerly State Flux) (53.8%)
- **Documentation Coverage:** 50.495% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prove_range_read_with_child_with_size_on_trie_backend` **(Many-Argument Workhorses)** (Impact: 65.2)
    * *Intent:* /// Generate range storage read proof, with child tries /// content. /// See `prove_range_read_with_...
  * `read_range_proof_check_with_child_on_proving_backend` **(Many-Argument Workhorses)** (Impact: 52.2)
    * *Intent:* /// Check storage range proof on pre-created proving backend. /// /// See `read_range_proof_check_wi...
  * `update_last_key` **(Many-Argument Workhorses)** (Impact: 33.1)
    * *Intent:* /// Update last keys accessed from this state.
  * `prove_range_read_with_size_on_trie_backend` **(Many-Argument Workhorses)** (Impact: 21.7)
    * *Intent:* /// Generate range storage read proof on an existing trie backend.
  * `child_read_compact_stress_test` **(Type Conversions)** (Impact: 18.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 122
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 486`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 59`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 56`
* *Architecture:* Public / Exported Surface `api: 70`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 91`, Test Assertions `test: 84`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.988
  * `Betweenness (structural):` 0.004193 | `Closeness (structural):` 0.20623
  * `Imports (Out-Degree: 24):` backend, basic, error, ext, in_memory_backend, overlayed_changes, read_only, stats...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `frame/staking/src/pallet/impls.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.53)
- **Top Global Matches:** file_cluster_0: 7.53, file_cluster_5: 9.469, file_cluster_12: 10.365
- **Magnitude:** 584.42 | **LOC:** 1886 | **CtrlFlow:** 10.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **71**; blast radius 0.203; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (79.1%), Connectivity (formerly Api Exposure) (62.7%), Guard Balance (formerly Safety Score) (48.7%)
- **Documentation Coverage:** 64.557% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_npos_voters` **(Compute Cores)** (Impact: 35.2)
    * *Intent:* /// Get all of the voters that are eligible for the npos election. /// /// `maybe_max_len` can impos...
  * `on_offence` **(Many-Argument Workhorses)** (Impact: 33.1)
  * `do_payout_stakers` **(Many-Argument Workhorses)** (Impact: 27.4)
  * `try_trigger_new_era` **(Stateful Encapsulated Methods)** (Impact: 16.6)
    * *Intent:* /// Potentially plan a new era. /// /// Get election result from `T::ElectionProvider`. /// In case ...
  * `do_withdraw_unbonded` **(Stateful Encapsulated Methods)** (Impact: 15.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 19 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 65
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 133`, Structural Keywords (return/def/void/export) `structural_boundaries: 247`, Calls & Signatures With Arguments `args: 181`, Function Declarations `func_start: 105`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 27`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 12`
* *Architecture:* Public / Exported Surface `api: 55`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 53`, Documentation Blocks `doc: 132`, Test Assertions `test: 11`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.203
  * `Betweenness (structural):` 0.000304 | `Closeness (structural):` 0.090274
  * `Imports (Out-Degree: 31):` crate::ActiveEraInfo, crate::BalanceOf, crate::EraPayout, crate::Exposure, crate::ExposureOf, crate::Forcing, crate::IndividualExposure, crate::MaxNominationsOf...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `bin/node/runtime/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.979)
- **Top Global Matches:** file_cluster_0: 6.979, file_cluster_13: 10.309, file_cluster_5: 10.34
- **Magnitude:** 577.98 | **LOC:** 2789 | **CtrlFlow:** 5.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **154**; blast radius 0.815; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (88.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.7%), Debt Markers (formerly Tech Debt) (13.7%)
- **Documentation Coverage:** 95.7317% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dispatch_benchmark` **(Generic / Templated Code)** (Impact: 11.7)
  * `create_transaction` **(Generic / Templated Code)** (Impact: 8.5)
  * `track_for` **(Defensive Guards)** (Impact: 6.2)
  * `is_superset` **(State Mutators)** (Impact: 5.6)
  * `on_unbalanceds` **(Generic / Templated Code)** (Impact: 4.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 135`, Structural Keywords (return/def/void/export) `structural_boundaries: 1039`, Calls & Signatures With Arguments `args: 106`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 5`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 319`, Imports & Includes `import: 62`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 62`, Test Assertions `test: 8`, Immutability (const/readonly/final) `immutability_locks: 186`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.815
  * `Betweenness (structural):` 0.062317 | `Closeness (structural):` 0.117703
  * `Imports (Out-Degree: 81):` assets_api, constants, impls, voter_bags, baseline::Pallet, codec::Decode, codec::Encode, codec::MaxEncodedLen...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `frame/elections-phragmen/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.085)
- **Top Global Matches:** file_cluster_0: 8.085, file_cluster_10: 9.427, file_cluster_13: 9.694
- **Magnitude:** 571.96 | **LOC:** 3328 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **53**; blast radius 0.395; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (67.6%), Guard Balance (formerly Safety Score) (41.8%), Mutation Surface (formerly State Flux) (18.0%), Debt Markers (formerly Tech Debt) (9.2%)
- **Documentation Coverage:** 88.2353% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_phragmen` **(Callbacks & Closures)** (Impact: 24.5)
    * *Intent:* /// Run the phragmen election with all required side processes and state updates, if election /// su...
  * `remove_and_replace_member` **(Many-Argument Workhorses)** (Impact: 21.0)
    * *Intent:* /// Returns: /// /// - `Ok(true)` if the member was removed and a replacement was found. /// - `Ok(f...
  * `renounce_candidacy` **(Generic / Templated Code)** (Impact: 17.8)
    * *Intent:* /// origin is removed as a runner-up. /// - `origin` is a current member. In this case, the deposit ...
  * `remove_member` **(Many-Argument Workhorses)** (Impact: 16.9)
    * *Intent:* /// /// If a runner-up is available, then the best runner-up will be removed and replaces the /// ou...
  * `vote` **(Generic / Templated Code)** (Impact: 10.9)
    * *Intent:* /// /// The `votes` should: /// - not be empty. /// - be less than the number of possible candidates...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 75`, Structural Keywords (return/def/void/export) `structural_boundaries: 245`, Calls & Signatures With Arguments `args: 302`, Function Declarations `func_start: 134`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 36`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 132`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 310`, Test Assertions `test: 385`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.395
  * `Betweenness (structural):` 0.000637 | `Closeness (structural):` 0.004811
  * `Imports (Out-Degree: 30):` benchmarking, migrations, weights, codec::Decode, codec::Encode, crate, frame_support::assert_noop, frame_support::assert_ok...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `frame/asset-conversion/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.538)
- **Top Global Matches:** file_cluster_4: 8.538, file_cluster_0: 11.723, file_cluster_6: 11.962
- **Magnitude:** 564.8 | **LOC:** 1311 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **47**; blast radius 0.269; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (47.4%), Guard Balance (formerly Safety Score) (46.4%), Mutation Surface (formerly State Flux) (24.5%)
- **Documentation Coverage:** 12.069% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_liquidity` **(Many-Argument Workhorses)** (Impact: 83.4)
    * *Intent:* /// Provide liquidity into the pool of `asset1` and `asset2`. /// NOTE: an optimal amount of asset1 ...
  * `remove_liquidity` **(Many-Argument Workhorses)** (Impact: 48.9)
    * *Intent:* /// Allows you to remove liquidity by providing the `lp_token_burn` tokens that will be /// burned i...
  * `create_pool` **(Many-Argument Workhorses)** (Impact: 39.4)
    * *Intent:* /// Creates an empty liquidity pool and an associated new `lp_token` asset /// (the id of which is r...
  * `do_swap` **(Many-Argument Workhorses)** (Impact: 37.1)
    * *Intent:* /// Swap assets along a `path`, depositing in `send_to`.
  * `get_amount_in` **(Defensive Guards)** (Impact: 25.9)
    * *Intent:* /// Calculates amount in. /// /// Given an output amount of an asset and pair reserves, returns a re...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 152`, Structural Keywords (return/def/void/export) `structural_boundaries: 187`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 228`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.269
  * `Betweenness (structural):` 0.001706 | `Closeness (structural):` 0.088942
  * `Imports (Out-Degree: 23):` benchmarking, mock, tests, types, weights, codec::Codec, frame_support::BoundedBTreeSet, frame_support::PalletId...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `frame/assets/src/functions.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.584)
- **Top Global Matches:** file_cluster_4: 9.584, file_cluster_0: 10.646, file_cluster_9: 11.866
- **Magnitude:** 550.9 | **LOC:** 1017 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 0.2; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (80.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (44.6%), Connectivity (formerly Api Exposure) (33.8%)
- **Documentation Coverage:** 6.5574% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `transfer_and_die` **(Many-Argument Workhorses)** (Impact: 47.0)
    * *Intent:* /// Same as `do_transfer` but it does not execute the `FrozenBalance::died` hook and /// instead ret...
  * `can_decrease` **(Many-Argument Workhorses)** (Impact: 38.2)
    * *Intent:* /// Return the consequence of a withdraw.
  * `decrease_balance` **(Many-Argument Workhorses)** (Impact: 31.9)
    * *Intent:* /// Reduces asset `id` balance of `target` by `amount`. Flags `f` can be given to alter whether /// ...
  * `can_increase` **(Stateful Encapsulated Methods)** (Impact: 30.8)
    * *Intent:* /// Returns `true` when the balance of `account` can be increased by `amount`. /// /// - `id`: The i...
  * `do_transfer_approved` **(Many-Argument Workhorses)** (Impact: 26.7)
    * *Intent:* /// Reduces the asset `id` balance of `owner` by some `amount` and increases the balance of /// `des...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 139`, Structural Keywords (return/def/void/export) `structural_boundaries: 152`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Documentation Blocks `doc: 122`, Test Assertions `test: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.2
  * `Betweenness (structural):` 0.000246 | `Closeness (structural):` 0.116877
  * `Imports (Out-Degree: 9):` AssetStatus::*, DeadConsequence::*, ExistenceReason::*, WithdrawConsequence::*, frame_support::BoundedVec, frame_support::defensive, frame_support::traits::Get, super::*
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `frame/society/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.912)
- **Top Global Matches:** file_cluster_0: 5.912, file_cluster_5: 9.998, file_cluster_13: 10.771
- **Magnitude:** 550.82 | **LOC:** 2036 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **39**; blast radius 0.249; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (60.6%), Guard Balance (formerly Safety Score) (44.2%), Mutation Surface (formerly State Flux) (36.1%)
- **Documentation Coverage:** 17.3913% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `judge_suspended_member` **(Generic / Templated Code)** (Impact: 15.4)
    * *Intent:* /// Allow suspension judgement origin to make judgement on a suspended member. /// /// If a suspende...
  * `vote` **(Generic / Templated Code)** (Impact: 15.2)
    * *Intent:* /// As a member, vote on a candidate. /// /// The dispatch origin for this call must be _Signed_ and...
  * `reward_bidder` **(Many-Argument Workhorses)** (Impact: 15.2)
    * *Intent:* /// Pay an accepted candidate their bid value.
  * `remove_member` **(Generic / Templated Code)** (Impact: 14.9)
    * *Intent:* /// Remove a member from the members list and return the candidacy. /// /// If the member was vouchi...
  * `select_new_candidates` **(Generic / Templated Code)** (Impact: 14.2)
    * *Intent:* /// Remove a selection of bidding accounts such that the total bids is no greater than `Pot` and ///...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 137`, Structural Keywords (return/def/void/export) `structural_boundaries: 318`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 20`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 87`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 597`, Test Assertions `test: 8`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.249
  * `Betweenness (structural):` 0.000125 | `Closeness (structural):` 0.001948
  * `Imports (Out-Degree: 27):` benchmarking, migrations, mock, tests, weights, frame_support::PalletId, frame_support::impl_ensure_origin_with_arg_ignoring_arg, frame_support::pallet_prelude::*...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `client/consensus/grandpa/src/environment.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.696)
- **Top Global Matches:** file_cluster_0: 8.696, file_cluster_5: 9.52, file_cluster_4: 9.715
- **Magnitude:** 525.3 | **LOC:** 1545 | **CtrlFlow:** 10.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **71**; blast radius 0.249; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.7%), Connectivity (formerly Api Exposure) (42.7%), Concurrency Surface (formerly Concurrency) (27.9%)
- **Documentation Coverage:** 38.5542% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `finalize_block` **(Many-Argument Workhorses)** (Impact: 72.8)
    * *Intent:* /// Finalize the given block and apply any authority set changes. If an /// authority set change is ...
  * `best_chain_containing` **(Many-Argument Workhorses)** (Impact: 51.0)
  * `report_equivocation` **(Many-Argument Workhorses)** (Impact: 23.7)
    * *Intent:* /// Report the given equivocation to the GRANDPA runtime module. This method /// generates a session...
  * `concluded` **(Many-Argument Workhorses)** (Impact: 19.9)
  * `precommitted` **(Many-Argument Workhorses)** (Impact: 19.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 6 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 23
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 113`, Structural Keywords (return/def/void/export) `structural_boundaries: 214`, Calls & Signatures With Arguments `args: 79`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 18`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 64`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 77`, Locks & Synchronization `sync_locks: 5`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.249
  * `Betweenness (structural):` 0.00013 | `Closeness (structural):` 0.006543
  * `Imports (Out-Degree: 22):` crate::ClientForGrandpa, crate::CommandOrError, crate::Commit, crate::Config, crate::Error, crate::LOG_TARGET, crate::NewAuthoritySet, crate::Precommit...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `client/statement-store/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.675)
- **Top Global Matches:** file_cluster_5: 7.675, file_cluster_12: 7.942, file_cluster_0: 9.08
- **Magnitude:** 522.78 | **LOC:** 1297 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **43**; blast radius 0.183; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (80.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.0%), Connectivity (formerly Api Exposure) (44.8%)
- **Documentation Coverage:** 73.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `insert` **(Many-Argument Workhorses)** (Impact: 53.0)
  * `make_expired` **(Defensive Guards)** (Impact: 28.2)
  * `submit` **(Many-Argument Workhorses)** (Impact: 26.3)
    * *Intent:* /// Submit a statement to the store. Validates the statement and returns validation result.
  * `new` **(Many-Argument Workhorses)** (Impact: 22.6)
    * *Intent:* /// Create a new instance. /// `path` will be used to open a statement database or create a new one ...
  * `validate_statement` **(Compute Cores)** (Impact: 20.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 32 instances
* *Async & Concurrency (weighted view):* 21
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 110
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 111`, Structural Keywords (return/def/void/export) `structural_boundaries: 268`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 46`
* *Architecture:* Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 52`, Test Assertions `test: 49`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 12`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.183
  * `Betweenness (structural):` 0.00206 | `Closeness (structural):` 0.092923
  * `Imports (Out-Degree: 17):` metrics, crate::Store, crate::tests::account, metrics::MetricsLink, parking_lot::RwLock, prometheus_endpoint::Registry, sc_keystore::Keystore, sc_keystore::LocalKeystore...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `client/consensus/beefy/src/worker.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.41)
- **Top Global Matches:** file_cluster_5: 6.41, file_cluster_12: 8.489, file_cluster_0: 10.252
- **Magnitude:** 518.06 | **LOC:** 1649 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **98**; blast radius 0.188; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (54.7%), Guard Balance (formerly Safety Score) (51.5%), Mutation Surface (formerly State Flux) (41.4%)
- **Documentation Coverage:** 63.0952% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Many-Argument Workhorses)** (Impact: 40.0)
    * *Intent:* /// Main loop for BEEFY worker. /// /// Run the main async loop which is driven by finality notifica...
  * `checked_new` **(Many-Argument Workhorses)** (Impact: 31.8)
    * *Intent:* /// Verify provided `sessions` satisfies requirements, then build `VoterOracle`.
  * `do_vote` **(Many-Argument Workhorses)** (Impact: 28.7)
    * *Intent:* /// Create and gossip Signed Commitment for block number `target_number`. /// /// Also handle this s...
  * `report_equivocation` **(Stateful Encapsulated Methods)** (Impact: 20.0)
    * *Intent:* /// Report the given equivocation to the BEEFY runtime module. This method /// generates a session m...
  * `handle_vote` **(Compute Cores)** (Impact: 14.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 13 instances
* *Async & Concurrency (weighted view):* 16
* *State Mutation (weighted view):* 65
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 371`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 39`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 50`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 79`, Test Assertions `test: 94`, Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.188
  * `Betweenness (structural):` 9.6e-05 | `Closeness (structural):` 0.003535
  * `Imports (Out-Degree: 38):` codec::Codec, codec::Decode, codec::DecodeAll, codec::Encode, crate::BeefyRPCLinks, crate::BeefyVoterLinks, crate::KnownPeers, crate::LOG_TARGET...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `frame/support/procedural/src/construct_runtime/expand/outer_enums.rs` (RUST) | Magnitude: 92.44 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 174), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Documentation Blocks (doc: 34), Variable Declarations (core_var_decl: 30)
- `frame/asset-rate/src/benchmarking.rs` (RUST) | Magnitude: 13.86 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Generics & Type Parameters (generics: 9), Imports & Includes (import: 9)
- `frame/assets/src/tests.rs` (RUST) | Magnitude: 211.8 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1230), Test Assertions (test: 328), Calls & Signatures With Arguments (args: 137), Generics & Type Parameters (generics: 136)
- `frame/society/src/mock.rs` (RUST) | Magnitude: 98.3 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 202), Structural Keywords (return/def/void/export) (structural_boundaries: 90), Variable Declarations (core_var_decl: 69), PascalCase Names (design_pascal_case: 52)
- `primitives/arithmetic/src/fixed_point.rs` (RUST) | Magnitude: 504.08 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1538), Structural Keywords (return/def/void/export) (structural_boundaries: 370), Test Assertions (test: 333), Variable Declarations (core_var_decl: 330)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `bin/node/testing/src/genesis.rs` (RUST) | Magnitude: 10.52 | Delta: **0.141** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 77), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 5), Documentation Blocks (doc: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `frame/support/procedural/src/match_and_insert.rs` (RUST) | Magnitude: 71.18 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 98), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Branches & Conditionals (branch: 21), Variable Declarations (core_var_decl: 19)
- `frame/support/src/traits/hooks.rs` (RUST) | Magnitude: 130.88 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 254), Documentation Blocks (doc: 231), Structural Keywords (return/def/void/export) (structural_boundaries: 61), Calls & Signatures With Arguments (args: 46)
- `client/executor/benches/bench.rs` (RUST) | Magnitude: 77.22 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 172), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Variable Declarations (core_var_decl: 24), snake_case Names (design_snake_case: 23)
- `frame/staking/reward-curve/src/log.rs` (RUST) | Magnitude: 57.38 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Variable Declarations (core_var_decl: 29), snake_case Names (design_snake_case: 26)
- `scripts/ci/gitlab/publish_draft_release.sh` (SHELL) | Magnitude: 2.35 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), State Mutation (state_mutation: 9), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `frame/vesting/src/weights.rs` (RUST) | Magnitude: 57.46 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Documentation Blocks (doc: 161), Tab Indentation (indent_tabs: 120), Calls & Signatures With Arguments (args: 24), Function Declarations (func_start: 24)
- `primitives/rpc/src/tracing.rs` (RUST) | Magnitude: 38.9 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Documentation Blocks (doc: 31), Public / Exported Surface (api: 23), Tab Indentation (indent_tabs: 19), Decorators, Annotations & Attributes (decorators: 12)
- `primitives/runtime-interface/src/lib.rs` (RUST) | Magnitude: 29.78 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Documentation Blocks (doc: 395), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Decorators, Annotations & Attributes (decorators: 15), Public / Exported Surface (api: 14)
- `frame/nis/src/weights.rs` (RUST) | Magnitude: 50.82 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Documentation Blocks (doc: 161), Tab Indentation (indent_tabs: 123), Calls & Signatures With Arguments (args: 33), Function Declarations (func_start: 33)
- `frame/safe-mode/src/tests.rs` (RUST) | Magnitude: 78.0 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 433), Test Assertions (test: 60), Calls & Signatures With Arguments (args: 49), Generics & Type Parameters (generics: 33)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `client/executor/src/integration_tests/linux.rs` (RUST) | Magnitude: 10.66 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 10), Variable Declarations (core_var_decl: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `client/consensus/beefy/src/communication/mod.rs` (RUST) | Magnitude: 38.42 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Variable Declarations (core_var_decl: 28), Public / Exported Surface (api: 21)
- `client/chain-spec/derive/src/impls.rs` (RUST) | Magnitude: 78.58 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 148), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Variable Declarations (core_var_decl: 31), snake_case Names (design_snake_case: 23)
- `utils/frame/benchmarking-cli/build.rs` (RUST) | Magnitude: 4.58 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 6), Documentation Blocks (doc: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Branches & Conditionals (branch: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `.github/workflows/burnin-label-notification.yml` (YAML) | Magnitude: 17.44 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 4), Branches & Conditionals (branch: 2)
- `frame/support/src/traits/tokens/fungibles/mod.rs` (RUST) | Magnitude: 26.4 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Public / Exported Surface (api: 11), Imports & Includes (import: 6), Tab Indentation (indent_tabs: 3)
- `frame/support/src/traits/tokens.rs` (RUST) | Magnitude: 27.34 | Delta: **0.156** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Public / Exported Surface (api: 12), Imports & Includes (import: 3), Tab Indentation (indent_tabs: 3)
- `frame/nfts/src/features/mod.rs` (RUST) | Magnitude: 26.22 | Delta: **0.188** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Public / Exported Surface (api: 11), Locks & Synchronization (sync_locks: 1)
- `client/cli/src/commands/mod.rs` (RUST) | Magnitude: 17.56 | Delta: **0.202** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 21), Tab Indentation (indent_tabs: 6), Public / Exported Surface (api: 2), Documentation Blocks (doc: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `bin/utils/chain-spec-builder/build.rs` (RUST) | Magnitude: 2.32 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Branches & Conditionals (branch: 1), Calls & Signatures With Arguments (args: 1)
- `client/consensus/slots/build.rs` (RUST) | Magnitude: 2.32 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Branches & Conditionals (branch: 1), Calls & Signatures With Arguments (args: 1)
- `client/executor/wasmtime/build.rs` (RUST) | Magnitude: 2.32 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Branches & Conditionals (branch: 1), Calls & Signatures With Arguments (args: 1)
- `test-utils/cli/build.rs` (RUST) | Magnitude: 2.32 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Branches & Conditionals (branch: 1), Calls & Signatures With Arguments (args: 1)
- `client/rpc-spec-v2/src/transaction/error.rs` (RUST) | Magnitude: 9.76 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 65), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Documentation Blocks (doc: 6), Decorators, Annotations & Attributes (decorators: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `frame/support/procedural/src/pallet/expand/pallet_struct.rs` (RUST) | Magnitude: 84.26 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 214), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Variable Declarations (core_var_decl: 25), snake_case Names (design_snake_case: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `client/rpc/src/dev/mod.rs` (RUST) | Magnitude: 33.12 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Generics & Type Parameters (generics: 20), Variable Declarations (core_var_decl: 12)
- `client/rpc-api/src/system/helpers.rs` (RUST) | Magnitude: 34.66 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 67), Documentation Blocks (doc: 25), Public / Exported Surface (api: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 12)
- `frame/timestamp/src/mock.rs` (RUST) | Magnitude: 13.44 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Variable Declarations (core_var_decl: 30), PascalCase Names (design_pascal_case: 29)
- `primitives/panic-handler/src/lib.rs` (RUST) | Magnitude: 46.42 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 126), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Documentation Blocks (doc: 36), Variable Declarations (core_var_decl: 32)
- `frame/system/src/limits.rs` (RUST) | Magnitude: 107.44 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 207), Documentation Blocks (doc: 151), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Public / Exported Surface (api: 29)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `frame/support/procedural/src/construct_runtime/parse.rs` (RUST) | Magnitude: 410.2 | Delta: **0.144** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 513), Branches & Conditionals (branch: 161), Structural Keywords (return/def/void/export) (structural_boundaries: 146), Documentation Blocks (doc: 79)
- `primitives/npos-elections/src/mock.rs` (RUST) | Magnitude: 237.36 | Delta: **0.171** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 271), Structural Keywords (return/def/void/export) (structural_boundaries: 97), Generics & Type Parameters (generics: 50), Branches & Conditionals (branch: 43)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `frame/im-online/src/tests.rs` (RUST) | Magnitude: 65.66 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 296), Test Assertions (test: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Calls & Signatures With Arguments (args: 45)
- `frame/offences/src/tests.rs` (RUST) | Magnitude: 33.52 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 129), Test Assertions (test: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Calls & Signatures With Arguments (args: 22)
- `client/rpc/src/state/tests.rs` (RUST) | Magnitude: 135.84 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 416), Structural Keywords (return/def/void/export) (structural_boundaries: 132), Variable Declarations (core_var_decl: 74), snake_case Names (design_snake_case: 72)
- `bin/node/cli/tests/version.rs` (RUST) | Magnitude: 6.8 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Test Assertions (test: 8), Variable Declarations (core_var_decl: 7)
- `client/executor/wasmtime/src/tests.rs` (RUST) | Magnitude: 96.68 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 329), Structural Keywords (return/def/void/export) (structural_boundaries: 65), Variable Declarations (core_var_decl: 48), snake_case Names (design_snake_case: 45)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `primitives/runtime/src/lib.rs` -> **Severity: 3.059** (Bridge: 0.1707 * Flux: 17.921%)
- `test-utils/client/src/lib.rs` -> **Severity: 2.192** (Bridge: 0.0921 * Flux: 23.7933%)
- `primitives/core/src/offchain/storage.rs` -> **Severity: 1.61** (Bridge: 0.0161 * Flux: 99.7229%)
- `client/service/src/client/client.rs` -> **Severity: 1.099** (Bridge: 0.021 * Flux: 52.3565%)
- `bin/node/bench/src/trie.rs` -> **Severity: 1.009** (Bridge: 0.0121 * Flux: 83.5932%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `primitives/core/src/hash.rs` -> **Severity: 22.212** (Embedded: 0.2776 * Error Risk: 80.0%)
- `primitives/std/src/lib.rs` -> **Severity: 21.022** (Embedded: 0.4302 * Error Risk: 48.861%)
- `primitives/arithmetic/src/lib.rs` -> **Severity: 19.131** (Embedded: 0.2897 * Error Risk: 66.036%)
- `primitives/state-machine/src/trie_backend.rs` -> **Severity: 18.79** (Embedded: 0.2349 * Error Risk: 80.0%)
- `primitives/arithmetic/src/per_things.rs` -> **Severity: 17.9** (Embedded: 0.3878 * Error Risk: 46.1592%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `primitives/arithmetic/src/traits.rs` -> **Severity: 1806.749** (Blast Radius: 41.449 * Doc Risk: 43.5897%)
- `primitives/arithmetic/src/per_things.rs` -> **Severity: 1361.997** (Blast Radius: 25.791 * Doc Risk: 52.809%)
- `primitives/runtime/src/traits.rs` -> **Severity: 1341.68** (Blast Radius: 27.05 * Doc Risk: 49.6%)
- `primitives/runtime/src/lib.rs` -> **Severity: 1010.372** (Blast Radius: 15.776 * Doc Risk: 64.0449%)
- `frame/support/src/lib.rs` -> **Severity: 882.35** (Blast Radius: 20.168 * Doc Risk: 43.75%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 325 literal sites + 2 sites through wrappers = 327
- **`panics_and_aborts`:** 753 literal sites + 10 sites through wrappers = 763

- `invalid_version` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `frame/contracts/src/migration.rs`
- `generate_rerun_if_changed_instructions` (function, debug_prints, primitive): 2 call sites in 1 files -- `utils/wasm-builder/src/builder.rs`
- `parse_cargo_toml` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `scripts/ci/node-template-release/src/main.rs`
- `write_cargo_toml` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `scripts/ci/node-template-release/src/main.rs`
- `duration_now` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `client/consensus/slots/src/slots.rs`
- `metadata` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `client/tracing/src/logging/mod.rs`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 122882 call pairs -- scoped 30.4%, unique 0.0%, ambiguous 24.5%, external 45.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 122781 | 30.4% | 0.0% | 24.5% | 45.1% |
| shell | 71 | 23.9% | 0.0% | 0.0% | 76.1% |
| javascript | 16 | 0.0% | 0.0% | 0.0% | 100.0% |
| python | 14 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1705 source files by call graph, 0 headers by include count, 348 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `frame/transaction-payment/rpc/src/lib.rs` | 344 (+1 possible) | 857 | 505 |
| `primitives/inherents/src/lib.rs` | 166 (+6 possible) | 298 | 257 |
| `frame/support/procedural/src/construct_runtime/expand/outer_enums.rs` | 120 | 211 | 171 |
| `primitives/core/src/crypto.rs` | 103 (+37 possible) | 241 | 227 |
| `primitives/weights/src/lib.rs` | 98 | 1008 | 49 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| sp_runtime | 707 | 2547 | 0 |
| frame_support | 637 | 2958 | 0 |
| sp_core | 390 | 970 | 0 |
| sp_std | 365 | 660 | 0 |
| frame_system | 300 | 464 | 0 |
| futures | 136 | 331 | 0 |
| scale_info | 129 | 164 | 0 |
| sc_client_api | 107 | 328 | 0 |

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
