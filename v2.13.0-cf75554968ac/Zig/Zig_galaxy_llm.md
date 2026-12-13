# ARCHITECTURAL_BRIEF: Zig
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/TheAlgorithms/Zig.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 55 analyzed artifact(s), 6967 LOC.
- **Load-bearing artifact:** `CODE_OF_CONDUCT.md` -- 1 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `README.md` -- pulls in 3 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `dataStructures/lruCache.zig` at magnitude 942.48 (structural weight, not risk).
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
| Total Artifacts | 57 |
| Analyzed Artifacts (Scanned) | 55 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 2 |
| Total LOC | 6967 |
| Volatility Index | 0.055 |
| % Scanned of codebase = | 96.5% |
| Dominant Lang | ZIG |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.0 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.0 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| ZIG | 46 | 6914 | 83.6% |
| MARKDOWN | 5 | 0 | 9.1% |
| YAML | 3 | 53 | 5.5% |
| PLAINTEXT | 1 | 0 | 1.8% |

## 4.1 SOURCE ENCODINGS
All 55 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 22%, Data / Markup / Trivial 16%, Large Core Modules (3) 15%, Compute Cores Files 11%, State Mutators Files 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 49 | 89.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 6 | 10.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 2*

**Composition by Extension & Reason:**
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 78.9 | 19.1 | 10.8 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 78.1 | 32.8 | 39.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 98.9 | 6.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 23.0 | 2.4 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 11.9 | 4.4 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 69.3 | 1.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 62.7 | 90.7 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 7.2 | 0.7 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 10.7 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 66.6 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 435 | 27 | 27 | `dataStructures/lruCache.zig` |
| cleanup | 96 | 17 | 5 | `dataStructures/lruCache.zig` |
| guards | 1106 | 45 | 54 | `dataStructures/lruCache.zig` |
| danger | 149 | 23 | 8 | `concurrency/threads/ThreadPool.zig` |
| concurrency | 18 | 2 | 0 | `concurrency/threads/ThreadPool.zig` |
| connectivity | 274 | 37 | 12 | `dataStructures/lruCache.zig` |
| io | 5 | 3 | 0 | `runall.zig` |
| crypto | 0 | 0 | 0 | - |
| ipc | 3 | 3 | 0 | `concurrency/threads/ThreadPool.zig` |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 1 | 1 | 0 | `web/tls/X25519+Kyber768Draft00.zig` |
| events | 1 | 1 | 0 | `.github/dependabot.yml` |
| tests | 273 | 44 | 13 | `concurrency/threads/ThreadPool.zig` |
| docs | 391 | 18 | 32 | `concurrency/threads/ThreadPool.zig` |
| debt | 27 | 9 | 1 | `dataStructures/lruCache.zig` |
| mutation | 1683 | 45 | 80 | `concurrency/threads/ThreadPool.zig` |
| dead_code | 10 | 6 | 1 | `dataStructures/lruCache.zig` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 45 | 10 | 3 | `numerical_methods/newton_raphson_root.zig` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **5.1818**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `runall.zig` (Hits: 2)
- `web/http/server.zig` (Hits: 2)
- `.github/workflows/build_directory.yml` (Hits: 1)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **CODE_OF_CONDUCT.md** (`CODE_OF_CONDUCT.md`) — 1 inbound connections
2. **CONTRIBUTING.md** (`CONTRIBUTING.md`) — 1 inbound connections
3. **DIRECTORY.md** (`DIRECTORY.md`) — 1 inbound connections
4. **CODEOWNERS** (`.github/CODEOWNERS`) — 0 inbound connections
5. **dependabot.yml** (`.github/dependabot.yml`) — 0 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **README.md** (`README.md`) — 3 outbound dependencies
2. **CI.yml** (`.github/workflows/CI.yml`) — 2 outbound dependencies
3. **server.zig** (`web/http/server.zig`) — 2 outbound dependencies
4. **X25519+Kyber768Draft00.zig** (`web/tls/X25519+Kyber768Draft00.zig`) — 2 outbound dependencies
5. **build_directory.yml** (`.github/workflows/build_directory.yml`) — 1 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `IntrusiveHashMap` **(Many-Argument Workhorses)** (@ `dataStructures/lruCache.zig`) -> Impact: **135.7** | LOC: 344
- `HashMap` **(Many-Argument Workhorses)** (@ `dataStructures/lruCache.zig`) -> Impact: **91.2** | LOC: 258
- `build` **(I/O & Config Routines)** (@ `build.zig`) -> Impact: **79.9** | LOC: 325
- `SkipList` **(Many-Argument Workhorses)** (@ `tiger_style/skip_list.zig`) -> Impact: **74.5** | LOC: 277
  * *Intent:* /// Skip List - ordered map
- `RobinHoodHashMap` **(Many-Argument Workhorses)** (@ `tiger_style/robin_hood_hash.zig`) -> Impact: **73.3** | LOC: 307
  * *Intent:* /// Robin Hood Hash Table
- `BinarySearchTree` **(Defensive Guards)** (@ `search/binarySearchTree.zig`) -> Impact: **54.5** | LOC: 184
  * *Intent:* // Returns a binary search tree instance. // Arguments: // T: the type of the info(i.e. i32, i16, u32, etc...) // Allocator: This is needed for the st...
- `DoublyLinkedDeque` **(Many-Argument Workhorses)** (@ `dataStructures/lruCache.zig`) -> Impact: **53.1** | LOC: 103
  * *Intent:* /// A double-ended doubly-linked list (doubly-linked deque). Keeps track of two pointers: one head pointer, and one tail pointer.
- `DoublyLinkedList` **(Compute Cores)** (@ `dataStructures/doublyLinkedList.zig`) -> Impact: **37.1** | LOC: 177
  * *Intent:* // Returns a doubly linked list instance. // Arguments: // T: the type of the info(i.e. i32, i16, u32, etc...) // Allocator: This is needed for the st...
- `RingBuffer` **(Many-Argument Workhorses)** (@ `tiger_style/ring_buffer.zig`) -> Impact: **33.7** | LOC: 223
  * *Intent:* /// Ring buffer with fixed capacity /// Generic over element type T and capacity
- `notifySlow` **(Type Conversions)** (@ `concurrency/threads/ThreadPool.zig`) -> Impact: **33.4** | LOC: 45

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Type Conversions**: cast- and conversion-heavy function

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `dataStructures` | 7 | 1437.78 | 31.16% | 14.84% |
| `tiger_style` | 10 | 1320.32 | 9.85% | 8.06% |
| `concurrency/threads` | 1 | 494.6 | 24.82% | 11.13% |
| `search` | 3 | 312.44 | 33.39% | 0.0% |
| `sort` | 7 | 186.44 | 16.01% | 0.0% |
| `dynamicProgramming` | 4 | 128.4 | 37.47% | 0.0% |
| `__monolith__` | 7 | 121.76 | 1.11% | 5.37% |
| `math` | 7 | 116.52 | 25.58% | 0.0% |
| `machine_learning` | 1 | 61.86 | 23.93% | 0.0% |
| `numerical_methods` | 1 | 27.52 | 10.5% | 98.95% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `numerical_methods/newton_raphson_root.zig` -> **98.9463%** Exposure
- `tiger_style/knapsack_tiger.zig` -> **70.6486%** Exposure
- `dataStructures/lruCache.zig` -> **67.6045%** Exposure
- `runall.zig` -> **27.657%** Exposure
- `dataStructures/doublyLinkedList.zig` -> **23.4296%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `dataStructures/doublyLinkedList.zig` -> **99.9994%** Exposure
- `dataStructures/queue.zig` -> **99.9967%** Exposure
- `search/redBlackTrees.zig` -> **99.9908%** Exposure
- `math/chineseRemainderTheorem.zig` -> **99.9849%** Exposure
- `dataStructures/stack.zig` -> **99.978%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `dataStructures/lruCache.zig` -> **4** Orphaned Functions | **9** Duplicates
- `tiger_style/knapsack_tiger.zig` -> **0** Orphaned Functions | **4** Duplicates
- `dataStructures/doublyLinkedList.zig` -> **2** Orphaned Functions | **0** Duplicates
- `numerical_methods/newton_raphson_root.zig` -> **0** Orphaned Functions | **2** Duplicates
- `build.zig` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `53` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `dataStructures/lruCache.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.77)
- **Top Global Matches:** file_cluster_12: 8.77, file_cluster_4: 9.389, file_cluster_5: 9.814
- **Magnitude:** 942.48 | **LOC:** 1043 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (67.6%), Guard Balance (formerly Safety Score) (51.3%)
- **Documentation Coverage:** 81.1966% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `IntrusiveHashMap` **(Many-Argument Workhorses)** (Impact: 135.7)
  * `HashMap` **(Many-Argument Workhorses)** (Impact: 91.2)
  * `DoublyLinkedDeque` **(Many-Argument Workhorses)** (Impact: 53.1)
    * *Intent:* /// A double-ended doubly-linked list (doubly-linked deque). Keeps track of two pointers: one head p...
  * `getOrPutContext` **(Many-Argument Workhorses)** (Impact: 30.9)
  * `getOrPutContext` **(Many-Argument Workhorses)** (Impact: 23.6)
    * *Intent:* /// Get or put a value at a provided key. If the key exists, the key is moved /// to the head of the...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 67 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 212
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 132`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 78`, Duplicated Logic `duplicate_logic: 9`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 62`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 129`, Documentation Blocks `doc: 28`, Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `concurrency/threads/ThreadPool.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.426)
- **Top Global Matches:** file_cluster_12: 9.426, file_cluster_4: 9.88, file_cluster_7: 10.597
- **Magnitude:** 494.6 | **LOC:** 1057 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (69.3%), Guard Balance (formerly Safety Score) (59.2%)
- **Documentation Coverage:** 43.5897% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `notifySlow` **(Type Conversions)** (Impact: 33.4)
  * `wait` **(Type Conversions)** (Impact: 31.5)
  * `pop` **(Defensive Guards)** (Impact: 23.6)
    * *Intent:* /// Try to dequeue a Node/Task from the ThreadPool. /// Spurious reports of dequeue() returning empt...
  * `push` **(Many-Argument Workhorses)** (Impact: 16.8)
  * `steal` **(Many-Argument Workhorses)** (Impact: 15.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 47 instances
* *Async & Concurrency (weighted view):* 32
* *State Mutation (weighted view):* 158
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 109`, Structural Keywords (return/def/void/export) `structural_boundaries: 126`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 64`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 17`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 56`, Documentation Blocks `doc: 49`, Test Assertions `test: 14`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tiger_style/skip_list.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.975)
- **Top Global Matches:** file_cluster_4: 6.975, file_cluster_12: 10.563, file_cluster_15: 11.553
- **Magnitude:** 263.5 | **LOC:** 511 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (39.8%), Complexity Load (formerly Cognitive Load) (26.5%)
- **Documentation Coverage:** 4.7619% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SkipList` **(Many-Argument Workhorses)** (Impact: 74.5)
    * *Intent:* /// Skip List - ordered map
  * `remove` **(Many-Argument Workhorses)** (Impact: 27.1)
    * *Intent:* /// Remove key from skip list
  * `insert` **(Many-Argument Workhorses)** (Impact: 25.4)
    * *Intent:* /// Insert key-value pair
  * `get` **(Compute Cores)** (Impact: 11.6)
    * *Intent:* /// Search for key
  * `validate` **(Defensive Guards)** (Impact: 7.0)
    * *Intent:* /// Validate skip list invariants
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 24 instances
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 27`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 74`, Documentation Blocks `doc: 28`, Test Assertions `test: 10`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tiger_style/robin_hood_hash.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.811)
- **Top Global Matches:** file_cluster_4: 7.811, file_cluster_12: 8.992, file_cluster_15: 11.1
- **Magnitude:** 230.5 | **LOC:** 510 | **CtrlFlow:** 10.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (43.4%), Complexity Load (formerly Cognitive Load) (11.3%)
- **Documentation Coverage:** 2.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `RobinHoodHashMap` **(Many-Argument Workhorses)** (Impact: 73.3)
    * *Intent:* /// Robin Hood Hash Table
  * `put` **(Many-Argument Workhorses)** (Impact: 14.8)
    * *Intent:* /// Insert key-value pair
  * `remove` **(Compute Cores)** (Impact: 10.2)
    * *Intent:* /// Remove key from map
  * `get` **(Compute Cores)** (Impact: 10.1)
    * *Intent:* /// Get value for key
  * `backshift` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* /// Backshift entries after removal
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 23`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Documentation Blocks `doc: 29`, Test Assertions `test: 12`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `search/binarySearchTree.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.445)
- **Top Global Matches:** file_cluster_4: 7.445, file_cluster_15: 9.045, file_cluster_16: 10.13
- **Magnitude:** 181.06 | **LOC:** 285 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (72.7%), Guard Balance (formerly Safety Score) (30.9%), Complexity Load (formerly Cognitive Load) (21.6%), Connectivity (formerly Api Exposure) (8.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BinarySearchTree` **(Defensive Guards)** (Impact: 54.5)
    * *Intent:* // Returns a binary search tree instance. // Arguments: // T: the type of the info(i.e. i32, i16, u3...
  * `_remove` **(Defensive Guards)** (Impact: 29.6)
  * `_search` **(Defensive Guards)** (Impact: 11.1)
  * `_insert` **(Defensive Guards)** (Impact: 10.7)
  * `_inorder` **(Defensive Guards)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 8`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 54`, Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `dataStructures/doublyLinkedList.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.702)
- **Top Global Matches:** file_cluster_4: 6.702, file_cluster_6: 10.046, file_cluster_15: 11.568
- **Magnitude:** 157.14 | **LOC:** 227 | **CtrlFlow:** 13.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.1%), Guard Balance (formerly Safety Score) (54.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DoublyLinkedList` **(Compute Cores)** (Impact: 37.1)
    * *Intent:* // Returns a doubly linked list instance. // Arguments: // T: the type of the info(i.e. i32, i16, u3...
  * `remove` **(Compute Cores)** (Impact: 11.6)
    * *Intent:* // Function that removes elements from the list // Runs in O(n) // Arguments: // key: T - the key to...
  * `search` **(Defensive Guards)** (Impact: 7.7)
    * *Intent:* // Function to search if a key exists in the list // Runs in O(n) // Arguments: // key: T - the key ...
  * `popBack` **(Compute Cores)** (Impact: 6.6)
    * *Intent:* // Function that removes the back of the list // Runs in O(1)
  * `pushBack` **(Defensive Guards)** (Impact: 5.9)
    * *Intent:* // Function that inserts elements to the tail of the list // Runs in O(1) // Arguments: // key: T - ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 23`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tiger_style/vsr_consensus.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.987)
- **Top Global Matches:** file_cluster_12: 6.987, file_cluster_15: 7.424, file_cluster_2: 9.025
- **Magnitude:** 152.74 | **LOC:** 529 | **CtrlFlow:** 4.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (43.4%), Connectivity (formerly Api Exposure) (10.4%)
- **Documentation Coverage:** 6.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `receiveStartViewChange` **(Many-Argument Workhorses)** (Impact: 13.6)
    * *Intent:* /// Receive start-view-change message
  * `receiveDoViewChange` **(Many-Argument Workhorses)** (Impact: 8.0)
    * *Intent:* /// Receive do-view-change message
  * `commitUpTo` **(Type Conversions)** (Impact: 5.9)
    * *Intent:* /// Commit operations up to op_num
  * `receiveStartView` **(State Mutators)** (Impact: 5.9)
    * *Intent:* /// Receive start-view message (followers)
  * `init` **(Compute Cores)** (Impact: 5.5)
    * *Intent:* /// Initialize VSR replica
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 56
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 30`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 45`, Test Assertions `test: 11`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tiger_style/ring_buffer.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.415)
- **Top Global Matches:** file_cluster_15: 6.415, file_cluster_12: 7.31, file_cluster_16: 8.759
- **Magnitude:** 127.58 | **LOC:** 472 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (79.3%), Guard Balance (formerly Safety Score) (22.5%), Connectivity (formerly Api Exposure) (9.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `RingBuffer` **(Many-Argument Workhorses)** (Impact: 33.7)
    * *Intent:* /// Ring buffer with fixed capacity /// Generic over element type T and capacity
  * `push` **(Compute Cores)** (Impact: 6.6)
    * *Intent:* /// Push element to back of buffer /// Returns error if buffer is full (fail-fast)
  * `peekBack` **(Compute Cores)** (Impact: 6.4)
    * *Intent:* /// Peek at back element (most recently pushed) /// Returns error if buffer is empty
  * `get` **(Compute Cores)** (Impact: 6.1)
    * *Intent:* /// Get element at index (0 = front, count-1 = back) /// Returns error if index out of bounds
  * `pop` **(Compute Cores)** (Impact: 5.7)
    * *Intent:* /// Pop element from front of buffer /// Returns error if buffer is empty (fail-fast)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 105`, Documentation Blocks `doc: 33`, Test Assertions `test: 15`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `search/redBlackTrees.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.427)
- **Top Global Matches:** file_cluster_4: 8.427, file_cluster_6: 10.169, file_cluster_15: 13.535
- **Magnitude:** 124.9 | **LOC:** 146 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.0%), Guard Balance (formerly Safety Score) (51.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Tree` **(Defensive Guards)** (Impact: 31.2)
  * `insertNode` **(Defensive Guards)** (Impact: 27.6)
  * `search` **(Defensive Guards)** (Impact: 11.0)
  * `isRed` **(Defensive Guards)** (Impact: 3.1)
  * `insert` **(Defensive Guards)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 6 instances
* *Amplified Cascading Flux:* 10 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Test Assertions `test: 5`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tiger_style/knapsack_tiger.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.541)
- **Top Global Matches:** file_cluster_12: 7.541, file_cluster_7: 9.38, file_cluster_15: 10.423
- **Magnitude:** 117.52 | **LOC:** 444 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.9%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (70.6%), Guard Balance (formerly Safety Score) (45.3%)
- **Documentation Coverage:** 20.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `knapsack` **(Many-Argument Workhorses)** (Impact: 32.8)
    * *Intent:* /// Solve 0/1 knapsack problem using dynamic programming /// Returns maximum value achievable within...
  * `knapsackWithItems` **(Many-Argument Workhorses)** (Impact: 29.4)
    * *Intent:* /// Solve knapsack and also return which items to include /// Returns tuple of (max_value, selected_...
  * `set` **(Type Conversions)** (Impact: 3.0)
  * `set` **(Type Conversions)** (Impact: 3.0)
  * `get` **(Type Conversions)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 8 instances
* *Amplified Cascading Flux:* 9 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 12`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 20`, Test Assertions `test: 12`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `dataStructures/trie.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.196)
- **Top Global Matches:** file_cluster_15: 7.196, file_cluster_0: 7.409, file_cluster_12: 7.658
- **Magnitude:** 115.72 | **LOC:** 204 | **CtrlFlow:** 7.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (90.7%), Guard Balance (formerly Safety Score) (42.2%), Debt Markers (formerly Tech Debt) (12.8%), Connectivity (formerly Api Exposure) (9.0%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Trie` **(Defensive Guards)** (Impact: 19.4)
  * `apply` **(Many-Argument Workhorses)** (Impact: 12.3)
    * *Intent:* /// Apply a function to every node in the trie. /// If `top_down = true`, apply the function before ...
  * `TrieIterator` **(Defensive Guards)** (Impact: 8.8)
    * *Intent:* /// Interface to traverse the trie
  * `add_string` **(Defensive Guards)** (Impact: 8.8)
    * *Intent:* /// Add a string to the trie, assigning newly created node's data with `new_value`
  * `go_to_child` **(Defensive Guards)** (Impact: 5.6)
    * *Intent:* /// Returns an optional iterator pointing to the child following the `char` edge
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 12`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 10`, Test Assertions `test: 5`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tiger_style/raft_consensus.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.682)
- **Top Global Matches:** file_cluster_12: 6.682, file_cluster_15: 8.271, file_cluster_7: 9.103
- **Magnitude:** 113.08 | **LOC:** 515 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (92.9%), Guard Balance (formerly Safety Score) (42.0%), Connectivity (formerly Api Exposure) (10.2%), Complexity Load (formerly Cognitive Load) (6.6%)
- **Documentation Coverage:** 8.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init` **(Compute Cores)** (Impact: 5.5)
    * *Intent:* /// Initialize a new Raft node
  * `receiveVote` **(State Mutators)** (Impact: 5.0)
    * *Intent:* /// Receive vote in election
  * `appendEntry` **(Type Conversions)** (Impact: 4.9)
    * *Intent:* /// Append entry to log (leader only)
  * `startElection` **(State Mutators)** (Impact: 4.3)
    * *Intent:* /// Start election (transition to candidate)
  * `commitUpTo` **(State Mutators)** (Impact: 4.1)
    * *Intent:* /// Commit entries up to index
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 21`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 43`, Test Assertions `test: 12`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tiger_style/two_phase_commit.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.253)
- **Top Global Matches:** file_cluster_15: 6.253, file_cluster_12: 7.035, file_cluster_16: 8.237
- **Magnitude:** 113.08 | **LOC:** 408 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (93.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (42.5%), Complexity Load (formerly Cognitive Load) (10.7%)
- **Documentation Coverage:** 21.875% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decide` **(Compute Cores)** (Impact: 9.8)
    * *Intent:* /// Decide commit or abort based on votes
  * `recordVote` **(Many-Argument Workhorses)** (Impact: 7.2)
    * *Intent:* /// Record participant vote
  * `init` **(Many-Argument Workhorses)** (Impact: 5.5)
    * *Intent:* /// Initialize coordinator
  * `isTimedOut` **(Parameter Forwarders)** (Impact: 3.8)
    * *Intent:* /// Check if transaction timed out
  * `commit` **(Compute Cores)** (Impact: 3.7)
    * *Intent:* /// Commit transaction
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 32`, Test Assertions `test: 9`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tiger_style/merge_sort_tiger.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.025)
- **Top Global Matches:** file_cluster_12: 9.025, file_cluster_7: 9.207, file_cluster_5: 9.648
- **Magnitude:** 99.92 | **LOC:** 373 | **CtrlFlow:** 9.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.0%), Complexity Load (formerly Cognitive Load) (10.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `merge` **(Many-Argument Workhorses)** (Impact: 21.3)
    * *Intent:* /// Merge two sorted subarrays from A into B /// Merges A[begin..middle) with A[middle..end) into B[...
  * `sort` **(Many-Argument Workhorses)** (Impact: 17.5)
    * *Intent:* /// Tiger Style merge sort - sorts array A using work buffer B /// Both arrays must have identical l...
  * `isSorted` **(Type Conversions)** (Impact: 7.8)
    * *Intent:* /// Verify array is sorted in ascending order
  * `copyArray` **(Many-Argument Workhorses)** (Impact: 6.5)
    * *Intent:* /// Copy elements from A to B in range [begin, end)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 14`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 17`, Test Assertions `test: 14`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tiger_style/time_simulation.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.091)
- **Top Global Matches:** file_cluster_12: 7.091, file_cluster_7: 8.046, file_cluster_5: 9.905
- **Magnitude:** 99.22 | **LOC:** 428 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.1%), Guard Balance (formerly Safety Score) (49.3%), Connectivity (formerly Api Exposure) (8.5%), Complexity Load (formerly Cognitive Load) (7.9%)
- **Documentation Coverage:** 3.8462% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tick` **(Many-Argument Workhorses)** (Impact: 15.3)
    * *Intent:* /// Advance time and process all events up to target timestamp /// Returns number of events processe...
  * `schedule` **(Many-Argument Workhorses)** (Impact: 13.6)
    * *Intent:* /// Schedule an event at absolute timestamp /// Returns event ID for cancellation, or 0 if queue ful...
  * `cancel` **(Compute Cores)** (Impact: 7.7)
    * *Intent:* /// Cancel a scheduled event by ID
  * `init` **(I/O & Config Routines)** (Impact: 3.2)
    * *Intent:* /// Initialize clock at time zero
  * `testCallback` **(Type Conversions)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 36`, Test Assertions `test: 7`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `build.zig` (ZIG | Tier 1)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.837)
- **Top Global Matches:** file_cluster_3: 7.837, file_cluster_8: 20.936, file_cluster_6: 33.64
- **Magnitude:** 90.6 | **LOC:** 362 | **CtrlFlow:** 13.1% | **Authorship Centralization:** 60.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (10.0%), Complexity Load (formerly Cognitive Load) (7.8%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build` **(I/O & Config Routines)** (Impact: 79.9)
  * `buildAlgorithm` **(State Mutators)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `dataStructures/heap.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.132)
- **Top Global Matches:** file_cluster_15: 6.132, file_cluster_16: 8.525, file_cluster_0: 8.778
- **Magnitude:** 87.24 | **LOC:** 153 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (35.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (30.3%)
- **Documentation Coverage:** 16.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Heap` **(Compute Cores)** (Impact: 25.5)
    * *Intent:* /// Returns a Heap type. /// Arguments: /// T: the type of the elements /// compare: function that r...
  * `siftDown` **(Compute Cores)** (Impact: 13.3)
  * `siftUp` **(Compute Cores)** (Impact: 5.8)
  * `extract` **(Compute Cores)** (Impact: 4.9)
    * *Intent:* /// Extract the top element from the heap /// Runs in O(log n)
  * `peek` **(Parameter Forwarders)** (Impact: 3.0)
    * *Intent:* /// Peek at the top element of the heap (min/max depending on compare) /// Runs in O(1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 5 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 13`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `dataStructures/queue.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.292)
- **Top Global Matches:** file_cluster_15: 7.292, file_cluster_16: 8.354, file_cluster_2: 8.57
- **Magnitude:** 70.8 | **LOC:** 125 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (47.9%), Guard Balance (formerly Safety Score) (30.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (30.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `queue` **(Compute Cores)** (Impact: 16.3)
    * *Intent:* // Returns a queue instance. // Arguments: // T: the type of the info(i.e. i32, i16, u8, etc...) // ...
  * `pop` **(Compute Cores)** (Impact: 6.5)
    * *Intent:* // Function that removes the front of the queue (dequeue) // Runs in O(1) // Returns an EmptyList er...
  * `push` **(Defensive Guards)** (Impact: 5.9)
    * *Intent:* // Function that inserts elements to the queue (enqueue) // Runs in O(1) // Arguments: // key: T - t...
  * `front` **(Compute Cores)** (Impact: 4.4)
    * *Intent:* // Function that returns the front of the queue // Runs in O(1) // Returns an EmptyList error if the...
  * `destroy` **(Defensive Guards)** (Impact: 3.0)
    * *Intent:* // Function that destroys the allocated memory of the whole queue
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `machine_learning/k_means_clustering.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.096)
- **Top Global Matches:** file_cluster_15: 6.096, file_cluster_12: 6.61, file_cluster_2: 7.899
- **Magnitude:** 61.86 | **LOC:** 135 | **CtrlFlow:** 8.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Guard Balance (formerly Safety Score) (51.0%), Complexity Load (formerly Cognitive Load) (23.9%), Connectivity (formerly Api Exposure) (2.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `KMeans` **(Defensive Guards)** (Impact: 15.5)
  * `calculateNearest` **(Defensive Guards)** (Impact: 5.8)
  * `eq` **(Parameter Forwarders)** (Impact: 3.6)
  * `eq` **(Parameter Forwarders)** (Impact: 3.6)
  * `distanceSquared` **(Parameter Forwarders)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 8`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `dataStructures/stack.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.323)
- **Top Global Matches:** file_cluster_15: 7.323, file_cluster_16: 8.382, file_cluster_0: 8.573
- **Magnitude:** 60.6 | **LOC:** 125 | **CtrlFlow:** 7.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (36.5%), Guard Balance (formerly Safety Score) (29.0%), Connectivity (formerly Api Exposure) (8.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `stack` **(Compute Cores)** (Impact: 13.2)
    * *Intent:* // Returns a stack instance. // Arguments: // T: the type of the info(i.e. i32, i16, u8, etc...) // ...
  * `push` **(Defensive Guards)** (Impact: 5.9)
    * *Intent:* // Function that inserts elements to the stack // Runs in O(1) // Arguments: // key: T - the key to ...
  * `top` **(Compute Cores)** (Impact: 4.4)
    * *Intent:* // Function that returns the top of the stack // Runs in O(1) // Returns an EmptyList error if the l...
  * `pop` **(Compute Cores)** (Impact: 3.4)
    * *Intent:* // Function that removes the top of the stack // Runs in O(1) // Returns an EmptyList error if the l...
  * `destroy` **(Defensive Guards)** (Impact: 3.0)
    * *Intent:* // Function that destroys the allocated memory of the whole stack
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sort/mergeSort.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.155)
- **Top Global Matches:** file_cluster_15: 6.155, file_cluster_16: 8.044, file_cluster_2: 8.1
- **Magnitude:** 44.94 | **LOC:** 105 | **CtrlFlow:** 13.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.4%), Guard Balance (formerly Safety Score) (45.1%), Complexity Load (formerly Cognitive Load) (23.6%), Connectivity (formerly Api Exposure) (3.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `merge` **(Many-Argument Workhorses)** (Impact: 15.4)
  * `splitMerge` **(Parameter Forwarders)** (Impact: 4.9)
  * `copyArray` **(Parameter Forwarders)** (Impact: 4.8)
  * `sort` **(State Mutators)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sort/radixSort.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.989)
- **Top Global Matches:** file_cluster_12: 6.989, file_cluster_15: 9.022, file_cluster_7: 9.414
- **Magnitude:** 44.94 | **LOC:** 118 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.0%), Guard Balance (formerly Safety Score) (42.3%), Complexity Load (formerly Cognitive Load) (21.2%), Connectivity (formerly Api Exposure) (5.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `countingSort` **(Type Conversions)** (Impact: 13.2)
  * `sort` **(Defensive Guards)** (Impact: 7.0)
  * `max` **(Compute Cores)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 5 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Test Assertions `test: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sort/heapSort.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.431)
- **Top Global Matches:** file_cluster_9: 6.431, file_cluster_15: 7.822, file_cluster_16: 8.526
- **Magnitude:** 38.98 | **LOC:** 134 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (90.2%), Guard Balance (formerly Safety Score) (38.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (30.3%), Complexity Load (formerly Cognitive Load) (18.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `heapify` **(Compute Cores)** (Impact: 17.2)
    * *Intent:* // To heapify a subtree rooted with node i which is // an index in arr[]. n is size of heap
  * `sort` **(Compute Cores)** (Impact: 6.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Test Assertions `test: 16`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `dynamicProgramming/editDistance.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 13.092)
- **Top Global Matches:** file_cluster_7: 13.092, file_cluster_9: 13.474, file_cluster_12: 13.818
- **Magnitude:** 38.34 | **LOC:** 77 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (78.1%), Complexity Load (formerly Cognitive Load) (44.3%), Connectivity (formerly Api Exposure) (3.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `minDist` **(Type Conversions)** (Impact: 24.3)
    * *Intent:* // Function that computes the minimum distance(or operations) to make 2 strings equal // Well known ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `dynamicProgramming/longestIncreasingSubsequence.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.953)
- **Top Global Matches:** file_cluster_9: 6.953, file_cluster_15: 8.505, file_cluster_16: 9.293
- **Magnitude:** 34.06 | **LOC:** 69 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 17.905; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (47.9%), Complexity Load (formerly Cognitive Load) (39.2%), Connectivity (formerly Api Exposure) (5.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lowerBound` **(Compute Cores)** (Impact: 11.3)
    * *Intent:* // Function that returns the lower bound in O(logn)
  * `lis` **(Defensive Guards)** (Impact: 7.8)
    * *Intent:* // Function that returns the length of the longest increasing subsequence of an array // Runs in O(n...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 17.905
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

*No file sits within 2% of a second archetype -- no mixed-responsibility candidates.*

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `concurrency/threads/ThreadPool.zig` -> **Andrew S Erwin** (100.0% isolated ownership) | Magnitude: 494.6
- `dataStructures/heap.zig` -> **Weizhao Wang** (100.0% isolated ownership) | Magnitude: 87.24
- `dataStructures/queue.zig` -> **Weizhao Wang** (100.0% isolated ownership) | Magnitude: 70.8

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `dataStructures/doublyLinkedList.zig` -> **Severity: 1790.5** (Blast Radius: 17.905 * Doc Risk: 100.0%)
- `dataStructures/linkedList.zig` -> **Severity: 1790.5** (Blast Radius: 17.905 * Doc Risk: 100.0%)
- `dataStructures/queue.zig` -> **Severity: 1790.5** (Blast Radius: 17.905 * Doc Risk: 100.0%)
- `dataStructures/stack.zig` -> **Severity: 1790.5** (Blast Radius: 17.905 * Doc Risk: 100.0%)
- `dynamicProgramming/coinChange.zig` -> **Severity: 1790.5** (Blast Radius: 17.905 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 673 call pairs -- scoped 18.0%, unique 0.0%, ambiguous 8.5%, external 73.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| zig | 673 | 18.0% | 0.0% | 8.5% | 73.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 45 source files by call graph, 0 headers by include count, 10 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `sort/radixSort.zig` | 3 | 4 | 0 |
| `dataStructures/lruCache.zig` | 1 | 2 | 5 |
| `tiger_style/ring_buffer.zig` | 1 | 3 | 0 |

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
