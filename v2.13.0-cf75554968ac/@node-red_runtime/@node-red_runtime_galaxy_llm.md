# ARCHITECTURAL_BRIEF: @node-red_runtime
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `N/A` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 61 analyzed artifact(s), 11918 LOC.
- **Load-bearing artifact:** `package/lib/storage/localfilesystem/util.js` -- 6 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `package/lib/index.js` -- pulls in 15 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `package/lib/storage/localfilesystem/projects/Project.js` at magnitude 1365.72 (structural weight, not risk).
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
| Total Artifacts | 62 |
| Analyzed Artifacts (Scanned) | 61 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1 |
| Total LOC | 11918 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 98.4% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6114 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4085 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 9.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.7261 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 7 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 47 | 10074 | 77.0% |
| JSON | 10 | 1842 | 16.4% |
| SHELL | 2 | 2 | 3.3% |
| MARKDOWN | 1 | 0 | 1.6% |
| PLAINTEXT | 1 | 0 | 1.6% |

## 4.1 SOURCE ENCODINGS
All 61 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 33%, Data / Markup / Trivial 26%, Callbacks & Closures Files 8%, Large Core Modules (2) 8%, Compute Cores Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 59 | 96.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 3.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1*

**Composition by Extension & Reason:**
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 43.5 | 47.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 75.1 | 47.6 | 57.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 97.1 | 14.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 36.6 | 2.6 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 68.8 | 21.2 | 16.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 56.6 | 86.3 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 66.1 | 97.6 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 96.0 | 11.7 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 53.3 | 60.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 7 | 4 | 0 | `package/lib/nodes/context/index.js` |
| cleanup | 20 | 9 | 1 | `package/lib/storage/localfilesystem/projects/git/authServer.js` |
| guards | 249 | 31 | 13 | `package/lib/nodes/context/index.js` |
| danger | 175 | 26 | 9 | `package/lib/api/nodes.js` |
| concurrency | 521 | 39 | 30 | `package/lib/storage/localfilesystem/projects/Project.js` |
| connectivity | 219 | 46 | 9 | `package/lib/api/projects.js` |
| io | 114 | 17 | 5 | `package/lib/storage/localfilesystem/projects/Project.js` |
| crypto | 5 | 5 | 0 | `package/lib/index.js` |
| ipc | 3 | 2 | 0 | `package/lib/storage/localfilesystem/projects/ssh/keygen.js` |
| time | 8 | 4 | 0 | `package/lib/api/diagnostics.js` |
| serialization | 42 | 16 | 2 | `package/lib/nodes/credentials.js` |
| regex | 105 | 21 | 4 | `package/lib/storage/localfilesystem/projects/git/index.js` |
| events | 79 | 16 | 4 | `package/lib/flows/index.js` |
| tests | 2 | 1 | 0 | `package/lib/settings.js` |
| docs | 228 | 42 | 13 | `package/lib/api/projects.js` |
| debt | 60 | 22 | 3 | `package/lib/storage/localfilesystem/projects/Project.js` |
| mutation | 3384 | 47 | 192 | `package/lib/storage/localfilesystem/projects/Project.js` |
| dead_code | 164 | 27 | 6 | `package/lib/storage/localfilesystem/projects/git/index.js` |
| credential | 3 | 3 | 0 | `package/locales/ja/runtime.json` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 1 | 1 | 0 | `package/lib/api/settings.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.3333**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `package/lib/storage/localfilesystem/projects/Project.js` (Hits: 20)
- `package/lib/storage/localfilesystem/projects/ssh/index.js` (Hits: 20)
- `package/lib/nodes/context/localfilesystem.js` (Hits: 15)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **util.js** (`package/lib/storage/localfilesystem/util.js`) — 6 inbound connections
2. **Flow.js** (`package/lib/flows/Flow.js`) — 5 inbound connections
3. **util.js** (`package/lib/flows/util.js`) — 5 inbound connections
4. **index.js** (`package/lib/nodes/context/index.js`) — 5 inbound connections
5. **memory.js** (`package/lib/nodes/context/memory.js`) — 5 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.js** (`package/lib/index.js`) — 15 outbound dependencies
2. **index.js** (`package/lib/storage/localfilesystem/projects/index.js`) — 10 outbound dependencies
3. **index.js** (`package/lib/api/index.js`) — 9 outbound dependencies
4. **Subflow.js** (`package/lib/flows/Subflow.js`) — 9 outbound dependencies
5. **index.js** (`package/lib/nodes/index.js`) — 9 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `diffConfigs` **(Many-Argument Workhorses)** (@ `package/lib/flows/util.js`) -> Impact: **201.8** | LOC: 330
- `createContext` **(Many-Argument Workhorses)** (@ `package/lib/nodes/context/index.js`) -> Impact: **142.7** | LOC: 213
- `start` **(Compute Cores)** (@ `package/lib/flows/Flow.js`) -> Impact: **111.8** | LOC: 200
  * *Intent:* /** * Start this flow. * The `diff` argument helps define what needs to be started in the case * of a modified-nodes/flows type deploy. */
- `update` **(Many-Argument Workhorses)** (@ `package/lib/storage/localfilesystem/projects/Project.js`) -> Impact: **100.4** | LOC: 207
- `start` **(Many-Argument Workhorses)** (@ `package/lib/flows/index.js`) -> Impact: **99.7** | LOC: 161
- `runGitCommand` **(Many-Argument Workhorses)** (@ `package/lib/storage/localfilesystem/projects/git/index.js`) -> Impact: **87.8** | LOC: 56
- `handleError` **(Many-Argument Workhorses)** (@ `package/lib/flows/Flow.js`) -> Impact: **83.3** | LOC: 100
  * *Intent:* /** * Handle an error event from a node within this flow. If there are no Catch * nodes within this flow, pass the event to the parent flow. */
- `parseConfig` **(Compute Cores)** (@ `package/lib/flows/util.js`) -> Impact: **78.0** | LOC: 118
- `start` **(Compute Cores)** (@ `package/lib/flows/Subflow.js`) -> Impact: **73.4** | LOC: 167
  * *Intent:* /** * Start the subflow. * This creates a subflow instance node to handle the inbound messages. It also * rewires an subflow internal node that is con...
- `stop` **(Many-Argument Workhorses)** (@ `package/lib/flows/index.js`) -> Impact: **64.4** | LOC: 81

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `package/lib/flows` | 5 | 2988.6 | 71.5% | 6.52% |
| `package/lib/storage/localfilesystem/projects` | 3 | 2009.02 | 77.06% | 10.54% |
| `package/lib/api` | 10 | 1516.74 | 37.47% | 14.93% |
| `package/lib/nodes/context` | 3 | 1428.86 | 98.3% | 2.75% |
| `package/lib/nodes` | 3 | 1162.88 | 64.55% | 15.08% |
| `package/lib/storage/localfilesystem/projects/git` | 6 | 889.36 | 31.53% | 15.58% |
| `package/lib/storage/localfilesystem` | 5 | 419.38 | 59.83% | 18.98% |
| `package/lib` | 3 | 401.04 | 33.25% | 35.4% |
| `package/lib/storage` | 1 | 226.58 | 94.03% | 95.5% |
| `package/lib/storage/localfilesystem/projects/ssh` | 2 | 225.2 | 83.72% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `package/lib/api/index.js` -> **97.0688%** Exposure
- `package/lib/index.js` -> **96.0573%** Exposure
- `package/lib/storage/index.js` -> **95.5022%** Exposure
- `package/lib/storage/localfilesystem/projects/git/index.js` -> **81.3719%** Exposure
- `package/lib/storage/localfilesystem/index.js` -> **76.6477%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `package/lib/api/settings.js` -> **100.0%** Exposure
- `package/lib/flows/Subflow.js` -> **100.0%** Exposure
- `package/lib/flows/index.js` -> **100.0%** Exposure
- `package/lib/flows/util.js` -> **100.0%** Exposure
- `package/lib/nodes/Node.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `package/lib/storage/localfilesystem/projects/git/index.js` -> **15** Orphaned Functions | **0** Duplicates
- `package/lib/index.js` -> **6** Orphaned Functions | **2** Duplicates
- `package/lib/storage/index.js` -> **6** Orphaned Functions | **0** Duplicates
- `package/lib/flows/index.js` -> **5** Orphaned Functions | **0** Duplicates
- `package/lib/api/index.js` -> **3** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `96` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `package/lib/storage/localfilesystem/projects/Project.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.657)
- **Top Global Matches:** file_cluster_4: 7.657, file_cluster_12: 10.162, file_cluster_10: 10.554
- **Magnitude:** 1365.72 | **LOC:** 1081 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 14.401; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(Many-Argument Workhorses)** (Impact: 100.4)
  * `status` **(Many-Argument Workhorses)** (Impact: 39.9)
  * `createProject` **(Compute Cores)** (Impact: 34.8)
  * `createDefaultProject` **(Compute Cores)** (Impact: 29.1)
  * `resolveMerge` **(Compute Cores)** (Impact: 28.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 55 instances
* *Amplified Cascading Flux:* 149 instances
* *Async & Concurrency (weighted view):* 352
* *State Mutation (weighted view):* 512
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 145`, Structural Keywords (return/def/void/export) `structural_boundaries: 251`, Calls & Signatures With Arguments `args: 119`, Function Declarations `func_start: 49`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 214`, Commented-Out Code `dead_code: 19`, TODO / Stub Markers `planned_debt: 9`
* *Architecture:* File & Network I/O `io: 20`, Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 77`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.401
  * `Betweenness (structural):` 0.003672 | `Closeness (structural):` 0.038095
  * `Imports (Out-Degree: 5):` util, defaultFileSet, git, authCache, ssh, util, fs-extra, os...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/flows/util.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.17)
- **Top Global Matches:** file_cluster_8: 6.17, file_cluster_6: 12.861, file_cluster_4: 21.424
- **Magnitude:** 874.02 | **LOC:** 740 | **CtrlFlow:** 37.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **4**; blast radius 32.769; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.1%), Concurrency Surface (formerly Concurrency) (87.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 77.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `diffConfigs` **(Many-Argument Workhorses)** (Impact: 201.8)
  * `parseConfig` **(Compute Cores)** (Impact: 78.0)
  * `evaluateEnvProperties` **(Many-Argument Workhorses)** (Impact: 61.1)
  * `createNode` **(Many-Argument Workhorses)** (Impact: 35.2)
    * *Intent:* /** * Create a new instance of a node */
  * `mapEnvVarProperties` **(Many-Argument Workhorses)** (Impact: 32.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 118 instances
* *Async & Concurrency (weighted view):* 31
* *State Mutation (weighted view):* 367
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 166`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 14`
* *Risk/State:* State Mutation `state_mutation: 131`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 32.769
  * `Betweenness (structural):` 0.002119 | `Closeness (structural):` 0.090741
  * `Imports (Out-Degree: 1):` Subflow, registry, util, rfdc
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `package/lib/flows/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.527)
- **Top Global Matches:** file_cluster_6: 8.527, file_cluster_8: 9.991, file_cluster_4: 16.138
- **Magnitude:** 825.74 | **LOC:** 877 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 17.592; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (84.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `start` **(Many-Argument Workhorses)** (Impact: 99.7)
  * `stop` **(Many-Argument Workhorses)** (Impact: 64.4)
  * `setFlows` **(Many-Argument Workhorses)** (Impact: 61.8)
    * *Intent:* /* * _config - new node array configuration * _credentials - new credentials configuration (optional...
  * `updateFlow` **(Many-Argument Workhorses)** (Impact: 43.4)
  * `getFlow` **(Compute Cores)** (Impact: 34.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 99 instances
* *Async & Concurrency (weighted view):* 90
* *State Mutation (weighted view):* 307
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 142`, Structural Keywords (return/def/void/export) `structural_boundaries: 156`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 109`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 25`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.592
  * `Betweenness (structural):` 0.000565 | `Closeness (structural):` 0.054444
  * `Imports (Out-Degree: 4):` context, credentials, Flow, util, registry, util, rfdc
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/lib/flows/Flow.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.361)
- **Top Global Matches:** file_cluster_6: 6.361, file_cluster_4: 9.263, file_cluster_8: 16.408
- **Magnitude:** 770.86 | **LOC:** 868 | **CtrlFlow:** 31.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **7**; blast radius 27.391; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.9%)
- **Documentation Coverage:** 36.5854% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `start` **(Compute Cores)** (Impact: 111.8)
    * *Intent:* /** * Start this flow. * The `diff` argument helps define what needs to be started in the case * of ...
  * `handleError` **(Many-Argument Workhorses)** (Impact: 83.3)
    * *Intent:* /** * Handle an error event from a node within this flow. If there are no Catch * nodes within this ...
  * `handleStatus` **(Many-Argument Workhorses)** (Impact: 55.2)
    * *Intent:* /** * Handle a status event from a node within this flow. * This could be a subflow instance node wh...
  * `getNode` **(Compute Cores)** (Impact: 31.0)
    * *Intent:* /** * Get a node instance from this flow. If the node is not known to this * flow, pass the request ...
  * `stop` **(Defensive Guards)** (Impact: 18.0)
    * *Intent:* /** * Stop this flow. * The `stopList` argument helps define what needs to be stopped in the case * ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 75 instances
* *Async & Concurrency (weighted view):* 70
* *State Mutation (weighted view):* 255
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 140`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 105`, Commented-Out Code `dead_code: 6`
* *Architecture:* Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 15`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 18`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 27.391
  * `Betweenness (structural):` 0.003766 | `Closeness (structural):` 0.081667
  * `Imports (Out-Degree: 6):` context, credentials, Group, Subflow, util, util, clone
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `package/lib/storage/localfilesystem/projects/git/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.56)
- **Top Global Matches:** file_cluster_4: 7.56, file_cluster_15: 9.825, file_cluster_10: 10.134
- **Magnitude:** 762.0 | **LOC:** 663 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 15.995; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Debt Markers (formerly Tech Debt) (81.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runGitCommand` **(Many-Argument Workhorses)** (Impact: 87.8)
  * `getStatus` **(Compute Cores)** (Impact: 41.5)
    * *Intent:* // console.log(m); // var result = {}; //commits:{}}; // if (m) { // if (m[1]) { // result.empty = t...
  * `pull` **(Many-Argument Workhorses)** (Impact: 31.1)
  * `push` **(Many-Argument Workhorses)** (Impact: 28.6)
  * `parseLog` **(Compute Cores)** (Impact: 15.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 17 instances
* *Amplified Cascading Flux:* 91 instances
* *Async & Concurrency (weighted view):* 115
* *State Mutation (weighted view):* 294
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 32`
* *Risk/State:* State Mutation `state_mutation: 112`, Commented-Out Code `dead_code: 29`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 30`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.995
  * `Betweenness (structural):` 0.001412 | `Closeness (structural):` 0.046296
  * `Imports (Out-Degree: 1):` authServer, util, clone, path
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/nodes/context/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.159)
- **Top Global Matches:** file_cluster_6: 6.159, file_cluster_4: 10.602, file_cluster_8: 15.06
- **Magnitude:** 741.24 | **LOC:** 656 | **CtrlFlow:** 27.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **4**; blast radius 30.417; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (94.9%), Mutation Surface (formerly State Flux) (85.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 89.1892% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createContext` **(Many-Argument Workhorses)** (Impact: 142.7)
  * `value` **(Many-Argument Workhorses)** (Impact: 62.3)
  * `value` **(Many-Argument Workhorses)** (Impact: 42.5)
  * `load` **(I/O & Config Routines)** (Impact: 37.7)
  * `value` **(Compute Cores)** (Impact: 22.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 72 instances
* *Async & Concurrency (weighted view):* 39
* *State Mutation (weighted view):* 233
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 121`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 24`
* *Risk/State:* State Mutation `state_mutation: 89`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 30.417
  * `Betweenness (structural):` 0.000235 | `Closeness (structural):` 0.088889
  * `Imports (Out-Degree: 1):` , memory, util, clone
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `package/lib/storage/localfilesystem/projects/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.654)
- **Top Global Matches:** file_cluster_4: 7.654, file_cluster_15: 8.087, file_cluster_10: 8.593
- **Magnitude:** 613.68 | **LOC:** 717 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 14.655; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init` **(Many-Argument Workhorses)** (Impact: 60.8)
  * `saveFlows` **(Compute Cores)** (Impact: 27.9)
  * `updateProject` **(Compute Cores)** (Impact: 25.8)
  * `getFlows` **(I/O & Config Routines)** (Impact: 19.2)
  * `createProject` **(Compute Cores)** (Impact: 17.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 66 instances
* *Async & Concurrency (weighted view):* 90
* *State Mutation (weighted view):* 219
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 143`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 45`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 87`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 40`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.655
  * `Betweenness (structural):` 0.003955 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 5):` settings, util, Project, git, ssh, util, crypto, fs-extra...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/nodes/Node.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.647)
- **Top Global Matches:** file_cluster_4: 7.647, file_cluster_9: 8.909, file_cluster_15: 9.307
- **Magnitude:** 585.78 | **LOC:** 689 | **CtrlFlow:** 26.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 18.803; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (86.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.1%)
- **Documentation Coverage:** 17.0732% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(Compute Cores)** (Impact: 42.4)
    * *Intent:* /** * Send a message to the nodes wired. * * */
  * `logUnexpectedError` **(Many-Argument Workhorses)** (Impact: 25.4)
  * `removeListener` **(Compute Cores)** (Impact: 24.0)
    * *Intent:* /** * Remove a listener for an event */
  * `close` **(Defensive Guards)** (Impact: 21.4)
    * *Intent:* /** * Called when the node is being stopped */
  * `log_helper` **(Many-Argument Workhorses)** (Impact: 19.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 91 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 287
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 106`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 105`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 24`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.803
  * `Betweenness (structural):` 0.001224 | `Closeness (structural):` 0.058333
  * `Imports (Out-Degree: 4):` flows, context, util, events, util
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/nodes/context/localfilesystem.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.228)
- **Top Global Matches:** file_cluster_4: 8.228, file_cluster_10: 9.785, file_cluster_15: 10.373
- **Magnitude:** 509.04 | **LOC:** 428 | **CtrlFlow:** 23.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 11.055; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (85.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set` **(Many-Argument Workhorses)** (Impact: 47.6)
  * `get` **(Defensive Guards)** (Impact: 22.2)
  * `getBasePath` **(Defensive Guards)** (Impact: 18.4)
  * `open` **(Callbacks & Closures)** (Impact: 17.4)
  * `clean` **(Callbacks & Closures)** (Impact: 15.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 60 instances
* *Async & Concurrency (weighted view):* 129
* *State Mutation (weighted view):* 187
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 67`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 34`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.055
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` memory, util, fs-extra, json-stringify-safe, path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/lib/flows/Subflow.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.283)
- **Top Global Matches:** file_cluster_6: 6.283, file_cluster_4: 10.371, file_cluster_8: 15.274
- **Magnitude:** 462.98 | **LOC:** 569 | **CtrlFlow:** 29.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 42.787; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.1%), Complexity Load (formerly Cognitive Load) (57.0%)
- **Documentation Coverage:** 21.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `start` **(Compute Cores)** (Impact: 73.4)
    * *Intent:* /** * Start the subflow. * This creates a subflow instance node to handle the inbound messages. It a...
  * `constructor` **(Many-Argument Workhorses)** (Impact: 61.0)
    * *Intent:* /** * Create a Subflow object. * This takes a subflow definition and instance node, creates a clone ...
  * `remapSubflowNodes` **(Compute Cores)** (Impact: 32.8)
    * *Intent:* /** * Given an object of {id:nodes} and a map of {old-id:node}, modifiy all * properties in the node...
  * `getSetting` **(Compute Cores)** (Impact: 22.6)
    * *Intent:* /** * Get environment variable of subflow */
  * `updateWires` **(Compute Cores)** (Impact: 20.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 184
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 72`, Commented-Out Code `dead_code: 6`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 42.787
  * `Betweenness (structural):` 0.004237 | `Closeness (structural):` 0.068056
  * `Imports (Out-Degree: 6):` Node, context, credentials, Flow, util, util, clone, rfdc...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/nodes/credentials.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.967)
- **Top Global Matches:** file_cluster_4: 7.967, file_cluster_6: 8.631, file_cluster_15: 14.111
- **Magnitude:** 426.28 | **LOC:** 496 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **1**; blast radius 32.769; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (98.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.2%)
- **Documentation Coverage:** 46.1538% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load` **(Compute Cores)** (Impact: 59.4)
    * *Intent:* /** * Sets the credentials from storage. */
  * `extract` **(Compute Cores)** (Impact: 54.2)
    * *Intent:* /** * Extracts and stores any credential updates in the provided node. * The provided node may have ...
  * `clean` **(Compute Cores)** (Impact: 9.5)
    * *Intent:* /** * Deletes any credentials for nodes that no longer exist */
  * `export` **(Defensive Guards)** (Impact: 7.3)
  * `add` **(State Mutators)** (Impact: 5.5)
    * *Intent:* /** * Adds a set of credentials for the given node id. */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 63 instances
* *Async & Concurrency (weighted view):* 32
* *State Mutation (weighted view):* 219
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 93`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 32.769
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.09697
  * `Imports (Out-Degree: 0):` crypto
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `package/lib/api/nodes.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.103)
- **Top Global Matches:** file_cluster_4: 8.103, file_cluster_10: 9.757, file_cluster_15: 9.759
- **Magnitude:** 314.08 | **LOC:** 493 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 12.18; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.2%)
- **Documentation Coverage:** 10.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addModule` **(Compute Cores)** (Impact: 36.2)
    * *Intent:* /** * Install a new module into the runtime */
  * `putNode` **(Compute Cores)** (Impact: 11.1)
  * `setNodeSetState` **(Defensive Guards)** (Impact: 10.3)
    * *Intent:* /** * Enables or disables a n individual node-set in the runtime */
  * `setModuleState` **(Defensive Guards)** (Impact: 8.9)
    * *Intent:* /** * Enables or disables a module in the runtime */
  * `removeModule` **(Defensive Guards)** (Impact: 8.6)
    * *Intent:* /** * Removes a module from the runtime */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 22 instances
* *Async & Concurrency (weighted view):* 80
* *State Mutation (weighted view):* 92
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 16`
* *Risk/State:* State Mutation `state_mutation: 48`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 30`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.18
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.022222
  * `Imports (Out-Degree: 0):` fs-extra
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/api/settings.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.188)
- **Top Global Matches:** file_cluster_6: 8.188, file_cluster_8: 13.068, file_cluster_4: 14.064
- **Magnitude:** 303.84 | **LOC:** 330 | **CtrlFlow:** 32.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 12.18; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.2%)
- **Documentation Coverage:** 17.6471% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getRuntimeSettings` **(Compute Cores)** (Impact: 60.5)
    * *Intent:* /** * Gets the runtime settings object */
  * `extend` **(Compute Cores)** (Impact: 29.3)
  * `updateUserSettings` **(Defensive Guards)** (Impact: 16.0)
    * *Intent:* /** * Updates an individual user's settings object. */
  * `getUserSettings` **(Compute Cores)** (Impact: 7.5)
    * *Intent:* /** * Gets an individual user's settings object */
  * `getUserKey` **(Callbacks & Closures)** (Impact: 6.6)
    * *Intent:* /** * Gets a user's ssh public key */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 35 instances
* *Async & Concurrency (weighted view):* 44
* *State Mutation (weighted view):* 116
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 46`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.18
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.022222
  * `Imports (Out-Degree: 0):` util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.458)
- **Top Global Matches:** file_cluster_4: 8.458, file_cluster_10: 9.052, file_cluster_12: 9.419
- **Magnitude:** 253.06 | **LOC:** 452 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 11.055; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (96.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 84.2105% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `start` **(Callbacks & Closures)** (Impact: 45.8)
    * *Intent:* /** * Start the runtime. * flows will be running as they are started asynchronously. */
  * `init` **(Many-Argument Workhorses)** (Impact: 18.2)
    * *Intent:* /** * Initialise the runtime module. * better abstracted. */
  * `reinstallModules` **(Callbacks & Closures)** (Impact: 11.5)
  * `stop` **(Callbacks & Closures)** (Impact: 3.6)
    * *Intent:* /** * Stops the runtime. * * Once called, Node-RED should not be restarted until the Node.JS process...
  * `getVersion` **(Defensive Guards)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 26 instances
* *Async & Concurrency (weighted view):* 63
* *State Mutation (weighted view):* 85
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 33`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 16`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.055
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` api, flows, library, multiplayer, nodes, plugins, settings, storage...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/lib/storage/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.845)
- **Top Global Matches:** file_cluster_10: 6.845, file_cluster_15: 7.444, file_cluster_11: 8.443
- **Magnitude:** 226.58 | **LOC:** 233 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 11.909; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (95.5%), Complexity Load (formerly Cognitive Load) (94.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `listFlows` **(Callbacks & Closures)** (Impact: 13.0)
  * `init` **(Compute Cores)** (Impact: 12.4)
  * `moduleSelector` **(Compute Cores)** (Impact: 7.8)
  * `saveFlow` **(Compute Cores)** (Impact: 7.6)
  * `getFlow` **(Compute Cores)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 21 instances
* *Async & Concurrency (weighted view):* 66
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 16`
* *Risk/State:* State Mutation `state_mutation: 27`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 21`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.909
  * `Betweenness (structural):` 0.001412 | `Closeness (structural):` 0.016667
  * `Imports (Out-Degree: 1):` , localfilesystem, util, async-mutex, crypto, path
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/api/context.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.096)
- **Top Global Matches:** file_cluster_3: 7.096, file_cluster_8: 20.869, file_cluster_6: 33.692
- **Magnitude:** 220.76 | **LOC:** 311 | **CtrlFlow:** 29.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 12.18; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Dead Code Surface (formerly Dead Code) (96.0%), Mutation Surface (formerly State Flux) (85.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.7%)
- **Documentation Coverage:** 42.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getValue` **(Compute Cores)** (Impact: 60.3)
    * *Intent:* /** * Gets the info of an individual node set */
  * `exportContextStore` **(Many-Argument Workhorses)** (Impact: 28.5)
  * `delete` **(Compute Cores)** (Impact: 27.1)
    * *Intent:* /** * Gets the info of an individual node set */
  * `init` **(State Mutators)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 37`, Commented-Out Code `dead_code: 20`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.18
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.022222
  * `Imports (Out-Degree: 0):` util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/api/flows.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.063)
- **Top Global Matches:** file_cluster_4: 8.063, file_cluster_12: 11.751, file_cluster_10: 11.921
- **Magnitude:** 209.78 | **LOC:** 337 | **CtrlFlow:** 22.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 12.18; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.0%)
- **Documentation Coverage:** 15.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setState` **(Defensive Guards)** (Impact: 28.1)
    * *Intent:* /** * Sets running state of runtime flows */
  * `getNodeCredentials` **(Compute Cores)** (Impact: 22.8)
    * *Intent:* /** * Gets the safe credentials for a node */
  * `makeError` **(Compute Cores)** (Impact: 20.6)
  * `setFlows` **(Callbacks & Closures)** (Impact: 11.5)
    * *Intent:* /** * Sets the current flow configuration */
  * `updateFlow` **(Callbacks & Closures)** (Impact: 6.9)
    * *Intent:* /** * Updates an existing flow configuration */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 32
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 23`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 22`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 13`, Locks & Synchronization `sync_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.18
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.022222
  * `Imports (Out-Degree: 0):` async-mutex
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/nodes/context/memory.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.451)
- **Top Global Matches:** file_cluster_15: 7.451, file_cluster_11: 8.298, file_cluster_10: 8.303
- **Magnitude:** 178.58 | **LOC:** 174 | **CtrlFlow:** 24.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **1**; blast radius 60.241; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (85.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.7%)
- **Documentation Coverage:** 94.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set` **(Defensive Guards)** (Impact: 23.9)
  * `keys` **(Defensive Guards)** (Impact: 22.3)
  * `get` **(Defensive Guards)** (Impact: 21.9)
  * `clean` **(Compute Cores)** (Impact: 7.6)
  * `_getOne` **(Defensive Guards)** (Impact: 5.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 28`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 60.241
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.104167
  * `Imports (Out-Degree: 0):` util
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `package/lib/storage/localfilesystem/library.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.019)
- **Top Global Matches:** file_cluster_15: 8.019, file_cluster_9: 8.134, file_cluster_10: 8.561
- **Magnitude:** 167.6 | **LOC:** 176 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 14.655; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getLibraryEntry` **(Defensive Guards)** (Impact: 21.9)
  * `saveLibraryEntry` **(Many-Argument Workhorses)** (Impact: 18.9)
  * `getFileMeta` **(Compute Cores)** (Impact: 13.7)
  * `getFileBody` **(Compute Cores)** (Impact: 9.4)
  * `init` **(Compute Cores)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 19 instances
* *Async & Concurrency (weighted view):* 32
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 20`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.655
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 1):` util, fs-extra, path
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/nodes/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.671)
- **Top Global Matches:** file_cluster_15: 7.671, file_cluster_10: 7.711, file_cluster_9: 8.255
- **Magnitude:** 150.82 | **LOC:** 272 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 11.909; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (77.9%), Complexity Load (formerly Cognitive Load) (71.1%)
- **Documentation Coverage:** 30.4348% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `registerType` **(Many-Argument Workhorses)** (Impact: 26.8)
    * *Intent:* /** * Registers a node constructor */
  * `reportNodeStateChange` **(Compute Cores)** (Impact: 16.2)
  * `createNode` **(Compute Cores)** (Impact: 13.2)
    * *Intent:* /** * Called from a Node's constructor function, invokes the super-class * constructor and attaches ...
  * `installModule` **(Compute Cores)** (Impact: 10.8)
  * `registerSubflow` **(Compute Cores)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 9
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 18`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.909
  * `Betweenness (structural):` 0.000565 | `Closeness (structural):` 0.016667
  * `Imports (Out-Degree: 6):` flows, util, Node, context, credentials, registry, util, rfdc...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/telemetry/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.482)
- **Top Global Matches:** file_cluster_12: 7.482, file_cluster_10: 7.764, file_cluster_11: 9.292
- **Magnitude:** 149.68 | **LOC:** 213 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 11.909; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (65.4%), Guard Balance (formerly Safety Score) (63.3%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `report` **(I/O & Config Routines)** (Impact: 13.5)
  * `gather` **(Callbacks & Closures)** (Impact: 10.6)
  * `isTelemetryEnabled` **(I/O & Config Routines)** (Impact: 8.0)
  * `init` **(Callbacks & Closures)** (Impact: 3.2)
  * `startTelemetry` **(Callbacks & Closures)** (Impact: 2.9)
    * *Intent:* /** * Start the telemetry schedule */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 17 instances
* *Async & Concurrency (weighted view):* 43
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 19`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.909
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.016667
  * `Imports (Out-Degree: 0):` cronosjs, promises, got, path, semver
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/settings.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.815)
- **Top Global Matches:** file_cluster_10: 6.815, file_cluster_15: 7.636, file_cluster_11: 8.517
- **Magnitude:** 143.64 | **LOC:** 191 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 11.909; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (98.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exportNodeSettings` **(Compute Cores)** (Impact: 18.1)
  * `init` **(Callbacks & Closures)** (Impact: 12.2)
  * `set` **(Defensive Guards)** (Impact: 7.9)
  * `registerNodeSettings` **(Compute Cores)** (Impact: 7.5)
  * `load` **(Callbacks & Closures)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 14
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 21`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.909
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.016667
  * `Imports (Out-Degree: 0):` util, assert, clone
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/storage/localfilesystem/projects/ssh/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.865)
- **Top Global Matches:** file_cluster_10: 6.865, file_cluster_15: 7.93, file_cluster_16: 9.553
- **Magnitude:** 142.7 | **LOC:** 213 | **CtrlFlow:** 13.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 15.995; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (99.1%), Mutation Surface (formerly State Flux) (98.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `listSSHKeysInDir` **(Callbacks & Closures)** (Impact: 19.4)
  * `generateSSHKey` **(Compute Cores)** (Impact: 16.8)
  * `getPrivateKeyPath` **(Defensive Guards)** (Impact: 7.8)
  * `checkFilePairExist` **(Parameter Forwarders)** (Impact: 5.5)
  * `init` **(Compute Cores)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 39
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 15`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 20`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 19`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.995
  * `Betweenness (structural):` 0.001412 | `Closeness (structural):` 0.046296
  * `Imports (Out-Degree: 1):` keygen, util, fs-extra, path
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/api/projects.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.424)
- **Top Global Matches:** file_cluster_10: 6.424, file_cluster_15: 7.73, file_cluster_11: 9.224
- **Magnitude:** 139.9 | **LOC:** 491 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 12.18; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (68.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 3.1746% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setActiveProject` **(Compute Cores)** (Impact: 4.6)
    * *Intent:* /** * */
  * `listProjects` **(Callbacks & Closures)** (Impact: 3.6)
    * *Intent:* /** * List projects known to the runtime */
  * `getCommits` **(Parameter Forwarders)** (Impact: 3.1)
    * *Intent:* /** * Gets the commit history of the project */
  * `createProject` **(Parameter Forwarders)** (Impact: 3.0)
    * *Intent:* /** * Create a new project */
  * `initialiseProject` **(Parameter Forwarders)** (Impact: 1.7)
    * *Intent:* /** * Initialises an empty project */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 38
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 32`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 32`, Async & Concurrency `concurrency: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.18
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.022222
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/api/diagnostics.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.211)
- **Top Global Matches:** file_cluster_4: 8.211, file_cluster_6: 9.616, file_cluster_9: 13.692
- **Magnitude:** 130.16 | **LOC:** 213 | **CtrlFlow:** 26.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 12.18; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (95.7%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (73.8%), Dead Code Surface (formerly Dead Code) (58.6%)
- **Documentation Coverage:** 72.7273% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `buildDiagnosticReport` **(Many-Argument Workhorses)** (Impact: 60.0)
  * `isInContainer` **(Defensive Guards)** (Impact: 9.4)
  * `isInWsl` **(Defensive Guards)** (Impact: 7.1)
  * `hasDockerCGroup` **(Defensive Guards)** (Impact: 6.7)
  * `getIsInWSL` **(Defensive Guards)** (Impact: 5.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 8`, Commented-Out Code `dead_code: 7`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.18
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.022222
  * `Imports (Out-Degree: 0):` fs, os
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `package/lib/nodes/index.js` (JAVASCRIPT) | Magnitude: 150.82 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 165), Branches & Conditionals (branch: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Variable Declarations (core_var_decl: 29)
- `package/lib/api/index.js` (JAVASCRIPT) | Magnitude: 9.8 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Imports & Includes (import: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 3)
- `package/lib/storage/localfilesystem/library.js` (JAVASCRIPT) | Magnitude: 167.6 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 122), Structural Keywords (return/def/void/export) (structural_boundaries: 54), Variable Declarations (core_var_decl: 43), snake_case Names (design_snake_case: 38)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `package/lib/storage/localfilesystem/index.js` -> **Severity: 0.451** (Bridge: 0.0045 * Flux: 99.7816%)
- `package/lib/flows/Subflow.js` -> **Severity: 0.424** (Bridge: 0.0042 * Flux: 100.0%)
- `package/lib/storage/localfilesystem/projects/index.js` -> **Severity: 0.395** (Bridge: 0.004 * Flux: 99.9994%)
- `package/lib/flows/Flow.js` -> **Severity: 0.377** (Bridge: 0.0038 * Flux: 99.9999%)
- `package/lib/storage/localfilesystem/projects/Project.js` -> **Severity: 0.367** (Bridge: 0.0037 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `package/lib/nodes/credentials.js` -> **Severity: 7.027** (Embedded: 0.097 * Error Risk: 72.4643%)
- `package/lib/flows/util.js` -> **Severity: 6.816** (Embedded: 0.0907 * Error Risk: 75.1179%)
- `package/lib/nodes/context/memory.js` -> **Severity: 6.743** (Embedded: 0.1042 * Error Risk: 64.7329%)
- `package/lib/nodes/context/index.js` -> **Severity: 5.906** (Embedded: 0.0889 * Error Risk: 66.4469%)
- `package/lib/storage/localfilesystem/util.js` -> **Severity: 5.45** (Embedded: 0.1067 * Error Risk: 51.0923%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `package/lib/nodes/context/memory.js` -> **Severity: 5689.425** (Blast Radius: 60.241 * Doc Risk: 94.4444%)
- `package/lib/storage/localfilesystem/util.js` -> **Severity: 2954.25** (Blast Radius: 59.085 * Doc Risk: 50.0%)
- `package/lib/nodes/context/index.js` -> **Severity: 2712.868** (Blast Radius: 30.417 * Doc Risk: 89.1892%)
- `package/lib/flows/util.js` -> **Severity: 2548.701** (Blast Radius: 32.769 * Doc Risk: 77.7778%)
- `package/lib/storage/localfilesystem/projects/git/authServer.js` -> **Severity: 2465.1** (Blast Radius: 24.651 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2200 call pairs -- scoped 18.1%, unique 0.0%, ambiguous 2.6%, external 79.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 2199 | 18.1% | 0.0% | 2.6% | 79.3% |
| shell | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 45 source files by call graph, 0 headers by include count, 16 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `package/lib/flows/Flow.js` | 9 (+9 possible) | 16 | 11 |
| `package/lib/storage/localfilesystem/util.js` | 6 | 16 | 8 |
| `package/lib/flows/util.js` | 4 | 5 | 1 |
| `package/lib/flows/index.js` | 2 (+1 possible) | 3 | 0 |
| `package/lib/nodes/credentials.js` | 2 (+3 possible) | 4 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @node-red/util | 25 | 25 | 0 |
| fs-extra | 11 | 11 | 0 |
| clone | 6 | 6 | 0 |
| @node-red/registry | 4 | 4 | 0 |
| rfdc | 4 | 4 | 0 |
| async-mutex | 2 | 2 | 0 |
| cronosjs | 1 | 1 | 0 |
| express | 1 | 1 | 0 |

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
