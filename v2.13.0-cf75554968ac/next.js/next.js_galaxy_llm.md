# ARCHITECTURAL_BRIEF: next.js
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/vercel/next.js.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 23835 analyzed artifact(s), 1029965 LOC.
- **Load-bearing artifact:** `test/lib/e2e-utils/index.ts` -- 1149 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `turbopack/crates/turbopack-ecmascript/src/references/mod.rs` -- pulls in 237 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `turbopack/crates/turbopack-ecmascript/tests/benches/app-page-turbo.runtime.prod.js` at magnitude 29549.68 (structural weight, not risk).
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
| Total Artifacts | 28408 |
| Analyzed Artifacts (Scanned) | 23835 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 4573 |
| Total LOC | 1029965 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 83.9% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.8174 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2496 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 4.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 8.1292 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1729 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 9901 | 517898 | 41.5% |
| JAVASCRIPT | 9409 | 248048 | 39.5% |
| MARKDOWN | 1014 | 0 | 4.3% |
| RUST | 960 | 219919 | 4.0% |
| PLAINTEXT | 783 | 30 | 3.3% |
| CSS | 757 | 25768 | 3.2% |
| JSON | 637 | 12649 | 2.7% |
| XML | 251 | 68 | 1.1% |
| YAML | 72 | 4288 | 0.3% |
| SHELL | 25 | 728 | 0.1% |
| HTML | 12 | 118 | 0.1% |
| DOCKERFILE | 10 | 321 | 0.0% |
| MAKEFILE | 1 | 27 | 0.0% |
| SQLITE | 1 | 14 | 0.0% |
| BATCH | 1 | 5 | 0.0% |
| PYTHON | 1 | 84 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 1 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 23804 |
| unknown | unknown | 30 |
| cp1252 | cp1252-fallback | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 45%, Declarative / Non-Code 11%, Callbacks & Closures Files 10%, Parameter Forwarders Files 7%, Interface Declarations Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 21989 | 92.3% |
| Unknown | 30 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1767 | 7.4% |
| Static: Minified & Vendor Opaque Mass | 49 | 0.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 4573*

**Composition by Extension & Reason:**
- `.js`: 663x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 369x Excluded (ignored directory: node_modules), 59x Excluded (Saturation: Line 1 exceeds 500 chars)
- `no_extension`: 509x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 30x Unsupported Format (.undeterminable), 16x Excluded (ignored directory: node_modules)
- `.ts`: 263x Excluded (ignored directory: build), 60x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 36x Excluded (ignored directory: vendored)
- `.json`: 201x Excluded (ignored directory: node_modules), 138x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 6x Excluded (ignored directory: .vscode)
- `.snapshot`: 285x Excluded (Unsupported Extension: '.snapshot')
- `.png`: 277x Excluded (Explicitly Denied Extension: '.png')
- `.map`: 217x Unresolved Ambiguity (No Retainable Structure), 33x Excluded (Saturation: Line 5 exceeds 500 chars), 10x Excluded (Saturation: Line 6 exceeds 500 chars)
- `.ico`: 157x Excluded (Explicitly Denied Extension: '.ico')
- `.mdx`: 64x Excluded (Machine-Generated Source Code Signature: 8 LOC), 38x Excluded (Machine-Generated Source Code Signature: 9 LOC), 2x Excluded (Machine-Generated Source Code Signature: 14 LOC)
- `.stderr`: 102x Excluded (Unsupported Extension: '.stderr')
- `.scss`: 85x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 11x Excluded (ignored directory: node_modules), 1x Excluded (Saturation: Line 4 exceeds 500 chars)
- `.jpg`: 84x Excluded (Explicitly Denied Extension: '.jpg')
- `.example`: 80x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 69x Unsupported Format (.toml), 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (Unsupported Extension: '.toml')
- `.mjs`: 57x Excluded (ignored directory: node_modules), 2x Excluded (ignored directory: dist), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 9.1 | 5.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 96.7 | 13.5 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 1.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 1.9 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 18.3 | 20.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 21.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 5.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 7.8 | 0.5 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 99.0 | 2.1 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 62.6 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 3114 | 788 | 0 | `packages/next/src/compiled/@edge-runtime/primitives/fetch.js` |
| cleanup | 1827 | 571 | 0 | `packages/next/src/compiled/@edge-runtime/primitives/fetch.js` |
| guards | 16585 | 2813 | 1 | `packages/next/src/compiled/@edge-runtime/primitives/fetch.js` |
| danger | 14229 | 2670 | 1 | `turbopack/crates/turbopack-ecmascript/tests/benches/app-page-turbo.runtime.prod.js` |
| concurrency | 78960 | 6521 | 5 | `test/integration/file-serving/test/index.test.ts` |
| connectivity | 38688 | 16832 | 3 | `crates/next-core/src/next_config.rs` |
| io | 5463 | 1472 | 0 | `test/e2e/app-dir/app-static/app-static.test.ts` |
| crypto | 109 | 68 | 0 | `packages/next/src/server/lib/router-utils/filesystem.ts` |
| ipc | 167 | 83 | 0 | `packages/next/src/lib/worker.test.ts` |
| time | 1237 | 640 | 0 | `turbopack/crates/turbopack-ecmascript/tests/benches/app-page-turbo.runtime.prod.js` |
| serialization | 2919 | 1173 | 0 | `test/integration/i18n-support/test/shared.ts` |
| regex | 4952 | 1096 | 0 | `packages/next/src/lib/generate-interception-routes-rewrites.test.ts` |
| events | 2375 | 555 | 0 | `packages/next/src/compiled/@edge-runtime/primitives/fetch.js` |
| tests | 42220 | 2377 | 0 | `test/integration/file-serving/test/index.test.ts` |
| docs | 15597 | 2146 | 0 | `turbopack/crates/turbo-tasks-macros/src/derive/task_storage_macro.rs` |
| debt | 7470 | 2306 | 0 | `turbopack/crates/turbopack-ecmascript/tests/benches/react-dom-client.development.js` |
| mutation | 153362 | 14269 | 11 | `turbopack/crates/turbopack-ecmascript/tests/benches/app-page-turbo.runtime.prod.js` |
| dead_code | 5849 | 4059 | 1 | `test/e2e/app-dir/monaco-editor/components/editor/monaco.ts` |
| credential | 239 | 73 | 0 | `scripts/deploy-docs.sh` |
| threat | 136 | 41 | 0 | `packages/next/src/next-devtools/server/launch-editor.ts` |
| ml_ai | 1189 | 357 | 0 | `test/production/required-server-files-ssr-404/test/index.test.ts` |
| ui | 23305 | 5894 | 3 | `turbopack/crates/turbopack-ecmascript/tests/benches/react-dom-client.development.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `test/e2e/app-dir/app-static/app-static.test.ts` (Hits: 137)
- `test/lib/next-modes/base.ts` (Hits: 64)
- `test/e2e/deferred-entries/deferred-entries.test.ts` (Hits: 56)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.ts** (`test/lib/e2e-utils/index.ts`) — 1149 inbound connections
2. **link.d.ts** (`packages/next/link.d.ts`) — 1141 inbound connections
3. **base.ts** (`test/lib/next-modes/base.ts`) — 1033 inbound connections
4. **next-test-utils.ts** (`test/lib/next-test-utils.ts`) — 873 inbound connections
5. **server.d.ts** (`packages/next/server.d.ts`) — 659 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **mod.rs** (`turbopack/crates/turbopack-ecmascript/src/references/mod.rs`) — 237 outbound dependencies
2. **lib.rs** (`turbopack/crates/turbopack-ecmascript/src/lib.rs`) — 179 outbound dependencies
3. **lib.rs** (`turbopack/crates/turbo-tasks/src/lib.rs`) — 170 outbound dependencies
4. **app.rs** (`crates/next-api/src/app.rs`) — 139 outbound dependencies
5. **project.rs** (`crates/next-api/src/project.rs`) — 139 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `n6` **(Many-Argument Workhorses)** (@ `turbopack/crates/turbopack-ecmascript/tests/benches/app-page-turbo.runtime.prod.js`) -> Impact: **1440.3** | LOC: 1291
- `handle_well_known_function_call` **(Many-Argument Workhorses)** (@ `turbopack/crates/turbopack-ecmascript/src/references/mod.rs`) -> Impact: **960.3** | LOC: 1133
- `renderToHTMLImpl` **(Many-Argument Workhorses)** (@ `packages/next/src/server/render.tsx`) -> Impact: **768.7** | LOC: 1154
- `createHotReloaderTurbopack` **(Many-Argument Workhorses)** (@ `packages/next/src/server/dev/hot-reloader-turbopack.ts`) -> Impact: **681.5** | LOC: 1565
- `createPatchedFetcher` **(Many-Argument Workhorses)** (@ `packages/next/src/server/lib/patch-fetch.ts`) -> Impact: **649.7** | LOC: 1043
- `fetch` **(Many-Argument Workhorses)** (@ `packages/next/src/server/lib/patch-fetch.ts`) -> Impact: **648.7** | LOC: 1022
  * *Intent:* // Create the patched fetch function.
- `assignDefaultsAndValidate` **(Many-Argument Workhorses)** (@ `packages/next/src/server/config.ts`) -> Impact: **645.1** | LOC: 1186
  * *Intent:* /** * Assigns defaults to the user config and validates the config. * * @param dir - The directory of the project. * @param userConfig - The user conf...
- `getResolveRoutes` **(Many-Argument Workhorses)** (@ `packages/next/src/server/lib/router-utils/resolve-routes.ts`) -> Impact: **628.7** | LOC: 879
- `prepare` **(Many-Argument Workhorses)** (@ `turbopack/crates/turbopack-ecmascript/tests/benches/app-page-turbo.runtime.prod.js`) -> Impact: **592.5** | LOC: 729
- `cache` **(Many-Argument Workhorses)** (@ `packages/next/src/server/use-cache/use-cache-wrapper.ts`) -> Impact: **568.2** | LOC: 1028

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `turbopack/crates/turbopack-ecmascript/tests/benches` | 2 | 51795.8 | 92.8% | 0.0% |
| `packages/next/src/compiled/@edge-runtime/primitives` | 24 | 29169.98 | 16.46% | 16.69% |
| `test/development/acceptance-app` | 19 | 17467.34 | 13.34% | 0.0% |
| `test/production/standalone-mode/required-server-files` | 14 | 15973.92 | 9.41% | 0.0% |
| `test/development/app-dir/typed-env` | 6 | 15134.26 | 0.0% | 0.0% |
| `test/integration/env-config/app` | 5 | 15007.74 | 0.0% | 0.0% |
| `test/development/acceptance` | 11 | 13761.04 | 11.83% | 0.0% |
| `packages/next/src/server` | 56 | 10097.17 | 27.47% | 8.34% |
| `packages/next/src/server/app-render` | 67 | 9703.32 | 25.85% | 7.25% |
| `crates/next-api/src` | 25 | 6731.94 | 29.1% | 5.62% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `packages/next/src/compiled/@edge-runtime/cookies/index.d.ts` -> **100.0%** Exposure
- `packages/next/src/experimental/testing/server/config-testing-utils.test.ts` -> **100.0%** Exposure
- `turbopack/crates/turbo-tasks/src/task/task_input.rs` -> **100.0%** Exposure
- `turbopack/crates/turbo-tasks/src/trace.rs` -> **100.0%** Exposure
- `turbopack/crates/turbopack-core/src/loader.rs` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `apps/bundle-analyzer/components/import-chain.tsx` -> **100.0%** Exposure
- `apps/bundle-analyzer/components/treemap-visualizer.tsx` -> **100.0%** Exposure
- `examples/cms-payload/components/RichText/serialize.tsx` -> **100.0%** Exposure
- `examples/i18n-routing-pages/pages/gsp/[slug].tsx` -> **100.0%** Exposure
- `examples/with-cloudinary/pages/p/[photoId].tsx` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `turbopack/crates/turbopack-ecmascript/tests/benches/app-page-turbo.runtime.prod.js` -> **80** Orphaned Functions | **56** Duplicates
- `turbopack/crates/turbopack-ecmascript/tests/benches/react-dom-client.development.js` -> **20** Orphaned Functions | **63** Duplicates
- `packages/next/src/compiled/@edge-runtime/primitives/fetch.js` -> **0** Orphaned Functions | **61** Duplicates
- `packages/next/src/compiled/@edge-runtime/primitives/load.js` -> **0** Orphaned Functions | **61** Duplicates
- `turbopack/crates/turbo-frozenmap/src/map.rs` -> **0** Orphaned Functions | **41** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `scripts/deploy-docs.sh` -> **100.0%** Exposure
- `examples/with-supertokens/app/config/backend.ts` -> **100.0%** Exposure
- `examples/with-firebase/vercel.json` -> **99.9997%** Exposure
- `examples/with-algolia-react-instantsearch/components/Search.tsx` -> **99.7922%** Exposure
- `test/lib/next-modes/next-start.ts` -> **94.6967%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `115` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `37737` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `turbopack/crates/turbopack-ecmascript/tests/benches/app-page-turbo.runtime.prod.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 16.427)
- **Top Global Matches:** file_cluster_4: 16.427, file_cluster_12: 18.306, file_cluster_6: 19.698
- **Magnitude:** 29549.68 | **LOC:** 30073 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **23**; blast radius 0.038; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (99.0%), Concurrency Surface (formerly Concurrency) (94.8%), Guard Balance (formerly Safety Score) (63.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (5.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `n6` **(Many-Argument Workhorses)** (Impact: 1440.3)
  * `prepare` **(Many-Argument Workhorses)** (Impact: 592.5)
  * `eI` **(Many-Argument Workhorses)** (Impact: 379.4)
  * `n3` **(Many-Argument Workhorses)** (Impact: 356.2)
  * `w` **(Many-Argument Workhorses)** (Impact: 281.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 257 instances
* *Amplified Cascading Flux:* 1944 instances
* *Async & Concurrency (weighted view):* 1844
* *State Mutation (weighted view):* 6773
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4656`, Structural Keywords (return/def/void/export) `structural_boundaries: 5854`, Calls & Signatures With Arguments `args: 2591`, Function Declarations `func_start: 1728`, Class / Struct Declarations `class_start: 42`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 773`, State Mutation `state_mutation: 2885`, Duplicated Logic `duplicate_logic: 56`, Unreferenced Definitions `unreferenced_by_name: 80`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 559`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 364`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 96`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.038
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 5.5e-05
  * `Imports (Out-Degree: 1):` async_hooks, crypto, fs, jsonwebtoken, action-async-storage.external.js, after-task-async-storage.external.js, track-module-loading.external.js, work-async-storage.external.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `turbopack/crates/turbopack-ecmascript/tests/benches/react-dom-client.development.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.207)
- **Top Global Matches:** file_cluster_4: 7.207, file_cluster_6: 9.895, file_cluster_15: 13.827
- **Magnitude:** 22246.12 | **LOC:** 25669 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.024; role: Isolated/Orphan
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (86.6%), Guard Balance (formerly Safety Score) (62.0%), Concurrency Surface (formerly Concurrency) (18.2%), Connectivity (formerly Api Exposure) (2.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setProp` **(Many-Argument Workhorses)** (Impact: 528.0)
  * `diffHydratedProperties` **(Many-Argument Workhorses)** (Impact: 490.5)
  * `dispatchEventForPluginEventSystem` **(Many-Argument Workhorses)** (Impact: 487.9)
  * `completeWork` **(Many-Argument Workhorses)** (Impact: 474.6)
  * `updateClassComponent` **(Many-Argument Workhorses)** (Impact: 465.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 24 instances
* *Amplified Cascading Flux:* 1602 instances
* *Async & Concurrency (weighted view):* 159
* *State Mutation (weighted view):* 6169
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3891`, Structural Keywords (return/def/void/export) `structural_boundaries: 2730`, Calls & Signatures With Arguments `args: 1015`, Function Declarations `func_start: 938`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 140`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 2965`, Duplicated Logic `duplicate_logic: 63`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 39`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 186`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 62`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` react, react-dom, scheduler
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/next/src/compiled/@edge-runtime/primitives/load.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 11.836)
- **Top Global Matches:** file_cluster_4: 11.836, file_cluster_12: 14.283, file_cluster_15: 14.652
- **Magnitude:** 14556.04 | **LOC:** 18714 | **CtrlFlow:** 21.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **27**; blast radius 0.082; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.1%), Concurrency Surface (formerly Concurrency) (84.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 92.4905% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getEncoding` **(Compute Cores)** (Impact: 340.5)
  * `httpNetworkFetch` **(Many-Argument Workhorses)** (Impact: 161.1)
  * `constructor` **(Many-Argument Workhorses)** (Impact: 150.5)
  * `constructor` **(Many-Argument Workhorses)** (Impact: 147.3)
    * *Intent:* // https://fetch.spec.whatwg.org/#dom-request
  * `constructor` **(Defensive Guards)** (Impact: 125.0)
    * *Intent:* /** * */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 113 instances
* *Amplified Cascading Flux:* 1386 instances
* *Async & Concurrency (weighted view):* 826
* *State Mutation (weighted view):* 5025
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2790`, Structural Keywords (return/def/void/export) `structural_boundaries: 3115`, Calls & Signatures With Arguments `args: 1267`, Function Declarations `func_start: 945`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 148`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 2253`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 61`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 90`, Async & Concurrency `concurrency: 261`, Imports & Includes `import: 107`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 557`, Documentation Blocks `doc: 114`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 142`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.082
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 9.5e-05
  * `Imports (Out-Degree: 1):` abort-controller.js.text.js, console.js.text.js, events.js.text.js, stream, timers.js.text.js, url.js.text.js, assert, async_hooks...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/next/src/compiled/@edge-runtime/primitives/fetch.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 11.808)
- **Top Global Matches:** file_cluster_4: 11.808, file_cluster_12: 14.276, file_cluster_15: 14.645
- **Magnitude:** 14509.28 | **LOC:** 18583 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 0.024; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.3%), Concurrency Surface (formerly Concurrency) (84.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 92.4474% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getEncoding` **(Compute Cores)** (Impact: 340.5)
  * `httpNetworkFetch` **(Many-Argument Workhorses)** (Impact: 161.1)
  * `constructor` **(Many-Argument Workhorses)** (Impact: 150.5)
  * `constructor` **(Many-Argument Workhorses)** (Impact: 147.3)
    * *Intent:* // https://fetch.spec.whatwg.org/#dom-request
  * `constructor` **(Defensive Guards)** (Impact: 125.0)
    * *Intent:* /** * */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 113 instances
* *Amplified Cascading Flux:* 1386 instances
* *Async & Concurrency (weighted view):* 822
* *State Mutation (weighted view):* 5018
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2786`, Structural Keywords (return/def/void/export) `structural_boundaries: 3112`, Calls & Signatures With Arguments `args: 1261`, Function Declarations `func_start: 940`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 147`, State Mutation `state_mutation: 2246`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 61`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 88`, Async & Concurrency `concurrency: 257`, Imports & Includes `import: 99`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 557`, Documentation Blocks `doc: 114`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 142`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` assert, async_hooks, buffer, console, crypto, diagnostics_channel, events, http...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/development/acceptance/ReactRefreshLogBox.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.356)
- **Top Global Matches:** file_cluster_2: 4.356, file_cluster_10: 4.959, file_cluster_17: 5.725
- **Magnitude:** 6546.81 | **LOC:** 1505 | **CtrlFlow:** 4.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.024; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (27.4%), Complexity Load (formerly Cognitive Load) (8.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 171`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Async & Concurrency `concurrency: 149`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 72`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` development-sandbox, e2e-utils, next-test-utils, outdent, path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/development/acceptance-app/ReactRefreshLogBox.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.8)
- **Top Global Matches:** file_cluster_10: 4.8, file_cluster_2: 4.979, file_cluster_17: 6.192
- **Magnitude:** 6477.68 | **LOC:** 1802 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 25.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.024; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (48.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (21.8%), Complexity Load (formerly Cognitive Load) (10.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 247`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Async & Concurrency `concurrency: 203`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 93`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` development-sandbox, e2e-utils, next-test-utils, outdent, path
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/api-routes-apollo-server-and-client-auth/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/cms-payload/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/convex/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/with-docker-compose/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/with-docker-multi-env/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/with-msw/.env.production` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/with-passport-and-next-connect/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/with-passport/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/with-react-intl/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/with-realm-web/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/with-relay-modern/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/with-sitemap/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `examples/with-zones/home/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/development/app-dir/typed-env/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/development/app-dir/typed-env/.env.local` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/development/app-dir/typed-env/.env.production` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/development/experimental-https-server/certificates/localhost-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/e2e/app-dir/next-image/certificates/localhost-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `examples/with-particles/pages/index.tsx` (TYPESCRIPT) | Magnitude: 4.84 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Variable Declarations (core_var_decl: 24), UI Components (ui_framework: 15), snake_case Names (design_snake_case: 13)
- `test/e2e/app-dir/external-redirect/components/link-accordion.tsx` (TYPESCRIPT) | Magnitude: 7.22 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 7), UI Components (ui_framework: 5), Variable Declarations (core_var_decl: 4)
- `test/e2e/app-dir/prefetch-true-instant/components/link-accordion.tsx` (TYPESCRIPT) | Magnitude: 7.22 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 7), UI Components (ui_framework: 5), Variable Declarations (core_var_decl: 4)
- `test/e2e/app-dir/segment-cache/cdn-cache-busting/components/link-accordion.tsx` (TYPESCRIPT) | Magnitude: 7.22 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 7), UI Components (ui_framework: 5), Variable Declarations (core_var_decl: 4)
- `test/e2e/app-dir/segment-cache/client-params/components/link-accordion.tsx` (TYPESCRIPT) | Magnitude: 7.22 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 7), UI Components (ui_framework: 5), Variable Declarations (core_var_decl: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `test/e2e/app-dir/use-cache-swr/handler.js` (JAVASCRIPT) | Magnitude: 63.54 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Variable Declarations (core_var_decl: 10), Async & Concurrency (concurrency: 9)
- `test/development/typescript-plugin/metadata/app/warn-no-type/generate-metadata/has-type/export-separate-from-next-async-function-expression/layout.tsx` (TYPESCRIPT) | Magnitude: 7.0 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 4), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)
- `packages/next/src/client/tracing/tracer.ts` (TYPESCRIPT) | Magnitude: 55.92 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Branches & Conditionals (branch: 9), Calls & Signatures With Arguments (args: 9)
- `test/e2e/app-dir/static-siblings/components/link-accordion.tsx` (TYPESCRIPT) | Magnitude: 7.22 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 6), UI Components (ui_framework: 5), Variable Declarations (core_var_decl: 4)
- `test/e2e/app-dir/concurrent-navigations/components/link-accordion.tsx` (TYPESCRIPT) | Magnitude: 10.14 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 7), UI Components (ui_framework: 5), Variable Declarations (core_var_decl: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `test/e2e/next-form/basepath/app/forms/button-formaction/page.tsx` (TYPESCRIPT) | Magnitude: 2.88 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Variable Declarations (core_var_decl: 3), snake_case Names (design_snake_case: 3)
- `test/integration/prerender/pages/catchall-explicit/[...slug].js` (JAVASCRIPT) | Magnitude: 15.7 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Async & Concurrency (concurrency: 5), Calls & Signatures With Arguments (args: 4)
- `test/e2e/app-dir/cache-components-errors/fixtures/default/app/use-cache-private-without-suspense/page.tsx` (TYPESCRIPT) | Magnitude: 0.01 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)
- `packages/next/src/server/node-environment-extensions/date.tsx` (TYPESCRIPT) | Magnitude: 14.78 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 6), Function Declarations (func_start: 5)
- `test/production/standalone-mode/required-server-files/required-server-files-i18n.test.ts` (TYPESCRIPT) | Magnitude: 223.32 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 894), Test Assertions (test: 150), Structural Keywords (return/def/void/export) (structural_boundaries: 137), Async & Concurrency (concurrency: 123)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `test/e2e/app-dir/node-worker-threads/app/api/worker-test/route.ts` (TYPESCRIPT) | Magnitude: 16.22 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Async & Concurrency (concurrency: 9), Calls & Signatures With Arguments (args: 7)
- `crates/next-custom-transforms/tests/fixture/server-actions/server-graph/41/output.js` (JAVASCRIPT) | Magnitude: 0.01 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Space Indentation (indent_spaces: 11), Function Declarations (func_start: 5), Async & Concurrency (concurrency: 4)
- `packages/next/src/server/render.tsx` (TYPESCRIPT) | Magnitude: 1317.32 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1252), Branches & Conditionals (branch: 208), Structural Keywords (return/def/void/export) (structural_boundaries: 202), Variable Declarations (core_var_decl: 139)
- `test/e2e/next-font/google-fetch-error.test.ts` (TYPESCRIPT) | Magnitude: 187.86 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Test Assertions (test: 11), Async & Concurrency (concurrency: 11)
- `packages/next/src/next-devtools/userspace/app/errors/use-error-handler.ts` (TYPESCRIPT) | Magnitude: 59.66 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Calls & Signatures With Arguments (args: 12), State Mutation (state_mutation: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `packages/next/src/server/normalizers/request/base-path.ts` (TYPESCRIPT) | Magnitude: 6.86 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 2), Imports & Includes (import: 2)
- `packages/next-codemod/transforms/__testfixtures__/next-async-request-api-dynamic-apis/async-api-24.input.tsx` (TYPESCRIPT) | Magnitude: 5.58 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3), Space Indentation (indent_spaces: 3)
- `test/integration/draft-mode/pages/api/disable.ts` (TYPESCRIPT) | Magnitude: 3.0 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 2), Branches & Conditionals (branch: 1), Calls & Signatures With Arguments (args: 1)
- `test/integration/draft-mode/pages/api/enable.ts` (TYPESCRIPT) | Magnitude: 3.0 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 2), Branches & Conditionals (branch: 1), Calls & Signatures With Arguments (args: 1)
- `turbopack/crates/turbopack-tests/tests/execution/webpack/inner-graph/pure-in-removed/input/import-module.js` (JAVASCRIPT) | Magnitude: 2.5 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Test Assertions (test: 5), Imports & Includes (import: 4), Space Indentation (indent_spaces: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `packages/next-codemod/transforms/__testfixtures__/next-async-request-api-dynamic-apis/generate-metadata-access-api-prop-03.input.tsx` (TYPESCRIPT) | Magnitude: 5.7 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Async & Concurrency (concurrency: 3), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1)
- `packages/next-codemod/transforms/__testfixtures__/next-async-request-api-dynamic-apis/generate-metadata-access-api-prop-03.output.tsx` (TYPESCRIPT) | Magnitude: 6.7 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Async & Concurrency (concurrency: 4), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1)
- `bench/basic-app/benchmark.sh` (SHELL) | Magnitude: 55.78 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Print / Console Output (debug_prints: 18), Variable Declarations (core_var_decl: 17)
- `turbopack/packages/devlow-bench/src/interfaces/compose.ts` (TYPESCRIPT) | Magnitude: 55.56 | Delta: **0.179** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Branches & Conditionals (branch: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `test/development/app-dir/cache-components-dev-warmup/fixtures/with-prefetch-config/app/data-fetching.tsx` (TYPESCRIPT) | Magnitude: 0.04 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Async & Concurrency (concurrency: 18), Calls & Signatures With Arguments (args: 9)
- `test/development/app-dir/cache-components-dev-warmup/fixtures/without-prefetch-config/app/data-fetching.tsx` (TYPESCRIPT) | Magnitude: 0.04 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Async & Concurrency (concurrency: 18), Calls & Signatures With Arguments (args: 9)
- `test/lib/e2e-utils/instant-validation.ts` (TYPESCRIPT) | Magnitude: 64.74 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 107), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Variable Declarations (core_var_decl: 16), Calls & Signatures With Arguments (args: 12)
- `turbopack/crates/turbo-tasks-macros/src/derive/deterministic_hash_macro.rs` (RUST) | Magnitude: 15.66 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Documentation Blocks (doc: 9), Calls & Signatures With Arguments (args: 5)
- `test/integration/app-document-import-order/next.config.js` (JAVASCRIPT) | Magnitude: 17.1 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Short-Circuit Boolean Operators (short_circuit: 3), Variable Declarations (core_var_decl: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `crates/next-core/src/next_font/util.rs` (RUST) | Magnitude: 38.34 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Documentation Blocks (doc: 12), Public / Exported Surface (api: 10)
- `packages/next/src/server/normalizers/locale-route-normalizer.ts` (TYPESCRIPT) | Magnitude: 6.28 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 5), Public / Exported Surface (api: 3), Calls & Signatures With Arguments (args: 2)
- `packages/next-codemod/transforms/cra-to-next.ts` (TYPESCRIPT) | Magnitude: 248.1 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 484), Structural Keywords (return/def/void/export) (structural_boundaries: 64), Branches & Conditionals (branch: 58), Variable Declarations (core_var_decl: 45)
- `packages/next/src/server/route-matcher-providers/helpers/manifest-loaders/server-manifest-loader.ts` (TYPESCRIPT) | Magnitude: 6.24 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 4), Public / Exported Surface (api: 3), Calls & Signatures With Arguments (args: 2)
- `packages/next/src/server/normalizers/absolute-filename-normalizer.ts` (TYPESCRIPT) | Magnitude: 7.36 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 3), Imports & Includes (import: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/eslint-plugin-next/src/index.ts` (TYPESCRIPT) | Magnitude: 19.3 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 81), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Imports & Includes (import: 20), Defensive Checks (assert/try/guards) (safety: 4)
- `turbopack/crates/turbo-tasks/src/task/mod.rs` (RUST) | Magnitude: 25.22 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Public / Exported Surface (api: 10), Imports & Includes (import: 5), Private Scope (private/static/_name) (encapsulation: 4)
- `packages/next/src/server/web/exports/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `packages/next/src/server/web/http.ts` (TYPESCRIPT) | Magnitude: 4.86 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Public / Exported Surface (api: 3), Documentation Blocks (doc: 3)
- `packages/next/src/client/components/navigation.react-server.ts` (TYPESCRIPT) | Magnitude: 9.52 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 8), Imports & Includes (import: 6), Space Indentation (indent_spaces: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `test/e2e/app-dir/webpack-loader-set-environment-variable/next.config.js` (JAVASCRIPT) | Magnitude: 6.2 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Public / Exported Surface (api: 2), State Mutation (state_mutation: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1)
- `test/e2e/app-dir/instant-validation/app/suspense-in-root/static/missing-suspense-in-parallel-route/@slot/default.tsx` (TYPESCRIPT) | Magnitude: 5.58 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Branches & Conditionals (branch: 2), Async & Concurrency (concurrency: 2)
- `packages/next/src/shared/lib/errors/canary-only-config-error.ts` (TYPESCRIPT) | Magnitude: 16.98 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Branches & Conditionals (branch: 3), Short-Circuit Boolean Operators (short_circuit: 3)
- `packages/next-codemod/transforms/__testfixtures__/next-async-request-api-dynamic-apis/async-api-25.input.tsx` (TYPESCRIPT) | Magnitude: 2.3 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `examples/with-passport/pages/api/signup.js` (JAVASCRIPT) | Magnitude: 5.4 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Defensive Checks (assert/try/guards) (safety: 2), Async & Concurrency (concurrency: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `packages/next/src/next-devtools/dev-overlay/components/instant-navs/instant-nav-cookie.ts` (TYPESCRIPT) | Magnitude: 96.0 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 94), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Branches & Conditionals (branch: 27), Variable Declarations (core_var_decl: 18)
- `packages/next/src/client/route-params.ts` (TYPESCRIPT) | Magnitude: 6.27 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 126), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Branches & Conditionals (branch: 37), Calls & Signatures With Arguments (args: 11)
- `apps/bundle-analyzer/components/import-chain.tsx` (TYPESCRIPT) | Magnitude: 267.58 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 442), Variable Declarations (core_var_decl: 118), camelCase Names (design_camel_case: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 74)
- `turbopack/crates/turbopack-cli-utils/src/issue.rs` (RUST) | Magnitude: 352.34 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 477), Structural Keywords (return/def/void/export) (structural_boundaries: 123), Branches & Conditionals (branch: 84), Variable Declarations (core_var_decl: 65)
- `packages/next/src/client/dev/hot-reloader/pages/hot-reloader-pages.ts` (TYPESCRIPT) | Magnitude: 249.2 | Delta: **0.138** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 369), Branches & Conditionals (branch: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 76), Variable Declarations (core_var_decl: 38)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `packages/next/src/next-devtools/dev-overlay/segment-explorer-trie.ts` (TYPESCRIPT) | Magnitude: 76.94 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Variable Declarations (core_var_decl: 24), Calls & Signatures With Arguments (args: 20)
- `packages/next/src/client/app-dir/link.react-server.tsx` (TYPESCRIPT) | Magnitude: 25.04 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Branches & Conditionals (branch: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 11), UI Components (ui_framework: 6)
- `examples/cms-umbraco/lib/api.ts` (TYPESCRIPT) | Magnitude: 58.96 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Variable Declarations (core_var_decl: 25), Async & Concurrency (concurrency: 21)
- `turbopack/crates/turbo-tasks/src/graph/with_future.rs` (RUST) | Magnitude: 15.8 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Generics & Type Parameters (generics: 11), Async & Concurrency (concurrency: 5)
- `examples/with-turso/app/todo-list.tsx` (TYPESCRIPT) | Magnitude: 18.84 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Branches & Conditionals (branch: 6), Async & Concurrency (concurrency: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `scripts/sync-react.js` (JAVASCRIPT) | Magnitude: 339.04 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 534), Branches & Conditionals (branch: 87), Variable Declarations (core_var_decl: 79), Structural Keywords (return/def/void/export) (structural_boundaries: 62)
- `packages/next-codemod/transforms/middleware-to-proxy.ts` (TYPESCRIPT) | Magnitude: 534.74 | Delta: **0.14** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 684), Structural Keywords (return/def/void/export) (structural_boundaries: 120), Variable Declarations (core_var_decl: 96), Branches & Conditionals (branch: 92)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `bench/recursive-delete/run.sh` (SHELL) | Magnitude: 27.76 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Calls & Signatures With Arguments (args: 7), Branches & Conditionals (branch: 6)
- `test/e2e/app-dir/ppr-navigations/search-params/search-params.test.ts` (TYPESCRIPT) | Magnitude: 134.52 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Async & Concurrency (concurrency: 9), Calls & Signatures With Arguments (args: 4)
- `examples/with-gsap/pages/index.tsx` (TYPESCRIPT) | Magnitude: 9.32 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Variable Declarations (core_var_decl: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7), camelCase Names (design_camel_case: 7)
- `test/integration/filesystempublicroutes/test/index.test.ts` (TYPESCRIPT) | Magnitude: 38.14 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Async & Concurrency (concurrency: 15), Variable Declarations (core_var_decl: 14)
- `examples/with-unsplash/styles/global.css` (CSS) | Magnitude: 0.79 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Global State (globals: 3), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `packages/next/src/server/web/spec-extension/adapters/next-request.ts` (TYPESCRIPT) | Magnitude: 75.22 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Branches & Conditionals (branch: 15), Variable Declarations (core_var_decl: 11)
- `packages/create-next-app/helpers/copy.ts` (TYPESCRIPT) | Magnitude: 25.06 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Variable Declarations (core_var_decl: 10), Branches & Conditionals (branch: 8)
- `turbopack/crates/turbopack-tracing/tests/unit.rs` (RUST) | Magnitude: 97.22 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 143), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Decorators, Annotations & Attributes (decorators: 56), Variable Declarations (core_var_decl: 27)
- `packages/next/src/server/lib/server-action-request-meta.ts` (TYPESCRIPT) | Magnitude: 37.38 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 8), camelCase Names (design_camel_case: 8)
- `packages/next/src/server/config-shared.ts` (TYPESCRIPT) | Magnitude: 94.3 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 853), Branches & Conditionals (branch: 336), Documentation Blocks (doc: 208), Structural Keywords (return/def/void/export) (structural_boundaries: 107)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `packages/next/src/server/app-render/app-render.tsx` -> Churn: **82.11%** | Cog Load: 52.4428% | Debt: 21.8422%
- `packages/next/src/server/dev/hot-reloader-turbopack.ts` -> Churn: **64.24%** | Cog Load: 97.1724% | Debt: 20.426%
- `crates/next-api/src/app.rs` -> Churn: **60.37%** | Cog Load: 87.3185% | Debt: 8.3269%
- `packages/next/src/server/base-server.ts` -> Churn: **58.44%** | Cog Load: 88.8016% | Debt: 8.8918%
- `packages/next/src/client/components/router-reducer/fetch-server-response.ts` -> Churn: **58.08%** | Cog Load: 56.4643% | Debt: 17.3498%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `turbopack/crates/turbopack-ecmascript/tests/benches/app-page-turbo.runtime.prod.js` -> **Janka Uryga** (100.0% isolated ownership) | Magnitude: 29549.68
- `test/integration/css-modules/test/index.test.ts` -> **Niklas Mischkulnig** (100.0% isolated ownership) | Magnitude: 4666.36
- `turbopack/crates/turbopack-tracing/tests/node-file-trace/test/unit/webpack-wrapper-strs-namespaces-large/input.js` -> **Niklas Mischkulnig** (100.0% isolated ownership) | Magnitude: 3208.82
- `test/e2e/app-dir/cache-components/cache-components.test.ts` -> **Zack Tanner** (100.0% isolated ownership) | Magnitude: 3068.12
- `test/production/adapter-config/adapter-config.test.ts` -> **JJ Kasper** (85.7% isolated ownership) | Magnitude: 2683.99

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packages/next/src/server/route-modules/app-page/module.ts` -> **Severity: 0.17** (Bridge: 0.0018 * Flux: 96.8268%)
- `packages/next/src/shared/lib/router/router.ts` -> **Severity: 0.077** (Bridge: 0.0008 * Flux: 100.0%)
- `crates/next-api/src/project.rs` -> **Severity: 0.072** (Bridge: 0.0012 * Flux: 57.9163%)
- `packages/next/src/server/next.ts` -> **Severity: 0.071** (Bridge: 0.0008 * Flux: 92.8869%)
- `packages/next/src/shared/lib/image-loader.ts` -> **Severity: 0.069** (Bridge: 0.0007 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `test/lib/e2e-utils/index.ts` -> **Severity: 2.986** (Embedded: 0.0502 * Error Risk: 59.4382%)
- `test/lib/next-modes/base.ts` -> **Severity: 2.431** (Embedded: 0.0474 * Error Risk: 51.3428%)
- `test/lib/next-test-utils.ts` -> **Severity: 2.327** (Embedded: 0.0443 * Error Risk: 52.5137%)
- `test/lib/next-webdriver.ts` -> **Severity: 2.081** (Embedded: 0.0335 * Error Risk: 62.0513%)
- `test/lib/add-redbox-matchers.ts` -> **Severity: 1.666** (Embedded: 0.0262 * Error Risk: 63.6453%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `test/lib/next-test-utils.ts` -> **Severity: 2346.995** (Blast Radius: 25.501 * Doc Risk: 92.0354%)
- `test/lib/next-modes/base.ts` -> **Severity: 1521.361** (Blast Radius: 17.44 * Doc Risk: 87.234%)
- `test/lib/e2e-utils/index.ts` -> **Severity: 1463.367** (Blast Radius: 16.885 * Doc Risk: 86.6667%)
- `test/lib/next-webdriver.ts` -> **Severity: 499.671** (Blast Radius: 11.659 * Doc Risk: 42.8571%)
- `test/lib/browsers/playwright.ts` -> **Severity: 467.077** (Blast Radius: 4.902 * Doc Risk: 95.283%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 4154 literal sites + 229 sites through wrappers = 4383
- **`panics_and_aborts`:** 4163 literal sites + 214 sites through wrappers = 4377

- `logger` (function, debug_prints, primitive): 62 call sites in 10 files -- `.github/actions/next-stats-action/src/util/logger.js`
- `warnInvalidHookAccess` (function, debug_prints, primitive): 60 call sites in 1 files -- `turbopack/crates/turbopack-ecmascript/tests/benches/react-dom-client.development.js`
- `ImageResponse` (function, panics_and_aborts, primitive): 44 call sites in 44 files -- `packages/next/src/server/web/spec-extension/image-response.ts`
- `nextFontError` (function, panics_and_aborts, primitive): 24 call sites in 6 files -- `packages/font/src/next-font-error.ts`
- `fatalMessage` (function, debug_prints, primitive): 12 call sites in 1 files -- `packages/next-codemod/transforms/cra-to-next.ts`
- `fatalMessage` (function, panics_and_aborts, primitive): 12 call sites in 1 files -- `packages/next-codemod/transforms/cra-to-next.ts`
- `cleanImagesDir` (function, debug_prints, primitive): 10 call sites in 1 files -- `test/integration/image-optimizer/test/util.ts`
- `trackMissingSampleErrorAndThrow` (function, panics_and_aborts, primitive): 9 call sites in 2 files -- `packages/next/src/server/app-render/instant-validation/instant-samples.ts`
- `invariant` (function, panics_and_aborts, primitive): 8 call sites in 1 files -- `turbopack/crates/turbopack-tests/tests/snapshot/debug-ids/browser/output/1i9t_crates_turbopack-tests_tests_snapshot_debug-ids_browser_input_index_19boa0e.js`
- `invariant` (function, panics_and_aborts, primitive): 8 call sites in 1 files -- `turbopack/crates/turbopack-tests/tests/snapshot/runtime/default_dev_runtime/output/0rv8_turbopack-tests_tests_snapshot_runtime_default_dev_runtime_input_index_17smy-b.js`
- `invariant` (function, panics_and_aborts, primitive): 8 call sites in 1 files -- `turbopack/crates/turbopack-tests/tests/snapshot/workers/basic/output/1i9t_crates_turbopack-tests_tests_snapshot_workers_basic_input_index_09-gc7x.js`
- `invariant` (function, panics_and_aborts, primitive): 8 call sites in 1 files -- `turbopack/crates/turbopack-tests/tests/snapshot/workers/basic/output/1i9t_crates_turbopack-tests_tests_snapshot_workers_basic_input_worker_0yr5fg0.js`
*(+106 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 159481 call pairs -- scoped 28.2%, unique 0.0%, ambiguous 27.1%, external 44.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 65744 | 27.8% | 0.0% | 28.4% | 43.9% |
| rust | 55134 | 32.4% | 0.0% | 24.8% | 42.8% |
| javascript | 38420 | 23.1% | 0.0% | 28.3% | 48.5% |
| shell | 167 | 8.4% | 0.0% | 0.0% | 91.6% |
| python | 16 | 37.5% | 0.0% | 0.0% | 62.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 14469 source files by call graph, 0 headers by include count, 9366 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `turbopack/packages/devlow-bench/src/describe.ts` | 1661 (+2 possible) | 27 | 4 |
| `turbopack/crates/turbo-tasks/src/manager.rs` | 325 (+18 possible) | 894 | 743 |
| `turbopack/crates/turbopack-ecmascript/src/parse.rs` | 279 (+3 possible) | 661 | 560 |
| `packages/next/src/shared/lib/router/router.ts` | 220 (+64 possible) | 182 | 270 |
| `turbopack/crates/turbo-tasks/src/read_ref.rs` | 135 (+36 possible) | 275 | 187 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| anyhow | 531 | 780 | 0 |
| fs-extra | 201 | 201 | 0 |
| bincode | 174 | 474 | 0 |
| rustc_hash | 142 | 190 | 0 |
| cheerio | 128 | 128 | 0 |
| @/lib | 127 | 163 | 0 |
| swc_core | 126 | 1313 | 0 |
| serde | 113 | 201 | 0 |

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
