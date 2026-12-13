# ARCHITECTURAL_BRIEF: workers-sdk
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/cloudflare/workers-sdk.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 4362 analyzed artifact(s), 413437 LOC.
- **Load-bearing artifact:** `packages/wrangler/src/logger.ts` -- 292 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packages/wrangler/src/index.ts` -- pulls in 224 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `packages/workflows-shared/tests/engine.test.ts` at magnitude 6077.53 (structural weight, not risk).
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
| Total Artifacts | 4635 |
| Analyzed Artifacts (Scanned) | 4362 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 273 |
| Total LOC | 413437 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 94.1% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.775 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1703 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 9.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.2425 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 273 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 2807 | 391983 | 64.4% |
| JSON | 750 | 9144 | 17.2% |
| PLAINTEXT | 227 | 7 | 5.2% |
| JAVASCRIPT | 208 | 7871 | 4.8% |
| MARKDOWN | 159 | 0 | 3.6% |
| HTML | 105 | 1494 | 2.4% |
| YAML | 38 | 1867 | 0.9% |
| XML | 26 | 97 | 0.6% |
| CSS | 14 | 622 | 0.3% |
| PYTHON | 9 | 58 | 0.2% |
| SQLITE | 7 | 28 | 0.2% |
| DOCKERFILE | 6 | 56 | 0.1% |
| PHP | 3 | 145 | 0.1% |
| SHELL | 2 | 36 | 0.0% |
| MAKEFILE | 1 | 29 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 4355 |
| unknown | unknown | 7 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 43%, Declarative / Non-Code 20%, Large Core Modules (2) 7%, Callbacks & Closures Files 6%, Large Core Modules (3) 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 3965 | 90.9% |
| Unknown | 7 | 0.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 379 | 8.7% |
| Static: Minified & Vendor Opaque Mass | 11 | 0.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 273*

**Composition by Extension & Reason:**
- `no_extension`: 95x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 24x Unsupported Format (.undeterminable)
- `.ts`: 4x Excluded (ignored directory: third-party), 3x Excluded (Machine-Generated Source Code Signature: 8 LOC), 3x Excluded (Machine-Generated Source Code Signature: 5 LOC)
- `.patch`: 15x Excluded (Unsupported Extension: '.patch')
- `.wasm`: 7x Excluded (Unsupported Extension: '.wasm'), 4x Excluded (Binary Format Detected)
- `.vars`: 10x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 308 LOC), 1x Excluded (Machine-Generated Source Code Signature: 15078 LOC)
- `.json`: 4x Excluded (ignored directory: .vscode), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: vendor)
- `.png`: 8x Excluded (Explicitly Denied Extension: '.png')
- `.toml`: 6x Excluded (Unsupported Extension: '.toml')
- `.gif`: 6x Excluded (Explicitly Denied Extension: '.gif')
- `.snap`: 4x Unsupported Format (.snap), 2x Excluded (Unsupported Extension: '.snap')
- `.staging`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.wat`: 4x Excluded (Unsupported Extension: '.wat')
- `.ico`: 4x Excluded (Explicitly Denied Extension: '.ico')
- `.bin`: 2x Excluded (Unsupported Extension: '.bin'), 1x Unsupported Format (.bin), 1x Excluded (Binary Format Detected)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 11.8 | 4.3 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 15.7 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 3.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.8 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 19.1 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 31.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 13.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 64.6 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 6.4 | 0.8 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 67.7 | 8.6 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 35.6 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1659 | 436 | 0 | `packages/workers-utils/tests/config/validation/normalize-and-validate-config.test.ts` |
| cleanup | 405 | 171 | 0 | `packages/wrangler/src/__tests__/middleware.test.ts` |
| guards | 8945 | 1138 | 4 | `packages/quick-edit-extension/vscode.d.ts` |
| danger | 3034 | 703 | 2 | `packages/workers-utils/tests/config/validation/normalize-and-validate-config.test.ts` |
| concurrency | 29218 | 1635 | 15 | `packages/wrangler/e2e/dev.test.ts` |
| connectivity | 9143 | 2325 | 5 | `packages/quick-edit-extension/vscode.d.ts` |
| io | 5015 | 884 | 2 | `packages/wrangler/src/__tests__/dev.test.ts` |
| crypto | 67 | 63 | 0 | `fixtures/nodejs-hybrid-app/src/index.ts` |
| ipc | 144 | 48 | 0 | `packages/miniflare/src/runtime/config/generated/workerd.ts` |
| time | 562 | 169 | 0 | `packages/wrangler/src/__tests__/metrics.test.ts` |
| serialization | 1540 | 468 | 1 | `packages/workers-utils/src/config/validation.ts` |
| regex | 1687 | 452 | 1 | `packages/local-explorer-ui/src/drivers/sqlite/parsers.ts` |
| events | 2213 | 440 | 1 | `packages/wrangler/src/pipelines/cli/setup.ts` |
| tests | 24422 | 887 | 10 | `packages/workers-utils/tests/config/validation/normalize-and-validate-config.test.ts` |
| docs | 7112 | 965 | 2 | `packages/quick-edit-extension/vscode.d.ts` |
| debt | 1602 | 468 | 1 | `packages/miniflare/src/runtime/config/generated/workerd.ts` |
| mutation | 44055 | 2437 | 26 | `packages/workers-utils/src/config/validation.ts` |
| dead_code | 882 | 248 | 0 | `packages/quick-edit-extension/vscode.d.ts` |
| credential | 45 | 20 | 0 | `packages/wrangler/src/__tests__/containers/deploy.test.ts` |
| threat | 36 | 17 | 0 | `packages/quick-edit-extension/vscode.d.ts` |
| ml_ai | 203 | 81 | 0 | `packages/local-explorer-ui/src/components/studio/Table/State/index.tsx` |
| ui | 2948 | 167 | 0 | `packages/local-explorer-ui/src/routes/workflows/$workflowName/index.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `packages/wrangler/src/__tests__/dev.test.ts` (Hits: 321)
- `packages/wrangler/src/__tests__/type-generation.test.ts` (Hits: 241)
- `packages/wrangler/src/__tests__/deploy/formats.test.ts` (Hits: 148)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **logger.ts** (`packages/wrangler/src/logger.ts`) — 292 inbound connections
2. **create-command.ts** (`packages/wrangler/src/core/create-command.ts`) — 219 inbound connections
3. **mock-console.ts** (`packages/wrangler/src/__tests__/helpers/mock-console.ts`) — 162 inbound connections
4. **run-in-tmp.ts** (`packages/wrangler/src/__tests__/helpers/run-in-tmp.ts`) — 155 inbound connections
5. **run-wrangler.ts** (`packages/wrangler/src/__tests__/helpers/run-wrangler.ts`) — 132 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.ts** (`packages/wrangler/src/index.ts`) — 224 outbound dependencies
2. **index.ts** (`packages/containers-shared/src/client/index.ts`) — 219 outbound dependencies
3. **deploy.ts** (`packages/wrangler/src/deploy/deploy.ts`) — 54 outbound dependencies
4. **templates.ts** (`packages/create-cloudflare/src/templates.ts`) — 48 outbound dependencies
5. **upload.ts** (`packages/wrangler/src/versions/upload.ts`) — 47 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `printBindings` **(Many-Argument Workhorses)** (@ `packages/wrangler/src/utils/print-bindings.ts`) -> Impact: **457.7** | LOC: 875
  * *Intent:* /** * Print all the bindings a worker would have access to. * Accepts StartDevWorkerInput["bindings"] format */
- `generatePerEnvironmentTypes` **(Many-Argument Workhorses)** (@ `packages/wrangler/src/type-generation/index.ts`) -> Impact: **362.4** | LOC: 418
  * *Intent:* * Used when named environments exist and no `--env` flag is specified. * * @param config - The parsed Wrangler configuration object * @param collectio...
- `createWorkerUploadForm` **(Many-Argument Workhorses)** (@ `packages/wrangler/src/deployment-bundle/create-worker-upload-form.ts`) -> Impact: **300.1** | LOC: 762
  * *Intent:* /** * Creates a `FormData` upload from Worker data and bindings */
- `generateHandler` **(Many-Argument Workhorses)** (@ `packages/pages-shared/asset-server/handler.ts`) -> Impact: **268.9** | LOC: 617
- `deploy` **(Many-Argument Workhorses)** (@ `packages/wrangler/src/deploy/deploy.ts`) -> Impact: **255.4** | LOC: 894
- `validateContainerApp` **(Many-Argument Workhorses)** (@ `packages/workers-utils/src/config/validation.ts`) -> Impact: **206.7** | LOC: 493
- `generateSimpleEnvTypes` **(Many-Argument Workhorses)** (@ `packages/wrangler/src/type-generation/index.ts`) -> Impact: **206.6** | LOC: 291
  * *Intent:* * * Used when no named environments exist or when `--env` is specified. * * @param config - The parsed Wrangler configuration object * @param collecti...
- `resolveConfig` **(Defensive Guards)** (@ `packages/wrangler/src/api/startDevWorker/ConfigController.ts`) -> Impact: **190.1** | LOC: 201
- `convertConfigToBindings` **(Many-Argument Workhorses)** (@ `packages/wrangler/src/api/startDevWorker/utils.ts`) -> Impact: **182.5** | LOC: 290
  * *Intent:* /** * Convert Config to the StartDevWorkerInput["bindings"] format for consistent internal use. */
- `handleError` **(Many-Argument Workhorses)** (@ `packages/wrangler/src/core/handle-errors.ts`) -> Impact: **167.9** | LOC: 319
  * *Intent:* /** * Handles an error thrown during command execution. * * This can involve filtering, transforming and logging the error appropriately. */

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `packages/wrangler/src/__tests__` | 75 | 11660.82 | 7.72% | 1.82% |
| `packages/wrangler/e2e` | 24 | 8706.39 | 14.13% | 1.57% |
| `packages/workflows-shared/tests` | 8 | 6827.64 | 19.21% | 0.0% |
| `packages/workers-playground` | 12 | 5194.64 | 8.78% | 0.0% |
| `packages/vite-plugin-cloudflare/playground/bindings` | 8 | 5083.52 | 0.64% | 0.0% |
| `packages/vite-plugin-cloudflare/playground/dot-env` | 8 | 5080.68 | 1.28% | 0.0% |
| `packages/vite-plugin-cloudflare/playground/sensitive-files` | 7 | 5070.34 | 0.73% | 0.0% |
| `fixtures/nodejs-hybrid-app` | 6 | 5000.07 | 0.85% | 0.0% |
| `fixtures/worker-app` | 5 | 5000.06 | 1.02% | 0.0% |
| `fixtures/pages-workerjs-app` | 4 | 5000.04 | 1.28% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `packages/miniflare/src/workers/node.d.ts` -> **100.0%** Exposure
- `packages/miniflare/src/workers/stream/binding.worker.ts` -> **100.0%** Exposure
- `packages/miniflare/types/streams.d.ts` -> **100.0%** Exposure
- `packages/quick-edit-extension/vscode.d.ts` -> **100.0%** Exposure
- `packages/vitest-pool-workers/types/cloudflare-test.d.ts` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `packages/create-cloudflare/templates/common/js/src/proxy.js` -> **100.0%** Exposure
- `fixtures/shared/src/mock-postgres-server.ts` -> **100.0%** Exposure
- `fixtures/shared/src/run-wrangler-long-lived.ts` -> **100.0%** Exposure
- `packages/create-cloudflare/src/helpers/__tests__/retry.test.ts` -> **100.0%** Exposure
- `packages/create-cloudflare/src/helpers/command.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `packages/quick-edit-extension/vscode.d.ts` -> **306** Orphaned Functions | **69** Duplicates
- `packages/miniflare/src/runtime/config/generated/workerd.ts` -> **0** Orphaned Functions | **86** Duplicates
- `packages/miniflare/src/workers/node.d.ts` -> **60** Orphaned Functions | **0** Duplicates
- `packages/vitest-pool-workers/scripts/rtti/rtti.js` -> **0** Orphaned Functions | **53** Duplicates
- `packages/workers-shared/router-worker/tests/index.test.ts` -> **0** Orphaned Functions | **51** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `packages/vite-plugin-cloudflare/playground/node-compat/__tests__/worker-crypto/crypto.spec.ts` -> **99.9973%** Exposure
- `packages/vite-plugin-cloudflare/playground/node-compat/worker-crypto/index.ts` -> **99.9946%** Exposure
- `packages/miniflare/src/http/cert.ts` -> **99.9898%** Exposure
- `packages/wrangler/src/cloudchamber/ssh/validate.ts` -> **99.9257%** Exposure
- `packages/pages-shared/__tests__/metadata-generator/createMetadataObject.test.ts` -> **99.5623%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### 📡 API Network Audit (Set Theory)
- **Shadow APIs (Critical):** `37` undocumented endpoints actively listening.
- **Ghost APIs (Bloat):** `27` endpoints documented but missing from code.
- **Known Shadow Routes:** `DELETE /api/r2/buckets/{var}/objects`, `DELETE /api/storage/kv/namespaces/{var}/values/{var}`, `DELETE /api/workflows/{var}`, `DELETE /api/workflows/{var}/instances/{var}`, `GET /`

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `18` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `5710` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `packages/workflows-shared/tests/engine.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.481)
- **Top Global Matches:** file_cluster_10: 6.481, file_cluster_12: 7.924, file_cluster_2: 8.885
- **Magnitude:** 6077.53 | **LOC:** 1063 | **CtrlFlow:** 4.4% | **Authorship Centralization:** 41.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.112; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (49.1%), Guard Balance (formerly Safety Score) (45.9%), Complexity Load (formerly Cognitive Load) (44.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 18 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 357
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 417`, Calls & Signatures With Arguments `args: 162`, Function Declarations `func_start: 73`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 8`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 267`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Test Assertions `test: 47`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.112
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` src, engine, errors, test-entry, utils, cloudflare:test, cloudflare:workers, cloudflare:workflows...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/wrangler/e2e/dev.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.583)
- **Top Global Matches:** file_cluster_10: 4.583, file_cluster_2: 5.897, file_cluster_13: 6.87
- **Magnitude:** 5370.26 | **LOC:** 2919 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 0.112; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (47.4%), Guard Balance (formerly Safety Score) (46.3%), Complexity Load (formerly Cognitive Load) (38.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 73 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 840
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 558`, Calls & Signatures With Arguments `args: 174`, Function Declarations `func_start: 117`
* *Risk/State:* State Mutation `state_mutation: 29`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 64`, Async & Concurrency `concurrency: 475`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Test Assertions `test: 223`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.112
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` account-id, e2e-wrangler-test, fetch-text, fetch-with-etag, generate-resource-name, mysql-echo-handler, postgres-echo-handler, retry...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fixtures/nodejs-hybrid-app/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.112
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fixtures/pages-workerjs-app/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.112
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fixtures/worker-app/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.112
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/vite-plugin-cloudflare/playground/bindings/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.112
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/vite-plugin-cloudflare/playground/dot-env/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.112
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/vite-plugin-cloudflare/playground/sensitive-files/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.112
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/workers-playground/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.112
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/workers-utils/src/config/validation.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.851)
- **Top Global Matches:** file_cluster_6: 6.851, file_cluster_4: 10.273, file_cluster_8: 16.193
- **Magnitude:** 3002.02 | **LOC:** 5390 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **15**; blast radius 0.321; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (65.7%), Guard Balance (formerly Safety Score) (60.8%), Connectivity (formerly Api Exposure) (37.2%)
- **Documentation Coverage:** 32.5843% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validateContainerApp` **(Many-Argument Workhorses)** (Impact: 206.7)
  * `normalizeAndValidateConfig` **(Many-Argument Workhorses)** (Impact: 84.5)
    * *Intent:* * Validate the given `rawConfig` object that was loaded from `configPath`. * * The configuration is ...
  * `validateObservability` **(Many-Argument Workhorses)** (Impact: 67.2)
  * `validateMigrations` **(Many-Argument Workhorses)** (Impact: 49.9)
    * *Intent:* /** * Validate the `migrations` configuration and return the normalized values. */
  * `validateWorkflowBinding` **(Many-Argument Workhorses)** (Impact: 49.6)
    * *Intent:* /** * Check that the given field is a valid "workflow" binding object. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 363 instances
* *State Mutation (weighted view):* 1146
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 506`, Structural Keywords (return/def/void/export) `structural_boundaries: 339`, Calls & Signatures With Arguments `args: 122`, Function Declarations `func_start: 84`
* *Risk/State:* State Mutation `state_mutation: 420`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 9`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Documentation Blocks `doc: 36`, Test Assertions `test: 7`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.321
  * `Betweenness (structural):` 7e-06 | `Closeness (structural):` 0.012905
  * `Imports (Out-Degree: 10):` , misc-variables, errors, fs-helpers, types, config, config-helpers, diagnostics...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/wrangler/src/type-generation/index.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.057)
- **Top Global Matches:** file_cluster_6: 7.057, file_cluster_4: 10.301, file_cluster_9: 16.264
- **Magnitude:** 2444.68 | **LOC:** 3520 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **18**; blast radius 0.212; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (59.8%), Guard Balance (formerly Safety Score) (51.2%), Connectivity (formerly Api Exposure) (50.6%)
- **Documentation Coverage:** 42.623% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generatePerEnvironmentTypes` **(Many-Argument Workhorses)** (Impact: 362.4)
    * *Intent:* * Used when named environments exist and no `--env` flag is specified. * * @param config - The parse...
  * `generateSimpleEnvTypes` **(Many-Argument Workhorses)** (Impact: 206.6)
    * *Intent:* * * Used when no named environments exist or when `--env` is specified. * * @param config - The pars...
  * `collectEnvironmentBindings` **(Many-Argument Workhorses)** (Impact: 162.8)
  * `collectEnvironmentBindings` **(Many-Argument Workhorses)** (Impact: 159.1)
  * `collectCoreBindingsPerEnvironment` **(Many-Argument Workhorses)** (Impact: 153.3)
    * *Intent:* /** * Collects core bindings per environment, returning a map from environment name to bindings. * *...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 122 instances
* *Async & Concurrency (weighted view):* 45
* *State Mutation (weighted view):* 380
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 562`, Structural Keywords (return/def/void/export) `structural_boundaries: 288`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 136`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 15`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 154`, Documentation Blocks `doc: 37`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.212
  * `Betweenness (structural):` 0.000257 | `Closeness (structural):` 0.017112
  * `Imports (Out-Degree: 11):` config, create-command, entry, class-names-sqlite, dev-vars, logger, process-env, helpers...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/wrangler/src/__tests__/type-generation.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.811)
- **Top Global Matches:** file_cluster_10: 4.811, file_cluster_2: 5.132, file_cluster_17: 6.398
- **Magnitude:** 1987.12 | **LOC:** 3994 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 23.1%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.112; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (77.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (56.9%), Guard Balance (formerly Safety Score) (46.5%), Mutation Surface (formerly State Flux) (8.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 144
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 261`, Calls & Signatures With Arguments `args: 149`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 155`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 7`
* *Architecture:* File & Network I/O `io: 241`, Async & Concurrency `concurrency: 134`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`, Test Assertions `test: 254`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.112
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` type-generation, helpers, runtime, dedent, mock-account-id, mock-console, msw, run-in-tmp...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/miniflare/test/index.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.012)
- **Top Global Matches:** file_cluster_10: 7.012, file_cluster_15: 7.216, file_cluster_11: 7.823
- **Magnitude:** 1786.14 | **LOC:** 3696 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 55.6%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 0.112; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (49.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (49.7%), Guard Balance (formerly Safety Score) (45.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `STORE` **(Defensive Guards)** (Impact: 13.6)
  * `unsafeModuleFallbackService` **(Compute Cores)** (Impact: 4.8)
  * `CUSTOM` **(Defensive Guards)** (Impact: 4.7)
    * *Intent:* // Testing loopback server WebSocket coupling
  * `getState` **(Defensive Guards)** (Impact: 2.4)
  * `testEncoding` **(Callbacks & Closures)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 216 instances
* *Amplified Cascading Flux:* 10 instances
* *Async & Concurrency (weighted view):* 1555
* *State Mutation (weighted view):* 115
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 584`, Calls & Signatures With Arguments `args: 253`, Function Declarations `func_start: 203`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 95`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 64`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 475`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Test Assertions `test: 363`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.112
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 18):` test-shared, experimental, miniflare, node:assert, node:child_process, node:events, node:fs, promises...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/wrangler/src/__tests__/autoconfig/details/get-details-for-auto-config.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.538)
- **Top Global Matches:** file_cluster_10: 4.538, file_cluster_2: 6.416, file_cluster_13: 7.065
- **Magnitude:** 1762.87 | **LOC:** 558 | **CtrlFlow:** 4.6% | **Authorship Centralization:** 70.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.112; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (51.7%), Guard Balance (formerly Safety Score) (39.9%), Complexity Load (formerly Cognitive Load) (33.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 29`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* File & Network I/O `io: 11`, Async & Concurrency `concurrency: 78`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Test Assertions `test: 67`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.112
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` details, config-cache, is-interactive, output, package-manager, constants, mock-console, mock-dialogs...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/miniflare/src/index.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.348)
- **Top Global Matches:** file_cluster_4: 6.348, file_cluster_15: 10.912, file_cluster_12: 11.196
- **Magnitude:** 1745.66 | **LOC:** 3062 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 22.2%
- **Blast Radius:** changing it is visible to **59** in-repo importer(s); it depends on **43**; blast radius 2.818; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (96.6%), Complexity Load (formerly Cognitive Load) (81.7%), Connectivity (formerly Api Exposure) (67.8%)
- **Documentation Coverage:** 88.6957% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assembleConfig` **(Many-Argument Workhorses)** (Impact: 162.3)
  * `handleLoopback` **(Many-Argument Workhorses)** (Impact: 107.3)
  * `getExternalServiceEntrypoints` **(Many-Argument Workhorses)** (Impact: 42.8)
    * *Intent:* /** * This collects all external service bindings from all workers and overrides * it to point to th...
  * `assembleAndUpdateConfig` **(I/O & Config Routines)** (Impact: 37.6)
  * `getDurableObjectClassNames` **(Defensive Guards)** (Impact: 37.0)
    * *Intent:* // When creating user worker services, we need to know which Durable Objects // they export. Rather ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 31 instances
* *Amplified Cascading Flux:* 111 instances
* *Async & Concurrency (weighted view):* 320
* *State Mutation (weighted view):* 347
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 415`, Structural Keywords (return/def/void/export) `structural_boundaries: 376`, Calls & Signatures With Arguments `args: 150`, Function Declarations `func_start: 88`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 125`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 39`, Async & Concurrency `concurrency: 165`, Imports & Includes `import: 58`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 129`, Documentation Blocks `doc: 13`, Test Assertions `test: 41`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 12`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.818
  * `Betweenness (structural):` 0.000394 | `Closeness (structural):` 0.009998
  * `Imports (Out-Degree: 37):` cf, http, merge, plugins, constants, core, inspector-proxy, hyperdrive-proxy...
  * `Imported By (In-Degree: 59):` (Excluded from Brief to save tokens)

### `packages/miniflare/test/plugins/r2/index.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.369)
- **Top Global Matches:** file_cluster_10: 7.369, file_cluster_15: 8.6, file_cluster_0: 9.444
- **Magnitude:** 1659.68 | **LOC:** 1633 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.112; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (42.0%), Guard Balance (formerly Safety Score) (36.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testList` **(Defensive Guards)** (Impact: 24.7)
  * `pass` **(Defensive Guards)** (Impact: 6.0)
    * *Intent:* // `workerd` will handle extracting `onlyIf`s from `Header`s: // https://github.com/cloudflare/worke...
  * `testValidatesKey` **(Generic / Templated Code)** (Impact: 4.1)
  * `fail` **(Callbacks & Closures)** (Impact: 3.1)
  * `pass` **(Callbacks & Closures)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 193 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 1421
* *State Mutation (weighted view):* 143
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 497`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 97`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Async & Concurrency `concurrency: 456`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`, Test Assertions `test: 404`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.112
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` schemas.worker, test-shared, experimental, miniflare, node:assert, node:crypto, promises, node:path...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/miniflare/src/runtime/config/generated/workerd.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.389)
- **Top Global Matches:** file_cluster_0: 6.389, file_cluster_11: 7.248, file_cluster_15: 8.414
- **Magnitude:** 1328.34 | **LOC:** 4277 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **26** in-repo importer(s); it depends on **1**; blast radius 1.194; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Connectivity (formerly Api Exposure) (94.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.5%)
- **Documentation Coverage:** 69.5983% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_initCryptoKey` **(Generic / Templated Code)** (Impact: 1.9)
  * `structuredLogging` **(State Mutators)** (Impact: 1.8)
  * `extractable` **(State Mutators)** (Impact: 1.8)
  * `_initUsages` **(Generic / Templated Code)** (Impact: 1.8)
  * `_initInnerBindings` **(Generic / Templated Code)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Async & Concurrency (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 698`, Calls & Signatures With Arguments `args: 703`, Function Declarations `func_start: 703`, Class / Struct Declarations `class_start: 38`
* *Risk/State:* State Mutation `state_mutation: 13`, TODO / Stub Markers `planned_debt: 6`, Duplicated Logic `duplicate_logic: 86`
* *Architecture:* Public / Exported Surface `api: 289`, Async & Concurrency `concurrency: 24`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 203`, Immutability (const/readonly/final) `immutability_locks: 148`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.194
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.010822
  * `Imports (Out-Degree: 0):` capnp-es
  * `Imported By (In-Degree: 26):` (Excluded from Brief to save tokens)

### `packages/wrangler/src/__tests__/pages/project-upload.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 3.985)
- **Top Global Matches:** file_cluster_10: 3.985, file_cluster_2: 5.394, file_cluster_13: 6.342
- **Magnitude:** 1006.6 | **LOC:** 734 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 40.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 0.112; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (47.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (31.9%), Mutation Surface (formerly State Flux) (30.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 81
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 20`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* File & Network I/O `io: 20`, Async & Concurrency `concurrency: 46`, Imports & Includes `import: 16`
* *Defense:* Test Assertions `test: 62`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.112
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` types, upload, end-event-loop, mock-account-id, mock-console, mock-get-pages-upload-token, mock-set-timeout, msw...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/wrangler/src/__tests__/tail.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.156)
- **Top Global Matches:** file_cluster_10: 8.156, file_cluster_15: 8.217, file_cluster_11: 8.873
- **Magnitude:** 941.76 | **LOC:** 1317 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 40.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.112; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (50.2%), Guard Balance (formerly Safety Score) (45.6%), Complexity Load (formerly Cognitive Load) (40.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mockCreateTailRequest` **(Many-Argument Workhorses)** (Impact: 22.2)
    * *Intent:* /** * Mock out the API hit during Tail creation * * @param websocketURL a fake URL for wrangler to c...
  * `mockDeleteTailRequest` **(Compute Cores)** (Impact: 21.6)
    * *Intent:* /** * Mock out the API hit during Tail deletion * * @returns a `RequestCounter` for counting how man...
  * `generateMockRequestEvent` **(Defensive Guards)** (Impact: 15.3)
    * *Intent:* /** * Generate a mock `RequestEvent` that, in an alternate timeline, was used * to trigger a worker....
  * `serialize` **(Defensive Guards)** (Impact: 12.8)
    * *Intent:* /* helpers */ /** * The built in serialize-to-JSON feature of our mock websocket doesn't work * for ...
  * `generateMockEmailEvent` **(Defensive Guards)** (Impact: 11.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 113 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 716
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 226`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 66`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 52`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 5`, Async & Concurrency `concurrency: 151`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 21`, Test Assertions `test: 121`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.112
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` createTail, mock-account-id, mock-console, mock-dialogs, mock-istty, mock-web-socket, msw, run-in-tmp...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/wrangler/src/__tests__/pages/deploy.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.22)
- **Top Global Matches:** file_cluster_10: 6.22, file_cluster_15: 7.722, file_cluster_2: 8.328
- **Magnitude:** 874.9 | **LOC:** 6277 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 40.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **28**; blast radius 0.112; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (46.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.3%), Complexity Load (formerly Cognitive Load) (34.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `simulateServer` **(Many-Argument Workhorses)** (Impact: 10.8)
  * `mockGetProjectHandler` **(Parameter Forwarders)** (Impact: 2.9)
  * `bundleString` **(Callbacks & Closures)** (Impact: 1.8)
  * `workerHasD1Shim` **(Callbacks & Closures)** (Impact: 1.5)
  * `workerIsBundled` **(Callbacks & Closures)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 50 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 663
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 661`, Calls & Signatures With Arguments `args: 295`, Function Declarations `func_start: 246`
* *Risk/State:* State Mutation `state_mutation: 69`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 146`, Async & Concurrency `concurrency: 413`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 487`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.112
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 18):` package.json, logger, constants, errors, routes-validation, types, end-event-loop, mock-account-id...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/wrangler/src/__tests__/r2/catalog-force.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 3.956)
- **Top Global Matches:** file_cluster_10: 3.956, file_cluster_2: 5.563, file_cluster_13: 6.613
- **Magnitude:** 821.89 | **LOC:** 718 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.112; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (97.7%), Mutation Surface (formerly State Flux) (53.3%), Guard Balance (formerly Safety Score) (48.8%), Complexity Load (formerly Cognitive Load) (19.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 10 instances
* *Async & Concurrency (weighted view):* 46
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 16`
* *Risk/State:* State Mutation `state_mutation: 19`
* *Architecture:* File & Network I/O `io: 32`, Async & Concurrency `concurrency: 41`, Imports & Includes `import: 10`
* *Defense:* Test Assertions `test: 54`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.112
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` mock-account-id, mock-console, mock-dialogs, mock-istty, msw, run-in-tmp, run-wrangler, msw...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/wrangler/src/__tests__/pages/pages-deployment-tail.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.469)
- **Top Global Matches:** file_cluster_10: 7.469, file_cluster_11: 8.243, file_cluster_15: 8.246
- **Magnitude:** 811.54 | **LOC:** 1216 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 0.112; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (83.8%), Guard Balance (formerly Safety Score) (45.1%), Mutation Surface (formerly State Flux) (44.9%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generateMockRequestEvent` **(Defensive Guards)** (Impact: 15.3)
    * *Intent:* /** * Generate a mock `RequestEvent` that, in an alternate timeline, was used * to trigger a worker....
  * `serialize` **(Defensive Guards)** (Impact: 12.8)
    * *Intent:* /* helpers */ /** * The built in serialize-to-JSON feature of our mock websocket doesn't work * for ...
  * `generateMockEmailEvent` **(Defensive Guards)** (Impact: 11.7)
  * `generateMockScheduledEvent` **(Defensive Guards)** (Impact: 8.9)
  * `generateMockQueueEvent` **(Defensive Guards)** (Impact: 8.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 104 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 655
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 198`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 58`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 47`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 1`, Async & Concurrency `concurrency: 135`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 23`, Test Assertions `test: 108`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.112
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` createTail, mock-account-id, mock-console, mock-istty, mock-web-socket, msw, run-in-tmp, run-wrangler...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/wrangler/src/deploy/deploy.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.23)
- **Top Global Matches:** file_cluster_6: 7.23, file_cluster_4: 9.135, file_cluster_9: 16.423
- **Magnitude:** 786.72 | **LOC:** 1567 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 16.7%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **54**; blast radius 0.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (87.7%), Complexity Load (formerly Cognitive Load) (74.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (55.3%)
- **Documentation Coverage:** 80.9524% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deploy` **(Many-Argument Workhorses)** (Impact: 255.4)
  * `validateRoutes` **(Defensive Guards)** (Impact: 42.9)
  * `publishRoutesFallback` **(Many-Argument Workhorses)** (Impact: 34.4)
    * *Intent:* /** * Try updating routes for the Worker using a less optimal zone-based API. * * Compute match zone...
  * `publishCustomDomains` **(Many-Argument Workhorses)** (Impact: 27.4)
    * *Intent:* // however, you can pass params to override the errors. to know if we should // override the current...
  * `renderRoute` **(Compute Cores)** (Impact: 22.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 20 instances
* *Amplified Cascading Flux:* 47 instances
* *Async & Concurrency (weighted view):* 168
* *State Mutation (weighted view):* 144
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 175`, Structural Keywords (return/def/void/export) `structural_boundaries: 212`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 14`
* *Risk/State:* State Mutation `state_mutation: 50`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 68`, Imports & Includes `import: 60`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Documentation Blocks `doc: 5`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.289
  * `Betweenness (structural):` 0.002479 | `Closeness (structural):` 0.01751
  * `Imports (Out-Degree: 46):` types, assets, cfetch, build, config, deploy, handle-errors, bindings...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `packages/miniflare/test/plugins/local-explorer/r2.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.411)
- **Top Global Matches:** file_cluster_10: 4.411, file_cluster_2: 6.464, file_cluster_13: 7.087
- **Magnitude:** 740.96 | **LOC:** 394 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.112; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (63.1%), Guard Balance (formerly Safety Score) (40.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (29.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Async & Concurrency (weighted view):* 89
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 19`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Async & Concurrency `concurrency: 84`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Test Assertions `test: 61`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.112
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` constants, zod.gen, test-shared, helpers, miniflare, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/wrangler/src/pipelines/cli/setup.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.619)
- **Top Global Matches:** file_cluster_4: 6.619, file_cluster_15: 10.291, file_cluster_9: 10.828
- **Magnitude:** 733.48 | **LOC:** 1233 | **CtrlFlow:** 13.3% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **15**; blast radius 0.116; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (63.7%), Complexity Load (formerly Cognitive Load) (54.4%), Guard Balance (formerly Safety Score) (50.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `reviewAndCreateStreamSink` **(Many-Argument Workhorses)** (Impact: 46.8)
  * `setupSQLTransformationWithValidation` **(Many-Argument Workhorses)** (Impact: 43.4)
  * `buildField` **(Many-Argument Workhorses)** (Impact: 25.2)
  * `setupR2Sink` **(Many-Argument Workhorses)** (Impact: 22.8)
  * `createPipelineIfNeeded` **(Many-Argument Workhorses)** (Impact: 20.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 28 instances
* *Amplified Cascading Flux:* 26 instances
* *Async & Concurrency (weighted view):* 284
* *State Mutation (weighted view):* 82
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 124`, Structural Keywords (return/def/void/export) `structural_boundaries: 212`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 30`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 144`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.116
  * `Betweenness (structural):` 2.7e-05 | `Closeness (structural):` 0.01491
  * `Imports (Out-Degree: 12):` create-command, dialogs, logger, bucket, catalog, user, client, defaults...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `fixtures/pages-functions-app/functions/r2/create.ts` (TYPESCRIPT) | Magnitude: 0.0 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Tab Indentation (indent_tabs: 3), Async & Concurrency (concurrency: 2), Variable Declarations (core_var_decl: 2)
- `packages/wrangler/src/__tests__/containers/config.test.ts` (TYPESCRIPT) | Magnitude: 244.57 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 818), Test Assertions (test: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 59), Async & Concurrency (concurrency: 47)
- `packages/wrangler/templates/pages-template-plugin.ts` (TYPESCRIPT) | Magnitude: 90.22 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 135), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Variable Declarations (core_var_decl: 30), Branches & Conditionals (branch: 22)
- `packages/wrangler/src/workflows/commands/describe.ts` (TYPESCRIPT) | Magnitude: 19.08 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Imports & Includes (import: 8), Variable Declarations (core_var_decl: 6)
- `packages/vite-plugin-cloudflare/playground/spa-with-api/api/index.ts` (TYPESCRIPT) | Magnitude: 12.9 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Async & Concurrency (concurrency: 4), Variable Declarations (core_var_decl: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `packages/wrangler/src/__tests__/helpers/mock-get-pages-upload-token.ts` (TYPESCRIPT) | Magnitude: 4.42 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 3), Calls & Signatures With Arguments (args: 2)
- `packages/wrangler/src/tail/createTail.ts` (TYPESCRIPT) | Magnitude: 58.72 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 167), Structural Keywords (return/def/void/export) (structural_boundaries: 57), Documentation Blocks (doc: 52), Branches & Conditionals (branch: 22)
- `packages/wrangler/src/__tests__/cloudchamber/list.test.ts` (TYPESCRIPT) | Magnitude: 63.85 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Test Assertions (test: 10), Imports & Includes (import: 10)
- `fixtures/unsafe-external-plugin/src/plugins/unsafe-service.ts` (TYPESCRIPT) | Magnitude: 0.03 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 116), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Defensive Checks (assert/try/guards) (safety: 13), Calls & Signatures With Arguments (args: 6)
- `packages/wrangler/src/__tests__/versions/deployments/deployments.list.test.ts` (TYPESCRIPT) | Magnitude: 154.99 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 93), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Test Assertions (test: 23), Calls & Signatures With Arguments (args: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `packages/local-explorer-ui/src/__tests__/drivers/sqlite/generate.test.ts` (TYPESCRIPT) | Magnitude: 22.16 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 550), Structural Keywords (return/def/void/export) (structural_boundaries: 89), Test Assertions (test: 69), Variable Declarations (core_var_decl: 47)
- `packages/miniflare/src/plugins/worker-loader/index.ts` (TYPESCRIPT) | Magnitude: 14.18 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Public / Exported Surface (api: 7), Calls & Signatures With Arguments (args: 4)
- `packages/workers-utils/src/prometheus-metrics.ts` (TYPESCRIPT) | Magnitude: 34.4 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 6)
- `packages/vite-plugin-cloudflare/playground/multi-worker/worker-b/index.ts` (TYPESCRIPT) | Magnitude: 17.74 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 6)
- `packages/vite-plugin-cloudflare/src/__tests__/resolve-plugin-config.spec.ts` (TYPESCRIPT) | Magnitude: 29.58 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 756), File & Network I/O (io: 116), Test Assertions (test: 115), Variable Declarations (core_var_decl: 112)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `packages/miniflare/src/workers/shared/blob.worker.ts` (TYPESCRIPT) | Magnitude: 165.86 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 155), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Async & Concurrency (concurrency: 33), Variable Declarations (core_var_decl: 27)
- `packages/vite-plugin-cloudflare/playground/external-workers/src/index.ts` (TYPESCRIPT) | Magnitude: 58.86 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Async & Concurrency (concurrency: 17), Variable Declarations (core_var_decl: 6)
- `packages/wrangler/src/__tests__/autoconfig/details/display-auto-config-details.test.ts` (TYPESCRIPT) | Magnitude: 7.4 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Calls & Signatures With Arguments (args: 8), Test Assertions (test: 7)
- `fixtures/pages-workerjs-with-config-file-app/tests/index.test.ts` (TYPESCRIPT) | Magnitude: 0.13 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Async & Concurrency (concurrency: 18), Test Assertions (test: 9)
- `packages/unenv-preset/src/runtime/node/console.ts` (TYPESCRIPT) | Magnitude: 19.16 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 3), Imports & Includes (import: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `packages/wrangler/src/vectorize/common.ts` (TYPESCRIPT) | Magnitude: 41.38 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Public / Exported Surface (api: 7), Variable Declarations (core_var_decl: 7)
- `packages/wrangler/src/ai-search/list.ts` (TYPESCRIPT) | Magnitude: 41.52 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Branches & Conditionals (branch: 8), Structured Logging (telemetry: 4)
- `packages/workers-playground/src/QuickEditor/InvocationIcon.tsx` (TYPESCRIPT) | Magnitude: 8.28 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 7), Branches & Conditionals (branch: 3)
- `packages/containers-shared/src/client/services/IPsService.ts` (TYPESCRIPT) | Magnitude: 14.82 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Imports & Includes (import: 8), Branches & Conditionals (branch: 4)
- `packages/miniflare/src/shared/mime-types.ts` (TYPESCRIPT) | Magnitude: 6.42 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Public / Exported Surface (api: 2), Branches & Conditionals (branch: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/miniflare/src/shared/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `packages/miniflare/src/plugins/index.ts` (TYPESCRIPT) | Magnitude: 56.68 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 77), Imports & Includes (import: 65), Public / Exported Surface (api: 38)
- `packages/containers-shared/src/client/index.ts` (TYPESCRIPT) | Magnitude: 239.4 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 382), Public / Exported Surface (api: 220), Imports & Includes (import: 220)
- `packages/miniflare/src/workers/stream/errors.ts` (TYPESCRIPT) | Magnitude: 15.76 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4)
- `packages/wrangler/src/cloudchamber/index.ts` (TYPESCRIPT) | Magnitude: 26.66 | Delta: **0.124** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 11), Imports & Includes (import: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `packages/miniflare/test/plugins/ratelimit/index.spec.ts` (TYPESCRIPT) | Magnitude: 118.66 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Test Assertions (test: 10), Async & Concurrency (concurrency: 10)
- `packages/pages-shared/__tests__/asset-server/responses.test.ts` (TYPESCRIPT) | Magnitude: 16.24 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 58), Test Assertions (test: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 2)
- `packages/workers-playground/src/QuickEditor/TabBar.tsx` (TYPESCRIPT) | Magnitude: 23.86 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 119), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Branches & Conditionals (branch: 15), Variable Declarations (core_var_decl: 8)
- `packages/wrangler/src/hyperdrive/create.ts` (TYPESCRIPT) | Magnitude: 11.2 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Imports & Includes (import: 7), Async & Concurrency (concurrency: 3)
- `packages/wrangler/src/__tests__/d1/splitter.test.ts` (TYPESCRIPT) | Magnitude: 23.0 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 267), Space Indentation (indent_spaces: 58), Test Assertions (test: 39), Variable Declarations (core_var_decl: 28)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `packages/vitest-pool-workers/src/codemods/vitest-v3-to-v4.ts` (TYPESCRIPT) | Magnitude: 104.9 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 170), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Function Declarations (func_start: 23), Calls & Signatures With Arguments (args: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `packages/create-cloudflare/src/helpers/json.ts` (TYPESCRIPT) | Magnitude: 44.34 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Generics & Type Parameters (generics: 8), Branches & Conditionals (branch: 7)
- `packages/containers-shared/src/client/models/DeploymentCheckHTTPRequestBody.ts` (TYPESCRIPT) | Magnitude: 14.64 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Branches & Conditionals (branch: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Documentation Blocks (doc: 4), Tab Indentation (indent_tabs: 4)
- `packages/containers-shared/src/client/core/request.ts` (TYPESCRIPT) | Magnitude: 302.38 | Delta: **0.16** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 351), Structural Keywords (return/def/void/export) (structural_boundaries: 116), Branches & Conditionals (branch: 71), Variable Declarations (core_var_decl: 69)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `packages/containers-shared/src/client/models/BadRequestWithCodeError.ts` (TYPESCRIPT) | Magnitude: 17.68 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Tab Indentation (indent_tabs: 5), Public / Exported Surface (api: 3), Documentation Blocks (doc: 3)
- `packages/containers-shared/src/client/models/ImageRegistryAlreadyExistsError.ts` (TYPESCRIPT) | Magnitude: 17.68 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Tab Indentation (indent_tabs: 5), Documentation Blocks (doc: 4), Public / Exported Surface (api: 3)
- `packages/containers-shared/src/client/models/ImageRegistryNotAllowedError.ts` (TYPESCRIPT) | Magnitude: 17.68 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Tab Indentation (indent_tabs: 5), Documentation Blocks (doc: 4), Public / Exported Surface (api: 3)
- `packages/workers-shared/router-worker/src/limited-response.ts` (TYPESCRIPT) | Magnitude: 110.48 | Delta: **0.158** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1418), Class / Struct Declarations (class_start: 896), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 86), Variable Declarations (core_var_decl: 64)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `.github/workflows/e2e-vite.yml` (YAML) | Magnitude: 15.06 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 64), Calls & Signatures With Arguments (args: 8), Global State (globals: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6)
- `packages/wrangler/src/vectorize/list.ts` (TYPESCRIPT) | Magnitude: 21.28 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Branches & Conditionals (branch: 8), Imports & Includes (import: 4)
- `packages/workers-playground/src/QuickEditor/HTTPTab/ResponseView.tsx` (TYPESCRIPT) | Magnitude: 22.6 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 66), Variable Declarations (core_var_decl: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Branches & Conditionals (branch: 13)
- `packages/wrangler/src/vectorize/listVectors.ts` (TYPESCRIPT) | Magnitude: 35.18 | Delta: **0.06** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 79), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Branches & Conditionals (branch: 7), Structured Logging (telemetry: 6)
- `packages/miniflare/src/workers/kv/validator.worker.ts` (TYPESCRIPT) | Magnitude: 89.88 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 115), Branches & Conditionals (branch: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Error Exits (raise/throw/abort) (panics_and_aborts: 13)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `packages/miniflare/src/index.ts` -> Churn: **63.53%** | Cog Load: 81.7231% | Debt: 8.1969%
- `packages/wrangler/src/deploy/deploy.ts` -> Churn: **55.34%** | Cog Load: 74.8628% | Debt: 8.4212%
- `packages/miniflare/src/workers/local-explorer/resources/kv.ts` -> Churn: **53.61%** | Cog Load: 56.3931% | Debt: 8.7762%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `packages/wrangler/src/__tests__/r2/catalog-force.test.ts` -> **Carol Xu** (100.0% isolated ownership) | Magnitude: 821.89
- `packages/wrangler/src/__tests__/pages/pages-deployment-tail.test.ts` -> **Victor Berchet** (100.0% isolated ownership) | Magnitude: 811.54
- `packages/vitest-pool-workers/scripts/rtti/rtti.js` -> **Victor Berchet** (100.0% isolated ownership) | Magnitude: 697.32
- `packages/local-explorer-ui/src/__e2e__/r2/r2-bucket.spec.ts` -> **Ben** (100.0% isolated ownership) | Magnitude: 632.74
- `packages/miniflare/src/workers/r2/bucket.worker.ts` -> **Dario Piotrowicz** (100.0% isolated ownership) | Magnitude: 581.48

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packages/wrangler/src/__tests__/helpers/run-wrangler.ts` -> **Severity: 0.284** (Bridge: 0.0049 * Flux: 57.5%)
- `packages/wrangler/src/deploy/deploy.ts` -> **Severity: 0.217** (Bridge: 0.0025 * Flux: 87.6569%)
- `packages/wrangler/src/core/handle-errors.ts` -> **Severity: 0.206** (Bridge: 0.0023 * Flux: 89.7174%)
- `packages/wrangler/src/index.ts` -> **Severity: 0.156** (Bridge: 0.0083 * Flux: 18.708%)
- `packages/wrangler/src/assets.ts` -> **Severity: 0.106** (Bridge: 0.0017 * Flux: 63.6453%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/wrangler/src/logger.ts` -> **Severity: 4.241** (Embedded: 0.0872 * Error Risk: 48.6182%)
- `packages/wrangler/src/utils/log-file.ts` -> **Severity: 2.941** (Embedded: 0.056 * Error Risk: 52.551%)
- `packages/wrangler/src/cfetch/index.ts` -> **Severity: 2.722** (Embedded: 0.0501 * Error Risk: 54.3369%)
- `packages/wrangler/src/utils/format-message.ts` -> **Severity: 2.667** (Embedded: 0.0559 * Error Risk: 47.7159%)
- `packages/wrangler/src/dialogs.ts` -> **Severity: 2.378** (Embedded: 0.0415 * Error Risk: 57.2459%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `packages/wrangler/src/logger.ts` -> **Severity: 4038.506** (Blast Radius: 46.934 * Doc Risk: 86.0465%)
- `packages/wrangler/src/utils/log-file.ts` -> **Severity: 1197.0** (Blast Radius: 19.95 * Doc Risk: 60.0%)
- `packages/vite-plugin-cloudflare/playground/__test-utils__/index.ts` -> **Severity: 897.134** (Blast Radius: 13.457 * Doc Risk: 66.6667%)
- `packages/create-cloudflare/src/templates.ts` -> **Severity: 888.814** (Blast Radius: 12.042 * Doc Risk: 73.8095%)
- `packages/wrangler/src/utils/filesystem.ts` -> **Severity: 865.1** (Blast Radius: 8.651 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 486 literal sites + 3 sites through wrappers = 489
- **`panics_and_aborts`:** 1866 literal sites + 22 sites through wrappers = 1888

- `invalidWrapped` (function, panics_and_aborts, primitive): 8 call sites in 1 files -- `packages/miniflare/src/plugins/core/index.ts`
- `throwRemoteRequired` (function, panics_and_aborts, primitive): 3 call sites in 3 files -- `packages/miniflare/src/workers/shared/remote-bindings-utils.ts`
- `invalidWrappedAsBound` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `packages/miniflare/src/index.ts`
- `readFile` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `packages/create-cloudflare/src/helpers/files.ts`
- `writeFile` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `packages/create-cloudflare/src/helpers/files.ts`
- `appendFile` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `packages/create-cloudflare/src/helpers/files.ts`
- `error` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `packages/miniflare/test/test-shared/log.ts`
- `parseTs` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `packages/codemod/src/index.ts`
- `replaceReferences` (function, debug_prints, primitive): 1 call sites in 1 files -- `packages/quick-edit/bundle-dts.ts`
- `runWatch` (function, debug_prints, primitive): 1 call sites in 1 files -- `packages/create-cloudflare/scripts/build.ts`
- `setupConsoleWarnCollector` (function, debug_prints, primitive): 1 call sites in 1 files -- `packages/vite-plugin-cloudflare/playground/vitest-setup.ts`
- `throwMultipleFrameworksNonInteractiveError` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `packages/wrangler/src/autoconfig/details/framework-detection.ts`
*(+1 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 45475 call pairs -- scoped 27.3%, unique 0.0%, ambiguous 18.6%, external 54.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 43017 | 27.7% | 0.0% | 18.2% | 54.1% |
| javascript | 2318 | 21.3% | 0.0% | 25.6% | 53.1% |
| html | 90 | 4.4% | 0.0% | 0.0% | 95.6% |
| python | 25 | 20.0% | 0.0% | 0.0% | 80.0% |
| shell | 14 | 0.0% | 0.0% | 0.0% | 100.0% |
| php | 11 | 18.2% | 0.0% | 0.0% | 81.8% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1798 source files by call graph, 0 headers by include count, 2564 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/miniflare/src/runtime/config/generated/workerd.ts` | 320 (+35 possible) | 140 | 91 |
| `packages/wrangler/src/core/create-command.ts` | 217 | 1 | 0 |
| `packages/workflows-shared/src/lib/timePriorityQueue.ts` | 207 (+4 possible) | 262 | 465 |
| `packages/workers-utils/src/errors.ts` | 179 | 322 | 340 |
| `packages/wrangler/src/__tests__/helpers/mock-account-id.ts` | 111 | 1 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| vitest | 806 | 808 | 0 |
| @cloudflare/workers-utils | 441 | 459 | 0 |
| undici | 132 | 134 | 0 |
| @cloudflare/cli | 123 | 234 | 0 |
| @cloudflare/vite-plugin | 107 | 107 | 0 |
| cloudflare:workers | 97 | 97 | 0 |
| ts-dedent | 84 | 84 | 0 |
| zod | 68 | 68 | 0 |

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
