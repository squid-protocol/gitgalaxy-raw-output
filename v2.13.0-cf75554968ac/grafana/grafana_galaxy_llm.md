# ARCHITECTURAL_BRIEF: grafana
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/grafana/grafana.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 15631 analyzed artifact(s), 2077985 LOC.
- **Load-bearing artifact:** `pkg/setting/setting.go` -- 742 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pkg/server/wire.go` -- pulls in 202 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `devenv/docker/blocks/auth/authentik/key.pem` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 21473 |
| Analyzed Artifacts (Scanned) | 15631 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 5842 |
| Total LOC | 2077985 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 72.8% |
| Dominant Lang | GO |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7424 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0004 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 13.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 8.7707 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1347 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 6883 | 890725 | 44.0% |
| GO | 4802 | 917529 | 30.7% |
| JSON | 1177 | 221464 | 7.5% |
| MARKDOWN | 931 | 0 | 6.0% |
| SQLITE | 595 | 8266 | 3.8% |
| YAML | 362 | 16087 | 2.3% |
| XML | 301 | 178 | 1.9% |
| POSTGRESQL | 147 | 2335 | 0.9% |
| JAVASCRIPT | 113 | 5369 | 0.7% |
| PLAINTEXT | 102 | 16 | 0.7% |
| SHELL | 82 | 3006 | 0.5% |
| MAKEFILE | 33 | 1019 | 0.2% |
| DOCKERFILE | 27 | 374 | 0.2% |
| CSV | 27 | 1226 | 0.2% |
| HTML | 15 | 3996 | 0.1% |
| PROTO | 11 | 835 | 0.1% |
| HCL | 11 | 995 | 0.1% |
| CSS | 8 | 4537 | 0.1% |
| POWERSHELL | 1 | 8 | 0.0% |
| BMS | 1 | 1 | 0.0% |
| RUBY | 1 | 19 | 0.0% |
| ASSEMBLY | 1 | 0 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 15615 |
| unknown | unknown | 13 |
| utf-8 | bom | 3 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 23%, Declarative / Non-Code 13%, Callbacks & Closures Files 13%, Large Core Modules (2) 11%, Large Core Modules 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 14529 | 92.9% |
| Unknown | 13 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1019 | 6.5% |
| Static: Minified & Vendor Opaque Mass | 70 | 0.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 5842*

**Composition by Extension & Reason:**
- `.svg`: 1430x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Machine-Generated Source Code Signature: 16 LOC), 1x Excluded (ignored directory: debug)
- `.go`: 347x Excluded (ignored directory: build), 54x Excluded (Machine-Generated Source Code Signature: 29 LOC), 53x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ts`: 958x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (Machine-Generated Source Code Signature: 60 LOC), 2x Excluded (Machine-Generated Source Code Signature: 8 LOC)
- `.tsx`: 826x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 6x Excluded (ignored directory: debug), 1x Excluded (Saturation: Line 49 exceeds 500 chars)
- `.json`: 92x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 10x Excluded (Massive Static Asset Blob: 16576 LOC), 5x Excluded (ignored directory: dist)
- `.cue`: 188x Excluded (Unsupported Extension: '.cue'), 13x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: debug)
- `no_extension`: 84x Excluded (ignored directory: build), 56x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 15x Unsupported Format (.undeterminable)
- `.mdx`: 105x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 97x Excluded (Explicitly Denied Extension: '.png')
- `.txt`: 70x Excluded (ignored directory: build), 2x Excluded (ignored directory: dist), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 41x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 12x Excluded (ignored directory: build), 1x Excluded (Lexical Monotony: High structural repetition detected in 4664 LOC)
- `.snap`: 38x Excluded (Unsupported Extension: '.snap'), 13x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 11x Unsupported Format (.snap)
- `.sum`: 37x Excluded (Unsupported Extension: '.sum'), 9x Unsupported Format (.sum), 2x Excluded (ignored directory: build)
- `.mod`: 45x Unsupported Format (.mod), 2x Excluded (ignored directory: build)
- `.sh`: 29x Excluded (ignored directory: build), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 44 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 12.3 | 6.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 95.6 | 24.8 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 14.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.4 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 14.7 | 5.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 12.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 25.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.1 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 5.7 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 59.3 | 92.4 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.3 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 20460 | 3470 | 3 | `pkg/server/wire.go` |
| cleanup | 4593 | 1218 | 0 | `pkg/tests/api/dashboards/api_dashboards_test.go` |
| guards | 51414 | 6635 | 9 | `public/app/features/canvas/runtime/element.tsx` |
| danger | 10318 | 2636 | 2 | `public/app/features/explore/state/query.test.ts` |
| concurrency | 36402 | 2735 | 4 | `e2e-playwright/dashboard-new-layouts/dashboard-group-panels.spec.ts` |
| connectivity | 62855 | 9761 | 10 | `pkg/setting/setting.go` |
| io | 2802 | 703 | 0 | `pkg/tests/api/alerting/api_ruler_test.go` |
| crypto | 2 | 2 | 0 | `.github/workflows/scripts/utils.mts` |
| ipc | 234 | 98 | 0 | `Makefile` |
| time | 6409 | 1057 | 0 | `pkg/tsdb/cloudwatch/models/cloudwatch_query_test.go` |
| serialization | 2565 | 916 | 0 | `pkg/services/ngalert/api/api_prometheus_test.go` |
| regex | 5682 | 1174 | 0 | `public/app/features/correlations/CorrelationsPageLegacy.test.tsx` |
| events | 12686 | 1853 | 1 | `pkg/registry/apis/provisioning/jobs/sync/incremental_test.go` |
| tests | 145674 | 3696 | 25 | `pkg/tests/api/alerting/api_ruler_test.go` |
| docs | 14159 | 3615 | 2 | `public/app/api/clients/scope/v0alpha1/endpoints.gen.ts` |
| debt | 4406 | 1574 | 1 | `Makefile` |
| mutation | 228367 | 10698 | 40 | `apps/dashboard/pkg/migration/conversion/v1_to_v2alpha1.go` |
| dead_code | 17643 | 4980 | 3 | `pkg/plugins/manager/pluginfakes/fakes.go` |
| credential | 722 | 128 | 0 | `pkg/services/ngalert/api/test-data/receiver-exports/unredacted/all-integrations.json` |
| threat | 53 | 22 | 0 | `apps/dashboard/pkg/migration/conversion/testdata/input/v1beta1.bom-in-links.json` |
| ml_ai | 1674 | 437 | 0 | `public/app/features/dashboard-scene/scene/DashboardScene.test.tsx` |
| ui | 46704 | 3495 | 9 | `public/app/features/alerting/unified/components/notification-policies/Policy.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pkg/tests/api/alerting/api_ruler_test.go` (Hits: 50)
- `pkg/tests/api/dashboards/api_dashboards_test.go` (Hits: 48)
- `Dockerfile` (Hits: 45)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **setting.go** (`pkg/setting/setting.go`) — 742 inbound connections
2. **log.go** (`pkg/infra/log/log.go`) — 645 inbound connections
3. **context.go** (`pkg/apimachinery/identity/context.go`) — 459 inbound connections
4. **codeowners.go** (`pkg/services/featuremgmt/codeowners.go`) — 451 inbound connections
5. **user.go** (`pkg/services/user/user.go`) — 369 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **wire.go** (`pkg/server/wire.go`) — 202 outbound dependencies
2. **http_server.go** (`pkg/api/http_server.go`) — 112 outbound dependencies
3. **routes.tsx** (`public/app/routes/routes.tsx`) — 79 outbound dependencies
4. **app.ts** (`public/app/app.ts`) — 73 outbound dependencies
5. **DashboardScene.tsx** (`public/app/features/dashboard-scene/scene/DashboardScene.tsx`) — 69 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `updateSchema` **(Many-Argument Workhorses)** (@ `public/app/features/dashboard/state/DashboardMigrator.ts`) -> Impact: **413.9** | LOC: 657
- `UnthemedLogs` **(Defensive Guards)** (@ `public/app/features/explore/Logs/Logs.tsx`) -> Impact: **411.8** | LOC: 1164
- `getStatementPosition` **(Defensive Guards)** (@ `public/app/plugins/datasource/cloudwatch/language/cloudwatch-logs-sql/completion/statementPosition.ts`) -> Impact: **356.6** | LOC: 344
- `LogsPanel` **(Defensive Guards)** (@ `public/app/plugins/panel/logs/LogsPanel.tsx`) -> Impact: **287.1** | LOC: 623
- `TestRouteGetRuleStatuses` **(Many-Argument Workhorses)** (@ `pkg/services/ngalert/api/api_prometheus_test.go`) -> Impact: **254.1** | LOC: 3143
  * *Intent:* //nolint:gocyclo
- `prepConfig` **(Defensive Guards)** (@ `public/app/plugins/panel/heatmap/utils.ts`) -> Impact: **241.9** | LOC: 511
- `preparePlotConfigBuilder` **(Many-Argument Workhorses)** (@ `public/app/core/components/TimeSeries/utils.ts`) -> Impact: **235.5** | LOC: 638
- `jsonDataToMetaJSONData` **(Many-Argument Workhorses)** (@ `apps/plugins/pkg/app/meta/converter.go`) -> Impact: **233.4** | LOC: 511
  * *Intent:* // jsonDataToMetaJSONData converts a plugins.JSONData to a pluginsv0alpha1.MetaJSONData. // nolint:gocyclo
- `getConfig` **(Many-Argument Workhorses)** (@ `public/app/plugins/panel/barchart/bars.ts`) -> Impact: **229.9** | LOC: 546
  * *Intent:* /** * @internal */
- `initMoveable` **(Many-Argument Workhorses)** (@ `public/app/features/canvas/runtime/sceneAbleManagement.ts`) -> Impact: **219.0** | LOC: 460
  * *Intent:* // Main entry point for initializing / updating moveable and selecto configuration

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pkg/storage/unified/resource` | 71 | 11556.72 | 20.42% | 43.45% |
| `pkg/services/ldap/testdata` | 2 | 10000.0 | 0.0% | 0.0% |
| `pkg/api` | 89 | 8816.22 | 12.12% | 37.05% |
| `apps/dashboard/pkg/migration/conversion` | 35 | 8425.04 | 16.4% | 30.66% |
| `pkg/services/ngalert/api` | 60 | 7184.36 | 12.09% | 41.41% |
| `public/app/plugins/datasource/loki` | 61 | 6201.86 | 19.52% | 1.11% |
| `public/app/features/dashboard-scene/scene` | 66 | 6198.18 | 26.54% | 2.57% |
| `public/app/features/dashboard-scene/serialization` | 31 | 5251.96 | 23.21% | 6.93% |
| `packages/grafana-prometheus/src` | 36 | 5133.32 | 18.19% | 0.0% |
| `devenv/docker/blocks/elasticstack` | 3 | 5031.2 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `public/app/features/dimensions/text.ts` -> **100.0%** Exposure
- `public/app/features/geo/editor/locationEditor.ts` -> **100.0%** Exposure
- `public/app/features/search/service/dummy.ts` -> **100.0%** Exposure
- `public/app/plugins/panel/xychart/config.ts` -> **100.0%** Exposure
- `apps/dashboard/pkg/apis/dashboard/v0alpha1/conversion.go` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `public/app/plugins/panel/nodeGraph/forceLayout.js` -> **100.0%** Exposure
- `public/app/plugins/panel/nodeGraph/layeredLayout.js` -> **100.0%** Exposure
- `devenv/docker/loadtest/run.sh` -> **100.0%** Exposure
- `e2e/run-suite` -> **100.0%** Exposure
- `packaging/docker/build.sh` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pkg/plugins/manager/pluginfakes/fakes.go` -> **63** Orphaned Functions | **0** Duplicates
- `apps/provisioning/pkg/repository/git/repository_test.go` -> **56** Orphaned Functions | **0** Duplicates
- `pkg/services/ngalert/models/alert_rule.go` -> **41** Orphaned Functions | **0** Duplicates
- `pkg/apimachinery/identity/static.go` -> **34** Orphaned Functions | **0** Duplicates
- `pkg/storage/unified/resource/datastore_test.go` -> **33** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `.github/workflows/frontend-perf-tests.yaml` -> **100.0%** Exposure
- `pkg/services/ngalert/api/test-data/receiver-exports/redacted/all-integrations.json` -> **100.0%** Exposure
- `pkg/services/ngalert/api/test-data/receiver-exports/unredacted/all-integrations.json` -> **100.0%** Exposure
- `pkg/api/http_server_test.go` -> **100.0%** Exposure
- `pkg/api/pluginproxy/token_provider_test.go` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `91` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `68447` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `devenv/docker/blocks/auth/authentik/key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `devenv/docker/blocks/elastic/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `devenv/docker/blocks/elasticstack/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `devenv/docker/blocks/grafana/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `devenv/docker/blocks/mimir_backend/nginx/.htpasswd` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `devenv/docker/blocks/mysql/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `devenv/docker/blocks/mysql_exporter/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `devenv/docker/blocks/mysql_tests/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `devenv/docker/blocks/postgres/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `devenv/docker/blocks/postgres_tests/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `devenv/docker/blocks/slow_proxy/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pkg/services/ldap/testdata/invalid.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pkg/services/ldap/testdata/parsable.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `public/app/features/scopes/dashboards/ScopesDashboardsService.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.605)
- **Top Global Matches:** file_cluster_10: 4.605, file_cluster_2: 6.376, file_cluster_13: 7.211
- **Magnitude:** 3994.64 | **LOC:** 1547 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (44.1%), Complexity Load (formerly Cognitive Load) (23.6%), Mutation Surface (formerly State Flux) (12.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 156
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 195`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 41`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 13`
* *Architecture:* Async & Concurrency `concurrency: 146`, Imports & Includes `import: 7`
* *Defense:* Test Assertions `test: 173`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` ScopesApiClient, mockData, ScopesDashboardsService, types, runtime, history, rxjs
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `public/app/plugins/panel/logstable/hooks/useOrganizeFields.test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.301)
- **Top Global Matches:** file_cluster_10: 6.301, file_cluster_12: 7.087, file_cluster_2: 8.521
- **Magnitude:** 2981.73 | **LOC:** 288 | **CtrlFlow:** 15.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.0%), Guard Balance (formerly Safety Score) (32.2%), Complexity Load (formerly Cognitive Load) (25.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 1`
* *Architecture:* Async & Concurrency `concurrency: 19`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Test Assertions `test: 47`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` constants, useExtractFields, useOrganizeFields, data, internal, ui, react, logFields...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `public/app/features/scopes/ScopesService.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.262)
- **Top Global Matches:** file_cluster_10: 4.262, file_cluster_2: 5.531, file_cluster_13: 6.655
- **Magnitude:** 2672.55 | **LOC:** 937 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (65.5%), Concurrency Surface (formerly Concurrency) (64.5%), Guard Balance (formerly Safety Score) (48.7%), Complexity Load (formerly Cognitive Load) (6.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 59
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 55`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Async & Concurrency `concurrency: 6`, Imports & Includes `import: 6`
* *Defense:* Test Assertions `test: 88`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` ScopesService, ScopesDashboardsService, ScopesSelectorService, data, runtime, rxjs
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `apps/dashboard/pkg/migration/conversion/v1_to_v2alpha1.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.758)
- **Top Global Matches:** file_cluster_6: 5.758, file_cluster_4: 8.621, file_cluster_9: 16.383
- **Magnitude:** 2392.28 | **LOC:** 3139 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **16**; blast radius 0.06; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.1%), Complexity Load (formerly Cognitive Load) (67.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.1%)
- **Documentation Coverage:** 28.6517% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `transformSingleQuery` **(Many-Argument Workhorses)** (Impact: 77.9)
  * `transformPanelQueries` **(Many-Argument Workhorses)** (Impact: 58.5)
    * *Intent:* // Panel helper functions
  * `buildAdhocVariable` **(Many-Argument Workhorses)** (Impact: 58.1)
    * *Intent:* // Adhoc Variable
  * `transformVariables` **(Many-Argument Workhorses)** (Impact: 53.6)
  * `convertToRowsLayout` **(Many-Argument Workhorses)** (Impact: 45.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 313 instances
* *State Mutation (weighted view):* 958
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 556`, Structural Keywords (return/def/void/export) `structural_boundaries: 632`, Calls & Signatures With Arguments `args: 88`, Function Declarations `func_start: 88`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 332`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 41`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.06
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.000543
  * `Imports (Out-Degree: 12):` context, json, fmt, types, dashboard, v1, v2alpha1, migration...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `apps/dashboard/pkg/migration/conversion/v2alpha1_to_v1.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.211)
- **Top Global Matches:** file_cluster_6: 5.211, file_cluster_4: 9.976, file_cluster_8: 14.887
- **Magnitude:** 1998.18 | **LOC:** 2417 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 0.043; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.0%), Complexity Load (formerly Cognitive Load) (70.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.1%)
- **Documentation Coverage:** 31.4516% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processRowItem` **(Many-Argument Workhorses)** (Impact: 64.8)
    * *Intent:* // processRowItem converts a single V2 row to V1 panels. // Behavior depends on row configuration: /...
  * `processTabItem` **(Many-Argument Workhorses)** (Impact: 44.6)
    * *Intent:* // processTabItem converts a V2 tab to V1 panels. // Each tab becomes an expanded row panel (collaps...
  * `convertAdhocVariableToV1` **(Compute Cores)** (Impact: 43.8)
  * `convertAnnotationsToV1` **(Compute Cores)** (Impact: 43.8)
  * `convertPanelKindToV1` **(Many-Argument Workhorses)** (Impact: 41.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 331 instances
* *Manual Memory Allocation (weighted view):* 43
* *State Mutation (weighted view):* 1004
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 416`, Structural Keywords (return/def/void/export) `structural_boundaries: 518`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 61`
* *Risk/State:* State Mutation `state_mutation: 342`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 21`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.043
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.000411
  * `Imports (Out-Degree: 5):` context, fmt, v1, v2alpha1, schemaversion, attribute, conversion
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/grafana-prometheus/src/datasource.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.784)
- **Top Global Matches:** file_cluster_10: 6.784, file_cluster_12: 7.083, file_cluster_2: 8.62
- **Magnitude:** 1852.66 | **LOC:** 1431 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (52.8%), Guard Balance (formerly Safety Score) (42.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.1%), Mutation Surface (formerly State Flux) (15.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Async & Concurrency (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 226`, Calls & Signatures With Arguments `args: 159`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 24`
* *Architecture:* Async & Concurrency `concurrency: 14`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 277`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.028
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` datasource, escaping, language_provider, QueryCache, datasource, types, data, runtime...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pkg/setting/setting.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.075)
- **Top Global Matches:** file_cluster_15: 7.075, file_cluster_4: 7.213, file_cluster_16: 8.754
- **Magnitude:** 1674.86 | **LOC:** 2416 | **CtrlFlow:** 11.9% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **742** in-repo importer(s); it depends on **26**; blast radius 9.903; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (62.1%)
- **Documentation Coverage:** 72.1519% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseINIFile` **(Many-Argument Workhorses)** (Impact: 64.3)
    * *Intent:* // nolint:gocyclo
  * `readServerSettings` **(Compute Cores)** (Impact: 29.9)
  * `applyEnvVariableOverrides` **(Compute Cores)** (Impact: 25.5)
  * `readSecuritySettings` **(Many-Argument Workhorses)** (Impact: 24.9)
  * `readUserSettings` **(Many-Argument Workhorses)** (Impact: 23.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Amplified Cascading Flux:* 171 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 710
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 194`, Structural Keywords (return/def/void/export) `structural_boundaries: 214`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 368`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 473`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Documentation Blocks `doc: 14`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.903
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.075171
  * `Imports (Out-Degree: 36):` bytes, json, errors, fmt, glob, awsds, azsettings, gtime...
  * `Imported By (In-Degree: 742):` (Excluded from Brief to save tokens)

### `pkg/services/dashboards/service/dashboard_service.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.885)
- **Top Global Matches:** file_cluster_4: 5.885, file_cluster_15: 8.874, file_cluster_9: 9.498
- **Magnitude:** 1511.54 | **LOC:** 2337 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **57**; blast radius 0.03; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (44.2%)
- **Documentation Coverage:** 74.5614% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BuildSaveDashboardCommand` **(Many-Argument Workhorses)** (Impact: 66.0)
    * *Intent:* //nolint:gocyclo
  * `searchDashboardsThroughK8sRaw` **(Many-Argument Workhorses)** (Impact: 65.6)
  * `ValidateDashboardBeforeSave` **(Many-Argument Workhorses)** (Impact: 53.5)
  * `cleanupOrganizationK8sDashboards` **(Many-Argument Workhorses)** (Impact: 36.4)
    * *Intent:* // cleanupOrganizationK8sDashboards handles cleanup for a single organization's Kubernetes dashboard...
  * `unstructuredToLegacyDashboardWithUsers` **(Many-Argument Workhorses)** (Impact: 34.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 10 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 149 instances
* *Async & Concurrency (weighted view):* 13
* *Manual Memory Allocation (weighted view):* 12
* *State Mutation (weighted view):* 460
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 336`, Structural Keywords (return/def/void/export) `structural_boundaries: 328`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 162`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* Public / Exported Surface `api: 45`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 123`, Documentation Blocks `doc: 17`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.03
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.003942
  * `Imports (Out-Degree: 52):` context, json, errors, fmt, uuid, types, logging, gtime...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `public/app/features/canvas/runtime/element.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.546)
- **Top Global Matches:** file_cluster_6: 6.546, file_cluster_4: 12.563, file_cluster_8: 13.335
- **Magnitude:** 1433.42 | **LOC:** 1119 | **CtrlFlow:** 40.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **19**; blast radius 0.402; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.1%), Guard Balance (formerly Safety Score) (69.2%), Connectivity (formerly Api Exposure) (65.8%)
- **Documentation Coverage:** 86.0465% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setPlacementFromConstraint` **(Many-Argument Workhorses)** (Impact: 139.1)
  * `applyLayoutStylesToDiv2` **(Defensive Guards)** (Impact: 101.0)
    * *Intent:* /** Use the configured options to update CSS style properties directly on the wrapper div **/
  * `setPlacementFromConstraint2` **(Many-Argument Workhorses)** (Impact: 72.7)
  * `applyLayoutStylesToDiv` **(Defensive Guards)** (Impact: 70.2)
    * *Intent:* /** Use the configured options to update CSS style properties directly on the wrapper div **/
  * `updateData` **(Defensive Guards)** (Impact: 63.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 230 instances
* *State Mutation (weighted view):* 707
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 346`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 247`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 172`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.402
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.019593
  * `Imports (Out-Degree: 11):` analytics, utils, element, registry, frame, root, scene, data...
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `pkg/storage/unified/search/bleve.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.659)
- **Top Global Matches:** file_cluster_4: 5.659, file_cluster_15: 9.098, file_cluster_16: 10.34
- **Magnitude:** 1312.44 | **LOC:** 2193 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **36**; blast radius 0.07; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.8%), Complexity Load (formerly Cognitive Load) (38.2%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BuildIndex` **(Many-Argument Workhorses)** (Impact: 140.8)
    * *Intent:* // BuildIndex builds an index from scratch or retrieves it from the filesystem. // If built successf...
  * `toBleveSearchRequest` **(Many-Argument Workhorses)** (Impact: 81.3)
    * *Intent:* // nolint:gocyclo
  * `hitsToTable` **(Many-Argument Workhorses)** (Impact: 61.0)
  * `requirementQuery` **(Compute Cores)** (Impact: 43.7)
    * *Intent:* // Convert a "requirement" into a bleve query
  * `Search` **(Many-Argument Workhorses)** (Impact: 41.0)
    * *Intent:* // Search implements resource.DocumentIndex.
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 125 instances
* *Async & Concurrency (weighted view):* 50
* *Manual Memory Allocation (weighted view):* 10
* *State Mutation (weighted view):* 387
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 297`, Structural Keywords (return/def/void/export) `structural_boundaries: 278`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 137`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 36`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 56`, Documentation Blocks `doc: 31`, Locks & Synchronization `sync_locks: 26`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.07
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.004943
  * `Imports (Out-Degree: 13):` context, binary, json, errors, fmt, semver, v2, keyword...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `pkg/tests/apis/provisioning/common/testing.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.71)
- **Top Global Matches:** file_cluster_12: 7.71, file_cluster_15: 7.743, file_cluster_4: 8.285
- **Magnitude:** 1247.98 | **LOC:** 2798 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **96** in-repo importer(s); it depends on **46**; blast radius 1.433; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (91.3%), Guard Balance (formerly Safety Score) (46.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.1%)
- **Documentation Coverage:** 23.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `logRepositoryObject` **(Many-Argument Workhorses)** (Impact: 54.0)
    * *Intent:* // logRepositoryObject recursively logs repository file structure from API response
  * `AwaitJobs` **(Many-Argument Workhorses)** (Impact: 45.4)
  * `deleteAndWait` **(Many-Argument Workhorses)** (Impact: 42.6)
    * *Intent:* // deleteAndWait deletes all resources from a dynamic client and polls until // none remain. It retr...
  * `CreateRepo` **(Many-Argument Workhorses)** (Impact: 33.9)
  * `DebugState` **(Many-Argument Workhorses)** (Impact: 31.1)
    * *Intent:* // DebugState logs the current state of filesystem, repository, and Grafana resources for debugging
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 63 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Async & Concurrency (weighted view):* 6
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 207
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 229`, Structural Keywords (return/def/void/export) `structural_boundaries: 341`, Calls & Signatures With Arguments `args: 131`, Function Declarations `func_start: 131`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 81`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 161`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 104`, Test Assertions `test: 328`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.433
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.006159
  * `Imports (Out-Degree: 22):` bytes, context, json, fmt, github, v0alpha1, v1, v2alpha1...
  * `Imported By (In-Degree: 96):` (Excluded from Brief to save tokens)

### `pkg/storage/unified/resource/storage_backend.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.231)
- **Top Global Matches:** file_cluster_4: 5.231, file_cluster_15: 10.516, file_cluster_12: 10.782
- **Magnitude:** 1245.88 | **LOC:** 2171 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **29**; blast radius 0.073; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (62.1%), Guard Balance (formerly Safety Score) (57.1%)
- **Documentation Coverage:** 67.0588% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ProcessBulk` **(Many-Argument Workhorses)** (Impact: 136.5)
    * *Intent:* //nolint:gocyclo
  * `WriteEvent` **(Many-Argument Workhorses)** (Impact: 68.9)
    * *Intent:* // WriteEvent writes a resource event (create/update/delete) to the storage backend. // //nolint:goc...
  * `garbageCollectGroupResource` **(Many-Argument Workhorses)** (Impact: 55.5)
    * *Intent:* // garbageCollectGroupResource scans batches of entries in the datastore for a given group+resource,...
  * `ListIterator` **(Many-Argument Workhorses)** (Impact: 35.7)
    * *Intent:* // ListIterator returns an iterator for listing resources.
  * `ListModifiedSince` **(Many-Argument Workhorses)** (Impact: 29.7)
    * *Intent:* // ListModifiedSince returns all resources that have changed since the given // resource version. If...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 124 instances
* *Async & Concurrency (weighted view):* 38
* *Manual Memory Allocation (weighted view):* 16
* *State Mutation (weighted view):* 382
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 292`, Structural Keywords (return/def/void/export) `structural_boundaries: 277`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 134`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 60`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 83`, Documentation Blocks `doc: 22`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.073
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.006446
  * `Imports (Out-Degree: 29):` bytes, cmp, context, json, errors, fmt, snowflake, inprocgrpc...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `public/app/plugins/datasource/tempo/ServiceGraphSection.tsx` (TYPESCRIPT) | Magnitude: 43.0 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 118), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Variable Declarations (core_var_decl: 18), Calls & Signatures With Arguments (args: 12)
- `public/app/features/dashboard-scene/utils/dashboardDsRefs.ts` (TYPESCRIPT) | Magnitude: 35.04 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Branches & Conditionals (branch: 8), Imports & Includes (import: 6)
- `pkg/util/debouncer/queue_test.go` (GO) | Magnitude: 56.9 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 105), Test Assertions (test: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Async & Concurrency (concurrency: 7)
- `public/app/features/alerting/unified/mocks/server/handlers/k8sReceiverTest.ts` (TYPESCRIPT) | Magnitude: 4.76 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Branches & Conditionals (branch: 4), Generics & Type Parameters (generics: 3)
- `public/app/core/components/AppChrome/TopBar/SignInLink.test.tsx` (TYPESCRIPT) | Magnitude: 4.12 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Test Assertions (test: 12), Calls & Signatures With Arguments (args: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `public/app/features/dashboard-scene/scene/new-toolbar/actions/DiscardLibraryPanelButton.tsx` (TYPESCRIPT) | Magnitude: 4.86 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 7), UI Components (ui_framework: 4)
- `public/app/features/dashboard-scene/scene/new-toolbar/actions/SaveLibraryPanelButton.tsx` (TYPESCRIPT) | Magnitude: 4.86 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 7), UI Components (ui_framework: 4)
- `public/app/features/dashboard-scene/scene/new-toolbar/actions/UnlinkLibraryPanelButton.tsx` (TYPESCRIPT) | Magnitude: 4.86 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 7), UI Components (ui_framework: 4)
- `pkg/services/ngalert/schedule/fetcher.go` (GO) | Magnitude: 9.16 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Branches & Conditionals (branch: 4), Structured Logging (telemetry: 3)
- `pkg/tests/apis/provisioning/connection/repositories_test.go` (GO) | Magnitude: 18.82 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 139), Test Assertions (test: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Pointers & Addressing (pointers: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `pkg/services/dashboardversion/dashvertest/fake.go` (GO) | Magnitude: 30.62 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 26), Public / Exported Surface (api: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Pointers & Addressing (pointers: 7)
- `public/app/features/dashboard-scene/v2schema/transformers.test.ts` (TYPESCRIPT) | Magnitude: 27.92 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Imports & Includes (import: 9), Calls & Signatures With Arguments (args: 8)
- `pkg/api/dtos/playlist.go` (GO) | Magnitude: 17.28 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Public / Exported Surface (api: 11), Tab Indentation (indent_tabs: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Decorators, Annotations & Attributes (decorators: 6)
- `e2e-playwright/plugin-e2e/plugin-e2e-api-tests/as-admin-user/lokiEditor.spec.ts` (TYPESCRIPT) | Magnitude: 52.98 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), Structural Keywords (return/def/void/export) (structural_boundaries: 58), Async & Concurrency (concurrency: 49), Test Assertions (test: 16)
- `pkg/registry/apis/userstorage/register.go` (GO) | Magnitude: 39.94 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Branches & Conditionals (branch: 10), Pointers & Addressing (pointers: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `public/app/features/explore/ExploreQueryInspector.tsx` (TYPESCRIPT) | Magnitude: 39.58 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Variable Declarations (core_var_decl: 32), Imports & Includes (import: 20)
- `public/app/plugins/datasource/mssql/CheatSheet.tsx` (TYPESCRIPT) | Magnitude: 11.82 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 118), UI Components (ui_framework: 35), Variable Declarations (core_var_decl: 21), camelCase Names (design_camel_case: 20)
- `public/app/plugins/panel/geomap/editor/LayersEditor.tsx` (TYPESCRIPT) | Magnitude: 36.2 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Variable Declarations (core_var_decl: 24), camelCase Names (design_camel_case: 14)
- `packages/grafana-prometheus/src/querybuilder/components/PromQueryBuilderContainer.test.tsx` (TYPESCRIPT) | Magnitude: 7.84 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Imports & Includes (import: 10), Calls & Signatures With Arguments (args: 5)
- `pkg/services/ngalert/state/persister_sync.go` (GO) | Magnitude: 55.72 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 96), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Branches & Conditionals (branch: 11), Structured Logging (telemetry: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `apps/dashboard/pkg/migration/schemaversion/v36_test.go` (GO) | Magnitude: 2.74 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Tab Indentation (indent_tabs: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `pkg/api/frontendlogging/grafana_javascript_agent.go` (GO) | Magnitude: 24.8 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Public / Exported Surface (api: 9), Decorators, Annotations & Attributes (decorators: 5)
- `pkg/util/osutil/osutil_test.go` (GO) | Magnitude: 6.6 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 18), Test Assertions (test: 11), Immutability (const/readonly/final) (immutability_locks: 4), Variable Declarations (core_var_decl: 4)
- `apps/provisioning/pkg/repository/git/git.go` (GO) | Magnitude: 16.24 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Class / Struct Declarations (class_start: 1), Public / Exported Surface (api: 1)
- `pkg/services/ngalert/provisioning/persist.go` (GO) | Magnitude: 19.68 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Class / Struct Declarations (class_start: 5), Public / Exported Surface (api: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `e2e-playwright/panels-suite/timeseries-mouse-zoom-interaction.spec.ts` (TYPESCRIPT) | Magnitude: 90.62 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Async & Concurrency (concurrency: 42), Test Assertions (test: 19)
- `public/app/core/utils/object.ts` (TYPESCRIPT) | Magnitude: 36.88 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Branches & Conditionals (branch: 7), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 4)
- `devenv/docker/blocks/alert_webhook_listener/Dockerfile` (DOCKERFILE) | Magnitude: 4.32 | Delta: **0.169** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Function Declarations (func_start: 2), Processes, IPC & RPC (ipc_rpc_bridges: 2), Short-Circuit Boolean Operators (short_circuit: 1), Structural Keywords (return/def/void/export) (structural_boundaries: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `public/app/features/dashboard-scene/scene/VariableDescriptionTooltip.tsx` (TYPESCRIPT) | Magnitude: 80.54 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 92), Variable Declarations (core_var_decl: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Branches & Conditionals (branch: 12)
- `public/app/features/dashboard-scene/utils/dashboardSceneGraph.ts` (TYPESCRIPT) | Magnitude: 61.94 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Calls & Signatures With Arguments (args: 18), Variable Declarations (core_var_decl: 15)
- `public/app/core/components/OptionsUI/registry.tsx` (TYPESCRIPT) | Magnitude: 76.08 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 397), Structural Keywords (return/def/void/export) (structural_boundaries: 76), Calls & Signatures With Arguments (args: 24), Function Declarations (func_start: 23)
- `pkg/services/ngalert/evaluation_runner_test.go` (GO) | Magnitude: 102.98 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 172), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Test Assertions (test: 23), Calls & Signatures With Arguments (args: 16)
- `pkg/storage/secret/encryption/data_key_store_test.go` (GO) | Magnitude: 28.54 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 78), Test Assertions (test: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Public / Exported Surface (api: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `public/app/features/scopes/ScopesApiClient.ts` (TYPESCRIPT) | Magnitude: 149.58 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 216), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Branches & Conditionals (branch: 37), Variable Declarations (core_var_decl: 34)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `apps/provisioning/pkg/apis/provisioning/v0alpha1/classic.go` (GO) | Magnitude: 19.16 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Public / Exported Surface (api: 5), Global State (globals: 4), Tab Indentation (indent_tabs: 4), Variable Declarations (core_var_decl: 4)
- `pkg/infra/log/interface.go` (GO) | Magnitude: 22.38 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 12), Public / Exported Surface (api: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Global State (globals: 5)
- `pkg/apiserver/rest/storage.go` (GO) | Magnitude: 16.26 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Class / Struct Declarations (class_start: 1), Public / Exported Surface (api: 1)
- `pkg/services/ngalert/models/constants.go` (GO) | Magnitude: 16.6 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Public / Exported Surface (api: 2), State Mutation (state_mutation: 2), Global State (globals: 2), Tab Indentation (indent_tabs: 2)
- `pkg/registry/apps/wireset.go` (GO) | Magnitude: 16.68 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Public / Exported Surface (api: 1), Global State (globals: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `apps/quotas/pkg/app/app_test.go` (GO) | Magnitude: 7.7 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 60), Test Assertions (test: 11), Pointers & Addressing (pointers: 10), State Mutation (state_mutation: 3)
- `apps/dashvalidator/pkg/validator/variables_test.go` (GO) | Magnitude: 25.9 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 134), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Test Assertions (test: 12), Branches & Conditionals (branch: 4)
- `pkg/tests/apis/alerting/rules/recordingrule/recordingrule_test.go` (GO) | Magnitude: 68.06 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 564), Test Assertions (test: 91), Pointers & Addressing (pointers: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 20)
- `pkg/tsdb/loki/types.go` (GO) | Magnitude: 51.86 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Public / Exported Surface (api: 28), Tab Indentation (indent_tabs: 27), Variable Declarations (core_var_decl: 12), PascalCase Names (design_pascal_case: 12)
- `public/app/plugins/datasource/tempo/traceql/situation.test.ts` (TYPESCRIPT) | Magnitude: 50.64 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 107), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Calls & Signatures With Arguments (args: 4), Closures & Lambdas (closures: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `public/app/features/dashboard/components/ShareModal/SharePublicDashboard/ConfigPublicDashboard/ConfigPublicDashboard.tsx` (TYPESCRIPT) | Magnitude: 71.28 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 221), Variable Declarations (core_var_decl: 65), Structural Keywords (return/def/void/export) (structural_boundaries: 63), camelCase Names (design_camel_case: 45)
- `pkg/tsdb/opentsdb/utils.go` (GO) | Magnitude: 251.6 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 236), Branches & Conditionals (branch: 53), State Mutation (state_mutation: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 39)
- `public/app/features/alerting/unified/rule-editor/formProcessing.ts` (TYPESCRIPT) | Magnitude: 122.82 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 180), Structural Keywords (return/def/void/export) (structural_boundaries: 73), Variable Declarations (core_var_decl: 37), Branches & Conditionals (branch: 35)
- `pkg/services/oauthtoken/oauth_token.go` (GO) | Magnitude: 324.74 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 462), Structural Keywords (return/def/void/export) (structural_boundaries: 86), Branches & Conditionals (branch: 73), Structured Logging (telemetry: 60)
- `public/app/plugins/datasource/influxdb/influx_query_model.ts` (TYPESCRIPT) | Magnitude: 348.58 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 265), Structural Keywords (return/def/void/export) (structural_boundaries: 66), Branches & Conditionals (branch: 65), State Mutation (state_mutation: 61)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `public/app/plugins/datasource/tempo/_importedDependencies/datasources/prometheus/types.ts` (TYPESCRIPT) | Magnitude: 1.38 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 94), Structural Keywords (return/def/void/export) (structural_boundaries: 54), Branches & Conditionals (branch: 49), Public / Exported Surface (api: 19)
- `public/app/plugins/datasource/cloudwatch/components/shared/Dimensions/Dimensions.test.tsx` (TYPESCRIPT) | Magnitude: 140.36 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 94), Test Assertions (test: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Variable Declarations (core_var_decl: 17)
- `public/app/plugins/panel/piechart/suggestions.ts` (TYPESCRIPT) | Magnitude: 30.0 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Generics & Type Parameters (generics: 7), Branches & Conditionals (branch: 6)
- `public/app/plugins/datasource/azuremonitor/components/LogsQueryBuilder/OrderBySection.test.tsx` (TYPESCRIPT) | Magnitude: 53.0 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 302), Structural Keywords (return/def/void/export) (structural_boundaries: 98), Variable Declarations (core_var_decl: 46), Async & Concurrency (concurrency: 41)
- `public/app/plugins/panel/geomap/layers/registry.ts` (TYPESCRIPT) | Magnitude: 63.88 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Branches & Conditionals (branch: 15), State Mutation (state_mutation: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `public/app/features/alerting/unified/notifications/NotificationDetailAlerts.tsx` (TYPESCRIPT) | Magnitude: 114.86 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 243), UI Components (ui_framework: 75), Variable Declarations (core_var_decl: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 48)
- `public/app/core/components/TimelineChart/utils.ts` (TYPESCRIPT) | Magnitude: 592.98 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 573), Branches & Conditionals (branch: 144), Structural Keywords (return/def/void/export) (structural_boundaries: 120), Variable Declarations (core_var_decl: 108)
- `pkg/services/authn/authnimpl/sync/rbac_sync.go` (GO) | Magnitude: 159.24 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 224), Structural Keywords (return/def/void/export) (structural_boundaries: 54), Branches & Conditionals (branch: 43), Structured Logging (telemetry: 16)
- `public/app/features/canvas/elements/button.tsx` (TYPESCRIPT) | Magnitude: 107.1 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 170), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Branches & Conditionals (branch: 43), Defensive Checks (assert/try/guards) (safety: 35)
- `public/app/features/dashboard-scene/serialization/layoutSerializers/DefaultGridLayoutSerializer.ts` (TYPESCRIPT) | Magnitude: 193.28 | Delta: **0.145** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 179), Branches & Conditionals (branch: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Variable Declarations (core_var_decl: 31)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `public/app/features/org/state/actions.test.ts` (TYPESCRIPT) | Magnitude: 12.48 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Test Assertions (test: 14), Calls & Signatures With Arguments (args: 13)
- `public/app/plugins/datasource/loki/components/LokiCheatSheet.test.tsx` (TYPESCRIPT) | Magnitude: 4.38 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Calls & Signatures With Arguments (args: 5), Test Assertions (test: 5)
- `public/app/plugins/datasource/opentsdb/types.ts` (TYPESCRIPT) | Magnitude: 0.99 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Branches & Conditionals (branch: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Public / Exported Surface (api: 4)
- `public/app/core/utils/isShallowEqual.ts` (TYPESCRIPT) | Magnitude: 22.62 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Branches & Conditionals (branch: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Variable Declarations (core_var_decl: 4)
- `pkg/services/authz/zanzana/store/migration/migrator_test.go` (GO) | Magnitude: 13.92 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 49), Test Assertions (test: 23), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 10), Variable Declarations (core_var_decl: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `pkg/storage/unified/sql/backend.go` (GO) | Magnitude: 683.6 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1064), Structural Keywords (return/def/void/export) (structural_boundaries: 199), Branches & Conditionals (branch: 157), Defensive Checks (assert/try/guards) (safety: 67)
- `pkg/cmd/grafana-server/commands/target.go` (GO) | Magnitude: 34.4 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 88), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Branches & Conditionals (branch: 11), Defensive Checks (assert/try/guards) (safety: 7)
- `pkg/registry/apps/alerting/notifications/integrationtypeschema/handler.go` (GO) | Magnitude: 36.36 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Branches & Conditionals (branch: 7), Pointers & Addressing (pointers: 7)
- `public/app/features/connections/components/AdvisorRedirectNotice/AdvisorRedirectNotice.tsx` (TYPESCRIPT) | Magnitude: 14.06 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 15), UI Components (ui_framework: 14)
- `pkg/tsdb/influxdb/influxdb.go` (GO) | Magnitude: 56.92 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 97), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Branches & Conditionals (branch: 16), Defensive Checks (assert/try/guards) (safety: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `pkg/setting/setting.go` -> Churn: **62.06%** | Cog Load: 56.8131% | Debt: 15.4071%
- `public/app/features/dashboard-scene/scene/PanelMenuBehavior.test.tsx` -> Churn: **51.33%** | Cog Load: 100.0% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `public/app/plugins/panel/logstable/hooks/useOrganizeFields.test.tsx` -> **Matias Chomicki** (100.0% isolated ownership) | Magnitude: 2981.73
- `apps/dashboard/pkg/migration/conversion/v1_to_v2alpha1.go` -> **Kristina Demeshchik** (100.0% isolated ownership) | Magnitude: 2392.28
- `apps/dashboard/pkg/migration/conversion/v2alpha1_to_v1.go` -> **Kristina Demeshchik** (100.0% isolated ownership) | Magnitude: 1998.18
- `packages/grafana-prometheus/src/datasource.test.ts` -> **Ashley Harrison** (100.0% isolated ownership) | Magnitude: 1852.66
- `public/app/features/canvas/runtime/element.tsx` -> **Ashley Harrison** (100.0% isolated ownership) | Magnitude: 1433.42

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pkg/infra/log/log.go` -> **Severity: 5.038** (Embedded: 0.0791 * Error Risk: 63.6936%)
- `pkg/setting/setting.go` -> **Severity: 4.975** (Embedded: 0.0752 * Error Risk: 66.188%)
- `pkg/setting/setting_azure.go` -> **Severity: 4.321** (Embedded: 0.0511 * Error Risk: 84.5535%)
- `public/app/core/services/context_srv.ts` -> **Severity: 4.069** (Embedded: 0.0672 * Error Risk: 60.5561%)
- `pkg/apimachinery/identity/context.go` -> **Severity: 3.968** (Embedded: 0.0757 * Error Risk: 52.4004%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pkg/setting/setting.go` -> **Severity: 714.52** (Blast Radius: 9.903 * Doc Risk: 72.1519%)
- `public/app/types/store.ts` -> **Severity: 484.1** (Blast Radius: 4.841 * Doc Risk: 100.0%)
- `pkg/setting/provider.go` -> **Severity: 480.8** (Blast Radius: 4.808 * Doc Risk: 100.0%)
- `pkg/infra/log/log.go` -> **Severity: 445.63** (Blast Radius: 7.733 * Doc Risk: 57.6271%)
- `pkg/apimachinery/identity/role_type.go` -> **Severity: 440.1** (Blast Radius: 4.401 * Doc Risk: 100.0%)

- **Mainframe skeleton completeness:** n/a (no channel has facts) (mean channel ratio; channel table in the audit report, section 7). Top missing inputs: none.

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1697 literal sites + 22 sites through wrappers = 1719
- **`panics_and_aborts`:** 2239 literal sites + 29 sites through wrappers = 2268

- `throwError` (function, panics_and_aborts, primitive): 20 call sites in 13 files -- `public/app/core/history/RichHistoryLocalStorage.ts`
- `LOG` (function, debug_prints, primitive): 6 call sites in 1 files -- `.github/actions/changelog/index.js`
- `updateNavModel` (function, debug_prints, primitive): 5 call sites in 3 files -- `public/app/features/dashboard-scene/pages/utils.ts`
- `die` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `kinds/gen.go`
- `notifyWithError` (function, debug_prints, primitive): 3 call sites in 1 files -- `public/app/features/query/state/DashboardQueryRunner/utils.ts`
- `writeVariablesFile` (function, debug_prints, primitive): 3 call sites in 1 files -- `scripts/cli/generateSassVariableFiles.ts`
- `writeVariablesFile` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `scripts/cli/generateSassVariableFiles.ts`
- `printUsage` (function, debug_prints, primitive): 2 call sites in 1 files -- `scripts/go-workspace/main.go`
- `Run` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `pkg/tests/testsuite/testsuite.go`
- `getExceptionNav` (function, debug_prints, primitive): 1 call sites in 1 files -- `public/app/core/navigation/errorModels.ts`
- `getServerStats` (function, debug_prints, primitive): 1 call sites in 1 files -- `public/app/features/admin/state/apis.tsx`
- `newAlwaysPanicMiddleware` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `pkg/services/pluginsintegration/clientmiddleware/tracing_middleware_test.go`
*(+1 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 282244 call pairs -- scoped 29.8%, unique 0.0%, ambiguous 16.4%, external 53.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| go | 156980 | 33.7% | 0.0% | 19.1% | 47.2% |
| typescript | 123658 | 25.0% | 0.0% | 13.1% | 61.9% |
| javascript | 1103 | 18.3% | 0.0% | 9.8% | 71.9% |
| shell | 399 | 11.8% | 0.0% | 0.0% | 88.2% |
| html | 86 | 10.5% | 0.0% | 0.0% | 89.5% |
| ruby | 13 | 7.7% | 0.0% | 0.0% | 92.3% |
| postgresql | 5 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 10321 source files by call graph, 0 headers by include count, 5310 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pkg/util/testutil/testutil.go` | 271 (+1 possible) | 753 | 64 |
| `pkg/setting/setting.go` | 262 (+25 possible) | 559 | 302 |
| `pkg/components/simplejson/simplejson.go` | 211 (+33 possible) | 379 | 307 |
| `pkg/util/testutil/context.go` | 205 (+3 possible) | 334 | 203 |
| `public/app/plugins/datasource/influxdb/components/editor/query/influxql/visual/VisualInfluxQLEditor.test.tsx` | 204 (+55 possible) | 203 | 129 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @grafana/data | 3420 | 3549 | 0 |
| @grafana/ui | 2327 | 2445 | 0 |
| react | 2063 | 2065 | 0 |
| @grafana/i18n | 1828 | 1830 | 0 |
| @grafana/runtime | 1677 | 1731 | 0 |
| @emotion/css | 1107 | 1107 | 0 |
| k8s.io/apimachinery | 975 | 1961 | 0 |
| @testing-library/react | 688 | 688 | 0 |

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
