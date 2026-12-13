# ARCHITECTURAL_BRIEF: cypress
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/cypress-io/cypress.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 6106 analyzed artifact(s), 426086 LOC.
- **Load-bearing artifact:** `system-tests/lib/system-tests.ts` -- 143 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `CONTRIBUTING.md` -- pulls in 64 dependencies, the widest assembly point in the scan.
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
| Total Artifacts | 6964 |
| Analyzed Artifacts (Scanned) | 6106 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 858 |
| Total LOC | 426086 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 87.7% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.8509 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1708 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 5.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 8.7874 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 549 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 2393 | 251757 | 39.2% |
| JAVASCRIPT | 1819 | 111173 | 29.8% |
| HTML | 663 | 37959 | 10.9% |
| JSON | 333 | 15128 | 5.5% |
| MARKDOWN | 288 | 0 | 4.7% |
| XML | 245 | 18 | 4.0% |
| PLAINTEXT | 218 | 5 | 3.6% |
| CSS | 108 | 4897 | 1.8% |
| YAML | 25 | 4852 | 0.4% |
| SHELL | 10 | 286 | 0.2% |
| CSV | 4 | 11 | 0.1% |

## 4.1 SOURCE ENCODINGS
> 4 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 6097 |
| unknown | unknown | 5 |
| cp1252 | cp1252-fallback | 3 |
| latin-1 | latin-1-fallback | 1 |

> 2 guessed file(s) read as double-byte text that decodes strictly as euc_jp / gbk / big5 / euc_kr: if that is the estate's code page, rescan with `--source-encoding euc_jp` (or the right one of those). E.g. `system-tests/projects/e2e/static/charsets/euc-kr.html`, `system-tests/projects/e2e/static/charsets/gb2312.html`.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 46%, Declarative / Non-Code 23%, Callbacks & Closures Files 13%, Large Core Modules (3) 4%, Large Core Modules (2) 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 5589 | 91.5% |
| Unknown | 5 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 501 | 8.2% |
| Static: Minified & Vendor Opaque Mass | 11 | 0.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 858*

**Composition by Extension & Reason:**
- `.ansi`: 156x Excluded (Unsupported Extension: '.ansi')
- `.lock`: 121x Excluded (Unsupported Extension: '.lock')
- `no_extension`: 112x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Unsupported Format (.undeterminable)
- `.png`: 80x Excluded (Explicitly Denied Extension: '.png')
- `.json`: 33x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 9x Excluded (ignored directory: .vscode), 4x Excluded (ignored directory: node_modules)
- `.vue`: 40x Excluded (ignored directory: debug), 3x Excluded (Saturation: Line 9 exceeds 500 chars), 1x Excluded (Saturation: Line 25 exceeds 500 chars)
- `.ts`: 20x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 6x Excluded (ignored directory: debug), 3x Unsupported Format (.undeterminable)
- `.js`: 15x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Excluded (ignored directory: node_modules), 2x Zero-Density Threshold (LOC: 51, Signals: 0)
- `.patch`: 30x Excluded (Unsupported Extension: '.patch')
- `.coffee`: 25x Excluded (Unsupported Extension: '.coffee')
- `.snap`: 24x Excluded (Unsupported Extension: '.snap')
- `.tsx`: 20x Excluded (ignored directory: debug)
- `.md`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (ignored directory: docs), 2x Excluded (Machine-Generated Source Code Signature: 46 LOC)
- `.template`: 12x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ico`: 12x Excluded (Explicitly Denied Extension: '.ico')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 9.0 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 84.6 | 23.0 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 4.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.6 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 11.5 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 16.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 15.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 99.8 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 5.2 | 0.4 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 70.2 | 1.3 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 36.6 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1436 | 444 | 0 | `cli/types/cypress.d.ts` |
| cleanup | 348 | 168 | 0 | `packages/server/lib/browsers/browser-cri-client.ts` |
| guards | 6521 | 1024 | 2 | `system-tests/test/record_spec.js` |
| danger | 5507 | 1341 | 2 | `cli/types/cypress.d.ts` |
| concurrency | 15343 | 1283 | 5 | `cli/types/cypress.d.ts` |
| connectivity | 8315 | 2508 | 3 | `packages/driver/cypress/fixtures/dom.html` |
| io | 6287 | 606 | 0 | `system-tests/projects/e2e/elements.html` |
| crypto | 34 | 32 | 0 | `scripts/binary/binary-sources.js` |
| ipc | 72 | 35 | 0 | `packages/extension/test/integration/v3/content.spec.ts` |
| time | 322 | 135 | 0 | `packages/driver/cypress/e2e/commands/net_stubbing.cy.ts` |
| serialization | 477 | 264 | 0 | `packages/driver/cypress/e2e/commands/net_stubbing.cy.ts` |
| regex | 2123 | 549 | 0 | `system-tests/test/record_spec.js` |
| events | 6541 | 758 | 1 | `packages/driver/cypress/e2e/commands/actions/click.cy.ts` |
| tests | 46297 | 1924 | 13 | `packages/driver/cypress/e2e/commands/assertions.cy.js` |
| docs | 2976 | 793 | 1 | `cli/types/cypress.d.ts` |
| debt | 5232 | 978 | 1 | `packages/server/test/unit/browsers/electron_spec.js` |
| mutation | 55462 | 3652 | 24 | `system-tests/projects/e2e/elements.html` |
| dead_code | 771 | 316 | 0 | `packages/errors/test/visualSnapshotErrors.spec.ts` |
| credential | 116 | 32 | 0 | `packages/app/cypress/fixtures/debug-Passing/gql-Debug.json` |
| threat | 48 | 19 | 0 | `system-tests/test/issue_8280_spec.js` |
| ml_ai | 208 | 56 | 0 | `packages/server/test/support/fixtures/server/err_response.html` |
| ui | 4729 | 892 | 2 | `system-tests/projects/e2e/elements.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `system-tests/projects/e2e/elements.html` (Hits: 3500)
- `system-tests/project-fixtures/runner-specs/cypress/fixtures/commandsActions.html` (Hits: 111)
- `tooling/v8-snapshot/test/unit/doctor.spec.ts` (Hits: 64)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **system-tests.ts** (`system-tests/lib/system-tests.ts`) — 143 inbound connections
2. **index.d.ts** (`cli/types/index.d.ts`) — 124 inbound connections
3. **spec_helper.js** (`packages/server/test/spec_helper.js`) — 106 inbound connections
4. **fixtures.ts** (`system-tests/lib/fixtures.ts`) — 82 inbound connections
5. **index.ts** (`packages/data-context/src/index.ts`) — 80 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **CONTRIBUTING.md** (`CONTRIBUTING.md`) — 64 outbound dependencies
2. **server-base.ts** (`packages/server/lib/server-base.ts`) — 48 outbound dependencies
3. **cypress_spec.js** (`packages/server/test/integration/cypress_spec.js`) — 46 outbound dependencies
4. **cypress.ts** (`packages/driver/src/cypress.ts`) — 45 outbound dependencies
5. **node_builtins.cy.js** (`system-tests/projects/node-builtins/cypress/e2e/node_builtins.cy.js`) — 36 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `addAll` **(Many-Argument Workhorses)** (@ `cli/types/cypress.d.ts`) -> Impact: **356.0** | LOC: 1785
  * *Intent:* /** * Add one or more custom commands that validate their prevSubject * @see https://on.cypress.io/api/commands#Validations */
- `create` **(Many-Argument Workhorses)** (@ `packages/driver/src/cypress/runner.ts`) -> Impact: **280.4** | LOC: 855
- `startListening` **(Many-Argument Workhorses)** (@ `packages/server/lib/socket-base.ts`) -> Impact: **258.0** | LOC: 603
- `create` **(Many-Argument Workhorses)** (@ `packages/driver/src/cy/mouse.ts`) -> Impact: **217.7** | LOC: 686
- `type` **(Many-Argument Workhorses)** (@ `packages/driver/src/cy/commands/actions/type.ts`) -> Impact: **206.8** | LOC: 575
- `action` **(Many-Argument Workhorses)** (@ `packages/driver/src/cypress.ts`) -> Impact: **174.2** | LOC: 366
- `create` **(Compute Cores)** (@ `packages/driver/src/cy/chai/inspect.ts`) -> Impact: **159.0** | LOC: 437
  * *Intent:* // let config = require('../config')
- `origin` **(Many-Argument Workhorses)** (@ `cli/types/cypress.d.ts`) -> Impact: **153.7** | LOC: 753
  * *Intent:* /** * Enables running Cypress commands in a secondary origin. * @see https://on.cypress.io/origin * @example * cy.origin('example.com', () => { * cy.g...
- `visit` **(Many-Argument Workhorses)** (@ `packages/driver/src/cy/commands/navigation.ts`) -> Impact: **139.0** | LOC: 425
- `normalize` **(Many-Argument Workhorses)** (@ `packages/driver/src/cypress/runner.ts`) -> Impact: **137.0** | LOC: 210

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `packages/driver/src/cypress` | 35 | 6555.4 | 36.16% | 6.61% |
| `npm/webpack-preprocessor` | 12 | 5249.88 | 4.27% | 1.4% |
| `__monolith__` | 22 | 5230.44 | 0.19% | 0.0% |
| `packages/frontend-shared/src/components` | 56 | 5218.64 | 5.05% | 4.03% |
| `cli` | 13 | 5157.04 | 1.31% | 0.0% |
| `cli/test/lib` | 6 | 5132.82 | 18.55% | 0.0% |
| `npm/vue` | 12 | 5110.08 | 1.28% | 0.0% |
| `npm/svelte` | 9 | 5050.62 | 0.57% | 0.0% |
| `packages/data-context/test/unit/sources` | 13 | 4676.74 | 37.79% | 0.0% |
| `packages/server/lib` | 36 | 4397.24 | 39.3% | 8.92% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `packages/frontend-shared/cypress/fixtures/dummy-protocol.js` -> **100.0%** Exposure
- `system-tests/lib/support/helpers/electron_stub.js` -> **100.0%** Exposure
- `packages/app/src/components/SpecPatterns.cy.tsx` -> **100.0%** Exposure
- `packages/app/src/runner/SpecRunnerHeaderOpenMode.cy.tsx` -> **100.0%** Exposure
- `packages/app/src/settings/device/ExternalEditorSettings.cy.tsx` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `npm/react/cypress/component/advanced/tutorial/tic-tac-toe.jsx` -> **100.0%** Exposure
- `npm/react/cypress/component/basic/react-tutorial/game.jsx` -> **100.0%** Exposure
- `packages/driver/cypress/e2e/util/limited_map.cy.js` -> **100.0%** Exposure
- `packages/extension/test/helpers/background.js` -> **100.0%** Exposure
- `packages/server/lib/reporter.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `packages/errors/test/visualSnapshotErrors.spec.ts` -> **133** Orphaned Functions | **0** Duplicates
- `packages/proxy/test/unit/http/response-middleware.spec.ts` -> **4** Orphaned Functions | **96** Duplicates
- `packages/proxy/test/unit/http/request-middleware.spec.ts` -> **1** Orphaned Functions | **49** Duplicates
- `packages/telemetry/test/span-exporters/cloud-span-exporter.spec.ts` -> **0** Orphaned Functions | **40** Duplicates
- `packages/app/src/runner/SpecRunnerHeaderOpenMode.cy.tsx` -> **0** Orphaned Functions | **30** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `packages/https-proxy/test/unit/ca.spec.ts` -> **99.9999%** Exposure
- `packages/https-proxy/test/integration/proxy.spec.ts` -> **94.1605%** Exposure
- `packages/server/test/unit/cache_spec.ts` -> **85.9083%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `15` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `6331` packages imported that bypass the dependency whitelist.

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.099
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cli/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.099
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `npm/svelte/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.099
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `npm/vue/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.099
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `npm/webpack-preprocessor/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.099
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cli/test/lib/util.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.39)
- **Top Global Matches:** file_cluster_10: 4.39, file_cluster_2: 7.441, file_cluster_13: 7.842
- **Magnitude:** 3607.53 | **LOC:** 723 | **CtrlFlow:** 5.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.099; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.5%), Guard Balance (formerly Safety Score) (35.3%), Complexity Load (formerly Cognitive Load) (8.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 179`, Calls & Signatures With Arguments `args: 110`, Function Declarations `func_start: 20`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Async & Concurrency `concurrency: 52`, Imports & Includes `import: 19`
* *Defense:* Test Assertions `test: 176`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.099
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` logger, util, assert, hasha, os, systeminformation, tty, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/server/test/unit/browsers/memory/memory_spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.546)
- **Top Global Matches:** file_cluster_10: 5.546, file_cluster_2: 6.471, file_cluster_17: 7.453
- **Magnitude:** 3057.2 | **LOC:** 731 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.099; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (45.6%), Complexity Load (formerly Cognitive Load) (29.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 80
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 20`
* *Risk/State:* State Mutation `state_mutation: 5`, TODO / Stub Markers `planned_debt: 93`
* *Architecture:* Async & Concurrency `concurrency: 60`, Imports & Includes `import: 11`
* *Defense:* Test Assertions `test: 61`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.099
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` automation, browsers, memory, cgroup-v1, default, spec_helper, fs-extra, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/data-context/test/unit/sources/VersionsDataSource.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.159)
- **Top Global Matches:** file_cluster_10: 5.159, file_cluster_2: 6.649, file_cluster_12: 6.998
- **Magnitude:** 2536.22 | **LOC:** 334 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.099; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (92.5%), Guard Balance (formerly Safety Score) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 73
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 13`
* *Architecture:* Async & Concurrency `concurrency: 28`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.099
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` src, sources, helper, globals, root, types, cross-fetch, os
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cli/test/lib/tasks/state.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.115)
- **Top Global Matches:** file_cluster_10: 5.115, file_cluster_2: 7.872, file_cluster_13: 8.279
- **Magnitude:** 2140.7 | **LOC:** 459 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.099; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (85.0%), Guard Balance (formerly Safety Score) (40.2%), Complexity Load (formerly Cognitive Load) (18.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (8.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 59
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 1`
* *Architecture:* File & Network I/O `io: 14`, Async & Concurrency `concurrency: 49`, Imports & Includes `import: 13`
* *Defense:* Test Assertions `test: 78`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.099
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` logger, state, util, debug, fs-extra, os, path, process...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/driver/src/cypress/runner.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.048)
- **Top Global Matches:** file_cluster_4: 8.048, file_cluster_12: 9.514, file_cluster_10: 11.072
- **Magnitude:** 1730.72 | **LOC:** 2103 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 0.652; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.7%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create` **(Many-Argument Workhorses)** (Impact: 280.4)
  * `normalize` **(Many-Argument Workhorses)** (Impact: 137.0)
  * `overrideRunnerHook` **(Many-Argument Workhorses)** (Impact: 125.8)
  * `_runnerListeners` **(Many-Argument Workhorses)** (Impact: 86.1)
  * `onRunnableRun` **(Many-Argument Workhorses)** (Impact: 57.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 143 instances
* *Async & Concurrency (weighted view):* 14
* *State Mutation (weighted view):* 464
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 205`, Structural Keywords (return/def/void/export) `structural_boundaries: 342`, Calls & Signatures With Arguments `args: 151`, Function Declarations `func_start: 100`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 178`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 7`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.652
  * `Betweenness (structural):` 0.000775 | `Closeness (structural):` 0.012472
  * `Imports (Out-Degree: 6):` testConfigOverrides, error_utils, log, mocha, stack_utils, utils, types, bluebird...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/app/src/specs/RunStatusDots.vue` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 4.488)
- **Top Global Matches:** file_cluster_13: 4.488, file_cluster_10: 4.571, file_cluster_2: 5.051
- **Magnitude:** 1440.73 | **LOC:** 240 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.127; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (46.1%), Complexity Load (formerly Cognitive Load) (5.6%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Test Assertions `test: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.127
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000163
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/frontend-shared/src/components/Alert.vue` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.341)
- **Top Global Matches:** file_cluster_13: 5.341, file_cluster_10: 5.88, file_cluster_2: 6.475
- **Magnitude:** 1137.02 | **LOC:** 201 | **CtrlFlow:** 12.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.142; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (49.4%), Guard Balance (formerly Safety Score) (48.5%), Complexity Load (formerly Cognitive Load) (7.3%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.142
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000163
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/launcher/test/unit/windows.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.145)
- **Top Global Matches:** file_cluster_10: 6.145, file_cluster_12: 6.974, file_cluster_2: 8.133
- **Magnitude:** 1062.88 | **LOC:** 526 | **CtrlFlow:** 2.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.099; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (44.6%), Complexity Load (formerly Cognitive Load) (27.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 87
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 16`
* *Architecture:* File & Network I/O `io: 1`, Async & Concurrency `concurrency: 32`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 80`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.099
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` detect, known-browsers, windows, fixtures, types, fs-extra, lodash, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `npm/vite-dev-server/test/getVite.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.487)
- **Top Global Matches:** file_cluster_10: 4.487, file_cluster_2: 7.047, file_cluster_13: 7.63
- **Magnitude:** 967.77 | **LOC:** 267 | **CtrlFlow:** 5.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.099; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.3%), Guard Balance (formerly Safety Score) (45.3%), Complexity Load (formerly Cognitive Load) (8.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* Async & Concurrency `concurrency: 22`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.099
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` getVite, module, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cli/test/lib/cypress.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.6)
- **Top Global Matches:** file_cluster_10: 5.6, file_cluster_2: 8.08, file_cluster_12: 8.109
- **Magnitude:** 829.81 | **LOC:** 301 | **CtrlFlow:** 4.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.099; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (41.8%), Complexity Load (formerly Cognitive Load) (29.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (8.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Async & Concurrency (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 1`
* *Architecture:* File & Network I/O `io: 2`, Async & Concurrency `concurrency: 55`, Imports & Includes `import: 8`
* *Defense:* Test Assertions `test: 48`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.099
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` cypress, open, run, fs-extra, os, path, tmp, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/driver/src/cy/commands/navigation.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.909)
- **Top Global Matches:** file_cluster_4: 7.909, file_cluster_12: 10.971, file_cluster_6: 11.918
- **Magnitude:** 816.46 | **LOC:** 1183 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 0.131; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Complexity Load (formerly Cognitive Load) (94.9%), Concurrency Surface (formerly Concurrency) (94.8%), Guard Balance (formerly Safety Score) (60.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit` **(Many-Argument Workhorses)** (Impact: 139.0)
  * `stabilityChanged` **(Many-Argument Workhorses)** (Impact: 65.2)
  * `reload` **(Many-Argument Workhorses)** (Impact: 44.0)
  * `visit` **(I/O & Config Routines)** (Impact: 42.3)
  * `go` **(Many-Argument Workhorses)** (Impact: 40.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 58 instances
* *Async & Concurrency (weighted view):* 51
* *State Mutation (weighted view):* 194
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 79`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 78`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 21`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.131
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.005729
  * `Imports (Out-Degree: 10):` error_utils, location, log, state, utils, commandAUTCommunication, what-is-circular, navigation...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/driver/src/cy/keyboard.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.068)
- **Top Global Matches:** file_cluster_4: 6.068, file_cluster_6: 9.342, file_cluster_15: 12.25
- **Magnitude:** 794.06 | **LOC:** 1428 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **14**; blast radius 0.298; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.5%), Guard Balance (formerly Safety Score) (62.5%)
- **Documentation Coverage:** 93.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validateTyping` **(Many-Argument Workhorses)** (Impact: 110.5)
  * `fireSimulatedEvent` **(Many-Argument Workhorses)** (Impact: 60.0)
  * `simulatedKeydown` **(Many-Argument Workhorses)** (Impact: 43.8)
  * `shouldUpdateValue` **(Many-Argument Workhorses)** (Impact: 43.2)
  * `type` **(Compute Cores)** (Impact: 32.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 89 instances
* *Async & Concurrency (weighted view):* 15
* *State Mutation (weighted view):* 277
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 147`, Structural Keywords (return/def/void/export) `structural_boundaries: 197`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 99`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.298
  * `Betweenness (structural):` 3.7e-05 | `Closeness (structural):` 0.01064
  * `Imports (Out-Degree: 16):` UsKeyboardLayout, error_utils, log, state, utils, dom, document, elements...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `packages/electron/test/open.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.368)
- **Top Global Matches:** file_cluster_10: 6.368, file_cluster_12: 8.194, file_cluster_2: 9.134
- **Magnitude:** 786.45 | **LOC:** 419 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.099; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (46.5%), Complexity Load (formerly Cognitive Load) (22.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 59
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 13`
* *Architecture:* Async & Concurrency `concurrency: 34`, Imports & Includes `import: 10`
* *Defense:* Test Assertions `test: 98`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.099
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` open, paths, stderr-filtering, child_process, debug, fs-extra, inspector, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/scaffold-config/test/detect.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.351)
- **Top Global Matches:** file_cluster_10: 5.351, file_cluster_2: 8.132, file_cluster_13: 8.301
- **Magnitude:** 717.4 | **LOC:** 312 | **CtrlFlow:** 3.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.111; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (32.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 23`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 11`, Async & Concurrency `concurrency: 63`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 62`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.111
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.000163
  * `Imports (Out-Degree: 6):` src, fixtures, scaffolding, system-tests, fs-extra, path, vitest
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/server/lib/modes/run.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.736)
- **Top Global Matches:** file_cluster_4: 6.736, file_cluster_12: 10.777, file_cluster_6: 11.374
- **Magnitude:** 706.16 | **LOC:** 1243 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **32**; blast radius 0.186; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (85.5%), Mutation Surface (formerly State Flux) (73.4%), Guard Balance (formerly Safety Score) (50.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `waitForTestsToFinishRunning` **(Defensive Guards)** (Impact: 60.7)
  * `runSpecs` **(Defensive Guards)** (Impact: 48.9)
  * `ready` **(Compute Cores)** (Impact: 35.4)
  * `runEachSpec` **(Many-Argument Workhorses)** (Impact: 34.5)
  * `waitForBrowserToConnect` **(Defensive Guards)** (Impact: 29.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 21 instances
* *Async & Concurrency (weighted view):* 155
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 123`, Structural Keywords (return/def/void/export) `structural_boundaries: 211`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 33`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 90`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.186
  * `Betweenness (structural):` 0.000553 | `Closeness (structural):` 0.009956
  * `Imports (Out-Degree: 24):` browsers, types, errors, open_project, run_events, project-base, reporter, chrome_policy_check...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/proxy/test/unit/http/response-middleware.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.111)
- **Top Global Matches:** file_cluster_10: 8.111, file_cluster_12: 9.305, file_cluster_15: 9.335
- **Magnitude:** 665.34 | **LOC:** 2735 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.099; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (52.1%), Guard Balance (formerly Safety Score) (46.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (8.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prepareContext` **(I/O & Config Routines)** (Impact: 8.3)
  * `prepareSameOriginContext` **(Callbacks & Closures)** (Impact: 6.9)
  * `prepareContext` **(Callbacks & Closures)** (Impact: 5.4)
  * `prepareContext` **(Parameter Forwarders)** (Impact: 3.4)
  * `prepareContext` **(Parameter Forwarders)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 26 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 318
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 330`, Calls & Signatures With Arguments `args: 305`, Function Declarations `func_start: 155`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 65`, Duplicated Logic `duplicate_logic: 96`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Async & Concurrency `concurrency: 188`, Imports & Includes `import: 13`
* *Defense:* Test Assertions `test: 300`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.099
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` http, response-middleware, csp-header, rewriter, service-worker-injector, helpers, network-tools, remote_states...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/server/test/integration/http_requests_spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.771)
- **Top Global Matches:** file_cluster_10: 5.771, file_cluster_15: 8.557, file_cluster_2: 9.237
- **Magnitude:** 657.22 | **LOC:** 4923 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 66.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **32**; blast radius 0.099; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Guard Balance (formerly Safety Score) (41.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.1%), Complexity Load (formerly Cognitive Load) (14.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setup` **(Many-Argument Workhorses)** (Impact: 19.0)
  * `open` **(Callbacks & Closures)** (Impact: 4.1)
  * `pollUntilEventsIpcLoaded` **(Callbacks & Closures)** (Impact: 4.0)
  * `rp` **(Callbacks & Closures)** (Impact: 3.8)
    * *Intent:* // use a custom request promise // to automatically backfill these // options including our proxy
  * `setupProject` **(Callbacks & Closures)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 27 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 443
* *State Mutation (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 712`, Calls & Signatures With Arguments `args: 598`, Function Declarations `func_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 46`, TODO / Stub Markers `planned_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 308`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 2`, Test Assertions `test: 733`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.099
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 16):` config, makeDataContext, plugins, preprocessor, routes, server-base, socket-e2e, cache_buster...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/launchpad/src/setup/WizardLayout.vue` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.479)
- **Top Global Matches:** file_cluster_10: 7.479, file_cluster_12: 7.587, file_cluster_0: 7.72
- **Magnitude:** 638.51 | **LOC:** 73 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.142; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.7%), Connectivity (formerly Api Exposure) (47.4%), Complexity Load (formerly Cognitive Load) (7.6%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.142
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000163
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/app/src/navigation/SidebarNavigationRow.vue` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 4.587)
- **Top Global Matches:** file_cluster_13: 4.587, file_cluster_10: 5.177, file_cluster_2: 5.317
- **Magnitude:** 637.83 | **LOC:** 143 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.184; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (98.8%), Mutation Surface (formerly State Flux) (96.6%), Guard Balance (formerly Safety Score) (54.7%), Complexity Load (formerly Cognitive Load) (40.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.184
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000163
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/errors/src/errors.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.222)
- **Top Global Matches:** file_cluster_12: 6.222, file_cluster_15: 8.016, file_cluster_11: 9.1
- **Magnitude:** 606.48 | **LOC:** 1694 | **CtrlFlow:** 4.6% | **Authorship Centralization:** 42.9%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 1.337; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (92.0%), Guard Balance (formerly Safety Score) (56.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (45.7%)
- **Documentation Coverage:** 98.2533% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CLOUD_PARALLEL_GROUP_PARAMS_MISMATCH` **(Defensive Guards)** (Impact: 19.7)
  * `CLOUD_PROTOCOL_UPLOAD_AGGREGATE_ERROR` **(Defensive Guards)** (Impact: 17.1)
  * `getError` **(Type Conversions)** (Impact: 12.3)
    * *Intent:* /** * Given an error name & params for the error, returns a "CypressError", * with a forBrowser prop...
  * `cloneErr` **(Compute Cores)** (Impact: 10.1)
  * `NO_SPECS_FOUND` **(Compute Cores)** (Impact: 8.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 150
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 295`, Calls & Signatures With Arguments `args: 149`, Function Declarations `func_start: 142`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 100`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 117`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.337
  * `Betweenness (structural):` 3.1e-05 | `Closeness (structural):` 0.007436
  * `Imports (Out-Degree: 5):` errTemplate, errorTypes, errorUtils, normalizeNetworkErrorMessage, stackUtils, types, ansi_up, chalk...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `packages/app/src/runner/screenshot/AdjustRunnerStyleDuringScreenshot.vue` (HTML) | Magnitude: 55.39 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 4), Variable Declarations (core_var_decl: 3)
- `packages/app/src/specs/generators/index.ts` (TYPESCRIPT) | Magnitude: 10.8 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 17), Imports & Includes (import: 10), Public / Exported Surface (api: 6), Space Indentation (indent_spaces: 5)
- `packages/app/src/runs/RunResults.cy.tsx` (TYPESCRIPT) | Magnitude: 14.86 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Calls & Signatures With Arguments (args: 13), Closures & Lambdas (closures: 11)
- `packages/net-stubbing/lib/server/middleware/error.ts` (TYPESCRIPT) | Magnitude: 14.54 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Imports & Includes (import: 5), Variable Declarations (core_var_decl: 3)
- `packages/server/lib/browsers/index.ts` (TYPESCRIPT) | Magnitude: 199.96 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 150), Structural Keywords (return/def/void/export) (structural_boundaries: 64), Async & Concurrency (concurrency: 39), Branches & Conditionals (branch: 37)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `system-tests/projects/next-14-tsconfig-tailwind/app/page-styles.cy.tsx` (TYPESCRIPT) | Magnitude: 14.68 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 2), Test Assertions (test: 2)
- `system-tests/projects/next-15-tsconfig-tailwind/app/page-styles.cy.tsx` (TYPESCRIPT) | Magnitude: 14.68 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 2), Test Assertions (test: 2)
- `system-tests/projects/next-16-tsconfig-tailwind/app/page-styles.cy.tsx` (TYPESCRIPT) | Magnitude: 14.68 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 2), Test Assertions (test: 2)
- `system-tests/projects/plugin-browser/cypress.config.js` (JAVASCRIPT) | Magnitude: 15.88 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 4), State Mutation (state_mutation: 3), Branches & Conditionals (branch: 2)
- `packages/app/src/specs/DefaultSpecPatternNoContent.vue` (HTML) | Magnitude: 2.96 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 10), Imports & Includes (import: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `system-tests/project-fixtures/angular/src/app/components/cart.component.ts` (TYPESCRIPT) | Magnitude: 11.72 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4)
- `system-tests/projects/angular-21/src/app/components/cart.component.ts` (TYPESCRIPT) | Magnitude: 11.72 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4)
- `tooling/v8-snapshot/test/fixtures/iterative/templates/intermediate-norewrite.js` (JAVASCRIPT) | Magnitude: 0.02 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: State Mutation (state_mutation: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 3), Variable Declarations (core_var_decl: 3)
- `packages/data-context/src/util/DocumentNodeBuilder.ts` (TYPESCRIPT) | Magnitude: 63.92 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 147), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Calls & Signatures With Arguments (args: 11), Branches & Conditionals (branch: 10)
- `npm/react/cypress/component/advanced/lazy-loaded/App.jsx` (JAVASCRIPT) | Magnitude: 2.58 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Space Indentation (indent_spaces: 5), Calls & Signatures With Arguments (args: 2), UI Components (ui_framework: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `packages/driver/src/cross-origin/communicator.ts` (TYPESCRIPT) | Magnitude: 184.26 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 185), Branches & Conditionals (branch: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Variable Declarations (core_var_decl: 27)
- `packages/driver/src/cy/commands/commands.ts` (TYPESCRIPT) | Magnitude: 11.66 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 4), Closures & Lambdas (closures: 3)
- `packages/frontend-shared/src/gql-components/topnav/TopNavList.vue` (HTML) | Magnitude: 129.02 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Decorators, Annotations & Attributes (decorators: 11), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 10)
- `packages/server/lib/cloud/api/create_instance.ts` (TYPESCRIPT) | Magnitude: 23.84 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Imports & Includes (import: 5), Public / Exported Surface (api: 4)
- `packages/server/lib/modes/info.ts` (TYPESCRIPT) | Magnitude: 41.0 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 19), Print / Console Output (debug_prints: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `packages/app/index.html` (HTML) | Magnitude: 17.32 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `packages/app/src/components/promo/Promo.vue` (HTML) | Magnitude: 194.95 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Variable Declarations (core_var_decl: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 6)
- `packages/frontend-shared/src/components/InlineCodeFragment.vue` (HTML) | Magnitude: 54.35 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Variable Declarations (core_var_decl: 5), snake_case Names (design_snake_case: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `packages/frontend-shared/src/components/transitions/TransitionGroupQuickFade.vue` (HTML) | Magnitude: 16.24 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Decorators, Annotations & Attributes (decorators: 6), Class / Struct Declarations (class_start: 1), Public / Exported Surface (api: 1)
- `packages/frontend-shared/src/components/transitions/TransitionQuickFade.vue` (HTML) | Magnitude: 16.24 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Decorators, Annotations & Attributes (decorators: 6), Class / Struct Declarations (class_start: 1), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `npm/svelte/src/mount.ts` (TYPESCRIPT) | Magnitude: 29.48 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 13), Generics & Type Parameters (generics: 12)
- `packages/app/src/studio/StudioPanel.cy.tsx` (TYPESCRIPT) | Magnitude: 15.7 | Delta: **0.151** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 16), camelCase Names (design_camel_case: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `packages/server/test/unit/cloud/api/cy-prompt/get_cy_prompt_bundle_spec.ts` (TYPESCRIPT) | Magnitude: 48.34 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 236), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Test Assertions (test: 30), Calls & Signatures With Arguments (args: 23)
- `system-tests/projects/e2e/cypress-with-project-id-and-no-upload-on-pass-event.config.js` (JAVASCRIPT) | Magnitude: 10.44 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Variable Declarations (core_var_decl: 3), Branches & Conditionals (branch: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `packages/server/lib/cloud/cy-prompt/CyPromptLifecycleManager.ts` (TYPESCRIPT) | Magnitude: 195.1 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 235), Structural Keywords (return/def/void/export) (structural_boundaries: 59), Branches & Conditionals (branch: 33), Variable Declarations (core_var_decl: 29)
- `packages/server/lib/makeDataContext.ts` (TYPESCRIPT) | Magnitude: 186.26 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 187), Structural Keywords (return/def/void/export) (structural_boundaries: 77), Calls & Signatures With Arguments (args: 52), Function Declarations (func_start: 46)
- `packages/server/lib/cloud/exception.ts` (TYPESCRIPT) | Magnitude: 32.96 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Calls & Signatures With Arguments (args: 8), Imports & Includes (import: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `packages/data-context/src/actions/ElectronActions.ts` (TYPESCRIPT) | Magnitude: 75.1 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Calls & Signatures With Arguments (args: 25), Function Declarations (func_start: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/net-stubbing/lib/server/index.ts` (TYPESCRIPT) | Magnitude: 21.16 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `packages/scaffold-config/src/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `packages/stderr-filtering/lib/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `tooling/v8-snapshot/src/v8-snapshot.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `packages/data-context/graphql/schemaTypes/objectTypes/index.ts` (TYPESCRIPT) | Magnitude: 51.72 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 36), Public / Exported Surface (api: 36), Imports & Includes (import: 36)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `system-tests/project-fixtures/angular/src/app/components/with-directives.component.ts` (TYPESCRIPT) | Magnitude: 18.26 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 3), State Mutation (state_mutation: 2), Variable Declarations (core_var_decl: 2)
- `system-tests/projects/angular-21/src/app/components/legacy/with-directives.component.ts` (TYPESCRIPT) | Magnitude: 18.26 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 3), State Mutation (state_mutation: 2), Variable Declarations (core_var_decl: 2)
- `system-tests/projects/angular-custom-root/ui/app/app.component.ts` (TYPESCRIPT) | Magnitude: 17.26 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Class / Struct Declarations (class_start: 1), Public / Exported Surface (api: 1)
- `packages/reporter/src/lib/switch.scss` (CSS) | Magnitude: 0.83 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 81), Class / Struct Declarations (class_start: 14), Closures & Lambdas (closures: 11)
- `.github/workflows/update_v8_snapshot_cache.yml` (YAML) | Magnitude: 66.12 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 162), Global State (globals: 36), Branches & Conditionals (branch: 25), Function Declarations (func_start: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `packages/server/lib/util/args.js` (JAVASCRIPT) | Magnitude: 213.06 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 326), Structural Keywords (return/def/void/export) (structural_boundaries: 72), Variable Declarations (core_var_decl: 59), Branches & Conditionals (branch: 40)
- `packages/driver/src/cy/net-stubbing/add-command.ts` (TYPESCRIPT) | Magnitude: 241.82 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 196), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Branches & Conditionals (branch: 40), Variable Declarations (core_var_decl: 25)
- `packages/proxy/lib/http/request-middleware.ts` (TYPESCRIPT) | Magnitude: 233.84 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 367), Branches & Conditionals (branch: 85), Variable Declarations (core_var_decl: 58), Defensive Checks (assert/try/guards) (safety: 49)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `packages/types/src/server.ts` (TYPESCRIPT) | Magnitude: 24.72 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 108), Space Indentation (indent_spaces: 103), Branches & Conditionals (branch: 38), Calls & Signatures With Arguments (args: 22)
- `packages/frontend-shared/src/graphql/urqlDetailedDebugExchange.ts` (TYPESCRIPT) | Magnitude: 24.58 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Global State (globals: 7), State Mutation (state_mutation: 6)
- `packages/server/lib/cloud/studio/studio.ts` (TYPESCRIPT) | Magnitude: 158.4 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 140), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Branches & Conditionals (branch: 24), Async & Concurrency (concurrency: 23)
- `packages/frontend-shared/cypress/support/tab-until.ts` (TYPESCRIPT) | Magnitude: 16.62 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Calls & Signatures With Arguments (args: 5), Branches & Conditionals (branch: 3)
- `packages/config/src/utils.ts` (TYPESCRIPT) | Magnitude: 41.92 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Variable Declarations (core_var_decl: 15), Branches & Conditionals (branch: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `packages/net-stubbing/lib/server/intercepted-request.ts` (TYPESCRIPT) | Magnitude: 155.42 | Delta: **0.138** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 152), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Branches & Conditionals (branch: 27), State Mutation (state_mutation: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `packages/network-tools/lib/uri.ts` (TYPESCRIPT) | Magnitude: 49.58 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Variable Declarations (core_var_decl: 13), Calls & Signatures With Arguments (args: 9)
- `packages/app/src/pages/Specs/Runner.vue` (HTML) | Magnitude: 163.54 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Class / Struct Declarations (class_start: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 9)
- `packages/driver/cypress/e2e/e2e/origin/snapshots.cy.ts` (TYPESCRIPT) | Magnitude: 34.44 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Calls & Signatures With Arguments (args: 21), Closures & Lambdas (closures: 21)
- `packages/rewriter/lib/async-rewriters.ts` (TYPESCRIPT) | Magnitude: 13.7 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `npm/vue/cypress/component/setup/HelloWorld.cy.ts` (TYPESCRIPT) | Magnitude: 15.62 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 8), Closures & Lambdas (closures: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `packages/stderr-filtering/lib/FilterPrefixedContent.ts` (TYPESCRIPT) | Magnitude: 102.46 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 21), Async & Concurrency (concurrency: 9)
- `packages/reporter/src/test/test.tsx` (TYPESCRIPT) | Magnitude: 20.04 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 22), UI Components (ui_framework: 16)
- `packages/driver/src/cypress/browser.ts` (TYPESCRIPT) | Magnitude: 49.94 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 9), Branches & Conditionals (branch: 8)
- `npm/grep/cypress.config.ts` (TYPESCRIPT) | Magnitude: 22.44 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Branches & Conditionals (branch: 6), Imports & Includes (import: 6)
- `packages/app/src/composables/useSpecFilter.ts` (TYPESCRIPT) | Magnitude: 20.16 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Branches & Conditionals (branch: 6), Calls & Signatures With Arguments (args: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `cli/test/lib/tasks/state.spec.ts` -> **Cacie Prins** (100.0% isolated ownership) | Magnitude: 2140.7
- `packages/driver/src/cypress/runner.ts` -> **Ryan Manuel** (100.0% isolated ownership) | Magnitude: 1730.72
- `cli/test/lib/cypress.spec.ts` -> **Cacie Prins** (100.0% isolated ownership) | Magnitude: 829.81
- `packages/driver/src/cy/keyboard.ts` -> **Jennifer Shehane** (100.0% isolated ownership) | Magnitude: 794.06
- `packages/server/lib/modes/run.ts` -> **Cacie Prins** (100.0% isolated ownership) | Magnitude: 706.16

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packages/driver/src/cypress.ts` -> **Severity: 0.38** (Bridge: 0.0038 * Flux: 99.6943%)
- `packages/proxy/lib/http/index.ts` -> **Severity: 0.368** (Bridge: 0.0037 * Flux: 98.1674%)
- `packages/server/start-cypress.js` -> **Severity: 0.363** (Bridge: 0.0036 * Flux: 99.9665%)
- `packages/driver/src/cypress/log.ts` -> **Severity: 0.353** (Bridge: 0.0035 * Flux: 99.6915%)
- `packages/server/index.js` -> **Severity: 0.335** (Bridge: 0.0037 * Flux: 91.6827%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/net-stubbing/lib/external-types.ts` -> **Severity: 1.683** (Embedded: 0.021 * Error Risk: 80.0%)
- `packages/driver/types/cypress/log.d.ts` -> **Severity: 1.579** (Embedded: 0.0197 * Error Risk: 80.0%)
- `packages/data-context/src/globalPubSub.ts` -> **Severity: 1.531** (Embedded: 0.0191 * Error Risk: 80.0%)
- `system-tests/lib/system-tests.ts` -> **Severity: 1.351** (Embedded: 0.0232 * Error Risk: 58.1231%)
- `packages/server/lib/util/cookies.ts` -> **Severity: 1.308** (Embedded: 0.0238 * Error Risk: 54.938%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `system-tests/lib/system-tests.ts` -> **Severity: 973.574** (Blast Radius: 10.262 * Doc Risk: 94.8718%)
- `packages/data-context/src/DataContext.ts` -> **Severity: 636.959** (Blast Radius: 6.94 * Doc Risk: 91.7808%)
- `system-tests/lib/fixtures.ts` -> **Severity: 554.4** (Blast Radius: 6.048 * Doc Risk: 91.6667%)
- `packages/driver/cypress/support/utils.ts` -> **Severity: 541.3** (Blast Radius: 5.413 * Doc Risk: 100.0%)
- `packages/driver/types/cypress/log.d.ts` -> **Severity: 393.6** (Blast Radius: 3.936 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 934 literal sites + 107 sites through wrappers = 1041
- **`panics_and_aborts`:** 1525 literal sites + 31 sites through wrappers = 1556

- `logInfo` (function, debug_prints, primitive): 44 call sites in 17 files -- `scripts/gulp/gulpfile.ts`
- `log` (function, debug_prints, primitive): 23 call sites in 1 files -- `scripts/binary/build.ts`
- `log` (function, debug_prints, primitive): 16 call sites in 1 files -- `system-tests/lib/dep-installer/index.ts`
- `log` (function, debug_prints, primitive): 10 call sites in 1 files -- `system-tests/lib/docker.ts`
- `cannotAccess` (function, panics_and_aborts, primitive): 9 call sites in 1 files -- `tooling/v8-snapshot/src/blueprint/globals-strict.js`
- `killAndExit` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `scripts/gulp/tasks/gulpCypress.ts`
- `throwKnownError` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `packages/server/lib/task.js`
- `_handleErrors` (function, debug_prints, primitive): 2 call sites in 1 files -- `scripts/semantic-commits/validate-changelog.js`
- `_handleErrors` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `scripts/semantic-commits/validate-changelog.js`
- `_logWriteErr` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `packages/server/lib/util/settings.ts`
- `log` (function, debug_prints, primitive): 2 call sites in 1 files -- `scripts/binary/index.js`
- `throwCloudCannotProceed` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `packages/server/lib/modes/record.ts`
*(+18 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 58269 call pairs -- scoped 18.1%, unique 0.1%, ambiguous 21.5%, external 60.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 42412 | 21.0% | 0.0% | 22.4% | 56.5% |
| javascript | 13688 | 10.6% | 0.0% | 22.2% | 67.3% |
| html | 2124 | 7.2% | 2.2% | 0.1% | 90.5% |
| shell | 45 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 2256 source files by call graph, 0 headers by include count, 3850 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/proxy/lib/http/util/prerequests.ts` | 270 (+2 possible) | 179 | 124 |
| `packages/driver/src/cypress/command_queue.ts` | 216 (+4 possible) | 174 | 116 |
| `packages/data-context/src/DataContext.ts` | 134 (+96 possible) | 85 | 52 |
| `cli/lib/cypress.ts` | 116 (+1 possible) | 1 | 0 |
| `packages/driver/cypress/e2e/commands/clock.cy.js` | 73 | 67 | 35 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @packages/types | 183 | 184 | 0 |
| vitest | 176 | 176 | 0 |
| fs-extra | 144 | 144 | 0 |
| @cy/i18n | 76 | 76 | 0 |
| @cypress/react | 70 | 70 | 0 |
| @angular/core | 69 | 76 | 0 |
| @packages/frontend-shared | 64 | 83 | 0 |
| nexus | 64 | 65 | 0 |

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
