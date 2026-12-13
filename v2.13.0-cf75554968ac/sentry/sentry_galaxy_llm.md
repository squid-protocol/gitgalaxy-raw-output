# ARCHITECTURAL_BRIEF: sentry
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/getsentry/sentry.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 17927 analyzed artifact(s), 2480350 LOC.
- **Load-bearing artifact:** `static/app/locale.tsx` -- 2989 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/sentry/api/urls.py` -- pulls in 475 dependencies, the widest assembly point in the scan.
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
| Total Artifacts | 20173 |
| Analyzed Artifacts (Scanned) | 17927 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 2246 |
| Total LOC | 2480350 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 88.9% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5864 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0872 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 23.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | n/a (not computed) | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 601 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 8827 | 1179663 | 49.2% |
| PYTHON | 7612 | 1187882 | 42.5% |
| JSON | 683 | 90347 | 3.8% |
| XML | 216 | 566 | 1.2% |
| HTML | 183 | 8387 | 1.0% |
| PLAINTEXT | 154 | 3 | 0.9% |
| MARKDOWN | 104 | 0 | 0.6% |
| YAML | 51 | 3738 | 0.3% |
| CSS | 37 | 5940 | 0.2% |
| JAVASCRIPT | 35 | 1499 | 0.2% |
| LUA | 12 | 1747 | 0.1% |
| SHELL | 11 | 301 | 0.1% |
| MAKEFILE | 1 | 202 | 0.0% |
| DOCKERFILE | 1 | 75 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 17924 |
| unknown | unknown | 3 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 20%, Data / Markup / Trivial 17%, Declarative / Non-Code 16%, Generic / Templated Code Files 12%, Callbacks & Closures Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 17536 | 97.8% |
| Unknown | 3 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 255 | 1.4% |
| Static: Minified & Vendor Opaque Mass | 133 | 0.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 2246*

**Composition by Extension & Reason:**
- `.pysnap`: 1524x Excluded (Unsupported Extension: '.pysnap')
- `.py`: 194x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 46x Excluded (ignored directory: debug), 9x Excluded (ignored directory: caches)
- `.png`: 76x Excluded (Explicitly Denied Extension: '.png')
- `.md`: 67x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: docs)
- `.mo`: 44x Excluded (Binary Format Detected), 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.po`: 44x Unsupported Format (.po), 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.tsx`: 14x Excluded (ignored directory: debug), 2x Excluded (Machine-Generated Source Code Signature: 1895 LOC), 1x Excluded (Machine-Generated Source Code Signature: 35 LOC)
- `no_extension`: 19x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Unsupported Format (.undeterminable), 3x Excluded (Binary Format Detected)
- `.json`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (ignored directory: .vscode), 1x Excluded (Static Asset Blob without Intent: 1478 LOC)
- `.js`: 13x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (ignored directory: vendor), 1x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.woff2`: 15x Excluded (Explicitly Denied Extension: '.woff2')
- `.map`: 12x Excluded (Saturation: Line 1 exceeds 500 chars), 2x Unresolved Ambiguity (No Retainable Structure)
- `.ts`: 4x Unsupported Format (.undeterminable), 2x Excluded (ignored directory: caches), 1x Excluded (Machine-Generated Source Code Signature: 432 LOC)
- `.jpg`: 9x Excluded (Explicitly Denied Extension: '.jpg')
- `.pegjs`: 8x Excluded (Unsupported Extension: '.pegjs'), 1x Excluded (Saturation: Line 14 exceeds 500 chars)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 11.6 | 5.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 100.0 | 30.9 | 44.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 8.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.2 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 18.0 | 7.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 8.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 24.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 99.0 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.3 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 5.6 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 61.7 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.4 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 16692 | 3902 | 2 | `tests/snuba/search/test_backend.py` |
| cleanup | 12376 | 2327 | 1 | `tests/sentry/backup/test_imports.py` |
| guards | 118081 | 8345 | 15 | `tests/snuba/api/endpoints/test_organization_events.py` |
| danger | 34837 | 6163 | 5 | `src/sentry/models/__init__.py` |
| concurrency | 26953 | 2458 | 2 | `static/app/components/searchQueryBuilder/index.spec.tsx` |
| connectivity | 85454 | 13676 | 12 | `src/sentry/testutils/cases.py` |
| io | 2235 | 494 | 0 | `tests/sentry/backup/test_imports.py` |
| crypto | 183 | 135 | 0 | `src/sentry/backup/crypto.py` |
| ipc | 103 | 39 | 0 | `src/sentry/preprod/snapshots/image_diff/odiff.py` |
| time | 13261 | 1798 | 1 | `tests/snuba/api/endpoints/test_organization_events_stats.py` |
| serialization | 2639 | 890 | 0 | `tests/sentry/web/frontend/test_oauth_token.py` |
| regex | 3986 | 1101 | 0 | `static/app/data/controlsiloUrlPatterns.ts` |
| events | 5568 | 1783 | 0 | `tests/sentry/receivers/test_onboarding.py` |
| tests | 105341 | 4442 | 17 | `static/app/components/searchQueryBuilder/index.spec.tsx` |
| docs | 19558 | 4565 | 3 | `static/less/includes/bootstrap/variables.less` |
| debt | 4826 | 2037 | 1 | `eslint.config.ts` |
| mutation | 676763 | 14991 | 87 | `tests/snuba/api/endpoints/test_organization_events.py` |
| dead_code | 30203 | 5748 | 4 | `tests/sentry/dashboards/endpoints/test_organization_dashboard_details.py` |
| credential | 917 | 266 | 0 | `fixtures/vsts.py` |
| threat | 57 | 38 | 0 | `src/sentry_plugins/anonymizeip.py` |
| ml_ai | 1238 | 432 | 0 | `static/app/views/seerExplorer/hooks/useAsciiSnapshot.tsx` |
| ui | 78609 | 5788 | 13 | `static/app/components/events/interfaces/sourceMapsDebuggerModal.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/sentry/backup/test_imports.py` (Hits: 133)
- `tests/sentry/relocation/api/endpoints/test_index.py` (Hits: 81)
- `src/sentry/templates/sentry/emails/issue_alert_base.html` (Hits: 58)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **locale.tsx** (`static/app/locale.tsx`) — 2989 inbound connections
2. **cases.py** (`src/sentry/testutils/cases.py`) — 1883 inbound connections
3. **fixtures.py** (`src/sentry/testutils/fixtures.py`) — 1755 inbound connections
4. **reactTestingLibrary.tsx** (`tests/js/sentry-test/reactTestingLibrary.tsx`) — 1516 inbound connections
5. **useOrganization.tsx** (`static/app/utils/useOrganization.tsx`) — 1348 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **urls.py** (`src/sentry/api/urls.py`) — 475 outbound dependencies
2. **routes.tsx** (`static/app/router/routes.tsx`) — 310 outbound dependencies
3. **index.tsx** (`static/app/icons/index.tsx`) — 149 outbound dependencies
4. **factories.py** (`src/sentry/testutils/factories.py`) — 148 outbound dependencies
5. **cases.py** (`src/sentry/testutils/cases.py`) — 137 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `ReleaseComparisonChart` **(Many-Argument Workhorses)** (@ `static/app/views/releases/detail/overview/releaseComparisonChart/index.tsx`) -> Impact: **378.9** | LOC: 1044
- `put` **(Many-Argument Workhorses)** (@ `src/sentry/core/endpoints/project_details.py`) -> Impact: **349.6** | LOC: 511
  * *Intent:* """ Update various attributes and configurable settings for the given project. Note that solely having the **`project:read`** scope restricts updatabl...
- `update_alert_rule` **(Many-Argument Workhorses)** (@ `src/sentry/incidents/logic.py`) -> Impact: **329.8** | LOC: 266
- `Visualize` **(Defensive Guards)** (@ `static/app/views/dashboards/widgetBuilder/components/visualize/index.tsx`) -> Impact: **298.6** | LOC: 880
- `devserver` **(Many-Argument Workhorses)** (@ `src/sentry/runner/commands/devserver.py`) -> Impact: **293.7** | LOC: 359
- `getGroupActivityItem` **(Many-Argument Workhorses)** (@ `static/app/views/issueDetails/streamline/sidebar/groupActivityItem.tsx`) -> Impact: **291.4** | LOC: 685
- `useWidgetBuilderState` **(I/O & Config Routines)** (@ `static/app/views/dashboards/widgetBuilder/hooks/useWidgetBuilderState.tsx`) -> Impact: **284.8** | LOC: 915
- `Flamegraph` **(I/O & Config Routines)** (@ `static/app/components/profiling/flamegraph/flamegraph.tsx`) -> Impact: **270.5** | LOC: 1350
- `ContinuousFlamegraph` **(I/O & Config Routines)** (@ `static/app/components/profiling/flamegraph/continuousFlamegraph.tsx`) -> Impact: **268.1** | LOC: 1361
- `IssueListOverview` **(Many-Argument Workhorses)** (@ `static/app/views/issueList/overview.tsx`) -> Impact: **232.0** | LOC: 822

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `tests/snuba/api/endpoints` | 67 | 21912.62 | 11.94% | 0.0% |
| `src/sentry/api/endpoints` | 156 | 18433.54 | 38.22% | 2.39% |
| `tests/sentry/api/endpoints` | 145 | 13518.3 | 8.02% | 0.0% |
| `src/sentry/utils` | 98 | 11726.68 | 39.3% | 5.79% |
| `src/sentry/models` | 122 | 11703.3 | 29.07% | 5.99% |
| `static/app/components` | 222 | 8597.6 | 7.62% | 16.48% |
| `static/app/utils` | 263 | 8358.54 | 8.54% | 28.82% |
| `src/sentry/api/serializers/models` | 58 | 8313.54 | 40.1% | 9.14% |
| `src/sentry/snuba` | 35 | 8095.42 | 29.12% | 10.66% |
| `src/sentry/testutils` | 15 | 7675.82 | 42.86% | 19.83% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/sentry/db/models/fields/bounded.py` -> **100.0%** Exposure
- `src/sentry/integrations/services/github_copilot_identity/service.py` -> **100.0%** Exposure
- `src/sentry/relocation/services/relocation_export/service.py` -> **100.0%** Exposure
- `src/sentry/seer/entrypoints/types.py` -> **100.0%** Exposure
- `src/sentry/workflow_engine/utils/log_context.py` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `.github/workflows/scripts/compute-sentry-selected-tests.py` -> **100.0%** Exposure
- `.github/workflows/scripts/selective-testing/compute-selected-tests.py` -> **100.0%** Exposure
- `bin/benchmark_detectors` -> **100.0%** Exposure
- `bin/dump-command-help` -> **100.0%** Exposure
- `bin/find-good-catalogs` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/sentry/integrations/github/test_platform_detection.py` -> **161** Orphaned Functions | **9** Duplicates
- `tests/sentry/dashboards/endpoints/test_organization_dashboard_details.py` -> **161** Orphaned Functions | **2** Duplicates
- `tests/sentry/core/endpoints/test_organization_details.py` -> **144** Orphaned Functions | **2** Duplicates
- `tests/sentry/issues/endpoints/test_organization_group_index.py` -> **134** Orphaned Functions | **2** Duplicates
- `tests/sentry/tasks/test_post_process.py` -> **111** Orphaned Functions | **15** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `src/sentry/data/samples/expectct.json` -> **100.0%** Exposure
- `src/sentry/data/samples/hpkp.json` -> **100.0%** Exposure
- `tests/sentry/grouping/grouping_inputs/expectct.json` -> **100.0%** Exposure
- `tests/sentry/grouping/grouping_inputs/hpkp.json` -> **100.0%** Exposure
- `fixtures/github.py` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `113` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `131970` packages imported that bypass the dependency whitelist.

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `api-docs/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/sentry/testutils/pytest/template/credentials.json` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/sentry/testutils/cases.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.46)
- **Top Global Matches:** file_cluster_12: 6.46, file_cluster_5: 8.192, file_cluster_15: 9.165
- **Magnitude:** 3500.98 | **LOC:** 4265 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 20.0%
- **Blast Radius:** changing it is visible to **1883** in-repo importer(s); it depends on **137**; blast radius 4.91; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.9%), Guard Balance (formerly Safety Score) (68.2%)
- **Documentation Coverage:** 92.233% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_eap_uptime_result` **(Many-Argument Workhorses)** (Impact: 106.2)
  * `store_segment` **(Many-Argument Workhorses)** (Impact: 75.3)
  * `login_as` **(Many-Argument Workhorses)** (Impact: 67.0)
    * *Intent:* # TODO(dcramer): ideally superuser_sso would be False by default, but that would require # a lot of ...
  * `store_indexed_span` **(Many-Argument Workhorses)** (Impact: 64.5)
  * `create_processing_error` **(Many-Argument Workhorses)** (Impact: 55.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 403 instances
* *Async & Concurrency (weighted view):* 30
* *State Mutation (weighted view):* 1420
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 347`, Structural Keywords (return/def/void/export) `structural_boundaries: 852`, Calls & Signatures With Arguments `args: 202`, Function Declarations `func_start: 202`, Class / Struct Declarations `class_start: 61`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 73`, State Mutation `state_mutation: 614`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 8`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 254`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 156`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 124`, Documentation Blocks `doc: 26`, Test Assertions `test: 56`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.91
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 99):` ..shared_integrations.client.proxy, ..snuba.metrics, ..snuba.metrics.naming_layer.mri, ..types.cell, .asserts, .factories, .fixtures, .helpers...
  * `Imported By (In-Degree: 1883):` (Excluded from Brief to save tokens)

### `tests/snuba/api/endpoints/test_organization_events.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.362)
- **Top Global Matches:** file_cluster_15: 7.362, file_cluster_16: 8.196, file_cluster_2: 8.199
- **Magnitude:** 2868.82 | **LOC:** 7447 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **28**; blast radius 0.088; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (98.8%), Guard Balance (formerly Safety Score) (44.7%), Complexity Load (formerly Cognitive Load) (22.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (20.9%)
- **Documentation Coverage:** 94.4186% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_functions_dataset_simple` **(I/O & Config Routines)** (Impact: 25.5)
  * `run_test_in_query` **(Defensive Guards)** (Impact: 15.6)
  * `test_profiles_dataset_simple` **(Many-Argument Workhorses)** (Impact: 15.2)
  * `test_semver` **(Defensive Guards)** (Impact: 12.3)
  * `_setup_user_misery` **(Stateful Encapsulated Methods)** (Impact: 11.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 188 instances
* *State Mutation (weighted view):* 1625
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 143`, Structural Keywords (return/def/void/export) `structural_boundaries: 1366`, Calls & Signatures With Arguments `args: 218`, Function Declarations `func_start: 216`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 1249`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 228`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1062`, Documentation Blocks `doc: 13`, Test Assertions `test: 221`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.088
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 20):` datetime, django.test, django.urls, django.utils, math, pytest, sentry.discover.models, sentry.issues.grouptype...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `tests/sentry/integrations/github/test_platform_detection.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.568)
- **Top Global Matches:** file_cluster_15: 7.568, file_cluster_12: 8.336, file_cluster_16: 9.238
- **Magnitude:** 2354.78 | **LOC:** 2335 | **CtrlFlow:** 13.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (61.7%), Complexity Load (formerly Cognitive Load) (28.5%), Connectivity (formerly Api Exposure) (14.1%)
- **Documentation Coverage:** 93.6264% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_full_stack_repo_only_detects_top_language` **(Defensive Guards)** (Impact: 18.9)
    * *Intent:* """In a multi-language repo, only the top language's platform is processed. Only one suggestion is s...
  * `test_framework_sort_determines_ranking` **(Defensive Guards)** (Impact: 11.2)
  * `test_framework_detection_gives_high_confidence` **(Defensive Guards)** (Impact: 10.9)
  * `test_cloudflare_pages_supersedes_workers` **(Defensive Guards)** (Impact: 8.3)
  * `test_azurefunctions_detected_from_host_json` **(Defensive Guards)** (Impact: 8.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 289 instances
* *State Mutation (weighted view):* 1070
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 235`, Structural Keywords (return/def/void/export) `structural_boundaries: 618`, Calls & Signatures With Arguments `args: 228`, Function Declarations `func_start: 228`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 492`, Duplicated Logic `duplicate_logic: 9`, Unreferenced Definitions `unreferenced_by_name: 161`
* *Architecture:* Public / Exported Surface `api: 240`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 247`, Documentation Blocks `doc: 17`, Test Assertions `test: 168`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 3):` __future__, base64, collections, pytest, sentry.integrations.github.platform_detection, sentry.shared_integrations.exceptions, sentry.utils, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/sentry/testutils/factories.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.724)
- **Top Global Matches:** file_cluster_12: 6.724, file_cluster_15: 8.746, file_cluster_5: 8.823
- **Magnitude:** 1986.04 | **LOC:** 2808 | **CtrlFlow:** 10.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **76** in-repo importer(s); it depends on **148**; blast radius 0.358; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.3%)
- **Documentation Coverage:** 99.6269% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_service_hook` **(Many-Argument Workhorses)** (Impact: 41.4)
  * `create_release` **(Many-Argument Workhorses)** (Impact: 36.7)
  * `create_preprod_artifact` **(Many-Argument Workhorses)** (Impact: 27.5)
  * `create_project_rule` **(Many-Argument Workhorses)** (Impact: 27.3)
  * `store_event` **(Many-Argument Workhorses)** (Impact: 27.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 225 instances
* *State Mutation (weighted view):* 756
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 214`, Structural Keywords (return/def/void/export) `structural_boundaries: 633`, Calls & Signatures With Arguments `args: 136`, Function Declarations `func_start: 136`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 44`, State Mutation `state_mutation: 306`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 134`, Imports & Includes `import: 155`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 3`, Test Assertions `test: 2`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.358
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 119):` __future__, base64, binascii, collections.abc, contextlib, copy, datetime, django.conf...
  * `Imported By (In-Degree: 76):` (Excluded from Brief to save tokens)

### `static/app/views/dashboards/widgets/tableWidget/tableWidgetVisualization.stories.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.706)
- **Top Global Matches:** file_cluster_0: 5.706, file_cluster_2: 6.212, file_cluster_10: 6.349
- **Magnitude:** 1956.5 | **LOC:** 520 | **CtrlFlow:** 5.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (46.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (17.6%), Complexity Load (formerly Cognitive Load) (6.5%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 16):` styled, badge, button, code, react, stories, eventView, fieldRenderers...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/sentry/search/events/builder/metrics.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.947)
- **Top Global Matches:** file_cluster_4: 9.947, file_cluster_6: 10.943, file_cluster_5: 13.755
- **Magnitude:** 1898.1 | **LOC:** 1920 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **35**; blast radius 0.032; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (68.5%), Connectivity (formerly Api Exposure) (50.4%)
- **Documentation Coverage:** 62.037% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_query` **(Many-Argument Workhorses)** (Impact: 117.7)
  * `resolve_snql_function` **(Many-Argument Workhorses)** (Impact: 61.2)
  * `_get_metrics_query_from_on_demand_spec` **(Many-Argument Workhorses)** (Impact: 57.6)
  * `default_filter_converter` **(Many-Argument Workhorses)** (Impact: 50.4)
  * `resolve_top_event_conditions` **(Many-Argument Workhorses)** (Impact: 40.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 279 instances
* *State Mutation (weighted view):* 880
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 323`, Structural Keywords (return/def/void/export) `structural_boundaries: 275`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 77`, State Mutation `state_mutation: 322`, TODO / Stub Markers `planned_debt: 6`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 50`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 23`, Locks & Synchronization `sync_locks: 16`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.032
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 30):` __future__, collections, collections.abc, datetime, django.utils.functional, sentry, sentry.api.event_search, sentry.exceptions...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `static/app/components/searchQueryBuilder/index.spec.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.517)
- **Top Global Matches:** file_cluster_4: 9.517, file_cluster_10: 10.443, file_cluster_0: 10.921
- **Magnitude:** 1816.98 | **LOC:** 5936 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 60.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (94.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (45.6%), Guard Balance (formerly Safety Score) (40.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AskSeerTestComponent` **(Defensive Guards)** (Impact: 25.0)
  * `mutationFn` **(Defensive Guards)** (Impact: 22.9)
  * `aggregateGetFieldDefinition` **(Compute Cores)** (Impact: 16.4)
  * `parameterDependentValueType` **(Defensive Guards)** (Impact: 5.9)
  * `getSuggestedFilterKey` **(Compute Cores)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 108 instances
* *Async & Concurrency (weighted view):* 1597
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 1301`, Calls & Signatures With Arguments `args: 419`, Function Declarations `func_start: 249`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 32`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Async & Concurrency `concurrency: 1057`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Test Assertions `test: 944`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 12):` live-announcer, react, reactTestingLibrary, utils, datePicker, searchQueryBuilder, askSeerComboBox, context...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/sentry/event_manager.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.885)
- **Top Global Matches:** file_cluster_5: 7.885, file_cluster_12: 7.923, file_cluster_4: 9.015
- **Magnitude:** 1772.68 | **LOC:** 2797 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **58** in-repo importer(s); it depends on **107**; blast radius 0.222; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.6%), Complexity Load (formerly Cognitive Load) (57.4%)
- **Documentation Coverage:** 81.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `save_error_events` **(Many-Argument Workhorses)** (Impact: 45.0)
  * `_handle_regression` **(Many-Argument Workhorses)** (Impact: 43.0)
  * `_get_severity_metadata_for_group` **(Many-Argument Workhorses)** (Impact: 37.2)
  * `save` **(Many-Argument Workhorses)** (Impact: 32.4)
  * `save_attachment` **(Many-Argument Workhorses)** (Impact: 31.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 266 instances
* *State Mutation (weighted view):* 893
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 235`, Structural Keywords (return/def/void/export) `structural_boundaries: 430`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 55`, State Mutation `state_mutation: 361`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 13`
* *Architecture:* Public / Exported Surface `api: 38`, Imports & Includes `import: 110`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 21`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.222
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 103):` .ingest.types, .utils.event_tracker, __future__, collections.abc, dataclasses, datetime, django.conf, django.core.cache...
  * `Imported By (In-Degree: 58):` (Excluded from Brief to save tokens)

### `static/app/views/insights/pages/conversations/hooks/useConversation.spec.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 3.982)
- **Top Global Matches:** file_cluster_10: 3.982, file_cluster_2: 5.974, file_cluster_13: 6.756
- **Magnitude:** 1734.63 | **LOC:** 418 | **CtrlFlow:** 7.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (97.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (15.2%), Complexity Load (formerly Cognitive Load) (11.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 9`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 18`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Test Assertions `test: 44`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 4):` useConversation, organization, reactTestingLibrary, types
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/sentry/search/events/builder/base.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.565)
- **Top Global Matches:** file_cluster_4: 9.565, file_cluster_6: 10.755, file_cluster_5: 13.622
- **Magnitude:** 1715.14 | **LOC:** 1675 | **CtrlFlow:** 29.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **55** in-repo importer(s); it depends on **29**; blast radius 0.126; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.5%)
- **Documentation Coverage:** 64.7059% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `default_filter_converter` **(Many-Argument Workhorses)** (Impact: 116.1)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 69.1)
  * `resolve_function` **(Many-Argument Workhorses)** (Impact: 52.9)
  * `resolve_boolean_conditions` **(Many-Argument Workhorses)** (Impact: 52.7)
  * `resolve_orderby` **(Defensive Guards)** (Impact: 50.8)
    * *Intent:* """Given a list of public aliases, optionally prefixed by a `-` to represent direction, construct a ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 234 instances
* *State Mutation (weighted view):* 738
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 289`, Structural Keywords (return/def/void/export) `structural_boundaries: 252`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 49`, State Mutation `state_mutation: 270`, TODO / Stub Markers `planned_debt: 8`
* *Architecture:* Public / Exported Surface `api: 58`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 58`, Documentation Blocks `doc: 25`, Locks & Synchronization `sync_locks: 24`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.126
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 23):` __future__, collections.abc, datetime, django.utils.functional, parsimonious.exceptions, re, sentry, sentry.api...
  * `Imported By (In-Degree: 55):` (Excluded from Brief to save tokens)

### `src/sentry/tagstore/snuba/backend.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.705)
- **Top Global Matches:** file_cluster_4: 6.705, file_cluster_6: 10.636, file_cluster_12: 11.724
- **Magnitude:** 1713.2 | **LOC:** 1992 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **50**; blast radius 0.072; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_tag_value_paginator_for_projects` **(Many-Argument Workhorses)** (Impact: 229.0)
  * `__get_tag_key_and_top_values` **(Many-Argument Workhorses)** (Impact: 101.8)
  * `__get_tag_keys_for_projects` **(Many-Argument Workhorses)** (Impact: 85.0)
  * `get_group_tag_keys_and_top_values` **(Many-Argument Workhorses)** (Impact: 53.1)
  * `_get_tag_values_for_semver` **(Many-Argument Workhorses)** (Impact: 34.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 204 instances
* *State Mutation (weighted view):* 684
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 197`, Structural Keywords (return/def/void/export) `structural_boundaries: 253`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 276`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 36`, Imports & Includes `import: 56`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 4`, Locks & Synchronization `sync_locks: 11`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.072
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 38):` __future__, collections, collections.abc, datetime, dateutil.parser, django.core.cache, functools, logging...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `tests/sentry/snuba/test_discover_query.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.655)
- **Top Global Matches:** file_cluster_15: 6.655, file_cluster_2: 7.826, file_cluster_16: 8.045
- **Magnitude:** 1683.18 | **LOC:** 3454 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.7%), Complexity Load (formerly Cognitive Load) (22.1%), Connectivity (formerly Api Exposure) (11.2%)
- **Documentation Coverage:** 98.9848% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_snql_wip_project_threshold_config` **(Defensive Guards)** (Impact: 23.8)
  * `test_count_miserable_function` **(I/O & Config Routines)** (Impact: 13.0)
  * `test_user_misery_function` **(I/O & Config Routines)** (Impact: 13.0)
  * `test_apdex_function` **(I/O & Config Routines)** (Impact: 12.2)
  * `test_failure_rate` **(Defensive Guards)** (Impact: 12.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 213 instances
* *Api Near Db Sink:* 29 instances
* *State Mutation (weighted view):* 980
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 164`, Structural Keywords (return/def/void/export) `structural_boundaries: 410`, Calls & Signatures With Arguments `args: 107`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 554`, Unreferenced Definitions `unreferenced_by_name: 95`
* *Architecture:* Public / Exported Surface `api: 100`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 266`, Documentation Blocks `doc: 1`, Test Assertions `test: 111`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 13):` __future__, datetime, django.utils, pytest, sentry.discover.arithmetic, sentry.discover.models, sentry.exceptions, sentry.models.projectteam...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/sentry/incidents/logic.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.233)
- **Top Global Matches:** file_cluster_12: 8.233, file_cluster_4: 8.37, file_cluster_5: 9.187
- **Magnitude:** 1669.26 | **LOC:** 2052 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **33** in-repo importer(s); it depends on **68**; blast radius 0.06; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.4%), Connectivity (formerly Api Exposure) (64.6%)
- **Documentation Coverage:** 91.7526% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update_alert_rule` **(Many-Argument Workhorses)** (Impact: 329.8)
  * `create_alert_rule` **(Many-Argument Workhorses)** (Impact: 118.0)
  * `update_alert_rule_trigger_action` **(Many-Argument Workhorses)** (Impact: 54.6)
  * `create_alert_rule_trigger_action` **(Many-Argument Workhorses)** (Impact: 43.4)
  * `get_column_from_aggregate` **(Compute Cores)** (Impact: 23.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 178 instances
* *State Mutation (weighted view):* 594
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 225`, Structural Keywords (return/def/void/export) `structural_boundaries: 325`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, State Mutation `state_mutation: 238`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* Public / Exported Surface `api: 50`, Imports & Includes `import: 70`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 19`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.06
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 63):` __future__, bisect, collections.abc, copy, dataclasses, datetime, django.db, django.db.models...
  * `Imported By (In-Degree: 33):` (Excluded from Brief to save tokens)

### `tests/sentry/snuba/test_transactions.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.551)
- **Top Global Matches:** file_cluster_15: 6.551, file_cluster_2: 7.773, file_cluster_16: 7.97
- **Magnitude:** 1659.46 | **LOC:** 3170 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (57.2%), Complexity Load (formerly Cognitive Load) (26.4%), Connectivity (formerly Api Exposure) (11.2%)
- **Documentation Coverage:** 98.9305% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_snql_wip_project_threshold_config` **(Defensive Guards)** (Impact: 23.8)
  * `test_count_miserable_function` **(I/O & Config Routines)** (Impact: 13.0)
  * `test_user_misery_function` **(I/O & Config Routines)** (Impact: 13.0)
  * `test_apdex_function` **(I/O & Config Routines)** (Impact: 12.2)
  * `test_failure_rate` **(Defensive Guards)** (Impact: 12.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 194 instances
* *Api Near Db Sink:* 31 instances
* *State Mutation (weighted view):* 1012
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 147`, Structural Keywords (return/def/void/export) `structural_boundaries: 393`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 94`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 624`, Unreferenced Definitions `unreferenced_by_name: 90`
* *Architecture:* Public / Exported Surface `api: 95`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 255`, Documentation Blocks `doc: 1`, Test Assertions `test: 106`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 14):` __future__, datetime, django.utils, pytest, sentry.discover.arithmetic, sentry.discover.models, sentry.exceptions, sentry.models.projectteam...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/sentry/issues/endpoints/test_organization_group_index.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.251)
- **Top Global Matches:** file_cluster_15: 7.251, file_cluster_12: 7.731, file_cluster_16: 8.379
- **Magnitude:** 1658.32 | **LOC:** 4525 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **61**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (39.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (34.8%), Complexity Load (formerly Cognitive Load) (21.5%), Connectivity (formerly Api Exposure) (11.7%)
- **Documentation Coverage:** 93.7063% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_query_status_and_substatus_nonoverlapping` **(Type Conversions)** (Impact: 18.0)
  * `test_assigned_to_pagination` **(Defensive Guards)** (Impact: 15.1)
    * *Intent:* # This seems like a random override, but this test needed a way to override # the orderby being sent...
  * `test_query_status_and_substatus_overlapping` **(Type Conversions)** (Impact: 14.0)
  * `test_bulk_delete_for_many_projects_without_option` **(Defensive Guards)** (Impact: 13.2)
  * `test_semver` **(Defensive Guards)** (Impact: 13.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 67 instances
* *State Mutation (weighted view):* 881
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 1138`, Calls & Signatures With Arguments `args: 145`, Function Declarations `func_start: 145`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 747`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 134`
* *Architecture:* Public / Exported Surface `api: 146`, Imports & Includes `import: 61`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 788`, Documentation Blocks `doc: 10`, Test Assertions `test: 161`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 52):` __future__, collections, collections.abc, datetime, django.db.utils, django.urls, django.utils, functools...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/sentry/utils/snuba.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.201)
- **Top Global Matches:** file_cluster_4: 7.201, file_cluster_6: 9.278, file_cluster_12: 12.691
- **Magnitude:** 1639.08 | **LOC:** 2261 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **152** in-repo importer(s); it depends on **45**; blast radius 0.67; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (88.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.8%)
- **Documentation Coverage:** 77.8761% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `aliased_query_params` **(Many-Argument Workhorses)** (Impact: 109.5)
  * `resolve_column` **(Defensive Guards)** (Impact: 77.4)
  * `query` **(Many-Argument Workhorses)** (Impact: 58.5)
  * `_resolve_column` **(Defensive Guards)** (Impact: 48.4)
  * `_bulk_snuba_query` **(Many-Argument Workhorses)** (Impact: 48.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 212 instances
* *State Mutation (weighted view):* 696
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 266`, Structural Keywords (return/def/void/export) `structural_boundaries: 296`, Calls & Signatures With Arguments `args: 83`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 272`, TODO / Stub Markers `planned_debt: 12`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 68`, Imports & Includes `import: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 39`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.67
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 20):` __future__, collections, collections.abc, contextlib, copy, dataclasses, datetime, dateutil.parser...
  * `Imported By (In-Degree: 152):` (Excluded from Brief to save tokens)

### `tests/snuba/api/endpoints/test_organization_events_span_indexed.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.197)
- **Top Global Matches:** file_cluster_15: 7.197, file_cluster_2: 7.69, file_cluster_13: 8.239
- **Magnitude:** 1612.12 | **LOC:** 7325 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 0.022; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (70.5%), Guard Balance (formerly Safety Score) (41.3%), Complexity Load (formerly Cognitive Load) (6.7%)
- **Documentation Coverage:** 95.977% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_test_simple_measurements` **(Many-Argument Workhorses)** (Impact: 9.8)
  * `test_has_in_filter` **(Defensive Guards)** (Impact: 9.8)
  * `test_pagination_samples` **(Defensive Guards)** (Impact: 9.5)
  * `test_short_trace_id_filter` **(Defensive Guards)** (Impact: 7.5)
  * `test_semver` **(Defensive Guards)** (Impact: 6.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 649
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 1034`, Calls & Signatures With Arguments `args: 176`, Function Declarations `func_start: 175`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 579`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 181`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 829`, Documentation Blocks `doc: 7`, Test Assertions `test: 208`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.022
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 9):` datetime, django.utils.timezone, pytest, sentry.insights.models, sentry.search.events.constants, sentry.testutils.helpers, sentry.testutils.helpers.datetime, sentry.utils.snuba_rpc...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `static/app/views/performance/newTraceDetails/traceModels/traceTree.autogrouping.spec.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 5.603)
- **Top Global Matches:** file_cluster_7: 5.603, file_cluster_12: 6.78, file_cluster_5: 8.651
- **Magnitude:** 1581.62 | **LOC:** 899 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (91.4%), Guard Balance (formerly Safety Score) (52.9%), Complexity Load (formerly Cognitive Load) (9.1%), Debt Markers (formerly Tech Debt) (8.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 36`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 34`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 78`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 5):` traceGuards, traceTree, organization, traceTreeTestUtils, tracePreferences
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/snuba/api/endpoints/test_organization_events_stats.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.903)
- **Top Global Matches:** file_cluster_15: 6.903, file_cluster_2: 7.828, file_cluster_13: 7.881
- **Magnitude:** 1576.36 | **LOC:** 3978 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (46.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (20.9%), Complexity Load (formerly Cognitive Load) (12.4%), Connectivity (formerly Api Exposure) (11.8%)
- **Documentation Coverage:** 93.9655% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_functions_dataset_simple` **(Defensive Guards)** (Impact: 16.1)
  * `test_functions_dataset_simple` **(Defensive Guards)** (Impact: 14.1)
  * `setUp` **(I/O & Config Routines)** (Impact: 12.9)
    * *Intent:* # This is implemented almost exactly the same as spans, add a simple test case for a sanity check
  * `test_aggregate_function_apdex` **(Defensive Guards)** (Impact: 12.8)
  * `test_top_events_with_issue` **(Defensive Guards)** (Impact: 12.1)
    * *Intent:* # delete a group to make sure if this happens the value becomes unknown event_group = self.events[0]...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 143 instances
* *State Mutation (weighted view):* 739
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 185`, Structural Keywords (return/def/void/export) `structural_boundaries: 659`, Calls & Signatures With Arguments `args: 117`, Function Declarations `func_start: 116`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 453`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 86`
* *Architecture:* Public / Exported Surface `api: 138`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 424`, Documentation Blocks `doc: 8`, Test Assertions `test: 144`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 68`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 10):` __future__, collections, datetime, django.urls, pytest, sentry.constants, sentry.issues.grouptype, sentry.models.project...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `static/app/views/dashboards/widgetBuilder/components/visualize/index.spec.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.318)
- **Top Global Matches:** file_cluster_0: 6.318, file_cluster_10: 6.455, file_cluster_2: 7.297
- **Magnitude:** 1524.91 | **LOC:** 1996 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (43.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (21.7%), Complexity Load (formerly Cognitive Load) (18.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 249`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 55`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 2`
* *Architecture:* Async & Concurrency `concurrency: 202`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 230`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 10):` organization, reactTestingLibrary, group, fields, useCustomMeasurements, useNavigate, types, visualize...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/sentry/dashboards/endpoints/test_organization_dashboard_details.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.667)
- **Top Global Matches:** file_cluster_12: 6.667, file_cluster_15: 7.799, file_cluster_2: 8.774
- **Magnitude:** 1506.4 | **LOC:** 4874 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 0.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (45.5%), Connectivity (formerly Api Exposure) (12.5%), Complexity Load (formerly Cognitive Load) (12.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_ondemand_updates_existing_widget` **(Many-Argument Workhorses)** (Impact: 9.6)
  * `test_ondemand_updates_new_widget` **(Defensive Guards)** (Impact: 9.6)
  * `test_add_widget_with_field_aliases` **(Defensive Guards)** (Impact: 5.9)
  * `test_ondemand_hits_card_limit` **(Defensive Guards)** (Impact: 5.7)
  * `test_ignores_certain_keys_in_layout` **(Defensive Guards)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 685
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 797`, Calls & Signatures With Arguments `args: 187`, Function Declarations `func_start: 187`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 50`, State Mutation `state_mutation: 625`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 161`
* *Architecture:* Public / Exported Surface `api: 203`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 522`, Documentation Blocks `doc: 1`, Test Assertions `test: 185`, Resource Cleanup (close/free/dispose) `cleanup: 30`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 14):` __future__, datetime, django.urls, django.utils, pytest, sentry.dashboards.endpoints.organization_dashboards, sentry.discover.models, sentry.explore.translation.dashboards_translation...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/sentry/templates/sentry/organization-login.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.143)
- **Top Global Matches:** file_cluster_13: 7.143, file_cluster_2: 8.212, file_cluster_17: 8.763
- **Magnitude:** 1504.37 | **LOC:** 153 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.6%), Complexity Load (formerly Cognitive Load) (16.7%), Mutation Surface (formerly State Flux) (14.3%), Connectivity (formerly Api Exposure) (7.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`
* *Architecture:* File & Network I/O `io: 24`, Public / Exported Surface `api: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.016
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `src/sentry/utils/retries.py` (PYTHON) | Magnitude: 112.7 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 107), Structural Keywords (return/def/void/export) (structural_boundaries: 54), Calls & Signatures With Arguments (args: 18), State Mutation (state_mutation: 18)
- `src/sentry/dynamic_sampling/tasks/boost_low_volume_projects.py` (PYTHON) | Magnitude: 235.58 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 337), Variable Declarations (core_var_decl: 113), snake_case Names (design_snake_case: 107), Structural Keywords (return/def/void/export) (structural_boundaries: 86)
- `src/sentry/preprod/models.py` (PYTHON) | Magnitude: 447.02 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 523), Variable Declarations (core_var_decl: 221), snake_case Names (design_snake_case: 172), State Mutation (state_mutation: 161)
- `static/app/views/detectors/components/forms/common/schedulePreview.spec.tsx` (TYPESCRIPT) | Magnitude: 8.84 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 17), Test Assertions (test: 9)
- `static/app/views/settings/project/projectTeams.tsx` (TYPESCRIPT) | Magnitude: 17.14 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Variable Declarations (core_var_decl: 22), Imports & Includes (import: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `static/app/components/core/input/input.spec.tsx` (TYPESCRIPT) | Magnitude: 14.68 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Test Assertions (test: 4), Calls & Signatures With Arguments (args: 2)
- `static/app/components/stream/group.spec.tsx` (TYPESCRIPT) | Magnitude: 124.1 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 139), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Test Assertions (test: 27), Variable Declarations (core_var_decl: 22)
- `static/app/views/settings/account/accountSecurity/accountSecurityDetails.spec.tsx` (TYPESCRIPT) | Magnitude: 29.08 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 236), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Test Assertions (test: 27), Async & Concurrency (concurrency: 23)
- `static/app/components/core/alert/alertLink.spec.tsx` (TYPESCRIPT) | Magnitude: 60.7 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Test Assertions (test: 13), Variable Declarations (core_var_decl: 12), UI Components (ui_framework: 10)
- `static/app/views/dashboards/utils/getWidgetExploreUrl.spec.tsx` (TYPESCRIPT) | Magnitude: 28.06 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 385), Variable Declarations (core_var_decl: 33), snake_case Names (design_snake_case: 29), Test Assertions (test: 27)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tests/sentry/snuba/metrics/test_query.py` (PYTHON) | Magnitude: 209.42 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 495), Variable Declarations (core_var_decl: 110), Structural Keywords (return/def/void/export) (structural_boundaries: 106), snake_case Names (design_snake_case: 99)
- `tests/sentry/utils/test_not_set.py` (PYTHON) | Magnitude: 3.72 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 3), Defensive Checks (assert/try/guards) (safety: 2), Public / Exported Surface (api: 2)
- `static/app/views/dashboards/globalFilter/filterSelector.spec.tsx` (TYPESCRIPT) | Magnitude: 44.2 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 162), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Variable Declarations (core_var_decl: 42), Async & Concurrency (concurrency: 32)
- `static/app/views/performance/newTraceDetails/traceModels/traceTree.incremental.spec.tsx` (TYPESCRIPT) | Magnitude: 18.26 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 285), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Test Assertions (test: 24), Variable Declarations (core_var_decl: 15)
- `static/app/gettingStartedDocs/javascript-astro/crashReport.tsx` (TYPESCRIPT) | Magnitude: 6.2 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Calls & Signatures With Arguments (args: 5), Imports & Includes (import: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `tests/relay_integration/lang/javascript/test_example.py` (PYTHON) | Magnitude: 31.64 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 15)
- `tests/sentry/incidents/endpoints/test_organization_alert_rule_available_action_index.py` (PYTHON) | Magnitude: 101.54 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 212), Structural Keywords (return/def/void/export) (structural_boundaries: 98), Variable Declarations (core_var_decl: 72), snake_case Names (design_snake_case: 70)
- `src/sentry/integrations/vercel/integration.py` (PYTHON) | Magnitude: 295.78 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 353), Structural Keywords (return/def/void/export) (structural_boundaries: 116), Variable Declarations (core_var_decl: 98), snake_case Names (design_snake_case: 90)
- `static/app/gettingStartedDocs/python/mcp.tsx` (TYPESCRIPT) | Magnitude: 22.08 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 108), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 10)
- `.github/actions/collect-test-data/action.yml` (YAML) | Magnitude: 15.66 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Calls & Signatures With Arguments (args: 11), Documentation Blocks (doc: 8), Global State (globals: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `src/sentry/core/endpoints/organization_request_project_creation.py` (PYTHON) | Magnitude: 22.5 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 28), Space Indentation (indent_spaces: 27), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 13)
- `tests/sentry/rules/actions/base/test_event_action.py` (PYTHON) | Magnitude: 3.6 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Test Assertions (test: 3), Public / Exported Surface (api: 2), Imports & Includes (import: 2)
- `src/sentry/interfaces/geo.py` (PYTHON) | Magnitude: 7.32 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Public / Exported Surface (api: 3), State Mutation (state_mutation: 2)
- `tests/sentry/utils/test_signing.py` (PYTHON) | Magnitude: 4.22 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Space Indentation (indent_spaces: 6), Test Assertions (test: 5), Imports & Includes (import: 4)
- `src/sentry/notifications/notification_action/metric_alert_registry/handlers/msteams_metric_alert_handler.py` (PYTHON) | Magnitude: 25.66 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `src/sentry/data_secrecy/service/serial.py` (PYTHON) | Magnitude: 3.52 | Delta: **0.136** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 6), Imports & Includes (import: 3), Variable Declarations (core_var_decl: 3)
- `src/sentry/workflow_engine/endpoints/serializers/data_condition_group_serializer.py` (PYTHON) | Magnitude: 51.44 | Delta: **0.218** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 15), State Mutation (state_mutation: 10), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/sentry/seer/autofix/constants.py` (PYTHON) | Magnitude: 51.32 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), State Mutation (state_mutation: 30), Variable Declarations (core_var_decl: 30), UPPER_CASE Names (design_upper_case: 29)
- `src/sentry/replays/endpoints/project_replay_details.py` (PYTHON) | Magnitude: 32.2 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Variable Declarations (core_var_decl: 25), snake_case Names (design_snake_case: 25)
- `src/sentry/interfaces/sdk.py` (PYTHON) | Magnitude: 20.24 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Public / Exported Surface (api: 6), Calls & Signatures With Arguments (args: 4)
- `src/sentry/notifications/api/endpoints/user_notification_email.py` (PYTHON) | Magnitude: 28.8 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 27), Space Indentation (indent_spaces: 26), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 11)
- `static/app/views/settings/project/projectKeys/details/loaderSettings.spec.tsx` (TYPESCRIPT) | Magnitude: 18.96 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 301), Variable Declarations (core_var_decl: 68), camelCase Names (design_camel_case: 38), Test Assertions (test: 34)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `src/sentry/sentry_metrics/querying/data/parsing.py` (PYTHON) | Magnitude: 33.42 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Imports & Includes (import: 10), State Mutation (state_mutation: 8)
- `tests/sentry/preprod/test_build_distribution_webhooks.py` (PYTHON) | Magnitude: 133.1 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 263), Structural Keywords (return/def/void/export) (structural_boundaries: 118), Variable Declarations (core_var_decl: 98), snake_case Names (design_snake_case: 98)
- `src/sentry/services/filestore/s3.py` (PYTHON) | Magnitude: 551.0 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 371), State Mutation (state_mutation: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 118), Variable Declarations (core_var_decl: 107)
- `static/app/components/arithmeticBuilder/validator.tsx` (TYPESCRIPT) | Magnitude: 158.34 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 165), Branches & Conditionals (branch: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 35), State Mutation (state_mutation: 22)
- `src/sentry/sentry_apps/installations.py` (PYTHON) | Magnitude: 96.16 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 169), Structural Keywords (return/def/void/export) (structural_boundaries: 106), Variable Declarations (core_var_decl: 54), snake_case Names (design_snake_case: 50)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/sentry/models/files/__init__.py` (PYTHON) | Magnitude: 17.48 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Space Indentation (indent_spaces: 13), Imports & Includes (import: 9), Public / Exported Surface (api: 1)
- `static/app/gettingStartedDocs/node-hapi/index.tsx` (TYPESCRIPT) | Magnitude: 16.38 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 9), Space Indentation (indent_spaces: 8), Public / Exported Surface (api: 1)
- `static/app/gettingStartedDocs/node-hono/index.tsx` (TYPESCRIPT) | Magnitude: 16.38 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 9), Space Indentation (indent_spaces: 8), Public / Exported Surface (api: 1)
- `static/app/gettingStartedDocs/node-koa/index.tsx` (TYPESCRIPT) | Magnitude: 16.38 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 9), Space Indentation (indent_spaces: 8), Public / Exported Surface (api: 1)
- `.github/workflows/codeql.yml` (YAML) | Magnitude: 16.76 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 4), Imports & Includes (import: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/snuba/api/endpoints/test_project_events.py` (PYTHON) | Magnitude: 92.32 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 197), Variable Declarations (core_var_decl: 71), snake_case Names (design_snake_case: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 45)
- `static/app/components/events/contexts/knownContext/app.spec.tsx` (TYPESCRIPT) | Magnitude: 17.0 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Test Assertions (test: 9), Variable Declarations (core_var_decl: 7)
- `static/app/views/insights/browser/webVitals/queries/rawWebVitalsQueries/useProjectRawWebVitalsValuesTimeseriesQuery.tsx` (TYPESCRIPT) | Magnitude: 9.44 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Imports & Includes (import: 8), Branches & Conditionals (branch: 6)
- `static/app/gettingStartedDocs/node-nestjs/index.tsx` (TYPESCRIPT) | Magnitude: 16.42 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 10), Imports & Includes (import: 9), Public / Exported Surface (api: 1)
- `static/app/utils/url/safeURL.tsx` (TYPESCRIPT) | Magnitude: 4.94 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Defensive Checks (assert/try/guards) (safety: 2), Branches & Conditionals (branch: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/sentry/search/events/builder/discover.py` (PYTHON) | Magnitude: 547.02 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 381), Variable Declarations (core_var_decl: 100), Branches & Conditionals (branch: 95), State Mutation (state_mutation: 90)
- `src/sentry/seer/endpoints/group_ai_autofix.py` (PYTHON) | Magnitude: 265.96 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 352), Variable Declarations (core_var_decl: 143), snake_case Names (design_snake_case: 140), Structural Keywords (return/def/void/export) (structural_boundaries: 108)
- `src/sentry/ratelimits/utils.py` (PYTHON) | Magnitude: 228.5 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 152), Structural Keywords (return/def/void/export) (structural_boundaries: 72), Variable Declarations (core_var_decl: 55), snake_case Names (design_snake_case: 44)
- `src/sentry/profiles/task.py` (PYTHON) | Magnitude: 1286.1 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1282), Variable Declarations (core_var_decl: 386), snake_case Names (design_snake_case: 363), Structural Keywords (return/def/void/export) (structural_boundaries: 327)
- `static/app/components/timeRangeSelector/utils.tsx` (TYPESCRIPT) | Magnitude: 120.38 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 198), Structural Keywords (return/def/void/export) (structural_boundaries: 59), Variable Declarations (core_var_decl: 35), Branches & Conditionals (branch: 30)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `src/sentry/integrations/repository/base.py` (PYTHON) | Magnitude: 12.76 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 9), PascalCase Names (design_pascal_case: 8)
- `static/app/views/explore/multiQueryMode/queryConstructors/visualize.tsx` (TYPESCRIPT) | Magnitude: 19.92 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Imports & Includes (import: 16), Variable Declarations (core_var_decl: 16)
- `src/sentry/api/endpoints/release_thresholds/utils/fetch_sessions_data.py` (PYTHON) | Magnitude: 22.88 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 27), Space Indentation (indent_spaces: 25), Imports & Includes (import: 12), State Mutation (state_mutation: 6)
- `src/sentry/api/endpoints/project_filters.py` (PYTHON) | Magnitude: 16.76 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Imports & Includes (import: 13), Variable Declarations (core_var_decl: 7)
- `src/sentry/models/apikey.py` (PYTHON) | Magnitude: 62.98 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Imports & Includes (import: 20), Variable Declarations (core_var_decl: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `static/app/components/core/alert/alert.tsx` (TYPESCRIPT) | Magnitude: 88.88 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 237), Structural Keywords (return/def/void/export) (structural_boundaries: 65), Branches & Conditionals (branch: 41), Calls & Signatures With Arguments (args: 33)
- `src/sentry/web/frontend/oauth_token.py` (PYTHON) | Magnitude: 253.64 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 440), Variable Declarations (core_var_decl: 163), snake_case Names (design_snake_case: 160), Structural Keywords (return/def/void/export) (structural_boundaries: 115)
- `src/sentry/api/endpoints/organization_events_trace.py` (PYTHON) | Magnitude: 1434.78 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1332), Variable Declarations (core_var_decl: 337), snake_case Names (design_snake_case: 301), State Mutation (state_mutation: 269)
- `static/app/components/searchQueryBuilder/hooks/useQueryBuilderState.tsx` (TYPESCRIPT) | Magnitude: 493.28 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 788), Structural Keywords (return/def/void/export) (structural_boundaries: 193), Branches & Conditionals (branch: 177), Variable Declarations (core_var_decl: 116)
- `static/app/views/discover/utils.tsx` (TYPESCRIPT) | Magnitude: 512.5 | Delta: **0.157** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 642), Branches & Conditionals (branch: 144), Structural Keywords (return/def/void/export) (structural_boundaries: 120), Variable Declarations (core_var_decl: 82)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `src/sentry/utils/security/orgauthtoken_token.py` (PYTHON) | Magnitude: 38.58 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 24), State Mutation (state_mutation: 9), Variable Declarations (core_var_decl: 9)
- `src/sentry/integrations/api/parsers/doc_integration.py` (PYTHON) | Magnitude: 9.6 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 5), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 4)
- `src/sentry/api/endpoints/project_rule_preview.py` (PYTHON) | Magnitude: 42.18 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Imports & Includes (import: 17), Variable Declarations (core_var_decl: 17)
- `static/gsApp/components/startTrialButton.spec.tsx` (TYPESCRIPT) | Magnitude: 38.84 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Test Assertions (test: 6), Calls & Signatures With Arguments (args: 4)
- `static/app/components/events/interfaces/keyValueList/index.spec.tsx` (TYPESCRIPT) | Magnitude: 16.46 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Test Assertions (test: 26), Variable Declarations (core_var_decl: 26), snake_case Names (design_snake_case: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `static/app/views/insights/mobile/screenload/utils.tsx` (TYPESCRIPT) | Magnitude: 31.08 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Branches & Conditionals (branch: 8), Calls & Signatures With Arguments (args: 7)
- `src/sentry/issues/escalating/issue_velocity.py` (PYTHON) | Magnitude: 121.46 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 167), Variable Declarations (core_var_decl: 63), snake_case Names (design_snake_case: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 45)
- `src/sentry/feedback/endpoints/organization_feedback_summary.py` (PYTHON) | Magnitude: 89.56 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 101), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Variable Declarations (core_var_decl: 37), snake_case Names (design_snake_case: 30)
- `static/app/views/insights/common/views/spans/selectors/transactionSelector.tsx` (TYPESCRIPT) | Magnitude: 22.44 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Variable Declarations (core_var_decl: 20), Imports & Includes (import: 15)
- `static/app/views/performance/newTraceDetails/tracePreferencesDropdown.tsx` (TYPESCRIPT) | Magnitude: 34.96 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 108), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Variable Declarations (core_var_decl: 22), Imports & Includes (import: 17)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `src/sentry/conf/server.py` -> Churn: **88.93%** | Cog Load: 50.7491% | Debt: 12.7786%
- `src/sentry/seer/autofix/autofix_agent.py` -> Churn: **67.12%** | Cog Load: 52.6123% | Debt: 0.0%
- `src/sentry/core/endpoints/organization_details.py` -> Churn: **60.99%** | Cog Load: 61.7072% | Debt: 8.741%
- `src/sentry/spans/buffer.py` -> Churn: **60.99%** | Cog Load: 79.414% | Debt: 9.4231%
- `src/sentry/testutils/cases.py` -> Churn: **60.99%** | Cog Load: 81.8912% | Debt: 23.9453%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/sentry/testutils/factories.py` -> **Lyn Nagara** (100.0% isolated ownership) | Magnitude: 1986.04
- `static/app/views/dashboards/widgets/tableWidget/tableWidgetVisualization.stories.tsx` -> **Josh Goldberg ✨** (100.0% isolated ownership) | Magnitude: 1956.5
- `static/app/views/insights/pages/conversations/hooks/useConversation.spec.tsx` -> **Ogi** (100.0% isolated ownership) | Magnitude: 1734.63
- `src/sentry/search/events/fields.py` -> **William Mak** (100.0% isolated ownership) | Magnitude: 1450.48
- `src/sentry/seer/explorer/tools.py` -> **Andrew Liu** (100.0% isolated ownership) | Magnitude: 1289.92

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `static/app/icons/svgIcon.tsx` -> **Severity: 1106.8** (Blast Radius: 11.068 * Doc Risk: 100.0%)
- `src/sentry/utils/json.py` -> **Severity: 834.0** (Blast Radius: 8.34 * Doc Risk: 100.0%)
- `static/app/components/core/link/linkBehaviorContext.tsx` -> **Severity: 745.1** (Blast Radius: 7.451 * Doc Risk: 100.0%)
- `static/app/constants/index.tsx` -> **Severity: 721.2** (Blast Radius: 7.212 * Doc Risk: 100.0%)
- `static/app/utils/array/toArray.tsx` -> **Severity: 643.8** (Blast Radius: 6.438 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 443 literal sites + 170 sites through wrappers = 613
- **`panics_and_aborts`:** 6041 literal sites + 94 sites through wrappers = 6135

- `print` (function, debug_prints, primitive): 165 call sites in 27 files -- `static/app/views/performance/newTraceDetails/traceModels/traceTree.tsx`
- `not_supported` (function, panics_and_aborts, primitive): 20 call sites in 2 files -- `src/sentry/replays/lib/new_query/conditions.py`
- `parse_headers` (function, panics_and_aborts, primitive): 7 call sites in 2 files -- `src/sentry/replays/consumers/recording.py`
- `retry_task` (function, panics_and_aborts, primitive): 7 call sites in 5 files -- `src/sentry/taskworker/tasks/examples.py`
- `operator` (function, panics_and_aborts, primitive): 6 call sites in 3 files -- `src/sentry/replays/lib/eap/snuba_transpiler.py`
- `validate_json_schema` (function, panics_and_aborts, primitive): 6 call sites in 4 files -- `src/sentry/workflow_engine/endpoints/validators/utils.py`
- `_run` (function, debug_prints, primitive): 5 call sites in 1 files -- `tools/migrations/quick_drift_compare.py`
- `add_raise_scm_error` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `tests/sentry/scm/endpoints/test_scm_rpc.py`
- `raise_after` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `tests/sentry/tsdb/test_redis.py`
- `_validate_headers` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `src/sentry/uptime/endpoints/validators.py`
- `parse_request_message` (function, panics_and_aborts, primitive): 3 call sites in 2 files -- `src/sentry/replays/consumers/recording.py`
- `task_that_raises_retry_error` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `tests/sentry/tasks/test_base.py`
*(+23 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 410664 call pairs -- scoped 48.5%, unique 0.0%, ambiguous 16.1%, external 35.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 264157 | 54.2% | 0.0% | 20.6% | 25.2% |
| typescript | 145486 | 38.4% | 0.0% | 8.0% | 53.6% |
| lua | 527 | 32.3% | 0.0% | 0.0% | 67.7% |
| javascript | 306 | 24.5% | 0.0% | 12.4% | 63.1% |
| html | 139 | 19.4% | 0.0% | 0.0% | 80.6% |
| shell | 49 | 8.2% | 0.0% | 0.0% | 91.8% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 12509 source files by call graph, 0 headers by include count, 5418 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `static/app/utils/useOrganization.tsx` | 1347 | 1573 | 1760 |
| `static/app/__mocks__/api.tsx` | 943 | 290 | 178 |
| `src/sentry/testutils/cases.py` | 905 (+773 possible) | 4829 | 4204 |
| `static/app/stories/view/storyTree.tsx` | 711 (+129 possible) | 848 | 986 |
| `static/app/utils/useLocation.tsx` | 579 | 646 | 831 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @sentry/scraps | 2625 | 5549 | 0 |
| @emotion/styled | 1936 | 1936 | 0 |
| sentry-fixture | 1186 | 2581 | 0 |
| @emotion/react | 733 | 733 | 0 |
| getsentry | 444 | 1369 | 0 |
| lodash | 389 | 483 | 0 |
| orjson | 330 | 330 | 0 |
| @sentry/react | 244 | 244 | 0 |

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
