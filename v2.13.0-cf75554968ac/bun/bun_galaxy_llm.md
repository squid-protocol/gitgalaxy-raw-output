# ARCHITECTURAL_BRIEF: bun
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/oven-sh/bun` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 10212 analyzed artifact(s), 1519327 LOC.
- **Load-bearing artifact:** `test/napi/node-napi-tests/test/js-native-api/common.h` -- 2439 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/bun.js/bindings/ZigGlobalObject.cpp` -- pulls in 210 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `bench/react-hello-world/react-hello-world.node.js` at magnitude 46808.92 (structural weight, not risk).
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
| Total Artifacts | 12655 |
| Analyzed Artifacts (Scanned) | 10212 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 2443 |
| Total LOC | 1519327 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 80.7% |
| Dominant Lang | ZIG |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6988 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2186 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 14.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.5788 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 344 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 4050 | 277002 | 39.7% |
| TYPESCRIPT | 2181 | 419024 | 21.4% |
| CPP | 1287 | 256049 | 12.6% |
| ZIG | 1128 | 468641 | 11.0% |
| PLAINTEXT | 544 | 63 | 5.3% |
| MARKDOWN | 435 | 0 | 4.3% |
| HTML | 129 | 5845 | 1.3% |
| JSON | 124 | 3739 | 1.2% |
| C | 106 | 23343 | 1.0% |
| PYTHON | 69 | 3351 | 0.7% |
| YAML | 44 | 2544 | 0.4% |
| XML | 34 | 8 | 0.3% |
| CSS | 29 | 54065 | 0.3% |
| SHELL | 23 | 1733 | 0.2% |
| DOCKERFILE | 10 | 579 | 0.1% |
| RUST | 7 | 560 | 0.1% |
| NIX | 2 | 221 | 0.0% |
| POWERSHELL | 2 | 350 | 0.0% |
| MAKEFILE | 2 | 1327 | 0.0% |
| SQLITE | 2 | 162 | 0.0% |
| PROTO | 1 | 11 | 0.0% |
| PERL | 1 | 388 | 0.0% |
| RUBY | 1 | 322 | 0.0% |
| CSV | 1 | 0 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 10151 |
| unknown | unknown | 60 |
| utf-8 | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 31%, Data / Markup / Trivial 25%, Large Core Modules (3) 8%, State Mutators Files 7%, Callbacks & Closures Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 9221 | 90.3% |
| Unknown | 60 | 0.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 916 | 9.0% |
| Static: Minified & Vendor Opaque Mass | 15 | 0.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 2443*

**Composition by Extension & Reason:**
- `.js`: 191x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 129x Excluded (ignored directory: node_modules), 49x Excluded (ignored directory: third_party)
- `.tgz`: 349x Excluded (Explicitly Denied Extension: '.tgz')
- `.ts`: 109x Excluded (ignored directory: third_party), 72x Excluded (ignored directory: scripts), 33x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.pem`: 150x Excluded (Unsupported Extension: '.pem'), 10x Excluded (ignored directory: third_party), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 75x Excluded (ignored directory: node_modules), 34x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 29x Excluded (ignored directory: third_party)
- `no_extension`: 93x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 13x Unsupported Format (.undeterminable), 12x Excluded (ignored directory: node_modules)
- `.map`: 100x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.mjs`: 21x Excluded: Neighborhood Micro-Mass Limit Exceeded, 15x Excluded (ignored directory: node_modules), 13x Excluded (ignored directory: scripts)
- `.lock`: 36x Excluded (Unsupported Extension: '.lock'), 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 7x Unsupported Format (.lock)
- `.snap`: 58x Excluded (Unsupported Extension: '.snap'), 1x Excluded (ignored directory: third_party)
- `.zig`: 52x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 5398 LOC), 1x Excluded (Machine-Generated Source Code Signature: 2204 LOC)
- `.png`: 52x Excluded (Explicitly Denied Extension: '.png')
- `.h`: 49x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 68 exceeds 500 chars)
- `.idl`: 49x Unsupported Format (.idl)
- `.snapshot`: 46x Excluded (Unsupported Extension: '.snapshot')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 13.0 | 5.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 100.0 | 26.9 | 38.2 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 9.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 6.4 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 11.0 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 21.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 12.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 1.8 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 5.7 | 0.5 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 2.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 45.8 | 9.4 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 19365 | 2274 | 3 | `src/bun.js/bindings/FFI.zig` |
| cleanup | 9551 | 2003 | 2 | `bench/react-hello-world/react-hello-world.node.js` |
| guards | 79325 | 3679 | 13 | `test/js/bun/css/files/bulma.css` |
| danger | 25089 | 2673 | 4 | `bench/react-hello-world/react-hello-world.node.js` |
| concurrency | 47112 | 2720 | 6 | `test/js/sql/sql.test.ts` |
| connectivity | 53459 | 3116 | 6 | `test/js/bun/css/files/bulma.css` |
| io | 10464 | 1503 | 2 | `test/js/node/fs/fs.test.ts` |
| crypto | 338 | 307 | 0 | `packages/bun-types/bun.d.ts` |
| ipc | 1851 | 404 | 0 | `src/crash_handler.zig` |
| time | 1174 | 293 | 0 | `test/js/bun/test/fake-timers/sinonjs/fake-timers.test.ts` |
| serialization | 2914 | 524 | 0 | `test/cli/install/bun-install.test.ts` |
| regex | 6555 | 890 | 0 | `test/js/bun/glob/match.test.ts` |
| events | 9969 | 1839 | 2 | `test/js/node/events/event-emitter.test.ts` |
| tests | 73695 | 3881 | 10 | `test/js/sql/sql.test.ts` |
| docs | 23284 | 1077 | 1 | `src/windows.zig` |
| debt | 16872 | 2877 | 3 | `test/bundler/transpiler/esbuild-decorator-tests.ts` |
| mutation | 279123 | 7698 | 56 | `bench/react-hello-world/react-hello-world.node.js` |
| dead_code | 12067 | 1815 | 2 | `src/bun.js/bindings/webcore/SerializedScriptValue.cpp` |
| credential | 338 | 72 | 0 | `test/js/node/test/parallel/test-crypto-dh-stateless.js` |
| threat | 571 | 117 | 0 | `test/js/bun/test/expect.test.js` |
| ml_ai | 2614 | 445 | 0 | `src/css/values/color.zig` |
| ui | 2873 | 197 | 0 | `test/js/bun/css/files/bulma.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `test/js/node/fs/fs.test.ts` (Hits: 339)
- `test/cli/install/bun-install.test.ts` (Hits: 229)
- `test/js/node/test/parallel/test-fs-null-bytes.js` (Hits: 183)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **common.h** (`test/napi/node-napi-tests/test/js-native-api/common.h`) — 2439 inbound connections
2. **harness.ts** (`test/harness.ts`) — 753 inbound connections
3. **h.cjs** (`test/js/node/module/children-fixture/h.cjs`) — 750 inbound connections
4. **root.h** (`src/bun.js/bindings/root.h`) — 365 inbound connections
5. **config.h** (`src/bun.js/bindings/webcore/config.h`) — 260 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **ZigGlobalObject.cpp** (`src/bun.js/bindings/ZigGlobalObject.cpp`) — 210 outbound dependencies
2. **bindings.cpp** (`src/bun.js/bindings/bindings.cpp`) — 128 outbound dependencies
3. **bun.zig** (`src/bun.zig`) — 117 outbound dependencies
4. **BunProcess.cpp** (`src/bun.js/bindings/BunProcess.cpp`) — 84 outbound dependencies
5. **jsc.zig** (`src/bun.js/jsc.zig`) — 78 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `llhttp__internal__run` **(Many-Argument Workhorses)** (@ `src/bun.js/bindings/node/http/llhttp/llhttp.c`) -> Impact: **4250.4** | LOC: 8848
- `NewPrinter` **(Many-Argument Workhorses)** (@ `src/js_printer.zig`) -> Impact: **2921.3** | LOC: 4982
- `NewParser_` **(Many-Argument Workhorses)** (@ `src/ast/P.zig`) -> Impact: **2357.7** | LOC: 6833
- `NewLexer_` **(Many-Argument Workhorses)** (@ `src/js_lexer.zig`) -> Impact: **1722.3** | LOC: 2946
- `parse` **(Many-Argument Workhorses)** (@ `src/css/properties/properties_generated.zig`) -> Impact: **1081.5** | LOC: 1750
  * *Intent:* /// Parses a CSS property by name.
- `expectBundled` **(Many-Argument Workhorses)** (@ `test/bundler/expectBundled.ts`) -> Impact: **1059.9** | LOC: 1387
- `Parser` **(Many-Argument Workhorses)** (@ `src/interchange/yaml.zig`) -> Impact: **1021.3** | LOC: 4983
- `printAs` **(Many-Argument Workhorses)** (@ `src/bun.js/ConsoleObject.zig`) -> Impact: **994.5** | LOC: 1449
- `NewRequestContext` **(Many-Argument Workhorses)** (@ `src/bun.js/api/server/RequestContext.zig`) -> Impact: **950.1** | LOC: 2563
- `VisitExpr` **(Many-Argument Workhorses)** (@ `src/ast/visitExpr.zig`) -> Impact: **909.8** | LOC: 1755

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `test/js/node/crypto/fixtures` | 15 | 70000.02 | 0.0% | 0.0% |
| `src/bun.js/bindings` | 458 | 55566.46 | 12.94% | 51.18% |
| `src` | 128 | 50670.38 | 19.19% | 8.87% |
| `test/js/node/tls/fixtures` | 11 | 50000.01 | 0.0% | 0.0% |
| `bench/react-hello-world` | 7 | 46863.62 | 26.11% | 33.01% |
| `test/js/third_party/jsonwebtoken` | 9 | 45000.0 | 0.0% | 0.0% |
| `test/js/node/test/parallel` | 2202 | 43381.23 | 12.15% | 0.0% |
| `src/ast` | 46 | 29993.2 | 29.85% | 5.86% |
| `test/js/sql` | 16 | 29547.11 | 26.52% | 0.0% |
| `src/js/node` | 62 | 27875.98 | 53.87% | 18.75% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/ISSUE_TEMPLATE/2-bug-report.yml` -> **100.0%** Exposure
- `.github/ISSUE_TEMPLATE/3-typescript-bug-report.yml` -> **100.0%** Exposure
- `packages/bun-types/shell.d.ts` -> **100.0%** Exposure
- `src/codegen/bindgenv2/internal/optional.ts` -> **100.0%** Exposure
- `src/js/builtins.d.ts` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/cli/install.sh` -> **100.0%** Exposure
- `bench/snippets/dns.node.mjs` -> **100.0%** Exposure
- `bench/snippets/microtask-throughput.mjs` -> **100.0%** Exposure
- `misctools/headers-cleaner.js` -> **100.0%** Exposure
- `misctools/mime.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test/bundler/transpiler/esbuild-decorator-tests.ts` -> **0** Orphaned Functions | **408** Duplicates
- `src/bun.js/bindings/ncrypto.cpp` -> **360** Orphaned Functions | **0** Duplicates
- `src/bun.js/bindings/bindings.cpp` -> **315** Orphaned Functions | **0** Duplicates
- `src/bun.js/bindings/uv-posix-stubs.c` -> **305** Orphaned Functions | **0** Duplicates
- `src/api/schema.d.ts` -> **116** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `test/js/node/test/parallel/test-crypto-dh-stateless.js` -> **100.0%** Exposure
- `test/js/node/test/parallel/test-crypto-x509.js` -> **100.0%** Exposure
- `test/js/node/test/parallel/test-tls-cert-ext-encoding.js` -> **100.0%** Exposure
- `test/js/node/test/parallel/test-tls-use-after-free-regression.js` -> **100.0%** Exposure
- `test/js/web/fetch/fetch-leak-test-fixture-2.js` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `42` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `22753` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `bench/react-hello-world/react-hello-world.node.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.982)
- **Top Global Matches:** file_cluster_4: 8.982, file_cluster_12: 13.162, file_cluster_6: 13.438
- **Magnitude:** 46808.92 | **LOC:** 46169 | **CtrlFlow:** 31.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.035; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Complexity Load (formerly Cognitive Load) (85.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `s9` **(Many-Argument Workhorses)** (Impact: 502.8)
  * `C7` **(Many-Argument Workhorses)** (Impact: 502.5)
  * `H1` **(Many-Argument Workhorses)** (Impact: 469.6)
  * `kY` **(Many-Argument Workhorses)** (Impact: 366.4)
  * `oI` **(Many-Argument Workhorses)** (Impact: 297.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 53 instances
* *Amplified Cascading Flux:* 3273 instances
* *Async & Concurrency (weighted view):* 362
* *State Mutation (weighted view):* 11137
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9185`, Structural Keywords (return/def/void/export) `structural_boundaries: 9021`, Calls & Signatures With Arguments `args: 3294`, Function Declarations `func_start: 3028`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 459`, Process Exit, Eval & Shell Execution `high_risk_execution: 24`, State Mutation `state_mutation: 4591`, Duplicated Logic `duplicate_logic: 91`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 12`, Async & Concurrency `concurrency: 97`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 510`, Documentation Blocks `doc: 2`, Test Assertions `test: 4`, Immutability (const/readonly/final) `immutability_locks: 15`, Resource Cleanup (close/free/dispose) `cleanup: 120`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` async_hooks, http, stream, util
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/js/sql/sqlite-sql.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.466)
- **Top Global Matches:** file_cluster_10: 5.466, file_cluster_2: 7.59, file_cluster_13: 8.133
- **Magnitude:** 23952.85 | **LOC:** 5382 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.035; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (48.7%), Guard Balance (formerly Safety Score) (40.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (7.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Race Conditions:* 197 instances
* *Amplified Cascading Flux:* 57 instances
* *Async & Concurrency (weighted view):* 2206
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 190
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 87`, Structural Keywords (return/def/void/export) `structural_boundaries: 1347`, Calls & Signatures With Arguments `args: 431`, Function Declarations `func_start: 219`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 76`
* *Architecture:* Async & Concurrency `concurrency: 1221`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 94`, Test Assertions `test: 930`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 120`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` bun, bun:test, harness, node:fs, promises, node:path, path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/bun.js/bindings/node/http/llhttp/llhttp.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.282)
- **Top Global Matches:** file_cluster_15: 8.282, file_cluster_16: 9.354, file_cluster_4: 9.969
- **Magnitude:** 9337.6 | **LOC:** 10155 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 0.049; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.7%)
- **Documentation Coverage:** 92.619% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `llhttp__internal__run` **(Many-Argument Workhorses)** (Impact: 4250.4)
  * `llparse__match_sequence_to_lower` **(Many-Argument Workhorses)** (Impact: 18.7)
  * `llhttp__internal__c_mul_add_content_length` **(Many-Argument Workhorses)** (Impact: 14.7)
  * `llhttp__internal__c_mul_add_content_length_1` **(Many-Argument Workhorses)** (Impact: 14.7)
  * `llhttp__internal__c_mul_add_status_code` **(Many-Argument Workhorses)** (Impact: 14.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1355 instances
* *State Mutation (weighted view):* 4559
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1933`, Structural Keywords (return/def/void/export) `structural_boundaries: 792`, Calls & Signatures With Arguments `args: 91`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 1849`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 94`, Imports & Includes `import: 8`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 533`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.049
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.043545
  * `Imports (Out-Degree: 4):` arm_neon.h, llhttp.h, nmmintrin.h, stdint.h, stdlib.h, string.h, wasm_simd128.h, x86intrin.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/js_printer.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.186)
- **Top Global Matches:** file_cluster_4: 8.186, file_cluster_6: 11.579, file_cluster_12: 13.093
- **Magnitude:** 6795.36 | **LOC:** 6399 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **9**; blast radius 0.275; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (77.8%), Mutation Surface (formerly State Flux) (69.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (49.4%)
- **Documentation Coverage:** 49.1354% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `NewPrinter` **(Many-Argument Workhorses)** (Impact: 2921.3)
  * `printExpr` **(Many-Argument Workhorses)** (Impact: 665.3)
  * `printStmt` **(Many-Argument Workhorses)** (Impact: 402.8)
  * `printRequireOrImportExpr` **(Many-Argument Workhorses)** (Impact: 176.6)
  * `printProperty` **(Many-Argument Workhorses)** (Impact: 158.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 131 instances
* *State Mutation (weighted view):* 430
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1033`, Structural Keywords (return/def/void/export) `structural_boundaries: 343`, Calls & Signatures With Arguments `args: 171`, Function Declarations `func_start: 169`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 81`, State Mutation `state_mutation: 168`, Commented-Out Code `dead_code: 26`, TODO / Stub Markers `planned_debt: 14`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 173`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 373`, Documentation Blocks `doc: 12`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.275
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.024664
  * `Imports (Out-Degree: 12):` analyze_transpiled_module.zig, fs.zig, import_record.zig, options.zig, renamer.zig, runtime.zig, sourcemap.zig, bun...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `src/ast/P.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.243)
- **Top Global Matches:** file_cluster_4: 10.243, file_cluster_6: 10.96, file_cluster_12: 15.145
- **Magnitude:** 6099.22 | **LOC:** 6967 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 45.5%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 0.061; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.1%), Connectivity (formerly Api Exposure) (69.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (63.7%), Guard Balance (formerly Safety Score) (50.3%)
- **Documentation Coverage:** 94.4828% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `NewParser_` **(Many-Argument Workhorses)** (Impact: 2357.7)
  * `substituteSingleUseSymbolInExpr` **(Many-Argument Workhorses)** (Impact: 179.9)
  * `toAST` **(Many-Argument Workhorses)** (Impact: 149.1)
  * `lowerClass` **(Defensive Guards)** (Impact: 127.2)
  * `processImportStatement` **(Many-Argument Workhorses)** (Impact: 112.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 210 instances
* *Manual Memory Allocation (weighted view):* 56
* *State Mutation (weighted view):* 807
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 817`, Structural Keywords (return/def/void/export) `structural_boundaries: 707`, Calls & Signatures With Arguments `args: 144`, Function Declarations `func_start: 144`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 175`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 387`, Commented-Out Code `dead_code: 45`, TODO / Stub Markers `planned_debt: 19`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* Public / Exported Surface `api: 213`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 642`, Documentation Blocks `doc: 105`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.061
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.018563
  * `Imports (Out-Degree: 19):` defines.zig, lowerDecorators.zig, maybe.zig, parse.zig, repl_transforms.zig, skipTypescript.zig, symbols.zig, visit.zig...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `test/js/bun/http/js-sink-sourmap-fixture/index.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.512)
- **Top Global Matches:** file_cluster_12: 8.512, file_cluster_4: 9.105, file_cluster_15: 10.023
- **Magnitude:** 5526.94 | **LOC:** 5622 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 0.597; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (99.8%), Connectivity (formerly Api Exposure) (71.3%), Guard Balance (formerly Safety Score) (62.7%)
- **Documentation Coverage:** 99.5683% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createStorage` **(Callbacks & Closures)** (Impact: 102.0)
  * `createFetch$1` **(Compute Cores)** (Impact: 82.2)
  * `serialize` **(Many-Argument Workhorses)** (Impact: 74.1)
  * `defineCachedEventHandler` **(Compute Cores)** (Impact: 72.0)
  * `defineCachedFunction` **(Defensive Guards)** (Impact: 70.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 71 instances
* *Amplified Cascading Flux:* 402 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 562
* *State Mutation (weighted view):* 1397
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 849`, Structural Keywords (return/def/void/export) `structural_boundaries: 1112`, Calls & Signatures With Arguments `args: 680`, Function Declarations `func_start: 542`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 88`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 593`, Duplicated Logic `duplicate_logic: 12`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 83`, Async & Concurrency `concurrency: 207`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 117`, Documentation Blocks `doc: 2`, Test Assertions `test: 2`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.597
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0004
  * `Imports (Out-Degree: 1):` index.mjs, test.mjs, test2.mjs, stream.mjs, fs, node:async_hooks, node:fs, node:url...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `bench/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bench/async/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bench/ffi/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bench/grpc-server/key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bench/gzip/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bench/log/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bench/modules/node_os/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bench/sqlite/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/bun-release/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/bun-uws/misc/key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/js/bun/http/fixtures/cert.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/js/deno/fixtures/id_rsaEncryption.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/js/deno/fixtures/id_rsassaPss.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/js/deno/fixtures/id_rsassaPss_default.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/js/deno/fixtures/id_rsassaPss_saltLen_30.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/js/node/crypto/fixtures/ec_p256_private.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/js/node/crypto/fixtures/ec_p384_private.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/js/node/crypto/fixtures/ec_p521_private.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/js/node/crypto/fixtures/ec_secp256k1_private.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.035
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `src/bun.js/bindings/webcore/JSEventTargetCustom.cpp` (CPP) | Magnitude: 27.14 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Pointers & Addressing (pointers: 9), Commented-Out Code (dead_code: 8)
- `test/_util/collection.ts` (TYPESCRIPT) | Magnitude: 3.1 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 3), Space Indentation (indent_spaces: 3), Closures & Lambdas (closures: 2)
- `test/integration/vite-build/the-test-app/src/app.d.ts` (TYPESCRIPT) | Magnitude: 0.37 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Branches & Conditionals (branch: 8), Class / Struct Declarations (class_start: 7)
- `src/bake/DevServer/memory_cost.zig` (ZIG) | Magnitude: 116.14 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 166), State Mutation (state_mutation: 37), Variable Declarations (core_var_decl: 23), snake_case Names (design_snake_case: 16)
- `src/bun.js/bindings/JSNodePerformanceHooksHistogramConstructor.h` (CPP) | Magnitude: 13.42 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `test/js/node/test/parallel/test-zlib-write-after-close.js` (JAVASCRIPT) | Magnitude: 15.24 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Variable Declarations (core_var_decl: 3), snake_case Names (design_snake_case: 3), Imports & Includes (import: 2)
- `test/js/node/tls/renegotiation.test.ts` (TYPESCRIPT) | Magnitude: 294.24 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 121), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Calls & Signatures With Arguments (args: 18), Async & Concurrency (concurrency: 18)
- `test/js/node/test/parallel/test-crypto-dh.js` (JAVASCRIPT) | Magnitude: 22.76 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Variable Declarations (core_var_decl: 22), snake_case Names (design_snake_case: 19), Test Assertions (test: 17)
- `test/js/node/test/parallel/test-crypto-keygen-empty-passphrase-no-error.js` (JAVASCRIPT) | Magnitude: 15.48 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Imports & Includes (import: 3), Test Assertions (test: 2), Variable Declarations (core_var_decl: 2)
- `test/js/node/test/parallel/test-child-process-emfile.js` (JAVASCRIPT) | Magnitude: 21.84 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Test Assertions (test: 10), Variable Declarations (core_var_decl: 8), File & Network I/O (io: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `src/bun.js/bindings/napi_handle_scope.h` (CPP) | Magnitude: 19.18 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Calls & Signatures With Arguments (args: 17), Public / Exported Surface (api: 5)
- `test/js/web/fetch/server-response-stream-leak.test.ts` (TYPESCRIPT) | Magnitude: 38.36 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Async & Concurrency (concurrency: 13), Variable Declarations (core_var_decl: 9)
- `src/bun.js/bindings/webcore/BroadcastChannel.h` (CPP) | Magnitude: 19.82 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Immutability (const/readonly/final) (immutability_locks: 16), Calls & Signatures With Arguments (args: 9)
- `test/js/bun/css/doesnt_crash.test.ts` (TYPESCRIPT) | Magnitude: 34.52 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 12), Async & Concurrency (concurrency: 10)
- `test/js/node/readline/stdin_fell_asleep.js` (JAVASCRIPT) | Magnitude: 5.66 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Async & Concurrency (concurrency: 3), Calls & Signatures With Arguments (args: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/bun.js/node/path_watcher.zig` (ZIG) | Magnitude: 541.34 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 823), Branches & Conditionals (branch: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 122), Variable Declarations (core_var_decl: 116)
- `src/ast/symbols.zig` (ZIG) | Magnitude: 108.58 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Variable Declarations (core_var_decl: 30), snake_case Names (design_snake_case: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 16)
- `test/regression/issue/21311.test.ts` (TYPESCRIPT) | Magnitude: 43.08 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Async & Concurrency (concurrency: 24), Variable Declarations (core_var_decl: 16)
- `test/js/node/test/parallel/test-stdio-pipe-access.js` (JAVASCRIPT) | Magnitude: 18.7 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Branches & Conditionals (branch: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Variable Declarations (core_var_decl: 5)
- `test/js/bun/util/peek.test.ts` (TYPESCRIPT) | Magnitude: 25.58 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Test Assertions (test: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Async & Concurrency (concurrency: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `test/snapshots/package-json-utf8.debug.js` (JAVASCRIPT) | Magnitude: 2.3 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `test/snapshots/package-json-utf8.js` (JAVASCRIPT) | Magnitude: 2.3 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `test/js/node/test/fixtures/es-module-loaders/hooks-initialize.mjs` (JAVASCRIPT) | Magnitude: 0.01 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Public / Exported Surface (api: 1)
- `test/integration/vite-build/the-test-app/src/lib/components/ui/popover/popover-content.svelte` (HTML) | Magnitude: 28.54 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 4), Decorators, Annotations & Attributes (decorators: 2)
- `test/snippets/package-json-utf8.js` (JAVASCRIPT) | Magnitude: 2.3 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `src/sql/postgres/protocol/DataRow.zig` (ZIG) | Magnitude: 22.3 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Variable Declarations (core_var_decl: 11), Defensive Checks (assert/try/guards) (safety: 8), snake_case Names (design_snake_case: 8)
- `src/cli/install.sh` (SHELL) | Magnitude: 250.52 | Delta: **0.148** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 162), Structural Keywords (return/def/void/export) (structural_boundaries: 114), Variable Declarations (core_var_decl: 61), State Mutation (state_mutation: 58)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `test/napi/node-napi-tests/test/node-api/test_make_callback/test.js` (JAVASCRIPT) | Magnitude: 6.3 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Test Assertions (test: 13), Commented-Out Code (dead_code: 12), Variable Declarations (core_var_decl: 8)
- `test/regression/issue/21907.test.ts` (TYPESCRIPT) | Magnitude: 8.58 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Test Assertions (test: 5), Async & Concurrency (concurrency: 5)
- `src/ast/TS.zig` (ZIG) | Magnitude: 11.12 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 97), Space Indentation (indent_spaces: 18), Variable Declarations (core_var_decl: 13), Global State (globals: 11)
- `src/bake/DevServer/RouteBundle.zig` (ZIG) | Magnitude: 47.72 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Documentation Blocks (doc: 47), Variable Declarations (core_var_decl: 22), Global State (globals: 20)
- `src/bun.js/bindings/node/crypto/JSSecretKeyObject.h` (CPP) | Magnitude: 0.23 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Calls & Signatures With Arguments (args: 12), Imports & Includes (import: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `test/napi/node-napi-tests/test/js-native-api/test_number/test_number.c` (C) | Magnitude: 16.26 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Pointers & Addressing (pointers: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Calls & Signatures With Arguments (args: 5)
- `test/js/bun/ffi/ffi.test.fixture.receiver.c` (C) | Magnitude: 137.92 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 126), Structural Keywords (return/def/void/export) (structural_boundaries: 112), Calls & Signatures With Arguments (args: 64), Private Scope (private/static/_name) (encapsulation: 47)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/bun.js/bindings/node/NodeTimers.h` (CPP) | Magnitude: 15.2 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 1), Imports & Includes (import: 1), Preprocessor Directives & Macros (macros: 1)
- `test/napi/node-napi-tests/test/js-native-api/test_conversions/test_null.c` (C) | Magnitude: 6.04 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Calls & Signatures With Arguments (args: 16), Pointers & Addressing (pointers: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `src/bun.js/bindings/Bindgen.h` (CPP) | Magnitude: 15.22 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Imports & Includes (import: 10), FIXME / HACK Markers (fragile_debt: 1), Preprocessor Directives & Macros (macros: 1)
- `src/bun.js/modules/NodeConstantsModule.h` (CPP) | Magnitude: 22.2 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 576), Space Indentation (indent_spaces: 399), Preprocessor Directives & Macros (macros: 278), Imports & Includes (import: 14)
- `packages/bun-types/index.d.ts` (TYPESCRIPT) | Magnitude: 0.53 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/sql/postgres/AnyPostgresError.zig` (ZIG) | Magnitude: 24.6 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 122), Variable Declarations (core_var_decl: 28), snake_case Names (design_snake_case: 24), Short Names (design_short_vars: 16)
- `test/integration/bun-types/fixture/fetch.ts` (TYPESCRIPT) | Magnitude: 0.02 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), File & Network I/O (io: 77), Security: Network & I/O Hooks (sec_io: 77), Lazy Evaluation & Generators (lazy_evaluation: 9)
- `test/js/node/test/parallel/test-zlib-zero-windowBits.js` (JAVASCRIPT) | Magnitude: 15.48 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Variable Declarations (core_var_decl: 5), snake_case Names (design_snake_case: 5), Defensive Checks (assert/try/guards) (safety: 3)
- `test/js/node/test/parallel/test-vm-module-referrer-realm.mjs` (JAVASCRIPT) | Magnitude: 21.2 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Async & Concurrency (concurrency: 15), Variable Declarations (core_var_decl: 9)
- `src/bake/BakeProduction.cpp` (CPP) | Magnitude: 10.08 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Imports & Includes (import: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Variable Declarations (core_var_decl: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/copy_file.zig` (ZIG) | Magnitude: 152.42 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 190), Branches & Conditionals (branch: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Variable Declarations (core_var_decl: 39)
- `src/bun.js/bindings/URLDecomposition.cpp` (CPP) | Magnitude: 132.82 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 129), Structural Keywords (return/def/void/export) (structural_boundaries: 57), Branches & Conditionals (branch: 43), Variable Declarations (core_var_decl: 27)
- `src/js/internal/fs/cp.ts` (TYPESCRIPT) | Magnitude: 249.4 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 145), Structural Keywords (return/def/void/export) (structural_boundaries: 67), Branches & Conditionals (branch: 42), Async & Concurrency (concurrency: 40)
- `src/ptr/CowSlice.zig` (ZIG) | Magnitude: 194.1 | Delta: **0.141** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 178), Documentation Blocks (doc: 82), Branches & Conditionals (branch: 34), Variable Declarations (core_var_decl: 25)
- `src/bun.js/api/Timer/EventLoopTimer.zig` (ZIG) | Magnitude: 94.22 | Delta: **0.173** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 157), Branches & Conditionals (branch: 37), Variable Declarations (core_var_decl: 37), Pointers & Addressing (pointers: 27)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `src/string/StringBuilder.zig` (ZIG) | Magnitude: 178.7 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 146), Variable Declarations (core_var_decl: 38), snake_case Names (design_snake_case: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 32)
- `packages/bun-plugin-svelte/src/options.spec.ts` (TYPESCRIPT) | Magnitude: 16.94 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Test Assertions (test: 10), Calls & Signatures With Arguments (args: 9)
- `src/bake/BakeGlobalObject.h` (CPP) | Magnitude: 13.16 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Calls & Signatures With Arguments (args: 12), Closures & Lambdas (closures: 4)
- `src/sql/postgres/PostgresProtocol.zig` (ZIG) | Magnitude: 46.5 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 49), Global State (globals: 47), Public / Exported Surface (api: 43), PascalCase Names (design_pascal_case: 43)
- `src/sql/mysql/protocol/PreparedStatement.zig` (ZIG) | Magnitude: 61.0 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Variable Declarations (core_var_decl: 24), Defensive Checks (assert/try/guards) (safety: 19), Global State (globals: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `src/s3/download_stream.zig` (ZIG) | Magnitude: 154.7 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 195), Variable Declarations (core_var_decl: 49), snake_case Names (design_snake_case: 41), Branches & Conditionals (branch: 36)
- `src/bundler/LinkerContext.zig` (ZIG) | Magnitude: 1299.32 | Delta: **0.129** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2072), Variable Declarations (core_var_decl: 370), Branches & Conditionals (branch: 259), snake_case Names (design_snake_case: 251)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `test/js/node/http/client-timeout-error.test.ts` (TYPESCRIPT) | Magnitude: 114.37 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Async & Concurrency (concurrency: 12), Variable Declarations (core_var_decl: 12)
- `test/integration/bun-types/fixture/wasm.ts` (TYPESCRIPT) | Magnitude: 0.01 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 6)
- `test/js/valkey/valkey.failing-subscriber.ts` (TYPESCRIPT) | Magnitude: 31.52 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Branches & Conditionals (branch: 6), Calls & Signatures With Arguments (args: 6)
- `test/regression/issue/10380/spy-matchers-diff.test.ts` (TYPESCRIPT) | Magnitude: 8.56 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 91), Test Assertions (test: 34), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 19), Variable Declarations (core_var_decl: 19)
- `src/bun.js/bindings/napi_finalizer.cpp` (CPP) | Magnitude: 12.22 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Branches & Conditionals (branch: 3), Imports & Includes (import: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `src/css/rules/scope.zig` (ZIG) | Magnitude: 33.96 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Defensive Checks (assert/try/guards) (safety: 16), Documentation Blocks (doc: 9), Variable Declarations (core_var_decl: 8)
- `misctools/ntquery.cpp` (CPP) | Magnitude: 80.46 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 136), Branches & Conditionals (branch: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Pointers & Addressing (pointers: 20)
- `test/js/bun/cookie/cookie.test.ts` (TYPESCRIPT) | Magnitude: 68.82 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 365), Test Assertions (test: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 75), Calls & Signatures With Arguments (args: 57)
- `packages/bun-error/runtime-error.ts` (TYPESCRIPT) | Magnitude: 78.04 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 104), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Variable Declarations (core_var_decl: 28), Regex & String Matching (regex_execution: 22)
- `test/bundler/bundler_loader.test.ts` (TYPESCRIPT) | Magnitude: 43.7 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 198), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Branches & Conditionals (branch: 19), Variable Declarations (core_var_decl: 15)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `packages/bun-types/bun.d.ts` -> Churn: **100.0%** | Cog Load: 9.4444% | Debt: 99.8886%
- `src/bun.js/bindings/ZigGlobalObject.cpp` -> Churn: **80.94%** | Cog Load: 15.5026% | Debt: 98.6483%
- `src/bun.js/bindings/bindings.cpp` -> Churn: **80.94%** | Cog Load: 39.4468% | Debt: 99.9993%
- `src/bun.js/bindings/BunObject.cpp` -> Churn: **80.49%** | Cog Load: 42.5176% | Debt: 97.9995%
- `src/cli/Arguments.zig` -> Churn: **77.19%** | Cog Load: 95.3877% | Debt: 8.0854%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `test/js/sql/sqlite-sql.test.ts` -> **Alistair Smith** (100.0% isolated ownership) | Magnitude: 23952.85
- `src/css/css_parser.zig` -> **Alistair Smith** (100.0% isolated ownership) | Magnitude: 3970.86
- `src/js_lexer.zig` -> **Alistair Smith** (100.0% isolated ownership) | Magnitude: 3941.62
- `test/cli/install/bun-run.test.ts` -> **robobun** (100.0% isolated ownership) | Magnitude: 3857.19
- `test/bundler/metafile.test.ts` -> **robobun** (100.0% isolated ownership) | Magnitude: 3819.69

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `test/napi/node-napi-tests/test/js-native-api/common.h` -> **Severity: 13.495** (Embedded: 0.2388 * Error Risk: 56.52%)
- `src/napi/js_native_api.h` -> **Severity: 8.696** (Embedded: 0.1424 * Error Risk: 61.0811%)
- `src/napi/node_api.h` -> **Severity: 7.048** (Embedded: 0.0893 * Error Risk: 78.913%)
- `src/napi/js_native_api_types.h` -> **Severity: 6.91** (Embedded: 0.1265 * Error Risk: 54.6296%)
- `src/bun.js/bindings/headers.h` -> **Severity: 6.737** (Embedded: 0.0842 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `test/napi/node-napi-tests/test/js-native-api/common-inl.h` -> **Severity: 2080.3** (Blast Radius: 20.803 * Doc Risk: 100.0%)
- `test/harness.ts` -> **Severity: 1167.876** (Blast Radius: 26.125 * Doc Risk: 44.7034%)
- `src/bun.js/bindings/napi.cpp` -> **Severity: 690.3** (Blast Radius: 6.903 * Doc Risk: 100.0%)
- `src/js/internal-for-testing.ts` -> **Severity: 418.6** (Blast Radius: 8.372 * Doc Risk: 50.0%)
- `src/css/css_parser.zig` -> **Severity: 416.036** (Blast Radius: 5.639 * Doc Risk: 73.7783%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 4651 literal sites + 34 sites through wrappers = 4685
- **`memory_alloc`:** 4872 literal sites + 41 sites through wrappers = 4913
- **`panics_and_aborts`:** 7405 literal sites + 140 sites through wrappers = 7545

- `databases` (function, memory_alloc, primitive): 21 call sites in 1 files -- `src/bun.js/bindings/sqlite/JSSQLStatement.cpp`
- `newSym` (function, panics_and_aborts, primitive): 20 call sites in 1 files -- `src/ast/lowerDecorators.zig`
- `createNotImplementedError` (function, panics_and_aborts, primitive): 14 call sites in 1 files -- `test/js/bun/http/js-sink-sourmap-fixture/index.mjs`
- `decodeError` (function, panics_and_aborts, primitive): 13 call sites in 1 files -- `packages/bun-error/sourcemap.ts`
- `throwError` (function, panics_and_aborts, primitive): 12 call sites in 1 files -- `src/codegen/cppbind.ts`
- `exit` (function, debug_prints, primitive): 10 call sites in 1 files -- `packages/bun-lambda/runtime.ts`
- `exit` (function, panics_and_aborts, primitive): 10 call sites in 1 files -- `packages/bun-lambda/runtime.ts`
- `throwSettingRangeError` (function, panics_and_aborts, primitive): 9 call sites in 1 files -- `src/js/node/http2.ts`
- `error` (function, panics_and_aborts, primitive): 8 call sites in 1 files -- `src/js/node/punycode.ts`
- `__typeError` (function, panics_and_aborts, primitive): 6 call sites in 1 files -- `src/runtime.js`
- `EINVAL` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `src/js/node/dgram.ts`
- `newWeakMapExpr` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `src/ast/lowerDecorators.zig`
*(+57 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 260348 call pairs -- scoped 21.0%, unique 0.6%, ambiguous 35.8%, external 42.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| zig | 96733 | 23.7% | 0.0% | 45.0% | 31.3% |
| cpp | 56069 | 22.9% | 0.8% | 17.7% | 58.6% |
| javascript | 52576 | 18.8% | 0.0% | 38.7% | 42.5% |
| typescript | 50267 | 15.9% | 0.0% | 38.6% | 45.5% |
| c | 3081 | 17.8% | 38.2% | 0.1% | 43.8% |
| python | 960 | 26.4% | 0.0% | 2.8% | 70.8% |
| shell | 232 | 22.0% | 0.0% | 0.0% | 78.0% |
| html | 185 | 13.0% | 0.0% | 0.0% | 87.0% |
| ruby | 86 | 19.8% | 0.0% | 2.3% | 77.9% |
| rust | 82 | 17.1% | 0.0% | 1.2% | 81.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 4265 source files by call graph, 724 headers by include count, 5223 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/js/node/test.ts` | 623 (+51 possible) | 1 | 6 |
| `src/bun.js/bindings/JSValue.zig` | 252 (+40 possible) | 991 | 872 |
| `src/js/node/timers.promises.ts` | 252 (+335 possible) | 131 | 13 |
| `src/bun.js/bindings/CallFrame.zig` | 181 (+2 possible) | 572 | 621 |
| `src/bun.js/bindings/JSGlobalObject.zig` | 159 (+49 possible) | 596 | 668 |

| Header | Files that include it |
|---|---|
| `src/bun.js/bindings/root.h` | 365 |
| `src/bun.js/bindings/webcore/config.h` | 260 |
| `src/bun.js/bindings/ZigGlobalObject.h` | 149 |
| `src/bun.js/bindings/JSCInlines.h` | 127 |
| `src/bun.js/bindings/ErrorCode.h` | 98 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| bun:test | 1281 | 1281 | 0 |
| http: | 95 | 224 | 0 |
| node-harness | 75 | 75 | 0 |
| openssl | 60 | 729 | 297 |
| bun:internal-for-testing | 53 | 53 | 0 |
| bun:jsc | 47 | 47 | 0 |
| react-dom | 25 | 28 | 0 |
| bun:ffi | 18 | 18 | 0 |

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
