# ARCHITECTURAL_BRIEF: express
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/expressjs/express` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 202 analyzed artifact(s), 16258 LOC.
- **Load-bearing artifact:** `index.js` -- 96 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `examples/README.md` -- pulls in 25 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `.npmrc` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 213 |
| Analyzed Artifacts (Scanned) | 202 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 11 |
| Total LOC | 16258 |
| Volatility Index | 0.025 |
| % Scanned of codebase = | 94.8% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4636 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4686 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.7926 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 25 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 141 | 15682 | 69.8% |
| HTML | 35 | 267 | 17.3% |
| PLAINTEXT | 13 | 1 | 6.4% |
| YAML | 5 | 264 | 2.5% |
| MARKDOWN | 4 | 0 | 2.0% |
| CSS | 4 | 44 | 2.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 201 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 41%, Data / Markup / Trivial 32%, State Mutators Files 11%, Callbacks & Closures Files 5%, Parameter Forwarders Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 185 | 91.6% |
| Unknown | 1 | 0.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 16 | 7.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 11*

**Composition by Extension & Reason:**
- `no_extension`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.hbs`: 3x Excluded (Unsupported Extension: '.hbs')
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.send`: 1x Excluded (Unsupported Extension: '.send')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 64.7 | 5.7 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 76.4 | 27.9 | 39.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 1.8 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 71.8 | 6.3 | 2.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 3.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 35.4 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.9 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 3.9 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 26.7 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 53 | 16 | 0 | `test/express.json.js` |
| cleanup | 10 | 4 | 0 | `test/app.listen.js` |
| guards | 84 | 22 | 1 | `.github/workflows/ci.yml` |
| danger | 68 | 23 | 1 | `test/express.json.js` |
| concurrency | 40 | 9 | 0 | `examples/search/index.js` |
| connectivity | 447 | 99 | 6 | `test/app.router.js` |
| io | 50 | 22 | 1 | `examples/error-pages/views/index.ejs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 17 | 7 | 0 | `test/res.sendFile.js` |
| serialization | 13 | 4 | 0 | `lib/response.js` |
| regex | 182 | 40 | 3 | `test/express.static.js` |
| events | 38 | 11 | 0 | `test/Route.js` |
| tests | 3340 | 89 | 44 | `test/express.static.js` |
| docs | 160 | 44 | 1 | `lib/response.js` |
| debt | 141 | 43 | 2 | `test/app.use.js` |
| mutation | 3342 | 158 | 47 | `lib/response.js` |
| dead_code | 24 | 10 | 0 | `examples/mvc/controllers/user/index.js` |
| credential | 3 | 2 | 0 | `test/res.cookie.js` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 4 | 3 | 0 | `examples/search/public/client.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `examples/error-pages/views/index.ejs` (Hits: 6)
- `examples/auth/views/login.ejs` (Hits: 4)
- `examples/route-separation/views/index.ejs` (Hits: 4)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.js** (`index.js`) — 96 inbound connections
2. **utils.js** (`test/support/utils.js`) — 9 inbound connections
3. **utils.js** (`lib/utils.js`) — 7 inbound connections
4. **db.js** (`examples/mvc/db.js`) — 3 inbound connections
5. **express.js** (`lib/express.js`) — 3 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **README.md** (`examples/README.md`) — 25 outbound dependencies
2. **response.js** (`lib/response.js`) — 16 outbound dependencies
3. **res.sendFile.js** (`test/res.sendFile.js`) — 9 outbound dependencies
4. **index.js** (`examples/route-separation/index.js`) — 8 outbound dependencies
5. **application.js** (`lib/application.js`) — 8 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `send` **(Compute Cores)** (@ `lib/response.js`) -> Impact: **45.7** | LOC: 94
  * *Intent:* /** * Send a response. * * Examples: * * res.send(Buffer.from('wahoo')); * res.send({ some: 'json' }); * res.send('<p>some html</p>'); * */...
- `exports` **(Compute Cores)** (@ `examples/mvc/lib/boot.js`) -> Impact: **38.3** | LOC: 73
- `sendfile` **(Many-Argument Workhorses)** (@ `lib/response.js`) -> Impact: **35.8** | LOC: 89
  * *Intent:* // pipe the send file stream
- `download` **(Many-Argument Workhorses)** (@ `lib/response.js`) -> Impact: **33.8** | LOC: 50
  * *Intent:* * and optional callback `callback(err)`. The callback is invoked * when the data transfer is complete, or when an error has * occurred. Be sure to che...
- `sendFile` **(Many-Argument Workhorses)** (@ `lib/response.js`) -> Impact: **28.1** | LOC: 43
  * *Intent:* * , file = req.params.file; * * req.user.mayViewFilesFrom(uid, function(yes){ * if (yes) { * res.sendFile('/uploads/' + uid + '/' + file); * } else { ...
- `stringify` **(Many-Argument Workhorses)** (@ `lib/response.js`) -> Impact: **23.6** | LOC: 25
  * *Intent:* /** * Stringify JSON, like JSON.stringify, but v8 optimized, with the * ability to escape characters that can trigger HTML sniffing. * */
- `render` **(Many-Argument Workhorses)** (@ `lib/application.js`) -> Impact: **22.7** | LOC: 54
  * *Intent:* * rendered template string. * * Example: * * app.render('email', { name: 'Tobi' }, function(err, html){ * // ... * }) * */
- `cookie` **(Many-Argument Workhorses)** (@ `lib/response.js`) -> Impact: **17.7** | LOC: 34
  * *Intent:* * * // "Remember Me" for 15 minutes * res.cookie('rememberme', '1', { expires: new Date(Date.now() + 900000), httpOnly: true }); * * // same as above ...
- `View` **(Compute Cores)** (@ `lib/view.js`) -> Impact: **16.1** | LOC: 44
  * *Intent:* /** * Initialize a new `View` with the given `name`. * * Options: * * - `defaultEngine` the default template engine name * - `engines` template engine...
- `use` **(Compute Cores)** (@ `lib/application.js`) -> Impact: **15.5** | LOC: 55
  * *Intent:* /** * Proxy `Router#use()` to add middleware to the app router. * See Router#use() documentation for details. * * If the _fn_ parameter is an express ...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `__monolith__` | 5 | 5098.38 | 0.0% | 0.0% |
| `test` | 70 | 2595.08 | 2.98% | 0.0% |
| `lib` | 6 | 1258.4 | 35.13% | 0.0% |
| `test/acceptance` | 18 | 303.62 | 1.19% | 0.0% |
| `examples/mvc/lib` | 1 | 89.56 | 64.75% | 0.0% |
| `examples/route-separation` | 4 | 80.74 | 16.21% | 0.0% |
| `test/support` | 3 | 69.24 | 6.86% | 0.0% |
| `examples/error-pages/views` | 5 | 68.78 | 0.0% | 0.0% |
| `examples/view-locals` | 2 | 57.26 | 12.7% | 0.0% |
| `examples/auth/views` | 3 | 55.94 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `lib/application.js` -> **100.0%** Exposure
- `lib/response.js` -> **100.0%** Exposure
- `lib/utils.js` -> **100.0%** Exposure
- `lib/view.js` -> **100.0%** Exposure
- `lib/request.js` -> **99.9739%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test/app.use.js` -> **0** Orphaned Functions | **28** Duplicates
- `test/app.router.js` -> **0** Orphaned Functions | **11** Duplicates
- `test/app.route.js` -> **0** Orphaned Functions | **10** Duplicates
- `test/res.format.js` -> **0** Orphaned Functions | **10** Duplicates
- `test/app.render.js` -> **0** Orphaned Functions | **7** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `265` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/response.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.439)
- **Top Global Matches:** file_cluster_15: 7.439, file_cluster_4: 7.843, file_cluster_10: 9.107
- **Magnitude:** 614.5 | **LOC:** 1048 | **CtrlFlow:** 26.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **16**; blast radius 45.678; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.2%), Complexity Load (formerly Cognitive Load) (39.6%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(Compute Cores)** (Impact: 45.7)
    * *Intent:* /** * Send a response. * * Examples: * * res.send(Buffer.from('wahoo')); * res.send({ some: 'json' }...
  * `sendfile` **(Many-Argument Workhorses)** (Impact: 35.8)
    * *Intent:* // pipe the send file stream
  * `download` **(Many-Argument Workhorses)** (Impact: 33.8)
    * *Intent:* * and optional callback `callback(err)`. The callback is invoked * when the data transfer is complet...
  * `sendFile` **(Many-Argument Workhorses)** (Impact: 28.1)
    * *Intent:* * , file = req.params.file; * * req.user.mayViewFilesFrom(uid, function(yes){ * if (yes) { * res.sen...
  * `stringify` **(Many-Argument Workhorses)** (Impact: 23.6)
    * *Intent:* /** * Stringify JSON, like JSON.stringify, but v8 optimized, with the * ability to escape characters...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 85 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 267
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 100`, Structural Keywords (return/def/void/export) `structural_boundaries: 132`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 48`
* *Risk/State:* State Mutation `state_mutation: 97`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 24`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 45.678
  * `Betweenness (structural):` 0.00143 | `Closeness (structural):` 0.190929
  * `Imports (Out-Degree: 1):` utils, content-disposition, cookie, cookie-signature, depd, encodeurl, escape-html, http-errors...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/application.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.663)
- **Top Global Matches:** file_cluster_15: 5.663, file_cluster_11: 7.276, file_cluster_10: 7.946
- **Magnitude:** 266.54 | **LOC:** 632 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 45.678; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.4%), Complexity Load (formerly Cognitive Load) (46.1%)
- **Documentation Coverage:** 22.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `render` **(Many-Argument Workhorses)** (Impact: 22.7)
    * *Intent:* * rendered template string. * * Example: * * app.render('email', { name: 'Tobi' }, function(err, htm...
  * `use` **(Compute Cores)** (Impact: 15.5)
    * *Intent:* /** * Proxy `Router#use()` to add middleware to the app router. * See Router#use() documentation for...
  * `set` **(Compute Cores)** (Impact: 12.0)
    * *Intent:* * Assign `setting` to `val`, or return `setting`'s value. * * app.set('foo', 'bar'); * app.set('foo'...
  * `handle` **(Many-Argument Workhorses)** (Impact: 9.3)
    * *Intent:* /** * Dispatch a req, res pair into the application. Starts pipeline processing. * * If no callback ...
  * `defaultConfiguration` **(I/O & Config Routines)** (Impact: 7.6)
    * *Intent:* /** * Initialize application configuration. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 137
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 39`
* *Risk/State:* State Mutation `state_mutation: 59`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 5`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 23`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 45.678
  * `Betweenness (structural):` 0.004391 | `Closeness (structural):` 0.190929
  * `Imports (Out-Degree: 2):` utils, view, debug, finalhandler, node:http, node:path, once, router
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/express.urlencoded.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.314)
- **Top Global Matches:** file_cluster_10: 6.314, file_cluster_15: 7.92, file_cluster_2: 9.226
- **Magnitude:** 182.72 | **LOC:** 829 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.998; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (46.5%), Complexity Load (formerly Cognitive Load) (10.7%), Connectivity (formerly Api Exposure) (4.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createApp` **(Callbacks & Closures)** (Impact: 5.1)
  * `createManyParams` **(Compute Cores)** (Impact: 5.0)
  * `verify` **(Parameter Forwarders)** (Impact: 4.3)
  * `verify` **(Parameter Forwarders)** (Impact: 4.3)
  * `verify` **(State Mutators)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 129
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 120`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 101`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 177`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` .., node:assert, node:async_hooks, node:buffer, supertest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/app.router.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.769)
- **Top Global Matches:** file_cluster_10: 6.769, file_cluster_15: 8.15, file_cluster_2: 9.116
- **Magnitude:** 176.18 | **LOC:** 1218 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.998; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (42.5%), Concurrency Surface (formerly Concurrency) (22.2%), Connectivity (formerly Api Exposure) (11.8%), Complexity Load (formerly Cognitive Load) (3.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fn3` **(State Mutators)** (Impact: 2.4)
  * `sawError` **(State Mutators)** (Impact: 2.4)
  * `sawError` **(State Mutators)** (Impact: 2.4)
  * `handleError` **(Parameter Forwarders)** (Impact: 2.4)
  * `sawError` **(State Mutators)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 132`, Calls & Signatures With Arguments `args: 211`, Function Declarations `func_start: 21`
* *Risk/State:* State Mutation `state_mutation: 33`, Duplicated Logic `duplicate_logic: 11`
* *Architecture:* Public / Exported Surface `api: 65`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Test Assertions `test: 172`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .., utils, utils, after, node:assert, supertest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/express.json.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.255)
- **Top Global Matches:** file_cluster_10: 6.255, file_cluster_15: 8.168, file_cluster_2: 9.203
- **Magnitude:** 163.8 | **LOC:** 756 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.998; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (46.4%), Complexity Load (formerly Cognitive Load) (8.6%), Connectivity (formerly Api Exposure) (4.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createApp` **(Callbacks & Closures)** (Impact: 5.2)
  * `verify` **(Parameter Forwarders)** (Impact: 4.3)
  * `verify` **(Parameter Forwarders)** (Impact: 4.3)
  * `verify` **(State Mutators)** (Impact: 4.2)
  * `verify` **(State Mutators)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 106
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 112`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 94`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 149`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` .., node:assert, node:async_hooks, node:buffer, supertest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/utils.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.072)
- **Top Global Matches:** file_cluster_15: 7.072, file_cluster_10: 7.851, file_cluster_9: 8.146
- **Magnitude:** 136.6 | **LOC:** 272 | **CtrlFlow:** 25.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **8**; blast radius 64.742; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.3%), Connectivity (formerly Api Exposure) (66.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `acceptParams` **(Compute Cores)** (Impact: 12.9)
    * *Intent:* /** * Parse accept params `str` returning an * object with `.value`, `.quality` and `.params`. * */
  * `compileETag` **(Compute Cores)** (Impact: 12.5)
    * *Intent:* /** * Compile "etag" value to function. * */
  * `compileQueryParser` **(Compute Cores)** (Impact: 12.5)
    * *Intent:* /** * Compile "query parser" value to function. * */
  * `compileTrust` **(Callbacks & Closures)** (Impact: 9.5)
    * *Intent:* /** * Compile "proxy trust" value to function. * */
  * `setCharset` **(Compute Cores)** (Impact: 5.9)
    * *Intent:* /** * Set the charset in a given Content-Type string. * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 64.742
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.154592
  * `Imports (Out-Degree: 0):` content-type, etag, mime-types, node:buffer, node:http, node:querystring, proxy-addr, qs
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `test/app.render.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.227)
- **Top Global Matches:** file_cluster_10: 6.227, file_cluster_11: 8.096, file_cluster_2: 8.584
- **Magnitude:** 123.98 | **LOC:** 393 | **CtrlFlow:** 6.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.998; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.3%), Complexity Load (formerly Cognitive Load) (25.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (18.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `View` **(State Mutators)** (Impact: 2.0)
  * `View` **(State Mutators)** (Impact: 2.0)
  * `View` **(State Mutators)** (Impact: 2.0)
  * `View` **(State Mutators)** (Impact: 1.9)
  * `render` **(State Mutators)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 97
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 53`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 68`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .., tmpl, node:assert, node:path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/express.text.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.138)
- **Top Global Matches:** file_cluster_10: 6.138, file_cluster_15: 8.137, file_cluster_2: 9.038
- **Magnitude:** 120.26 | **LOC:** 567 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.998; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (46.5%), Concurrency Surface (formerly Concurrency) (26.0%), Complexity Load (formerly Cognitive Load) (9.4%), Connectivity (formerly Api Exposure) (5.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createApp` **(Callbacks & Closures)** (Impact: 5.1)
  * `verify` **(Parameter Forwarders)** (Impact: 4.3)
  * `verify` **(State Mutators)** (Impact: 4.2)
  * `verify` **(State Mutators)** (Impact: 4.2)
  * `verify` **(State Mutators)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 70`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 111`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` .., node:assert, node:async_hooks, node:buffer, supertest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/request.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.769)
- **Top Global Matches:** file_cluster_11: 5.769, file_cluster_15: 5.794, file_cluster_10: 7.252
- **Magnitude:** 114.88 | **LOC:** 528 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 45.678; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.8%), Connectivity (formerly Api Exposure) (43.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `header` **(Compute Cores)** (Impact: 12.3)
  * `host` **(I/O & Config Routines)** (Impact: 6.7)
    * *Intent:* /** * Parse the "Host" header field to a host. * * When the "trust proxy" setting trusts the socket ...
  * `protocol` **(I/O & Config Routines)** (Impact: 6.0)
    * *Intent:* /** * Return the protocol string "http" or "https" * when requested with TLS. When the "trust proxy"...
  * `is` **(Defensive Guards)** (Impact: 4.9)
    * *Intent:* * // When Content-Type is application/json * req.is('json'); * req.is('application/json'); * req.is(...
  * `hostname` **(I/O & Config Routines)** (Impact: 4.8)
    * *Intent:* /** * Parse the "Host" header field to a hostname. * * When the "trust proxy" setting trusts the soc...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 22`
* *Risk/State:* State Mutation `state_mutation: 17`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 45.678
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.190929
  * `Imports (Out-Degree: 0):` accepts, fresh, node:http, node:net, parseurl, proxy-addr, range-parser, type-is
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/express.raw.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.199)
- **Top Global Matches:** file_cluster_10: 6.199, file_cluster_15: 8.061, file_cluster_2: 9.112
- **Magnitude:** 114.34 | **LOC:** 514 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.998; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (47.8%), Complexity Load (formerly Cognitive Load) (9.9%), Connectivity (formerly Api Exposure) (5.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createApp` **(Callbacks & Closures)** (Impact: 8.2)
  * `verify` **(Parameter Forwarders)** (Impact: 4.3)
  * `verify` **(State Mutators)** (Impact: 4.2)
  * `verify` **(State Mutators)** (Impact: 4.2)
  * `accept` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 62`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 96`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` .., node:assert, node:async_hooks, node:buffer, supertest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/view.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.531)
- **Top Global Matches:** file_cluster_15: 6.531, file_cluster_11: 6.619, file_cluster_16: 7.919
- **Magnitude:** 97.1 | **LOC:** 206 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 21.403; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.4%), Complexity Load (formerly Cognitive Load) (45.1%), Connectivity (formerly Api Exposure) (29.6%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `View` **(Compute Cores)** (Impact: 16.1)
    * *Intent:* /** * Initialize a new `View` with the given `name`. * * Options: * * - `defaultEngine` the default ...
  * `resolve` **(Compute Cores)** (Impact: 9.6)
    * *Intent:* /** * Resolve the file within the given directory. * */
  * `render` **(Compute Cores)** (Impact: 6.5)
    * *Intent:* /** * Render with the given options. * */
  * `lookup` **(Compute Cores)** (Impact: 5.2)
    * *Intent:* /** * Lookup view by the given `name` * */
  * `onRender` **(Interface Declarations)** (Impact: 3.9)
    * *Intent:* // render, normalizing sync callbacks
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 20`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.403
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.146507
  * `Imports (Out-Degree: 0):` debug, node:fs, node:path
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `examples/mvc/lib/boot.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.913)
- **Top Global Matches:** file_cluster_1: 5.913, file_cluster_3: 48.226, file_cluster_8: 70.049
- **Magnitude:** 89.56 | **LOC:** 84 | **CtrlFlow:** 30.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 3.598; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (76.4%), Complexity Load (formerly Cognitive Load) (64.7%), Connectivity (formerly Api Exposure) (17.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exports` **(Compute Cores)** (Impact: 38.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 17`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.598
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.008955
  * `Imports (Out-Degree: 1):` .., node:fs, node:path
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/Router.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.759)
- **Top Global Matches:** file_cluster_10: 5.759, file_cluster_2: 9.046, file_cluster_13: 9.146
- **Magnitude:** 83.6 | **LOC:** 637 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.998; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (48.4%), Guard Balance (formerly Safety Score) (42.3%), Concurrency Surface (formerly Concurrency) (25.1%), Complexity Load (formerly Cognitive Load) (6.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fn1` **(State Mutators)** (Impact: 2.2)
  * `fn2` **(State Mutators)** (Impact: 2.2)
  * `handler` **(State Mutators)** (Impact: 1.8)
  * `send` **(State Mutators)** (Impact: 1.6)
  * `testMethod` **(Callbacks & Closures)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 138`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 111`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .., utils, after, node:assert
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/app.param.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 3.947)
- **Top Global Matches:** file_cluster_10: 3.947, file_cluster_2: 6.68, file_cluster_13: 7.44
- **Magnitude:** 82.24 | **LOC:** 324 | **CtrlFlow:** 2.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.998; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.6%), Connectivity (formerly Api Exposure) (11.0%), Complexity Load (formerly Cognitive Load) (7.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 59`
* *Risk/State:* State Mutation `state_mutation: 23`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 30`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` .., supertest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `History.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 77.76 | **LOC:** 3888 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/app.use.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.194)
- **Top Global Matches:** file_cluster_10: 6.194, file_cluster_2: 7.915, file_cluster_13: 8.177
- **Magnitude:** 71.7 | **LOC:** 543 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.998; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** None above 0%
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fn1` **(State Mutators)** (Impact: 2.2)
  * `fn2` **(State Mutators)** (Impact: 2.2)
  * `fn1` **(State Mutators)** (Impact: 2.2)
  * `fn2` **(State Mutators)** (Impact: 2.2)
  * `fn1` **(State Mutators)** (Impact: 2.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 29`
* *Risk/State:* Duplicated Logic `duplicate_logic: 28`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 105`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` .., after, node:assert, supertest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/express.static.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.015)
- **Top Global Matches:** file_cluster_10: 6.015, file_cluster_2: 8.948, file_cluster_15: 9.698
- **Magnitude:** 57.32 | **LOC:** 816 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.998; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (35.3%), Complexity Load (formerly Cognitive Load) (4.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createApp` **(Callbacks & Closures)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 153`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 35`
* *Architecture:* Imports & Includes `import: 6`
* *Defense:* Test Assertions `test: 253`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .., utils, node:assert, node:buffer, node:path, supertest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/auth/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.043)
- **Top Global Matches:** file_cluster_10: 7.043, file_cluster_15: 7.669, file_cluster_2: 8.418
- **Magnitude:** 53.86 | **LOC:** 135 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 3.765; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (60.5%), Complexity Load (formerly Cognitive Load) (51.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (31.6%), Connectivity (formerly Api Exposure) (7.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `authenticate` **(Compute Cores)** (Impact: 10.7)
    * *Intent:* // Authenticate using our plain-object database of doom!
  * `restrict` **(State Mutators)** (Impact: 6.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.765
  * `Betweenness (structural):` 0.000175 | `Closeness (structural):` 0.00995
  * `Imports (Out-Degree: 1):` .., express-session, node:path, pbkdf2-password
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `test/res.send.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.2)
- **Top Global Matches:** file_cluster_10: 4.2, file_cluster_2: 6.846, file_cluster_13: 7.606
- **Magnitude:** 46.96 | **LOC:** 570 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.998; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (39.0%), Complexity Load (formerly Cognitive Load) (3.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 93`
* *Risk/State:* State Mutation `state_mutation: 21`
* *Architecture:* Imports & Includes `import: 7`
* *Defense:* Test Assertions `test: 128`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .., utils, utils, node:assert, node:buffer, supertest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/app.route.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.652)
- **Top Global Matches:** file_cluster_10: 6.652, file_cluster_15: 7.948, file_cluster_2: 8.739
- **Magnitude:** 45.5 | **LOC:** 198 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.998; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (88.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleError` **(Parameter Forwarders)** (Impact: 2.5)
  * `handleError` **(State Mutators)** (Impact: 2.4)
  * `handleError` **(State Mutators)** (Impact: 2.4)
  * `handleError` **(Parameter Forwarders)** (Impact: 2.4)
  * `handleError` **(State Mutators)** (Impact: 2.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 15`
* *Risk/State:* Duplicated Logic `duplicate_logic: 10`
* *Architecture:* Async & Concurrency `concurrency: 9`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` .., supertest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/Route.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.613)
- **Top Global Matches:** file_cluster_10: 6.613, file_cluster_15: 8.269, file_cluster_2: 8.808
- **Magnitude:** 44.04 | **LOC:** 275 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.998; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.8%), Complexity Load (formerly Cognitive Load) (9.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testMethod` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 18`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 34`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .., utils, after, node:assert
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/res.render.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.348)
- **Top Global Matches:** file_cluster_10: 6.348, file_cluster_11: 7.384, file_cluster_2: 8.343
- **Magnitude:** 43.94 | **LOC:** 368 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.998; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (47.5%), Complexity Load (formerly Cognitive Load) (6.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createApp` **(Interface Declarations)** (Impact: 1.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 35`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 52`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .., tmpl, node:path, supertest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/config.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.827)
- **Top Global Matches:** file_cluster_10: 6.827, file_cluster_11: 7.915, file_cluster_13: 9.203
- **Magnitude:** 43.86 | **LOC:** 208 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.998; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (35.5%), Connectivity (formerly Api Exposure) (10.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fn` **(State Mutators)** (Impact: 1.1)
  * `fn` **(State Mutators)** (Impact: 1.1)
  * `fn` **(Interface Declarations)** (Impact: 1.1)
  * `fn1` **(Interface Declarations)** (Impact: 1.1)
  * `fn2` **(Interface Declarations)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 18`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 74`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` .., node:assert
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/req.secure.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.063)
- **Top Global Matches:** file_cluster_10: 4.063, file_cluster_2: 6.849, file_cluster_13: 7.542
- **Magnitude:** 40.56 | **LOC:** 102 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.998; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.0%), Complexity Load (formerly Cognitive Load) (15.0%), Connectivity (formerly Api Exposure) (8.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 18`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` .., supertest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `examples/mvc/index.js` (JAVASCRIPT) | Magnitude: 15.06 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 9), State Mutation (state_mutation: 8), Variable Declarations (core_var_decl: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `lib/request.js` (JAVASCRIPT) | Magnitude: 114.88 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Structural Keywords (return/def/void/export) (structural_boundaries: 63), Variable Declarations (core_var_decl: 40), snake_case Names (design_snake_case: 38)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `lib/view.js` (JAVASCRIPT) | Magnitude: 97.1 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Variable Declarations (core_var_decl: 29), snake_case Names (design_snake_case: 28)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `.github/workflows/codeql.yml` (YAML) | Magnitude: 16.74 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 3), Imports & Includes (import: 3)
- `.github/workflows/scorecard.yml` (YAML) | Magnitude: 15.72 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Calls & Signatures With Arguments (args: 8), Imports & Includes (import: 4), Immutability (const/readonly/final) (immutability_locks: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `examples/session/index.js` (JAVASCRIPT) | Magnitude: 25.46 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 4)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `lib/application.js` -> **AkaHarshit** (100.0% isolated ownership) | Magnitude: 266.54
- `test/app.render.js` -> **AkaHarshit** (100.0% isolated ownership) | Magnitude: 123.98
- `examples/auth/index.js` -> **Sam Tucker-Davis** (100.0% isolated ownership) | Magnitude: 53.86

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `lib/express.js` -> **Severity: 1.457** (Bridge: 0.0146 * Flux: 99.9665%)
- `lib/application.js` -> **Severity: 0.439** (Bridge: 0.0044 * Flux: 100.0%)
- `index.js` -> **Severity: 0.282** (Bridge: 0.0168 * Flux: 16.7982%)
- `lib/response.js` -> **Severity: 0.143** (Bridge: 0.0014 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `index.js` -> **Severity: 24.841** (Embedded: 0.4898 * Error Risk: 50.7142%)
- `lib/express.js` -> **Severity: 16.168** (Embedded: 0.2771 * Error Risk: 58.3496%)
- `lib/response.js` -> **Severity: 13.969** (Embedded: 0.1909 * Error Risk: 73.1614%)
- `lib/application.js` -> **Severity: 13.448** (Embedded: 0.1909 * Error Risk: 70.4347%)
- `lib/request.js` -> **Severity: 11.41** (Embedded: 0.1909 * Error Risk: 59.7583%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `lib/response.js` -> **Severity: 1522.598** (Blast Radius: 45.678 * Doc Risk: 33.3333%)
- `lib/view.js` -> **Severity: 1070.15** (Blast Radius: 21.403 * Doc Risk: 50.0%)
- `lib/application.js` -> **Severity: 1015.066** (Blast Radius: 45.678 * Doc Risk: 22.2222%)
- `examples/auth/index.js` -> **Severity: 376.5** (Blast Radius: 3.765 * Doc Risk: 100.0%)
- `examples/content-negotiation/index.js` -> **Severity: 376.5** (Blast Radius: 3.765 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2134 call pairs -- scoped 3.5%, unique 0.0%, ambiguous 0.6%, external 95.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 2134 | 3.5% | 0.0% | 0.6% | 95.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 59 source files by call graph, 0 headers by include count, 143 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `lib/utils.js` | 3 | 2 | 0 |
| `lib/view.js` | 1 (+1 possible) | 1 | 2 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| supertest | 80 | 80 | 0 |
| after | 10 | 10 | 0 |
| morgan | 8 | 8 | 0 |
| cookie-parser | 4 | 4 | 0 |
| express-session | 4 | 4 | 0 |
| escape-html | 3 | 3 | 0 |
| debug | 2 | 2 | 0 |
| http-errors | 2 | 2 | 0 |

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
