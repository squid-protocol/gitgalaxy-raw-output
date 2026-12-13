# ARCHITECTURAL_BRIEF: puppeteer
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/puppeteer/puppeteer.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2004 analyzed artifact(s), 78668 LOC.
- **Load-bearing artifact:** `test/src/mocha-utils.ts` -- 67 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `docs/api/index.md` -- pulls in 225 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `test/src/network.spec.ts` at magnitude 5506.71 (structural weight, not risk).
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
| Total Artifacts | 2125 |
| Analyzed Artifacts (Scanned) | 2004 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 121 |
| Total LOC | 78668 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 94.3% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7527 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.244 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 27.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.5498 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 129 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| MARKDOWN | 1333 | 0 | 66.5% |
| TYPESCRIPT | 369 | 69329 | 18.4% |
| HTML | 95 | 1256 | 4.7% |
| JAVASCRIPT | 87 | 3589 | 4.3% |
| JSON | 64 | 2698 | 3.2% |
| PLAINTEXT | 21 | 2 | 1.0% |
| YAML | 20 | 1619 | 1.0% |
| CSS | 11 | 146 | 0.5% |
| XML | 2 | 2 | 0.1% |
| DOCKERFILE | 1 | 18 | 0.0% |
| SHELL | 1 | 9 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 2002 |
| unknown | unknown | 2 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 79%, Declarative / Non-Code 7%, Large Core Modules (3) 4%, Callbacks & Closures Files 2%, Interface Declarations Files 1%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 648 | 32.3% |
| Unknown | 2 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1352 | 67.5% |
| Static: Minified & Vendor Opaque Mass | 2 | 0.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 121*

**Composition by Extension & Reason:**
- `.png`: 67x Excluded (Explicitly Denied Extension: '.png')
- `no_extension`: 13x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.json`: 3x Excluded (ignored directory: third_party), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: .vscode)
- `.ts`: 4x Unsupported Format (.undeterminable), 4x Excluded (ignored directory: third_party)
- `.cjs`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 1x Excluded (Lexical Monotony: High structural repetition detected in 3774 LOC), 1x Excluded (ignored directory: third_party)
- `.ico`: 2x Excluded (Explicitly Denied Extension: '.ico')
- `.jpg`: 2x Excluded (Explicitly Denied Extension: '.jpg')
- `.bz2`: 1x Excluded (Explicitly Denied Extension: '.bz2')
- `.xz`: 1x Excluded (Explicitly Denied Extension: '.xz')
- `.template`: 1x Unsupported Format (.template)
- `.pem`: 1x Excluded (Unsupported Extension: '.pem')
- `.ttf`: 1x Excluded (Explicitly Denied Extension: '.ttf')
- `.js`: 1x Excluded (Saturation: Line 3 exceeds 500 chars)
- `.pdf`: 1x Excluded (Explicitly Denied Extension: '.pdf')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 13.3 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 26.0 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 4.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.0 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 92.4 | 13.5 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 40.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 17.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 3.3 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 94.0 | 3.8 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 32.1 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 35.1 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 310 | 117 | 0 | `packages/puppeteer-core/src/api/locators/locators.ts` |
| cleanup | 292 | 102 | 0 | `test/src/launcher.spec.ts` |
| guards | 2045 | 234 | 1 | `test/src/launcher.spec.ts` |
| danger | 1663 | 209 | 1 | `test/src/page.spec.ts` |
| concurrency | 11077 | 314 | 7 | `test/src/page.spec.ts` |
| connectivity | 1951 | 280 | 2 | `packages/puppeteer-core/src/api/Page.ts` |
| io | 434 | 121 | 0 | `test/src/page.spec.ts` |
| crypto | 4 | 4 | 0 | `packages/ng-schematics/tools/projects.mjs` |
| ipc | 9 | 4 | 0 | `test/src/worker.spec.ts` |
| time | 30 | 13 | 0 | `test/src/page.spec.ts` |
| serialization | 89 | 48 | 0 | `tools/mocha-runner/src/utils.ts` |
| regex | 190 | 79 | 0 | `tools/docgen/src/custom_markdown_documenter.ts` |
| events | 1533 | 146 | 0 | `test/src/requestinterception-experimental.spec.ts` |
| tests | 4598 | 167 | 0 | `test/src/page.spec.ts` |
| docs | 2248 | 470 | 2 | `packages/puppeteer-core/src/api/Page.ts` |
| debt | 377 | 128 | 0 | `.github/workflows/ci.yml` |
| mutation | 8494 | 467 | 10 | `test/src/elementhandle.spec.ts` |
| dead_code | 93 | 34 | 0 | `packages/puppeteer-core/src/common/util.ts` |
| credential | 106 | 6 | 0 | `examples/puppeteer-in-browser/package-lock.json` |
| threat | 5 | 3 | 0 | `packages/puppeteer-core/src/cdp/HTTPRequest.test.ts` |
| ml_ai | 65 | 16 | 0 | `packages/puppeteer-core/src/api/ElementHandle.ts` |
| ui | 199 | 47 | 0 | `website/src/theme/SearchPage/index.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `test/src/page.spec.ts` (Hits: 39)
- `packages/browsers/test/src/installWithProviders.spec.ts` (Hits: 21)
- `test/src/launcher.spec.ts` (Hits: 20)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **mocha-utils.ts** (`test/src/mocha-utils.ts`) — 67 inbound connections
2. **util.ts** (`packages/puppeteer-core/src/common/util.ts`) — 47 inbound connections
3. **EventEmitter.ts** (`packages/puppeteer-core/src/common/EventEmitter.ts`) — 45 inbound connections
4. **puppeteer.elementhandle.md** (`docs/api/puppeteer.elementhandle.md`) — 42 inbound connections
5. **puppeteer.elementhandle.md** (`website/versioned_docs/version-24.40.0/api/puppeteer.elementhandle.md`) — 42 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.md** (`docs/api/index.md`) — 225 outbound dependencies
2. **index.md** (`website/versioned_docs/version-24.40.0/api/index.md`) — 223 outbound dependencies
3. **puppeteer.page.md** (`docs/api/puppeteer.page.md`) — 138 outbound dependencies
4. **puppeteer.page.md** (`website/versioned_docs/version-24.40.0/api/puppeteer.page.md`) — 138 outbound dependencies
5. **Page.ts** (`packages/puppeteer-core/src/cdp/Page.ts`) — 50 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `getBidiKeyValue` **(Compute Cores)** (@ `packages/puppeteer-core/src/bidi/Input.ts`) -> Impact: **169.5** | LOC: 222
- `resolveBuildIdForBrowserTag` **(Many-Argument Workhorses)** (@ `packages/browsers/src/browser-data/browser-data.ts`) -> Impact: **109.2** | LOC: 105
  * *Intent:* /** * @internal */
- `_getApiItemPage` **(Compute Cores)** (@ `tools/docgen/src/custom_markdown_documenter.ts`) -> Impact: **71.4** | LOC: 183
- `fill` **(Many-Argument Workhorses)** (@ `packages/puppeteer-core/src/api/locators/locators.ts`) -> Impact: **67.7** | LOC: 153
- `evaluate` **(Many-Argument Workhorses)** (@ `packages/puppeteer-core/src/cdp/ExecutionContext.ts`) -> Impact: **61.7** | LOC: 154
- `build` **(Compute Cores)** (@ `packages/browsers/src/CLI.ts`) -> Impact: **53.5** | LOC: 306
- `SearchPageContent` **(I/O & Config Routines)** (@ `website/src/theme/SearchPage/index.js`) -> Impact: **52.5** | LOC: 390
- `getExpectationUpdates` **(Many-Argument Workhorses)** (@ `tools/mocha-runner/src/utils.ts`) -> Impact: **46.6** | LOC: 128
- `launch` **(Compute Cores)** (@ `packages/puppeteer-core/src/node/BrowserLauncher.ts`) -> Impact: **46.4** | LOC: 193
- `constructor` **(Many-Argument Workhorses)** (@ `packages/puppeteer-core/src/node/ScreenRecorder.ts`) -> Impact: **46.2** | LOC: 163
  * *Intent:* /** * @internal */

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `test/src` | 56 | 27344.29 | 26.98% | 0.0% |
| `packages/puppeteer-core/src/cdp` | 43 | 6467.8 | 30.77% | 3.57% |
| `__monolith__` | 12 | 5299.34 | 7.09% | 0.0% |
| `packages/testserver` | 6 | 5033.52 | 0.0% | 0.0% |
| `packages/puppeteer-core/src/bidi` | 25 | 3211.92 | 34.27% | 10.77% |
| `packages/puppeteer-core/src/api` | 22 | 3142.17 | 21.49% | 5.63% |
| `test/src/cdp` | 16 | 2029.93 | 16.42% | 0.0% |
| `packages/puppeteer-core/src/common` | 42 | 1610.33 | 11.94% | 6.09% |
| `packages/puppeteer-core/src/node` | 14 | 1240.92 | 26.76% | 0.7% |
| `packages/browsers/src` | 14 | 1204.42 | 11.75% | 4.59% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `packages/puppeteer-core/src/bidi/Target.ts` -> **100.0%** Exposure
- `.github/workflows/update-browser-pins.yml` -> **99.9972%** Exposure
- `.github/workflows/deflake.yml` -> **99.9938%** Exposure
- `.github/workflows/ci.yml` -> **99.9908%** Exposure
- `.github/workflows/daily.yml` -> **99.9888%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `packages/ng-schematics/src/schematics/ng-add/files/common/e2e/tests/utils.ts.template` -> **100.0%** Exposure
- `packages/ng-schematics/src/schematics/utils/packages.ts` -> **100.0%** Exposure
- `packages/puppeteer-core/src/common/CallbackRegistry.ts` -> **100.0%** Exposure
- `packages/puppeteer-core/src/common/CustomQueryHandler.ts` -> **100.0%** Exposure
- `packages/puppeteer-core/src/common/Debug.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `.github/workflows/ci.yml` -> **0** Orphaned Functions | **25** Duplicates
- `packages/puppeteer-core/src/cdp/NetworkManager.test.ts` -> **0** Orphaned Functions | **18** Duplicates
- `packages/puppeteer-core/src/common/util.ts` -> **17** Orphaned Functions | **0** Duplicates
- `packages/puppeteer-core/src/bidi/Target.ts` -> **0** Orphaned Functions | **11** Duplicates
- `packages/testserver/src/index.ts` -> **10** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `website/docusaurus.config.js` -> **35.1292%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `888` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `test/src/network.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.323)
- **Top Global Matches:** file_cluster_7: 7.323, file_cluster_12: 8.586, file_cluster_5: 9.068
- **Magnitude:** 5506.71 | **LOC:** 1096 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.233; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (49.2%), Guard Balance (formerly Safety Score) (48.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 68 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 585
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 390`, Calls & Signatures With Arguments `args: 147`, Function Declarations `func_start: 56`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 54`, State Mutation `state_mutation: 44`
* *Architecture:* File & Network I/O `io: 16`, Async & Concurrency `concurrency: 245`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 1`, Test Assertions `test: 224`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` mocha-utils.js, utils.js, expect, node:fs, node:http, node:path, HTTPRequest.js, HTTPResponse.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/src/locator.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.946)
- **Top Global Matches:** file_cluster_10: 4.946, file_cluster_2: 7.546, file_cluster_13: 7.974
- **Magnitude:** 5122.71 | **LOC:** 867 | **CtrlFlow:** 4.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.233; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (49.3%), Guard Balance (formerly Safety Score) (43.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (8.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 80 instances
* *Amplified Cascading Flux:* 20 instances
* *Async & Concurrency (weighted view):* 619
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 337`, Calls & Signatures With Arguments `args: 117`, Function Declarations `func_start: 40`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 29`
* *Architecture:* Async & Concurrency `concurrency: 219`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Documentation Blocks `doc: 1`, Test Assertions `test: 94`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` mocha-utils.js, utils.js, expect, puppeteer-core, locators.js, sinon
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/testserver/key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/src/keyboard.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.151)
- **Top Global Matches:** file_cluster_7: 7.151, file_cluster_14: 9.842, file_cluster_12: 10.329
- **Magnitude:** 1192.67 | **LOC:** 603 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.233; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (38.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (8.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 5
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 320`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 61`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`
* *Architecture:* Async & Concurrency `concurrency: 189`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 70`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` mocha-utils.js, utils.js, expect, node:os
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/src/page.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.822)
- **Top Global Matches:** file_cluster_12: 8.822, file_cluster_10: 9.52, file_cluster_7: 9.82
- **Magnitude:** 1136.5 | **LOC:** 2567 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 0.233; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (46.9%), Guard Balance (formerly Safety Score) (45.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (24.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `checkMetrics` **(I/O & Config Routines)** (Impact: 4.0)
  * `default` **(Callbacks & Closures)** (Impact: 3.6)
  * `onResponse` **(Callbacks & Closures)** (Impact: 3.1)
  * `onResponse` **(Callbacks & Closures)** (Impact: 3.1)
  * `task` **(Callbacks & Closures)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 39 instances
* *Amplified Cascading Flux:* 8 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 7
* *Async & Concurrency (weighted view):* 1041
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 1213`, Calls & Signatures With Arguments `args: 404`, Function Declarations `func_start: 152`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 69`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 18`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 39`, Async & Concurrency `concurrency: 846`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 1`, Test Assertions `test: 407`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` mocha-utils.js, utils.js, expect, node:assert, node:fs, node:http, node:path, puppeteer...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/src/cookies.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.772)
- **Top Global Matches:** file_cluster_12: 6.772, file_cluster_10: 6.854, file_cluster_7: 8.219
- **Magnitude:** 1088.75 | **LOC:** 883 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.233; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (46.7%), Complexity Load (formerly Cognitive Load) (44.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (8.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 22 instances
* *Async & Concurrency (weighted view):* 342
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 269`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 15`
* *Architecture:* File & Network I/O `io: 5`, Async & Concurrency `concurrency: 232`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`, Test Assertions `test: 94`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` mocha-utils.js, expect
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/src/input.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.66)
- **Top Global Matches:** file_cluster_7: 7.66, file_cluster_12: 7.935, file_cluster_10: 9.325
- **Magnitude:** 984.44 | **LOC:** 446 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.233; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (58.0%), Complexity Load (formerly Cognitive Load) (45.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Race Conditions:* 8 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 7
* *Async & Concurrency (weighted view):* 175
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 213`, Calls & Signatures With Arguments `args: 72`, Function Declarations `func_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 7`
* *Architecture:* Async & Concurrency `concurrency: 135`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 1`, Test Assertions `test: 53`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` mocha-utils.js, utils.js, expect, node:path, puppeteer
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/src/frame.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.403)
- **Top Global Matches:** file_cluster_7: 7.403, file_cluster_12: 8.588, file_cluster_5: 9.789
- **Magnitude:** 830.8 | **LOC:** 365 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.233; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (48.1%), Guard Balance (formerly Safety Score) (47.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 194
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 159`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 22`
* *Architecture:* Async & Concurrency `concurrency: 99`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 1`, Test Assertions `test: 75`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` mocha-utils.js, utils.js, expect, CDPSession.js, Frame.js, assert.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/puppeteer-core/src/api/ElementHandle.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.655)
- **Top Global Matches:** file_cluster_0: 6.655, file_cluster_12: 8.967, file_cluster_5: 9.269
- **Magnitude:** 821.7 | **LOC:** 1667 | **CtrlFlow:** 9.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **15**; blast radius 2.953; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (85.3%), Connectivity (formerly Api Exposure) (71.8%), Guard Balance (formerly Safety Score) (55.4%)
- **Documentation Coverage:** 11.3402% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bindIsolatedHandle` **(Compute Cores)** (Impact: 19.8)
    * *Intent:* /** * A given method will have it's `this` replaced with an isolated version of * `this` when decora...
  * `select` **(Compute Cores)** (Impact: 16.3)
    * *Intent:* * * @example * * ```ts * handle.select('blue'); // single selection * handle.select('red', 'green', ...
  * `clickableBox` **(Callbacks & Closures)** (Impact: 15.1)
  * `drag` **(Defensive Guards)** (Impact: 11.8)
    * *Intent:* /** * Drags an element over the given element or point. * * @returns DEPRECATED. When drag intercept...
  * `boxModel` **(I/O & Config Routines)** (Impact: 11.7)
    * *Intent:* /** * This method returns boxes of the element, * (example: `display: none`). * * @remarks * * Boxes...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 35 instances
* *Amplified Cascading Flux:* 33 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *Async & Concurrency (weighted view):* 399
* *State Mutation (weighted view):* 105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 91`, Structural Keywords (return/def/void/export) `structural_boundaries: 322`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 39`
* *Architecture:* Public / Exported Surface `api: 39`, Async & Concurrency `concurrency: 224`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 76`, Test Assertions `test: 5`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.953
  * `Betweenness (structural):` 0.001222 | `Closeness (structural):` 0.029638
  * `Imports (Out-Degree: 15):` Frame.js, GetQueryHandler.js, LazyArg.js, USKeyboardLayout.js, types.js, util.js, AsyncIterableUtil.js, assert.js...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `packages/puppeteer-core/src/bidi/Page.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.024)
- **Top Global Matches:** file_cluster_4: 8.024, file_cluster_15: 8.779, file_cluster_0: 8.96
- **Magnitude:** 771.64 | **LOC:** 1213 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **38**; blast radius 0.366; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Connectivity (formerly Api Exposure) (86.7%), Complexity Load (formerly Cognitive Load) (80.2%), Mutation Surface (formerly State Flux) (54.9%)
- **Documentation Coverage:** 90.0709% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setViewport` **(Defensive Guards)** (Impact: 34.9)
  * `emulateNetworkConditions` **(Defensive Guards)** (Impact: 34.5)
  * `_screenshot` **(Compute Cores)** (Impact: 26.8)
  * `setUserAgent` **(Defensive Guards)** (Impact: 26.5)
    * *Intent:* /** * @internal */
  * `setCookie` **(Compute Cores)** (Impact: 26.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 20 instances
* *Async & Concurrency (weighted view):* 208
* *State Mutation (weighted view):* 71
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 145`, Structural Keywords (return/def/void/export) `structural_boundaries: 292`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 82`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 31`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 58`, Async & Concurrency `concurrency: 148`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 11`, Test Assertions `test: 10`, Immutability (const/readonly/final) `immutability_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.366
  * `Betweenness (structural):` 0.000219 | `Closeness (structural):` 0.010064
  * `Imports (Out-Degree: 35):` rxjs.js, BluetoothEmulation.js, Browser.js, CDPSession.js, DeviceRequestPrompt.js, ElementHandle.js, Frame.js, HTTPResponse.js...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `packages/puppeteer-core/src/api/Page.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.833)
- **Top Global Matches:** file_cluster_0: 7.833, file_cluster_15: 9.605, file_cluster_10: 10.114
- **Magnitude:** 728.16 | **LOC:** 3291 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **26** in-repo importer(s); it depends on **37**; blast radius 2.215; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Connectivity (formerly Api Exposure) (89.0%), Guard Balance (formerly Safety Score) (52.3%), Mutation Surface (formerly State Flux) (46.2%)
- **Documentation Coverage:** 3.0151% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `screenshot` **(Compute Cores)** (Impact: 40.5)
  * `screencast` **(Compute Cores)** (Impact: 21.8)
    * *Intent:* * browser.close(); * ``` * * @param options - Configures screencast behavior. * * @experimental * * ...
  * `setDefaultScreenshotOptions` **(Defensive Guards)** (Impact: 11.8)
    * *Intent:* /** * @internal */
  * `on` **(Generic / Templated Code)** (Impact: 6.5)
    * *Intent:* /** * Listen to page events. * * @remarks * This method exists to define event typings and handle pr...
  * `off` **(Generic / Templated Code)** (Impact: 5.9)
    * *Intent:* /** * @internal */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 225
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 125`, Structural Keywords (return/def/void/export) `structural_boundaries: 361`, Calls & Signatures With Arguments `args: 147`, Function Declarations `func_start: 118`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 27`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 101`, Async & Concurrency `concurrency: 145`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 194`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.215
  * `Betweenness (structural):` 0.002442 | `Closeness (structural):` 0.030912
  * `Imports (Out-Degree: 35):` rxjs.js, HTTPRequest.js, HTTPResponse.js, Accessibility.js, Coverage.js, NetworkManager.js, Tracing.js, ConsoleMessage.js...
  * `Imported By (In-Degree: 26):` (Excluded from Brief to save tokens)

### `test/src/cdp/prerender.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.241)
- **Top Global Matches:** file_cluster_10: 5.241, file_cluster_2: 7.96, file_cluster_13: 8.171
- **Magnitude:** 723.81 | **LOC:** 182 | **CtrlFlow:** 7.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.233; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (45.8%), Guard Balance (formerly Safety Score) (36.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Async & Concurrency (weighted view):* 83
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Async & Concurrency `concurrency: 63`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 1`, Test Assertions `test: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` mocha-utils.js, utils.js, expect, node:fs
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/src/screenshot.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.75)
- **Top Global Matches:** file_cluster_10: 4.75, file_cluster_2: 6.321, file_cluster_13: 7.047
- **Magnitude:** 706.72 | **LOC:** 541 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.233; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (47.9%), Complexity Load (formerly Cognitive Load) (37.3%), Connectivity (formerly Api Exposure) (2.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 157
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 121`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 102`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 46`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` mocha-utils.js, utils.js, expect, node:assert
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/puppeteer-core/src/cdp/Page.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.687)
- **Top Global Matches:** file_cluster_12: 7.687, file_cluster_15: 7.993, file_cluster_0: 8.292
- **Magnitude:** 705.54 | **LOC:** 1370 | **CtrlFlow:** 8.3% | **Authorship Centralization:** 55.6%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **50**; blast radius 0.349; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (80.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (64.2%), Connectivity (formerly Api Exposure) (64.0%)
- **Documentation Coverage:** 89.5425% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onConsoleAPI` **(Stateful Encapsulated Methods)** (Impact: 17.7)
  * `_screenshot` **(Defensive Guards)** (Impact: 15.3)
  * `setUserAgent` **(Defensive Guards)** (Impact: 15.1)
  * `exposeFunction` **(Compute Cores)** (Impact: 13.9)
  * `_create` **(Defensive Guards)** (Impact: 11.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 253
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 352`, Calls & Signatures With Arguments `args: 119`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 25`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 52`, Async & Concurrency `concurrency: 188`, Imports & Includes `import: 51`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 8`, Test Assertions `test: 14`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.349
  * `Betweenness (structural):` 0.000465 | `Closeness (structural):` 0.0167
  * `Imports (Out-Degree: 48):` rxjs.js, BluetoothEmulation.js, Browser.js, BrowserContext.js, CDPSession.js, DeviceRequestPrompt.js, ElementHandle.js, Frame.js...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `test/src/browsercontext-cookies.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.722)
- **Top Global Matches:** file_cluster_10: 4.722, file_cluster_2: 6.508, file_cluster_13: 7.305
- **Magnitude:** 600.35 | **LOC:** 305 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.233; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (46.0%), Complexity Load (formerly Cognitive Load) (24.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (8.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Async & Concurrency (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 1`
* *Architecture:* File & Network I/O `io: 5`, Async & Concurrency `concurrency: 43`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` mocha-utils.js, expect, puppeteer-core
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/src/elementhandle.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.512)
- **Top Global Matches:** file_cluster_12: 8.512, file_cluster_7: 8.77, file_cluster_5: 9.69
- **Magnitude:** 593.36 | **LOC:** 1250 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.233; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (58.2%), Complexity Load (formerly Cognitive Load) (46.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `makeQuad` **(Parameter Forwarders)** (Impact: 2.7)
  * `queryOne` **(Parameter Forwarders)** (Impact: 1.9)
  * `queryAll` **(Parameter Forwarders)** (Impact: 1.9)
  * `queryAll` **(Parameter Forwarders)** (Impact: 1.9)
  * `queryOne` **(Type Conversions)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Race Conditions:* 35 instances
* *Amplified Cascading Flux:* 5 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 10
* *Async & Concurrency (weighted view):* 495
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 495`, Calls & Signatures With Arguments `args: 135`, Function Declarations `func_start: 61`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 52`, Process Exit, Eval & Shell Execution `high_risk_execution: 13`, State Mutation `state_mutation: 42`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Async & Concurrency `concurrency: 320`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 1`, Test Assertions `test: 155`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` mocha-utils.js, touch-event-utils.js, utils.js, expect, puppeteer, ElementHandle.js, disposable.js, sinon
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/src/requestinterception.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.597)
- **Top Global Matches:** file_cluster_12: 8.597, file_cluster_7: 9.13, file_cluster_5: 10.604
- **Magnitude:** 540.86 | **LOC:** 1156 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.233; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (49.2%), Complexity Load (formerly Cognitive Load) (47.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (6.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pathToFileURL` **(Parameter Forwarders)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 35 instances
* *Amplified Cascading Flux:* 16 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 456
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 510`, Calls & Signatures With Arguments `args: 155`, Function Declarations `func_start: 54`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 29`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 12`, Async & Concurrency `concurrency: 281`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 1`, Test Assertions `test: 164`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` mocha-utils.js, utils.js, expect, node:fs, node:path, HTTPRequest.js, ConsoleMessage.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/puppeteer-core/src/cdp/Input.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.178)
- **Top Global Matches:** file_cluster_0: 7.178, file_cluster_15: 7.66, file_cluster_16: 8.651
- **Magnitude:** 536.68 | **LOC:** 654 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 0.246; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (96.4%), Complexity Load (formerly Cognitive Load) (82.1%), Guard Balance (formerly Safety Score) (56.1%)
- **Documentation Coverage:** 93.617% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `keyDescriptionForString` **(Compute Cores)** (Impact: 22.4)
  * `getButtonFromPressedButtons` **(Compute Cores)** (Impact: 14.9)
    * *Intent:* /** * This should match * https://source.chromium.org/chromium/chromium/src/+/refs/heads/main:conten...
  * `click` **(Many-Argument Workhorses)** (Impact: 11.4)
  * `type` **(Compute Cores)** (Impact: 11.3)
  * `getFlag` **(Compute Cores)** (Impact: 10.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 36 instances
* *Amplified Cascading Flux:* 24 instances
* *Async & Concurrency (weighted view):* 269
* *State Mutation (weighted view):* 80
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 162`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 32`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 89`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 10`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.246
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.013778
  * `Imports (Out-Degree: 6):` CDPSession.js, ElementHandle.js, Input.js, Errors.js, USKeyboardLayout.js, assert.js, devtools-protocol
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `test/src/navigation.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.064)
- **Top Global Matches:** file_cluster_12: 9.064, file_cluster_7: 9.068, file_cluster_5: 10.707
- **Magnitude:** 505.6 | **LOC:** 1033 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.233; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (47.6%), Guard Balance (formerly Safety Score) (46.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (10.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `warningHandler` **(Callbacks & Closures)** (Impact: 1.6)
  * `warningHandler` **(Callbacks & Closures)** (Impact: 1.6)
  * `warningHandler` **(Callbacks & Closures)** (Impact: 1.6)
  * `getResponse` **(Parameter Forwarders)** (Impact: 1.6)
  * `pushState` **(State Mutators)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 38 instances
* *Amplified Cascading Flux:* 10 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 428
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 352`, Calls & Signatures With Arguments `args: 147`, Function Declarations `func_start: 64`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 42`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 29`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Async & Concurrency `concurrency: 238`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 1`, Test Assertions `test: 171`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` mocha-utils.js, utils.js, expect, node:http, puppeteer, HTTPRequest.js, HTTPResponse.js, Deferred.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/src/accessibility.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.641)
- **Top Global Matches:** file_cluster_2: 2.641, file_cluster_17: 4.703, file_cluster_10: 5.169
- **Magnitude:** 500.81 | **LOC:** 1014 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.233; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (49.3%), Concurrency Surface (formerly Concurrency) (37.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (8.3%), Complexity Load (formerly Cognitive Load) (3.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 32`
* *Risk/State:* State Mutation `state_mutation: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 18`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Test Assertions `test: 9`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` mocha-utils.js, utils.js, expect, node:assert, Accessibility.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/src/requestinterception-experimental.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.773)
- **Top Global Matches:** file_cluster_7: 8.773, file_cluster_12: 9.026, file_cluster_5: 10.531
- **Magnitude:** 482.5 | **LOC:** 1069 | **CtrlFlow:** 4.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.233; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (57.5%), Complexity Load (formerly Cognitive Load) (46.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pathToFileURL` **(Parameter Forwarders)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 31 instances
* *Amplified Cascading Flux:* 17 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 395
* *State Mutation (weighted view):* 65
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 469`, Calls & Signatures With Arguments `args: 142`, Function Declarations `func_start: 48`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 52`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 31`
* *Architecture:* File & Network I/O `io: 11`, Async & Concurrency `concurrency: 240`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 1`, Test Assertions `test: 149`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` mocha-utils.js, utils.js, expect, node:fs, node:path, HTTPRequest.js, ConsoleMessage.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/src/console.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.052)
- **Top Global Matches:** file_cluster_5: 8.052, file_cluster_7: 8.303, file_cluster_12: 8.57
- **Magnitude:** 473.06 | **LOC:** 330 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.233; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (46.8%), Complexity Load (formerly Cognitive Load) (44.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (38.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Async & Concurrency (weighted view):* 129
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 3`
* *Architecture:* File & Network I/O `io: 1`, Async & Concurrency `concurrency: 89`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 64`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` mocha-utils.js, utils.js, expect, ConsoleMessage.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/src/mocha-utils.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.181)
- **Top Global Matches:** file_cluster_12: 7.181, file_cluster_5: 8.761, file_cluster_10: 9.641
- **Magnitude:** 458.58 | **LOC:** 638 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **67** in-repo importer(s); it depends on **18**; blast radius 9.564; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Connectivity (formerly Api Exposure) (77.3%), Guard Balance (formerly Safety Score) (55.7%), Complexity Load (formerly Cognitive Load) (45.4%)
- **Documentation Coverage:** 96.1538% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `afterAll` **(Defensive Guards)** (Impact: 18.0)
  * `getTestState` **(Defensive Guards)** (Impact: 17.3)
  * `setupTestBrowserHooks` **(I/O & Config Routines)** (Impact: 11.6)
  * `setupSeparateTestBrowserHooks` **(Generic / Templated Code)** (Impact: 11.4)
  * `shortWaitForArrayToHaveAtLeastNElements` **(Many-Argument Workhorses)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 34 instances
* *Amplified Cascading Flux:* 28 instances
* *Async & Concurrency (weighted view):* 226
* *State Mutation (weighted view):* 95
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 150`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 39`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 56`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 4`, Test Assertions `test: 7`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.564
  * `Betweenness (structural):` 5.6e-05 | `Closeness (structural):` 0.03345
  * `Imports (Out-Degree: 3):` utils.js, testserver, expect, mocha, node:fs, node:path, Browser.js, BrowserContext.js...
  * `Imported By (In-Degree: 67):` (Excluded from Brief to save tokens)

### `test/src/launcher.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.822)
- **Top Global Matches:** file_cluster_10: 7.822, file_cluster_12: 8.538, file_cluster_7: 10.16
- **Magnitude:** 449.14 | **LOC:** 1004 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.233; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (46.2%), Guard Balance (formerly Safety Score) (38.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (8.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `warningHandler` **(Callbacks & Closures)** (Impact: 1.6)
  * `targetFilter` **(Callbacks & Closures)** (Impact: 1.6)
  * `targetFilter` **(Callbacks & Closures)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 26 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 386
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 350`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 45`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 22`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 20`, Async & Concurrency `concurrency: 256`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 87`, Documentation Blocks `doc: 1`, Test Assertions `test: 134`, Resource Cleanup (close/free/dispose) `cleanup: 46`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.233
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` mocha-utils.js, utils.js, expect, node:assert, node:fs, promises, node:os, node:path...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `packages/puppeteer-core/src/common/PDFOptions.ts` (TYPESCRIPT) | Magnitude: 25.16 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), Documentation Blocks (doc: 27), Branches & Conditionals (branch: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 15)
- `packages/puppeteer-core/src/util/Mutex.ts` (TYPESCRIPT) | Magnitude: 29.86 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Locks & Synchronization (sync_locks: 11), Branches & Conditionals (branch: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `packages/testserver/src/index.ts` (TYPESCRIPT) | Magnitude: 248.2 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 274), Structural Keywords (return/def/void/export) (structural_boundaries: 94), Calls & Signatures With Arguments (args: 39), Variable Declarations (core_var_decl: 34)
- `test/assets/input/keyboard.html` (HTML) | Magnitude: 21.84 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7)
- `test/src/queryhandler.spec.ts` (TYPESCRIPT) | Magnitude: 371.34 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 604), Structural Keywords (return/def/void/export) (structural_boundaries: 374), Async & Concurrency (concurrency: 231), Test Assertions (test: 131)
- `packages/puppeteer-core/src/node/NodeWebSocketTransport.ts` (TYPESCRIPT) | Magnitude: 19.28 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Calls & Signatures With Arguments (args: 11), Branches & Conditionals (branch: 5)
- `packages/puppeteer-core/src/api/HTTPResponse.test.ts` (TYPESCRIPT) | Magnitude: 32.24 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Calls & Signatures With Arguments (args: 6), Test Assertions (test: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `packages/puppeteer-core/src/api/BluetoothEmulation.ts` (TYPESCRIPT) | Magnitude: 16.56 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 11), Documentation Blocks (doc: 10), Public / Exported Surface (api: 7)
- `packages/puppeteer-core/src/bidi/core/Navigation.ts` (TYPESCRIPT) | Magnitude: 39.4 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Calls & Signatures With Arguments (args: 16), Event Channels (emit/subscribe/poll) (events: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `test/src/navigation.spec.ts` (TYPESCRIPT) | Magnitude: 505.6 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 877), Structural Keywords (return/def/void/export) (structural_boundaries: 352), Async & Concurrency (concurrency: 238), Test Assertions (test: 171)
- `test/src/emulation.spec.ts` (TYPESCRIPT) | Magnitude: 230.1 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 578), Structural Keywords (return/def/void/export) (structural_boundaries: 325), Async & Concurrency (concurrency: 195), Test Assertions (test: 110)
- `test/src/evaluation.spec.ts` (TYPESCRIPT) | Magnitude: 249.5 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 575), Structural Keywords (return/def/void/export) (structural_boundaries: 332), Async & Concurrency (concurrency: 204), Calls & Signatures With Arguments (args: 132)
- `test/src/mouse.spec.ts` (TYPESCRIPT) | Magnitude: 158.14 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 433), Structural Keywords (return/def/void/export) (structural_boundaries: 197), Async & Concurrency (concurrency: 115), Calls & Signatures With Arguments (args: 46)
- `test/src/headful.spec.ts` (TYPESCRIPT) | Magnitude: 88.18 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Async & Concurrency (concurrency: 21), Calls & Signatures With Arguments (args: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `test/assets/pdf.html` (HTML) | Magnitude: 16.34 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 3), snake_case Names (design_snake_case: 3)
- `tools/mocha-runner/src/reporter.cts` (TYPESCRIPT) | Magnitude: 0.01 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 4), Documentation Blocks (doc: 2), Branches & Conditionals (branch: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `packages/puppeteer-core/src/bidi/Input.ts` (TYPESCRIPT) | Magnitude: 421.34 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 640), Structural Keywords (return/def/void/export) (structural_boundaries: 224), Branches & Conditionals (branch: 139), Async & Concurrency (concurrency: 45)
- `packages/puppeteer-core/src/common/BrowserConnector.ts` (TYPESCRIPT) | Magnitude: 75.88 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 131), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Async & Concurrency (concurrency: 25), Variable Declarations (core_var_decl: 20)
- `test/assets/input/mouse-helper.js` (JAVASCRIPT) | Magnitude: 1.44 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), State Mutation (state_mutation: 8), Global State (globals: 7), Calls & Signatures With Arguments (args: 5)
- `packages/puppeteer-core/src/cdp/BrowserConnector.ts` (TYPESCRIPT) | Magnitude: 11.44 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 7), Imports & Includes (import: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/puppeteer-core/src/util/util.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7), Documentation Blocks (doc: 1)
- `packages/puppeteer-core/src/revisions.ts` (TYPESCRIPT) | Magnitude: 13.6 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3), Documentation Blocks (doc: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Defensive Checks (assert/try/guards) (safety: 1)
- `packages/puppeteer-core/src/node/node.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 7), Imports & Includes (import: 7), Documentation Blocks (doc: 1)
- `packages/puppeteer-core/src/common/common.ts` (TYPESCRIPT) | Magnitude: 52.74 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 45), Public / Exported Surface (api: 37), Imports & Includes (import: 37), Documentation Blocks (doc: 1)
- `packages/puppeteer-core/src/cdp/cdp.ts` (TYPESCRIPT) | Magnitude: 52.74 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 37), Public / Exported Surface (api: 37), Imports & Includes (import: 37), Documentation Blocks (doc: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `packages/browsers/src/main.ts` (TYPESCRIPT) | Magnitude: 28.04 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Public / Exported Surface (api: 12), Imports & Includes (import: 12)
- `test/assets/detect-touch.html` (HTML) | Magnitude: 29.24 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Function Declarations (func_start: 2), Variable Declarations (core_var_decl: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `packages/puppeteer-core/src/node/ChromeLauncher.ts` (TYPESCRIPT) | Magnitude: 163.3 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 256), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Branches & Conditionals (branch: 34), Variable Declarations (core_var_decl: 28)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `packages/puppeteer-core/src/injected/CustomQuerySelector.ts` (TYPESCRIPT) | Magnitude: 53.54 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 8)
- `packages/puppeteer-core/src/bidi/core/Realm.ts` (TYPESCRIPT) | Magnitude: 125.72 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 254), Structural Keywords (return/def/void/export) (structural_boundaries: 90), Calls & Signatures With Arguments (args: 40), Event Channels (emit/subscribe/poll) (events: 30)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `test/src/target.spec.ts` (TYPESCRIPT) | Magnitude: 170.2 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 347), Structural Keywords (return/def/void/export) (structural_boundaries: 193), Async & Concurrency (concurrency: 111), Calls & Signatures With Arguments (args: 61)
- `packages/puppeteer-core/src/util/encoding.ts` (TYPESCRIPT) | Magnitude: 37.86 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 7)
- `test/src/cdp/interventionHeaders.spec.ts` (TYPESCRIPT) | Magnitude: 50.09 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Calls & Signatures With Arguments (args: 5), Closures & Lambdas (closures: 5)
- `test/src/queryselector.spec.ts` (TYPESCRIPT) | Magnitude: 177.36 | Delta: **0.173** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 516), Structural Keywords (return/def/void/export) (structural_boundaries: 262), Async & Concurrency (concurrency: 165), Test Assertions (test: 87)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `tools/compare-trials.ts` (TYPESCRIPT) | Magnitude: 0.02 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Branches & Conditionals (branch: 10), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 4)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `packages/puppeteer-core/Herebyfile.mjs` -> Churn: **68.59%** | Cog Load: 89.3373% | Debt: 0.0%
- `packages/puppeteer-core/src/cdp/Page.ts` -> Churn: **64.25%** | Cog Load: 80.3287% | Debt: 8.5289%
- `.github/workflows/ci.yml` -> Churn: **60.22%** | Cog Load: 8.9011% | Debt: 99.9908%
- `.github/workflows/daily.yml` -> Churn: **50.48%** | Cog Load: 6.5401% | Debt: 99.9888%
- `.github/workflows/deflake.yml` -> Churn: **50.48%** | Cog Load: 5.6678% | Debt: 99.9938%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `test/src/locator.spec.ts` -> **Alex Rudenko** (100.0% isolated ownership) | Magnitude: 5122.71
- `test/src/keyboard.spec.ts` -> **Alex Rudenko** (100.0% isolated ownership) | Magnitude: 1192.67
- `test/src/cookies.spec.ts` -> **Alex Rudenko** (100.0% isolated ownership) | Magnitude: 1088.75
- `test/src/browsercontext-cookies.spec.ts` -> **Alex Rudenko** (100.0% isolated ownership) | Magnitude: 600.35
- `test/src/requestinterception.spec.ts` -> **Alex Rudenko** (100.0% isolated ownership) | Magnitude: 540.86

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packages/puppeteer-core/src/bidi/Frame.ts` -> **Severity: 0.157** (Bridge: 0.0019 * Flux: 82.7829%)
- `packages/puppeteer-core/src/bidi/CDPSession.ts` -> **Severity: 0.127** (Bridge: 0.0017 * Flux: 74.448%)
- `packages/puppeteer-core/src/api/Page.ts` -> **Severity: 0.113** (Bridge: 0.0024 * Flux: 46.1815%)
- `packages/puppeteer-core/src/bidi/core/Realm.ts` -> **Severity: 0.108** (Bridge: 0.0016 * Flux: 65.5539%)
- `packages/puppeteer-core/src/api/ElementHandle.ts` -> **Severity: 0.104** (Bridge: 0.0012 * Flux: 85.331%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/puppeteer-core/src/common/Errors.ts` -> **Severity: 2.355** (Embedded: 0.0467 * Error Risk: 50.4286%)
- `packages/puppeteer-core/src/util/decorators.ts` -> **Severity: 2.308** (Embedded: 0.0288 * Error Risk: 80.0%)
- `packages/puppeteer-core/src/util/Deferred.ts` -> **Severity: 2.164** (Embedded: 0.0427 * Error Risk: 50.6306%)
- `packages/puppeteer-core/src/util/disposable.ts` -> **Severity: 2.002** (Embedded: 0.0351 * Error Risk: 56.9686%)
- `packages/puppeteer-core/src/common/EventEmitter.ts` -> **Severity: 1.992** (Embedded: 0.0365 * Error Risk: 54.6149%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `test/src/mocha-utils.ts` -> **Severity: 919.615** (Blast Radius: 9.564 * Doc Risk: 96.1538%)
- `test/src/utils.ts` -> **Severity: 633.0** (Blast Radius: 6.33 * Doc Risk: 100.0%)
- `packages/puppeteer-core/src/util/Deferred.ts` -> **Severity: 622.614** (Blast Radius: 7.184 * Doc Risk: 86.6667%)
- `packages/testserver/src/index.ts` -> **Severity: 382.5** (Blast Radius: 3.825 * Doc Risk: 100.0%)
- `test/src/golden-utils.ts` -> **Severity: 292.6** (Blast Radius: 2.926 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 162 literal sites + 2 sites through wrappers = 164
- **`panics_and_aborts`:** 450 literal sites + 6 sites through wrappers = 456

- `getJSON` (function, panics_and_aborts, primitive): 4 call sites in 2 files -- `packages/browsers/src/httpUtil.ts`
- `prettyPrintJSON` (function, debug_prints, primitive): 2 call sites in 1 files -- `tools/mocha-runner/src/utils.ts`
- `ScreenRecorder` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `packages/puppeteer-core/src/environment.ts`
- `a` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `test/src/stacktrace.spec.ts`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 9931 call pairs -- scoped 26.2%, unique 0.0%, ambiguous 28.4%, external 45.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 9048 | 27.7% | 0.0% | 29.0% | 43.2% |
| javascript | 729 | 9.6% | 0.0% | 26.7% | 63.6% |
| html | 151 | 12.6% | 0.0% | 0.0% | 87.4% |
| shell | 3 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 306 source files by call graph, 0 headers by include count, 1698 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `tools/mocha-runner/src/interface.cts` | 99 | 0 | 0 |
| `packages/puppeteer-core/src/common/WaitTask.ts` | 54 | 87 | 62 |
| `packages/puppeteer-core/src/api/locators/locators.ts` | 45 (+5 possible) | 42 | 88 |
| `packages/puppeteer-core/src/common/EventEmitter.ts` | 43 (+11 possible) | 49 | 23 |
| `packages/puppeteer-core/src/util/assert.ts` | 32 | 76 | 34 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| expect | 93 | 93 | 0 |
| devtools-protocol | 46 | 47 | 0 |
| webdriver-bidi-protocol | 26 | 26 | 0 |
| sinon | 15 | 15 | 0 |
| @puppeteer/browsers | 12 | 12 | 0 |
| @angular-devkit/schematics | 7 | 8 | 0 |
| tsd | 6 | 6 | 0 |
| @typescript-eslint/utils | 5 | 5 | 0 |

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
