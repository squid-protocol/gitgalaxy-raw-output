# ARCHITECTURAL_BRIEF: wordpress
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/WordPress/WordPress.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2988 analyzed artifact(s), 520400 LOC.
- **Load-bearing artifact:** `wp-includes/functions.php` -- 368 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `wp-settings.php` -- pulls in 322 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `wp-includes/js/mediaelement/mediaelement-and-player.js` at magnitude 10767.52 (structural weight, not risk).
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
| Total Artifacts | 6068 |
| Analyzed Artifacts (Scanned) | 2988 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 3080 |
| Total LOC | 520400 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 49.2% |
| Dominant Lang | PHP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3997 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1407 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 10.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.0996 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 74 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PHP | 1582 | 292809 | 52.9% |
| CSS | 584 | 111992 | 19.5% |
| XML | 358 | 10 | 12.0% |
| JAVASCRIPT | 210 | 92273 | 7.0% |
| JSON | 168 | 22964 | 5.6% |
| HTML | 59 | 350 | 2.0% |
| PLAINTEXT | 27 | 2 | 0.9% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 2986 |
| unknown | unknown | 2 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 34%, Declarative / Non-Code 30%, Large Core Modules (3) 12%, Large Core Modules 9%, Large Core Modules (2) 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 2950 | 98.7% |
| Unknown | 2 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 25 | 0.8% |
| Static: Minified & Vendor Opaque Mass | 11 | 0.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 3080*

**Composition by Extension & Reason:**
- `.css`: 792x Excluded (ignored directory: dist), 422x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 14x Excluded (Machine-Generated Source Code Signature: 814 LOC)
- `.js`: 245x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 220x Excluded (ignored directory: dist), 58x Excluded (ignored directory: build)
- `.php`: 176x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 98x Excluded (ignored directory: dist), 44x Excluded (ignored directory: third-party)
- `.woff2`: 315x Excluded (Explicitly Denied Extension: '.woff2')
- `.png`: 160x Excluded (Explicitly Denied Extension: '.png')
- `.jpg`: 85x Excluded (Explicitly Denied Extension: '.jpg')
- `.gif`: 62x Excluded (Explicitly Denied Extension: '.gif')
- `.woff`: 54x Excluded (Explicitly Denied Extension: '.woff')
- `.map`: 52x Excluded (ignored directory: dist)
- `.webp`: 46x Excluded (Explicitly Denied Extension: '.webp')
- `.txt`: 38x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 17x Excluded (ignored directory: build), 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Static Asset Blob without Intent: 1726 LOC)
- `.ttf`: 13x Excluded (Explicitly Denied Extension: '.ttf')
- `.svg`: 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.eot`: 7x Excluded (Explicitly Denied Extension: '.eot')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.9 | 14.0 | 3.4 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 96.0 | 27.2 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 14.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 14.6 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 1.5 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 36.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 11.4 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.7 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 5.6 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 7.6 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 5833 | 656 | 4 | `wp-includes/class-wp-xmlrpc-server.php` |
| cleanup | 1174 | 354 | 1 | `wp-admin/includes/class-pclzip.php` |
| guards | 16507 | 1079 | 13 | `wp-includes/class-wp-theme-json.php` |
| danger | 3911 | 463 | 2 | `wp-admin/includes/class-pclzip.php` |
| concurrency | 627 | 84 | 0 | `wp-includes/js/mediaelement/mediaelement-and-player.js` |
| connectivity | 7796 | 635 | 7 | `wp-content/themes/twentytwentyone/assets/css/style-editor.css` |
| io | 1296 | 151 | 0 | `wp-admin/includes/class-pclzip.php` |
| crypto | 0 | 0 | 0 | - |
| ipc | 37 | 19 | 0 | `wp-admin/js/updates.js` |
| time | 661 | 153 | 0 | `wp-includes/js/jquery/ui/datepicker.js` |
| serialization | 212 | 111 | 0 | `wp-admin/js/image-edit.js` |
| regex | 2159 | 323 | 1 | `wp-includes/js/codemirror/csslint.js` |
| events | 1592 | 150 | 0 | `wp-includes/js/mediaelement/mediaelement-and-player.js` |
| tests | 90 | 13 | 0 | `wp-includes/js/codemirror/esprima.js` |
| docs | 24656 | 1901 | 23 | `wp-includes/js/media-views.js` |
| debt | 5382 | 689 | 3 | `wp-admin/includes/meta-boxes.php` |
| mutation | 95163 | 1440 | 69 | `wp-includes/js/mediaelement/mediaelement-and-player.js` |
| dead_code | 5395 | 767 | 5 | `wp-includes/deprecated.php` |
| credential | 27 | 18 | 0 | `wp-includes/pluggable.php` |
| threat | 551 | 44 | 0 | `wp-includes/js/twemoji.js` |
| ml_ai | 21 | 9 | 0 | `wp-includes/deprecated.php` |
| ui | 3735 | 507 | 2 | `wp-content/themes/twentytwenty/style-rtl.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `wp-admin/includes/class-pclzip.php` (Hits: 96)
- `wp-content/themes/twentyfifteen/assets/fonts/noto-sans-plus-noto-serif-plus-inconsolata.css` (Hits: 66)
- `wp-content/themes/twentyfifteen/assets/fonts/noto-sans-plus-noto-serif.css` (Hits: 60)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **functions.php** (`wp-includes/functions.php`) — 368 inbound connections
2. **formatting.php** (`wp-includes/formatting.php`) — 305 inbound connections
3. **load.php** (`wp-includes/load.php`) — 246 inbound connections
4. **plugin.php** (`wp-includes/plugin.php`) — 188 inbound connections
5. **post.php** (`wp-includes/post.php`) — 170 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **wp-settings.php** (`wp-settings.php`) — 322 outbound dependencies
2. **class-wp-customize-manager.php** (`wp-includes/class-wp-customize-manager.php`) — 42 outbound dependencies
3. **csslint.js** (`wp-includes/js/codemirror/csslint.js`) — 34 outbound dependencies
4. **style.scss** (`wp-content/themes/twentytwentyone/assets/sass/style.scss`) — 32 outbound dependencies
5. **admin.php** (`wp-admin/includes/admin.php`) — 31 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `encoding` **(Compute Cores)** (@ `wp-includes/SimplePie/src/Misc.php`) -> Impact: **1211.1** | LOC: 1312
  * *Intent:* /** * Normalize an encoding name * * This is automatically generated by create.php * * To generate it, run `php create.php` on the command line, and c...
- `map_meta_cap` **(Many-Argument Workhorses)** (@ `wp-includes/capabilities.php`) -> Impact: **653.8** | LOC: 836
  * *Intent:* * @since 5.3.0 Formalized the existing and already documented `...$args` parameter * by adding it to the function signature. * @since 5.7.0 Added the ...
- `_plural` **(Compute Cores)** (@ `wp-includes/js/mediaelement/mediaelement-and-player.js`) -> Impact: **538.5** | LOC: 170
- `_plural` **(Compute Cores)** (@ `wp-includes/js/mediaelement/mediaelement.js`) -> Impact: **538.5** | LOC: 170
- `MediaElementPlayer` **(Compute Cores)** (@ `wp-includes/js/mediaelement/mediaelement-and-player.js`) -> Impact: **523.6** | LOC: 1673
- `get_enclosures` **(I/O & Config Routines)** (@ `wp-includes/SimplePie/src/Item.php`) -> Impact: **473.2** | LOC: 1365
  * *Intent:* /** * Get all available enclosures (podcasts, etc.) * * Supports the <enclosure> RSS tag, as well as Media RSS and iTunes RSS. * * At this point, we'r...
- `get_posts` **(I/O & Config Routines)** (@ `wp-includes/class-wp-query.php`) -> Impact: **470.7** | LOC: 1774
  * *Intent:* /** * Retrieves an array of posts based on query variables. * * There are a few filters and actions that can be used to modify the post * database que...
- `redirect_canonical` **(Many-Argument Workhorses)** (@ `wp-includes/canonical.php`) -> Impact: **466.5** | LOC: 808
  * *Intent:* * * @since 2.3.0 * * @global WP_Rewrite $wp_rewrite WordPress rewrite component. * @global bool $is_IIS * @global WP_Query $wp_query WordPress Query o...
- `t` **(Compute Cores)** (@ `wp-includes/js/mediaelement/mediaelement-and-player.js`) -> Impact: **405.0** | LOC: 209
- `t` **(Compute Cores)** (@ `wp-includes/js/mediaelement/mediaelement.js`) -> Impact: **405.0** | LOC: 209

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `wp-includes` | 254 | 130915.0 | 30.33% | 50.63% |
| `wp-admin/includes` | 105 | 57170.28 | 36.74% | 56.46% |
| `wp-includes/js` | 48 | 21018.38 | 47.57% | 25.05% |
| `wp-admin/js` | 49 | 20868.82 | 36.57% | 13.32% |
| `wp-includes/js/mediaelement` | 9 | 16727.09 | 41.61% | 23.57% |
| `wp-includes/rest-api/endpoints` | 45 | 15014.04 | 31.12% | 28.13% |
| `wp-includes/js/jquery/ui` | 37 | 13343.74 | 59.66% | 30.28% |
| `wp-includes/SimplePie/src` | 22 | 13115.82 | 35.51% | 64.67% |
| `wp-includes/js/codemirror` | 5 | 12539.8 | 60.46% | 16.7% |
| `wp-includes/blocks` | 83 | 9429.62 | 33.08% | 1.1% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `wp-admin/includes/class-wp-internal-pointers.php` -> **100.0%** Exposure
- `wp-admin/includes/ms-deprecated.php` -> **100.0%** Exposure
- `wp-admin/includes/noop.php` -> **100.0%** Exposure
- `wp-includes/SimplePie/src/HTTP/Psr7Response.php` -> **100.0%** Exposure
- `wp-includes/SimplePie/src/HTTP/RawTextResponse.php` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `wp-admin/admin-header.php` -> **100.0%** Exposure
- `wp-admin/comment.php` -> **100.0%** Exposure
- `wp-admin/customize.php` -> **100.0%** Exposure
- `wp-admin/edit-comments.php` -> **100.0%** Exposure
- `wp-admin/edit-form-blocks.php` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `wp-includes/deprecated.php` -> **206** Orphaned Functions | **0** Duplicates
- `wp-includes/functions.php` -> **120** Orphaned Functions | **0** Duplicates
- `wp-admin/includes/ajax-actions.php` -> **94** Orphaned Functions | **0** Duplicates
- `wp-includes/js/mediaelement/mediaelement-and-player.js` -> **10** Orphaned Functions | **69** Duplicates
- `wp-includes/post.php` -> **70** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `494` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `2023` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `wp-includes/js/mediaelement/mediaelement-and-player.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.454)
- **Top Global Matches:** file_cluster_4: 8.454, file_cluster_6: 12.113, file_cluster_12: 13.824
- **Magnitude:** 10767.52 | **LOC:** 8541 | **CtrlFlow:** 30.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.8%), Concurrency Surface (formerly Concurrency) (89.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 99.6753% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_plural` **(Compute Cores)** (Impact: 538.5)
  * `MediaElementPlayer` **(Compute Cores)** (Impact: 523.6)
  * `t` **(Compute Cores)** (Impact: 405.0)
  * `buildprogress` **(Many-Argument Workhorses)** (Impact: 316.3)
  * `_pluralForms` **(Compute Cores)** (Impact: 269.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 55 instances
* *Amplified Cascading Flux:* 1075 instances
* *Async & Concurrency (weighted view):* 361
* *State Mutation (weighted view):* 3635
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1571`, Structural Keywords (return/def/void/export) `structural_boundaries: 1364`, Calls & Signatures With Arguments `args: 696`, Function Declarations `func_start: 660`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 42`, Process Exit, Eval & Shell Execution `high_risk_execution: 29`, State Mutation `state_mutation: 1485`, Duplicated Logic `duplicate_logic: 69`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 109`, Async & Concurrency `concurrency: 86`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.168
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wp-includes/js/codemirror/esprima.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.849)
- **Top Global Matches:** file_cluster_4: 6.849, file_cluster_6: 11.114, file_cluster_15: 11.757
- **Magnitude:** 6297.8 | **LOC:** 6709 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseClassElement` **(Compute Cores)** (Impact: 65.5)
    * *Intent:* // https://tc39.github.io/ecma262/#sec-class-definitions
  * `parseObjectProperty` **(Compute Cores)** (Impact: 59.4)
  * `parseForStatement` **(I/O & Config Routines)** (Impact: 55.3)
    * *Intent:* // https://tc39.github.io/ecma262/#sec-for-statement // https://tc39.github.io/ecma262/#sec-for-in-a...
  * `isKeyword` **(Compute Cores)** (Impact: 55.1)
    * *Intent:* // https://tc39.github.io/ecma262/#sec-keywords
  * `scanPunctuator` **(Compute Cores)** (Impact: 54.0)
    * *Intent:* // https://tc39.github.io/ecma262/#sec-punctuators
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 28 instances
* *Amplified Cascading Flux:* 903 instances
* *Async & Concurrency (weighted view):* 172
* *State Mutation (weighted view):* 3363
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1082`, Structural Keywords (return/def/void/export) `structural_boundaries: 1323`, Calls & Signatures With Arguments `args: 430`, Function Declarations `func_start: 315`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 1557`, Commented-Out Code `dead_code: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 118`, Async & Concurrency `concurrency: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 32`, Test Assertions `test: 77`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.168
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wp-includes/js/codemirror/csslint.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.385)
- **Top Global Matches:** file_cluster_4: 10.385, file_cluster_15: 12.576, file_cluster_10: 13.439
- **Magnitude:** 6147.22 | **LOC:** 10859 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **34**; blast radius 0.168; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.1%), Complexity Load (formerly Cognitive Load) (63.7%)
- **Documentation Coverage:** 50.4854% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prototype` **(I/O & Config Routines)** (Impact: 399.4)
  * `PropertyValuePart` **(Many-Argument Workhorses)** (Impact: 153.4)
    * *Intent:* /** * Represents a single part of a CSS property value, meaning that it represents * just one part o...
  * `clone` **(Many-Argument Workhorses)** (Impact: 127.8)
    * *Intent:* * Caution: if `circular` is false and `parent` contains circular references, * your program may ente...
  * `_clone` **(Compute Cores)** (Impact: 86.3)
    * *Intent:* // recurse this function so we don't reset allParents and allChildren
  * `_getToken` **(I/O & Config Routines)** (Impact: 56.0)
    * *Intent:* /** * Overrides the TokenStreamBase method of the same name * to produce CSS tokens. */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 817 instances
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 2724
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 961`, Structural Keywords (return/def/void/export) `structural_boundaries: 767`, Calls & Signatures With Arguments `args: 488`, Function Declarations `func_start: 337`
* *Risk/State:* State Mutation `state_mutation: 1090`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 23`, Duplicated Logic `duplicate_logic: 13`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Public / Exported Surface `api: 31`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 77`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 206`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.168
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` EventTarget, StringReader, SyntaxError, SyntaxUnit, TokenStreamBase, Colors, Combinator, EventTarget...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wp-includes/js/mediaelement/mediaelement.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.346)
- **Top Global Matches:** file_cluster_4: 7.346, file_cluster_6: 11.585, file_cluster_12: 12.514
- **Magnitude:** 5690.36 | **LOC:** 3985 | **CtrlFlow:** 34.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.6%), Complexity Load (formerly Cognitive Load) (98.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 99.5792% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_plural` **(Compute Cores)** (Impact: 538.5)
  * `t` **(Compute Cores)** (Impact: 405.0)
  * `_pluralForms` **(Compute Cores)** (Impact: 269.1)
  * `MediaElement` **(Many-Argument Workhorses)** (Impact: 246.7)
  * `create` **(Many-Argument Workhorses)** (Impact: 188.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 47 instances
* *Amplified Cascading Flux:* 476 instances
* *Async & Concurrency (weighted view):* 302
* *State Mutation (weighted view):* 1657
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 825`, Structural Keywords (return/def/void/export) `structural_boundaries: 768`, Calls & Signatures With Arguments `args: 354`, Function Declarations `func_start: 330`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 705`, Duplicated Logic `duplicate_logic: 31`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 100`, Async & Concurrency `concurrency: 67`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.168
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wp-includes/functions.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.313)
- **Top Global Matches:** file_cluster_4: 5.313, file_cluster_6: 10.067, file_cluster_15: 11.178
- **Magnitude:** 5289.42 | **LOC:** 9256 | **CtrlFlow:** 24.9% | **Authorship Centralization:** 44.4%
- **Blast Radius:** changing it is visible to **368** in-repo importer(s); it depends on **7**; blast radius 49.613; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (89.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wp_unique_filename` **(Many-Argument Workhorses)** (Impact: 86.2)
    * *Intent:* * before the extension, and will continue adding numbers until the filename * is unique. * * The cal...
  * `wp_timezone_choice` **(Many-Argument Workhorses)** (Impact: 75.3)
    * *Intent:* /** * Gives a nicely-formatted list of timezone strings. * * @since 2.9.0 * @since 4.7.0 Added the `...
  * `wp_check_filetype_and_ext` **(Many-Argument Workhorses)** (Impact: 73.5)
    * *Intent:* * * @param string $file Full path to the file. * @param string $filename The name of the file (may d...
  * `recurse_dirsize` **(Many-Argument Workhorses)** (Impact: 69.8)
    * *Intent:* * @since 5.6.0 The `$directory_cache` parameter was added. * * @param string $directory Full path of...
  * `wp_date` **(Many-Argument Workhorses)** (Impact: 56.0)
    * *Intent:* * * Note that, unlike `date_i18n()`, this function accepts a true Unix timestamp, not summed * with ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 895 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 10
* *Async & Concurrency (weighted view):* 30
* *State Mutation (weighted view):* 2820
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 833`, Structural Keywords (return/def/void/export) `structural_boundaries: 631`, Calls & Signatures With Arguments `args: 249`, Function Declarations `func_start: 214`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, Process Exit, Eval & Shell Execution `high_risk_execution: 12`, State Mutation `state_mutation: 1030`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 120`
* *Architecture:* File & Network I/O `io: 13`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 136`, Documentation Blocks `doc: 295`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 49.613
  * `Betweenness (structural):` 0.008806 | `Closeness (structural):` 0.145614
  * `Imports (Out-Degree: 37):` file.php', class-IXR.php', class-phpass.php', default-widgets.php', option.php', version.php', db-error.php'
  * `Imported By (In-Degree: 368):` (Excluded from Brief to save tokens)

### `wp-content/themes/twentytwenty/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.168
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wp-content/themes/twentytwentyone/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.168
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wp-admin/js/customize-controls.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.378)
- **Top Global Matches:** file_cluster_4: 8.378, file_cluster_15: 9.917, file_cluster_10: 10.035
- **Magnitude:** 4693.02 | **LOC:** 9390 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.4%), Complexity Load (formerly Cognitive Load) (46.7%)
- **Documentation Coverage:** 24.8869% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `save` **(Compute Cores)** (Impact: 88.1)
    * *Intent:* * Updates to the changeset are transactional. If any of the settings * are invalid then none of them...
  * `initialize` **(Many-Argument Workhorses)** (Impact: 58.6)
    * *Intent:* */
  * `submit` **(I/O & Config Routines)** (Impact: 58.0)
  * `initStickyHeaders` **(I/O & Config Routines)** (Impact: 51.2)
    * *Intent:* /* * Sticky header feature. */
  * `requestChangesetUpdate` **(Many-Argument Workhorses)** (Impact: 44.1)
    * *Intent:* * * * If not provided, then the changes will still be obtained from unsaved dirty settings. */...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 639 instances
* *Async & Concurrency (weighted view):* 49
* *State Mutation (weighted view):* 2316
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 799`, Structural Keywords (return/def/void/export) `structural_boundaries: 528`, Calls & Signatures With Arguments `args: 640`, Function Declarations `func_start: 320`
* *Risk/State:* State Mutation `state_mutation: 1038`, TODO / Stub Markers `planned_debt: 9`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Async & Concurrency `concurrency: 9`
* *Defense:* Documentation Blocks `doc: 255`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.168
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wp-includes/post.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.543)
- **Top Global Matches:** file_cluster_4: 6.543, file_cluster_15: 11.253, file_cluster_6: 11.898
- **Magnitude:** 4688.0 | **LOC:** 8698 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 44.4%
- **Blast Radius:** changing it is visible to **170** in-repo importer(s); blast radius 10.672; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.9%), Debt Markers (formerly Tech Debt) (53.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wp_insert_post` **(Many-Argument Workhorses)** (Impact: 345.4)
    * *Intent:* * If the taxonomy is hierarchical, the term list needs to be * either an array of term IDs or a comm...
  * `wp_unique_post_slug` **(Many-Argument Workhorses)** (Impact: 113.9)
    * *Intent:* * Computes a unique slug for the post, when given the desired slug and some post details. * * @since...
  * `sanitize_post_field` **(Many-Argument Workhorses)** (Impact: 61.5)
    * *Intent:* * Possible context values are: 'raw', 'edit', 'db', 'display', 'attribute' and * 'js'. The 'display'...
  * `wp_mime_type_icon` **(Many-Argument Workhorses)** (Impact: 60.8)
    * *Intent:* /** * Retrieves the icon for a MIME type or attachment. * * @since 2.1.0 * @since 6.5.0 Added the `$...
  * `get_pages` **(Many-Argument Workhorses)** (Impact: 51.3)
    * *Intent:* * @type int $parent Page ID to return direct children of. Default -1, or no restriction. * @type str...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 816 instances
* *Manual Memory Allocation (weighted view):* 12
* *State Mutation (weighted view):* 2555
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 705`, Structural Keywords (return/def/void/export) `structural_boundaries: 513`, Calls & Signatures With Arguments `args: 148`, Function Declarations `func_start: 145`
* *Risk/State:* State Mutation `state_mutation: 923`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 70`
* *Architecture:* File & Network I/O `io: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 154`, Documentation Blocks `doc: 259`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.672
  * `Betweenness (structural):` 0.001408 | `Closeness (structural):` 0.113183
  * `Imports (Out-Degree: 29):` None
  * `Imported By (In-Degree: 170):` (Excluded from Brief to save tokens)

### `wp-includes/class-wp-xmlrpc-server.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.994)
- **Top Global Matches:** file_cluster_4: 5.994, file_cluster_6: 9.756, file_cluster_9: 12.341
- **Magnitude:** 4674.48 | **LOC:** 7228 | **CtrlFlow:** 23.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.8%), Complexity Load (formerly Cognitive Load) (35.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mw_newPost` **(Many-Argument Workhorses)** (Impact: 173.3)
    * *Intent:* * * @since 1.5.0 * * @param array $args { * Method arguments. Note: arguments must be ordered as doc...
  * `mw_editPost` **(Many-Argument Workhorses)** (Impact: 166.8)
    * *Intent:* * * @since 1.5.0 * * @param array $args { * Method arguments. Note: arguments must be ordered as doc...
  * `_insert_post` **(Many-Argument Workhorses)** (Impact: 141.2)
    * *Intent:* /** * Helper method for wp_newPost() and wp_editPost(), containing shared logic. * * @since 3.4.0 * ...
  * `pingback_ping` **(Many-Argument Workhorses)** (Impact: 53.2)
    * *Intent:* * Retrieves a pingback and registers it. * * @since 1.5.0 * * @global wpdb $wpdb WordPress database ...
  * `wp_newComment` **(Compute Cores)** (Impact: 49.3)
    * *Intent:* * * @since 2.7.0 * * @param array $args { * Method arguments. Note: arguments must be ordered as doc...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 18 instances
* *Amplified Cascading Flux:* 879 instances
* *Manual Memory Allocation (weighted view):* 187
* *State Mutation (weighted view):* 2780
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 833`, Structural Keywords (return/def/void/export) `structural_boundaries: 775`, Calls & Signatures With Arguments `args: 107`, Function Declarations `func_start: 106`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1022`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 92`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 200`, Documentation Blocks `doc: 224`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.168
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 38):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wp-admin/includes/class-pclzip.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 14.32)
- **Top Global Matches:** file_cluster_8: 14.32, file_cluster_3: 21.98, file_cluster_6: 22.327
- **Magnitude:** 3997.44 | **LOC:** 5733 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.265; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `privParseOptions` **(Many-Argument Workhorses)** (Impact: 211.9)
    * *Intent:* // Function : privParseOptions() // Description : // This internal methods reads the variable list o...
  * `privExtractByRule` **(Many-Argument Workhorses)** (Impact: 183.0)
    * *Intent:* // Description : // Extract a file or directory depending of rules (by index, by name, ...) // Param...
  * `privExtractFile` **(Many-Argument Workhorses)** (Impact: 166.7)
    * *Intent:* // -------------------------------------------------------------------------------- // -------------...
  * `privDeleteByRule` **(Many-Argument Workhorses)** (Impact: 99.7)
    * *Intent:* // -------------------------------------------------------------------------------- // -------------...
  * `privAddFile` **(Many-Argument Workhorses)** (Impact: 99.4)
    * *Intent:* // -------------------------------------------------------------------------------- // -------------...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 698 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 2205
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 675`, Structural Keywords (return/def/void/export) `structural_boundaries: 293`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 437`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 809`, Commented-Out Code `dead_code: 30`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* File & Network I/O `io: 96`, Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 69`, Resource Cleanup (close/free/dispose) `cleanup: 39`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.265
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.061537
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `wp-includes/class-wp-query.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.701)
- **Top Global Matches:** file_cluster_4: 6.701, file_cluster_6: 9.656, file_cluster_12: 13.247
- **Magnitude:** 3949.96 | **LOC:** 5114 | **CtrlFlow:** 31.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **39** in-repo importer(s); blast radius 2.282; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (48.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_posts` **(I/O & Config Routines)** (Impact: 470.7)
    * *Intent:* /** * Retrieves an array of posts based on query variables. * * There are a few filters and actions ...
  * `parse_query` **(Many-Argument Workhorses)** (Impact: 236.9)
    * *Intent:* * @type array $tax_query An associative array of WP_Tax_Query arguments. * See WP_Tax_Query::__const...
  * `parse_tax_query` **(Many-Argument Workhorses)** (Impact: 77.4)
    * *Intent:* /** * Parses various taxonomy related query vars. * * For BC, this method is not marked as protected...
  * `parse_orderby` **(Compute Cores)** (Impact: 62.5)
    * *Intent:* /** * Converts the given orderby alias (if allowed) to a properly-prefixed value. * * @since 4.0.0 *...
  * `parse_search` **(Many-Argument Workhorses)** (Impact: 38.0)
    * *Intent:* /** * Generates SQL for the WHERE clause based on passed search terms. * * @since 3.7.0 * * @global ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 779 instances
* *Api Near Db Sink:* 1 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 2500
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 681`, Structural Keywords (return/def/void/export) `structural_boundaries: 234`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 942`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 110`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 204`, Documentation Blocks `doc: 192`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.282
  * `Betweenness (structural):` 0.000288 | `Closeness (structural):` 0.082543
  * `Imports (Out-Degree: 19):` None
  * `Imported By (In-Degree: 39):` (Excluded from Brief to save tokens)

### `wp-includes/formatting.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.566)
- **Top Global Matches:** file_cluster_4: 6.566, file_cluster_15: 10.096, file_cluster_16: 11.402
- **Magnitude:** 3728.72 | **LOC:** 6293 | **CtrlFlow:** 19.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **305** in-repo importer(s); blast radius 25.871; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (74.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sanitize_option` **(Many-Argument Workhorses)** (Impact: 245.9)
    * *Intent:* /** * Sanitizes various option values based on the nature of the option. * * This is basically a swi...
  * `wptexturize` **(Many-Argument Workhorses)** (Impact: 84.4)
    * *Intent:* * * Code within certain HTML blocks are skipped. * * Do not use this function before the {@see 'init...
  * `esc_url` **(Many-Argument Workhorses)** (Impact: 53.0)
    * *Intent:* * is applied to the returned cleaned URL. * * @since 2.8.0 * @since 6.9.0 Prepends `https://` to the...
  * `force_balance_tags` **(I/O & Config Routines)** (Impact: 41.5)
    * *Intent:* * 1.0 First Version} * * @since 2.0.4 * @since 5.3.0 Improve accuracy and add support for custom ele...
  * `human_time_diff` **(Many-Argument Workhorses)** (Impact: 39.9)
    * *Intent:* /** * Determines the difference between two timestamps. * * The difference is returned in a human-re...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 696 instances
* *State Mutation (weighted view):* 2275
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 518`, Structural Keywords (return/def/void/export) `structural_boundaries: 338`, Calls & Signatures With Arguments `args: 128`, Function Declarations `func_start: 120`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 883`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 66`
* *Architecture:* File & Network I/O `io: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Documentation Blocks `doc: 191`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.871
  * `Betweenness (structural):` 0.00354 | `Closeness (structural):` 0.132502
  * `Imports (Out-Degree: 21):` None
  * `Imported By (In-Degree: 305):` (Excluded from Brief to save tokens)

### `wp-includes/js/media-views.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 9.23)
- **Top Global Matches:** file_cluster_10: 9.23, file_cluster_15: 9.262, file_cluster_11: 9.968
- **Magnitude:** 3663.76 | **LOC:** 10605 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 66.7%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.1%), Complexity Load (formerly Cognitive Load) (31.0%)
- **Documentation Coverage:** 38.2876% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createToolbar` **(I/O & Config Routines)** (Impact: 49.2)
  * `toggleSelectionHandler` **(Compute Cores)** (Impact: 32.2)
    * *Intent:* /** */
  * `toggleSelection` **(Compute Cores)** (Impact: 31.9)
    * *Intent:* /** */
  * `set` **(Many-Argument Workhorses)** (Impact: 21.9)
    * *Intent:* /** */
  * `update` **(Compute Cores)** (Impact: 20.6)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 424 instances
* *Async & Concurrency (weighted view):* 16
* *State Mutation (weighted view):* 1710
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 512`, Structural Keywords (return/def/void/export) `structural_boundaries: 613`, Calls & Signatures With Arguments `args: 590`, Function Declarations `func_start: 434`
* *Risk/State:* State Mutation `state_mutation: 862`, TODO / Stub Markers `planned_debt: 9`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 23`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 77`, Async & Concurrency `concurrency: 6`
* *Defense:* Documentation Blocks `doc: 637`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.168
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wp-includes/general-template.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.204)
- **Top Global Matches:** file_cluster_6: 6.204, file_cluster_4: 8.664, file_cluster_15: 16.308
- **Magnitude:** 3645.66 | **LOC:** 5424 | **CtrlFlow:** 27.6% | **Authorship Centralization:** 55.6%
- **Blast Radius:** changing it is visible to **98** in-repo importer(s); it depends on **3**; blast radius 6.911; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (46.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wp_get_code_editor_settings` **(Many-Argument Workhorses)** (Impact: 134.8)
    * *Intent:* * @param array $args { * Args. * * @type string $type The MIME type of the file to be edited. * @typ...
  * `get_bloginfo` **(Many-Argument Workhorses)** (Impact: 105.6)
    * *Intent:* * * Deprecated arguments include: * * - 'siteurl' - Use 'url' instead * - 'home' - Use 'url' instead...
  * `get_calendar` **(Many-Argument Workhorses)** (Impact: 82.1)
    * *Intent:* * @global int $monthnum * @global int $year * @global WP_Locale $wp_locale WordPress date and time l...
  * `wp_get_archives` **(Many-Argument Workhorses)** (Impact: 80.8)
    * *Intent:* * @type string $before Markup to prepend to the beginning of each link. Default empty. * @type strin...
  * `wp_title` **(Many-Argument Workhorses)** (Impact: 74.7)
    * *Intent:* * using the seplocation parameter and setting the value to 'right'. This change * was introduced aro...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 713 instances
* *State Mutation (weighted view):* 2216
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 609`, Structural Keywords (return/def/void/export) `structural_boundaries: 220`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 94`
* *Risk/State:* State Mutation `state_mutation: 790`, Unreferenced Definitions `unreferenced_by_name: 49`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 71`, Documentation Blocks `doc: 194`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.911
  * `Betweenness (structural):` 0.000997 | `Closeness (structural):` 0.103045
  * `Imports (Out-Degree: 32):` $search_form_template, class-wp-editor.php', readonly.php'
  * `Imported By (In-Degree: 98):` (Excluded from Brief to save tokens)

### `wp-includes/link-template.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.898)
- **Top Global Matches:** file_cluster_4: 5.898, file_cluster_15: 9.097, file_cluster_16: 10.318
- **Magnitude:** 3632.08 | **LOC:** 4905 | **CtrlFlow:** 27.3% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **151** in-repo importer(s); blast radius 13.271; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.2%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (52.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_avatar_data` **(Many-Argument Workhorses)** (Impact: 101.1)
    * *Intent:* * Default null. * @type array $processed_args When the function returns, the value will be the proce...
  * `get_adjacent_post` **(Many-Argument Workhorses)** (Impact: 77.8)
    * *Intent:* * @since 2.5.0 * * @global wpdb $wpdb WordPress database abstraction object. * * @param bool $in_sam...
  * `get_permalink` **(Many-Argument Workhorses)** (Impact: 43.4)
    * *Intent:* /** * Retrieves the full permalink for the current post or post ID. * * @since 1.0.0 * * @param int|...
  * `get_attachment_link` **(Many-Argument Workhorses)** (Impact: 37.8)
    * *Intent:* /** * Retrieves the permalink for an attachment. * * This can be used in the WordPress Loop or outsi...
  * `get_boundary_post` **(Many-Argument Workhorses)** (Impact: 33.8)
    * *Intent:* * Boundary being either the first or last post by publish date within the constraints specified * by...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 711 instances
* *State Mutation (weighted view):* 2251
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 437`, Structural Keywords (return/def/void/export) `structural_boundaries: 268`, Calls & Signatures With Arguments `args: 117`, Function Declarations `func_start: 117`
* *Risk/State:* State Mutation `state_mutation: 829`, Unreferenced Definitions `unreferenced_by_name: 52`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 93`, Documentation Blocks `doc: 203`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 13.271
  * `Betweenness (structural):` 0.001409 | `Closeness (structural):` 0.105449
  * `Imports (Out-Degree: 26):` None
  * `Imported By (In-Degree: 151):` (Excluded from Brief to save tokens)

### `wp-admin/includes/ajax-actions.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.129)
- **Top Global Matches:** file_cluster_8: 9.129, file_cluster_6: 9.661, file_cluster_4: 17.529
- **Magnitude:** 3606.44 | **LOC:** 5648 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.168; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (82.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wp_ajax_replyto_comment` **(Many-Argument Workhorses)** (Impact: 51.5)
    * *Intent:* /** * Handles replying to a comment via AJAX. * * @since 3.1.0 * * @param string $action Action to p...
  * `_wp_ajax_delete_comment_response` **(Many-Argument Workhorses)** (Impact: 45.8)
    * *Intent:* // Ajax helpers. // /** * Sends back current comment total and new page links if they need to be upd...
  * `wp_ajax_parse_embed` **(I/O & Config Routines)** (Impact: 40.6)
    * *Intent:* /** * Applies [embed] Ajax handlers to a string. * * @since 4.0.0 * * @global WP_Post $post Global p...
  * `wp_ajax_wp_privacy_erase_personal_data` **(I/O & Config Routines)** (Impact: 38.5)
    * *Intent:* /** * Handles erasing personal data via AJAX. * * @since 4.9.6 */
  * `wp_ajax_wp_privacy_export_personal_data` **(I/O & Config Routines)** (Impact: 35.2)
    * *Intent:* /** * Handles exporting a user's personal data via AJAX. * * @since 4.9.6 */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 718 instances
* *Manual Memory Allocation (weighted view):* 27
* *State Mutation (weighted view):* 2245
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 742`, Structural Keywords (return/def/void/export) `structural_boundaries: 174`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 96`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 809`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 94`
* *Architecture:* Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 237`, Documentation Blocks `doc: 136`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.168
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 61):` class-wp-community-events.php', class-wp-debug-data.php', class-wp-site-health.php', class-wp-site-icon.php', class-wp-upgrader.php', dashboard.php', edit-tag-messages.php', image-edit.php'...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wp-includes/PHPMailer/PHPMailer.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.744)
- **Top Global Matches:** file_cluster_4: 5.744, file_cluster_6: 7.458, file_cluster_15: 13.703
- **Magnitude:** 3600.48 | **LOC:** 5526 | **CtrlFlow:** 22.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 0.699; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.4%), Debt Markers (formerly Tech Debt) (44.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createBody` **(I/O & Config Routines)** (Impact: 59.0)
    * *Intent:* /** * Assemble the message body. * Returns an empty string on failure. * * @throws Exception * * @re...
  * `smtpConnect` **(Compute Cores)** (Impact: 58.2)
    * *Intent:* /** * Initiate a connection to an SMTP server. * Returns false if the operation failed. * * @param a...
  * `wrapText` **(Many-Argument Workhorses)** (Impact: 56.5)
    * *Intent:* /** * Word-wrap message. * For use with mailers that do not automatically perform wrapping * and for...
  * `msgHTML` **(Many-Argument Workhorses)** (Impact: 55.0)
    * *Intent:* * If you don't provide a $basedir, relative paths will be left untouched (and thus probably break in...
  * `encodeHeader` **(Compute Cores)** (Impact: 54.5)
    * *Intent:* /** * Encode a header value (not including its label) optimally. * Picks shortest of Q, B, or none. ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 593 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 36
* *State Mutation (weighted view):* 1981
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 559`, Structural Keywords (return/def/void/export) `structural_boundaries: 390`, Calls & Signatures With Arguments `args: 138`, Function Declarations `func_start: 128`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 795`, Commented-Out Code `dead_code: 4`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 42`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 149`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 124`, Documentation Blocks `doc: 220`, Immutability (const/readonly/final) `immutability_locks: 33`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.699
  * `Betweenness (structural):` 0.002209 | `Closeness (structural):` 0.053012
  * `Imports (Out-Degree: 3):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `wp-includes/class-wp-theme-json.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.354)
- **Top Global Matches:** file_cluster_6: 6.354, file_cluster_8: 11.352, file_cluster_4: 13.639
- **Magnitude:** 3271.86 | **LOC:** 4835 | **CtrlFlow:** 25.8% | **Authorship Centralization:** 35.7%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); blast radius 1.59; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.3%), Complexity Load (formerly Cognitive Load) (46.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_layout_styles` **(Many-Argument Workhorses)** (Impact: 125.6)
    * *Intent:* /** * Gets the CSS layout rules for a particular block from theme.json layout definitions. * * @sinc...
  * `compute_style_properties` **(Many-Argument Workhorses)** (Impact: 89.8)
    * *Intent:* * @since 5.9.0 Added the `$settings` and `$properties` parameters. * @since 6.1.0 Added `$theme_json...
  * `get_styles_for_block` **(Many-Argument Workhorses)** (Impact: 84.5)
    * *Intent:* /** * Gets the CSS rules for a particular block from theme.json. * * @since 6.1.0 * @since 6.6.0 Set...
  * `sanitize` **(Many-Argument Workhorses)** (Impact: 69.6)
    * *Intent:* /** * Sanitizes the input according to the schemas. * * @since 5.8.0 * @since 5.9.0 Added the `$vali...
  * `get_block_nodes` **(Many-Argument Workhorses)** (Impact: 64.2)
    * *Intent:* * @since 6.3.0 Refactored and stabilized selectors API. * @since 6.6.0 Added optional selectors and ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 572 instances
* *State Mutation (weighted view):* 1808
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 558`, Structural Keywords (return/def/void/export) `structural_boundaries: 331`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 664`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 231`, Documentation Blocks `doc: 96`, Immutability (const/readonly/final) `immutability_locks: 18`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.59
  * `Betweenness (structural):` 0.000498 | `Closeness (structural):` 0.075142
  * `Imports (Out-Degree: 13):` None
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `wp-includes/deprecated.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.365)
- **Top Global Matches:** file_cluster_12: 8.365, file_cluster_15: 9.503, file_cluster_4: 10.331
- **Magnitude:** 3157.42 | **LOC:** 6531 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 28.6%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 0.173; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_links` **(Many-Argument Workhorses)** (Impact: 90.6)
    * *Intent:* * @param bool $show_images Optional. Whether to show images (if defined). Default true. * @param str...
  * `_wp_theme_json_webfonts_handler` **(I/O & Config Routines)** (Impact: 88.7)
    * *Intent:* * b. It does not expose API ins or outs for consumption. * c. It only works with a theme's `theme.js...
  * `block_core_navigation_submenu_build_css_colors` **(Many-Argument Workhorses)** (Impact: 41.0)
    * *Intent:* /** * Build an array with CSS classes and inline styles defining the colors * which will be applied ...
  * `the_content_rss` **(Many-Argument Workhorses)** (Impact: 29.0)
    * *Intent:* * will be removed. * * @since 0.71 * * @deprecated 2.9.0 Use the_content_feed() * @see the_content_f...
  * `wp_get_loading_attr_default` **(Compute Cores)** (Impact: 26.1)
    * *Intent:* * within the main content. If the element is the very first content element, the `loading` attribute...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 522 instances
* *State Mutation (weighted view):* 1783
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 386`, Structural Keywords (return/def/void/export) `structural_boundaries: 601`, Calls & Signatures With Arguments `args: 262`, Function Declarations `func_start: 242`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, State Mutation `state_mutation: 739`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 206`
* *Architecture:* File & Network I/O `io: 6`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 76`, Documentation Blocks `doc: 271`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.173
  * `Betweenness (structural):` 8e-06 | `Closeness (structural):` 0.000335
  * `Imports (Out-Degree: 45):` class-wp-press-this-plugin.php'
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `wp-includes/class-wp-customize-manager.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.297)
- **Top Global Matches:** file_cluster_4: 7.297, file_cluster_6: 8.812, file_cluster_15: 13.989
- **Magnitude:** 3095.14 | **LOC:** 6163 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **42**; blast radius 0.426; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.9%), Complexity Load (formerly Cognitive Load) (45.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `import_theme_starter_content` **(Defensive Guards)** (Impact: 207.5)
    * *Intent:* /** * Imports theme starter content into the customized state. * * @since 4.7.0 * * @param array $st...
  * `save_changeset_post` **(Many-Argument Workhorses)** (Impact: 124.5)
    * *Intent:* * @param array $args { * Args for changeset post. * * @type array $data Optional additional changese...
  * `save` **(I/O & Config Routines)** (Impact: 56.5)
    * *Intent:* /** * Handles customize_save WP Ajax request to save/update a changeset. * * @since 3.4.0 * @since 4...
  * `_publish_changeset_values` **(Compute Cores)** (Impact: 42.3)
    * *Intent:* * called directly and instead `wp_publish_post()` should be used. * * Please note that if the settin...
  * `customize_pane_settings` **(I/O & Config Routines)** (Impact: 40.5)
    * *Intent:* /** * Prints JavaScript settings for parent window. * * @since 4.4.0 */
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 514 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 1677
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 565`, Structural Keywords (return/def/void/export) `structural_boundaries: 407`, Calls & Signatures With Arguments `args: 119`, Function Declarations `func_start: 117`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 649`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 112`, Imports & Includes `import: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 169`, Documentation Blocks `doc: 178`, Locks & Synchronization `sync_locks: 10`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.426
  * `Betweenness (structural):` 0.002919 | `Closeness (structural):` 0.072061
  * `Imports (Out-Degree: 52):` file.php', image.php', media.php', theme.php', update.php', class-wp-customize-control.php', class-wp-customize-nav-menus.php', class-wp-customize-panel.php'...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `wp-includes/html-api/class-wp-html-processor.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.046)
- **Top Global Matches:** file_cluster_8: 7.046, file_cluster_6: 14.73, file_cluster_4: 23.167
- **Magnitude:** 2925.48 | **LOC:** 6708 | **CtrlFlow:** 44.9% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 0.314; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.5%), Complexity Load (formerly Cognitive Load) (55.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `step_in_body` **(I/O & Config Routines)** (Impact: 322.4)
    * *Intent:* * Parses next element in the 'in body' insertion mode. * * This internal function performs the 'in b...
  * `is_special` **(Compute Cores)** (Impact: 139.8)
    * *Intent:* /** * Returns whether an element of a given name is in the HTML special category. * * @since 6.4.0 *...
  * `step_in_foreign_content` **(I/O & Config Routines)** (Impact: 121.2)
    * *Intent:* * Parses next element in the 'in foreign content' insertion mode. * * This internal function perform...
  * `step` **(Compute Cores)** (Impact: 79.3)
    * *Intent:* /** * Steps through the HTML document and stop at the next tag, if any. * * @since 6.4.0 * * @throws...
  * `step_in_table` **(I/O & Config Routines)** (Impact: 67.0)
    * *Intent:* * Parses next element in the 'in table' insertion mode. * * This internal function performs the 'in ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 329 instances
* *Manual Memory Allocation (weighted view):* 13
* *State Mutation (weighted view):* 1049
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1081`, Structural Keywords (return/def/void/export) `structural_boundaries: 539`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 391`, TODO / Stub Markers `planned_debt: 59`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 99`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.314
  * `Betweenness (structural):` 0.000485 | `Closeness (structural):` 0.06646
  * `Imports (Out-Degree: 7):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `wp-includes/SimplePie/src/Item.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.838)
- **Top Global Matches:** file_cluster_6: 6.838, file_cluster_4: 10.635, file_cluster_8: 15.616
- **Magnitude:** 2919.56 | **LOC:** 2367 | **CtrlFlow:** 32.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.8%), Complexity Load (formerly Cognitive Load) (75.2%), Debt Markers (formerly Tech Debt) (26.0%)
- **Documentation Coverage:** 4.1667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_enclosures` **(I/O & Config Routines)** (Impact: 473.2)
    * *Intent:* /** * Get all available enclosures (podcasts, etc.) * * Supports the <enclosure> RSS tag, as well as...
  * `get_links` **(Defensive Guards)** (Impact: 30.9)
    * *Intent:* /** * Get all links for the item * * Uses `<atom:link>`, `<link>` or `<guid>` * * @since Beta 2 * @p...
  * `get_description` **(Compute Cores)** (Impact: 30.0)
    * *Intent:* * Get the content for the item * * Prefers summaries over full content , but will return full conten...
  * `get_date` **(Compute Cores)** (Impact: 27.6)
    * *Intent:* /** * Get the posting date/time for the item * * Uses `<atom:published>`, `<atom:updated>`, `<atom:i...
  * `get_authors` **(Defensive Guards)** (Impact: 26.1)
    * *Intent:* /** * Get all authors for the item * * Uses `<atom:author>`, `<author>`, `<dc:creator>` or `<itunes:...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 640 instances
* *State Mutation (weighted view):* 2079
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 517`, Structural Keywords (return/def/void/export) `structural_boundaries: 200`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 799`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 251`, Documentation Blocks `doc: 39`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.168
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wp-includes/taxonomy.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.757)
- **Top Global Matches:** file_cluster_6: 5.757, file_cluster_4: 8.771, file_cluster_8: 16.347
- **Magnitude:** 2808.02 | **LOC:** 5160 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **72** in-repo importer(s); blast radius 4.626; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.8%), Debt Markers (formerly Tech Debt) (56.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wp_insert_term` **(Many-Argument Workhorses)** (Impact: 88.4)
    * *Intent:* * * @type string $alias_of Slug of the term to make this term an alias of. * Default empty string. A...
  * `wp_set_object_terms` **(Many-Argument Workhorses)** (Impact: 66.1)
    * *Intent:* * exists under. * * @since 2.3.0 * * @global wpdb $wpdb WordPress database abstraction object. * * @...
  * `get_term_by` **(Many-Argument Workhorses)** (Impact: 57.0)
    * *Intent:* * @since 5.5.0 Added 'ID' as an alias of 'id' for the `$field` parameter. * * @see sanitize_term_fie...
  * `wp_update_term` **(Many-Argument Workhorses)** (Impact: 54.3)
    * *Intent:* * @param int $term_id The ID of the term. * @param string $taxonomy The taxonomy of the term. * @par...
  * `wp_delete_term` **(Many-Argument Workhorses)** (Impact: 54.1)
    * *Intent:* * @param string $taxonomy Taxonomy name. * @param array|string $args { * Optional. Array of argument...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 476 instances
* *Manual Memory Allocation (weighted view):* 31
* *State Mutation (weighted view):* 1503
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 438`, Structural Keywords (return/def/void/export) `structural_boundaries: 355`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 80`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 551`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 39`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 109`, Documentation Blocks `doc: 160`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.626
  * `Betweenness (structural):` 0.000551 | `Closeness (structural):` 0.090774
  * `Imports (Out-Degree: 19):` None
  * `Imported By (In-Degree: 72):` (Excluded from Brief to save tokens)

### `wp-includes/media.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.51)
- **Top Global Matches:** file_cluster_6: 5.51, file_cluster_4: 11.94, file_cluster_8: 12.804
- **Magnitude:** 2798.14 | **LOC:** 6564 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 80.0%
- **Blast Radius:** changing it is visible to **47** in-repo importer(s); it depends on **5**; blast radius 3.15; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.0%), Complexity Load (formerly Cognitive Load) (33.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wp_get_loading_optimization_attributes` **(Many-Argument Workhorses)** (Impact: 86.7)
    * *Intent:* * * If any of these attributes are already present in the given attributes, they will not be modifie...
  * `wp_calculate_image_srcset` **(Many-Argument Workhorses)** (Impact: 83.9)
    * *Intent:* * * @since 4.4.0 * * @param int[] $size_array { * An array of width and height values. * * @type int...
  * `image_resize_dimensions` **(Many-Argument Workhorses)** (Impact: 75.1)
    * *Intent:* * @param int $orig_w Original width in pixels. * @param int $orig_h Original height in pixels. * @pa...
  * `wp_get_attachment_image` **(Many-Argument Workhorses)** (Impact: 72.3)
    * *Intent:* * @type string $alt Image description for the alt attribute. * @type string $srcset The 'srcset' att...
  * `wp_img_tag_add_loading_optimization_attrs` **(Many-Argument Workhorses)** (Impact: 58.7)
    * *Intent:* /** * Adds optimization attributes to an `img` HTML tag. * * @since 6.3.0 * * @param string $image T...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 496 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 1525
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 408`, Structural Keywords (return/def/void/export) `structural_boundaries: 238`, Calls & Signatures With Arguments `args: 104`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 533`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 104`, Documentation Blocks `doc: 186`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.15
  * `Betweenness (structural):` 0.000322 | `Closeness (structural):` 0.094999
  * `Imports (Out-Degree: 23):` class-avif-info.php', class-wp-image-editor-gd.php', class-wp-image-editor-imagick.php', class-wp-image-editor.php', media-template.php'
  * `Imported By (In-Degree: 47):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `wp-includes/js/jquery/ui/controlgroup.js` (JAVASCRIPT) | Magnitude: 123.14 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 210), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Variable Declarations (core_var_decl: 31), Branches & Conditionals (branch: 30)
- `wp-admin/js/svg-painter.js` (JAVASCRIPT) | Magnitude: 80.64 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 84), State Mutation (state_mutation: 16), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 14)
- `wp-includes/js/media-views.js` (JAVASCRIPT) | Magnitude: 3663.76 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 5273), State Mutation (state_mutation: 862), Documentation Blocks (doc: 637), Structural Keywords (return/def/void/export) (structural_boundaries: 613)
- `wp-content/themes/twentytwentyone/assets/sass/05-blocks/social-icons/_style.scss` (CSS) | Magnitude: 0.76 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 12), Class / Struct Declarations (class_start: 6), Closures & Lambdas (closures: 2)
- `wp-content/themes/twentytwentyone/assets/sass/05-blocks/latest-posts/_editor.scss` (CSS) | Magnitude: 0.23 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 108), Closures & Lambdas (closures: 17), Class / Struct Declarations (class_start: 14), Branches & Conditionals (branch: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `wp-includes/sitemaps/providers/class-wp-sitemaps-posts.php` (PHP) | Magnitude: 113.26 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 95), State Mutation (state_mutation: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Documentation Blocks (doc: 13)
- `wp-includes/Requests/src/Response/Headers.php` (PHP) | Magnitude: 47.26 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Branches & Conditionals (branch: 10), Documentation Blocks (doc: 7)
- `wp-includes/js/mediaelement/mediaelementplayer-legacy.css` (CSS) | Magnitude: 0.97 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 417), Class / Struct Declarations (class_start: 147), UI Components (ui_framework: 38), Immutability (const/readonly/final) (immutability_locks: 11)
- `wp-includes/js/mediaelement/mediaelementplayer.css` (CSS) | Magnitude: 0.97 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 417), Class / Struct Declarations (class_start: 147), UI Components (ui_framework: 38), Immutability (const/readonly/final) (immutability_locks: 11)
- `wp-includes/customize/class-wp-customize-media-control.php` (PHP) | Magnitude: 79.94 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 93), State Mutation (state_mutation: 19), Branches & Conditionals (branch: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `wp-admin/includes/class-wp-filesystem-direct.php` (PHP) | Magnitude: 428.06 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 285), Structural Keywords (return/def/void/export) (structural_boundaries: 90), State Mutation (state_mutation: 68), Branches & Conditionals (branch: 60)
- `wp-admin/includes/class-ftp-pure.php` (PHP) | Magnitude: 204.38 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 139), State Mutation (state_mutation: 41), Branches & Conditionals (branch: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 38)
- `wp-admin/css/install.css` (CSS) | Magnitude: 0.72 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 198), Class / Struct Declarations (class_start: 95), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 6), File & Network I/O (io: 4)
- `wp-content/plugins/hello.php` (PHP) | Magnitude: 21.24 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 40), Class / Struct Declarations (class_start: 8), State Mutation (state_mutation: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `wp-includes/SimplePie/src/Cache/File.php` (PHP) | Magnitude: 36.72 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Documentation Blocks (doc: 11), Calls & Signatures With Arguments (args: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `wp-admin/includes/class-automatic-upgrader-skin.php` (PHP) | Magnitude: 71.26 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 55), State Mutation (state_mutation: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Branches & Conditionals (branch: 9)
- `wp-includes/pluggable-deprecated.php` (PHP) | Magnitude: 38.32 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Calls & Signatures With Arguments (args: 18), Branches & Conditionals (branch: 14)
- `wp-includes/js/jquery/ui/progressbar.js` (JAVASCRIPT) | Magnitude: 62.38 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 113), Branches & Conditionals (branch: 14), State Mutation (state_mutation: 12), Calls & Signatures With Arguments (args: 11)
- `wp-includes/js/jquery/ui/dialog.js` (JAVASCRIPT) | Magnitude: 435.6 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 711), Branches & Conditionals (branch: 83), State Mutation (state_mutation: 64), Calls & Signatures With Arguments (args: 63)
- `wp-content/themes/twentynineteen/inc/template-tags.php` (PHP) | Magnitude: 66.7 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 139), Branches & Conditionals (branch: 25), Calls & Signatures With Arguments (args: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `wp-includes/class-wp-url-pattern-prefixer.php` (PHP) | Magnitude: 44.98 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 11), State Mutation (state_mutation: 8), Documentation Blocks (doc: 7)
- `wp-includes/rest-api/endpoints/class-wp-rest-template-autosaves-controller.php` (PHP) | Magnitude: 108.18 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 146), State Mutation (state_mutation: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Documentation Blocks (doc: 13)
- `wp-includes/l10n/class-wp-translation-controller.php` (PHP) | Magnitude: 335.88 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 196), State Mutation (state_mutation: 59), Branches & Conditionals (branch: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 54)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `wp-includes/php-ai-client/src/Providers/Models/Contracts/ModelInterface.php` (PHP) | Magnitude: 33.12 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Documentation Blocks (doc: 5), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4)
- `wp-includes/php-ai-client/src/Results/Contracts/ResultInterface.php` (PHP) | Magnitude: 36.77 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Documentation Blocks (doc: 6), Calls & Signatures With Arguments (args: 5), Function Declarations (func_start: 5)
- `wp-content/themes/twentytwentyone/assets/sass/style.scss` (CSS) | Magnitude: 0.78 | Delta: **0.261** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Imports & Includes (import: 32), Documentation Blocks (doc: 1)
- `wp-content/themes/twentytwentyone/assets/sass/05-blocks/blocks.scss` (CSS) | Magnitude: 0.78 | Delta: **0.27** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Imports & Includes (import: 31)
- `wp-content/themes/twentytwentyone/assets/sass/05-blocks/blocks-editor.scss` (CSS) | Magnitude: 0.78 | Delta: **0.278** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Imports & Includes (import: 30)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `wp-content/themes/twentytwentyone/assets/sass/04-elements/links.scss` (CSS) | Magnitude: 0.8 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 43), Class / Struct Declarations (class_start: 12), Defensive Checks (assert/try/guards) (safety: 6), Closures & Lambdas (closures: 6)
- `wp-admin/css/wp-admin.css` (CSS) | Magnitude: 0.77 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Imports & Includes (import: 15)
- `wp-content/themes/twentynineteen/style.scss` (CSS) | Magnitude: 0.77 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Imports & Includes (import: 15), Authorship Tags (ownership: 1)
- `wp-includes/blocks/post-comments-count.php` (PHP) | Magnitude: 17.7 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 4), State Mutation (state_mutation: 3), Documentation Blocks (doc: 3)
- `wp-trackback.php` (PHP) | Magnitude: 84.06 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 71), State Mutation (state_mutation: 32), Branches & Conditionals (branch: 21), Defensive Checks (assert/try/guards) (safety: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `wp-includes/rest-api/endpoints/class-wp-rest-plugins-controller.php` (PHP) | Magnitude: 377.06 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 615), Structural Keywords (return/def/void/export) (structural_boundaries: 142), Branches & Conditionals (branch: 66), State Mutation (state_mutation: 60)
- `wp-includes/admin-bar.php` (PHP) | Magnitude: 630.78 | Delta: **0.144** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 890), Branches & Conditionals (branch: 119), State Mutation (state_mutation: 106), Structural Keywords (return/def/void/export) (structural_boundaries: 62)
- `wp-admin/js/widgets/media-widgets.js` (JAVASCRIPT) | Magnitude: 672.8 | Delta: **0.146** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 718), State Mutation (state_mutation: 154), Variable Declarations (core_var_decl: 102), Branches & Conditionals (branch: 95)
- `wp-includes/atomlib.php` (PHP) | Magnitude: 376.58 | Delta: **0.169** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 232), State Mutation (state_mutation: 91), Branches & Conditionals (branch: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 39)
- `wp-admin/js/widgets/text-widgets.js` (JAVASCRIPT) | Magnitude: 272.88 | Delta: **0.177** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 302), State Mutation (state_mutation: 51), Variable Declarations (core_var_decl: 40), Branches & Conditionals (branch: 39)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `wp-includes/js/autosave.js` (JAVASCRIPT) | Magnitude: 670.58 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 415), State Mutation (state_mutation: 74), Variable Declarations (core_var_decl: 67), Short-Circuit Boolean Operators (short_circuit: 64)
- `wp-includes/SimplePie/src/Source.php` (PHP) | Magnitude: 539.28 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 357), State Mutation (state_mutation: 120), Structural Keywords (return/def/void/export) (structural_boundaries: 103), Branches & Conditionals (branch: 91)
- `wp-includes/php-ai-client/src/Providers/OpenAiCompatibleImplementation/AbstractOpenAiCompatibleTextGenerationModel.php` (PHP) | Magnitude: 409.38 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 298), Structural Keywords (return/def/void/export) (structural_boundaries: 96), Branches & Conditionals (branch: 80), State Mutation (state_mutation: 79)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `wp-includes/widgets/class-wp-widget-tag-cloud.php` (PHP) | Magnitude: 124.54 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 91), Print / Console Output (debug_prints: 25), State Mutation (state_mutation: 24), Branches & Conditionals (branch: 22)
- `wp-includes/customize/class-wp-customize-nav-menu-location-control.php` (PHP) | Magnitude: 29.64 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 23), Space Indentation (indent_spaces: 11), State Mutation (state_mutation: 7), Branches & Conditionals (branch: 6)
- `wp-admin/js/plugin-install.js` (JAVASCRIPT) | Magnitude: 57.08 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 132), State Mutation (state_mutation: 17), Branches & Conditionals (branch: 15), Calls & Signatures With Arguments (args: 15)
- `wp-admin/link-parse-opml.php` (PHP) | Magnitude: 58.26 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 31), Branches & Conditionals (branch: 12), State Mutation (state_mutation: 12), Defensive Checks (assert/try/guards) (safety: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `wp-includes/js/codemirror/esprima.js` -> **Weston Ruter** (100.0% isolated ownership) | Magnitude: 6297.8
- `wp-includes/js/codemirror/csslint.js` -> **Weston Ruter** (100.0% isolated ownership) | Magnitude: 6147.22
- `wp-includes/class-wp-xmlrpc-server.php` -> **Weston Ruter** (100.0% isolated ownership) | Magnitude: 4674.48
- `wp-includes/PHPMailer/PHPMailer.php` -> **Sergey Biryukov** (100.0% isolated ownership) | Magnitude: 3600.48
- `wp-includes/class-wp-customize-manager.php` -> **Weston Ruter** (100.0% isolated ownership) | Magnitude: 3095.14

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `wp-includes/functions.php` -> **Severity: 0.881** (Bridge: 0.0088 * Flux: 100.0%)
- `wp-includes/theme.php` -> **Severity: 0.654** (Bridge: 0.0065 * Flux: 100.0%)
- `wp-includes/rest-api.php` -> **Severity: 0.482** (Bridge: 0.0048 * Flux: 100.0%)
- `wp-includes/formatting.php` -> **Severity: 0.354** (Bridge: 0.0035 * Flux: 100.0%)
- `wp-includes/pluggable.php` -> **Severity: 0.329** (Bridge: 0.0033 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `wp-includes/functions.php` -> **Severity: 11.342** (Embedded: 0.1456 * Error Risk: 77.892%)
- `wp-includes/formatting.php` -> **Severity: 10.601** (Embedded: 0.1325 * Error Risk: 80.0064%)
- `wp-includes/link-template.php` -> **Severity: 9.299** (Embedded: 0.1054 * Error Risk: 88.1877%)
- `wp-includes/pluggable.php` -> **Severity: 8.806** (Embedded: 0.1082 * Error Risk: 81.4194%)
- `wp-includes/capabilities.php` -> **Severity: 8.617** (Embedded: 0.1105 * Error Risk: 77.9687%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `wp-includes/class-pop3.php` -> **Severity: 658.474** (Blast Radius: 7.971 * Doc Risk: 82.6087%)
- `wp-includes/class-phpass.php` -> **Severity: 172.5** (Blast Radius: 1.725 * Doc Risk: 100.0%)
- `wp-admin/includes/class-ftp.php` -> **Severity: 47.7** (Blast Radius: 0.477 * Doc Risk: 100.0%)
- `wp-includes/Requests/src/Hooks.php` -> **Severity: 32.5** (Blast Radius: 0.975 * Doc Risk: 33.3333%)
- `wp-admin/includes/class-pclzip.php` -> **Severity: 26.5** (Blast Radius: 0.265 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 4677 literal sites + 1249 sites through wrappers = 5926
- **`panics_and_aborts`:** 1053 literal sites + 2 sites through wrappers = 1055

- `_e` (function, debug_prints, primitive): 865 call sites in 92 files -- `wp-includes/l10n.php`
- `esc_html_e` (function, debug_prints, primitive): 84 call sites in 16 files -- `wp-includes/l10n.php`
- `esc_attr_e` (function, debug_prints, primitive): 76 call sites in 30 files -- `wp-includes/l10n.php`
- `submit_button` (function, debug_prints, primitive): 64 call sites in 24 files -- `wp-admin/includes/template.php`
- `_ex` (function, debug_prints, primitive): 38 call sites in 18 files -- `wp-includes/l10n.php`
- `wp_print_inline_script_tag` (function, debug_prints, primitive): 31 call sites in 23 files -- `wp-includes/script-loader.php`
- `bloginfo` (function, debug_prints, primitive): 29 call sites in 16 files -- `wp-includes/general-template.php`
- `the_post_thumbnail` (function, debug_prints, primitive): 12 call sites in 5 files -- `wp-includes/post-thumbnail-template.php`
- `comment_ID` (function, debug_prints, primitive): 8 call sites in 2 files -- `wp-includes/comment-template.php`
- `twentytwenty_the_theme_svg` (function, debug_prints, primitive): 6 call sites in 1 files -- `wp-content/themes/twentytwenty/inc/svg-icons.php`
- `language_attributes` (function, debug_prints, primitive): 5 call sites in 5 files -- `wp-includes/general-template.php`
- `the_ID` (function, debug_prints, primitive): 4 call sites in 2 files -- `wp-includes/post-template.php`
*(+17 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 74184 call pairs -- scoped 14.4%, unique 22.4%, ambiguous 9.6%, external 53.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| php | 50154 | 19.3% | 33.2% | 13.8% | 33.8% |
| javascript | 24030 | 4.3% | 0.0% | 0.8% | 94.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1109 source files by call graph, 0 headers by include count, 1879 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `wp-includes/functions.php` | 359 (+9 possible) | 1806 | 3139 |
| `wp-includes/formatting.php` | 305 (+17 possible) | 1034 | 1921 |
| `wp-includes/load.php` | 246 (+12 possible) | 995 | 1724 |
| `wp-includes/post.php` | 155 (+15 possible) | 558 | 662 |
| `wp-includes/class-wp-error.php` | 153 (+1 possible) | 562 | 526 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| espree | 1 | 1 | 0 |
| parserlib | 1 | 1 | 0 |
| postcss-calc | 1 | 1 | 0 |
| postcss-css-variables | 1 | 1 | 0 |
| postcss-discard-duplicates | 1 | 1 | 0 |
| postcss-discard-empty | 1 | 1 | 0 |
| postcss-focus-within | 1 | 1 | 0 |
| postcss-merge-rules | 1 | 1 | 0 |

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
