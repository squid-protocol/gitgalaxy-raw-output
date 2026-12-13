# ARCHITECTURAL_BRIEF: moby
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/moby/moby` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2933 analyzed artifact(s), 283563 LOC.
- **Load-bearing artifact:** `client/client.go` -- 276 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `daemon/daemon.go` -- pulls in 78 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `client/testdata/key.pem` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 12450 |
| Analyzed Artifacts (Scanned) | 2933 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 9517 |
| Total LOC | 283563 |
| Volatility Index | 0.003 |
| % Scanned of codebase = | 23.6% |
| Dominant Lang | GO |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6216 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.091 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 7.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.6977 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 229 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| GO | 2077 | 273709 | 70.8% |
| PLAINTEXT | 665 | 10 | 22.7% |
| MARKDOWN | 64 | 0 | 2.2% |
| SHELL | 47 | 3041 | 1.6% |
| YAML | 27 | 2899 | 0.9% |
| DOCKERFILE | 14 | 846 | 0.5% |
| JSON | 13 | 1129 | 0.4% |
| C | 8 | 179 | 0.3% |
| PROTO | 6 | 177 | 0.2% |
| MAKEFILE | 3 | 283 | 0.1% |
| XML | 3 | 3 | 0.1% |
| LUA | 2 | 530 | 0.1% |
| ASSEMBLY | 1 | 7 | 0.0% |
| PYTHON | 1 | 163 | 0.0% |
| HCL | 1 | 158 | 0.0% |
| POWERSHELL | 1 | 429 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 2923 |
| unknown | unknown | 10 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 31%, Large Core Modules (2) 18%, Large Core Modules (3) 11%, State Mutators Files 9%, Large Core Modules 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 2201 | 75.0% |
| Unknown | 10 | 0.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 719 | 24.5% |
| Static: Minified & Vendor Opaque Mass | 3 | 0.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 9517*

**Composition by Extension & Reason:**
- `.go`: 7855x Excluded (ignored directory: vendor), 14x Excluded (ignored directory: build), 5x Excluded (Machine-Generated Source Code Signature: 17 LOC)
- `no_extension`: 541x Excluded (ignored directory: vendor), 27x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.md`: 385x Excluded (ignored directory: vendor), 12x Excluded (ignored directory: docs), 2x Excluded (Machine-Generated Source Code Signature: 148 LOC)
- `.yml`: 95x Excluded (ignored directory: vendor), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Zero-Density Threshold (LOC: 152, Signals: 0)
- `.proto`: 92x Excluded (ignored directory: vendor)
- `.s`: 84x Excluded (ignored directory: vendor)
- `.yaml`: 23x Excluded (ignored directory: vendor), 2x Excluded (Massive Static Asset Blob: 13886 LOC), 1x Excluded (Massive Static Asset Blob: 7745 LOC)
- `.json`: 43x Excluded (ignored directory: vendor), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Static Asset Blob without Intent: 1593 LOC)
- `.txt`: 42x Excluded (ignored directory: vendor)
- `.sh`: 23x Excluded (ignored directory: vendor), 1x Excluded (Machine-Generated Source Code Signature: 18 LOC)
- `.png`: 19x Excluded (Explicitly Denied Extension: '.png')
- `.toml`: 14x Excluded (ignored directory: vendor), 3x Excluded (Unsupported Extension: '.toml')
- `.sum`: 7x Excluded (ignored directory: vendor), 4x Excluded (Unsupported Extension: '.sum')
- `.pem`: 9x Excluded (Unsupported Extension: '.pem')
- `.tar`: 8x Excluded (Explicitly Denied Extension: '.tar')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.7 | 15.9 | 8.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 92.3 | 36.9 | 48.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 54.9 | 45.2 | 37.8 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 11.7 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 5.7 | 3.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 7.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 50.2 | 50.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 32.1 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 4.1 | 0.4 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 4.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 46.6 | 47.8 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 86.7 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 4792 | 975 | 4 | `daemon/logger/awslogs/cloudwatchlogs_test.go` |
| cleanup | 4262 | 816 | 4 | `integration/networking/bridge_linux_test.go` |
| guards | 16244 | 1701 | 15 | `daemon/libnetwork/drivers/bridge/bridge_linux.go` |
| danger | 6281 | 831 | 5 | `daemon/libnetwork/ipams/defaultipam/allocator_test.go` |
| concurrency | 3418 | 444 | 2 | `daemon/libnetwork/network.go` |
| connectivity | 14104 | 1824 | 12 | `integration-cli/docker_cli_build_test.go` |
| io | 1915 | 478 | 2 | `Dockerfile` |
| crypto | 1 | 1 | 0 | `daemon/libnetwork/cmd/ssd/ssd.py` |
| ipc | 541 | 167 | 0 | `daemon/logger/loggerutils/file_windows.go` |
| time | 607 | 167 | 0 | `daemon/logger/splunk/splunk_test.go` |
| serialization | 496 | 176 | 0 | `contrib/download-frozen-image-v2.sh` |
| regex | 268 | 79 | 0 | `integration-cli/docker_cli_by_digest_test.go` |
| events | 629 | 130 | 0 | `daemon/libnetwork/networkdb/networkdbdiagnostic.go` |
| tests | 21286 | 774 | 18 | `integration-cli/docker_cli_build_test.go` |
| docs | 6974 | 1423 | 6 | `integration-cli/docker_cli_build_test.go` |
| debt | 2708 | 628 | 2 | `contrib/check-config.sh` |
| mutation | 32002 | 1681 | 29 | `integration-cli/docker_cli_build_test.go` |
| dead_code | 8084 | 1862 | 7 | `integration-cli/docker_cli_build_test.go` |
| credential | 17 | 8 | 0 | `.github/workflows/.windows.yml` |
| threat | 39 | 4 | 0 | `daemon/libnetwork/resolver_test.go` |
| ml_ai | 156 | 61 | 0 | `contrib/download-frozen-image-v2.sh` |
| ui | 12 | 8 | 0 | `daemon/command/httphandler.go` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.5**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `Dockerfile` (Hits: 74)
- `integration-cli/docker_cli_cp_test.go` (Hits: 70)
- `integration-cli/docker_cli_daemon_test.go` (Hits: 43)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **client.go** (`client/client.go`) — 276 inbound connections
2. **container.go** (`api/types/container/container.go`) — 216 inbound connections
3. **doc.go** (`internal/testutil/doc.go`) — 133 inbound connections
4. **doc.go** (`errdefs/doc.go`) — 129 inbound connections
5. **helpers.go** (`internal/testutil/helpers.go`) — 127 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **daemon.go** (`daemon/daemon.go`) — 78 outbound dependencies
2. **daemon.go** (`daemon/command/daemon.go`) — 63 outbound dependencies
3. **controller.go** (`daemon/internal/builder-next/controller.go`) — 57 outbound dependencies
4. **Dockerfile** (`Dockerfile`) — 53 outbound dependencies
5. **worker.go** (`daemon/internal/builder-next/worker/worker.go`) — 51 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `NewDaemon` **(Many-Argument Workhorses)** (@ `daemon/daemon.go`) -> Impact: **285.1** | LOC: 559
  * *Intent:* // NewDaemon sets up everything for the daemon to be able to service // requests from the webserver.
- `createWindows` **(Many-Argument Workhorses)** (@ `daemon/internal/libcontainerd/local/local_windows.go`) -> Impact: **231.3** | LOC: 1057
- `restore` **(Many-Argument Workhorses)** (@ `daemon/daemon.go`) -> Impact: **193.8** | LOC: 437
- `verifyPlatformContainerResources` **(Many-Argument Workhorses)** (@ `daemon/daemon_unix.go`) -> Impact: **165.9** | LOC: 159
  * *Intent:* // verifyPlatformContainerResources performs platform-specific validation of the container's resource-configuration
- `postContainersCreate` **(Many-Argument Workhorses)** (@ `daemon/server/router/container/container_routes.go`) -> Impact: **157.5** | LOC: 243
- `withMounts` **(Many-Argument Workhorses)** (@ `daemon/oci_linux.go`) -> Impact: **144.8** | LOC: 213
  * *Intent:* // withMounts sets the container's mounts
- `NewNetwork` **(Many-Argument Workhorses)** (@ `daemon/libnetwork/controller.go`) -> Impact: **131.9** | LOC: 237
  * *Intent:* // NewNetwork creates a new network of the specified network type. The options // are network specific and modeled in a generic way.
- `Images` **(Many-Argument Workhorses)** (@ `daemon/images/image_list.go`) -> Impact: **127.5** | LOC: 229
  * *Intent:* // Images returns a filtered list of images.
- `registerMountPoints` **(Many-Argument Workhorses)** (@ `daemon/volumes.go`) -> Impact: **107.1** | LOC: 236
  * *Intent:* // registerMountPoints initializes the container mount points with the configured volumes and bind mounts. // It follows the next sequence to decide w...
- `containerStart` **(Many-Argument Workhorses)** (@ `daemon/start.go`) -> Impact: **104.8** | LOC: 191
  * *Intent:* // containerStart prepares the container to run by setting up everything the // container needs, such as storage and networking, as well as links // b...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `integration-cli/fixtures/https` | 7 | 35000.0 | 0.0% | 0.0% |
| `daemon` | 147 | 14861.12 | 20.6% | 54.64% |
| `integration-cli` | 99 | 13352.92 | 21.12% | 78.3% |
| `integration/testdata/https` | 2 | 10000.0 | 0.0% | 0.0% |
| `daemon/libnetwork` | 62 | 8119.18 | 17.82% | 70.01% |
| `client` | 235 | 6164.7 | 7.87% | 54.83% |
| `daemon/containerd` | 46 | 5407.7 | 18.94% | 50.95% |
| `client/testdata` | 1 | 5000.0 | 0.0% | 0.0% |
| `daemon/libnetwork/drivers/bridge` | 24 | 3459.9 | 18.12% | 69.06% |
| `daemon/builder/dockerfile` | 30 | 2630.6 | 15.98% | 64.23% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `api/pkg/authconfig/authconfig.go` -> **100.0%** Exposure
- `client/pkg/progress/progress.go` -> **100.0%** Exposure
- `daemon/builder/dockerfile/mockbackend_test.go` -> **100.0%** Exposure
- `daemon/cluster/executor/container/attachment.go` -> **100.0%** Exposure
- `daemon/command/daemon_windows.go` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `api/pkg/stdcopy/stdcopy.go` -> **100.0%** Exposure
- `client/internal/timestamp/timestamp.go` -> **100.0%** Exposure
- `daemon/cluster/convert/node.go` -> **100.0%** Exposure
- `daemon/cluster/convert/service.go` -> **100.0%** Exposure
- `daemon/cluster/convert/swarm.go` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `integration-cli/docker_cli_build_test.go` -> **183** Orphaned Functions | **0** Duplicates
- `integration-cli/docker_cli_run_test.go` -> **91** Orphaned Functions | **0** Duplicates
- `integration-cli/docker_cli_daemon_test.go` -> **78** Orphaned Functions | **0** Duplicates
- `integration-cli/docker_cli_run_unix_test.go` -> **73** Orphaned Functions | **0** Duplicates
- `integration-cli/docker_cli_network_unix_test.go` -> **67** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `daemon/logger/splunk/splunkhecmock_test.go` -> **86.7387%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `15` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `15690` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `client/testdata/key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.172
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration-cli/fixtures/https/ca.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.172
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration-cli/fixtures/https/client-cert.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.172
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration-cli/fixtures/https/client-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.172
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration-cli/fixtures/https/client-rogue-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.172
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration-cli/fixtures/https/server-cert.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.172
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration-cli/fixtures/https/server-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.172
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration-cli/fixtures/https/server-rogue-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.172
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration/testdata/https/client-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.172
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration/testdata/https/server-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.172
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration-cli/docker_cli_build_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.815)
- **Top Global Matches:** file_cluster_15: 7.815, file_cluster_2: 9.016, file_cluster_16: 9.071
- **Magnitude:** 1596.64 | **LOC:** 6246 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **32**; blast radius 0.172; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (95.7%), Mutation Surface (formerly State Flux) (49.6%), Guard Balance (formerly Safety Score) (48.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (40.9%)
- **Documentation Coverage:** 67.1088% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestBuildExposeMorePorts` **(I/O & Config Routines)** (Impact: 46.5)
  * `TestBuildWithInaccessibleFilesInContext` **(Defensive Guards)** (Impact: 22.6)
    * *Intent:* // Issue #5270 - ensure we throw a better error than "unexpected EOF" // when we can't access files ...
  * `TestBuildEnvironmentReplacementEnv` **(Compute Cores)** (Impact: 20.0)
  * `TestBuildAddBadLinks` **(Defensive Guards)** (Impact: 19.1)
  * `TestBuildLabelsOverride` **(I/O & Config Routines)** (Impact: 15.2)
    * *Intent:* // Test cases in #22036
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 104 instances
* *Async & Concurrency (weighted view):* 24
* *Manual Memory Allocation (weighted view):* 6
* *State Mutation (weighted view):* 363
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 229`, Structural Keywords (return/def/void/export) `structural_boundaries: 164`, Calls & Signatures With Arguments `args: 188`, Function Declarations `func_start: 246`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 155`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 183`
* *Architecture:* File & Network I/O `io: 34`, Public / Exported Surface `api: 252`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 74`, Test Assertions `test: 460`, Immutability (const/readonly/final) `immutability_locks: 109`, Resource Cleanup (close/free/dispose) `cleanup: 62`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.172
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` tar, bytes, context, json, errors, fmt, command, go-archive...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `daemon/libnetwork/network.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.914)
- **Top Global Matches:** file_cluster_4: 6.914, file_cluster_15: 8.557, file_cluster_11: 9.395
- **Magnitude:** 1424.24 | **LOC:** 2208 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **38** in-repo importer(s); it depends on **34**; blast radius 1.424; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.9%)
- **Documentation Coverage:** 52.8736% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ipamAllocateVersion` **(Many-Argument Workhorses)** (Impact: 77.1)
  * `UnmarshalJSON` **(Type Conversions)** (Impact: 58.5)
  * `delete` **(Many-Argument Workhorses)** (Impact: 45.9)
    * *Intent:* // This function gets called in 3 ways: // - Delete() -- (false, false) // remove if endpoint count ...
  * `createEndpoint` **(Many-Argument Workhorses)** (Impact: 40.0)
  * `ipamReleaseVersion` **(Defensive Guards)** (Impact: 28.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 171 instances
* *Manual Memory Allocation (weighted view):* 27
* *State Mutation (weighted view):* 573
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 294`, Structural Keywords (return/def/void/export) `structural_boundaries: 349`, Calls & Signatures With Arguments `args: 104`, Function Declarations `func_start: 104`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 231`, TODO / Stub Markers `planned_debt: 36`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 59`
* *Architecture:* Public / Exported Surface `api: 82`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 74`, Documentation Blocks `doc: 50`, Locks & Synchronization `sync_locks: 84`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.424
  * `Betweenness (structural):` 0.000504 | `Closeness (structural):` 0.026888
  * `Imports (Out-Degree: 31):` context, json, errors, fmt, errdefs, log, network, netiputil...
  * `Imported By (In-Degree: 38):` (Excluded from Brief to save tokens)

### `daemon/daemon_unix.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.261)
- **Top Global Matches:** file_cluster_4: 7.261, file_cluster_6: 7.386, file_cluster_15: 14.751
- **Magnitude:** 1231.88 | **LOC:** 1630 | **CtrlFlow:** 29.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **45**; blast radius 0.502; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (89.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.4%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `verifyPlatformContainerResources` **(Many-Argument Workhorses)** (Impact: 165.9)
    * *Intent:* // verifyPlatformContainerResources performs platform-specific validation of the container's resourc...
  * `verifyPlatformContainerSettings` **(Many-Argument Workhorses)** (Impact: 75.8)
    * *Intent:* // verifyPlatformContainerSettings performs platform-specific validation of the // hostconfig and co...
  * `selectBIP` **(Many-Argument Workhorses)** (Impact: 47.4)
    * *Intent:* // selectBIP searches the addresses from family on bridge bridgeName for: // - An address that encom...
  * `getDefaultBridgeIPAMConf` **(Many-Argument Workhorses)** (Impact: 45.6)
    * *Intent:* // "bip": "192.168.1.1/24", // "fixed-cidr": "192.168.1.0/25", // // - the bridge's address is "192....
  * `parseSecurityOpt` **(Many-Argument Workhorses)** (Impact: 34.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 131 instances
* *State Mutation (weighted view):* 409
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 278`, Structural Keywords (return/def/void/export) `structural_boundaries: 210`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 147`, TODO / Stub Markers `planned_debt: 15`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`, Documentation Blocks `doc: 26`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.502
  * `Betweenness (structural):` 0.001356 | `Closeness (structural):` 0.014954
  * `Imports (Out-Degree: 33):` bufio, context, fmt, v3, errdefs, log, blkiodev, container...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `daemon/libnetwork/drivers/bridge/bridge_linux.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.589)
- **Top Global Matches:** file_cluster_6: 6.589, file_cluster_4: 7.947, file_cluster_15: 15.515
- **Magnitude:** 1161.08 | **LOC:** 1905 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **28** in-repo importer(s); it depends on **38**; blast radius 0.932; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (58.6%), Guard Balance (formerly Safety Score) (53.5%)
- **Documentation Coverage:** 69.1176% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CreateEndpoint` **(Many-Argument Workhorses)** (Impact: 81.7)
  * `link` **(Many-Argument Workhorses)** (Impact: 56.0)
  * `createNetwork` **(Many-Argument Workhorses)** (Impact: 47.8)
  * `fromLabels` **(Defensive Guards)** (Impact: 45.6)
  * `ProgramExternalConnectivity` **(Many-Argument Workhorses)** (Impact: 43.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 98 instances
* *Manual Memory Allocation (weighted view):* 6
* *State Mutation (weighted view):* 301
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 287`, Structural Keywords (return/def/void/export) `structural_boundaries: 290`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 105`, TODO / Stub Markers `planned_debt: 18`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 59`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 100`, Documentation Blocks `doc: 21`, Locks & Synchronization `sync_locks: 64`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.932
  * `Betweenness (structural):` 0.000976 | `Closeness (structural):` 0.022018
  * `Imports (Out-Degree: 36):` context, fmt, log, netiputil, otelutil, stringid, datastore, driverapi...
  * `Imported By (In-Degree: 28):` (Excluded from Brief to save tokens)

### `daemon/daemon.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.754)
- **Top Global Matches:** file_cluster_4: 6.754, file_cluster_12: 9.201, file_cluster_15: 9.482
- **Magnitude:** 1143.32 | **LOC:** 1908 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **40** in-repo importer(s); it depends on **78**; blast radius 1.124; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (89.1%), Debt Markers (formerly Tech Debt) (80.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 6.8966% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `NewDaemon` **(Many-Argument Workhorses)** (Impact: 285.1)
    * *Intent:* // NewDaemon sets up everything for the daemon to be able to service // requests from the webserver.
  * `restore` **(Many-Argument Workhorses)** (Impact: 193.8)
  * `Shutdown` **(Compute Cores)** (Impact: 31.1)
    * *Intent:* // Shutdown stops the daemon.
  * `restartSwarmContainers` **(Defensive Guards)** (Impact: 19.3)
  * `networkOptions` **(Many-Argument Workhorses)** (Impact: 17.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 99 instances
* *Async & Concurrency (weighted view):* 55
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 309
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 260`, Structural Keywords (return/def/void/export) `structural_boundaries: 213`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 111`, TODO / Stub Markers `planned_debt: 23`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 42`, Async & Concurrency `concurrency: 20`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 94`, Documentation Blocks `doc: 44`, Locks & Synchronization `sync_locks: 26`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.124
  * `Betweenness (structural):` 0.003194 | `Closeness (structural):` 0.017808
  * `Imports (Out-Degree: 86):` context, sha256, binary, fmt, client, defaults, errdefs, log...
  * `Imported By (In-Degree: 40):` (Excluded from Brief to save tokens)

### `daemon/container_operations.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.508)
- **Top Global Matches:** file_cluster_6: 5.508, file_cluster_4: 10.422, file_cluster_8: 14.706
- **Magnitude:** 905.26 | **LOC:** 1147 | **CtrlFlow:** 28.4% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **31**; blast radius 0.28; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.9%), Complexity Load (formerly Cognitive Load) (56.5%)
- **Documentation Coverage:** 42.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `connectToNetwork` **(Many-Argument Workhorses)** (Impact: 82.8)
  * `buildSandboxOptions` **(Many-Argument Workhorses)** (Impact: 54.2)
  * `findAndAttachNetwork` **(Many-Argument Workhorses)** (Impact: 52.6)
  * `validateEndpointSettings` **(Many-Argument Workhorses)** (Impact: 40.6)
    * *Intent:* // validateEndpointSettings checks whether the given epConfig is valid. The nw parameter can be nil,...
  * `initializeNetworking` **(Many-Argument Workhorses)** (Impact: 37.8)
    * *Intent:* // initializeNetworking prepares network configuration for a new container. // If it creates a new l...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 92 instances
* *State Mutation (weighted view):* 287
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 205`, Structural Keywords (return/def/void/export) `structural_boundaries: 158`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`
* *Risk/State:* State Mutation `state_mutation: 103`, TODO / Stub Markers `planned_debt: 9`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`, Documentation Blocks `doc: 15`, Locks & Synchronization `sync_locks: 6`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.28
  * `Betweenness (structural):` 0.000176 | `Closeness (structural):` 0.013524
  * `Imports (Out-Degree: 34):` context, errors, fmt, errdefs, log, container, events, network...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `daemon/network.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.29)
- **Top Global Matches:** file_cluster_4: 5.29, file_cluster_15: 8.85, file_cluster_16: 10.071
- **Magnitude:** 877.72 | **LOC:** 1237 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **38**; blast radius 0.355; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (87.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.6%)
- **Documentation Coverage:** 17.3913% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createNetwork` **(Many-Argument Workhorses)** (Impact: 85.0)
  * `buildCreateEndpointOptions` **(Many-Argument Workhorses)** (Impact: 68.6)
    * *Intent:* // buildCreateEndpointOptions builds endpoint options from a given network.
  * `buildIPAMResources` **(Compute Cores)** (Impact: 31.7)
    * *Intent:* // buildIPAMResources constructs a [network.IPAM] from the network's // IPAM information for inclusi...
  * `buildPortsRelatedCreateEndpointOptions` **(Many-Argument Workhorses)** (Impact: 31.6)
    * *Intent:* // buildPortsRelatedCreateEndpointOptions returns the appropriate endpoint options to apply config r...
  * `buildEndpointInfo` **(Many-Argument Workhorses)** (Impact: 24.6)
    * *Intent:* // buildEndpointInfo sets endpoint-related fields on container.NetworkSettings based on the provided...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 96 instances
* *Async & Concurrency (weighted view):* 6
* *Manual Memory Allocation (weighted view):* 11
* *State Mutation (weighted view):* 294
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 199`, Structural Keywords (return/def/void/export) `structural_boundaries: 169`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 102`, TODO / Stub Markers `planned_debt: 15`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 35`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.355
  * `Betweenness (structural):` 0.000302 | `Closeness (structural):` 0.014096
  * `Imports (Out-Degree: 41):` context, errors, fmt, log, container, events, network, provider...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `integration-cli/docker_cli_daemon_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.624)
- **Top Global Matches:** file_cluster_15: 7.624, file_cluster_12: 8.203, file_cluster_10: 8.525
- **Magnitude:** 875.72 | **LOC:** 2256 | **CtrlFlow:** 8.3% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **37**; blast radius 0.179; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.5%), Mutation Surface (formerly State Flux) (98.0%), Concurrency Surface (formerly Concurrency) (86.2%), Guard Balance (formerly Safety Score) (43.1%)
- **Documentation Coverage:** 56.6879% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testDaemonStartIpcMode` **(Many-Argument Workhorses)** (Impact: 19.4)
  * `TestDaemonUlimitDefaults` **(I/O & Config Routines)** (Impact: 14.9)
  * `TestDaemonRestartWithPausedContainer` **(Defensive Guards)** (Impact: 14.4)
  * `TestDaemonLoggingDriverNoneOverride` **(Defensive Guards)** (Impact: 13.3)
  * `TestDaemonRestartKillWait` **(Defensive Guards)** (Impact: 12.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 47 instances
* *Async & Concurrency (weighted view):* 81
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 266
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 132`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 80`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 172`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 78`
* *Architecture:* File & Network I/O `io: 43`, Public / Exported Surface `api: 85`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 34`, Test Assertions `test: 450`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 59`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.179
  * `Betweenness (structural):` 9e-06 | `Closeness (structural):` 0.000341
  * `Imports (Out-Degree: 19):` bufio, bytes, context, tls, x509, json, fmt, helpers...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `integration-cli/docker_cli_run_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.098)
- **Top Global Matches:** file_cluster_15: 7.098, file_cluster_2: 7.666, file_cluster_12: 8.005
- **Magnitude:** 850.64 | **LOC:** 4378 | **CtrlFlow:** 4.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **37**; blast radius 0.29; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (84.7%), Guard Balance (formerly Safety Score) (48.9%), Mutation Surface (formerly State Flux) (46.1%), Concurrency Surface (formerly Concurrency) (18.7%)
- **Documentation Coverage:** 66.4865% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestRunMount` **(I/O & Config Routines)** (Impact: 27.1)
  * `TestRunNoDupVolumes` **(Compute Cores)** (Impact: 19.5)
    * *Intent:* // Test for GH#10618
  * `TestRunDisallowBindMountingRootToRoot` **(I/O & Config Routines)** (Impact: 16.3)
  * `TestRunCreateVolumesInSymlinkDir` **(I/O & Config Routines)** (Impact: 12.0)
    * *Intent:* // Volume path is a symlink which also exists on the host, and the host side is a file not a dir // ...
  * `TestRunVolumesFromSymlinkPath` **(Defensive Guards)** (Impact: 11.9)
    * *Intent:* // Tests that a volume path that has a symlink exists in a container mounting it with `--volumes-fro...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 58 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 24
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 204
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 151`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 237`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 88`, TODO / Stub Markers `planned_debt: 16`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 91`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 108`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 72`, Test Assertions `test: 259`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.29
  * `Betweenness (structural):` 5.1e-05 | `Closeness (structural):` 0.001363
  * `Imports (Out-Degree: 13):` bufio, bytes, context, json, errors, fmt, network, client...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `daemon/oci_linux.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.031)
- **Top Global Matches:** file_cluster_6: 6.031, file_cluster_4: 8.713, file_cluster_15: 16.497
- **Magnitude:** 843.26 | **LOC:** 1077 | **CtrlFlow:** 23.0% | **Authorship Centralization:** 80.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **29**; blast radius 0.315; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.3%), Complexity Load (formerly Cognitive Load) (54.4%)
- **Documentation Coverage:** 16.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `withMounts` **(Many-Argument Workhorses)** (Impact: 144.8)
    * *Intent:* // withMounts sets the container's mounts
  * `WithNamespaces` **(Many-Argument Workhorses)** (Impact: 57.0)
    * *Intent:* // WithNamespaces sets the container's namespaces
  * `withCommonOptions` **(Many-Argument Workhorses)** (Impact: 39.6)
    * *Intent:* // withCommonOptions sets common docker options
  * `withCgroups` **(Many-Argument Workhorses)** (Impact: 37.4)
    * *Intent:* // withCgroups sets the container's cgroups
  * `WithDevices` **(Many-Argument Workhorses)** (Impact: 29.5)
    * *Intent:* // WithDevices sets the container's devices
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 112 instances
* *State Mutation (weighted view):* 343
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 186`, Structural Keywords (return/def/void/export) `structural_boundaries: 132`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`
* *Risk/State:* State Mutation `state_mutation: 119`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 9`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 21`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.315
  * `Betweenness (structural):` 0.000214 | `Closeness (structural):` 0.011933
  * `Imports (Out-Degree: 28):` context, fmt, v3, containers, apparmor, oci, log, container...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `daemon/libnetwork/ipams/defaultipam/allocator_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.926)
- **Top Global Matches:** file_cluster_4: 9.926, file_cluster_12: 12.137, file_cluster_6: 12.55
- **Magnitude:** 814.5 | **LOC:** 1350 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 0.172; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (82.9%), Complexity Load (formerly Cognitive Load) (55.6%), Guard Balance (formerly Safety Score) (52.1%)
- **Documentation Coverage:** 90.1639% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestSerializeRequestReleaseAddressFromSubPool` **(Defensive Guards)** (Impact: 50.0)
  * `TestRequestReleaseAddressFromSubPool` **(Defensive Guards)** (Impact: 49.8)
  * `TestAddReleasePoolID` **(Defensive Guards)** (Impact: 47.4)
  * `testAllocateRandomDeallocate` **(Many-Argument Workhorses)** (Impact: 37.4)
  * `TestRequestReleaseAddressDuplicate` **(Compute Cores)** (Impact: 24.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 97 instances
* *Async & Concurrency (weighted view):* 24
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 303
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 210`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 48`, State Mutation `state_mutation: 109`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* Public / Exported Surface `api: 28`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 100`, Documentation Blocks `doc: 3`, Test Assertions `test: 221`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.172
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` context, errors, flag, fmt, netiputil, addrset, ipamapi, ipamutils...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `daemon/server/router/container/container_routes.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.329)
- **Top Global Matches:** file_cluster_4: 7.329, file_cluster_9: 7.89, file_cluster_15: 8.25
- **Magnitude:** 809.98 | **LOC:** 1210 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **31**; blast radius 0.208; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Debt Markers (formerly Tech Debt) (89.9%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (63.2%)
- **Documentation Coverage:** 86.2745% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `postContainersCreate` **(Many-Argument Workhorses)** (Impact: 157.5)
  * `postContainersWait` **(Many-Argument Workhorses)** (Impact: 36.7)
  * `handleMACAddressBC` **(Many-Argument Workhorses)** (Impact: 36.0)
    * *Intent:* // handleMACAddressBC takes care of backward-compatibility for the container-wide MAC address by mut...
  * `handleSysctlBC` **(Many-Argument Workhorses)** (Impact: 31.4)
    * *Intent:* // // Because interface names ('ethN') are allocated sequentially, and the order of // network conne...
  * `getContainersJSON` **(Many-Argument Workhorses)** (Impact: 29.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 62 instances
* *Async & Concurrency (weighted view):* 13
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 188
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 182`, Structural Keywords (return/def/void/export) `structural_boundaries: 180`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 64`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 25`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.208
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.000341
  * `Imports (Out-Degree: 21):` bytes, context, json, fmt, log, platforms, types, container...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `daemon/libnetwork/endpoint.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.334)
- **Top Global Matches:** file_cluster_4: 6.334, file_cluster_12: 9.59, file_cluster_15: 9.837
- **Magnitude:** 782.3 | **LOC:** 1362 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **21**; blast radius 0.811; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.1%)
- **Documentation Coverage:** 47.9167% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sbLeave` **(Many-Argument Workhorses)** (Impact: 70.7)
  * `sbJoin` **(Many-Argument Workhorses)** (Impact: 43.4)
  * `UnmarshalJSON` **(Many-Argument Workhorses)** (Impact: 35.2)
  * `assignAddressVersion` **(Many-Argument Workhorses)** (Impact: 30.5)
  * `updateExternalConnectivity` **(Many-Argument Workhorses)** (Impact: 29.2)
    * *Intent:* // updateExternalConnectivity configures an Endpoint when it becomes the gateway // endpoint for a n...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 73 instances
* *State Mutation (weighted view):* 272
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 164`, Structural Keywords (return/def/void/export) `structural_boundaries: 180`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 126`, TODO / Stub Markers `planned_debt: 25`, FIXME / HACK Markers `fragile_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 39`
* *Architecture:* Public / Exported Surface `api: 38`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Documentation Blocks `doc: 29`, Locks & Synchronization `sync_locks: 67`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.811
  * `Betweenness (structural):` 0.000145 | `Closeness (structural):` 0.021968
  * `Imports (Out-Degree: 20):` context, json, errors, fmt, errdefs, log, stringid, datastore...
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `daemon/logger/splunk/splunk_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.661)
- **Top Global Matches:** file_cluster_8: 7.661, file_cluster_6: 15.138, file_cluster_3: 23.467
- **Magnitude:** 739.7 | **LOC:** 1314 | **CtrlFlow:** 29.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.172; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (82.9%), Concurrency Surface (formerly Concurrency) (81.1%), Guard Balance (formerly Safety Score) (38.2%), Debt Markers (formerly Tech Debt) (34.1%)
- **Documentation Coverage:** 10.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestDefault` **(Defensive Guards)** (Impact: 69.6)
    * *Intent:* // Test default settings
  * `TestJsonFormat` **(Defensive Guards)** (Impact: 68.1)
    * *Intent:* // Verify JSON format
  * `TestRawFormatWithoutTag` **(Defensive Guards)** (Impact: 61.0)
    * *Intent:* // Verify that Splunk Logging Driver can accept tag="" which will allow to send raw messages // in t...
  * `TestRawFormatWithLabels` **(Defensive Guards)** (Impact: 59.3)
    * *Intent:* // Verify raw format with labels
  * `TestRawFormat` **(Defensive Guards)** (Impact: 56.1)
    * *Intent:* // Verify raw format
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 35 instances
* *Async & Concurrency (weighted view):* 48
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 193`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`
* *Risk/State:* State Mutation `state_mutation: 38`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 84`, Documentation Blocks `doc: 18`, Test Assertions `test: 202`, Resource Cleanup (close/free/dispose) `cleanup: 30`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.172
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` gzip, context, fmt, logger, assert, http, runtime, strconv...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration-cli/docker_cli_run_unix_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.692)
- **Top Global Matches:** file_cluster_12: 6.692, file_cluster_15: 8.692, file_cluster_10: 9.804
- **Magnitude:** 702.72 | **LOC:** 1597 | **CtrlFlow:** 8.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **24**; blast radius 0.172; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (96.8%), Concurrency Surface (formerly Concurrency) (95.4%), Complexity Load (formerly Cognitive Load) (46.9%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestRunAttachDetachFromConfig` **(Defensive Guards)** (Impact: 20.9)
    * *Intent:* // TestRunAttachDetachFromConfig checks attaching and detaching with the escape sequence specified v...
  * `TestRunAttachDetachKeysOverrideConfig` **(Defensive Guards)** (Impact: 20.9)
    * *Intent:* // TestRunAttachDetachKeysOverrideConfig checks attaching and detaching with the detach flags, makin...
  * `TestRunSeccompDefaultProfileNS` **(Defensive Guards)** (Impact: 20.1)
  * `TestRunAttachDetachFromFlag` **(Defensive Guards)** (Impact: 19.9)
    * *Intent:* // TestRunAttachDetachFromFlag checks attaching and detaching with the escape sequence specified via...
  * `TestRunSeccompDefaultProfileAcct` **(Compute Cores)** (Impact: 17.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Mitigated Memory Allocs:* 6 instances
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 50 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Async & Concurrency (weighted view):* 79
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 194
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 97`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 74`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 94`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 73`
* *Architecture:* File & Network I/O `io: 22`, Public / Exported Surface `api: 73`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 25`, Test Assertions `test: 280`, Immutability (const/readonly/final) `immutability_locks: 31`, Resource Cleanup (close/free/dispose) `cleanup: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.172
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` bufio, json, fmt, pty, client, cli, build, testutil...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `daemon/events/events_test.go` (GO) | Magnitude: 79.12 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 146), Test Assertions (test: 46), Branches & Conditionals (branch: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 13)
- `daemon/builder/remotecontext/git.go` (GO) | Magnitude: 10.38 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Branches & Conditionals (branch: 4), Defensive Checks (assert/try/guards) (safety: 4)
- `daemon/server/router/image/image_list_response_test.go` (GO) | Magnitude: 20.2 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 60), Test Assertions (test: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Serialization & Parsing (JSON etc.) (serialization_parsing: 4)
- `integration/network/helpers.go` (GO) | Magnitude: 37.3 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 7)
- `daemon/libnetwork/endpoint_store_test.go` (GO) | Magnitude: 10.0 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 30), Test Assertions (test: 12), State Mutation (state_mutation: 5), Variable Declarations (core_var_decl: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `daemon/libnetwork/ipams/windowsipam/windowsipam.go` (GO) | Magnitude: 36.24 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Public / Exported Surface (api: 8), Calls & Signatures With Arguments (args: 7)
- `api/pkg/authconfig/authconfig.go` (GO) | Magnitude: 30.0 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 8)
- `daemon/libnetwork/resolver_test.go` (GO) | Magnitude: 167.42 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 249), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Security: Obfuscated / Dynamic Code (sec_reflection_metaprogramming: 34), Calls & Signatures With Arguments (args: 30)
- `api/types/network/port.go` (GO) | Magnitude: 161.5 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 163), Structural Keywords (return/def/void/export) (structural_boundaries: 71), Public / Exported Surface (api: 40), Documentation Blocks (doc: 38)
- `contrib/syscall-test/Dockerfile` (DOCKERFILE) | Magnitude: 0.13 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Short-Circuit Boolean Operators (short_circuit: 9), Tab Indentation (indent_tabs: 6), Function Declarations (func_start: 3), File & Network I/O (io: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `integration/network/network_test.go` (GO) | Magnitude: 41.58 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 116), Test Assertions (test: 38), Branches & Conditionals (branch: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 7)
- `integration/plugin/logging/validation_test.go` (GO) | Magnitude: 4.14 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Resource Cleanup (close/free/dispose) (cleanup: 3), Test Assertions (test: 2)
- `integration/system/info_test.go` (GO) | Magnitude: 26.9 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 92), Test Assertions (test: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 5)
- `integration-cli/docker_api_exec_test.go` (GO) | Magnitude: 83.06 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 183), Test Assertions (test: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Calls & Signatures With Arguments (args: 16)
- `integration/internal/network/l2disco_linux.go` (GO) | Magnitude: 111.18 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 132), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Branches & Conditionals (branch: 24), Test Assertions (test: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `daemon/libnetwork/service_common_unix_test.go` (GO) | Magnitude: 11.06 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 38), Test Assertions (test: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Branches & Conditionals (branch: 4)
- `daemon/logger/journald/journald_test.go` (GO) | Magnitude: 6.38 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Branches & Conditionals (branch: 2), Test Assertions (test: 2)
- `daemon/internal/libcontainerd/local/utils_windows_test.go` (GO) | Magnitude: 8.62 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 6), Short-Circuit Boolean Operators (short_circuit: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Test Assertions (test: 2)
- `daemon/errors_test.go` (GO) | Magnitude: 2.78 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Test Assertions (test: 2), Calls & Signatures With Arguments (args: 1)
- `pkg/parsers/kernel/kernel_unix.go` (GO) | Magnitude: 13.46 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Branches & Conditionals (branch: 4), Calls & Signatures With Arguments (args: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `client/network_create.go` (GO) | Magnitude: 36.9 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 46), Public / Exported Surface (api: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Pointers & Addressing (pointers: 5)
- `daemon/builder/remotecontext/detect_test.go` (GO) | Magnitude: 44.2 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Test Assertions (test: 11), Calls & Signatures With Arguments (args: 10)
- `daemon/builder/remotecontext/utils_test.go` (GO) | Magnitude: 5.7 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Test Assertions (test: 2), Branches & Conditionals (branch: 1)
- `daemon/graphdriver/fsdiff.go` (GO) | Magnitude: 55.02 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 100), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Branches & Conditionals (branch: 14), Defensive Checks (assert/try/guards) (safety: 11)
- `pkg/plugins/pluginrpc-gen/parser_test.go` (GO) | Magnitude: 84.62 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 196), Test Assertions (test: 24), Variable Declarations (core_var_decl: 19), State Mutation (state_mutation: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `daemon/builder/dockerfile/internals_windows.go` (GO) | Magnitude: 49.98 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Branches & Conditionals (branch: 11), Pointers & Addressing (pointers: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `daemon/builder/builder.go` (GO) | Magnitude: 33.32 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Public / Exported Surface (api: 16), Documentation Blocks (doc: 11)
- `daemon/internal/builder-next/worker/label/label.go` (GO) | Magnitude: 15.6 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: State Mutation (state_mutation: 2), Global State (globals: 2), Tab Indentation (indent_tabs: 2), Variable Declarations (core_var_decl: 2)
- `cmd/docker-proxy/proxy_linux.go` (GO) | Magnitude: 16.2 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Tab Indentation (indent_tabs: 4), Documentation Blocks (doc: 3), Global State (globals: 2)
- `daemon/libnetwork/ipamapi/labels.go` (GO) | Magnitude: 16.6 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Public / Exported Surface (api: 2), State Mutation (state_mutation: 2), Global State (globals: 2), Tab Indentation (indent_tabs: 2)
- `daemon/pkg/opts/hosts_windows.go` (GO) | Magnitude: 16.6 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: FIXME / HACK Markers (fragile_debt: 3), Public / Exported Surface (api: 2), State Mutation (state_mutation: 2), Global State (globals: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `Dockerfile.windows` (DOCKERFILE) | Magnitude: 10.44 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 117), Variable Declarations (core_var_decl: 14), UPPER_CASE Names (design_upper_case: 14), Branches & Conditionals (branch: 8)
- `client/container_wait_example_test.go` (GO) | Magnitude: 6.4 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Branches & Conditionals (branch: 2), Defensive Checks (assert/try/guards) (safety: 2)
- `integration/system/login_test.go` (GO) | Magnitude: 3.56 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 18), Test Assertions (test: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 1)
- `integration/container/update_test.go` (GO) | Magnitude: 13.4 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 43), Test Assertions (test: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2)
- `client/login.go` (GO) | Magnitude: 17.18 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 9), Class / Struct Declarations (class_start: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `daemon/container_operations_unix.go` (GO) | Magnitude: 303.66 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 422), Branches & Conditionals (branch: 100), Structural Keywords (return/def/void/export) (structural_boundaries: 92), Defensive Checks (assert/try/guards) (safety: 51)
- `daemon/command/daemon.go` (GO) | Magnitude: 630.18 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 827), Branches & Conditionals (branch: 165), Structural Keywords (return/def/void/export) (structural_boundaries: 118), Defensive Checks (assert/try/guards) (safety: 66)
- `daemon/libnetwork/sandbox.go` (GO) | Magnitude: 321.12 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 428), Structural Keywords (return/def/void/export) (structural_boundaries: 107), Branches & Conditionals (branch: 83), Pointers & Addressing (pointers: 42)
- `daemon/daemon_unix.go` (GO) | Magnitude: 1231.88 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1077), Branches & Conditionals (branch: 278), Structural Keywords (return/def/void/export) (structural_boundaries: 210), State Mutation (state_mutation: 147)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `integration/container/remove_test.go` (GO) | Magnitude: 32.5 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 82), Test Assertions (test: 24), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 7)
- `integration/plugin/common/plugin_test.go` (GO) | Magnitude: 65.24 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 276), Test Assertions (test: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Resource Cleanup (close/free/dispose) (cleanup: 19)
- `contrib/nuke-graph-directory.sh` (SHELL) | Magnitude: 0.45 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 35), Tab Indentation (indent_tabs: 35), Print / Console Output (debug_prints: 12), Branches & Conditionals (branch: 8)
- `client/network_connect_test.go` (GO) | Magnitude: 30.92 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Test Assertions (test: 13), Branches & Conditionals (branch: 9)
- `daemon/internal/image/store_test.go` (GO) | Magnitude: 49.64 | Delta: **0.153** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 126), Test Assertions (test: 76), Explicit Casts & Conversions (explicit_casts: 16), State Mutation (state_mutation: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `client/image_build_test.go` (GO) | Magnitude: 29.84 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 180), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Branches & Conditionals (branch: 8), Test Assertions (test: 8)
- `daemon/libnetwork/portmapperapi/api.go` (GO) | Magnitude: 36.9 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Public / Exported Surface (api: 16), Branches & Conditionals (branch: 8)
- `client/hijack_test.go` (GO) | Magnitude: 67.62 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 101), Structural Keywords (return/def/void/export) (structural_boundaries: 21), State Mutation (state_mutation: 15), Test Assertions (test: 12)
- `daemon/archive_unix.go` (GO) | Magnitude: 73.52 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 110), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Branches & Conditionals (branch: 19), Defensive Checks (assert/try/guards) (safety: 10)
- `daemon/libnetwork/service_common.go` (GO) | Magnitude: 304.74 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 271), Branches & Conditionals (branch: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Locks & Synchronization (sync_locks: 26)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `.github/workflows/.windows.yml` -> Churn: **100.0%** | Cog Load: 5.391% | Debt: 99.9592%
- `.github/workflows/arm64.yml` -> Churn: **100.0%** | Cog Load: 4.1818% | Debt: 76.9183%
- `daemon/daemon.go` -> Churn: **89.14%** | Cog Load: 55.1995% | Debt: 80.5639%
- `daemon/command/daemon.go` -> Churn: **79.94%** | Cog Load: 52.8646% | Debt: 30.9348%
- `.github/workflows/ci.yml` -> Churn: **77.55%** | Cog Load: 4.1444% | Debt: 97.6135%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `daemon/daemon_unix.go` -> **Sebastiaan van Stijn** (100.0% isolated ownership) | Magnitude: 1231.88
- `daemon/libnetwork/drivers/bridge/bridge_linux.go` -> **Sebastiaan van Stijn** (100.0% isolated ownership) | Magnitude: 1161.08
- `daemon/network.go` -> **Paweł Gronowski** (100.0% isolated ownership) | Magnitude: 877.72
- `daemon/libnetwork/ipams/defaultipam/allocator_test.go` -> **Paweł Gronowski** (100.0% isolated ownership) | Magnitude: 814.5
- `daemon/libnetwork/endpoint.go` -> **Paweł Gronowski** (100.0% isolated ownership) | Magnitude: 782.3

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `daemon/daemon.go` -> **Severity: 0.319** (Bridge: 0.0032 * Flux: 99.8405%)
- `daemon/container/container.go` -> **Severity: 0.31** (Bridge: 0.0031 * Flux: 99.0095%)
- `internal/testutil/daemon/daemon.go` -> **Severity: 0.181** (Bridge: 0.0018 * Flux: 99.9554%)
- `daemon/daemon_unix.go` -> **Severity: 0.136** (Bridge: 0.0014 * Flux: 99.9986%)
- `daemon/container.go` -> **Severity: 0.101** (Bridge: 0.0011 * Flux: 96.5602%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `client/client.go` -> **Severity: 6.409** (Embedded: 0.1139 * Error Risk: 56.2661%)
- `api/types/network/endpoint.go` -> **Severity: 6.214** (Embedded: 0.1074 * Error Risk: 57.8628%)
- `client/request.go` -> **Severity: 4.605** (Embedded: 0.0799 * Error Risk: 57.6156%)
- `client/pkg/versions/compare.go` -> **Severity: 4.287** (Embedded: 0.0694 * Error Risk: 61.7748%)
- `pkg/ioutils/readers.go` -> **Severity: 4.263** (Embedded: 0.0735 * Error Risk: 57.9706%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `client/request.go` -> **Severity: 761.237** (Blast Radius: 22.105 * Doc Risk: 34.4373%)
- `errdefs/helpers.go` -> **Severity: 692.949** (Blast Radius: 9.417 * Doc Risk: 73.5849%)
- `daemon/internal/layer/layer_store.go` -> **Severity: 534.207** (Blast Radius: 5.753 * Doc Risk: 92.8571%)
- `daemon/internal/lazyregexp/lazyregexp.go` -> **Severity: 404.25** (Blast Radius: 4.41 * Doc Risk: 91.6667%)
- `client/utils.go` -> **Severity: 378.821** (Blast Radius: 11.204 * Doc Risk: 33.8112%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 492 literal sites + 4 sites through wrappers = 496
- **`panics_and_aborts`:** 3769 literal sites + 5 sites through wrappers = 3774

- `die` (function, debug_prints, primitive): 4 call sites in 1 files -- `daemon/libnetwork/support/support.sh`
- `die` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `daemon/libnetwork/support/support.sh`
- `npipeDial` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `internal/testutil/request/npipe.go`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 74355 call pairs -- scoped 35.8%, unique 0.0%, ambiguous 14.8%, external 49.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| go | 73634 | 36.0% | 0.0% | 14.9% | 49.1% |
| shell | 494 | 25.1% | 0.8% | 0.0% | 74.1% |
| lua | 93 | 9.7% | 0.0% | 0.0% | 90.3% |
| python | 54 | 9.3% | 0.0% | 0.0% | 90.7% |
| powershell | 42 | 0.0% | 0.0% | 0.0% | 100.0% |
| c | 37 | 0.0% | 0.0% | 0.0% | 100.0% |
| makefile | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1960 source files by call graph, 0 headers by include count, 973 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `daemon/internal/nri/logshim.go` | 316 | 708 | 457 |
| `daemon/logger/journald/internal/sdjournal/sdjournal.go` | 183 | 676 | 661 |
| `daemon/internal/builder-next/builder.go` | 137 (+10 possible) | 378 | 42 |
| `internal/testutil/daemon/daemon.go` | 132 (+4 possible) | 466 | 394 |
| `internal/testutil/helpers.go` | 127 (+5 possible) | 579 | 287 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| gotest.tools/v3 | 600 | 1281 | 0 |
| github.com/containerd/log | 374 | 374 | 0 |
| github.com/pkg/errors | 239 | 239 | 0 |
| github.com/containerd/errdefs | 231 | 232 | 0 |
| github.com/opencontainers/image-spec | 154 | 173 | 0 |
| github.com/distribution/reference | 96 | 96 | 0 |
| github.com/opencontainers/go-digest | 95 | 96 | 0 |
| go.opentelemetry.io/otel | 69 | 150 | 0 |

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
