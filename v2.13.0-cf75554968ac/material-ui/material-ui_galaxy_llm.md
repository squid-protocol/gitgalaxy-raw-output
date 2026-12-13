# ARCHITECTURAL_BRIEF: material-ui
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/mui/material-ui.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 37148 analyzed artifact(s), 653156 LOC.
- **Load-bearing artifact:** `packages/mui-icons-material/lib/utils/createSvgIcon.mjs` -- 9816 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packages/mui-icons-material/lib/index.js` -- pulls in 10751 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `packages/mui-icons-material/lib/index.js` at magnitude 13330.1 (structural weight, not risk).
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
| Total Artifacts | 41018 |
| Analyzed Artifacts (Scanned) | 37148 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 3870 |
| Total LOC | 653156 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 90.6% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6201 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3206 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 6.5106 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 490 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 22922 | 479104 | 61.7% |
| XML | 10740 | 1414 | 28.9% |
| TYPESCRIPT | 2575 | 145811 | 6.9% |
| JSON | 393 | 23000 | 1.1% |
| MARKDOWN | 374 | 0 | 1.0% |
| PLAINTEXT | 55 | 1 | 0.1% |
| CSS | 43 | 1870 | 0.1% |
| YAML | 34 | 1577 | 0.1% |
| HTML | 12 | 379 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 37147 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 55%, Declarative / Non-Code 35%, Callbacks & Closures Files 3%, Large Core Modules 2%, Generic / Templated Code Files 2%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 35383 | 95.2% |
| Unknown | 1 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Minified & Vendor Opaque Mass | 1336 | 3.6% |
| Static: Literature & Documentation | 428 | 1.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 3870*

**Composition by Extension & Reason:**
- `.js`: 872x Excluded (Saturation: Line 12 exceeds 500 chars), 81x Excluded (Saturation: Line 15 exceeds 500 chars), 63x Statistical Anomaly (Z-Score: -4.72 < -4.55)
- `.mjs`: 872x Excluded (Saturation: Line 6 exceeds 500 chars), 37x Excluded (Saturation: Line 9 exceeds 500 chars), 7x Excluded (Saturation: Line 4 exceeds 500 chars)
- `.png`: 903x Excluded (Explicitly Denied Extension: '.png')
- `.preview`: 394x Excluded (Unsupported Extension: '.preview'), 2x Excluded (ignored directory: docs), 1x Unsupported Format (.preview)
- `.jpg`: 182x Excluded (Explicitly Denied Extension: '.jpg')
- `.mp4`: 59x Excluded (Explicitly Denied Extension: '.mp4')
- `.jpeg`: 44x Excluded (Explicitly Denied Extension: '.jpeg')
- `no_extension`: 34x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Unsupported Format (.undeterminable), 1x Excluded (Unsupported Extension: 'no_extension')
- `.ts`: 19x Excluded (Saturation: Line 2 exceeds 500 chars), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.woff2`: 20x Excluded (Explicitly Denied Extension: '.woff2')
- `.ttf`: 16x Excluded (Explicitly Denied Extension: '.ttf')
- `.ico`: 11x Excluded (Explicitly Denied Extension: '.ico')
- `.md`: 8x Excluded (ignored directory: docs), 1x Excluded (Lexical Monotony: High structural repetition detected in 2300 LOC)
- `.woff`: 8x Excluded (Explicitly Denied Extension: '.woff')
- `.template`: 8x Excluded (Unsupported Extension: '.template')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 2.4 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 81.2 | 15.9 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 2.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.2 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 15.9 | 20.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 5.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.6 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 74.2 | 1.6 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 8.2 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 94.3 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1051 | 464 | 0 | `docs/data/system/flexbox/AlignContent.tsx` |
| cleanup | 139 | 94 | 0 | `packages-internal/core-docs/src/CodeCopy/CodeCopy.tsx` |
| guards | 2216 | 548 | 0 | `test/bundling/scripts/fixtureTemplateValues.js` |
| danger | 11111 | 10247 | 1 | `packages/mui-styled-engine-sc/src/index.d.ts` |
| concurrency | 2298 | 389 | 0 | `packages/mui-material/src/ButtonBase/ButtonBase.test.js` |
| connectivity | 39420 | 24415 | 2 | `packages/mui-material/src/index.js` |
| io | 337 | 89 | 0 | `packages-internal/scripts/generate-llms-txt/test/processComponent.test.ts` |
| crypto | 1 | 1 | 0 | `packages-internal/scripts/typescript-to-proptypes/src/injectPropTypesInFile.ts` |
| ipc | 3 | 2 | 0 | `packages-internal/core-docs/src/DocsApp/serviceWorker.ts` |
| time | 68 | 55 | 0 | `packages/mui-material/src/SwipeableDrawer/SwipeableDrawer.js` |
| serialization | 159 | 49 | 0 | `packages/mui-system/src/cssVars/useCurrentColorScheme.test.js` |
| regex | 1219 | 381 | 0 | `packages-internal/markdown/parseMarkdown.mjs` |
| events | 267 | 147 | 0 | `packages-internal/core-docs/src/NextNProgressBar/NextNProgressBar.tsx` |
| tests | 13638 | 459 | 0 | `packages/mui-material/src/Autocomplete/Autocomplete.test.js` |
| docs | 6150 | 1063 | 0 | `.circleci/config.yml` |
| debt | 1038 | 416 | 0 | `packages/mui-material/src/Slider/Slider.test.js` |
| mutation | 118603 | 14613 | 5 | `packages/mui-icons-material/lib/index.js` |
| dead_code | 2874 | 2263 | 0 | `test/integration/material-ui/components.spec.tsx` |
| credential | 74 | 34 | 0 | `docs/src/pages/premium-themes/onepirate/modules/views/ProductCategories.js` |
| threat | 18 | 8 | 0 | `packages/mui-material/src/locale/faIR.ts` |
| ml_ai | 82 | 37 | 0 | `docs/data/material/components/autocomplete/Virtualize.tsx` |
| ui | 56241 | 22943 | 1 | `packages/mui-material/src/Autocomplete/Autocomplete.test.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `packages-internal/scripts/generate-llms-txt/test/processComponent.test.ts` (Hits: 27)
- `scripts/buildLlmsDocs/index.ts` (Hits: 20)
- `packages/mui-icons-material/builder.test.mjs` (Hits: 16)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **createSvgIcon.mjs** (`packages/mui-icons-material/lib/utils/createSvgIcon.mjs`) — 9816 inbound connections
2. **index.js** (`packages/mui-material/src/styles/index.js`) — 885 inbound connections
3. **index.js** (`packages/mui-material/src/Box/index.js`) — 870 inbound connections
4. **index.js** (`packages/mui-styled-engine/src/index.js`) — 554 inbound connections
5. **index.js** (`packages/mui-material/src/Typography/index.js`) — 541 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.js** (`packages/mui-icons-material/lib/index.js`) — 10751 outbound dependencies
2. **fixtureTemplateValues.js** (`test/bundling/scripts/fixtureTemplateValues.js`) — 151 outbound dependencies
3. **index.js** (`packages/mui-material/src/index.js`) — 142 outbound dependencies
4. **index.d.ts** (`packages/mui-material/src/index.d.ts`) — 141 outbound dependencies
5. **props.ts** (`packages/mui-material/src/styles/props.ts`) — 118 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `useAutocomplete` **(Compute Cores)** (@ `packages/mui-material/src/useAutocomplete/useAutocomplete.js`) -> Impact: **503.6** | LOC: 1248
- `getThemedComponents` **(I/O & Config Routines)** (@ `packages-internal/core-docs/src/branding/brandingTheme.ts`) -> Impact: **299.5** | LOC: 1170
- `transformer` **(Many-Argument Workhorses)** (@ `packages/mui-codemod/src/v5.0.0/jss-to-styled.js`) -> Impact: **268.0** | LOC: 640
  * *Intent:* /** */
- `sxV6` **(Many-Argument Workhorses)** (@ `packages/mui-codemod/src/v6.0.0/sx-prop/sx-v6.js`) -> Impact: **260.9** | LOC: 497
  * *Intent:* /** */
- `migrateToVariants` **(Many-Argument Workhorses)** (@ `packages/mui-codemod/src/util/migrateToVariants.js`) -> Impact: **224.2** | LOC: 500
  * *Intent:* /** * */
- `createThemeWithVars` **(Many-Argument Workhorses)** (@ `packages/mui-material/src/styles/createThemeWithVars.js`) -> Impact: **221.7** | LOC: 866
  * *Intent:* /** * A default `createThemeWithVars` comes with a single color scheme, either `light` or `dark` based on the `defaultColorScheme`. * This is better s...
- `useSlider` **(Compute Cores)** (@ `packages/mui-material/src/Slider/useSlider.ts`) -> Impact: **221.4** | LOC: 638
- `SwipeableDrawer` **(Many-Argument Workhorses)** (@ `packages/mui-material/src/SwipeableDrawer/SwipeableDrawer.js`) -> Impact: **188.0** | LOC: 504
- `Tabs` **(Many-Argument Workhorses)** (@ `packages/mui-material/src/Tabs/Tabs.js`) -> Impact: **182.1** | LOC: 629
- `SelectInput` **(Many-Argument Workhorses)** (@ `packages/mui-material/src/Select/SelectInput.js`) -> Impact: **153.3** | LOC: 676
  * *Intent:* /** */

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `packages/mui-icons-material/lib` | 19507 | 333143.54 | 2.58% | 0.0% |
| `packages/mui-icons-material/material-icons` | 10583 | 99614.04 | 0.0% | 0.0% |
| `__monolith__` | 25 | 5940.78 | 1.26% | 1.27% |
| `docs/pages/material-ui/api` | 286 | 3307.4 | 3.21% | 40.31% |
| `packages/mui-codemod/src/v5.0.0` | 142 | 3163.38 | 10.17% | 0.0% |
| `docs/src/modules/components` | 58 | 2512.14 | 8.41% | 8.34% |
| `packages/mui-material/src/styles` | 83 | 1974.15 | 7.4% | 12.53% |
| `packages/mui-icons-material/legacy` | 139 | 1881.56 | 5.12% | 0.0% |
| `packages-internal/api-docs-builder/ApiBuilders` | 2 | 1270.16 | 54.13% | 8.29% |
| `packages-internal/api-docs-builder/utils` | 24 | 1264.78 | 25.3% | 6.66% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `packages/mui-codemod/src/deprecations/avatar-props/test-cases/actual.js` -> **100.0%** Exposure
- `packages/mui-codemod/src/deprecations/avatar-props/test-cases/expected.js` -> **100.0%** Exposure
- `packages/mui-codemod/src/deprecations/avatar-props/test-cases/package.actual.js` -> **100.0%** Exposure
- `packages/mui-codemod/src/deprecations/avatar-props/test-cases/package.expected.js` -> **100.0%** Exposure
- `packages/mui-codemod/src/deprecations/avatar-props/test-cases/theme.actual.js` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `docs/data/material/components/autocomplete/Virtualize.js` -> **100.0%** Exposure
- `docs/data/material/components/avatars/BackgroundLetterAvatars.js` -> **100.0%** Exposure
- `docs/data/material/components/chips/ChipsPlayground.js` -> **100.0%** Exposure
- `docs/data/material/components/pagination/UsePagination.js` -> **100.0%** Exposure
- `docs/data/material/components/radio-buttons/UseRadioGroup.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test/integration/material-ui/components.spec.tsx` -> **42** Orphaned Functions | **2** Duplicates
- `packages-internal/core-docs/src/HighlightedCodeWithTabs/HighlightedCodeWithTabs.tsx` -> **0** Orphaned Functions | **29** Duplicates
- `packages/mui-system/src/colorManipulator/colorManipulator.d.ts` -> **18** Orphaned Functions | **0** Duplicates
- `packages/mui-system/src/cssVars/createCssVarsProvider.test.js` -> **2** Orphaned Functions | **12** Duplicates
- `packages/mui-system/src/styled/styled.test.js` -> **0** Orphaned Functions | **13** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `docs/data/material/components/autocomplete/GoogleMaps.js` -> **94.2519%** Exposure
- `docs/data/material/components/autocomplete/GoogleMaps.tsx` -> **92.2689%** Exposure
- `docs/src/modules/components/AppSearch.js` -> **44.5626%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `13` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `49156` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `packages/mui-icons-material/lib/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.19)
- **Top Global Matches:** file_cluster_10: 7.19, file_cluster_11: 7.251, file_cluster_2: 8.708
- **Magnitude:** 13330.1 | **LOC:** 75263 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **10751**; blast radius 0.017; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (29.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.0%)
- **Documentation Coverage:** 61.164% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get` **(Interface Declarations)** (Impact: 1.1)
  * `get` **(Interface Declarations)** (Impact: 1.1)
  * `get` **(Interface Declarations)** (Impact: 1.1)
  * `get` **(Interface Declarations)** (Impact: 1.1)
  * `get` **(Interface Declarations)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 21501`, Calls & Signatures With Arguments `args: 10750`, Function Declarations `func_start: 10750`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 10751`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.000107
  * `Imports (Out-Degree: 127):` Abc, AbcOutlined, AbcRounded, AbcSharp, AbcTwoTone, AcUnit, AcUnitOutlined, AcUnitRounded...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.011
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/mui-material/src/useAutocomplete/useAutocomplete.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.796)
- **Top Global Matches:** file_cluster_4: 6.796, file_cluster_15: 10.941, file_cluster_10: 11.047
- **Magnitude:** 1091.72 | **LOC:** 1331 | **CtrlFlow:** 31.3% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **6**; blast radius 0.095; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (87.4%), Guard Balance (formerly Safety Score) (55.4%), Complexity Load (formerly Cognitive Load) (50.2%), Connectivity (formerly Api Exposure) (46.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `useAutocomplete` **(Compute Cores)** (Impact: 503.6)
  * `handleKeyDown` **(Compute Cores)** (Impact: 111.3)
  * `selectNewValue` **(Many-Argument Workhorses)** (Impact: 40.3)
  * `validOptionIndex` **(Compute Cores)** (Impact: 26.0)
  * `validItemIndex` **(Compute Cores)** (Impact: 24.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 114
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 213`, Structural Keywords (return/def/void/export) `structural_boundaries: 173`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 43`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 44`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.095
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.046368
  * `Imports (Out-Degree: 10):` setRef, useControlled, useEventCallback, useId, usePreviousProps, react
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `packages-internal/api-docs-builder/ApiBuilders/ComponentApiBuilder.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.487)
- **Top Global Matches:** file_cluster_8: 9.487, file_cluster_3: 16.002, file_cluster_6: 21.365
- **Magnitude:** 800.08 | **LOC:** 941 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **25**; blast radius 0.017; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (84.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.2%)
- **Documentation Coverage:** 70.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `annotateComponentDefinition` **(Many-Argument Workhorses)** (Impact: 110.0)
    * *Intent:* /** * Add demos & API comment block to type definitions, e.g.: * /** * * Demos: * * * * - [Icons](ht...
  * `attachPropsTable` **(Defensive Guards)** (Impact: 74.8)
  * `generateComponentApi` **(Many-Argument Workhorses)** (Impact: 72.6)
    * *Intent:* /** * - Build react component (specified filename) api by lookup at its definition (.d.ts or ts) * a...
  * `generateApiPage` **(Many-Argument Workhorses)** (Impact: 55.3)
  * `attachTable` **(Defensive Guards)** (Impact: 41.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 68 instances
* *Async & Concurrency (weighted view):* 36
* *State Mutation (weighted view):* 224
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 136`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 88`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.017
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.001518
  * `Imports (Out-Degree: 15):` ProjectSettings, buildApi, buildApiUtils, ApiBuilder.types, utils.types, createDescribeableProp, createTypeScriptProject, defaultPropsHandler...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/mui-material/src/Slider/useSlider.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.128)
- **Top Global Matches:** file_cluster_4: 7.128, file_cluster_6: 11.004, file_cluster_12: 11.444
- **Magnitude:** 649.3 | **LOC:** 855 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 0.033; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Complexity Load (formerly Cognitive Load) (68.8%), Guard Balance (formerly Safety Score) (59.2%), Connectivity (formerly Api Exposure) (25.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `useSlider` **(Compute Cores)** (Impact: 221.4)
  * `createHandleHiddenInputKeyDown` **(Compute Cores)** (Impact: 46.7)
  * `changeValue` **(Many-Argument Workhorses)** (Impact: 32.1)
  * `getFingerNewValue` **(Compute Cores)** (Impact: 24.5)
  * `createHandleMouseDown` **(Defensive Guards)** (Impact: 20.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 47 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 144
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 128`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 33`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 50`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.033
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.046258
  * `Imports (Out-Degree: 19):` areArraysEqual, types, useSlider.types, clamp, extractEventHandlers, isFocusVisible, ownerDocument, useControlled...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages-internal/core-docs/src/branding/brandingTheme.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.297)
- **Top Global Matches:** file_cluster_6: 9.297, file_cluster_8: 9.434, file_cluster_4: 16.973
- **Magnitude:** 648.46 | **LOC:** 1592 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **4**; blast radius 0.073; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (44.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (18.5%), Complexity Load (formerly Cognitive Load) (11.7%)
- **Documentation Coverage:** 96.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getThemedComponents` **(I/O & Config Routines)** (Impact: 299.5)
  * `root` **(I/O & Config Routines)** (Impact: 83.9)
  * `root` **(Compute Cores)** (Impact: 80.0)
  * `getDesignTokens` **(I/O & Config Routines)** (Impact: 33.9)
  * `root` **(I/O & Config Routines)** (Impact: 29.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.073
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.004265
  * `Imports (Out-Degree: 6):` ArrowDropDownRounded, styles, themeCssVarsAugmentation, system
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `packages/mui-codemod/src/util/migrateToVariants.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.512)
- **Top Global Matches:** file_cluster_4: 7.512, file_cluster_6: 8.942, file_cluster_15: 13.849
- **Magnitude:** 634.42 | **LOC:** 682 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 0.052; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (57.8%), Guard Balance (formerly Safety Score) (57.4%)
- **Documentation Coverage:** 28.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `migrateToVariants` **(Many-Argument Workhorses)** (Impact: 224.2)
    * *Intent:* /** * */
  * `recurseObjectExpression` **(Compute Cores)** (Impact: 85.9)
  * `buildProps` **(Compute Cores)** (Impact: 25.4)
    * *Intent:* /** * */
  * `createBuildStyle` **(Compute Cores)** (Impact: 17.6)
  * `assignProperties` **(Compute Cores)** (Impact: 14.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *State Mutation (weighted view):* 141
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 98`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 26`
* *Risk/State:* State Mutation `state_mutation: 55`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.052
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.000145
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `CHANGELOG.old.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 621.5 | **LOC:** 31075 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.011; role: Isolated/Orphan
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.011
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` globals, composition, typescript
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/mui-codemod/src/v5.0.0/jss-to-styled.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.851)
- **Top Global Matches:** file_cluster_4: 7.851, file_cluster_9: 10.884, file_cluster_6: 12.027
- **Magnitude:** 587.26 | **LOC:** 647 | **CtrlFlow:** 23.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 0.016; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (65.2%), Complexity Load (formerly Cognitive Load) (45.9%), Connectivity (formerly Api Exposure) (12.2%)
- **Documentation Coverage:** 43.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `transformer` **(Many-Argument Workhorses)** (Impact: 268.0)
    * *Intent:* /** */
  * `convertToStyledArg` **(Many-Argument Workhorses)** (Impact: 26.9)
    * *Intent:* /** * */
  * `getRootClassKeys` **(Callbacks & Closures)** (Impact: 17.6)
  * `getPrefix` **(Callbacks & Closures)** (Impact: 15.9)
    * *Intent:* /** * */
  * `getReturnStatement` **(Compute Cores)** (Impact: 15.8)
    * *Intent:* /** * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 54 instances
* *State Mutation (weighted view):* 170
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 62`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` 2.7e-05
  * `Imports (Out-Degree: 0):` path
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/mui-codemod/src/v6.0.0/sx-prop/sx-v6.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.85)
- **Top Global Matches:** file_cluster_6: 7.85, file_cluster_4: 10.403, file_cluster_8: 16.928
- **Magnitude:** 540.02 | **LOC:** 530 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 0.024; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Complexity Load (formerly Cognitive Load) (65.2%), Guard Balance (formerly Safety Score) (53.2%), Debt Markers (formerly Tech Debt) (18.7%)
- **Documentation Coverage:** 56.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sxV6` **(Many-Argument Workhorses)** (Impact: 260.9)
    * *Intent:* /** */
  * `recurseObjectExpression` **(Defensive Guards)** (Impact: 133.4)
    * *Intent:* /** * */
  * `getCssVarName` **(Defensive Guards)** (Impact: 10.5)
    * *Intent:* /** * */
  * `rootThemeCallback` **(Defensive Guards)** (Impact: 7.6)
  * `wrapSxInArray` **(State Mutators)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 93
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 39`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` n/a | `Closeness (structural):` 5.4e-05
  * `Imports (Out-Degree: 2):` getReturnExpression, migrateToVariants
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages-internal/api-docs-builder/ApiBuilders/HookApiBuilder.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.835)
- **Top Global Matches:** file_cluster_8: 8.835, file_cluster_3: 17.165, file_cluster_6: 20.36
- **Magnitude:** 470.08 | **LOC:** 513 | **CtrlFlow:** 27.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **16**; blast radius 0.015; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (88.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.7%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `annotateHookDefinition` **(Many-Argument Workhorses)** (Impact: 115.8)
    * *Intent:* /** * Add demos & API comment block to type definitions, e.g.: * /** * * Demos: * * * * - [Button](h...
  * `ExportNamedDeclaration` **(Defensive Guards)** (Impact: 38.5)
  * `attachTable` **(Defensive Guards)** (Impact: 37.0)
  * `attachTranslations` **(Defensive Guards)** (Impact: 33.0)
  * `generateHookApi` **(Many-Argument Workhorses)** (Impact: 27.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 39 instances
* *Async & Concurrency (weighted view):* 21
* *State Mutation (weighted view):* 123
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 45`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.015
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.001517
  * `Imports (Out-Degree: 9):` ProjectSettings, buildApi, buildApiUtils, ApiBuilder.types, utils.types, createTypeScriptProject, extractInfoFromType, generateApiTranslation...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/mui-codemod/src/v5.0.0/jss-to-tss-react.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.264)
- **Top Global Matches:** file_cluster_8: 7.264, file_cluster_6: 13.372, file_cluster_4: 21.659
- **Magnitude:** 460.04 | **LOC:** 491 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.016; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (67.8%), Complexity Load (formerly Cognitive Load) (66.8%), Connectivity (formerly Api Exposure) (12.7%)
- **Documentation Coverage:** 46.1538% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `transformer` **(Many-Argument Workhorses)** (Impact: 125.0)
    * *Intent:* /** */
  * `transformStylesExpression` **(Many-Argument Workhorses)** (Impact: 86.4)
  * `transformNestedKeys` **(Many-Argument Workhorses)** (Impact: 31.7)
  * `addCommentsToNode` **(State Mutators)** (Impact: 8.5)
  * `addCommentsToDeclaration` **(Parameter Forwarders)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 58 instances
* *State Mutation (weighted view):* 190
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 87`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 74`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` 2.7e-05
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages-internal/scripts/typescript-to-proptypes/src/injectPropTypesInFile.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.517)
- **Top Global Matches:** file_cluster_8: 7.517, file_cluster_6: 14.31, file_cluster_4: 22.812
- **Magnitude:** 425.54 | **LOC:** 532 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 0.037; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.6%), Guard Balance (formerly Safety Score) (58.2%), Connectivity (formerly Api Exposure) (40.4%), Complexity Load (formerly Cognitive Load) (19.9%)
- **Documentation Coverage:** 82.6087% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createBabelPlugin` **(Compute Cores)** (Impact: 110.7)
  * `getUsedProps` **(Compute Cores)** (Impact: 46.7)
    * *Intent:* /** * Gets used props from path * @param rootPath The path to search for uses of rootNode * @param r...
  * `enter` **(Many-Argument Workhorses)** (Impact: 42.7)
  * `getUsedPropsInternal` **(Compute Cores)** (Impact: 38.3)
  * `VariableDeclarator` **(Compute Cores)** (Impact: 27.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 20`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.037
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.000159
  * `Imports (Out-Degree: 2):` generatePropTypes, models, core, types, node:crypto
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `docs/src/components/pricing/PricingFAQ.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.821)
- **Top Global Matches:** file_cluster_2: 4.821, file_cluster_17: 5.954, file_cluster_13: 6.438
- **Magnitude:** 413.99 | **LOC:** 332 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 0.012; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (5.4%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 2`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.012
  * `Betweenness (structural):` n/a | `Closeness (structural):` 2.7e-05
  * `Imports (Out-Degree: 19):` KeyboardArrowDownRounded, Accordion, AccordionDetails, AccordionSummary, Box, Grid, Link, Paper...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/mui-material/src/SwipeableDrawer/SwipeableDrawer.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.82)
- **Top Global Matches:** file_cluster_4: 6.82, file_cluster_6: 8.581, file_cluster_15: 13.102
- **Magnitude:** 392.0 | **LOC:** 777 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **15**; blast radius 0.085; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (60.6%), Complexity Load (formerly Cognitive Load) (42.0%), Connectivity (formerly Api Exposure) (22.4%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SwipeableDrawer` **(Many-Argument Workhorses)** (Impact: 188.0)
  * `getDomTreeShapes` **(Compute Cores)** (Impact: 18.7)
    * *Intent:* /** */
  * `computeHasNativeHandler` **(Compute Cores)** (Impact: 14.6)
    * *Intent:* /** */
  * `startMaybeSwiping` **(Compute Cores)** (Impact: 12.9)
  * `getTranslate` **(Parameter Forwarders)** (Impact: 4.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 49`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 21`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.085
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.053617
  * `Imports (Out-Degree: 16):` DefaultPropsProvider, Drawer, NoSsr, utils, utils, ownerDocument, ownerWindow, useEnhancedEffect...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `packages/mui-system/src/createStyled/createStyled.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.184)
- **Top Global Matches:** file_cluster_4: 7.184, file_cluster_6: 9.403, file_cluster_12: 12.581
- **Magnitude:** 376.58 | **LOC:** 351 | **CtrlFlow:** 30.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **8**; blast radius 0.492; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (60.3%), Guard Balance (formerly Safety Score) (60.1%), Connectivity (formerly Api Exposure) (50.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `styled` **(Many-Argument Workhorses)** (Impact: 71.2)
  * `createStyled` **(Compute Cores)** (Impact: 60.5)
  * `processStyleVariants` **(Many-Argument Workhorses)** (Impact: 33.1)
  * `muiStyledResolver` **(Defensive Guards)** (Impact: 24.1)
  * `processStyle` **(Defensive Guards)** (Impact: 23.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 28`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.492
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.06681
  * `Imports (Out-Degree: 13):` createTheme, preprocessStyles, styleFunctionSx, styled-engine, capitalize, deepmerge, getDisplayName, isObjectEmpty
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `packages/mui-material/src/Tabs/Tabs.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.316)
- **Top Global Matches:** file_cluster_4: 7.316, file_cluster_10: 9.588, file_cluster_15: 10.218
- **Magnitude:** 373.9 | **LOC:** 1017 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **56** in-repo importer(s); it depends on **24**; blast radius 0.178; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (60.7%), Guard Balance (formerly Safety Score) (51.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (47.9%), Connectivity (formerly Api Exposure) (32.3%)
- **Documentation Coverage:** 96.875% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Tabs` **(Many-Argument Workhorses)** (Impact: 182.1)
  * `getTabsMeta` **(I/O & Config Routines)** (Impact: 19.4)
  * `useUtilityClasses` **(Compute Cores)** (Impact: 17.1)
  * `getConditionalElements` **(I/O & Config Routines)** (Impact: 11.6)
  * `overridesResolver` **(Compute Cores)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 56
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 29`
* *Risk/State:* State Mutation `state_mutation: 22`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 25`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.178
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.053327
  * `Imports (Out-Degree: 25):` DefaultPropsProvider, TabScrollButton, animate, debounce, getActiveElement, isLayoutSupported, memoTheme, ownerDocument...
  * `Imported By (In-Degree: 56):` (Excluded from Brief to save tokens)

### `packages/mui-material/src/Tooltip/Tooltip.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.13)
- **Top Global Matches:** file_cluster_10: 7.13, file_cluster_15: 7.903, file_cluster_12: 8.424
- **Magnitude:** 355.28 | **LOC:** 935 | **CtrlFlow:** 11.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **91** in-repo importer(s); it depends on **21**; blast radius 0.239; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (93.3%), Debt Markers (formerly Tech Debt) (92.9%), Guard Balance (formerly Safety Score) (55.4%), Connectivity (formerly Api Exposure) (29.6%)
- **Documentation Coverage:** 97.4359% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Tooltip` **(Many-Argument Workhorses)** (Impact: 134.1)
  * `handleMouseOver` **(Compute Cores)** (Impact: 13.8)
  * `handleBlur` **(Defensive Guards)** (Impact: 10.8)
  * `useUtilityClasses` **(Callbacks & Closures)** (Impact: 7.9)
  * `overridesResolver` **(Callbacks & Closures)** (Impact: 7.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 33`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 37`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 9`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 26`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.239
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.054275
  * `Imports (Out-Degree: 25):` DefaultPropsProvider, Grow, Popper, capitalize, memoTheme, useControlled, useEventCallback, useForkRef...
  * `Imported By (In-Degree: 91):` (Excluded from Brief to save tokens)

### `packages/mui-material/src/styles/createThemeWithVars.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.167)
- **Top Global Matches:** file_cluster_4: 6.167, file_cluster_15: 10.045, file_cluster_10: 11.033
- **Magnitude:** 350.52 | **LOC:** 993 | **CtrlFlow:** 12.6% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **12**; blast radius 1.169; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.7%), Mutation Surface (formerly State Flux) (39.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (37.1%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createThemeWithVars` **(Many-Argument Workhorses)** (Impact: 221.7)
    * *Intent:* /** * A default `createThemeWithVars` comes with a single color scheme, either `light` or `dark` bas...
  * `attachColorScheme` **(Many-Argument Workhorses)** (Impact: 16.2)
  * `colorMix` **(Compute Cores)** (Impact: 10.8)
  * `getSpacingVal` **(Defensive Guards)** (Impact: 7.7)
  * `setColor` **(State Mutators)** (Impact: 6.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 102`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.169
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.067957
  * `Imports (Out-Degree: 22):` createColorScheme, createGetSelector, createPalette, createThemeNoVars, shouldSkipGeneratingVar, stringifyTheme, system, colorManipulator...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `packages-internal/markdown/loader.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.756)
- **Top Global Matches:** file_cluster_6: 7.756, file_cluster_4: 11.571, file_cluster_8: 15.931
- **Magnitude:** 327.88 | **LOC:** 720 | **CtrlFlow:** 9.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.011; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `demoLoader` **(I/O & Config Routines)** (Impact: 71.0)
    * *Intent:* */ /** */
  * `detectRelativeImports` **(Many-Argument Workhorses)** (Impact: 29.3)
    * *Intent:* /** */
  * `updateRelativeModules` **(Compute Cores)** (Impact: 8.7)
    * *Intent:* /** * Inserts the moduleData into the relativeModules object */
  * `findComponents` **(Callbacks & Closures)** (Impact: 8.4)
    * *Intent:* /** */ /** */
  * `moduleIDToJSIdentifier` **(Callbacks & Closures)** (Impact: 3.3)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 22 instances
* *Async & Concurrency (weighted view):* 98
* *State Mutation (weighted view):* 97
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 82`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 53`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 23`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.011
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` extractImports.mjs, prepareMarkdown.mjs, fs, path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages-internal/markdown/parseMarkdown.mjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.749)
- **Top Global Matches:** file_cluster_4: 6.749, file_cluster_6: 9.237, file_cluster_15: 12.673
- **Magnitude:** 319.1 | **LOC:** 504 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **3**; blast radius 0.287; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Guard Balance (formerly Safety Score) (59.5%), Connectivity (formerly Api Exposure) (28.4%), Complexity Load (formerly Cognitive Load) (27.2%)
- **Documentation Coverage:** 72.704% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createRender` **(Compute Cores)** (Impact: 52.1)
    * *Intent:* * It keeps track of a table of contents and hashes of its items. * This is important to create ancho...
  * `render` **(Compute Cores)** (Impact: 51.6)
    * *Intent:* /** */
  * `heading` **(Compute Cores)** (Impact: 19.1)
  * `checkUrlHealth` **(Many-Argument Workhorses)** (Impact: 18.9)
  * `getHeaders` **(Compute Cores)** (Impact: 15.5)
    * *Intent:* /** * Extract information from the top of the markdown. * For instance, the following input: * * ---...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 80
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 28`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.287
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.001693
  * `Imports (Out-Degree: 2):` prism.mjs, textToHash.mjs, marked
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `packages-internal/scripts/typescript-to-proptypes/src/getPropTypesFromFile.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.816)
- **Top Global Matches:** file_cluster_6: 6.816, file_cluster_4: 11.219, file_cluster_8: 15.282
- **Magnitude:** 309.64 | **LOC:** 751 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 0.037; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (55.3%), Guard Balance (formerly Safety Score) (53.5%), Connectivity (formerly Api Exposure) (20.2%), Complexity Load (formerly Cognitive Load) (16.0%)
- **Documentation Coverage:** 84.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `checkType` **(Compute Cores)** (Impact: 110.8)
  * `checkSymbol` **(Compute Cores)** (Impact: 48.9)
  * `getPropTypesFromFile` **(Compute Cores)** (Impact: 21.0)
  * `getType` **(Compute Cores)** (Impact: 17.6)
  * `getSymbolDocumentation` **(Callbacks & Closures)** (Impact: 15.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 101`, Structural Keywords (return/def/void/export) `structural_boundaries: 164`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 14`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.037
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.000159
  * `Imports (Out-Degree: 2):` createType, models, internal-docs-utils, doctrine, typescript
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/mui-utils/src/useRovingTabIndex/useRovingTabIndex.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.208)
- **Top Global Matches:** file_cluster_4: 9.208, file_cluster_6: 11.865, file_cluster_0: 12.473
- **Magnitude:** 306.26 | **LOC:** 816 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **9**; blast radius 0.086; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (86.1%), Guard Balance (formerly Safety Score) (51.2%), Connectivity (formerly Api Exposure) (41.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (37.1%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `useRovingTabIndexRoot` **(Compute Cores)** (Impact: 60.1)
    * *Intent:* /** * Provides roving tab index behavior for a composite container and its focusable children. * Thi...
  * `onKeyDown` **(Compute Cores)** (Impact: 28.4)
  * `getNextActiveItem` **(Many-Argument Workhorses)** (Impact: 21.3)
    * *Intent:* * Walks the item snapshot to find the next focusable item in the requested direction. * * This is th...
  * `useRovingTabIndexItem` **(Defensive Guards)** (Impact: 15.3)
  * `getNextIndex` **(Many-Argument Workhorses)** (Impact: 14.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 145`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 39`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.086
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.046656
  * `Imports (Out-Degree: 13):` fastObjectShallowCompare, getActiveElement, ownerDocument, setRef, useEnhancedEffect, useEventCallback, useForkRef, RovingTabIndexContext...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/mui-material/src/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 19.69)
- **Top Global Matches:** file_cluster_17: 19.69, file_cluster_15: 19.763, file_cluster_13: 19.803
- **Magnitude:** 295.52 | **LOC:** 421 | **CtrlFlow:** 50.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **93** in-repo importer(s); it depends on **142**; blast radius 0.302; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (50.5%), Complexity Load (formerly Cognitive Load) (26.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (13.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 138`, Structural Keywords (return/def/void/export) `structural_boundaries: 276`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 275`, Imports & Includes `import: 275`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.302
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.002497
  * `Imports (Out-Degree: 142):` Accordion, AccordionActions, AccordionDetails, AccordionSummary, Alert, AlertTitle, AppBar, Autocomplete...
  * `Imported By (In-Degree: 93):` (Excluded from Brief to save tokens)

### `scripts/buildLlmsDocs/index.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.248)
- **Top Global Matches:** file_cluster_8: 8.248, file_cluster_6: 10.392, file_cluster_4: 18.627
- **Magnitude:** 283.64 | **LOC:** 622 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.011; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (59.5%), Concurrency Surface (formerly Concurrency) (52.1%), Complexity Load (formerly Cognitive Load) (42.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `buildLlmsDocs` **(Compute Cores)** (Impact: 48.2)
    * *Intent:* /** * Main build function */
  * `generateLlmsTxt` **(Many-Argument Workhorses)** (Impact: 44.1)
    * *Intent:* /** * Generate llms.txt content for a specific directory */
  * `findComponentsToProcess` **(Compute Cores)** (Impact: 24.1)
    * *Intent:* /** * Find all components using the API docs builder infrastructure */
  * `findNonComponentMarkdownFiles` **(Compute Cores)** (Impact: 22.2)
    * *Intent:* /** * Find all non-component markdown files from specified folders */
  * `extractMarkdownInfo` **(Defensive Guards)** (Impact: 12.9)
    * *Intent:* /** * Extract title and description from markdown content */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 30 instances
* *Async & Concurrency (weighted view):* 11
* *State Mutation (weighted view):* 96
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 36`
* *Architecture:* File & Network I/O `io: 20`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.011
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` api-docs-builder, findComponents, findPagesMarkdown, internal-markdown, generate-llms-txt, string, fs, node:url...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `docs/data/system/spacing/SpacingDemo.tsx` (TYPESCRIPT) | Magnitude: 5.78 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 6), UI Components (ui_framework: 6), Calls & Signatures With Arguments (args: 4)
- `docs/data/material/getting-started/templates/dashboard/components/SessionsChart.tsx` (TYPESCRIPT) | Magnitude: 22.74 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 129), Variable Declarations (core_var_decl: 30), snake_case Names (design_snake_case: 25), UI Components (ui_framework: 19)
- `docs/data/material/components/slider/RangeSlider.tsx` (TYPESCRIPT) | Magnitude: 6.96 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 7), camelCase Names (design_camel_case: 5)
- `packages/mui-material/src/styles/overrides.ts` (TYPESCRIPT) | Magnitude: 23.16 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 133), Structural Keywords (return/def/void/export) (structural_boundaries: 131), Imports & Includes (import: 117), Generics & Type Parameters (generics: 9)
- `packages/mui-material/src/Chip/Chip.d.ts` (TYPESCRIPT) | Magnitude: 1.31 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Documentation Blocks (doc: 21), Branches & Conditionals (branch: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `docs/data/material/components/table/EnhancedTable.js` (JAVASCRIPT) | Magnitude: 117.78 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 301), Variable Declarations (core_var_decl: 85), Structural Keywords (return/def/void/export) (structural_boundaries: 51), snake_case Names (design_snake_case: 47)
- `packages/mui-material/src/ButtonBase/Ripple.js` (JAVASCRIPT) | Magnitude: 13.8 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Documentation Blocks (doc: 9), Variable Declarations (core_var_decl: 7)
- `docs/data/system/display/Overflow.tsx` (TYPESCRIPT) | Magnitude: 5.02 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Variable Declarations (core_var_decl: 5), snake_case Names (design_snake_case: 5)
- `docs/data/material/customization/how-to-customize/OverrideCallbackCssBaseline.js` (JAVASCRIPT) | Magnitude: 4.62 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)
- `docs/data/system/components/stack/ResponsiveStack.js` (JAVASCRIPT) | Magnitude: 3.2 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 5), UI Components (ui_framework: 4), Variable Declarations (core_var_decl: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `docs/data/material/components/skeleton/SkeletonTypography.js` (JAVASCRIPT) | Magnitude: 9.74 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 8), UI Components (ui_framework: 7), Variable Declarations (core_var_decl: 6)
- `test/regressions/fixtures/CssVarsProvider/DarkModeSpecificity.js` (JAVASCRIPT) | Magnitude: 0.0 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Branches & Conditionals (branch: 3), Calls & Signatures With Arguments (args: 3)
- `docs/data/material/integrations/routing/ListRouter.js` (JAVASCRIPT) | Magnitude: 16.84 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), UI Components (ui_framework: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Imports & Includes (import: 14)
- `packages/mui-codemod/src/v5.0.0/jss-to-tss-react.test/expected-withStyles.js` (JAVASCRIPT) | Magnitude: 14.82 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Variable Declarations (core_var_decl: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 12), UI Components (ui_framework: 11)
- `packages/mui-codemod/src/v5.0.0/jss-to-styled.test/first.actual.js` (JAVASCRIPT) | Magnitude: 38.58 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 177), Structural Keywords (return/def/void/export) (structural_boundaries: 28), UI Components (ui_framework: 21), Variable Declarations (core_var_decl: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `packages/mui-system/src/compose/compose.js` (JAVASCRIPT) | Magnitude: 22.3 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Calls & Signatures With Arguments (args: 6), Closures & Lambdas (closures: 5)
- `packages/mui-utils/src/elementTypeAcceptingRef/elementTypeAcceptingRef.test.tsx` (TYPESCRIPT) | Magnitude: 32.24 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 104), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Calls & Signatures With Arguments (args: 28), Closures & Lambdas (closures: 20)
- `docs/data/material/components/no-ssr/FrameDeferring.tsx` (TYPESCRIPT) | Magnitude: 9.44 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 8), UI Components (ui_framework: 7)
- `packages/mui-material/src/RadioGroup/RadioGroup.js` (JAVASCRIPT) | Magnitude: 31.46 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 14), Imports & Includes (import: 10)
- `packages/mui-icons-material/lib/BathroomTwoTone.js` (JAVASCRIPT) | Magnitude: 18.82 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Variable Declarations (core_var_decl: 4), Imports & Includes (import: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `docs/data/material/components/breadcrumbs/IconBreadcrumbs.js` (JAVASCRIPT) | Magnitude: 5.46 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 9)
- `packages-internal/scripts/typescript-to-proptypes/test/sort-unions/input.d.ts` (TYPESCRIPT) | Magnitude: 0.18 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Branches & Conditionals (branch: 3), Public / Exported Surface (api: 2), Documentation Blocks (doc: 2)
- `packages/mui-styled-engine/src/StyledEngineProvider/StyledEngineProvider.d.ts` (TYPESCRIPT) | Magnitude: 0.18 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Branches & Conditionals (branch: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2)
- `packages/mui-styled-engine-sc/src/StyledEngineProvider/StyledEngineProvider.d.ts` (TYPESCRIPT) | Magnitude: 0.18 | Delta: **0.129** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Branches & Conditionals (branch: 3), Public / Exported Surface (api: 2), Space Indentation (indent_spaces: 2)
- `packages/mui-material/src/SvgIcon/createSvgIcon.d.ts` (TYPESCRIPT) | Magnitude: 0.14 | Delta: **0.146** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Branches & Conditionals (branch: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `packages-internal/scripts/typescript-to-proptypes/test/injector-should-include-filename-based/input.tsx` (TYPESCRIPT) | Magnitude: 7.8 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 3), Space Indentation (indent_spaces: 3), Branches & Conditionals (branch: 2)
- `packages/mui-system/src/breakpoints/breakpoints.d.ts` (TYPESCRIPT) | Magnitude: 1.22 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 19), Space Indentation (indent_spaces: 12), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 10), Generics & Type Parameters (generics: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `packages/mui-material/src/TableBody/TableBody.js` (JAVASCRIPT) | Magnitude: 11.78 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Variable Declarations (core_var_decl: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 12), snake_case Names (design_snake_case: 9)
- `packages/mui-material/src/TableFooter/TableFooter.js` (JAVASCRIPT) | Magnitude: 11.78 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Variable Declarations (core_var_decl: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 12), snake_case Names (design_snake_case: 9)
- `packages/mui-material/src/TableHead/TableHead.js` (JAVASCRIPT) | Magnitude: 11.78 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Variable Declarations (core_var_decl: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 12), snake_case Names (design_snake_case: 9)
- `packages/mui-system/src/propsToClassKey/propsToClassKey.d.ts` (TYPESCRIPT) | Magnitude: 0.13 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Branches & Conditionals (branch: 1), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `packages/mui-utils/src/index.ts` (TYPESCRIPT) | Magnitude: 71.1 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 56), Public / Exported Surface (api: 55), Imports & Includes (import: 55), Branches & Conditionals (branch: 50)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/mui-codemod/src/v7.0.0/lab-removed-components/test-cases/barrel-file-expected.js` (JAVASCRIPT) | Magnitude: 15.6 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), UI Components (ui_framework: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Imports & Includes (import: 1)
- `packages/mui-codemod/src/deprecations/all/postcss.config.js` (JAVASCRIPT) | Magnitude: 17.96 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Imports & Includes (import: 16), Public / Exported Surface (api: 1), State Mutation (state_mutation: 1)
- `packages/mui-material/src/locale/index.ts` (TYPESCRIPT) | Magnitude: 0.08 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 60), Public / Exported Surface (api: 60), Imports & Includes (import: 60)
- `packages/mui-material/src/utils/index.d.ts` (TYPESCRIPT) | Magnitude: 1.82 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 21), Public / Exported Surface (api: 21), Imports & Includes (import: 21), Branches & Conditionals (branch: 20)
- `packages/mui-codemod/src/v5.0.0/path-imports.test/expected.js` (JAVASCRIPT) | Magnitude: 16.26 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 63), Imports & Includes (import: 63)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `.github/workflows/mark-duplicate.yml` (YAML) | Magnitude: 15.42 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Calls & Signatures With Arguments (args: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Branches & Conditionals (branch: 1)
- `docs/data/material/components/timeline/LeftAlignedTimeline.js` (JAVASCRIPT) | Magnitude: 3.8 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), UI Components (ui_framework: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 7)
- `packages-internal/scripts/typescript-to-proptypes/test/union-props/input.d.ts` (TYPESCRIPT) | Magnitude: 0.39 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Public / Exported Surface (api: 6), Class / Struct Declarations (class_start: 4), Space Indentation (indent_spaces: 4)
- `docs/data/material/components/timeline/ColorsTimeline.js` (JAVASCRIPT) | Magnitude: 3.5 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), UI Components (ui_framework: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 6)
- `docs/src/components/blog/material-ui-v6-is-out/FreeTemplatesBento.js` (JAVASCRIPT) | Magnitude: 4.8 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `packages/mui-material/src/styles/createGetSelector.ts` (TYPESCRIPT) | Magnitude: 29.3 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Branches & Conditionals (branch: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Variable Declarations (core_var_decl: 7)
- `docs/data/material/components/tooltips/AnchorElTooltips.tsx` (TYPESCRIPT) | Magnitude: 13.98 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Variable Declarations (core_var_decl: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9), UI Components (ui_framework: 6)
- `packages/mui-system/src/styleFunctionSx/extendSxProp.d.ts` (TYPESCRIPT) | Magnitude: 0.2 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Branches & Conditionals (branch: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `packages/mui-material/src/Tooltip/Tooltip.d.ts` (TYPESCRIPT) | Magnitude: 0.59 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Documentation Blocks (doc: 30), Branches & Conditionals (branch: 20)
- `packages/mui-material/src/Slider/SliderValueLabel.tsx` (TYPESCRIPT) | Magnitude: 8.96 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 10), UI Components (ui_framework: 7), Variable Declarations (core_var_decl: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `packages-internal/core-docs/src/branding/brandingTheme.ts` (TYPESCRIPT) | Magnitude: 648.46 | Delta: **0.137** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1462), Short-Circuit Boolean Operators (short_circuit: 251), Structural Keywords (return/def/void/export) (structural_boundaries: 67), Calls & Signatures With Arguments (args: 31)
- `scripts/generateProptypes.ts` (TYPESCRIPT) | Magnitude: 181.68 | Delta: **0.156** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 288), Structural Keywords (return/def/void/export) (structural_boundaries: 55), Variable Declarations (core_var_decl: 37), camelCase Names (design_camel_case: 27)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `packages/mui-utils/src/unsupportedProp/unsupportedProp.test.ts` (TYPESCRIPT) | Magnitude: 15.4 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Variable Declarations (core_var_decl: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Test Assertions (test: 5)
- `packages-internal/markdown/textToHash.test.mjs` (JAVASCRIPT) | Magnitude: 15.64 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 6), Test Assertions (test: 6)
- `packages/mui-icons-material/lib/ShowerTwoTone.js` (JAVASCRIPT) | Magnitude: 18.78 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Variable Declarations (core_var_decl: 4), Imports & Includes (import: 3)
- `packages/mui-material/src/utils/useFocusableWhenDisabled.test.tsx` (TYPESCRIPT) | Magnitude: 16.22 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Test Assertions (test: 12), Calls & Signatures With Arguments (args: 9)
- `packages/mui-lab/src/LocalizationProvider/LocalizationProvider.tsx` (TYPESCRIPT) | Magnitude: 8.54 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 6), Branches & Conditionals (branch: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `docs/data/material/components/progress/CircularIntegration.js` (JAVASCRIPT) | Magnitude: 24.44 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 77), Variable Declarations (core_var_decl: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 15), UI Components (ui_framework: 13)
- `docs/data/material/components/skeleton/Facebook.js` (JAVASCRIPT) | Magnitude: 20.62 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Variable Declarations (core_var_decl: 22), snake_case Names (design_snake_case: 22), UI Components (ui_framework: 17)
- `examples/material-ui-nextjs-pages-router/src/Link.js` (JAVASCRIPT) | Magnitude: 17.14 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Variable Declarations (core_var_decl: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 10), camelCase Names (design_camel_case: 6)
- `packages/mui-utils/src/elementTypeAcceptingRef/elementTypeAcceptingRef.ts` (TYPESCRIPT) | Magnitude: 32.58 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Branches & Conditionals (branch: 5), Variable Declarations (core_var_decl: 5)
- `docs/pages/experiments/index.js` (JAVASCRIPT) | Magnitude: 29.44 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 132), Variable Declarations (core_var_decl: 26), snake_case Names (design_snake_case: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 21)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `packages-internal/api-docs-builder/ApiBuilders/ComponentApiBuilder.ts` -> **Brijesh Bittu** (100.0% isolated ownership) | Magnitude: 800.08
- `packages/mui-material/src/Slider/useSlider.ts` -> **Albert Yu** (100.0% isolated ownership) | Magnitude: 649.3
- `packages-internal/core-docs/src/branding/brandingTheme.ts` -> **Brijesh Bittu** (100.0% isolated ownership) | Magnitude: 648.46
- `packages-internal/api-docs-builder/ApiBuilders/HookApiBuilder.ts` -> **Brijesh Bittu** (100.0% isolated ownership) | Magnitude: 470.08
- `packages-internal/scripts/typescript-to-proptypes/src/injectPropTypesInFile.ts` -> **Jose C Quintas Jr** (100.0% isolated ownership) | Magnitude: 425.54

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/mui-styled-engine/src/index.js` -> **Severity: 6.264** (Embedded: 0.1044 * Error Risk: 60.0%)
- `packages/mui-utils/src/composeClasses/composeClasses.ts` -> **Severity: 6.245** (Embedded: 0.1 * Error Risk: 62.4472%)
- `packages/mui-material/src/SvgIcon/createSvgIcon.js` -> **Severity: 5.62** (Embedded: 0.1038 * Error Risk: 54.1334%)
- `packages/mui-material/src/DefaultPropsProvider/DefaultPropsProvider.tsx` -> **Severity: 5.41** (Embedded: 0.0964 * Error Risk: 56.1121%)
- `packages/mui-system/src/DefaultPropsProvider/DefaultPropsProvider.tsx` -> **Severity: 5.184** (Embedded: 0.0648 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `packages/mui-material/src/SvgIcon/SvgIcon.js` -> **Severity: 3945.7** (Blast Radius: 39.457 * Doc Risk: 100.0%)
- `packages/mui-utils/src/generateUtilityClass/generateUtilityClass.ts` -> **Severity: 2608.5** (Blast Radius: 26.085 * Doc Risk: 100.0%)
- `packages/mui-material/src/SvgIcon/svgIconClasses.ts` -> **Severity: 2495.6** (Blast Radius: 24.956 * Doc Risk: 100.0%)
- `packages/mui-utils/src/ClassNameGenerator/ClassNameGenerator.ts` -> **Severity: 2405.9** (Blast Radius: 24.059 * Doc Risk: 100.0%)
- `packages/mui-utils/src/generateUtilityClasses/generateUtilityClasses.ts` -> **Severity: 1441.2** (Blast Radius: 14.412 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 319 literal sites + 1 sites through wrappers = 320
- **`panics_and_aborts`:** 249 literal sites + 2 sites through wrappers = 251

- `noComponent` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `docs/src/modules/components/RichMarkdownElement.js`
- `onEntered` (function, debug_prints, primitive): 1 call sites in 1 files -- `packages/mui-material/src/Modal/Modal.spec.tsx`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 80435 call pairs -- scoped 17.8%, unique 0.0%, ambiguous 17.0%, external 65.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 64630 | 12.3% | 0.0% | 19.3% | 68.4% |
| typescript | 15765 | 40.3% | 0.0% | 7.3% | 52.3% |
| html | 40 | 20.0% | 0.0% | 0.0% | 80.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 4119 source files by call graph, 0 headers by include count, 33029 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/mui-material/src/SvgIcon/createSvgIcon.js` | 10027 | 0 | 0 |
| `packages/mui-system/src/createBox/createBox.js` | 952 | 1065 | 199 |
| `packages/mui-material/src/IconButton/IconButton.js` | 174 | 179 | 99 |
| `packages-internal/waterfall/Queue.mjs` | 148 (+20 possible) | 189 | 206 |
| `packages/mui-utils/src/generateUtilityClass/generateUtilityClass.ts` | 139 | 138 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @babel/runtime | 9690 | 9826 | 0 |
| @mui/material | 2484 | 8739 | 0 |
| @mui/icons-material | 521 | 1317 | 0 |
| @mui/utils | 412 | 695 | 0 |
| chai | 403 | 403 | 0 |
| prop-types | 384 | 384 | 0 |
| @mui/system | 325 | 423 | 0 |
| @mui/internal-test-utils | 214 | 215 | 0 |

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
