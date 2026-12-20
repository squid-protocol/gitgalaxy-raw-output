# ARCHITECTURAL_BRIEF: deno
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/denoland/deno.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 10294 analyzed artifact(s), 752009 LOC.
- **Load-bearing artifact:** `libs/core/lib.rs` -- 289 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `libs/core/lib.rs` -- pulls in 200 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `tests/specs/compile/npmrc_auto_install/.npmrc` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 11685 |
| Analyzed Artifacts (Scanned) | 10294 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1391 |
| Total LOC | 752009 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 88.1% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6264 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1177 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 4.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.2143 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 198 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 2762 | 204926 | 26.8% |
| PLAINTEXT | 2738 | 51 | 26.6% |
| JSON | 2542 | 50661 | 24.7% |
| JAVASCRIPT | 1176 | 81180 | 11.4% |
| RUST | 897 | 414266 | 8.7% |
| MARKDOWN | 110 | 0 | 1.1% |
| HTML | 17 | 287 | 0.2% |
| YAML | 12 | 42 | 0.1% |
| CSS | 11 | 69 | 0.1% |
| SQLITE | 9 | 44 | 0.1% |
| XML | 8 | 0 | 0.1% |
| C | 3 | 103 | 0.0% |
| PYTHON | 2 | 16 | 0.0% |
| CPP | 2 | 40 | 0.0% |
| M4 | 2 | 77 | 0.0% |
| NIX | 1 | 137 | 0.0% |
| CSHARP | 1 | 100 | 0.0% |
| POWERSHELL | 1 | 10 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 6 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 10228 |
| unknown | unknown | 49 |
| utf-8 | bom | 9 |
| cp1252 | cp1252-fallback | 6 |
| utf-16-be | bom | 1 |
| utf-16-le | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 78%, Declarative / Non-Code 5%, Large Core Modules (3) 5%, State Mutators Files 3%, Callbacks & Closures Files 2%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 7443 | 72.3% |
| Unknown | 49 | 0.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2798 | 27.2% |
| Static: Minified & Vendor Opaque Mass | 4 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1391*

**Composition by Extension & Reason:**
- `.tgz`: 242x Excluded (Explicitly Denied Extension: '.tgz')
- `.ts`: 63x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 61x Excluded (ignored directory: coverage), 49x Excluded (ignored directory: dist)
- `.js`: 65x Excluded (ignored directory: node_modules), 53x Excluded (ignored directory: dist), 14x Excluded (ignored directory: coverage)
- `.toml`: 79x Unsupported Format (.toml), 58x Excluded (Unsupported Extension: '.toml'), 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 61x Excluded (ignored directory: node_modules), 58x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `no_extension`: 61x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 32x Unsupported Format (.undeterminable), 3x Excluded (Binary Format Detected)
- `.out`: 48x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 36x Excluded (ignored directory: coverage), 2x Excluded (ignored directory: out)
- `.jsonc`: 45x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 17x Excluded (ignored directory: coverage), 2x Excluded (ignored directory: vendor)
- `.lock`: 42x Excluded (Unsupported Extension: '.lock')
- `.pem`: 23x Excluded (Unsupported Extension: '.pem')
- `.wasm`: 17x Excluded (Unsupported Extension: '.wasm'), 1x Excluded (ignored directory: node_modules)
- `.der`: 16x Excluded (Explicitly Denied Extension: '.der')
- `.rs`: 6x Excluded (ignored directory: coverage), 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 120 LOC)
- `.yml`: 1x Excluded (Machine-Generated Source Code Signature: 50 LOC), 1x Excluded (Machine-Generated Source Code Signature: 5833 LOC), 1x Excluded (Machine-Generated Source Code Signature: 39 LOC)
- `.png`: 9x Excluded (Explicitly Denied Extension: '.png')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 5.1 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 96.1 | 13.1 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 4.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.5 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 9.2 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 12.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 6.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 88.8 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 4.0 | 0.5 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 4.3 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 26.3 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 5114 | 697 | 0 | `libs/core/uv_compat/tests.rs` |
| cleanup | 2411 | 421 | 0 | `cli/tsc/dts/lib.dom.d.ts` |
| guards | 20572 | 1245 | 2 | `cli/tsc/dts/lib.dom.d.ts` |
| danger | 17110 | 1347 | 1 | `cli/tsc/dts/lib.dom.d.ts` |
| concurrency | 24353 | 1423 | 2 | `tests/unit/serve_test.ts` |
| connectivity | 27462 | 2241 | 2 | `cli/tsc/dts/typescript.d.ts` |
| io | 2403 | 411 | 0 | `tests/unit_node/http_test.ts` |
| crypto | 46 | 40 | 0 | `cli/tsc/dts/node/process.d.cts` |
| ipc | 735 | 234 | 0 | `tests/unit_node/worker_threads_test.ts` |
| time | 653 | 184 | 0 | `tests/unit/utime_test.ts` |
| serialization | 409 | 189 | 0 | `libs/npm/registry.rs` |
| regex | 4016 | 459 | 0 | `tests/unit_node/sqlite_test.ts` |
| events | 3623 | 450 | 0 | `cli/tsc/dts/lib.dom.d.ts` |
| tests | 11310 | 608 | 0 | `tests/integration/lsp_tests.rs` |
| docs | 26983 | 886 | 0 | `cli/tsc/dts/lib.dom.d.ts` |
| debt | 8339 | 2052 | 1 | `cli/tsc/dts/lib.dom.d.ts` |
| mutation | 91750 | 2669 | 11 | `tests/integration/lsp_tests.rs` |
| dead_code | 6074 | 828 | 0 | `cli/tsc/dts/lib.dom.d.ts` |
| credential | 605 | 255 | 0 | `tools/deno.lock.json` |
| threat | 110 | 53 | 0 | `ext/node/polyfills/internal/buffer.d.ts` |
| ml_ai | 754 | 136 | 0 | `libs/core/core.d.ts` |
| ui | 97 | 43 | 0 | `ext/webidl/00_webidl.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/unit_node/http_test.ts` (Hits: 119)
- `tests/unit/fetch_test.ts` (Hits: 111)
- `tests/unit_node/_fs/_fs_raw_fd_test.ts` (Hits: 78)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **lib.rs** (`libs/core/lib.rs`) — 289 inbound connections
2. **mod.rs** (`libs/ops/op2/mod.rs`) — 151 inbound connections
3. **error.rs** (`libs/core/error.rs`) — 136 inbound connections
4. **ops.rs** (`libs/core/ops.rs`) — 114 inbound connections
5. **test_util.ts** (`tests/unit/test_util.ts`) — 105 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **lib.rs** (`libs/core/lib.rs`) — 200 outbound dependencies
2. **language_server.rs** (`cli/lsp/language_server.rs`) — 121 outbound dependencies
3. **lib.rs** (`ext/telemetry/lib.rs`) — 120 outbound dependencies
4. **tsc.rs** (`cli/lsp/tsc.rs`) — 116 outbound dependencies
5. **process.rs** (`runtime/subprocess_windows/src/process.rs`) — 112 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `formatRaw` **(Many-Argument Workhorses)** (@ `ext/web/01_console.js`) -> Impact: **435.0** | LOC: 420
- `urlParse` **(Many-Argument Workhorses)** (@ `ext/node/polyfills/url.ts`) -> Impact: **264.2** | LOC: 324
- `objectComparisonStart` **(Many-Argument Workhorses)** (@ `ext/node/polyfills/internal/util/comparisons.ts`) -> Impact: **255.3** | LOC: 187
- `sync_resolution_with_fs` **(Many-Argument Workhorses)** (@ `libs/npm_installer/local.rs`) -> Impact: **249.5** | LOC: 764
- `iterateSubpatterns` **(Many-Argument Workhorses)** (@ `ext/node/polyfills/_fs/_fs_glob.ts`) -> Impact: **217.5** | LOC: 262
- `emitKeys` **(Compute Cores)** (@ `ext/node/polyfills/internal/readline/utils.mjs`) -> Impact: **202.4** | LOC: 456
  * *Intent:* */
- `importKeyRSA` **(Many-Argument Workhorses)** (@ `ext/crypto/00_crypto.js`) -> Impact: **197.4** | LOC: 420
- `write_standalone_binary` **(Many-Argument Workhorses)** (@ `cli/standalone/binary.rs`) -> Impact: **194.1** | LOC: 521
  * *Intent:* /// This functions creates a standalone deno binary by appending a bundle /// and magic trailer to the currently executing binary.
- `resolve_peers_of_node` **(Many-Argument Workhorses)** (@ `libs/npm/resolution/graph.rs`) -> Impact: **194.1** | LOC: 452
  * *Intent:* /// Recursively resolve peer deps for a node and its subtree. /// /// Returns which peers bubble up (resolved from outside this subtree) /// and the f...
- `resolveObject` **(Compute Cores)** (@ `ext/node/polyfills/url.ts`) -> Impact: **192.6** | LOC: 288

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `tests/testdata/tls` | 7 | 25000.0 | 0.0% | 0.0% |
| `tests/unit_node/crypto/testdata/asymmetric` | 5 | 25000.0 | 0.0% | 0.0% |
| `ext/node/polyfills` | 63 | 23133.74 | 35.73% | 22.83% |
| `tests/unit` | 104 | 21080.0 | 18.17% | 0.0% |
| `tests/testdata/webcrypto` | 4 | 20000.0 | 0.0% | 0.0% |
| `cli/lsp` | 31 | 12372.46 | 19.06% | 4.28% |
| `ext/web` | 36 | 12113.27 | 31.47% | 27.01% |
| `cli/tsc/dts/node` | 48 | 10404.5 | 9.31% | 37.73% |
| `tests/specs/npm/npmrc_certfile` | 7 | 10030.34 | 0.0% | 0.0% |
| `tests/wpt/runner/certs` | 3 | 10001.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `ext/io/12_io.js` -> **100.0%** Exposure
- `ext/node/polyfills/_brotli.js` -> **100.0%** Exposure
- `ext/node/polyfills/_process/streams.mjs` -> **100.0%** Exposure
- `ext/node/polyfills/internal/blocklist.mjs` -> **100.0%** Exposure
- `ext/node/polyfills/internal/crypto/_randomFill.mjs` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `cli/js/40_bench.js` -> **100.0%** Exposure
- `cli/tsc/97_ts_host.js` -> **100.0%** Exposure
- `cli/tsc/98_lsp.js` -> **100.0%** Exposure
- `cli/tsc/99_main_compiler.js` -> **100.0%** Exposure
- `ext/crypto/00_crypto.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `cli/tsc/dts/lib.dom.d.ts` -> **831** Orphaned Functions | **838** Duplicates
- `cli/tsc/dts/lib.webworker.d.ts` -> **394** Orphaned Functions | **199** Duplicates
- `cli/tsc/dts/lib.es5.d.ts` -> **123** Orphaned Functions | **225** Duplicates
- `cli/tsc/dts/node/http2.d.cts` -> **0** Orphaned Functions | **262** Duplicates
- `cli/tsc/dts/node/stream.d.cts` -> **0** Orphaned Functions | **197** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `tests/unit/webcrypto_test.ts` -> **99.9999%** Exposure
- `tests/specs/audit/package_json_only/__test__.jsonc` -> **99.9954%** Exposure
- `tests/unit_node/crypto/crypto_key_test.ts` -> **99.9946%** Exposure
- `cli/tsc/dts/lib.deno_net.d.ts` -> **98.2321%** Exposure
- `ext/tls/lib.rs` -> **97.7512%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `11` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `19453` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `tests/specs/compile/npmrc_auto_install/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/compile/npmrc_byonm/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_alongside_jsr_scope/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_bad_registry_config/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_bad_token/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_basic_auth/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_certfile/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_certfile/client.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_deno_json/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_email_auth/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_email_no_password/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_homedir/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_homedir_package_both/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_homedir_package_both/subdir/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_install_arg/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_jsr_scope/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_missing_certfile/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_no_auth/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_no_auth_install/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_not_next_to_package_json/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_password_no_username/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_tarball_other_server/fail/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_tarball_other_server/success/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/specs/npm/npmrc_username_no_password/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `libs/resolver/cjs/analyzer/deno_ast.rs` (RUST) | Magnitude: 24.48 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Calls & Signatures With Arguments (args: 7), Imports & Includes (import: 7)
- `cli/tsc/dts/lib.deno_url.d.ts` (TYPESCRIPT) | Magnitude: 2.32 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Documentation Blocks (doc: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Calls & Signatures With Arguments (args: 22)
- `libs/resolver/lockfile.rs` (RUST) | Magnitude: 247.02 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 471), Structural Keywords (return/def/void/export) (structural_boundaries: 107), Calls & Signatures With Arguments (args: 53), Branches & Conditionals (branch: 44)
- `ext/web/lib.rs` (RUST) | Magnitude: 227.6 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 446), Structural Keywords (return/def/void/export) (structural_boundaries: 157), Decorators, Annotations & Attributes (decorators: 62), Variable Declarations (core_var_decl: 59)
- `libs/cache_dir/file_fetcher/mod.rs` (RUST) | Magnitude: 528.26 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 972), Structural Keywords (return/def/void/export) (structural_boundaries: 193), Decorators, Annotations & Attributes (decorators: 130), Generics & Type Parameters (generics: 102)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `tests/specs/run/_018_async_catch/018_async_catch.ts` (TYPESCRIPT) | Magnitude: 5.88 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Print / Console Output (debug_prints: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 3)
- `tests/specs/cli/otel_basic/http_route.ts` (TYPESCRIPT) | Magnitude: 24.04 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Variable Declarations (core_var_decl: 5), snake_case Names (design_snake_case: 5)
- `tests/specs/run/worker_drop_handle_race_terminate/worker_drop_handle_race_terminate.js` (JAVASCRIPT) | Magnitude: 4.08 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Variable Declarations (core_var_decl: 4), Calls & Signatures With Arguments (args: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `tests/specs/node/require_compile_hook/main.cjs` (JAVASCRIPT) | Magnitude: 7.62 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 3), Imports & Includes (import: 2), Variable Declarations (core_var_decl: 2)
- `tests/specs/npm/local_dir_no_duplicate_resolution/run_main_sorted_lines.ts` (TYPESCRIPT) | Magnitude: 18.34 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Branches & Conditionals (branch: 2), Print / Console Output (debug_prints: 2), Variable Declarations (core_var_decl: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tests/unit/streams_test.ts` (TYPESCRIPT) | Magnitude: 536.34 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 559), Variable Declarations (core_var_decl: 124), snake_case Names (design_snake_case: 111), Async & Concurrency (concurrency: 106)
- `ext/node/polyfills/internal/blocklist.mjs` (JAVASCRIPT) | Magnitude: 101.76 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 177), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Branches & Conditionals (branch: 23), Variable Declarations (core_var_decl: 21)
- `libs/core_testing/unit/resource_test.ts` (TYPESCRIPT) | Magnitude: 74.34 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 133), Variable Declarations (core_var_decl: 23), Async & Concurrency (concurrency: 20), snake_case Names (design_snake_case: 20)
- `tests/specs/compile/include/folder_ts_file/main.js` (JAVASCRIPT) | Magnitude: 10.34 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Space Indentation (indent_spaces: 3), Calls & Signatures With Arguments (args: 2), Variable Declarations (core_var_decl: 2)
- `tests/unit_node/http_upgrade_create_connection_test.ts` (TYPESCRIPT) | Magnitude: 10.48 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 9), Async & Concurrency (concurrency: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `libs/resolver/npm/managed/local.rs` (RUST) | Magnitude: 89.72 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 171), Structural Keywords (return/def/void/export) (structural_boundaries: 54), Branches & Conditionals (branch: 27), Imports & Includes (import: 22)
- `tests/integration/jsr_tests.rs` (RUST) | Magnitude: 65.58 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 341), Structural Keywords (return/def/void/export) (structural_boundaries: 70), Variable Declarations (core_var_decl: 46), snake_case Names (design_snake_case: 46)
- `libs/eszip/examples/builder.rs` (RUST) | Magnitude: 60.24 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 176), Structural Keywords (return/def/void/export) (structural_boundaries: 55), Variable Declarations (core_var_decl: 28), snake_case Names (design_snake_case: 26)
- `cli/tsc/dts/node/wasi.d.cts` (TYPESCRIPT) | Magnitude: 12.44 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Documentation Blocks (doc: 14), Branches & Conditionals (branch: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 8)
- `runtime/snapshot.rs` (RUST) | Magnitude: 12.24 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Imports & Includes (import: 11), Variable Declarations (core_var_decl: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/specs/test/doc_ts_declare_global/lib.d.ts` (TYPESCRIPT) | Magnitude: 0.19 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `cli/cache/check.rs` (RUST) | Magnitude: 55.5 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Test Assertions (test: 16), Branches & Conditionals (branch: 13)
- `cli/tools/lint/ast_buffer/mod.rs` (RUST) | Magnitude: 0.0 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 3), Space Indentation (indent_spaces: 3), Calls & Signatures With Arguments (args: 1)
- `tests/specs/doc/deno_doc/deno_doc.ts` (TYPESCRIPT) | Magnitude: 2.14 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Public / Exported Surface (api: 1)
- `tests/specs/doc/deno_doc/deno_doc2.ts` (TYPESCRIPT) | Magnitude: 2.14 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `cli/tsc/dts/lib.esnext.error.d.ts` (TYPESCRIPT) | Magnitude: 0.08 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Class / Struct Declarations (class_start: 1)
- `cli/tools/bundle/provider.rs` (RUST) | Magnitude: 0.1 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 154), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Variable Declarations (core_var_decl: 16), Branches & Conditionals (branch: 13)
- `cli/tsc/dts/lib.deno.unstable.d.ts` (TYPESCRIPT) | Magnitude: 29.44 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2370), Structural Keywords (return/def/void/export) (structural_boundaries: 752), Documentation Blocks (doc: 342), Public / Exported Surface (api: 294)
- `ext/node/polyfills/internal/streams/utils.js` (JAVASCRIPT) | Magnitude: 237.6 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 283), Short-Circuit Boolean Operators (short_circuit: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 67), Branches & Conditionals (branch: 48)
- `cli/tools/lint/reporters.rs` (RUST) | Magnitude: 0.12 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 199), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Branches & Conditionals (branch: 25), Variable Declarations (core_var_decl: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `tests/testdata/assets/DenoWinRunner.cs` (CSHARP) | Magnitude: 0.05 | Delta: **0.134** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Variable Declarations (core_var_decl: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Branches & Conditionals (branch: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `cli/lib/lib.rs` (RUST) | Magnitude: 23.68 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 9)
- `ext/node/ops/mod.rs` (RUST) | Magnitude: 45.6 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 30), Public / Exported Surface (api: 30), Private Scope (private/static/_name) (encapsulation: 1)
- `cli/tsc/dts/node/punycode.d.cts` (TYPESCRIPT) | Magnitude: 12.3 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Documentation Blocks (doc: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 6)
- `cli/tsc/dts/node/undici/index.d.ts` (TYPESCRIPT) | Magnitude: 1.42 | Delta: **0.139** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 69), Imports & Includes (import: 65), Space Indentation (indent_spaces: 35), Branches & Conditionals (branch: 17)
- `cli/tools/mod.rs` (RUST) | Magnitude: 0.04 | Delta: **0.172** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 23), Public / Exported Surface (api: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/specs/check/ambient_modules/modules.d.ts` (TYPESCRIPT) | Magnitude: 0.83 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 4), Branches & Conditionals (branch: 2), Public / Exported Surface (api: 2)
- `ext/node/polyfills/internal/process/report.ts` (TYPESCRIPT) | Magnitude: 7.32 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 3), Variable Declarations (core_var_decl: 3)
- `tests/napi/instance_data_test.js` (JAVASCRIPT) | Magnitude: 17.54 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Branches & Conditionals (branch: 2), Async & Concurrency (concurrency: 2)
- `tests/specs/run/unstable_cron_socket_reload/test_runner.js` (JAVASCRIPT) | Magnitude: 33.68 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Variable Declarations (core_var_decl: 16), Print / Console Output (debug_prints: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 12)
- `tests/testdata/run/import_meta/main.ts` (TYPESCRIPT) | Magnitude: 0.02 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Dependency Injection (dependency_injection: 12), Print / Console Output (debug_prints: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `libs/resolver/cjs/analyzer/mod.rs` (RUST) | Magnitude: 118.06 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 189), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Variable Declarations (core_var_decl: 24), Branches & Conditionals (branch: 22)
- `ext/web/10_filereader.js` (JAVASCRIPT) | Magnitude: 235.08 | Delta: **0.143** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 359), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Variable Declarations (core_var_decl: 45), Branches & Conditionals (branch: 40)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `libs/npm/resolution/overrides.rs` (RUST) | Magnitude: 430.36 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1386), Structural Keywords (return/def/void/export) (structural_boundaries: 265), Variable Declarations (core_var_decl: 253), Test Assertions (test: 241)
- `cli/lsp/resolver.rs` (RUST) | Magnitude: 557.08 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1293), Structural Keywords (return/def/void/export) (structural_boundaries: 280), Calls & Signatures With Arguments (args: 137), Branches & Conditionals (branch: 123)
- `libs/dcore/src/inspector_server.rs` (RUST) | Magnitude: 168.2 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 369), Structural Keywords (return/def/void/export) (structural_boundaries: 131), Variable Declarations (core_var_decl: 58), snake_case Names (design_snake_case: 46)
- `cli/tsc/dts/node/assert.d.cts` (TYPESCRIPT) | Magnitude: 153.28 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 115), Structural Keywords (return/def/void/export) (structural_boundaries: 100), Documentation Blocks (doc: 45), Branches & Conditionals (branch: 38)
- `libs/core/runtime/jsruntime.rs` (RUST) | Magnitude: 1096.42 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2150), Structural Keywords (return/def/void/export) (structural_boundaries: 712), Documentation Blocks (doc: 369), Variable Declarations (core_var_decl: 292)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tests/util/lib/parsers.rs` (RUST) | Magnitude: 82.72 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 168), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 35), Test Assertions (test: 33)
- `cli/build.rs` (RUST) | Magnitude: 88.26 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 254), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Variable Declarations (core_var_decl: 26), snake_case Names (design_snake_case: 26)
- `ext/napi/sym/lib.rs` (RUST) | Magnitude: 5.08 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Imports & Includes (import: 3), Variable Declarations (core_var_decl: 3)
- `libs/core_testing/checkin/runtime/worker.ts` (TYPESCRIPT) | Magnitude: 44.1 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_8
- `ext/node/polyfills/url.ts` (TYPESCRIPT) | Magnitude: 1419.48 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1024), Branches & Conditionals (branch: 259), State Mutation (state_mutation: 233), Variable Declarations (core_var_decl: 176)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `cli/util/v8.rs` (RUST) | Magnitude: 20.9 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Branches & Conditionals (branch: 4), Calls & Signatures With Arguments (args: 4)
- `cli/lsp/refactor.rs` (RUST) | Magnitude: 53.18 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 140), Calls & Signatures With Arguments (args: 27), Closures & Lambdas (closures: 22), Public / Exported Surface (api: 20)
- `tests/specs/worker/atomics_wait_async_multi_worker/main.ts` (TYPESCRIPT) | Magnitude: 74.32 | Delta: **0.171** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Async & Concurrency (concurrency: 8), Branches & Conditionals (branch: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `ext/node/polyfills/process.ts` -> Churn: **73.62%** | Cog Load: 53.4058% | Debt: 33.3155%
- `ext/node/polyfills/internal/child_process.ts` -> Churn: **71.2%** | Cog Load: 70.0217% | Debt: 19.4785%
- `ext/node/polyfills/worker_threads.ts` -> Churn: **67.71%** | Cog Load: 86.539% | Debt: 26.3285%
- `tools/lint.js` -> Churn: **54.22%** | Cog Load: 57.0599% | Debt: 0.0%
- `ext/node/polyfills/http.ts` -> Churn: **51.95%** | Cog Load: 94.9233% | Debt: 22.5487%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `tests/unit/kv_test.ts` -> **Kenta Moriuchi** (100.0% isolated ownership) | Magnitude: 2488.0
- `tests/unit/http_test.ts` -> **Kenta Moriuchi** (100.0% isolated ownership) | Magnitude: 2082.14
- `ext/node/polyfills/internal/streams/readable.js` -> **Kenta Moriuchi** (100.0% isolated ownership) | Magnitude: 1546.74
- `libs/eszip/v2.rs` -> **David Sherret** (100.0% isolated ownership) | Magnitude: 1296.24
- `ext/node_crypto/keys.rs` -> **Bartek Iwańczuk** (85.7% isolated ownership) | Magnitude: 1077.4

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `cli/lib.rs` -> **Severity: 0.018** (Bridge: 0.0004 * Flux: 41.7222%)
- `cli/tools/clean.rs` -> **Severity: 0.014** (Bridge: 0.0002 * Flux: 71.9876%)
- `tests/util/lib/lib.rs` -> **Severity: 0.009** (Bridge: 0.0001 * Flux: 79.0177%)
- `libs/core/lib.rs` -> **Severity: 0.007** (Bridge: 0.0005 * Flux: 12.2734%)
- `libs/ops/op2/mod.rs` -> **Severity: 0.007** (Bridge: 0.0001 * Flux: 78.2898%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `libs/core/convert.rs` -> **Severity: 1.383** (Embedded: 0.0217 * Error Risk: 63.8542%)
- `libs/serde_v8/magic/buffer.rs` -> **Severity: 1.272** (Embedded: 0.0233 * Error Risk: 54.6323%)
- `libs/core/error.rs` -> **Severity: 1.251** (Embedded: 0.0227 * Error Risk: 55.2059%)
- `libs/ops/op2/mod.rs` -> **Severity: 1.247** (Embedded: 0.0206 * Error Risk: 60.4262%)
- `libs/core/lib.rs` -> **Severity: 1.245** (Embedded: 0.0247 * Error Risk: 50.303%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `libs/core/lib.rs` -> **Severity: 836.09** (Blast Radius: 11.022 * Doc Risk: 75.8565%)
- `libs/core/modules/mod.rs` -> **Severity: 497.955** (Blast Radius: 6.573 * Doc Risk: 75.7576%)
- `libs/serde_v8/magic/transl8.rs` -> **Severity: 344.6** (Blast Radius: 3.446 * Doc Risk: 100.0%)
- `tests/util/lib/lib.rs` -> **Severity: 307.243** (Blast Radius: 3.417 * Doc Risk: 89.916%)
- `libs/core/error.rs` -> **Severity: 295.879** (Blast Radius: 5.114 * Doc Risk: 57.8567%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 3403 literal sites + 77 sites through wrappers = 3480
- **`panics_and_aborts`:** 3325 literal sites + 147 sites through wrappers = 3472

- `createOnErrorCb` (function, debug_prints, primitive): 59 call sites in 1 files -- `tests/unit/serve_test.ts`
- `createOnErrorCb` (function, panics_and_aborts, primitive): 59 call sites in 1 files -- `tests/unit/serve_test.ts`
- `notImplemented` (function, panics_and_aborts, primitive): 59 call sites in 20 files -- `ext/node/polyfills/_utils.ts`
- `unreachable` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `tests/unit/tls_test.ts`
- `exit_with_message` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `cli/lib.rs`
- `packAndPostMessageHandlingError` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `ext/web/06_streams.js`
- `unpack_object` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `libs/config/deno_json/mod.rs`
- `exit` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `ext/os/lib.rs`
- `realPrintName` (function, debug_prints, primitive): 2 call sites in 1 files -- `tests/specs/clean/entrypoint/print-dir.ts`
- `ring_bell` (function, debug_prints, primitive): 2 call sites in 1 files -- `cli/tools/publish/mod.rs`
- `transformStreamDefaultControllerPerformTransform` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `ext/web/06_streams.js`
- `a` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `tests/specs/run/error_cause/error_cause.ts`
*(+25 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 148928 call pairs -- scoped 22.8%, unique 0.0%, ambiguous 33.5%, external 43.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 106323 | 26.1% | 0.0% | 28.2% | 45.7% |
| typescript | 28415 | 10.9% | 0.0% | 53.1% | 35.9% |
| javascript | 14165 | 22.5% | 0.0% | 33.8% | 43.6% |
| csharp | 12 | 8.3% | 0.0% | 0.0% | 91.7% |
| c | 6 | 0.0% | 0.0% | 0.0% | 100.0% |
| cpp | 6 | 0.0% | 0.0% | 0.0% | 100.0% |
| html | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 2428 source files by call graph, 0 headers by include count, 7866 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `runtime/permissions/lib.rs` | 178 (+30 possible) | 468 | 708 |
| `libs/core/runtime/op_driver/op_results.rs` | 174 (+321 possible) | 435 | 798 |
| `libs/config/workspace/mod.rs` | 160 (+3 possible) | 366 | 582 |
| `ext/node/polyfills/internal/primordials.mjs` | 112 | 425 | 503 |
| `libs/core_testing/checkin/runtime/testing.ts` | 106 (+11 possible) | 303 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| deno_core | 369 | 1843 | 0 |
| ext:core | 244 | 342 | 0 |
| ext:deno_node | 183 | 860 | 0 |
| deno_error | 159 | 185 | 0 |
| npm:@denotest | 115 | 157 | 0 |
| @std/assert | 111 | 112 | 0 |
| serde | 111 | 198 | 0 |
| http: | 91 | 148 | 0 |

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
