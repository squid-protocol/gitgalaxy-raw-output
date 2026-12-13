# ARCHITECTURAL_BRIEF: rails
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/rails/rails.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 4391 analyzed artifact(s), 398022 LOC.
- **Load-bearing artifact:** `activesupport/lib/active_support/testing/assertions.rb` -- 299 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `activerecord/lib/active_record.rb` -- pulls in 108 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `actionview/test/template/date_helper_test.rb` at magnitude 2771.98 (structural weight, not risk).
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
| Total Artifacts | 4901 |
| Analyzed Artifacts (Scanned) | 4391 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 510 |
| Total LOC | 398022 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 89.6% |
| Dominant Lang | RUBY |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6785 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.157 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 6.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 7.8397 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 319 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUBY | 3455 | 375416 | 78.7% |
| HTML | 468 | 4212 | 10.7% |
| YAML | 189 | 2891 | 4.3% |
| MARKDOWN | 120 | 0 | 2.7% |
| PLAINTEXT | 59 | 0 | 1.3% |
| JAVASCRIPT | 58 | 13225 | 1.3% |
| XML | 20 | 15 | 0.5% |
| CSS | 18 | 2176 | 0.4% |
| JSON | 2 | 16 | 0.0% |
| SQLITE | 1 | 43 | 0.0% |
| DOCKERFILE | 1 | 28 | 0.0% |

## 4.1 SOURCE ENCODINGS
All 4391 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 30%, Interface Declarations Files 18%, Large Core Modules (3) 13%, Parameter Forwarders Files 12%, Declarative / Non-Code 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 4197 | 95.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 179 | 4.1% |
| Static: Minified & Vendor Opaque Mass | 15 | 0.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 510*

**Composition by Extension & Reason:**
- `.tt`: 152x Excluded (Unsupported Extension: '.tt'), 12x Unsupported Format (.tt)
- `.erb`: 86x Excluded: Neighborhood Micro-Mass Limit Exceeded, 1x Excluded (Saturation: Line 98 exceeds 500 chars)
- `no_extension`: 39x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 12x Unsupported Format (.undeterminable), 3x Excluded (ignored directory: log)
- `.rb`: 24x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 54 LOC), 1x Excluded (ignored directory: vendor)
- `.png`: 30x Excluded (Explicitly Denied Extension: '.png')
- `.yml`: 5x Excluded: Neighborhood Micro-Mass Limit Exceeded, 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Zero-Density Threshold (LOC: 54, Signals: 0)
- `.dump`: 16x Excluded (Unsupported Extension: '.dump')
- `.jpg`: 14x Excluded (Explicitly Denied Extension: '.jpg')
- `.rdoc`: 9x Excluded (Unsupported Extension: '.rdoc')
- `.gz`: 8x Excluded (Explicitly Denied Extension: '.gz')
- `.md`: 1x Excluded (Lexical Monotony: High structural repetition detected in 2830 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 4027 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 3335 LOC)
- `.mp4`: 6x Excluded (Explicitly Denied Extension: '.mp4')
- `.ico`: 5x Excluded (Explicitly Denied Extension: '.ico')
- `.yaml`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.js`: 2x Excluded (Saturation: Line 1 exceeds 500 chars), 1x Excluded (Saturation: Line 7 exceeds 500 chars)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 14.0 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.7 | 34.8 | 48.5 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 3.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 6.2 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 97.8 | 10.7 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 23.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 2.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 10.6 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 94.2 | 2.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 56.2 | 87.5 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 430 | 188 | 0 | `activesupport/test/core_ext/date_and_time_behavior.rb` |
| cleanup | 111 | 37 | 0 | `guides/assets/javascripts/@hotwired--turbo.js` |
| guards | 5817 | 1689 | 4 | `activerecord/test/cases/migration_test.rb` |
| danger | 5416 | 1202 | 3 | `guides/assets/javascripts/@hotwired--turbo.js` |
| concurrency | 1310 | 229 | 0 | `activesupport/test/share_lock_test.rb` |
| connectivity | 13009 | 1992 | 6 | `actionpack/test/dispatch/routing_test.rb` |
| io | 2295 | 386 | 0 | `activesupport/test/cache/behaviors/cache_store_behavior.rb` |
| crypto | 0 | 0 | 0 | - |
| ipc | 109 | 41 | 0 | `Rakefile` |
| time | 2755 | 271 | 0 | `activesupport/test/core_ext/time_with_zone_test.rb` |
| serialization | 179 | 99 | 0 | `actionpack/test/controller/test_case_test.rb` |
| regex | 5569 | 714 | 2 | `activerecord/test/cases/schema_dumper_test.rb` |
| events | 1128 | 216 | 0 | `activesupport/test/notifications_test.rb` |
| tests | 54514 | 1367 | 28 | `actionpack/test/dispatch/routing_test.rb` |
| docs | 440 | 151 | 0 | `guides/source/documents.yaml` |
| debt | 2070 | 445 | 1 | `actionpack/test/controller/request_forgery_protection_test.rb` |
| mutation | 94534 | 2839 | 48 | `actionview/test/template/date_helper_test.rb` |
| dead_code | 18853 | 1296 | 8 | `actionview/test/template/form_helper_test.rb` |
| credential | 59 | 36 | 0 | `actionmailbox/test/controllers/ingresses/mailgun/inbound_emails_controller_test.rb` |
| threat | 22 | 12 | 0 | `activesupport/lib/active_support/core_ext/digest/uuid.rb` |
| ml_ai | 323 | 79 | 0 | `activemodel/test/cases/type/decimal_test.rb` |
| ui | 2824 | 386 | 0 | `actionview/test/template/render_test.rb` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `activesupport/test/cache/behaviors/cache_store_behavior.rb` (Hits: 126)
- `railties/test/railties/engine_test.rb` (Hits: 117)
- `activesupport/test/cache/stores/memory_store_test.rb` (Hits: 73)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **assertions.rb** (`activesupport/lib/active_support/testing/assertions.rb`) — 299 inbound connections
2. **concern.rb** (`activesupport/lib/active_support/concern.rb`) — 214 inbound connections
3. **abstract_unit.rb** (`activesupport/test/abstract_unit.rb`) — 168 inbound connections
4. **abstract_unit.rb** (`railties/test/isolation/abstract_unit.rb`) — 99 inbound connections
5. **isolation.rb** (`activesupport/lib/active_support/testing/isolation.rb`) — 97 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **active_record.rb** (`activerecord/lib/active_record.rb`) — 108 outbound dependencies
2. **active_support.rb** (`activesupport/lib/active_support.rb`) — 65 outbound dependencies
3. **base.rb** (`activerecord/lib/active_record/base.rb`) — 57 outbound dependencies
4. **action_dispatch.rb** (`actionpack/lib/action_dispatch.rb`) — 56 outbound dependencies
5. **helpers.rb** (`actionview/lib/action_view/helpers.rb`) — 53 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `match` **(Many-Argument Workhorses)** (@ `actionpack/lib/action_dispatch/routing/mapper.rb`) -> Impact: **134.6** | LOC: 52
  * *Intent:* # Matches a URL pattern to one or more routes. For more information, see # [match](rdoc-ref:Base#match). # # match 'path', to: 'controller#action', vi...
- `store_nested_param` **(Many-Argument Workhorses)** (@ `actionpack/lib/action_dispatch/http/param_builder.rb`) -> Impact: **114.5** | LOC: 85
- `generate` **(Many-Argument Workhorses)** (@ `activesupport/lib/active_support/delegation.rb`) -> Impact: **109.2** | LOC: 128
- `load_defaults` **(Many-Argument Workhorses)** (@ `railties/lib/rails/application/configuration.rb`) -> Impact: **104.6** | LOC: 310
  * *Intent:* # Loads default configuration values for a target version. This includes # defaults for versions prior to the target version. See the # {configuration...
- `mount` **(Many-Argument Workhorses)** (@ `actionpack/lib/action_dispatch/routing/mapper.rb`) -> Impact: **77.0** | LOC: 44
  * *Intent:* # # mount SomeRackApp, at: "some_route" # # For options, see `match`, as `mount` uses it internally. # # All mounted applications come with routing he...
- `map_match` **(Many-Argument Workhorses)** (@ `actionpack/lib/action_dispatch/routing/mapper.rb`) -> Impact: **76.5** | LOC: 33
- `process` **(Many-Argument Workhorses)** (@ `actionpack/lib/action_dispatch/testing/integration.rb`) -> Impact: **66.5** | LOC: 86
  * *Intent:* # # This method is rarely used directly. Use RequestHelpers#get, # RequestHelpers#post, or other standard HTTP methods in integration tests. # `#proce...
- `type_to_sql` **(Many-Argument Workhorses)** (@ `activerecord/lib/active_record/connection_adapters/postgresql/schema_statements.rb`) -> Impact: **61.1** | LOC: 35
  * *Intent:* # Maps logical Rails types to PostgreSQL-specific data types.
- `distance_of_time_in_words` **(Many-Argument Workhorses)** (@ `actionview/lib/action_view/helpers/date_helper.rb`) -> Impact: **59.5** | LOC: 71
  * *Intent:* # distance_in_words: # short: # about_x_hours: # one: 'an hour' # other: '%{count} hours' # # See https://github.com/svenfuchs/rails-i18n/blob/master/...
- `batch_on_unloaded_relation` **(Many-Argument Workhorses)** (@ `activerecord/lib/active_record/relation/batches.rb`) -> Impact: **57.7** | LOC: 78

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `activerecord/test/cases` | 134 | 17368.94 | 9.89% | 0.0% |
| `activerecord/lib/active_record` | 77 | 9083.7 | 45.84% | 5.16% |
| `actionview/test/template` | 41 | 7805.04 | 6.73% | 0.0% |
| `actionpack/test/controller` | 53 | 6176.08 | 4.43% | 0.0% |
| `activesupport/lib/active_support` | 87 | 5844.26 | 36.92% | 2.66% |
| `activerecord/test/cases/associations` | 24 | 5598.16 | 11.0% | 0.0% |
| `activesupport/test` | 80 | 5466.32 | 9.37% | 0.0% |
| `actionpack/test/dispatch` | 38 | 4749.4 | 5.86% | 0.0% |
| `actionview/lib/action_view/helpers` | 25 | 4294.04 | 56.73% | 2.03% |
| `activerecord/lib/active_record/connection_adapters/abstract` | 12 | 3748.92 | 71.86% | 7.94% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `actionpack/lib/action_dispatch/http/rack_cache.rb` -> **100.0%** Exposure
- `activerecord/lib/arel/nodes/window.rb` -> **100.0%** Exposure
- `activesupport/lib/active_support/core_ext/object/blank.rb` -> **100.0%** Exposure
- `activesupport/lib/active_support/core_ext/object/json.rb` -> **100.0%** Exposure
- `activerecord/lib/active_record/associations/belongs_to_polymorphic_association.rb` -> **99.9999%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `Rakefile` -> **100.0%** Exposure
- `actioncable/lib/action_cable/connection/stream.rb` -> **100.0%** Exposure
- `actioncable/lib/action_cable/test_helper.rb` -> **100.0%** Exposure
- `actionmailbox/test/dummy/config/environments/development.rb` -> **100.0%** Exposure
- `actionmailbox/test/dummy/config/environments/production.rb` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `actionview/test/template/form_helper_test.rb` -> **349** Orphaned Functions | **12** Duplicates
- `actionpack/test/dispatch/routing_test.rb` -> **254** Orphaned Functions | **29** Duplicates
- `activerecord/test/cases/associations/has_many_associations_test.rb` -> **273** Orphaned Functions | **0** Duplicates
- `activerecord/test/cases/finder_test.rb` -> **250** Orphaned Functions | **0** Duplicates
- `activerecord/test/cases/relations_test.rb` -> **243** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `actionmailbox/test/controllers/ingresses/mailgun/inbound_emails_controller_test.rb` -> **100.0%** Exposure
- `actionpack/test/controller/http_token_authentication_test.rb` -> **99.9998%** Exposure
- `activesupport/test/env_configuration_test.rb` -> **99.9995%** Exposure
- `activestorage/config/routes.rb` -> **99.5195%** Exposure
- `activerecord/test/cases/secure_token_test.rb` -> **97.2852%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `11` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `8659` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `actionview/test/template/date_helper_test.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.335)
- **Top Global Matches:** file_cluster_10: 7.335, file_cluster_11: 7.859, file_cluster_2: 8.249
- **Magnitude:** 2771.98 | **LOC:** 3711 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.113; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (79.0%), Complexity Load (formerly Cognitive Load) (41.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_datetime_select_with_seconds` **(I/O & Config Routines)** (Impact: 8.5)
  * `test_datetime_select_invalid_order` **(I/O & Config Routines)** (Impact: 7.3)
  * `test_datetime_select_with_default_value_as_time` **(I/O & Config Routines)** (Impact: 7.3)
  * `test_datetime_select_with_default_value_as_hash` **(I/O & Config Routines)** (Impact: 7.3)
  * `test_datetime_select_discard_year` **(I/O & Config Routines)** (Impact: 6.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 280 instances
* *State Mutation (weighted view):* 2221
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 90`, Structural Keywords (return/def/void/export) `structural_boundaries: 265`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 238`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1661`, Unreferenced Definitions `unreferenced_by_name: 236`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 362`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.113
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` abstract_unit, time
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `actionpack/lib/action_dispatch/routing/mapper.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.571)
- **Top Global Matches:** file_cluster_15: 7.571, file_cluster_12: 7.928, file_cluster_4: 8.146
- **Magnitude:** 2009.72 | **LOC:** 2547 | **CtrlFlow:** 30.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **14**; blast radius 0.274; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.9%)
- **Documentation Coverage:** 81.5217% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `match` **(Many-Argument Workhorses)** (Impact: 134.6)
    * *Intent:* # Matches a URL pattern to one or more routes. For more information, see # [match](rdoc-ref:Base#mat...
  * `mount` **(Many-Argument Workhorses)** (Impact: 77.0)
    * *Intent:* # # mount SomeRackApp, at: "some_route" # # For options, see `match`, as `mount` uses it internally....
  * `map_match` **(Many-Argument Workhorses)** (Impact: 76.5)
  * `scope` **(Many-Argument Workhorses)** (Impact: 56.4)
    * *Intent:* # # route /posts (without the prefix /admin) to Admin::PostsController # scope module: "admin" do # ...
  * `get` **(Many-Argument Workhorses)** (Impact: 55.2)
    * *Intent:* # Define a route that only recognizes HTTP GET. For supported arguments, see # [match](rdoc-ref:Base...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 126 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 455
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 255`, Structural Keywords (return/def/void/export) `structural_boundaries: 266`, Calls & Signatures With Arguments `args: 111`, Function Declarations `func_start: 152`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 203`, Commented-Out Code `dead_code: 8`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 34`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.274
  * `Betweenness (structural):` 0.001247 | `Closeness (structural):` 0.030673
  * `Imports (Out-Degree: 14):` Base, Concerns, CustomUrls, Enumerable, HttpHelpers, Redirection, Resources, Scoping...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `actionpack/test/dispatch/routing_test.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.686)
- **Top Global Matches:** file_cluster_10: 8.686, file_cluster_11: 9.99, file_cluster_15: 10.353
- **Magnitude:** 1703.62 | **LOC:** 5314 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **5**; blast radius 0.236; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (38.8%), Connectivity (formerly Api Exposure) (16.1%), Complexity Load (formerly Cognitive Load) (3.0%)
- **Documentation Coverage:** 99.0971% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `method_missing` **(Compute Cores)** (Impact: 5.5)
  * `call` **(Compute Cores)** (Impact: 4.6)
  * `test_path_parameters_is_not_stale` **(Callbacks & Closures)** (Impact: 3.1)
  * `test_session_singleton_resource_for_api_app` **(I/O & Config Routines)** (Impact: 2.5)
  * `test_projects_for_api_app` **(I/O & Config Routines)** (Impact: 2.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 427`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 307`, Class / Struct Declarations `class_start: 57`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 85`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 29`, Unreferenced Definitions `unreferenced_by_name: 254`
* *Architecture:* Public / Exported Surface `api: 1011`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 1059`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.236
  * `Betweenness (structural):` 0.000247 | `Closeness (structural):` 0.00184
  * `Imports (Out-Degree: 13):` ActionDispatch::Routing::Redirection, abstract_unit, rotation_configuration, fake_controllers, erb
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `activerecord/lib/arel/visitors/to_sql.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.677)
- **Top Global Matches:** file_cluster_15: 5.677, file_cluster_10: 7.669, file_cluster_16: 7.995
- **Magnitude:** 1222.18 | **LOC:** 1026 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); blast radius 0.798; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.3%), Guard Balance (formerly Safety Score) (80.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 97.1831% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_Arel_Nodes_BoundSqlLiteral` **(Compute Cores)** (Impact: 32.1)
  * `infix_value_with_paren` **(Compute Cores)** (Impact: 16.5)
  * `prepare_update_statement` **(Compute Cores)** (Impact: 12.1)
    * *Intent:* # The default strategy for an UPDATE with joins is to use a subquery. This doesn't work # on MySQL (...
  * `visit_Arel_Nodes_InsertStatement` **(Compute Cores)** (Impact: 11.5)
  * `visit_Arel_Nodes_HomogeneousIn` **(Compute Cores)** (Impact: 11.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 174 instances
* *State Mutation (weighted view):* 611
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 131`, Structural Keywords (return/def/void/export) `structural_boundaries: 166`, Calls & Signatures With Arguments `args: 115`, Function Declarations `func_start: 120`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 263`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 92`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.798
  * `Betweenness (structural):` 0.000183 | `Closeness (structural):` 0.037999
  * `Imports (Out-Degree: 5):` None
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `activerecord/test/cases/associations/has_many_associations_test.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 9.132)
- **Top Global Matches:** file_cluster_10: 9.132, file_cluster_11: 9.787, file_cluster_15: 10.623
- **Magnitude:** 1095.76 | **LOC:** 3359 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **48**; blast radius 0.113; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (47.3%), Complexity Load (formerly Cognitive Load) (24.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (11.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (2.0%)
- **Documentation Coverage:** 99.639% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_async_load_has_many` **(Callbacks & Closures)** (Impact: 3.9)
  * `test_calling_first_nth_or_last_on_existing_record_with_build_should_load_association` **(I/O & Config Routines)** (Impact: 3.5)
  * `test_taking_with_a_number` **(Annotated & Test Methods)** (Impact: 2.2)
  * `test_default_scope_on_relations_is_not_cached` **(Annotated & Test Methods)** (Impact: 2.0)
  * `test_build_and_create_from_association_should_respect_passed_attributes_over_default_scope` **(I/O & Config Routines)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 11 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 641
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 350`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 276`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 619`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 273`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Test Assertions `test: 779`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.113
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 47):` DeprecatedAssociationsTestHelpers, WaitForAsyncTestHelper, helper, author, bulb, car, categorization, category...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `actionview/test/template/form_helper_test.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 9.668)
- **Top Global Matches:** file_cluster_10: 9.668, file_cluster_11: 10.749, file_cluster_15: 11.252
- **Magnitude:** 1094.42 | **LOC:** 4301 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.113; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (49.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (18.1%), Complexity Load (formerly Cognitive Load) (8.6%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `form_text` **(Many-Argument Workhorses)** (Impact: 19.0)
  * `hidden_fields` **(Defensive Guards)** (Impact: 7.8)
  * `url_for` **(Compute Cores)** (Impact: 6.2)
  * `whole_form` **(Parameter Forwarders)** (Impact: 4.8)
  * `test_number_field` **(I/O & Config Routines)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 409
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 415`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 357`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 369`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 12`, Unreferenced Definitions `unreferenced_by_name: 349`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Test Assertions `test: 419`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.113
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` RenderERBUtils, abstract_unit, with, fake_models
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `activerecord/lib/active_record/relation/query_methods.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.961)
- **Top Global Matches:** file_cluster_15: 6.961, file_cluster_12: 7.678, file_cluster_10: 7.859
- **Magnitude:** 1012.02 | **LOC:** 2291 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 0.146; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.7%)
- **Documentation Coverage:** 58.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_where_clause` **(Compute Cores)** (Impact: 31.5)
  * `build_join_buckets` **(I/O & Config Routines)** (Impact: 21.8)
  * `column_references` **(Compute Cores)** (Impact: 19.6)
  * `in_order_of` **(Many-Argument Workhorses)** (Impact: 19.2)
    * *Intent:* # # WHEN "conversations"."status" IS NULL THEN 1 # # WHEN "conversations"."status" = 1 THEN 2 # # WH...
  * `reverse_sql_order` **(Compute Cores)** (Impact: 18.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 111 instances
* *State Mutation (weighted view):* 370
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 220`, Structural Keywords (return/def/void/export) `structural_boundaries: 175`, Calls & Signatures With Arguments `args: 112`, Function Declarations `func_start: 130`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 47`, State Mutation `state_mutation: 148`, Commented-Out Code `dead_code: 9`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 1`, Test Assertions `test: 2`, Locks & Synchronization `sync_locks: 5`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.146
  * `Betweenness (structural):` 0.001024 | `Closeness (structural):` 0.042224
  * `Imports (Out-Degree: 17):` ActiveModel::ForbiddenAttributesProtection, from_clause, query_attribute, where_clause, wrap
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `activerecord/lib/active_record/connection_adapters/postgresql/schema_statements.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.48)
- **Top Global Matches:** file_cluster_15: 6.48, file_cluster_10: 7.795, file_cluster_11: 8.134
- **Magnitude:** 918.04 | **LOC:** 1346 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 0.127; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.8%)
- **Documentation Coverage:** 53.2051% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `type_to_sql` **(Many-Argument Workhorses)** (Impact: 61.1)
    * *Intent:* # Maps logical Rails types to PostgreSQL-specific data types.
  * `create_database` **(Compute Cores)** (Impact: 22.3)
    * *Intent:* # Create a new PostgreSQL database. Options include <tt>:owner</tt>, <tt>:template</tt>, # <tt>:enco...
  * `remove_index` **(Compute Cores)** (Impact: 15.0)
  * `indexes` **(Compute Cores)** (Impact: 14.9)
    * *Intent:* # Returns an array of indexes for the given table.
  * `quoted_scope` **(Compute Cores)** (Impact: 14.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 88 instances
* *State Mutation (weighted view):* 345
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 123`, Structural Keywords (return/def/void/export) `structural_boundaries: 143`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 107`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 169`
* *Architecture:* Public / Exported Surface `api: 49`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 3`, Test Assertions `test: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.127
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000606
  * `Imports (Out-Degree: 6):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `activerecord/lib/active_record/connection_adapters/abstract/schema_statements.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.88)
- **Top Global Matches:** file_cluster_15: 6.88, file_cluster_10: 7.936, file_cluster_12: 8.007
- **Magnitude:** 887.06 | **LOC:** 1967 | **CtrlFlow:** 21.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **4**; blast radius 0.163; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.7%)
- **Documentation Coverage:** 52.1739% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `type_to_sql` **(Many-Argument Workhorses)** (Impact: 53.1)
  * `create_table` **(Many-Argument Workhorses)** (Impact: 30.9)
    * *Intent:* # supplier_id bigint # ) # # ====== Create a temporary table based on a query # # create_table(:long...
  * `index_name_for_remove` **(Many-Argument Workhorses)** (Impact: 29.6)
  * `foreign_key_options` **(Many-Argument Workhorses)** (Impact: 19.2)
  * `remove_reference` **(Many-Argument Workhorses)** (Impact: 18.0)
    * *Intent:* # Removes the reference(s). Also removes a +type+ column if one exists. # # ====== Remove the refere...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 71 instances
* *State Mutation (weighted view):* 259
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 115`, Structural Keywords (return/def/void/export) `structural_boundaries: 167`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 120`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 117`
* *Architecture:* Public / Exported Surface `api: 41`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.163
  * `Betweenness (structural):` 0.000157 | `Closeness (structural):` 0.03584
  * `Imports (Out-Degree: 8):` ActiveRecord::Migration::JoinTable, access, filters, openssl
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `activerecord/test/cases/relations_test.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.688)
- **Top Global Matches:** file_cluster_10: 8.688, file_cluster_11: 9.569, file_cluster_15: 10.447
- **Magnitude:** 861.42 | **LOC:** 2785 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **32**; blast radius 0.113; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (43.1%), Concurrency Surface (formerly Concurrency) (23.4%), Complexity Load (formerly Cognitive Load) (20.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_finding_with_sanitized_order` **(I/O & Config Routines)** (Impact: 3.7)
  * `test_finding_with_arel_sql_order` **(I/O & Config Routines)** (Impact: 3.7)
  * `test_reverse_order_with_nulls_first_or_last` **(Callbacks & Closures)** (Impact: 2.9)
  * `duel` **(Callbacks & Closures)** (Impact: 2.5)
  * `test_find_with_preloaded_associations` **(Callbacks & Closures)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 443
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 289`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 247`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 433`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 243`
* *Architecture:* File & Network I/O `io: 2`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 755`, Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.113
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 28):` DeprecatedAssociationsTestHelpers, helper, author, bird, car, categorization, category, comment...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `activerecord/test/cases/autosave_association_test.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.275)
- **Top Global Matches:** file_cluster_12: 7.275, file_cluster_10: 8.222, file_cluster_11: 8.737
- **Magnitude:** 845.66 | **LOC:** 2501 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **44**; blast radius 0.113; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.3%), Complexity Load (formerly Cognitive Load) (21.0%)
- **Documentation Coverage:** 98.1308% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_autosave_has_one_association_callbacks_get_called_once` **(Callbacks & Closures)** (Impact: 5.2)
    * *Intent:* # a bidirectional autosave is required to trigger multiple calls to # save_has_one_association asser...
  * `test_autosave_collection_association_callbacks_get_called_once` **(Callbacks & Closures)** (Impact: 4.9)
  * `test_autosave_belongs_to_association_callbacks_get_called_once` **(Callbacks & Closures)** (Impact: 4.9)
  * `save_collection_association` **(Compute Cores)** (Impact: 4.5)
  * `save_has_one_association` **(Compute Cores)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 438
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 326`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 199`, Class / Struct Declarations `class_start: 37`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 384`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 26`, Unreferenced Definitions `unreferenced_by_name: 133`
* *Architecture:* Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 501`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.113
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 46):` AutosaveAssociationOnACollectionAssociationTests, helper, attachment, author, bird, book, cake_designer, category...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `activerecord/lib/active_record/reflection.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.128)
- **Top Global Matches:** file_cluster_15: 6.128, file_cluster_11: 6.74, file_cluster_12: 7.056
- **Magnitude:** 798.6 | **LOC:** 1326 | **CtrlFlow:** 22.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **2**; blast radius 0.472; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.0%)
- **Documentation Coverage:** 76.7442% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `association_primary_key` **(Defensive Guards)** (Impact: 22.0)
    * *Intent:* # klass option is necessary to support loading polymorphic associations
  * `check_validity!` **(I/O & Config Routines)** (Impact: 17.1)
  * `initialize` **(Many-Argument Workhorses)** (Impact: 17.0)
  * `foreign_key` **(Defensive Guards)** (Impact: 15.3)
  * `derive_fk_query_constraints` **(Compute Cores)** (Impact: 11.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 76 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 9
* *State Mutation (weighted view):* 273
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 127`, Structural Keywords (return/def/void/export) `structural_boundaries: 206`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 134`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 12`, State Mutation `state_mutation: 121`, Commented-Out Code `dead_code: 6`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.472
  * `Betweenness (structural):` 0.01443 | `Closeness (structural):` 0.051172
  * `Imports (Out-Degree: 9):` ActiveSupport::Concern, filters
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `activerecord/lib/active_record/relation.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.897)
- **Top Global Matches:** file_cluster_15: 5.897, file_cluster_10: 7.254, file_cluster_11: 7.256
- **Magnitude:** 790.18 | **LOC:** 1539 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **10**; blast radius 0.255; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.9%), Complexity Load (formerly Cognitive Load) (68.9%)
- **Documentation Coverage:** 54.7445% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compute_cache_version` **(Compute Cores)** (Impact: 20.6)
  * `update_all` **(Compute Cores)** (Impact: 20.5)
    * *Intent:* # # Update all customers with the given attributes # Customer.update_all wants_email: true # # # Upd...
  * `exec_main_query` **(Defensive Guards)** (Impact: 14.3)
  * `exec_queries` **(Compute Cores)** (Impact: 12.5)
  * `initialize` **(Many-Argument Workhorses)** (Impact: 12.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 99 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 333
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 126`, Structural Keywords (return/def/void/export) `structural_boundaries: 145`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 100`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 135`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 2`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.255
  * `Betweenness (structural):` 0.0037 | `Closeness (structural):` 0.045206
  * `Imports (Out-Degree: 18):` Batches, Calculations, Delegation, Enumerable, Explain, FinderMethods, QueryMethods, SignedId::RelationMethods...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `activerecord/lib/active_record/connection_adapters/abstract_mysql_adapter.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.462)
- **Top Global Matches:** file_cluster_15: 6.462, file_cluster_11: 7.476, file_cluster_10: 8.11
- **Magnitude:** 787.58 | **LOC:** 1076 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **14**; blast radius 0.16; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (70.2%)
- **Documentation Coverage:** 87.9518% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `translate_exception` **(Many-Argument Workhorses)** (Impact: 51.4)
  * `build_insert_sql` **(Compute Cores)** (Impact: 23.5)
    * *Intent:* # Can use any column as it will be assigned to itself. no_op_column = quote_column_name(insert.keys....
  * `configure_connection` **(I/O & Config Routines)** (Impact: 13.8)
  * `check_constraints` **(Compute Cores)** (Impact: 11.8)
  * `dbconsole` **(Compute Cores)** (Impact: 11.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 91 instances
* *State Mutation (weighted view):* 300
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 127`, Structural Keywords (return/def/void/export) `structural_boundaries: 145`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 97`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 118`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 69`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.16
  * `Betweenness (structural):` 1.4e-05 | `Closeness (structural):` 0.000606
  * `Imports (Out-Degree: 19):` MySQL::DatabaseStatements, MySQL::Quoting, MySQL::SchemaStatements, abstract_adapter, column, database_statements, explain_pretty_printer, quoting...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `activerecord/lib/active_record/migration.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.792)
- **Top Global Matches:** file_cluster_15: 6.792, file_cluster_12: 7.31, file_cluster_11: 7.433
- **Magnitude:** 773.12 | **LOC:** 1650 | **CtrlFlow:** 19.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **36** in-repo importer(s); it depends on **12**; blast radius 2.54; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.0%), Complexity Load (formerly Cognitive Load) (61.7%)
- **Documentation Coverage:** 83.8926% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `copy` **(Many-Argument Workhorses)** (Impact: 22.7)
  * `method_missing` **(Compute Cores)** (Impact: 16.8)
  * `migrate` **(Compute Cores)** (Impact: 12.7)
    * *Intent:* # Runs the migrations in the +migrations_path+. # # If +target_version+ is +nil+, +migrate+ will run...
  * `migrate` **(Compute Cores)** (Impact: 12.3)
    * *Intent:* # Execute this migration in the named direction
  * `execute_migration_in_transaction` **(Defensive Guards)** (Impact: 12.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 70 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 278
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 134`, Structural Keywords (return/def/void/export) `structural_boundaries: 230`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 129`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 138`, Commented-Out Code `dead_code: 25`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Locks & Synchronization `sync_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.54
  * `Betweenness (structural):` 0.003687 | `Closeness (structural):` 0.043552
  * `Imports (Out-Degree: 16):` ActiveSupport::ActionableError, command_recorder, compatibility, default_schema_versions_formatter, default_strategy, execution_strategy, join_table, pending_migration_connection...
  * `Imported By (In-Degree: 36):` (Excluded from Brief to save tokens)

### `activerecord/lib/active_record/connection_adapters/abstract_adapter.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.191)
- **Top Global Matches:** file_cluster_15: 7.191, file_cluster_11: 7.592, file_cluster_10: 8.48
- **Magnitude:** 762.82 | **LOC:** 1347 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **18**; blast radius 0.364; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Connectivity (formerly Api Exposure) (80.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.0%)
- **Documentation Coverage:** 46.0317% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `with_raw_connection` **(Many-Argument Workhorses)** (Impact: 39.7)
    * *Intent:* # methods, and internal transaction-agnostic queries. # ### # # It's not the primary use case, so no...
  * `initialize` **(Many-Argument Workhorses)** (Impact: 29.5)
  * `log` **(Many-Argument Workhorses)** (Impact: 16.5)
  * `find_cmd_and_exec` **(Defensive Guards)** (Impact: 11.7)
  * `reconnect!` **(Compute Cores)** (Impact: 10.3)
    * *Intent:* # Disconnects from the database if already connected, and establishes a new # connection with the da...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 48 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 5
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 197
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 223`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 158`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 101`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 94`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Locks & Synchronization `sync_locks: 9`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.364
  * `Betweenness (structural):` 0.001003 | `Closeness (structural):` 0.036222
  * `Imports (Out-Degree: 22):` ActiveSupport::Callbacks, Comparable, DatabaseLimits, DatabaseStatements, QueryCache, Quoting, Savepoints, SchemaStatements...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `actionpack/lib/action_dispatch/routing/route_set.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.2)
- **Top Global Matches:** file_cluster_15: 6.2, file_cluster_12: 6.498, file_cluster_11: 7.217
- **Magnitude:** 723.72 | **LOC:** 956 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **10**; blast radius 0.985; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.6%)
- **Documentation Coverage:** 85.3846% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `url_for` **(Many-Argument Workhorses)** (Impact: 26.8)
    * *Intent:* # The `options` argument must be a hash whose keys are **symbols**.
  * `handle_positional_args` **(Many-Argument Workhorses)** (Impact: 20.9)
  * `call` **(Many-Argument Workhorses)** (Impact: 20.6)
  * `recognize_path_with_request` **(Many-Argument Workhorses)** (Impact: 19.3)
  * `add_route` **(Compute Cores)** (Impact: 15.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 83 instances
* *State Mutation (weighted view):* 334
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 167`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 168`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.985
  * `Betweenness (structural):` 0.001092 | `Closeness (structural):` 0.031106
  * `Imports (Out-Degree: 17):` ActiveSupport::Concern, Enumerable, UrlFor, exceptions, journey, endpoint, extract_options, redefine_method...
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `actionview/test/template/form_helper/form_with_test.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.159)
- **Top Global Matches:** file_cluster_10: 7.159, file_cluster_11: 9.052, file_cluster_15: 9.268
- **Magnitude:** 716.98 | **LOC:** 2554 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.113; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.4%), Complexity Load (formerly Cognitive Load) (12.5%), Connectivity (formerly Api Exposure) (2.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `form_text` **(Many-Argument Workhorses)** (Impact: 19.0)
  * `form_text` **(Compute Cores)** (Impact: 14.6)
  * `hidden_fields` **(Defensive Guards)** (Impact: 7.8)
  * `hidden_fields` **(Defensive Guards)** (Impact: 6.4)
  * `url_for` **(Compute Cores)** (Impact: 6.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 310
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 218`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 169`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 244`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 10`, Unreferenced Definitions `unreferenced_by_name: 148`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 159`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.113
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` RenderERBUtils, abstract_unit, fake_models
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `actionpack/test/dispatch/cookies_test.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.018)
- **Top Global Matches:** file_cluster_12: 7.018, file_cluster_7: 8.523, file_cluster_11: 9.73
- **Magnitude:** 698.14 | **LOC:** 1676 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.113; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.9%), Complexity Load (formerly Cognitive Load) (18.7%), Credential Material (formerly Secrets Risk) (18.0%), Connectivity (formerly Api Exposure) (13.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_setting_cookie_with_same_site_protection_proc_normal_user_agent` **(Callbacks & Closures)** (Impact: 2.5)
  * `test_setting_cookie_with_same_site_protection_proc_special_user_agent` **(Callbacks & Closures)** (Impact: 2.5)
  * `set_cookie_if_not_present` **(Interface Declarations)** (Impact: 2.2)
  * `symbol_key_mock` **(Interface Declarations)** (Impact: 2.2)
  * `string_key_mock` **(Interface Declarations)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 266
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 205`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 191`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 258`, Unreferenced Definitions `unreferenced_by_name: 142`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 136`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 297`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.113
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` CookieAssertions, abstract_unit, key_generator, rotation_configuration, openssl
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `activesupport/lib/active_support/cache.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.335)
- **Top Global Matches:** file_cluster_15: 6.335, file_cluster_10: 7.525, file_cluster_11: 8.206
- **Magnitude:** 693.5 | **LOC:** 1171 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **17**; blast radius 0.663; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.2%), Guard Balance (formerly Safety Score) (71.7%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fetch` **(Many-Argument Workhorses)** (Impact: 27.9)
    * *Intent:* # p cache.fetch("foo") # => nil # # ==== Dynamic Options # # In some cases it may be necessary to dy...
  * `_instrument` **(Many-Argument Workhorses)** (Impact: 20.6)
  * `read` **(Compute Cores)** (Impact: 18.9)
    * *Intent:* # +nil+ is returned. # # Note, if data was written with the <tt>:expires_in</tt> or # <tt>:version</...
  * `retrieve_pool_options` **(Compute Cores)** (Impact: 16.7)
  * `merged_options` **(Compute Cores)** (Impact: 15.5)
    * *Intent:* # Merges the default options with ones specific to a method call.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 90 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 299
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 115`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 119`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.663
  * `Betweenness (structural):` 0.015959 | `Closeness (structural):` 0.058979
  * `Imports (Out-Degree: 16):` file_store, mem_cache_store, memory_store, null_store, redis_cache_store, local_cache, extract_options, enumerable...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `activerecord/test/cases/associations/belongs_to_associations_test.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.677)
- **Top Global Matches:** file_cluster_10: 8.677, file_cluster_11: 9.253, file_cluster_12: 9.372
- **Magnitude:** 692.66 | **LOC:** 2092 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **41**; blast radius 0.113; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.0%), Complexity Load (formerly Cognitive Load) (26.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_raises_type_mismatch_with_namespaced_class` **(I/O & Config Routines)** (Impact: 5.2)
  * `test_async_load_belongs_to` **(Callbacks & Closures)** (Impact: 4.0)
  * `test_belongs_to_with_primary_key_joins_on_correct_column` **(I/O & Config Routines)** (Impact: 3.5)
  * `polymorphic_class_for` **(Parameter Forwarders)** (Impact: 3.0)
  * `test_optional_relation_can_be_set_per_model` **(Annotated & Test Methods)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 6 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 419
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 214`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 149`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 407`, Duplicated Logic `duplicate_logic: 7`, Unreferenced Definitions `unreferenced_by_name: 140`
* *Architecture:* Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 433`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.113
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 43):` DeprecatedAssociationsTestHelpers, WaitForAsyncTestHelper, helper, admin, user, attachment, author, book...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `activerecord/test/cases/associations/eager_test.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.803)
- **Top Global Matches:** file_cluster_10: 7.803, file_cluster_11: 9.029, file_cluster_12: 9.738
- **Magnitude:** 690.76 | **LOC:** 1765 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **35**; blast radius 0.113; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.9%), Complexity Load (formerly Cognitive Load) (32.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (11.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (2.0%)
- **Documentation Coverage:** 98.125% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assert_equal_after_sort` **(Callbacks & Closures)** (Impact: 4.2)
    * *Intent:* # Eager includes of has many and habtm associations aren't necessarily sorted in the same way
  * `test_eager_with_multiple_associations_with_same_table_belongs_to` **(I/O & Config Routines)** (Impact: 3.8)
  * `test_eager_with_multiple_associations_with_same_table_has_one` **(I/O & Config Routines)** (Impact: 3.6)
  * `test_loading_associations_dont_leak_instance_state` **(Callbacks & Closures)** (Impact: 2.3)
  * `test_eager_with_invalid_association_reference` **(I/O & Config Routines)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 433
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 201`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 159`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 427`, Unreferenced Definitions `unreferenced_by_name: 157`
* *Architecture:* Imports & Includes `import: 35`
* *Defense:* Test Assertions `test: 426`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.113
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 36):` helper, author, book, categorization, category, citation, club, comment...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `activerecord/test/cases/migration_test.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.263)
- **Top Global Matches:** file_cluster_10: 8.263, file_cluster_12: 8.566, file_cluster_11: 8.995
- **Magnitude:** 673.66 | **LOC:** 2056 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 66.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.113; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (47.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (34.5%), Concurrency Surface (formerly Concurrency) (24.1%), Complexity Load (formerly Cognitive Load) (15.6%)
- **Documentation Coverage:** 99.422% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_remove_column_with_if_not_exists_not_set` **(Compute Cores)** (Impact: 12.5)
  * `with_temp_migration_files` **(Callbacks & Closures)** (Impact: 8.1)
  * `test_add_column_with_casted_type_if_not_exists_set_to_true` **(Defensive Guards)** (Impact: 7.1)
  * `test_add_table_with_decimals` **(I/O & Config Routines)** (Impact: 6.5)
  * `test_default_functions_on_columns` **(I/O & Config Routines)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 9 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 263
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 225`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 145`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 245`, Duplicated Logic `duplicate_logic: 39`, Unreferenced Definitions `unreferenced_by_name: 93`
* *Architecture:* File & Network I/O `io: 9`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Test Assertions `test: 261`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.113
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` ActiveSupport::Testing::Stream, util, helper, helper, count_down_latch, computer, developer, person...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `activerecord/test/cases/base_test.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.052)
- **Top Global Matches:** file_cluster_10: 7.052, file_cluster_11: 7.795, file_cluster_12: 8.697
- **Magnitude:** 649.26 | **LOC:** 2087 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **33**; blast radius 0.113; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (45.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (36.9%), Concurrency Surface (formerly Concurrency) (35.6%), Complexity Load (formerly Cognitive Load) (21.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_marshal_between_processes` **(I/O & Config Routines)** (Impact: 4.5)
    * *Intent:* # Define a new model to ensure there are no caches if self.class.const_defined?("Post", false) flunk...
  * `test_clear_cache_when_setting_table_name` **(I/O & Config Routines)** (Impact: 3.8)
  * `test_dont_clear_sequence_name_when_setting_explicitly` **(I/O & Config Routines)** (Impact: 3.5)
  * `test_dont_clear_inheritance_column_when_setting_explicitly` **(I/O & Config Routines)** (Impact: 3.5)
  * `eastern_time_zone` **(I/O & Config Routines)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 11 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Async & Concurrency (weighted view):* 30
* *State Mutation (weighted view):* 330
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 233`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 162`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 308`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 159`
* *Architecture:* File & Network I/O `io: 3`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Test Assertions `test: 473`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.113
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 33):` ActiveModel::Lint::Tests, enumerable, reporting, helper, count_down_latch, author, auto_id, bird...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `railties/lib/rails/application/configuration.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.033)
- **Top Global Matches:** file_cluster_15: 7.033, file_cluster_4: 8.054, file_cluster_11: 8.268
- **Magnitude:** 648.96 | **LOC:** 710 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 45.5%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 0.137; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (94.2%), Complexity Load (formerly Cognitive Load) (92.4%), Guard Balance (formerly Safety Score) (81.1%)
- **Documentation Coverage:** 82.6923% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load_defaults` **(Many-Argument Workhorses)** (Impact: 104.6)
    * *Intent:* # Loads default configuration values for a target version. This includes # defaults for versions pri...
  * `session_store` **(Compute Cores)** (Impact: 14.6)
    * *Intent:* # are +:cache_store+, +:cookie_store+, +:mem_cache_store+, a custom # store, or +:disabled+. +:disab...
  * `database_configuration` **(I/O & Config Routines)** (Impact: 13.8)
    * *Intent:* # Loads and returns the entire raw configuration of database from # values stored in <tt>config/data...
  * `secret_key_base=` **(Compute Cores)** (Impact: 10.4)
  * `secret_key_base` **(I/O & Config Routines)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 109 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 402
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 97`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 184`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 19`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.137
  * `Betweenness (structural):` 4e-05 | `Closeness (structural):` 0.000511
  * `Imports (Out-Degree: 16):` helpers, configuration_file, wrap, reporting, file_update_checker, inspect_backport, ipaddr, dummy_config...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `activerecord/test/models/book_encrypted.rb` (RUBY) | Magnitude: 20.72 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Class / Struct Declarations (class_start: 15), State Mutation (state_mutation: 14)
- `actionview/test/template/template_test.rb` (RUBY) | Magnitude: 219.22 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 378), State Mutation (state_mutation: 112), Structural Keywords (return/def/void/export) (structural_boundaries: 75), Test Assertions (test: 71)
- `activerecord/test/cases/explain_test.rb` (RUBY) | Magnitude: 89.78 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 155), Variable Declarations (core_var_decl: 35), snake_case Names (design_snake_case: 35), State Mutation (state_mutation: 33)
- `activestorage/lib/active_storage/transformers/image_processing_transformer.rb` (RUBY) | Magnitude: 14.72 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Class / Struct Declarations (class_start: 5), Function Declarations (func_start: 3)
- `activerecord/lib/active_record/touch_later.rb` (RUBY) | Magnitude: 52.12 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Branches & Conditionals (branch: 8), State Mutation (state_mutation: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `actionview/lib/action_view/buffers.rb` (RUBY) | Magnitude: 95.02 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 118), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Function Declarations (func_start: 24), State Mutation (state_mutation: 23)
- `activerecord/test/cases/validations/length_validation_test.rb` (RUBY) | Magnitude: 20.78 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Test Assertions (test: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 12), State Mutation (state_mutation: 9)
- `activerecord/test/cases/adapters/postgresql/xml_test.rb` (RUBY) | Magnitude: 15.4 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Test Assertions (test: 7), Function Declarations (func_start: 6)
- `activemodel/lib/active_model/dirty.rb` (RUBY) | Magnitude: 91.94 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 119), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Function Declarations (func_start: 26), Public / Exported Surface (api: 16)
- `actionpack/test/controller/new_base/render_action_test.rb` (RUBY) | Magnitude: 60.62 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 227), Test Assertions (test: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 40), UI Components (ui_framework: 29)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `activestorage/lib/active_storage/attached/changes/purge_one.rb` (RUBY) | Magnitude: 11.12 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Function Declarations (func_start: 4), Public / Exported Surface (api: 3)
- `activesupport/test/core_ext/array/wrap_test.rb` (RUBY) | Magnitude: 28.44 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Function Declarations (func_start: 16), Unreferenced Definitions (unreferenced_by_name: 13)
- `actioncable/lib/action_cable/connection/test_case.rb` (RUBY) | Magnitude: 92.14 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 114), Structural Keywords (return/def/void/export) (structural_boundaries: 41), State Mutation (state_mutation: 22), Branches & Conditionals (branch: 13)
- `activerecord/lib/active_record/fixtures.rb` (RUBY) | Magnitude: 176.68 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 241), Structural Keywords (return/def/void/export) (structural_boundaries: 56), State Mutation (state_mutation: 34), Function Declarations (func_start: 32)
- `activerecord/test/support/adapter_helper.rb` (RUBY) | Magnitude: 108.7 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 148), Branches & Conditionals (branch: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Function Declarations (func_start: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `activerecord/test/cases/adapters/abstract_mysql_adapter/sql_types_test.rb` (RUBY) | Magnitude: 4.64 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Test Assertions (test: 4), Function Declarations (func_start: 2)
- `actionpack/lib/action_dispatch/middleware/templates/rescues/_message_and_suggestions.html.erb` (HTML) | Magnitude: 15.44 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Server Response Boundaries (ssr_boundaries: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Variable Declarations (core_var_decl: 4)
- `actionpack/lib/action_dispatch/middleware/templates/rescues/missing_exact_template.html.erb` (HTML) | Magnitude: 17.44 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Server Response Boundaries (ssr_boundaries: 7), Calls & Signatures With Arguments (args: 4)
- `activerecord/test/models/club.rb` (RUBY) | Magnitude: 3.62 | Delta: **0.129** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Decorators, Annotations & Attributes (decorators: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Closures & Lambdas (closures: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `activesupport/lib/active_support/reloader.rb` (RUBY) | Magnitude: 50.34 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Function Declarations (func_start: 15), Public / Exported Surface (api: 6)
- `railties/lib/rails/generators/named_base.rb` (RUBY) | Magnitude: 181.76 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 164), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Function Declarations (func_start: 38), State Mutation (state_mutation: 29)
- `activerecord/lib/active_record/query_cache.rb` (RUBY) | Magnitude: 32.46 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Branches & Conditionals (branch: 6), Function Declarations (func_start: 5)
- `actionmailer/lib/action_mailer/message_delivery.rb` (RUBY) | Magnitude: 55.8 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Function Declarations (func_start: 14), State Mutation (state_mutation: 10)
- `activerecord/lib/active_record/connection_adapters/sql_type_metadata.rb` (RUBY) | Magnitude: 24.18 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 11), State Mutation (state_mutation: 6), Short-Circuit Boolean Operators (short_circuit: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `activesupport/lib/active_support/core_ext/module/delegation.rb` (RUBY) | Magnitude: 7.54 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Commented-Out Code (dead_code: 24), Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Private Scope (private/static/_name) (encapsulation: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `actionmailbox/lib/action_mailbox.rb` (RUBY) | Magnitude: 1.96 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 6), Class / Struct Declarations (class_start: 1)
- `activerecord/lib/arel/nodes.rb` (RUBY) | Magnitude: 7.7 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 50), Imports & Includes (import: 50)
- `actionpack/lib/action_controller.rb` (RUBY) | Magnitude: 3.42 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Imports & Includes (import: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Closures & Lambdas (closures: 4)
- `activerecord/lib/active_record/base.rb` (RUBY) | Magnitude: 3.96 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 59), Space Indentation (indent_spaces: 50), Commented-Out Code (dead_code: 12), Imports & Includes (import: 11)
- `activerecord/lib/active_record/connection_adapters/postgresql/oid.rb` (RUBY) | Magnitude: 3.18 | Delta: **0.131** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 30), Imports & Includes (import: 26), Space Indentation (indent_spaces: 6), Class / Struct Declarations (class_start: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `actionpack/lib/action_dispatch/testing/assertions.rb` (RUBY) | Magnitude: 10.06 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Imports & Includes (import: 3), Branches & Conditionals (branch: 2)
- `activesupport/lib/active_support/core_ext/hash.rb` (RUBY) | Magnitude: 1.66 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 8)
- `actioncable/test/javascript/src/test.js` (JAVASCRIPT) | Magnitude: 14.16 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 8)
- `activerecord/test/cases/binary_test.rb` (RUBY) | Magnitude: 16.58 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Test Assertions (test: 16), Variable Declarations (core_var_decl: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6)
- `guides/source/epub/toc.ncx.erb` (HTML) | Magnitude: 26.08 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 18), Server Response Boundaries (ssr_boundaries: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `activemodel/lib/active_model/serialization.rb` (RUBY) | Magnitude: 39.8 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Commented-Out Code (dead_code: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Branches & Conditionals (branch: 9)
- `actioncable/test/connection/client_socket_test.rb` (RUBY) | Magnitude: 30.92 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 13), State Mutation (state_mutation: 11), Closures & Lambdas (closures: 11)
- `activesupport/test/constantize_test_helpers.rb` (RUBY) | Magnitude: 9.3 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Function Declarations (func_start: 3), Closures & Lambdas (closures: 2)
- `activesupport/lib/active_support/core_ext/range/compare_range.rb` (RUBY) | Magnitude: 61.74 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Branches & Conditionals (branch: 12), Short-Circuit Boolean Operators (short_circuit: 12)
- `activejob/lib/active_job/railtie.rb` (RUBY) | Magnitude: 19.26 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), Closures & Lambdas (closures: 25), State Mutation (state_mutation: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `tools/rail_inspector/lib/rail_inspector/configuring/check/framework_defaults.rb` (RUBY) | Magnitude: 0.04 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), State Mutation (state_mutation: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Branches & Conditionals (branch: 6)
- `actionpack/lib/abstract_controller/translation.rb` (RUBY) | Magnitude: 32.9 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 7), State Mutation (state_mutation: 6), Branches & Conditionals (branch: 4)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `railties/lib/rails/application/configuration.rb` -> Churn: **94.16%** | Cog Load: 92.3674% | Debt: 8.2507%
- `actionpack/lib/action_controller/metal/live.rb` -> Churn: **67.89%** | Cog Load: 84.9511% | Debt: 9.4523%
- `railties/lib/rails/application.rb` -> Churn: **66.5%** | Cog Load: 72.4092% | Debt: 0.0%
- `actiontext/lib/action_text/markdown_conversion.rb` -> Churn: **60.99%** | Cog Load: 74.8061% | Debt: 0.0%
- `activerecord/lib/active_record/connection_adapters/abstract/database_statements.rb` -> Churn: **60.81%** | Cog Load: 91.8117% | Debt: 11.3099%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `activerecord/lib/arel/visitors/to_sql.rb` -> **Said Kaldybaev** (100.0% isolated ownership) | Magnitude: 1222.18
- `activerecord/test/cases/associations/has_many_associations_test.rb` -> **Abdelkader Boudih** (100.0% isolated ownership) | Magnitude: 1095.76
- `activerecord/lib/active_record/connection_adapters/postgresql/schema_statements.rb` -> **Tobias Egli** (100.0% isolated ownership) | Magnitude: 918.04
- `activerecord/lib/active_record/reflection.rb` -> **Felix Descoteaux** (100.0% isolated ownership) | Magnitude: 798.6
- `activerecord/test/cases/associations/eager_test.rb` -> **Abdelkader Boudih** (100.0% isolated ownership) | Magnitude: 690.76

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `activerecord/lib/active_record.rb` -> **Severity: 2.809** (Bridge: 0.0281 * Flux: 99.9231%)
- `activesupport/lib/active_support/values/time_zone.rb` -> **Severity: 1.768** (Bridge: 0.0177 * Flux: 99.8223%)
- `activerecord/lib/active_record/reflection.rb` -> **Severity: 1.443** (Bridge: 0.0144 * Flux: 99.9928%)
- `activerecord/lib/active_record/connection_adapters/abstract/connection_pool.rb` -> **Severity: 1.413** (Bridge: 0.0141 * Flux: 99.9991%)
- `activesupport/lib/active_support/cache.rb` -> **Severity: 1.357** (Bridge: 0.016 * Flux: 85.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `activesupport/lib/active_support/concern.rb` -> **Severity: 8.25** (Embedded: 0.1231 * Error Risk: 67.033%)
- `activesupport/lib/active_support/core_ext/enumerable.rb` -> **Severity: 7.201** (Embedded: 0.1167 * Error Risk: 61.7273%)
- `activesupport/lib/active_support/testing/assertions.rb` -> **Severity: 6.412** (Embedded: 0.0728 * Error Risk: 88.0797%)
- `activesupport/lib/active_support/core_ext/erb/util.rb` -> **Severity: 6.382** (Embedded: 0.0834 * Error Risk: 76.5547%)
- `activesupport/lib/active_support/inflector/methods.rb` -> **Severity: 6.028** (Embedded: 0.0873 * Error Risk: 69.0556%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `activesupport/lib/active_support/concern.rb` -> **Severity: 1375.32** (Blast Radius: 22.922 * Doc Risk: 60.0%)
- `activerecord/lib/active_record/type_caster/map.rb` -> **Severity: 587.3** (Blast Radius: 5.873 * Doc Risk: 100.0%)
- `activerecord/test/cases/arel/helper.rb` -> **Severity: 407.1** (Blast Radius: 4.071 * Doc Risk: 100.0%)
- `activesupport/lib/active_support.rb` -> **Severity: 377.1** (Blast Radius: 3.771 * Doc Risk: 100.0%)
- `railties/test/isolation/abstract_unit.rb` -> **Severity: 327.386** (Blast Radius: 3.577 * Doc Risk: 91.5254%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 260 literal sites + 5 sites through wrappers = 265
- **`panics_and_aborts`:** 2077 literal sites + 69 sites through wrappers = 2146

- `assert_nothing_raised` (function, panics_and_aborts, primitive): 6 call sites in 3 files -- `activesupport/lib/active_support/testing/assertions.rb`
- `delete_entry` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `activesupport/lib/active_support/cache.rb`
- `cached_statement` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `activerecord/test/cases/bind_parameter_test.rb`
- `indexes` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `activerecord/lib/active_record/connection_adapters/abstract/schema_statements.rb`
- `format_datetime` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `actionview/lib/action_view/helpers/tags/datetime_field.rb`
- `read_entry` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `activesupport/lib/active_support/cache.rb`
- `checkout_and_verify` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `activerecord/lib/active_record/connection_adapters/abstract/connection_pool.rb`
- `data_source_sql` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `activerecord/lib/active_record/connection_adapters/abstract/schema_statements.rb`
- `enhance_prepare_task_with_output` (function, debug_prints, primitive): 2 call sites in 1 files -- `railties/test/commands/test_test.rb`
- `marshal_load` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `activesupport/lib/active_support/cache/serializer_with_fallback.rb`
- `replace` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `activerecord/lib/active_record/associations/singular_association.rb`
- `write_entry` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `activesupport/lib/active_support/cache.rb`
*(+37 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 141023 call pairs -- scoped 18.5%, unique 1.5%, ambiguous 42.5%, external 37.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| ruby | 137550 | 17.8% | 1.6% | 43.4% | 37.2% |
| javascript | 3402 | 46.6% | 0.0% | 5.8% | 47.7% |
| html | 71 | 21.1% | 0.0% | 0.0% | 78.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 2741 source files by call graph, 0 headers by include count, 1650 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `activesupport/lib/active_support/deprecation/proxy_wrappers.rb` | 463 (+4 possible) | 890 | 657 |
| `activesupport/lib/active_support/testing/assertions.rb` | 296 | 1685 | 196 |
| `activesupport/lib/active_support/core_ext/array/grouping.rb` | 132 | 205 | 151 |
| `actionpack/lib/action_dispatch/http/mime_type.rb` | 125 (+141 possible) | 151 | 164 |
| `activerecord/lib/active_record/relation/query_methods.rb` | 98 (+24 possible) | 671 | 743 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @rollup/plugin-node-resolve | 4 | 4 | 0 |
| @rollup/plugin-commonjs | 3 | 3 | 0 |
| rollup-plugin-terser | 3 | 3 | 0 |
| @eslint/js | 1 | 1 | 0 |
| @rails/actiontext | 1 | 1 | 0 |
| @rails/activestorage | 1 | 1 | 0 |
| eslint-plugin-import | 1 | 1 | 0 |
| globals | 1 | 1 | 0 |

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
