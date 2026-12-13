# ARCHITECTURAL_BRIEF: storybook
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/storybookjs/storybook.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 4694 analyzed artifact(s), 353390 LOC.
- **Load-bearing artifact:** `code/core/src/types/index.ts` -- 615 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `code/core/src/components/index.ts` -- pulls in 77 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `code/core/src/common/js-package-manager/JsPackageManagerFactory.test.ts` at magnitude 6937.58 (structural weight, not risk).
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
| Total Artifacts | 5516 |
| Analyzed Artifacts (Scanned) | 4694 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 822 |
| Total LOC | 353390 |
| Volatility Index | 0.009 |
| % Scanned of codebase = | 85.1% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6865 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1233 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 12.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 6.2706 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 445 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 2860 | 294191 | 60.9% |
| MARKDOWN | 961 | 0 | 20.5% |
| JAVASCRIPT | 308 | 46200 | 6.6% |
| JSON | 232 | 5299 | 4.9% |
| HTML | 149 | 4635 | 3.2% |
| PLAINTEXT | 79 | 1 | 1.7% |
| CSS | 49 | 1396 | 1.0% |
| YAML | 34 | 1610 | 0.7% |
| XML | 18 | 13 | 0.4% |
| SHELL | 4 | 45 | 0.1% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 4693 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 43%, Declarative / Non-Code 17%, Callbacks & Closures Files 14%, Large Core Modules (2) 7%, Generic / Templated Code Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 3639 | 77.5% |
| Unknown | 1 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1039 | 22.1% |
| Static: Minified & Vendor Opaque Mass | 15 | 0.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 822*

**Composition by Extension & Reason:**
- `.png`: 213x Excluded (Explicitly Denied Extension: '.png')
- `.snapshot`: 104x Excluded (Unsupported Extension: '.snapshot'), 23x Unsupported Format (.snapshot)
- `.ts`: 86x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 25x Excluded (ignored directory: release), 7x Excluded (ignored directory: build)
- `.md`: 31x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 21x Excluded (ignored directory: docs), 1x Excluded (Lexical Monotony: High structural repetition detected in 5720 LOC)
- `no_extension`: 32x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 12x Unsupported Format (.undeterminable), 1x Excluded (Unsupported Extension: '.code-workspace')
- `.pug`: 37x Excluded (Unsupported Extension: '.pug'), 7x Unsupported Format (.pug)
- `.mp4`: 37x Excluded (Explicitly Denied Extension: '.mp4')
- `.json`: 27x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Excluded (ignored directory: .vscode)
- `.mdx`: 3x Excluded (Saturation: Line 3 exceeds 500 chars), 2x Excluded (Saturation: Line 27 exceeds 500 chars), 2x Excluded (Saturation: Line 8 exceeds 500 chars)
- `.yml`: 12x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 1242 LOC), 1x Excluded (Machine-Generated Source Code Signature: 1159 LOC)
- `.tsx`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 84 exceeds 500 chars), 1x Excluded (Saturation: Line 8 exceeds 500 chars)
- `.lock`: 11x Excluded (Unsupported Extension: '.lock'), 2x Unsupported Format (.lock)
- `.snap`: 9x Unsupported Format (.snap), 4x Excluded (Unsupported Extension: '.snap')
- `.gif`: 12x Excluded (Explicitly Denied Extension: '.gif')
- `.js`: 10x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 13.0 | 5.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 83.0 | 23.0 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 5.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.7 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 22.7 | 20.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 22.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 16.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 11.7 | 0.4 | 0.1 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 80.3 | 10.6 | 11.8 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 48.0 | 42.1 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1857 | 569 | 1 | `test-storybooks/ember-cli/ember-output/assets/vendor.js` |
| cleanup | 222 | 81 | 0 | `test-storybooks/ember-cli/ember-output/assets/vendor.js` |
| guards | 6382 | 1124 | 3 | `test-storybooks/ember-cli/ember-output/assets/vendor.js` |
| danger | 5342 | 1082 | 2 | `test-storybooks/ember-cli/ember-output/assets/vendor.js` |
| concurrency | 13436 | 1039 | 6 | `code/core/src/preview-api/modules/preview-web/PreviewWeb.test.ts` |
| connectivity | 10002 | 2746 | 5 | `code/core/src/components/index.ts` |
| io | 591 | 210 | 0 | `code/core/src/cli/AddonVitestService.test.ts` |
| crypto | 6 | 5 | 0 | `code/core/src/telemetry/one-way-hash.ts` |
| ipc | 4 | 2 | 0 | `test-storybooks/ember-cli/ember-output/assets/vendor.js` |
| time | 127 | 69 | 0 | `test-storybooks/ember-cli/ember-output/assets/vendor.js` |
| serialization | 414 | 225 | 0 | `test-storybooks/ember-cli/ember-output/assets/vendor.js` |
| regex | 1701 | 477 | 1 | `test-storybooks/ember-cli/ember-output/assets/vendor.js` |
| events | 2019 | 491 | 1 | `code/core/src/preview-api/modules/preview-web/PreviewWeb.test.ts` |
| tests | 15581 | 619 | 3 | `code/core/src/preview-api/modules/preview-web/PreviewWeb.test.ts` |
| docs | 4066 | 772 | 1 | `test-storybooks/ember-cli/ember-output/assets/vendor.js` |
| debt | 1349 | 387 | 0 | `test-storybooks/ember-cli/ember-output/assets/vendor.js` |
| mutation | 54856 | 2816 | 24 | `test-storybooks/ember-cli/ember-output/assets/vendor.js` |
| dead_code | 731 | 381 | 0 | `test-storybooks/ember-cli/ember-output/assets/vendor.js` |
| credential | 10 | 7 | 0 | `code/core/src/telemetry/storybook-metadata.test.ts` |
| threat | 18 | 10 | 0 | `code/core/src/manager-api/tests/shortcut.test.js` |
| ml_ai | 255 | 76 | 0 | `code/core/src/components/components/Select/Select.tsx` |
| ui | 7296 | 769 | 3 | `code/core/src/components/components/Modal/Modal.stories.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `code/core/src/cli/AddonVitestService.test.ts` (Hits: 19)
- `code/core/src/cli/globalSettings.test.ts` (Hits: 13)
- `code/core/src/common/utils/write-file-with-retry.test.ts` (Hits: 13)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.ts** (`code/core/src/types/index.ts`) — 615 inbound connections
2. **index.ts** (`code/core/src/test/index.ts`) — 272 inbound connections
3. **index.ts** (`code/core/src/theming/index.ts`) — 268 inbound connections
4. **index.ts** (`code/core/src/common/index.ts`) — 207 inbound connections
5. **index.ts** (`code/core/src/node-logger/index.ts`) — 181 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.ts** (`code/core/src/components/index.ts`) — 77 outbound dependencies
2. **index.ts** (`code/core/src/common/index.ts`) — 47 outbound dependencies
3. **doc-blocks.mdx** (`docs/writing-docs/doc-blocks.mdx`) — 39 outbound dependencies
4. **index.mdx** (`docs/writing-tests/integrations/vitest-addon/index.mdx`) — 33 outbound dependencies
5. **frameworks-feature-support.mdx** (`docs/configure/integration/frameworks-feature-support.mdx`) — 32 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `init` **(Defensive Guards)** (@ `code/core/src/manager-api/modules/stories.ts`) -> Impact: **334.8** | LOC: 869
- `EmberRouter` **(Compute Cores)** (@ `test-storybooks/ember-cli/ember-output/assets/vendor.js`) -> Impact: **279.6** | LOC: 869
  * *Intent:* */
- `parse` **(I/O & Config Routines)** (@ `code/core/src/csf-tools/CsfFile.ts`) -> Impact: **187.3** | LOC: 546
- `storyToCsfFactory` **(Many-Argument Workhorses)** (@ `code/lib/cli-storybook/src/codemod/helpers/story-to-csf-factory.ts`) -> Impact: **177.1** | LOC: 494
- `Route` **(Many-Argument Workhorses)** (@ `test-storybooks/ember-cli/ember-output/assets/vendor.js`) -> Impact: **169.8** | LOC: 1387
  * *Intent:* */
- `getCodeSnippet` **(Many-Argument Workhorses)** (@ `code/renderers/react/src/componentManifest/generateCodeSnippet.ts`) -> Impact: **159.6** | LOC: 272
- `Router` **(I/O & Config Routines)** (@ `test-storybooks/ember-cli/ember-output/assets/vendor.js`) -> Impact: **155.8** | LOC: 717
- `RehydrateBuilder` **(Compute Cores)** (@ `test-storybooks/ember-cli/ember-output/assets/vendor.js`) -> Impact: **148.2** | LOC: 362
- `esmWalker` **(Defensive Guards)** (@ `code/core/src/mocking-utils/esmWalker.ts`) -> Impact: **145.8** | LOC: 180
  * *Intent:* /** Same logic from @vue/compiler-core & @vue/compiler-sfc Except this is using acorn AST */
- `configToCsfFactory` **(Many-Argument Workhorses)** (@ `code/lib/cli-storybook/src/codemod/helpers/config-to-csf-factory.ts`) -> Impact: **142.9** | LOC: 259

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `code/renderers/react/src/componentManifest/componentMeta` | 14 | 16943.29 | 25.09% | 0.0% |
| `code/core/src/common/js-package-manager` | 18 | 9704.34 | 16.75% | 1.46% |
| `__monolith__` | 17 | 5248.86 | 0.32% | 0.0% |
| `code/e2e-tests` | 23 | 4092.75 | 75.01% | 9.24% |
| `code/core/src/preview-api/modules/preview-web` | 17 | 3768.97 | 36.87% | 3.66% |
| `test-storybooks/ember-cli/ember-output/assets` | 4 | 3758.17 | 34.13% | 11.71% |
| `code/core/src/manager/components/sidebar` | 63 | 3602.8 | 14.57% | 12.17% |
| `code/core/src/cli` | 17 | 3509.82 | 25.32% | 3.78% |
| `code/lib/cli-storybook/src/automigrate/fixes` | 42 | 3508.63 | 25.4% | 0.23% |
| `code/core/src/manager-api/modules` | 16 | 2805.0 | 26.19% | 3.87% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/workflows/generate-sandboxes.yml` -> **100.0%** Exposure
- `code/core/src/components/components/ToggleButton/ToggleButton.stories.tsx` -> **100.0%** Exposure
- `code/core/src/core-server/utils/save-story/mocks/csf-variances.stories.tsx` -> **100.0%** Exposure
- `code/frameworks/react-native-web-vite/template/cli/ts/Header.stories.tsx` -> **100.0%** Exposure
- `code/frameworks/react-native-web-vite/template/cli/js/Header.stories.jsx` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `code/addons/links/src/react/components/link.tsx` -> **100.0%** Exposure
- `code/addons/pseudo-states/src/preview/splitSelectors.ts` -> **100.0%** Exposure
- `code/addons/vitest/src/components/Description.tsx` -> **100.0%** Exposure
- `code/builders/builder-vite/src/utils/build-module-graph.ts` -> **100.0%** Exposure
- `code/builders/builder-vite/src/utils/vite-features.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test-storybooks/ember-cli/ember-output/assets/vendor.js` -> **59** Orphaned Functions | **181** Duplicates
- `code/core/src/manager-api/tests/refs.test.ts` -> **0** Orphaned Functions | **33** Duplicates
- `code/core/src/instrumenter/instrumenter.test.ts` -> **3** Orphaned Functions | **26** Duplicates
- `code/addons/docs/src/blocks/controls/react-editable-json-tree/JsonNodes.tsx` -> **0** Orphaned Functions | **18** Duplicates
- `.github/workflows/generate-sandboxes.yml` -> **0** Orphaned Functions | **16** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `16` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `6869` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `code/core/src/common/js-package-manager/JsPackageManagerFactory.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.089)
- **Top Global Matches:** file_cluster_10: 5.089, file_cluster_2: 7.71, file_cluster_13: 8.029
- **Magnitude:** 6937.58 | **LOC:** 361 | **CtrlFlow:** 35.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.087; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (34.4%), Concurrency Surface (formerly Concurrency) (28.3%), Complexity Load (formerly Cognitive Load) (22.9%), Mutation Surface (formerly State Flux) (16.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 4`
* *Architecture:* Async & Concurrency `concurrency: 4`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Test Assertions `test: 46`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` command.ts, BUNProxy.ts, JsPackageManagerFactory.ts, NPMProxy.ts, PNPMProxy.ts, Yarn1Proxy.ts, Yarn2Proxy.ts, index.ts...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/renderers/react/src/componentManifest/componentMeta/componentMetaExtractor.props.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.288)
- **Top Global Matches:** file_cluster_10: 4.288, file_cluster_2: 6.018, file_cluster_13: 6.769
- **Magnitude:** 4617.24 | **LOC:** 756 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.087; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (49.8%), Complexity Load (formerly Cognitive Load) (19.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 72`, Class / Struct Declarations `class_start: 35`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 72`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 4`, Test Assertions `test: 83`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` componentMetaExtractor.test-helpers.ts, ts-dedent, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test-storybooks/ember-cli/ember-output/assets/vendor.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 14.998)
- **Top Global Matches:** file_cluster_12: 14.998, file_cluster_4: 15.007, file_cluster_15: 15.706
- **Magnitude:** 3749.49 | **LOC:** 61094 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 2.255; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.8%), Complexity Load (formerly Cognitive Load) (66.0%)
- **Documentation Coverage:** 74.0145% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `EmberRouter` **(Compute Cores)** (Impact: 279.6)
    * *Intent:* */
  * `Route` **(Many-Argument Workhorses)** (Impact: 169.8)
    * *Intent:* */
  * `Router` **(I/O & Config Routines)** (Impact: 155.8)
  * `RehydrateBuilder` **(Compute Cores)** (Impact: 148.2)
  * `Meta` **(Compute Cores)** (Impact: 128.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 70 instances
* *Amplified Cascading Flux:* 3792 instances
* *Async & Concurrency (weighted view):* 500
* *State Mutation (weighted view):* 14604
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4599`, Structural Keywords (return/def/void/export) `structural_boundaries: 9183`, Calls & Signatures With Arguments `args: 4466`, Function Declarations `func_start: 5591`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 444`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 7020`, Commented-Out Code `dead_code: 15`, TODO / Stub Markers `planned_debt: 90`, FIXME / HACK Markers `fragile_debt: 16`, Duplicated Logic `duplicate_logic: 181`, Unreferenced Definitions `unreferenced_by_name: 59`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 150`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 195`, Documentation Blocks `doc: 1182`, Test Assertions `test: 5`, Immutability (const/readonly/final) `immutability_locks: 31`, Resource Cleanup (close/free/dispose) `cleanup: 62`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.255
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.086598
  * `Imports (Out-Degree: 0):` ember, bar, exports, main
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `code/renderers/react/src/componentManifest/componentMeta/componentMetaExtractor.detection.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.673)
- **Top Global Matches:** file_cluster_10: 4.673, file_cluster_2: 7.155, file_cluster_13: 7.587
- **Magnitude:** 2717.44 | **LOC:** 338 | **CtrlFlow:** 10.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.087; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (45.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 58`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Test Assertions `test: 66`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` componentMetaExtractor.test-helpers.ts, ts-dedent, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/core/src/preview-api/modules/preview-web/PreviewWeb.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.897)
- **Top Global Matches:** file_cluster_10: 7.897, file_cluster_12: 8.038, file_cluster_11: 9.808
- **Magnitude:** 2621.6 | **LOC:** 4120 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.087; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (49.3%), Guard Balance (formerly Safety Score) (47.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createAndRenderPreview` **(Generic / Templated Code)** (Impact: 4.9)
  * `openGate` **(Callbacks & Closures)** (Impact: 2.9)
  * `serializeError` **(Callbacks & Closures)** (Impact: 1.6)
  * `gatedImportFn` **(Callbacks & Closures)** (Impact: 1.6)
  * `play` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 339 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 2330
* *State Mutation (weighted view):* 201
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 814`, Calls & Signatures With Arguments `args: 326`, Function Declarations `func_start: 189`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 53`, State Mutation `state_mutation: 177`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 635`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 2`, Test Assertions `test: 522`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` index.ts, index.ts, PreviewWeb.mockdata.ts, PreviewWeb.tsx, WebView.ts, global, object, client-logger...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/renderers/react/src/componentManifest/componentMeta/ComponentMetaProject.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.513)
- **Top Global Matches:** file_cluster_10: 4.513, file_cluster_2: 4.737, file_cluster_17: 5.929
- **Magnitude:** 2030.19 | **LOC:** 420 | **CtrlFlow:** 7.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.087; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (70.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (40.4%), Complexity Load (formerly Cognitive Load) (5.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 14`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 18`, Test Assertions `test: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` getComponentImports.ts, componentMetaExtractor.test-helpers.ts, ts-dedent, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/core/src/cli/AddonVitestService.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.721)
- **Top Global Matches:** file_cluster_7: 6.721, file_cluster_12: 8.471, file_cluster_5: 9.154
- **Magnitude:** 1966.28 | **LOC:** 896 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 44.4%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.087; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (48.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (47.8%), Mutation Surface (formerly State Flux) (29.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 167
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 173`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 63`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 47`, State Mutation `state_mutation: 12`
* *Architecture:* File & Network I/O `io: 19`, Async & Concurrency `concurrency: 122`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 175`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` index.ts, AddonVitestService.ts, find, execa, promises, node:os, common, node-logger...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/renderers/react/src/componentManifest/componentMeta/componentMetaExtractor.defaultValue.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.204)
- **Top Global Matches:** file_cluster_10: 4.204, file_cluster_2: 5.639, file_cluster_13: 6.565
- **Magnitude:** 1627.98 | **LOC:** 399 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.087; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (45.6%), Complexity Load (formerly Cognitive Load) (18.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 40`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 3`, Test Assertions `test: 41`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` componentMetaExtractor.test-helpers.ts, ts-dedent, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/addons/docs/src/manifest.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.911)
- **Top Global Matches:** file_cluster_12: 5.911, file_cluster_7: 6.697, file_cluster_5: 7.889
- **Magnitude:** 1588.58 | **LOC:** 461 | **CtrlFlow:** 8.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.087; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (92.4%), Guard Balance (formerly Safety Score) (38.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (12.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (8.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`
* *Architecture:* File & Network I/O `io: 1`, Async & Concurrency `concurrency: 24`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Test Assertions `test: 49`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` manifest, memfs, core-server, types, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/renderers/react/src/componentManifest/componentMeta/componentMetaExtractor.qa.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 3.978)
- **Top Global Matches:** file_cluster_10: 3.978, file_cluster_2: 4.745, file_cluster_17: 5.91
- **Magnitude:** 1516.92 | **LOC:** 605 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.087; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (89.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (43.1%), Complexity Load (formerly Cognitive Load) (5.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 28`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 28`, Test Assertions `test: 36`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` componentMetaExtractor.test-helpers.ts, ts-dedent, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/renderers/react/src/componentManifest/reactDocgen/extractReactDocgenInfo.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.254)
- **Top Global Matches:** file_cluster_2: 3.254, file_cluster_10: 4.711, file_cluster_17: 5.061
- **Magnitude:** 1466.68 | **LOC:** 747 | **CtrlFlow:** 2.8% | **Authorship Centralization:** 66.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.087; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (28.8%), Complexity Load (formerly Cognitive Load) (5.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 6`, Test Assertions `test: 37`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` fixtures.ts, extractReactDocgenInfo.ts, memfs, ts-dedent, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/renderers/react/src/componentManifest/componentMeta/componentMetaExtractor.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.111)
- **Top Global Matches:** file_cluster_8: 5.111, file_cluster_6: 13.697, file_cluster_4: 22.51
- **Magnitude:** 1215.92 | **LOC:** 1728 | **CtrlFlow:** 34.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **3**; blast radius 0.257; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (37.2%)
- **Documentation Coverage:** 42.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolvePropsFromStoryFile` **(Many-Argument Workhorses)** (Impact: 115.3)
    * *Intent:* /** * Resolves the selected component symbol and props type by finding JSX usage of the target * com...
  * `serializeComponentDoc` **(Many-Argument Workhorses)** (Impact: 92.7)
    * *Intent:* // --------------------------------------------------------------------------- // Props type → Compo...
  * `resolveComponentSymbol` **(Many-Argument Workhorses)** (Impact: 75.5)
    * *Intent:* * Normalizes the symbol we get from JSX/member resolution to the declaration symbol that owns the * ...
  * `resolveLiteralValue` **(Many-Argument Workhorses)** (Impact: 75.3)
    * *Intent:* /** * Resolves an expression to its literal string representation. * * For identifiers like `DEFAULT...
  * `extractStaticDefaultProps` **(Many-Argument Workhorses)** (Impact: 70.8)
    * *Intent:* /** * Extracts default values from `Component.defaultProps = {...}` and `static defaultProps = {...}...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 139
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 298`, Structural Keywords (return/def/void/export) `structural_boundaries: 194`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 47`, Commented-Out Code `dead_code: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 7`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 21`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.257
  * `Betweenness (structural):` 0.000809 | `Closeness (structural):` 0.054696
  * `Imports (Out-Degree: 2):` types.ts, utils.ts, typescript
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `code/renderers/react/src/__test__/portable-stories-legacy.test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.275)
- **Top Global Matches:** file_cluster_0: 8.275, file_cluster_10: 8.283, file_cluster_12: 9.243
- **Magnitude:** 1213.51 | **LOC:** 218 | **CtrlFlow:** 12.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.087; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (53.3%), Guard Balance (formerly Safety Score) (39.9%), Mutation Surface (formerly State Flux) (27.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 30
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 2`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 15`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 44`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` index.ts, Button.stories.tsx, Button.tsx, react, react, expect-type, react, preview-api...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/renderers/react/src/__test__/portable-stories.test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.267)
- **Top Global Matches:** file_cluster_10: 7.267, file_cluster_0: 7.742, file_cluster_13: 9.453
- **Magnitude:** 1113.79 | **LOC:** 216 | **CtrlFlow:** 10.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.087; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.8%), Guard Balance (formerly Safety Score) (37.9%), Complexity Load (formerly Cognitive Load) (26.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (14.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* Async & Concurrency `concurrency: 20`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 44`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` index.ts, Button.stories.tsx, Button.tsx, ComponentWithError.stories.tsx, react, react, expect-type, react...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/lib/create-storybook/src/services/FrameworkDetectionService.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.368)
- **Top Global Matches:** file_cluster_7: 6.368, file_cluster_12: 7.898, file_cluster_5: 9.119
- **Magnitude:** 1043.66 | **LOC:** 326 | **CtrlFlow:** 4.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.087; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.6%), Guard Balance (formerly Safety Score) (48.6%), Complexity Load (formerly Cognitive Load) (20.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (14.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 2`
* *Architecture:* Async & Concurrency `concurrency: 28`, Imports & Includes `import: 7`
* *Defense:* Test Assertions `test: 55`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` FrameworkDetectionService.ts, find, common, node-logger, types, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/e2e-tests/addon-docs.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.054)
- **Top Global Matches:** file_cluster_10: 5.054, file_cluster_2: 6.607, file_cluster_13: 7.302
- **Magnitude:** 1036.36 | **LOC:** 292 | **CtrlFlow:** 8.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.087; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (97.9%), Mutation Surface (formerly State Flux) (54.2%), Guard Balance (formerly Safety Score) (43.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 109
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 6`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 64`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 42`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` util.ts, test, process, ts-dedent
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/core/src/manager-api/modules/stories.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.111)
- **Top Global Matches:** file_cluster_12: 9.111, file_cluster_5: 10.233, file_cluster_4: 10.434
- **Magnitude:** 1025.76 | **LOC:** 1254 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 41.2%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **14**; blast radius 0.172; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (68.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (60.0%), Complexity Load (formerly Cognitive Load) (57.8%)
- **Documentation Coverage:** 79.7101% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init` **(Defensive Guards)** (Impact: 334.8)
  * `handler` **(Defensive Guards)** (Impact: 66.2)
  * `selectStory` **(Defensive Guards)** (Impact: 54.6)
  * `updateStory` **(Many-Argument Workhorses)** (Impact: 29.9)
    * *Intent:* // FIXME: is there a bug where filtered stories get added back in on updateStory???
  * `findSiblingStoryId` **(Many-Argument Workhorses)** (Impact: 26.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 22 instances
* *Async & Concurrency (weighted view):* 119
* *State Mutation (weighted view):* 71
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 181`, Structural Keywords (return/def/void/export) `structural_boundaries: 215`, Calls & Signatures With Arguments `args: 100`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 27`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 49`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Documentation Blocks `doc: 33`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.172
  * `Betweenness (structural):` 0.000733 | `Closeness (structural):` 0.073799
  * `Imports (Out-Degree: 14):` events.ts, stories.ts, types.tsx, url.ts, root.tsx, status.ts, statuses.ts, tags.ts...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `code/core/src/csf-tools/CsfFile.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.856)
- **Top Global Matches:** file_cluster_6: 6.856, file_cluster_4: 11.324, file_cluster_8: 15.115
- **Magnitude:** 911.8 | **LOC:** 1113 | **CtrlFlow:** 29.1% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **9**; blast radius 1.097; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (79.5%), Connectivity (formerly Api Exposure) (62.1%), Guard Balance (formerly Safety Score) (61.6%)
- **Documentation Coverage:** 80.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(I/O & Config Routines)** (Impact: 187.3)
  * `enter` **(Compute Cores)** (Impact: 104.9)
  * `enter` **(Compute Cores)** (Impact: 43.0)
  * `_parseMeta` **(Compute Cores)** (Impact: 42.8)
  * `enter` **(Compute Cores)** (Impact: 36.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 70 instances
* *State Mutation (weighted view):* 234
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 181`, Structural Keywords (return/def/void/export) `structural_boundaries: 137`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 94`, Commented-Out Code `dead_code: 10`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.097
  * `Betweenness (structural):` 0.000879 | `Closeness (structural):` 0.091302
  * `Imports (Out-Degree: 9):` tags.ts, PrintResultType.ts, findVarInitialization.ts, promises, babel, csf, node-logger, types...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `code/core/src/shared/universal-store/index.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.339)
- **Top Global Matches:** file_cluster_10: 5.339, file_cluster_2: 6.549, file_cluster_12: 6.603
- **Magnitude:** 896.96 | **LOC:** 1226 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 0.124; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (88.1%), Guard Balance (formerly Safety Score) (47.1%), Mutation Surface (formerly State Flux) (18.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (14.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 53
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 135`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 15`
* *Architecture:* Async & Concurrency `concurrency: 38`, Imports & Includes `import: 6`
* *Defense:* Test Assertions `test: 117`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.124
  * `Betweenness (structural):` 1.7e-05 | `Closeness (structural):` 0.000213
  * `Imports (Out-Degree: 4):` instances.ts, index.ts, mock.ts, types.ts, ts-dedent, vitest
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `code/core/src/csf-tools/ConfigFile.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.116)
- **Top Global Matches:** file_cluster_6: 7.116, file_cluster_4: 9.012, file_cluster_12: 16.307
- **Magnitude:** 853.26 | **LOC:** 1203 | **CtrlFlow:** 28.8% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **31** in-repo importer(s); it depends on **5**; blast radius 1.181; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Guard Balance (formerly Safety Score) (60.1%), Connectivity (formerly Api Exposure) (54.8%), Complexity Load (formerly Cognitive Load) (38.1%)
- **Documentation Coverage:** 67.7549% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setImport` **(Compute Cores)** (Impact: 52.5)
    * *Intent:* * // import foo from 'bar'; * setImport('foo', 'bar'); * * // import * as foo from 'bar'; * setImpor...
  * `setRequireImport` **(Many-Argument Workhorses)** (Impact: 50.2)
    * *Intent:* * @example * * ```ts * // const { foo } = require('bar'); * setRequireImport(['foo'], 'bar'); * * //...
  * `parse` **(I/O & Config Routines)** (Impact: 46.9)
  * `_removeRequireImport` **(Compute Cores)** (Impact: 41.6)
  * `_removeImport` **(Compute Cores)** (Impact: 38.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 57 instances
* *State Mutation (weighted view):* 178
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 159`, Structural Keywords (return/def/void/export) `structural_boundaries: 162`, Calls & Signatures With Arguments `args: 91`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 64`, Commented-Out Code `dead_code: 15`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.181
  * `Betweenness (structural):` 0.00014 | `Closeness (structural):` 0.096174
  * `Imports (Out-Degree: 5):` PrintResultType.ts, promises, babel, node-logger, ts-dedent
  * `Imported By (In-Degree: 31):` (Excluded from Brief to save tokens)

### `code/renderers/vue3/src/__tests__/composeStories/portable-stories.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.113)
- **Top Global Matches:** file_cluster_10: 6.113, file_cluster_12: 8.295, file_cluster_0: 8.427
- **Magnitude:** 778.0 | **LOC:** 156 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.087; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (98.2%), Guard Balance (formerly Safety Score) (38.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.8%), Complexity Load (formerly Cognitive Load) (20.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* Async & Concurrency `concurrency: 11`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 31`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` portable-stories.ts, Button.stories.ts, Button.vue, vue3, vue, expect-type, preview-api, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/renderers/react/src/componentManifest/componentMeta/ComponentMetaManager.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 3.645)
- **Top Global Matches:** file_cluster_10: 3.645, file_cluster_2: 5.006, file_cluster_13: 6.205
- **Magnitude:** 744.77 | **LOC:** 388 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.087; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (59.0%), Guard Balance (formerly Safety Score) (44.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (37.2%), Complexity Load (formerly Cognitive Load) (9.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 17`
* *Architecture:* File & Network I/O `io: 6`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 40`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` getComponentImports.ts, ComponentMetaManager.ts, test-helpers.ts, node:fs, node:path, ts-dedent, typescript, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/renderers/react/src/componentManifest/componentMeta/ComponentMetaProject.storyExtraction.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.135)
- **Top Global Matches:** file_cluster_2: 4.135, file_cluster_10: 4.259, file_cluster_17: 5.481
- **Magnitude:** 736.85 | **LOC:** 415 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.087; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (74.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (28.8%), Complexity Load (formerly Cognitive Load) (6.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 16`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 13`, Test Assertions `test: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` componentMetaExtractor.test-helpers.ts, ts-dedent, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `code/renderers/svelte/src/__test__/composeStories/portable-stories.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.284)
- **Top Global Matches:** file_cluster_10: 5.284, file_cluster_0: 7.741, file_cluster_2: 7.948
- **Magnitude:** 725.23 | **LOC:** 164 | **CtrlFlow:** 11.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.087; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (95.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.8%), Dead Code Surface (formerly Dead Code) (18.1%), Complexity Load (formerly Cognitive Load) (16.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 4`
* *Risk/State:* Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 9`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Test Assertions `test: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` index.ts, portable-stories.ts, Button.stories.ts, Button.svelte, svelte, expect-type, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `code/renderers/react/src/__test__/portable-stories-legacy.test.tsx` (TYPESCRIPT) | Magnitude: 1213.51 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 153), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Test Assertions (test: 44), Calls & Signatures With Arguments (args: 26)
- `code/addons/themes/src/theme-switcher.tsx` (TYPESCRIPT) | Magnitude: 46.12 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Variable Declarations (core_var_decl: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 21), camelCase Names (design_camel_case: 15)
- `code/lib/create-storybook/src/bin/modernInputs.ts` (TYPESCRIPT) | Magnitude: 20.34 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 4), Generics & Type Parameters (generics: 4)
- `code/core/src/common/utils/framework.ts` (TYPESCRIPT) | Magnitude: 18.16 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Generics & Type Parameters (generics: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 2)
- `code/renderers/react/template/stories/docgen-components/9465-ts-type-props/input.tsx` (TYPESCRIPT) | Magnitude: 3.76 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Variable Declarations (core_var_decl: 4), Space Indentation (indent_spaces: 2), snake_case Names (design_snake_case: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `code/lib/cli-storybook/src/automigrate/fixes/addon-a11y-parameters.ts` (TYPESCRIPT) | Magnitude: 76.26 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 91), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Branches & Conditionals (branch: 16), Async & Concurrency (concurrency: 15)
- `code/lib/cli-storybook/src/automigrate/helpers/testing-helpers.ts` (TYPESCRIPT) | Magnitude: 11.26 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Calls & Signatures With Arguments (args: 4), Async & Concurrency (concurrency: 4)
- `code/frameworks/nextjs/src/font/webpack/loader/google/get-font-face-declarations.ts` (TYPESCRIPT) | Magnitude: 23.78 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 7), Variable Declarations (core_var_decl: 5)
- `code/core/src/manager/components/error-boundary/ManagerErrorBoundary.stories.tsx` (TYPESCRIPT) | Magnitude: 62.22 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 137), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Calls & Signatures With Arguments (args: 22), Variable Declarations (core_var_decl: 22)
- `code/core/src/manager/components/preview/tools/open-in-editor.tsx` (TYPESCRIPT) | Magnitude: 0.02 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 11), Imports & Includes (import: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `code/frameworks/angular/src/client/angular-beta/StorybookModule.test.ts` (TYPESCRIPT) | Magnitude: 59.36 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 302), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Variable Declarations (core_var_decl: 45), Test Assertions (test: 35)
- `code/renderers/vue3/template/stories_vue3-vite-default-ts/OverrideArgs.stories.js` (JAVASCRIPT) | Magnitude: 8.36 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 3)
- `code/core/src/components/components/Tabs/TabList.stories.tsx` (TYPESCRIPT) | Magnitude: 31.32 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 108), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Variable Declarations (core_var_decl: 16), Calls & Signatures With Arguments (args: 15)
- `code/lib/cli-storybook/src/automigrate/fixes/addon-mdx-gfm-remove.ts` (TYPESCRIPT) | Magnitude: 17.28 | Delta: **0.103** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 5), Public / Exported Surface (api: 4)
- `scripts/tasks/run-registry.ts` (TYPESCRIPT) | Magnitude: 21.44 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Async & Concurrency (concurrency: 6), Imports & Includes (import: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `code/core/src/babel/index.ts` (TYPESCRIPT) | Magnitude: 22.7 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Space Indentation (indent_spaces: 15), Imports & Includes (import: 14), Public / Exported Surface (api: 7)
- `code/addons/links/src/react/components/link.test.tsx` (TYPESCRIPT) | Magnitude: 10.08 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Calls & Signatures With Arguments (args: 10), Test Assertions (test: 10)
- `test-storybooks/ember-cli/ember-output/assets/vendor.js` (JAVASCRIPT) | Magnitude: 3749.49 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36089), Structural Keywords (return/def/void/export) (structural_boundaries: 9183), State Mutation (state_mutation: 7020), Variable Declarations (core_var_decl: 6325)
- `code/lib/create-storybook/src/commands/ProjectDetectionCommand.test.ts` (TYPESCRIPT) | Magnitude: 120.4 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 175), Structural Keywords (return/def/void/export) (structural_boundaries: 65), Test Assertions (test: 40), Async & Concurrency (concurrency: 26)
- `code/core/src/components/components/spaced/Spaced.tsx` (TYPESCRIPT) | Magnitude: 13.28 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Branches & Conditionals (branch: 14), Variable Declarations (core_var_decl: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `code/frameworks/angular/template/stories/basics/component-with-complex-selectors/multiple-selector.component.ts` (TYPESCRIPT) | Magnitude: 12.98 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Public / Exported Surface (api: 4), State Mutation (state_mutation: 4)
- `code/core/src/components/index.ts` (TYPESCRIPT) | Magnitude: 109.12 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 115), Imports & Includes (import: 92), Public / Exported Surface (api: 91), Space Indentation (indent_spaces: 7)
- `code/frameworks/angular/src/client/docs/__testfixtures__/doc-button/input.ts` (TYPESCRIPT) | Magnitude: 53.0 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Public / Exported Surface (api: 26), Documentation Blocks (doc: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 18)
- `code/frameworks/angular/template/stories/basics/component-with-complex-selectors/attribute-selector.component.ts` (TYPESCRIPT) | Magnitude: 7.5 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 3), State Mutation (state_mutation: 2)
- `code/frameworks/angular/template/stories/basics/component-with-complex-selectors/class-selector.component.ts` (TYPESCRIPT) | Magnitude: 7.5 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 3), State Mutation (state_mutation: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `code/core/src/client-logger/index.ts` (TYPESCRIPT) | Magnitude: 75.36 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 32), State Mutation (state_mutation: 19), Variable Declarations (core_var_decl: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `code/core/src/common/utils/validate-config.ts` (TYPESCRIPT) | Magnitude: 8.84 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Defensive Checks (assert/try/guards) (safety: 4), Imports & Includes (import: 4)
- `scripts/tasks/build.ts` (TYPESCRIPT) | Magnitude: 41.86 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Async & Concurrency (concurrency: 15), Variable Declarations (core_var_decl: 14)
- `code/lib/core-webpack/src/to-require-context.test.ts` (TYPESCRIPT) | Magnitude: 8.8 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 267), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Variable Declarations (core_var_decl: 7), Calls & Signatures With Arguments (args: 6)
- `code/frameworks/angular/src/builders/start-storybook/index.ts` (TYPESCRIPT) | Magnitude: 84.38 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 195), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Branches & Conditionals (branch: 24), Imports & Includes (import: 19)
- `code/builders/builder-vite/src/codegen-modern-iframe-script.ts` (TYPESCRIPT) | Magnitude: 16.34 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Imports & Includes (import: 6), Calls & Signatures With Arguments (args: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `code/frameworks/angular/src/client/angular-beta/RendererFactory.ts` (TYPESCRIPT) | Magnitude: 44.02 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Branches & Conditionals (branch: 9), Variable Declarations (core_var_decl: 5)
- `code/core/src/channels/postmessage/index.ts` (TYPESCRIPT) | Magnitude: 117.28 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 171), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Branches & Conditionals (branch: 29), Variable Declarations (core_var_decl: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `code/core/src/components/components/Form/Form.tsx` (TYPESCRIPT) | Magnitude: 16.46 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 8), Public / Exported Surface (api: 1)
- `code/core/src/csf-tools/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `code/frameworks/angular/src/client/index.ts` (TYPESCRIPT) | Magnitude: 19.64 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 7), Public / Exported Surface (api: 6)
- `code/core/src/manager-api/index.mock.ts` (TYPESCRIPT) | Magnitude: 23.38 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 8), Imports & Includes (import: 8), Space Indentation (indent_spaces: 8)
- `code/core/src/common/index.ts` (TYPESCRIPT) | Magnitude: 62.96 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 48), Public / Exported Surface (api: 47), Imports & Includes (import: 47), Documentation Blocks (doc: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `code/core/src/core-server/utils/__tests__/index-extraction.test.ts` (TYPESCRIPT) | Magnitude: 156.43 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 446), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Variable Declarations (core_var_decl: 36), Async & Concurrency (concurrency: 21)
- `code/addons/docs/src/blocks/controls/Date.stories.tsx` (TYPESCRIPT) | Magnitude: 19.58 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 5), Public / Exported Surface (api: 4)
- `code/core/src/core-server/utils/__search-files-tests__/src/commonjs-module.js` (JAVASCRIPT) | Magnitude: 36.26 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Public / Exported Surface (api: 6), State Mutation (state_mutation: 5), Space Indentation (indent_spaces: 3), Branches & Conditionals (branch: 2)
- `.github/workflows/nx.yml` (YAML) | Magnitude: 43.3 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 135), Variable Declarations (core_var_decl: 17), Global State (globals: 14), snake_case Names (design_snake_case: 14)
- `code/addons/docs/src/blocks/controls/Number.stories.tsx` (TYPESCRIPT) | Magnitude: 28.06 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 13), Public / Exported Surface (api: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `code/lib/cli-storybook/src/upgrade.ts` (TYPESCRIPT) | Magnitude: 194.28 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 414), Structural Keywords (return/def/void/export) (structural_boundaries: 88), Branches & Conditionals (branch: 55), Variable Declarations (core_var_decl: 46)
- `code/core/src/manager-api/modules/url.ts` (TYPESCRIPT) | Magnitude: 267.56 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 255), Structural Keywords (return/def/void/export) (structural_boundaries: 61), Branches & Conditionals (branch: 57), Variable Declarations (core_var_decl: 54)
- `code/lib/cli-storybook/src/automigrate/fixes/addon-a11y-addon-test.ts` (TYPESCRIPT) | Magnitude: 124.9 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 184), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Variable Declarations (core_var_decl: 30), Branches & Conditionals (branch: 26)
- `code/core/src/test/preview.ts` (TYPESCRIPT) | Magnitude: 129.12 | Delta: **0.154** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 107), Branches & Conditionals (branch: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Variable Declarations (core_var_decl: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `code/core/src/common/presets.ts` (TYPESCRIPT) | Magnitude: 217.12 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 250), Structural Keywords (return/def/void/export) (structural_boundaries: 83), Branches & Conditionals (branch: 45), Variable Declarations (core_var_decl: 38)
- `code/renderers/react/src/componentManifest/componentMeta/componentMetaExtractor.test-helpers.ts` (TYPESCRIPT) | Magnitude: 54.7 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Variable Declarations (core_var_decl: 12), Async & Concurrency (concurrency: 9)
- `code/frameworks/nextjs/src/font/webpack/loader/types.ts` (TYPESCRIPT) | Magnitude: 0.71 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Documentation Blocks (doc: 4), Space Indentation (indent_spaces: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)
- `code/core/src/instrumenter/types.ts` (TYPESCRIPT) | Magnitude: 1.39 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Branches & Conditionals (branch: 20), Public / Exported Surface (api: 10)
- `code/core/src/actions/runtime/action.ts` (TYPESCRIPT) | Magnitude: 69.6 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Variable Declarations (core_var_decl: 21), Branches & Conditionals (branch: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `code/core/src/preview-api/modules/store/args.ts` (TYPESCRIPT) | Magnitude: 168.2 | Delta: **0.242** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 161), Structural Keywords (return/def/void/export) (structural_boundaries: 86), Branches & Conditionals (branch: 41), Variable Declarations (core_var_decl: 25)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `code/addons/docs/src/preview.ts` (TYPESCRIPT) | Magnitude: 15.74 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Calls & Signatures With Arguments (args: 4), Branches & Conditionals (branch: 3)
- `code/core/src/measure/util.ts` (TYPESCRIPT) | Magnitude: 21.08 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 5), camelCase Names (design_camel_case: 4)
- `scripts/ecosystem-ci/before-test.sh` (SHELL) | Magnitude: 0.41 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Defensive Checks (assert/try/guards) (safety: 2), File & Network I/O (io: 2), State Mutation (state_mutation: 2), Variable Declarations (core_var_decl: 2)
- `code/core/src/telemetry/get-monorepo-type.test.ts` (TYPESCRIPT) | Magnitude: 11.8 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Calls & Signatures With Arguments (args: 11), Closures & Lambdas (closures: 10)
- `code/lib/core-webpack/src/types.ts` (TYPESCRIPT) | Magnitude: 1.23 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 19), Space Indentation (indent_spaces: 19), Branches & Conditionals (branch: 13), Public / Exported Surface (api: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `code/core/src/manager/components/preview/Toolbar.tsx` (TYPESCRIPT) | Magnitude: 86.32 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 141), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Variable Declarations (core_var_decl: 29), UI Components (ui_framework: 19)
- `code/frameworks/angular/src/client/decorators.ts` (TYPESCRIPT) | Magnitude: 49.16 | Delta: **0.186** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Short-Circuit Boolean Operators (short_circuit: 16), Variable Declarations (core_var_decl: 10)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `code/renderers/react/src/componentManifest/getComponentImports.ts` -> Churn: **66.78%** | Cog Load: 58.2825% | Debt: 0.0%
- `scripts/utils/yarn.ts` -> Churn: **63.16%** | Cog Load: 69.8871% | Debt: 13.5797%
- `code/addons/vitest/src/vitest-plugin/index.ts` -> Churn: **62.15%** | Cog Load: 86.0031% | Debt: 9.4279%
- `code/core/src/manager-api/modules/stories.ts` -> Churn: **59.96%** | Cog Load: 57.8261% | Debt: 29.1898%
- `code/core/src/core-server/presets/common-preset.ts` -> Churn: **58.78%** | Cog Load: 69.6118% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `code/core/src/common/js-package-manager/JsPackageManagerFactory.test.ts` -> **Kasper Peulen** (100.0% isolated ownership) | Magnitude: 6937.58
- `code/renderers/react/src/componentManifest/componentMeta/componentMetaExtractor.props.test.ts` -> **Kasper Peulen** (100.0% isolated ownership) | Magnitude: 4617.24
- `code/renderers/react/src/componentManifest/componentMeta/componentMetaExtractor.detection.test.ts` -> **Kasper Peulen** (100.0% isolated ownership) | Magnitude: 2717.44
- `code/core/src/preview-api/modules/preview-web/PreviewWeb.test.ts` -> **Kasper Peulen** (100.0% isolated ownership) | Magnitude: 2621.6
- `code/renderers/react/src/componentManifest/componentMeta/ComponentMetaProject.test.ts` -> **Kasper Peulen** (100.0% isolated ownership) | Magnitude: 2030.19

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `code/core/src/csf/index.ts` -> **Severity: 1.355** (Bridge: 0.0144 * Flux: 94.3608%)
- `code/core/src/manager-api/root.tsx` -> **Severity: 0.359** (Bridge: 0.0045 * Flux: 79.413%)
- `code/core/src/core-server/build-dev.ts` -> **Severity: 0.312** (Bridge: 0.0031 * Flux: 99.1141%)
- `code/core/src/instrumenter/instrumenter.ts` -> **Severity: 0.291** (Bridge: 0.0029 * Flux: 99.7081%)
- `code/core/src/core-server/build-static.ts` -> **Severity: 0.276** (Bridge: 0.0028 * Flux: 99.2824%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `code/core/src/typings.d.ts` -> **Severity: 12.176** (Embedded: 0.1522 * Error Risk: 80.0%)
- `code/core/src/types/modules/core-common.ts` -> **Severity: 9.183** (Embedded: 0.141 * Error Risk: 65.109%)
- `code/core/src/client-logger/index.ts` -> **Severity: 9.034** (Embedded: 0.1088 * Error Risk: 83.046%)
- `code/core/src/shared/universal-store/mock.ts` -> **Severity: 8.737** (Embedded: 0.1092 * Error Risk: 80.0%)
- `code/core/src/node-logger/logger/console.ts` -> **Severity: 8.602** (Embedded: 0.108 * Error Risk: 79.6689%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `code/core/src/client-logger/index.ts` -> **Severity: 810.518** (Blast Radius: 8.751 * Doc Risk: 92.62%)
- `code/core/src/shared/universal-store/index.ts` -> **Severity: 730.291** (Blast Radius: 14.613 * Doc Risk: 49.9754%)
- `code/core/src/test/index.ts` -> **Severity: 525.37** (Blast Radius: 6.847 * Doc Risk: 76.73%)
- `code/core/src/node-logger/index.ts` -> **Severity: 443.363** (Blast Radius: 5.646 * Doc Risk: 78.5269%)
- `code/core/src/node-logger/logger/logger.ts` -> **Severity: 442.0** (Blast Radius: 5.304 * Doc Risk: 83.3333%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 281 literal sites + 4 sites through wrappers = 285
- **`panics_and_aborts`:** 876 literal sites + 18 sites through wrappers = 894

- `runGitCommand` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `code/core/src/core-server/change-detection/GitDiffProvider.ts`
- `exit` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `code/addons/vitest/src/node/boot-test-runner.ts`
- `logConfig` (function, debug_prints, primitive): 2 call sites in 2 files -- `code/core/src/common/utils/log-config.ts`
- `throwError` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `test-storybooks/portable-stories-kitchen-sink/react-vitest-3/stories/UnhandledErrors.stories.tsx`
- `throwError` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `test-storybooks/portable-stories-kitchen-sink/react/stories/UnhandledErrors.stories.tsx`
- `CustomError` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `code/core/src/manager/components/error-boundary/ManagerErrorBoundary.stories.tsx`
- `handleCommandFailure` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `code/lib/create-storybook/src/initiate.ts`
- `level2` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `code/core/src/manager/components/error-boundary/ManagerErrorBoundary.stories.tsx`
- `level3` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `code/core/src/manager/components/error-boundary/ManagerErrorBoundary.stories.tsx`
- `myTimer` (function, debug_prints, primitive): 1 call sites in 1 files -- `code/frameworks/angular/template/stories/basics/component-with-ng-on-destroy/component-with-on-destroy.stories.ts`
- `needsNew` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `test-storybooks/ember-cli/ember-output/assets/vendor.js`
- `needsResolver` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `test-storybooks/ember-cli/ember-output/assets/vendor.js`
*(+2 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 40179 call pairs -- scoped 24.5%, unique 0.0%, ambiguous 12.1%, external 63.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 33095 | 24.3% | 0.0% | 12.0% | 63.7% |
| javascript | 6859 | 26.1% | 0.0% | 13.0% | 61.0% |
| html | 212 | 1.4% | 0.0% | 0.0% | 98.6% |
| shell | 13 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 2060 source files by call graph, 0 headers by include count, 2634 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `test-storybooks/ember-cli/ember-output/assets/vendor.js` | 385 (+46 possible) | 604 | 602 |
| `code/core/src/manager-api/root.tsx` | 40 (+13 possible) | 41 | 53 |
| `code/core/src/mocking-utils/mocker-runtime.js` | 35 (+20 possible) | 55 | 32 |
| `code/core/src/channels/main.ts` | 34 (+116 possible) | 18 | 21 |
| `code/core/src/csf-tools/ConfigFile.ts` | 31 (+5 possible) | 47 | 77 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @storybook/global | 175 | 175 | 0 |
| ts-dedent | 165 | 165 | 0 |
| @storybook/react-vite | 148 | 148 | 0 |
| @storybook/icons | 99 | 99 | 0 |
| @angular/core | 73 | 75 | 0 |
| picocolors | 56 | 56 | 0 |
| es-toolkit | 43 | 47 | 0 |
| empathic | 41 | 46 | 0 |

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
