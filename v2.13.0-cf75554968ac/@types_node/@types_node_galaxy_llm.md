# ARCHITECTURAL_BRIEF: @types_node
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
- **Scope:** 86 analyzed artifact(s), 14171 LOC.
- **Load-bearing artifact:** `node/assert.d.ts` -- 3 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `node/process.d.ts` -- pulls in 111 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `node/fs.d.ts` at magnitude 53.68 (structural weight, not risk).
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
| Total Artifacts | 89 |
| Analyzed Artifacts (Scanned) | 86 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 3 |
| Total LOC | 14171 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 96.6% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.0162 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0622 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.0 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 84 | 14171 | 97.7% |
| MARKDOWN | 1 | 0 | 1.2% |
| PLAINTEXT | 1 | 0 | 1.2% |

## 4.1 SOURCE ENCODINGS
All 86 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 30%, State Mutators Files 20%, Declarative / Non-Code 14%, Generic / Templated Code Files 12%, Compute Cores Files 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 84 | 97.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 2.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 3*

**Composition by Extension & Reason:**
- `.ts`: 1x Excluded (Machine-Generated Source Code Signature: 4402 LOC), 1x Excluded (Machine-Generated Source Code Signature: 198 LOC)
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 38.3 | 8.5 | 6.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 39.3 | 48.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 24.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 35.7 | 2.7 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 97.3 | 46.6 | 47.7 | 35.7 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 26.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 59.9 | 2.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 5.5 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 25.5 | 3.9 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 49.4 | 0.6 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1 | 1 | 0 | `node/util.d.ts` |
| cleanup | 23 | 14 | 1 | `node/fs.d.ts` |
| guards | 704 | 48 | 28 | `node/quic.d.ts` |
| danger | 927 | 54 | 25 | `node/stream.d.ts` |
| concurrency | 549 | 37 | 15 | `node/fs/promises.d.ts` |
| connectivity | 1182 | 80 | 29 | `node/util.d.ts` |
| io | 21 | 5 | 0 | `node/cluster.d.ts` |
| crypto | 14 | 9 | 0 | `node/process.d.ts` |
| ipc | 59 | 4 | 0 | `node/cluster.d.ts` |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 83 | 18 | 3 | `node/events.d.ts` |
| tests | 16 | 5 | 0 | `node/test.d.ts` |
| docs | 3083 | 64 | 91 | `node/fs.d.ts` |
| debt | 552 | 31 | 14 | `node/http2.d.ts` |
| mutation | 418 | 61 | 13 | `node/crypto.d.ts` |
| dead_code | 5 | 4 | 0 | `node/vm.d.ts` |
| credential | 1 | 1 | 0 | `node/tls.d.ts` |
| threat | 8 | 3 | 0 | `node/buffer.d.ts` |
| ml_ai | 1 | 1 | 0 | `node/test/reporters.d.ts` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.1325**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `node/cluster.d.ts` (Hits: 11)
- `node/fs/promises.d.ts` (Hits: 6)
- `node/http2.d.ts` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **assert.d.ts** (`node/assert.d.ts`) — 3 inbound connections
2. **strict.d.ts** (`node/assert/strict.d.ts`) — 3 inbound connections
3. **async_hooks.d.ts** (`node/async_hooks.d.ts`) — 3 inbound connections
4. **buffer.d.ts** (`node/buffer.d.ts`) — 3 inbound connections
5. **child_process.d.ts** (`node/child_process.d.ts`) — 3 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **process.d.ts** (`node/process.d.ts`) — 111 outbound dependencies
2. **index.d.ts** (`node/ts5.6/index.d.ts`) — 80 outbound dependencies
3. **index.d.ts** (`node/ts5.7/index.d.ts`) — 80 outbound dependencies
4. **index.d.ts** (`node/index.d.ts`) — 79 outbound dependencies
5. **worker_threads.d.ts** (`node/worker_threads.d.ts`) — 10 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__promisify__` **(Generic / Templated Code)** (@ `node/fs.d.ts`) -> Impact: **12.7** | LOC: 10
  * *Intent:* /** * Asynchronously writes `buffer` to the file referenced by the supplied file descriptor. * @param fd A file descriptor. * @param offset The part o...
- `compare` **(Many-Argument Workhorses)** (@ `node/buffer.d.ts`) -> Impact: **12.6** | LOC: 7
  * *Intent:* * console.log(buf1.compare(buf2, 0, 6, 4)); * // Prints: -1 * console.log(buf1.compare(buf2, 5, 6, 5)); * // Prints: 1 * ``` * * `ERR_OUT_OF_RANGE` is...
- `listen` **(Compute Cores)** (@ `node/net.d.ts`) -> Impact: **11.2** | LOC: 1
  * *Intent:* * after a certain amount of time: * * ```js * server.on('error', (e) => { * if (e.code === 'EADDRINUSE') { * console.error('Address in use, retrying.....
- `stringify` **(Compute Cores)** (@ `node/querystring.d.ts`) -> Impact: **11.2** | LOC: 1
  * *Intent:* * By default, characters requiring percent-encoding within the query string will * be encoded as UTF-8\. If an alternative encoding is required, then ...
- `writeFile` **(Many-Argument Workhorses)** (@ `node/fs/promises.d.ts`) -> Impact: **11.1** | LOC: 22
  * *Intent:* * * await promise; * } catch (err) { * // When a request is aborted - err is an AbortError * console.error(err); * } * ``` * * Aborting an ongoing req...
- `send` **(Many-Argument Workhorses)** (@ `node/dgram.d.ts`) -> Impact: **11.0** | LOC: 8
- `convertKey` **(Many-Argument Workhorses)** (@ `node/crypto.d.ts`) -> Impact: **10.1** | LOC: 7
  * *Intent:* * const uncompressedKey = ECDH.convertKey(compressedKey, * 'secp256k1', * 'hex', * 'hex', * 'uncompressed'); * * // The converted key and the uncompre...
- `traceCallback` **(Generic / Templated Code)** (@ `node/diagnostics_channel.d.ts`) -> Impact: **10.1** | LOC: 7
  * *Intent:* * // Then asyncStart can restore from that data it stored previously * channels.asyncStart.bindStore(myStore, (data) => { * return data.span; * }); * ...
- `writeSync` **(Many-Argument Workhorses)** (@ `node/fs.d.ts`) -> Impact: **10.1** | LOC: 7
  * *Intent:* /** * For detailed information, see the documentation of the asynchronous version of * @since v0.1.21 * @param [offset=0] * @param [length=buffer.byte...
- `write` **(Generic / Templated Code)** (@ `node/fs/promises.d.ts`) -> Impact: **9.4** | LOC: 9
  * *Intent:* * * It is unsafe to use `filehandle.write()` multiple times on the same file * without waiting for the promise to be fulfilled (or rejected). For this...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Generic / Templated Code**: generic / type-parameterized (templated) function
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `node` | 50 | 413.19 | 6.95% | 37.84% |
| `node/fs` | 1 | 20.63 | 23.33% | 42.05% |
| `node/web-globals` | 16 | 12.91 | 11.67% | 0.0% |
| `node/stream` | 3 | 8.13 | 13.26% | 33.33% |
| `node/ts5.7/compatibility` | 1 | 6.67 | 13.32% | 0.0% |
| `node/ts5.6/compatibility` | 1 | 6.26 | 13.54% | 0.0% |
| `node/dns` | 1 | 5.89 | 38.26% | 0.0% |
| `node/util` | 1 | 5.82 | 4.11% | 0.0% |
| `node/ts5.6` | 3 | 3.95 | 1.75% | 0.0% |
| `node/readline` | 1 | 2.12 | 12.45% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `node/fs.d.ts` -> **100.0%** Exposure
- `node/http.d.ts` -> **100.0%** Exposure
- `node/http2.d.ts` -> **100.0%** Exposure
- `node/stream.d.ts` -> **100.0%** Exposure
- `node/timers.d.ts` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `node/console.d.ts` -> **59.8688%** Exposure
- `node/constants.d.ts` -> **31.0026%** Exposure
- `node/path.d.ts` -> **31.0026%** Exposure
- `node/path/posix.d.ts` -> **31.0026%** Exposure
- `node/path/win32.d.ts` -> **31.0026%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `node/http2.d.ts` -> **0** Orphaned Functions | **112** Duplicates
- `node/fs.d.ts` -> **0** Orphaned Functions | **70** Duplicates
- `node/stream.d.ts` -> **0** Orphaned Functions | **54** Duplicates
- `node/http.d.ts` -> **0** Orphaned Functions | **50** Duplicates
- `node/crypto.d.ts` -> **0** Orphaned Functions | **49** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `node/tls.d.ts` -> **49.4048%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `300` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `node/fs.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.648)
- **Top Global Matches:** file_cluster_12: 7.648, file_cluster_5: 7.838, file_cluster_0: 8.786
- **Magnitude:** 53.68 | **LOC:** 4679 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (83.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (55.1%)
- **Documentation Coverage:** 16.0225% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__promisify__` **(Generic / Templated Code)** (Impact: 12.7)
    * *Intent:* /** * Asynchronously writes `buffer` to the file referenced by the supplied file descriptor. * @para...
  * `writeSync` **(Many-Argument Workhorses)** (Impact: 10.1)
    * *Intent:* /** * For detailed information, see the documentation of the asynchronous version of * @since v0.1.2...
  * `__promisify__` **(State Mutators)** (Impact: 7.5)
    * *Intent:* /** * Asynchronous readdir(3) - read a directory. * @param path A path to a file. If a URL is provid...
  * `readdirSync` **(State Mutators)** (Impact: 7.5)
    * *Intent:* /** * Reads the contents of the directory. * * See the POSIX [`readdir(3)`](http://man7.org/linux/ma...
  * `__promisify__` **(State Mutators)** (Impact: 7.4)
    * *Intent:* /** * Asynchronous readdir(3) - read a directory. * @param path A path to a file. If a URL is provid...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 232`, Structural Keywords (return/def/void/export) `structural_boundaries: 643`, Calls & Signatures With Arguments `args: 365`, Function Declarations `func_start: 343`, Class / Struct Declarations `class_start: 57`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, TODO / Stub Markers `planned_debt: 7`, Duplicated Logic `duplicate_logic: 70`
* *Architecture:* Public / Exported Surface `api: 41`, Async & Concurrency `concurrency: 72`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 360`, Immutability (const/readonly/final) `immutability_locks: 33`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` node:buffer, node:events, node:fs, promises, node:stream, node:url
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/crypto.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.5)
- **Top Global Matches:** file_cluster_0: 6.5, file_cluster_15: 8.586, file_cluster_16: 9.466
- **Magnitude:** 34.41 | **LOC:** 4066 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (49.5%)
- **Documentation Coverage:** 19.7578% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `convertKey` **(Many-Argument Workhorses)** (Impact: 10.1)
    * *Intent:* * const uncompressedKey = ECDH.convertKey(compressedKey, * 'secp256k1', * 'hex', * 'hex', * 'uncompr...
  * `computeSecret` **(State Mutators)** (Impact: 6.2)
    * *Intent:* /** * Computes the shared secret using `otherPublicKey` as the other * party's public key and return...
  * `randomFillSync` **(Generic / Templated Code)** (Impact: 6.0)
    * *Intent:* * * const b = new DataView(new ArrayBuffer(10)); * console.log(Buffer.from(randomFillSync(b).buffer,...
  * `getPublicKey` **(Compute Cores)** (Impact: 5.2)
    * *Intent:* /** * The `format` argument specifies point encoding and can be `'compressed'` or `'uncompressed'`. ...
  * `createCipheriv` **(State Mutators)** (Impact: 4.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 166`, Structural Keywords (return/def/void/export) `structural_boundaries: 418`, Calls & Signatures With Arguments `args: 256`, Function Declarations `func_start: 255`, Class / Struct Declarations `class_start: 110`
* *Risk/State:* TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 49`
* *Architecture:* Public / Exported Surface `api: 46`, Async & Concurrency `concurrency: 34`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 225`, Immutability (const/readonly/final) `immutability_locks: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` node:buffer, node:crypto, node:stream, node:tls
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/http2.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.396)
- **Top Global Matches:** file_cluster_5: 7.396, file_cluster_12: 10.463, file_cluster_7: 10.588
- **Magnitude:** 27.97 | **LOC:** 2481 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (55.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 43.2104% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `goaway` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* /** * Transmits a `GOAWAY` frame to the connected peer _without_ shutting down the`Http2Session`. * ...
  * `pushStream` **(Generic / Templated Code)** (Impact: 6.2)
  * `respondWithFD` **(Compute Cores)** (Impact: 6.2)
    * *Intent:* * 'last-modified': stat.mtime.toUTCString(), * 'content-type': 'text/plain; charset=utf-8', * }; * s...
  * `respondWithFile` **(Compute Cores)** (Impact: 6.2)
    * *Intent:* * ```js * import http2 from 'node:http2'; * const server = http2.createServer(); * server.on('stream...
  * `connect` **(Compute Cores)** (Impact: 6.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 138`, Structural Keywords (return/def/void/export) `structural_boundaries: 583`, Calls & Signatures With Arguments `args: 256`, Function Declarations `func_start: 223`, Class / Struct Declarations `class_start: 37`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 77`, Duplicated Logic `duplicate_logic: 112`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 28`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 116`, Immutability (const/readonly/final) `immutability_locks: 55`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` node:buffer, node:events, node:fs, node:http, node:http2, node:net, node:stream, node:tls...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/test.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.27)
- **Top Global Matches:** file_cluster_5: 7.27, file_cluster_12: 9.654, file_cluster_7: 9.868
- **Magnitude:** 25.22 | **LOC:** 2276 | **CtrlFlow:** 37.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.5%), Concurrency Surface (formerly Concurrency) (98.7%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (51.1%)
- **Documentation Coverage:** 17.439% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test` **(Compute Cores)** (Impact: 8.1)
  * `suite` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* /** * The `suite()` function is imported from the `node:test` module. * @param name The name of the ...
  * `skip` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* /** * @since v20.13.0 */
  * `todo` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* /** * @since v20.13.0 */
  * `only` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* /** * @since v20.13.0 */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 197`, Structural Keywords (return/def/void/export) `structural_boundaries: 287`, Calls & Signatures With Arguments `args: 136`, Function Declarations `func_start: 117`, Class / Struct Declarations `class_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, State Mutation `state_mutation: 3`, TODO / Stub Markers `planned_debt: 30`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 44`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 236`, Test Assertions `test: 8`, Immutability (const/readonly/final) `immutability_locks: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` assert, node:assert, node:stream, reporters, node:url
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/stream.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 11.136)
- **Top Global Matches:** file_cluster_5: 11.136, file_cluster_14: 11.792, file_cluster_7: 13.241
- **Magnitude:** 25.11 | **LOC:** 1794 | **CtrlFlow:** 22.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (60.1%)
- **Documentation Coverage:** 32.6994% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write` **(Compute Cores)** (Impact: 8.1)
  * `reduce` **(Generic / Templated Code)** (Impact: 6.2)
  * `end` **(Compute Cores)** (Impact: 6.0)
  * `filter` **(Compute Cores)** (Impact: 5.4)
    * *Intent:* /** * This method allows filtering the stream. For each chunk in the stream the *fn* function will b...
  * `forEach` **(Generic / Templated Code)** (Impact: 5.4)
    * *Intent:* * This method allows iterating a stream. For each chunk in the stream the *fn* function will be call...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 135`, Structural Keywords (return/def/void/export) `structural_boundaries: 435`, Calls & Signatures With Arguments `args: 203`, Function Declarations `func_start: 172`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 163`, State Mutation `state_mutation: 2`, TODO / Stub Markers `planned_debt: 5`, Duplicated Logic `duplicate_logic: 54`
* *Architecture:* Public / Exported Surface `api: 33`, Async & Concurrency `concurrency: 17`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 91`, Immutability (const/readonly/final) `immutability_locks: 19`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` node:buffer, node:events, node:stream, promises, web
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/fs/promises.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.427)
- **Top Global Matches:** file_cluster_0: 6.427, file_cluster_15: 8.566, file_cluster_11: 9.384
- **Magnitude:** 20.63 | **LOC:** 1330 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (58.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 13.3929% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `writeFile` **(Many-Argument Workhorses)** (Impact: 11.1)
    * *Intent:* * * await promise; * } catch (err) { * // When a request is aborted - err is an AbortError * console...
  * `write` **(Generic / Templated Code)** (Impact: 9.4)
    * *Intent:* * * It is unsafe to use `filehandle.write()` multiple times on the same file * without waiting for t...
  * `read` **(Generic / Templated Code)** (Impact: 9.2)
    * *Intent:* /** * Reads data from the file and stores that in the given buffer. * * If the file is not modified ...
  * `write` **(Generic / Templated Code)** (Impact: 9.0)
  * `readdir` **(State Mutators)** (Impact: 7.4)
    * *Intent:* * ```js * import { readdir } from 'node:fs/promises'; * * try { * const files = await readdir(path);...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 102`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 87`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 26`, Async & Concurrency `concurrency: 76`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 78`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` node:buffer, node:events, node:fs, promises, node:readline, node:stream, web
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/buffer.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.353)
- **Top Global Matches:** file_cluster_15: 7.353, file_cluster_0: 7.595, file_cluster_12: 8.031
- **Magnitude:** 20.4 | **LOC:** 1811 | **CtrlFlow:** 43.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (78.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.0%)
- **Documentation Coverage:** 3.2214% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compare` **(Many-Argument Workhorses)** (Impact: 12.6)
    * *Intent:* * console.log(buf1.compare(buf2, 0, 6, 4)); * // Prints: -1 * console.log(buf1.compare(buf2, 5, 6, 5...
  * `copy` **(Compute Cores)** (Impact: 9.0)
    * *Intent:* * } * * buf.copy(buf, 0, 4, 10); * * console.log(buf.toString()); * // Prints: efghijghijklmnopqrstu...
  * `fill` **(Compute Cores)** (Impact: 9.0)
    * *Intent:* * console.log(buf.fill('a')); * // Prints: <Buffer 61 61 61 61 61> * console.log(buf.fill('aazz', 'h...
  * `toString` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* * const buf2 = Buffer.from('tést'); * * console.log(buf2.toString('hex')); * // Prints: 74c3a97374 *...
  * `slice` **(Compute Cores)** (Impact: 8.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 98`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 102`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 88`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` node:buffer, web
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/http.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.266)
- **Top Global Matches:** file_cluster_5: 7.266, file_cluster_12: 10.21, file_cluster_7: 10.262
- **Magnitude:** 18.14 | **LOC:** 2189 | **CtrlFlow:** 40.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (56.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 34.8057% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `writeHead` **(State Mutators)** (Impact: 6.2)
    * *Intent:* * res.setHeader('X-Foo', 'bar'); * res.writeHead(200, { 'Content-Type': 'text/plain' }); * res.end('...
  * `setTimeout` **(Compute Cores)** (Impact: 5.2)
    * *Intent:* /** * Sets the timeout value for sockets, and emits a `'timeout'` event on * the Server object, pass...
  * `setSocketKeepAlive` **(Compute Cores)** (Impact: 5.2)
    * *Intent:* /** * Once a socket is assigned to this request and is connected `socket.setKeepAlive()` will be cal...
  * `request` **(Parameter Forwarders)** (Impact: 4.2)
  * `get` **(Compute Cores)** (Impact: 4.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 257`, Structural Keywords (return/def/void/export) `structural_boundaries: 328`, Calls & Signatures With Arguments `args: 166`, Function Declarations `func_start: 146`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 44`, Duplicated Logic `duplicate_logic: 50`
* *Architecture:* Public / Exported Surface `api: 29`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 124`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` node:buffer, node:dns, node:events, node:http, node:net, node:stream, node:url, undici-types
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/util.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.818)
- **Top Global Matches:** file_cluster_5: 6.818, file_cluster_12: 10.05, file_cluster_7: 10.864
- **Magnitude:** 14.85 | **LOC:** 1688 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (93.7%), Connectivity (formerly Api Exposure) (81.1%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 25.5743% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inspect` **(Compute Cores)** (Impact: 9.0)
    * *Intent:* * // 1_000_000 * console.log(inspect(bigNumber, { numericSeparator: true })); * // 123_456_789n * co...
  * `deprecate` **(Generic / Templated Code)** (Impact: 6.8)
    * *Intent:* * * If the `--throw-deprecation` command-line flag is set, or the * `process.throwDeprecation` prope...
  * `getCallSites` **(Compute Cores)** (Impact: 5.2)
    * *Intent:* * // Line Number: 7 * // Column Number: 26 * * // Without sourceMap: * // Function Name: '' * // Scr...
  * `decode` **(Compute Cores)** (Impact: 5.2)
  * `styleText` **(State Mutators)** (Impact: 4.2)
    * *Intent:* * * ```js * console.log( * util.styleText(['red', 'green'], 'text'), // green * ); * ``` * * The spe...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 384`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 111`, Async & Concurrency `concurrency: 27`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 84`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` node:util, types
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/net.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.396)
- **Top Global Matches:** file_cluster_5: 7.396, file_cluster_12: 8.738, file_cluster_7: 9.437
- **Magnitude:** 14.5 | **LOC:** 953 | **CtrlFlow:** 46.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (82.9%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (58.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 14.3811% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `listen` **(Compute Cores)** (Impact: 11.2)
    * *Intent:* * after a certain amount of time: * * ```js * server.on('error', (e) => { * if (e.code === 'EADDRINU...
  * `write` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* /** * Sends data on the socket, with an explicit encoding for string data. * @since v0.1.90 * @param...
  * `listen` **(Compute Cores)** (Impact: 8.1)
  * `listen` **(Compute Cores)** (Impact: 8.1)
  * `end` **(Compute Cores)** (Impact: 6.0)
    * *Intent:* /** * Half-closes the socket, with one final chunk of data. * @since v0.1.90 * @param [encoding='utf...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 174`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 91`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 84`, Immutability (const/readonly/final) `immutability_locks: 23`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` node:buffer, node:dns, node:events, node:net, node:stream
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/zlib.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.418)
- **Top Global Matches:** file_cluster_15: 6.418, file_cluster_0: 6.876, file_cluster_11: 8.022
- **Magnitude:** 12.21 | **LOC:** 683 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (64.5%), Concurrency Surface (formerly Concurrency) (58.7%)
- **Documentation Coverage:** 4.6494% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `flush` **(Compute Cores)** (Impact: 5.2)
  * `crc32` **(Compute Cores)** (Impact: 3.5)
    * *Intent:* /** * Computes a 32-bit [Cyclic Redundancy Check](https://en.wikipedia.org/wiki/Cyclic_redundancy_ch...
  * `__promisify__` **(Generic / Templated Code)** (Impact: 3.5)
  * `brotliCompressSync` **(Compute Cores)** (Impact: 3.5)
    * *Intent:* /** * Compress a chunk of data with `BrotliCompress`. * @since v11.7.0, v10.16.0 */
  * `__promisify__` **(Generic / Templated Code)** (Impact: 3.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 73`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 72`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* Duplicated Logic `duplicate_logic: 22`
* *Architecture:* Public / Exported Surface `api: 26`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 68`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` node:buffer, node:stream, node:zlib
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/child_process.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.45)
- **Top Global Matches:** file_cluster_0: 6.45, file_cluster_15: 8.084, file_cluster_11: 8.768
- **Magnitude:** 11.1 | **LOC:** 1434 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (70.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.5%)
- **Documentation Coverage:** 39.6477% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(Compute Cores)** (Impact: 9.2)
  * `spawn` **(State Mutators)** (Impact: 6.2)
    * *Intent:* // overloads of spawn with 'args'
  * `spawnSync` **(State Mutators)** (Impact: 6.2)
  * `execFileSync` **(State Mutators)** (Impact: 6.2)
  * `send` **(Compute Cores)** (Impact: 6.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 88`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 76`, Class / Struct Declarations `class_start: 35`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 36`, Immutability (const/readonly/final) `immutability_locks: 38`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` node:buffer, node:child_process, node:dgram, node:events, node:net, node:stream, node:url
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/tls.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.653)
- **Top Global Matches:** file_cluster_5: 7.653, file_cluster_7: 9.754, file_cluster_12: 10.119
- **Magnitude:** 10.62 | **LOC:** 1204 | **CtrlFlow:** 32.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (59.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 26.1193% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `connect` **(Compute Cores)** (Impact: 9.2)
  * `connect` **(Compute Cores)** (Impact: 6.0)
  * `renegotiate` **(Compute Cores)** (Impact: 5.5)
    * *Intent:* * that is either an `Error` (if the request failed) or `null`. * * This method can be used to reques...
  * `listenerCount` **(Generic / Templated Code)** (Impact: 3.7)
  * `listenerCount` **(Generic / Templated Code)** (Impact: 3.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 179`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 86`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 24`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 119`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` node:buffer, node:crypto, node:net, node:tls, stream
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/process.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.364)
- **Top Global Matches:** file_cluster_5: 7.364, file_cluster_12: 7.694, file_cluster_7: 9.082
- **Magnitude:** 9.99 | **LOC:** 2176 | **CtrlFlow:** 11.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **111**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (56.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.1%)
- **Documentation Coverage:** 17.6999% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emitWarning` **(Compute Cores)** (Impact: 9.0)
  * `send` **(Compute Cores)** (Impact: 7.4)
    * *Intent:* /** * If Node.js is spawned with an IPC channel, the `process.send()` method can be * used to send m...
  * `emitWarning` **(Compute Cores)** (Impact: 6.0)
  * `writeReport` **(Compute Cores)** (Impact: 5.2)
    * *Intent:* /** * Writes a diagnostic report to a file. If filename is not provided, the default filename * incl...
  * `send` **(Compute Cores)** (Impact: 4.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 295`, Calls & Signatures With Arguments `args: 88`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 28`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 116`
* *Defense:* Documentation Blocks `doc: 114`, Immutability (const/readonly/final) `immutability_locks: 44`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` assert, strict, async_hooks, buffer, child_process, cluster, console, constants...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/worker_threads.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.002)
- **Top Global Matches:** file_cluster_5: 8.002, file_cluster_7: 9.728, file_cluster_12: 10.588
- **Magnitude:** 9.8 | **LOC:** 718 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (88.5%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (59.1%)
- **Documentation Coverage:** 36.928% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `postMessageToThread` **(Parameter Forwarders)** (Impact: 4.8)
  * `addEventListener` **(Generic / Templated Code)** (Impact: 4.2)
  * `addEventListener` **(Parameter Forwarders)** (Impact: 4.2)
  * `removeEventListener` **(Generic / Templated Code)** (Impact: 4.2)
  * `removeEventListener` **(Parameter Forwarders)** (Impact: 4.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 133`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 38`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 14`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` node:events, promises, node:perf_hooks, node:stream, web, node:url, node:v8, node:vm...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/dns.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.876)
- **Top Global Matches:** file_cluster_0: 6.876, file_cluster_15: 7.462, file_cluster_11: 8.683
- **Magnitude:** 9.69 | **LOC:** 923 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.7%), Concurrency Surface (formerly Concurrency) (96.6%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 37.9957% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setLocalAddress` **(Compute Cores)** (Impact: 5.2)
    * *Intent:* * The resolver instance will send its requests from the specified IP address. * This allows programs...
  * `__promisify__` **(Generic / Templated Code)** (Impact: 3.5)
  * `__promisify__` **(Compute Cores)** (Impact: 3.5)
  * `__promisify__` **(Compute Cores)** (Impact: 3.5)
  * `__promisify__` **(Compute Cores)** (Impact: 3.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 184`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 9`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 31`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 38`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` node:dns, promises
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/events.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.445)
- **Top Global Matches:** file_cluster_5: 10.445, file_cluster_14: 12.404, file_cluster_7: 12.982
- **Magnitude:** 7.49 | **LOC:** 1048 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (62.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.5%)
- **Documentation Coverage:** 20.8442% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `on` **(State Mutators)** (Impact: 4.2)
    * *Intent:* * for await (const event of on(ee, 'foo', { signal: ac.signal })) { * // The execution of this inner...
  * `on` **(State Mutators)** (Impact: 4.2)
  * `once` **(State Mutators)** (Impact: 4.2)
    * *Intent:* * } catch (error) { * if (error.name === 'AbortError') { * console.error('Waiting for the event was ...
  * `once` **(Compute Cores)** (Impact: 4.0)
  * `off` **(Compute Cores)** (Impact: 4.0)
    * *Intent:* /** * Node.js-specific alias for `eventTarget.removeEventListener()`. * @since v14.5.0 */
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 157`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, State Mutation `state_mutation: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 53`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` node:async_hooks, node:events
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/dgram.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.244)
- **Top Global Matches:** file_cluster_12: 6.244, file_cluster_7: 8.535, file_cluster_15: 8.611
- **Magnitude:** 7.04 | **LOC:** 565 | **CtrlFlow:** 34.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (62.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.0%)
- **Documentation Coverage:** 5.7525% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(Many-Argument Workhorses)** (Impact: 11.0)
  * `send` **(Compute Cores)** (Impact: 9.2)
    * *Intent:* * client.connect(41234, 'localhost', (err) => { * client.send(message, (err) => { * client.close(); ...
  * `bind` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* * console.log(`server got: ${msg} from ${rinfo.address}:${rinfo.port}`); * }); * * server.on('listen...
  * `send` **(Many-Argument Workhorses)** (Impact: 7.7)
  * `send` **(Compute Cores)** (Impact: 6.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 29`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` node:buffer, node:dgram, node:dns, node:events, node:net
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/ts5.7/compatibility/float16array.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.213)
- **Top Global Matches:** file_cluster_5: 9.213, file_cluster_7: 11.031, file_cluster_14: 11.088
- **Magnitude:** 6.67 | **LOC:** 73 | **CtrlFlow:** 37.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 11.416; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (97.3%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fill` **(Compute Cores)** (Impact: 6.0)
  * `slice` **(Generic / Templated Code)** (Impact: 5.2)
  * `subarray` **(Generic / Templated Code)** (Impact: 5.2)
  * `copyWithin` **(Compute Cores)** (Impact: 4.0)
  * `every` **(Compute Cores)** (Impact: 3.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`
* *Architecture:* Public / Exported Surface `api: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.416
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.011765
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `node/inspector.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 7.629)
- **Top Global Matches:** file_cluster_14: 7.629, file_cluster_7: 10.526, file_cluster_5: 13.38
- **Magnitude:** 6.36 | **LOC:** 270 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (86.8%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.2%)
- **Documentation Coverage:** 31.1029% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `open` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* /** * Activate inspector on host and port. Equivalent to `node --inspect=[[host:]port]`, but can be ...
  * `assert` **(Compute Cores)** (Impact: 3.5)
  * `count` **(Compute Cores)** (Impact: 2.9)
  * `countReset` **(Compute Cores)** (Impact: 2.9)
  * `profile` **(Compute Cores)** (Impact: 2.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`
* *Architecture:* Public / Exported Surface `api: 44`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 26`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` node:events, node:inspector
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/ts5.6/compatibility/float16array.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.262)
- **Top Global Matches:** file_cluster_5: 9.262, file_cluster_7: 9.944, file_cluster_14: 10.058
- **Magnitude:** 6.26 | **LOC:** 72 | **CtrlFlow:** 38.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 11.416; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (93.7%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fill` **(Compute Cores)** (Impact: 6.0)
  * `slice` **(Compute Cores)** (Impact: 5.2)
  * `subarray` **(Compute Cores)** (Impact: 5.2)
  * `copyWithin` **(Compute Cores)** (Impact: 4.0)
  * `findLast` **(Parameter Forwarders)** (Impact: 3.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`
* *Architecture:* Public / Exported Surface `api: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.416
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.011765
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `node/v8.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.426)
- **Top Global Matches:** file_cluster_12: 7.426, file_cluster_7: 7.433, file_cluster_5: 9.422
- **Magnitude:** 6.22 | **LOC:** 989 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (84.7%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (66.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `writeHeapSnapshot` **(Compute Cores)** (Impact: 5.2)
    * *Intent:* * if (message === 'heapdump') { * // Generate a heapdump for the worker * // and return the filename...
  * `addSerializeCallback` **(Compute Cores)** (Impact: 3.5)
    * *Intent:* /** * Add a callback that will be called when the Node.js instance is about to get serialized into a...
  * `addDeserializeCallback` **(Compute Cores)** (Impact: 3.5)
    * *Intent:* /** * Add a callback that will be called when the Node.js instance is deserialized from a snapshot. ...
  * `setDeserializeMainFunction` **(Compute Cores)** (Impact: 3.5)
    * *Intent:* /** * This sets the entry point of the Node.js application when it is deserialized from a snapshot. ...
  * `getCppHeapStatistics` **(Compute Cores)** (Impact: 2.9)
    * *Intent:* * type_names: [], * detail_level: 'brief', * }); * ``` * @since v22.15.0 * @param detailLevel **Defa...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 36`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 68`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` node:buffer, node:stream, node:v8
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/perf_hooks.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.787)
- **Top Global Matches:** file_cluster_12: 7.787, file_cluster_5: 8.223, file_cluster_7: 8.717
- **Magnitude:** 6.19 | **LOC:** 644 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (60.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 37.7678% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `markResourceTiming` **(Many-Argument Workhorses)** (Impact: 6.5)
  * `measure` **(Compute Cores)** (Impact: 6.0)
  * `eventLoopUtilization` **(State Mutators)** (Impact: 5.4)
    * *Intent:* /** * This is an alias of `perf_hooks.eventLoopUtilization()`. * * _This property is an extension by...
  * `eventLoopUtilization` **(State Mutators)** (Impact: 5.4)
    * *Intent:* * * Although the CPU is mostly idle while running this script, the value of * `utilization` is `1`. ...
  * `addEventListener` **(Generic / Templated Code)** (Impact: 4.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 9`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 50`, Immutability (const/readonly/final) `immutability_locks: 57`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` node:events, node:perf_hooks
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/dns/promises.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.886)
- **Top Global Matches:** file_cluster_0: 6.886, file_cluster_15: 10.258, file_cluster_11: 10.697
- **Magnitude:** 5.89 | **LOC:** 504 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (42.7%)
- **Documentation Coverage:** 12.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setLocalAddress` **(Compute Cores)** (Impact: 5.2)
    * *Intent:* * The resolver instance will send its requests from the specified IP address. * This allows programs...
  * `constructor` **(Compute Cores)** (Impact: 2.9)
  * `resolve` **(State Mutators)** (Impact: 2.3)
  * `lookupService` **(State Mutators)** (Impact: 2.1)
    * *Intent:* * If `address` is not a valid IP address, a `TypeError` will be thrown. * The `port` will be coerced...
  * `lookup` **(Generic / Templated Code)** (Impact: 1.8)
    * *Intent:* * dnsPromises.lookup('example.com', options).then((result) => { * console.log('address: %j family: I...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 35`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 25`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` node:dns, promises
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `node/util/types.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.474)
- **Top Global Matches:** file_cluster_5: 8.474, file_cluster_7: 10.086, file_cluster_12: 11.184
- **Magnitude:** 5.82 | **LOC:** 559 | **CtrlFlow:** 7.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 11.664; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (76.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (27.1%), Guard Balance (formerly Safety Score) (9.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `isMap` **(Generic / Templated Code)** (Impact: 4.4)
    * *Intent:* /** * Returns `true` if the value is a built-in [`Map`](https://developer.mozilla.org/en-US/docs/Web...
  * `isSet` **(Generic / Templated Code)** (Impact: 4.4)
    * *Intent:* /** * Returns `true` if the value is a built-in [`Set`](https://developer.mozilla.org/en-US/docs/Web...
  * `isAnyArrayBuffer` **(Defensive Guards)** (Impact: 1.5)
    * *Intent:* /** * Returns `true` if the value is a built-in [`ArrayBuffer`](https://developer.mozilla.org/en-US/...
  * `isArgumentsObject` **(Defensive Guards)** (Impact: 1.5)
    * *Intent:* /** * Returns `true` if the value is an `arguments` object. * * ```js * function foo() { * util.type...
  * `isArrayBuffer` **(Defensive Guards)** (Impact: 1.5)
    * *Intent:* /** * Returns `true` if the value is a built-in [`ArrayBuffer`](https://developer.mozilla.org/en-US/...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 43`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`
* *Architecture:* Public / Exported Surface `api: 44`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 43`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.664
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.035294
  * `Imports (Out-Degree: 0):` node:crypto, types
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `node/v8.d.ts` (TYPESCRIPT) | Magnitude: 6.22 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 165), Documentation Blocks (doc: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 67), Calls & Signatures With Arguments (args: 54)
- `node/quic.d.ts` (TYPESCRIPT) | Magnitude: 2.92 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 223), Documentation Blocks (doc: 161), Structural Keywords (return/def/void/export) (structural_boundaries: 64), Immutability (const/readonly/final) (immutability_locks: 64)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `node/punycode.d.ts` (TYPESCRIPT) | Magnitude: 0.62 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Documentation Blocks (doc: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `node/stream.d.ts` -> **Severity: 2.824** (Embedded: 0.0353 * Error Risk: 80.0%)
- `node/stream/promises.d.ts` -> **Severity: 2.824** (Embedded: 0.0353 * Error Risk: 80.0%)
- `node/stream/web.d.ts` -> **Severity: 2.824** (Embedded: 0.0353 * Error Risk: 80.0%)
- `node/web-globals/abortcontroller.d.ts` -> **Severity: 2.824** (Embedded: 0.0353 * Error Risk: 80.0%)
- `node/web-globals/blob.d.ts` -> **Severity: 2.824** (Embedded: 0.0353 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `node/assert/strict.d.ts` -> **Severity: 1166.4** (Blast Radius: 11.664 * Doc Risk: 100.0%)
- `node/stream/web.d.ts` -> **Severity: 1166.4** (Blast Radius: 11.664 * Doc Risk: 100.0%)
- `node/web-globals/abortcontroller.d.ts` -> **Severity: 1166.4** (Blast Radius: 11.664 * Doc Risk: 100.0%)
- `node/web-globals/blob.d.ts` -> **Severity: 1166.4** (Blast Radius: 11.664 * Doc Risk: 100.0%)
- `node/web-globals/crypto.d.ts` -> **Severity: 1166.4** (Blast Radius: 11.664 * Doc Risk: 100.0%)

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| undici-types | 3 | 3 | 0 |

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
