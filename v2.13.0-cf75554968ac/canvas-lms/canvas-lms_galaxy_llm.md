# ARCHITECTURAL_BRIEF: canvas-lms
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/instructure/canvas-lms.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 19966 analyzed artifact(s), 2415283 LOC.
- **Load-bearing artifact:** `ui/shared/i18n/i18nObj.js` -- 2801 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `ui/featureBundles.ts` -- pulls in 212 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `packages/slickgrid/slick.grid.js` at magnitude 5138.94 (structural weight, not risk).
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
| Total Artifacts | 22519 |
| Analyzed Artifacts (Scanned) | 19966 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 2553 |
| Total LOC | 2415283 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 88.7% |
| Dominant Lang | RUBY |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7565 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0686 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 7.0363 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2398 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUBY | 6588 | 1100664 | 33.0% |
| TYPESCRIPT | 5412 | 637994 | 27.1% |
| JAVASCRIPT | 4378 | 534036 | 21.9% |
| HTML | 901 | 44120 | 4.5% |
| XML | 676 | 385 | 3.4% |
| JSON | 674 | 40967 | 3.4% |
| PLAINTEXT | 509 | 1 | 2.5% |
| CSS | 420 | 45192 | 2.1% |
| MARKDOWN | 155 | 0 | 0.8% |
| YAML | 134 | 8888 | 0.7% |
| SHELL | 80 | 1861 | 0.4% |
| CSV | 26 | 421 | 0.1% |
| LUA | 7 | 93 | 0.0% |
| DOCKERFILE | 5 | 136 | 0.0% |
| GROOVY | 1 | 525 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 19962 |
| utf-8 | bom | 3 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 23%, Data / Markup / Trivial 21%, Callbacks & Closures Files 18%, Large Core Modules (3) 6%, Interface Declarations Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 19078 | 95.6% |
| Unknown | 1 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 663 | 3.3% |
| Static: Minified & Vendor Opaque Mass | 224 | 1.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 2553*

**Composition by Extension & Reason:**
- `.png`: 630x Excluded (Explicitly Denied Extension: '.png')
- `.json`: 199x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 43x Excluded (Massive Static Asset Blob: 2994 LOC), 9x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.handlebars`: 230x Excluded (Unsupported Extension: '.handlebars')
- `.js`: 76x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 56x Excluded (Saturation: Line 21 exceeds 500 chars), 44x Excluded (Saturation: Line 22 exceeds 500 chars)
- `.rb`: 175x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 16x Excluded (ignored directory: vendor), 9x Excluded (ignored directory: build)
- `no_extension`: 115x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 7x Excluded (ignored directory: build), 2x Excluded (Unsupported Extension: '.package-translations')
- `.gif`: 101x Excluded (Explicitly Denied Extension: '.gif')
- `.xss`: 94x Excluded (Unsupported Extension: '.xss')
- `.zip`: 92x Excluded (Explicitly Denied Extension: '.zip')
- `.yml`: 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Massive Static Asset Blob: 41511 LOC), 1x Excluded (Massive Static Asset Blob: 43287 LOC)
- `.lock`: 44x Excluded (Unsupported Extension: '.lock'), 10x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.sh`: 41x Excluded (ignored directory: build), 10x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.example`: 35x Excluded (Unsupported Extension: '.example')
- `.scss`: 32x Excluded (ignored directory: vendor), 2x Zero-Density Threshold (LOC: 451, Signals: 0)
- `.md`: 21x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (ignored directory: build)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 13.1 | 4.8 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 94.4 | 30.1 | 42.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 8.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.0 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 11.6 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 12.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 27.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 14.3 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 95.5 | 4.2 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 55.9 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 3514 | 1348 | 0 | `ui/features/assignment_edit/react/hooks/__tests__/usePeerReviewSettings.test.ts` |
| cleanup | 1370 | 1032 | 0 | `ui/features/gradebook/react/default_gradebook/GradebookGrid/editors/AssignmentCellEditor/__tests__/AssignmentCellEditor.test.jsx` |
| guards | 30710 | 5414 | 4 | `ui/features/speed_grader/jquery/speed_grader.d.ts` |
| danger | 13994 | 3846 | 2 | `spec/controllers/application_controller_spec.rb` |
| concurrency | 37872 | 3153 | 3 | `ui/features/section/react/__tests__/CrosslistForm.test.tsx` |
| connectivity | 59643 | 8371 | 5 | `config/routes.rb` |
| io | 6896 | 1593 | 0 | `app/stylesheets/components/deprecated/_fancy_links.scss` |
| crypto | 4 | 4 | 0 | `ui/shared/encrypted-forage/index.js` |
| ipc | 276 | 93 | 0 | `packages/canvas-rce/src/enhance-user-content/__tests__/instructure_helper.test.js` |
| time | 7503 | 1531 | 0 | `spec/apis/v1/assignments_api_spec.rb` |
| serialization | 1819 | 651 | 0 | `spec/lib/cc/basic_lti_links_spec.rb` |
| regex | 9643 | 2260 | 1 | `spec/controllers/accounts_controller_spec.rb` |
| events | 4965 | 1583 | 0 | `ui/features/quizzes/jquery/quizzes.jsx` |
| tests | 338348 | 6644 | 42 | `spec/models/assignment_spec.rb` |
| docs | 6292 | 1182 | 0 | `packages/react-dnd-test-backend/index.js` |
| debt | 3382 | 1341 | 0 | `script/techdebt_stats.js` |
| mutation | 504557 | 15498 | 57 | `spec/apis/v1/assignments_api_spec.rb` |
| dead_code | 10228 | 3316 | 1 | `app/models/user.rb` |
| credential | 336 | 169 | 0 | `spec/apis/v1/calendar_events_api_spec.rb` |
| threat | 1595 | 77 | 0 | `packages/canvas-rce/src/translations/tinymce/he_IL.js` |
| ml_ai | 421 | 174 | 0 | `app/views/shared/_dashboard_card.html.erb` |
| ui | 88914 | 6445 | 13 | `ui/features/discussion_topics_index/react/components/DiscussionRow.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `app/stylesheets/components/deprecated/_fancy_links.scss` (Hits: 67)
- `app/views/gradebooks/speed_grader.html.erb` (Hits: 64)
- `app/views/brand_configs/show.html.erb` (Hits: 62)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **i18nObj.js** (`ui/shared/i18n/i18nObj.js`) — 2801 inbound connections
2. **common.rb** (`spec/selenium/common.rb`) — 514 inbound connections
3. **fakeENV.js** (`ui/shared/test-utils/fakeENV.js`) — 512 inbound connections
4. **FlashAlert.tsx** (`ui/shared/alerts/react/FlashAlert.tsx`) — 507 inbound connections
5. **index.tsx** (`ui/shared/react/index.tsx`) — 305 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **featureBundles.ts** (`ui/featureBundles.ts`) — 212 outbound dependencies
2. **loadLocale.ts** (`ui/loadLocale.ts`) — 137 outbound dependencies
3. **Gradebook.tsx** (`ui/features/gradebook/react/default_gradebook/Gradebook.tsx`) — 104 outbound dependencies
4. **speed_grader.tsx** (`ui/features/speed_grader/jquery/speed_grader.tsx`) — 87 outbound dependencies
5. **getTranslations.js** (`packages/canvas-rce/src/getTranslations.js`) — 77 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `SlickGrid` **(Many-Argument Workhorses)** (@ `packages/slickgrid/slick.grid.js`) -> Impact: **2016.0** | LOC: 4096
  * *Intent:* // //////////////////////////////////////////////////////////////////////////////////////////// // SlickGrid class implementation (available as Slick....
- `DiscussionTopicForm` **(Many-Argument Workhorses)** (@ `ui/features/discussion_topic_edit_v2/react/components/DiscussionTopicForm/DiscussionTopicForm.tsx`) -> Impact: **623.1** | LOC: 1573
- `add_course` **(Many-Argument Workhorses)** (@ `lib/sis/course_importer.rb`) -> Impact: **456.2** | LOC: 218
- `load` **(Many-Argument Workhorses)** (@ `app/graphql/graphql_node_loader.rb`) -> Impact: **420.6** | LOC: 333
- `import_from_migration` **(Many-Argument Workhorses)** (@ `app/models/importers/assignment_importer.rb`) -> Impact: **379.3** | LOC: 335
- `batch_destroy` **(Compute Cores)** (@ `app/models/attachment.rb`) -> Impact: **363.3** | LOC: 1044
- `ItemAssignToTrayContent` **(Defensive Guards)** (@ `ui/shared/context-modules/differentiated-modules/react/Item/ItemAssignToTrayContent.tsx`) -> Impact: **354.8** | LOC: 845
- `CreateEditAllocationRuleModal` **(Compute Cores)** (@ `ui/shared/assignments/react/CreateEditAllocationRuleModal.tsx`) -> Impact: **325.2** | LOC: 818
- `read_state` **(Compute Cores)** (@ `app/models/submission.rb`) -> Impact: **301.7** | LOC: 830
- `assignment_json` **(Many-Argument Workhorses)** (@ `lib/api/v1/assignment.rb`) -> Impact: **276.2** | LOC: 425

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `app/models` | 289 | 52901.12 | 35.73% | 48.85% |
| `app/controllers` | 199 | 40677.32 | 41.23% | 49.45% |
| `spec/models` | 228 | 25873.2 | 2.97% | 0.0% |
| `spec/controllers` | 138 | 20188.38 | 2.01% | 0.0% |
| `spec/apis/v1` | 103 | 19411.18 | 4.47% | 0.0% |
| `lib` | 160 | 17702.82 | 43.78% | 52.52% |
| `lib/api/v1` | 105 | 12808.06 | 44.35% | 42.65% |
| `packages/jqueryui` | 18 | 9150.88 | 67.18% | 9.77% |
| `spec/lib` | 128 | 8092.54 | 3.45% | 0.0% |
| `doc/api/fulldoc/html/js` | 5 | 7283.58 | 82.66% | 24.42% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/workflows/frontend.yml` -> **100.0%** Exposure
- `packages/canvas-rce/src/rce/plugins/instructure_paste/pasteMenuCommand.js` -> **100.0%** Exposure
- `packages/slickgrid/slick.editors.js` -> **100.0%** Exposure
- `ui/features/discussion_topics_post/react/utils/constants.jsx` -> **100.0%** Exposure
- `ui/shared/add-people/react/components/__tests__/add_people.spec.jsx` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `doc/api/fulldoc/html/js/handlebars-1.0.0.js` -> **100.0%** Exposure
- `doc/api/fulldoc/html/js/pendo.js` -> **100.0%** Exposure
- `doc/api/fulldoc/html/js/swagger-ui.js` -> **100.0%** Exposure
- `doc/api/fulldoc/html/js/swagger.js` -> **100.0%** Exposure
- `packages/canvas-media/src/getTranslations.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `app/models/user.rb` -> **183** Orphaned Functions | **0** Duplicates
- `app/models/course.rb` -> **172** Orphaned Functions | **0** Duplicates
- `app/models/account.rb` -> **141** Orphaned Functions | **0** Duplicates
- `app/models/abstract_assignment.rb` -> **138** Orphaned Functions | **0** Duplicates
- `app/helpers/application_helper.rb` -> **78** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `docker-compose/config/consul.yml` -> **100.0%** Exposure
- `spec/selenium/new_login/otp_page_spec.rb` -> **100.0%** Exposure
- `ui/features/new_login/pages/register/__tests__/StudentSubmission.test.tsx` -> **99.9999%** Exposure
- `ui/features/new_login/routes/routes.ts` -> **99.9999%** Exposure
- `spec/lib/enhanced_cookie_store_spec.rb` -> **99.9995%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `174` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `43155` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `packages/slickgrid/slick.grid.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.208)
- **Top Global Matches:** file_cluster_4: 8.208, file_cluster_15: 11.6, file_cluster_16: 12.568
- **Magnitude:** 5138.94 | **LOC:** 4192 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 0.064; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.5%)
- **Documentation Coverage:** 86.8217% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SlickGrid` **(Many-Argument Workhorses)** (Impact: 2016.0)
    * *Intent:* // //////////////////////////////////////////////////////////////////////////////////////////// // S...
  * `setupColumnResize` **(I/O & Config Routines)** (Impact: 80.8)
  * `appendRowHtml` **(Many-Argument Workhorses)** (Impact: 58.9)
  * `handleKeyDown` **(Compute Cores)** (Impact: 54.2)
  * `init` **(I/O & Config Routines)** (Impact: 39.7)
    * *Intent:* // //////////////////////////////////////////////////////////////////////////////////////////// // I...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 448 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 9
* *Async & Concurrency (weighted view):* 44
* *State Mutation (weighted view):* 1423
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 601`, Structural Keywords (return/def/void/export) `structural_boundaries: 630`, Calls & Signatures With Arguments `args: 215`, Function Declarations `func_start: 188`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 527`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.064
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001699
  * `Imports (Out-Degree: 3):` jquery.event.drag-2.2, slick.core, rtlHelper, jquery, sortable, normalize-scroll-left
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.022
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `app/models/course.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 10.606)
- **Top Global Matches:** file_cluster_15: 10.606, file_cluster_12: 11.014, file_cluster_10: 11.141
- **Magnitude:** 3653.9 | **LOC:** 5058 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 16.7%
- **Blast Radius:** changing it is visible to **50** in-repo importer(s); it depends on **22**; blast radius 0.36; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.9%), Complexity Load (formerly Cognitive Load) (90.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (83.5%)
- **Documentation Coverage:** 91.7614% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `uncached_tabs_available` **(Many-Argument Workhorses)** (Impact: 172.5)
    * *Intent:* # make sure t() is called before we switch to the secondary, in case we update the user's selected l...
  * `enroll_user` **(Many-Argument Workhorses)** (Impact: 96.8)
  * `generate_grade_publishing_csv_output` **(Many-Argument Workhorses)** (Impact: 44.1)
  * `update_account_associations` **(Many-Argument Workhorses)** (Impact: 41.7)
  * `grade_publishing_status_translation` **(Compute Cores)** (Impact: 36.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 435 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 1488
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 592`, Structural Keywords (return/def/void/export) `structural_boundaries: 584`, Calls & Signatures With Arguments `args: 144`, Function Declarations `func_start: 351`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 618`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 172`
* *Architecture:* File & Network I/O `io: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 82`, Test Assertions `test: 3`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.36
  * `Betweenness (structural):` 0.000901 | `Closeness (structural):` 0.03071
  * `Imports (Out-Degree: 62):` Accessibility::Scannable, ContentLicenses, ContentNotices, Context, CopiedAssets, Courses::ExportWarnings, Courses::ItemVisibilityHelper, Csp::CourseHelper...
  * `Imported By (In-Degree: 50):` (Excluded from Brief to save tokens)

### `app/models/abstract_assignment.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.29)
- **Top Global Matches:** file_cluster_15: 8.29, file_cluster_10: 9.133, file_cluster_11: 9.214
- **Magnitude:** 3565.76 | **LOC:** 4798 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **44** in-repo importer(s); it depends on **19**; blast radius 0.703; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (96.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.2%)
- **Documentation Coverage:** 89.3229% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `save_grade_to_submission` **(Many-Argument Workhorses)** (Impact: 87.0)
  * `submit_homework` **(Many-Argument Workhorses)** (Impact: 50.3)
    * *Intent:* %w[comment group_comment attachments require_submission_type_is_valid resource_link_lookup_uuid stud...
  * `grade_student` **(Compute Cores)** (Impact: 44.2)
  * `representatives` **(Many-Argument Workhorses)** (Impact: 42.7)
    * *Intent:* # for group assignments, returns a single "student" for each # group's submission. the students name...
  * `score_to_grade` **(Many-Argument Workhorses)** (Impact: 42.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 436 instances
* *State Mutation (weighted view):* 1466
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 639`, Structural Keywords (return/def/void/export) `structural_boundaries: 601`, Calls & Signatures With Arguments `args: 152`, Function Declarations `func_start: 352`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 594`, TODO / Stub Markers `planned_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 138`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 73`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.703
  * `Betweenness (structural):` 0.00073 | `Closeness (structural):` 0.031086
  * `Imports (Out-Degree: 61):` ApplicationHelper, Assignments::GraderIdentities, Canvas::DraftStateValidations, ContextModuleItem, CopyAuthorizedLinks, DatesOverridable, DuplicatingObjects, HasContentTags...
  * `Imported By (In-Degree: 44):` (Excluded from Brief to save tokens)

### `ui/features/gradebook/react/default_gradebook/Gradebook.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 9.962)
- **Top Global Matches:** file_cluster_10: 9.962, file_cluster_4: 10.123, file_cluster_15: 10.508
- **Magnitude:** 3554.82 | **LOC:** 5644 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **28** in-repo importer(s); it depends on **104**; blast radius 0.287; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.4%), Connectivity (formerly Api Exposure) (81.8%), Guard Balance (formerly Safety Score) (60.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `componentDidUpdate` **(Many-Argument Workhorses)** (Impact: 140.4)
  * `render` **(I/O & Config Routines)** (Impact: 51.3)
  * `handleViewOptionsUpdated` **(Compute Cores)** (Impact: 46.6)
  * `compareAssignmentModulePositions` **(Defensive Guards)** (Impact: 43.0)
  * `gradeSubmission` **(Many-Argument Workhorses)** (Impact: 41.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 348 instances
* *Async & Concurrency (weighted view):* 54
* *State Mutation (weighted view):* 1364
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 738`, Structural Keywords (return/def/void/export) `structural_boundaries: 977`, Calls & Signatures With Arguments `args: 521`, Function Declarations `func_start: 348`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 668`, TODO / Stub Markers `planned_debt: 8`
* *Architecture:* Public / Exported Surface `api: 66`, Async & Concurrency `concurrency: 19`, Imports & Includes `import: 107`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 159`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.287
  * `Betweenness (structural):` 0.000137 | `Closeness (structural):` 0.002881
  * `Imports (Out-Degree: 93):` api.d, GradeDisplayWarningDialog, GradebookKeyboardNav, PostGradesFrameDialog, NumberCompare, LatePolicyApplicator, PostGradesStore, EnterGradesAsSetting...
  * `Imported By (In-Degree: 28):` (Excluded from Brief to save tokens)

### `app/controllers/application_controller.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.212)
- **Top Global Matches:** file_cluster_4: 8.212, file_cluster_15: 8.774, file_cluster_12: 9.749
- **Magnitude:** 3231.1 | **LOC:** 3694 | **CtrlFlow:** 29.0% | **Authorship Centralization:** 21.4%
- **Blast Radius:** changing it is visible to **197** in-repo importer(s); it depends on **11**; blast radius 1.726; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (95.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.6%)
- **Documentation Coverage:** 85.7741% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `js_env` **(Many-Argument Workhorses)** (Impact: 142.0)
    * *Intent:* # Also, please don't name it stuff from JavaScript's Object.prototype # like `hasOwnProperty`, `cons...
  * `content_tag_redirect` **(Many-Argument Workhorses)** (Impact: 132.8)
  * `get_context` **(Compute Cores)** (Impact: 72.1)
    * *Intent:* # Can be used as a before_action, or just called from controller code. # Assigns the variable @conte...
  * `get_feed_context` **(Compute Cores)** (Impact: 59.6)
    * *Intent:* # Used to retrieve the context from a :feed_code parameter. These # :feed_code attributes are keyed ...
  * `safe_domain_file_url` **(Many-Argument Workhorses)** (Impact: 50.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 443 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 1449
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 565`, Structural Keywords (return/def/void/export) `structural_boundaries: 396`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 229`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 563`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 51`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 134`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.726
  * `Betweenness (structural):` 0.000897 | `Closeness (structural):` 0.01624
  * `Imports (Out-Degree: 79):` Api, Api::V1::Course, Api::V1::Group, Api::V1::User, Api::V1::UserProfile, Api::V1::WikiPage, AuthenticationMethods, Canvas::RequestForgeryProtection...
  * `Imported By (In-Degree: 197):` (Excluded from Brief to save tokens)

### `packages/jquery-qtip/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.957)
- **Top Global Matches:** file_cluster_6: 6.957, file_cluster_4: 9.38, file_cluster_8: 17.016
- **Magnitude:** 3044.28 | **LOC:** 2926 | **CtrlFlow:** 39.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 0.041; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.4%), Guard Balance (formerly Safety Score) (78.8%), Connectivity (formerly Api Exposure) (34.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `reposition` **(Many-Argument Workhorses)** (Impact: 188.4)
  * `viewport` **(Many-Argument Workhorses)** (Impact: 132.8)
  * `reposition` **(Many-Argument Workhorses)** (Impact: 102.5)
  * `toggle` **(Many-Argument Workhorses)** (Impact: 97.8)
  * `calculate` **(Many-Argument Workhorses)** (Impact: 91.5)
    * *Intent:* // Generic calculation method
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 394 instances
* *Async & Concurrency (weighted view):* 27
* *State Mutation (weighted view):* 1265
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 442`, Structural Keywords (return/def/void/export) `structural_boundaries: 204`, Calls & Signatures With Arguments `args: 162`, Function Declarations `func_start: 94`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 477`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.041
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000194
  * `Imports (Out-Degree: 0):` jquery
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `app/models/user.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.358)
- **Top Global Matches:** file_cluster_15: 8.358, file_cluster_10: 8.365, file_cluster_11: 9.037
- **Magnitude:** 2947.6 | **LOC:** 4120 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **99** in-repo importer(s); it depends on **12**; blast radius 0.836; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.8%), Complexity Load (formerly Cognitive Load) (90.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 88.7574% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update_account_associations` **(Many-Argument Workhorses)** (Impact: 57.8)
  * `name_parts` **(Compute Cores)** (Impact: 45.9)
    * *Intent:* # see also user_sortable_name.js
  * `upcoming_events` **(Compute Cores)** (Impact: 43.7)
  * `create_courses_right` **(Compute Cores)** (Impact: 43.0)
  * `avatar_url` **(Compute Cores)** (Impact: 39.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 385 instances
* *State Mutation (weighted view):* 1332
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 403`, Structural Keywords (return/def/void/export) `structural_boundaries: 516`, Calls & Signatures With Arguments `args: 155`, Function Declarations `func_start: 339`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 562`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 183`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 53`, Test Assertions `test: 1`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.836
  * `Betweenness (structural):` 0.00088 | `Closeness (structural):` 0.031821
  * `Imports (Out-Degree: 38):` Context, FeatureFlags, ManyRootAccounts, ModelCache, PermissionsHelper, Pronouns, StickySisFields, TimeZoneHelper...
  * `Imported By (In-Degree: 99):` (Excluded from Brief to save tokens)

### `doc/api/fulldoc/html/js/swagger-ui.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.541)
- **Top Global Matches:** file_cluster_15: 7.541, file_cluster_10: 8.401, file_cluster_11: 8.696
- **Magnitude:** 2902.44 | **LOC:** 2120 | **CtrlFlow:** 30.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.025; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.2%), Debt Markers (formerly Tech Debt) (84.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `program1` **(Compute Cores)** (Impact: 37.4)
  * `submitOperation` **(Compute Cores)** (Impact: 25.7)
  * `showStatus` **(Compute Cores)** (Impact: 22.9)
  * `handleFileUpload` **(Compute Cores)** (Impact: 22.1)
  * `formatXml` **(Compute Cores)** (Impact: 17.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 633 instances
* *State Mutation (weighted view):* 2116
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 442`, Structural Keywords (return/def/void/export) `structural_boundaries: 291`, Calls & Signatures With Arguments `args: 199`, Function Declarations `func_start: 148`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 850`, Commented-Out Code `dead_code: 6`, Duplicated Logic `duplicate_logic: 30`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 5e-05
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `app/models/submission.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.767)
- **Top Global Matches:** file_cluster_4: 9.767, file_cluster_15: 10.653, file_cluster_12: 11.204
- **Magnitude:** 2841.42 | **LOC:** 3892 | **CtrlFlow:** 31.0% | **Authorship Centralization:** 44.4%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **8**; blast radius 0.313; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (77.5%), Debt Markers (formerly Tech Debt) (64.2%), Guard Balance (formerly Safety Score) (64.2%)
- **Documentation Coverage:** 90.4762% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read_state` **(Compute Cores)** (Impact: 301.7)
  * `infer_values` **(I/O & Config Routines)** (Impact: 42.9)
  * `check_vericite_status` **(Compute Cores)** (Impact: 40.5)
  * `can_view_plagiarism_report` **(Compute Cores)** (Impact: 35.5)
  * `add_comment` **(Compute Cores)** (Impact: 32.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 360 instances
* *State Mutation (weighted view):* 1194
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 557`, Structural Keywords (return/def/void/export) `structural_boundaries: 484`, Calls & Signatures With Arguments `args: 116`, Function Declarations `func_start: 277`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 474`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 61`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.313
  * `Betweenness (structural):` 0.00025 | `Closeness (structural):` 0.027543
  * `Imports (Out-Degree: 37):` Canvas::GradeValidations, CustomValidations, HtmlTextHelper, LinkedAttachmentHandler, SendToStream, Tardiness, Workflow, anonymity
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `ui/features/speed_grader/jquery/speed_grader.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.976)
- **Top Global Matches:** file_cluster_4: 6.976, file_cluster_6: 9.596, file_cluster_15: 13.517
- **Magnitude:** 2726.72 | **LOC:** 5130 | **CtrlFlow:** 21.0% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **87**; blast radius 0.159; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.4%), Connectivity (formerly Api Exposure) (50.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleSubmissionSelectionChange` **(I/O & Config Routines)** (Impact: 83.4)
  * `loadSubmissionPreview` **(Defensive Guards)** (Impact: 61.6)
  * `populateVeriCite` **(Many-Argument Workhorses)** (Impact: 58.4)
  * `handleGradeSubmit` **(Many-Argument Workhorses)** (Impact: 55.6)
    * *Intent:* // If the second argument is passed as true, the grade used will // be the existing score from the p...
  * `populateTurnitin` **(Many-Argument Workhorses)** (Impact: 52.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 206 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Async & Concurrency (weighted view):* 14
* *State Mutation (weighted view):* 768
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 640`, Structural Keywords (return/def/void/export) `structural_boundaries: 403`, Calls & Signatures With Arguments `args: 320`, Function Declarations `func_start: 188`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 356`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 89`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 86`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.159
  * `Betweenness (structural):` 2.5e-05 | `Closeness (structural):` 0.00087
  * `Imports (Out-Degree: 61):` JQuerySelectorCache, QuizzesNextSpeedGrading, SpeedGraderStatusMenuHelpers, _turnitinInfo.handlebars, _vericiteInfo.handlebars, speech_recognition.handlebars, student_viewed_at.handlebars, submissions_dropdown.handlebars...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `app/controllers/courses_controller.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.953)
- **Top Global Matches:** file_cluster_4: 6.953, file_cluster_6: 10.185, file_cluster_15: 12.851
- **Magnitude:** 2689.6 | **LOC:** 4757 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 29.2%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **22**; blast radius 0.024; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (89.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.5%)
- **Documentation Coverage:** 68.9076% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(I/O & Config Routines)** (Impact: 159.5)
    * *Intent:* # curl https://<canvas>/api/v1/courses/<course_id> \ # -X PUT \ # -H 'Authorization: Bearer <token>'...
  * `show` **(I/O & Config Routines)** (Impact: 119.9)
    * *Intent:* # - "banner_image": Include course banner image url if the course is a Canvas for # Elementary subje...
  * `courses_for_user` **(Many-Argument Workhorses)** (Impact: 98.5)
  * `create` **(I/O & Config Routines)** (Impact: 48.2)
    * *Intent:* # Optional. The grade_passback_setting for the course. Only 'nightly_sync', 'disabled', and '' are a...
  * `sort_enrollments` **(Compute Cores)** (Impact: 43.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 444 instances
* *State Mutation (weighted view):* 1475
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 571`, Structural Keywords (return/def/void/export) `structural_boundaries: 286`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 110`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 587`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 33`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`, Documentation Blocks `doc: 62`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.024
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.0001
  * `Imports (Out-Degree: 68):` AnnouncementsController::AnnouncementsIndexHelper, Api::V1::ContextModule, Api::V1::Course, Api::V1::PreviewHtml, Api::V1::Progress, Api::V1::StreamItem, Api::V1::TodoItem, Api::V1::User...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/react-dnd-test-backend/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.324)
- **Top Global Matches:** file_cluster_15: 7.324, file_cluster_10: 8.199, file_cluster_12: 8.535
- **Magnitude:** 2624.82 | **LOC:** 5069 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 0.032; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (78.8%), Guard Balance (formerly Safety Score) (70.4%)
- **Documentation Coverage:** 61.9926% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dirtyHandlerIds` **(Many-Argument Workhorses)** (Impact: 44.7)
  * `baseIntersection` **(Many-Argument Workhorses)** (Impact: 44.6)
    * *Intent:* /** * The base implementation of methods like `_.intersection`, without support * for iteratee short...
  * `createStore` **(Many-Argument Workhorses)** (Impact: 42.5)
    * *Intent:* * to hydrate the state from the server in universal apps, or to restore a * previously serialized us...
  * `baseUniq` **(Many-Argument Workhorses)** (Impact: 42.5)
    * *Intent:* /** * The base implementation of `_.uniqBy` without support for iteratee shorthands. * */
  * `baseDifference` **(Many-Argument Workhorses)** (Impact: 38.0)
    * *Intent:* /** * The base implementation of methods like `_.difference` without support * for excluding multipl...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 320 instances
* *Async & Concurrency (weighted view):* 39
* *State Mutation (weighted view):* 1248
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 342`, Structural Keywords (return/def/void/export) `structural_boundaries: 732`, Calls & Signatures With Arguments `args: 388`, Function Declarations `func_start: 280`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 608`, Commented-Out Code `dead_code: 8`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 25`
* *Architecture:* Public / Exported Surface `api: 169`, Async & Concurrency `concurrency: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 389`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.032
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0001
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `ui/features/quizzes/jquery/quizzes.jsx` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.916)
- **Top Global Matches:** file_cluster_4: 6.916, file_cluster_6: 11.148, file_cluster_15: 11.836
- **Magnitude:** 2617.6 | **LOC:** 5724 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **50**; blast radius 0.034; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Complexity Load (formerly Cognitive Load) (65.6%), Guard Balance (formerly Safety Score) (61.2%), Connectivity (formerly Api Exposure) (36.2%)
- **Documentation Coverage:** 95.6522% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateDisplayQuestion` **(Many-Argument Workhorses)** (Impact: 108.2)
  * `updateFormAnswer` **(Many-Argument Workhorses)** (Impact: 96.3)
    * *Intent:* // Updates answer when the question's type changes
  * `updateFormQuestion` **(Compute Cores)** (Impact: 75.6)
    * *Intent:* // Updates the question's form when the type changes
  * `formulaQuestion` **(I/O & Config Routines)** (Impact: 67.5)
  * `processData` **(Compute Cores)** (Impact: 49.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 344 instances
* *Async & Concurrency (weighted view):* 29
* *State Mutation (weighted view):* 1186
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 643`, Structural Keywords (return/def/void/export) `structural_boundaries: 418`, Calls & Signatures With Arguments `args: 359`, Function Declarations `func_start: 136`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 498`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 50`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.034
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000114
  * `Imports (Out-Degree: 42):` quiz_formula_solution, QuizRegradeModal, QuizRegradeModal.utils, MultipleChoiceToggle, calcCmd, quiz_labels, supercalc, changeMultiFunc...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `app/models/attachment.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 10.119)
- **Top Global Matches:** file_cluster_15: 10.119, file_cluster_4: 10.204, file_cluster_11: 11.155
- **Magnitude:** 2501.92 | **LOC:** 2830 | **CtrlFlow:** 27.5% | **Authorship Centralization:** 44.4%
- **Blast Radius:** changing it is visible to **74** in-repo importer(s); it depends on **6**; blast radius 1.2; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.3%), Debt Markers (formerly Tech Debt) (88.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (65.3%)
- **Documentation Coverage:** 89.6714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `batch_destroy` **(Compute Cores)** (Impact: 363.3)
  * `clone_for` **(Many-Argument Workhorses)** (Impact: 68.7)
  * `streaming_download` **(Many-Argument Workhorses)** (Impact: 38.3)
    * *Intent:* # GETs this attachment's public_url and streams the response to the # passed block; this is a helper...
  * `clone_url` **(Many-Argument Workhorses)** (Impact: 34.0)
  * `handle_duplicates` **(Many-Argument Workhorses)** (Impact: 33.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 280 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 924
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 336`, Structural Keywords (return/def/void/export) `structural_boundaries: 341`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 202`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 364`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 62`
* *Architecture:* File & Network I/O `io: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 79`, Test Assertions `test: 5`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.2
  * `Betweenness (structural):` 0.001269 | `Closeness (structural):` 0.039714
  * `Imports (Out-Degree: 28):` ContextModuleItem, DatesOverridable, HasContentTags, MasterCourses::Restrictor, SearchTermHelper, Workflow
  * `Imported By (In-Degree: 74):` (Excluded from Brief to save tokens)

### `doc/api/fulldoc/html/js/swagger.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.691)
- **Top Global Matches:** file_cluster_4: 6.691, file_cluster_15: 10.19, file_cluster_10: 11.144
- **Magnitude:** 2203.08 | **LOC:** 1350 | **CtrlFlow:** 30.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 0.025; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.2%), Guard Balance (formerly Safety Score) (87.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 92.7835% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SwaggerRequest` **(Many-Argument Workhorses)** (Impact: 175.8)
  * `SwaggerOperation` **(Many-Argument Workhorses)** (Impact: 124.5)
  * `prototype[    ]` **(Many-Argument Workhorses)** (Impact: 52.9)
  * `addOperations` **(Many-Argument Workhorses)** (Impact: 35.9)
  * `execute` **(Compute Cores)** (Impact: 35.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 383 instances
* *State Mutation (weighted view):* 1205
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 298`, Structural Keywords (return/def/void/export) `structural_boundaries: 237`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 78`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 439`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 5e-05
  * `Imports (Out-Degree: 0):` shred, content, btoa, shred
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `config/initializers/active_record.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.441)
- **Top Global Matches:** file_cluster_12: 7.441, file_cluster_15: 9.549, file_cluster_10: 10.092
- **Magnitude:** 2163.44 | **LOC:** 2342 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **41** in-repo importer(s); it depends on **42**; blast radius 4.811; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (79.6%), Guard Balance (formerly Safety Score) (75.4%)
- **Documentation Coverage:** 87.3563% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `in_batches_with_temp_table` **(Many-Argument Workhorses)** (Impact: 64.9)
  * `relation_has_condition_on_updates?` **(Compute Cores)** (Impact: 50.5)
  * `in_batches_with_copy` **(Many-Argument Workhorses)** (Impact: 28.9)
  * `as_json` **(Compute Cores)** (Impact: 28.2)
    * *Intent:* # Example: # obj.to_json(:permissions => {:user => u, :policies => [:read, :write, :update]})
  * `wait_for_replication` **(Compute Cores)** (Impact: 25.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 283 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 984
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 279`, Structural Keywords (return/def/void/export) `structural_boundaries: 435`, Calls & Signatures With Arguments `args: 117`, Function Declarations `func_start: 174`, Class / Struct Declarations `class_start: 43`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 418`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 84`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 3`, Locks & Synchronization `sync_locks: 4`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.811
  * `Betweenness (structural):` 0.000917 | `Closeness (structural):` 0.045114
  * `Imports (Out-Degree: 12):` ActiveModelDirtyRails80, ActiveRecord::CacheRegister::Base, ActiveRecord::CacheRegister::Relation, ActiveSupport::Callbacks::Suspension, AdditionalIgnoredColumns, AlwaysUseMigrationDates, ClassMethods, ClearableAssociationCache...
  * `Imported By (In-Degree: 41):` (Excluded from Brief to save tokens)

### `app/controllers/users_controller.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.166)
- **Top Global Matches:** file_cluster_4: 7.166, file_cluster_15: 11.583, file_cluster_6: 11.857
- **Magnitude:** 2118.3 | **LOC:** 3635 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 30.8%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.022; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (93.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.8%)
- **Documentation Coverage:** 67.8161% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_user` **(I/O & Config Routines)** (Impact: 107.8)
  * `update` **(I/O & Config Routines)** (Impact: 75.1)
    * *Intent:* # Default is true. If false, any fields containing “sticky” changes will not be updated. # See SIS C...
  * `user_dashboard` **(I/O & Config Routines)** (Impact: 44.7)
  * `fetch_courses_with_grades` **(Compute Cores)** (Impact: 36.6)
  * `show` **(I/O & Config Routines)** (Impact: 22.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 389 instances
* *State Mutation (weighted view):* 1305
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 377`, Structural Keywords (return/def/void/export) `structural_boundaries: 212`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 87`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 527`, TODO / Stub Markers `planned_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 44`
* *Architecture:* File & Network I/O `io: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 71`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.022
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 73):` Api::V1::Account, Api::V1::Assignment, Api::V1::Avatar, Api::V1::CalendarEvent, Api::V1::StreamItem, Api::V1::Submission, Api::V1::TodoItem, Api::V1::User...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `doc/api/fulldoc/html/js/handlebars-1.0.0.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.457)
- **Top Global Matches:** file_cluster_15: 8.457, file_cluster_10: 8.989, file_cluster_4: 9.122
- **Magnitude:** 2115.28 | **LOC:** 2279 | **CtrlFlow:** 26.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.025; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `anonymous` **(Many-Argument Workhorses)** (Impact: 152.5)
  * `anonymous` **(Many-Argument Workhorses)** (Impact: 91.1)
  * `parse` **(Compute Cores)** (Impact: 63.1)
  * `setupParams` **(Many-Argument Workhorses)** (Impact: 24.8)
    * *Intent:* // the params and contexts arguments are passed in arrays // to fill in
  * `createFunctionContext` **(Compute Cores)** (Impact: 22.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 307 instances
* *State Mutation (weighted view):* 1042
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 378`, Structural Keywords (return/def/void/export) `structural_boundaries: 396`, Calls & Signatures With Arguments `args: 165`, Function Declarations `func_start: 156`
* *Risk/State:* State Mutation `state_mutation: 428`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 9`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 5e-05
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `app/models/account.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 10.446)
- **Top Global Matches:** file_cluster_15: 10.446, file_cluster_10: 10.885, file_cluster_12: 10.895
- **Magnitude:** 2106.06 | **LOC:** 3073 | **CtrlFlow:** 24.9% | **Authorship Centralization:** 28.0%
- **Blast Radius:** changing it is visible to **67** in-repo importer(s); it depends on **15**; blast radius 0.964; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (88.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 94.306% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tabs_available` **(Compute Cores)** (Impact: 139.7)
  * `settings=` **(Compute Cores)** (Impact: 34.2)
  * `get_special_account` **(Many-Argument Workhorses)** (Impact: 27.6)
  * `set_service_availability` **(Compute Cores)** (Impact: 20.3)
  * `account_chain` **(Defensive Guards)** (Impact: 14.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 239 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 813
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 364`, Structural Keywords (return/def/void/export) `structural_boundaries: 439`, Calls & Signatures With Arguments `args: 129`, Function Declarations `func_start: 280`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 335`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 141`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 6`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.964
  * `Betweenness (structural):` 0.00075 | `Closeness (structural):` 0.030277
  * `Imports (Out-Degree: 47):` ::Account::Settings, ::Csp::AccountHelper, BrandConfigHelpers, Canvas::Security::PasswordPolicyAccountSettingValidator, Context, FeatureFlags, LearningOutcomeContext, OutcomeImportContext...
  * `Imported By (In-Degree: 67):` (Excluded from Brief to save tokens)

### `spec/models/assignment_spec.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.869)
- **Top Global Matches:** file_cluster_10: 7.869, file_cluster_15: 8.993, file_cluster_11: 9.298
- **Magnitude:** 2060.08 | **LOC:** 14538 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.022; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (78.6%), Guard Balance (formerly Safety Score) (39.3%), Complexity Load (formerly Cognitive Load) (9.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.0%)
- **Documentation Coverage:** 95.2381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `submit_homework` **(Compute Cores)** (Impact: 5.7)
  * `setup_differentiated_assignments` **(Compute Cores)** (Impact: 5.3)
  * `fancy_midnight` **(Callbacks & Closures)** (Impact: 4.6)
  * `zip_submissions` **(I/O & Config Routines)** (Impact: 2.7)
  * `generate_comments` **(Parameter Forwarders)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 11 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 6
* *State Mutation (weighted view):* 1607
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 255`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 1585`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Test Assertions `test: 4058`, Immutability (const/readonly/final) `immutability_locks: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.022
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 25):` lti2_spec_helper, groups_common, GroupsCommon
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/api/v1/assignment.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.592)
- **Top Global Matches:** file_cluster_4: 6.592, file_cluster_6: 8.469, file_cluster_15: 13.471
- **Magnitude:** 2044.38 | **LOC:** 1748 | **CtrlFlow:** 28.9% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **26** in-repo importer(s); it depends on **10**; blast radius 0.145; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (78.9%), Complexity Load (formerly Cognitive Load) (76.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (36.1%)
- **Documentation Coverage:** 93.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assignment_json` **(Many-Argument Workhorses)** (Impact: 276.2)
  * `update_from_params` **(Many-Argument Workhorses)** (Impact: 153.1)
  * `update_api_assignment` **(Many-Argument Workhorses)** (Impact: 126.8)
  * `create_api_assignment` **(Many-Argument Workhorses)** (Impact: 52.7)
  * `prepare_assignment_create_or_update` **(Many-Argument Workhorses)** (Impact: 51.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 320 instances
* *State Mutation (weighted view):* 1028
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 283`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 388`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.145
  * `Betweenness (structural):` 0.000189 | `Closeness (structural):` 0.019854
  * `Imports (Out-Degree: 32):` Api::V1::AssignmentOverride, Api::V1::AvailabilityStatus, Api::V1::DiscussionTopics, Api::V1::EstimatedDuration, Api::V1::ExternalTools::UrlHelpers, Api::V1::Json, Api::V1::Locked, Api::V1::PlannerOverride...
  * `Imported By (In-Degree: 26):` (Excluded from Brief to save tokens)

### `spec/apis/v1/assignments_api_spec.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.169)
- **Top Global Matches:** file_cluster_10: 8.169, file_cluster_12: 8.348, file_cluster_15: 8.6
- **Magnitude:** 2026.96 | **LOC:** 12270 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.022; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (70.4%), Guard Balance (formerly Safety Score) (48.6%), Complexity Load (formerly Cognitive Load) (10.9%), Connectivity (formerly Api Exposure) (7.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `adhoc_override_api_call` **(Many-Argument Workhorses)** (Impact: 14.8)
  * `mock_and_call_create_api_assignment` **(Many-Argument Workhorses)** (Impact: 11.0)
  * `call_update_assignment_api` **(Compute Cores)** (Impact: 6.4)
  * `api_bulk_update` **(Many-Argument Workhorses)** (Impact: 5.5)
  * `build_peer_review_assignment` **(Defensive Guards)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 1555
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 134`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 37`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 88`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 1517`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Test Assertions `test: 2112`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.022
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 25):` lti2_spec_helper, lti_spec_helper, api_spec_helper, locked_examples, Api, Api::V1::Assignment, Api::V1::Submission, LtiSpecHelper
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `config/routes.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.011)
- **Top Global Matches:** file_cluster_10: 6.011, file_cluster_2: 6.038, file_cluster_17: 6.545
- **Magnitude:** 2002.58 | **LOC:** 3303 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 19.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (87.7%), Guard Balance (formerly Safety Score) (51.0%), Connectivity (formerly Api Exposure) (18.6%), Credential Material (formerly Secrets Risk) (17.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 15`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1910`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.022
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/jqueryui/datepicker.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.625)
- **Top Global Matches:** file_cluster_4: 7.625, file_cluster_6: 8.457, file_cluster_15: 14.569
- **Magnitude:** 1973.82 | **LOC:** 1853 | **CtrlFlow:** 37.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 0.029; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.7%), Complexity Load (formerly Cognitive Load) (66.9%)
- **Documentation Coverage:** 69.0265% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_generateHTML` **(Compute Cores)** (Impact: 138.4)
    * *Intent:* /* Generate the HTML for the current state of the date picker. */
  * `parseDate` **(Many-Argument Workhorses)** (Impact: 127.0)
  * `_generateMonthYearHeader` **(Many-Argument Workhorses)** (Impact: 99.1)
    * *Intent:* /* Generate the month and year header. */
  * `formatDate` **(Compute Cores)** (Impact: 77.8)
  * `_doKeyDown` **(Compute Cores)** (Impact: 74.5)
    * *Intent:* /* Handle keystrokes. */
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 206 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 663
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 415`, Structural Keywords (return/def/void/export) `structural_boundaries: 395`, Calls & Signatures With Arguments `args: 109`, Function Declarations `func_start: 90`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 251`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 47`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.029
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002387
  * `Imports (Out-Degree: 2):` core, widget, jquery
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `ui/shared/planner/components/Opportunity/index.tsx` (TYPESCRIPT) | Magnitude: 43.08 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 133), UI Components (ui_framework: 43), Variable Declarations (core_var_decl: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 27)
- `ui/shared/planner/components/Day/index.tsx` (TYPESCRIPT) | Magnitude: 70.1 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 155), UI Components (ui_framework: 39), Variable Declarations (core_var_decl: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 25)
- `ui/features/discussion_topic_insights/react/components/InsightsTable/PaginatedTable.tsx` (TYPESCRIPT) | Magnitude: 11.16 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Variable Declarations (core_var_decl: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 16), UI Components (ui_framework: 10)
- `ui/features/discussion_topics_post/react/components/DiscussionPostToolbar/DiscussionPostButtonsToolbar.tsx` (TYPESCRIPT) | Magnitude: 155.34 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 296), Variable Declarations (core_var_decl: 110), UI Components (ui_framework: 96), camelCase Names (design_camel_case: 61)
- `ui/features/learning_mastery_v2/react/components/trays/StudentAssignmentDetailTray/__tests__/index.test.tsx` (TYPESCRIPT) | Magnitude: 35.94 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 392), Test Assertions (test: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Variable Declarations (core_var_decl: 58)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `gems/incoming_mail_processor/incoming_mail_processor.gemspec` (RUBY) | Magnitude: 10.82 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), State Mutation (state_mutation: 8), Closures & Lambdas (closures: 2), Calls & Signatures With Arguments (args: 1)
- `lib/sis/csv/grade_publishing_results_importer.rb` (RUBY) | Magnitude: 5.86 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Class / Struct Declarations (class_start: 3), Function Declarations (func_start: 2)
- `ui/shared/deep-linking/models/__tests__/ImageContentItem.test.ts` (TYPESCRIPT) | Magnitude: 2.48 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Test Assertions (test: 9), Calls & Signatures With Arguments (args: 7)
- `ui/features/assignments_show_teacher_deprecated/react/test-utils.js` (JAVASCRIPT) | Magnitude: 91.78 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 219), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Calls & Signatures With Arguments (args: 23), Function Declarations (func_start: 14)
- `ui/shared/direct-sharing/react/components/__tests__/DirectShareCopyTo1.test.jsx` (JAVASCRIPT) | Magnitude: 41.14 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 114), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Calls & Signatures With Arguments (args: 25), Closures & Lambdas (closures: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `ui/shared/wiki/backbone/models/WikiPage.js` (JAVASCRIPT) | Magnitude: 89.16 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 140), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Calls & Signatures With Arguments (args: 17), Function Declarations (func_start: 16)
- `app/models/eportfolio_category.rb` (RUBY) | Magnitude: 21.1 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Branches & Conditionals (branch: 5), State Mutation (state_mutation: 5), Decorators, Annotations & Attributes (decorators: 5)
- `spec/models/discussion_topic_insight_spec.rb` (RUBY) | Magnitude: 79.1 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 653), Test Assertions (test: 108), State Mutation (state_mutation: 54), Closures & Lambdas (closures: 49)
- `lib/canvas/cross_region_query_metrics.rb` (RUBY) | Magnitude: 25.64 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 13), State Mutation (state_mutation: 7), Branches & Conditionals (branch: 5)
- `app/models/account_report.rb` (RUBY) | Magnitude: 76.3 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 138), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Function Declarations (func_start: 20), State Mutation (state_mutation: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `gems/rubocop-canvas/lib/rubocop_canvas.rb` (RUBY) | Magnitude: 17.94 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 54), Imports & Includes (import: 47), Space Indentation (indent_spaces: 20), State Mutation (state_mutation: 9)
- `config/initializers/switchman.rb` (RUBY) | Magnitude: 272.74 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 180), State Mutation (state_mutation: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Branches & Conditionals (branch: 29)
- `ui/features/context_modules_v2/react/__tests__/ModulesStudentContainer.test.tsx` (TYPESCRIPT) | Magnitude: 37.04 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 175), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Test Assertions (test: 34), Calls & Signatures With Arguments (args: 18)
- `packages/canvas-rce/src/rce/plugins/instructure_icon_maker/components/CreateIconMakerForm/ImageSection/SVGList.jsx` (JAVASCRIPT) | Magnitude: 17.26 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 18), snake_case Names (design_snake_case: 10)
- `ui/shared/temporary-enrollment/react/__tests__/api/enrollment.test.ts` (TYPESCRIPT) | Magnitude: 950.04 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 391), Structural Keywords (return/def/void/export) (structural_boundaries: 91), Test Assertions (test: 64), Calls & Signatures With Arguments (args: 53)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `lib/cc/exporter/epub/templates/content_sorting_template.html.erb` (HTML) | Magnitude: 16.5 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Server Response Boundaries (ssr_boundaries: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 10), File & Network I/O (io: 8)
- `app/views/file_previews/img_preview.html.erb` (HTML) | Magnitude: 15.4 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 5), Server Response Boundaries (ssr_boundaries: 3), File & Network I/O (io: 2), Decorators, Annotations & Attributes (decorators: 2)
- `app/views/plugins/_kaltura_settings.html.erb` (HTML) | Magnitude: 17.96 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), Server Response Boundaries (ssr_boundaries: 52), Calls & Signatures With Arguments (args: 26), Decorators, Annotations & Attributes (decorators: 14)
- `app/views/login/canvas/_login_banner.html.erb` (HTML) | Magnitude: 15.96 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Server Response Boundaries (ssr_boundaries: 16), Decorators, Annotations & Attributes (decorators: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `app/views/communication_channels/confirm_failed.html.erb` (HTML) | Magnitude: 16.9 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Server Response Boundaries (ssr_boundaries: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `ui/features/context_modules_publish_icon/index.tsx` (TYPESCRIPT) | Magnitude: 15.52 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Variable Declarations (core_var_decl: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 8), camelCase Names (design_camel_case: 8)
- `packages/canvas-rce/src/rce/plugins/instructure_equation/EquationEditorModal/mathjax.override.css` (CSS) | Magnitude: 0.63 | Delta: **0.153** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3), Class / Struct Declarations (class_start: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1), Immutability (const/readonly/final) (immutability_locks: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `lib/api/v1/content_share.rb` (RUBY) | Magnitude: 48.48 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 12), State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 7)
- `spec/lib/outcomes/result_analytics_spec.rb` (RUBY) | Magnitude: 305.72 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1079), State Mutation (state_mutation: 242), Test Assertions (test: 226), Variable Declarations (core_var_decl: 217)
- `app/controllers/lti/ims/authentication_controller.rb` (RUBY) | Magnitude: 121.24 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 180), Structural Keywords (return/def/void/export) (structural_boundaries: 36), State Mutation (state_mutation: 24), Branches & Conditionals (branch: 22)
- `spec/support/names_and_roles_matchers.rb` (RUBY) | Magnitude: 86.02 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 159), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Branches & Conditionals (branch: 22), Function Declarations (func_start: 16)
- `lib/plannable.rb` (RUBY) | Magnitude: 395.26 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 336), Branches & Conditionals (branch: 73), State Mutation (state_mutation: 69), Variable Declarations (core_var_decl: 57)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `config/initializers/inst_access_support.rb` (RUBY) | Magnitude: 31.44 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), State Mutation (state_mutation: 6), Branches & Conditionals (branch: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `ui/features/quiz_log_auditing/config.ts` (TYPESCRIPT) | Magnitude: 14.64 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Imports & Includes (import: 3), Branches & Conditionals (branch: 2), Public / Exported Surface (api: 1)
- `ui/features/context_modules_v2/react/dnd/types.ts` (TYPESCRIPT) | Magnitude: 0.83 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Public / Exported Surface (api: 2), Class / Struct Declarations (class_start: 1)
- `ui/features/account_admin_tools/index.js` (JAVASCRIPT) | Magnitude: 15.7 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 10), Variable Declarations (core_var_decl: 4)
- `ui/shared/global/env/GlobalEnv.d.ts` (TYPESCRIPT) | Magnitude: 0.88 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 38), Space Indentation (indent_spaces: 38), Imports & Includes (import: 36), Generics & Type Parameters (generics: 2)
- `app/serializers/live_events/event_serializer_provider.rb` (RUBY) | Magnitude: 3.26 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Class / Struct Declarations (class_start: 3), Defensive Checks (assert/try/guards) (safety: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `app/stylesheets/bundles/react_files.scss` (CSS) | Magnitude: 0.77 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Imports & Includes (import: 15)
- `app/stylesheets/components/_publish-state.scss` (CSS) | Magnitude: 0.85 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Class / Struct Declarations (class_start: 33), Closures & Lambdas (closures: 13)
- `spec/lib/schemas/lti/ims/lti_tool_configuration_spec.rb` (RUBY) | Magnitude: 11.22 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Test Assertions (test: 10), State Mutation (state_mutation: 8), Variable Declarations (core_var_decl: 8)
- `spec/lib/sis/csv/user_observer_importer_spec.rb` (RUBY) | Magnitude: 7.56 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Test Assertions (test: 8), State Mutation (state_mutation: 5), Variable Declarations (core_var_decl: 5)
- `ui/features/outcome_management/react/Management/GroupRemoveModal.jsx` (JAVASCRIPT) | Magnitude: 21.8 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Variable Declarations (core_var_decl: 15), Imports & Includes (import: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `ui/features/accessibility/accessibility_checker/react/components/AccessibilityCheckerApp/Filter/AppliedFilters.tsx` (TYPESCRIPT) | Magnitude: 88.88 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 121), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Variable Declarations (core_var_decl: 31), Branches & Conditionals (branch: 26)
- `app/controllers/master_courses/master_templates_controller.rb` (RUBY) | Magnitude: 314.64 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 320), State Mutation (state_mutation: 78), Branches & Conditionals (branch: 60), Variable Declarations (core_var_decl: 57)
- `ui/features/enhanced_individual_gradebook/react/components/GradingResults/SubmissionDetailModal.tsx` (TYPESCRIPT) | Magnitude: 173.22 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 454), Variable Declarations (core_var_decl: 137), UI Components (ui_framework: 108), Structural Keywords (return/def/void/export) (structural_boundaries: 105)
- `lib/data_fixup/populate_root_account_id_on_models.rb` (RUBY) | Magnitude: 311.36 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 366), Variable Declarations (core_var_decl: 125), PascalCase Names (design_pascal_case: 77), State Mutation (state_mutation: 58)
- `ui/features/course_paces/react/components/bulk_edit_students_table.tsx` (TYPESCRIPT) | Magnitude: 162.08 | Delta: **0.141** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 391), Structural Keywords (return/def/void/export) (structural_boundaries: 93), Variable Declarations (core_var_decl: 91), UI Components (ui_framework: 89)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `ui/features/users_admin_merge/react/MergeUsers.tsx` (TYPESCRIPT) | Magnitude: 10.5 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 10), camelCase Names (design_camel_case: 8)
- `ui/features/gradebook/react/default_gradebook/stores/modulesState.ts` (TYPESCRIPT) | Magnitude: 6.3 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 8), Calls & Signatures With Arguments (args: 5)
- `ui/features/outcome_management/react/Reporting/__tests__/StudentOutcomesTable.test.tsx` (TYPESCRIPT) | Magnitude: 12.72 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 147), Test Assertions (test: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Variable Declarations (core_var_decl: 23)
- `ui/features/blueprint_course_master/react/components/SyncHistory.tsx` (TYPESCRIPT) | Magnitude: 43.08 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 100), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Calls & Signatures With Arguments (args: 17), Variable Declarations (core_var_decl: 17)
- `ui/features/wiki_page_index/react/__tests__/WikiPageIndexEditModal.test.tsx` (TYPESCRIPT) | Magnitude: 15.08 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Calls & Signatures With Arguments (args: 22), Closures & Lambdas (closures: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `ui/shared/context-modules/differentiated-modules/react/SettingsPanel.tsx` (TYPESCRIPT) | Magnitude: 181.02 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 493), Structural Keywords (return/def/void/export) (structural_boundaries: 136), Variable Declarations (core_var_decl: 101), camelCase Names (design_camel_case: 68)
- `ui/features/files_v2/react/components/FileFolderTable/FilePreviewModal.tsx` (TYPESCRIPT) | Magnitude: 147.34 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 248), Variable Declarations (core_var_decl: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 59), UI Components (ui_framework: 54)
- `ui/shared/canvas-media-player/react/CanvasMediaPlayer.jsx` (JAVASCRIPT) | Magnitude: 178.7 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 273), UI Components (ui_framework: 65), Variable Declarations (core_var_decl: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 54)
- `ui/features/discussion_topic_edit_v2/react/components/DiscussionTopicForm/DiscussionTopicForm.tsx` (TYPESCRIPT) | Magnitude: 908.0 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1424), Variable Declarations (core_var_decl: 369), Branches & Conditionals (branch: 255), UI Components (ui_framework: 215)
- `ui/features/course_settings/react/components/CourseNavigationSettings.tsx` (TYPESCRIPT) | Magnitude: 132.24 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 343), UI Components (ui_framework: 97), Variable Declarations (core_var_decl: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 75)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `spec/services/peer_review/allocation_service_spec.rb` (RUBY) | Magnitude: 450.56 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1881), Test Assertions (test: 606), State Mutation (state_mutation: 351), Closures & Lambdas (closures: 273)
- `spec/factories/attachment_factory.rb` (RUBY) | Magnitude: 71.24 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 15), State Mutation (state_mutation: 14), Function Declarations (func_start: 13)
- `ui/features/lti_registrations/manage/lti_1p3_registration_form/__tests__/Lti1p3RegistrationWizardEulaNavigation.test.tsx` (TYPESCRIPT) | Magnitude: 9.4 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Test Assertions (test: 6), Async & Concurrency (concurrency: 6)
- `app/stylesheets/bundles/conferences.scss` (CSS) | Magnitude: 0.82 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Class / Struct Declarations (class_start: 25), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 2), Closures & Lambdas (closures: 2)
- `app/stylesheets/bundles/account_admin_tools.scss` (CSS) | Magnitude: 0.82 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Class / Struct Declarations (class_start: 21), Closures & Lambdas (closures: 5), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `ui/shared/calendar/react/RecurringEvents/WeekdayPicker/WeekdayPicker.tsx` (TYPESCRIPT) | Magnitude: 61.22 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 167), Variable Declarations (core_var_decl: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 42), snake_case Names (design_snake_case: 34)
- `app/graphql/loaders/observer_course_submission_data_loader.rb` (RUBY) | Magnitude: 36.46 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Branches & Conditionals (branch: 10), State Mutation (state_mutation: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6)
- `ui/shared/assignments/react/SubmissionGradingProgress.tsx` (TYPESCRIPT) | Magnitude: 47.3 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Variable Declarations (core_var_decl: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 16), camelCase Names (design_camel_case: 12)
- `spec/factories/pseudonym_factory.rb` (RUBY) | Magnitude: 77.18 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), State Mutation (state_mutation: 14), Branches & Conditionals (branch: 9), Variable Declarations (core_var_decl: 8)
- `ui/shared/block-editor/react/utils/renderNodeHelpers.ts` (TYPESCRIPT) | Magnitude: 76.2 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Variable Declarations (core_var_decl: 19), Branches & Conditionals (branch: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 14)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `app/controllers/application_controller.rb` -> Churn: **95.49%** | Cog Load: 75.6352% | Debt: 53.4077%
- `app/controllers/users_controller.rb` -> Churn: **93.46%** | Cog Load: 48.267% | Debt: 72.6763%
- `app/controllers/courses_controller.rb` -> Churn: **89.13%** | Cog Load: 72.5095% | Debt: 34.1846%
- `app/models/account.rb` -> Churn: **88.82%** | Cog Load: 65.1733% | Debt: 99.8126%
- `app/models/course.rb` -> Churn: **83.5%** | Cog Load: 90.2954% | Debt: 97.9215%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `ui/features/quizzes/jquery/quizzes.jsx` -> **Adrian Gruber** (100.0% isolated ownership) | Magnitude: 2617.6
- `config/initializers/active_record.rb` -> **Cody Cutrer** (100.0% isolated ownership) | Magnitude: 2163.44
- `ui/features/syllabus_revisions/react/__tests__/SyllabusRevisionsTray.test.tsx` -> **Eric Saupe** (100.0% isolated ownership) | Magnitude: 1932.56
- `ui/features/accessibility/shared/react/components/AccessibilityIssuesContent/__tests__/Preview.test.tsx` -> **viktor.szpisjak** (100.0% isolated ownership) | Magnitude: 1725.02
- `ui/shared/context-modules/jquery/index.jsx` -> **Aaron Shafovaloff** (100.0% isolated ownership) | Magnitude: 1540.24

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `app/models/attachment.rb` -> **Severity: 0.127** (Bridge: 0.0013 * Flux: 99.9999%)
- `app/models/master_courses/master_template.rb` -> **Severity: 0.112** (Bridge: 0.0011 * Flux: 99.9998%)
- `app/models/content_export.rb` -> **Severity: 0.111** (Bridge: 0.0011 * Flux: 99.9925%)
- `app/models/master_courses/master_migration.rb` -> **Severity: 0.111** (Bridge: 0.0011 * Flux: 100.0%)
- `lib/cc/cc_exporter.rb` -> **Severity: 0.103** (Bridge: 0.001 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `ui/shared/i18n/i18nObj.js` -> **Severity: 11.36** (Embedded: 0.1816 * Error Risk: 62.552%)
- `ui/shared/i18n/i18nLolcalize.js` -> **Severity: 7.565** (Embedded: 0.1172 * Error Risk: 64.5656%)
- `packages/html-escape/index.js` -> **Severity: 7.189** (Embedded: 0.1235 * Error Risk: 58.2107%)
- `ui/shared/i18n/logEagerLookupViolations.js` -> **Severity: 6.277** (Embedded: 0.1172 * Error Risk: 53.5654%)
- `config/initializers/active_record.rb` -> **Severity: 3.401** (Embedded: 0.0451 * Error Risk: 75.3801%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `ui/shared/i18n/i18nObj.js` -> **Severity: 3481.037** (Blast Radius: 42.546 * Doc Risk: 81.8182%)
- `ui/shared/i18n/i18nLolcalize.js` -> **Severity: 1201.0** (Blast Radius: 12.01 * Doc Risk: 100.0%)
- `ui/shared/i18n/logEagerLookupViolations.js` -> **Severity: 1201.0** (Blast Radius: 12.01 * Doc Risk: 100.0%)
- `gems/canvas_ext/lib/canvas_ext/array.rb` -> **Severity: 505.1** (Blast Radius: 5.051 * Doc Risk: 100.0%)
- `config/initializers/active_record.rb` -> **Severity: 420.271** (Blast Radius: 4.811 * Doc Risk: 87.3563%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1026 literal sites + 24 sites through wrappers = 1050
- **`panics_and_aborts`:** 3571 literal sites + 83 sites through wrappers = 3654

- `element_value_for_attr` (function, panics_and_aborts, primitive): 12 call sites in 9 files -- `spec/selenium/test_setup/common_helper_methods/custom_selenium_actions.rb`
- `scan_and_report` (function, debug_prints, primitive): 7 call sites in 1 files -- `gems/i18n_tasks/lib/i18n_tasks/i18n_import.rb`
- `scan_and_report` (function, panics_and_aborts, primitive): 7 call sites in 1 files -- `gems/i18n_tasks/lib/i18n_tasks/i18n_import.rb`
- `raise_and_disable_group` (function, panics_and_aborts, primitive): 6 call sites in 1 files -- `lib/microsoft_sync/syncer_steps.rb`
- `execute` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `config/initializers/postgresql_adapter.rb`
- `fail_import` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `app/models/group_and_membership_importer.rb`
- `pace_in_context` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `app/services/course_pacing/pace_service.rb`
- `raise_context_error` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `lib/user_search.rb`
- `course_for` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `app/services/course_pacing/pace_service.rb`
- `puts` (function, debug_prints, primitive): 3 call sites in 3 files -- `lib/swagger_yard/open_api_generator.rb`
- `revertFunc` (function, debug_prints, primitive): 3 call sites in 1 files -- `ui/features/calendar/jquery/index.js`
- `setAdaState` (function, debug_prints, primitive): 3 call sites in 1 files -- `ui/shared/help-dialog/react/AdaChatbot.tsx`
*(+32 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 468415 call pairs -- scoped 14.9%, unique 1.1%, ambiguous 33.9%, external 50.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| ruby | 272441 | 10.4% | 1.8% | 45.1% | 42.7% |
| javascript | 97877 | 20.0% | 0.0% | 21.7% | 58.3% |
| typescript | 97342 | 22.4% | 0.0% | 15.1% | 62.5% |
| shell | 455 | 34.5% | 10.8% | 1.5% | 53.2% |
| groovy | 141 | 0.7% | 0.0% | 0.0% | 99.3% |
| html | 141 | 2.1% | 0.0% | 0.0% | 97.9% |
| lua | 18 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 11546 source files by call graph, 0 headers by include count, 8420 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/canvas-rce/src/rce/plugins/tinymce-a11y-checker/utils/describe.js` | 3335 | 18 | 0 |
| `app/graphql/dynamo_query.rb` | 2364 (+167 possible) | 3115 | 4214 |
| `spec/spec_helper.rb` | 794 (+796 possible) | 942 | 1933 |
| `gems/bookmarked_collection/lib/bookmarked_collection.rb` | 776 (+11 possible) | 964 | 1077 |
| `lib/data_fixup/bulk_column_updater.rb` | 722 (+10 possible) | 150 | 202 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @canvas/i18n | 2813 | 2878 | 0 |
| @testing-library/react | 2320 | 2320 | 0 |
| @instructure/ui-view | 1158 | 1158 | 0 |
| @instructure/ui-text | 1029 | 1029 | 0 |
| @instructure/ui-flex | 1012 | 1012 | 0 |
| @instructure/ui-buttons | 972 | 972 | 0 |
| prop-types | 892 | 892 | 0 |
| @instructure/ui-icons | 774 | 775 | 0 |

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
