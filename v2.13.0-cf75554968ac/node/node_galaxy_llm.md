# ARCHITECTURAL_BRIEF: node
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/nodejs/node` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 8766 analyzed artifact(s), 604769 LOC.
- **Load-bearing artifact:** `lib/assert.js` -- 4327 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `doc/api/index.md` -- pulls in 66 dependencies, the widest assembly point in the scan.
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
| Total Artifacts | 47394 |
| Analyzed Artifacts (Scanned) | 8766 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 38628 |
| Total LOC | 604769 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 18.5% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6065 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2675 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 5.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.3522 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 232 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 7261 | 445300 | 82.8% |
| CPP | 542 | 136818 | 6.2% |
| PLAINTEXT | 251 | 125 | 2.9% |
| MARKDOWN | 180 | 0 | 2.1% |
| PYTHON | 154 | 6200 | 1.8% |
| TYPESCRIPT | 119 | 2837 | 1.4% |
| JSON | 116 | 2577 | 1.3% |
| C | 108 | 7402 | 1.2% |
| BMS | 18 | 86 | 0.2% |
| SHELL | 4 | 124 | 0.0% |
| R | 4 | 196 | 0.0% |
| MAKEFILE | 3 | 2177 | 0.0% |
| YAML | 1 | 10 | 0.0% |
| NIX | 1 | 99 | 0.0% |
| ASSEMBLY | 1 | 22 | 0.0% |
| XML | 1 | 0 | 0.0% |
| M4 | 1 | 2 | 0.0% |
| BATCH | 1 | 794 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 8644 |
| unknown | unknown | 121 |
| utf-8 | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 41%, Data / Markup / Trivial 19%, Callbacks & Closures Files 10%, State Mutators Files 9%, Large Core Modules (3) 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 8331 | 95.0% |
| Unknown | 121 | 1.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 308 | 3.5% |
| Static: Minified & Vendor Opaque Mass | 6 | 0.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 38628*

**Composition by Extension & Reason:**
- `.js`: 12953x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 137x Excluded (ignored directory: node_modules), 16x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.h`: 6985x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: node_modules)
- `.c`: 2734x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cc`: 2684x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 1382x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 12x Excluded (ignored directory: node_modules), 10x Unsupported Format (.undeterminable)
- `.txt`: 1153x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.rs`: 979x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cpp`: 850x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.html`: 841x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 3866 LOC)
- `.s`: 775x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.hpp`: 635x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 446x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 79x Excluded (ignored directory: node_modules), 4x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.py`: 527x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 433x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (ignored directory: node_modules), 1x Excluded (Lexical Monotony: High structural repetition detected in 4636 LOC)
- `.mjs`: 392x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 24x Excluded: Neighborhood Micro-Mass Limit Exceeded, 17x Excluded (ignored directory: node_modules)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 9.6 | 2.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 96.2 | 26.4 | 35.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 2.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.7 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 3.0 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 20.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 10.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 3.5 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 76.9 | 1.6 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 40.5 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 7457 | 1225 | 1 | `src/cares_wrap.cc` |
| cleanup | 5112 | 2081 | 2 | `test/parallel/test-readline-interface.js` |
| guards | 20869 | 2220 | 4 | `src/env.h` |
| danger | 6246 | 1698 | 1 | `test/fixtures/keys/Makefile` |
| concurrency | 18901 | 2454 | 5 | `test/parallel/test-fs-promises-file-handle-writer.js` |
| connectivity | 4453 | 1230 | 1 | `typings/primordials.d.ts` |
| io | 6680 | 1371 | 2 | `test/parallel/test-fs-null-bytes.js` |
| crypto | 464 | 444 | 0 | `test/parallel/test-tls-ocsp-callback.js` |
| ipc | 1983 | 479 | 0 | `src/stream_pipe.cc` |
| time | 438 | 163 | 0 | `test/fixtures/permission/fs-write.js` |
| serialization | 577 | 288 | 0 | `test/parallel/test-mime-api.js` |
| regex | 6015 | 1114 | 1 | `test/es-module/test-esm-loader-chaining.mjs` |
| events | 10541 | 2633 | 3 | `test/parallel/test-readline-interface.js` |
| tests | 40010 | 4847 | 10 | `test/parallel/test-runner-mocking.js` |
| docs | 1838 | 240 | 0 | `lib/internal/quic/quic.js` |
| debt | 4381 | 1448 | 1 | `test/parallel/test-console.js` |
| mutation | 116479 | 7238 | 24 | `configure.py` |
| dead_code | 4902 | 1073 | 1 | `src/js_native_api_v8.cc` |
| credential | 2967 | 33 | 0 | `src/node_root_certs.h` |
| threat | 221 | 60 | 0 | `test/parallel/test-punycode.js` |
| ml_ai | 58 | 7 | 0 | `typings/primordials.d.ts` |
| ui | 145 | 37 | 0 | `test/parallel/test-util-inspect.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `test/parallel/test-fs-null-bytes.js` (Hits: 183)
- `Makefile` (Hits: 144)
- `test/parallel/test-trace-events-fs-async.js` (Hits: 130)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **assert.js** (`lib/assert.js`) — 4327 inbound connections
2. **tmpdir.js** (`test/common/tmpdir.js`) — 761 inbound connections
3. **fs.js** (`lib/fs.js`) — 740 inbound connections
4. **child_process.js** (`lib/child_process.js`) — 622 inbound connections
5. **index.mjs** (`test/common/index.mjs`) — 575 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.md** (`doc/api/index.md`) — 66 outbound dependencies
2. **node.cc** (`src/node.cc`) — 59 outbound dependencies
3. **env.h** (`src/env.h`) — 40 outbound dependencies
4. **test-module-loading.js** (`test/sequential/test-module-loading.js`) — 39 outbound dependencies
5. **inspector_agent.cc** (`src/inspector_agent.cc`) — 39 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `formatIterator` **(Many-Argument Workhorses)** (@ `lib/internal/util/inspect.js`) -> Impact: **425.6** | LOC: 551
- `constructor` **(Many-Argument Workhorses)** (@ `lib/repl.js`) -> Impact: **402.3** | LOC: 690
- `formatRaw` **(Many-Argument Workhorses)** (@ `lib/internal/util/inspect.js`) -> Impact: **294.3** | LOC: 295
- `WriteByteVectorLiteral` **(Many-Argument Workhorses)** (@ `src/node_snapshotable.cc`) -> Impact: **277.8** | LOC: 1000
- `objectComparisonStart` **(Many-Argument Workhorses)** (@ `lib/internal/util/comparisons.js`) -> Impact: **271.9** | LOC: 160
- `parse` **(Many-Argument Workhorses)** (@ `lib/url.js`) -> Impact: **260.5** | LOC: 330
- `OptionsParser::Parse` **(Many-Argument Workhorses)** (@ `src/node_options-inl.h`) -> Impact: **208.3** | LOC: 197
- `emitKeys` **(Compute Cores)** (@ `lib/internal/readline/utils.js`) -> Impact: **202.7** | LOC: 293
  * *Intent:* */
- `setupPreview` **(Many-Argument Workhorses)** (@ `lib/internal/repl/utils.js`) -> Impact: **199.9** | LOC: 376
- `setupChannel` **(Many-Argument Workhorses)** (@ `lib/internal/child_process.js`) -> Impact: **190.8** | LOC: 376

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `test/fixtures/keys` | 101 | 490000.25 | 0.0% | 0.0% |
| `test/parallel` | 4084 | 94524.57 | 6.56% | 0.0% |
| `deps/openssl/openssl/apps` | 14 | 70000.0 | 0.0% | 0.0% |
| `src` | 264 | 39996.62 | 17.25% | 29.5% |
| `lib` | 55 | 21387.4 | 45.23% | 3.9% |
| `lib/internal` | 53 | 10087.36 | 44.87% | 5.85% |
| `__monolith__` | 23 | 8001.46 | 8.57% | 2.23% |
| `lib/internal/streams` | 19 | 6020.58 | 66.24% | 13.47% |
| `test/es-module` | 223 | 5491.89 | 3.2% | 0.0% |
| `lib/internal/util` | 8 | 5290.16 | 44.21% | 2.04% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `benchmark/async_hooks/promises.js` -> **100.0%** Exposure
- `typings/internalBinding/buffer.d.ts` -> **100.0%** Exposure
- `typings/internalBinding/http_parser.d.ts` -> **100.0%** Exposure
- `typings/internalBinding/inspector.d.ts` -> **100.0%** Exposure
- `typings/internalBinding/messaging.d.ts` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `android_configure.py` -> **100.0%** Exposure
- `configure.py` -> **100.0%** Exposure
- `benchmark/_cli.js` -> **100.0%** Exposure
- `benchmark/assert/deepequal-buffer.js` -> **100.0%** Exposure
- `benchmark/buffers/buffer-swap.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/js_native_api_v8.cc` -> **137** Orphaned Functions | **2** Duplicates
- `src/node_http2.cc` -> **105** Orphaned Functions | **0** Duplicates
- `src/env.cc` -> **89** Orphaned Functions | **0** Duplicates
- `src/quic/session.cc` -> **88** Orphaned Functions | **0** Duplicates
- `src/crypto/crypto_tls.cc` -> **79** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `test/parallel/test-crypto.js` -> **100.0%** Exposure
- `test/parallel/test-tls-use-after-free-regression.js` -> **100.0%** Exposure
- `src/node_root_certs.h` -> **100.0%** Exposure
- `test/parallel/test-tls-cert-ext-encoding.js` -> **99.9999%** Exposure
- `test/parallel/test-tls-root-certificates.js` -> **99.999%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `10` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `19886` packages imported that bypass the dependency whitelist.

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deps/npm/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deps/openssl/openssl/apps/ca-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deps/openssl/openssl/apps/client.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deps/openssl/openssl/apps/dsa-ca.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deps/openssl/openssl/apps/dsa-pca.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deps/openssl/openssl/apps/dsa1024.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deps/openssl/openssl/apps/dsa512.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deps/openssl/openssl/apps/dsap.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deps/openssl/openssl/apps/pca-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deps/openssl/openssl/apps/privkey.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deps/openssl/openssl/apps/rsa8192.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deps/openssl/openssl/apps/s1024key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deps/openssl/openssl/apps/s512-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deps/openssl/openssl/apps/server.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `deps/openssl/openssl/apps/server2.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/fixtures/0-dns/0-dns-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/fixtures/dotenv/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/fixtures/keys/agent1-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/fixtures/keys/agent1.pfx` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/fixtures/keys/agent10-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/fixtures/keys/agent10.pfx` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/fixtures/keys/agent11-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/fixtures/keys/agent2-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/fixtures/keys/agent3-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.026
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `src/inspector/main_thread_interface.cc` (CPP) | Magnitude: 142.62 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 191), Structural Keywords (return/def/void/export) (structural_boundaries: 73), Calls & Signatures With Arguments (args: 49), Function Declarations (func_start: 41)
- `src/memory_tracker.h` (CPP) | Magnitude: 25.96 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 144), Space Indentation (indent_spaces: 135), Immutability (const/readonly/final) (immutability_locks: 99), Variable Declarations (core_var_decl: 41)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `test/parallel/test-fs-watch-ignore-recursive-glob.js` (JAVASCRIPT) | Magnitude: 2.9 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Variable Declarations (core_var_decl: 11), Imports & Includes (import: 6), snake_case Names (design_snake_case: 6)
- `test/pummel/test-heapdump-zlib.js` (JAVASCRIPT) | Magnitude: 15.5 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 6), Imports & Includes (import: 4)
- `test/parallel/test-stream-iter-consumers-tap.js` (JAVASCRIPT) | Magnitude: 74.76 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Variable Declarations (core_var_decl: 22), snake_case Names (design_snake_case: 17), Test Assertions (test: 16)
- `test/cctest/test_report.cc` (CPP) | Magnitude: 17.5 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Test Assertions (test: 14), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 14)
- `test/parallel/test-string-decoder-end.js` (JAVASCRIPT) | Magnitude: 36.66 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 13), State Mutation (state_mutation: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `src/node_options.h` (CPP) | Magnitude: 82.06 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 430), Variable Declarations (core_var_decl: 177), snake_case Names (design_snake_case: 173), Structural Keywords (return/def/void/export) (structural_boundaries: 127)
- `test/parallel/test-http2-options-server-request.js` (JAVASCRIPT) | Magnitude: 2.74 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6)
- `lib/internal/test_runner/tests_stream.js` (JAVASCRIPT) | Magnitude: 75.3 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 147), Calls & Signatures With Arguments (args: 18), Function Declarations (func_start: 18), Public / Exported Surface (api: 17)
- `benchmark/buffers/buffer-swap.js` (JAVASCRIPT) | Magnitude: 53.92 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Variable Declarations (core_var_decl: 13), State Mutation (state_mutation: 11), snake_case Names (design_snake_case: 11)
- `test/parallel/test-vm-symbols.js` (JAVASCRIPT) | Magnitude: 4.5 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 4), Imports & Includes (import: 3), Calls & Signatures With Arguments (args: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `test/parallel/test-sqlite-template-tag.js` (JAVASCRIPT) | Magnitude: 35.54 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 95), Test Assertions (test: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Variable Declarations (core_var_decl: 22)
- `src/crypto/crypto_kmac.cc` (CPP) | Magnitude: 1.28 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 134), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Pointers & Addressing (pointers: 41), Branches & Conditionals (branch: 26)
- `src/tty_wrap.h` (CPP) | Magnitude: 16.64 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 5), Preprocessor Directives & Macros (macros: 4)
- `test/addons/openssl-client-cert-engine/testengine.cc` (CPP) | Magnitude: 34.4 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Calls & Signatures With Arguments (args: 10), Imports & Includes (import: 8)
- `test/parallel/test-timers.js` (JAVASCRIPT) | Magnitude: 40.02 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Calls & Signatures With Arguments (args: 7), Async & Concurrency (concurrency: 7), Closures & Lambdas (closures: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `test/fixtures/es-module-loaders/hooks-initialize.mjs` (JAVASCRIPT) | Magnitude: 0.01 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Public / Exported Surface (api: 1)
- `test/parallel/test-debugger-extract-function-name.mjs` (JAVASCRIPT) | Magnitude: 54.56 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Regex & String Matching (regex_execution: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Function Declarations (func_start: 12)
- `test/parallel/test-compile-cache-api-env.js` (JAVASCRIPT) | Magnitude: 8.64 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Regex & String Matching (regex_execution: 24), Test Assertions (test: 14), Variable Declarations (core_var_decl: 8)
- `test/parallel/test-compile-cache-api-options-portable-env.js` (JAVASCRIPT) | Magnitude: 8.68 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Regex & String Matching (regex_execution: 24), Test Assertions (test: 12), Variable Declarations (core_var_decl: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `lib/internal/webstreams/adapters.js` (JAVASCRIPT) | Magnitude: 569.72 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 757), Variable Declarations (core_var_decl: 99), Structural Keywords (return/def/void/export) (structural_boundaries: 97), Calls & Signatures With Arguments (args: 89)
- `benchmark/url/urlpattern-parse.js` (JAVASCRIPT) | Magnitude: 9.8 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 5), Imports & Includes (import: 3)
- `src/node_cjs_lexer.cc` (CPP) | Magnitude: 23.94 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Calls & Signatures With Arguments (args: 9), Imports & Includes (import: 6)
- `test/parallel/test-compile-cache-portable-esm.js` (JAVASCRIPT) | Magnitude: 5.36 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Variable Declarations (core_var_decl: 9), Imports & Includes (import: 6), snake_case Names (design_snake_case: 6)
- `lib/internal/streams/utils.js` (JAVASCRIPT) | Magnitude: 238.34 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 232), Short-Circuit Boolean Operators (short_circuit: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 64), Branches & Conditionals (branch: 47)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `test/js-native-api/test_number/test_number.c` (C) | Magnitude: 16.26 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Pointers & Addressing (pointers: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Calls & Signatures With Arguments (args: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `test/js-native-api/test_conversions/test_null.c` (C) | Magnitude: 6.04 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Calls & Signatures With Arguments (args: 16), Pointers & Addressing (pointers: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `src/callback_queue.h` (CPP) | Magnitude: 19.02 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Defensive Checks (assert/try/guards) (safety: 10), Calls & Signatures With Arguments (args: 9)
- `src/crypto/crypto_argon2.h` (CPP) | Magnitude: 0.03 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Calls & Signatures With Arguments (args: 13), Immutability (const/readonly/final) (immutability_locks: 9)
- `test/cctest/test_string_bytes.cc` (CPP) | Magnitude: 13.56 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Test Assertions (test: 15), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 12)
- `test/cctest/inspector/test_node_protocol.cc` (CPP) | Magnitude: 3.16 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Variable Declarations (core_var_decl: 6), Pointers & Addressing (pointers: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `test/sequential/test-cpu-prof-name.js` (JAVASCRIPT) | Magnitude: 16.22 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 11), Imports & Includes (import: 8)
- `benchmark/url/urlpattern-test.js` (JAVASCRIPT) | Magnitude: 9.92 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 6), Imports & Includes (import: 3)
- `test/addons/report-fatalerror/test.js` (JAVASCRIPT) | Magnitude: 1.98 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Variable Declarations (core_var_decl: 17), snake_case Names (design_snake_case: 15), Imports & Includes (import: 8)
- `benchmark/path/makeLong-win32.js` (JAVASCRIPT) | Magnitude: 7.98 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Variable Declarations (core_var_decl: 3), snake_case Names (design_snake_case: 3), Branches & Conditionals (branch: 2)
- `test/parallel/test-crypto-psychic-signatures.js` (JAVASCRIPT) | Magnitude: 18.6 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/api/embed_helpers.cc` (CPP) | Magnitude: 138.98 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 221), Pointers & Addressing (pointers: 102), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Branches & Conditionals (branch: 31)
- `src/stream_base.cc` (CPP) | Magnitude: 422.7 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 567), Pointers & Addressing (pointers: 208), Structural Keywords (return/def/void/export) (structural_boundaries: 113), Variable Declarations (core_var_decl: 101)
- `src/crypto/crypto_context.cc` (CPP) | Magnitude: 10.62 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1557), Pointers & Addressing (pointers: 380), Structural Keywords (return/def/void/export) (structural_boundaries: 285), Branches & Conditionals (branch: 271)
- `test/common/child_process.js` (JAVASCRIPT) | Magnitude: 127.38 | Delta: **0.14** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 119), Branches & Conditionals (branch: 21), Variable Declarations (core_var_decl: 19), State Mutation (state_mutation: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `lib/child_process.js` (JAVASCRIPT) | Magnitude: 772.72 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 621), Branches & Conditionals (branch: 138), Variable Declarations (core_var_decl: 117), State Mutation (state_mutation: 90)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `test/fixtures/errors/timeout_throw.js` (JAVASCRIPT) | Magnitude: 0.01 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1), Async & Concurrency (concurrency: 1), Closures & Lambdas (closures: 1)
- `test/parallel/test-stdio-closed.js` (JAVASCRIPT) | Magnitude: 15.6 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9), Imports & Includes (import: 5)
- `test/js-native-api/6_object_wrap/myobject.cc` (CPP) | Magnitude: 57.64 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 169), Pointers & Addressing (pointers: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Function Declarations (func_start: 15)
- `test/test-runner/test-run-watch-cwd-isolation-process.mjs` (JAVASCRIPT) | Magnitude: 16.6 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 7), Variable Declarations (core_var_decl: 5)
- `typings/internalBinding/util.d.ts` (TYPESCRIPT) | Magnitude: 1.96 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Calls & Signatures With Arguments (args: 20), Function Declarations (func_start: 20), Unreferenced Definitions (unreferenced_by_name: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `benchmark/url/url-searchparams-inspect.js` (JAVASCRIPT) | Magnitude: 34.3 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 12), Branches & Conditionals (branch: 8)
- `lib/internal/main/check_syntax.js` (JAVASCRIPT) | Magnitude: 42.72 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Imports & Includes (import: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Branches & Conditionals (branch: 7)
- `benchmark/fs/writefile-promises.js` (JAVASCRIPT) | Magnitude: 93.02 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Variable Declarations (core_var_decl: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 15), State Mutation (state_mutation: 15)
- `lib/internal/test_runner/reporter/lcov.js` (JAVASCRIPT) | Magnitude: 63.14 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), State Mutation (state_mutation: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Variable Declarations (core_var_decl: 11)
- `test/async-hooks/verify-graph.js` (JAVASCRIPT) | Magnitude: 102.44 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Branches & Conditionals (branch: 18), Variable Declarations (core_var_decl: 17), State Mutation (state_mutation: 16)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `src/node_sqlite.cc` -> Churn: **76.86%** | Cog Load: 25.6285% | Debt: 52.7246%
- `lib/internal/test_runner/test.js` -> Churn: **73.74%** | Cog Load: 94.2479% | Debt: 11.4098%
- `lib/repl.js` -> Churn: **73.74%** | Cog Load: 90.872% | Debt: 9.879%
- `src/node_zlib.cc` -> Churn: **73.74%** | Cog Load: 50.5852% | Debt: 96.3736%
- `lib/internal/fs/promises.js` -> Churn: **52.53%** | Cog Load: 95.4919% | Debt: 8.0183%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `lib/internal/util/inspect.js` -> **Hiroki Osame** (100.0% isolated ownership) | Magnitude: 3552.3
- `lib/fs.js` -> **Juan José** (100.0% isolated ownership) | Magnitude: 2013.76
- `lib/internal/streams/readable.js` -> **Thomas Watson** (100.0% isolated ownership) | Magnitude: 1581.34
- `lib/internal/util/comparisons.js` -> **Ruben Bridgewater** (100.0% isolated ownership) | Magnitude: 1197.7
- `lib/url.js` -> **René** (100.0% isolated ownership) | Magnitude: 1189.8

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `lib/assert.js` -> **Severity: 0.499** (Bridge: 0.005 * Flux: 99.9849%)
- `lib/internal/util.js` -> **Severity: 0.363** (Bridge: 0.0036 * Flux: 99.942%)
- `lib/fs.js` -> **Severity: 0.295** (Bridge: 0.0029 * Flux: 99.9999%)
- `lib/internal/errors.js` -> **Severity: 0.234** (Bridge: 0.0023 * Flux: 99.9402%)
- `lib/internal/v8/startup_snapshot.js` -> **Severity: 0.23** (Bridge: 0.0023 * Flux: 99.3638%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `lib/internal/util/inspect.js` -> **Severity: 21.935** (Embedded: 0.3065 * Error Risk: 71.5678%)
- `lib/internal/util.js` -> **Severity: 20.155** (Embedded: 0.3308 * Error Risk: 60.9267%)
- `lib/path.js` -> **Severity: 20.087** (Embedded: 0.2656 * Error Risk: 75.627%)
- `lib/internal/errors.js` -> **Severity: 19.979** (Embedded: 0.3321 * Error Risk: 60.1522%)
- `lib/assert.js` -> **Severity: 18.062** (Embedded: 0.3248 * Error Risk: 55.6043%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `lib/internal/errors.js` -> **Severity: 5043.343** (Blast Radius: 73.375 * Doc Risk: 68.7338%)
- `lib/internal/util.js` -> **Severity: 4609.283** (Blast Radius: 57.185 * Doc Risk: 80.603%)
- `lib/internal/util/types.js` -> **Severity: 3149.9** (Blast Radius: 31.499 * Doc Risk: 100.0%)
- `lib/internal/crypto/keys.js` -> **Severity: 2752.899** (Blast Radius: 30.176 * Doc Risk: 91.2281%)
- `lib/internal/util/inspect.js` -> **Severity: 2043.938** (Blast Radius: 22.932 * Doc Risk: 89.1304%)

- **Mainframe skeleton completeness:** n/a (no channel has facts) (mean channel ratio; channel table in the audit report, section 7). Top missing inputs: none.

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 2599 literal sites + 49 sites through wrappers = 2648
- **`memory_alloc`:** 1634 literal sites + 338 sites through wrappers = 1972
- **`panics_and_aborts`:** 3376 literal sites + 112 sites through wrappers = 3488

- `CHECK_ENV_NOT_IN_GC` (macro, memory_alloc, via CheckGCAccess): 66 call sites in 2 files -- `src/js_native_api_v8.h`
- `napi_create_object` (function, memory_alloc, via CHECK_ENV_NOT_IN_GC): 54 call sites in 19 files -- `src/js_native_api_v8.cc`
- `NAPI_PREAMBLE` (macro, memory_alloc, via CHECK_ENV_NOT_IN_GC): 52 call sites in 2 files -- `src/js_native_api_v8.h`
- `fail` (function, panics_and_aborts, primitive): 24 call sites in 1 files -- `benchmark/net/tcp-raw-pipe.js`
- `napi_create_uint32` (function, memory_alloc, via CHECK_ENV_NOT_IN_GC): 22 call sites in 16 files -- `src/js_native_api_v8.cc`
- `fail` (function, panics_and_aborts, primitive): 19 call sites in 1 files -- `benchmark/net/tcp-raw-c2s.js`
- `napi_get_undefined` (function, memory_alloc, via CHECK_ENV_NOT_IN_GC): 18 call sites in 14 files -- `src/js_native_api_v8.cc`
- `fail` (function, panics_and_aborts, primitive): 16 call sites in 1 files -- `benchmark/net/tcp-raw-s2c.js`
- `PROCEDURE` (macro, memory_alloc, via napi_is_exception_pending): 15 call sites in 1 files -- `test/js-native-api/test_object/test_exceptions.c`
- `napi_create_int32` (function, memory_alloc, via CHECK_ENV_NOT_IN_GC): 15 call sites in 12 files -- `src/js_native_api_v8.cc`
- `napi_create_double` (function, memory_alloc, via CHECK_ENV_NOT_IN_GC): 12 call sites in 9 files -- `src/js_native_api_v8.cc`
- `napi_get_global` (function, memory_alloc, via CHECK_ENV_NOT_IN_GC): 12 call sites in 10 files -- `src/js_native_api_v8.cc`
*(+85 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 148009 call pairs -- scoped 33.5%, unique 1.2%, ambiguous 23.5%, external 41.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 97279 | 34.3% | 0.0% | 29.6% | 36.1% |
| cpp | 47808 | 33.1% | 1.5% | 12.5% | 52.9% |
| c | 2102 | 9.5% | 53.5% | 0.0% | 37.0% |
| python | 634 | 26.5% | 0.0% | 0.0% | 73.5% |
| typescript | 125 | 16.0% | 0.0% | 8.0% | 76.0% |
| shell | 34 | 11.8% | 0.0% | 0.0% | 88.2% |
| makefile | 22 | 0.0% | 0.0% | 0.0% | 100.0% |
| r | 5 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 3508 source files by call graph, 246 headers by include count, 5012 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `lib/assert.js` | 3322 (+980 possible) | 1690 | 480 |
| `lib/fs.js` | 368 (+347 possible) | 250 | 27 |
| `lib/internal/url.js` | 208 (+504 possible) | 128 | 176 |
| `src/node_errors.cc` | 204 (+1 possible) | 1353 | 1001 |
| `src/js_native_api_v8.cc` | 148 (+13 possible) | 930 | 463 |

| Header | Files that include it |
|---|---|
| `src/env-inl.h` | 139 |
| `src/node.h` | 125 |
| `src/util-inl.h` | 115 |
| `src/node_external_reference.h` | 74 |
| `src/memory_tracker-inl.h` | 73 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| openssl | 56 | 406 | 196 |
| data:text | 7 | 8 | 0 |
| zlib | 7 | 25 | 12 |
| uniscribe | 6 | 9 | 2 |
| icu | 5 | 31 | 8 |
| never-settle-load | 4 | 4 | 0 |
| never-settle-resolve | 4 | 4 | 0 |
| c-ares | 3 | 43 | 35 |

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
