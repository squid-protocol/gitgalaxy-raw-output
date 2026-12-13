# ARCHITECTURAL_BRIEF: openclaw-typescript
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `N/A` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 6436 analyzed artifact(s), 890405 LOC.
- **Load-bearing artifact:** `src/config/config.ts` -- 953 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/plugin-sdk/index.ts` -- pulls in 146 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/commands/channels.adds-non-default-telegram-account.test.ts` at magnitude 9038.31 (structural weight, not risk).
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
| Total Artifacts | 6675 |
| Analyzed Artifacts (Scanned) | 6436 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 239 |
| Total LOC | 890405 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 96.4% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6328 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0616 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 16.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 8.4021 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 816 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 4746 | 773623 | 73.7% |
| MARKDOWN | 785 | 0 | 12.2% |
| SWIFT | 516 | 73048 | 8.0% |
| KOTLIN | 102 | 15605 | 1.6% |
| SHELL | 62 | 7284 | 1.0% |
| JSON | 56 | 2845 | 0.9% |
| PLAINTEXT | 42 | 1 | 0.7% |
| JAVASCRIPT | 30 | 5320 | 0.5% |
| XML | 26 | 1 | 0.4% |
| YAML | 23 | 2678 | 0.4% |
| CSS | 14 | 6500 | 0.2% |
| GO | 14 | 1654 | 0.2% |
| DOCKERFILE | 6 | 136 | 0.1% |
| PYTHON | 6 | 723 | 0.1% |
| HTML | 5 | 815 | 0.1% |
| BATCH | 1 | 69 | 0.0% |
| RUBY | 1 | 84 | 0.0% |
| M4 | 1 | 19 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 6435 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 26%, Declarative / Non-Code 18%, Data / Markup / Trivial 17%, Large Core Modules (3) 8%, Compute Cores Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 5607 | 87.1% |
| Unknown | 1 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 826 | 12.8% |
| Static: Minified & Vendor Opaque Mass | 2 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 239*

**Composition by Extension & Reason:**
- `.png`: 79x Excluded (Explicitly Denied Extension: '.png')
- `.prose`: 64x Excluded (Unsupported Extension: '.prose')
- `no_extension`: 13x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable), 1x Excluded (Unsupported Extension: '.sandbox-browser')
- `.jpg`: 12x Excluded (Explicitly Denied Extension: '.jpg')
- `.md`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 3121 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 2972 LOC)
- `.ts`: 5x Unsupported Format (.undeterminable)
- `.yml`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Zero-Density Threshold (LOC: 248, Signals: 0)
- `.ttf`: 4x Excluded (Explicitly Denied Extension: '.ttf')
- `.tar`: 4x Excluded (Explicitly Denied Extension: '.tar')
- `.example`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Unsupported Extension: '.example')
- `.jpeg`: 3x Excluded (Explicitly Denied Extension: '.jpeg')
- `.toml`: 3x Excluded (Unsupported Extension: '.toml')
- `.jsonc`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Static Asset Blob without Intent: 1894 LOC)
- `.yaml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 23.8 | 14.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 86.4 | 26.4 | 39.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 5.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.6 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 20.4 | 7.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 44.4 | 20.9 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 29.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 11.6 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 74.4 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.9 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 6809 | 1791 | 3 | `extensions/bluebubbles/src/monitor.test.ts` |
| cleanup | 1045 | 341 | 0 | `src/gateway/server.auth.test.ts` |
| guards | 58977 | 3914 | 26 | `apps/ios/Sources/Model/NodeAppModel.swift` |
| danger | 7193 | 1631 | 3 | `scripts/pr` |
| concurrency | 53765 | 2936 | 24 | `apps/ios/Sources/Model/NodeAppModel.swift` |
| connectivity | 16355 | 3189 | 7 | `src/plugin-sdk/index.ts` |
| io | 6358 | 933 | 2 | `src/security/audit.test.ts` |
| crypto | 197 | 194 | 0 | `src/gateway/server.auth.test.ts` |
| ipc | 119 | 64 | 0 | `src/slack/send.blocks.test.ts` |
| time | 2909 | 862 | 1 | `extensions/bluebubbles/src/monitor.test.ts` |
| serialization | 2152 | 822 | 1 | `src/gateway/session-utils.fs.test.ts` |
| regex | 4521 | 1169 | 2 | `src/config/schema.help.quality.test.ts` |
| events | 2420 | 466 | 0 | `apps/ios/Sources/Voice/TalkModeManager.swift` |
| tests | 51812 | 1961 | 24 | `src/agents/subagent-announce.format.test.ts` |
| docs | 3952 | 733 | 1 | `src/config/types.tools.ts` |
| debt | 2311 | 411 | 0 | `scripts/pr` |
| mutation | 145088 | 5156 | 59 | `apps/ios/Sources/Model/NodeAppModel.swift` |
| dead_code | 3414 | 1207 | 2 | `src/discord/monitor/provider.test.ts` |
| credential | 255 | 84 | 0 | `docker-setup.sh` |
| threat | 43 | 18 | 0 | `src/telegram/status-reaction-variants.test.ts` |
| ml_ai | 2698 | 688 | 1 | `scripts/pr` |
| ui | 4753 | 270 | 0 | `ui/src/styles/components.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `src/security/audit.test.ts` (Hits: 76)
- `src/commands/doctor-state-migrations.test.ts` (Hits: 73)
- `src/plugins/discovery.test.ts` (Hits: 71)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **config.ts** (`src/config/config.ts`) — 953 inbound connections
2. **runtime.ts** (`src/runtime.ts`) — 342 inbound connections
3. **index.ts** (`src/plugin-sdk/index.ts`) — 299 inbound connections
4. **utils.ts** (`src/utils.ts`) — 218 inbound connections
5. **sessions.ts** (`src/config/sessions.ts`) — 191 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.ts** (`src/plugin-sdk/index.ts`) — 146 outbound dependencies
2. **hubs.md** (`docs/zh-CN/start/hubs.md`) — 143 outbound dependencies
3. **hubs.md** (`docs/start/hubs.md`) — 141 outbound dependencies
4. **faq.md** (`docs/help/faq.md`) — 91 outbound dependencies
5. **faq.md** (`docs/zh-CN/help/faq.md`) — 90 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `mergeConfig` **(Defensive Guards)** (@ `src/agents/memory-search.ts`) -> Impact: **586.8** | LOC: 216
- `processMessage` **(Many-Argument Workhorses)** (@ `extensions/bluebubbles/src/monitor-processing.ts`) -> Impact: **501.7** | LOC: 959
- `registerTelegramHandlers` **(Defensive Guards)** (@ `src/telegram/bot-handlers.ts`) -> Impact: **472.1** | LOC: 1325
- `renderApp` **(Defensive Guards)** (@ `ui/src/ui/app-render.ts`) -> Impact: **392.4** | LOC: 1004
- `attachGatewayWsMessageHandler` **(Many-Argument Workhorses)** (@ `src/gateway/server/ws-connection/message-handler.ts`) -> Impact: **359.2** | LOC: 961
- `monitorMattermostProvider` **(Defensive Guards)** (@ `extensions/mattermost/src/mattermost/monitor.ts`) -> Impact: **358.9** | LOC: 843
- `execute` **(Many-Argument Workhorses)** (@ `src/agents/bash-tools.exec.ts`) -> Impact: **350.2** | LOC: 385
- `runEmbeddedPiAgent` **(Many-Argument Workhorses)** (@ `src/agents/pi-embedded-runner/run.ts`) -> Impact: **347.0** | LOC: 973
- `modelsStatusCommand` **(Many-Argument Workhorses)** (@ `src/commands/models/list.status-command.ts`) -> Impact: **334.4** | LOC: 626
- `runEmbeddedAttempt` **(Many-Argument Workhorses)** (@ `src/agents/pi-embedded-runner/run/attempt.ts`) -> Impact: **329.6** | LOC: 1105

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/agents` | 438 | 48322.27 | 18.59% | 1.28% |
| `src/commands` | 252 | 37876.04 | 26.23% | 0.83% |
| `src/infra` | 267 | 26174.9 | 27.44% | 3.93% |
| `apps/macos/Sources/OpenClaw` | 197 | 24083.5 | 42.84% | 36.82% |
| `src/gateway` | 192 | 22874.23 | 24.62% | 0.75% |
| `src/auto-reply/reply` | 158 | 16146.92 | 24.66% | 1.08% |
| `src/config` | 176 | 14666.82 | 14.49% | 2.37% |
| `src/browser` | 101 | 10492.67 | 34.22% | 3.76% |
| `src/memory` | 84 | 10145.26 | 30.75% | 2.51% |
| `src/telegram` | 96 | 10037.54 | 22.51% | 1.26% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/memory/test-runtime-mocks.ts` -> **100.0%** Exposure
- `apps/macos/Sources/OpenClaw/CanvasWindowController+Testing.swift` -> **99.9999%** Exposure
- `src/browser/control-service.ts` -> **99.9997%** Exposure
- `apps/android/app/src/main/java/ai/openclaw/android/node/NodeUtils.kt` -> **99.999%** Exposure
- `extensions/voice-call/src/providers/base.ts` -> **99.999%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `Swabble/Sources/SwabbleCore/Hooks/HookExecutor.swift` -> **100.0%** Exposure
- `apps/ios/Sources/Screen/ScreenController.swift` -> **100.0%** Exposure
- `apps/ios/Sources/Screen/ScreenRecordService.swift` -> **100.0%** Exposure
- `apps/ios/Sources/Screen/ScreenWebView.swift` -> **100.0%** Exposure
- `apps/ios/Sources/Settings/SettingsTab.swift` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/telegram/bot.create-telegram-bot.test.ts` -> **0** Orphaned Functions | **45** Duplicates
- `src/discord/monitor/provider.test.ts` -> **33** Orphaned Functions | **0** Duplicates
- `apps/ios/Tests/NodeAppModelInvokeTests.swift` -> **29** Orphaned Functions | **0** Duplicates
- `apps/android/app/src/main/java/ai/openclaw/android/NodeRuntime.kt` -> **29** Orphaned Functions | **0** Duplicates
- `src/telegram/bot.test.ts` -> **0** Orphaned Functions | **28** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `docker-setup.sh` -> **100.0%** Exposure
- `scripts/run-openclaw-podman.sh` -> **100.0%** Exposure
- `scripts/test-install-sh-e2e-docker.sh` -> **100.0%** Exposure
- `src/agents/models-config.falls-back-default-baseurl-token-exchange-fails.test.ts` -> **100.0%** Exposure
- `src/commands/doctor.migrates-routing-allowfrom-channels-whatsapp-allowfrom.test.ts` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `64` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `10727` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/commands/channels.adds-non-default-telegram-account.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.209)
- **Top Global Matches:** file_cluster_10: 5.209, file_cluster_2: 6.482, file_cluster_13: 7.271
- **Magnitude:** 9038.31 | **LOC:** 607 | **CtrlFlow:** 28.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (97.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (28.8%), Complexity Load (formerly Cognitive Load) (14.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 158`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Async & Concurrency `concurrency: 32`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 92`, Test Assertions `test: 76`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` auth-profiles.js, clack-prompter.js, channel-test-helpers.js, channels.js, channels.mock-harness.js, test-runtime-config-helpers.js, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/agents/bash-tools.exec.approval-id.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.389)
- **Top Global Matches:** file_cluster_10: 4.389, file_cluster_2: 6.95, file_cluster_13: 7.465
- **Magnitude:** 2512.19 | **LOC:** 341 | **CtrlFlow:** 11.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (91.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 17 instances
* *Amplified Cascading Flux:* 10 instances
* *Async & Concurrency (weighted view):* 134
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 15`
* *Architecture:* File & Network I/O `io: 8`, Async & Concurrency `concurrency: 49`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Test Assertions `test: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` exec-obfuscation-detect.js, bash-tools.exec.js, gateway.js, promises, node:os, node:path, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `apps/ios/Sources/Model/NodeAppModel.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.469)
- **Top Global Matches:** file_cluster_4: 7.469, file_cluster_16: 8.664, file_cluster_15: 9.318
- **Magnitude:** 2273.2 | **LOC:** 2731 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 0.077; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.0%), Complexity Load (formerly Cognitive Load) (96.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 98.2301% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `startNodeGatewayLoop` **(Many-Argument Workhorses)** (Impact: 94.8)
  * `startOperatorGatewayLoop` **(Many-Argument Workhorses)** (Impact: 41.3)
  * `handleCanvasInvoke` **(Defensive Guards)** (Impact: 28.1)
  * `handleCanvasA2UIAction` **(Defensive Guards)** (Impact: 26.4)
  * `setScenePhase` **(Defensive Guards)** (Impact: 24.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 122 instances
* *Amplified Cascading Flux:* 107 instances
* *Async & Concurrency (weighted view):* 943
* *State Mutation (weighted view):* 429
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 370`, Structural Keywords (return/def/void/export) `structural_boundaries: 878`, Calls & Signatures With Arguments `args: 163`, Function Declarations `func_start: 113`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* State Mutation `state_mutation: 215`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* File & Network I/O `io: 15`, Async & Concurrency `concurrency: 333`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 234`, Documentation Blocks `doc: 2`, Locks & Synchronization `sync_locks: 45`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.077
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.000311
  * `Imports (Out-Degree: 41):` Observation, OpenClawChatUI, OpenClawKit, OpenClawProtocol, Security, SwiftUI, UIKit, UserNotifications...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/infra/bonjour-discovery.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.185)
- **Top Global Matches:** file_cluster_12: 6.185, file_cluster_10: 6.385, file_cluster_2: 7.682
- **Magnitude:** 2160.53 | **LOC:** 312 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.3%), Mutation Surface (formerly State Flux) (22.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 38
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 4`
* *Architecture:* Async & Concurrency `concurrency: 13`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` exec.js, bonjour-discovery.js, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/agents/models-config.fills-missing-provider-apikey-from-env-var.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.138)
- **Top Global Matches:** file_cluster_10: 5.138, file_cluster_2: 6.579, file_cluster_13: 7.152
- **Magnitude:** 2114.28 | **LOC:** 311 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.9%), Complexity Load (formerly Cognitive Load) (36.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 76
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* File & Network I/O `io: 13`, Async & Concurrency `concurrency: 36`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Test Assertions `test: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` config.js, validation.js, agent-paths.js, models-config.e2e-harness.js, models-config.js, models-config.test-utils.js, promises, node:path...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/commands/onboard-auth.config-core.kilocode.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.837)
- **Top Global Matches:** file_cluster_10: 4.837, file_cluster_2: 7.263, file_cluster_13: 7.674
- **Magnitude:** 2098.82 | **LOC:** 207 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (92.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (21.1%), Mutation Surface (formerly State Flux) (12.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Async & Concurrency `concurrency: 2`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Test Assertions `test: 53`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` model-auth.js, config.js, model-input.js, env.js, onboard-auth.config-core.js, onboard-auth.credentials.js, onboard-auth.models.js, node:fs...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/commands/onboard-auth.credentials.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.865)
- **Top Global Matches:** file_cluster_10: 6.865, file_cluster_0: 7.361, file_cluster_2: 8.695
- **Magnitude:** 1993.61 | **LOC:** 169 | **CtrlFlow:** 37.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (50.0%), Mutation Surface (formerly State Flux) (47.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 24 instances
* *Async & Concurrency (weighted view):* 155
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 8`
* *Architecture:* Async & Concurrency `concurrency: 35`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Test Assertions `test: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` onboard-auth.js, test-wizard-helpers.js, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `apps/ios/Sources/Voice/TalkModeManager.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.507)
- **Top Global Matches:** file_cluster_4: 6.507, file_cluster_16: 8.737, file_cluster_15: 9.742
- **Magnitude:** 1934.4 | **LOC:** 2139 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 0.111; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.9%), Guard Balance (formerly Safety Score) (57.0%)
- **Documentation Coverage:** 98.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `playAssistant` **(Defensive Guards)** (Impact: 43.8)
  * `waitForChatCompletion` **(Defensive Guards)** (Impact: 35.8)
  * `processTranscript` **(Many-Argument Workhorses)** (Impact: 34.4)
  * `startRecognition` **(I/O & Config Routines)** (Impact: 31.5)
  * `reloadConfig` **(Defensive Guards)** (Impact: 27.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 71 instances
* *Amplified Cascading Flux:* 161 instances
* *Async & Concurrency (weighted view):* 536
* *State Mutation (weighted view):* 607
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 370`, Structural Keywords (return/def/void/export) `structural_boundaries: 549`, Calls & Signatures With Arguments `args: 110`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* State Mutation `state_mutation: 285`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Async & Concurrency `concurrency: 181`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 166`, Documentation Blocks `doc: 3`, Locks & Synchronization `sync_locks: 16`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.111
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.000414
  * `Imports (Out-Degree: 8):` AVFAudio, Foundation, OSLog, Observation, OpenClawChatUI, OpenClawKit, OpenClawProtocol, Speech
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/agents/pi-embedded-runner/run.overflow-compaction.mocks.shared.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.42)
- **Top Global Matches:** file_cluster_10: 5.42, file_cluster_2: 8.375, file_cluster_0: 8.586
- **Magnitude:** 1753.76 | **LOC:** 199 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 0.093; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (94.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (16.7%), Complexity Load (formerly Cognitive Load) (14.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 3`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.093
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.000466
  * `Imports (Out-Degree: 1):` types.js, vitest
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/agents/pi-embedded-runner/run/images.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.568)
- **Top Global Matches:** file_cluster_10: 4.568, file_cluster_2: 7.145, file_cluster_13: 7.633
- **Magnitude:** 1644.71 | **LOC:** 313 | **CtrlFlow:** 9.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (95.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (7.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 4`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 12`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Test Assertions `test: 87`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` host-sandbox-fs-bridge.js, unsafe-mounted-sandbox.js, images.js, promises, node:os, node:path, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/memory/qmd-manager.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.201)
- **Top Global Matches:** file_cluster_4: 6.201, file_cluster_6: 10.761, file_cluster_16: 11.07
- **Magnitude:** 1525.22 | **LOC:** 1901 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **18**; blast radius 0.134; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (95.8%), Complexity Load (formerly Cognitive Load) (81.3%), Guard Balance (formerly Safety Score) (50.2%)
- **Documentation Coverage:** 98.8372% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `search` **(Defensive Guards)** (Impact: 72.7)
  * `parseListedCollections` **(Compute Cores)** (Impact: 45.3)
  * `runQueryAcrossCollections` **(Many-Argument Workhorses)** (Impact: 33.4)
  * `diversifyResultsBySource` **(Defensive Guards)** (Impact: 31.7)
  * `pickDocLocation` **(Stateful Encapsulated Methods)** (Impact: 31.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 37 instances
* *Amplified Cascading Flux:* 74 instances
* *Async & Concurrency (weighted view):* 346
* *State Mutation (weighted view):* 250
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 360`, Structural Keywords (return/def/void/export) `structural_boundaries: 390`, Calls & Signatures With Arguments `args: 120`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 102`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 161`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 121`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 17`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.134
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.065045
  * `Imports (Out-Degree: 12):` agent-scope.js, config.js, paths.js, subsystem.js, backend-config.js, fs-utils.js, qmd-query-parser.js, qmd-scope.js...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/auto-reply/reply/export-html/template.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.291)
- **Top Global Matches:** file_cluster_6: 6.291, file_cluster_4: 10.127, file_cluster_8: 15.561
- **Magnitude:** 1373.84 | **LOC:** 1853 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.6%), Guard Balance (formerly Safety Score) (68.1%)
- **Documentation Coverage:** 70.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `renderToolCall` **(Compute Cores)** (Impact: 100.5)
  * `renderEntry` **(Compute Cores)** (Impact: 59.6)
  * `formatToolCall` **(Compute Cores)** (Impact: 52.1)
  * `recalculateVisualStructure` **(Many-Argument Workhorses)** (Impact: 44.4)
    * *Intent:* /** * Recompute indentation/connectors for the filtered view * * Filtering can hide intermediate ent...
  * `getTreeNodeDisplayHtml` **(Compute Cores)** (Impact: 43.8)
    * *Intent:* /** * Get display text for tree node (returns HTML string). */
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 185 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 5
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 593
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 312`, Structural Keywords (return/def/void/export) `structural_boundaries: 220`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 55`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 223`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Documentation Blocks `doc: 15`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/config/config.compaction-settings.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.832)
- **Top Global Matches:** file_cluster_10: 5.832, file_cluster_2: 7.761, file_cluster_13: 8.238
- **Magnitude:** 1207.66 | **LOC:** 81 | **CtrlFlow:** 53.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (42.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 6`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 9`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Test Assertions `test: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` config.js, test-helpers.js, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/commands/doctor-config-flow.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.947)
- **Top Global Matches:** file_cluster_6: 6.947, file_cluster_8: 12.516, file_cluster_4: 13.445
- **Magnitude:** 1197.74 | **LOC:** 1743 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **22**; blast radius 0.172; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Concurrency Surface (formerly Concurrency) (66.4%), Guard Balance (formerly Safety Score) (58.3%), Complexity Load (formerly Cognitive Load) (50.8%)
- **Documentation Coverage:** 97.6744% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadAndMaybeMigrateDoctorConfig` **(Compute Cores)** (Impact: 111.4)
  * `maybeRepairOpenPolicyAllowFrom` **(Defensive Guards)** (Impact: 62.8)
    * *Intent:* /** * Scan all channel configs for dmPolicy="open" without allowFrom including "*". * This configura...
  * `scanMutableAllowlistEntries` **(Compute Cores)** (Impact: 55.6)
  * `ensureWildcard` **(Many-Argument Workhorses)** (Impact: 49.2)
  * `maybeRepairTelegramAllowFromUsernames` **(Compute Cores)** (Impact: 46.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 115 instances
* *Async & Concurrency (weighted view):* 54
* *State Mutation (weighted view):* 354
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 302`, Structural Keywords (return/def/void/export) `structural_boundaries: 280`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 41`
* *Risk/State:* State Mutation `state_mutation: 124`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 24`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.172
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.002119
  * `Imports (Out-Degree: 19):` registry.js, allow-from.js, api.js, command-format.js, config.js, dangerous-name-matching.js, plugin-auto-enable.js, types.tools.js...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `src/agents/system-prompt-stability.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.107)
- **Top Global Matches:** file_cluster_10: 5.107, file_cluster_2: 7.781, file_cluster_13: 8.169
- **Magnitude:** 1162.46 | **LOC:** 156 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (95.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 40
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Async & Concurrency `concurrency: 20`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Test Assertions `test: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` workspace.js, workspace.js, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/agents/pi-embedded-runner/run.overflow-compaction.loop.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.309)
- **Top Global Matches:** file_cluster_10: 4.309, file_cluster_2: 5.882, file_cluster_13: 6.726
- **Magnitude:** 1146.53 | **LOC:** 339 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (97.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (37.2%), Complexity Load (formerly Cognitive Load) (7.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* Async & Concurrency `concurrency: 22`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Test Assertions `test: 55`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` pi-embedded-helpers.js, logger.js, run.js, run.overflow-compaction.fixture.js, run.overflow-compaction.mocks.shared.js, run.overflow-compaction.shared-test.js, types.js, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/agents/models-config.providers.nvidia.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.434)
- **Top Global Matches:** file_cluster_10: 5.434, file_cluster_2: 8.29, file_cluster_13: 8.412
- **Magnitude:** 1094.27 | **LOC:** 116 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (32.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 11`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 1`, Async & Concurrency `concurrency: 23`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Test Assertions `test: 34`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` env.js, model-auth.js, models-config.providers.js, node:fs, promises, node:os, node:path, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `apps/macos/Sources/OpenClaw/TalkModeRuntime.swift` (SWIFT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.845)
- **Top Global Matches:** file_cluster_4: 7.845, file_cluster_16: 7.935, file_cluster_15: 9.497
- **Magnitude:** 1085.58 | **LOC:** 1052 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 0.11; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.7%), Complexity Load (formerly Cognitive Load) (99.6%), Guard Balance (formerly Safety Score) (50.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `preparePlaybackInput` **(Defensive Guards)** (Impact: 33.6)
  * `fetchTalkConfig` **(Defensive Guards)** (Impact: 32.7)
  * `playElevenLabs` **(Many-Argument Workhorses)** (Impact: 27.2)
  * `resolveVoiceId` **(Stateful Encapsulated Methods)** (Impact: 17.1)
  * `handleRecognition` **(Stateful Encapsulated Methods)** (Impact: 15.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 68 instances
* *Amplified Cascading Flux:* 55 instances
* *Async & Concurrency (weighted view):* 477
* *State Mutation (weighted view):* 190
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 188`, Structural Keywords (return/def/void/export) `structural_boundaries: 311`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 80`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Async & Concurrency `concurrency: 137`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 92`, Locks & Synchronization `sync_locks: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.11
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.000155
  * `Imports (Out-Degree: 6):` AVFoundation, Foundation, OSLog, OpenClawChatUI, OpenClawKit, Speech
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `extensions/bluebubbles/src/monitor-processing.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.127)
- **Top Global Matches:** file_cluster_4: 6.127, file_cluster_15: 10.353, file_cluster_16: 11.566
- **Magnitude:** 1051.7 | **LOC:** 1447 | **CtrlFlow:** 26.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 0.066; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (79.6%), Concurrency Surface (formerly Concurrency) (66.9%), Complexity Load (formerly Cognitive Load) (54.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processMessage` **(Many-Argument Workhorses)** (Impact: 501.7)
  * `deliver` **(Many-Argument Workhorses)** (Impact: 63.0)
  * `processReaction` **(Defensive Guards)** (Impact: 38.0)
  * `planHistoryBackfillAttempt` **(Defensive Guards)** (Impact: 24.1)
  * `chatsMatch` **(Compute Cores)** (Impact: 22.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 41 instances
* *Async & Concurrency (weighted view):* 46
* *State Mutation (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 276`, Structural Keywords (return/def/void/export) `structural_boundaries: 139`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 40`
* *Risk/State:* State Mutation `state_mutation: 45`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 21`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 111`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.066
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.000622
  * `Imports (Out-Degree: 22):` attachments.js, chat.js, history.js, media-send.js, monitor-normalize.js, monitor-reply-cache.js, monitor-shared.js, probe.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/telegram/bot-handlers.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.742)
- **Top Global Matches:** file_cluster_4: 7.742, file_cluster_6: 10.555, file_cluster_15: 13.209
- **Magnitude:** 1048.74 | **LOC:** 1409 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **36**; blast radius 0.064; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (79.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `registerTelegramHandlers` **(Defensive Guards)** (Impact: 472.1)
  * `processInboundMessage` **(Defensive Guards)** (Impact: 67.0)
  * `shouldSkipGroupMessage` **(Compute Cores)** (Impact: 27.4)
  * `authorizeTelegramEventSender` **(Compute Cores)** (Impact: 23.3)
  * `handleInboundMessageLike` **(Compute Cores)** (Impact: 17.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 24 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 204
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 246`, Structural Keywords (return/def/void/export) `structural_boundaries: 276`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 35`
* *Risk/State:* State Mutation `state_mutation: 23`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 84`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 122`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.064
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.064552
  * `Imports (Out-Degree: 37):` agent-scope.js, command-detection.js, inbound-debounce.js, commands-info.js, commands-models.js, model-selection.js, skill-commands.js, status.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/agents/pi-tools.create-openclaw-coding-tools.adds-claude-style-aliases-schemas-without-dropping-d.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.237)
- **Top Global Matches:** file_cluster_10: 6.237, file_cluster_13: 8.919, file_cluster_2: 8.95
- **Magnitude:** 1027.01 | **LOC:** 94 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (95.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (13.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 6`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Test Assertions `test: 17`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` pi-tools.js, fast-coding-tools.js, host-sandbox-fs-bridge.js, pi-tools-sandbox-context.js, promises, node:os, node:path, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/discord/monitor/native-command.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.995)
- **Top Global Matches:** file_cluster_4: 6.995, file_cluster_6: 9.919, file_cluster_15: 12.869
- **Magnitude:** 1020.8 | **LOC:** 1730 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **35**; blast radius 0.079; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (56.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dispatchDiscordCommandInteraction` **(Defensive Guards)** (Impact: 208.0)
  * `handleDiscordModelPickerInteraction` **(Many-Argument Workhorses)** (Impact: 134.2)
  * `resolveDiscordModelPickerRoute` **(Defensive Guards)** (Impact: 44.1)
  * `deliverDiscordInteractionReply` **(Defensive Guards)** (Impact: 38.3)
  * `isDiscordUnknownInteraction` **(Defensive Guards)** (Impact: 26.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 21 instances
* *Async & Concurrency (weighted view):* 143
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 304`, Structural Keywords (return/def/void/export) `structural_boundaries: 310`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 44`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 93`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 140`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.079
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.073301
  * `Imports (Out-Degree: 35):` identity.js, chunk.js, commands-registry.js, inbound-context.js, model-selection.js, provider-dispatcher.js, types.js, command-gating.js...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `extensions/mattermost/src/mattermost/monitor.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.393)
- **Top Global Matches:** file_cluster_4: 6.393, file_cluster_15: 10.45, file_cluster_16: 11.669
- **Magnitude:** 997.98 | **LOC:** 1009 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 0.076; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (92.1%), Connectivity (formerly Api Exposure) (70.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (45.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `monitorMattermostProvider` **(Defensive Guards)** (Impact: 358.9)
  * `handlePost` **(Many-Argument Workhorses)** (Impact: 302.5)
  * `handleReactionEvent` **(Defensive Guards)** (Impact: 49.6)
  * `deliver` **(Defensive Guards)** (Impact: 18.6)
  * `resolveMattermostMedia` **(Defensive Guards)** (Impact: 16.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 54
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 215`, Structural Keywords (return/def/void/export) `structural_boundaries: 156`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 39`
* *Risk/State:* State Mutation `state_mutation: 10`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 39`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 106`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.076
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.000414
  * `Imports (Out-Degree: 26):` runtime.js, accounts.js, client.js, monitor-auth.js, monitor-helpers.js, monitor-onchar.js, monitor-websocket.js, reconnect.js...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/memory/qmd-manager.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.087)
- **Top Global Matches:** file_cluster_10: 7.087, file_cluster_15: 8.15, file_cluster_11: 8.473
- **Magnitude:** 994.46 | **LOC:** 2334 | **CtrlFlow:** 10.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (61.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (48.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createMockChild` **(Defensive Guards)** (Impact: 15.4)
  * `createManager` **(Defensive Guards)** (Impact: 13.5)
  * `all` **(Compute Cores)** (Impact: 12.2)
  * `prepare` **(Compute Cores)** (Impact: 5.0)
  * `installOpenSpy` **(Callbacks & Closures)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 82 instances
* *Amplified Cascading Flux:* 35 instances
* *Async & Concurrency (weighted view):* 667
* *State Mutation (weighted view):* 153
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 176`, Structural Keywords (return/def/void/export) `structural_boundaries: 629`, Calls & Signatures With Arguments `args: 237`, Function Declarations `func_start: 98`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 83`, Duplicated Logic `duplicate_logic: 18`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 45`, Async & Concurrency `concurrency: 257`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Test Assertions `test: 171`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 48`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` n/a | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` config.js, backend-config.js, qmd-manager.js, node:child_process, node:events, promises, node:os, node:path...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `src/gateway/server-methods/chat.abort-persistence.test.ts` (TYPESCRIPT) | Magnitude: 75.04 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 235), Structural Keywords (return/def/void/export) (structural_boundaries: 68), Calls & Signatures With Arguments (args: 31), Async & Concurrency (concurrency: 30)
- `apps/android/app/src/main/java/ai/openclaw/android/node/NodeUtils.kt` (KOTLIN) | Magnitude: 26.06 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 11), Calls & Signatures With Arguments (args: 8)
- `src/web/reconnect.ts` (TYPESCRIPT) | Magnitude: 36.3 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Branches & Conditionals (branch: 8), Public / Exported Surface (api: 7)
- `src/gateway/test-helpers.mocks.ts` (TYPESCRIPT) | Magnitude: 244.2 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 490), Structural Keywords (return/def/void/export) (structural_boundaries: 197), Calls & Signatures With Arguments (args: 66), Variable Declarations (core_var_decl: 62)
- `src/gateway/node-invoke-sanitize.ts` (TYPESCRIPT) | Magnitude: 8.04 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Branches & Conditionals (branch: 3), Imports & Includes (import: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `src/browser/routes/agent.storage.ts` (TYPESCRIPT) | Magnitude: 240.54 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 395), Structural Keywords (return/def/void/export) (structural_boundaries: 95), Async & Concurrency (concurrency: 56), Variable Declarations (core_var_decl: 51)
- `src/agents/openclaw-tools.subagents.sessions-spawn.allowlist.test.ts` (TYPESCRIPT) | Magnitude: 41.62 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 133), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Async & Concurrency (concurrency: 17), Calls & Signatures With Arguments (args: 13)
- `src/agents/pi-embedded-subscribe.subscribe-embedded-pi-session.splits-long-single-line-fenced-blocks-reopen.test.ts` (TYPESCRIPT) | Magnitude: 47.86 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Variable Declarations (core_var_decl: 15), Test Assertions (test: 13)
- `src/gateway/node-invoke-system-run-approval.test.ts` (TYPESCRIPT) | Magnitude: 49.28 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 432), Test Assertions (test: 48), Variable Declarations (core_var_decl: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 29)
- `src/line/markdown-to-line.ts` (TYPESCRIPT) | Magnitude: 173.72 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 282), Structural Keywords (return/def/void/export) (structural_boundaries: 85), Variable Declarations (core_var_decl: 57), Regex & String Matching (regex_execution: 34)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `apps/shared/OpenClawKit/Tests/OpenClawKitTests/ChatViewModelTests.swift` (SWIFT) | Magnitude: 502.42 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 613), Structural Keywords (return/def/void/export) (structural_boundaries: 221), Async & Concurrency (concurrency: 210), Variable Declarations (core_var_decl: 72)
- `extensions/voice-call/src/providers/twilio.test.ts` (TYPESCRIPT) | Magnitude: 7.14 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Variable Declarations (core_var_decl: 28), Test Assertions (test: 23), snake_case Names (design_snake_case: 17)
- `extensions/tlon/src/monitor/processed-messages.ts` (TYPESCRIPT) | Magnitude: 26.76 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Branches & Conditionals (branch: 8), Calls & Signatures With Arguments (args: 7)
- `src/plugins/hook-runner-global.ts` (TYPESCRIPT) | Magnitude: 39.98 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Calls & Signatures With Arguments (args: 9), Function Declarations (func_start: 9)
- `src/browser/server-context.hot-reload-profiles.test.ts` (TYPESCRIPT) | Magnitude: 47.92 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 119), Variable Declarations (core_var_decl: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Test Assertions (test: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `scripts/bench-model.ts` (TYPESCRIPT) | Magnitude: 59.38 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 110), Variable Declarations (core_var_decl: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 20)
- `src/media-understanding/runner.auto-audio.test.ts` (TYPESCRIPT) | Magnitude: 106.38 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 160), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Async & Concurrency (concurrency: 21), Branches & Conditionals (branch: 17)
- `scripts/watch-node.mjs` (JAVASCRIPT) | Magnitude: 74.1 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 16), Variable Declarations (core_var_decl: 11)
- `src/cron/service.issue-16156-list-skips-cron.test.ts` (TYPESCRIPT) | Magnitude: 53.1 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 101), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Async & Concurrency (concurrency: 25), Variable Declarations (core_var_decl: 17)
- `src/daemon/runtime-paths.ts` (TYPESCRIPT) | Magnitude: 106.16 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 121), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Branches & Conditionals (branch: 33), Variable Declarations (core_var_decl: 27)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `apps/android/app/src/test/java/ai/openclaw/android/protocol/OpenClawProtocolConstantsTest.kt` (KOTLIN) | Magnitude: 8.64 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Test Assertions (test: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Calls & Signatures With Arguments (args: 6)
- `extensions/feishu/index.ts` (TYPESCRIPT) | Magnitude: 11.1 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Imports & Includes (import: 16), Public / Exported Surface (api: 8)
- `apps/ios/Sources/Location/SignificantLocationMonitor.swift` (SWIFT) | Magnitude: 21.56 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Async & Concurrency (concurrency: 8), Defensive Checks (assert/try/guards) (safety: 7)
- `apps/macos/Sources/OpenClaw/PairingAlertSupport.swift` (SWIFT) | Magnitude: 26.3 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 14), State Mutation (state_mutation: 11), Variable Declarations (core_var_decl: 6)
- `apps/macos/Sources/OpenClaw/HeartbeatStore.swift` (SWIFT) | Magnitude: 31.66 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Defensive Checks (assert/try/guards) (safety: 10), Async & Concurrency (concurrency: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/acp/secret-file.ts` (TYPESCRIPT) | Magnitude: 10.52 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Variable Declarations (core_var_decl: 4), Error Exits (raise/throw/abort) (panics_and_aborts: 3)
- `src/commands/doctor-workspace.ts` (TYPESCRIPT) | Magnitude: 19.0 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 6), Public / Exported Surface (api: 5)
- `src/commands/sandbox-display.ts` (TYPESCRIPT) | Magnitude: 63.26 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 96), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Branches & Conditionals (branch: 13), Calls & Signatures With Arguments (args: 13)
- `src/agents/sandbox/config-hash.ts` (TYPESCRIPT) | Magnitude: 21.8 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 7), Calls & Signatures With Arguments (args: 6)
- `src/plugin-sdk/allow-from.test.ts` (TYPESCRIPT) | Magnitude: 14.64 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Test Assertions (test: 16), Calls & Signatures With Arguments (args: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `apps/ios/Sources/Motion/MotionService.swift` (SWIFT) | Magnitude: 42.04 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Branches & Conditionals (branch: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 15)
- `apps/ios/Sources/Gateway/GatewaySettingsStore.swift` (SWIFT) | Magnitude: 190.28 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 378), Variable Declarations (core_var_decl: 106), Structural Keywords (return/def/void/export) (structural_boundaries: 101), Branches & Conditionals (branch: 60)
- `apps/macos/Sources/OpenClaw/OnboardingWidgets.swift` (SWIFT) | Magnitude: 16.86 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 11), UI Components (ui_framework: 8), State Mutation (state_mutation: 6)
- `apps/macos/Sources/OpenClaw/VoiceWakeGlobalSettingsSync.swift` (SWIFT) | Magnitude: 46.06 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Async & Concurrency (concurrency: 15), Branches & Conditionals (branch: 8)
- `apps/macos/Sources/OpenClaw/RemoteTunnelManager.swift` (SWIFT) | Magnitude: 78.16 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 99), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Variable Declarations (core_var_decl: 23), Async & Concurrency (concurrency: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/commands/agents.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `src/extensionAPI.ts` (TYPESCRIPT) | Magnitude: 23.26 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 8), Imports & Includes (import: 8), Space Indentation (indent_spaces: 4)
- `src/commands/channels.ts` (TYPESCRIPT) | Magnitude: 29.28 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 21), Public / Exported Surface (api: 14), Imports & Includes (import: 14)
- `src/commands/models.ts` (TYPESCRIPT) | Magnitude: 25.66 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Public / Exported Surface (api: 10), Imports & Includes (import: 10)
- `src/browser/pw-tools-core.ts` (TYPESCRIPT) | Magnitude: 22.16 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 8), Imports & Includes (import: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `assets/chrome-extension/options.html` (HTML) | Magnitude: 77.4 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 194), Variable Declarations (core_var_decl: 22), snake_case Names (design_snake_case: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 20)
- `src/agents/together-models.ts` (TYPESCRIPT) | Magnitude: 7.7 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 123), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Public / Exported Surface (api: 3), Calls & Signatures With Arguments (args: 1)
- `src/gateway/server-methods/devices.ts` (TYPESCRIPT) | Magnitude: 20.56 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 203), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Branches & Conditionals (branch: 16), Async & Concurrency (concurrency: 12)
- `src/browser/trash.ts` (TYPESCRIPT) | Magnitude: 11.02 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 5), Variable Declarations (core_var_decl: 4)
- `src/logging/timestamps.ts` (TYPESCRIPT) | Magnitude: 4.78 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 7), camelCase Names (design_camel_case: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/agents/workspace.ts` (TYPESCRIPT) | Magnitude: 446.8 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 491), Structural Keywords (return/def/void/export) (structural_boundaries: 155), Variable Declarations (core_var_decl: 98), Async & Concurrency (concurrency: 91)
- `src/logging/subsystem.ts` (TYPESCRIPT) | Magnitude: 272.58 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 296), Structural Keywords (return/def/void/export) (structural_boundaries: 126), Branches & Conditionals (branch: 72), Variable Declarations (core_var_decl: 57)
- `src/daemon/launchd.ts` (TYPESCRIPT) | Magnitude: 290.06 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 369), Structural Keywords (return/def/void/export) (structural_boundaries: 112), Variable Declarations (core_var_decl: 84), Async & Concurrency (concurrency: 72)
- `src/gateway/gateway-models.profiles.live.test.ts` (TYPESCRIPT) | Magnitude: 757.86 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1156), Structural Keywords (return/def/void/export) (structural_boundaries: 204), Branches & Conditionals (branch: 201), Variable Declarations (core_var_decl: 191)
- `src/telegram/bot/delivery.ts` (TYPESCRIPT) | Magnitude: 488.56 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 500), Branches & Conditionals (branch: 143), Structural Keywords (return/def/void/export) (structural_boundaries: 114), Variable Declarations (core_var_decl: 82)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `src/discord/voice/command.test.ts` (TYPESCRIPT) | Magnitude: 24.04 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Calls & Signatures With Arguments (args: 12), Test Assertions (test: 11)
- `src/signal/send-reactions.test.ts` (TYPESCRIPT) | Magnitude: 13.08 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Test Assertions (test: 17), Calls & Signatures With Arguments (args: 11)
- `vitest.extensions.config.ts` (TYPESCRIPT) | Magnitude: 16.26 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Branches & Conditionals (branch: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Variable Declarations (core_var_decl: 3)
- `vitest.gateway.config.ts` (TYPESCRIPT) | Magnitude: 16.26 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Branches & Conditionals (branch: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Variable Declarations (core_var_decl: 3)
- `vitest.e2e.config.ts` (TYPESCRIPT) | Magnitude: 16.52 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Variable Declarations (core_var_decl: 9), Branches & Conditionals (branch: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `src/commands/agents.config.ts` (TYPESCRIPT) | Magnitude: 143.36 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 162), Branches & Conditionals (branch: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Variable Declarations (core_var_decl: 38)
- `src/process/supervisor/supervisor.ts` (TYPESCRIPT) | Magnitude: 247.3 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 238), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Variable Declarations (core_var_decl: 41), Branches & Conditionals (branch: 35)
- `src/shared/config-eval.ts` (TYPESCRIPT) | Magnitude: 117.04 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 135), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Branches & Conditionals (branch: 50), Variable Declarations (core_var_decl: 24)
- `src/security/audit-channel.ts` (TYPESCRIPT) | Magnitude: 454.38 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 595), Branches & Conditionals (branch: 165), Structural Keywords (return/def/void/export) (structural_boundaries: 123), Variable Declarations (core_var_decl: 91)
- `src/agents/tool-mutation.ts` (TYPESCRIPT) | Magnitude: 147.36 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 159), Branches & Conditionals (branch: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Short-Circuit Boolean Operators (short_circuit: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `scripts/sandbox-common-setup.sh` (SHELL) | Magnitude: 1.99 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 18), UPPER_CASE Names (design_upper_case: 17), Space Indentation (indent_spaces: 15), Defensive Checks (assert/try/guards) (safety: 10)
- `src/infra/tailscale.test.ts` (TYPESCRIPT) | Magnitude: 30.88 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 164), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Test Assertions (test: 38), Variable Declarations (core_var_decl: 27)
- `src/commands/doctor.e2e-harness.ts` (TYPESCRIPT) | Magnitude: 121.18 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 272), Structural Keywords (return/def/void/export) (structural_boundaries: 132), Calls & Signatures With Arguments (args: 45), Variable Declarations (core_var_decl: 38)
- `src/gateway/agent-prompt.test.ts` (TYPESCRIPT) | Magnitude: 16.7 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Test Assertions (test: 13), Calls & Signatures With Arguments (args: 12)
- `scripts/run-openclaw-podman.sh` (SHELL) | Magnitude: 17.28 | Delta: **0.122** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 103), Structural Keywords (return/def/void/export) (structural_boundaries: 99), Variable Declarations (core_var_decl: 50), UPPER_CASE Names (design_upper_case: 38)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `src/cli/npm-resolution.ts` (TYPESCRIPT) | Magnitude: 80.46 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Branches & Conditionals (branch: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Calls & Signatures With Arguments (args: 7)
- `src/telegram/sendchataction-401-backoff.ts` (TYPESCRIPT) | Magnitude: 64.3 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Variable Declarations (core_var_decl: 17), Branches & Conditionals (branch: 12)
- `src/gateway/live-tool-probe-utils.ts` (TYPESCRIPT) | Magnitude: 23.96 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Branches & Conditionals (branch: 6), Regex & String Matching (regex_execution: 6)
- `src/memory/embedding-input-limits.ts` (TYPESCRIPT) | Magnitude: 55.82 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 12), Branches & Conditionals (branch: 10)
- `src/discord/api.ts` (TYPESCRIPT) | Magnitude: 99.7 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 103), Branches & Conditionals (branch: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Variable Declarations (core_var_decl: 24)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/runtime.ts` -> **Severity: 9.271** (Embedded: 0.1604 * Error Risk: 57.7931%)
- `src/config/runtime-overrides.ts` -> **Severity: 7.85** (Embedded: 0.1443 * Error Risk: 54.4004%)
- `src/globals.ts` -> **Severity: 7.697** (Embedded: 0.1585 * Error Risk: 48.5718%)
- `src/logging/subsystem.ts` -> **Severity: 7.632** (Embedded: 0.1474 * Error Risk: 51.7608%)
- `src/config/validation.ts` -> **Severity: 7.596** (Embedded: 0.1443 * Error Risk: 52.6243%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/utils.ts` -> **Severity: 977.131** (Blast Radius: 11.807 * Doc Risk: 82.7586%)
- `src/infra/home-dir.ts` -> **Severity: 765.5** (Blast Radius: 7.655 * Doc Risk: 100.0%)
- `src/channels/chat-type.ts` -> **Severity: 749.2** (Blast Radius: 7.492 * Doc Risk: 100.0%)
- `src/runtime.ts` -> **Severity: 691.1** (Blast Radius: 6.911 * Doc Risk: 100.0%)
- `src/globals.ts` -> **Severity: 642.2** (Blast Radius: 6.422 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1395 literal sites + 113 sites through wrappers = 1508
- **`panics_and_aborts`:** 4061 literal sites + 27 sites through wrappers = 4088

- `logProgress` (function, debug_prints, primitive): 37 call sites in 1 files -- `src/gateway/gateway-models.profiles.live.test.ts`
- `logInfo` (function, debug_prints, primitive): 35 call sites in 1 files -- `scripts/label-open-issues.ts`
- `failInvalidOption` (function, panics_and_aborts, primitive): 11 call sites in 1 files -- `src/acp/control-plane/runtime-options.ts`
- `persistCallRecord` (function, debug_prints, primitive): 11 call sites in 3 files -- `extensions/voice-call/src/manager/store.ts`
- `logStep` (function, debug_prints, primitive): 8 call sites in 1 files -- `scripts/label-open-issues.ts`
- `logHeader` (function, debug_prints, primitive): 6 call sites in 1 files -- `scripts/label-open-issues.ts`
- `exitWithError` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `src/cli/exec-approvals-cli.ts`
- `fail` (function, debug_prints, primitive): 5 call sites in 1 files -- `scripts/ghsa-patch.mjs`
- `fail` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `scripts/ghsa-patch.mjs`
- `logSuccess` (function, debug_prints, primitive): 4 call sites in 1 files -- `scripts/label-open-issues.ts`
- `eprint` (function, debug_prints, primitive): 3 call sites in 1 files -- `skills/model-usage/scripts/model_usage.py`
- `stopSlackMonitor` (function, panics_and_aborts, primitive): 2 call sites in 2 files -- `src/slack/monitor.test-helpers.ts`
*(+7 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 132265 call pairs -- scoped 31.8%, unique 0.6%, ambiguous 10.9%, external 56.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 111309 | 32.8% | 0.0% | 10.4% | 56.8% |
| swift | 14146 | 28.1% | 5.6% | 18.0% | 48.2% |
| kotlin | 3935 | 21.3% | 1.5% | 2.9% | 74.3% |
| javascript | 1302 | 20.8% | 0.0% | 15.8% | 63.4% |
| shell | 935 | 28.8% | 0.1% | 0.0% | 71.1% |
| go | 374 | 24.6% | 0.0% | 0.8% | 74.6% |
| python | 197 | 17.8% | 0.0% | 0.5% | 81.7% |
| html | 38 | 5.3% | 0.0% | 0.0% | 94.7% |
| ruby | 29 | 3.4% | 0.0% | 0.0% | 96.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 4399 source files by call graph, 0 headers by include count, 2037 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/discord/send.types.ts` | 240 | 255 | 318 |
| `extensions/memory-lancedb/index.ts` | 203 | 328 | 597 |
| `src/agents/agent-scope.ts` | 96 (+30 possible) | 116 | 236 |
| `src/utils.ts` | 88 (+109 possible) | 115 | 195 |
| `Swabble/Sources/SwabbleCore/Support/Logging.swift` | 61 | 138 | 128 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| vitest | 1813 | 1813 | 0 |
| commander | 141 | 141 | 0 |
| @mariozechner/pi-agent-core | 107 | 107 | 0 |
| @mariozechner/pi-ai | 78 | 80 | 0 |
| @sinclair/typebox | 62 | 62 | 0 |
| @buape/carbon | 57 | 61 | 0 |
| lit | 53 | 61 | 0 |
| @mariozechner/pi-coding-agent | 51 | 51 | 0 |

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
