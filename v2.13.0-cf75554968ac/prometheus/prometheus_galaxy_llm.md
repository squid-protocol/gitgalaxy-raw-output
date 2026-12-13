# ARCHITECTURAL_BRIEF: prometheus
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/prometheus/prometheus` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1418 analyzed artifact(s), 306141 LOC.
- **Load-bearing artifact:** `model/labels/float.go` -- 184 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `cmd/prometheus/main.go` -- pulls in 69 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `scrape/testdata/ca.key` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 1591 |
| Analyzed Artifacts (Scanned) | 1418 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 173 |
| Total LOC | 306141 |
| Volatility Index | 0.004 |
| % Scanned of codebase = | 89.1% |
| Dominant Lang | GO |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6008 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0506 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 9.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.0823 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 161 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| GO | 679 | 253856 | 47.9% |
| YAML | 331 | 3894 | 23.3% |
| TYPESCRIPT | 242 | 39693 | 17.1% |
| JSON | 47 | 4667 | 3.3% |
| CSS | 29 | 1300 | 2.0% |
| MARKDOWN | 28 | 0 | 2.0% |
| PLAINTEXT | 18 | 5 | 1.3% |
| SHELL | 15 | 579 | 1.1% |
| JAVASCRIPT | 10 | 267 | 0.7% |
| MAKEFILE | 4 | 219 | 0.3% |
| XML | 4 | 0 | 0.3% |
| PROTO | 4 | 306 | 0.3% |
| HTML | 3 | 43 | 0.2% |
| YACC | 3 | 1283 | 0.2% |
| DOCKERFILE | 1 | 29 | 0.1% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 1413 |
| unknown | unknown | 5 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 36%, Large Core Modules (3) 17%, Declarative / Non-Code 8%, Large Core Modules 8%, Large Core Modules (2) 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1372 | 96.8% |
| Unknown | 5 | 0.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 41 | 2.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 173*

**Composition by Extension & Reason:**
- `.md`: 40x Excluded (ignored directory: docs), 1x Excluded (Lexical Monotony: High structural repetition detected in 3284 LOC)
- `no_extension`: 16x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Unsupported Format (.undeterminable), 3x Excluded (Binary Format Detected)
- `.test`: 20x Excluded (Unsupported Extension: '.test')
- `.yml`: 7x Excluded: Neighborhood Micro-Mass Limit Exceeded, 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Massive Static Asset Blob: 40012 LOC)
- `.prom`: 9x Excluded (Unsupported Extension: '.prom')
- `.go`: 1x Excluded (Machine-Generated Source Code Signature: 400 LOC), 1x Excluded (Machine-Generated Source Code Signature: 905 LOC), 1x Excluded (Machine-Generated Source Code Signature: 657 LOC)
- `.js`: 6x Excluded (ignored directory: vendor), 1x Excluded (Saturation: Line 23 exceeds 500 chars)
- `.mod`: 5x Unsupported Format (.mod)
- `.sum`: 3x Excluded (Unsupported Extension: '.sum'), 2x Unsupported Format (.sum)
- `.json`: 1x Excluded (Static Asset Blob without Intent: 2334 LOC), 1x Excluded (Massive Static Asset Blob: 20001 LOC), 1x Excluded (Massive Static Asset Blob: 9760 LOC)
- `.cer`: 5x Excluded (Unsupported Extension: '.cer')
- `.libsonnet`: 4x Excluded (Unsupported Extension: '.libsonnet')
- `.snap`: 3x Unsupported Format (.snap)
- `.png`: 2x Excluded (Explicitly Denied Extension: '.png')
- `.svg`: 2x Excluded (Machine-Generated Source Code Signature: 4 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 12.5 | 5.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 81.9 | 25.6 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 23.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 10.5 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 7.6 | 3.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 5.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 32.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 88.5 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 31.4 | 1.0 | 0.3 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 8.8 | 7.4 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 37.3 | 4.4 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 6117 | 507 | 9 | `tsdb/head_test.go` |
| cleanup | 1914 | 267 | 2 | `tsdb/head_test.go` |
| guards | 7513 | 639 | 14 | `web/ui/mantine-ui/src/promql/functionDocs.tsx` |
| danger | 1961 | 313 | 3 | `scrape/scrape_test.go` |
| concurrency | 2322 | 200 | 2 | `scrape/scrape_test.go` |
| connectivity | 9013 | 816 | 17 | `config/config.go` |
| io | 739 | 177 | 1 | `tsdb/db_test.go` |
| crypto | 0 | 0 | 0 | - |
| ipc | 101 | 28 | 0 | `tsdb/fileutil/dir_windows.go` |
| time | 1184 | 154 | 1 | `promql/engine_test.go` |
| serialization | 101 | 59 | 0 | `promql/value.go` |
| regex | 220 | 63 | 0 | `web/ui/module/codemirror-promql/src/complete/hybrid.test.ts` |
| events | 1399 | 146 | 1 | `cmd/prometheus/main.go` |
| tests | 17606 | 317 | 20 | `tsdb/db_test.go` |
| docs | 4045 | 537 | 8 | `promql/functions.go` |
| debt | 708 | 197 | 1 | `promql/parser/generated_parser.y` |
| mutation | 34284 | 814 | 62 | `tsdb/db_test.go` |
| dead_code | 3937 | 639 | 7 | `tsdb/head_test.go` |
| credential | 46 | 15 | 0 | `discovery/moby/testdata/swarmprom/nodes.json` |
| threat | 48 | 6 | 0 | `storage/remote/read_handler_test.go` |
| ml_ai | 1511 | 182 | 1 | `tsdb/db_test.go` |
| ui | 2942 | 141 | 0 | `web/ui/mantine-ui/src/pages/query/ExplainViews/BinaryExpr/VectorVector.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tsdb/db_test.go` (Hits: 56)
- `tsdb/db_append_v2_test.go` (Hits: 41)
- `web/web_test.go` (Hits: 29)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **float.go** (`model/labels/float.go`) — 184 inbound connections
2. **histogram.go** (`model/histogram/histogram.go`) — 108 inbound connections
3. **discovery.go** (`discovery/discovery.go`) — 101 inbound connections
4. **targetgroup.go** (`discovery/targetgroup/targetgroup.go`) — 100 inbound connections
5. **buffer.go** (`storage/buffer.go`) — 100 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **main.go** (`cmd/prometheus/main.go`) — 69 outbound dependencies
2. **scrape_test.go** (`scrape/scrape_test.go`) — 56 outbound dependencies
3. **db_test.go** (`tsdb/db_test.go`) — 51 outbound dependencies
4. **web.go** (`web/web.go`) — 49 outbound dependencies
5. **config_test.go** (`config/config_test.go`) — 48 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `aggregation` **(Many-Argument Workhorses)** (@ `promql/engine.go`) -> Impact: **315.2** | LOC: 364
  * *Intent:* // aggregation evaluates sum, avg, count, stdvar, stddev or quantile at one timestep on inputMatrix. // These functions produce one output series for ...
- `refresh` **(Many-Argument Workhorses)** (@ `discovery/aws/rds.go`) -> Impact: **268.2** | LOC: 528
- `eval` **(Many-Argument Workhorses)** (@ `promql/engine.go`) -> Impact: **254.7** | LOC: 557
  * *Intent:* // eval evaluates the given expression as the given AST expression node requires.
- `loadWAL` **(Many-Argument Workhorses)** (@ `tsdb/head_wal.go`) -> Impact: **242.2** | LOC: 434
- `analyzeCompletion` **(Many-Argument Workhorses)** (@ `web/ui/module/codemirror-promql/src/complete/hybrid.ts`) -> Impact: **240.0** | LOC: 320
  * *Intent:* // analyzeCompletion is going to determinate what should be autocompleted. // The value of the autocompletion is then calculate by the function buildC...
- `test` **(Many-Argument Workhorses)** (@ `cmd/promtool/unittest.go`) -> Impact: **225.3** | LOC: 332
  * *Intent:* // test performs the unit tests.
- `Checkpoint` **(Many-Argument Workhorses)** (@ `tsdb/wlog/checkpoint.go`) -> Impact: **215.9** | LOC: 301
  * *Intent:* // Checkpoint creates a compacted checkpoint of segments in range [from, to] in the given WAL. // It includes the most recent checkpoint if it exists....
- `aggregationK` **(Many-Argument Workhorses)** (@ `promql/engine.go`) -> Impact: **208.9** | LOC: 219
  * *Intent:* // aggregationK evaluates topk, bottomk, limitk, or limit_ratio at one timestep on inputMatrix. // Output that has the same labels as the input, but j...
- `main` **(I/O & Config Routines)** (@ `cmd/prometheus/main.go`) -> Impact: **186.8** | LOC: 1215
- `append` **(Many-Argument Workhorses)** (@ `scrape/scrape.go`) -> Impact: **173.4** | LOC: 309

*Function archetypes referenced above:*
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `tsdb` | 42 | 23387.98 | 25.41% | 44.95% |
| `scrape/testdata` | 5 | 20000.0 | 0.0% | 0.0% |
| `promql` | 19 | 8568.98 | 25.31% | 43.01% |
| `scrape` | 10 | 6214.92 | 33.78% | 51.67% |
| `storage/remote` | 29 | 6166.1 | 20.79% | 60.76% |
| `tsdb/chunkenc` | 18 | 5401.44 | 38.65% | 50.72% |
| `web/ui/react-app` | 3 | 5017.78 | 0.0% | 0.0% |
| `discovery/aws` | 20 | 4452.46 | 25.29% | 44.58% |
| `model/histogram` | 9 | 4303.62 | 31.86% | 25.72% |
| `promql/parser` | 14 | 4011.58 | 25.4% | 25.5% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `rules/origin_test.go` -> **100.0%** Exposure
- `tsdb/mocks_test.go` -> **99.9999%** Exposure
- `tsdb/record/buffers.go` -> **99.9997%** Exposure
- `web/api/v1/errors_test.go` -> **99.9984%** Exposure
- `util/logging/file.go` -> **99.9905%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `config/config.go` -> **100.0%** Exposure
- `config/reload.go` -> **100.0%** Exposure
- `discovery/aws/aws.go` -> **100.0%** Exposure
- `discovery/aws/ec2.go` -> **100.0%** Exposure
- `discovery/aws/elasticache.go` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tsdb/head_test.go` -> **109** Orphaned Functions | **0** Duplicates
- `tsdb/db_test.go` -> **103** Orphaned Functions | **0** Duplicates
- `scrape/scrape_test.go` -> **100** Orphaned Functions | **0** Duplicates
- `tsdb/db_append_v2_test.go` -> **73** Orphaned Functions | **0** Duplicates
- `tsdb/head_append_v2_test.go` -> **57** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `discovery/stackit/mock_test.go` -> **99.9795%** Exposure
- `discovery/vultr/mock_test.go` -> **99.9431%** Exposure
- `discovery/moby/testdata/swarmprom/nodes.json` -> **99.5519%** Exposure
- `notifier/manager_test.go` -> **10.1839%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `16` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `6826` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `scrape/testdata/ca.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.341
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scrape/testdata/client.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.341
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scrape/testdata/server.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.341
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scrape/testdata/servername.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.341
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `web/ui/react-app/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.341
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `promql/engine.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.805)
- **Top Global Matches:** file_cluster_4: 5.805, file_cluster_6: 8.923, file_cluster_15: 12.741
- **Magnitude:** 3955.8 | **LOC:** 4611 | **CtrlFlow:** 25.8% | **Authorship Centralization:** 48.4%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **38**; blast radius 0.99; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.4%)
- **Documentation Coverage:** 38.7324% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `aggregation` **(Many-Argument Workhorses)** (Impact: 315.2)
    * *Intent:* // aggregation evaluates sum, avg, count, stdvar, stddev or quantile at one timestep on inputMatrix....
  * `eval` **(Many-Argument Workhorses)** (Impact: 254.7)
    * *Intent:* // eval evaluates the given expression as the given AST expression node requires.
  * `aggregationK` **(Many-Argument Workhorses)** (Impact: 208.9)
    * *Intent:* // aggregationK evaluates topk, bottomk, limitk, or limit_ratio at one timestep on inputMatrix. // O...
  * `VectorBinop` **(Many-Argument Workhorses)** (Impact: 128.4)
    * *Intent:* // VectorBinop evaluates a binary operation between two Vectors, excluding set operators.
  * `vectorElemBinop` **(Many-Argument Workhorses)** (Impact: 126.8)
    * *Intent:* // vectorElemBinop evaluates a binary operation between two Vector elements.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Mitigated Memory Allocs:* 10 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 465 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 15
* *Async & Concurrency (weighted view):* 12
* *Manual Memory Allocation (weighted view):* 50
* *State Mutation (weighted view):* 1435
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 814`, Structural Keywords (return/def/void/export) `structural_boundaries: 501`, Calls & Signatures With Arguments `args: 106`, Function Declarations `func_start: 106`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 19`, State Mutation `state_mutation: 505`, TODO / Stub Markers `planned_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 70`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 74`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.99
  * `Betweenness (structural):` 0.000442 | `Closeness (structural):` 0.019347
  * `Imports (Out-Degree: 30):` bytes, heap, context, errors, fmt, prometheus, model, promslog...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `tsdb/db_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.429)
- **Top Global Matches:** file_cluster_12: 8.429, file_cluster_15: 9.047, file_cluster_10: 9.335
- **Magnitude:** 3268.58 | **LOC:** 9687 | **CtrlFlow:** 6.4% | **Authorship Centralization:** 16.7%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **51**; blast radius 0.454; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.0%), Guard Balance (formerly Safety Score) (51.1%), Debt Markers (formerly Tech Debt) (43.5%)
- **Documentation Coverage:** 37.7907% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testOOOInterleavedImplicitCounterResets` **(Many-Argument Workhorses)** (Impact: 65.0)
  * `TestOOOHistogramCompactionWithCounterResets` **(I/O & Config Routines)** (Impact: 64.4)
  * `testChunkQuerierOOOQuery` **(Many-Argument Workhorses)** (Impact: 48.9)
  * `TestStaleSeriesCompaction` **(I/O & Config Routines)** (Impact: 30.8)
  * `testHistogramAppendAndQueryHelper` **(Many-Argument Workhorses)** (Impact: 28.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 20 instances
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 378 instances
* *Async & Concurrency (weighted view):* 49
* *Manual Memory Allocation (weighted view):* 24
* *State Mutation (weighted view):* 1553
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 471`, Structural Keywords (return/def/void/export) `structural_boundaries: 584`, Calls & Signatures With Arguments `args: 148`, Function Declarations `func_start: 148`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 68`, State Mutation `state_mutation: 797`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 103`
* *Architecture:* File & Network I/O `io: 56`, Public / Exported Surface `api: 111`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 36`, Test Assertions `test: 1577`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 14`, Resource Cleanup (close/free/dispose) `cleanup: 134`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.454
  * `Betweenness (structural):` 0.000187 | `Closeness (structural):` 0.006087
  * `Imports (Out-Degree: 48):` bufio, bytes, context, binary, errors, flag, fmt, proto...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `tsdb/head_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.408)
- **Top Global Matches:** file_cluster_4: 8.408, file_cluster_12: 8.585, file_cluster_15: 10.144
- **Magnitude:** 2760.54 | **LOC:** 7918 | **CtrlFlow:** 7.3% | **Authorship Centralization:** 17.6%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **43**; blast radius 0.415; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (83.4%), Debt Markers (formerly Tech Debt) (57.8%), Guard Balance (formerly Safety Score) (50.2%)
- **Documentation Coverage:** 37.4486% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BenchmarkLoadWLs` **(Many-Argument Workhorses)** (Impact: 58.8)
  * `TestHead_HighConcurrencyReadAndWrite` **(Compute Cores)** (Impact: 56.6)
    * *Intent:* // TestHead_HighConcurrencyReadAndWrite generates 1000 series with a step of 15s and fills a whole b...
  * `testHistogramStaleSampleHelper` **(Many-Argument Workhorses)** (Impact: 56.0)
  * `TestHistogramInWALAndMmapChunk` **(Compute Cores)** (Impact: 51.5)
  * `TestChunkSnapshot` **(I/O & Config Routines)** (Impact: 41.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 24 instances
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 321 instances
* *Async & Concurrency (weighted view):* 62
* *Manual Memory Allocation (weighted view):* 21
* *State Mutation (weighted view):* 1247
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 447`, Structural Keywords (return/def/void/export) `structural_boundaries: 417`, Calls & Signatures With Arguments `args: 130`, Function Declarations `func_start: 130`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 93`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 605`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 109`
* *Architecture:* File & Network I/O `io: 24`, Public / Exported Surface `api: 111`, Async & Concurrency `concurrency: 22`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 32`, Test Assertions `test: 1490`, Locks & Synchronization `sync_locks: 14`, Immutability (const/readonly/final) `immutability_locks: 17`, Resource Cleanup (close/free/dispose) `cleanup: 142`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.415
  * `Betweenness (structural):` 6.5e-05 | `Closeness (structural):` 0.004734
  * `Imports (Out-Degree: 50):` context, json, fmt, cmp, prometheus, testutil, go, promslog...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `scrape/scrape_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.484)
- **Top Global Matches:** file_cluster_12: 8.484, file_cluster_15: 9.464, file_cluster_10: 9.581
- **Magnitude:** 2614.2 | **LOC:** 6959 | **CtrlFlow:** 5.8% | **Authorship Centralization:** 42.9%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **56**; blast radius 0.367; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.9%), Concurrency Surface (formerly Concurrency) (93.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (77.8%), Debt Markers (formerly Tech Debt) (53.6%)
- **Documentation Coverage:** 81.9728% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testConvertClassicHistogramsToNHCB` **(Many-Argument Workhorses)** (Impact: 98.5)
  * `testScrapeLoopAppend` **(Many-Argument Workhorses)** (Impact: 32.3)
  * `testScrapeLoopRun` **(Many-Argument Workhorses)** (Impact: 29.7)
  * `TestScrapeLoopAppend_WithStorage` **(I/O & Config Routines)** (Impact: 29.1)
    * *Intent:* // TestScrapeLoopAppend_WithStorage tests appends and storage integration for the // large input fil...
  * `testScrapeLoopRunCreatesStaleMarkersOnSampleLimit` **(Many-Argument Workhorses)** (Impact: 24.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Mitigated Memory Allocs:* 15 instances
* *Amplified Race Conditions:* 59 instances
* *Amplified Cascading Flux:* 204 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 6
* *Async & Concurrency (weighted view):* 370
* *Manual Memory Allocation (weighted view):* 15
* *State Mutation (weighted view):* 864
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 337`, Structural Keywords (return/def/void/export) `structural_boundaries: 365`, Calls & Signatures With Arguments `args: 192`, Function Declarations `func_start: 192`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 64`, Process Exit, Eval & Shell Execution `high_risk_execution: 12`, State Mutation `state_mutation: 456`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 100`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 102`, Async & Concurrency `concurrency: 75`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 27`, Test Assertions `test: 763`, Locks & Synchronization `sync_locks: 17`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 65`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.367
  * `Betweenness (structural):` 9.7e-05 | `Closeness (structural):` 0.001056
  * `Imports (Out-Degree: 37):` bytes, gzip, context, binary, errors, fmt, proto, regexp...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tsdb/db_append_v2_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.791)
- **Top Global Matches:** file_cluster_12: 8.791, file_cluster_4: 9.461, file_cluster_10: 9.853
- **Magnitude:** 2464.52 | **LOC:** 7705 | **CtrlFlow:** 5.8% | **Authorship Centralization:** 30.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **36**; blast radius 0.341; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (59.7%), Guard Balance (formerly Safety Score) (51.3%), Debt Markers (formerly Tech Debt) (38.4%)
- **Documentation Coverage:** 36.1446% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testOOOInterleavedImplicitCounterResetsV2` **(Many-Argument Workhorses)** (Impact: 65.0)
  * `TestOOOHistogramCompactionWithCounterResets_AppendV2` **(I/O & Config Routines)** (Impact: 64.4)
  * `testChunkQuerierOOOQueryAppendV2` **(Many-Argument Workhorses)** (Impact: 48.9)
  * `testHistogramAppendAndQueryHelperAppendV2` **(Many-Argument Workhorses)** (Impact: 28.8)
  * `testQuerierOOOQueryAppendV2` **(Many-Argument Workhorses)** (Impact: 27.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 10 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 290 instances
* *Async & Concurrency (weighted view):* 22
* *Manual Memory Allocation (weighted view):* 16
* *State Mutation (weighted view):* 1232
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 341`, Structural Keywords (return/def/void/export) `structural_boundaries: 400`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 79`, State Mutation `state_mutation: 652`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 73`
* *Architecture:* File & Network I/O `io: 41`, Public / Exported Surface `api: 74`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 23`, Test Assertions `test: 1306`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 99`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.341
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 40):` bufio, context, fmt, v2, prometheus, testutil, promslog, config...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `model/histogram/float_histogram.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.193)
- **Top Global Matches:** file_cluster_6: 6.193, file_cluster_8: 11.348, file_cluster_4: 13.511
- **Magnitude:** 2190.2 | **LOC:** 2455 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **5**; blast radius 21.3; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.9%), Complexity Load (formerly Cognitive Load) (53.9%)
- **Documentation Coverage:** 20.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `kahanAddBuckets` **(Many-Argument Workhorses)** (Impact: 101.8)
    * *Intent:* // kahanAddBuckets works like addBuckets but it is used in FloatHistogram's KahanAdd method // and t...
  * `addBuckets` **(Many-Argument Workhorses)** (Impact: 82.4)
    * *Intent:* // addBuckets adds the buckets described by spansB/bucketsB to the buckets described by spansA/bucke...
  * `TrimBuckets` **(Many-Argument Workhorses)** (Impact: 67.1)
    * *Intent:* // TrimBuckets trims native histogram buckets.
  * `addCustomBucketsWithMismatches` **(Many-Argument Workhorses)** (Impact: 61.5)
    * *Intent:* // addCustomBucketsWithMismatches handles adding/subtracting custom bucket histograms // with mismat...
  * `detectResetWithMismatchedCustomBounds` **(Many-Argument Workhorses)** (Impact: 43.7)
    * *Intent:* // detectResetWithMismatchedCustomBounds checks if any bucket count has decreased when // comparing ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 371 instances
* *State Mutation (weighted view):* 1179
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 370`, Structural Keywords (return/def/void/export) `structural_boundaries: 217`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 437`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 41`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 44`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.3
  * `Betweenness (structural):` 0.000136 | `Closeness (structural):` 0.071967
  * `Imports (Out-Degree: 3):` errors, fmt, kahansum, math, strings
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `promql/functions.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.215)
- **Top Global Matches:** file_cluster_4: 6.215, file_cluster_15: 8.703, file_cluster_16: 9.839
- **Magnitude:** 1854.9 | **LOC:** 2383 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 12.5%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **18**; blast radius 0.418; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.5%), Complexity Load (formerly Cognitive Load) (43.7%)
- **Documentation Coverage:** 24.2188% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `instantValue` **(Many-Argument Workhorses)** (Impact: 81.4)
  * `extrapolatedRate` **(Many-Argument Workhorses)** (Impact: 74.6)
    * *Intent:* // extrapolatedRate is a utility function for rate/increase/delta. // It calculates the rate (allowi...
  * `funcAvgOverTime` **(Many-Argument Workhorses)** (Impact: 74.6)
    * *Intent:* // === avg_over_time(Matrix parser.ValueTypeMatrix) (Vector, Annotations) ===
  * `histogramRate` **(Many-Argument Workhorses)** (Impact: 67.5)
    * *Intent:* // histogramRate is a helper function for extrapolatedRate. It requires // points[0] to be a histogr...
  * `funcChanges` **(Many-Argument Workhorses)** (Impact: 62.9)
    * *Intent:* // === changes(Matrix parser.ValueTypeMatrix) (Vector, Annotations) ===
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 193 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 604
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 308`, Structural Keywords (return/def/void/export) `structural_boundaries: 309`, Calls & Signatures With Arguments `args: 118`, Function Declarations `func_start: 118`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 218`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 101`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 2.3e-05 | `Closeness (structural):` 0.012758
  * `Imports (Out-Degree: 12):` context, errors, fmt, natsort, regexp, model, histogram, labels...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tsdb/head_append.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.281)
- **Top Global Matches:** file_cluster_4: 5.281, file_cluster_6: 9.069, file_cluster_15: 11.904
- **Magnitude:** 1607.54 | **LOC:** 2299 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 27.3%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **15**; blast radius 0.734; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (61.2%)
- **Documentation Coverage:** 29.0323% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AppendHistogram` **(Many-Argument Workhorses)** (Impact: 68.6)
  * `commitFloats` **(Many-Argument Workhorses)** (Impact: 59.7)
    * *Intent:* // to its corresponding series. It handles various error cases such as out-of-order samples, // out-...
  * `commitHistograms` **(Many-Argument Workhorses)** (Impact: 52.2)
    * *Intent:* // For details on the commitHistograms function, see the commitFloats docs.
  * `commitFloatHistograms` **(Many-Argument Workhorses)** (Impact: 52.2)
    * *Intent:* // For details on the commitFloatHistograms function, see the commitFloats docs.
  * `AppendHistogramSTZeroSample` **(Many-Argument Workhorses)** (Impact: 44.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 210 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 665
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 316`, Structural Keywords (return/def/void/export) `structural_boundaries: 223`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 71`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 245`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 15`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 36`, Locks & Synchronization `sync_locks: 36`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.734
  * `Betweenness (structural):` 0.00027 | `Closeness (structural):` 0.023353
  * `Imports (Out-Degree: 20):` context, errors, fmt, exemplar, histogram, labels, metadata, value...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `tsdb/db.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.563)
- **Top Global Matches:** file_cluster_4: 6.563, file_cluster_6: 8.51, file_cluster_15: 13.478
- **Magnitude:** 1601.62 | **LOC:** 2632 | **CtrlFlow:** 19.9% | **Authorship Centralization:** 15.8%
- **Blast Radius:** changing it is visible to **31** in-repo importer(s); it depends on **31**; blast radius 1.566; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (86.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.0%)
- **Documentation Coverage:** 11.3043% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `open` **(Many-Argument Workhorses)** (Impact: 130.4)
    * *Intent:* // open returns a new DB in the given directory. // It initializes the lockfile, WAL, compactor, and...
  * `run` **(Compute Cores)** (Impact: 38.8)
  * `Querier` **(Many-Argument Workhorses)** (Impact: 31.5)
    * *Intent:* // Querier returns a new querier over the data partition for the given time range.
  * `blockChunkQuerierForRange` **(Many-Argument Workhorses)** (Impact: 31.4)
    * *Intent:* // blockChunkQuerierForRange returns individual block chunk queriers from the persistent blocks, in-...
  * `reloadBlocks` **(I/O & Config Routines)** (Impact: 29.4)
    * *Intent:* // reloadBlocks reloads blocks without touching head. // Blocks that are obsolete due to replacement...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 11 instances
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 177 instances
* *Async & Concurrency (weighted view):* 99
* *Manual Memory Allocation (weighted view):* 7
* *State Mutation (weighted view):* 571
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 361`, Structural Keywords (return/def/void/export) `structural_boundaries: 369`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 71`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 217`, TODO / Stub Markers `planned_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 103`, Async & Concurrency `concurrency: 19`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 110`, Documentation Blocks `doc: 65`, Locks & Synchronization `sync_locks: 68`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 35`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.566
  * `Betweenness (structural):` 0.001533 | `Closeness (structural):` 0.030249
  * `Imports (Out-Degree: 29):` context, errors, fmt, v2, prometheus, promslog, config, labels...
  * `Imported By (In-Degree: 31):` (Excluded from Brief to save tokens)

### `tsdb/head_append_v2_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.339)
- **Top Global Matches:** file_cluster_4: 8.339, file_cluster_12: 9.682, file_cluster_10: 10.955
- **Magnitude:** 1589.24 | **LOC:** 4891 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 20.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **37**; blast radius 0.341; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (58.8%), Guard Balance (formerly Safety Score) (50.1%), Debt Markers (formerly Tech Debt) (45.7%)
- **Documentation Coverage:** 42.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testHeadAppenderV2AppendStaleHistogram` **(Many-Argument Workhorses)** (Impact: 56.0)
  * `TestHistogramInWALAndMmapChunk_AppenderV2` **(Compute Cores)** (Impact: 51.5)
  * `TestChunkSnapshot_AppenderV2` **(I/O & Config Routines)** (Impact: 44.5)
  * `TestHeadAppenderV2_Delete_e2e` **(I/O & Config Routines)** (Impact: 30.5)
  * `TestHeadAppenderV2_Append_DifferentEncodingSameSeries` **(I/O & Config Routines)** (Impact: 26.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 20 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 190 instances
* *Async & Concurrency (weighted view):* 18
* *Manual Memory Allocation (weighted view):* 7
* *State Mutation (weighted view):* 775
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 235`, Structural Keywords (return/def/void/export) `structural_boundaries: 251`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 62`, State Mutation `state_mutation: 395`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 57`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 57`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 9`, Test Assertions `test: 947`, Locks & Synchronization `sync_locks: 5`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 112`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.341
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 43):` context, fmt, cmp, prometheus, testutil, go, config, exemplar...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scrape/scrape.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.926)
- **Top Global Matches:** file_cluster_4: 5.926, file_cluster_15: 10.728, file_cluster_12: 10.766
- **Magnitude:** 1583.64 | **LOC:** 2302 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 18.2%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **41**; blast radius 1.078; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.4%)
- **Documentation Coverage:** 66.2651% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `append` **(Many-Argument Workhorses)** (Impact: 173.4)
  * `scrapeAndReport` **(Many-Argument Workhorses)** (Impact: 56.0)
    * *Intent:* // scrapeAndReport performs a scrape and then appends the result to the storage // together with rep...
  * `checkAddError` **(Many-Argument Workhorses)** (Impact: 42.4)
    * *Intent:* // Adds samples to the appender, checking the error, and then returns the # of samples added, // whe...
  * `isSeriesPartOfFamily` **(Many-Argument Workhorses)** (Impact: 41.2)
    * *Intent:* // TODO(https://github.com/prometheus/prometheus/issues/17900): Move this to text and OM parser.
  * `endOfRunStaleness` **(Many-Argument Workhorses)** (Impact: 35.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 206 instances
* *Async & Concurrency (weighted view):* 88
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 644
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 301`, Structural Keywords (return/def/void/export) `structural_boundaries: 252`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 232`, TODO / Stub Markers `planned_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 64`, Documentation Blocks `doc: 37`, Locks & Synchronization `sync_locks: 53`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.078
  * `Betweenness (structural):` 0.000354 | `Closeness (structural):` 0.019477
  * `Imports (Out-Degree: 19):` bufio, bytes, context, errors, fmt, gzip, config, model...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `tsdb/head_wal.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.027)
- **Top Global Matches:** file_cluster_6: 6.027, file_cluster_4: 12.509, file_cluster_8: 12.618
- **Magnitude:** 1493.96 | **LOC:** 1876 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 20.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **26**; blast radius 0.379; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.2%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (69.2%)
- **Documentation Coverage:** 28.3784% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadWAL` **(Many-Argument Workhorses)** (Impact: 242.2)
  * `loadWBL` **(Many-Argument Workhorses)** (Impact: 131.6)
  * `processWALSamples` **(Many-Argument Workhorses)** (Impact: 82.2)
    * *Intent:* // processWALSamples adds the samples it receives to the head and passes // the buffer received to a...
  * `loadChunkSnapshot` **(I/O & Config Routines)** (Impact: 57.7)
    * *Intent:* // loadChunkSnapshot replays the chunk snapshot and restores the Head state from it. If there was an...
  * `processWBLSamples` **(Compute Cores)** (Impact: 38.4)
    * *Intent:* // processWBLSamples adds the samples it receives to the head and passes // the buffer received to a...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Mitigated Memory Allocs:* 20 instances
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 194 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 72
* *Manual Memory Allocation (weighted view):* 11
* *State Mutation (weighted view):* 609
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 328`, Structural Keywords (return/def/void/export) `structural_boundaries: 296`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 221`, TODO / Stub Markers `planned_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 22`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 64`, Documentation Blocks `doc: 17`, Locks & Synchronization `sync_locks: 41`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 39`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.379
  * `Betweenness (structural):` 0.000123 | `Closeness (structural):` 0.017335
  * `Imports (Out-Degree: 24):` json, errors, fmt, prometheus, exemplar, histogram, labels, metadata...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `storage/remote/queue_manager.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.749)
- **Top Global Matches:** file_cluster_4: 6.749, file_cluster_15: 8.813, file_cluster_16: 9.897
- **Magnitude:** 1336.9 | **LOC:** 2321 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 20.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **33**; blast radius 0.448; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.4%), Complexity Load (formerly Cognitive Load) (46.5%)
- **Documentation Coverage:** 39.7436% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runShard` **(Many-Argument Workhorses)** (Impact: 49.6)
  * `populateV2TimeSeries` **(Many-Argument Workhorses)** (Impact: 43.1)
  * `sendWriteRequestWithBackoff` **(Many-Argument Workhorses)** (Impact: 33.2)
  * `sendV2SamplesWithBackoff` **(Many-Argument Workhorses)** (Impact: 31.6)
    * *Intent:* // sendV2SamplesWithBackoff to the remote storage with backoff for recoverable errors.
  * `sendSamplesWithBackoff` **(Many-Argument Workhorses)** (Impact: 30.4)
    * *Intent:* // sendSamplesWithBackoff to the remote storage with backoff for recoverable errors.
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 133 instances
* *Async & Concurrency (weighted view):* 118
* *Manual Memory Allocation (weighted view):* 16
* *State Mutation (weighted view):* 471
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 251`, Structural Keywords (return/def/void/export) `structural_boundaries: 225`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 205`, TODO / Stub Markers `planned_debt: 14`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 23`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 39`, Locks & Synchronization `sync_locks: 80`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.448
  * `Betweenness (structural):` 0.000137 | `Closeness (structural):` 0.005461
  * `Imports (Out-Degree: 25):` context, errors, fmt, proto, remote, prometheus, model, promslog...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `tsdb/head.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.174)
- **Top Global Matches:** file_cluster_15: 7.174, file_cluster_11: 8.337, file_cluster_16: 8.805
- **Magnitude:** 1328.02 | **LOC:** 2708 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 13.3%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **29**; blast radius 0.83; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (80.0%), Guard Balance (formerly Safety Score) (59.6%)
- **Documentation Coverage:** 19.6875% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Init` **(Defensive Guards)** (Impact: 72.7)
    * *Intent:* // Init loads data from the write ahead log and prepares the head for writes. // It should be called...
  * `gc` **(Many-Argument Workhorses)** (Impact: 47.3)
    * *Intent:* // gc garbage collects old chunks that are strictly before mint and removes // series entirely that ...
  * `NewHead` **(Many-Argument Workhorses)** (Impact: 38.0)
    * *Intent:* // NewHead opens the head block in dir.
  * `Delete` **(Many-Argument Workhorses)** (Impact: 29.4)
    * *Intent:* // Delete all samples in the range of [mint, maxt] for series that satisfy the given // label matche...
  * `truncateChunksBefore` **(Compute Cores)** (Impact: 28.7)
    * *Intent:* // truncateChunksBefore removes all chunks from the series that // have no timestamp at or after min...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 142 instances
* *Async & Concurrency (weighted view):* 7
* *Manual Memory Allocation (weighted view):* 11
* *State Mutation (weighted view):* 491
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 239`, Structural Keywords (return/def/void/export) `structural_boundaries: 349`, Calls & Signatures With Arguments `args: 105`, Function Declarations `func_start: 105`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 207`, TODO / Stub Markers `planned_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* Public / Exported Surface `api: 99`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 70`, Locks & Synchronization `sync_locks: 105`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.83
  * `Betweenness (structural):` 0.000619 | `Closeness (structural):` 0.024629
  * `Imports (Out-Degree: 29):` context, errors, fmt, v2, prometheus, promslog, config, exemplar...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `promql/parser/generated_parser.y` (YACC | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.933)
- **Top Global Matches:** file_cluster_15: 7.933, file_cluster_16: 8.861, file_cluster_2: 9.155
- **Magnitude:** 1306.5 | **LOC:** 1356 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 33.3%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Complexity Load (formerly Cognitive Load) (93.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 81.98% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `maybe_label` **(Compute Cores)** (Impact: 36.0)
    * *Intent:* // Inside of grouping options label names can be recognized as keywords by the lexer. This is a list...
  * `metric_identifier` **(Compute Cores)** (Impact: 31.1)
  * `binary_expr` **(Compute Cores)** (Impact: 26.4)
    * *Intent:* /* * Binary expressions. */ // Operator precedence only works if each of those is listed separately.
  * `nl` **(Compute Cores)** (Impact: 19.7)
  * `histogram_desc_item` **(Compute Cores)** (Impact: 18.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 201 instances
* *State Mutation (weighted view):* 628
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 293`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 581`, Function Declarations `func_start: 178`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 226`, Duplicated Logic `duplicate_logic: 47`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.341
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `web/api/v1/api.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.576)
- **Top Global Matches:** file_cluster_4: 6.576, file_cluster_6: 8.915, file_cluster_15: 12.964
- **Magnitude:** 1219.28 | **LOC:** 2322 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 42.9%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **44**; blast radius 0.491; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (38.5%)
- **Documentation Coverage:** 72.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rules` **(Compute Cores)** (Impact: 61.7)
  * `targets` **(Compute Cores)** (Impact: 38.2)
  * `labelValues` **(Defensive Guards)** (Impact: 33.1)
  * `metricMetadata` **(Compute Cores)** (Impact: 31.9)
  * `series` **(Defensive Guards)** (Impact: 30.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 106 instances
* *Async & Concurrency (weighted view):* 7
* *Manual Memory Allocation (weighted view):* 11
* *State Mutation (weighted view):* 335
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 292`, Structural Keywords (return/def/void/export) `structural_boundaries: 379`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 36`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 123`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 178`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 88`, Documentation Blocks `doc: 36`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.491
  * `Betweenness (structural):` 0.000379 | `Closeness (structural):` 0.004408
  * `Imports (Out-Degree: 38):` context, sha1, hex, json, errors, fmt, regexp, go...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `promql/promqltest/test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.449)
- **Top Global Matches:** file_cluster_4: 5.449, file_cluster_6: 10.39, file_cluster_15: 11.057
- **Magnitude:** 1129.28 | **LOC:** 1842 | **CtrlFlow:** 22.0% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **27**; blast radius 1.567; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (66.4%), Guard Balance (formerly Safety Score) (56.6%)
- **Documentation Coverage:** 21.5686% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compareResult` **(Compute Cores)** (Impact: 72.5)
    * *Intent:* // compareResult compares the result value with the defined expectation.
  * `parseEval` **(Many-Argument Workhorses)** (Impact: 66.8)
  * `runInstantQuery` **(Many-Argument Workhorses)** (Impact: 54.5)
  * `compareNativeHistogram` **(Many-Argument Workhorses)** (Impact: 34.4)
    * *Intent:* // compareNativeHistogram is helper function to compare two native histograms // which can tolerate ...
  * `spansMatch` **(Compute Cores)** (Impact: 33.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 98 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 12
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 321
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 290`, Structural Keywords (return/def/void/export) `structural_boundaries: 333`, Calls & Signatures With Arguments `args: 79`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 125`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 39`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 58`, Documentation Blocks `doc: 46`, Test Assertions `test: 20`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.567
  * `Betweenness (structural):` 0.000582 | `Closeness (structural):` 0.012335
  * `Imports (Out-Degree: 20):` context, embed, errors, fmt, regexp, model, exemplar, histogram...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `tsdb/querier_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.371)
- **Top Global Matches:** file_cluster_15: 6.371, file_cluster_11: 7.553, file_cluster_10: 8.175
- **Magnitude:** 1120.16 | **LOC:** 4014 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **25**; blast radius 0.381; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (82.7%), Guard Balance (formerly Safety Score) (52.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (33.9%), Debt Markers (formerly Tech Debt) (23.6%)
- **Documentation Coverage:** 40.8108% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LabelValues` **(Many-Argument Workhorses)** (Impact: 37.4)
  * `TestPopulateWithTombSeriesIterators` **(I/O & Config Routines)** (Impact: 27.5)
  * `createIdxChkReaders` **(Many-Argument Workhorses)** (Impact: 26.6)
    * *Intent:* // Index: labels -> postings -> chunkMetas -> chunkRef. // ChunkReader: ref -> vals.
  * `BenchmarkQueries` **(Compute Cores)** (Impact: 24.4)
  * `TestPostingsForMatchers` **(I/O & Config Routines)** (Impact: 19.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 111 instances
* *Manual Memory Allocation (weighted view):* 18
* *State Mutation (weighted view):* 354
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 193`, Structural Keywords (return/def/void/export) `structural_boundaries: 284`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 98`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 132`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 29`
* *Architecture:* Public / Exported Surface `api: 88`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 17`, Test Assertions `test: 252`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.381
  * `Betweenness (structural):` 1.8e-05 | `Closeness (structural):` 0.004485
  * `Imports (Out-Degree: 34):` context, errors, fmt, v2, histogram, labels, storage, chunkenc...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `tsdb/index/index.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.464)
- **Top Global Matches:** file_cluster_4: 5.464, file_cluster_15: 9.948, file_cluster_11: 11.048
- **Magnitude:** 1103.1 | **LOC:** 1875 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **19**; blast radius 0.98; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (55.7%), Debt Markers (formerly Tech Debt) (50.0%), Complexity Load (formerly Cognitive Load) (48.0%)
- **Documentation Coverage:** 54.0741% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `newReader` **(Many-Argument Workhorses)** (Impact: 49.1)
  * `Postings` **(Many-Argument Workhorses)** (Impact: 48.0)
  * `AddSeries` **(Many-Argument Workhorses)** (Impact: 40.8)
    * *Intent:* // AddSeries adds the series one at a time along with its chunks.
  * `LabelValues` **(Many-Argument Workhorses)** (Impact: 37.9)
    * *Intent:* // LabelValues returns value tuples that exist for the given label name. // It is not safe to use th...
  * `writePostingsToTmpFiles` **(I/O & Config Routines)** (Impact: 34.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 6 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 111 instances
* *Async & Concurrency (weighted view):* 12
* *Manual Memory Allocation (weighted view):* 15
* *State Mutation (weighted view):* 345
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 251`, Structural Keywords (return/def/void/export) `structural_boundaries: 332`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 123`, TODO / Stub Markers `planned_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 85`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 86`, Documentation Blocks `doc: 44`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.98
  * `Betweenness (structural):` 5e-05 | `Closeness (structural):` 0.026227
  * `Imports (Out-Degree: 8):` bufio, context, binary, errors, fmt, labels, storage, chunks...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `discovery/aws/rds.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.182)
- **Top Global Matches:** file_cluster_4: 6.182, file_cluster_6: 10.08, file_cluster_15: 11.963
- **Magnitude:** 1072.06 | **LOC:** 1000 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **24**; blast radius 0.659; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.8%), Guard Balance (formerly Safety Score) (80.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 37.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `refresh` **(Many-Argument Workhorses)** (Impact: 268.2)
  * `initRdsClient` **(Compute Cores)** (Impact: 18.7)
  * `describeDBClusters` **(Compute Cores)** (Impact: 14.0)
  * `describeDBInstances` **(Many-Argument Workhorses)** (Impact: 12.2)
  * `describeAllDBClusters` **(Compute Cores)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 172 instances
* *Async & Concurrency (weighted view):* 26
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 669
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 193`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 325`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 8`, Locks & Synchronization `sync_locks: 6`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.659
  * `Betweenness (structural):` 2.1e-05 | `Closeness (structural):` 0.004952
  * `Imports (Out-Degree: 8):` context, errors, fmt, aws, config, credentials, stscreds, rds...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `web/ui/mantine-ui/src/state/store.ts` (TYPESCRIPT) | Magnitude: 5.88 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Space Indentation (indent_spaces: 8), Imports & Includes (import: 6), Public / Exported Surface (api: 4)
- `web/ui/react-app/src/pages/targets/TargetLabels.tsx` (TYPESCRIPT) | Magnitude: 10.58 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 14), UI Components (ui_framework: 13), Variable Declarations (core_var_decl: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `web/ui/mantine-ui/src/pages/query/TreeNode.tsx` (TYPESCRIPT) | Magnitude: 41.28 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 371), Variable Declarations (core_var_decl: 92), UI Components (ui_framework: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 61)
- `web/ui/mantine-ui/src/pages/query/ExpressionInput.tsx` (TYPESCRIPT) | Magnitude: 42.64 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 287), Structural Keywords (return/def/void/export) (structural_boundaries: 50), UI Components (ui_framework: 49), Variable Declarations (core_var_decl: 48)
- `web/ui/react-app/src/utils/index.ts` (TYPESCRIPT) | Magnitude: 185.44 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 205), Structural Keywords (return/def/void/export) (structural_boundaries: 122), Variable Declarations (core_var_decl: 60), Branches & Conditionals (branch: 43)
- `web/ui/ui.go` (GO) | Magnitude: 25.76 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 33), Branches & Conditionals (branch: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Short-Circuit Boolean Operators (short_circuit: 4)
- `cmd/prometheus/reload_test.go` (GO) | Magnitude: 68.24 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 153), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Test Assertions (test: 20), File & Network I/O (io: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `storage/remote/stats.go` (GO) | Magnitude: 74.28 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 47), State Mutation (state_mutation: 20), Public / Exported Surface (api: 10), Variable Declarations (core_var_decl: 10)
- `discovery/ovhcloud/dedicated_server.go` (GO) | Magnitude: 66.82 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 13), Public / Exported Surface (api: 11)
- `web/api/v1/openapi_schemas.go` (GO) | Magnitude: 130.22 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1004), Pointers & Addressing (pointers: 288), Structural Keywords (return/def/void/export) (structural_boundaries: 68), Calls & Signatures With Arguments (args: 57)
- `util/notifications/notifications.go` (GO) | Magnitude: 73.52 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 100), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Public / Exported Surface (api: 13), Branches & Conditionals (branch: 11)
- `tsdb/isolation.go` (GO) | Magnitude: 139.76 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 171), Structural Keywords (return/def/void/export) (structural_boundaries: 51), State Mutation (state_mutation: 38), Locks & Synchronization (sync_locks: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `web/ui/react-app/src/pages/graph/GraphHelpers.test.ts` (TYPESCRIPT) | Magnitude: 19.24 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 207), Test Assertions (test: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Calls & Signatures With Arguments (args: 19)
- `cmd/promtool/metrics.go` (GO) | Magnitude: 78.86 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Branches & Conditionals (branch: 16), State Mutation (state_mutation: 7)
- `storage/remote/chunked_test.go` (GO) | Magnitude: 26.36 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 60), Test Assertions (test: 23), Explicit Casts & Conversions (explicit_casts: 8), State Mutation (state_mutation: 7)
- `util/netconnlimit/netconnlimit_test.go` (GO) | Magnitude: 41.26 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 81), Test Assertions (test: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Resource Cleanup (close/free/dispose) (cleanup: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `internal/tools/tools.go` (GO) | Magnitude: 0.01 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Documentation Blocks (doc: 1), Decorators, Annotations & Attributes (decorators: 1)
- `util/junitxml/junitxml.go` (GO) | Magnitude: 42.56 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 35), Public / Exported Surface (api: 21), Pointers & Addressing (pointers: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 12)
- `util/runtime/statfs.go` (GO) | Magnitude: 5.34 | Delta: **0.103** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2), Public / Exported Surface (api: 2)
- `tsdb/fileutil/dir_windows.go` (GO) | Magnitude: 9.62 | Delta: **0.159** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Processes, IPC & RPC (ipc_rpc_bridges: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Explicit Casts & Conversions (explicit_casts: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `discovery/triton/triton_test.go` (GO) | Magnitude: 51.46 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 190), Test Assertions (test: 61), Calls & Signatures With Arguments (args: 12), Function Declarations (func_start: 12)
- `tsdb/record/record_test.go` (GO) | Magnitude: 184.82 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 687), Test Assertions (test: 82), State Mutation (state_mutation: 51), Variable Declarations (core_var_decl: 35)
- `cmd/prometheus/main_test.go` (GO) | Magnitude: 420.54 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 775), Test Assertions (test: 116), Structural Keywords (return/def/void/export) (structural_boundaries: 88), Branches & Conditionals (branch: 74)
- `util/testutil/cmp.go` (GO) | Magnitude: 10.26 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Test Assertions (test: 3), Calls & Signatures With Arguments (args: 2)
- `tsdb/encoding/encoding.go` (GO) | Magnitude: 225.32 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 155), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Public / Exported Surface (api: 50), Calls & Signatures With Arguments (args: 41)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `web/ui/react-app/src/pages/index.ts` (TYPESCRIPT) | Magnitude: 16.66 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 11), Space Indentation (indent_spaces: 10), Variable Declarations (core_var_decl: 10)
- `tsdb/fileutil/mmap_386.go` (GO) | Magnitude: 11.04 | Delta: **0.166** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 1), Global State (globals: 1), Decorators, Annotations & Attributes (decorators: 1), Preprocessor Directives & Macros (macros: 1)
- `tsdb/fileutil/mmap_amd64.go` (GO) | Magnitude: 11.04 | Delta: **0.166** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 1), Global State (globals: 1), Decorators, Annotations & Attributes (decorators: 1), Preprocessor Directives & Macros (macros: 1)
- `tsdb/fileutil/mmap_arm64.go` (GO) | Magnitude: 11.04 | Delta: **0.166** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 1), Global State (globals: 1), Decorators, Annotations & Attributes (decorators: 1), Preprocessor Directives & Macros (macros: 1)
- `discovery/install/install.go` (GO) | Magnitude: 15.58 | Delta: **0.255** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Documentation Blocks (doc: 1), Imports & Includes (import: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `template/template_test.go` (GO) | Magnitude: 43.74 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 561), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Math & Scientific Calls (scientific: 12), Test Assertions (test: 10)
- `config/config_test.go` (GO) | Magnitude: 228.4 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 3029), Test Assertions (test: 223), Pointers & Addressing (pointers: 102), Closures & Lambdas (closures: 50)
- `.github/workflows/stale.yml` (YAML) | Magnitude: 16.48 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Calls & Signatures With Arguments (args: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Event Channels (emit/subscribe/poll) (events: 2)
- `storage/remote/otlptranslator/prometheusremotewrite/histograms_test.go` (GO) | Magnitude: 162.96 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1241), Structural Keywords (return/def/void/export) (structural_boundaries: 73), Test Assertions (test: 46), Closures & Lambdas (closures: 40)
- `discovery/xds/kuma_test.go` (GO) | Magnitude: 76.56 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 246), Test Assertions (test: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Pointers & Addressing (pointers: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `cmd/prometheus/main.go` (GO) | Magnitude: 972.06 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1619), Branches & Conditionals (branch: 227), Structural Keywords (return/def/void/export) (structural_boundaries: 205), State Mutation (state_mutation: 148)
- `model/textparse/nhcbparse.go` (GO) | Magnitude: 232.4 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 242), Branches & Conditionals (branch: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 47), State Mutation (state_mutation: 41)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `web/ui/react-app/src/pages/graph/TimeInput.tsx` (TYPESCRIPT) | Magnitude: 47.66 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 99), Structural Keywords (return/def/void/export) (structural_boundaries: 36), UI Components (ui_framework: 30), Variable Declarations (core_var_decl: 25)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `web/ui/react-app/src/pages/graph/GraphTabContent.test.tsx` (TYPESCRIPT) | Magnitude: 15.86 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Test Assertions (test: 7), Variable Declarations (core_var_decl: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `web/ui/react-app/src/pages/graph/Legend.tsx` (TYPESCRIPT) | Magnitude: 55.1 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 17), Branches & Conditionals (branch: 13)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `promql/engine.go` -> Churn: **100.0%** | Cog Load: 73.3806% | Debt: 11.1784%
- `tsdb/head_test.go` -> Churn: **83.4%** | Cog Load: 25.3144% | Debt: 57.8178%
- `scrape/scrape_test.go` -> Churn: **77.8%** | Cog Load: 48.1555% | Debt: 53.5955%
- `scrape/scrape.go` -> Churn: **71.36%** | Cog Load: 74.4509% | Debt: 25.4072%
- `tsdb/agent/db.go` -> Churn: **69.51%** | Cog Load: 66.7227% | Debt: 62.0348%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `discovery/aws/rds.go` -> **Matt** (100.0% isolated ownership) | Magnitude: 1072.06
- `prompb/io/prometheus/client/decoder.go` -> **Ben Kochie** (100.0% isolated ownership) | Magnitude: 708.94
- `rules/group.go` -> **Ben Kochie** (100.0% isolated ownership) | Magnitude: 631.22
- `tsdb/chunks/head_chunks.go` -> **Ben Kochie** (100.0% isolated ownership) | Magnitude: 581.28
- `tsdb/wlog/wlog.go` -> **Ben Kochie** (100.0% isolated ownership) | Magnitude: 525.92

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `tsdb/db.go` -> **Severity: 0.153** (Bridge: 0.0015 * Flux: 99.993%)
- `discovery/registry.go` -> **Severity: 0.128** (Bridge: 0.0013 * Flux: 99.9996%)
- `config/config.go` -> **Severity: 0.103** (Bridge: 0.001 * Flux: 100.0%)
- `storage/buffer.go` -> **Severity: 0.097** (Bridge: 0.001 * Flux: 100.0%)
- `tsdb/record/record.go` -> **Severity: 0.081** (Bridge: 0.0008 * Flux: 99.9752%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `model/histogram/histogram.go` -> **Severity: 7.382** (Embedded: 0.0988 * Error Risk: 74.7528%)
- `discovery/registry.go` -> **Severity: 6.276** (Embedded: 0.0912 * Error Risk: 68.7901%)
- `storage/buffer.go` -> **Severity: 6.245** (Embedded: 0.0795 * Error Risk: 78.5037%)
- `model/labels/float.go` -> **Severity: 6.103** (Embedded: 0.113 * Error Risk: 53.9915%)
- `model/labels/labels_dedupelabels.go` -> **Severity: 5.886** (Embedded: 0.0781 * Error Risk: 75.3588%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `model/histogram/generic.go` -> **Severity: 1455.667** (Blast Radius: 21.835 * Doc Risk: 66.6667%)
- `model/labels/labels_common.go` -> **Severity: 694.476** (Blast Radius: 40.511 * Doc Risk: 17.1429%)
- `model/histogram/histogram.go` -> **Severity: 516.267** (Blast Radius: 16.896 * Doc Risk: 30.5556%)
- `model/labels/labels_dedupelabels.go` -> **Severity: 459.228** (Blast Radius: 39.417 * Doc Risk: 11.6505%)
- `discovery/targetgroup/targetgroup.go` -> **Severity: 441.98** (Blast Radius: 22.099 * Doc Risk: 20.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 52453 call pairs -- scoped 31.8%, unique 0.0%, ambiguous 17.6%, external 50.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| go | 48565 | 32.7% | 0.0% | 18.9% | 48.4% |
| typescript | 3582 | 20.5% | 0.0% | 1.3% | 78.3% |
| yacc | 143 | 0.0% | 0.0% | 0.0% | 100.0% |
| shell | 136 | 25.0% | 0.0% | 0.0% | 75.0% |
| javascript | 27 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 817 source files by call graph, 0 headers by include count, 601 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `tsdb/tsdbutil/dir_locker.go` | 75 | 327 | 522 |
| `model/labels/labels_common.go` | 59 (+54 possible) | 103 | 137 |
| `tsdb/db_test.go` | 51 (+2 possible) | 181 | 102 |
| `discovery/registry.go` | 41 | 46 | 45 |
| `model/labels/matcher.go` | 32 (+4 possible) | 239 | 294 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| github.com/stretchr/testify | 241 | 244 | 0 |
| react | 129 | 129 | 0 |
| @mantine/core | 59 | 60 | 0 |
| reactstrap | 52 | 52 | 0 |
| @tabler/icons-react | 35 | 35 | 0 |
| github.com/grafana/regexp | 32 | 34 | 0 |
| go.uber.org/atomic | 31 | 31 | 0 |
| enzyme | 27 | 27 | 0 |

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
