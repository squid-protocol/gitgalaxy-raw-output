# ARCHITECTURAL_BRIEF: playwright
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/microsoft/playwright.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2089 analyzed artifact(s), 393357 LOC.
- **Load-bearing artifact:** `packages/playwright-core/src/utils.ts` -- 130 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packages/playwright-core/src/utils.ts` -- pulls in 44 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `tests/assets/client-certificates/client/localhost/localhost.key` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 3087 |
| Analyzed Artifacts (Scanned) | 2089 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 998 |
| Total LOC | 393357 |
| Volatility Index | 0.004 |
| % Scanned of codebase = | 67.7% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6953 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.245 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 10.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.1786 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 162 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 1304 | 251077 | 62.4% |
| JAVASCRIPT | 208 | 112824 | 10.0% |
| HTML | 160 | 3445 | 7.7% |
| CSS | 81 | 6505 | 3.9% |
| PLAINTEXT | 67 | 7 | 3.2% |
| MARKDOWN | 66 | 0 | 3.2% |
| JSON | 57 | 8201 | 2.7% |
| YAML | 34 | 5999 | 1.6% |
| SHELL | 33 | 918 | 1.6% |
| XML | 30 | 4 | 1.4% |
| CPP | 21 | 2197 | 1.0% |
| OBJECTIVE-C | 7 | 1271 | 0.3% |
| POWERSHELL | 7 | 122 | 0.3% |
| GROOVY | 3 | 50 | 0.1% |
| BATCH | 2 | 72 | 0.1% |
| JAVA | 2 | 466 | 0.1% |
| PYTHON | 2 | 70 | 0.1% |
| DOCKERFILE | 2 | 65 | 0.1% |
| CSHARP | 2 | 53 | 0.1% |
| MAKEFILE | 1 | 11 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 2081 |
| unknown | unknown | 7 |
| utf-8 | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 28%, Declarative / Non-Code 27%, Large Core Modules (3) 13%, Callbacks & Closures Files 12%, Large Core Modules (2) 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1952 | 93.4% |
| Unknown | 7 | 0.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 126 | 6.0% |
| Static: Minified & Vendor Opaque Mass | 4 | 0.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 998*

**Composition by Extension & Reason:**
- `.png`: 389x Excluded (Explicitly Denied Extension: '.png')
- `.md`: 177x Excluded (ignored directory: docs), 19x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: third_party)
- `.html`: 172x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 1 exceeds 500 chars), 1x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.list`: 51x Unsupported Format (.list)
- `no_extension`: 40x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable), 2x Excluded (ignored directory: third_party)
- `.ts`: 12x Excluded (ignored directory: third_party), 2x Excluded (Machine-Generated Source Code Signature: 23624 LOC), 1x Excluded (Saturation: Line 17 exceeds 500 chars)
- `.js`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (ignored directory: third_party), 3x Excluded (ignored directory: build)
- `.zip`: 10x Excluded (Explicitly Denied Extension: '.zip')
- `.pem`: 7x Excluded (Unsupported Extension: '.pem')
- `.css`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: third_party), 1x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.jpg`: 6x Excluded (Explicitly Denied Extension: '.jpg')
- `.ico`: 5x Excluded (Explicitly Denied Extension: '.ico')
- `.json`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: .vscode), 1x Excluded (Massive Static Asset Blob: 8410 LOC)
- `.build`: 4x Excluded (Unsupported Extension: '.build')
- `.xcconfig`: 4x Excluded (Unsupported Extension: '.xcconfig')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 25.9 | 6.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.8 | 34.0 | 46.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 3.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 10.8 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 14.3 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 50.0 | 53.3 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 29.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 8.6 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 4.7 | 0.5 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 10.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 48.4 | 41.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 85.9 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1244 | 236 | 1 | `browser_patches/webkit/embedder/Playwright/mac/BrowserWindowController.m` |
| cleanup | 1818 | 354 | 2 | `tests/assets/reading-list/react-dom_18.1.0.js` |
| guards | 8776 | 822 | 11 | `tests/assets/reading-list/react-dom_18.1.0.js` |
| danger | 6852 | 800 | 8 | `tests/assets/reading-list/react-dom_15.7.0.js` |
| concurrency | 41373 | 1091 | 56 | `tests/playwright-test/reporter-html.spec.ts` |
| connectivity | 13776 | 931 | 9 | `packages/playwright-core/src/server/chromium/protocol.d.ts` |
| io | 2348 | 433 | 3 | `tests/library/download.spec.ts` |
| crypto | 18 | 17 | 0 | `tests/library/client-certificates.spec.ts` |
| ipc | 198 | 69 | 0 | `tests/page/workers.spec.ts` |
| time | 296 | 104 | 0 | `tests/library/unit/clock.spec.ts` |
| serialization | 718 | 275 | 1 | `tests/playwright-test/web-server.spec.ts` |
| regex | 1968 | 394 | 2 | `tests/assets/reading-list/vue_2.6.14.js` |
| events | 3125 | 435 | 4 | `tests/library/web-socket.spec.ts` |
| tests | 21500 | 670 | 27 | `tests/playwright-test/reporter-html.spec.ts` |
| docs | 13664 | 1332 | 1 | `packages/playwright-core/src/server/chromium/protocol.d.ts` |
| debt | 2701 | 405 | 2 | `tests/assets/reading-list/react-dom_18.1.0.js` |
| mutation | 84320 | 1557 | 73 | `tests/assets/reading-list/react-dom_18.1.0.js` |
| dead_code | 554 | 152 | 0 | `browser_patches/firefox/juggler/TargetRegistry.js` |
| credential | 299 | 21 | 0 | `packages/playwright/bundles/expect/package-lock.json` |
| threat | 31 | 16 | 0 | `tests/playwright-test/fit-to-width.spec.ts` |
| ml_ai | 308 | 101 | 0 | `packages/playwright-core/src/server/dom.ts` |
| ui | 3579 | 335 | 2 | `tests/assets/reading-list/react-dom_17.0.2.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/library/download.spec.ts` (Hits: 76)
- `tests/playwright-test/reporter-blob.spec.ts` (Hits: 72)
- `tests/playwright-test/golden.spec.ts` (Hits: 59)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **utils.ts** (`packages/playwright-core/src/utils.ts`) — 130 inbound connections
2. **pageTest.ts** (`tests/page/pageTest.ts`) — 126 inbound connections
3. **browserTest.ts** (`tests/config/browserTest.ts`) — 112 inbound connections
4. **index.d.ts** (`packages/playwright-test/index.d.ts`) — 105 inbound connections
5. **playwright-test-fixtures.ts** (`tests/playwright-test/playwright-test-fixtures.ts`) — 86 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **utils.ts** (`packages/playwright-core/src/utils.ts`) — 44 outbound dependencies
2. **page.ts** (`packages/playwright-core/src/client/page.ts`) — 37 outbound dependencies
3. **browserContext.ts** (`packages/playwright-core/src/client/browserContext.ts`) — 33 outbound dependencies
4. **tracing.ts** (`packages/playwright-core/src/server/trace/recorder/tracing.ts`) — 33 outbound dependencies
5. **connection.ts** (`packages/playwright-core/src/client/connection.ts`) — 32 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `baseCreateRenderer` **(Many-Argument Workhorses)** (@ `tests/assets/reading-list/vue_3.1.5.js`) -> Impact: **614.7** | LOC: 1175
  * *Intent:* // implementation
- `transformOn` **(Many-Argument Workhorses)** (@ `tests/assets/reading-list/vue_3.1.5.js`) -> Impact: **506.6** | LOC: 965
- `createPatchFunction` **(Compute Cores)** (@ `tests/assets/reading-list/vue_2.6.14.js`) -> Impact: **348.4** | LOC: 717
- `tokenize` **(Compute Cores)** (@ `packages/playwright-core/src/utils/isomorphic/cssTokenizer.ts`) -> Impact: **338.9** | LOC: 470
- `ChildReconciler` **(Compute Cores)** (@ `tests/assets/reading-list/react-dom_18.1.0.js`) -> Impact: **329.5** | LOC: 933
  * *Intent:* // to be able to optimize each path individually by branching early. This needs // a compiler or we can do it manually. Helpers that don't need this b...
- `ChildReconciler` **(Compute Cores)** (@ `tests/assets/reading-list/react-dom_17.0.2.js`) -> Impact: **316.5** | LOC: 927
  * *Intent:* // to be able to optimize each path individually by branching early. This needs // a compiler or we can do it manually. Helpers that don't need this b...
- `ChildReconciler` **(Compute Cores)** (@ `tests/assets/reading-list/react-dom_16.14.0.js`) -> Impact: **313.5** | LOC: 924
  * *Intent:* // to be able to optimize each path individually by branching early. This needs // a compiler or we can do it manually. Helpers that don't need this b...
- `frameSnapshotStreamer` **(Stateful Encapsulated Methods)** (@ `packages/playwright-core/src/server/trace/recorder/snapshotterInjected.ts`) -> Impact: **297.9** | LOC: 624
- `completeWork` **(Many-Argument Workhorses)** (@ `tests/assets/reading-list/react-dom_18.1.0.js`) -> Impact: **282.1** | LOC: 643
- `diffHydratedProperties` **(Many-Argument Workhorses)** (@ `tests/assets/reading-list/react-dom_18.1.0.js`) -> Impact: **263.3** | LOC: 287

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `tests/page` | 125 | 35438.28 | 21.36% | 0.0% |
| `tests/playwright-test` | 104 | 34060.54 | 6.28% | 0.0% |
| `tests/library` | 96 | 23634.08 | 29.59% | 0.0% |
| `tests/assets/client-certificates/client/trusted` | 3 | 15000.0 | 0.0% | 0.0% |
| `packages/playwright-core/src/server` | 49 | 12984.75 | 65.42% | 1.64% |
| `tests/assets/reading-list` | 17 | 9908.61 | 24.45% | 0.0% |
| `tests/mcp` | 84 | 9360.82 | 7.37% | 0.0% |
| `packages/playwright-core/src/client` | 50 | 8874.38 | 60.24% | 9.38% |
| `packages/injected/src` | 21 | 8141.16 | 61.93% | 10.57% |
| `tests/config/testserver` | 2 | 5309.02 | 33.6% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `packages/playwright-core/src/remote/serverTransport.ts` -> **100.0%** Exposure
- `utils/generate_types/overrides-test.d.ts` -> **100.0%** Exposure
- `utils/generate_types/overrides.d.ts` -> **100.0%** Exposure
- `browser_patches/firefox/juggler/components/Juggler.js` -> **99.9995%** Exposure
- `.github/ISSUE_TEMPLATE/bug.yml` -> **99.999%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `packages/dashboard/src/transport.ts` -> **100.0%** Exposure
- `packages/html-reporter/src/filter.ts` -> **100.0%** Exposure
- `packages/injected/src/bindingsController.ts` -> **100.0%** Exposure
- `packages/injected/src/consoleApi.ts` -> **100.0%** Exposure
- `packages/injected/src/highlight.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `utils/generate_types/overrides.d.ts` -> **13** Orphaned Functions | **72** Duplicates
- `tests/assets/reading-list/react-dom_18.1.0.js` -> **0** Orphaned Functions | **56** Duplicates
- `utils/generate_types/overrides-test.d.ts` -> **35** Orphaned Functions | **13** Duplicates
- `browser_patches/firefox/juggler/TargetRegistry.js` -> **46** Orphaned Functions | **0** Duplicates
- `tests/assets/reading-list/react-dom_16.14.0.js` -> **0** Orphaned Functions | **43** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `packages/playwright-core/src/server/utils/crypto.ts` -> **85.9083%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `7` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `2488` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `tests/assets/client-certificates/client/localhost/localhost.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/assets/client-certificates/client/self-signed/key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/assets/client-certificates/client/trusted/cert-legacy.pfx` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/assets/client-certificates/client/trusted/cert.pfx` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/assets/client-certificates/client/trusted/key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/assets/client-certificates/server/server_key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/config/testserver/key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/library/browsercontext-cookies.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.597)
- **Top Global Matches:** file_cluster_10: 4.597, file_cluster_2: 6.649, file_cluster_13: 7.397
- **Magnitude:** 2876.13 | **LOC:** 466 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (44.4%), Complexity Load (formerly Cognitive Load) (37.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Async & Concurrency (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 8`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 13`, Async & Concurrency `concurrency: 72`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 59`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` browserTest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/playwright-test/reporter-html.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.444)
- **Top Global Matches:** file_cluster_10: 7.444, file_cluster_15: 7.623, file_cluster_11: 8.446
- **Magnitude:** 2095.08 | **LOC:** 3550 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 35.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (63.1%), Complexity Load (formerly Cognitive Load) (49.8%), Guard Balance (formerly Safety Score) (38.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `calculateTotalTestDuration` **(Compute Cores)** (Impact: 9.2)
  * `showReport` **(Defensive Guards)** (Impact: 8.5)
  * `execGit` **(Parameter Forwarders)** (Impact: 3.8)
  * `ghaPullRequestEnv` **(Parameter Forwarders)** (Impact: 2.2)
  * `initGitRepo` **(Parameter Forwarders)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 169 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 1947
* *State Mutation (weighted view):* 56
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 1148`, Calls & Signatures With Arguments `args: 363`, Function Declarations `func_start: 279`
* *Risk/State:* State Mutation `state_mutation: 48`
* *Architecture:* File & Network I/O `io: 17`, Async & Concurrency `concurrency: 1102`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Test Assertions `test: 770`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` httpServer, utils, formatUtils, html, playwright-test-fixtures, fs, path, url
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/playwright-core/src/server/frames.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.404)
- **Top Global Matches:** file_cluster_12: 8.404, file_cluster_5: 8.736, file_cluster_7: 10.777
- **Magnitude:** 2080.06 | **LOC:** 1823 | **CtrlFlow:** 25.8% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **28** in-repo importer(s); it depends on **22**; blast radius 1.036; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.5%), Complexity Load (formerly Cognitive Load) (97.4%), Connectivity (formerly Api Exposure) (64.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `waitForSelector` **(Many-Argument Workhorses)** (Impact: 76.7)
  * `_expectInternal` **(Many-Argument Workhorses)** (Impact: 63.4)
  * `_retryWithProgressIfNotConnected` **(Many-Argument Workhorses)** (Impact: 52.1)
  * `gotoImpl` **(Many-Argument Workhorses)** (Impact: 42.8)
  * `expect` **(Defensive Guards)** (Impact: 41.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 46 instances
* *Amplified Cascading Flux:* 87 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 547
* *State Mutation (weighted view):* 303
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 345`, Structural Keywords (return/def/void/export) `structural_boundaries: 531`, Calls & Signatures With Arguments `args: 260`, Function Declarations `func_start: 161`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 63`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 129`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 77`, Async & Concurrency `concurrency: 317`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 1`, Test Assertions `test: 6`, Immutability (const/readonly/final) `immutability_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.036
  * `Betweenness (structural):` 0.002953 | `Closeness (structural):` 0.057449
  * `Imports (Out-Degree: 29):` utils, manualPromise, selectorParser, browserContext, callLog, console, dom, errors...
  * `Imported By (In-Degree: 28):` (Excluded from Brief to save tokens)

### `tests/playwright-test/golden.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.573)
- **Top Global Matches:** file_cluster_10: 4.573, file_cluster_2: 5.926, file_cluster_13: 6.974
- **Magnitude:** 2045.92 | **LOC:** 1195 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.7%), Guard Balance (formerly Safety Score) (42.6%), Complexity Load (formerly Cognitive Load) (8.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 110
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 125`, Function Declarations `func_start: 50`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* File & Network I/O `io: 59`, Async & Concurrency `concurrency: 100`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 186`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` playwright-test-fixtures, safe, fs, path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/page/page-network-response.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.88)
- **Top Global Matches:** file_cluster_10: 4.88, file_cluster_2: 7.657, file_cluster_13: 8.064
- **Magnitude:** 1956.83 | **LOC:** 429 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (65.5%), Complexity Load (formerly Cognitive Load) (48.3%), Guard Balance (formerly Safety Score) (43.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 22 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 222
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 140`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 26`
* *Risk/State:* State Mutation `state_mutation: 15`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 13`, Async & Concurrency `concurrency: 112`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 71`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` pageTest, fs, url
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/assets/reading-list/react-dom_18.1.0.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.252)
- **Top Global Matches:** file_cluster_4: 10.252, file_cluster_15: 13.359, file_cluster_12: 14.085
- **Magnitude:** 1916.65 | **LOC:** 29772 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 0.273; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (64.7%), Complexity Load (formerly Cognitive Load) (40.9%), Connectivity (formerly Api Exposure) (35.1%), Concurrency Surface (formerly Concurrency) (12.5%)
- **Documentation Coverage:** 93.4118% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ChildReconciler` **(Compute Cores)** (Impact: 329.5)
    * *Intent:* // to be able to optimize each path individually by branching early. This needs // a compiler or we ...
  * `completeWork` **(Many-Argument Workhorses)** (Impact: 282.1)
  * `diffHydratedProperties` **(Many-Argument Workhorses)** (Impact: 263.3)
  * `diffProperties` **(Many-Argument Workhorses)** (Impact: 194.9)
  * `commitLayoutEffectOnFiber` **(Many-Argument Workhorses)** (Impact: 162.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1781 instances
* *State Mutation (weighted view):* 6297
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3909`, Structural Keywords (return/def/void/export) `structural_boundaries: 4677`, Calls & Signatures With Arguments `args: 1191`, Function Declarations `func_start: 1168`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 53`, Process Exit, Eval & Shell Execution `high_risk_execution: 13`, State Mutation `state_mutation: 2735`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 216`, FIXME / HACK Markers `fragile_debt: 19`, Duplicated Logic `duplicate_logic: 56`
* *Architecture:* Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 175`, Documentation Blocks `doc: 109`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 60`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.273
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000478
  * `Imports (Out-Degree: 0):` react
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/library/chromium/chromium.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 3.995)
- **Top Global Matches:** file_cluster_10: 3.995, file_cluster_2: 4.532, file_cluster_17: 5.8
- **Magnitude:** 1842.65 | **LOC:** 749 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (98.1%), Guard Balance (formerly Safety Score) (51.1%), Complexity Load (formerly Cognitive Load) (6.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 49
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 145`, Function Declarations `func_start: 28`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 10`
* *Architecture:* File & Network I/O `io: 5`, Async & Concurrency `concurrency: 29`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` browserTest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/injected/src/injectedScript.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.558)
- **Top Global Matches:** file_cluster_4: 7.558, file_cluster_6: 11.342, file_cluster_12: 11.688
- **Magnitude:** 1803.98 | **LOC:** 1860 | **CtrlFlow:** 33.8% | **Authorship Centralization:** 52.9%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **19**; blast radius 0.595; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (67.4%)
- **Documentation Coverage:** 96.175% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expectSingleElement` **(Many-Argument Workhorses)** (Impact: 144.7)
  * `dispatchEvent` **(Defensive Guards)** (Impact: 77.3)
  * `expect` **(Defensive Guards)** (Impact: 56.2)
  * `elementState` **(Compute Cores)** (Impact: 49.7)
  * `createTextMatcher` **(Compute Cores)** (Impact: 48.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 142 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 483
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 412`, Structural Keywords (return/def/void/export) `structural_boundaries: 393`, Calls & Signatures With Arguments `args: 161`, Function Declarations `func_start: 111`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 199`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 27`, Async & Concurrency `concurrency: 19`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 1`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.595
  * `Betweenness (structural):` 0.001663 | `Closeness (structural):` 0.050063
  * `Imports (Out-Degree: 18):` ariaSnapshot, consoleApi, domUtils, highlight, layoutSelectorUtils, roleSelectorEngine, roleUtils, selectorEngine...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `tests/assets/reading-list/react-dom_17.0.2.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.986)
- **Top Global Matches:** file_cluster_4: 9.986, file_cluster_15: 13.303, file_cluster_12: 14.206
- **Magnitude:** 1702.37 | **LOC:** 26293 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 0.273; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (65.2%), Complexity Load (formerly Cognitive Load) (41.3%), Connectivity (formerly Api Exposure) (35.6%), Concurrency Surface (formerly Concurrency) (12.7%)
- **Documentation Coverage:** 92.4933% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ChildReconciler` **(Compute Cores)** (Impact: 316.5)
    * *Intent:* // to be able to optimize each path individually by branching early. This needs // a compiler or we ...
  * `completeWork` **(Many-Argument Workhorses)** (Impact: 231.4)
  * `diffHydratedProperties` **(Many-Argument Workhorses)** (Impact: 215.4)
  * `diffProperties` **(Many-Argument Workhorses)** (Impact: 207.7)
  * `beginWork` **(Many-Argument Workhorses)** (Impact: 155.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 1636 instances
* *Async & Concurrency (weighted view):* 16
* *State Mutation (weighted view):* 5794
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3355`, Structural Keywords (return/def/void/export) `structural_boundaries: 4161`, Calls & Signatures With Arguments `args: 1057`, Function Declarations `func_start: 1007`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, Process Exit, Eval & Shell Execution `high_risk_execution: 12`, State Mutation `state_mutation: 2522`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 170`, FIXME / HACK Markers `fragile_debt: 14`, Duplicated Logic `duplicate_logic: 42`
* *Architecture:* Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 127`, Documentation Blocks `doc: 109`, Test Assertions `test: 4`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 57`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.273
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000478
  * `Imports (Out-Degree: 0):` react
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/assets/reading-list/react-dom_16.14.0.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.142)
- **Top Global Matches:** file_cluster_4: 10.142, file_cluster_15: 13.012, file_cluster_16: 13.976
- **Magnitude:** 1642.1 | **LOC:** 25148 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 0.273; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (65.2%), Complexity Load (formerly Cognitive Load) (40.2%), Connectivity (formerly Api Exposure) (35.2%), Concurrency Surface (formerly Concurrency) (13.3%)
- **Documentation Coverage:** 88.117% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ChildReconciler` **(Compute Cores)** (Impact: 313.5)
    * *Intent:* // to be able to optimize each path individually by branching early. This needs // a compiler or we ...
  * `diffHydratedProperties` **(Many-Argument Workhorses)** (Impact: 212.3)
  * `completeWork` **(Many-Argument Workhorses)** (Impact: 211.4)
  * `diffProperties` **(Many-Argument Workhorses)** (Impact: 197.6)
  * `beginWork` **(Many-Argument Workhorses)** (Impact: 143.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 1555 instances
* *Async & Concurrency (weighted view):* 27
* *State Mutation (weighted view):* 5474
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3233`, Structural Keywords (return/def/void/export) `structural_boundaries: 3977`, Calls & Signatures With Arguments `args: 1034`, Function Declarations `func_start: 977`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, Process Exit, Eval & Shell Execution `high_risk_execution: 12`, State Mutation `state_mutation: 2364`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 158`, FIXME / HACK Markers `fragile_debt: 13`, Duplicated Logic `duplicate_logic: 43`
* *Architecture:* Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 97`, Documentation Blocks `doc: 150`, Test Assertions `test: 4`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 40`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.273
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000478
  * `Imports (Out-Degree: 0):` react
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/assets/reading-list/vue_3.1.5.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 11.234)
- **Top Global Matches:** file_cluster_4: 11.234, file_cluster_6: 14.623, file_cluster_15: 15.533
- **Magnitude:** 1504.94 | **LOC:** 14998 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.303; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (63.3%), Connectivity (formerly Api Exposure) (59.3%), Complexity Load (formerly Cognitive Load) (40.5%), Concurrency Surface (formerly Concurrency) (18.7%)
- **Documentation Coverage:** 92.6804% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `baseCreateRenderer` **(Many-Argument Workhorses)** (Impact: 614.7)
    * *Intent:* // implementation
  * `transformOn` **(Many-Argument Workhorses)** (Impact: 506.6)
  * `buildProps` **(Many-Argument Workhorses)** (Impact: 179.7)
  * `createHydrationFunctions` **(Compute Cores)** (Impact: 169.8)
    * *Intent:* // Note: hydration is DOM-specific // But we have to place it in core due to tight coupling with cor...
  * `patchKeyedChildren` **(Many-Argument Workhorses)** (Impact: 150.9)
    * *Intent:* // can be all-keyed or mixed
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 1074 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 5
* *Async & Concurrency (weighted view):* 87
* *State Mutation (weighted view):* 3553
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2631`, Structural Keywords (return/def/void/export) `structural_boundaries: 1772`, Calls & Signatures With Arguments `args: 1044`, Function Declarations `func_start: 858`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 1405`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 7`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 148`, Async & Concurrency `concurrency: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 68`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.303
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000478
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/page/workers.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.164)
- **Top Global Matches:** file_cluster_10: 7.164, file_cluster_12: 8.849, file_cluster_2: 9.883
- **Magnitude:** 1395.73 | **LOC:** 367 | **CtrlFlow:** 3.9% | **Authorship Centralization:** 75.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (47.8%), Guard Balance (formerly Safety Score) (41.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (37.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Async & Concurrency (weighted view):* 184
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 159`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 4`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* File & Network I/O `io: 6`, Async & Concurrency `concurrency: 134`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Test Assertions `test: 68`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` errors, utils, pageTest, test, fs, playwright-core
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/playwright-test/playwright.trace.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.345)
- **Top Global Matches:** file_cluster_10: 4.345, file_cluster_2: 5.435, file_cluster_13: 6.56
- **Magnitude:** 1346.52 | **LOC:** 1430 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 25.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Guard Balance (formerly Safety Score) (43.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (28.3%), Complexity Load (formerly Cognitive Load) (9.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 155
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 145`, Calls & Signatures With Arguments `args: 165`, Function Declarations `func_start: 108`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 5`
* *Architecture:* File & Network I/O `io: 13`, Async & Concurrency `concurrency: 120`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 189`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` utils, playwright-test-fixtures, fs
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/injected/src/recorder/recorder.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.762)
- **Top Global Matches:** file_cluster_12: 7.762, file_cluster_4: 8.027, file_cluster_16: 8.212
- **Magnitude:** 1342.74 | **LOC:** 1942 | **CtrlFlow:** 29.3% | **Authorship Centralization:** 42.9%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 0.281; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.4%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (57.0%), Guard Balance (formerly Safety Score) (54.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setUIState` **(Defensive Guards)** (Impact: 49.0)
  * `_shouldGenerateKeyPressFor` **(Stateful Encapsulated Methods)** (Impact: 31.2)
  * `_shouldGenerateKeyPressFor` **(Stateful Encapsulated Methods)** (Impact: 31.2)
  * `setUIState` **(Compute Cores)** (Impact: 28.0)
  * `show` **(Defensive Guards)** (Impact: 25.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 70 instances
* *Async & Concurrency (weighted view):* 48
* *State Mutation (weighted view):* 272
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 391`, Structural Keywords (return/def/void/export) `structural_boundaries: 363`, Calls & Signatures With Arguments `args: 199`, Function Declarations `func_start: 175`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 132`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 74`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.281
  * `Betweenness (structural):` 4.5e-05 | `Closeness (structural):` 0.043891
  * `Imports (Out-Degree: 8):` ariaSnapshot, highlight, injectedScript, selectorUtils, clipPaths, locatorGenerators, types, actions...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tests/page/page-event-pageerror.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.517)
- **Top Global Matches:** file_cluster_10: 4.517, file_cluster_2: 6.854, file_cluster_13: 7.513
- **Magnitude:** 1289.95 | **LOC:** 233 | **CtrlFlow:** 8.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (44.3%), Complexity Load (formerly Cognitive Load) (42.9%), Mutation Surface (formerly State Flux) (18.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Async & Concurrency (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Async & Concurrency `concurrency: 36`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` pageTest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/page/page-set-input-files.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.681)
- **Top Global Matches:** file_cluster_10: 5.681, file_cluster_2: 8.518, file_cluster_13: 8.634
- **Magnitude:** 1249.87 | **LOC:** 443 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.213; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (52.7%), Complexity Load (formerly Cognitive Load) (48.6%), Mutation Surface (formerly State Flux) (46.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 27 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 266
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 90`, Function Declarations `func_start: 24`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 14`
* *Architecture:* File & Network I/O `io: 37`, Async & Concurrency `concurrency: 131`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 52`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` pageTest, formidable, fs, path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/playwright-core/src/server/webkit/wkPage.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.832)
- **Top Global Matches:** file_cluster_12: 7.832, file_cluster_4: 8.412, file_cluster_16: 9.992
- **Magnitude:** 1203.78 | **LOC:** 1326 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 42.9%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **27**; blast radius 0.256; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 95.8042% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_setEmulateMedia` **(Many-Argument Workhorses)** (Impact: 49.3)
  * `_onLoadingFinished` **(Defensive Guards)** (Impact: 35.6)
  * `_initializeSessionMayThrow` **(Many-Argument Workhorses)** (Impact: 34.6)
  * `_onConsoleMessage` **(Compute Cores)** (Impact: 28.4)
  * `_onTargetCreated` **(Defensive Guards)** (Impact: 18.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 29 instances
* *Amplified Cascading Flux:* 77 instances
* *Async & Concurrency (weighted view):* 295
* *State Mutation (weighted view):* 270
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 196`, Structural Keywords (return/def/void/export) `structural_boundaries: 279`, Calls & Signatures With Arguments `args: 162`, Function Declarations `func_start: 102`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 116`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 41`, Async & Concurrency `concurrency: 150`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 4`, Test Assertions `test: 8`, Immutability (const/readonly/final) `immutability_locks: 16`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.256
  * `Betweenness (structural):` 0.0007 | `Closeness (structural):` 0.041407
  * `Imports (Out-Degree: 30):` utils, headers, stackTrace, utilsBundle, dialog, dom, errors, frames...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/playwright-core/src/client/page.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.494)
- **Top Global Matches:** file_cluster_5: 7.494, file_cluster_12: 8.052, file_cluster_0: 10.663
- **Magnitude:** 1185.18 | **LOC:** 904 | **CtrlFlow:** 27.8% | **Authorship Centralization:** 42.1%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **37**; blast radius 1.526; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (98.5%), Mutation Surface (formerly State Flux) (96.9%), Connectivity (formerly Api Exposure) (95.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_expectScreenshot` **(Defensive Guards)** (Impact: 16.4)
  * `routeFromHAR` **(Compute Cores)** (Impact: 16.2)
  * `emulateMedia` **(Compute Cores)** (Impact: 16.0)
  * `_waitForEvent` **(Stateful Encapsulated Methods)** (Impact: 14.8)
  * `_onRoute` **(Stateful Encapsulated Methods)** (Impact: 13.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 32 instances
* *Amplified Cascading Flux:* 30 instances
* *Async & Concurrency (weighted view):* 427
* *State Mutation (weighted view):* 114
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 192`, Structural Keywords (return/def/void/export) `structural_boundaries: 345`, Calls & Signatures With Arguments `args: 164`, Function Declarations `func_start: 128`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 54`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 80`, Async & Concurrency `concurrency: 267`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 1`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.526
  * `Betweenness (structural):` 0.001982 | `Closeness (structural):` 0.05543
  * `Imports (Out-Degree: 36):` structs, types, assert, headers, locatorUtils, manualPromise, rtti, stringUtils...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `tests/components/ct-vue-cli/tests/vue-router/vue-router.spec.ts` (TYPESCRIPT) | Magnitude: 27.9 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 8), Async & Concurrency (concurrency: 7), Test Assertions (test: 5)
- `packages/html-reporter/src/labels.tsx` (TYPESCRIPT) | Magnitude: 23.96 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Branches & Conditionals (branch: 10), Variable Declarations (core_var_decl: 9)
- `tests/components/ct-vue-vite/tests/vue-router/vue-router.spec.ts` (TYPESCRIPT) | Magnitude: 27.9 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 8), Async & Concurrency (concurrency: 7), Test Assertions (test: 5)
- `packages/trace-viewer/src/ui/networkTab.tsx` (TYPESCRIPT) | Magnitude: 189.82 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 275), Structural Keywords (return/def/void/export) (structural_boundaries: 139), Variable Declarations (core_var_decl: 69), Branches & Conditionals (branch: 63)
- `packages/html-reporter/src/metadataView.tsx` (TYPESCRIPT) | Magnitude: 19.92 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Variable Declarations (core_var_decl: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 34), UI Components (ui_framework: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `tests/android/androidTest.ts` (TYPESCRIPT) | Magnitude: 37.82 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Async & Concurrency (concurrency: 27), Calls & Signatures With Arguments (args: 8)
- `utils/generate_types/test/test.ts` (TYPESCRIPT) | Magnitude: 342.14 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 778), Structural Keywords (return/def/void/export) (structural_boundaries: 441), Async & Concurrency (concurrency: 275), Variable Declarations (core_var_decl: 200)
- `packages/playwright-core/src/server/disposable.ts` (TYPESCRIPT) | Magnitude: 31.88 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Space Indentation (indent_spaces: 10), Calls & Signatures With Arguments (args: 5), Async & Concurrency (concurrency: 5)
- `tests/playwright-test/playwright.connect.spec.ts` (TYPESCRIPT) | Magnitude: 167.64 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 196), Test Assertions (test: 27), Calls & Signatures With Arguments (args: 22), Function Declarations (func_start: 15)
- `tests/mcp/type.spec.ts` (TYPESCRIPT) | Magnitude: 54.24 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 104), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Test Assertions (test: 12), Async & Concurrency (concurrency: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `browser_patches/firefox/juggler/ChannelEventSink.sys.mjs` (JAVASCRIPT) | Magnitude: 31.4 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), State Mutation (state_mutation: 8), Variable Declarations (core_var_decl: 8), Calls & Signatures With Arguments (args: 7)
- `packages/playwright-core/src/server/playwright.ts` (TYPESCRIPT) | Magnitude: 34.22 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Imports & Includes (import: 14), State Mutation (state_mutation: 12)
- `packages/playwright-core/src/server/utils/nodePlatform.ts` (TYPESCRIPT) | Magnitude: 102.5 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 63), Calls & Signatures With Arguments (args: 31), Function Declarations (func_start: 27)
- `tests/assets/reading-list/vue2.html` (HTML) | Magnitude: 24.12 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 85), Function Declarations (func_start: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Calls & Signatures With Arguments (args: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `packages/playwright-core/src/tools/backend/tools.ts` (TYPESCRIPT) | Magnitude: 0.01 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 36), Space Indentation (indent_spaces: 34), Imports & Includes (import: 28), Calls & Signatures With Arguments (args: 4)
- `packages/playwright-core/src/server/utils/socksProxy.ts` (TYPESCRIPT) | Magnitude: 424.68 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 430), Structural Keywords (return/def/void/export) (structural_boundaries: 143), Variable Declarations (core_var_decl: 92), Calls & Signatures With Arguments (args: 76)
- `packages/playwright-core/src/tools/cli-daemon/program.ts` (TYPESCRIPT) | Magnitude: 0.05 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 91), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Async & Concurrency (concurrency: 22), Variable Declarations (core_var_decl: 21)
- `tests/library/launcher.spec.ts` (TYPESCRIPT) | Magnitude: 27.9 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Test Assertions (test: 11), Async & Concurrency (concurrency: 8)
- `packages/trace-viewer/src/ui/workbenchLoader.tsx` (TYPESCRIPT) | Magnitude: 76.02 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 194), Variable Declarations (core_var_decl: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 57), UI Components (ui_framework: 45)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `packages/playwright-core/src/server/codegen/types.ts` (TYPESCRIPT) | Magnitude: 0.55 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 6), Imports & Includes (import: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `packages/playwright/src/transform/portTransport.ts` (TYPESCRIPT) | Magnitude: 70.32 | Delta: **0.14** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Async & Concurrency (concurrency: 9), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `browser_patches/winldd/PrintDeps.cpp` (CPP) | Magnitude: 31.84 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Variable Declarations (core_var_decl: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Branches & Conditionals (branch: 7)
- `packages/playwright-core/src/client/timeoutSettings.ts` (TYPESCRIPT) | Magnitude: 53.24 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 16), Calls & Signatures With Arguments (args: 8)
- `packages/playwright-core/src/server/chromium/crProtocolHelper.ts` (TYPESCRIPT) | Magnitude: 156.8 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Variable Declarations (core_var_decl: 25), Branches & Conditionals (branch: 21)
- `browser_patches/firefox/juggler/content/PageAgent.js` (JAVASCRIPT) | Magnitude: 297.52 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 500), Variable Declarations (core_var_decl: 88), Structural Keywords (return/def/void/export) (structural_boundaries: 70), Calls & Signatures With Arguments (args: 66)
- `browser_patches/firefox/juggler/protocol/PageHandler.js` (JAVASCRIPT) | Magnitude: 303.1 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 533), Structural Keywords (return/def/void/export) (structural_boundaries: 119), Async & Concurrency (concurrency: 98), Variable Declarations (core_var_decl: 63)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `packages/playwright/src/reporters/listModeReporter.ts` (TYPESCRIPT) | Magnitude: 40.76 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Branches & Conditionals (branch: 13), Calls & Signatures With Arguments (args: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/playwright-core/src/utils.ts` (TYPESCRIPT) | Magnitude: 59.88 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 44), Public / Exported Surface (api: 44), Imports & Includes (import: 44), Documentation Blocks (doc: 1)
- `packages/playwright-core/src/client/api.ts` (TYPESCRIPT) | Magnitude: 48.64 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 36), Public / Exported Surface (api: 32), Imports & Includes (import: 32), Documentation Blocks (doc: 1)
- `packages/playwright-core/src/tools/exports.ts` (TYPESCRIPT) | Magnitude: 0.03 | Delta: **0.191** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 25), Public / Exported Surface (api: 18), Imports & Includes (import: 18), Documentation Blocks (doc: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `utils/generate_types/overrides-testReporter.d.ts` (TYPESCRIPT) | Magnitude: 0.9 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Branches & Conditionals (branch: 12), Public / Exported Surface (api: 12)
- `tests/playwright-test/test-step.spec.ts` (TYPESCRIPT) | Magnitude: 1172.21 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1089), Calls & Signatures With Arguments (args: 233), Function Declarations (func_start: 180), Test Assertions (test: 144)
- `tests/components/ct-vue-cli/public/index.html` (HTML) | Magnitude: 17.32 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Variable Declarations (core_var_decl: 5), snake_case Names (design_snake_case: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `tests/assets/device-motion.html` (HTML) | Magnitude: 12.26 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Global State (globals: 11), State Mutation (state_mutation: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `tests/assets/css-transition.html` (HTML) | Magnitude: 25.56 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Function Declarations (func_start: 2), UI Components (ui_framework: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `packages/playwright-core/src/server/utils/httpServer.ts` (TYPESCRIPT) | Magnitude: 207.68 | Delta: **0.139** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 167), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Branches & Conditionals (branch: 32), Calls & Signatures With Arguments (args: 29)
- `packages/playwright-core/src/server/har/harRecorder.ts` (TYPESCRIPT) | Magnitude: 155.88 | Delta: **0.161** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 95), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Branches & Conditionals (branch: 23), Variable Declarations (core_var_decl: 19)
- `packages/playwright/src/runner/reporters.ts` (TYPESCRIPT) | Magnitude: 140.3 | Delta: **0.197** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Branches & Conditionals (branch: 26), Imports & Includes (import: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `packages/web/src/shared/imageDiffView.tsx` (TYPESCRIPT) | Magnitude: 48.42 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 161), Variable Declarations (core_var_decl: 54), snake_case Names (design_snake_case: 41), Short-Circuit Boolean Operators (short_circuit: 33)
- `packages/playwright/src/runner/tasks.ts` (TYPESCRIPT) | Magnitude: 671.66 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 320), Structural Keywords (return/def/void/export) (structural_boundaries: 154), Branches & Conditionals (branch: 76), Calls & Signatures With Arguments (args: 64)
- `packages/playwright-core/src/client/types.ts` (TYPESCRIPT) | Magnitude: 2.22 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Branches & Conditionals (branch: 69), Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 63), Public / Exported Surface (api: 32)
- `packages/playwright-core/src/server/dom.ts` (TYPESCRIPT) | Magnitude: 1033.72 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 768), Structural Keywords (return/def/void/export) (structural_boundaries: 386), Async & Concurrency (concurrency: 273), Branches & Conditionals (branch: 154)
- `packages/playwright-core/src/client/channelOwner.ts` (TYPESCRIPT) | Magnitude: 223.42 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 171), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Branches & Conditionals (branch: 36), Calls & Signatures With Arguments (args: 25)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `packages/playwright-core/src/server/firefox/ffExecutionContext.ts` (TYPESCRIPT) | Magnitude: 91.7 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 95), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Branches & Conditionals (branch: 21), Async & Concurrency (concurrency: 15)
- `packages/playwright/src/mcp/test/testBackend.ts` (TYPESCRIPT) | Magnitude: 56.12 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Imports & Includes (import: 10), Calls & Signatures With Arguments (args: 9)
- `utils/avd_stop.sh` (SHELL) | Magnitude: 5.62 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Branches & Conditionals (branch: 2), Defensive Checks (assert/try/guards) (safety: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)
- `packages/playwright-core/src/server/android/driver/app/src/androidTest/java/com/microsoft/playwright/androiddriver/InstrumentedTest.java` (JAVA) | Magnitude: 308.24 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 342), Structural Keywords (return/def/void/export) (structural_boundaries: 118), Branches & Conditionals (branch: 84), Variable Declarations (core_var_decl: 84)
- `packages/playwright-core/src/server/webkit/wkExecutionContext.ts` (TYPESCRIPT) | Magnitude: 90.78 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Branches & Conditionals (branch: 17), Async & Concurrency (concurrency: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `packages/playwright-core/src/tools/backend/tool.ts` (TYPESCRIPT) | Magnitude: 0.04 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 46), Space Indentation (indent_spaces: 36), Generics & Type Parameters (generics: 13), Public / Exported Surface (api: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `packages/playwright-core/src/client/page.ts` -> Churn: **85.39%** | Cog Load: 98.4856% | Debt: 0.0%
- `packages/playwright/src/index.ts` -> Churn: **84.16%** | Cog Load: 97.0153% | Debt: 8.0706%
- `packages/playwright-core/src/server/dispatchers/pageDispatcher.ts` -> Churn: **82.87%** | Cog Load: 100.0% | Debt: 8.4199%
- `packages/playwright-core/src/server/page.ts` -> Churn: **80.04%** | Cog Load: 98.8637% | Debt: 8.7682%
- `utils/generate_types/overrides-test.d.ts` -> Churn: **73.08%** | Cog Load: 24.5273% | Debt: 100.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `tests/page/page-event-pageerror.spec.ts` -> **Yury Semikhatsky** (100.0% isolated ownership) | Magnitude: 1289.95
- `tests/page/page-set-input-files.spec.ts` -> **Dmitry Gozman** (100.0% isolated ownership) | Magnitude: 1249.87
- `tests/playwright-test/test-step.spec.ts` -> **Pavel Feldman** (100.0% isolated ownership) | Magnitude: 1172.21
- `tests/page/expect-boolean.spec.ts` -> **Dmitry Gozman** (100.0% isolated ownership) | Magnitude: 1033.03
- `tests/playwright-test/ui-mode-test-run.spec.ts` -> **Pavel Feldman** (100.0% isolated ownership) | Magnitude: 1007.58

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packages/playwright-core/src/remote/playwrightServer.ts` -> **Severity: 1.378** (Bridge: 0.0141 * Flux: 97.4652%)
- `packages/playwright-core/src/server/playwright.ts` -> **Severity: 0.932** (Bridge: 0.0096 * Flux: 97.5191%)
- `tests/page/pageTest.ts` -> **Severity: 0.91** (Bridge: 0.0091 * Flux: 100.0%)
- `tests/config/browserTest.ts` -> **Severity: 0.855** (Bridge: 0.0143 * Flux: 59.7561%)
- `packages/playwright-core/src/server/instrumentation.ts` -> **Severity: 0.837** (Bridge: 0.0087 * Flux: 96.2908%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/playwright-core/src/client/eventEmitter.ts` -> **Severity: 8.817** (Embedded: 0.1182 * Error Risk: 74.5767%)
- `packages/playwright-core/src/server/utils/zipFile.ts` -> **Severity: 8.796** (Embedded: 0.1271 * Error Risk: 69.2157%)
- `packages/playwright-core/src/utils/isomorphic/locatorGenerators.ts` -> **Severity: 8.258** (Embedded: 0.1321 * Error Risk: 62.5292%)
- `packages/playwright-core/src/utils/isomorphic/stringUtils.ts` -> **Severity: 7.911** (Embedded: 0.1232 * Error Risk: 64.1858%)
- `tests/config/utils.ts` -> **Severity: 7.743** (Embedded: 0.1176 * Error Risk: 65.8511%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `tests/page/pageTest.ts` -> **Severity: 1767.5** (Blast Radius: 17.675 * Doc Risk: 100.0%)
- `tests/config/utils.ts` -> **Severity: 1714.0** (Blast Radius: 17.14 * Doc Risk: 100.0%)
- `tests/config/browserTest.ts` -> **Severity: 1545.6** (Blast Radius: 15.456 * Doc Risk: 100.0%)
- `tests/playwright-test/playwright-test-fixtures.ts` -> **Severity: 1487.1** (Blast Radius: 14.871 * Doc Risk: 100.0%)
- `tests/mcp/fixtures.ts` -> **Severity: 1081.8** (Blast Radius: 10.818 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 908 literal sites + 49 sites through wrappers = 957
- **`panics_and_aborts`:** 1832 literal sites + 11 sites through wrappers = 1843

- `wrap` (function, debug_prints, primitive): 12 call sites in 1 files -- `packages/playwright/src/reporters/multiplexer.ts`
- `writeFile` (function, debug_prints, primitive): 12 call sites in 1 files -- `packages/playwright/src/agents/generateAgents.ts`
- `consoleTable` (function, debug_prints, primitive): 4 call sites in 1 files -- `tests/assets/reading-list/react-dom_15.7.0.js`
- `die` (function, debug_prints, primitive): 4 call sites in 1 files -- `utils/workspace.js`
- `die` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `utils/workspace.js`
- `initRepoDone` (function, debug_prints, primitive): 4 call sites in 1 files -- `packages/playwright/src/agents/generateAgents.ts`
- `print` (function, debug_prints, primitive): 4 call sites in 1 files -- `packages/playwright/src/plugins/gitCommitInfoPlugin.ts`
- `throwOnHydrationMismatch` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `tests/assets/reading-list/react-dom_18.1.0.js`
- `wrapAsync` (function, debug_prints, primitive): 3 call sites in 1 files -- `packages/playwright/src/reporters/multiplexer.ts`
- `throwElementIsNotAttached` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `packages/playwright-core/src/server/dom.ts`
- `writeFiles` (function, debug_prints, primitive): 2 call sites in 1 files -- `packages/playwright/src/matchers/toMatchSnapshot.ts`
- `generateWebKitProtocol` (function, debug_prints, primitive): 1 call sites in 1 files -- `utils/protocol-types-generator/index.js`
*(+5 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 61196 call pairs -- scoped 37.2%, unique 0.0%, ambiguous 25.9%, external 36.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 39900 | 31.0% | 0.0% | 31.9% | 37.1% |
| javascript | 19378 | 52.4% | 0.0% | 15.8% | 31.8% |
| cpp | 649 | 18.8% | 0.0% | 5.9% | 75.3% |
| html | 453 | 6.6% | 0.0% | 0.0% | 93.4% |
| objective-c | 373 | 12.1% | 1.1% | 1.9% | 85.0% |
| shell | 217 | 5.5% | 0.0% | 0.0% | 94.5% |
| java | 198 | 20.7% | 0.0% | 0.0% | 79.3% |
| python | 28 | 7.1% | 0.0% | 0.0% | 92.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1021 source files by call graph, 15 headers by include count, 1053 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/playwright-core/src/server/input.ts` | 195 (+1 possible) | 241 | 264 |
| `packages/playwright-core/src/client/locator.ts` | 147 (+60 possible) | 17 | 2 |
| `packages/playwright/src/worker/testInfo.ts` | 123 | 59 | 65 |
| `packages/playwright-core/src/serverRegistry.ts` | 113 (+50 possible) | 119 | 234 |
| `packages/playwright-core/src/client/page.ts` | 67 (+11 possible) | 277 | 115 |

| Header | Files that include it |
|---|---|
| `browser_patches/webkit/embedder/Playwright/win/stdafx.h` | 7 |
| `browser_patches/webkit/embedder/Playwright/win/Common.h` | 5 |
| `browser_patches/webkit/embedder/Playwright/win/PlaywrightLibResource.h` | 4 |
| `browser_patches/webkit/embedder/Playwright/win/WebKitBrowserWindow.h` | 4 |
| `browser_patches/webkit/embedder/Playwright/win/MainWindow.h` | 3 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @protocol/channels | 114 | 114 | 0 |
| @playwright/test | 108 | 109 | 0 |
| @/components | 36 | 81 | 0 |
| @protocol/progress | 36 | 36 | 0 |
| @playwright/experimental-ct-vue | 34 | 34 | 0 |
| @web/uiUtils | 29 | 29 | 0 |
| @isomorphic/trace | 26 | 33 | 0 |
| @web/components | 20 | 46 | 0 |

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
