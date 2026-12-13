# ARCHITECTURAL_BRIEF: rollup-plugin-node-builtins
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
- **Scope:** 49 analyzed artifact(s), 8887 LOC.
- **Load-bearing artifact:** `package/src/es6/readable-stream/duplex.js` -- 4 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `package/src/es6/stream.js` -- pulls in 7 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `package/src/es6/zlib-lib/inflate.js` at magnitude 2123.6 (structural weight, not risk).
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
| Total Artifacts | 51 |
| Analyzed Artifacts (Scanned) | 49 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 2 |
| Total LOC | 8887 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 96.1% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6759 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1144 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 6.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.6232 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 5 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 46 | 8859 | 93.9% |
| JSON | 1 | 28 | 2.0% |
| PLAINTEXT | 1 | 0 | 2.0% |
| MARKDOWN | 1 | 0 | 2.0% |

## 4.1 SOURCE ENCODINGS
All 49 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 29%, State Mutators Files 18%, Compute Cores Files 10%, Data / Markup / Trivial 10%, Declarative / Non-Code 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 47 | 95.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 4.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 2*

**Composition by Extension & Reason:**
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 62.2 | 73.0 | 5.1 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 95.3 | 59.1 | 67.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.9 | 8.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 38.7 | 2.9 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 74.4 | 26.9 | 23.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 10.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 80.3 | 100.0 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 88.4 | 8.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 80.6 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 10 | 5 | 0 | `package/src/es6/util.js` |
| cleanup | 15 | 5 | 0 | `package/src/es6/timers.js` |
| guards | 34 | 12 | 3 | `package/src/es6/domain.js` |
| danger | 64 | 23 | 4 | `package/src/es6/zlib.js` |
| concurrency | 37 | 6 | 1 | `package/src/es6/timers.js` |
| connectivity | 261 | 43 | 13 | `package/src/es6/zlib.js` |
| io | 4 | 3 | 0 | `package/build-constants.js` |
| crypto | 0 | 0 | 0 | - |
| ipc | 6 | 1 | 0 | `package/src/es6/setimmediate.js` |
| time | 1 | 1 | 0 | `package/src/es6/util.js` |
| serialization | 4 | 2 | 0 | `package/src/es6/util.js` |
| regex | 51 | 9 | 3 | `package/src/es6/url.js` |
| events | 82 | 13 | 6 | `package/src/es6/readable-stream/readable.js` |
| tests | 14 | 1 | 0 | `package/src/es6/assert.js` |
| docs | 48 | 5 | 0 | `package/src/es6/zlib-lib/deflate.js` |
| debt | 32 | 14 | 2 | `package/browser-test/main.js` |
| mutation | 4126 | 42 | 182 | `package/src/es6/zlib-lib/inflate.js` |
| dead_code | 216 | 12 | 7 | `package/src/es6/zlib-lib/deflate.js` |
| credential | 0 | 0 | 0 | - |
| threat | 1 | 1 | 0 | `package/src/es6/punycode.js` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 1 | 1 | 0 | `package/src/es6/zlib-lib/zstream.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `package/build-constants.js` (Hits: 2)
- `package/src/es6/http-lib/capability.js` (Hits: 1)
- `package/src/es6/http-lib/request.js` (Hits: 1)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **duplex.js** (`package/src/es6/readable-stream/duplex.js`) — 4 inbound connections
2. **utils.js** (`package/src/es6/zlib-lib/utils.js`) — 4 inbound connections
3. **capability.js** (`package/src/es6/http-lib/capability.js`) — 2 inbound connections
4. **inherits.js** (`package/src/es6/inherits.js`) — 2 inbound connections
5. **readable.js** (`package/src/es6/readable-stream/readable.js`) — 2 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **stream.js** (`package/src/es6/stream.js`) — 7 outbound dependencies
2. **readable.js** (`package/src/es6/readable-stream/readable.js`) — 6 outbound dependencies
3. **request.js** (`package/src/es6/http-lib/request.js`) — 5 outbound dependencies
4. **writable.js** (`package/src/es6/readable-stream/writable.js`) — 5 outbound dependencies
5. **deflate.js** (`package/src/es6/zlib-lib/deflate.js`) — 5 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `inflate` **(Many-Argument Workhorses)** (@ `package/src/es6/zlib-lib/inflate.js`) -> Impact: **466.2** | LOC: 1184
- `deflate` **(Many-Argument Workhorses)** (@ `package/src/es6/zlib-lib/deflate.js`) -> Impact: **214.1** | LOC: 333
- `resolveObject` **(Compute Cores)** (@ `package/src/es6/url.js`) -> Impact: **174.6** | LOC: 268
- `parse` **(Many-Argument Workhorses)** (@ `package/src/es6/url.js`) -> Impact: **171.8** | LOC: 260
- `inflate_table` **(Many-Argument Workhorses)** (@ `package/src/es6/zlib-lib/inftrees.js`) -> Impact: **155.8** | LOC: 297
- `inflate_fast` **(Many-Argument Workhorses)** (@ `package/src/es6/zlib-lib/inffast.js`) -> Impact: **97.4** | LOC: 285
  * *Intent:* */
- `_deepEqual` **(Many-Argument Workhorses)** (@ `package/src/es6/assert.js`) -> Impact: **77.0** | LOC: 65
- `readableAddChunk` **(Many-Argument Workhorses)** (@ `package/src/es6/readable-stream/readable.js`) -> Impact: **75.8** | LOC: 47
- `formatValue` **(Many-Argument Workhorses)** (@ `package/src/es6/util.js`) -> Impact: **71.5** | LOC: 111
- `Zlib` **(Many-Argument Workhorses)** (@ `package/src/es6/zlib.js`) -> Impact: **65.5** | LOC: 98
  * *Intent:* // the Zlib class they all inherit from // This thing manages the queue of requests, and returns // true or false if there is anything in the queue wh...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `package/src/es6/zlib-lib` | 11 | 5983.1 | 63.53% | 1.53% |
| `package/src/es6` | 20 | 4523.5 | 70.53% | 14.11% |
| `package/src/es6/readable-stream` | 6 | 1793.28 | 80.2% | 5.41% |
| `package/src/es6/http-lib` | 4 | 506.22 | 62.42% | 18.9% |
| `package/src` | 1 | 70.32 | 63.31% | 0.0% |
| `package` | 5 | 48.56 | 2.05% | 0.0% |
| `package/browser-test` | 2 | 25.4 | 4.31% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `package/src/es6/domain.js` -> **99.9447%** Exposure
- `package/src/es6/timers.js` -> **62.9554%** Exposure
- `package/src/es6/http-lib/capability.js` -> **62.2459%** Exposure
- `package/src/es6/os.js` -> **53.2847%** Exposure
- `package/src/es6/zlib.js` -> **31.8756%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `package/src/es6/events.js` -> **100.0%** Exposure
- `package/src/es6/http-lib/request.js` -> **100.0%** Exposure
- `package/src/es6/http-lib/response.js` -> **100.0%** Exposure
- `package/src/es6/path.js` -> **100.0%** Exposure
- `package/src/es6/punycode.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `package/src/es6/domain.js` -> **7** Orphaned Functions | **0** Duplicates
- `package/src/es6/zlib.js` -> **4** Orphaned Functions | **0** Duplicates
- `package/src/es6/os.js` -> **2** Orphaned Functions | **0** Duplicates
- `package/src/es6/timers.js` -> **2** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `41` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `package/src/es6/zlib-lib/inflate.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.806)
- **Top Global Matches:** file_cluster_4: 5.806, file_cluster_15: 10.383, file_cluster_9: 10.977
- **Magnitude:** 2123.6 | **LOC:** 1651 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 16.559; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.8%), Guard Balance (formerly Safety Score) (92.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inflate` **(Many-Argument Workhorses)** (Impact: 466.2)
  * `updatewindow` **(Many-Argument Workhorses)** (Impact: 22.3)
    * *Intent:* */
  * `inflateReset2` **(Compute Cores)** (Impact: 20.8)
  * `inflateSetDictionary` **(Compute Cores)** (Impact: 15.7)
  * `fixedtables` **(Compute Cores)** (Impact: 12.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 475 instances
* *State Mutation (weighted view):* 1515
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 242`, Structural Keywords (return/def/void/export) `structural_boundaries: 210`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 565`, Commented-Out Code `dead_code: 49`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 16.559
  * `Betweenness (structural):` 0.003103 | `Closeness (structural):` 0.027778
  * `Imports (Out-Degree: 5):` adler32, crc32, inffast, inftrees, utils
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/src/es6/zlib-lib/deflate.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.009)
- **Top Global Matches:** file_cluster_8: 7.009, file_cluster_6: 11.421, file_cluster_4: 19.788
- **Magnitude:** 1547.06 | **LOC:** 1863 | **CtrlFlow:** 28.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 16.559; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deflate` **(Many-Argument Workhorses)** (Impact: 214.1)
  * `deflate_slow` **(Many-Argument Workhorses)** (Impact: 61.5)
    * *Intent:* /* =========================================================================== * Same as above, but ...
  * `deflate_rle` **(Compute Cores)** (Impact: 54.8)
    * *Intent:* /* =========================================================================== * For Z_RLE, simply l...
  * `deflateInit2` **(Many-Argument Workhorses)** (Impact: 46.1)
  * `deflate_fast` **(Many-Argument Workhorses)** (Impact: 44.2)
    * *Intent:* /* =========================================================================== * Compress as much as...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 247 instances
* *State Mutation (weighted view):* 867
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 222`, Structural Keywords (return/def/void/export) `structural_boundaries: 186`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`
* *Risk/State:* State Mutation `state_mutation: 373`, Commented-Out Code `dead_code: 71`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 16.559
  * `Betweenness (structural):` 0.002216 | `Closeness (structural):` 0.027778
  * `Imports (Out-Degree: 5):` adler32, crc32, messages, trees, utils
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/src/es6/url.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.68)
- **Top Global Matches:** file_cluster_6: 8.68, file_cluster_8: 10.077, file_cluster_4: 16.09
- **Magnitude:** 1011.64 | **LOC:** 746 | **CtrlFlow:** 42.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 11.886; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.0%), Guard Balance (formerly Safety Score) (89.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolveObject` **(Compute Cores)** (Impact: 174.6)
  * `parse` **(Many-Argument Workhorses)** (Impact: 171.8)
  * `format` **(Compute Cores)** (Impact: 48.0)
  * `urlParse` **(Compute Cores)** (Impact: 8.3)
  * `parseHost` **(Compute Cores)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 181 instances
* *State Mutation (weighted view):* 573
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 134`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 211`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.886
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` punycode, querystring, util
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/src/es6/readable-stream/readable.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.101)
- **Top Global Matches:** file_cluster_4: 6.101, file_cluster_15: 10.735, file_cluster_6: 11.096
- **Magnitude:** 977.86 | **LOC:** 897 | **CtrlFlow:** 37.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 63.531; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.3%), Guard Balance (formerly Safety Score) (80.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readableAddChunk` **(Many-Argument Workhorses)** (Impact: 75.8)
  * `read` **(Compute Cores)** (Impact: 46.0)
    * *Intent:* // you can override either this method, or the async _read(n) below.
  * `pipe` **(Compute Cores)** (Impact: 44.7)
  * `wrap` **(Compute Cores)** (Impact: 28.4)
    * *Intent:* // wrap an old-style stream as the async data source. // This is *not* part of the readable stream i...
  * `howMuchToRead` **(Compute Cores)** (Impact: 21.6)
    * *Intent:* // This function is designed to be inlinable, so please take care when making // changes to the func...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 141 instances
* *State Mutation (weighted view):* 443
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 161`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 49`
* *Risk/State:* State Mutation `state_mutation: 161`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 63.531
  * `Betweenness (structural):` 0.002216 | `Closeness (structural):` 0.05787
  * `Imports (Out-Degree: 2):` buffer-list, duplex, events, process, string_decoder, util
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/src/es6/zlib-lib/trees.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.867)
- **Top Global Matches:** file_cluster_4: 5.867, file_cluster_15: 9.281, file_cluster_16: 10.453
- **Magnitude:** 941.68 | **LOC:** 1221 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 14.701; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send_tree` **(Many-Argument Workhorses)** (Impact: 39.4)
    * *Intent:* /* =========================================================================== * Send a literal or d...
  * `scan_tree` **(Many-Argument Workhorses)** (Impact: 37.1)
    * *Intent:* /* =========================================================================== * Scan a literal or d...
  * `_tr_flush_block` **(Many-Argument Workhorses)** (Impact: 35.5)
    * *Intent:* /* =========================================================================== * Determine the best ...
  * `gen_bitlen` **(Many-Argument Workhorses)** (Impact: 28.9)
    * *Intent:* /* =========================================================================== * Compute the optimal...
  * `build_tree` **(Many-Argument Workhorses)** (Impact: 21.9)
    * *Intent:* /* =========================================================================== * Construct one Huffm...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 194 instances
* *State Mutation (weighted view):* 602
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 115`, Structural Keywords (return/def/void/export) `structural_boundaries: 123`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 214`, Commented-Out Code `dead_code: 44`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.701
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.03125
  * `Imports (Out-Degree: 1):` utils
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/src/es6/events.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.379)
- **Top Global Matches:** file_cluster_4: 6.379, file_cluster_6: 9.547, file_cluster_15: 11.964
- **Magnitude:** 559.56 | **LOC:** 476 | **CtrlFlow:** 31.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.0%), Guard Balance (formerly Safety Score) (80.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `removeListener` **(Compute Cores)** (Impact: 44.3)
  * `_addListener` **(Many-Argument Workhorses)** (Impact: 41.2)
  * `emit` **(Compute Cores)** (Impact: 31.7)
  * `removeAllListeners` **(Compute Cores)** (Impact: 23.6)
  * `listeners` **(Compute Cores)** (Impact: 12.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 91 instances
* *State Mutation (weighted view):* 280
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 104`, Structural Keywords (return/def/void/export) `structural_boundaries: 82`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 40`
* *Risk/State:* State Mutation `state_mutation: 98`
* *Architecture:* Public / Exported Surface `api: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.886
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/src/es6/zlib.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.123)
- **Top Global Matches:** file_cluster_15: 6.123, file_cluster_11: 7.984, file_cluster_10: 8.017
- **Magnitude:** 551.98 | **LOC:** 636 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 11.886; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.7%), Concurrency Surface (formerly Concurrency) (94.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Zlib` **(Many-Argument Workhorses)** (Impact: 65.5)
    * *Intent:* // the Zlib class they all inherit from // This thing manages the queue of requests, and returns // ...
  * `_processChunk` **(Many-Argument Workhorses)** (Impact: 35.2)
  * `params` **(Compute Cores)** (Impact: 27.4)
  * `flush` **(Compute Cores)** (Impact: 22.0)
  * `_transform` **(Compute Cores)** (Impact: 21.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 53 instances
* *Async & Concurrency (weighted view):* 30
* *State Mutation (weighted view):* 184
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 44`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 78`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 31`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.886
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` binding, stream, util
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/src/es6/readable-stream/writable.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.71)
- **Top Global Matches:** file_cluster_15: 6.71, file_cluster_16: 8.237, file_cluster_11: 8.292
- **Magnitude:** 551.22 | **LOC:** 484 | **CtrlFlow:** 30.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 63.531; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.1%), Guard Balance (formerly Safety Score) (84.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `clearBuffer` **(Compute Cores)** (Impact: 23.6)
    * *Intent:* // if there's something in the buffer waiting, then process it
  * `writeOrBuffer` **(Many-Argument Workhorses)** (Impact: 23.4)
    * *Intent:* // if we're already writing something, then just put this // in the queue, and wait our turn. Otherw...
  * `end` **(Many-Argument Workhorses)** (Impact: 19.1)
  * `write` **(Compute Cores)** (Impact: 19.0)
  * `validChunk` **(Many-Argument Workhorses)** (Impact: 18.8)
    * *Intent:* // If we get something that is not a buffer, string, null, or undefined, // and we're not in objectM...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 86 instances
* *State Mutation (weighted view):* 288
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 32`
* *Risk/State:* State Mutation `state_mutation: 116`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 5`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 63.531
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.05787
  * `Imports (Out-Degree: 1):` duplex, buffer, events, process, util
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/src/es6/util.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.235)
- **Top Global Matches:** file_cluster_4: 6.235, file_cluster_15: 8.196, file_cluster_12: 9.727
- **Magnitude:** 505.34 | **LOC:** 599 | **CtrlFlow:** 26.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 11.886; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.1%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (74.4%)
- **Documentation Coverage:** 93.0233% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `formatValue` **(Many-Argument Workhorses)** (Impact: 71.5)
  * `formatProperty` **(Many-Argument Workhorses)** (Impact: 58.4)
  * `format` **(Defensive Guards)** (Impact: 21.6)
  * `inspect` **(Compute Cores)** (Impact: 20.3)
    * *Intent:* /** * Echos the value of a value. Trys to print the value out * in the best way possible given the d...
  * `deprecate` **(Compute Cores)** (Impact: 15.3)
    * *Intent:* // Mark that a method should not be used. // Returns a modified function which warns once by default...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 169
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 127`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 37`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 59`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.886
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` inherits, process
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/src/es6/zlib-lib/inffast.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 4.339)
- **Top Global Matches:** file_cluster_1: 4.339, file_cluster_3: 48.117, file_cluster_8: 69.989
- **Magnitude:** 482.02 | **LOC:** 326 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 14.701; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (95.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inflate_fast` **(Many-Argument Workhorses)** (Impact: 97.4)
    * *Intent:* */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 121 instances
* *State Mutation (weighted view):* 379
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 137`, Commented-Out Code `dead_code: 11`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 14.701
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.03125
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/src/es6/assert.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.133)
- **Top Global Matches:** file_cluster_4: 6.133, file_cluster_6: 9.584, file_cluster_15: 11.951
- **Magnitude:** 447.4 | **LOC:** 489 | **CtrlFlow:** 35.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 11.886; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_deepEqual` **(Many-Argument Workhorses)** (Impact: 77.0)
  * `_throws` **(Many-Argument Workhorses)** (Impact: 48.8)
  * `objEquiv` **(Many-Argument Workhorses)** (Impact: 44.5)
  * `AssertionError` **(Compute Cores)** (Impact: 13.1)
  * `isView` **(Compute Cores)** (Impact: 12.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 125
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 77`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 43`, Commented-Out Code `dead_code: 7`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 14`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.886
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` buffer, util
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/src/es6/zlib-lib/inftrees.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 4.657)
- **Top Global Matches:** file_cluster_1: 4.657, file_cluster_3: 48.148, file_cluster_8: 70.011
- **Magnitude:** 380.68 | **LOC:** 330 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 14.701; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.7%), Dead Code Surface (formerly Dead Code) (88.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inflate_table` **(Many-Argument Workhorses)** (Impact: 155.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 73 instances
* *State Mutation (weighted view):* 220
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 74`, Commented-Out Code `dead_code: 17`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.701
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.03125
  * `Imports (Out-Degree: 1):` utils
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/src/es6/zlib-lib/binding.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.141)
- **Top Global Matches:** file_cluster_6: 7.141, file_cluster_4: 12.245, file_cluster_8: 14.178
- **Magnitude:** 313.9 | **LOC:** 270 | **CtrlFlow:** 25.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 21.989; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_write` **(Many-Argument Workhorses)** (Impact: 62.1)
  * `init` **(Many-Argument Workhorses)** (Impact: 41.8)
  * `reset` **(I/O & Config Routines)** (Impact: 7.8)
  * `close` **(I/O & Config Routines)** (Impact: 6.8)
  * `write` **(Many-Argument Workhorses)** (Impact: 6.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 150
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 56`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 4`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.989
  * `Betweenness (structural):` 0.004433 | `Closeness (structural):` 0.020833
  * `Imports (Out-Degree: 4):` deflate, inflate, messages, zstream
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/src/es6/punycode.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.42)
- **Top Global Matches:** file_cluster_4: 6.42, file_cluster_15: 10.103, file_cluster_10: 11.171
- **Magnitude:** 305.28 | **LOC:** 476 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `encode` **(Compute Cores)** (Impact: 29.3)
    * *Intent:* /** * Converts a string of Unicode symbols (e.g. a domain name label) to a * Punycode string of ASCI...
  * `decode` **(Compute Cores)** (Impact: 25.9)
    * *Intent:* /** * Converts a Punycode string of ASCII-only symbols to a string of Unicode * symbols. */
  * `ucs2decode` **(Compute Cores)** (Impact: 12.6)
    * *Intent:* /** * Creates an array containing the numeric code points of each Unicode * character in the string....
  * `adapt` **(Compute Cores)** (Impact: 6.5)
    * *Intent:* /** * Bias adaptation function as per section 3.4 of RFC 3492. * https://tools.ietf.org/html/rfc3492...
  * `basicToDigit` **(Compute Cores)** (Impact: 6.3)
    * *Intent:* /** * Converts a basic code point into a digit/integer. * representing integers) in the range `0` to...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 191
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 69`
* *Architecture:* Public / Exported Surface `api: 7`
* *Defense:* Documentation Blocks `doc: 21`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.886
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/src/es6/http-lib/request.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.313)
- **Top Global Matches:** file_cluster_4: 8.313, file_cluster_15: 8.969, file_cluster_10: 9.184
- **Magnitude:** 236.26 | **LOC:** 279 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 21.989; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.7%)
- **Documentation Coverage:** 97.0588% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_onFinish` **(Callbacks & Closures)** (Impact: 25.9)
  * `decideMode` **(Compute Cores)** (Impact: 25.0)
  * `ClientRequest` **(Compute Cores)** (Impact: 18.9)
  * `_onXHRProgress` **(Interface Declarations)** (Impact: 4.5)
  * `end` **(Parameter Forwarders)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 32 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 102
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 19`
* *Risk/State:* State Mutation `state_mutation: 38`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.989
  * `Betweenness (structural):` 0.00133 | `Closeness (structural):` 0.020833
  * `Imports (Out-Degree: 3):` capability, response, to-arraybuffer, stream, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/src/es6/http-lib/response.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.851)
- **Top Global Matches:** file_cluster_8: 7.851, file_cluster_6: 17.606, file_cluster_3: 20.538
- **Magnitude:** 219.58 | **LOC:** 186 | **CtrlFlow:** 22.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 18.116; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.7%), Guard Balance (formerly Safety Score) (81.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `IncomingMessage` **(Many-Argument Workhorses)** (Impact: 36.4)
  * `_onXHRProgress` **(I/O & Config Routines)** (Impact: 24.9)
  * `read` **(Callbacks & Closures)** (Impact: 3.6)
  * `onprogress` **(State Mutators)** (Impact: 2.3)
  * `_read` **(State Mutators)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 43 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 135
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 49`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.116
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.027778
  * `Imports (Out-Degree: 1):` capability, stream, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/src/es6/path.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.124)
- **Top Global Matches:** file_cluster_15: 7.124, file_cluster_9: 7.883, file_cluster_10: 8.265
- **Magnitude:** 198.16 | **LOC:** 235 | **CtrlFlow:** 26.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `relative` **(Compute Cores)** (Impact: 17.6)
    * *Intent:* // path.relative(from, to) // posix version
  * `normalizeArray` **(Compute Cores)** (Impact: 16.8)
    * *Intent:* // in all copies or substantial portions of the Software. // // THE SOFTWARE IS PROVIDED "AS IS", WI...
  * `resolve` **(I/O & Config Routines)** (Impact: 10.4)
    * *Intent:* // path.resolve([from ...], to) // posix version
  * `normalize` **(Compute Cores)** (Impact: 9.4)
    * *Intent:* // path.normalize(path) // posix version
  * `trim` **(Compute Cores)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 94
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 32`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.886
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/src/es6/string-decoder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.864)
- **Top Global Matches:** file_cluster_15: 6.864, file_cluster_9: 8.127, file_cluster_10: 8.468
- **Magnitude:** 168.66 | **LOC:** 221 | **CtrlFlow:** 37.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 11.886; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.9%), Guard Balance (formerly Safety Score) (80.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write` **(Compute Cores)** (Impact: 17.5)
    * *Intent:* // write decodes the given buffer and returns it as JS string that is // guaranteed to not contain a...
  * `detectIncompleteChar` **(Compute Cores)** (Impact: 14.3)
    * *Intent:* // detectIncompleteChar determines if there is an incomplete UTF-8 character at // the end of the gi...
  * `StringDecoder` **(Compute Cores)** (Impact: 12.9)
    * *Intent:* // StringDecoder provides an interface for efficiently splitting a series of // buffers into a serie...
  * `end` **(Compute Cores)** (Impact: 6.4)
  * `assertEncoding` **(State Mutators)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 102
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 34`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.886
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` buffer
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/src/es6/setimmediate.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.619)
- **Top Global Matches:** file_cluster_10: 6.619, file_cluster_15: 7.452, file_cluster_2: 9.102
- **Magnitude:** 151.06 | **LOC:** 186 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 21.989; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Compute Cores)** (Impact: 10.9)
  * `installPostMessageImplementation` **(Callbacks & Closures)** (Impact: 7.2)
  * `runIfPresent` **(Defensive Guards)** (Impact: 6.7)
  * `onGlobalMessage` **(State Mutators)** (Impact: 6.0)
  * `setImmediate` **(Compute Cores)** (Impact: 5.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 50
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 19`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 22`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.989
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.020833
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/src/es6/qs.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.076)
- **Top Global Matches:** file_cluster_6: 7.076, file_cluster_8: 12.064, file_cluster_4: 13.831
- **Magnitude:** 149.04 | **LOC:** 148 | **CtrlFlow:** 35.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 38.3)
  * `stringify` **(Many-Argument Workhorses)** (Impact: 19.1)
  * `stringifyPrimitive` **(Compute Cores)** (Impact: 12.1)
  * `map` **(Compute Cores)** (Impact: 5.6)
  * `hasOwnProperty` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* // in all copies or substantial portions of the Software. // // THE SOFTWARE IS PROVIDED "AS IS", WI...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 22`
* *Architecture:* Public / Exported Surface `api: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.886
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/src/es6/vm.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.485)
- **Top Global Matches:** file_cluster_15: 6.485, file_cluster_10: 6.716, file_cluster_11: 7.873
- **Magnitude:** 140.14 | **LOC:** 203 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runInContext` **(Compute Cores)** (Impact: 16.8)
  * `forEach` **(Compute Cores)** (Impact: 7.3)
  * `indexOf` **(Compute Cores)** (Impact: 7.3)
  * `Object_keys` **(Compute Cores)** (Impact: 6.1)
    * *Intent:* */
  * `createContext` **(Callbacks & Closures)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 17`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 22`
* *Architecture:* Public / Exported Surface `api: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.886
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/src/es6/readable-stream/transform.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.102)
- **Top Global Matches:** file_cluster_15: 7.102, file_cluster_10: 7.387, file_cluster_16: 8.969
- **Magnitude:** 125.8 | **LOC:** 175 | **CtrlFlow:** 28.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 25.727; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `afterTransform` **(Compute Cores)** (Impact: 13.1)
  * `Transform` **(Compute Cores)** (Impact: 11.4)
  * `_write` **(Compute Cores)** (Impact: 10.5)
  * `_read` **(Compute Cores)** (Impact: 7.7)
    * *Intent:* // Doesn't matter what the args are here. // _transform does all the work. // That we got here means...
  * `done` **(Compute Cores)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 27`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 25.727
  * `Betweenness (structural):` 0.001773 | `Closeness (structural):` 0.041667
  * `Imports (Out-Degree: 1):` duplex, util
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/src/es6/readable-stream/buffer-list.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.213)
- **Top Global Matches:** file_cluster_15: 7.213, file_cluster_10: 7.405, file_cluster_11: 7.844
- **Magnitude:** 89.22 | **LOC:** 60 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 38.888; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.4%), Guard Balance (formerly Safety Score) (82.9%), Connectivity (formerly Api Exposure) (57.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `concat` **(Compute Cores)** (Impact: 6.3)
  * `join` **(Compute Cores)** (Impact: 4.6)
  * `push` **(Compute Cores)** (Impact: 4.5)
  * `shift` **(Interface Declarations)** (Impact: 4.3)
  * `unshift` **(Parameter Forwarders)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 56
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 22`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 38.888
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.05
  * `Imports (Out-Degree: 0):` buffer
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/src/es6/zlib-lib/utils.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.255)
- **Top Global Matches:** file_cluster_15: 6.255, file_cluster_16: 7.318, file_cluster_2: 7.776
- **Magnitude:** 83.46 | **LOC:** 74 | **CtrlFlow:** 26.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); blast radius 42.508; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.0%), Guard Balance (formerly Safety Score) (77.4%), Connectivity (formerly Api Exposure) (63.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `arraySet` **(Many-Argument Workhorses)** (Impact: 10.3)
  * `assign` **(Compute Cores)** (Impact: 9.4)
  * `shrinkBuf` **(Compute Cores)** (Impact: 5.5)
    * *Intent:* // reduce buffer size, avoiding mem copy
  * `flattenChunks` **(Compute Cores)** (Impact: 5.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 42.508
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.083333
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/src/es6/stream.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.16)
- **Top Global Matches:** file_cluster_11: 7.16, file_cluster_15: 7.277, file_cluster_10: 8.41
- **Magnitude:** 76.6 | **LOC:** 111 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 11.886; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (71.0%), Guard Balance (formerly Safety Score) (62.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pipe` **(Compute Cores)** (Impact: 26.6)
  * `ondata` **(State Mutators)** (Impact: 6.0)
  * `onclose` **(Interface Declarations)** (Impact: 3.3)
  * `ondrain` **(State Mutators)** (Impact: 3.2)
  * `onerror` **(State Mutators)** (Impact: 3.1)
    * *Intent:* // don't leave dangling pipes when there are errors.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 7`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.886
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` duplex.js, passthrough.js, readable.js, transform.js, writable.js, events, util
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `package/src/es6/domain.js` (JAVASCRIPT) | Magnitude: 35.4 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 15), Calls & Signatures With Arguments (args: 13)
- `package/src/es6/readable-stream/passthrough.js` (JAVASCRIPT) | Magnitude: 11.42 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Public / Exported Surface (api: 3), Space Indentation (indent_spaces: 3), Branches & Conditionals (branch: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `package/browser-test/main.js` (JAVASCRIPT) | Magnitude: 6.98 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7)
- `package/src/es6/stream.js` (JAVASCRIPT) | Magnitude: 76.6 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Branches & Conditionals (branch: 9), State Mutation (state_mutation: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `package/src/es6/zlib-lib/crc32.js` (JAVASCRIPT) | Magnitude: 38.24 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Bitwise Operations (bitwise_ops: 10), Variable Declarations (core_var_decl: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `package/src/es6/zlib-lib/binding.js` -> **Severity: 0.443** (Bridge: 0.0044 * Flux: 100.0%)
- `package/src/es6/readable-stream/duplex.js` -> **Severity: 0.399** (Bridge: 0.004 * Flux: 99.9994%)
- `package/src/es6/zlib-lib/inflate.js` -> **Severity: 0.31** (Bridge: 0.0031 * Flux: 100.0%)
- `package/src/es6/readable-stream/readable.js` -> **Severity: 0.222** (Bridge: 0.0022 * Flux: 100.0%)
- `package/src/es6/zlib-lib/deflate.js` -> **Severity: 0.222** (Bridge: 0.0022 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `package/src/es6/zlib-lib/utils.js` -> **Severity: 6.453** (Embedded: 0.0833 * Error Risk: 77.4322%)
- `package/src/es6/readable-stream/duplex.js` -> **Severity: 5.432** (Embedded: 0.0868 * Error Risk: 62.5811%)
- `package/src/es6/readable-stream/writable.js` -> **Severity: 4.904** (Embedded: 0.0579 * Error Risk: 84.7391%)
- `package/src/es6/readable-stream/readable.js` -> **Severity: 4.667** (Embedded: 0.0579 * Error Risk: 80.6462%)
- `package/src/es6/readable-stream/buffer-list.js` -> **Severity: 4.144** (Embedded: 0.05 * Error Risk: 82.8845%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `package/src/es6/readable-stream/duplex.js` -> **Severity: 11678.0** (Blast Radius: 116.78 * Doc Risk: 100.0%)
- `package/src/es6/readable-stream/readable.js` -> **Severity: 6353.1** (Blast Radius: 63.531 * Doc Risk: 100.0%)
- `package/src/es6/readable-stream/writable.js` -> **Severity: 6353.1** (Blast Radius: 63.531 * Doc Risk: 100.0%)
- `package/src/es6/zlib-lib/utils.js` -> **Severity: 4250.8** (Blast Radius: 42.508 * Doc Risk: 100.0%)
- `package/src/es6/readable-stream/buffer-list.js` -> **Severity: 3888.8** (Blast Radius: 38.888 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 14 literal sites + 1 sites through wrappers = 15
- **`panics_and_aborts`:** 53 literal sites + 7 sites through wrappers = 60

- `error` (function, panics_and_aborts, primitive): 7 call sites in 1 files -- `package/src/es6/punycode.js`
- `log` (function, debug_prints, primitive): 1 call sites in 1 files -- `package/src/es6/util.js`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1163 call pairs -- scoped 35.3%, unique 0.0%, ambiguous 4.2%, external 60.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 1163 | 35.3% | 0.0% | 4.2% | 60.4% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 39 source files by call graph, 0 headers by include count, 10 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `package/src/es6/inherits.js` | 11 | 0 | 0 |
| `package/src/es6/util.js` | 6 | 12 | 20 |
| `package/src/es6/zlib-lib/utils.js` | 3 | 7 | 12 |
| `package/src/es6/zlib-lib/adler32.js` | 2 | 4 | 1 |
| `package/src/es6/zlib-lib/crc32.js` | 2 | 3 | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| rollup | 1 | 1 | 0 |
| rollup-plugin-babel | 1 | 1 | 0 |
| rollup-plugin-node-globals | 1 | 1 | 0 |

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
