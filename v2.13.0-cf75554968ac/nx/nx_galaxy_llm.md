# ARCHITECTURAL_BRIEF: nx
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/nrwl/nx.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 6774 analyzed artifact(s), 789291 LOC.
- **Load-bearing artifact:** `packages/nx/src/generators/tree.ts` -- 133 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `nx-dev/ui-icons/src/index.ts` -- pulls in 142 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `packages/nx/src/ai/set-up-ai-agents/set-up-ai-agents.spec.ts` at magnitude 8421.34 (structural weight, not risk).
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
| Total Artifacts | 10631 |
| Analyzed Artifacts (Scanned) | 6774 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 3857 |
| Total LOC | 789291 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 63.7% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.8128 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0316 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.2693 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 761 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 4370 | 668555 | 64.5% |
| JSON | 1051 | 63939 | 15.5% |
| MARKDOWN | 482 | 0 | 7.1% |
| XML | 184 | 1278 | 2.7% |
| PLAINTEXT | 170 | 6 | 2.5% |
| RUST | 138 | 30721 | 2.0% |
| KOTLIN | 96 | 9381 | 1.4% |
| JAVASCRIPT | 93 | 6809 | 1.4% |
| HTML | 92 | 3422 | 1.4% |
| CSS | 37 | 1252 | 0.5% |
| CSHARP | 25 | 1048 | 0.4% |
| YAML | 23 | 1945 | 0.3% |
| SHELL | 4 | 480 | 0.1% |
| BATCH | 3 | 307 | 0.0% |
| GROOVY | 3 | 78 | 0.0% |
| RUBY | 2 | 31 | 0.0% |
| SWIFT | 1 | 39 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 6768 |
| unknown | unknown | 6 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 38%, Declarative / Non-Code 21%, Large Core Modules (2) 8%, Many-Argument Workhorses Files 6%, Callbacks & Closures Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 6062 | 89.5% |
| Unknown | 6 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 646 | 9.5% |
| Static: Minified & Vendor Opaque Mass | 60 | 0.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 3857*

**Composition by Extension & Reason:**
- `.avif`: 861x Excluded (Unsupported Extension: '.avif'), 132x Excluded (Binary Format Detected)
- `.mdoc`: 497x Excluded (ignored directory: docs)
- `.png`: 495x Excluded (Explicitly Denied Extension: '.png')
- `.webp`: 253x Excluded (Explicitly Denied Extension: '.webp')
- `.snap`: 222x Unsupported Format (.snap)
- `.ts`: 104x Excluded (ignored directory: release), 42x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 14x Excluded (ignored directory: build)
- `no_extension`: 122x Unsupported Format (.undeterminable), 23x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: docs)
- `.ts__tmpl__`: 145x Unsupported Format (.undeterminable)
- `.json`: 116x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 6x Excluded (ignored directory: build), 5x Excluded (ignored directory: release)
- `.tsx`: 58x Excluded (Saturation: Line 12 exceeds 500 chars), 34x Excluded (Saturation: Line 15 exceeds 500 chars), 14x Excluded (Saturation: Line 10 exceeds 500 chars)
- `.md`: 84x Excluded (ignored directory: docs), 28x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 6x Excluded (ignored directory: release)
- `.jpg`: 61x Excluded (Explicitly Denied Extension: '.jpg')
- `.tsx__tmpl__`: 54x Unsupported Format (.undeterminable)
- `.js__tmpl__`: 48x Unsupported Format (.undeterminable)
- `.ts__tpl__`: 38x Unsupported Format (.undeterminable)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 12.4 | 4.3 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 82.3 | 23.6 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 2.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.8 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 17.2 | 6.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 23.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 22.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 92.7 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 10.2 | 1.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 79.8 | 4.4 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 40.1 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1132 | 417 | 0 | `packages/nx/src/tasks-runner/life-cycles/tui-summary-life-cycle.spec.ts` |
| cleanup | 233 | 111 | 0 | `.github/workflows/publish.yml` |
| guards | 12198 | 1831 | 5 | `packages/nx/src/command-line/migrate/migrate.ts` |
| danger | 5324 | 1270 | 2 | `packages/nx/src/native/tui/components/tasks_list.rs` |
| concurrency | 20234 | 1916 | 7 | `packages/js/src/plugins/typescript/plugin.spec.ts` |
| connectivity | 11201 | 3653 | 4 | `nx-dev/ui-icons/src/index.ts` |
| io | 1801 | 411 | 0 | `packages/js/src/utils/assets/copy-assets-handler.spec.ts` |
| crypto | 16 | 16 | 0 | `packages/angular-rspack-compiler/src/compilation/augments.ts` |
| ipc | 97 | 18 | 0 | `astro-docs/fixlinks` |
| time | 342 | 118 | 0 | `packages/nx/src/native/tests/task_history.spec.ts` |
| serialization | 1837 | 417 | 0 | `packages/eslint-plugin/src/rules/dependency-checks.spec.ts` |
| regex | 2324 | 710 | 1 | `astro-docs/fixlinks` |
| events | 2034 | 443 | 0 | `packages/maven/src/plugins/maven-analyzer.spec.ts` |
| tests | 29223 | 1058 | 9 | `packages/angular/src/generators/application/application.spec.ts` |
| docs | 9609 | 1239 | 1 | `packages/nx/src/plugins/js/lock-file/__fixtures__/resolutions-and-patches/yarn.lock.ts` |
| debt | 1580 | 560 | 0 | `graph/migrate/src/lib/migrate.stories.tsx` |
| mutation | 71411 | 3966 | 27 | `packages/nx/src/native/tui/components/tasks_list.rs` |
| dead_code | 563 | 362 | 0 | `packages/dotnet/src/analyzer/analyzer-client.ts` |
| credential | 3067 | 33 | 0 | `packages/nx/src/plugins/js/lock-file/__fixtures__/bun/large-project.bun.lock.ts` |
| threat | 30 | 13 | 0 | `packages/nx/src/plugins/js/lock-file/__fixtures__/resolutions-and-patches/yarn.lock.ts` |
| ml_ai | 546 | 109 | 0 | `packages/maven/batch-runner/src/main/kotlin/dev/nx/maven/runner/MavenHomeDiscovery.kt` |
| ui | 6415 | 372 | 0 | `packages/expo/src/generators/application/files/nx-welcome/not-configured/src/app/App.tsx.template` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `packages/js/src/utils/assets/copy-assets-handler.spec.ts` (Hits: 96)
- `packages/gradle/project-graph/src/test/kotlin/dev/nx/gradle/utils/GitIgnoreClassifierTest.kt` (Hits: 85)
- `packages/js/src/plugins/typescript/util.spec.ts` (Hits: 59)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **tree.ts** (`packages/nx/src/generators/tree.ts`) — 133 inbound connections
2. **project-graph.ts** (`packages/nx/src/config/project-graph.ts`) — 125 inbound connections
3. **package-json.ts** (`packages/nx/src/utils/package-json.ts`) — 123 inbound connections
4. **mock-project-graph.ts** (`packages/nx/src/internal-testing-utils/mock-project-graph.ts`) — 119 inbound connections
5. **nx-json.ts** (`packages/nx/src/config/nx-json.ts`) — 114 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.ts** (`nx-dev/ui-icons/src/index.ts`) — 142 outbound dependencies
2. **native-bindings.js** (`packages/nx/src/native/native-bindings.js`) — 82 outbound dependencies
3. **app.rs** (`packages/nx/src/native/tui/app.rs`) — 70 outbound dependencies
4. **server.ts** (`packages/nx/src/daemon/server/server.ts`) — 58 outbound dependencies
5. **tasks_list.rs** (`packages/nx/src/native/tui/components/tasks_list.rs`) — 55 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `collectFailureDetails` **(Many-Argument Workhorses)** (@ `.github/workflows/nightly/analyze-failures.ts`) -> Impact: **252.1** | LOC: 505
  * *Intent:* /** * Collects detailed failure information for golden projects. * Called by process-result.ts when golden failures exist. * Returns Slack mrkdwn repo...
- `runExecutor` **(Many-Argument Workhorses)** (@ `packages/js/src/executors/release-publish/release-publish.impl.ts`) -> Impact: **222.6** | LOC: 469
- `render` **(Many-Argument Workhorses)** (@ `packages/nx/src/native/tui/components/terminal_pane.rs`) -> Impact: **210.6** | LOC: 500
- `create` **(Many-Argument Workhorses)** (@ `packages/eslint-plugin/src/rules/enforce-module-boundaries.ts`) -> Impact: **209.2** | LOC: 650
- `convertToRspack` **(Many-Argument Workhorses)** (@ `packages/angular/src/generators/convert-to-rspack/convert-to-rspack.ts`) -> Impact: **188.2** | LOC: 404
- `handle_event` **(Many-Argument Workhorses)** (@ `packages/nx/src/native/tui/app.rs`) -> Impact: **185.8** | LOC: 436
- `render_task_table` **(Many-Argument Workhorses)** (@ `packages/nx/src/native/tui/components/tasks_list.rs`) -> Impact: **170.4** | LOC: 392
  * *Intent:* /// Renders the main task table with scrollbar if needed.
- `run` **(Many-Argument Workhorses)** (@ `packages/eslint-plugin/src/rules/enforce-module-boundaries.ts`) -> Impact: **168.5** | LOC: 530
- `requireNative` **(Defensive Guards)** (@ `packages/nx/src/native/native-bindings.js`) -> Impact: **167.1** | LOC: 462
- `createPreset` **(Many-Argument Workhorses)** (@ `packages/workspace/src/generators/preset/preset.ts`) -> Impact: **166.7** | LOC: 354

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `packages/nx/src/ai/set-up-ai-agents` | 4 | 8823.54 | 18.9% | 0.0% |
| `packages/nx/src/utils` | 100 | 5605.77 | 19.06% | 2.68% |
| `packages/nx/src/plugins/js/lock-file/__fixtures__/nextjs` | 4 | 5485.52 | 2.51% | 0.0% |
| `packages/nx/src/plugins/js/lock-file/__fixtures__/auxiliary-packages` | 8 | 5241.96 | 4.53% | 0.0% |
| `packages/nx/src/tasks-runner` | 31 | 5116.4 | 25.44% | 5.34% |
| `packages/nx/src/plugins/js/lock-file/__fixtures__/duplicate-package` | 3 | 5112.66 | 2.42% | 0.0% |
| `packages/nx/src/plugins/js/lock-file/__fixtures__/optional` | 5 | 5077.54 | 3.3% | 0.0% |
| `e2e/dotnet` | 7 | 5064.6 | 0.0% | 0.0% |
| `packages/react-native/src/generators/application/files/app/android/app` | 2 | 5009.94 | 3.06% | 17.98% |
| `packages/devkit/src/utils` | 34 | 4309.63 | 15.71% | 8.27% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `graph/migrate/src/lib/migrate.stories.tsx` -> **100.0%** Exposure
- `graph/ui-project-details/src/lib/target-configuration-details-group-list/target-configuration-details-group-list.stories.tsx` -> **100.0%** Exposure
- `graph/ui-project-details/src/lib/target-configuration-details-header/target-configuration-details-header.stories.tsx` -> **100.0%** Exposure
- `graph/ui-project-details/src/lib/tooltips/atomizer-tooltip.stories.tsx` -> **99.9962%** Exposure
- `packages/angular-rspack/src/lib/plugins/loaders/angular-transform.loader.spec.ts` -> **99.9541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `astro-docs/src/pages/[...slug].md.ts` -> **100.0%** Exposure
- `astro-docs/src/pages/llms-full.txt.ts` -> **100.0%** Exposure
- `astro-docs/src/pages/llms.txt.ts` -> **100.0%** Exposure
- `astro-docs/src/plugins/utils/cnw-generation.ts` -> **100.0%** Exposure
- `astro-docs/src/plugins/utils/core-nx-plugin-generation.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `graph/migrate/src/lib/migrate.stories.tsx` -> **1** Orphaned Functions | **27** Duplicates
- `graph/ui-project-details/src/lib/target-configuration-details-group-list/target-configuration-details-group-list.stories.tsx` -> **0** Orphaned Functions | **12** Duplicates
- `graph/ui-project-details/src/lib/target-configuration-details-header/target-configuration-details-header.stories.tsx` -> **0** Orphaned Functions | **12** Duplicates
- `.github/workflows/e2e-matrix.yml` -> **0** Orphaned Functions | **10** Duplicates
- `packages/nx/src/native/telemetry/mod.rs` -> **9** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `packages/js/src/plugins/jest/start-local-registry.ts` -> **100.0%** Exposure
- `e2e/utils/global-setup.ts` -> **99.9985%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `216` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `12194` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `packages/nx/src/ai/set-up-ai-agents/set-up-ai-agents.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.995)
- **Top Global Matches:** file_cluster_10: 4.995, file_cluster_2: 6.724, file_cluster_13: 7.521
- **Magnitude:** 8421.34 | **LOC:** 1440 | **CtrlFlow:** 7.2% | **Authorship Centralization:** 60.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.076; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (57.4%), Guard Balance (formerly Safety Score) (37.5%), Complexity Load (formerly Cognitive Load) (22.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 181`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 60`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 6`
* *Architecture:* File & Network I/O `io: 4`, Async & Concurrency `concurrency: 123`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 70`, Test Assertions `test: 187`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.076
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` create-tree-with-empty-workspace, tree, json, package-json, clone-ai-config-repo, constants, schema, set-up-ai-agents...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `e2e/dotnet/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.076
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/nx/src/plugins/js/lock-file/__fixtures__/auxiliary-packages/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.076
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/nx/src/plugins/js/lock-file/__fixtures__/duplicate-package/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.076
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/nx/src/plugins/js/lock-file/__fixtures__/nextjs/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.076
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/nx/src/plugins/js/lock-file/__fixtures__/optional/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.076
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/react-native/src/generators/application/files/app/android/app/debug.keystore` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.076
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/js/src/generators/library/library.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.256)
- **Top Global Matches:** file_cluster_10: 4.256, file_cluster_2: 5.789, file_cluster_13: 6.862
- **Magnitude:** 2763.91 | **LOC:** 2582 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 60.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.076; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (43.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (42.9%), Complexity Load (formerly Cognitive Load) (34.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 33 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 395
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 315`, Calls & Signatures With Arguments `args: 163`, Function Declarations `func_start: 113`
* *Risk/State:* State Mutation `state_mutation: 28`
* *Architecture:* Async & Concurrency `concurrency: 230`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 4`, Test Assertions `test: 317`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.076
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` library, schema, devkit, testing, mock-project-graph
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/nx/src/native/tui/components/tasks_list.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.434)
- **Top Global Matches:** file_cluster_12: 8.434, file_cluster_4: 8.881, file_cluster_5: 10.069
- **Magnitude:** 2119.72 | **LOC:** 6606 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 54.5%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **55**; blast radius 0.401; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (80.6%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (61.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (59.3%)
- **Documentation Coverage:** 63.7097% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `render_task_table` **(Many-Argument Workhorses)** (Impact: 170.4)
    * *Intent:* /// Renders the main task table with scrollbar if needed.
  * `draw` **(Many-Argument Workhorses)** (Impact: 142.1)
  * `create_entries_from_display_items` **(Many-Argument Workhorses)** (Impact: 67.5)
    * *Intent:* /// Creates entries from hierarchical display items for the selection manager. /// Returns typed ent...
  * `render_cloud_message` **(Many-Argument Workhorses)** (Impact: 42.1)
    * *Intent:* /// Renders messages received from Nx Cloud
  * `update_task_status` **(Many-Argument Workhorses)** (Impact: 41.0)
    * *Intent:* /// Updates a task's status and marks the list for deferred sorting.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 130 instances
* *State Mutation (weighted view):* 442
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 471`, Structural Keywords (return/def/void/export) `structural_boundaries: 1050`, Calls & Signatures With Arguments `args: 239`, Function Declarations `func_start: 153`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 122`, State Mutation `state_mutation: 182`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* Public / Exported Surface `api: 116`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 89`, Documentation Blocks `doc: 123`, Test Assertions `test: 160`, Locks & Synchronization `sync_locks: 91`, Immutability (const/readonly/final) `immutability_locks: 19`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.401
  * `Betweenness (structural):` 7e-06 | `Closeness (structural):` 0.002307
  * `Imports (Out-Degree: 12):` color_eyre::eyre::Result, crate::native::tasks::types::Task, crate::native::tasks::types::TaskResult, crate::native::tasks::types::TaskTarget, crate::native::tui::action::Action, crate::native::tui::app::Focus, crate::native::tui::components::Component, crate::native::tui::lifecycle::BatchStatus...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `packages/angular/src/generators/convert-to-rspack/convert-to-rspack.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.075)
- **Top Global Matches:** file_cluster_10: 4.075, file_cluster_2: 4.362, file_cluster_17: 5.87
- **Magnitude:** 1633.71 | **LOC:** 1381 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.076; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (97.8%), Guard Balance (formerly Safety Score) (47.8%), Mutation Surface (formerly State Flux) (26.3%), Complexity Load (formerly Cognitive Load) (15.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 93
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 28`
* *Risk/State:* State Mutation `state_mutation: 15`
* *Architecture:* Async & Concurrency `concurrency: 58`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Test Assertions `test: 80`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.076
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` convert-to-rspack, devkit, config-utils, testing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/js/src/plugins/typescript/plugin.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.047)
- **Top Global Matches:** file_cluster_9: 8.047, file_cluster_15: 9.256, file_cluster_2: 9.274
- **Magnitude:** 1611.5 | **LOC:** 7016 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 37.5%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.076; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (67.9%), Guard Balance (formerly Safety Score) (49.0%), Complexity Load (formerly Cognitive Load) (25.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `invokeCreateNodesOnMatchingFiles` **(Many-Argument Workhorses)** (Impact: 13.2)
  * `applyFilesToTempFsAndContext` **(Generic / Templated Code)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 204 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 1329
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 344`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 90`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 123`
* *Architecture:* Async & Concurrency `concurrency: 309`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 259`, Test Assertions `test: 213`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.076
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` plugin, devkit, internal-testing-utils, node:fs, lock-file, workspace-context, picomatch
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/devkit/src/utils/add-plugin.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.012)
- **Top Global Matches:** file_cluster_10: 4.012, file_cluster_2: 5.246, file_cluster_13: 6.29
- **Magnitude:** 1522.05 | **LOC:** 608 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.076; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.8%), Mutation Surface (formerly State Flux) (52.3%), Guard Balance (formerly Safety Score) (48.9%), Complexity Load (formerly Cognitive Load) (25.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Async & Concurrency (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 30`
* *Architecture:* File & Network I/O `io: 6`, Async & Concurrency `concurrency: 27`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 38`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.076
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` add-plugin, devkit-exports, create-tree-with-empty-workspace, tree, json, temp-fs, plugins, package-json
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/create-nx-workspace/bin/create-nx-workspace.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.456)
- **Top Global Matches:** file_cluster_8: 6.456, file_cluster_6: 12.499, file_cluster_4: 20.995
- **Magnitude:** 1474.36 | **LOC:** 2150 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 74.1%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **21**; blast radius 0.109; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.5%), Complexity Load (formerly Cognitive Load) (87.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (79.8%)
- **Documentation Coverage:** 84.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `normalizeArgsMiddleware` **(Many-Argument Workhorses)** (Impact: 93.1)
    * *Intent:* /** * This function is used to normalize the arguments passed to the command. * It would: * - normal...
  * `determineReactOptions` **(Compute Cores)** (Impact: 66.0)
  * `determineAngularOptions` **(Compute Cores)** (Impact: 51.0)
  * `determineStack` **(Compute Cores)** (Impact: 46.2)
  * `determineUnitTestRunner` **(Defensive Guards)** (Impact: 39.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 61 instances
* *Amplified Cascading Flux:* 122 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Async & Concurrency (weighted view):* 441
* *State Mutation (weighted view):* 374
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 287`, Structural Keywords (return/def/void/export) `structural_boundaries: 263`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 130`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 136`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.109
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.000148
  * `Imports (Out-Degree: 16):` package.json, create-workspace, create-workspace-options, prompts, yargs-options, ai-output, is-ci, error-utils...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/nest/src/generators/library/library.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.081)
- **Top Global Matches:** file_cluster_10: 4.081, file_cluster_2: 6.121, file_cluster_13: 7.004
- **Magnitude:** 1373.59 | **LOC:** 697 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.076; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Guard Balance (formerly Safety Score) (39.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (21.6%), Complexity Load (formerly Cognitive Load) (21.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Async & Concurrency (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 35`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Async & Concurrency `concurrency: 71`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 4`, Test Assertions `test: 113`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.076
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` library, devkit, testing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/nx/src/command-line/migrate/migrate.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.174)
- **Top Global Matches:** file_cluster_4: 6.174, file_cluster_16: 9.147, file_cluster_15: 9.474
- **Magnitude:** 1231.94 | **LOC:** 2280 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **38**; blast radius 0.309; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.8%), Mutation Surface (formerly State Flux) (69.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (61.4%), Guard Balance (formerly Safety Score) (50.3%)
- **Documentation Coverage:** 98.8764% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runNxOrAngularMigration` **(Many-Argument Workhorses)** (Impact: 41.4)
  * `populatePackageJsonUpdatesAndGetPackagesToCheck` **(Many-Argument Workhorses)** (Impact: 39.9)
  * `runMigrations` **(Many-Argument Workhorses)** (Impact: 38.4)
  * `filterPackageJsonUpdates` **(Many-Argument Workhorses)** (Impact: 37.0)
  * `generateMigrationsJsonAndUpdatePackageJson` **(Many-Argument Workhorses)** (Impact: 35.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Race Conditions:* 20 instances
* *Amplified Cascading Flux:* 48 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 212
* *State Mutation (weighted view):* 165
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 228`, Structural Keywords (return/def/void/export) `structural_boundaries: 321`, Calls & Signatures With Arguments `args: 119`, Function Declarations `func_start: 78`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 69`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 112`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 86`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.309
  * `Betweenness (structural):` 4.5e-05 | `Closeness (structural):` 0.001447
  * `Imports (Out-Degree: 28):` compat, ngcli-adapter, configuration, misc-interfaces, nx-json, client, format-changed-files-with-prettier-if-available, tree...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/eslint/src/generators/utils/flat-config/ast-utils.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.209)
- **Top Global Matches:** file_cluster_6: 7.209, file_cluster_4: 7.472, file_cluster_15: 14.954
- **Magnitude:** 1186.58 | **LOC:** 2017 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **5**; blast radius 0.34; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (90.1%), Connectivity (formerly Api Exposure) (66.0%), Guard Balance (formerly Safety Score) (53.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (32.8%)
- **Documentation Coverage:** 64.7727% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `removePlugin` **(Many-Argument Workhorses)** (Impact: 110.1)
  * `addCJSImportToFlatConfig` **(Many-Argument Workhorses)** (Impact: 64.5)
  * `replaceOverride` **(Many-Argument Workhorses)** (Impact: 59.2)
    * *Intent:* /** * Finds an override matching the lookup function and applies the update function to it. * Uses p...
  * `generateFlatOverride` **(Many-Argument Workhorses)** (Impact: 58.0)
    * *Intent:* /** * Generates an AST object or spread element representing a modern flat config entry, * based on ...
  * `analyze` **(Compute Cores)** (Impact: 54.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 49 instances
* *State Mutation (weighted view):* 169
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 243`, Structural Keywords (return/def/void/export) `structural_boundaries: 250`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 62`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 71`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.34
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0014
  * `Imports (Out-Degree: 1):` path-utils, devkit, eslint, module, typescript
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `e2e/nx/src/run.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 3.943)
- **Top Global Matches:** file_cluster_10: 3.943, file_cluster_2: 5.994, file_cluster_13: 6.887
- **Magnitude:** 1175.78 | **LOC:** 948 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.076; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (65.7%), Mutation Surface (formerly State Flux) (64.0%), Guard Balance (formerly Safety Score) (44.6%), Complexity Load (formerly Cognitive Load) (6.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 28
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 113`, Calls & Signatures With Arguments `args: 88`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 51`
* *Architecture:* Async & Concurrency `concurrency: 8`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 148`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.076
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` e2e-utils, package-json, path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/nx/src/native/tui/app.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.993)
- **Top Global Matches:** file_cluster_4: 7.993, file_cluster_15: 8.778, file_cluster_0: 9.59
- **Magnitude:** 1030.08 | **LOC:** 2669 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **70**; blast radius 0.136; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (55.6%), Guard Balance (formerly Safety Score) (49.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (48.9%), Mutation Surface (formerly State Flux) (41.9%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_event` **(Many-Argument Workhorses)** (Impact: 185.8)
  * `handle_action` **(Many-Argument Workhorses)** (Impact: 115.4)
  * `with_state` **(Many-Argument Workhorses)** (Impact: 46.7)
    * *Intent:* /// Create a new App with existing shared state (for mode switching) /// /// This constructor is use...
  * `focus_previous` **(Defensive Guards)** (Impact: 30.1)
  * `handle_key_event` **(Defensive Guards)** (Impact: 26.6)
    * *Intent:* /// Forward key events to the currently focused pane, if any.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 258`, Structural Keywords (return/def/void/export) `structural_boundaries: 415`, Calls & Signatures With Arguments `args: 159`, Function Declarations `func_start: 96`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 51`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 46`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 71`, Documentation Blocks `doc: 56`, Locks & Synchronization `sync_locks: 60`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.136
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.001741
  * `Imports (Out-Degree: 23):` color_eyre::eyre::Result, crate::native::ide::nx_console::messaging::NxConsoleMessageConnection, crate::native::pseudo_terminal::pseudo_terminal::ParserArc, crate::native::pseudo_terminal::pseudo_terminal::WriterArc, crate::native::tasks::types::Task, crate::native::tasks::types::TaskResult, crate::native::tui::graph_utils::get_failed_dependencies, crate::native::tui::lifecycle::BatchInfo...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/nx/src/plugins/js/lock-file/__fixtures__/resolutions-and-patches/yarn.lock.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.231)
- **Top Global Matches:** file_cluster_2: 4.231, file_cluster_17: 6.132, file_cluster_15: 7.225
- **Magnitude:** 1023.2 | **LOC:** 54524 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (3.9%), Test Surface (formerly Verification) (2.3%), Connectivity (formerly Api Exposure) (1.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Documentation Blocks `doc: 1258`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.076
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/nx/src/tasks-runner/task-orchestrator.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.701)
- **Top Global Matches:** file_cluster_4: 6.701, file_cluster_16: 11.303, file_cluster_6: 11.372
- **Magnitude:** 1019.54 | **LOC:** 1540 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 52.9%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **34**; blast radius 0.119; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (91.8%), Complexity Load (formerly Cognitive Load) (81.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 95.3488% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runTask` **(Many-Argument Workhorses)** (Impact: 91.1)
  * `completeTasks` **(Many-Argument Workhorses)** (Impact: 47.6)
    * *Intent:* /** * Unified task completion handler for a set of tasks. * - Calls endTasks() lifecycle hook (non-s...
  * `postRunSteps` **(Many-Argument Workhorses)** (Impact: 35.0)
  * `runBatch` **(Many-Argument Workhorses)** (Impact: 34.5)
  * `applyFromCacheOrRunBatch` **(Many-Argument Workhorses)** (Impact: 29.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 33 instances
* *Amplified Cascading Flux:* 50 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 302
* *State Mutation (weighted view):* 159
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 172`, Structural Keywords (return/def/void/export) `structural_boundaries: 235`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 59`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 137`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.119
  * `Betweenness (structural):` 0.000174 | `Closeness (structural):` 0.011696
  * `Imports (Out-Degree: 29):` nx-json, project-graph, task-graph, client, run-commands.impl, hash-task, task-hasher, native...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/eslint/src/generators/convert-to-flat-config/generator.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.102)
- **Top Global Matches:** file_cluster_10: 4.102, file_cluster_2: 5.471, file_cluster_13: 6.611
- **Magnitude:** 953.86 | **LOC:** 1216 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.076; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (45.6%), Complexity Load (formerly Cognitive Load) (35.8%), Mutation Surface (formerly State Flux) (25.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 18 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 195
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 182`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 35`
* *Risk/State:* State Mutation `state_mutation: 33`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 105`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 8`, Test Assertions `test: 136`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.076
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` versions, lint-project, generator, schema, devkit, testing, js-yaml, mock-project-graph
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `e2e/react-native/src/react-native-legacy.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.008)
- **Top Global Matches:** file_cluster_10: 4.008, file_cluster_2: 6.824, file_cluster_13: 7.458
- **Magnitude:** 936.98 | **LOC:** 324 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.076; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (42.0%), Mutation Surface (formerly State Flux) (32.2%), Complexity Load (formerly Cognitive Load) (25.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 58
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 14`
* *Risk/State:* State Mutation `state_mutation: 9`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Async & Concurrency `concurrency: 23`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`, Test Assertions `test: 41`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.076
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` e2e-utils, child_process, path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/js/src/plugins/typescript/plugin.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.668)
- **Top Global Matches:** file_cluster_6: 5.668, file_cluster_4: 9.862, file_cluster_8: 15.315
- **Magnitude:** 922.56 | **LOC:** 1791 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 52.6%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **10**; blast radius 0.247; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.8%), Guard Balance (formerly Safety Score) (55.8%), Connectivity (formerly Api Exposure) (40.2%)
- **Documentation Coverage:** 86.8421% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `buildTscTargets` **(Many-Argument Workhorses)** (Impact: 72.7)
  * `getInputs` **(Many-Argument Workhorses)** (Impact: 68.5)
  * `getOutputs` **(Many-Argument Workhorses)** (Impact: 52.7)
  * `getExternalProjectReferenceTsconfigPatterns` **(Many-Argument Workhorses)** (Impact: 39.2)
    * *Intent:* /** * Collects unique tsconfig paths (relative to their project root) from the * project reference c...
  * `toRelativePaths` **(Many-Argument Workhorses)** (Impact: 31.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 83 instances
* *Async & Concurrency (weighted view):* 14
* *State Mutation (weighted view):* 283
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 188`, Structural Keywords (return/def/void/export) `structural_boundaries: 146`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 117`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 54`, Documentation Blocks `doc: 8`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.247
  * `Betweenness (structural):` 9e-06 | `Closeness (structural):` 0.000924
  * `Imports (Out-Degree: 4):` util, devkit, get-named-inputs, node:fs, node:path, file-hasher, lock-file, cache-directory...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/nx/src/adapter/ngcli-adapter.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.15)
- **Top Global Matches:** file_cluster_4: 7.15, file_cluster_12: 8.424, file_cluster_5: 9.987
- **Magnitude:** 883.12 | **LOC:** 1535 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **35**; blast radius 0.246; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (84.0%), Mutation Surface (formerly State Flux) (83.8%), Guard Balance (formerly Safety Score) (56.9%), Connectivity (formerly Api Exposure) (40.4%)
- **Documentation Coverage:** 93.5484% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `restoreNxTokensInOptions` **(Many-Argument Workhorses)** (Impact: 42.8)
    * *Intent:* /** * Restores Nx tokens in options when possible by comparing new and previous * options. * The fun...
  * `wrapAngularDevkitSchematic` **(Many-Argument Workhorses)** (Impact: 42.5)
  * `write` **(Many-Argument Workhorses)** (Impact: 41.6)
  * `getWrappedWorkspaceNodeModulesArchitectHost` **(Stateful Encapsulated Methods)** (Impact: 29.9)
  * `scheduleTarget` **(Many-Argument Workhorses)** (Impact: 26.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 44 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 62
* *State Mutation (weighted view):* 135
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 179`, Structural Keywords (return/def/void/export) `structural_boundaries: 243`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 47`
* *Architecture:* Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 52`, Imports & Includes `import: 55`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.246
  * `Betweenness (structural):` 2.9e-05 | `Closeness (structural):` 0.001842
  * `Imports (Out-Degree: 23):` generate, executor-utils, misc-interfaces, nx-json, project-graph, schema-utils, workspace-json-project-json, tree...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `e2e/rollup/src/rollup.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 3.624)
- **Top Global Matches:** file_cluster_10: 3.624, file_cluster_2: 4.277, file_cluster_17: 5.763
- **Magnitude:** 873.09 | **LOC:** 354 | **CtrlFlow:** 5.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.076; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (46.5%), Concurrency Surface (formerly Concurrency) (26.1%), Mutation Surface (formerly State Flux) (20.4%), Complexity Load (formerly Cognitive Load) (4.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Async & Concurrency `concurrency: 4`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 19`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.076
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` e2e-utils
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `packages/gradle/project-graph/src/main/kotlin/dev/nx/gradle/utils/CiTargetsUtils.kt` (KOTLIN) | Magnitude: 51.1 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 161), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Closures & Lambdas (closures: 12), Generics & Type Parameters (generics: 11)
- `packages/angular-rspack/src/lib/plugins/tools/render-worker.ts` (TYPESCRIPT) | Magnitude: 0.07 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 111), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Branches & Conditionals (branch: 16), Variable Declarations (core_var_decl: 13)
- `nx-dev/ui-markdoc/src/lib/tags/cards.component.tsx` (TYPESCRIPT) | Magnitude: 50.4 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 197), Variable Declarations (core_var_decl: 48), UI Components (ui_framework: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 29)
- `graph/ui-project-details/src/lib/target-technologies/target-technologies.tsx` (TYPESCRIPT) | Magnitude: 7.86 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 5), Branches & Conditionals (branch: 3)
- `packages/nx/src/native/tasks/utils.rs` (RUST) | Magnitude: 26.82 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Branches & Conditionals (branch: 6), Generics & Type Parameters (generics: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `packages/nx/src/utils/delayed-spinner.ts` (TYPESCRIPT) | Magnitude: 86.94 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Branches & Conditionals (branch: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 12), State Mutation (state_mutation: 11)
- `packages/next/src/generators/application/application.spec.ts` (TYPESCRIPT) | Magnitude: 150.16 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1241), Test Assertions (test: 180), Structural Keywords (return/def/void/export) (structural_boundaries: 128), Variable Declarations (core_var_decl: 109)
- `packages/angular/src/generators/utils/storybook-ast/module-info.ts` (TYPESCRIPT) | Magnitude: 143.02 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 263), Structural Keywords (return/def/void/export) (structural_boundaries: 63), Calls & Signatures With Arguments (args: 34), Variable Declarations (core_var_decl: 34)
- `astro-docs/src/plugins/community-plugins.loader.ts` (TYPESCRIPT) | Magnitude: 59.32 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 91), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 15), Async & Concurrency (concurrency: 8)
- `packages/nx/src/tasks-runner/create-task-graph.spec.ts` (TYPESCRIPT) | Magnitude: 123.22 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3643), Structural Keywords (return/def/void/export) (structural_boundaries: 203), Test Assertions (test: 109), Variable Declarations (core_var_decl: 74)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `packages/nx/src/tasks-runner/life-cycles/task-profiling-life-cycle.ts` (TYPESCRIPT) | Magnitude: 50.72 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Branches & Conditionals (branch: 8), State Mutation (state_mutation: 8)
- `packages/vite/plugins/nx-copy-assets.plugin.ts` (TYPESCRIPT) | Magnitude: 48.44 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Calls & Signatures With Arguments (args: 7), Branches & Conditionals (branch: 6)
- `packages/angular/src/migrations/update-17-1-0/replace-nguniversal-engines.spec.ts` (TYPESCRIPT) | Magnitude: 1.37 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 186), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Test Assertions (test: 28), Async & Concurrency (concurrency: 19)
- `packages/rollup/src/plugins/with-nx/normalize-options.spec.ts` (TYPESCRIPT) | Magnitude: 5.66 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Calls & Signatures With Arguments (args: 13), Test Assertions (test: 12)
- `packages/nx/src/tasks-runner/task-io-service.ts` (TYPESCRIPT) | Magnitude: 44.02 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Public / Exported Surface (api: 14), Calls & Signatures With Arguments (args: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `packages/remix/src/executors/serve/serve.impl.ts` (TYPESCRIPT) | Magnitude: 60.78 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Branches & Conditionals (branch: 14), Calls & Signatures With Arguments (args: 9)
- `packages/docker/src/utils/interpolate-pattern.ts` (TYPESCRIPT) | Magnitude: 33.88 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Branches & Conditionals (branch: 10), Variable Declarations (core_var_decl: 10)
- `packages/nx/src/command-line/show/command-object.ts` (TYPESCRIPT) | Magnitude: 103.6 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 345), Structural Keywords (return/def/void/export) (structural_boundaries: 81), Branches & Conditionals (branch: 32), Async & Concurrency (concurrency: 29)
- `packages/angular/src/executors/unit-test/unit-test.impl.ts` (TYPESCRIPT) | Magnitude: 56.4 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 91), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Imports & Includes (import: 14), Variable Declarations (core_var_decl: 10)
- `packages/gradle/project-graph/src/test/kotlin/dev/nx/gradle/utils/AddTestCiTargetsTest.kt` (KOTLIN) | Magnitude: 31.58 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 270), Variable Declarations (core_var_decl: 122), camelCase Names (design_camel_case: 108), Test Assertions (test: 35)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `examples/angular-rspack/appshell-css/src/app/nested/nested.component.ts` (TYPESCRIPT) | Magnitude: 16.28 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Imports & Includes (import: 2), Variable Declarations (core_var_decl: 2)
- `examples/angular-rspack/ssg-css/src/app/nested/nested.component.ts` (TYPESCRIPT) | Magnitude: 16.28 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Imports & Includes (import: 2), Variable Declarations (core_var_decl: 2)
- `examples/angular-rspack/zoneless-ssg-css/src/app/nested/nested.component.ts` (TYPESCRIPT) | Magnitude: 16.28 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Imports & Includes (import: 2), Variable Declarations (core_var_decl: 2)
- `packages/nx/src/native/utils/ai.rs` (RUST) | Magnitude: 65.16 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 262), Global State (globals: 41), Test Assertions (test: 29), Branches & Conditionals (branch: 26)
- `packages/nx/src/native/tui/utils.rs` (RUST) | Magnitude: 194.28 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 470), Structural Keywords (return/def/void/export) (structural_boundaries: 137), Test Assertions (test: 77), Documentation Blocks (doc: 68)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `packages/gradle/batch-runner/src/main/kotlin/dev/nx/gradle/NxBatchRunner.kt` (KOTLIN) | Magnitude: 11.52 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 9), Variable Declarations (core_var_decl: 6)
- `packages/angular/src/generators/application/lib/add-serve-static-target.ts` (TYPESCRIPT) | Magnitude: 13.32 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 3), Branches & Conditionals (branch: 2)
- `packages/angular/src/generators/application/lib/enable-strict-type-checking.ts` (TYPESCRIPT) | Magnitude: 15.56 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 4), Branches & Conditionals (branch: 3)
- `packages/detox/src/utils/expo-version-utils.ts` (TYPESCRIPT) | Magnitude: 16.52 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Branches & Conditionals (branch: 5), Defensive Checks (assert/try/guards) (safety: 3)
- `packages/nx/src/native/tui/scroll_momentum.rs` (RUST) | Magnitude: 70.5 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), State Mutation (state_mutation: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Branches & Conditionals (branch: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `packages/nx/src/generators/tree.ts` (TYPESCRIPT) | Magnitude: 253.96 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 313), Structural Keywords (return/def/void/export) (structural_boundaries: 72), Branches & Conditionals (branch: 62), Calls & Signatures With Arguments (args: 43)
- `packages/dotnet/analyzer/Utilities/PerfLogger.cs` (CSHARP) | Magnitude: 12.6 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Documentation Blocks (doc: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Private Scope (private/static/_name) (encapsulation: 4)
- `packages/dotnet/analyzer/Utilities/TargetBuilder.Restore.cs` (CSHARP) | Magnitude: 9.64 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Variable Declarations (core_var_decl: 9), PascalCase Names (design_pascal_case: 8), State Mutation (state_mutation: 5)
- `packages/nx/src/native/db/initialize.rs` (RUST) | Magnitude: 136.14 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 355), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Branches & Conditionals (branch: 44), Calls & Signatures With Arguments (args: 34)
- `packages/maven/batch-runner/src/main/kotlin/dev/nx/maven/NxMavenBatchRunner.kt` (KOTLIN) | Magnitude: 24.78 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Math & Scientific Calls (scientific: 23), Variable Declarations (core_var_decl: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `graph/migrate/src/lib/components/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `nx-dev/ui-animations/src/index.ts` (TYPESCRIPT) | Magnitude: 22.16 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 8), Imports & Includes (import: 8)
- `packages/angular/src/generators/ng-add/utilities/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `packages/module-federation/src/plugins/utils/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `nx-dev/ui-common/src/index.ts` (TYPESCRIPT) | Magnitude: 57.84 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 43), Public / Exported Surface (api: 42), Imports & Includes (import: 42)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `packages/angular/src/generators/ngrx/lib/normalize-options.ts` (TYPESCRIPT) | Magnitude: 14.88 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 6), Branches & Conditionals (branch: 4)
- `astro-docs/src/utils/resolve-nx-dev-url.ts` (TYPESCRIPT) | Magnitude: 6.94 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Global State (globals: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Branches & Conditionals (branch: 2)
- `packages/dotnet/analyzer/Utilities/TargetBuilder.Watch.cs` (CSHARP) | Magnitude: 9.64 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Variable Declarations (core_var_decl: 9), PascalCase Names (design_pascal_case: 9), State Mutation (state_mutation: 5)
- `packages/create-nx-workspace/src/utils/ci/setup-ci.ts` (TYPESCRIPT) | Magnitude: 8.78 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Imports & Includes (import: 4), Variable Declarations (core_var_decl: 4)
- `packages/remix/src/generators/resource-route/resource-route.impl.ts` (TYPESCRIPT) | Magnitude: 21.74 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Branches & Conditionals (branch: 6), Imports & Includes (import: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `packages/nx/src/executors/run-commands/running-tasks.ts` (TYPESCRIPT) | Magnitude: 446.04 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 568), Structural Keywords (return/def/void/export) (structural_boundaries: 123), Calls & Signatures With Arguments (args: 75), Branches & Conditionals (branch: 74)
- `packages/module-federation/src/utils/share.ts` (TYPESCRIPT) | Magnitude: 260.34 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 303), Structural Keywords (return/def/void/export) (structural_boundaries: 62), Branches & Conditionals (branch: 56), Variable Declarations (core_var_decl: 33)
- `packages/angular-rspack/src/lib/plugins/i18n-inline-plugin.ts` (TYPESCRIPT) | Magnitude: 124.58 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 205), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Branches & Conditionals (branch: 24), Variable Declarations (core_var_decl: 21)
- `packages/nx/src/project-graph/utils/project-configuration/project-nodes-manager.ts` (TYPESCRIPT) | Magnitude: 292.6 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 241), Branches & Conditionals (branch: 63), State Mutation (state_mutation: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 27)
- `packages/nx/src/command-line/init/implementation/angular/standalone-workspace.ts` (TYPESCRIPT) | Magnitude: 213.6 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 230), Branches & Conditionals (branch: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 27), State Mutation (state_mutation: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `nx-dev/ui-markdoc/src/index.ts` (TYPESCRIPT) | Magnitude: 13.52 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 113), Structural Keywords (return/def/void/export) (structural_boundaries: 63), Imports & Includes (import: 49), Variable Declarations (core_var_decl: 10)
- `packages/devkit/src/utils/config-utils.ts` (TYPESCRIPT) | Magnitude: 94.94 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 81), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Async & Concurrency (concurrency: 27), Branches & Conditionals (branch: 22)
- `nx-dev/util-ai/src/lib/utils.ts` (TYPESCRIPT) | Magnitude: 48.22 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Branches & Conditionals (branch: 12), Public / Exported Surface (api: 10)
- `packages/webpack/src/plugins/nx-webpack-plugin/nx-app-webpack-plugin-options.ts` (TYPESCRIPT) | Magnitude: 28.1 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Branches & Conditionals (branch: 60), Documentation Blocks (doc: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 25)
- `packages/nx/src/project-graph/affected/locators/workspace-projects.ts` (TYPESCRIPT) | Magnitude: 78.26 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Branches & Conditionals (branch: 16), Variable Declarations (core_var_decl: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `packages/js/src/executors/verdaccio/verdaccio.impl.ts` (TYPESCRIPT) | Magnitude: 178.74 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 307), Branches & Conditionals (branch: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Defensive Checks (assert/try/guards) (safety: 32)
- `packages/nx/src/command-line/configure-ai-agents/configure-ai-agents.ts` (TYPESCRIPT) | Magnitude: 257.84 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 402), Structural Keywords (return/def/void/export) (structural_boundaries: 95), Branches & Conditionals (branch: 65), Variable Declarations (core_var_decl: 42)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `graph/client/src/globals.d.ts` (TYPESCRIPT) | Magnitude: 0.86 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 11), Class / Struct Declarations (class_start: 6)
- `packages/nx/src/config/workspace-json-project-json.ts` (TYPESCRIPT) | Magnitude: 27.32 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 96), Branches & Conditionals (branch: 46), Documentation Blocks (doc: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 26)
- `packages/next/typings/image.d.ts` (TYPESCRIPT) | Magnitude: 0.81 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Branches & Conditionals (branch: 2), Public / Exported Surface (api: 2)
- `packages/maven/batch-runner-adapters/maven4/src/main/kotlin/dev/nx/maven/adapter/maven4/CachingResidentMavenInvoker.kt` (KOTLIN) | Magnitude: 12.68 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 10), Imports & Includes (import: 7)
- `packages/webpack/src/executors/webpack/schema.d.ts` (TYPESCRIPT) | Magnitude: 1.39 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Branches & Conditionals (branch: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Public / Exported Surface (api: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `astro-docs/markdoc.config.mjs` (JAVASCRIPT) | Magnitude: 75.5 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 469), Branches & Conditionals (branch: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 8)
- `packages/nx/src/utils/workspace-root.ts` (TYPESCRIPT) | Magnitude: 19.62 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Branches & Conditionals (branch: 6), Calls & Signatures With Arguments (args: 3)
- `packages/nx/src/command-line/exec/exec.ts` (TYPESCRIPT) | Magnitude: 97.54 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 157), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Branches & Conditionals (branch: 32), Variable Declarations (core_var_decl: 20)
- `packages/js/src/utils/compiler-helper-dependency.ts` (TYPESCRIPT) | Magnitude: 74.0 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 126), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Variable Declarations (core_var_decl: 19), Branches & Conditionals (branch: 15)
- `packages/plugin/src/generators/plugin/plugin.ts` (TYPESCRIPT) | Magnitude: 111.16 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 131), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Branches & Conditionals (branch: 14), State Mutation (state_mutation: 12)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `packages/create-nx-workspace/bin/create-nx-workspace.ts` -> Churn: **79.82%** | Cog Load: 87.7358% | Debt: 0.0%
- `packages/create-nx-workspace/src/create-workspace.ts` -> Churn: **69.24%** | Cog Load: 96.5185% | Debt: 0.0%
- `packages/nx/src/tasks-runner/task-orchestrator.ts` -> Churn: **66.35%** | Cog Load: 81.1541% | Debt: 7.866%
- `.github/workflows/ci.yml` -> Churn: **61.44%** | Cog Load: 11.891% | Debt: 98.288%
- `packages/nx/src/daemon/client/client.ts` -> Churn: **54.75%** | Cog Load: 95.6146% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `packages/angular/src/generators/convert-to-rspack/convert-to-rspack.spec.ts` -> **Leosvel Pérez Espinosa** (100.0% isolated ownership) | Magnitude: 1633.71
- `packages/nest/src/generators/library/library.spec.ts` -> **Colum Ferry** (100.0% isolated ownership) | Magnitude: 1373.59
- `packages/eslint/src/generators/convert-to-flat-config/generator.spec.ts` -> **Leosvel Pérez Espinosa** (100.0% isolated ownership) | Magnitude: 953.86
- `e2e/react-native/src/react-native-legacy.test.ts` -> **Colum Ferry** (100.0% isolated ownership) | Magnitude: 936.98
- `packages/react/src/generators/library/library.spec.ts` -> **Leosvel Pérez Espinosa** (100.0% isolated ownership) | Magnitude: 725.46

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packages/nx/src/daemon/client/client.ts` -> **Severity: 0.201** (Bridge: 0.0021 * Flux: 97.336%)
- `packages/nx/src/utils/output.ts` -> **Severity: 0.091** (Bridge: 0.0013 * Flux: 70.1262%)
- `packages/nx/src/generators/tree.ts` -> **Severity: 0.088** (Bridge: 0.0009 * Flux: 99.6271%)
- `packages/nx/src/utils/package-json.ts` -> **Severity: 0.072** (Bridge: 0.0007 * Flux: 100.0%)
- `packages/nx/src/tasks-runner/run-command.ts` -> **Severity: 0.07** (Bridge: 0.0007 * Flux: 97.0887%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/nx/src/utils/workspace-root.ts` -> **Severity: 4.01** (Embedded: 0.0793 * Error Risk: 50.5714%)
- `packages/nx/src/utils/fileutils.ts` -> **Severity: 3.743** (Embedded: 0.0774 * Error Risk: 48.3666%)
- `packages/nx/src/config/workspace-json-project-json.ts` -> **Severity: 3.695** (Embedded: 0.07 * Error Risk: 52.7912%)
- `packages/nx/src/generators/tree.ts` -> **Severity: 3.68** (Embedded: 0.0675 * Error Risk: 54.5202%)
- `packages/nx/src/config/nx-json.ts` -> **Severity: 3.583** (Embedded: 0.0778 * Error Risk: 46.0698%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `packages/nx/src/config/nx-json.ts` -> **Severity: 1445.9** (Blast Radius: 14.459 * Doc Risk: 100.0%)
- `packages/nx/src/utils/workspace-root.ts` -> **Severity: 730.85** (Blast Radius: 14.617 * Doc Risk: 50.0%)
- `packages/nx/src/utils/package-json.ts` -> **Severity: 627.986** (Blast Radius: 9.043 * Doc Risk: 69.4444%)
- `packages/nx/src/config/project-graph.ts` -> **Severity: 604.5** (Blast Radius: 6.045 * Doc Risk: 100.0%)
- `packages/nx/src/utils/fileutils.ts` -> **Severity: 599.73** (Blast Radius: 19.991 * Doc Risk: 30.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1006 literal sites + 57 sites through wrappers = 1063
- **`panics_and_aborts`:** 1541 literal sites + 5 sites through wrappers = 1546

- `log` (function, debug_prints, primitive): 44 call sites in 1 files -- `tools/update-repos/src/update-repo.ts`
- `log` (function, debug_prints, primitive): 10 call sites in 1 files -- `tools/update-repos/src/setup-repos.ts`
- `handleTermination` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `packages/js/src/executors/tsc/tsc.batch-impl.ts`
- `restoreTerminal` (function, debug_prints, primitive): 2 call sites in 1 files -- `packages/nx/src/tasks-runner/run-command.ts`
- `echo` (function, debug_prints, primitive): 1 call sites in 1 files -- `packages/devkit/src/utils/convert-nx-executor.spec.ts`
- `getLegacyPaths` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `tools/documentation/create-embeddings/src/main.mts`
- `throwInvalidInvocation` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `packages/nx/src/command-line/generate/generate.ts`
- `validatePlugin` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `packages/plugin/src/generators/e2e-project/e2e.ts`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 68644 call pairs -- scoped 23.0%, unique 0.2%, ambiguous 14.6%, external 62.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 55896 | 23.1% | 0.0% | 16.7% | 60.2% |
| rust | 9338 | 25.8% | 0.0% | 5.6% | 68.6% |
| kotlin | 2580 | 13.3% | 4.4% | 4.2% | 78.1% |
| javascript | 471 | 8.7% | 0.0% | 13.6% | 77.7% |
| csharp | 153 | 40.5% | 0.0% | 2.0% | 57.5% |
| html | 106 | 5.7% | 0.0% | 0.0% | 94.3% |
| shell | 70 | 32.9% | 0.0% | 0.0% | 67.1% |
| ruby | 19 | 0.0% | 0.0% | 0.0% | 100.0% |
| swift | 9 | 22.2% | 0.0% | 0.0% | 77.8% |
| groovy | 2 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 2882 source files by call graph, 0 headers by include count, 3892 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/nx/src/utils/git-utils.ts` | 638 (+1 possible) | 877 | 536 |
| `nx-dev/feature-package-schema-viewer/src/lib/examples.ts` | 491 | 640 | 503 |
| `packages/angular/src/utils/file-change-recorder.ts` | 359 | 430 | 450 |
| `e2e/utils/create-project-utils.ts` | 158 (+31 possible) | 18 | 9 |
| `e2e/utils/command-utils.ts` | 86 (+93 possible) | 4 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @nx/devkit | 1750 | 2517 | 0 |
| @nx/js | 351 | 526 | 0 |
| @nx/e2e-utils | 195 | 195 | 0 |
| @rspack/core | 77 | 77 | 0 |
| @nx/eslint | 76 | 117 | 0 |
| @phenomnomnominal/tsquery | 76 | 76 | 0 |
| @angular/core | 69 | 69 | 0 |
| @heroicons/react | 69 | 73 | 0 |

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
