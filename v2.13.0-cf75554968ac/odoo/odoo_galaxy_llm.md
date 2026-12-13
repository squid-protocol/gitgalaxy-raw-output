# ARCHITECTURAL_BRIEF: odoo
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/odoo/odoo.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 23364 analyzed artifact(s), 1864317 LOC.
- **Load-bearing artifact:** `odoo/http.py` -- 1970 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `addons/web/static/lib/ace/ace.js` -- pulls in 109 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `addons/web/static/lib/ace/ace.js` at magnitude 26439.44 (structural weight, not risk).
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
| Total Artifacts | 46701 |
| Analyzed Artifacts (Scanned) | 23364 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 23337 |
| Total LOC | 1864317 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 50.0% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.559 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1434 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.9896 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1314 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 8218 | 840107 | 35.2% |
| XML | 6237 | 495 | 26.7% |
| JAVASCRIPT | 5704 | 899800 | 24.4% |
| MARKDOWN | 1052 | 0 | 4.5% |
| CSS | 1032 | 56503 | 4.4% |
| CSV | 848 | 47966 | 3.6% |
| TYPESCRIPT | 73 | 2394 | 0.3% |
| SQLITE | 70 | 265 | 0.3% |
| JSON | 51 | 14904 | 0.2% |
| PLAINTEXT | 41 | 10 | 0.2% |
| SHELL | 18 | 694 | 0.1% |
| HTML | 14 | 942 | 0.1% |
| POSTGRESQL | 5 | 220 | 0.0% |
| MAKEFILE | 1 | 17 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 23352 |
| unknown | unknown | 10 |
| utf-8 | bom | 2 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 48%, Declarative / Non-Code 13%, Encapsulated Accessors Files 8%, Large Core Modules 7%, Callbacks & Closures Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 22189 | 95.0% |
| Unknown | 10 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1083 | 4.6% |
| Static: Minified & Vendor Opaque Mass | 82 | 0.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 23337*

**Composition by Extension & Reason:**
- `.po`: 19646x Excluded (Unsupported Extension: '.po')
- `.png`: 1344x Excluded (Explicitly Denied Extension: '.png'), 1x Excluded (Explicitly Denied Extension: '.PNG')
- `.pot`: 565x Excluded (Unsupported Extension: '.pot')
- `.jpg`: 436x Excluded (Explicitly Denied Extension: '.jpg')
- `.bcmap`: 168x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.py`: 50x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Zero-Density Threshold (LOC: 63, Signals: 0), 2x Excluded (Machine-Generated Source Code Signature: 19 LOC)
- `.ftl`: 111x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.scss`: 93x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Excluded (ignored directory: debug), 1x Excluded (Saturation: Line 17 exceeds 500 chars)
- `.ttf`: 96x Excluded (Explicitly Denied Extension: '.ttf')
- `.webp`: 93x Excluded (Explicitly Denied Extension: '.webp')
- `.xml`: 7x Excluded (ignored directory: debug), 6x Excluded (Saturation: Line 2 exceeds 500 chars), 2x Excluded (Saturation: Line 11 exceeds 500 chars)
- `.js`: 49x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 16x Excluded (ignored directory: debug), 1x Excluded (Saturation: Line 17 exceeds 500 chars)
- `.svg`: 65x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Embedded Array/Matrix Payload: 6122 commas in 663 LOC), 1x Excluded (Static Asset Blob without Intent: 2008 LOC)
- `.pdf`: 51x Excluded (Explicitly Denied Extension: '.pdf')
- `no_extension`: 20x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 19x Unsupported Format (.undeterminable), 5x Excluded (Saturation: Line 1 exceeds 500 chars)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 12.5 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 93.6 | 25.9 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 6.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.6 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 12.2 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 10.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 24.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 93.4 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 15.4 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.3 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 35.7 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 10728 | 2383 | 1 | `odoo/addons/base/tests/test_groups.py` |
| cleanup | 12474 | 2355 | 1 | `addons/hr_holidays/tests/test_accrual_allocations.py` |
| guards | 35784 | 5422 | 3 | `addons/mail/static/lib/odoo_sfu/odoo_sfu.js` |
| danger | 12249 | 2579 | 1 | `addons/mail/static/lib/odoo_sfu/odoo_sfu.js` |
| concurrency | 81805 | 2927 | 2 | `addons/web/static/tests/views/list/list_view.test.js` |
| connectivity | 56320 | 9363 | 6 | `addons/website_sale/static/src/scss/product_tile.scss` |
| io | 8606 | 1981 | 0 | `addons/pos_loyalty/tests/test_frontend.py` |
| crypto | 173 | 93 | 0 | `odoo/addons/base/models/ir_mail_server.py` |
| ipc | 291 | 90 | 0 | `addons/website_google_map/static/src/lib/markerclusterer.js` |
| time | 8144 | 1124 | 0 | `addons/calendar/tests/test_event_recurrence.py` |
| serialization | 2278 | 822 | 0 | `odoo/addons/base/tests/test_views.py` |
| regex | 3864 | 832 | 0 | `addons/web/static/lib/ace/ace.js` |
| events | 3889 | 1014 | 0 | `addons/mail/static/lib/odoo_sfu/odoo_sfu.js` |
| tests | 117943 | 2857 | 4 | `addons/web/static/tests/views/list/list_view.test.js` |
| docs | 27527 | 4704 | 2 | `addons/web/static/lib/luxon/luxon.js` |
| debt | 5486 | 1431 | 0 | `addons/html_editor/static/tests/paste.test.js` |
| mutation | 532236 | 11098 | 46 | `addons/web/static/lib/ace/ace.js` |
| dead_code | 8628 | 3023 | 1 | `addons/web/static/lib/ace/ace.js` |
| credential | 314 | 149 | 0 | `addons/auth_passkey/tests/test_passkey_demo.py` |
| threat | 454 | 56 | 0 | `addons/web/static/src/core/emoji_picker/emoji_data.js` |
| ml_ai | 123 | 25 | 0 | `addons/web/static/src/views/fields/statusbar/statusbar_field.scss` |
| ui | 18533 | 2220 | 0 | `addons/mail/static/src/discuss/call/common/rtc_service.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `addons/pos_loyalty/tests/test_frontend.py` (Hits: 160)
- `odoo/addons/test_orm/tests/test_fields.py` (Hits: 154)
- `addons/website_slides/tests/test_security.py` (Hits: 129)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **http.py** (`odoo/http.py`) — 1970 inbound connections
2. **common.py** (`odoo/tests/common.py`) — 1689 inbound connections
3. **exceptions.py** (`odoo/exceptions.py`) — 1399 inbound connections
4. **fields_relational.py** (`odoo/orm/fields_relational.py`) — 1379 inbound connections
5. **__init__.py** (`odoo/tests/__init__.py`) — 1216 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **ace.js** (`addons/web/static/lib/ace/ace.js`) — 109 outbound dependencies
2. **__init__.py** (`odoo/addons/base/tests/__init__.py`) — 82 outbound dependencies
3. **plugin_sets.js** (`addons/html_editor/static/src/plugin_sets.js`) — 79 outbound dependencies
4. **__init__.py** (`addons/account/tests/__init__.py`) — 69 outbound dependencies
5. **common.py** (`odoo/tests/common.py`) — 66 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `lamejs` **(I/O & Config Routines)** (@ `addons/mail/static/lib/lame/lame.js`) -> Impact: **2751.8** | LOC: 15516
  * *Intent:* /** * lamejs, a Javascript mp3 encoder library * V.1.2.1 * https://github.com/zhuker/lamejs/blob/master/LICENSE */
- `makeActionManager` **(Many-Argument Workhorses)** (@ `addons/web/static/src/webclient/actions/action_service.js`) -> Impact: **710.5** | LOC: 1739
- `PsyModel` **(I/O & Config Routines)** (@ `addons/mail/static/lib/lame/lame.js`) -> Impact: **594.0** | LOC: 2661
  * *Intent:* */ //package mp3; //import java.util.Arrays;
- `DateTime` **(Compute Cores)** (@ `addons/web/static/lib/luxon/luxon.js`) -> Impact: **501.7** | LOC: 2284
  * *Intent:* * * Configuration properties that effect how output strings are formatted, such as `locale`, `numberingSystem`, and `outputCalendar`. * * Here is a br...
- `TextInput` **(Many-Argument Workhorses)** (@ `addons/web/static/lib/ace/ace.js`) -> Impact: **431.0** | LOC: 688
- `createRelatedModels` **(Many-Argument Workhorses)** (@ `addons/point_of_sale/static/src/app/models/related_models/index.js`) -> Impact: **430.5** | LOC: 890
- `Lame` **(I/O & Config Routines)** (@ `addons/mail/static/lib/lame/lame.js`) -> Impact: **413.4** | LOC: 1827
- `createDOMPurify` **(I/O & Config Routines)** (@ `addons/web/static/lib/dompurify/DOMpurify.js`) -> Impact: **364.9** | LOC: 1259
- `Quantize` **(I/O & Config Routines)** (@ `addons/mail/static/lib/lame/lame.js`) -> Impact: **340.6** | LOC: 1432
  * *Intent:* * * You should have received a copy of the GNU Lesser General Public * License along with this library; if not, write to the * Free Software Foundatio...
- `L3psycho_anal_ns` **(Many-Argument Workhorses)** (@ `addons/mail/static/lib/lame/lame.js`) -> Impact: **290.8** | LOC: 376

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `addons/account/models` | 55 | 32594.86 | 45.9% | 2.1% |
| `odoo/addons/base/models` | 48 | 28128.98 | 45.33% | 4.63% |
| `addons/web/static/lib/ace` | 6 | 27816.62 | 61.98% | 20.46% |
| `odoo/orm` | 23 | 20590.46 | 44.87% | 10.9% |
| `addons/mail/static/lib/lame` | 1 | 19808.46 | 70.29% | 11.12% |
| `addons/mail/models` | 62 | 18249.14 | 42.41% | 5.59% |
| `addons/web/static/tests/views/fields` | 69 | 18096.32 | 45.27% | 0.0% |
| `addons/stock/models` | 26 | 16414.58 | 45.79% | 3.09% |
| `addons/l10n_es_edi_tbai/demo/certificates` | 3 | 15000.0 | 0.0% | 0.0% |
| `addons/account/tests` | 70 | 14235.44 | 9.38% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `addons/product/report/product_label_report.py` -> **100.0%** Exposure
- `addons/test_mail_sms/models/test_mail_sms_models.py` -> **100.0%** Exposure
- `odoo/tools/pdf/_pypdf.py` -> **100.0%** Exposure
- `addons/im_livechat/static/src/core/common/thread_actions_patch.js` -> **100.0%** Exposure
- `addons/mail/static/src/discuss/call/common/thread_actions.js` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `addons/account/controllers/download_docs.py` -> **100.0%** Exposure
- `addons/account/controllers/portal.py` -> **100.0%** Exposure
- `addons/account/models/account_account.py` -> **100.0%** Exposure
- `addons/account/models/account_account_tag.py` -> **100.0%** Exposure
- `addons/account/models/account_analytic_line.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `addons/html_editor/static/tests/paste.test.js` -> **0** Orphaned Functions | **192** Duplicates
- `addons/web/static/lib/ace/ace.js` -> **135** Orphaned Functions | **55** Duplicates
- `addons/mail/static/lib/odoo_sfu/odoo_sfu.js` -> **24** Orphaned Functions | **106** Duplicates
- `addons/html_editor/static/tests/format/remove_format.test.js` -> **0** Orphaned Functions | **123** Duplicates
- `addons/html_editor/static/tests/list/delete_backward.test.js` -> **0** Orphaned Functions | **109** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `addons/payment_flutterwave/tests/common.py` -> **100.0%** Exposure
- `addons/website_crm/tests/test_crm_lead_merge.py` -> **100.0%** Exposure
- `addons/payment/views/express_checkout_templates.xml` -> **100.0%** Exposure
- `addons/website_slides/data/website_data.xml` -> **100.0%** Exposure
- `addons/web/static/tests/core/file_model.test.js` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `532` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `41277` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `addons/web/static/lib/ace/ace.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 12.129)
- **Top Global Matches:** file_cluster_4: 12.129, file_cluster_15: 14.166, file_cluster_10: 14.909
- **Magnitude:** 26439.44 | **LOC:** 21443 | **CtrlFlow:** 25.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **109**; blast radius 0.051; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.0%)
- **Documentation Coverage:** 94.0635% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TextInput` **(Many-Argument Workhorses)** (Impact: 431.0)
  * `Folding` **(Compute Cores)** (Impact: 265.4)
  * `CstyleBehaviour` **(Compute Cores)** (Impact: 197.4)
  * `addTouchListeners` **(Compute Cores)** (Impact: 157.2)
  * `renderCell` **(Many-Argument Workhorses)** (Impact: 152.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 44 instances
* *Amplified Cascading Flux:* 3583 instances
* *Async & Concurrency (weighted view):* 287
* *State Mutation (weighted view):* 12256
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3952`, Structural Keywords (return/def/void/export) `structural_boundaries: 4653`, Calls & Signatures With Arguments `args: 2047`, Function Declarations `func_start: 1656`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 5090`, TODO / Stub Markers `planned_debt: 20`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 55`, Unreferenced Definitions `unreferenced_by_name: 135`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 263`, Async & Concurrency `concurrency: 67`, Imports & Includes `import: 246`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 73`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 64`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.051
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.000178
  * `Imports (Out-Degree: 4):` lang, oop, range, token_iterator, behaviour, clipboard, config, hash_handler...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `addons/mail/static/lib/lame/lame.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.772)
- **Top Global Matches:** file_cluster_6: 9.772, file_cluster_4: 14.243, file_cluster_8: 15.217
- **Magnitude:** 19808.46 | **LOC:** 15525 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.3%)
- **Documentation Coverage:** 62.4138% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lamejs` **(I/O & Config Routines)** (Impact: 2751.8)
    * *Intent:* /** * lamejs, a Javascript mp3 encoder library * V.1.2.1 * https://github.com/zhuker/lamejs/blob/mas...
  * `PsyModel` **(I/O & Config Routines)** (Impact: 594.0)
    * *Intent:* */ //package mp3; //import java.util.Arrays;
  * `Lame` **(I/O & Config Routines)** (Impact: 413.4)
  * `Quantize` **(I/O & Config Routines)** (Impact: 340.6)
    * *Intent:* * * You should have received a copy of the GNU Lesser General Public * License along with this libra...
  * `L3psycho_anal_ns` **(Many-Argument Workhorses)** (Impact: 290.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2472 instances
* *State Mutation (weighted view):* 8929
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1799`, Structural Keywords (return/def/void/export) `structural_boundaries: 1756`, Calls & Signatures With Arguments `args: 284`, Function Declarations `func_start: 284`
* *Risk/State:* State Mutation `state_mutation: 3985`, Commented-Out Code `dead_code: 59`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 309`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.02
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `addons/web/static/lib/Chart/Chart.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 10.077)
- **Top Global Matches:** file_cluster_15: 10.077, file_cluster_16: 11.339, file_cluster_4: 11.351
- **Magnitude:** 13052.94 | **LOC:** 14947 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); blast radius 0.075; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (70.6%), Guard Balance (formerly Safety Score) (67.3%), Debt Markers (formerly Tech Debt) (17.9%)
- **Documentation Coverage:** 89.1442% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `drawPointLegend` **(Many-Argument Workhorses)** (Impact: 99.5)
    * *Intent:* // eslint-disable-next-line complexity
  * `_computeLabelItems` **(Compute Cores)** (Impact: 93.1)
  * `updateElements` **(Many-Argument Workhorses)** (Impact: 46.6)
  * `generateTicks$1` **(I/O & Config Routines)** (Impact: 45.0)
  * `_computeGridLineItems` **(Compute Cores)** (Impact: 42.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 1495 instances
* *Async & Concurrency (weighted view):* 25
* *State Mutation (weighted view):* 5206
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1932`, Structural Keywords (return/def/void/export) `structural_boundaries: 1963`, Calls & Signatures With Arguments `args: 1366`, Function Declarations `func_start: 1215`, Class / Struct Declarations `class_start: 40`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 2216`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 20`, Unreferenced Definitions `unreferenced_by_name: 42`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 101`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.075
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000178
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `addons/mail/static/lib/odoo_sfu/odoo_sfu.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.438)
- **Top Global Matches:** file_cluster_4: 8.438, file_cluster_12: 9.235, file_cluster_15: 10.265
- **Magnitude:** 8523.0 | **LOC:** 13833 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 0.082; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Concurrency Surface (formerly Concurrency) (99.8%), Debt Markers (formerly Tech Debt) (80.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 68.7671% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Compute Cores)** (Impact: 91.6)
  * `getExtendedRtpCapabilities` **(Many-Argument Workhorses)** (Impact: 65.3)
    * *Intent:* /** * Generate extended RTP capabilities for sending and receiving. * * Resulting codecs keep order ...
  * `requireMs` **(Compute Cores)** (Impact: 62.1)
  * `setup` **(Compute Cores)** (Impact: 60.9)
    * *Intent:* /** * This is the common logic for both the Node.js and web browser * implementations of `debug()`. ...
  * `parse` **(Compute Cores)** (Impact: 55.1)
    * *Intent:* /** * Parse the given `str` and return milliseconds. * */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 143 instances
* *Amplified Cascading Flux:* 739 instances
* *Async & Concurrency (weighted view):* 1244
* *State Mutation (weighted view):* 2805
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1586`, Structural Keywords (return/def/void/export) `structural_boundaries: 1630`, Calls & Signatures With Arguments `args: 920`, Function Declarations `func_start: 688`, Class / Struct Declarations `class_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 139`, State Mutation `state_mutation: 1327`, Commented-Out Code `dead_code: 10`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 8`, Duplicated Logic `duplicate_logic: 106`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 46`, Async & Concurrency `concurrency: 529`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 318`, Documentation Blocks `doc: 252`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 96`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.082
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.00075
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `odoo/orm/models.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.917)
- **Top Global Matches:** file_cluster_6: 7.917, file_cluster_4: 9.807, file_cluster_12: 16.542
- **Magnitude:** 7636.62 | **LOC:** 7128 | **CtrlFlow:** 36.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **87** in-repo importer(s); it depends on **45**; blast radius 12.803; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.9%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (63.5%)
- **Documentation Coverage:** 35.443% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_export_rows` **(Many-Argument Workhorses)** (Impact: 168.1)
    * *Intent:* """ Export fields of the records in ``self``. :param list fields: list of lists of fields to travers...
  * `_read_grouping_sets` **(Many-Argument Workhorses)** (Impact: 150.1)
  * `read_group` **(Many-Argument Workhorses)** (Impact: 127.0)
    * *Intent:* """Deprecated - Get the list of records in list view grouped by the given ``groupby`` fields. :param...
  * `_update_field_translations` **(Many-Argument Workhorses)** (Impact: 110.8)
  * `_read_group_fill_temporal` **(Many-Argument Workhorses)** (Impact: 110.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1108 instances
* *State Mutation (weighted view):* 3474
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1258`, Structural Keywords (return/def/void/export) `structural_boundaries: 834`, Calls & Signatures With Arguments `args: 273`, Function Declarations `func_start: 240`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 88`, State Mutation `state_mutation: 1258`, TODO / Stub Markers `planned_debt: 21`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 148`, Imports & Includes `import: 49`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 148`, Documentation Blocks `doc: 188`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.803
  * `Betweenness (structural):` 0.000303 | `Closeness (structural):` 0.114041
  * `Imports (Out-Degree: 29):` .commands, .decorators, .domains, .environments, .fields, .fields_misc, .fields_properties, .fields_relational...
  * `Imported By (In-Degree: 87):` (Excluded from Brief to save tokens)

### `addons/web/static/lib/luxon/luxon.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 11.255)
- **Top Global Matches:** file_cluster_12: 11.255, file_cluster_4: 11.69, file_cluster_15: 13.151
- **Magnitude:** 7117.08 | **LOC:** 8607 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.6%), Complexity Load (formerly Cognitive Load) (52.1%)
- **Documentation Coverage:** 44.1467% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DateTime` **(Compute Cores)** (Impact: 501.7)
    * *Intent:* * * Configuration properties that effect how output strings are formatted, such as `locale`, `number...
  * `Duration` **(Compute Cores)** (Impact: 207.9)
    * *Intent:* /** * * Here is a brief overview of commonly used methods and getters in Duration: * * * There's are...
  * `Interval` **(Compute Cores)** (Impact: 168.8)
    * *Intent:* /** * * Here is a brief overview of the most commonly used methods and getters in Interval: * */
  * `formatDateTimeFromString` **(Compute Cores)** (Impact: 167.4)
  * `Formatter` **(Compute Cores)** (Impact: 140.5)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 688 instances
* *State Mutation (weighted view):* 2271
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1069`, Structural Keywords (return/def/void/export) `structural_boundaries: 1523`, Calls & Signatures With Arguments `args: 625`, Function Declarations `func_start: 937`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 151`, State Mutation `state_mutation: 895`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 31`
* *Architecture:* Public / Exported Surface `api: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 354`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.02
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `addons/account/models/account_move.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.967)
- **Top Global Matches:** file_cluster_4: 6.967, file_cluster_16: 9.566, file_cluster_12: 10.148
- **Magnitude:** 7042.76 | **LOC:** 7257 | **CtrlFlow:** 28.2% | **Authorship Centralization:** 37.5%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **22**; blast radius 0.05; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (64.8%)
- **Documentation Coverage:** 73.9209% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_post` **(Many-Argument Workhorses)** (Impact: 145.0)
    * *Intent:* """Post/Validate the documents. Posting the documents will give it a number, and check that the docu...
  * `_sync_tax_lines` **(Many-Argument Workhorses)** (Impact: 115.8)
  * `write` **(Compute Cores)** (Impact: 107.3)
  * `_sync_dynamic_line` **(Many-Argument Workhorses)** (Impact: 105.3)
  * `_prepare_invoice_aggregated_taxes` **(Many-Argument Workhorses)** (Impact: 71.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 933 instances
* *State Mutation (weighted view):* 3209
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1059`, Structural Keywords (return/def/void/export) `structural_boundaries: 844`, Calls & Signatures With Arguments `args: 505`, Function Declarations `func_start: 380`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, State Mutation `state_mutation: 1343`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 172`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 106`, Resource Cleanup (close/free/dispose) `cleanup: 35`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000279
  * `Imports (Out-Degree: 26):` ast, calendar, collections, contextlib, datetime, dateutil.relativedelta, hashlib, json...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `addons/web/static/tests/views/list/list_view.test.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.411)
- **Top Global Matches:** file_cluster_10: 7.411, file_cluster_15: 8.48, file_cluster_11: 8.696
- **Magnitude:** 6683.62 | **LOC:** 19560 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 0.02; role: Isolated/Orphan
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.3%), Guard Balance (formerly Safety Score) (42.5%)
- **Documentation Coverage:** 99.0196% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `clickFieldDropdownItem` **(Compute Cores)** (Impact: 10.8)
  * `selectMany2xItem` **(Compute Cores)** (Impact: 5.6)
  * `getItem` **(Compute Cores)** (Impact: 4.7)
  * `clickControlPanelAction` **(Compute Cores)** (Impact: 4.6)
  * `toggleMultiCurrencyPopover` **(Compute Cores)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 420 instances
* *Amplified Cascading Flux:* 145 instances
* *Async & Concurrency (weighted view):* 5369
* *State Mutation (weighted view):* 774
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 153`, Structural Keywords (return/def/void/export) `structural_boundaries: 3606`, Calls & Signatures With Arguments `args: 878`, Function Declarations `func_start: 102`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* State Mutation `state_mutation: 484`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 5`, Duplicated Logic `duplicate_logic: 38`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 5`, Async & Concurrency `concurrency: 3269`, Imports & Includes `import: 19`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 3303`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.02
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` hoot, owl, view_test_helpers, datetime_test_helpers, web_test_helpers, currency, domain, localization...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `addons/web/static/tests/views/fields/one2many_field.test.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.898)
- **Top Global Matches:** file_cluster_10: 6.898, file_cluster_15: 8.396, file_cluster_11: 8.674
- **Magnitude:** 5657.5 | **LOC:** 13723 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.02; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (76.1%), Guard Balance (formerly Safety Score) (47.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `turtles` **(State Mutators)** (Impact: 7.7)
  * `turtles` **(I/O & Config Routines)** (Impact: 7.4)
  * `product_id` **(State Mutators)** (Impact: 6.0)
  * `partnerOnchange` **(I/O & Config Routines)** (Impact: 5.7)
  * `validationHandler` **(Parameter Forwarders)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 516 instances
* *Amplified Cascading Flux:* 143 instances
* *Async & Concurrency (weighted view):* 4246
* *State Mutation (weighted view):* 945
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 111`, Structural Keywords (return/def/void/export) `structural_boundaries: 1964`, Calls & Signatures With Arguments `args: 621`, Function Declarations `func_start: 123`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 659`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 50`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 2`, Async & Concurrency `concurrency: 1666`, Imports & Includes `import: 12`
* *Defense:* Test Assertions `test: 1521`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.02
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` hoot, hoot-dom, hoot-mock, owl, datetime_test_helpers, web_test_helpers, browser, registry...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `addons/web/static/lib/qunit/qunit-2.9.1.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.548)
- **Top Global Matches:** file_cluster_4: 8.548, file_cluster_15: 12.228, file_cluster_12: 12.479
- **Magnitude:** 5654.66 | **LOC:** 6613 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.092; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (97.8%), Complexity Load (formerly Cognitive Load) (96.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `diff` **(I/O & Config Routines)** (Impact: 239.1)
    * *Intent:* * https://www.apache.org/licenses/LICENSE-2.0 * * Unless required by applicable law or agreed to in ...
  * `Assert` **(I/O & Config Routines)** (Impact: 83.9)
  * `diffBisect` **(Many-Argument Workhorses)** (Impact: 82.0)
    * *Intent:* /** * Find the 'middle snake' of a diff, split the problem in two * and return the recursively const...
  * `diffCleanupMerge` **(Compute Cores)** (Impact: 51.0)
    * *Intent:* /** * Reorder and merge like edit sections. Merge equalities. * Any edit section can move as long as...
  * `rejects` **(Many-Argument Workhorses)** (Impact: 48.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 51 instances
* *Amplified Cascading Flux:* 822 instances
* *Async & Concurrency (weighted view):* 326
* *State Mutation (weighted view):* 2685
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 794`, Structural Keywords (return/def/void/export) `structural_boundaries: 673`, Calls & Signatures With Arguments `args: 368`, Function Declarations `func_start: 355`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, Process Exit, Eval & Shell Execution `high_risk_execution: 25`, State Mutation `state_mutation: 1041`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 45`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 71`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 45`, Test Assertions `test: 17`, Locks & Synchronization `sync_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.092
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000624
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `addons/web/static/lib/owl/owl.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.529)
- **Top Global Matches:** file_cluster_4: 7.529, file_cluster_15: 8.953, file_cluster_12: 9.712
- **Magnitude:** 5587.36 | **LOC:** 6341 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **169** in-repo importer(s); blast radius 3.933; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.0%)
- **Documentation Coverage:** 85.3357% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compileTDomNode` **(Many-Argument Workhorses)** (Impact: 116.6)
  * `parseDOMNode` **(Many-Argument Workhorses)** (Impact: 80.2)
  * `parseComponent` **(Many-Argument Workhorses)** (Impact: 75.4)
  * `buildTree` **(Many-Argument Workhorses)** (Impact: 72.9)
  * `compileComponent` **(Compute Cores)** (Impact: 65.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 21 instances
* *Amplified Cascading Flux:* 611 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Async & Concurrency (weighted view):* 139
* *State Mutation (weighted view):* 2120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1021`, Structural Keywords (return/def/void/export) `structural_boundaries: 921`, Calls & Signatures With Arguments `args: 476`, Function Declarations `func_start: 398`, Class / Struct Declarations `class_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 898`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 15`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 41`, Async & Concurrency `concurrency: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 51`, Test Assertions `test: 7`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.933
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.010599
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 169):` (Excluded from Brief to save tokens)

### `addons/mail/models/mail_thread.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.316)
- **Top Global Matches:** file_cluster_6: 5.316, file_cluster_4: 10.708, file_cluster_8: 14.406
- **Magnitude:** 5181.88 | **LOC:** 5097 | **CtrlFlow:** 32.3% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **28**; blast radius 0.022; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.1%), Complexity Load (formerly Cognitive Load) (51.6%)
- **Documentation Coverage:** 40.113% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `message_post` **(Many-Argument Workhorses)** (Impact: 191.2)
    * *Intent:* # ------------------------------------------------------------ # MESSAGE POST MAIN # ---------------...
  * `message_route` **(Many-Argument Workhorses)** (Impact: 119.0)
    * *Intent:* """ Attempt to figure out the correct target model, thread_id, custom_values and user_id to use for ...
  * `_process_attachments_for_post` **(Many-Argument Workhorses)** (Impact: 103.1)
    * *Intent:* """ Preprocess attachments for MailTread.message_post() or MailMail.create(). Purpose is to * transf...
  * `message_notify` **(Many-Argument Workhorses)** (Impact: 100.3)
  * `_notify_get_recipients` **(Many-Argument Workhorses)** (Impact: 80.3)
    * *Intent:* """ Compute recipients to notify based on subtype and followers. This method returns data structured...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 713 instances
* *State Mutation (weighted view):* 2286
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 712`, Structural Keywords (return/def/void/export) `structural_boundaries: 403`, Calls & Signatures With Arguments `args: 153`, Function Declarations `func_start: 139`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 860`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 35`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 52`, Documentation Blocks `doc: 104`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.022
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000119
  * `Imports (Out-Degree: 20):` ast, base64, collections, collections.abc, datetime, dateutil, email, email.message...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `addons/spreadsheet/static/lib/chartjs-chart-geo/chartjs-chart-geo.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.691)
- **Top Global Matches:** file_cluster_15: 8.691, file_cluster_4: 8.996, file_cluster_12: 9.579
- **Magnitude:** 5032.14 | **LOC:** 5323 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.02; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `clipRectangle` **(Many-Argument Workhorses)** (Impact: 130.8)
    * *Intent:* // TODO Use d3-polygon’s polygonContains here for the ring check? // TODO Eliminate duplicate buffer...
  * `clipLine` **(Many-Argument Workhorses)** (Impact: 106.1)
  * `clipCircle` **(Compute Cores)** (Impact: 77.8)
  * `clipRejoin` **(Many-Argument Workhorses)** (Impact: 52.6)
    * *Intent:* // A generalized polygon clipping algorithm: given a polygon that has been cut // into its visible l...
  * `point` **(Compute Cores)** (Impact: 45.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 525 instances
* *State Mutation (weighted view):* 1959
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 717`, Structural Keywords (return/def/void/export) `structural_boundaries: 935`, Calls & Signatures With Arguments `args: 604`, Function Declarations `func_start: 528`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 909`, TODO / Stub Markers `planned_debt: 8`, Duplicated Logic `duplicate_logic: 24`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.02
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` chart.js, helpers
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `addons/account/models/account_tax.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.107)
- **Top Global Matches:** file_cluster_6: 7.107, file_cluster_4: 7.211, file_cluster_12: 14.536
- **Magnitude:** 5028.66 | **LOC:** 5075 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 0.021; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (61.0%)
- **Documentation Coverage:** 60.0962% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_tax_details` **(Many-Argument Workhorses)** (Impact: 126.0)
  * `_reduce_base_lines_to_target_amount` **(Many-Argument Workhorses)** (Impact: 125.3)
  * `_get_tax_totals_summary` **(Many-Argument Workhorses)** (Impact: 121.8)
    * *Intent:* # ------------------------------------------------------------------------- # TAX TOTALS SUMMARY # -...
  * `_add_and_round_raw_gross_total_excluded_and_discount` **(Many-Argument Workhorses)** (Impact: 79.4)
  * `_add_accounting_data_to_base_line_tax_details` **(Many-Argument Workhorses)** (Impact: 73.8)
    * *Intent:* """ Add all informations about repartition lines to base_line['tax_details']['taxes_data']. Consider...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 763 instances
* *State Mutation (weighted view):* 2588
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 664`, Structural Keywords (return/def/void/export) `structural_boundaries: 318`, Calls & Signatures With Arguments `args: 180`, Function Declarations `func_start: 140`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 44`, State Mutation `state_mutation: 1062`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 71`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 76`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.021
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 5.7e-05
  * `Imports (Out-Degree: 20):` ast, collections, collections.abc, copy, markupsafe, math, odoo, odoo.exceptions...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `addons/account_peppol/tools/private_key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.02
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `addons/iot_box_image/overwrite_after_init/etc/ssl/private/nginx-cert.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.02
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `addons/l10n_es_edi_facturae/demo/certificate_demo.pfx` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.02
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `addons/l10n_es_edi_sii/demo/certificates/aeat_1234.p12` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.02
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `addons/l10n_es_edi_tbai/demo/certificates/Bizkaia-IZDesa2025.p12` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.02
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `addons/l10n_es_edi_tbai/demo/certificates/araba_1234.p12` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.02
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `addons/l10n_es_edi_tbai/demo/certificates/gipuzkoa_Iz3np32024.p12` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.02
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `addons/l10n_es_edi_verifactu/demo/certificates/Certificado_PF_99999910G_CERTIFICADO_FISICA_PRUEBAS_5_Pre.pfx` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.02
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `addons/l10n_es_edi_verifactu/demo/certificates/Certificado_RPJ_A39200019_CERTIFICADO_ENTIDAD_PRUEBAS_5_Pre.p12` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.02
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `addons/l10n_it_edi/data/pkey.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.02
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `addons/web/static/tests/views/kanban/kanban_view.test.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.747)
- **Top Global Matches:** file_cluster_10: 6.747, file_cluster_11: 8.153, file_cluster_15: 8.287
- **Magnitude:** 4501.94 | **LOC:** 15026 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 0.02; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (44.0%), Mutation Surface (formerly State Flux) (36.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createFileInput` **(Callbacks & Closures)** (Impact: 4.7)
  * `toggleMultiCurrencyPopover` **(Compute Cores)** (Impact: 4.6)
  * `onChange` **(Callbacks & Closures)** (Impact: 3.1)
  * `mockPost` **(Callbacks & Closures)** (Impact: 3.1)
  * `onChange` **(Callbacks & Closures)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 376 instances
* *Amplified Cascading Flux:* 62 instances
* *Async & Concurrency (weighted view):* 3620
* *State Mutation (weighted view):* 535
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 2098`, Calls & Signatures With Arguments `args: 605`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* State Mutation `state_mutation: 411`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 17`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 1`, Async & Concurrency `concurrency: 1740`, Imports & Includes `import: 21`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 2052`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.02
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` hoot, hoot-dom, hoot-mock, owl, condition_tree_editor_test_helpers, web_test_helpers, browser, currency...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `addons/product/models/ir_attachment.py` (PYTHON) | Magnitude: 18.9 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Branches & Conditionals (branch: 3), State Mutation (state_mutation: 3)
- `addons/web/static/lib/hoot/core/fixture.js` (JAVASCRIPT) | Magnitude: 117.74 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 126), Structural Keywords (return/def/void/export) (structural_boundaries: 29), State Mutation (state_mutation: 19), Calls & Signatures With Arguments (args: 17)
- `addons/hr_recruitment_skills/static/src/components/search_job_applicant_menu/search_job_applicant_menu.js` (JAVASCRIPT) | Magnitude: 14.92 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Variable Declarations (core_var_decl: 6), Imports & Includes (import: 5)
- `addons/website_slides/static/src/slide_category_list_renderer.js` (JAVASCRIPT) | Magnitude: 57.26 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Calls & Signatures With Arguments (args: 12), Branches & Conditionals (branch: 9)
- `addons/mail/static/src/core/web/mail_composer_template_selector.js` (JAVASCRIPT) | Magnitude: 55.26 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 23), UI Components (ui_framework: 15), Async & Concurrency (concurrency: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `addons/website/static/src/interactions/dropdown/hoverable_dropdown.js` (JAVASCRIPT) | Magnitude: 32.54 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Branches & Conditionals (branch: 8), Calls & Signatures With Arguments (args: 8)
- `addons/sms/static/src/components/sms_button/sms_button.js` (JAVASCRIPT) | Magnitude: 13.86 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 11), UI Components (ui_framework: 7), Calls & Signatures With Arguments (args: 4)
- `addons/mail/static/src/core/common/message.js` (JAVASCRIPT) | Magnitude: 186.4 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 418), Structural Keywords (return/def/void/export) (structural_boundaries: 81), UI Components (ui_framework: 63), Calls & Signatures With Arguments (args: 46)
- `addons/web/static/tests/views/fields/boolean_favorite_field.test.js` (JAVASCRIPT) | Magnitude: 48.64 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 202), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Test Assertions (test: 36), Async & Concurrency (concurrency: 23)
- `addons/mail/static/src/discuss/typing/common/typing.scss` (CSS) | Magnitude: 0.11 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Class / Struct Declarations (class_start: 10), Closures & Lambdas (closures: 5), Sleeps & Timed Waits (thread_sleeps: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `addons/l10n_ar_withholding/wizards/l10n_ar_payment_register_withholding.py` (PYTHON) | Magnitude: 113.58 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Variable Declarations (core_var_decl: 40), snake_case Names (design_snake_case: 40), State Mutation (state_mutation: 38)
- `odoo/tests/shell.py` (PYTHON) | Magnitude: 81.52 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 24), State Mutation (state_mutation: 19), Branches & Conditionals (branch: 13)
- `addons/pos_self_order/static/src/app/pages/confirmation_page/confirmation_page.scss` (CSS) | Magnitude: 0.47 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Class / Struct Declarations (class_start: 10), Function Declarations (func_start: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `addons/mail/tests/__init__.py` (PYTHON) | Magnitude: 15.48 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 48), Imports & Includes (import: 24), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)
- `addons/product/models/__init__.py` (PYTHON) | Magnitude: 15.5 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 50), Imports & Includes (import: 25), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `addons/pos_self_order_stripe/tests/test_self_order_kiosk_stripe.py` (PYTHON) | Magnitude: 39.52 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 17), snake_case Names (design_snake_case: 17)
- `addons/payment_aps/controllers/main.py` (PYTHON) | Magnitude: 35.7 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 10)
- `addons/product/static/tests/product_test_helpers.js` (JAVASCRIPT) | Magnitude: 3.3 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Imports & Includes (import: 3), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2)
- `addons/mail_plugin/controllers/authenticate.py` (PYTHON) | Magnitude: 90.2 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Variable Declarations (core_var_decl: 26), snake_case Names (design_snake_case: 26)
- `odoo/addons/base/tests/test_module_graph.py` (PYTHON) | Magnitude: 48.3 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 99), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Test Assertions (test: 9), Variable Declarations (core_var_decl: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `addons/account/tests/test_account_bill_deductibility.py` (PYTHON) | Magnitude: 73.68 | Delta: **0.136** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 444), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 79), Test Assertions (test: 24), State Mutation (state_mutation: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `addons/spreadsheet/static/src/actions/spreadsheet_download_action.js` (JAVASCRIPT) | Magnitude: 38.6 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Async & Concurrency (concurrency: 5), Imports & Includes (import: 5)
- `addons/website_sale_collect/utils.py` (PYTHON) | Magnitude: 34.66 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Variable Declarations (core_var_decl: 11), State Mutation (state_mutation: 10), snake_case Names (design_snake_case: 10)
- `addons/l10n_fr_hr_holidays/tests/test_french_leaves.py` (PYTHON) | Magnitude: 136.62 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 487), State Mutation (state_mutation: 67), Test Assertions (test: 46), Variable Declarations (core_var_decl: 33)
- `addons/html_builder/static/tests/custom_tab/builder_components/builder_many2one.test.js` (JAVASCRIPT) | Magnitude: 59.72 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 138), Structural Keywords (return/def/void/export) (structural_boundaries: 55), Async & Concurrency (concurrency: 26), Variable Declarations (core_var_decl: 23)
- `addons/l10n_my_edi/wizard/myinvois_consolidate_invoice_wizard.py` (PYTHON) | Magnitude: 21.5 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 13), State Mutation (state_mutation: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `addons/l10n_account_withholding_tax/wizards/account_payment_register.py` (PYTHON) | Magnitude: 212.2 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 162), Variable Declarations (core_var_decl: 57), snake_case Names (design_snake_case: 57), State Mutation (state_mutation: 49)
- `addons/l10n_dk/models/account_journal.py` (PYTHON) | Magnitude: 21.86 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 5), State Mutation (state_mutation: 4), Branches & Conditionals (branch: 3)
- `addons/product/models/product_catalog_mixin.py` (PYTHON) | Magnitude: 68.44 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 26), State Mutation (state_mutation: 12), Variable Declarations (core_var_decl: 12)
- `addons/mrp/models/stock_replenish_mixin.py` (PYTHON) | Magnitude: 15.82 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 6), State Mutation (state_mutation: 4), Variable Declarations (core_var_decl: 3)
- `addons/pos_loyalty/models/loyalty_reward.py` (PYTHON) | Magnitude: 103.96 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 26), State Mutation (state_mutation: 21), Variable Declarations (core_var_decl: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `addons/account/models/__init__.py` (PYTHON) | Magnitude: 16.06 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 106), Imports & Includes (import: 53)
- `addons/point_of_sale/models/__init__.py` (PYTHON) | Magnitude: 16.02 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 102), Imports & Includes (import: 51)
- `addons/mail/models/__init__.py` (PYTHON) | Magnitude: 16.22 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 122), Imports & Includes (import: 61)
- `odoo/addons/base/tests/__init__.py` (PYTHON) | Magnitude: 16.64 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 164), Imports & Includes (import: 82)
- `addons/account/tests/__init__.py` (PYTHON) | Magnitude: 16.38 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 138), Imports & Includes (import: 69)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `addons/calendar/tests/test_calendar_activity.py` (PYTHON) | Magnitude: 62.34 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 196), Test Assertions (test: 50), Time & Date Logic (time_date_logic: 44), Variable Declarations (core_var_decl: 35)
- `addons/spreadsheet_account/tests/test_residual_amount.py` (PYTHON) | Magnitude: 33.52 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 171), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Test Assertions (test: 10), Calls & Signatures With Arguments (args: 8)
- `addons/l10n_pl/tests/test_taxable_supply_date_with_lock_dates.py` (PYTHON) | Magnitude: 62.06 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 222), Variable Declarations (core_var_decl: 148), snake_case Names (design_snake_case: 148), Structural Keywords (return/def/void/export) (structural_boundaries: 13)
- `addons/pos_self_order/static/src/app/pages/stand_number_page/stand_number_page.scss` (CSS) | Magnitude: 0.77 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Closures & Lambdas (closures: 2), Class / Struct Declarations (class_start: 1), Immutability (const/readonly/final) (immutability_locks: 1)
- `addons/website/static/tests/interactions/snippets/countdown.edit.test.js` (JAVASCRIPT) | Magnitude: 11.12 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Variable Declarations (core_var_decl: 18), snake_case Names (design_snake_case: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `odoo/orm/fields_temporal.py` (PYTHON) | Magnitude: 236.16 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 152), Structural Keywords (return/def/void/export) (structural_boundaries: 100), Variable Declarations (core_var_decl: 40), Branches & Conditionals (branch: 39)
- `addons/html_editor/static/src/main/media/media_dialog/video_selector.js` (JAVASCRIPT) | Magnitude: 285.78 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 337), Structural Keywords (return/def/void/export) (structural_boundaries: 78), UI Components (ui_framework: 56), Variable Declarations (core_var_decl: 47)
- `addons/html_editor/static/src/utils/selection.js` (JAVASCRIPT) | Magnitude: 315.32 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 169), Branches & Conditionals (branch: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 51), State Mutation (state_mutation: 36)
- `addons/website_slides/models/slide_channel_partner.py` (PYTHON) | Magnitude: 206.94 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 179), State Mutation (state_mutation: 59), Variable Declarations (core_var_decl: 49), snake_case Names (design_snake_case: 49)
- `addons/website_blog/controllers/main.py` (PYTHON) | Magnitude: 414.78 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 215), Variable Declarations (core_var_decl: 87), State Mutation (state_mutation: 84), snake_case Names (design_snake_case: 83)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `odoo/tools/pdf/_pypdf.py` (PYTHON) | Magnitude: 0.06 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 46), Space Indentation (indent_spaces: 44), Calls & Signatures With Arguments (args: 24), Public / Exported Surface (api: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `odoo/cli/i18n.py` (PYTHON) | Magnitude: 231.34 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 182), Variable Declarations (core_var_decl: 61), snake_case Names (design_snake_case: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 45)
- `odoo/orm/fields_properties.py` (PYTHON) | Magnitude: 1245.62 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 608), Branches & Conditionals (branch: 201), State Mutation (state_mutation: 198), Variable Declarations (core_var_decl: 168)
- `addons/website/models/ir_module_module.py` (PYTHON) | Magnitude: 733.38 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 430), State Mutation (state_mutation: 144), Variable Declarations (core_var_decl: 119), snake_case Names (design_snake_case: 113)
- `addons/account/models/account_tax.py` (PYTHON) | Magnitude: 5028.66 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3263), State Mutation (state_mutation: 1062), Variable Declarations (core_var_decl: 1051), snake_case Names (design_snake_case: 1050)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `odoo/tools/rendering_tools.py` (PYTHON) | Magnitude: 0.08 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), State Mutation (state_mutation: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 13)
- `addons/mrp/__init__.py` (PYTHON) | Magnitude: 9.98 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Space Indentation (indent_spaces: 12), Imports & Includes (import: 4), Calls & Signatures With Arguments (args: 3)
- `addons/iot_box_image/build_utils/methods.sh` (SHELL) | Magnitude: 8.76 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 3)
- `odoo/cli/help.py` (PYTHON) | Magnitude: 21.94 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7)
- `addons/web/static/src/@types/qunit.d.ts` (TYPESCRIPT) | Magnitude: 8.74 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 173), Structural Keywords (return/def/void/export) (structural_boundaries: 148), Calls & Signatures With Arguments (args: 58), Documentation Blocks (doc: 58)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `addons/website/static/src/client_actions/website_preview/website_switcher_systray_item.js` (JAVASCRIPT) | Magnitude: 40.3 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 8), State Mutation (state_mutation: 6)
- `addons/pos_viva_com/static/src/app/screens/payment_screen/payment_screen.js` (JAVASCRIPT) | Magnitude: 17.98 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 6), camelCase Names (design_camel_case: 6)
- `addons/website/static/src/snippets/s_dynamic_snippet_carousel/dynamic_snippet_carousel.js` (JAVASCRIPT) | Magnitude: 11.44 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 4), Short-Circuit Boolean Operators (short_circuit: 3)
- `addons/l10n_ar/models/account_move_line.py` (PYTHON) | Magnitude: 64.74 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Variable Declarations (core_var_decl: 19), State Mutation (state_mutation: 18), snake_case Names (design_snake_case: 18)
- `addons/stock_delivery/models/delivery_request_objects.py` (PYTHON) | Magnitude: 38.94 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), State Mutation (state_mutation: 14), Short-Circuit Boolean Operators (short_circuit: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `addons/account_edi_ubl_cii/models/account_edi_common.py` -> Churn: **100.0%** | Cog Load: 62.1416% | Debt: 8.0458%
- `addons/stock_account/models/product.py` -> Churn: **97.19%** | Cog Load: 70.9687% | Debt: 9.5385%
- `addons/point_of_sale/models/pos_order.py` -> Churn: **91.76%** | Cog Load: 65.2452% | Debt: 9.8475%
- `addons/mrp/models/mrp_production.py` -> Churn: **78.79%** | Cog Load: 71.4649% | Debt: 9.012%
- `addons/stock/models/stock_move.py` -> Churn: **76.05%** | Cog Load: 68.3184% | Debt: 8.8236%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `addons/web/static/tests/views/fields/one2many_field.test.js` -> **Aaron Bohy** (100.0% isolated ownership) | Magnitude: 5657.5
- `addons/web/static/tests/views/form/form_view.test.js` -> **Corentin Heinix (cohe)** (100.0% isolated ownership) | Magnitude: 4381.68
- `odoo/addons/base/models/ir_ui_view.py` -> **sagu-odoo** (100.0% isolated ownership) | Magnitude: 4062.62
- `odoo/addons/base/models/ir_qweb.py` -> **Pierre Paridans** (100.0% isolated ownership) | Magnitude: 3079.8
- `addons/web/static/tests/_framework/mock_server/mock_model.js` -> **Florian Charlier** (100.0% isolated ownership) | Magnitude: 2893.52

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `odoo/http.py` -> **Severity: 0.094** (Bridge: 0.0009 * Flux: 100.0%)
- `odoo/service/server.py` -> **Severity: 0.055** (Bridge: 0.0006 * Flux: 100.0%)
- `odoo/tools/date_utils.py` -> **Severity: 0.032** (Bridge: 0.0003 * Flux: 100.0%)
- `odoo/orm/models.py` -> **Severity: 0.03** (Bridge: 0.0003 * Flux: 100.0%)
- `odoo/orm/registry.py` -> **Severity: 0.03** (Bridge: 0.0003 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `odoo/tools/misc.py` -> **Severity: 9.849** (Embedded: 0.1296 * Error Risk: 75.9817%)
- `odoo/orm/models.py` -> **Severity: 9.573** (Embedded: 0.114 * Error Risk: 83.9462%)
- `odoo/http.py` -> **Severity: 9.383** (Embedded: 0.1254 * Error Risk: 74.8519%)
- `odoo/orm/fields_relational.py` -> **Severity: 9.375** (Embedded: 0.1188 * Error Risk: 78.9042%)
- `odoo/tools/__init__.py` -> **Severity: 9.151** (Embedded: 0.1307 * Error Risk: 70.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `odoo/tools/misc.py` -> **Severity: 1744.167** (Blast Radius: 26.932 * Doc Risk: 64.7619%)
- `odoo/http.py` -> **Severity: 1217.579** (Blast Radius: 18.771 * Doc Risk: 64.8649%)
- `odoo/orm/fields_relational.py` -> **Severity: 1137.186** (Blast Radius: 13.281 * Doc Risk: 85.625%)
- `odoo/tests/common.py` -> **Severity: 1008.948** (Blast Radius: 14.217 * Doc Risk: 70.9677%)
- `odoo/exceptions.py` -> **Severity: 848.75** (Blast Radius: 16.975 * Doc Risk: 50.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 562 literal sites + 15 sites through wrappers = 577
- **`panics_and_aborts`:** 6136 literal sites + 43 sites through wrappers = 6179

- `abstract` (function, panics_and_aborts, primitive): 7 call sites in 1 files -- `addons/web/static/lib/Chart/Chart.js`
- `log_and_raise_error` (function, panics_and_aborts, primitive): 7 call sites in 1 files -- `addons/l10n_ro_edi/controllers/main.py`
- `throwDeltaError` (function, debug_prints, primitive): 6 call sites in 1 files -- `addons/web/static/lib/ace/ace.js`
- `throwDeltaError` (function, panics_and_aborts, primitive): 6 call sites in 1 files -- `addons/web/static/lib/ace/ace.js`
- `dragEffectDelay` (function, debug_prints, primitive): 4 call sites in 1 files -- `addons/pos_restaurant/static/tests/tours/utils/floor_screen_util.js`
- `raise_formula_error` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `addons/account/models/account_report.py`
- `parse_html` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `odoo/tools/translate.py`
- `warnOnBrokenImplementation` (function, debug_prints, primitive): 3 call sites in 1 files -- `addons/auth_passkey/static/lib/simplewebauthn.js`
- `assertSomething` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `odoo/addons/base/tests/test_test_suite.py`
- `binary_to_image` (function, panics_and_aborts, primitive): 2 call sites in 2 files -- `odoo/tools/image.py`
- `func` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `odoo/addons/base/tests/test_test_suite.py`
- `get_action_triples_` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `addons/web/controllers/json.py`
*(+9 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 362712 call pairs -- scoped 27.3%, unique 0.0%, ambiguous 39.3%, external 33.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 226945 | 32.5% | 0.0% | 31.1% | 36.4% |
| javascript | 135602 | 18.5% | 0.0% | 53.1% | 28.4% |
| shell | 162 | 10.5% | 3.1% | 0.0% | 86.4% |
| postgresql | 3 | 66.7% | 0.0% | 0.0% | 33.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 10135 source files by call graph, 0 headers by include count, 13229 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `odoo/orm/fields_relational.py` | 1269 (+144 possible) | 12 | 12 |
| `odoo/orm/decorators.py` | 1088 (+50 possible) | 3 | 4 |
| `addons/web/static/lib/owl/owl.js` | 1000 (+1092 possible) | 1303 | 1870 |
| `odoo/addons/base/models/ir_asset.py` | 816 (+4 possible) | 1797 | 3242 |
| `addons/web/static/lib/hoot/core/expect.js` | 752 (+197 possible) | 148 | 209 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @web/core | 3762 | 7860 | 0 |
| @odoo/owl | 1596 | 1596 | 0 |
| @web/.. | 1124 | 1201 | 0 |
| @odoo/hoot | 1102 | 1102 | 0 |
| @web/views | 710 | 1023 | 0 |
| @odoo/hoot-dom | 578 | 578 | 0 |
| @odoo/hoot-mock | 417 | 417 | 0 |
| @mail/core | 339 | 495 | 0 |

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
