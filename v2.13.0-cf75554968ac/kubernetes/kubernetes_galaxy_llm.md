# ARCHITECTURAL_BRIEF: kubernetes
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/kubernetes/kubernetes.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 19295 analyzed artifact(s), 2519271 LOC.
- **Load-bearing artifact:** `staging/src/k8s.io/apimachinery/pkg/apis/meta/v1/doc.go` -- 3517 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pkg/kubelet/kubelet.go` -- pulls in 122 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pkg/apis/core/validation/validation.go` at magnitude 10139.66 (structural weight, not risk).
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
| Total Artifacts | 28257 |
| Analyzed Artifacts (Scanned) | 19295 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 8962 |
| Total LOC | 2519271 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 68.3% |
| Dominant Lang | GO |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5167 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1192 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 4.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.3986 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 667 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| GO | 11830 | 2097468 | 61.3% |
| YAML | 5305 | 208586 | 27.5% |
| JSON | 754 | 172354 | 3.9% |
| PLAINTEXT | 658 | 50 | 3.4% |
| MARKDOWN | 297 | 0 | 1.5% |
| SHELL | 288 | 31278 | 1.5% |
| PROTO | 87 | 5720 | 0.5% |
| DOCKERFILE | 37 | 266 | 0.2% |
| MAKEFILE | 23 | 571 | 0.1% |
| PYTHON | 7 | 474 | 0.0% |
| POWERSHELL | 6 | 2500 | 0.0% |
| CSV | 2 | 3 | 0.0% |
| HTML | 1 | 1 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 19245 |
| unknown | unknown | 50 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 44%, Parameter Forwarders Files 11%, Large Core Modules (3) 9%, Large Core Modules (2) 7%, Large Core Modules 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 18336 | 95.0% |
| Unknown | 50 | 0.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 905 | 4.7% |
| Static: Minified & Vendor Opaque Mass | 4 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 8962*

**Composition by Extension & Reason:**
- `.go`: 4341x Excluded (ignored directory: vendor), 33x Excluded (Machine-Generated Source Code Signature: 23 LOC), 30x Excluded (ignored directory: third_party)
- `no_extension`: 1273x Unsupported Format (.undeterminable), 365x Excluded (ignored directory: vendor), 306x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.pb`: 553x Excluded (Binary Format Detected), 1x Excluded (ignored directory: vendor)
- `.yaml`: 24x Zero-Density Threshold (LOC: 72, Signals: 0), 20x Zero-Density Threshold (LOC: 53, Signals: 0), 20x Zero-Density Threshold (LOC: 97, Signals: 0)
- `.md`: 257x Excluded (ignored directory: vendor), 6x Excluded (ignored directory: docs), 2x Excluded (ignored directory: build)
- `.yml`: 65x Excluded (ignored directory: vendor), 1x Excluded (Saturation: Line 6 exceeds 500 chars)
- `.request`: 60x Unsupported Format (.request), 3x Excluded (Saturation: Line 4 exceeds 500 chars)
- `.response`: 58x Unsupported Format (.response), 3x Excluded (Saturation: Line 6 exceeds 500 chars), 2x Excluded (Saturation: Line 16 exceeds 500 chars)
- `.s`: 62x Excluded (ignored directory: vendor)
- `.json`: 4x Excluded (ignored directory: vendor), 2x Excluded (Massive Static Asset Blob: 2942 LOC), 2x Excluded (Massive Static Asset Blob: 8868 LOC)
- `.proto`: 35x Excluded (ignored directory: vendor), 3x Excluded (ignored directory: third_party), 1x Excluded (Machine-Generated Source Code Signature: 1418 LOC)
- `.sum`: 35x Unsupported Format (.sum), 2x Excluded (Unsupported Extension: '.sum')
- `.mod`: 36x Unsupported Format (.mod)
- `.sh`: 16x Excluded (ignored directory: vendor), 10x Excluded (ignored directory: build), 3x Excluded (ignored directory: third_party)
- `.edited`: 31x Unsupported Format (.edited)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 7.8 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 98.7 | 23.3 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 24.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 6.4 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 4.3 | 2.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 24.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 99.8 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 18.0 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.9 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 26.4 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.4 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 33800 | 4444 | 4 | `staging/src/k8s.io/apimachinery/pkg/util/strategicpatch/patch_test.go` |
| cleanup | 10706 | 1992 | 1 | `staging/src/k8s.io/apiserver/pkg/endpoints/apiserver_test.go` |
| guards | 77231 | 8185 | 11 | `cluster/gce/util.sh` |
| danger | 28530 | 3520 | 2 | `test/integration/apiserver/apiserver_test.go` |
| concurrency | 11979 | 1634 | 0 | `pkg/volume/testing/testing.go` |
| connectivity | 98724 | 10286 | 13 | `staging/src/k8s.io/api/core/v1/types.go` |
| io | 5054 | 1083 | 0 | `cluster/gce/gci/configure-helper.sh` |
| crypto | 0 | 0 | 0 | - |
| ipc | 769 | 289 | 0 | `cluster/log-dump/log-dump.sh` |
| time | 5435 | 991 | 0 | `pkg/printers/internalversion/printers_test.go` |
| serialization | 1229 | 522 | 0 | `staging/src/k8s.io/client-go/discovery/discovery_client_test.go` |
| regex | 1615 | 328 | 0 | `cluster/gce/gci/configure-helper.sh` |
| events | 2956 | 598 | 0 | `pkg/kubelet/kubelet.go` |
| tests | 66365 | 2928 | 6 | `pkg/apis/core/validation/validation_test.go` |
| docs | 72730 | 13872 | 8 | `staging/src/k8s.io/api/core/v1/types.go` |
| debt | 10227 | 2583 | 1 | `cluster/gce/util.sh` |
| mutation | 189050 | 8685 | 24 | `pkg/apis/core/validation/validation.go` |
| dead_code | 38610 | 8901 | 5 | `pkg/apis/core/validation/validation_test.go` |
| credential | 408 | 119 | 0 | `cmd/kubeadm/app/apis/bootstraptoken/v1/utils_test.go` |
| threat | 130 | 20 | 0 | `test/integration/controlplane/transformation/kmsv2_transformation_test.go` |
| ml_ai | 1549 | 487 | 0 | `pkg/controller/job/job_controller_test.go` |
| ui | 403 | 164 | 0 | `test/images/agnhost/webhook/main.go` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `cluster/gce/gci/configure-helper.sh` (Hits: 205)
- `cluster/gce/util.sh` (Hits: 190)
- `pkg/volume/util/subpath/subpath_linux_test.go` (Hits: 95)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **doc.go** (`staging/src/k8s.io/apimachinery/pkg/apis/meta/v1/doc.go`) — 3517 inbound connections
2. **doc.go** (`staging/src/k8s.io/api/core/v1/doc.go`) — 2394 inbound connections
3. **doc.go** (`staging/src/k8s.io/apimachinery/pkg/runtime/doc.go`) — 2259 inbound connections
4. **generated.pb.go** (`staging/src/k8s.io/apimachinery/pkg/runtime/schema/generated.pb.go`) — 1412 inbound connections
5. **doc.go** (`staging/src/k8s.io/apimachinery/pkg/types/doc.go`) — 1136 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **kubelet.go** (`pkg/kubelet/kubelet.go`) — 122 outbound dependencies
2. **clientset_generated.go** (`staging/src/k8s.io/client-go/kubernetes/fake/clientset_generated.go`) — 114 outbound dependencies
3. **server.go** (`cmd/kubelet/app/server.go`) — 104 outbound dependencies
4. **kubelet_test.go** (`pkg/kubelet/kubelet_test.go`) — 102 outbound dependencies
5. **instance.go** (`pkg/controlplane/instance.go`) — 85 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `Validate_UpdateTestStruct` **(Many-Argument Workhorses)** (@ `staging/src/k8s.io/code-generator/cmd/validation-gen/output_tests/tags/update/zz_generated.validations.go`) -> Impact: **488.5** | LOC: 461
  * *Intent:* // Validate_UpdateTestStruct validates an instance of UpdateTestStruct according // to declarative validation rules in the API schema.
- `NewMainKubelet` **(Many-Argument Workhorses)** (@ `pkg/kubelet/kubelet.go`) -> Impact: **451.2** | LOC: 711
  * *Intent:* // NewMainKubelet instantiates a new Kubelet object along with all the required internal modules. // No initialization of Kubelet and its modules shou...
- `convertToAPIContainerStatuses` **(Many-Argument Workhorses)** (@ `pkg/kubelet/kubelet_pods.go`) -> Impact: **387.5** | LOC: 477
  * *Intent:* // convertToAPIContainerStatuses converts the given internal container // statuses into API container statuses.
- `ValidateCustomResourceDefinitionOpenAPISchema` **(Many-Argument Workhorses)** (@ `staging/src/k8s.io/apiextensions-apiserver/pkg/apis/apiextensions/validation/validation.go`) -> Impact: **353.3** | LOC: 292
  * *Intent:* // ValidateCustomResourceDefinitionOpenAPISchema statically validates
- `Validate_T1` **(Many-Argument Workhorses)** (@ `staging/src/k8s.io/code-generator/cmd/validation-gen/output_tests/cross_pkg/zz_generated.validations.go`) -> Impact: **334.5** | LOC: 321
  * *Intent:* // Validate_T1 validates an instance of T1 according // to declarative validation rules in the API schema.
- `RunTestList` **(Many-Argument Workhorses)** (@ `staging/src/k8s.io/apiserver/pkg/storage/testing/store_tests.go`) -> Impact: **332.8** | LOC: 1734
- `registerResourceHandlers` **(Many-Argument Workhorses)** (@ `staging/src/k8s.io/apiserver/pkg/endpoints/installer.go`) -> Impact: **328.2** | LOC: 844
- `ValidatePersistentVolumeSpec` **(Many-Argument Workhorses)** (@ `pkg/apis/core/validation/validation.go`) -> Impact: **284.2** | LOC: 296
- `TestKubelet_HandlePodCleanups` **(Many-Argument Workhorses)** (@ `pkg/kubelet/kubelet_pods_test.go`) -> Impact: **276.5** | LOC: 1203
- `ValidateKubeletConfiguration` **(Many-Argument Workhorses)** (@ `pkg/kubelet/apis/config/validation/validation.go`) -> Impact: **272.3** | LOC: 353
  * *Intent:* // ValidateKubeletConfiguration validates `kc` and returns an error if it is invalid

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `cmd/kubeadm/app/util/pkiutil/testing/testdata` | 26 | 125000.0 | 0.0% | 0.0% |
| `staging/src/k8s.io/apiserver/plugin/pkg/authenticator/token/oidc/testdata` | 7 | 30000.01 | 0.87% | 0.0% |
| `staging/src/k8s.io/kube-aggregator/pkg/apiserver/testdata` | 11 | 20000.06 | 0.0% | 0.0% |
| `pkg/apis/core/validation` | 8 | 15039.96 | 22.14% | 25.12% |
| `pkg/kubelet` | 46 | 11026.02 | 15.42% | 46.13% |
| `pkg/kubelet/client/testdata` | 4 | 10000.0 | 0.0% | 0.0% |
| `pkg/kubelet/certificate/bootstrap/testdata` | 3 | 10000.0 | 0.0% | 0.0% |
| `test/e2e_node` | 95 | 9085.88 | 6.68% | 0.0% |
| `staging/src/k8s.io/client-go/applyconfigurations/core/v1` | 208 | 7912.74 | 6.7% | 96.85% |
| `pkg/kubelet/kuberuntime` | 42 | 6623.14 | 15.75% | 49.82% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `hack/golangci.yaml.in` -> **100.0%** Exposure
- `cluster/skeleton/util.sh` -> **100.0%** Exposure
- `hack/benchmark-go.sh` -> **100.0%** Exposure
- `hack/build-cross.sh` -> **100.0%** Exposure
- `hack/build-go.sh` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `cluster/gce/config-common.sh` -> **100.0%** Exposure
- `cluster/gce/config-default.sh` -> **100.0%** Exposure
- `cluster/gce/config-test.sh` -> **100.0%** Exposure
- `cluster/gce/gci/configure-kubeapiserver.sh` -> **100.0%** Exposure
- `cluster/gce/gci/master-helper.sh` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pkg/apis/core/validation/validation_test.go` -> **144** Orphaned Functions | **0** Duplicates
- `pkg/controller/podautoscaler/horizontal_test.go` -> **97** Orphaned Functions | **0** Duplicates
- `pkg/printers/internalversion/printers_test.go` -> **83** Orphaned Functions | **0** Duplicates
- `pkg/scheduler/testing/wrappers.go` -> **81** Orphaned Functions | **0** Duplicates
- `staging/src/k8s.io/apiserver/pkg/endpoints/apiserver_test.go` -> **77** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `staging/src/k8s.io/apiserver/pkg/server/options/encryptionconfig/testdata/valid-configs/aes/aes-cbc-multiple-keys-reversed.json` -> **100.0%** Exposure
- `staging/src/k8s.io/apiserver/pkg/server/options/encryptionconfig/testdata/valid-configs/aes/aes-cbc-multiple-keys.json` -> **100.0%** Exposure
- `staging/src/k8s.io/apiserver/pkg/server/options/encryptionconfig/testdata/valid-configs/aes/aes-cbc-multiple-providers-reversed.json` -> **100.0%** Exposure
- `staging/src/k8s.io/apiserver/pkg/server/options/encryptionconfig/testdata/valid-configs/aes/aes-cbc-multiple-providers.json` -> **100.0%** Exposure
- `cmd/kubeadm/app/apis/bootstraptoken/v1/utils_test.go` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `27` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `83607` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pkg/apis/core/validation/validation.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.609)
- **Top Global Matches:** file_cluster_4: 6.609, file_cluster_6: 9.192, file_cluster_15: 13.328
- **Magnitude:** 10139.66 | **LOC:** 9661 | **CtrlFlow:** 29.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **56** in-repo importer(s); it depends on **48**; blast radius 0.172; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.2%), Complexity Load (formerly Cognitive Load) (55.9%)
- **Documentation Coverage:** 41.8367% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ValidatePersistentVolumeSpec` **(Many-Argument Workhorses)** (Impact: 284.2)
  * `validateVolumeSource` **(Many-Argument Workhorses)** (Impact: 253.2)
  * `validateProjectionSources` **(Many-Argument Workhorses)** (Impact: 149.1)
  * `validateService` **(Many-Argument Workhorses)** (Impact: 110.9)
    * *Intent:* // ValidateService tests if required fields/annotations of a Service are valid.
  * `validateISCSIPersistentVolumeSource` **(Many-Argument Workhorses)** (Impact: 76.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 1374 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 4287
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1942`, Structural Keywords (return/def/void/export) `structural_boundaries: 936`, Calls & Signatures With Arguments `args: 347`, Function Declarations `func_start: 347`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 1539`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 24`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 39`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 201`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 208`, Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.172
  * `Betweenness (structural):` 7e-05 | `Closeness (structural):` 0.011443
  * `Imports (Out-Degree: 46):` context, json, fmt, v1, equality, operation, resource, validate...
  * `Imported By (In-Degree: 56):` (Excluded from Brief to save tokens)

### `cmd/kube-apiserver/app/testing/testdata/127.0.0.1_10.0.0.1_kubernetes.default.svc-kubernetes.default-kubernetes-localhost.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/1.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/10.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/11.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/12.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/13.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/14.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/15.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/16.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/17.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/18.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/19.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/2.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/20.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/21.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/22.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/23.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/24.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/25.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/3.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/4.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/5.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/6.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cmd/kubeadm/app/util/pkiutil/testing/testdata/7.rsa.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `pkg/controller/certificates/clustertrustbundlepublisher/publisher.go` (GO) | Magnitude: 93.08 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 221), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Pointers & Addressing (pointers: 23), Private Scope (private/static/_name) (encapsulation: 22)
- `pkg/scheduler/framework/runtime/registry.go` (GO) | Magnitude: 43.8 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 11), Public / Exported Surface (api: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `test/e2e_node/security_context_test.go` (GO) | Magnitude: 32.9 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 290), Closures & Lambdas (closures: 25), Branches & Conditionals (branch: 20), Defensive Checks (assert/try/guards) (safety: 9)
- `staging/src/k8s.io/apimachinery/pkg/apis/meta/v1/validation/validation_test.go` (GO) | Magnitude: 164.58 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 529), Branches & Conditionals (branch: 51), Test Assertions (test: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 45)
- `staging/src/k8s.io/component-base/metrics/opts.go` (GO) | Magnitude: 153.24 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 201), Public / Exported Surface (api: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Documentation Blocks (doc: 26)
- `test/integration/dra/resourceslicecontroller.go` (GO) | Magnitude: 23.74 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 10), State Mutation (state_mutation: 7), Closures & Lambdas (closures: 4)
- `staging/src/k8s.io/apimachinery/pkg/runtime/serializer/cbor/internal/modes/diagnostic.go` (GO) | Magnitude: 16.34 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Branches & Conditionals (branch: 1), Defensive Checks (assert/try/guards) (safety: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `staging/src/k8s.io/cli-runtime/pkg/genericclioptions/builder_flags_fake.go` (GO) | Magnitude: 19.68 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Public / Exported Surface (api: 7), Pointers & Addressing (pointers: 6)
- `staging/src/k8s.io/code-generator/cmd/validation-gen/validators/testing.go` (GO) | Magnitude: 96.48 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 109), Branches & Conditionals (branch: 22), State Mutation (state_mutation: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 18)
- `pkg/registry/resource/resourceclaimtemplate/strategy.go` (GO) | Magnitude: 44.12 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Calls & Signatures With Arguments (args: 14), Function Declarations (func_start: 14)
- `staging/src/k8s.io/client-go/applyconfigurations/core/v1/scaleiopersistentvolumesource.go` (GO) | Magnitude: 50.22 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 42), Tab Indentation (indent_tabs: 31), Public / Exported Surface (api: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 14)
- `staging/src/k8s.io/client-go/applyconfigurations/core/v1/scaleiovolumesource.go` (GO) | Magnitude: 50.22 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 42), Tab Indentation (indent_tabs: 31), Public / Exported Surface (api: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `pkg/controller/garbagecollector/operations.go` (GO) | Magnitude: 79.68 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 99), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Branches & Conditionals (branch: 18), Pointers & Addressing (pointers: 9)
- `test/e2e/storage/pvc_storageclass.go` (GO) | Magnitude: 25.2 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 97), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Branches & Conditionals (branch: 7), Closures & Lambdas (closures: 7)
- `test/e2e/apimachinery/generated_clientset.go` (GO) | Magnitude: 92.24 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 222), Branches & Conditionals (branch: 22), State Mutation (state_mutation: 16), Variable Declarations (core_var_decl: 14)
- `cluster/gce/config-common.sh` (SHELL) | Magnitude: 108.08 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 96), Space Indentation (indent_spaces: 63), Variable Declarations (core_var_decl: 46), UPPER_CASE Names (design_upper_case: 27)
- `test/e2e/node/taints.go` (GO) | Magnitude: 159.9 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 358), Branches & Conditionals (branch: 39), State Mutation (state_mutation: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 27)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `pkg/proxy/nftables/cleanup.go` (GO) | Magnitude: 15.58 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Branches & Conditionals (branch: 3), Defensive Checks (assert/try/guards) (safety: 2)
- `pkg/kubelet/eviction/defaults_linux.go` (GO) | Magnitude: 15.16 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Public / Exported Surface (api: 1), Documentation Blocks (doc: 1)
- `staging/src/k8s.io/code-generator/cmd/validation-gen/output_tests/slices/multiple_validations/zz_generated.validations.go` (GO) | Magnitude: 1.55 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 12), State Mutation (state_mutation: 7), Pointers & Addressing (pointers: 7)
- `test/e2e/framework/internal/unittests/bugs/bugs_test.go` (GO) | Magnitude: 3.48 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 14), Test Assertions (test: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 1)
- `test/integration/apiserver/anonymous/anonymous_test.go` (GO) | Magnitude: 44.38 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 160), Test Assertions (test: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 14), State Mutation (state_mutation: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `staging/src/k8s.io/client-go/transport/cache_go118.go` (GO) | Magnitude: 2.32 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Generics & Type Parameters (generics: 3), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `pkg/registry/core/rest/storage_core_test.go` (GO) | Magnitude: 17.64 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 5), Function Declarations (func_start: 5)
- `staging/src/k8s.io/kubectl/pkg/cmd/clusterinfo/clusterinfo_dump_test.go` (GO) | Magnitude: 17.3 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 53), Test Assertions (test: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Branches & Conditionals (branch: 6)
- `pkg/registry/admissionregistration/mutatingadmissionpolicybinding/strategy.go` (GO) | Magnitude: 53.46 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Public / Exported Surface (api: 12), Documentation Blocks (doc: 12)
- `pkg/registry/flowcontrol/flowschema/storage/storage.go` (GO) | Magnitude: 36.2 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Pointers & Addressing (pointers: 18), Public / Exported Surface (api: 12)
- `pkg/registry/flowcontrol/prioritylevelconfiguration/storage/storage.go` (GO) | Magnitude: 36.2 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Pointers & Addressing (pointers: 18), Public / Exported Surface (api: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `pkg/probe/probe.go` (GO) | Magnitude: 19.16 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Public / Exported Surface (api: 5), Global State (globals: 4), Tab Indentation (indent_tabs: 4), Variable Declarations (core_var_decl: 4)
- `staging/src/k8s.io/apiextensions-apiserver/pkg/features/kube_features.go` (GO) | Magnitude: 4.7 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 21), Global State (globals: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 3)
- `test/e2e/storage/framework/testdriver.go` (GO) | Magnitude: 87.76 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 87), Public / Exported Surface (api: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Global State (globals: 24)
- `staging/src/k8s.io/apimachinery/pkg/api/meta/interfaces.go` (GO) | Magnitude: 31.22 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Public / Exported Surface (api: 15), Documentation Blocks (doc: 7)
- `staging/src/k8s.io/kubectl/pkg/scheme/install.go` (GO) | Magnitude: 2.7 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `pkg/kubelet/cadvisor/cadvisor_linux_test.go` (GO) | Magnitude: 11.64 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 55), Test Assertions (test: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Branches & Conditionals (branch: 2)
- `test/e2e/storage/constants.go` (GO) | Magnitude: 15.12 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), State Mutation (state_mutation: 2), Global State (globals: 2), Tab Indentation (indent_tabs: 2)
- `cmd/kubeadm/app/util/etcd/etcddata.go` (GO) | Magnitude: 4.32 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Branches & Conditionals (branch: 1), Calls & Signatures With Arguments (args: 1)
- `pkg/apis/apiserverinternal/install/roundtrip_test.go` (GO) | Magnitude: 2.8 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `pkg/apis/apps/types.go` (GO) | Magnitude: 198.12 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Public / Exported Surface (api: 178), Tab Indentation (indent_tabs: 162), Structural Keywords (return/def/void/export) (structural_boundaries: 76), Documentation Blocks (doc: 43)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `staging/src/k8s.io/apiserver/pkg/storage/testing/watcher_tests.go` (GO) | Magnitude: 716.42 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1463), Branches & Conditionals (branch: 134), Test Assertions (test: 118), Pointers & Addressing (pointers: 92)
- `pkg/volume/iscsi/iscsi_test.go` (GO) | Magnitude: 171.0 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 443), Test Assertions (test: 53), Branches & Conditionals (branch: 51), Pointers & Addressing (pointers: 48)
- `pkg/controller/daemon/daemon_controller_test.go` (GO) | Magnitude: 2036.02 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 3064), Branches & Conditionals (branch: 411), State Mutation (state_mutation: 388), Test Assertions (test: 344)
- `test/e2e/e2e.go` (GO) | Magnitude: 134.56 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 240), Branches & Conditionals (branch: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 32), State Mutation (state_mutation: 18)
- `staging/src/k8s.io/client-go/tools/clientcmd/api/zz_generated.deepcopy.go` (GO) | Magnitude: 12.2 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 257), Pointers & Addressing (pointers: 95), Branches & Conditionals (branch: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 54)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `staging/src/k8s.io/apiserver/pkg/endpoints/filters/authentication_test.go` (GO) | Magnitude: 166.22 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 647), Branches & Conditionals (branch: 43), Test Assertions (test: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 37)
- `staging/src/k8s.io/kubectl/pkg/cmd/rollout/rollout_history_test.go` (GO) | Magnitude: 177.14 | Delta: **0.144** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 341), Structural Keywords (return/def/void/export) (structural_boundaries: 59), Branches & Conditionals (branch: 42), Space Indentation (indent_spaces: 38)
- `staging/src/k8s.io/code-generator/cmd/validation-gen/output_tests/ratcheting/default_behavior/zz_generated.validations.go` (GO) | Magnitude: 25.61 | Delta: **0.153** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 292), Structural Keywords (return/def/void/export) (structural_boundaries: 111), Pointers & Addressing (pointers: 108), Short-Circuit Boolean Operators (short_circuit: 76)
- `staging/src/k8s.io/kubectl/pkg/cmd/portforward/portforward_test.go` (GO) | Magnitude: 173.96 | Delta: **0.161** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 972), Branches & Conditionals (branch: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Explicit Casts & Conversions (explicit_casts: 30)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `cmd/kubeadm/app/cmd/upgrade/plan.go` (GO) | Magnitude: 183.56 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 253), Structural Keywords (return/def/void/export) (structural_boundaries: 58), Branches & Conditionals (branch: 45), Variable Declarations (core_var_decl: 40)
- `hack/verify-gofmt.sh` (SHELL) | Magnitude: 12.56 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Defensive Checks (assert/try/guards) (safety: 3), Print / Console Output (debug_prints: 3)
- `pkg/registry/rbac/rolebinding/strategy.go` (GO) | Magnitude: 29.58 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 27), Documentation Blocks (doc: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Public / Exported Surface (api: 11)
- `pkg/registry/rbac/role/strategy.go` (GO) | Magnitude: 29.38 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 27), Documentation Blocks (doc: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Public / Exported Surface (api: 11)
- `test/kubemark/start-kubemark.sh` (SHELL) | Magnitude: 141.22 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 135), Structural Keywords (return/def/void/export) (structural_boundaries: 69), State Mutation (state_mutation: 51), Variable Declarations (core_var_decl: 51)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `staging/src/k8s.io/component-helpers/node/topology/helpers.go` (GO) | Magnitude: 17.34 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Branches & Conditionals (branch: 4), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 2)
- `staging/src/k8s.io/apimachinery/pkg/runtime/serializer/codec_test.go` (GO) | Magnitude: 145.5 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 267), Test Assertions (test: 47), Branches & Conditionals (branch: 43), Pointers & Addressing (pointers: 36)
- `pkg/controller/endpointslicemirroring/endpointslicemirroring_controller_test.go` (GO) | Magnitude: 95.5 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 414), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Pointers & Addressing (pointers: 30), Branches & Conditionals (branch: 20)
- `pkg/scheduler/apis/config/v1/conversion.go` (GO) | Magnitude: 40.5 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Branches & Conditionals (branch: 12), Calls & Signatures With Arguments (args: 5)
- `pkg/probe/grpc/grpc.go` (GO) | Magnitude: 36.74 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Branches & Conditionals (branch: 11), File & Network I/O (io: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `hack/golangci.yaml` -> Churn: **100.0%** | Cog Load: 4.2756% | Debt: 52.4981%
- `hack/golangci-hints.yaml` -> Churn: **97.05%** | Cog Load: 4.1601% | Debt: 65.0224%
- `staging/src/k8s.io/client-go/tools/cache/the_real_fifo.go` -> Churn: **63.69%** | Cog Load: 28.733% | Debt: 85.237%
- `pkg/kubelet/cm/dra/manager.go` -> Churn: **62.85%** | Cog Load: 34.6037% | Debt: 56.9973%
- `staging/src/k8s.io/dynamic-resource-allocation/structured/internal/incubating/allocator_incubating.go` -> Churn: **55.76%** | Cog Load: 59.0931% | Debt: 13.8067%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `pkg/printers/internalversion/printers.go` -> **Maciej Szulik** (100.0% isolated ownership) | Magnitude: 2282.7
- `pkg/controller/daemon/daemon_controller_test.go` -> **Michael Aspinwall** (100.0% isolated ownership) | Magnitude: 2036.02
- `cluster/gce/gci/configure-helper.sh` -> **Jordan Liggitt** (100.0% isolated ownership) | Magnitude: 1653.14
- `staging/src/k8s.io/apiserver/pkg/storage/cacher/cacher_whitebox_test.go` -> **Marek Siarkowicz** (100.0% isolated ownership) | Magnitude: 1564.1
- `pkg/proxy/iptables/proxier_test.go` -> **Patrick Ohly** (100.0% isolated ownership) | Magnitude: 1552.24

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `staging/src/k8s.io/client-go/kubernetes/clientset.go` -> **Severity: 0.06** (Bridge: 0.0006 * Flux: 99.9988%)
- `staging/src/k8s.io/client-go/informers/factory.go` -> **Severity: 0.054** (Bridge: 0.0006 * Flux: 97.7109%)
- `staging/src/k8s.io/apiserver/pkg/server/config.go` -> **Severity: 0.039** (Bridge: 0.0004 * Flux: 99.9617%)
- `pkg/controlplane/instance.go` -> **Severity: 0.025** (Bridge: 0.0003 * Flux: 86.8266%)
- `cmd/kube-apiserver/app/config.go` -> **Severity: 0.023** (Bridge: 0.0003 * Flux: 93.0862%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `staging/src/k8s.io/apimachinery/pkg/util/validation/field/error_matcher.go` -> **Severity: 6.385** (Embedded: 0.115 * Error Risk: 55.5282%)
- `staging/src/k8s.io/apimachinery/pkg/util/runtime/runtime.go` -> **Severity: 6.062** (Embedded: 0.1137 * Error Risk: 53.3284%)
- `staging/src/k8s.io/apimachinery/pkg/util/validation/field/errors.go` -> **Severity: 6.013** (Embedded: 0.0976 * Error Risk: 61.6122%)
- `staging/src/k8s.io/apimachinery/pkg/runtime/schema/group_version.go` -> **Severity: 5.738** (Embedded: 0.1109 * Error Risk: 51.7585%)
- `staging/src/k8s.io/apimachinery/pkg/util/sets/set.go` -> **Severity: 5.677** (Embedded: 0.1025 * Error Risk: 55.3982%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `staging/src/k8s.io/apimachinery/pkg/util/validation/field/error_matcher_test.go` -> **Severity: 489.6** (Blast Radius: 4.896 * Doc Risk: 100.0%)
- `staging/src/k8s.io/apimachinery/pkg/runtime/schema/group_version.go` -> **Severity: 179.312** (Blast Radius: 4.069 * Doc Risk: 44.0678%)
- `hack/lib/init.sh` -> **Severity: 171.2** (Blast Radius: 1.712 * Doc Risk: 100.0%)
- `staging/src/k8s.io/code-generator/kube_codegen.sh` -> **Severity: 155.5** (Blast Radius: 3.11 * Doc Risk: 50.0%)
- `staging/src/k8s.io/component-base/featuregate/feature_gate.go` -> **Severity: 149.012** (Blast Radius: 3.271 * Doc Risk: 45.5556%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 2678 literal sites + 20 sites through wrappers = 2698
- **`panics_and_aborts`:** 20194 literal sites + 30 sites through wrappers = 20224

- `skipInternalf` (function, panics_and_aborts, primitive): 23 call sites in 1 files -- `test/e2e/framework/skipper/skipper.go`
- `printSuccess` (function, debug_prints, primitive): 10 call sites in 1 files -- `test/e2e_node/environment/conformance.go`
- `printError` (function, debug_prints, primitive): 7 call sites in 1 files -- `test/e2e_node/environment/conformance.go`
- `Failf` (function, panics_and_aborts, primitive): 4 call sites in 2 files -- `test/e2e/framework/log.go`
- `error` (function, debug_prints, primitive): 3 call sites in 3 files -- `cluster/addons/addon-manager/kube-addons-test.sh`
- `generatePanicFunc` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `pkg/util/goroutinemap/goroutinemap_test.go`
- `startHTTPServer` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `test/images/agnhost/guestbook/guestbook.go`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 333153 call pairs -- scoped 45.4%, unique 0.1%, ambiguous 21.3%, external 33.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| go | 328072 | 45.8% | 0.0% | 21.6% | 32.6% |
| shell | 4340 | 19.5% | 6.2% | 1.2% | 73.1% |
| powershell | 546 | 12.1% | 14.5% | 0.7% | 72.7% |
| python | 195 | 11.3% | 0.0% | 0.0% | 88.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 10222 source files by call graph, 0 headers by include count, 9073 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `staging/src/k8s.io/apiserver/pkg/storage/etcd3/logger.go` | 585 (+324 possible) | 1616 | 1615 |
| `pkg/kubelet/images/pullmanager/locks.go` | 571 | 2050 | 3753 |
| `staging/src/k8s.io/apimachinery/pkg/runtime/scheme.go` | 495 (+160 possible) | 607 | 516 |
| `staging/src/k8s.io/apimachinery/pkg/util/wait/poll.go` | 392 | 809 | 971 |
| `staging/src/k8s.io/apimachinery/pkg/runtime/serializer/codec_factory.go` | 342 (+2 possible) | 617 | 761 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| github.com/google/go-cmp | 497 | 567 | 0 |
| github.com/spf13/cobra | 232 | 232 | 0 |
| github.com/spf13/pflag | 195 | 195 | 0 |
| sigs.k8s.io/structured-merge-diff | 114 | 131 | 0 |
| sigs.k8s.io/yaml | 86 | 86 | 0 |
| sigs.k8s.io/randfill | 79 | 79 | 0 |
| k8s.io/mount-utils | 74 | 74 | 0 |
| go.opentelemetry.io/otel | 55 | 97 | 0 |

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
