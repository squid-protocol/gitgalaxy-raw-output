# ARCHITECTURAL_BRIEF: terraform
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/hashicorp/terraform` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 4514 analyzed artifact(s), 517468 LOC.
- **Load-bearing artifact:** `internal/addrs/doc.go` -- 577 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `internal/command/command_test.go` -- pulls in 45 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `internal/backend/remote-state/http/testdata/certs/ca.key` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 5161 |
| Analyzed Artifacts (Scanned) | 4514 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 647 |
| Total LOC | 517468 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 87.5% |
| Dominant Lang | GO |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.49 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0769 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.516 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 199 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| HCL | 2092 | 22216 | 46.3% |
| GO | 1844 | 468551 | 40.9% |
| JSON | 382 | 23556 | 8.5% |
| PLAINTEXT | 101 | 7 | 2.2% |
| MARKDOWN | 38 | 0 | 0.8% |
| SHELL | 19 | 547 | 0.4% |
| YAML | 17 | 1237 | 0.4% |
| PROTO | 9 | 1299 | 0.2% |
| XML | 9 | 0 | 0.2% |
| DOCKERFILE | 2 | 32 | 0.0% |
| MAKEFILE | 1 | 23 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 4507 |
| unknown | unknown | 7 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 38%, Interface Declarations Files 20%, Large Core Modules 11%, Large Core Modules (3) 8%, Compute Cores Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 4373 | 96.9% |
| Unknown | 7 | 0.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 132 | 2.9% |
| Static: Minified & Vendor Opaque Mass | 2 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 647*

**Composition by Extension & Reason:**
- `no_extension`: 153x Unsupported Format (.undeterminable), 42x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Unsupported Extension: '.0_SHA256SUMS')
- `.tfstate`: 146x Excluded (Unsupported Extension: '.tfstate'), 42x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.go`: 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Excluded (Machine-Generated Source Code Signature: 30 LOC), 3x Excluded (Machine-Generated Source Code Signature: 27 LOC)
- `.hcl`: 44x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 21x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Static Asset Blob without Intent: 1547 LOC), 1x Excluded (Static Asset Blob without Intent: 1548 LOC)
- `.png`: 17x Excluded (Explicitly Denied Extension: '.png')
- `.tf`: 15x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Saturation: Line 3 exceeds 500 chars)
- `.zip`: 12x Excluded (Explicitly Denied Extension: '.zip')
- `.mod`: 11x Unsupported Format (.mod)
- `.sum`: 11x Excluded (Unsupported Extension: '.sum')
- `.log`: 4x Excluded (Saturation: Line 2 exceeds 500 chars), 3x Excluded (Saturation: Line 5 exceeds 500 chars), 2x Excluded (Saturation: Line 20 exceeds 500 chars)
- `.md`: 10x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.tmpl`: 8x Excluded (Unsupported Extension: '.tmpl')
- `.proto`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.jsonlog`: 4x Excluded (Unsupported Extension: '.jsonlog')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 93.7 | 7.6 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 96.5 | 20.6 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 32.9 | 30.8 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 8.1 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 3.0 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 22.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 64.6 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 13.2 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 3.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 68.5 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 6654 | 1018 | 3 | `internal/terraform/context_apply_test.go` |
| cleanup | 2072 | 358 | 0 | `internal/cloud/backend_plan_test.go` |
| guards | 11597 | 1531 | 7 | `internal/terraform/terraform_test.go` |
| danger | 13193 | 1202 | 6 | `internal/terraform/context_apply_test.go` |
| concurrency | 1835 | 261 | 0 | `internal/terraform/context_apply_test.go` |
| connectivity | 17066 | 1697 | 11 | `internal/providers/provider.go` |
| io | 1110 | 253 | 0 | `internal/command/init_test.go` |
| crypto | 0 | 0 | 0 | - |
| ipc | 100 | 38 | 0 | `internal/command/clistate/local_state_lock_windows.go` |
| time | 509 | 111 | 0 | `internal/backend/remote-state/s3/backend_test.go` |
| serialization | 290 | 130 | 0 | `internal/command/jsonplan/plan.go` |
| regex | 128 | 42 | 0 | `internal/rpcapi/dynrpcserver/generator/main.go` |
| events | 1357 | 249 | 0 | `internal/command/meta_backend.go` |
| tests | 21069 | 881 | 7 | `internal/terraform/context_apply_test.go` |
| docs | 5785 | 1317 | 4 | `internal/terraform/context_apply_test.go` |
| debt | 825 | 350 | 0 | `internal/command/views/hook_ui.go` |
| mutation | 50017 | 3364 | 24 | `internal/terraform/context_apply_test.go` |
| dead_code | 10260 | 3175 | 4 | `internal/terraform/context_apply_test.go` |
| credential | 62 | 37 | 0 | `internal/lang/funcs/crypto_test.go` |
| threat | 5 | 4 | 0 | `internal/terraform/context_apply2_test.go` |
| ml_ai | 48 | 28 | 0 | `scripts/changelog.sh` |
| ui | 2 | 2 | 0 | `internal/command/testdata/login-oauth-server/oauthserver.go` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `internal/command/init_test.go` (Hits: 73)
- `internal/command/meta_backend_test.go` (Hits: 60)
- `internal/command/apply_test.go` (Hits: 32)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **doc.go** (`internal/addrs/doc.go`) — 577 inbound connections
2. **doc.go** (`internal/tfdiags/doc.go`) — 565 inbound connections
3. **diagnostics.go** (`internal/tfdiags/diagnostics.go`) — 321 inbound connections
4. **doc.go** (`internal/providers/doc.go`) — 269 inbound connections
5. **doc.go** (`internal/states/doc.go`) — 252 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **command_test.go** (`internal/command/command_test.go`) — 45 outbound dependencies
2. **init_test.go** (`internal/command/init_test.go`) — 42 outbound dependencies
3. **meta_backend.go** (`internal/command/meta_backend.go`) — 38 outbound dependencies
4. **meta_backend_test.go** (`internal/command/meta_backend_test.go`) — 36 outbound dependencies
5. **stacks_test.go** (`internal/rpcapi/stacks_test.go`) — 36 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `TestContextPlan_actions` **(Many-Argument Workhorses)** (@ `internal/terraform/context_plan_actions_test.go`) -> Impact: **616.2** | LOC: 4291
- `TestEnsureProviderVersions` **(Many-Argument Workhorses)** (@ `internal/providercache/installer_test.go`) -> Impact: **244.6** | LOC: 2403
- `EnsureProviderVersions` **(Many-Argument Workhorses)** (@ `internal/providercache/installer.go`) -> Impact: **228.4** | LOC: 544
  * *Intent:* // The given mode modifies how the operation will treat providers that already // have acceptable versions available in the target cache directory. Se...
- `plan` **(Many-Argument Workhorses)** (@ `internal/terraform/node_resource_abstract_instance.go`) -> Impact: **200.1** | LOC: 572
- `opApply` **(Many-Argument Workhorses)** (@ `internal/backend/local/backend_apply.go`) -> Impact: **194.2** | LOC: 440
- `TestShimSchemaMap_Diff` **(Many-Argument Workhorses)** (@ `internal/legacy/helper/schema/shims_test.go`) -> Impact: **187.1** | LOC: 2979
- `validateProviderConfigs` **(Many-Argument Workhorses)** (@ `internal/configs/provider_validation.go`) -> Impact: **175.5** | LOC: 510
  * *Intent:* // however will generate an error if a suitable provider configuration is not // passed in through the module call. // // The parentCall argument is t...
- `TestSchemaMap_Diff` **(Many-Argument Workhorses)** (@ `internal/legacy/helper/schema/schema_test.go`) -> Impact: **175.3** | LOC: 3053
- `backendFromConfig` **(Many-Argument Workhorses)** (@ `internal/command/meta_backend.go`) -> Impact: **167.7** | LOC: 440
  * *Intent:* // backendFromConfig returns the initialized (not configured) backend // directly from the config/state.. // // This function handles various edge cas...
- `apply` **(Many-Argument Workhorses)** (@ `internal/terraform/node_resource_abstract_instance.go`) -> Impact: **148.8** | LOC: 383
  * *Intent:* // apply accepts an applyConfig, instead of using n.Config, so destroy plans can // send a nil config. The keyData information can be empty if the con...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `internal/terraform` | 239 | 34082.16 | 15.89% | 44.44% |
| `internal/command` | 120 | 19873.68 | 22.11% | 50.09% |
| `internal/backend/remote-state/http/testdata/certs` | 3 | 15000.0 | 0.0% | 0.0% |
| `internal/cloud` | 40 | 9082.06 | 29.19% | 40.5% |
| `internal/configs` | 58 | 8525.44 | 18.94% | 40.67% |
| `internal/stacks/stackruntime/internal/stackeval` | 71 | 7299.82 | 17.02% | 65.12% |
| `internal/legacy/helper/schema` | 40 | 7214.24 | 20.63% | 16.87% |
| `internal/addrs` | 63 | 5037.66 | 9.79% | 52.83% |
| `internal/pluginshared/testdata` | 2 | 5000.0 | 0.0% | 0.0% |
| `internal/releaseauth/testdata` | 2 | 5000.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `internal/addrs/map.go` -> **100.0%** Exposure
- `internal/command/jsonformat/computed/renderers/util.go` -> **100.0%** Exposure
- `internal/experiments/experiment.go` -> **100.0%** Exposure
- `internal/experiments/set.go` -> **100.0%** Exposure
- `internal/instances/set.go` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `.github/scripts/get_product_version.sh` -> **100.0%** Exposure
- `scripts/build.sh` -> **100.0%** Exposure
- `internal/backend/remote-state/oci/constants.go` -> **100.0%** Exposure
- `internal/cloud/backend_apply.go` -> **100.0%** Exposure
- `internal/cloud/backend_context.go` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `internal/terraform/context_apply_test.go` -> **212** Orphaned Functions | **0** Duplicates
- `internal/terraform/context_plan_test.go` -> **131** Orphaned Functions | **0** Duplicates
- `internal/terraform/context_validate_test.go` -> **90** Orphaned Functions | **0** Duplicates
- `internal/terraform/context_plan2_test.go` -> **85** Orphaned Functions | **0** Duplicates
- `internal/command/init_test.go` -> **71** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `internal/communicator/ssh/communicator_test.go` -> **99.9924%** Exposure
- `internal/command/stacks_test.go` -> **99.9864%** Exposure
- `internal/lang/funcs/crypto_test.go` -> **99.9454%** Exposure
- `internal/command/cloud_test.go` -> **99.4496%** Exposure
- `internal/backend/remote-state/oci/backend_test.go` -> **78.1342%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `18` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `12308` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `internal/backend/remote-state/http/testdata/certs/ca.key` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `internal/backend/remote-state/http/testdata/certs/client.key` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `internal/backend/remote-state/http/testdata/certs/server.key` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `internal/pluginshared/testdata/archives/terraform-cloudplugin_0.1.0_SHA256SUMS.sig` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `internal/pluginshared/testdata/sample.private.key` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `internal/releaseauth/testdata/sample.private.key` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `internal/releaseauth/testdata/sample_release/sample_0.1.0_SHA256SUMS.sig` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `internal/terraform/context_apply_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.008)
- **Top Global Matches:** file_cluster_15: 8.008, file_cluster_16: 8.674, file_cluster_9: 8.857
- **Magnitude:** 4285.76 | **LOC:** 12905 | **CtrlFlow:** 9.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **28**; blast radius 0.137; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.3%), Debt Markers (formerly Tech Debt) (63.8%), Guard Balance (formerly Safety Score) (52.4%), Complexity Load (formerly Cognitive Load) (18.8%)
- **Documentation Coverage:** 80.0905% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestContext2Apply_scaleInCBD` **(I/O & Config Routines)** (Impact: 45.4)
  * `TestContext2Apply_multiDepose_createBeforeDestroy` **(I/O & Config Routines)** (Impact: 35.8)
  * `TestContext2Apply_stop` **(Compute Cores)** (Impact: 30.1)
  * `TestContext2Apply_ProviderMeta_refreshdata_set` **(Compute Cores)** (Impact: 28.7)
  * `TestContext2Apply_taintedDestroyFailure` **(I/O & Config Routines)** (Impact: 27.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 8 instances
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 337 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 60
* *Manual Memory Allocation (weighted view):* 25
* *State Mutation (weighted view):* 1512
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 931`, Structural Keywords (return/def/void/export) `structural_boundaries: 678`, Calls & Signatures With Arguments `args: 216`, Function Declarations `func_start: 216`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 838`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 212`
* *Architecture:* Public / Exported Surface `api: 216`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 42`, Test Assertions `test: 947`, Locks & Synchronization `sync_locks: 65`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 34):` bytes, json, errors, fmt, spew, deep, cmp, addrs...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `internal/terraform/context_plan_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.18)
- **Top Global Matches:** file_cluster_9: 7.18, file_cluster_15: 8.599, file_cluster_16: 9.249
- **Magnitude:** 2246.02 | **LOC:** 7164 | **CtrlFlow:** 13.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 0.137; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (66.8%), Guard Balance (formerly Safety Score) (45.9%), Mutation Surface (formerly State Flux) (42.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (27.6%)
- **Documentation Coverage:** 85.7678% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestContext2Plan_countIncreaseFromOneCorrupted` **(Compute Cores)** (Impact: 28.4)
    * *Intent:* // https://github.com/PeoplePerHour/terraform/pull/11 // // This tests a case where both a "resource...
  * `TestContext2Plan_countDecreaseToOne` **(I/O & Config Routines)** (Impact: 27.5)
  * `TestContext2Plan_createBeforeDestroy_depends_datasource` **(Compute Cores)** (Impact: 26.3)
  * `TestContext2Plan_countIncreaseWithSplatReference` **(I/O & Config Routines)** (Impact: 26.2)
    * *Intent:* // A common pattern in TF configs is to have a set of resources with the same // count and to use co...
  * `TestContext2Plan_countIncreaseFromNotSet` **(Compute Cores)** (Impact: 25.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 62 instances
* *State Mutation (weighted view):* 321
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 797`, Structural Keywords (return/def/void/export) `structural_boundaries: 517`, Calls & Signatures With Arguments `args: 133`, Function Declarations `func_start: 133`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 197`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 131`
* *Architecture:* Public / Exported Surface `api: 133`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 74`, Documentation Blocks `doc: 19`, Test Assertions `test: 672`, Locks & Synchronization `sync_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 27):` bytes, errors, fmt, spew, cmp, addrs, configschema, hcl2shim...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `internal/command/meta_backend.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.628)
- **Top Global Matches:** file_cluster_8: 7.628, file_cluster_6: 10.836, file_cluster_4: 19.204
- **Magnitude:** 2036.64 | **LOC:** 3408 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 58.3%
- **Blast Radius:** changing it is visible to **37** in-repo importer(s); it depends on **38**; blast radius 0.473; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (92.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.5%)
- **Documentation Coverage:** 22.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `backendFromConfig` **(Many-Argument Workhorses)** (Impact: 167.7)
    * *Intent:* // backendFromConfig returns the initialized (not configured) backend // directly from the config/st...
  * `stateStore_C_s` **(Many-Argument Workhorses)** (Impact: 95.2)
    * *Intent:* // State Store Config Scenarios // The functions below cover handling all the various scenarios that...
  * `backend_C_r_s` **(Many-Argument Workhorses)** (Impact: 79.9)
    * *Intent:* // Configuring a backend for the first time.
  * `backend_C_r_S_changed` **(Many-Argument Workhorses)** (Impact: 72.4)
    * *Intent:* // Changing a previously saved backend.
  * `BackendForLocalPlan` **(Many-Argument Workhorses)** (Impact: 61.9)
    * *Intent:* // BackendForLocalPlan is similar to Backend, but uses settings that were // stored in a plan when p...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 8 instances
* *Amplified Cascading Flux:* 293 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 887
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 430`, Structural Keywords (return/def/void/export) `structural_boundaries: 303`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 10`, State Mutation `state_mutation: 301`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 110`, Documentation Blocks `doc: 30`, Locks & Synchronization `sync_locks: 10`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.473
  * `Betweenness (structural):` 0.000466 | `Closeness (structural):` 0.010587
  * `Imports (Out-Degree: 50):` bytes, context, json, errors, fmt, go-version, v2, hcldec...
  * `Imported By (In-Degree: 37):` (Excluded from Brief to save tokens)

### `internal/terraform/node_resource_abstract_instance.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.227)
- **Top Global Matches:** file_cluster_6: 7.227, file_cluster_8: 9.869, file_cluster_4: 14.993
- **Magnitude:** 1904.52 | **LOC:** 3129 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 90.9%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **22**; blast radius 0.538; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (65.9%)
- **Documentation Coverage:** 32.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `plan` **(Many-Argument Workhorses)** (Impact: 200.1)
  * `apply` **(Many-Argument Workhorses)** (Impact: 148.8)
    * *Intent:* // apply accepts an applyConfig, instead of using n.Config, so destroy plans can // send a nil confi...
  * `applyProvisioners` **(Many-Argument Workhorses)** (Impact: 89.3)
    * *Intent:* // applyProvisioners executes the provisioners for a resource.
  * `processIgnoreChangesIndividual` **(Many-Argument Workhorses)** (Impact: 71.7)
  * `refresh` **(Many-Argument Workhorses)** (Impact: 69.2)
    * *Intent:* // refresh does a refresh for a resource // if the second return value is non-nil, the refresh is de...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 226 instances
* *State Mutation (weighted view):* 719
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 347`, Structural Keywords (return/def/void/export) `structural_boundaries: 241`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 267`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 30`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.538
  * `Betweenness (structural):` 0.000979 | `Closeness (structural):` 0.019733
  * `Imports (Out-Degree: 56):` fmt, v2, terraform-registry-address, addrs, checks, configs, configschema, instances...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `internal/cloud/tfe_client_mock.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.193)
- **Top Global Matches:** file_cluster_15: 6.193, file_cluster_16: 8.223, file_cluster_11: 8.937
- **Magnitude:** 1686.64 | **LOC:** 2603 | **CtrlFlow:** 12.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **16**; blast radius 0.319; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Debt Markers (formerly Tech Debt) (84.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.7%)
- **Documentation Coverage:** 97.2644% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ReadWithOptions` **(Many-Argument Workhorses)** (Impact: 49.3)
  * `List` **(Many-Argument Workhorses)** (Impact: 46.3)
  * `Create` **(Many-Argument Workhorses)** (Impact: 36.1)
  * `Logs` **(Many-Argument Workhorses)** (Impact: 31.6)
  * `Create` **(Many-Argument Workhorses)** (Impact: 26.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 159 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 59
* *State Mutation (weighted view):* 512
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 246`, Structural Keywords (return/def/void/export) `structural_boundaries: 408`, Calls & Signatures With Arguments `args: 178`, Function Declarations `func_start: 178`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 60`, State Mutation `state_mutation: 194`, TODO / Stub Markers `planned_debt: 30`, Unreferenced Definitions `unreferenced_by_name: 43`
* *Architecture:* File & Network I/O `io: 20`, Public / Exported Surface `api: 196`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 7`, Locks & Synchronization `sync_locks: 32`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.319
  * `Betweenness (structural):` 1.7e-05 | `Closeness (structural):` 0.012352
  * `Imports (Out-Degree: 3):` bytes, context, base64, errors, fmt, go-tfe, copy, version...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `internal/terraform/context_plan2_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.335)
- **Top Global Matches:** file_cluster_4: 7.335, file_cluster_6: 9.5, file_cluster_9: 13.1
- **Magnitude:** 1653.42 | **LOC:** 7939 | **CtrlFlow:** 7.6% | **Authorship Centralization:** 80.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 0.137; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (47.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (41.3%), Debt Markers (formerly Tech Debt) (37.3%), Mutation Surface (formerly State Flux) (25.6%)
- **Documentation Coverage:** 89.4118% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestContext2Plan_resourcePreconditionPostcondition` **(Many-Argument Workhorses)** (Impact: 63.5)
  * `TestContext2Plan_dataSourcePreconditionPostcondition` **(Compute Cores)** (Impact: 60.6)
  * `TestContext2Plan_refreshOnlyMode_orphan` **(Compute Cores)** (Impact: 42.4)
  * `TestContext2Plan_refreshOnlyMode_deposed` **(Compute Cores)** (Impact: 40.9)
  * `TestContext2Plan_refreshOnlyMode` **(Compute Cores)** (Impact: 39.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 226
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 500`, Structural Keywords (return/def/void/export) `structural_boundaries: 478`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 85`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 174`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 85`
* *Architecture:* Public / Exported Surface `api: 85`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 9`, Test Assertions `test: 533`, Locks & Synchronization `sync_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 30):` bytes, errors, fmt, spew, cmp, v2, addrs, checks...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `internal/command/test_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.156)
- **Top Global Matches:** file_cluster_4: 8.156, file_cluster_9: 8.669, file_cluster_15: 10.2
- **Magnitude:** 1511.66 | **LOC:** 6087 | **CtrlFlow:** 8.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **33**; blast radius 0.137; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (76.6%), Guard Balance (formerly Safety Score) (49.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.1%), Debt Markers (formerly Tech Debt) (20.3%)
- **Documentation Coverage:** 85.0877% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestTest_Runs` **(I/O & Config Routines)** (Impact: 59.8)
  * `TestTest_ParallelTeardown` **(I/O & Config Routines)** (Impact: 57.8)
  * `TestTest_Parallel_Divided_Order` **(Compute Cores)** (Impact: 39.2)
  * `TestTest_SkipCleanup_FileLevelFlag` **(I/O & Config Routines)** (Impact: 27.5)
  * `TestTest_UseOfBackends_whenStateArtifactsAreMade` **(Compute Cores)** (Impact: 27.2)
    * *Intent:* // Testing whether a state artifact is made for a run block with a backend or not // // Artifacts ar...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 48 instances
* *Amplified Cascading Flux:* 123 instances
* *Manual Memory Allocation (weighted view):* 8
* *State Mutation (weighted view):* 435
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 386`, Structural Keywords (return/def/void/export) `structural_boundaries: 245`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 59`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 189`, Unreferenced Definitions `unreferenced_by_name: 55`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 55`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 9`, Test Assertions `test: 465`, Resource Cleanup (close/free/dispose) `cleanup: 85`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 29):` bytes, context, json, errors, fmt, cmp, cmpopts, cli...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `internal/plugin6/grpc_provider.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.126)
- **Top Global Matches:** file_cluster_4: 7.126, file_cluster_6: 8.095, file_cluster_15: 13.553
- **Magnitude:** 1483.38 | **LOC:** 2090 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **20**; blast radius 0.144; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (71.2%), Guard Balance (formerly Safety Score) (69.7%)
- **Documentation Coverage:** 96.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ListResource` **(Compute Cores)** (Impact: 43.4)
  * `PlanResourceChange` **(Compute Cores)** (Impact: 35.8)
  * `ReadStateBytes` **(Compute Cores)** (Impact: 31.7)
  * `ApplyResourceChange` **(Defensive Guards)** (Impact: 30.6)
  * `GetProviderSchema` **(I/O & Config Routines)** (Impact: 30.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 284 instances
* *Async & Concurrency (weighted view):* 18
* *Manual Memory Allocation (weighted view):* 13
* *State Mutation (weighted view):* 863
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 255`, Structural Keywords (return/def/void/export) `structural_boundaries: 263`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 295`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 33`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 44`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 92`, Documentation Blocks `doc: 5`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.144
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000221
  * `Imports (Out-Degree: 11):` bytes, context, errors, fmt, go-plugin, v2, addrs, logging...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `internal/command/init_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.004)
- **Top Global Matches:** file_cluster_4: 7.004, file_cluster_6: 11.059, file_cluster_15: 11.723
- **Magnitude:** 1400.82 | **LOC:** 6300 | **CtrlFlow:** 8.6% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **42**; blast radius 0.352; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Guard Balance (formerly Safety Score) (43.3%), Debt Markers (formerly Tech Debt) (42.3%), Mutation Surface (formerly State Flux) (26.4%)
- **Documentation Coverage:** 70.1299% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestInit_stateStore_configChanges` **(I/O & Config Routines)** (Impact: 62.6)
    * *Intent:* // Testing init's behaviors with `state_store` when run in a working directory where the configurati...
  * `TestInit_stateStore_newWorkingDir` **(I/O & Config Routines)** (Impact: 51.3)
    * *Intent:* // Testing init's behaviors with `state_store` when run in an empty working directory
  * `TestInit_backend_to_stateStore_multipleWorkspaces` **(I/O & Config Routines)** (Impact: 40.7)
  * `TestInit_backendCloudInvalidOptions` **(I/O & Config Routines)** (Impact: 36.9)
  * `TestInit_backend_to_stateStore_singleWorkspace` **(I/O & Config Routines)** (Impact: 35.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 46 instances
* *Amplified Cascading Flux:* 49 instances
* *Manual Memory Allocation (weighted view):* 33
* *State Mutation (weighted view):* 175
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 431`, Structural Keywords (return/def/void/export) `structural_boundaries: 235`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 77`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 71`
* *Architecture:* File & Network I/O `io: 73`, Public / Exported Surface `api: 78`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 93`, Documentation Blocks `doc: 27`, Test Assertions `test: 686`, Resource Cleanup (close/free/dispose) `cleanup: 115`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.352
  * `Betweenness (structural):` 0.000313 | `Closeness (structural):` 0.004115
  * `Imports (Out-Degree: 49):` bytes, context, json, fmt, spew, cmp, cli, go-version...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `internal/legacy/helper/schema/schema.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.361)
- **Top Global Matches:** file_cluster_8: 5.361, file_cluster_6: 15.016, file_cluster_3: 21.797
- **Magnitude:** 1239.56 | **LOC:** 1780 | **CtrlFlow:** 31.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **11**; blast radius 1.567; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.7%), Complexity Load (formerly Cognitive Load) (53.7%)
- **Documentation Coverage:** 62.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `internalValidate` **(Many-Argument Workhorses)** (Impact: 122.3)
  * `diffList` **(Many-Argument Workhorses)** (Impact: 82.0)
  * `diffSet` **(Many-Argument Workhorses)** (Impact: 79.8)
  * `Diff` **(Many-Argument Workhorses)** (Impact: 78.2)
    * *Intent:* // Diff returns the diff for a resource given the schema map, // state, and configuration.
  * `diffMap` **(Many-Argument Workhorses)** (Impact: 61.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 93 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 281
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 292`, Structural Keywords (return/def/void/export) `structural_boundaries: 282`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 95`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 47`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 25`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.567
  * `Betweenness (structural):` 4.4e-05 | `Closeness (structural):` 0.01119
  * `Imports (Out-Degree: 5):` fmt, hcl2shim, terraform, copystructure, mapstructure, os, reflect, regexp...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `internal/plugin/grpc_provider.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.646)
- **Top Global Matches:** file_cluster_4: 6.646, file_cluster_6: 9.492, file_cluster_15: 12.243
- **Magnitude:** 1216.06 | **LOC:** 1677 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 0.137; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (83.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.8%)
- **Documentation Coverage:** 96.0526% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ListResource` **(Compute Cores)** (Impact: 43.4)
  * `PlanResourceChange` **(Compute Cores)** (Impact: 35.7)
  * `ApplyResourceChange` **(Defensive Guards)** (Impact: 30.6)
  * `GetProviderSchema` **(I/O & Config Routines)** (Impact: 29.2)
  * `ReadResource` **(Defensive Guards)** (Impact: 25.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 233 instances
* *Async & Concurrency (weighted view):* 6
* *Manual Memory Allocation (weighted view):* 10
* *State Mutation (weighted view):* 706
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 208`, Structural Keywords (return/def/void/export) `structural_boundaries: 209`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 240`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 43`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 78`, Documentation Blocks `doc: 4`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` context, errors, fmt, go-plugin, addrs, logging, convert, providers...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `internal/plans/planfile/tfplan.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.624)
- **Top Global Matches:** file_cluster_8: 5.624, file_cluster_6: 12.01, file_cluster_4: 20.668
- **Magnitude:** 1212.12 | **LOC:** 1470 | **CtrlFlow:** 27.5% | **Authorship Centralization:** 71.4%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **18**; blast radius 0.244; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.1%), Complexity Load (formerly Cognitive Load) (67.4%)
- **Documentation Coverage:** 45.4545% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readTfplan` **(Compute Cores)** (Impact: 74.8)
    * *Intent:* // --------------------------------------------------------------------------- // This file deals wi...
  * `writeTfplan` **(Many-Argument Workhorses)** (Impact: 69.7)
    * *Intent:* // writeTfplan serializes the given plan into the protobuf-based format used // for the "tfplan" por...
  * `resourceChangeFromTfplan` **(Many-Argument Workhorses)** (Impact: 55.2)
  * `changeFromTfplan` **(Compute Cores)** (Impact: 52.8)
  * `CheckResultsFromPlanProto` **(Compute Cores)** (Impact: 43.3)
    * *Intent:* // CheckResultsFromPlanProto decodes a slice of check results from their protobuf // representation ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 193 instances
* *State Mutation (weighted view):* 582
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 322`, Structural Keywords (return/def/void/export) `structural_boundaries: 219`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 196`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 12`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`, Documentation Blocks `doc: 12`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.244
  * `Betweenness (structural):` 0.000108 | `Closeness (structural):` 0.01742
  * `Imports (Out-Degree: 24):` fmt, addrs, checks, collections, configs, lang, globalref, plans...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `internal/terraform/context_apply2_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.637)
- **Top Global Matches:** file_cluster_15: 7.637, file_cluster_2: 8.156, file_cluster_16: 8.223
- **Magnitude:** 1204.96 | **LOC:** 4956 | **CtrlFlow:** 5.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **27**; blast radius 0.137; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (58.0%), Guard Balance (formerly Safety Score) (52.1%), Debt Markers (formerly Tech Debt) (39.0%)
- **Documentation Coverage:** 78.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestContext2Apply_resourceConditionApplyTimeFail` **(I/O & Config Routines)** (Impact: 37.4)
  * `TestContext2Apply_resourcePostcondition` **(I/O & Config Routines)** (Impact: 29.5)
  * `TestContext2Apply_deprecatedOutputsAndVariables` **(I/O & Config Routines)** (Impact: 25.6)
  * `TestApply_updateDependencies` **(I/O & Config Routines)** (Impact: 22.6)
    * *Intent:* // verify that dependencies are updated in the state during refresh and apply
  * `TestContext2Apply_outputValuePrecondition` **(I/O & Config Routines)** (Impact: 22.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 97 instances
* *State Mutation (weighted view):* 424
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 217`, Structural Keywords (return/def/void/export) `structural_boundaries: 301`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 56`
* *Risk/State:* State Mutation `state_mutation: 230`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 56`
* *Architecture:* Public / Exported Surface `api: 56`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 12`, Test Assertions `test: 230`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 32):` bytes, errors, fmt, spew, cmp, v2, addrs, checks...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `internal/command/meta_backend_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.023)
- **Top Global Matches:** file_cluster_4: 9.023, file_cluster_9: 9.383, file_cluster_15: 11.937
- **Magnitude:** 988.82 | **LOC:** 3250 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **36**; blast radius 0.192; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (58.0%), Mutation Surface (formerly State Flux) (55.0%), Guard Balance (formerly Safety Score) (38.9%), Debt Markers (formerly Tech Debt) (33.4%)
- **Documentation Coverage:** 16.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestMetaBackend_stateStoreConfig` **(I/O & Config Routines)** (Impact: 34.0)
  * `TestSavedStateStore` **(I/O & Config Routines)** (Impact: 31.5)
  * `TestMetaBackend_stateStoreInitFromConfig` **(I/O & Config Routines)** (Impact: 28.8)
    * *Intent:* // Test the stateStoreInitFromConfig method, which relies on calling code to have already parsed the...
  * `TestMetaBackend_configuredBackendChangeCopy_multiToMulti` **(I/O & Config Routines)** (Impact: 27.2)
    * *Intent:* // Changing a configured backend that supports multi-state to a // backend that also supports multi-...
  * `TestMetaBackend_planLocalStatePath` **(I/O & Config Routines)** (Impact: 24.8)
    * *Intent:* // A plan with a custom state save path
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 158
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 359`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 68`, Unreferenced Definitions `unreferenced_by_name: 44`
* *Architecture:* File & Network I/O `io: 60`, Public / Exported Surface `api: 44`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 105`, Documentation Blocks `doc: 40`, Test Assertions `test: 515`, Resource Cleanup (close/free/dispose) `cleanup: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.192
  * `Betweenness (structural):` 4.5e-05 | `Closeness (structural):` 0.003119
  * `Imports (Out-Degree: 39):` context, fmt, versions, cli, go-version, v2, hclsyntax, terraform-registry-address...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `internal/backend/remote-state/s3/backend_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.044)
- **Top Global Matches:** file_cluster_4: 7.044, file_cluster_15: 8.256, file_cluster_12: 9.524
- **Magnitude:** 976.8 | **LOC:** 4088 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **34**; blast radius 0.162; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (47.5%), Guard Balance (formerly Safety Score) (47.4%), Mutation Surface (formerly State Flux) (30.4%), Complexity Load (formerly Cognitive Load) (8.6%)
- **Documentation Coverage:** 87.1795% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestBackendExtraPaths` **(Defensive Guards)** (Impact: 40.9)
    * *Intent:* // add some extra junk in S3 to try and confuse the env listing.
  * `TestBackendConfig_Proxy` **(I/O & Config Routines)** (Impact: 40.2)
  * `createS3Bucket` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `TestBackendConfig_multiLock` **(I/O & Config Routines)** (Impact: 28.4)
  * `TestBackendConfig_original` **(I/O & Config Routines)** (Impact: 26.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 40 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 138
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 269`, Structural Keywords (return/def/void/export) `structural_boundaries: 425`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 58`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 30`, Unreferenced Definitions `unreferenced_by_name: 41`
* *Architecture:* Public / Exported Surface `api: 45`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 66`, Documentation Blocks `doc: 10`, Test Assertions `test: 216`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 38`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.162
  * `Betweenness (structural):` 7.4e-05 | `Closeness (structural):` 0.007594
  * `Imports (Out-Degree: 25):` context, base64, errors, fmt, aws, http, imds, dynamodb...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `internal/terraform/context_validate_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.705)
- **Top Global Matches:** file_cluster_15: 7.705, file_cluster_2: 8.416, file_cluster_16: 8.639
- **Magnitude:** 960.54 | **LOC:** 5411 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 0.137; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (77.1%), Guard Balance (formerly Safety Score) (49.4%), Debt Markers (formerly Tech Debt) (34.8%), Mutation Surface (formerly State Flux) (28.5%)
- **Documentation Coverage:** 93.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestContext2Validate_providerContributedFunctions` **(I/O & Config Routines)** (Impact: 61.8)
  * `TestContext2Validate_deprecatedAttr` **(I/O & Config Routines)** (Impact: 31.9)
  * `TestContext2Validate_action` **(I/O & Config Routines)** (Impact: 27.1)
    * *Intent:* // Action Validation is largely exercised in context_plan_actions_test.go
  * `TestContext2Validate_queryList` **(I/O & Config Routines)** (Impact: 18.4)
  * `TestContext2Validate_varSensitive` **(I/O & Config Routines)** (Impact: 11.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 178
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 165`, Structural Keywords (return/def/void/export) `structural_boundaries: 403`, Calls & Signatures With Arguments `args: 90`, Function Declarations `func_start: 90`
* *Risk/State:* State Mutation `state_mutation: 114`, Unreferenced Definitions `unreferenced_by_name: 90`
* *Architecture:* Public / Exported Surface `api: 90`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 6`, Test Assertions `test: 239`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 25):` errors, fmt, cmp, v2, addrs, configs, configschema, plans...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `internal/providers/testing/provider_mock.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.703)
- **Top Global Matches:** file_cluster_15: 6.703, file_cluster_11: 7.416, file_cluster_16: 7.723
- **Magnitude:** 903.72 | **LOC:** 1232 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **50** in-repo importer(s); it depends on **10**; blast radius 0.65; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (69.9%), Complexity Load (formerly Cognitive Load) (32.0%), Connectivity (formerly Api Exposure) (14.3%)
- **Documentation Coverage:** 97.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PlanResourceChange` **(Compute Cores)** (Impact: 31.3)
  * `ReadResource` **(Compute Cores)** (Impact: 22.1)
  * `ApplyResourceChange` **(Compute Cores)** (Impact: 21.2)
  * `UpgradeResourceState` **(Compute Cores)** (Impact: 16.5)
    * *Intent:* // UpgradeResourceState mocks out the response from the provider during an UpgradeResourceState RPC ...
  * `ImportResourceState` **(Compute Cores)** (Impact: 12.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 134 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 409
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 138`, Structural Keywords (return/def/void/export) `structural_boundaries: 199`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 141`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* Public / Exported Surface `api: 174`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 2`, Locks & Synchronization `sync_locks: 23`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.65
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.018895
  * `Imports (Out-Degree: 2):` fmt, v2, hcl2shim, providers, cty, json, msgpack, maps...
  * `Imported By (In-Degree: 50):` (Excluded from Brief to save tokens)

### `internal/cloud/backend_apply_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.293)
- **Top Global Matches:** file_cluster_9: 7.293, file_cluster_4: 10.114, file_cluster_15: 10.238
- **Magnitude:** 886.6 | **LOC:** 2041 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **29**; blast radius 0.137; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.3%), Guard Balance (formerly Safety Score) (46.7%), Debt Markers (formerly Tech Debt) (44.8%), Complexity Load (formerly Cognitive Load) (29.6%)
- **Documentation Coverage:** 94.7368% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestCloud_applyVersionCheck` **(I/O & Config Routines)** (Impact: 29.8)
  * `TestCloud_applyApprovedExternally` **(Defensive Guards)** (Impact: 22.0)
  * `TestCloud_applyDiscardedExternally` **(Defensive Guards)** (Impact: 22.0)
  * `TestCloud_applyLockTimeout` **(Defensive Guards)** (Impact: 22.0)
  * `TestCloud_applyJSONWithOutputs` **(Compute Cores)** (Impact: 21.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 82 instances
* *Async & Concurrency (weighted view):* 6
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 298
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 254`, Structural Keywords (return/def/void/export) `structural_boundaries: 137`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 134`, Unreferenced Definitions `unreferenced_by_name: 37`
* *Architecture:* Public / Exported Surface `api: 37`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 65`, Documentation Blocks `doc: 2`, Test Assertions `test: 282`, Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 114`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 31):` context, fmt, cmp, cli, go-tfe, mocks, go-version, addrs...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `internal/stacks/stackruntime/internal/stackeval/walk.go` (GO) | Magnitude: 15.88 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Documentation Blocks (doc: 6), Calls & Signatures With Arguments (args: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `internal/backend/init/init_test.go` (GO) | Magnitude: 10.98 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Test Assertions (test: 4), Branches & Conditionals (branch: 3)
- `internal/command/ui_input_test.go` (GO) | Magnitude: 41.92 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 78), Test Assertions (test: 17), Branches & Conditionals (branch: 12), Error Exits (raise/throw/abort) (panics_and_aborts: 12)
- `internal/cloud/e2e/init_with_empty_tags_test.go` (GO) | Magnitude: 4.02 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `internal/lang/ephemeral/marshal.go` (GO) | Magnitude: 9.98 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Branches & Conditionals (branch: 2), Calls & Signatures With Arguments (args: 1)
- `internal/tfdiags/override_test.go` (GO) | Magnitude: 28.42 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 49), Test Assertions (test: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Branches & Conditionals (branch: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `internal/registry/test/mock_registry.go` (GO) | Magnitude: 50.18 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 182), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Branches & Conditionals (branch: 15), Private Scope (private/static/_name) (encapsulation: 7)
- `internal/terraform/node_module_variable.go` (GO) | Magnitude: 174.78 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 192), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Public / Exported Surface (api: 30), Variable Declarations (core_var_decl: 29)
- `internal/backend/remote/backend_state.go` (GO) | Magnitude: 104.56 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 162), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Branches & Conditionals (branch: 23), Defensive Checks (assert/try/guards) (safety: 14)
- `internal/pluginshared/binary.go` (GO) | Magnitude: 102.06 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 168), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Branches & Conditionals (branch: 27), Defensive Checks (assert/try/guards) (safety: 20)
- `internal/command/refresh_test.go` (GO) | Magnitude: 267.62 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 763), Test Assertions (test: 116), Branches & Conditionals (branch: 71), Error Exits (raise/throw/abort) (panics_and_aborts: 66)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `internal/configs/testdata/valid-files/actions.tf` (HCL) | Magnitude: 0.0 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 10), Process Exit, Eval & Shell Execution (high_risk_execution: 2)
- `internal/backend/remote-state/azure/client_test.go` (GO) | Magnitude: 81.54 | Delta: **0.144** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 233), Test Assertions (test: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Branches & Conditionals (branch: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `internal/terraform/hook_stop_test.go` (GO) | Magnitude: 2.74 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Tab Indentation (indent_tabs: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `internal/terraform/ui_output_callback_test.go` (GO) | Magnitude: 2.74 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Tab Indentation (indent_tabs: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `internal/terraform/ui_output_mock_test.go` (GO) | Magnitude: 2.74 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Tab Indentation (indent_tabs: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `internal/terraform/graph_walk_test.go` (GO) | Magnitude: 2.74 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Tab Indentation (indent_tabs: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `internal/command/console_interactive_solaris.go` (GO) | Magnitude: 2.36 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Decorators, Annotations & Attributes (decorators: 2), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `internal/lang/funcs/sensitive.go` (GO) | Magnitude: 13.32 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Public / Exported Surface (api: 6), Closures & Lambdas (closures: 6)
- `internal/terraform/node_resource_apply.go` (GO) | Magnitude: 45.82 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Pointers & Addressing (pointers: 16), State Mutation (state_mutation: 11)
- `internal/communicator/ssh/password_test.go` (GO) | Magnitude: 6.1 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 10), Test Assertions (test: 3), Branches & Conditionals (branch: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `internal/backend/init/init.go` (GO) | Magnitude: 36.18 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Closures & Lambdas (closures: 14), Documentation Blocks (doc: 9)
- `internal/stacks/stackmigrate/testing.go` (GO) | Magnitude: 7.84 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Test Assertions (test: 4), Branches & Conditionals (branch: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `internal/terraform/testdata/apply-provisioner-sensitive-ephemeral/main.tf` (HCL) | Magnitude: 0.0 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `internal/configs/testdata/error-files/const-ephemeral-variable.tf` (HCL) | Magnitude: 0.0 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `.github/workflows/lock.yml` (YAML) | Magnitude: 15.4 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Calls & Signatures With Arguments (args: 6), Branches & Conditionals (branch: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `internal/addrs/targetable.go` (GO) | Magnitude: 11.54 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 12), Public / Exported Surface (api: 10), Global State (globals: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6)
- `internal/backend/backend.go` (GO) | Magnitude: 22.46 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Public / Exported Surface (api: 5), Documentation Blocks (doc: 4)
- `internal/rpcapi/dynrpcserver/common.go` (GO) | Magnitude: 13.64 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Global State (globals: 2), Private Scope (private/static/_name) (encapsulation: 2), Tab Indentation (indent_tabs: 2)
- `internal/backend/pluggable/chunks/chunks.go` (GO) | Magnitude: 14.6 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Public / Exported Surface (api: 2), Global State (globals: 2), Bitwise Operations (bitwise_ops: 2), Tab Indentation (indent_tabs: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `internal/backend/backendrun/local_run.go` (GO) | Magnitude: 22.38 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 12), Public / Exported Surface (api: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Class / Struct Declarations (class_start: 2)
- `internal/stacks/stackruntime/internal/stackeval/diagnostics_test.go` (GO) | Magnitude: 5.48 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Pointers & Addressing (pointers: 4), Time & Date Logic (time_date_logic: 2)
- `internal/command/version_test.go` (GO) | Magnitude: 54.64 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 153), Test Assertions (test: 24), Branches & Conditionals (branch: 14), Error Exits (raise/throw/abort) (panics_and_aborts: 14)
- `internal/command/e2etest/provisioner_test.go` (GO) | Magnitude: 13.22 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 21), Test Assertions (test: 5), Branches & Conditionals (branch: 4), Error Exits (raise/throw/abort) (panics_and_aborts: 4)
- `.github/workflows/equivalence-test-manual-update.yml` (YAML) | Magnitude: 16.92 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Calls & Signatures With Arguments (args: 14), Documentation Blocks (doc: 5), Imports & Includes (import: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `internal/getproviders/multi_source.go` (GO) | Magnitude: 144.32 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 145), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Branches & Conditionals (branch: 41), Public / Exported Surface (api: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `internal/terraform/testdata/apply-ignore-changes-all/main.tf` (HCL) | Magnitude: 0.0 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Variable Declarations (core_var_decl: 2), snake_case Names (design_snake_case: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1)
- `internal/terraform/testdata/apply-ignore-changes-create/main.tf` (HCL) | Magnitude: 0.0 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Variable Declarations (core_var_decl: 2), snake_case Names (design_snake_case: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1)
- `internal/terraform/testdata/plan-taint-ignore-changes/main.tf` (HCL) | Magnitude: 0.0 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Variable Declarations (core_var_decl: 2), snake_case Names (design_snake_case: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `internal/tfdiags/diagnostics_test.go` (GO) | Magnitude: 221.42 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 702), Test Assertions (test: 55), State Mutation (state_mutation: 49), Variable Declarations (core_var_decl: 49)
- `internal/addrs/partial_expanded_test.go` (GO) | Magnitude: 76.8 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 369), Test Assertions (test: 24), Branches & Conditionals (branch: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 16)
- `internal/backend/remote-state/oss/client_test.go` (GO) | Magnitude: 138.08 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 266), Test Assertions (test: 41), Branches & Conditionals (branch: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 34)
- `internal/cloud/test_test.go` (GO) | Magnitude: 195.3 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 592), Test Assertions (test: 55), Mocks, Stubs & Skipped Tests (test_skip: 49), Branches & Conditionals (branch: 46)
- `internal/states/remote/state_test.go` (GO) | Magnitude: 156.14 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 611), Structural Keywords (return/def/void/export) (structural_boundaries: 137), Branches & Conditionals (branch: 38), Test Assertions (test: 35)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `internal/deprecation/deprecation.go` -> Churn: **100.0%** | Cog Load: 10.5373% | Debt: 90.9512%
- `internal/command/meta_backend.go` -> Churn: **92.5%** | Cog Load: 59.296% | Debt: 16.3427%
- `internal/lang/marks/marks.go` -> Churn: **83.64%** | Cog Load: 9.8908% | Debt: 73.6802%
- `internal/terraform/evaluate.go` -> Churn: **66.66%** | Cog Load: 60.4659% | Debt: 66.0107%
- `internal/terraform/node_resource_abstract_instance.go` -> Churn: **65.86%** | Cog Load: 54.2104% | Debt: 36.2824%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `internal/terraform/node_resource_abstract_instance.go` -> **Daniel Schmidt** (90.9% isolated ownership) | Magnitude: 1904.52
- `internal/terraform/context_validate_test.go` -> **Daniel Schmidt** (100.0% isolated ownership) | Magnitude: 960.54
- `internal/cloud/backend_apply_test.go` -> **Daniel Schmidt** (100.0% isolated ownership) | Magnitude: 886.6
- `internal/cloud/backend.go` -> **Daniel Banck** (100.0% isolated ownership) | Magnitude: 875.36
- `internal/grpcwrap/provider6.go` -> **Austin Valle** (100.0% isolated ownership) | Magnitude: 805.46

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `internal/terraform/config_graph_build.go` -> **Severity: 0.137** (Bridge: 0.0014 * Flux: 99.9665%)
- `internal/builtin/providers/terraform/data_source_state.go` -> **Severity: 0.122** (Bridge: 0.0012 * Flux: 99.9991%)
- `internal/terraform/context_walk.go` -> **Severity: 0.12** (Bridge: 0.0012 * Flux: 99.9345%)
- `internal/cloud/backend.go` -> **Severity: 0.101** (Bridge: 0.001 * Flux: 99.9962%)
- `internal/terraform/context_init.go` -> **Severity: 0.1** (Bridge: 0.001 * Flux: 99.6316%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `internal/tfdiags/diagnostics.go` -> **Severity: 6.669** (Embedded: 0.1168 * Error Risk: 57.109%)
- `internal/tfdiags/contextual.go` -> **Severity: 4.171** (Embedded: 0.0687 * Error Risk: 60.7469%)
- `internal/states/state.go` -> **Severity: 3.965** (Embedded: 0.0548 * Error Risk: 72.4063%)
- `internal/addrs/module.go` -> **Severity: 3.943** (Embedded: 0.0621 * Error Risk: 63.4599%)
- `internal/addrs/module_instance.go` -> **Severity: 3.838** (Embedded: 0.0618 * Error Risk: 62.1019%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `internal/tfdiags/rpc_friendly.go` -> **Severity: 973.7** (Blast Radius: 10.486 * Doc Risk: 92.8571%)
- `internal/tfdiags/contextual.go` -> **Severity: 636.54** (Blast Radius: 10.609 * Doc Risk: 60.0%)
- `internal/tfdiags/hcl.go` -> **Severity: 292.911** (Blast Radius: 4.281 * Doc Risk: 68.4211%)
- `internal/tfdiags/hcl_test.go` -> **Severity: 248.96** (Blast Radius: 3.112 * Doc Risk: 80.0%)
- `internal/tfdiags/diagnostic_extra_test.go` -> **Severity: 212.862** (Blast Radius: 2.306 * Doc Risk: 92.3077%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 84293 call pairs -- scoped 39.5%, unique 0.0%, ambiguous 17.4%, external 43.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| go | 84189 | 39.5% | 0.0% | 17.4% | 43.0% |
| shell | 104 | 18.3% | 0.0% | 0.0% | 81.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 3690 source files by call graph, 0 headers by include count, 824 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `internal/tfdiags/diagnostics.go` | 486 (+85 possible) | 1720 | 1606 |
| `internal/tfdiags/sourceless.go` | 206 | 337 | 377 |
| `internal/addrs/provider.go` | 169 (+9 possible) | 1111 | 1533 |
| `internal/backend/backendbase/sdklike.go` | 120 (+2 possible) | 308 | 470 |
| `internal/states/state.go` | 83 (+76 possible) | 473 | 70 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| github.com/zclconf/go-cty | 630 | 774 | 0 |
| github.com/hashicorp/hcl | 328 | 516 | 0 |
| github.com/google/go-cmp | 222 | 268 | 0 |
| github.com/hashicorp/cli | 76 | 76 | 0 |
| github.com/hashicorp/terraform-svchost | 65 | 100 | 0 |
| github.com/hashicorp/go-version | 59 | 59 | 0 |
| github.com/zclconf/go-cty-debug | 41 | 41 | 0 |
| github.com/davecgh/go-spew | 38 | 38 | 0 |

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
