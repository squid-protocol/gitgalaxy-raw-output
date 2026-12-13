# ARCHITECTURAL_BRIEF: AppFlowy
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/AppFlowy-IO/AppFlowy` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 3385 analyzed artifact(s), 329491 LOC.
- **Load-bearing artifact:** `frontend/rust-lib/flowy-error/src/lib.rs` -- 153 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `frontend/rust-lib/flowy-folder/src/manager.rs` -- pulls in 113 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `frontend/rust-lib/flowy-sqlite/.env` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 4597 |
| Analyzed Artifacts (Scanned) | 3385 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1212 |
| Total LOC | 329491 |
| Volatility Index | 0.002 |
| % Scanned of codebase = | 73.6% |
| Dominant Lang | DART |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7174 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0533 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 12.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.8946 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 246 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| DART | 1622 | 225946 | 47.9% |
| XML | 787 | 614 | 23.2% |
| RUST | 745 | 89327 | 22.0% |
| SQLITE | 65 | 267 | 1.9% |
| JSON | 42 | 10623 | 1.2% |
| YAML | 30 | 1599 | 0.9% |
| MARKDOWN | 29 | 0 | 0.9% |
| PLAINTEXT | 23 | 1 | 0.7% |
| HTML | 15 | 127 | 0.4% |
| CPP | 14 | 595 | 0.4% |
| GROOVY | 3 | 130 | 0.1% |
| SWIFT | 3 | 106 | 0.1% |
| RUBY | 2 | 122 | 0.1% |
| JAVASCRIPT | 1 | 19 | 0.0% |
| MAKEFILE | 1 | 5 | 0.0% |
| KOTLIN | 1 | 4 | 0.0% |
| OBJECTIVE-C | 1 | 1 | 0.0% |
| CSV | 1 | 5 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 3383 |
| unknown | unknown | 1 |
| utf-8 | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 35%, Large Core Modules (2) 21%, Large Core Modules (3) 10%, State Mutators Files 9%, Generic / Templated Code Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 3307 | 97.7% |
| Unknown | 1 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 51 | 1.5% |
| Static: Minified & Vendor Opaque Mass | 26 | 0.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1212*

**Composition by Extension & Reason:**
- `.dart`: 176x Excluded (ignored directory: integration_test), 176x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: scripts)
- `.png`: 201x Excluded (Explicitly Denied Extension: '.png')
- `no_extension`: 101x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 8x Excluded (ignored directory: scripts), 3x Excluded (Unsupported Extension: '.xcworkspacedata')
- `.toml`: 48x Excluded (Unsupported Extension: '.toml'), 10x Excluded (ignored directory: scripts), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 15x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (ignored directory: .vscode), 2x Excluded (Massive Static Asset Blob: 3211 LOC)
- `.xcconfig`: 30x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 8x Excluded (Unsupported Extension: '.xcconfig')
- `.h`: 29x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.xml`: 23x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (ignored directory: scripts), 1x Excluded (ignored directory: debug)
- `.zip`: 25x Excluded (Explicitly Denied Extension: '.zip')
- `.yaml`: 24x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Zero-Density Threshold (LOC: 261, Signals: 0)
- `.md`: 21x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (ignored directory: scripts)
- `.plist`: 24x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.sh`: 23x Excluded (ignored directory: scripts), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ttf`: 20x Excluded (Explicitly Denied Extension: '.ttf')
- `.txt`: 17x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 11.9 | 3.9 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 20.5 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 12.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 7.8 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 16.1 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 23.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 12.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.6 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 59.6 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 845 | 316 | 0 | `frontend/rust-lib/flowy-database2/src/services/filter/entities.rs` |
| cleanup | 1456 | 520 | 2 | `frontend/appflowy_flutter/lib/ai/service/view_selector_cubit.dart` |
| guards | 31247 | 1861 | 27 | `frontend/appflowy_flutter/lib/shared/popup_menu/appflowy_popup_menu.dart` |
| danger | 2792 | 668 | 2 | `frontend/rust-lib/event-integration-test/tests/sql_test/chat_message_test.rs` |
| concurrency | 15598 | 1034 | 12 | `frontend/rust-lib/flowy-database2/src/services/database/database_editor.rs` |
| connectivity | 13415 | 2275 | 9 | `frontend/rust-lib/flowy-ai/src/entities.rs` |
| io | 455 | 139 | 0 | `frontend/rust-lib/flowy-storage-pub/src/chunked_byte.rs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 11 | 8 | 0 | `frontend/rust-lib/event-integration-test/src/user_event.rs` |
| time | 430 | 208 | 0 | `frontend/appflowy_flutter/lib/workspace/presentation/widgets/date_picker/widgets/reminder_selector.dart` |
| serialization | 194 | 96 | 0 | `frontend/appflowy_flutter/lib/workspace/application/view/view_ext.dart` |
| regex | 96 | 45 | 0 | `frontend/appflowy_flutter/lib/shared/patterns/common_patterns.dart` |
| events | 2765 | 684 | 2 | `frontend/rust-lib/flowy-database2/src/event_handler.rs` |
| tests | 3668 | 316 | 0 | `frontend/appflowy_flutter/test/widget_test/date_picker_test.dart` |
| docs | 5593 | 523 | 3 | `frontend/appflowy_flutter/lib/shared/popup_menu/appflowy_popup_menu.dart` |
| debt | 1085 | 258 | 0 | `frontend/appflowy_flutter/test/widget_test/date_picker_test.dart` |
| mutation | 33829 | 1948 | 28 | `frontend/rust-lib/flowy-folder/src/manager.rs` |
| dead_code | 2478 | 854 | 2 | `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_plugins/i18n/editor_i18n.dart` |
| credential | 13 | 9 | 0 | `frontend/appflowy_flutter/test/unit_test/link_preview/link_preview_test.dart` |
| threat | 290 | 3 | 0 | `frontend/appflowy_flutter/lib/workspace/presentation/settings/widgets/emoji_picker/src/emoji_lists.dart` |
| ml_ai | 127 | 73 | 0 | `frontend/rust-lib/flowy-sqlite-vec/src/db.rs` |
| ui | 6994 | 957 | 7 | `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_plugins/simple_table/simple_table_widgets/_simple_table_bottom_sheet_actions.dart` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `frontend/rust-lib/flowy-storage-pub/src/chunked_byte.rs` (Hits: 22)
- `frontend/rust-lib/lib-infra/src/file_util.rs` (Hits: 19)
- `frontend/appflowy_flutter/packages/flowy_svg/bin/flowy_svg.dart` (Hits: 17)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **lib.rs** (`frontend/rust-lib/flowy-error/src/lib.rs`) — 153 inbound connections
2. **errors.rs** (`frontend/rust-lib/flowy-error/src/errors.rs`) — 141 inbound connections
3. **field_entities.rs** (`frontend/rust-lib/flowy-database2/src/entities/field_entities.rs`) — 86 inbound connections
4. **lib.rs** (`frontend/rust-lib/build-tool/flowy-derive/src/lib.rs`) — 84 inbound connections
5. **mod.rs** (`frontend/rust-lib/flowy-database2/src/entities/mod.rs`) — 74 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **manager.rs** (`frontend/rust-lib/flowy-folder/src/manager.rs`) — 113 outbound dependencies
2. **database_editor.rs** (`frontend/rust-lib/flowy-database2/src/services/database/database_editor.rs`) — 94 outbound dependencies
3. **view_editor.rs** (`frontend/rust-lib/flowy-database2/src/services/database_view/view_editor.rs`) — 87 outbound dependencies
4. **plugins.dart** (`frontend/appflowy_flutter/lib/plugins/document/presentation/editor_plugins/plugins.dart`) — 78 outbound dependencies
5. **cloud_service_impl.rs** (`frontend/rust-lib/flowy-core/src/deps_resolve/cloud_service_impl.rs`) — 77 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `showMobileBottomSheet` **(Many-Argument Workhorses)** (@ `frontend/appflowy_flutter/lib/mobile/presentation/bottom_sheet/show_mobile_bottom_sheet.dart`) -> Impact: **150.6** | LOC: 184
- `afLabel` **(I/O & Config Routines)** (@ `frontend/appflowy_flutter/lib/workspace/presentation/settings/pages/settings_shortcuts_view.dart`) -> Impact: **150.6** | LOC: 192
- `main` **(Callbacks & Closures)** (@ `frontend/appflowy_flutter/test/bloc_test/workspace_test/workspace_bloc_test.dart`) -> Impact: **111.2** | LOC: 725
- `duplicate_view_with_parent_id` **(Many-Argument Workhorses)** (@ `frontend/rust-lib/flowy-folder/src/manager.rs`) -> Impact: **110.5** | LOC: 173
  * *Intent:* /// Duplicate the view with the given view id and parent view id. /// /// If the view id is the same as the parent view id, it will return an error. /...
- `BlockComponentBackgroundColorMixin` **(Stateful Encapsulated Methods)** (@ `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_plugins/simple_table/simple_table_cell_block_component.dart`) -> Impact: **96.9** | LOC: 518
- `stream_response` **(Many-Argument Workhorses)** (@ `frontend/rust-lib/flowy-ai/src/chat.rs`) -> Impact: **82.2** | LOC: 145
- `SpaceBloc` **(Many-Argument Workhorses)** (@ `frontend/appflowy_flutter/lib/workspace/application/sidebar/space/space_bloc.dart`) -> Impact: **76.7** | LOC: 321
- `init_with_callback` **(Many-Argument Workhorses)** (@ `frontend/rust-lib/flowy-user/src/user_manager/manager.rs`) -> Impact: **65.1** | LOC: 182
  * *Intent:* /// Initializes the user session, including data migrations and user awareness configuration. This function /// will be invoked each time the user ope...
- `dragToMoveNode` **(Many-Argument Workhorses)** (@ `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_plugins/actions/drag_to_reorder/util.dart`) -> Impact: **64.1** | LOC: 164
- `onTransaction` **(Many-Argument Workhorses)** (@ `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_plugins/mention/child_page_transaction_handler.dart`) -> Impact: **62.3** | LOC: 68

*Function archetypes referenced above:*
  * **Callbacks & Closures**: built around closures/callbacks (handlers, async continuations)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `frontend/resources/flowy_icons/16x` | 495 | 5093.16 | 0.0% | 0.0% |
| `frontend/rust-lib/flowy-sqlite` | 1 | 5000.0 | 0.0% | 0.0% |
| `frontend/rust-lib/flowy-folder/src` | 11 | 2240.94 | 14.36% | 2.82% |
| `frontend/rust-lib/flowy-database2/src` | 6 | 1912.46 | 19.78% | 2.94% |
| `frontend/rust-lib/flowy-ai/src` | 11 | 1904.12 | 25.4% | 0.0% |
| `frontend/rust-lib/flowy-database2/src/services/database` | 5 | 1841.46 | 23.65% | 1.55% |
| `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_plugins/simple_table/simple_table_widgets` | 19 | 1561.44 | 13.76% | 5.91% |
| `frontend/appflowy_flutter/lib/workspace/presentation/settings/pages` | 8 | 1505.1 | 20.22% | 20.46% |
| `frontend/appflowy_flutter/lib/plugins/ai_chat/application` | 20 | 1499.78 | 36.88% | 14.93% |
| `frontend/rust-lib/flowy-database2/src/services/database_view` | 10 | 1432.92 | 44.9% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/ISSUE_TEMPLATE/bug_report.yaml` -> **100.0%** Exposure
- `frontend/appflowy_flutter/lib/core/config/kv.dart` -> **100.0%** Exposure
- `frontend/appflowy_flutter/lib/features/workspace/data/repositories/workspace_repository.dart` -> **100.0%** Exposure
- `frontend/appflowy_flutter/lib/plugins/blank/blank.dart` -> **100.0%** Exposure
- `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_notification.dart` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `frontend/appflowy_flutter/lib/mobile/presentation/setting/appearance/text_scale_setting.dart` -> **100.0%** Exposure
- `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_plugins/menu/menu_extension.dart` -> **100.0%** Exposure
- `frontend/appflowy_flutter/lib/plugins/shared/sync_indicator.dart` -> **100.0%** Exposure
- `frontend/appflowy_flutter/lib/shared/af_image.dart` -> **100.0%** Exposure
- `frontend/appflowy_flutter/lib/shared/appflowy_network_image.dart` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_plugins/i18n/editor_i18n.dart` -> **111** Orphaned Functions | **0** Duplicates
- `frontend/appflowy_flutter/test/widget_test/date_picker_test.dart` -> **6** Orphaned Functions | **65** Duplicates
- `frontend/appflowy_flutter/test/bloc_test/grid_test/cell/date_cell_bloc_test.dart` -> **2** Orphaned Functions | **37** Duplicates
- `frontend/appflowy_flutter/test/widget_test/lib/features/share_section/shared_page_actions_button_test.dart` -> **1** Orphaned Functions | **32** Duplicates
- `frontend/appflowy_flutter/test/bloc_test/grid_test/cell/select_option_cell_test.dart` -> **2** Orphaned Functions | **27** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `6` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `22113` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `frontend/rust-lib/flowy-sqlite/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.148
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frontend/rust-lib/flowy-database2/src/services/database/database_editor.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.894)
- **Top Global Matches:** file_cluster_0: 7.894, file_cluster_15: 8.771, file_cluster_10: 9.406
- **Magnitude:** 1596.46 | **LOC:** 2465 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **94**; blast radius 0.553; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (71.5%), Complexity Load (formerly Cognitive Load) (66.6%)
- **Documentation Coverage:** 92.2078% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `async_load_rows` **(Many-Argument Workhorses)** (Impact: 53.4)
  * `open_database_view` **(Many-Argument Workhorses)** (Impact: 35.1)
    * *Intent:* /// Open database view /// When opening database view, it will load database rows from remote if the...
  * `move_group_row` **(Many-Argument Workhorses)** (Impact: 26.5)
  * `delete_select_options` **(Many-Argument Workhorses)** (Impact: 24.0)
  * `did_update_attachments` **(Many-Argument Workhorses)** (Impact: 20.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 22 instances
* *Amplified Cascading Flux:* 20 instances
* *Async & Concurrency (weighted view):* 532
* *Manual Memory Allocation (weighted view):* 17
* *State Mutation (weighted view):* 67
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 233`, Structural Keywords (return/def/void/export) `structural_boundaries: 717`, Calls & Signatures With Arguments `args: 218`, Function Declarations `func_start: 130`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 27`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 105`, Async & Concurrency `concurrency: 422`, Imports & Includes `import: 50`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 79`, Documentation Blocks `doc: 20`, Test Assertions `test: 2`, Locks & Synchronization `sync_locks: 19`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.553
  * `Betweenness (structural):` 0.000845 | `Closeness (structural):` 0.023131
  * `Imports (Out-Degree: 37):` arc_swap::ArcSwapOption, async_trait::async_trait, collab::core::collab_plugin::CollabPluginType, collab::lock::RwLock, collab_database::database::Database, collab_database::entity::DatabaseView, collab_database::fields::Field, collab_database::fields::TypeOptionData...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `frontend/rust-lib/flowy-folder/src/manager.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.559)
- **Top Global Matches:** file_cluster_0: 8.559, file_cluster_16: 9.657, file_cluster_15: 9.985
- **Magnitude:** 1415.04 | **LOC:** 2638 | **CtrlFlow:** 15.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **113**; blast radius 0.527; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (95.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (64.0%), Guard Balance (formerly Safety Score) (45.9%)
- **Documentation Coverage:** 45.3552% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `duplicate_view_with_parent_id` **(Many-Argument Workhorses)** (Impact: 110.5)
    * *Intent:* /// Duplicate the view with the given view id and parent view id. /// /// If the view id is the same...
  * `move_view` **(Defensive Guards)** (Impact: 31.6)
    * *Intent:* /// Move the view with given id from one position to another position. /// The view will be moved to...
  * `initialize_after_sign_up` **(Many-Argument Workhorses)** (Impact: 31.5)
    * *Intent:* /// Initialize the folder for the new user. /// Using the [DefaultFolderBuilder] to create the defau...
  * `create_view_with_params` **(Many-Argument Workhorses)** (Impact: 28.6)
    * *Intent:* /// Asynchronously creates a view with provided parameters and notifies the workspace if update is n...
  * `publish_view` **(Many-Argument Workhorses)** (Impact: 27.6)
    * *Intent:* /// Publishes a view identified by the given `view_id`. /// /// If `publish_name` is `None`, a defau...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 21 instances
* *Async & Concurrency (weighted view):* 269
* *State Mutation (weighted view):* 71
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 328`, Structural Keywords (return/def/void/export) `structural_boundaries: 637`, Calls & Signatures With Arguments `args: 192`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 29`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 90`, Async & Concurrency `concurrency: 219`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 113`, Documentation Blocks `doc: 144`, Locks & Synchronization `sync_locks: 88`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.527
  * `Betweenness (structural):` 0.000159 | `Closeness (structural):` 0.013146
  * `Imports (Out-Degree: 23):` arc_swap::ArcSwapOption, client_api::entity::AFAccessLevel, client_api::entity::AFRole, client_api::entity::PublishInfo, client_api::entity::guest_dto::RevokeSharedViewAccessRequest, client_api::entity::guest_dto::ShareViewWithGuestRequest, client_api::entity::guest_dto::SharedUser, client_api::entity::guest_dto::SharedViewDetails...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `frontend/rust-lib/flowy-database2/src/event_handler.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.036)
- **Top Global Matches:** file_cluster_0: 8.036, file_cluster_16: 9.303, file_cluster_13: 10.49
- **Magnitude:** 996.2 | **LOC:** 1451 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **26**; blast radius 0.19; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.2%), Complexity Load (formerly Cognitive Load) (48.0%)
- **Documentation Coverage:** 97.2414% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update_database_setting_handler` **(Defensive Guards)** (Impact: 42.5)
  * `rename_media_cell_file_handler` **(Many-Argument Workhorses)** (Impact: 22.9)
    * *Intent:* /// We use a custom handler to rename the media file, as the ordering /// of the files must be maint...
  * `update_field_type_option_handler` **(Stateful Encapsulated Methods)** (Impact: 13.1)
  * `update_relation_cell_handler` **(Stateful Encapsulated Methods)** (Impact: 12.6)
  * `get_primary_field_handler` **(Stateful Encapsulated Methods)** (Impact: 11.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 233
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 268`, Structural Keywords (return/def/void/export) `structural_boundaries: 461`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 73`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 3`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 72`, Async & Concurrency `concurrency: 223`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.19
  * `Betweenness (structural):` 2.7e-05 | `Closeness (structural):` 0.006992
  * `Imports (Out-Degree: 19):` collab_database::fields::media_type_option::MediaCellData, collab_database::rows::Cell, collab_database::rows::RowCover, collab_database::rows::RowId, crate::entities::*, crate::manager::DatabaseManager, crate::services::field::RelationCellChangeset, crate::services::field::SelectOptionCellChangeset...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `frontend/rust-lib/flowy-database2/src/services/database_view/view_editor.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.337)
- **Top Global Matches:** file_cluster_0: 7.337, file_cluster_15: 8.179, file_cluster_10: 9.14
- **Magnitude:** 864.58 | **LOC:** 1345 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **87**; blast radius 0.247; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.6%), Connectivity (formerly Api Exposure) (63.2%)
- **Documentation Coverage:** 84.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `v_did_update_row` **(Many-Argument Workhorses)** (Impact: 34.4)
    * *Intent:* /// Notify the view that the row has been updated. If the view has groups, /// send the group notifi...
  * `v_set_layout_settings` **(Many-Argument Workhorses)** (Impact: 16.5)
    * *Intent:* /// Update the layout settings and send the notification to refresh the UI
  * `v_get_layout_settings` **(Defensive Guards)** (Impact: 15.9)
    * *Intent:* /// Returns the current calendar settings
  * `v_delete_group` **(Defensive Guards)** (Impact: 15.7)
  * `v_update_group` **(Defensive Guards)** (Impact: 15.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 17 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 334
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 124`, Structural Keywords (return/def/void/export) `structural_boundaries: 443`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 61`, Async & Concurrency `concurrency: 249`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 58`, Documentation Blocks `doc: 26`, Test Assertions `test: 1`, Locks & Synchronization `sync_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.247
  * `Betweenness (structural):` 0.000276 | `Closeness (structural):` 0.01895
  * `Imports (Out-Degree: 41):` collab_database::database::gen_database_calculation_id, collab_database::database::gen_database_sort_id, collab_database::database::gen_row_id, collab_database::entity::DatabaseView, collab_database::fields::Field, collab_database::rows::Cell, collab_database::rows::Cells, collab_database::rows::CreateRowParams...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `frontend/rust-lib/flowy-database2/src/manager.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.024)
- **Top Global Matches:** file_cluster_0: 8.024, file_cluster_15: 9.039, file_cluster_10: 9.406
- **Magnitude:** 841.26 | **LOC:** 1227 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **65**; blast radius 0.938; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (70.4%), Complexity Load (formerly Cognitive Load) (60.6%)
- **Documentation Coverage:** 85.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_collab` **(Many-Argument Workhorses)** (Impact: 40.9)
    * *Intent:* ///NOTE: this method doesn't initialize plugins, however it is passed into WorkspaceDatabase, /// th...
  * `translate_row` **(Many-Argument Workhorses)** (Impact: 30.5)
  * `summarize_row` **(Many-Argument Workhorses)** (Impact: 29.1)
  * `initialize` **(Many-Argument Workhorses)** (Impact: 20.4)
    * *Intent:* /// When initialize with new workspace, all the resources will be cleared.
  * `create_linked_view` **(Many-Argument Workhorses)** (Impact: 20.0)
    * *Intent:* /// A linked view is a view that is linked to existing database.
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 20 instances
* *Amplified Cascading Flux:* 22 instances
* *Async & Concurrency (weighted view):* 233
* *State Mutation (weighted view):* 67
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 167`, Structural Keywords (return/def/void/export) `structural_boundaries: 346`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 23`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 40`, Async & Concurrency `concurrency: 133`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 9`, Locks & Synchronization `sync_locks: 44`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.938
  * `Betweenness (structural):` 0.001065 | `Closeness (structural):` 0.029814
  * `Imports (Out-Degree: 17):` anyhow::anyhow, arc_swap::ArcSwapOption, async_trait::async_trait, collab::core::collab::DataSource, collab::core::origin::CollabOrigin, collab::lock::RwLock, collab::preclude::Collab, collab_database::database::Database...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `frontend/rust-lib/flowy-user/src/event_handler.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.835)
- **Top Global Matches:** file_cluster_0: 5.835, file_cluster_13: 9.857, file_cluster_15: 10.232
- **Magnitude:** 611.94 | **LOC:** 865 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **23**; blast radius 0.187; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Connectivity (formerly Api Exposure) (85.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_cloud_config_handler` **(Many-Argument Workhorses)** (Impact: 17.9)
  * `import_appflowy_data_folder_handler` **(Generic / Templated Code)** (Impact: 11.7)
  * `get_user_workspace_handler` **(Generic / Templated Code)** (Impact: 11.0)
  * `get_user_profile_handler` **(Defensive Guards)** (Impact: 10.1)
  * `get_cloud_config_handler` **(Generic / Templated Code)** (Impact: 9.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 124
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 163`, Structural Keywords (return/def/void/export) `structural_boundaries: 238`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 57`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 55`, Async & Concurrency `concurrency: 114`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.187
  * `Betweenness (structural):` 6.7e-05 | `Closeness (structural):` 0.010342
  * `Imports (Out-Degree: 17):` crate::entities::*, crate::notification::UserNotification, crate::notification::send_notification, crate::services::cloud_config::get_cloud_config, crate::services::cloud_config::get_or_create_cloud_config, crate::services::cloud_config::save_cloud_config, crate::services::data_import::prepare_import, crate::user_manager::UserManager...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `frontend/rust-lib/flowy-core/src/deps_resolve/cloud_service_impl.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.941)
- **Top Global Matches:** file_cluster_0: 6.941, file_cluster_15: 8.357, file_cluster_16: 9.838
- **Magnitude:** 566.6 | **LOC:** 919 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **77**; blast radius 0.156; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (75.7%), Guard Balance (formerly Safety Score) (48.1%)
- **Documentation Coverage:** 95.6204% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_plugins` **(Many-Argument Workhorses)** (Impact: 17.5)
  * `upload_part` **(Many-Argument Workhorses)** (Impact: 9.6)
  * `create_upload` **(Many-Argument Workhorses)** (Impact: 8.6)
  * `complete_upload` **(Many-Argument Workhorses)** (Impact: 8.6)
  * `generate_search_summary` **(Generic / Templated Code)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 69`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 68`, Async & Concurrency `concurrency: 121`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 9`, Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.156
  * `Betweenness (structural):` 1.5e-05 | `Closeness (structural):` 0.006986
  * `Imports (Out-Degree: 19):` client_api::collab_sync::SinkConfig, client_api::collab_sync::SyncObject, client_api::collab_sync::SyncPlugin, client_api::entity::PublishInfo, client_api::entity::ai_dto::RepeatedRelatedQuestion, client_api::entity::workspace_dto::PublishInfoView, collab::core::origin::CollabClient, collab::core::origin::CollabOrigin...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_plugins/ai/operations/ai_writer_cubit.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.543)
- **Top Global Matches:** file_cluster_12: 6.543, file_cluster_15: 7.848, file_cluster_16: 8.752
- **Magnitude:** 534.58 | **LOC:** 817 | **CtrlFlow:** 11.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **16**; blast radius 0.504; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (96.3%), Debt Markers (formerly Tech Debt) (95.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 98.4615% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runResponseAction` **(Defensive Guards)** (Impact: 38.7)
  * `runCommand` **(Many-Argument Workhorses)** (Impact: 29.3)
  * `_startInforming` **(Many-Argument Workhorses)** (Impact: 26.1)
  * `_startSuggestingEdits` **(Many-Argument Workhorses)** (Impact: 23.1)
  * `_startContinueWriting` **(Many-Argument Workhorses)** (Impact: 20.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 14 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 5
* *Async & Concurrency (weighted view):* 162
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 77`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 26`, Duplicated Logic `duplicate_logic: 16`
* *Architecture:* Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 97`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.504
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.001511
  * `Imports (Out-Degree: 5):` markdown_text_robot.dart, ai_writer_block_operations.dart, ai_writer_entities.dart, ai_writer_node_extension.dart, dart:async, ai.dart, startup.dart, view_service.dart...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `frontend/rust-lib/flowy-user/src/user_manager/manager_user_workspace.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.468)
- **Top Global Matches:** file_cluster_9: 8.468, file_cluster_4: 8.536, file_cluster_15: 9.38
- **Magnitude:** 534.3 | **LOC:** 822 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **48**; blast radius 0.171; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (53.8%), Complexity Load (formerly Cognitive Load) (35.0%)
- **Documentation Coverage:** 96.5517% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `open_workspace` **(Many-Argument Workhorses)** (Impact: 53.5)
  * `get_workspace_settings` **(Compute Cores)** (Impact: 26.5)
  * `create_workspace` **(Compute Cores)** (Impact: 21.4)
  * `get_all_user_workspaces` **(Many-Argument Workhorses)** (Impact: 21.1)
  * `upload_collab_data` **(Many-Argument Workhorses)** (Impact: 18.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 162`, Structural Keywords (return/def/void/export) `structural_boundaries: 205`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 32`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 26`, Async & Concurrency `concurrency: 85`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.171
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.000394
  * `Imports (Out-Degree: 17):` chrono::Duration, chrono::NaiveDateTime, chrono::Utc, client_api::entity::billing_dto::RecurringInterval, client_api::entity::billing_dto::SubscriptionPlan, client_api::entity::billing_dto::SubscriptionPlanDetail, client_api::entity::billing_dto::WorkspaceUsageAndLimit, crate::entities::RepeatedUserWorkspacePB...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `frontend/appflowy_flutter/lib/workspace/presentation/settings/pages/settings_shortcuts_view.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.532)
- **Top Global Matches:** file_cluster_4: 8.532, file_cluster_16: 9.055, file_cluster_10: 9.963
- **Magnitude:** 523.8 | **LOC:** 720 | **CtrlFlow:** 26.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **29**; blast radius 0.148; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (66.1%), Guard Balance (formerly Safety Score) (65.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `afLabel` **(I/O & Config Routines)** (Impact: 150.6)
  * `initState` **(I/O & Config Routines)** (Impact: 14.9)
  * `build` **(Callbacks & Closures)** (Impact: 11.4)
  * `_renderKeybindings` **(Stateful Encapsulated Methods)** (Impact: 8.8)
  * `_toParts` **(Stateful Encapsulated Methods)** (Impact: 8.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 85 instances
* *State Mutation (weighted view):* 262
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 171`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 92`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Immutability (const/readonly/final) `immutability_locks: 25`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.148
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` flowy_svgs.g.dart, locale_keys.g.dart, custom_text_align_command.dart, string_extension.dart, custom_copy_command.dart, custom_cut_command.dart, custom_paste_command.dart, math_equation_shortcut.dart...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frontend/rust-lib/flowy-user/src/services/data_import/appflowy_data_import.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.971)
- **Top Global Matches:** file_cluster_4: 8.971, file_cluster_6: 9.153, file_cluster_0: 14.769
- **Magnitude:** 513.76 | **LOC:** 1410 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **73**; blast radius 0.225; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (69.1%), Guard Balance (formerly Safety Score) (51.4%), Connectivity (formerly Api Exposure) (34.4%)
- **Documentation Coverage:** 93.5484% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generate_import_data` **(Many-Argument Workhorses)** (Impact: 60.8)
    * *Intent:* /// This path refers to the directory where AppFlowy stores its data. The directory structure is as ...
  * `migrate_folder_views` **(Many-Argument Workhorses)** (Impact: 60.2)
  * `replace_document_ref_ids` **(Defensive Guards)** (Impact: 32.7)
  * `migrate_databases` **(Many-Argument Workhorses)** (Impact: 30.4)
  * `gen_sv_and_doc_state` **(Many-Argument Workhorses)** (Impact: 24.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 98
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 289`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 50`
* *Architecture:* Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.225
  * `Betweenness (structural):` 2.9e-05 | `Closeness (structural):` 0.008486
  * `Imports (Out-Degree: 17):` anyhow::anyhow, collab::core::collab::DataSource, collab::core::origin::CollabOrigin, collab::preclude::Any, collab::preclude::Collab, collab::preclude::Doc, collab::preclude::ReadTxn, collab::preclude::StateVector...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `frontend/appflowy_flutter/lib/flutter/af_dropdown_menu.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.009)
- **Top Global Matches:** file_cluster_4: 9.009, file_cluster_5: 10.382, file_cluster_12: 10.529
- **Magnitude:** 512.4 | **LOC:** 1066 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.148; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (64.6%), Guard Balance (formerly Safety Score) (50.1%), Complexity Load (formerly Cognitive Load) (34.7%)
- **Documentation Coverage:** 95.122% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build` **(Defensive Guards)** (Impact: 50.5)
  * `_buildButtons` **(Many-Argument Workhorses)** (Impact: 40.3)
  * `RenderBoxContainerDefaultsMixin` **(Defensive Guards)** (Impact: 38.1)
  * `didUpdateWidget` **(Generic / Templated Code)** (Impact: 14.8)
  * `computeDryLayout` **(Defensive Guards)** (Impact: 11.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 63 instances
* *State Mutation (weighted view):* 207
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 103`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 81`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 109`, Documentation Blocks `doc: 176`, Immutability (const/readonly/final) `immutability_locks: 16`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.148
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` dart:math, material.dart, rendering.dart, services.dart
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frontend/appflowy_flutter/lib/plugins/database/application/field/field_controller.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.606)
- **Top Global Matches:** file_cluster_0: 7.606, file_cluster_10: 9.208, file_cluster_12: 9.842
- **Magnitude:** 508.3 | **LOC:** 774 | **CtrlFlow:** 9.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **21**; blast radius 0.249; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.8%), Mutation Surface (formerly State Flux) (84.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.2%)
- **Documentation Coverage:** 75.6098% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addListener` **(Many-Argument Workhorses)** (Impact: 34.5)
  * `_listenOnFieldChanges` **(Callbacks & Closures)** (Impact: 19.4)
    * *Intent:* /// Listen for field changes in the backend.
  * `removeListener` **(Defensive Guards)** (Impact: 17.0)
  * `_listenOnSortChanged` **(Callbacks & Closures)** (Impact: 14.8)
    * *Intent:* /// Listen for sort changes in the backend.
  * `insertFields` **(Generic / Templated Code)** (Impact: 9.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 32 instances
* *Async & Concurrency (weighted view):* 69
* *State Mutation (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 139`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 63`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 34`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 14`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.249
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000945
  * `Imports (Out-Degree: 4):` setting_service.dart, dart:collection, field_info.dart, filter_entities.dart, row_cache.dart, setting_listener.dart, database_view_service.dart, field_listener.dart...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `frontend/rust-lib/flowy-user/src/user_manager/manager.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.232)
- **Top Global Matches:** file_cluster_0: 8.232, file_cluster_15: 8.873, file_cluster_16: 9.373
- **Magnitude:** 505.9 | **LOC:** 925 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **57**; blast radius 0.335; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (93.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (61.8%), Guard Balance (formerly Safety Score) (46.8%)
- **Documentation Coverage:** 87.9518% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init_with_callback` **(Many-Argument Workhorses)** (Impact: 65.1)
    * *Intent:* /// Initializes the user session, including data migrations and user awareness configuration. This f...
  * `refresh_user_profile` **(Many-Argument Workhorses)** (Impact: 25.1)
  * `continue_sign_up` **(Many-Argument Workhorses)** (Impact: 20.6)
  * `sign_in` **(Many-Argument Workhorses)** (Impact: 18.4)
    * *Intent:* /// Performs a user sign-in, initializing user awareness and sending relevant notifications. /// ///...
  * `new` **(Many-Argument Workhorses)** (Impact: 17.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 134`, Structural Keywords (return/def/void/export) `structural_boundaries: 202`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 47`, Async & Concurrency `concurrency: 61`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 29`, Locks & Synchronization `sync_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.335
  * `Betweenness (structural):` 0.000332 | `Closeness (structural):` 0.011986
  * `Imports (Out-Degree: 31):` client_api::entity::GotrueTokenResponse, collab::lock::RwLock, collab_integrate::CollabKVDB, collab_integrate::collab_builder::AppFlowyCollabBuilder, collab_user::core::UserAwareness, crate::entities::AuthStateChangedPB, crate::entities::AuthStatePB, crate::entities::UserProfilePB...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_plugins/actions/block_action_option_cubit.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.056)
- **Top Global Matches:** file_cluster_4: 7.056, file_cluster_12: 9.422, file_cluster_16: 10.19
- **Magnitude:** 504.72 | **LOC:** 691 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 0.148; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (94.0%), Complexity Load (formerly Cognitive Load) (84.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 91.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `turnIntoSingleToggleHeading` **(Many-Argument Workhorses)** (Impact: 60.2)
    * *Intent:* // turn a single node into toggle heading block // 1. find the sibling nodes after the selected node...
  * `turnIntoBlock` **(Many-Argument Workhorses)** (Impact: 47.1)
  * `handleAction` **(Compute Cores)** (Impact: 26.0)
  * `_extractNameFromNodes` **(Defensive Guards)** (Impact: 23.7)
  * `turnIntoPage` **(Many-Argument Workhorses)** (Impact: 17.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 30 instances
* *Async & Concurrency (weighted view):* 80
* *State Mutation (weighted view):* 95
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 97`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 35`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 50`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.148
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` document_bloc.dart, document_data_pb_extension.dart, editor_notification.dart, clipboard_service.dart, plugins.dart, constants.dart, prelude.dart, startup.dart...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frontend/rust-lib/flowy-ai/src/ai_manager.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.303)
- **Top Global Matches:** file_cluster_0: 7.303, file_cluster_15: 7.859, file_cluster_12: 9.118
- **Magnitude:** 495.08 | **LOC:** 814 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **58**; blast radius 0.267; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (61.3%), Guard Balance (formerly Safety Score) (48.7%)
- **Documentation Coverage:** 95.5224% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `reload_with_workspace_id` **(Defensive Guards)** (Impact: 21.5)
  * `sync_chat_documents` **(Defensive Guards)** (Impact: 19.6)
  * `open_chat` **(Compute Cores)** (Impact: 16.7)
  * `update_rag_ids` **(Compute Cores)** (Impact: 15.6)
  * `stream_regenerate_response` **(Many-Argument Workhorses)** (Impact: 14.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 145
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 91`, Structural Keywords (return/def/void/export) `structural_boundaries: 234`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 36`, Async & Concurrency `concurrency: 120`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 15`, Locks & Synchronization `sync_locks: 12`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.267
  * `Betweenness (structural):` 0.000182 | `Closeness (structural):` 0.010612
  * `Imports (Out-Degree: 17):` crate::chat::Chat, crate::entities::AIModelPB, crate::entities::ChatInfoPB, crate::entities::ChatMessageListPB, crate::entities::ChatMessagePB, crate::entities::ChatSettingsPB, crate::entities::CustomPromptDatabaseConfigurationPB, crate::entities::FilePB...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `frontend/appflowy_flutter/lib/workspace/application/sidebar/space/space_bloc.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.7)
- **Top Global Matches:** file_cluster_4: 7.7, file_cluster_12: 11.394, file_cluster_0: 11.445
- **Magnitude:** 475.5 | **LOC:** 805 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **27**; blast radius 0.148; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (94.3%), Mutation Surface (formerly State Flux) (49.6%)
- **Documentation Coverage:** 97.3684% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SpaceBloc` **(Many-Argument Workhorses)** (Impact: 76.7)
  * `async` **(I/O & Config Routines)** (Impact: 50.7)
  * `migrate` **(Compute Cores)** (Impact: 32.8)
  * `shouldShowUpgradeDialog` **(Defensive Guards)** (Impact: 11.1)
  * `_setSpaceExpandStatus` **(Stateful Encapsulated Methods)** (Impact: 9.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 13 instances
* *Async & Concurrency (weighted view):* 141
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 138`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 27`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 81`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 76`, Documentation Blocks `doc: 2`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 22`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.148
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` dart:async, dart:convert, kv.dart, kv_keys.dart, list_extension.dart, startup.dart, user_service.dart, string_extension.dart...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_plugins/simple_table/simple_table_widgets/_simple_table_bottom_sheet_actions.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.847)
- **Top Global Matches:** file_cluster_16: 7.847, file_cluster_15: 8.265, file_cluster_0: 8.618
- **Magnitude:** 470.12 | **LOC:** 1298 | **CtrlFlow:** 8.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.148; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (91.2%), Guard Balance (formerly Safety Score) (44.0%), Debt Markers (formerly Tech Debt) (32.3%), Complexity Load (formerly Cognitive Load) (17.7%)
- **Documentation Coverage:** 90.411% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_onActionTap` **(Many-Argument Workhorses)** (Impact: 35.0)
  * `_onActionTap` **(Many-Argument Workhorses)** (Impact: 20.8)
  * `_onActionTap` **(Stateful Encapsulated Methods)** (Impact: 17.0)
  * `_onActionTap` **(Stateful Encapsulated Methods)** (Impact: 15.0)
  * `_buildActions` **(Compute Cores)** (Impact: 13.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 63
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 99`, Structural Keywords (return/def/void/export) `structural_boundaries: 118`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* State Mutation `state_mutation: 19`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 28`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 87`, Documentation Blocks `doc: 37`, Immutability (const/readonly/final) `immutability_locks: 57`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.148
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` flowy_svgs.g.dart, animated_gesture.dart, block_action_option_cubit.dart, option_actions.dart, clipboard_service.dart, simple_table.dart, startup.dart, log.dart...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frontend/rust-lib/flowy-storage/src/manager.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.601)
- **Top Global Matches:** file_cluster_4: 8.601, file_cluster_0: 8.693, file_cluster_15: 8.744
- **Magnitude:** 468.5 | **LOC:** 892 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **61**; blast radius 0.278; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (60.2%), Guard Balance (formerly Safety Score) (46.8%)
- **Documentation Coverage:** 95.2381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `start_upload` **(Many-Argument Workhorses)** (Impact: 56.9)
  * `complete_upload` **(Many-Argument Workhorses)** (Impact: 37.8)
  * `create_upload` **(Many-Argument Workhorses)** (Impact: 35.6)
  * `new` **(Defensive Guards)** (Impact: 21.2)
  * `query_file_state` **(Defensive Guards)** (Impact: 18.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 98
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 118`, Structural Keywords (return/def/void/export) `structural_boundaries: 229`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 78`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 2`, Locks & Synchronization `sync_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.278
  * `Betweenness (structural):` 8.1e-05 | `Closeness (structural):` 0.009735
  * `Imports (Out-Degree: 15):` allo_isolate::Isolate, async_trait::async_trait, collab_importer::util::FileId, crate::entities::FileStatePB, crate::file_cache::FileTempStorage, crate::notification::StorageNotification, crate::notification::make_notification, crate::sqlite_sql::UploadFilePartTable...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `frontend/rust-lib/flowy-folder/src/event_handler.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.528)
- **Top Global Matches:** file_cluster_0: 7.528, file_cluster_16: 9.601, file_cluster_13: 10.497
- **Magnitude:** 467.88 | **LOC:** 603 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **15**; blast radius 0.208; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (57.5%), Guard Balance (formerly Safety Score) (50.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_view_handler` **(Stateful Encapsulated Methods)** (Impact: 9.3)
  * `create_orphan_view_handler` **(Stateful Encapsulated Methods)** (Impact: 9.3)
  * `update_recent_views_handler` **(Stateful Encapsulated Methods)** (Impact: 7.6)
  * `set_default_publish_view_handler` **(Stateful Encapsulated Methods)** (Impact: 7.6)
  * `remove_user_from_shared_page_handler` **(Stateful Encapsulated Methods)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 112
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 111`, Structural Keywords (return/def/void/export) `structural_boundaries: 197`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 50`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 49`, Async & Concurrency `concurrency: 102`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.208
  * `Betweenness (structural):` 1.4e-05 | `Closeness (structural):` 0.009886
  * `Imports (Out-Degree: 9):` client_api::entity::guest_dto::RevokeSharedViewAccessRequest, crate::entities::*, crate::manager::FolderManager, crate::share::ImportParams, flowy_error::FlowyError, flowy_error::FlowyResult, lib_dispatch::prelude::AFPluginData, lib_dispatch::prelude::AFPluginState...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `frontend/appflowy_flutter/lib/user/application/reminder/reminder_bloc.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.603)
- **Top Global Matches:** file_cluster_4: 9.603, file_cluster_6: 10.031, file_cluster_12: 15.333
- **Magnitude:** 466.56 | **LOC:** 722 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **27**; blast radius 0.148; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.9%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_dispatch` **(Callbacks & Closures)** (Impact: 36.9)
  * `async` **(I/O & Config Routines)** (Impact: 36.7)
  * `checkReminderAvailable` **(Defensive Guards)** (Impact: 35.6)
  * `_onArchived` **(Stateful Encapsulated Methods)** (Impact: 16.0)
    * *Intent:* /// Archive or unarchive reminders /// /// If the [reminderIds] is null, all reminders will be archi...
  * `merge` **(Defensive Guards)** (Impact: 14.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 37 instances
* *Async & Concurrency (weighted view):* 112
* *State Mutation (weighted view):* 119
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 116`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 45`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 57`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 16`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 21`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.148
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` dart:async, locale_keys.g.dart, document_data_pb_extension.dart, document_service.dart, mention_block.dart, list_extension.dart, startup.dart, reminder_extension.dart...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frontend/appflowy_flutter/test/widget_test/date_picker_test.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.468)
- **Top Global Matches:** file_cluster_12: 8.468, file_cluster_11: 8.591, file_cluster_10: 8.959
- **Magnitude:** 464.14 | **LOC:** 914 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 0.148; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (42.7%), Guard Balance (formerly Safety Score) (37.8%), Connectivity (formerly Api Exposure) (0.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 48.4)
  * `build` **(Callbacks & Closures)** (Impact: 9.5)
  * `async` **(I/O & Config Routines)** (Impact: 5.3)
  * `getLastMonth` **(Compute Cores)** (Impact: 4.6)
  * `initState` **(Defensive Guards)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 148
* *State Mutation (weighted view):* 89
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 127`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 106`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 65`, Duplicated Logic `duplicate_logic: 65`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 113`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Test Assertions `test: 257`, Immutability (const/readonly/final) `immutability_locks: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.148
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` util.dart, flowy_svgs.g.dart, date.dart, date_time_format.dart, appflowy_date_picker_base.dart, desktop_date_picker.dart, date_picker.dart, date_time_text_field.dart...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `frontend/rust-lib/flowy-server/src/af_cloud/impls/user/cloud_service_impl.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.306)
- **Top Global Matches:** file_cluster_0: 6.306, file_cluster_15: 8.702, file_cluster_16: 9.298
- **Magnitude:** 456.22 | **LOC:** 693 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **69**; blast radius 0.23; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.4%), Guard Balance (formerly Safety Score) (49.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_user_profile` **(Defensive Guards)** (Impact: 19.4)
  * `create_collab_object` **(Compute Cores)** (Impact: 11.0)
  * `user_sign_in_with_url` **(Generic / Templated Code)** (Impact: 10.0)
  * `get_user_awareness_doc_state` **(Generic / Templated Code)** (Impact: 9.8)
  * `generate_sign_in_url_with_email` **(Generic / Templated Code)** (Impact: 9.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 102`, Structural Keywords (return/def/void/export) `structural_boundaries: 211`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 43`, Async & Concurrency `concurrency: 93`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.23
  * `Betweenness (structural):` 4e-05 | `Closeness (structural):` 0.007263
  * `Imports (Out-Degree: 13):` anyhow::anyhow, arc_swap::ArcSwapOption, client_api::Client, client_api::ClientConfiguration, client_api::entity::AFWorkspace, client_api::entity::AFWorkspaceInvitation, client_api::entity::AFWorkspaceSettings, client_api::entity::AFWorkspaceSettingsChange...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `frontend/appflowy_flutter/lib/shared/popup_menu/appflowy_popup_menu.dart` (DART | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.198)
- **Top Global Matches:** file_cluster_5: 8.198, file_cluster_12: 8.488, file_cluster_0: 9.603
- **Magnitude:** 428.56 | **LOC:** 1668 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.148; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (75.8%), Debt Markers (formerly Tech Debt) (65.5%), Guard Balance (formerly Safety Score) (32.8%), Concurrency Surface (formerly Concurrency) (12.9%)
- **Documentation Coverage:** 72.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `showMenu` **(Many-Argument Workhorses)** (Impact: 38.9)
    * *Intent:* /// [MaterialLocalizations.popupMenuLabel]. /// /// The `clipBehavior` argument is used to clip the ...
  * `build` **(Defensive Guards)** (Impact: 27.7)
  * `build` **(Defensive Guards)** (Impact: 24.2)
  * `showButtonMenu` **(Defensive Guards)** (Impact: 20.4)
    * *Intent:* /// A method to show a popup menu with the items supplied to /// [PopupMenuButton.itemBuilder] at th...
  * `build` **(Defensive Guards)** (Impact: 18.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 99`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 33`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 169`, Documentation Blocks `doc: 572`, Immutability (const/readonly/final) `immutability_locks: 27`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.148
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` animated_gesture.dart, foundation.dart, material.dart, rendering.dart, scheduler.dart
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `frontend/appflowy_flutter/lib/workspace/presentation/command_palette/widgets/search_field.dart` (DART) | Magnitude: 34.44 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 127), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Imports & Includes (import: 11), Calls & Signatures With Arguments (args: 10)
- `frontend/appflowy_flutter/lib/workspace/presentation/settings/widgets/theme_upload/theme_upload_button.dart` (DART) | Magnitude: 9.64 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 8), Calls & Signatures With Arguments (args: 2)
- `frontend/appflowy_flutter/lib/plugins/database/calendar/application/unschedule_event_bloc.dart` (DART) | Magnitude: 72.52 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 141), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Closures & Lambdas (closures: 17), Calls & Signatures With Arguments (args: 15)
- `frontend/appflowy_flutter/lib/plugins/database/widgets/setting/setting_button.dart` (DART) | Magnitude: 7.32 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 8), Immutability (const/readonly/final) (immutability_locks: 5)
- `frontend/appflowy_flutter/lib/startup/tasks/appflowy_cloud_task.dart` (DART) | Magnitude: 276.28 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 221), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Async & Concurrency (concurrency: 39), Defensive Checks (assert/try/guards) (safety: 36)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `frontend/appflowy_flutter/lib/mobile/presentation/database/view/database_filter_bottom_sheet_cubit.dart` (DART) | Magnitude: 36.58 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Function Declarations (func_start: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 11)
- `frontend/appflowy_flutter/lib/features/util/extensions.dart` (DART) | Magnitude: 54.72 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Branches & Conditionals (branch: 29), Function Declarations (func_start: 10)
- `frontend/appflowy_flutter/lib/plugins/database/widgets/cell/editable_cell_skeleton/summary.dart` (DART) | Magnitude: 66.72 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 210), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Imports & Includes (import: 24), Function Declarations (func_start: 18)
- `frontend/appflowy_flutter/lib/workspace/presentation/settings/pages/settings_manage_data_view.dart` (DART) | Magnitude: 93.22 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 330), Structural Keywords (return/def/void/export) (structural_boundaries: 65), Imports & Includes (import: 29), Closures & Lambdas (closures: 28)
- `frontend/appflowy_flutter/lib/plugins/database/widgets/cell/mobile_grid/mobile_grid_date_cell.dart` (DART) | Magnitude: 10.88 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 8), Function Declarations (func_start: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_plugins/mention/mention_link_block.dart` (DART) | Magnitude: 188.9 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 301), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Variable Declarations (core_var_decl: 40), Function Declarations (func_start: 38)
- `frontend/appflowy_flutter/lib/plugins/ai_chat/application/chat_message_height_manager.dart` (DART) | Magnitude: 68.4 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 109), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 18), Defensive Checks (assert/try/guards) (safety: 15)
- `frontend/appflowy_flutter/lib/startup/tasks/windows.dart` (DART) | Magnitude: 132.36 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Async & Concurrency (concurrency: 38), Function Declarations (func_start: 23)
- `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_plugins/inline_math_equation/inline_math_equation_toolbar_item.dart` (DART) | Magnitude: 6.12 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 9)
- `frontend/appflowy_flutter/lib/plugins/database/board/presentation/widgets/board_column_header.dart` (DART) | Magnitude: 72.06 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 200), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Variable Declarations (core_var_decl: 17), Function Declarations (func_start: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `frontend/rust-lib/lib-infra/src/validator_fn.rs` (RUST) | Magnitude: 9.86 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Documentation Blocks (doc: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Branches & Conditionals (branch: 4)
- `frontend/appflowy_flutter/lib/mobile/presentation/database/card/card_detail/mobile_card_detail_screen.dart` (DART) | Magnitude: 136.66 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 491), Structural Keywords (return/def/void/export) (structural_boundaries: 91), Imports & Includes (import: 35), Calls & Signatures With Arguments (args: 33)
- `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_plugins/image/resizeable_image.dart` (DART) | Magnitude: 95.32 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 256), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Defensive Checks (assert/try/guards) (safety: 32), Closures & Lambdas (closures: 18)
- `frontend/appflowy_flutter/lib/plugins/document/document.dart` (DART) | Magnitude: 57.7 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 168), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Defensive Checks (assert/try/guards) (safety: 26), Imports & Includes (import: 25)
- `frontend/rust-lib/flowy-database2/tests/database/filter_test/advanced_filter_test.rs` (RUST) | Magnitude: 51.76 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 250), Structural Keywords (return/def/void/export) (structural_boundaries: 58), Async & Concurrency (concurrency: 28), Variable Declarations (core_var_decl: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `frontend/appflowy_flutter/lib/startup/tasks/deeplink/login_deeplink_handler.dart` (DART) | Magnitude: 11.82 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Imports & Includes (import: 8), Async & Concurrency (concurrency: 4)
- `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_plugins/columns/simple_columns_block_component.dart` (DART) | Magnitude: 120.92 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 207), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Variable Declarations (core_var_decl: 36), Function Declarations (func_start: 26)
- `frontend/appflowy_flutter/lib/mobile/presentation/search/mobile_search_textfield.dart` (DART) | Magnitude: 74.52 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 176), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 17), Branches & Conditionals (branch: 15)
- `frontend/appflowy_flutter/lib/plugins/database/widgets/cell/desktop_row_detail/desktop_row_detail_text_cell.dart` (DART) | Magnitude: 6.84 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 6), Public / Exported Surface (api: 2)
- `frontend/appflowy_flutter/lib/plugins/base/icon/icon_widget.dart` (DART) | Magnitude: 14.3 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Defensive Checks (assert/try/guards) (safety: 4), Imports & Includes (import: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `frontend/rust-lib/flowy-document/tests/document/document_test.rs` (RUST) | Magnitude: 198.6 | Delta: **0.134** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 168), Structural Keywords (return/def/void/export) (structural_boundaries: 90), Variable Declarations (core_var_decl: 58), snake_case Names (design_snake_case: 47)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `frontend/rust-lib/build-tool/flowy-derive/src/proto_buf/enum_serde.rs` (RUST) | Magnitude: 20.1 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Variable Declarations (core_var_decl: 6), Branches & Conditionals (branch: 5)
- `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_plugins/desktop_toolbar/link/link_hover_menu.dart` (DART) | Magnitude: 278.7 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 535), Structural Keywords (return/def/void/export) (structural_boundaries: 101), Function Declarations (func_start: 54), Variable Declarations (core_var_decl: 52)
- `frontend/appflowy_flutter/lib/plugins/document/presentation/collaborator_avatar_stack.dart` (DART) | Magnitude: 13.48 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Defensive Checks (assert/try/guards) (safety: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 7), UI Components (ui_framework: 4)
- `frontend/appflowy_flutter/lib/shared/icon_emoji_picker/colors.dart` (DART) | Magnitude: 14.14 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Defensive Checks (assert/try/guards) (safety: 5), Public / Exported Surface (api: 5)
- `frontend/appflowy_flutter/lib/mobile/presentation/widgets/flowy_mobile_state_container.dart` (DART) | Magnitude: 23.88 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 89), Defensive Checks (assert/try/guards) (safety: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 11), UI Components (ui_framework: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `frontend/appflowy_flutter/lib/plugins/database/widgets/cell_editor/checklist_cell_editor.dart` (DART) | Magnitude: 151.82 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 381), Structural Keywords (return/def/void/export) (structural_boundaries: 65), Calls & Signatures With Arguments (args: 40), Function Declarations (func_start: 34)
- `frontend/appflowy_flutter/lib/plugins/database/grid/presentation/widgets/header/mobile_grid_header.dart` (DART) | Magnitude: 56.46 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 195), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Imports & Includes (import: 17), Defensive Checks (assert/try/guards) (safety: 14)
- `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_page.dart` (DART) | Magnitude: 221.32 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 499), Structural Keywords (return/def/void/export) (structural_boundaries: 90), Variable Declarations (core_var_decl: 44), Defensive Checks (assert/try/guards) (safety: 40)
- `frontend/appflowy_flutter/lib/plugins/ai_chat/presentation/message/ai_markdown_text.dart` (DART) | Magnitude: 89.3 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 229), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Variable Declarations (core_var_decl: 24), Defensive Checks (assert/try/guards) (safety: 19)
- `frontend/appflowy_flutter/lib/workspace/presentation/settings/shared/document_color_setting_button.dart` (DART) | Magnitude: 87.42 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 346), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Defensive Checks (assert/try/guards) (safety: 38), Function Declarations (func_start: 27)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `frontend/rust-lib/flowy-user/src/services/mod.rs` (RUST) | Magnitude: 20.64 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Private Scope (private/static/_name) (encapsulation: 1)
- `frontend/rust-lib/flowy-ai/src/local_ai/mod.rs` (RUST) | Magnitude: 21.16 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 7)
- `frontend/rust-lib/flowy-database2/src/services/group/mod.rs` (RUST) | Magnitude: 21.24 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 6), Imports & Includes (import: 6), Private Scope (private/static/_name) (encapsulation: 6)
- `frontend/rust-lib/flowy-server/src/local_server/impls/mod.rs` (RUST) | Magnitude: 21.24 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 6), Imports & Includes (import: 6), Private Scope (private/static/_name) (encapsulation: 6)
- `frontend/appflowy_flutter/lib/shared/patterns/file_type_patterns.dart` (DART) | Magnitude: 15.24 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 12), Global State (globals: 12), Variable Declarations (core_var_decl: 12), Immutability (const/readonly/final) (immutability_locks: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `frontend/rust-lib/flowy-folder/src/entities/mod.rs` (RUST) | Magnitude: 26.26 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Public / Exported Surface (api: 11), Imports & Includes (import: 6)
- `frontend/rust-lib/flowy-storage/src/lib.rs` (RUST) | Magnitude: 17.68 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 3)
- `frontend/appflowy_flutter/lib/shared/patterns/common_patterns.dart` (DART) | Magnitude: 15.66 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Global State (globals: 28), Variable Declarations (core_var_decl: 28), camelCase Names (design_camel_case: 15), Immutability (const/readonly/final) (immutability_locks: 14)
- `frontend/rust-lib/flowy-document/tests/assets/html/todo_list.html` (HTML) | Magnitude: 0.01 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Calls & Signatures With Arguments (args: 2), Public / Exported Surface (api: 2), Variable Declarations (core_var_decl: 1)
- `frontend/rust-lib/flowy-database2/tests/database/filter_test/mod.rs` (RUST) | Magnitude: 14.68 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `frontend/appflowy_flutter/lib/workspace/presentation/command_palette/command_palette.dart` (DART) | Magnitude: 119.36 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 275), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Defensive Checks (assert/try/guards) (safety: 33), Function Declarations (func_start: 25)
- `frontend/rust-lib/flowy-storage/src/manager.rs` (RUST) | Magnitude: 468.5 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 719), Structural Keywords (return/def/void/export) (structural_boundaries: 229), Branches & Conditionals (branch: 118), Variable Declarations (core_var_decl: 86)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `frontend/rust-lib/lib-log/src/lib.rs` (RUST) | Magnitude: 30.16 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 98), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Imports & Includes (import: 15), Calls & Signatures With Arguments (args: 9)
- `frontend/rust-lib/flowy-document/tests/parser/json/block_test.rs` (RUST) | Magnitude: 14.6 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 81), Test Assertions (test: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 10)
- `frontend/rust-lib/build-tool/flowy-derive/src/proto_buf/deserialize.rs` (RUST) | Magnitude: 107.12 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 230), Structural Keywords (return/def/void/export) (structural_boundaries: 57), Variable Declarations (core_var_decl: 43), snake_case Names (design_snake_case: 36)
- `frontend/rust-lib/flowy-search/src/document/cloud_search_handler.rs` (RUST) | Magnitude: 55.74 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 138), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Imports & Includes (import: 13), Branches & Conditionals (branch: 11)
- `frontend/appflowy_flutter/lib/plugins/database/grid/presentation/widgets/calculations/calculate_cell.dart` (DART) | Magnitude: 57.86 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 173), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Calls & Signatures With Arguments (args: 16), Imports & Includes (import: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `frontend/rust-lib/flowy-search-pub/src/tantivy_state.rs` (RUST) | Magnitude: 211.2 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 340), Structural Keywords (return/def/void/export) (structural_boundaries: 96), Branches & Conditionals (branch: 64), Variable Declarations (core_var_decl: 63)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `frontend/rust-lib/event-integration-test/tests/sql_test/chat_message_ordering_test.rs` (RUST) | Magnitude: 148.52 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 402), Structural Keywords (return/def/void/export) (structural_boundaries: 136), Variable Declarations (core_var_decl: 91), snake_case Names (design_snake_case: 91)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `frontend/appflowy_flutter/lib/mobile/presentation/base/mobile_view_page.dart` (DART) | Magnitude: 170.92 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 374), Structural Keywords (return/def/void/export) (structural_boundaries: 74), Branches & Conditionals (branch: 38), Imports & Includes (import: 33)
- `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_plugins/link_preview/link_parsers/default_parser.dart` (DART) | Magnitude: 67.46 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Variable Declarations (core_var_decl: 21), Defensive Checks (assert/try/guards) (safety: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 14)
- `frontend/rust-lib/flowy-user/src/user_manager/manager_user_workspace.rs` (RUST) | Magnitude: 534.3 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 693), Structural Keywords (return/def/void/export) (structural_boundaries: 205), Branches & Conditionals (branch: 162), Variable Declarations (core_var_decl: 96)
- `frontend/appflowy_flutter/lib/workspace/application/export/document_exporter.dart` (DART) | Magnitude: 41.74 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Imports & Includes (import: 10), Branches & Conditionals (branch: 8)
- `frontend/appflowy_flutter/lib/plugins/ai_chat/chat_page.dart` (DART) | Magnitude: 26.6 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Imports & Includes (import: 10), Closures & Lambdas (closures: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `frontend/appflowy_flutter/lib/workspace/application/action_navigation/action_navigation_bloc.dart` -> Churn: **100.0%** | Cog Load: 63.8849% | Debt: 0.0%
- `frontend/appflowy_flutter/lib/workspace/application/sidebar/space/space_bloc.dart` -> Churn: **100.0%** | Cog Load: 94.3406% | Debt: 18.137%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `frontend/appflowy_flutter/lib/workspace/application/sidebar/space/space_bloc.dart` -> **Lucas** (100.0% isolated ownership) | Magnitude: 475.5
- `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_plugins/outline/outline_block_component.dart` -> **Lucas** (100.0% isolated ownership) | Magnitude: 169.56
- `frontend/appflowy_flutter/lib/features/share_tab/logic/share_tab_bloc.dart` -> **Lucas** (100.0% isolated ownership) | Magnitude: 130.74
- `frontend/appflowy_flutter/lib/mobile/presentation/search/mobile_search_cell.dart` -> **Lucas** (100.0% isolated ownership) | Magnitude: 62.36

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `frontend/rust-lib/build-tool/flowy-derive/src/proto_buf/mod.rs` -> **Severity: 0.203** (Bridge: 0.002 * Flux: 99.1837%)
- `frontend/rust-lib/event-integration-test/src/lib.rs` -> **Severity: 0.084** (Bridge: 0.0022 * Flux: 37.313%)
- `frontend/rust-lib/build-tool/flowy-codegen/src/protobuf_file/mod.rs` -> **Severity: 0.062** (Bridge: 0.0006 * Flux: 99.9036%)
- `frontend/rust-lib/flowy-database2/src/manager.rs` -> **Severity: 0.055** (Bridge: 0.0011 * Flux: 51.2989%)
- `frontend/rust-lib/flowy-database2/src/services/cell/cell_operation.rs` -> **Severity: 0.051** (Bridge: 0.0005 * Flux: 92.605%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `frontend/rust-lib/build-tool/flowy-derive/src/node/mod.rs` -> **Severity: 3.357** (Embedded: 0.0522 * Error Risk: 64.3137%)
- `frontend/rust-lib/flowy-error/src/errors.rs` -> **Severity: 3.092** (Embedded: 0.0623 * Error Risk: 49.6063%)
- `frontend/rust-lib/build-tool/flowy-ast/src/ctxt.rs` -> **Severity: 3.083** (Embedded: 0.044 * Error Risk: 70.0%)
- `frontend/rust-lib/build-tool/flowy-derive/src/proto_buf/mod.rs` -> **Severity: 2.796** (Embedded: 0.0522 * Error Risk: 53.5654%)
- `frontend/rust-lib/build-tool/flowy-codegen/src/lib.rs` -> **Severity: 2.415** (Embedded: 0.0346 * Error Risk: 69.78%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `frontend/rust-lib/build-tool/flowy-derive/src/lib.rs` -> **Severity: 2943.4** (Blast Radius: 29.434 * Doc Risk: 100.0%)
- `frontend/rust-lib/flowy-error/src/code.rs` -> **Severity: 1433.4** (Blast Radius: 14.334 * Doc Risk: 100.0%)
- `frontend/rust-lib/flowy-error/src/errors.rs` -> **Severity: 1199.6** (Blast Radius: 11.996 * Doc Risk: 100.0%)
- `frontend/rust-lib/build-tool/flowy-ast/src/ctxt.rs` -> **Severity: 882.5** (Blast Radius: 8.825 * Doc Risk: 100.0%)
- `frontend/rust-lib/build-tool/flowy-derive/src/dart_event/mod.rs` -> **Severity: 849.4** (Blast Radius: 8.494 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 112 literal sites + 268 sites through wrappers = 380
- **`panics_and_aborts`:** 217 literal sites + 9 sites through wrappers = 226

- `test` (function, debug_prints, primitive): 262 call sites in 57 files -- `frontend/rust-lib/flowy-database2/src/services/field/type_options/checklist_type_option/checklist_filter.rs`
- `_logOperations` (function, debug_prints, primitive): 4 call sites in 1 files -- `frontend/appflowy_flutter/lib/plugins/document/application/document_diff.dart`
- `stopAndExit` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_plugins/ai/widgets/ai_writer_scroll_wrapper.dart`
- `FolderEventGetCurrentWorkspaceSetting` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `frontend/appflowy_flutter/test/bloc_test/home_test/view_bloc_test.dart`
- `load_asset_content` (function, panics_and_aborts, primitive): 2 call sites in 2 files -- `frontend/rust-lib/flowy-ai/tests/main.rs`
- `prettyPrintJson` (function, debug_prints, primitive): 2 call sites in 1 files -- `frontend/appflowy_flutter/lib/util/json_print.dart`
- `load_text_file_content` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `frontend/rust-lib/event-integration-test/tests/util.rs`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 69510 call pairs -- scoped 20.3%, unique 0.0%, ambiguous 27.8%, external 51.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| dart | 43724 | 15.9% | 0.0% | 34.3% | 49.8% |
| rust | 25509 | 28.0% | 0.0% | 17.0% | 55.0% |
| cpp | 158 | 22.2% | 0.0% | 0.0% | 77.8% |
| ruby | 77 | 1.3% | 0.0% | 0.0% | 98.7% |
| swift | 27 | 11.1% | 0.0% | 0.0% | 88.9% |
| html | 15 | 20.0% | 0.0% | 0.0% | 80.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 2113 source files by call graph, 9 headers by include count, 1263 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `frontend/appflowy_flutter/packages/flowy_svg/lib/src/flowy_svg.dart` | 363 | 568 | 97 |
| `frontend/appflowy_flutter/lib/plugins/document/presentation/editor_plugins/mobile_toolbar_v3/appflowy_mobile_toolbar.dart` | 232 | 309 | 68 |
| `frontend/rust-lib/flowy-error/src/errors.rs` | 89 (+16 possible) | 188 | 304 |
| `frontend/appflowy_flutter/lib/workspace/presentation/widgets/dialogs.dart` | 84 (+12 possible) | 119 | 147 |
| `frontend/rust-lib/lib-infra/src/priority_task/queue.rs` | 67 | 115 | 132 |

| Header | Files that include it |
|---|---|
| `frontend/appflowy_flutter/linux/my_application.h` | 2 |
| `frontend/appflowy_flutter/windows/runner/flutter_window.h` | 2 |
| `frontend/appflowy_flutter/windows/runner/utils.h` | 2 |
| `frontend/appflowy_flutter/windows/runner/win32_window.h` | 2 |
| `frontend/appflowy_flutter/windows/runner/resource.h` | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| collab_database | 133 | 634 | 0 |
| uuid | 125 | 125 | 0 |
| tracing | 111 | 244 | 0 |
| tokio | 76 | 131 | 0 |
| async_trait | 43 | 43 | 0 |
| serde_json | 41 | 50 | 0 |
| collab_entity | 40 | 51 | 0 |
| collab_folder | 37 | 92 | 0 |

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
