# ARCHITECTURAL_BRIEF: discourse
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/discourse/discourse` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 18931 analyzed artifact(s), 1419418 LOC.
- **Load-bearing artifact:** `lib/discourse.rb` -- 1080 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `frontend/discourse/app/lib/plugin-api.gjs` -- pulls in 93 dependencies, the widest assembly point in the scan.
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
| Total Artifacts | 21317 |
| Analyzed Artifacts (Scanned) | 18931 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 2386 |
| Total LOC | 1419418 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 88.8% |
| Dominant Lang | RUBY |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6975 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1136 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 5.0829 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1329 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUBY | 9017 | 763221 | 47.6% |
| JAVASCRIPT | 5206 | 473006 | 27.5% |
| YAML | 3400 | 99038 | 18.0% |
| CSS | 612 | 61981 | 3.2% |
| HTML | 322 | 8344 | 1.7% |
| JSON | 154 | 12527 | 0.8% |
| PLAINTEXT | 76 | 6 | 0.4% |
| MARKDOWN | 66 | 0 | 0.3% |
| SHELL | 26 | 301 | 0.1% |
| XML | 17 | 1 | 0.1% |
| CSV | 14 | 58 | 0.1% |
| POSTGRESQL | 10 | 173 | 0.1% |
| SQLITE | 9 | 483 | 0.0% |
| TYPESCRIPT | 2 | 279 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 1 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 18920 |
| unknown | unknown | 5 |
| utf-8 | bom | 3 |
| cp1252 | cp1252-fallback | 1 |
| utf-16-be | bom | 1 |
| utf-16-le | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 31%, Declarative / Non-Code 23%, Interface Declarations Files 14%, Callbacks & Closures Files 6%, Parameter Forwarders Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 18785 | 99.2% |
| Unknown | 5 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 136 | 0.7% |
| Static: Minified & Vendor Opaque Mass | 5 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 2386*

**Composition by Extension & Reason:**
- `.yml`: 204x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 17x Zero-Density Threshold (LOC: 60, Signals: 0), 15x Zero-Density Threshold (LOC: 476, Signals: 0)
- `.rb`: 274x Excluded (ignored directory: vendor), 14x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 5x Excluded (Machine-Generated Source Code Signature: 45 LOC)
- `.png`: 244x Excluded (Explicitly Denied Extension: '.png'), 68x Excluded (Explicitly Denied Extension: '.PNG')
- `.eml`: 131x Excluded (Unsupported Extension: '.eml')
- `.md`: 103x Excluded (ignored directory: docs), 14x Excluded (ignored directory: vendor), 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yaml`: 92x Excluded (ignored directory: vendor), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Zero-Density Threshold (LOC: 80, Signals: 0)
- `.response`: 90x Excluded (Unsupported Extension: '.response')
- `no_extension`: 46x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 11x Excluded (ignored directory: vendor), 3x Unsupported Format (.undeterminable)
- `.js`: 25x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Machine-Generated Source Code Signature: 5 LOC), 1x Excluded (ignored directory: legal)
- `.jpg`: 38x Excluded (Explicitly Denied Extension: '.jpg')
- `.mustache`: 37x Excluded (Unsupported Extension: '.mustache')
- `.scss`: 29x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (ignored directory: vendor), 1x Excluded (Saturation: Line 13 exceeds 500 chars)
- `.gjs`: 15x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 3 exceeds 500 chars), 1x Excluded (Machine-Generated Source Code Signature: 314 LOC)
- `.json`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: .vscode), 1x Excluded (Static Asset Blob without Intent: 1002 LOC)
- `.gif`: 11x Excluded (Explicitly Denied Extension: '.gif')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 10.7 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 100.0 | 23.3 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 19.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.0 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 4.3 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 8.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 21.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 99.1 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.2 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 87.2 | 4.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 50.8 | 81.8 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 375 | 225 | 0 | `frontend/discourse/tests/unit/lib/array-tools-test.js` |
| cleanup | 890 | 487 | 0 | `frontend/discourse/app/services/composer.js` |
| guards | 15379 | 4042 | 2 | `frontend/discourse/app/services/composer.js` |
| danger | 8923 | 3100 | 1 | `spec/lib/topics_filter_spec.rb` |
| concurrency | 18537 | 2092 | 1 | `frontend/discourse/tests/acceptance/composer-test.js` |
| connectivity | 23324 | 5842 | 2 | `config/routes.rb` |
| io | 2517 | 598 | 0 | `spec/fixtures/onebox/meetup.response.html` |
| crypto | 1 | 1 | 0 | `frontend/discourse/ember-cli-build.js` |
| ipc | 188 | 98 | 0 | `spec/support/helpers.rb` |
| time | 3288 | 1006 | 0 | `script/bulk_import/generic_bulk.rb` |
| serialization | 989 | 429 | 0 | `spec/models/web_hook_spec.rb` |
| regex | 6947 | 1303 | 0 | `script/bulk_import/base.rb` |
| events | 1474 | 616 | 0 | `frontend/discourse/tests/acceptance/composer-uploads-uppy-test.js` |
| tests | 141513 | 3689 | 16 | `spec/requests/users_controller_spec.rb` |
| docs | 8604 | 1620 | 0 | `config/locales/names.yml` |
| debt | 4481 | 923 | 0 | `script/bulk_import/generic_bulk.rb` |
| mutation | 216054 | 10632 | 28 | `spec/lib/search_spec.rb` |
| dead_code | 17094 | 6471 | 2 | `app/services/staff_action_logger.rb` |
| credential | 2231 | 203 | 0 | `script/import_scripts/socialcast/test/test_data.rb` |
| threat | 983 | 127 | 0 | `plugins/chat/config/locales/client.fa_IR.yml` |
| ml_ai | 56 | 27 | 0 | `app/models/user_auth_token.rb` |
| ui | 14677 | 2896 | 2 | `app/controllers/users_controller.rb` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `spec/fixtures/onebox/meetup.response.html` (Hits: 567)
- `spec/lib/compression/engine_spec.rb` (Hits: 31)
- `plugins/discourse-ai/spec/requests/admin/ai_agents_controller_spec.rb` (Hits: 28)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **discourse.rb** (`lib/discourse.rb`) — 1080 inbound connections
2. **qunit-helpers.js** (`frontend/discourse/tests/helpers/qunit-helpers.js`) — 378 inbound connections
3. **d-button.gjs** (`frontend/discourse/app/components/d-button.gjs`) — 371 inbound connections
4. **base.rb** (`app/jobs/base.rb`) — 368 inbound connections
5. **component-test.js** (`frontend/discourse/tests/helpers/component-test.js`) — 366 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **plugin-api.gjs** (`frontend/discourse/app/lib/plugin-api.gjs`) — 93 outbound dependencies
2. **qunit-helpers.js** (`frontend/discourse/tests/helpers/qunit-helpers.js`) — 84 outbound dependencies
3. **_index.scss** (`app/assets/stylesheets/common/components/_index.scss`) — 79 outbound dependencies
4. **index.scss** (`plugins/chat/assets/stylesheets/common/index.scss`) — 78 outbound dependencies
5. **_index.scss** (`app/assets/stylesheets/common/base/_index.scss`) — 76 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `handle` **(Many-Argument Workhorses)** (@ `plugins/discourse-ai/lib/automation/llm_triage.rb`) -> Impact: **260.4** | LOC: 259
- `reply_to` **(Many-Argument Workhorses)** (@ `plugins/discourse-ai/lib/ai_bot/playground.rb`) -> Impact: **258.0** | LOC: 280
- `copy_model` **(Many-Argument Workhorses)** (@ `script/bulk_import/discourse_merger.rb`) -> Impact: **202.9** | LOC: 196
- `perform_completion!` **(Many-Argument Workhorses)** (@ `plugins/discourse-ai/lib/completions/endpoints/base.rb`) -> Impact: **201.1** | LOC: 308
- `message_for_email` **(Many-Argument Workhorses)** (@ `app/jobs/regular/user_email.rb`) -> Impact: **181.4** | LOC: 149
- `validateArgValue` **(Many-Argument Workhorses)** (@ `frontend/discourse/app/lib/blocks/-internals/validation/args.js`) -> Impact: **161.6** | LOC: 280
  * *Intent:* /** * Validates a single argument value against its schema definition. * */
- `attach_discourse` **(Many-Argument Workhorses)** (@ `plugins/discourse-ai/lib/agents/tool_runner.rb`) -> Impact: **150.0** | LOC: 540
- `list_for` **(Many-Argument Workhorses)** (@ `app/models/reviewable.rb`) -> Impact: **148.9** | LOC: 136
- `all_settings` **(Many-Argument Workhorses)** (@ `lib/site_setting_extension.rb`) -> Impact: **144.8** | LOC: 176
- `reply` **(Many-Argument Workhorses)** (@ `plugins/discourse-ai/lib/agents/bot.rb`) -> Impact: **130.5** | LOC: 195

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `lib` | 235 | 26210.44 | 42.14% | 30.86% |
| `app/models` | 278 | 20659.22 | 24.73% | 49.37% |
| `script/import_scripts` | 63 | 16056.42 | 59.06% | 23.2% |
| `frontend/discourse/app/lib` | 200 | 13872.26 | 34.02% | 51.07% |
| `frontend/discourse/app/components` | 351 | 12978.98 | 19.03% | 12.25% |
| `frontend/discourse/tests/acceptance` | 205 | 12287.12 | 4.91% | 0.0% |
| `app/controllers` | 85 | 11871.02 | 47.12% | 46.82% |
| `spec/requests` | 88 | 9265.34 | 1.45% | 0.0% |
| `frontend/discourse/tests/integration/components` | 123 | 9013.1 | 13.37% | 0.0% |
| `frontend/discourse/app/models` | 56 | 7091.12 | 36.17% | 50.23% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `app/services/base_bookmarkable.rb` -> **100.0%** Exposure
- `app/services/registered_bookmarkable.rb` -> **100.0%** Exposure
- `lib/auth/current_user_provider.rb` -> **100.0%** Exposure
- `lib/service/base/steps_helpers.rb` -> **100.0%** Exposure
- `migrations/lib/importer/name_finder/category_name_finder.rb` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `config/unicorn_launcher` -> **100.0%** Exposure
- `.skills/discourse-upcoming-changes/scripts/optimize_upcoming_change_image.rb` -> **100.0%** Exposure
- `app/controllers/admin/config/about_controller.rb` -> **100.0%** Exposure
- `app/controllers/admin/config/color_palettes_controller.rb` -> **100.0%** Exposure
- `app/controllers/admin/config/customize_controller.rb` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `app/services/staff_action_logger.rb` -> **93** Orphaned Functions | **0** Duplicates
- `frontend/discourse/app/lib/plugin-api.gjs` -> **85** Orphaned Functions | **0** Duplicates
- `spec/system/page_objects/pages/topic.rb` -> **68** Orphaned Functions | **0** Duplicates
- `app/models/topic.rb` -> **66** Orphaned Functions | **0** Duplicates
- `spec/system/page_objects/pages/admin_customize_themes.rb` -> **54** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `plugins/discourse-hcaptcha/spec/lib/discourse_h_captcha/create_users_controller_patch_spec.rb` -> **100.0%** Exposure
- `script/import_scripts/socialcast/test/test_data.rb` -> **100.0%** Exposure
- `spec/requests/finish_installation_controller_spec.rb` -> **100.0%** Exposure
- `spec/system/discourse_connect_provider_spec.rb` -> **100.0%** Exposure
- `spec/system/login_spec.rb` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `189` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `29010` packages imported that bypass the dependency whitelist.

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frontend/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frontend/custom-proxy/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frontend/discourse/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frontend/pretty-text/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `script/bulk_import/generic_bulk.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.95)
- **Top Global Matches:** file_cluster_4: 7.95, file_cluster_15: 8.444, file_cluster_16: 9.484
- **Magnitude:** 1771.76 | **LOC:** 3533 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.025; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.3%), Complexity Load (formerly Cognitive Load) (60.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (23.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `raw_with_placeholders_interpolated` **(Many-Argument Workhorses)** (Impact: 65.8)
  * `poll_bbcode` **(Compute Cores)** (Impact: 25.8)
  * `import_post_events` **(I/O & Config Routines)** (Impact: 20.6)
  * `import_permalinks` **(I/O & Config Routines)** (Impact: 18.4)
  * `import_bookmarks` **(I/O & Config Routines)** (Impact: 15.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 277 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 21
* *State Mutation (weighted view):* 1022
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 297`, Structural Keywords (return/def/void/export) `structural_boundaries: 168`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 97`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 24`, State Mutation `state_mutation: 468`, TODO / Stub Markers `planned_debt: 11`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` base, json, sqlite3
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `script/bulk_import/base.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.751)
- **Top Global Matches:** file_cluster_15: 6.751, file_cluster_4: 8.024, file_cluster_10: 8.694
- **Magnitude:** 1492.84 | **LOC:** 2384 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **6**; blast radius 0.056; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (74.7%), Guard Balance (formerly Safety Score) (68.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_user` **(Compute Cores)** (Impact: 39.8)
  * `process_category` **(Compute Cores)** (Impact: 35.3)
  * `process_group` **(Compute Cores)** (Impact: 29.0)
  * `pre_cook` **(Compute Cores)** (Impact: 27.2)
    * *Intent:* # TODO Check if this is still up-to-date # Convert YouTube URLs to lazyYT DOMs before being transfor...
  * `process_chat_channel` **(Compute Cores)** (Impact: 25.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 111 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 539
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 113`, Structural Keywords (return/def/void/export) `structural_boundaries: 204`, Calls & Signatures With Arguments `args: 158`, Function Declarations `func_start: 171`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 30`, State Mutation `state_mutation: 317`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 138`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.056
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.000307
  * `Imports (Out-Degree: 9):` environment, uploader, htmlentities, pg, redcarpet, ruby-bbcode-to-md
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `app/controllers/users_controller.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.953)
- **Top Global Matches:** file_cluster_4: 6.953, file_cluster_15: 10.869, file_cluster_11: 11.497
- **Magnitude:** 1477.36 | **LOC:** 2318 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.025; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.1%), Guard Balance (formerly Safety Score) (68.3%)
- **Documentation Coverage:** 97.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create` **(I/O & Config Routines)** (Impact: 50.6)
  * `search_users` **(I/O & Config Routines)** (Impact: 28.1)
    * *Intent:* # the search can specify the parameter term or usernames, term will perform the classic user search ...
  * `password_reset_update` **(I/O & Config Routines)** (Impact: 26.4)
  * `show` **(Defensive Guards)** (Impact: 21.7)
  * `user_menu_messages` **(I/O & Config Routines)** (Impact: 21.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 248 instances
* *State Mutation (weighted view):* 807
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 307`, Structural Keywords (return/def/void/export) `structural_boundaries: 178`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 311`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 54`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 45):` rotp
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `app/models/topic.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.734)
- **Top Global Matches:** file_cluster_15: 6.734, file_cluster_11: 7.931, file_cluster_16: 8.718
- **Magnitude:** 1355.46 | **LOC:** 2339 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 37.5%
- **Blast Radius:** changing it is visible to **55** in-repo importer(s); it depends on **7**; blast radius 0.954; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (95.3%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (64.0%)
- **Documentation Coverage:** 92.7419% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_or_create_timer` **(Many-Argument Workhorses)** (Impact: 86.6)
    * *Intent:* # Valid arguments for the time: # * An integer, which is the number of hours from now to update the ...
  * `changed_to_category` **(Many-Argument Workhorses)** (Impact: 38.1)
  * `similar_to` **(Many-Argument Workhorses)** (Impact: 36.4)
  * `for_digest` **(Many-Argument Workhorses)** (Impact: 32.8)
    * *Intent:* # Returns hot topics since a date for display in email digest.
  * `invite` **(Many-Argument Workhorses)** (Impact: 27.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 164 instances
* *State Mutation (weighted view):* 552
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 234`, Structural Keywords (return/def/void/export) `structural_boundaries: 194`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 124`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 224`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 66`
* *Architecture:* File & Network I/O `io: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.954
  * `Betweenness (structural):` 0.000512 | `Closeness (structural):` 0.050085
  * `Imports (Out-Degree: 54):` Forwardable, HasCustomFields, LimitedEdit, Localizable, RateLimiter::OnCreateRecord, Searchable, Trashable
  * `Imported By (In-Degree: 55):` (Excluded from Brief to save tokens)

### `lib/email/receiver.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.219)
- **Top Global Matches:** file_cluster_4: 6.219, file_cluster_15: 9.646, file_cluster_12: 10.562
- **Magnitude:** 1337.54 | **LOC:** 1683 | **CtrlFlow:** 27.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **1**; blast radius 0.235; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.0%), Guard Balance (formerly Safety Score) (68.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_destination` **(Many-Argument Workhorses)** (Impact: 49.7)
  * `add_attachments` **(Many-Argument Workhorses)** (Impact: 48.2)
  * `process_internal` **(I/O & Config Routines)** (Impact: 44.5)
  * `select_body` **(I/O & Config Routines)** (Impact: 37.5)
  * `parse_from_field` **(Defensive Guards)** (Impact: 33.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 158 instances
* *State Mutation (weighted view):* 556
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 224`, Structural Keywords (return/def/void/export) `structural_boundaries: 196`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 240`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 11`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.235
  * `Betweenness (structural):` 0.000125 | `Closeness (structural):` 0.027294
  * `Imports (Out-Degree: 32):` digest
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `lib/search.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.608)
- **Top Global Matches:** file_cluster_4: 6.608, file_cluster_15: 10.168, file_cluster_10: 10.89
- **Magnitude:** 1203.32 | **LOC:** 1682 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **26** in-repo importer(s); it depends on **1**; blast radius 1.533; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.6%)
- **Documentation Coverage:** 97.4026% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `posts_query` **(Many-Argument Workhorses)** (Impact: 74.0)
  * `apply_order` **(Many-Argument Workhorses)** (Impact: 66.1)
  * `process_advanced_search!` **(Compute Cores)** (Impact: 43.7)
  * `execute` **(Compute Cores)** (Impact: 32.1)
    * *Intent:* # Query a term
  * `sort_by_relevance` **(Many-Argument Workhorses)** (Impact: 30.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 180 instances
* *State Mutation (weighted view):* 588
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 261`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 228`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.533
  * `Betweenness (structural):` 0.000498 | `Closeness (structural):` 0.05943
  * `Imports (Out-Degree: 10):` cppjieba_rb
  * `Imported By (In-Degree: 26):` (Excluded from Brief to save tokens)

### `script/import_scripts/vbulletin3.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.571)
- **Top Global Matches:** file_cluster_4: 7.571, file_cluster_6: 9.641, file_cluster_15: 13.572
- **Magnitude:** 1195.5 | **LOC:** 1699 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.025; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (75.0%), Complexity Load (formerly Cognitive Load) (64.5%), Debt Markers (formerly Tech Debt) (11.8%)
- **Documentation Coverage:** 97.2973% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `preprocess_post_raw` **(Compute Cores)** (Impact: 64.0)
  * `apply_special_category_permissions` **(Many-Argument Workhorses)** (Impact: 34.9)
  * `apply_category_permissions` **(Many-Argument Workhorses)** (Impact: 34.3)
  * `import_attachments` **(I/O & Config Routines)** (Impact: 24.0)
  * `import_profile_picture` **(Many-Argument Workhorses)** (Impact: 18.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 204 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 6
* *State Mutation (weighted view):* 763
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 166`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 355`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 9`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` base, htmlentities, mysql2, php_serialize
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `spec/requests/users_controller_spec.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.096)
- **Top Global Matches:** file_cluster_10: 7.096, file_cluster_11: 8.153, file_cluster_2: 8.856
- **Magnitude:** 1194.14 | **LOC:** 8138 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 40.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.025; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (46.8%), Guard Balance (formerly Safety Score) (38.4%), Credential Material (formerly Secrets Risk) (26.1%), Connectivity (formerly Api Exposure) (14.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_and_like_post` **(Parameter Forwarders)** (Impact: 2.0)
  * `revoke` **(Parameter Forwarders)** (Impact: 1.9)
  * `honeypot_magic` **(Parameter Forwarders)** (Impact: 1.8)
  * `post_user` **(Parameter Forwarders)** (Impact: 1.6)
  * `description_for_user` **(Parameter Forwarders)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 82`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 21`, State Mutation `state_mutation: 433`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 558`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 2161`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 37):` ApplicationHelper, rotp
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `app/models/user.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.223)
- **Top Global Matches:** file_cluster_15: 6.223, file_cluster_11: 6.424, file_cluster_10: 7.405
- **Magnitude:** 1184.32 | **LOC:** 2360 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 20.0%
- **Blast Radius:** changing it is visible to **128** in-repo importer(s); it depends on **6**; blast radius 2.672; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (72.6%), Guard Balance (formerly Safety Score) (58.2%)
- **Documentation Coverage:** 95.9538% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update_posts_read!` **(Defensive Guards)** (Impact: 14.9)
  * `update_ip_address!` **(Many-Argument Workhorses)** (Impact: 11.8)
  * `username_available?` **(Compute Cores)** (Impact: 10.8)
  * `user_fields` **(Compute Cores)** (Impact: 9.5)
  * `set_default_sidebar_section_links` **(Compute Cores)** (Impact: 9.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 98 instances
* *State Mutation (weighted view):* 366
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 177`, Structural Keywords (return/def/void/export) `structural_boundaries: 312`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 236`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 170`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 110`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.672
  * `Betweenness (structural):` 0.001071 | `Closeness (structural):` 0.052472
  * `Imports (Out-Degree: 51):` HasCustomFields, HasDeprecatedColumns, HasDestroyedWebHook, Roleable, Searchable, SecondFactorManager
  * `Imported By (In-Degree: 128):` (Excluded from Brief to save tokens)

### `frontend/discourse/app/controllers/topic.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.218)
- **Top Global Matches:** file_cluster_10: 8.218, file_cluster_13: 8.697, file_cluster_15: 9.045
- **Magnitude:** 1150.94 | **LOC:** 2067 | **CtrlFlow:** 13.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **46**; blast radius 0.1; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.5%), Mutation Surface (formerly State Flux) (96.3%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (72.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onMessage` **(Compute Cores)** (Impact: 46.0)
  * `deletePost` **(Defensive Guards)** (Impact: 32.2)
  * `replyToPost` **(Compute Cores)** (Impact: 28.7)
    * *Intent:* // Post related methods
  * `retryOnRateLimit` **(Many-Argument Workhorses)** (Impact: 26.4)
  * `editTopic` **(Compute Cores)** (Impact: 17.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 18 instances
* *Amplified Cascading Flux:* 60 instances
* *Async & Concurrency (weighted view):* 162
* *State Mutation (weighted view):* 248
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 164`, Structural Keywords (return/def/void/export) `structural_boundaries: 292`, Calls & Signatures With Arguments `args: 227`, Function Declarations `func_start: 161`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 128`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 93`, Async & Concurrency `concurrency: 72`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 71`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.1
  * `Betweenness (structural):` 5.8e-05 | `Closeness (structural):` 0.011955
  * `Imports (Out-Degree: 34):` object, controller, object, compat, computed, runloop, service, utils...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/topic_query.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.755)
- **Top Global Matches:** file_cluster_4: 6.755, file_cluster_15: 8.245, file_cluster_10: 9.707
- **Magnitude:** 1146.1 | **LOC:** 1401 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **1**; blast radius 0.24; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.4%)
- **Documentation Coverage:** 93.4426% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `default_results` **(Compute Cores)** (Impact: 87.0)
    * *Intent:* # Create results based on a bunch of default options
  * `list_suggested_for` **(Many-Argument Workhorses)** (Impact: 43.4)
    * *Intent:* # Return a list of suggested topics for a topic # The include_random param was added so plugins can ...
  * `remove_muted_categories` **(Many-Argument Workhorses)** (Impact: 37.0)
  * `create_list` **(Many-Argument Workhorses)** (Impact: 32.6)
  * `remove_muted_tags` **(Many-Argument Workhorses)** (Impact: 29.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 170 instances
* *State Mutation (weighted view):* 573
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 181`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 233`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.24
  * `Betweenness (structural):` 3.4e-05 | `Closeness (structural):` 0.038676
  * `Imports (Out-Degree: 16):` PrivateMessageLists
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `frontend/discourse/tests/integration/components/d-editor-test.gjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.138)
- **Top Global Matches:** file_cluster_10: 6.138, file_cluster_15: 8.226, file_cluster_13: 8.481
- **Magnitude:** 1136.08 | **LOC:** 1511 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 0.025; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (47.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `jumpEnd` **(Compute Cores)** (Impact: 3.3)
  * `testCase` **(Callbacks & Closures)** (Impact: 2.8)
  * `composerTestCase` **(Annotated & Test Methods)** (Impact: 2.4)
  * `indentSelection` **(Parameter Forwarders)** (Impact: 2.0)
  * `triggerEnter` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* // Smart list functionality relies on beforeinput, which QUnit does not send with // `typeIn` synthe...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 146 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 944
* *State Mutation (weighted view):* 144
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 185`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 136`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Async & Concurrency `concurrency: 214`, Imports & Includes `import: 15`
* *Defense:* Test Assertions `test: 223`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` runloop, test-helpers, discourse-i18n, d-editor, d-menus, toolbar, plugin-api, utilities...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `script/bulk_import/discourse_merger.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.09)
- **Top Global Matches:** file_cluster_15: 8.09, file_cluster_4: 8.717, file_cluster_10: 8.941
- **Magnitude:** 1076.98 | **LOC:** 1233 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.025; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.0%), Guard Balance (formerly Safety Score) (77.9%), Debt Markers (formerly Tech Debt) (57.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `copy_model` **(Many-Argument Workhorses)** (Impact: 202.9)
  * `copy_model_user_search_data` **(Many-Argument Workhorses)** (Impact: 53.1)
  * `process_topic` **(Compute Cores)** (Impact: 11.8)
  * `copy_uploads` **(I/O & Config Routines)** (Impact: 10.3)
  * `initialize` **(I/O & Config Routines)** (Impact: 9.9)
    * *Intent:* # DB_NAME: name of database being merged into the current local db # DB_HOST: hostname of database b...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 152 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 14
* *State Mutation (weighted view):* 534
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 162`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 15`, State Mutation `state_mutation: 230`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` base
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frontend/discourse/app/services/composer.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.87)
- **Top Global Matches:** file_cluster_4: 8.87, file_cluster_15: 9.055, file_cluster_13: 9.197
- **Magnitude:** 1066.96 | **LOC:** 1914 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 62.5%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **38**; blast radius 0.039; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.6%), Mutation Surface (formerly State Flux) (98.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.2%)
- **Documentation Coverage:** 97.6048% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `save` **(Many-Argument Workhorses)** (Impact: 83.4)
  * `open` **(Compute Cores)** (Impact: 45.5)
    * *Intent:* **/
  * `_setModel` **(Many-Argument Workhorses)** (Impact: 39.1)
    * *Intent:* // Given a potential instance and options, set the model for this composer.
  * `afterRefresh` **(Compute Cores)** (Impact: 30.7)
  * `ariaLabel` **(Defensive Guards)** (Impact: 14.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 21 instances
* *Amplified Cascading Flux:* 68 instances
* *Async & Concurrency (weighted view):* 150
* *State Mutation (weighted view):* 250
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 185`, Structural Keywords (return/def/void/export) `structural_boundaries: 231`, Calls & Signatures With Arguments `args: 134`, Function Declarations `func_start: 108`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 114`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 58`, Async & Concurrency `concurrency: 45`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 109`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.039
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.002492
  * `Imports (Out-Degree: 28):` object, object, computed, owner, runloop, service, utils, tracking...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `app/controllers/topics_controller.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.567)
- **Top Global Matches:** file_cluster_4: 7.567, file_cluster_15: 8.189, file_cluster_11: 8.933
- **Magnitude:** 1062.38 | **LOC:** 1590 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 28.6%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 0.04; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (78.9%), Complexity Load (formerly Cognitive Load) (70.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `show` **(I/O & Config Routines)** (Impact: 49.5)
  * `update` **(I/O & Config Routines)** (Impact: 42.9)
  * `reset_new` **(I/O & Config Routines)** (Impact: 30.1)
  * `status` **(I/O & Config Routines)** (Impact: 17.5)
  * `move_posts_to_destination` **(Compute Cores)** (Impact: 17.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 175 instances
* *State Mutation (weighted view):* 580
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 228`, Structural Keywords (return/def/void/export) `structural_boundaries: 138`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 230`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.04
  * `Betweenness (structural):` 0.000253 | `Closeness (structural):` 0.035768
  * `Imports (Out-Degree: 44):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `spec/requests/topics_controller_spec.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.716)
- **Top Global Matches:** file_cluster_10: 6.716, file_cluster_2: 8.81, file_cluster_15: 9.006
- **Magnitude:** 1025.92 | **LOC:** 7088 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 21.1%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (87.2%), Guard Balance (formerly Safety Score) (39.6%), Connectivity (formerly Api Exposure) (13.7%), Complexity Load (formerly Cognitive Load) (4.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fabricate_topic` **(Parameter Forwarders)** (Impact: 2.0)
  * `topic_user_post_timings_count` **(Callbacks & Closures)** (Impact: 1.9)
  * `invite_group` **(Parameter Forwarders)** (Impact: 1.9)
  * `extract_post_stream` **(Callbacks & Closures)** (Impact: 1.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *Api Near Db Sink:* 1 instances
* *State Mutation (weighted view):* 417
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 405`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 440`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 1687`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 24):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frontend/discourse/app/models/composer.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.068)
- **Top Global Matches:** file_cluster_4: 7.068, file_cluster_15: 11.397, file_cluster_6: 11.791
- **Magnitude:** 1000.72 | **LOC:** 1442 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **24**; blast radius 0.239; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.8%), Complexity Load (formerly Cognitive Load) (81.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 98.8235% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `open` **(Compute Cores)** (Impact: 76.4)
    * *Intent:* **/
  * `appendText` **(Many-Argument Workhorses)** (Impact: 48.5)
  * `createPost` **(Compute Cores)** (Impact: 39.3)
  * `replyLength` **(I/O & Config Routines)** (Impact: 29.2)
  * `cantSubmitPost` **(I/O & Config Routines)** (Impact: 20.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 108 instances
* *Async & Concurrency (weighted view):* 121
* *State Mutation (weighted view):* 346
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 177`, Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 130`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 28`, Async & Concurrency `concurrency: 26`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.239
  * `Betweenness (structural):` 2.1e-05 | `Closeness (structural):` 0.024387
  * `Imports (Out-Degree: 13):` object, object, compat, computed, runloop, service, template, utils...
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `lib/site_setting_extension.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.25)
- **Top Global Matches:** file_cluster_12: 7.25, file_cluster_4: 9.004, file_cluster_15: 10.034
- **Magnitude:** 935.8 | **LOC:** 1250 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **2**; blast radius 0.498; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.8%), Complexity Load (formerly Cognitive Load) (63.4%)
- **Documentation Coverage:** 80.2469% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `all_settings` **(Many-Argument Workhorses)** (Impact: 144.8)
  * `setup_methods` **(Compute Cores)** (Impact: 64.6)
  * `setting` **(Many-Argument Workhorses)** (Impact: 45.9)
  * `add_override!` **(Compute Cores)** (Impact: 17.5)
    * *Intent:* # # @param name [Symbol] the name of the setting # @param val [Any] the value to set # # @example # ...
  * `get` **(Compute Cores)** (Impact: 16.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 98 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 349
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 150`, Structural Keywords (return/def/void/export) `structural_boundaries: 126`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 84`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 153`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Async & Concurrency `concurrency: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 14`, Locks & Synchronization `sync_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.498
  * `Betweenness (structural):` 0.000121 | `Closeness (structural):` 0.046449
  * `Imports (Out-Degree: 18):` HasSanitizableFields, SiteSettings::DeprecatedSettings
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `config/routes.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.637)
- **Top Global Matches:** file_cluster_2: 6.637, file_cluster_11: 7.009, file_cluster_10: 7.37
- **Magnitude:** 919.54 | **LOC:** 1926 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 28.6%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **2**; blast radius 0.141; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Credential Material (formerly Secrets Risk) (99.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (54.6%), Guard Balance (formerly Safety Score) (50.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `patch` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 842`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.141
  * `Betweenness (structural):` 1e-05 | `Closeness (structural):` 0.00036
  * `Imports (Out-Degree: 8):` web, web
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `lib/discourse.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.735)
- **Top Global Matches:** file_cluster_15: 6.735, file_cluster_11: 7.222, file_cluster_10: 7.486
- **Magnitude:** 913.64 | **LOC:** 1344 | **CtrlFlow:** 19.9% | **Authorship Centralization:** 70.0%
- **Blast Radius:** changing it is visible to **1080** in-repo importer(s); it depends on **10**; blast radius 31.542; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (68.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (66.0%)
- **Documentation Coverage:** 86.6279% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_plugin_js_assets` **(Compute Cores)** (Impact: 29.6)
  * `deprecate` **(Many-Argument Workhorses)** (Impact: 28.3)
  * `execute_command` **(Many-Argument Workhorses)** (Impact: 25.5)
  * `handle_job_exception` **(Compute Cores)** (Impact: 21.2)
    * *Intent:* # Log an exception. # # If your code is in a scheduled job, it is recommended to use the # error_con...
  * `enable_readonly_mode` **(Compute Cores)** (Impact: 20.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 91 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Async & Concurrency (weighted view):* 25
* *State Mutation (weighted view):* 328
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 122`, Structural Keywords (return/def/void/export) `structural_boundaries: 186`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 110`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 146`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 62`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 31.542
  * `Betweenness (structural):` 0.003068 | `Closeness (structural):` 0.088205
  * `Imports (Out-Degree: 27):` actionview_precompiler, cache, local_store, s3_store, git_utils, open3, instance, socket...
  * `Imported By (In-Degree: 1080):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `plugins/discourse-ai/assets/javascripts/discourse/components/ai-llm-attachment-types.gjs` (JAVASCRIPT) | Magnitude: 9.4 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Decorators, Annotations & Attributes (decorators: 8), Imports & Includes (import: 7)
- `frontend/discourse/tests/integration/components/form-kit/layout/checkbox-group-test.gjs` (JAVASCRIPT) | Magnitude: 22.62 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Decorators, Annotations & Attributes (decorators: 14), Test Assertions (test: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7)
- `plugins/chat/assets/javascripts/discourse/components/chat/modal/toggle-channel-status.gjs` (JAVASCRIPT) | Magnitude: 18.34 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Decorators, Annotations & Attributes (decorators: 10), Imports & Includes (import: 9)
- `app/assets/stylesheets/common/base/topic-admin-menu.scss` (CSS) | Magnitude: 0.81 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Class / Struct Declarations (class_start: 7), Closures & Lambdas (closures: 7), Branches & Conditionals (branch: 3)
- `spec/models/topic_featured_users_spec.rb` (RUBY) | Magnitude: 7.12 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Test Assertions (test: 10), State Mutation (state_mutation: 5), Variable Declarations (core_var_decl: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `frontend/discourse/app/static/wizard/components/wizard-step.gjs` (JAVASCRIPT) | Magnitude: 44.14 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 13)
- `plugins/discourse-ai/lib/summarization/fold_content.rb` (RUBY) | Magnitude: 104.46 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 116), State Mutation (state_mutation: 30), Variable Declarations (core_var_decl: 20), snake_case Names (design_snake_case: 20)
- `script/import_scripts/higher_logic.rb` (RUBY) | Magnitude: 96.84 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 167), State Mutation (state_mutation: 28), Variable Declarations (core_var_decl: 27), snake_case Names (design_snake_case: 24)
- `plugins/chat/assets/javascripts/discourse/routes/chat/browse/index.js` (JAVASCRIPT) | Magnitude: 0.68 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `migrations/lib/database/migrator.rb` (RUBY) | Magnitude: 2.29 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), State Mutation (state_mutation: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Variable Declarations (core_var_decl: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `spec/lib/onebox/engine/html_spec.rb` (RUBY) | Magnitude: 8.88 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Test Assertions (test: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), State Mutation (state_mutation: 4)
- `app/models/base_timer.rb` (RUBY) | Magnitude: 29.16 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Function Declarations (func_start: 11), State Mutation (state_mutation: 6)
- `frontend/discourse/app/components/user-summary-topics-list.gjs` (JAVASCRIPT) | Magnitude: 2.82 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Decorators, Annotations & Attributes (decorators: 10), Branches & Conditionals (branch: 6)
- `migrations/spec/lib/database/schema/dsl/plugin_introspector_spec.rb` (RUBY) | Magnitude: 1.15 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 92), Test Assertions (test: 28), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 15)
- `app/assets/stylesheets/common/login/invite-signup.scss` (CSS) | Magnitude: 0.85 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 88), Class / Struct Declarations (class_start: 29), UI Components (ui_framework: 13), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `plugins/discourse-ai/app/models/ai_moderation_setting.rb` (RUBY) | Magnitude: 2.46 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Decorators, Annotations & Attributes (decorators: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Function Declarations (func_start: 2)
- `frontend/discourse/app/components/basic-topic-list.gjs` (JAVASCRIPT) | Magnitude: 40.78 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Decorators, Annotations & Attributes (decorators: 19), Branches & Conditionals (branch: 16)
- `frontend/discourse/admin/controllers/admin-reports/show.js` (JAVASCRIPT) | Magnitude: 21.5 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 8), State Mutation (state_mutation: 8), Variable Declarations (core_var_decl: 6)
- `frontend/discourse/admin/controllers/admin-user/badges.js` (JAVASCRIPT) | Magnitude: 58.74 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 99), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Calls & Signatures With Arguments (args: 16), Decorators, Annotations & Attributes (decorators: 15)
- `plugins/discourse-subscriptions/assets/javascripts/discourse/components/product-item.gjs` (JAVASCRIPT) | Magnitude: 17.22 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Branches & Conditionals (branch: 11), Decorators, Annotations & Attributes (decorators: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `spec/system/page_objects/pages/topic.rb` (RUBY) | Magnitude: 189.82 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 344), Structural Keywords (return/def/void/export) (structural_boundaries: 92), Function Declarations (func_start: 85), Unreferenced Definitions (unreferenced_by_name: 68)
- `frontend/discourse/app/lib/dag.js` (JAVASCRIPT) | Magnitude: 95.4 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 135), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Branches & Conditionals (branch: 17), Calls & Signatures With Arguments (args: 15)
- `lib/site_settings/dependency_graph.rb` (RUBY) | Magnitude: 35.04 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 14), State Mutation (state_mutation: 10), Function Declarations (func_start: 9)
- `frontend/discourse/app/components/pick-files-button.gjs` (JAVASCRIPT) | Magnitude: 57.0 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 113), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Variable Declarations (core_var_decl: 23), snake_case Names (design_snake_case: 16)
- `app/jobs/scheduled/grant_anniversary_badges.rb` (RUBY) | Magnitude: 14.72 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Variable Declarations (core_var_decl: 5), snake_case Names (design_snake_case: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `frontend/discourse/admin/components/emoji-value-list.gjs` (JAVASCRIPT) | Magnitude: 50.62 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 161), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Variable Declarations (core_var_decl: 27), snake_case Names (design_snake_case: 18)
- `frontend/discourse/app/controllers/preferences/interface.js` (JAVASCRIPT) | Magnitude: 306.22 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 554), Structural Keywords (return/def/void/export) (structural_boundaries: 97), Branches & Conditionals (branch: 84), Calls & Signatures With Arguments (args: 58)
- `plugins/discourse-ai/assets/javascripts/discourse/lib/smooth-streamer.gjs` (JAVASCRIPT) | Magnitude: 82.1 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), State Mutation (state_mutation: 17), Documentation Blocks (doc: 10), Calls & Signatures With Arguments (args: 9)
- `frontend/discourse/app/static/prosemirror/extensions/link-toolbar.js` (JAVASCRIPT) | Magnitude: 126.38 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 300), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Calls & Signatures With Arguments (args: 35), Function Declarations (func_start: 34)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `frontend/discourse/app/blocks/conditions/index.js` (JAVASCRIPT) | Magnitude: 20.64 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7), Branches & Conditionals (branch: 5)
- `plugins/discourse-topic-voting/lib/discourse_topic_voting/topic_votes_filter.rb` (RUBY) | Magnitude: 27.5 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), State Mutation (state_mutation: 6), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6)
- `app/assets/stylesheets/common/components/_index.scss` (CSS) | Magnitude: 0.83 | Delta: **0.156** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Imports & Includes (import: 79)
- `plugins/chat/assets/stylesheets/common/index.scss` (CSS) | Magnitude: 0.83 | Delta: **0.156** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Imports & Includes (import: 78)
- `app/assets/stylesheets/common/base/_index.scss` (CSS) | Magnitude: 0.83 | Delta: **0.158** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Imports & Includes (import: 76)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `plugins/chat/app/jobs/scheduled/chat/auto_join_users.rb` (RUBY) | Magnitude: 4.74 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Class / Struct Declarations (class_start: 3), Branches & Conditionals (branch: 1)
- `app/assets/stylesheets/common/base/dialog.scss` (CSS) | Magnitude: 0.4 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Class / Struct Declarations (class_start: 14), UI Components (ui_framework: 6), Branches & Conditionals (branch: 3)
- `app/models/upcoming_change_event.rb` (RUBY) | Magnitude: 15.34 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Decorators, Annotations & Attributes (decorators: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Class / Struct Declarations (class_start: 1)
- `frontend/discourse/tests/acceptance/sidebar-user-tags-section-test.js` (JAVASCRIPT) | Magnitude: 84.74 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 725), Test Assertions (test: 72), Async & Concurrency (concurrency: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 44)
- `app/views/dev_mode/index.html.erb` (HTML) | Magnitude: 15.28 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Server Response Boundaries (ssr_boundaries: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `lib/upload_creator.rb` (RUBY) | Magnitude: 435.92 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 523), Branches & Conditionals (branch: 96), State Mutation (state_mutation: 84), Variable Declarations (core_var_decl: 75)
- `script/bulk_import/vanilla.rb` (RUBY) | Magnitude: 426.74 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 575), State Mutation (state_mutation: 113), Variable Declarations (core_var_decl: 104), snake_case Names (design_snake_case: 91)
- `plugins/discourse-ai/lib/ai_bot/stream_reply_custom_tools_session.rb` (RUBY) | Magnitude: 384.04 | Delta: **0.149** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 460), State Mutation (state_mutation: 119), Variable Declarations (core_var_decl: 57), snake_case Names (design_snake_case: 52)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `plugins/discourse-ai/lib/completions/prompt_messages_builder.rb` (RUBY) | Magnitude: 790.42 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 444), State Mutation (state_mutation: 170), Branches & Conditionals (branch: 113), Variable Declarations (core_var_decl: 77)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `frontend/discourse/admin/components/schema-setting/types/upload.gjs` (JAVASCRIPT) | Magnitude: 6.5 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Decorators, Annotations & Attributes (decorators: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Imports & Includes (import: 6)
- `app/serializers/sidebar_tag_serializer.rb` (RUBY) | Magnitude: 17.34 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Function Declarations (func_start: 4), Short-Circuit Boolean Operators (short_circuit: 3)
- `frontend/discourse/app/components/color-picker-choice.js` (JAVASCRIPT) | Magnitude: 8.5 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Decorators, Annotations & Attributes (decorators: 6), Imports & Includes (import: 5)
- `spec/lib/service_spec.rb` (RUBY) | Magnitude: 26.9 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 153), Test Assertions (test: 50), Closures & Lambdas (closures: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 14)
- `frontend/discourse/app/components/copy-button.gjs` (JAVASCRIPT) | Magnitude: 34.68 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 12), State Mutation (state_mutation: 9), Decorators, Annotations & Attributes (decorators: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `plugins/discourse-narrative-bot/app/controllers/discourse_narrative_bot/certificates_controller.rb` (RUBY) | Magnitude: 25.42 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Branches & Conditionals (branch: 6), State Mutation (state_mutation: 5), Variable Declarations (core_var_decl: 5)
- `frontend/discourse-markdown-it/src/features/table.js` (JAVASCRIPT) | Magnitude: 32.46 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 5), Function Declarations (func_start: 4)
- `plugins/discourse-ai/app/controllers/discourse_ai/admin/ai_spam_controller.rb` (RUBY) | Magnitude: 153.8 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 158), State Mutation (state_mutation: 35), Variable Declarations (core_var_decl: 26), snake_case Names (design_snake_case: 26)
- `plugins/discourse-calendar/db/migrate/20201111005205_move_data_to_event_dates.rb` (RUBY) | Magnitude: 3.42 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 118), Variable Declarations (core_var_decl: 20), snake_case Names (design_snake_case: 19), State Mutation (state_mutation: 17)
- `lib/theme_screenshots_handler.rb` (RUBY) | Magnitude: 37.2 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Variable Declarations (core_var_decl: 12), State Mutation (state_mutation: 9), snake_case Names (design_snake_case: 8)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `frontend/discourse/admin/controllers/edit-category/tabs.js` -> Churn: **87.24%** | Cog Load: 57.0445% | Debt: 83.6475%
- `app/controllers/topics_controller.rb` -> Churn: **78.86%** | Cog Load: 70.6386% | Debt: 25.9032%
- `app/controllers/categories_controller.rb` -> Churn: **74.69%** | Cog Load: 67.6488% | Debt: 17.565%
- `frontend/discourse/app/lib/plugin-api.gjs` -> Churn: **74.69%** | Cog Load: 6.7077% | Debt: 99.9986%
- `frontend/discourse/app/models/category.js` -> Churn: **74.69%** | Cog Load: 58.7152% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `lib/email/receiver.rb` -> **Loïc Guitaut** (100.0% isolated ownership) | Magnitude: 1337.54
- `lib/search.rb` -> **Alan Guo Xiang Tan** (100.0% isolated ownership) | Magnitude: 1203.32
- `script/import_scripts/vbulletin3.rb` -> **Loïc Guitaut** (100.0% isolated ownership) | Magnitude: 1195.5
- `frontend/discourse/tests/integration/components/d-editor-test.gjs` -> **Renato Atilio** (100.0% isolated ownership) | Magnitude: 1136.08
- `script/bulk_import/discourse_merger.rb` -> **Alan Guo Xiang Tan** (100.0% isolated ownership) | Magnitude: 1076.98

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `lib/discourse.rb` -> **Severity: 0.307** (Bridge: 0.0031 * Flux: 99.9972%)
- `lib/plugin/instance.rb` -> **Severity: 0.171** (Bridge: 0.0017 * Flux: 99.9704%)
- `app/models/user.rb` -> **Severity: 0.107** (Bridge: 0.0011 * Flux: 99.638%)
- `lib/oneboxer.rb` -> **Severity: 0.079** (Bridge: 0.0008 * Flux: 99.9999%)
- `frontend/discourse/tests/helpers/qunit-helpers.js` -> **Severity: 0.076** (Bridge: 0.0008 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `lib/discourse.rb` -> **Severity: 5.717** (Embedded: 0.0882 * Error Risk: 64.8167%)
- `lib/pretty_text.rb` -> **Severity: 4.569** (Embedded: 0.0624 * Error Risk: 73.25%)
- `app/models/global_setting.rb` -> **Severity: 4.55** (Embedded: 0.0613 * Error Risk: 74.2757%)
- `app/jobs/base.rb` -> **Severity: 4.265** (Embedded: 0.061 * Error Risk: 69.8692%)
- `lib/js_locale_helper.rb` -> **Severity: 4.157** (Embedded: 0.059 * Error Risk: 70.4927%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `lib/discourse.rb` -> **Severity: 2732.417** (Blast Radius: 31.542 * Doc Risk: 86.6279%)
- `frontend/discourse/app/lib/environment.js` -> **Severity: 967.6** (Blast Radius: 14.514 * Doc Risk: 66.6667%)
- `frontend/discourse/app/lib/source-identifier.js` -> **Severity: 758.3** (Blast Radius: 7.583 * Doc Risk: 100.0%)
- `frontend/discourse/app/lib/get-url.js` -> **Severity: 678.2** (Blast Radius: 6.782 * Doc Risk: 100.0%)
- `frontend/discourse/tests/helpers/qunit-helpers.js` -> **Severity: 585.9** (Blast Radius: 5.859 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 3144 literal sites + 69 sites through wrappers = 3213
- **`panics_and_aborts`:** 3627 literal sites + 68 sites through wrappers = 3695

- `print_warning` (function, debug_prints, primitive): 18 call sites in 1 files -- `script/import_scripts/mylittleforum.rb`
- `puts_current` (function, debug_prints, primitive): 15 call sites in 1 files -- `script/local_minio_s3.rb`
- `raise_error` (function, panics_and_aborts, primitive): 11 call sites in 1 files -- `app/services/theme_settings_migrations_runner.rb`
- `log_error` (function, debug_prints, primitive): 7 call sites in 1 files -- `script/import_scripts/phpbb3/importer.rb`
- `validate_error` (function, panics_and_aborts, primitive): 7 call sites in 1 files -- `lib/site_settings/validations.rb`
- `exit_with_error` (function, debug_prints, primitive): 6 call sites in 1 files -- `script/import_scripts/google_groups.rb`
- `raise_error` (function, panics_and_aborts, primitive): 6 call sites in 1 files -- `plugins/discourse-post-voting/app/controllers/post_voting/votes_controller.rb`
- `raise_error` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `plugins/discourse-assign/lib/random_assign_utils.rb`
- `load_json` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `lib/onebox/engine/github_pull_request_onebox.rb`
- `notImplemented` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `frontend/discourse/app/lib/sidebar/base-custom-sidebar-panel.js`
- `print_warning` (function, debug_prints, primitive): 4 call sites in 1 files -- `script/import_scripts/ipboard.rb`
- `agent_bundle` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `plugins/discourse-ai/evals/lib/runners/inference.rb`
*(+30 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 264688 call pairs -- scoped 14.3%, unique 2.0%, ambiguous 38.8%, external 44.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| ruby | 208453 | 11.7% | 2.6% | 41.2% | 44.5% |
| javascript | 56067 | 23.8% | 0.0% | 30.1% | 46.1% |
| shell | 75 | 12.0% | 0.0% | 0.0% | 88.0% |
| typescript | 66 | 22.7% | 0.0% | 25.8% | 51.5% |
| html | 22 | 4.5% | 0.0% | 0.0% | 95.5% |
| postgresql | 5 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 9836 source files by call graph, 0 headers by include count, 9095 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `plugins/discourse-rss-polling/app/services/discourse_rss_polling/feed_setting_finder.rb` | 1163 (+3 possible) | 1779 | 1151 |
| `spec/system/page_objects/components/tooltips.rb` | 1043 (+25 possible) | 2010 | 1985 |
| `app/controllers/groups_controller.rb` | 850 (+2 possible) | 1142 | 2209 |
| `script/import_scripts/phpbb3/support/bbcode/xml_to_markdown.rb` | 667 (+5 possible) | 1021 | 723 |
| `lib/scheduler/defer.rb` | 578 (+15 possible) | 420 | 928 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @ember/service | 492 | 492 | 0 |
| @ember/object | 463 | 571 | 0 |
| @ember/test-helpers | 317 | 317 | 0 |
| @ember/controller | 213 | 213 | 0 |
| @glimmer/tracking | 203 | 203 | 0 |
| ember-qunit | 165 | 165 | 0 |
| @ember/owner | 163 | 163 | 0 |
| @ember/runloop | 108 | 108 | 0 |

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
