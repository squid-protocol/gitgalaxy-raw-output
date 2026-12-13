# ARCHITECTURAL_BRIEF: gutenberg
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/wordpress/gutenberg.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 11365 analyzed artifact(s), 805441 LOC.
- **Load-bearing artifact:** `packages/block-editor/src/store/index.js` -- 230 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packages/block-library/src/index.js` -- pulls in 131 dependencies, the widest assembly point in the scan.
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
| Total Artifacts | 12229 |
| Analyzed Artifacts (Scanned) | 11365 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 864 |
| Total LOC | 805441 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 92.9% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.9103 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1223 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.3155 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1295 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 4202 | 442351 | 37.0% |
| TYPESCRIPT | 2427 | 225908 | 21.4% |
| JSON | 1102 | 35260 | 9.7% |
| MARKDOWN | 932 | 0 | 8.2% |
| CSS | 817 | 34267 | 7.2% |
| HTML | 675 | 2134 | 5.9% |
| PHP | 477 | 53816 | 4.2% |
| XML | 381 | 1 | 3.4% |
| PLAINTEXT | 225 | 2 | 2.0% |
| YAML | 33 | 2386 | 0.3% |
| JAVA | 29 | 4089 | 0.3% |
| SWIFT | 20 | 2749 | 0.2% |
| SHELL | 13 | 809 | 0.1% |
| GROOVY | 9 | 424 | 0.1% |
| KOTLIN | 9 | 782 | 0.1% |
| OBJECTIVE-C | 6 | 134 | 0.1% |
| RUBY | 4 | 110 | 0.0% |
| BATCH | 3 | 211 | 0.0% |
| PYTHON | 1 | 8 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 11363 |
| unknown | unknown | 2 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 39%, Declarative / Non-Code 17%, Callbacks & Closures Files 15%, Large Core Modules (2) 7%, Large Core Modules 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 10205 | 89.8% |
| Unknown | 2 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1155 | 10.2% |
| Static: Minified & Vendor Opaque Mass | 3 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 864*

**Composition by Extension & Reason:**
- `.png`: 176x Excluded (Explicitly Denied Extension: '.png')
- `.html`: 94x Excluded: Neighborhood Micro-Mass Limit Exceeded, 33x Excluded (Saturation: Line 2 exceeds 500 chars), 15x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.snap`: 121x Unsupported Format (.snap), 10x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 9x Excluded (Unsupported Extension: '.snap')
- `.js`: 36x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 34x Excluded (Saturation: Line 8 exceeds 500 chars), 2x Excluded (Saturation: Line 14 exceeds 500 chars)
- `.md`: 48x Excluded (ignored directory: docs), 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (ignored directory: release)
- `no_extension`: 42x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 9x Unsupported Format (.undeterminable), 4x Excluded (Unsupported Extension: '.xcworkspacedata')
- `.mustache`: 38x Excluded (Unsupported Extension: '.mustache'), 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Excluded (ignored directory: docs), 1x Excluded (ignored directory: .vscode)
- `.jpg`: 18x Excluded (Explicitly Denied Extension: '.jpg')
- `.css`: 18x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.template`: 14x Excluded (Unsupported Extension: '.template')
- `.woff2`: 11x Excluded (Explicitly Denied Extension: '.woff2')
- `.ttf`: 10x Excluded (Explicitly Denied Extension: '.ttf')
- `.ts`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.txt`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 6.3 | 3.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 89.5 | 16.6 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 3.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.7 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 17.4 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 9.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 15.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 67.4 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 3.4 | 0.5 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 73.2 | 4.6 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 25.6 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 99.9 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 2542 | 683 | 0 | `packages/core-data/src/utils/test/crdt-blocks.ts` |
| cleanup | 531 | 282 | 0 | `lib/class-wp-theme-json-gutenberg.php` |
| guards | 14830 | 2602 | 3 | `lib/class-wp-theme-json-gutenberg.php` |
| danger | 3251 | 1086 | 0 | `packages/data/src/types.ts` |
| concurrency | 29681 | 1335 | 2 | `test/e2e/specs/editor/blocks/navigation.spec.js` |
| connectivity | 16147 | 5603 | 3 | `packages/theme/src/prebuilt/css/design-tokens.css` |
| io | 969 | 303 | 0 | `phpunit/media/class-gutenberg-rest-attachments-controller-test.php` |
| crypto | 5 | 5 | 0 | `packages/env/lib/md5.js` |
| ipc | 45 | 21 | 0 | `packages/worker-threads/src/test/main-thread.test.ts` |
| time | 408 | 125 | 0 | `packages/components/src/calendar/stories/date-range-calendar.story.tsx` |
| serialization | 334 | 179 | 0 | `packages/element/src/test/create-interpolate-element.tsx` |
| regex | 1856 | 632 | 0 | `packages/autop/src/index.ts` |
| events | 1695 | 539 | 0 | `packages/interactivity/src/proxies/test/state-proxy.ts` |
| tests | 39162 | 1318 | 4 | `packages/block-editor/src/store/test/reducer.js` |
| docs | 22138 | 6632 | 4 | `packages/editor/src/store/selectors.js` |
| debt | 2122 | 646 | 0 | `packages/block-editor/src/store/test/actions.js` |
| mutation | 118959 | 6835 | 28 | `packages/global-styles-ui/src/font-library/lib/inflate.js` |
| dead_code | 2307 | 530 | 0 | `phpunit/class-wp-theme-json-test.php` |
| credential | 106 | 55 | 0 | `packages/dataviews/src/dataviews-picker/stories/fixtures.tsx` |
| threat | 60 | 21 | 0 | `platform-docs/src/components/HomepageBlocks/index.js` |
| ml_ai | 237 | 81 | 0 | `test/integration/fixtures/blocks/core__math.html` |
| ui | 30296 | 3721 | 8 | `packages/components/src/menu/stories/index.story.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `phpunit/media/class-gutenberg-rest-attachments-controller-test.php` (Hits: 26)
- `test/integration/fixtures/blocks/core__gallery__deprecated-7.html` (Hits: 24)
- `test/integration/fixtures/blocks/core__gallery__deprecated-7.serialized.html` (Hits: 24)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.js** (`packages/block-editor/src/store/index.js`) — 230 inbound connections
2. **index.ts** (`packages/components/src/context/index.ts`) — 182 inbound connections
3. **index.js** (`packages/editor/src/store/index.js`) — 165 inbound connections
4. **selectors.js** (`packages/block-editor/src/store/selectors.js`) — 151 inbound connections
5. **index.ts** (`packages/dataviews/src/types/index.ts`) — 145 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.js** (`packages/block-library/src/index.js`) — 131 outbound dependencies
2. **index.ts** (`packages/components/src/index.ts`) — 130 outbound dependencies
3. **load.php** (`lib/load.php`) — 115 outbound dependencies
4. **index.js** (`packages/block-editor/src/components/index.js`) — 111 outbound dependencies
5. **style.scss** (`packages/block-library/src/style.scss`) — 92 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `inflate` **(Many-Argument Workhorses)** (@ `packages/global-styles-ui/src/font-library/lib/inflate.js`) -> Impact: **478.3** | LOC: 1426
- `gutenberg_get_layout_style` **(Many-Argument Workhorses)** (@ `lib/block-supports/layout.php`) -> Impact: **278.4** | LOC: 363
  * *Intent:* /** * Generates the CSS corresponding to the provided layout. * * @param string $selector CSS selector. * @param array $layout Layout object. The one ...
- `Image` **(Many-Argument Workhorses)** (@ `packages/block-library/src/image/image.js`) -> Impact: **269.4** | LOC: 1032
- `gutenberg_render_layout_support_flag` **(Many-Argument Workhorses)** (@ `lib/block-supports/layout.php`) -> Impact: **213.7** | LOC: 429
  * *Intent:* /** * Renders the layout config to the block wrapper. * * @param string $block_content Rendered block content. * @param array $block Block object. * @...
- `ValidationComponent` **(Compute Cores)** (@ `packages/dataviews/src/dataform/stories/validation.tsx`) -> Impact: **212.5** | LOC: 970
- `transformToStyles` **(Many-Argument Workhorses)** (@ `packages/global-styles-engine/src/core/render.tsx`) -> Impact: **192.6** | LOC: 345
- `FontLibraryProvider` **(Defensive Guards)** (@ `packages/global-styles-ui/src/font-library/context.tsx`) -> Impact: **191.7** | LOC: 525
- `Navigation` **(Many-Argument Workhorses)** (@ `packages/block-library/src/navigation/edit/index.js`) -> Impact: **189.3** | LOC: 929
- `RichTextWrapper` **(Many-Argument Workhorses)** (@ `packages/block-editor/src/components/rich-text/index.native.js`) -> Impact: **185.1** | LOC: 619
- `FormTokenField` **(Compute Cores)** (@ `packages/components/src/form-token-field/index.tsx`) -> Impact: **173.3** | LOC: 723
  * *Intent:* /** * A `FormTokenField` is a field similar to the tags and categories fields in the interim editor chrome, * or the "to" field in Mail on OS X. Token...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `test/e2e/specs/editor/various` | 100 | 11896.6 | 30.57% | 0.0% |
| `packages/global-styles-ui/src/font-library/lib` | 4 | 7993.78 | 73.08% | 30.0% |
| `test/e2e/specs/interactivity` | 31 | 7052.23 | 9.89% | 0.0% |
| `lib` | 26 | 6361.2 | 19.02% | 17.36% |
| `__monolith__` | 17 | 6310.16 | 0.25% | 2.22% |
| `test/e2e/specs/editor/blocks` | 39 | 6249.16 | 24.06% | 0.0% |
| `packages/vips` | 5 | 5021.44 | 0.0% | 0.0% |
| `test/e2e/specs/editor/collaboration` | 16 | 4129.87 | 51.42% | 0.0% |
| `test/e2e/specs/site-editor` | 48 | 3842.02 | 8.08% | 0.0% |
| `packages/icons/src/library` | 331 | 3482.12 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `packages/block-library/src/navigation-submenu/transforms.js` -> **100.0%** Exposure
- `lib/experimental/font-face/bc-layer/class-wp-fonts-provider.php` -> **100.0%** Exposure
- `lib/experimental/font-face/bc-layer/class-wp-fonts-resolver.php` -> **100.0%** Exposure
- `lib/experimental/font-face/bc-layer/class-wp-fonts-utils.php` -> **100.0%** Exposure
- `lib/experimental/font-face/bc-layer/class-wp-fonts.php` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `bin/api-docs/gen-block-lib-list.js` -> **100.0%** Exposure
- `packages/a11y/src/shared/clear.js` -> **100.0%** Exposure
- `packages/a11y/src/shared/filter-message.js` -> **100.0%** Exposure
- `packages/a11y/src/shared/index.js` -> **100.0%** Exposure
- `packages/a11y/src/shared/test/clear.test.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `phpunit/class-wp-theme-json-test.php` -> **142** Orphaned Functions | **0** Duplicates
- `packages/react-native-bridge/android/react-native-bridge/src/main/java/org/wordpress/mobile/WPAndroidGlue/WPAndroidGlueCode.java` -> **79** Orphaned Functions | **0** Duplicates
- `packages/block-editor/src/store/test/actions.js` -> **0** Orphaned Functions | **60** Duplicates
- `phpunit/tests/collaboration/wpHttpPollingSyncServer.php` -> **60** Orphaned Functions | **0** Duplicates
- `packages/react-native-bridge/android/react-native-bridge/src/main/java/org/wordpress/mobile/ReactNativeGutenbergBridge/RNReactNativeGutenbergBridgeModule.java` -> **57** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `test/e2e/specs/editor/blocks/avatar.spec.js` -> **99.8994%** Exposure
- `packages/eslint-plugin/rules/__tests__/no-unknown-ds-tokens.js` -> **99.2872%** Exposure
- `packages/e2e-tests/plugins/connectors-test-provider.php` -> **99.1938%** Exposure
- `test/e2e/specs/editor/various/autocomplete-and-mentions.spec.js` -> **98.6603%** Exposure
- `test/e2e/specs/admin/connectors.spec.js` -> **26.8157%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `16` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `15588` packages imported that bypass the dependency whitelist.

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/vips/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/global-styles-ui/src/font-library/lib/inflate.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.676)
- **Top Global Matches:** file_cluster_6: 6.676, file_cluster_4: 8.468, file_cluster_15: 16.053
- **Magnitude:** 3827.8 | **LOC:** 4096 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 0.077; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.2%), Guard Balance (formerly Safety Score) (86.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 87.0968% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inflate` **(Many-Argument Workhorses)** (Impact: 478.3)
  * `inflate_table` **(Many-Argument Workhorses)** (Impact: 156.9)
  * `inflate_fast` **(Many-Argument Workhorses)** (Impact: 100.5)
    * *Intent:* */
  * `push` **(Many-Argument Workhorses)** (Impact: 63.1)
    * *Intent:* * We strongly recommend to use `Uint8Array` on input for best speed (output * format is detected aut...
  * `Inflate` **(Compute Cores)** (Impact: 34.4)
    * *Intent:* * var pako = require('pako') * , chunk1 = Uint8Array([1,2,3,4,5,6,7,8,9]) * , chunk2 = Uint8Array([1...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 802 instances
* *State Mutation (weighted view):* 2579
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 429`, Structural Keywords (return/def/void/export) `structural_boundaries: 372`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 44`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 975`, Commented-Out Code `dead_code: 80`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.077
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00021
  * `Imports (Out-Degree: 3):` common, adler32, common, crc32, inffast, inftrees, common, strings...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/class-wp-theme-json-gutenberg.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.143)
- **Top Global Matches:** file_cluster_6: 6.143, file_cluster_8: 11.602, file_cluster_4: 13.315
- **Magnitude:** 3513.36 | **LOC:** 5073 | **CtrlFlow:** 26.5% | **Authorship Centralization:** 35.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); blast radius 1.169; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (66.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_layout_styles` **(Many-Argument Workhorses)** (Impact: 125.5)
    * *Intent:* /** * Gets the CSS layout rules for a particular block from theme.json layout definitions. * * @sinc...
  * `compute_style_properties` **(Many-Argument Workhorses)** (Impact: 100.8)
    * *Intent:* * @since 5.9.0 Added the `$settings` and `$properties` parameters. * @since 6.1.0 Added `$theme_json...
  * `get_block_nodes` **(Many-Argument Workhorses)** (Impact: 95.2)
    * *Intent:* * An internal method to get the block nodes from a theme.json file. * * @since 6.1.0 * * @param arra...
  * `get_styles_for_block` **(Many-Argument Workhorses)** (Impact: 79.6)
    * *Intent:* /** * Gets the CSS rules for a particular block from theme.json. * * @since 6.1.0 * @since 6.6.0 Set...
  * `sanitize` **(Many-Argument Workhorses)** (Impact: 79.4)
    * *Intent:* /** * Sanitizes the input according to the schemas. * * @since 5.8.0 * @since 5.9.0 Added the `$vali...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 602 instances
* *State Mutation (weighted view):* 1898
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 615`, Structural Keywords (return/def/void/export) `structural_boundaries: 361`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 694`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 259`, Documentation Blocks `doc: 101`, Immutability (const/readonly/final) `immutability_locks: 18`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.169
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.001409
  * `Imports (Out-Degree: 3):` None
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `packages/global-styles-ui/src/font-library/lib/lib-font.browser.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.926)
- **Top Global Matches:** file_cluster_10: 6.926, file_cluster_15: 7.15, file_cluster_11: 8.104
- **Magnitude:** 2518.42 | **LOC:** 3862 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.063; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.7%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (74.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Compute Cores)** (Impact: 21.9)
  * `createSubTable` **(Compute Cores)** (Impact: 20.6)
  * `constructor` **(Many-Argument Workhorses)** (Impact: 18.2)
  * `constructor` **(Callbacks & Closures)** (Impact: 17.9)
  * `buildWoffLazyLookups` **(Many-Argument Workhorses)** (Impact: 17.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 206 instances
* *Async & Concurrency (weighted view):* 147
* *State Mutation (weighted view):* 1216
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 206`, Structural Keywords (return/def/void/export) `structural_boundaries: 1048`, Calls & Signatures With Arguments `args: 586`, Function Declarations `func_start: 324`, Class / Struct Declarations `class_start: 165`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 804`, Commented-Out Code `dead_code: 17`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 48`, Async & Concurrency `concurrency: 97`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 41`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.063
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000225
  * `Imports (Out-Degree: 2):` inflate, unbrotli
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/global-styles-ui/src/font-library/lib/unbrotli.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.829)
- **Top Global Matches:** file_cluster_4: 5.829, file_cluster_15: 8.604, file_cluster_16: 10.044
- **Magnitude:** 1646.66 | **LOC:** 2689 | **CtrlFlow:** 10.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 0.077; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.2%)
- **Documentation Coverage:** 96.3636% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BrotliDecompress` **(Many-Argument Workhorses)** (Impact: 102.3)
  * `ReadHuffmanCode` **(Many-Argument Workhorses)** (Impact: 70.3)
  * `CopyUncompressedBlockToOutput` **(Many-Argument Workhorses)** (Impact: 44.7)
  * `ReadHuffmanCodeLengths` **(Many-Argument Workhorses)** (Impact: 37.9)
  * `BrotliBuildHuffmanTable` **(Many-Argument Workhorses)** (Impact: 36.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 286 instances
* *State Mutation (weighted view):* 976
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 193`, Structural Keywords (return/def/void/export) `structural_boundaries: 341`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 49`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 404`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 15`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.077
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00021
  * `Imports (Out-Degree: 0):` bit_reader, context, decode, decode, dictionary, dictionary-browser, dictionary.bin.js, huffman...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/e2e/specs/interactivity/directive-each.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.921)
- **Top Global Matches:** file_cluster_10: 4.921, file_cluster_2: 7.141, file_cluster_13: 7.65
- **Magnitude:** 1412.37 | **LOC:** 705 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.05; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (48.0%), Guard Balance (formerly Safety Score) (38.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 296
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 235`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 29`
* *Risk/State:* State Mutation `state_mutation: 7`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 216`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 159`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` fixtures
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/block-editor/src/store/reducer.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.077)
- **Top Global Matches:** file_cluster_4: 6.077, file_cluster_6: 10.223, file_cluster_15: 11.676
- **Magnitude:** 1305.56 | **LOC:** 3138 | **CtrlFlow:** 21.0% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **9**; blast radius 0.796; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (84.5%), Connectivity (formerly Api Exposure) (79.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (67.4%), Guard Balance (formerly Safety Score) (54.6%)
- **Documentation Coverage:** 11.2245% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `withDerivedBlockEditingModes` **(Defensive Guards)** (Impact: 106.6)
    * *Intent:* /** * Higher-order reducer that adds derived block editing modes to the state. * * This function wra...
  * `getDerivedBlockEditingModesForTree` **(Many-Argument Workhorses)** (Impact: 68.2)
    * *Intent:* /** * Computes and returns derived block editing modes for a given block tree. * * This function cal...
  * `withBlockTree` **(Compute Cores)** (Impact: 47.1)
    * *Intent:* /** * Higher-order reducer intended to compute full block objects key for each block in the post. * ...
  * `selectionHelper` **(Compute Cores)** (Impact: 35.7)
    * *Intent:* /** * Internal helper reducer for selectionStart and selectionEnd. Can hold a block * selection, rep...
  * `selection` **(Defensive Guards)** (Impact: 34.0)
    * *Intent:* /** * Reducer returning the selection state. * * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 129 instances
* *State Mutation (weighted view):* 407
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 396`, Structural Keywords (return/def/void/export) `structural_boundaries: 443`, Calls & Signatures With Arguments `args: 134`, Function Declarations `func_start: 65`
* *Risk/State:* State Mutation `state_mutation: 149`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 98`, Documentation Blocks `doc: 60`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.796
  * `Betweenness (structural):` 8e-06 | `Closeness (structural):` 0.015121
  * `Imports (Out-Degree: 4):` lock-unlock, array, defaults, private-keys, blocks, compose, data, deprecated...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `test/e2e/specs/interactivity/router-regions.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.265)
- **Top Global Matches:** file_cluster_10: 5.265, file_cluster_2: 6.821, file_cluster_13: 7.303
- **Magnitude:** 1248.26 | **LOC:** 769 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 75.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.05; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (47.2%), Guard Balance (formerly Safety Score) (36.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (27.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 301
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 258`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Async & Concurrency `concurrency: 241`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Test Assertions `test: 165`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` fixtures, test
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `changelog.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1185.38 | **LOC:** 59269 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/block-supports/layout.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.76)
- **Top Global Matches:** file_cluster_6: 7.76, file_cluster_8: 9.906, file_cluster_4: 15.539
- **Magnitude:** 1147.28 | **LOC:** 1259 | **CtrlFlow:** 27.4% | **Authorship Centralization:** 83.3%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 0.411; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `gutenberg_get_layout_style` **(Many-Argument Workhorses)** (Impact: 278.4)
    * *Intent:* /** * Generates the CSS corresponding to the provided layout. * * @param string $selector CSS select...
  * `gutenberg_render_layout_support_flag` **(Many-Argument Workhorses)** (Impact: 213.7)
    * *Intent:* /** * Renders the layout config to the block wrapper. * * @param string $block_content Rendered bloc...
  * `gutenberg_restore_group_inner_container` **(Many-Argument Workhorses)** (Impact: 25.3)
    * *Intent:* /** * For themes without theme.json file, make sure * to restore the inner div for the group block *...
  * `gutenberg_restore_image_outer_container` **(Many-Argument Workhorses)** (Impact: 19.8)
    * *Intent:* /** * For themes without theme.json file, make sure * to restore the outer div for the aligned image...
  * `gutenberg_get_block_style_variation_name_from_registered_style` **(Compute Cores)** (Impact: 13.2)
    * *Intent:* /** * Layout block support flag. * * @package gutenberg */ /** * Get the first style variation name ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 179 instances
* *State Mutation (weighted view):* 564
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 183`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 206`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 75`, Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.411
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000983
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `test/e2e/specs/editor/collaboration/collaboration-refresh.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.935)
- **Top Global Matches:** file_cluster_12: 6.935, file_cluster_7: 7.582, file_cluster_5: 8.202
- **Magnitude:** 1131.72 | **LOC:** 182 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.05; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (86.2%), Guard Balance (formerly Safety Score) (45.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (8.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 111
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 7`
* *Architecture:* Async & Concurrency `concurrency: 41`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 3`, Test Assertions `test: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` fixtures, collaboration-utils, test, e2e-test-utils-playwright
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/global-styles-engine/src/core/render.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.919)
- **Top Global Matches:** file_cluster_8: 11.919, file_cluster_3: 15.428, file_cluster_6: 23.456
- **Magnitude:** 1124.44 | **LOC:** 1982 | **CtrlFlow:** 26.2% | **Authorship Centralization:** 71.4%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **14**; blast radius 0.089; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.2%), Guard Balance (formerly Safety Score) (54.0%), Connectivity (formerly Api Exposure) (43.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (31.6%)
- **Documentation Coverage:** 57.5758% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `transformToStyles` **(Many-Argument Workhorses)** (Impact: 192.6)
  * `getNodesWithStyles` **(Many-Argument Workhorses)** (Impact: 116.1)
  * `getStylesDeclarations` **(Many-Argument Workhorses)** (Impact: 83.7)
    * *Intent:* /** * Transform given style tree into a set of style declarations. * * @param blockStyles Block styl...
  * `getLayoutStyles` **(Defensive Guards)** (Impact: 77.6)
    * *Intent:* /** * Get generated CSS for layout styles by looking up layout definitions provided * in theme.json,...
  * `generateGlobalStyles` **(Many-Argument Workhorses)** (Impact: 50.6)
    * *Intent:* /** * Returns the global styles output based on the current state of global styles config loaded in ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 76 instances
* *State Mutation (weighted view):* 241
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 323`, Structural Keywords (return/def/void/export) `structural_boundaries: 165`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 89`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 117`, Documentation Blocks `doc: 21`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.089
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000264
  * `Imports (Out-Degree: 11):` get-setting, types, background, common, duotone, gap, layout, object...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packages/block-library/src/navigation/index.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.615)
- **Top Global Matches:** file_cluster_4: 6.615, file_cluster_16: 7.577, file_cluster_15: 8.162
- **Magnitude:** 1058.08 | **LOC:** 1812 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 26.7%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (73.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (52.8%), Complexity Load (formerly Cognitive Load) (35.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_responsive_container_markup` **(Many-Argument Workhorses)** (Impact: 41.0)
    * *Intent:* /** * Get the responsive container markup * * @since 6.5.0 * * @param array $attributes The block at...
  * `block_core_navigation_build_css_colors` **(Compute Cores)** (Impact: 28.1)
    * *Intent:* /** * Build an array with CSS classes and inline styles defining the colors * which will be applied ...
  * `block_core_navigation_parse_blocks_from_menu_items` **(Defensive Guards)** (Impact: 22.9)
    * *Intent:* * Turns menu item data into a nested array of parsed blocks * * @since 5.9.0 * * @deprecated 6.3.0 U...
  * `get_overlay_blocks_from_template_part` **(Many-Argument Workhorses)** (Impact: 21.4)
    * *Intent:* /** * Gets the inner blocks for the navigation block from an overlay template part. * * @since 6.5.0...
  * `get_inner_blocks` **(Stateful Encapsulated Methods)** (Impact: 19.8)
    * *Intent:* /** * Gets the inner blocks for the navigation block. * * @since 6.5.0 * * @param array $attributes ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 178 instances
* *State Mutation (weighted view):* 598
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 154`, Structural Keywords (return/def/void/export) `structural_boundaries: 164`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 242`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Documentation Blocks `doc: 59`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `phpunit/class-wp-theme-json-test.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.328)
- **Top Global Matches:** file_cluster_15: 7.328, file_cluster_11: 7.379, file_cluster_2: 7.647
- **Magnitude:** 1031.48 | **LOC:** 7442 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 33.3%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (56.3%), Guard Balance (formerly Safety Score) (52.4%), Mutation Surface (formerly State Flux) (51.8%)
- **Documentation Coverage:** 52.8814% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_merge_incoming_data` **(I/O & Config Routines)** (Impact: 6.0)
  * `test_opt_in_to_block_style_variations` **(I/O & Config Routines)** (Impact: 3.9)
    * *Intent:* /** * Block style variations styles aren't generated by default. This test ensures * variations are ...
  * `test_sanitize_removes_non_boolean_values_when_schema_expects_boolean` **(Defensive Guards)** (Impact: 3.9)
    * *Intent:* /** * @covers WP_Theme_JSON_Gutenberg::sanitize * @covers WP_Theme_JSON_Gutenberg::remove_keys_not_i...
  * `test_opt_out_of_block_style_variations_by_default` **(I/O & Config Routines)** (Impact: 3.5)
    * *Intent:* /** * Block style variations styles aren't generated by default. This test covers * the `get_block_n...
  * `test_sanitize_removes_non_boolean_values_in_block_settings` **(I/O & Config Routines)** (Impact: 3.1)
    * *Intent:* /** * @covers WP_Theme_JSON_Gutenberg::sanitize * @covers WP_Theme_JSON_Gutenberg::remove_keys_not_i...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 410
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 285`, Calls & Signatures With Arguments `args: 144`, Function Declarations `func_start: 144`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 386`, Unreferenced Definitions `unreferenced_by_name: 142`
* *Architecture:* Public / Exported Surface `api: 142`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 69`, Test Assertions `test: 60`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/e2e/specs/editor/blocks/navigation.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.97)
- **Top Global Matches:** file_cluster_10: 6.97, file_cluster_11: 7.813, file_cluster_15: 8.134
- **Magnitude:** 1018.94 | **LOC:** 2403 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 72.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.05; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (98.5%), Guard Balance (formerly Safety Score) (42.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (37.1%)
- **Documentation Coverage:** 60.8696% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `arrowToLabel` **(Callbacks & Closures)** (Impact: 7.6)
  * `addPage` **(Compute Cores)** (Impact: 6.1)
    * *Intent:* /** * Adds a page via the link control and closes it. * Usage: * - Open the new link control however...
  * `previewIsOpenAndCloses` **(Callbacks & Closures)** (Impact: 3.4)
    * *Intent:* /** * Checks: * - the preview is open * - has focus within it * - closes with Escape * - The popover...
  * `useLinkControlSearch` **(Parameter Forwarders)** (Impact: 2.3)
  * `useToolbarButton` **(Parameter Forwarders)** (Impact: 2.0)
    * *Intent:* /** * Moves focus to the toolbar and arrows to the button and activates it. * */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 41 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 916
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 733`, Calls & Signatures With Arguments `args: 134`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 19`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 711`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 17`, Test Assertions `test: 237`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` e2e-test-utils-playwright
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/block-editor/src/store/selectors.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.156)
- **Top Global Matches:** file_cluster_15: 7.156, file_cluster_10: 8.007, file_cluster_11: 9.046
- **Magnitude:** 869.14 | **LOC:** 3363 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 20.0%
- **Blast Radius:** changing it is visible to **151** in-repo importer(s); it depends on **12**; blast radius 3.322; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (59.9%), Guard Balance (formerly Safety Score) (51.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (51.0%)
- **Documentation Coverage:** 7.2626% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `canInsertBlockTypeUnmemoized` **(Many-Argument Workhorses)** (Impact: 77.4)
    * *Intent:* /** * Determines if the given block type is allowed to be inserted into the block list. * This funct...
  * `canRemoveBlock` **(Many-Argument Workhorses)** (Impact: 36.9)
    * *Intent:* /** * Determines if the given block is allowed to be deleted. * * */
  * `__unstableIsSelectionMergeable` **(Many-Argument Workhorses)** (Impact: 28.0)
    * *Intent:* /** * Check whether the selection is mergeable. * * */
  * `isBlockVisibleInTheInserter` **(Many-Argument Workhorses)** (Impact: 26.9)
    * *Intent:* * Determines if the given block type is visible in the inserter. * Note that this is different than ...
  * `__unstableHasActiveBlockOverlayActive` **(Compute Cores)** (Impact: 23.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 146
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 184`, Structural Keywords (return/def/void/export) `structural_boundaries: 501`, Calls & Signatures With Arguments `args: 209`, Function Declarations `func_start: 95`
* *Risk/State:* State Mutation `state_mutation: 52`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 112`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 120`, Locks & Synchronization `sync_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.322
  * `Betweenness (structural):` 1.3e-05 | `Closeness (structural):` 0.018993
  * `Imports (Out-Degree: 5):` lock-unlock, sorting, constants, private-selectors, utils, blocks, data, deprecated...
  * `Imported By (In-Degree: 151):` (Excluded from Brief to save tokens)

### `packages/react-native-editor/__device-tests__/pages/editor-page.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.021)
- **Top Global Matches:** file_cluster_15: 6.021, file_cluster_11: 6.657, file_cluster_16: 8.392
- **Magnitude:** 857.02 | **LOC:** 1140 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **1**; blast radius 0.149; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (95.7%), Mutation Surface (formerly State Flux) (81.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 98.3871% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getBlockAtPosition` **(Many-Argument Workhorses)** (Impact: 30.6)
    * *Intent:* // Finds the wd element for new block that was added and sets the element attribute // and accessibi...
  * `swipeToolbarToElement` **(Compute Cores)** (Impact: 15.8)
  * `findBlockButton` **(Compute Cores)** (Impact: 14.5)
    * *Intent:* // Attempts to find the given block button in the block inserter control.
  * `getTitleElement` **(Compute Cores)** (Impact: 12.6)
  * `pasteClipboardToTextBlock` **(Compute Cores)** (Impact: 10.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 30 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 408
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 262`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 76`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 49`, Async & Concurrency `concurrency: 258`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.149
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000616
  * `Imports (Out-Degree: 1):` utils
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `packages/wp-build/lib/build.mjs` (JAVASCRIPT | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.651)
- **Top Global Matches:** file_cluster_4: 6.651, file_cluster_15: 10.121, file_cluster_10: 10.606
- **Magnitude:** 805.74 | **LOC:** 2181 | **CtrlFlow:** 8.5% | **Authorship Centralization:** 19.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **27**; blast radius 0.05; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (63.9%), Mutation Surface (formerly State Flux) (58.3%)
- **Documentation Coverage:** 26.1905% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bundlePackage` **(Many-Argument Workhorses)** (Impact: 71.9)
    * *Intent:* /** * Bundle a package for WordPress using esbuild. * */
  * `buildAll` **(Compute Cores)** (Impact: 35.1)
    * *Intent:* /** * Main build function. * */
  * `transpilePackage` **(Compute Cores)** (Impact: 30.4)
    * *Intent:* /** * Transpile a single package's source files and copy JSON files. * */
  * `watchMode` **(I/O & Config Routines)** (Impact: 30.1)
    * *Intent:* /** * Watch mode for development. */
  * `resolveEntryPoint` **(Compute Cores)** (Impact: 18.8)
    * *Intent:* /** * Resolve the entry point for bundling from package.json exports field. * Falls back to build-mo...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 26 instances
* *Amplified Cascading Flux:* 32 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 261
* *State Mutation (weighted view):* 113
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 240`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 43`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 49`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Async & Concurrency `concurrency: 131`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 30`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` , dependency-graph.mjs, package-utils.mjs, php-generator.mjs, route-utils.mjs, wordpress-externals-plugin.mjs, worker-build.mjs, esbuild-ds-token-fallbacks...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/react-native-bridge/android/react-native-bridge/src/main/java/org/wordpress/mobile/WPAndroidGlue/WPAndroidGlueCode.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.591)
- **Top Global Matches:** file_cluster_5: 7.591, file_cluster_12: 8.379, file_cluster_7: 10.257
- **Magnitude:** 787.88 | **LOC:** 1178 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **70**; blast radius 0.098; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (98.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.4%)
- **Documentation Coverage:** 99.1453% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getPackages` **(Annotated & Test Methods)** (Impact: 50.5)
  * `attachToContainer` **(Many-Argument Workhorses)** (Impact: 18.6)
  * `requestMediaPickFromMediaLibrary` **(Compute Cores)** (Impact: 17.2)
  * `requestMediaPickFromDeviceLibrary` **(Compute Cores)** (Impact: 14.7)
  * `appendMediaFiles` **(Compute Cores)** (Impact: 14.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 172
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 91`, Structural Keywords (return/def/void/export) `structural_boundaries: 291`, Calls & Signatures With Arguments `args: 147`, Function Declarations `func_start: 145`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 43`, State Mutation `state_mutation: 100`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 79`
* *Architecture:* Public / Exported Surface `api: 113`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 70`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 2`, Locks & Synchronization `sync_locks: 5`, Immutability (const/readonly/final) `immutability_locks: 25`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.098
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 8.8e-05
  * `Imports (Out-Degree: 9):` android.app.Activity, android.app.Application, android.content.Context, android.content.MutableContextWrapper, android.os.Build, android.os.Bundle, android.os.Handler, android.os.Looper...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/sync/src/providers/http-polling/test/utils.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 3.891)
- **Top Global Matches:** file_cluster_10: 3.891, file_cluster_2: 6.165, file_cluster_13: 7.052
- **Magnitude:** 723.32 | **LOC:** 664 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.05; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (40.0%), Concurrency Surface (formerly Concurrency) (30.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (28.5%), Complexity Load (formerly Cognitive Load) (9.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 25`
* *Architecture:* Async & Concurrency `concurrency: 8`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 3`, Test Assertions `test: 144`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` types, utils, globals, api-fetch
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/e2e/specs/editor/blocks/links.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.549)
- **Top Global Matches:** file_cluster_10: 6.549, file_cluster_11: 7.759, file_cluster_2: 8.499
- **Magnitude:** 702.48 | **LOC:** 1349 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 20.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.05; role: Isolated/Orphan
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (46.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (24.4%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `toggleFixedToolbar` **(Callbacks & Closures)** (Impact: 3.4)
  * `createLink` **(I/O & Config Routines)** (Impact: 2.5)
  * `LinkUtils` **(Callbacks & Closures)** (Impact: 1.9)
  * `constructor` **(State Mutators)** (Impact: 1.7)
  * `getLinkPopover` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* /** * This method is used as a temporary workaround for retriveing the * LinkControl component. This...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 67 instances
* *Async & Concurrency (weighted view):* 656
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 325`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 18`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 321`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 2`, Test Assertions `test: 86`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` e2e-test-utils-playwright
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/block-supports/typography.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.763)
- **Top Global Matches:** file_cluster_3: 7.763, file_cluster_8: 27.635, file_cluster_6: 40.703
- **Magnitude:** 684.02 | **LOC:** 651 | **CtrlFlow:** 44.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 0.411; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.5%), Complexity Load (formerly Cognitive Load) (67.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (18.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `gutenberg_apply_typography_support` **(Defensive Guards)** (Impact: 120.7)
    * *Intent:* /** * Add CSS classes and inline styles for typography features such as font sizes * to the incoming...
  * `gutenberg_get_typography_font_size_value` **(Many-Argument Workhorses)** (Impact: 60.8)
    * *Intent:* * @since 6.7.0 Font size presets can enable fluid typography individually, even if it’s disabled glo...
  * `gutenberg_register_typography_support` **(Defensive Guards)** (Impact: 51.0)
    * *Intent:* /** * Typography block support flag. * * @package gutenberg */ /** * Registers the style and typogra...
  * `gutenberg_get_typography_value_and_unit` **(Many-Argument Workhorses)** (Impact: 34.4)
    * *Intent:* * A raw font size of `value + unit` is expected. If the value is a number, it will convert to `value...
  * `gutenberg_get_computed_fluid_typography_value` **(Defensive Guards)** (Impact: 22.1)
    * *Intent:* * * @access private * * @param array $args { * Optional. An associative array of values to calculate...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 114 instances
* *State Mutation (weighted view):* 362
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 134`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 83`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.411
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000983
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `test/e2e/specs/editor/various/writing-flow.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.055)
- **Top Global Matches:** file_cluster_10: 6.055, file_cluster_11: 7.98, file_cluster_2: 8.526
- **Magnitude:** 682.0 | **LOC:** 1255 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.05; role: Isolated/Orphan
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (46.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.7%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addDemoContent` **(Interface Declarations)** (Impact: 3.0)
  * `writingFlowUtils` **(Callbacks & Closures)** (Impact: 1.9)
  * `constructor` **(State Mutators)** (Impact: 1.7)
  * `getActiveBlockName` **(Callbacks & Closures)** (Impact: 1.4)
  * `getHeight` **(Callbacks & Closures)** (Impact: 1.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 35 instances
* *Async & Concurrency (weighted view):* 639
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 474`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 11`, Duplicated Logic `duplicate_logic: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 464`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 80`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` e2e-test-utils-playwright
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/performance/specs/post-editor.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.249)
- **Top Global Matches:** file_cluster_10: 7.249, file_cluster_12: 8.006, file_cluster_2: 9.485
- **Magnitude:** 671.22 | **LOC:** 723 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.05; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (56.1%), Complexity Load (formerly Cognitive Load) (48.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `type` **(Many-Argument Workhorses)** (Impact: 5.7)
  * `perfUtils` **(Callbacks & Closures)** (Impact: 1.9)
  * `metrics` **(Callbacks & Closures)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 86 instances
* *Amplified Cascading Flux:* 21 instances
* *Async & Concurrency (weighted view):* 579
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 185`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 30`
* *Architecture:* Async & Concurrency `concurrency: 149`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Test Assertions `test: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` fixtures, utils.js, e2e-test-utils-playwright
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `packages/compose/src/hooks/use-dialog/test/index.tsx` (TYPESCRIPT) | Magnitude: 9.18 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 96), Variable Declarations (core_var_decl: 22), Test Assertions (test: 15), camelCase Names (design_camel_case: 14)
- `packages/connectors/src/store.ts` (TYPESCRIPT) | Magnitude: 22.38 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 7), Calls & Signatures With Arguments (args: 6)
- `packages/ui/src/card/root.tsx` (TYPESCRIPT) | Magnitude: 3.88 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 6), Variable Declarations (core_var_decl: 3)
- `packages/fields/src/fields/template/template-view.tsx` (TYPESCRIPT) | Magnitude: 25.32 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Variable Declarations (core_var_decl: 15), Branches & Conditionals (branch: 9)
- `packages/ui/src/form/primitives/fieldset/description.tsx` (TYPESCRIPT) | Magnitude: 6.44 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 6), UI Components (ui_framework: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `packages/block-library/src/heading/deprecated.js` (JAVASCRIPT) | Magnitude: 53.36 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 336), Variable Declarations (core_var_decl: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 23), camelCase Names (design_camel_case: 22)
- `packages/rich-text/src/test/is-format-equal.js` (JAVASCRIPT) | Magnitude: 16.32 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 3), Test Assertions (test: 3)
- `packages/block-editor/src/components/list-view/style.scss` (CSS) | Magnitude: 1.5 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 405), Class / Struct Declarations (class_start: 128), Closures & Lambdas (closures: 58), Branches & Conditionals (branch: 18)
- `packages/components/src/card/card-footer/hook.ts` (TYPESCRIPT) | Magnitude: 7.78 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 7), Variable Declarations (core_var_decl: 5)
- `packages/components/src/color-picker/picker.tsx` (TYPESCRIPT) | Magnitude: 10.7 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 6), Calls & Signatures With Arguments (args: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `packages/block-editor/src/layouts/flow.js` (JAVASCRIPT) | Magnitude: 54.62 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Branches & Conditionals (branch: 11), Function Declarations (func_start: 8)
- `packages/env/lib/runtime/index.js` (JAVASCRIPT) | Magnitude: 21.94 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Documentation Blocks (doc: 6), Async & Concurrency (concurrency: 6)
- `phpunit/block-supports/block-visibility-test.php` (PHP) | Magnitude: 99.8 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 307), State Mutation (state_mutation: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Calls & Signatures With Arguments (args: 15)
- `packages/customize-widgets/src/components/sidebar-controls/index.js` (JAVASCRIPT) | Magnitude: 12.38 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 9), UI Components (ui_framework: 6), Calls & Signatures With Arguments (args: 4)
- `phpunit/block-supports/anchor-test.php` (PHP) | Magnitude: 29.98 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 151), Structural Keywords (return/def/void/export) (structural_boundaries: 9), State Mutation (state_mutation: 8), Documentation Blocks (doc: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `packages/notices/src/store/test/reducer.ts` (TYPESCRIPT) | Magnitude: 28.02 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 243), Variable Declarations (core_var_decl: 54), snake_case Names (design_snake_case: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 28)
- `packages/dataviews/src/dataviews/index.tsx` (TYPESCRIPT) | Magnitude: 64.52 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 250), Structural Keywords (return/def/void/export) (structural_boundaries: 62), Variable Declarations (core_var_decl: 43), UI Components (ui_framework: 35)
- `packages/components/src/panel/body.tsx` (TYPESCRIPT) | Magnitude: 33.58 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 100), Variable Declarations (core_var_decl: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 21), camelCase Names (design_camel_case: 14)
- `packages/env/lib/config/test/read-raw-config-file.js` (JAVASCRIPT) | Magnitude: 19.6 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 22), Test Assertions (test: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 5)
- `packages/block-editor/src/components/block-tools/zoom-out-mode-inserters.js` (JAVASCRIPT) | Magnitude: 13.28 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 75), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 9), Calls & Signatures With Arguments (args: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `packages/react-native-bridge/ios/RNReactNativeGutenbergBridge.swift` (SWIFT) | Magnitude: 304.48 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 379), Structural Keywords (return/def/void/export) (structural_boundaries: 87), Calls & Signatures With Arguments (args: 57), Function Declarations (func_start: 46)
- `packages/dom/src/dom/replace.js` (JAVASCRIPT) | Magnitude: 3.16 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Imports & Includes (import: 3), Tab Indentation (indent_tabs: 3), Documentation Blocks (doc: 2)
- `packages/editor/src/bindings/api.js` (JAVASCRIPT) | Magnitude: 2.52 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 5), Tab Indentation (indent_tabs: 4), Documentation Blocks (doc: 3)
- `packages/editor/src/components/commands/index.native.js` (JAVASCRIPT) | Magnitude: 2.12 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Branches & Conditionals (branch: 1), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `packages/editor/src/utils/media-sideload/index.native.js` (JAVASCRIPT) | Magnitude: 2.12 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Branches & Conditionals (branch: 1), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `packages/data/src/factory.ts` (TYPESCRIPT) | Magnitude: 16.0 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 19), Tab Indentation (indent_tabs: 19), Generics & Type Parameters (generics: 9), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `packages/compose/src/index.js` (JAVASCRIPT) | Magnitude: 57.84 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 42), Public / Exported Surface (api: 42), Imports & Includes (import: 42), Branches & Conditionals (branch: 37)
- `packages/dom/src/dom/hidden-caret-range-from-point.js` (JAVASCRIPT) | Magnitude: 19.26 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 14), State Mutation (state_mutation: 6), Variable Declarations (core_var_decl: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `packages/components/src/elevation/hook.ts` (TYPESCRIPT) | Magnitude: 47.44 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 92), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 13), Branches & Conditionals (branch: 12)
- `packages/fields/src/fields/date/scheduled/index.tsx` (TYPESCRIPT) | Magnitude: 8.88 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Public / Exported Surface (api: 4), Calls & Signatures With Arguments (args: 3)
- `packages/block-editor/src/components/font-sizes/with-font-sizes.js` (JAVASCRIPT) | Magnitude: 47.64 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 164), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Calls & Signatures With Arguments (args: 17), Closures & Lambdas (closures: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/e2e-tests/plugins/iframed-enqueue-block-assets/style.css` (CSS) | Magnitude: 0.63 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 3), Tab Indentation (indent_tabs: 3), Documentation Blocks (doc: 1), Global State (globals: 1)
- `packages/editor/src/components/index.native.js` (JAVASCRIPT) | Magnitude: 23.68 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 9), Imports & Includes (import: 9), Branches & Conditionals (branch: 8)
- `packages/element/src/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7), Branches & Conditionals (branch: 4)
- `packages/dataviews/src/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 7), Imports & Includes (import: 7), Branches & Conditionals (branch: 4)
- `packages/compose/src/index.native.js` (JAVASCRIPT) | Magnitude: 49.68 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 34), Public / Exported Surface (api: 34), Imports & Includes (import: 34), Branches & Conditionals (branch: 30)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `packages/block-editor/src/components/block-controls/slot.js` (JAVASCRIPT) | Magnitude: 9.18 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 11), UI Components (ui_framework: 7), Variable Declarations (core_var_decl: 7)
- `packages/block-editor/src/hooks/use-shadow-props.js` (JAVASCRIPT) | Magnitude: 4.34 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Documentation Blocks (doc: 2), Short-Circuit Boolean Operators (short_circuit: 1)
- `packages/block-library/src/quote/test/edit.native.js` (JAVASCRIPT) | Magnitude: 9.82 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 7), Calls & Signatures With Arguments (args: 5)
- `packages/block-editor/src/components/unit-control/stories/index.story.jsx` (JAVASCRIPT) | Magnitude: 6.38 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 107), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Variable Declarations (core_var_decl: 4), UI Components (ui_framework: 3)
- `packages/block-library/src/code/edit.native.js` (JAVASCRIPT) | Magnitude: 8.1 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 41), Variable Declarations (core_var_decl: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 11), camelCase Names (design_camel_case: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `lib/experimental/navigation-theme-opt-in.php` (PHP) | Magnitude: 191.42 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 127), State Mutation (state_mutation: 35), Branches & Conditionals (branch: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 22)
- `packages/components/src/box-control/input-control.tsx` (TYPESCRIPT) | Magnitude: 170.66 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 252), Variable Declarations (core_var_decl: 71), camelCase Names (design_camel_case: 46), Branches & Conditionals (branch: 40)
- `packages/global-styles-ui/src/screen-block.tsx` (TYPESCRIPT) | Magnitude: 179.4 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 340), Variable Declarations (core_var_decl: 84), camelCase Names (design_camel_case: 57), Branches & Conditionals (branch: 53)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `packages/components/src/gradient-picker/index.tsx` (TYPESCRIPT) | Magnitude: 41.7 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 157), Variable Declarations (core_var_decl: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 27), UI Components (ui_framework: 23)
- `packages/components/src/tools-panel/types.ts` (TYPESCRIPT) | Magnitude: 1.33 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Branches & Conditionals (branch: 25), Documentation Blocks (doc: 25)
- `packages/interactivity/src/proxies/store.ts` (TYPESCRIPT) | Magnitude: 31.92 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 9), Documentation Blocks (doc: 5)
- `packages/core-data/src/utils/crdt-utils.ts` (TYPESCRIPT) | Magnitude: 64.24 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Generics & Type Parameters (generics: 24), Variable Declarations (core_var_decl: 19)
- `packages/global-styles-ui/src/screen-block-list.tsx` (TYPESCRIPT) | Magnitude: 41.3 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 120), Variable Declarations (core_var_decl: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 32), UI Components (ui_framework: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `packages/env/lib/config/parse-config.js` (JAVASCRIPT) | Magnitude: 322.22 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 361), Branches & Conditionals (branch: 58), State Mutation (state_mutation: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 32)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `test/e2e/specs/editor/blocks/site-title.spec.js` (JAVASCRIPT) | Magnitude: 75.62 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Async & Concurrency (concurrency: 13), Calls & Signatures With Arguments (args: 5)
- `packages/primitives/src/svg/index.js` (JAVASCRIPT) | Magnitude: 27.54 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 25), Documentation Blocks (doc: 14), Variable Declarations (core_var_decl: 13), Tab Indentation (indent_tabs: 12)
- `packages/babel-preset-default/bin/index.js` (JAVASCRIPT) | Magnitude: 6.28 | Delta: **0.149** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 18), Imports & Includes (import: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 4)
- `routes/template-list/add-new-template/utils.ts` (TYPESCRIPT) | Magnitude: 280.76 | Delta: **0.175** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 510), Structural Keywords (return/def/void/export) (structural_boundaries: 126), Variable Declarations (core_var_decl: 82), Calls & Signatures With Arguments (args: 65)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `packages/components/src/calendar/stories/date-range-calendar.story.tsx` (TYPESCRIPT) | Magnitude: 25.82 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 183), Time & Date Logic (time_date_logic: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 13)
- `packages/components/src/calendar/stories/date-calendar.story.tsx` (TYPESCRIPT) | Magnitude: 22.24 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 175), Time & Date Logic (time_date_logic: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 12)
- `packages/docgen/lib/markdown/embed.js` (JAVASCRIPT) | Magnitude: 38.3 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 10), camelCase Names (design_camel_case: 7)
- `packages/blocks/src/api/raw-handling/ms-list-converter.js` (JAVASCRIPT) | Magnitude: 56.98 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 38), Variable Declarations (core_var_decl: 14), Branches & Conditionals (branch: 10), camelCase Names (design_camel_case: 10)
- `packages/fields/src/actions/utils.ts` (TYPESCRIPT) | Magnitude: 46.6 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Branches & Conditionals (branch: 7), Short-Circuit Boolean Operators (short_circuit: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `packages/core-data/src/resolvers.js` -> Churn: **66.86%** | Cog Load: 53.3278% | Debt: 7.949%
- `packages/sync/src/providers/http-polling/polling-manager.ts` -> Churn: **65.78%** | Cog Load: 55.254% | Debt: 0.0%
- `lib/experimental/connectors/default-connectors.php` -> Churn: **64.66%** | Cog Load: 51.0867% | Debt: 0.0%
- `routes/connectors-home/default-connectors.tsx` -> Churn: **62.22%** | Cog Load: 60.595% | Debt: 0.0%
- `packages/block-library/src/navigation-submenu/index.php` -> Churn: **50.56%** | Cog Load: 60.9361% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `packages/global-styles-ui/src/font-library/lib/inflate.js` -> **Jarda Snajdr** (100.0% isolated ownership) | Magnitude: 3827.8
- `packages/global-styles-ui/src/font-library/lib/unbrotli.js` -> **Jarda Snajdr** (100.0% isolated ownership) | Magnitude: 1646.66
- `lib/block-supports/layout.php` -> **tellthemachines** (83.3% isolated ownership) | Magnitude: 1147.28
- `test/e2e/specs/editor/collaboration/collaboration-refresh.spec.ts` -> **Max Schmeling** (100.0% isolated ownership) | Magnitude: 1131.72
- `packages/react-native-editor/__device-tests__/pages/editor-page.js` -> **Ella** (100.0% isolated ownership) | Magnitude: 857.02

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packages/block-library/src/index.js` -> **Severity: 0.053** (Bridge: 0.0006 * Flux: 85.2872%)
- `packages/block-editor/src/components/rich-text/native/index.native.js` -> **Severity: 0.019** (Bridge: 0.0002 * Flux: 100.0%)
- `packages/block-editor/src/components/block-preview/index.js` -> **Severity: 0.014** (Bridge: 0.0002 * Flux: 74.8986%)
- `packages/editor/src/store/private-actions.js` -> **Severity: 0.012** (Bridge: 0.0002 * Flux: 73.9051%)
- `packages/block-editor/src/layouts/flex.js` -> **Severity: 0.011** (Bridge: 0.0001 * Flux: 96.042%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/components/src/context/use-context-system.js` -> **Severity: 1.46** (Embedded: 0.0209 * Error Risk: 70.0%)
- `packages/components/src/context/context-connect.ts` -> **Severity: 1.272** (Embedded: 0.019 * Error Risk: 66.8421%)
- `packages/components/src/context/wordpress-component.ts` -> **Severity: 1.032** (Embedded: 0.0201 * Error Risk: 51.2854%)
- `packages/block-editor/src/store/selectors.js` -> **Severity: 0.972** (Embedded: 0.019 * Error Risk: 51.1619%)
- `packages/block-editor/src/store/actions.js` -> **Severity: 0.939** (Embedded: 0.0175 * Error Risk: 53.5834%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `packages/rich-text/src/test/helpers/index.js` -> **Severity: 323.426** (Blast Radius: 3.378 * Doc Risk: 95.7447%)
- `packages/e2e-test-utils-playwright/src/editor/index.ts` -> **Severity: 225.3** (Blast Radius: 2.253 * Doc Risk: 100.0%)
- `packages/react-native-aztec/src/AztecView.js` -> **Severity: 210.1** (Blast Radius: 2.101 * Doc Risk: 100.0%)
- `packages/e2e-test-utils-playwright/src/request-utils/index.ts` -> **Severity: 142.5** (Blast Radius: 1.425 * Doc Risk: 100.0%)
- `packages/block-editor/src/components/rich-text/native/index.native.js` -> **Severity: 141.738** (Blast Radius: 1.494 * Doc Risk: 94.8718%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 676 literal sites + 67 sites through wrappers = 743
- **`panics_and_aborts`:** 727 literal sites + 8 sites through wrappers = 735

- `info` (function, debug_prints, primitive): 56 call sites in 6 files -- `packages/create-block/lib/log.js`
- `code` (function, debug_prints, primitive): 10 call sites in 1 files -- `packages/create-block/lib/log.js`
- `throwNotInScope` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `packages/interactivity/src/scopes.ts`
- `throwSpxModeError` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `packages/env/lib/parse-spx-mode.js`
- `throwXdebugModeError` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `packages/env/lib/parse-xdebug-mode.js`
- `reportSuccessManual` (function, debug_prints, primitive): 1 call sites in 1 files -- `bin/cherry-pick.mjs`
- `throwsError` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `packages/block-editor/src/components/link-control/test/index.js`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 92557 call pairs -- scoped 17.5%, unique 0.4%, ambiguous 23.7%, external 58.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 56904 | 18.1% | 0.0% | 28.0% | 53.8% |
| typescript | 24350 | 18.0% | 0.0% | 21.0% | 61.1% |
| php | 9126 | 11.0% | 4.0% | 8.1% | 76.9% |
| java | 1181 | 23.9% | 1.5% | 2.1% | 72.5% |
| swift | 575 | 25.7% | 3.5% | 13.6% | 57.2% |
| kotlin | 171 | 16.4% | 0.0% | 8.2% | 75.4% |
| shell | 132 | 32.6% | 0.0% | 0.0% | 67.4% |
| ruby | 82 | 0.0% | 0.0% | 0.0% | 100.0% |
| objective-c | 13 | 7.7% | 0.0% | 0.0% | 92.3% |
| groovy | 11 | 27.3% | 0.0% | 0.0% | 72.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 5298 source files by call graph, 3 headers by include count, 6064 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/interactivity/src/utils.ts` | 946 (+1 possible) | 1098 | 1765 |
| `packages/data/src/components/use-select/index.ts` | 766 | 884 | 1227 |
| `packages/token-list/src/index.ts` | 488 (+289 possible) | 428 | 414 |
| `packages/i18n/src/sprintf.ts` | 333 | 415 | 234 |
| `packages/i18n/src/create-i18n.ts` | 213 (+74 possible) | 204 | 340 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @wordpress/element | 1724 | 1724 | 0 |
| @wordpress/i18n | 1327 | 1327 | 0 |
| @wordpress/data | 1102 | 1103 | 0 |
| @wordpress/components | 1037 | 1037 | 0 |
| @wordpress/icons | 607 | 607 | 0 |
| @wordpress/block-editor | 577 | 577 | 0 |
| @wordpress/compose | 560 | 560 | 0 |
| @wordpress/blocks | 470 | 470 | 0 |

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
