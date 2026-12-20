# ARCHITECTURAL_BRIEF: Rocket.Chat
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/RocketChat/Rocket.Chat.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2890 analyzed artifact(s), 167583 LOC.
- **Load-bearing artifact:** `packages/core-typings/src/index.ts` -- 386 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packages/core-typings/src/index.ts` -- pulls in 115 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `ee/packages/federation-matrix/tests/end-to-end/messaging.spec.ts` at magnitude 46542.72 (structural weight, not risk).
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
| Total Artifacts | 9691 |
| Analyzed Artifacts (Scanned) | 2890 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 6801 |
| Total LOC | 167583 |
| Volatility Index | 0.025 |
| % Scanned of codebase = | 29.8% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.837 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.173 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 12.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.9386 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 228 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 2532 | 156548 | 87.6% |
| JSON | 114 | 5515 | 3.9% |
| MARKDOWN | 96 | 0 | 3.3% |
| PLAINTEXT | 79 | 6 | 2.7% |
| YAML | 38 | 2587 | 1.3% |
| CSS | 10 | 257 | 0.3% |
| JAVASCRIPT | 9 | 1899 | 0.3% |
| DOCKERFILE | 6 | 468 | 0.2% |
| XML | 4 | 1 | 0.1% |
| HTML | 1 | 13 | 0.0% |
| SHELL | 1 | 289 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 2884 |
| unknown | unknown | 6 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 29%, Declarative / Non-Code 22%, Generic / Templated Code Files 16%, Callbacks & Closures Files 12%, Large Core Modules (2) 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 2714 | 93.9% |
| Unknown | 6 | 0.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 169 | 5.8% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 6801*

**Composition by Extension & Reason:**
- `.ts`: 3884x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 7 exceeds 500 chars), 1x Excluded (Saturation: Line 6 exceeds 500 chars)
- `.tsx`: 1973x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 22 exceeds 500 chars), 1x Excluded (Saturation: Line 58 exceeds 500 chars)
- `.json`: 95x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Massive Static Asset Blob: 4808 LOC), 2x Excluded (Massive Static Asset Blob: 2720 LOC)
- `.js`: 140x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 103x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (ignored directory: docs)
- `no_extension`: 70x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: .vscode), 1x Excluded (Unsupported Extension: '.sublime-project')
- `.snap`: 45x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 19x Unsupported Format (.snap), 1x Excluded (Saturation: Line 38 exceeds 500 chars)
- `.scss`: 60x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 44x Excluded (Explicitly Denied Extension: '.png')
- `.ttf`: 44x Excluded (Explicitly Denied Extension: '.ttf')
- `.svg`: 42x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.css`: 26x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.woff2`: 22x Excluded (Explicitly Denied Extension: '.woff2')
- `.woff`: 21x Excluded (Explicitly Denied Extension: '.woff')
- `.txt`: 19x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 12.2 | 5.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 85.8 | 13.2 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 2.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.6 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 28.9 | 22.7 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 21.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 8.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 99.6 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 5.7 | 0.5 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 78.2 | 6.9 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 57.8 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 893 | 264 | 0 | `packages/apps-engine/src/server/managers/AppListenerManager.ts` |
| cleanup | 94 | 54 | 0 | `ee/apps/ddp-streamer/src/Client.ts` |
| guards | 4795 | 803 | 3 | `ee/packages/federation-matrix/tests/end-to-end/messaging.spec.ts` |
| danger | 2959 | 518 | 2 | `ee/packages/abac/src/service.spec.ts` |
| concurrency | 10539 | 728 | 8 | `ee/packages/federation-matrix/tests/end-to-end/dms.spec.ts` |
| connectivity | 11151 | 2289 | 8 | `packages/models/src/models/Users.ts` |
| io | 468 | 47 | 0 | `ee/apps/omnichannel-transcript/Dockerfile` |
| crypto | 16 | 13 | 0 | `packages/node-poplib/src/index.js` |
| ipc | 18 | 10 | 0 | `packages/apps-engine/src/server/runtime/deno/AppsEngineDenoRuntime.ts` |
| time | 578 | 128 | 0 | `packages/models/src/models/LivechatRooms.ts` |
| serialization | 91 | 58 | 0 | `packages/release-changelog/src/getGitHubInfo.ts` |
| regex | 330 | 108 | 0 | `ee/packages/federation-matrix/src/helpers/message.parsers.ts` |
| events | 1162 | 191 | 0 | `packages/node-poplib/src/index.js` |
| tests | 6361 | 253 | 0 | `ee/packages/federation-matrix/tests/end-to-end/room.spec.ts` |
| docs | 606 | 213 | 0 | `ee/packages/federation-matrix/tests/helper/synapse-client.ts` |
| debt | 774 | 211 | 0 | `.github/actions/docker-image-size-tracker/action.yml` |
| mutation | 20204 | 1928 | 16 | `packages/rest-typings/src/v1/omnichannel.ts` |
| dead_code | 354 | 122 | 0 | `packages/apps-engine/tests/server/accessors/AppAccessors.test.ts` |
| credential | 130 | 18 | 0 | `.github/actions/update-version-durability/package-lock.json` |
| threat | 27 | 5 | 0 | `packages/message-parser/tests/emoji.test.ts` |
| ml_ai | 97 | 41 | 0 | `packages/gazzodown/src/Markup.stories.tsx` |
| ui | 4072 | 639 | 4 | `packages/ui-client/src/components/Header/Header.stories.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `ee/apps/omnichannel-transcript/Dockerfile` (Hits: 66)
- `ee/apps/queue-worker/Dockerfile` (Hits: 66)
- `ee/apps/ddp-streamer/Dockerfile` (Hits: 60)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.ts** (`packages/core-typings/src/index.ts`) — 386 inbound connections
2. **Ajv.ts** (`packages/rest-typings/src/v1/Ajv.ts`) — 167 inbound connections
3. **index.ts** (`packages/model-typings/src/index.ts`) — 88 inbound connections
4. **IBaseModel.ts** (`packages/model-typings/src/models/IBaseModel.ts`) — 80 inbound connections
5. **index.ts** (`packages/apps-engine/src/server/bridges/index.ts`) — 79 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.ts** (`packages/core-typings/src/index.ts`) — 115 outbound dependencies
2. **index.ts** (`packages/ui-contexts/src/index.ts`) — 105 outbound dependencies
3. **index.ts** (`packages/model-typings/src/index.ts`) — 83 outbound dependencies
4. **modelClasses.ts** (`packages/models/src/modelClasses.ts`) — 75 outbound dependencies
5. **index.ts** (`packages/rest-typings/src/index.ts`) — 62 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `reducer` **(Many-Argument Workhorses)** (@ `apps/uikit-playground/src/Context/reducer.ts`) -> Impact: **108.4** | LOC: 229
- `handleMediaMessage` **(Many-Argument Workhorses)** (@ `ee/packages/federation-matrix/src/events/message.ts`) -> Impact: **102.4** | LOC: 88
- `executeListener` **(Type Conversions)** (@ `packages/apps-engine/src/server/managers/AppListenerManager.ts`) -> Impact: **98.2** | LOC: 129
  * *Intent:* /* eslint-disable-next-line complexity */
- `POP3Client` **(Many-Argument Workhorses)** (@ `packages/node-poplib/src/index.js`) -> Impact: **80.4** | LOC: 248
  * *Intent:* // Constructor
- `RegisterForm` **(Generic / Templated Code)** (@ `packages/web-ui-registration/src/RegisterForm.tsx`) -> Impact: **79.1** | LOC: 281
- `findRoomsWithCriteria` **(Compute Cores)** (@ `packages/models/src/models/LivechatRooms.ts`) -> Impact: **78.7** | LOC: 103
- `findModTarget` **(Many-Argument Workhorses)** (@ `packages/mongo-adapter/src/updateFilter.ts`) -> Impact: **74.8** | LOC: 97
- `method` **(Many-Argument Workhorses)** (@ `packages/http-router/src/Router.ts`) -> Impact: **74.5** | LOC: 149
- `message` **(I/O & Config Routines)** (@ `ee/packages/federation-matrix/src/events/message.ts`) -> Impact: **74.2** | LOC: 304
- `push` **(Many-Argument Workhorses)** (@ `packages/mongo-adapter/src/updateFilter.ts`) -> Impact: **72.8** | LOC: 96

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Generic / Templated Code**: generic / type-parameterized (templated) function
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Type Conversions**: cast- and conversion-heavy function

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `ee/packages/federation-matrix/tests/end-to-end` | 5 | 49903.95 | 98.08% | 0.0% |
| `ee/packages/federation-matrix/docker-compose/traefik/certs` | 3 | 15000.0 | 0.0% | 0.0% |
| `packages/models/src/models` | 78 | 10903.9 | 25.57% | 2.23% |
| `packages/model-typings/src/models` | 82 | 6444.4 | 27.84% | 1.18% |
| `__monolith__` | 17 | 5850.66 | 0.87% | 1.41% |
| `ee/packages/federation-matrix/docker-compose/hs1` | 3 | 5027.64 | 0.0% | 0.0% |
| `apps/meteor/ee/server/services` | 1 | 5000.0 | 0.0% | 0.0% |
| `packages/apps-engine/src/server/accessors` | 63 | 2185.22 | 21.74% | 0.29% |
| `packages/apps-engine/src/server/managers` | 19 | 2088.18 | 54.61% | 2.33% |
| `packages/ui-client/src/components/Wizard` | 19 | 1973.0 | 12.07% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `packages/core-services/src/types/IFederationService.ts` -> **100.0%** Exposure
- `packages/tools/src/objectMap.ts` -> **99.9996%** Exposure
- `packages/ui-voip/src/hooks/useMediaCallAction.ts` -> **99.9981%** Exposure
- `packages/ui-voip/src/views/MediaCallWidget/OngoingCall.stories.tsx` -> **99.9848%** Exposure
- `packages/ui-voip/src/context/usePeekMediaSessionState.spec.tsx` -> **99.9809%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `packages/node-poplib/src/index.js` -> **100.0%** Exposure
- `apps/uikit-playground/src/Components/CodeEditor/Extensions/payloadLinter.ts` -> **100.0%** Exposure
- `apps/uikit-playground/src/Components/DropDown/itemsStyle.ts` -> **100.0%** Exposure
- `ee/packages/federation-matrix/src/helpers/message.parsers.ts` -> **100.0%** Exposure
- `ee/packages/federation-matrix/src/helpers/validateFederatedUsername.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `ee/packages/abac/src/service.spec.ts` -> **15** Orphaned Functions | **10** Duplicates
- `packages/apps-engine/tests/server/accessors/AppAccessors.test.ts` -> **16** Orphaned Functions | **0** Duplicates
- `packages/apps-engine/tests/server/managers/AppApiManager.test.ts` -> **9** Orphaned Functions | **5** Duplicates
- `packages/apps-engine/tests/server/managers/AppRuntimeManager.test.ts` -> **14** Orphaned Functions | **0** Duplicates
- `packages/apps-engine/tests/server/managers/AppSettingsManager.test.ts` -> **13** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `packages/ui-client/src/components/PasswordVerifier/PasswordVerifiers.spec.tsx` -> **100.0%** Exposure
- `packages/apps-engine/tests/test-data/bridges/cloudBridge.ts` -> **99.9997%** Exposure
- `packages/apps-engine/tests/test-data/utilities.ts` -> **45.1416%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `13` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3741` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `ee/packages/federation-matrix/tests/end-to-end/messaging.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.128)
- **Top Global Matches:** file_cluster_12: 8.128, file_cluster_10: 8.162, file_cluster_7: 9.437
- **Magnitude:** 46542.72 | **LOC:** 1388 | **CtrlFlow:** 39.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.147; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (91.8%), Guard Balance (formerly Safety Score) (11.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Async & Concurrency (weighted view):* 249
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 405`, Structural Keywords (return/def/void/export) `structural_boundaries: 347`, Calls & Signatures With Arguments `args: 126`, Function Declarations `func_start: 51`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 11`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Async & Concurrency `concurrency: 194`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 402`, Test Assertions `test: 344`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` file.helper, messages.helper, rooms.helper, users.helper, constants, config, synapse-client, core-typings...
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `apps/meteor/ee/server/services/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ee/packages/federation-matrix/docker-compose/hs1/hs1.signing.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ee/packages/federation-matrix/docker-compose/traefik/certs/element-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ee/packages/federation-matrix/docker-compose/traefik/certs/hs1-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ee/packages/federation-matrix/docker-compose/traefik/certs/rc1-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/ui-client/src/components/Wizard/useWizard.spec.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.962)
- **Top Global Matches:** file_cluster_10: 5.962, file_cluster_13: 9.39, file_cluster_2: 9.467
- **Magnitude:** 1481.8 | **LOC:** 133 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.147; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (28.8%), Guard Balance (formerly Safety Score) (23.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 34
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Async & Concurrency `concurrency: 24`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Test Assertions `test: 30`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` StepNode, useWizard, react
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/models/src/models/Users.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.753)
- **Top Global Matches:** file_cluster_0: 6.753, file_cluster_15: 7.647, file_cluster_11: 9.327
- **Magnitude:** 1465.76 | **LOC:** 3366 | **CtrlFlow:** 8.5% | **Authorship Centralization:** 28.6%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **7**; blast radius 0.743; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (75.8%), Concurrency Surface (formerly Concurrency) (54.3%), Guard Balance (formerly Safety Score) (51.2%)
- **Documentation Coverage:** 95.1435% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getNextLeastBusyAgent` **(Many-Argument Workhorses)** (Impact: 39.8)
  * `getLastAvailableAgentRouted` **(Many-Argument Workhorses)** (Impact: 36.0)
  * `findByActiveUsersExcept` **(Many-Argument Workhorses)** (Impact: 34.0)
  * `findPaginatedByActiveUsersExcept` **(Many-Argument Workhorses)** (Impact: 34.0)
  * `findUsersByIdentifiers` **(Defensive Guards)** (Impact: 24.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 41 instances
* *Async & Concurrency (weighted view):* 77
* *State Mutation (weighted view):* 128
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 202`, Structural Keywords (return/def/void/export) `structural_boundaries: 331`, Calls & Signatures With Arguments `args: 239`, Function Declarations `func_start: 226`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 46`, TODO / Stub Markers `planned_debt: 19`
* *Architecture:* Public / Exported Surface `api: 222`, Async & Concurrency `concurrency: 62`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 12`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.743
  * `Betweenness (structural):` 0.000167 | `Closeness (structural):` 0.024785
  * `Imports (Out-Degree: 7):` helpers, index, BaseRaw, core-typings, model-typings, string-helpers, mongodb
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `ee/packages/federation-matrix/tests/end-to-end/dms.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.473)
- **Top Global Matches:** file_cluster_10: 6.473, file_cluster_11: 8.061, file_cluster_2: 9.484
- **Magnitude:** 1371.32 | **LOC:** 1867 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 69.2%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.147; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (72.8%), Guard Balance (formerly Safety Score) (41.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `waitForRoomEvent` **(Callbacks & Closures)** (Impact: 3.2)
  * `listener` **(Callbacks & Closures)** (Impact: 1.6)
  * `matrixId` **(Interface Declarations)** (Impact: 1.1)
  * `matrixId` **(Interface Declarations)** (Impact: 1.1)
  * `matrixId` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 175 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 1227
* *State Mutation (weighted view):* 103
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 419`, Calls & Signatures With Arguments `args: 180`, Function Declarations `func_start: 103`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 101`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Async & Concurrency `concurrency: 352`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 345`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` api-data, rooms.helper, users.helper, constants, retry, config, synapse-client, withTimeout...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/models/src/models/LivechatRooms.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.246)
- **Top Global Matches:** file_cluster_0: 8.246, file_cluster_15: 9.081, file_cluster_4: 9.243
- **Magnitude:** 1354.22 | **LOC:** 2825 | **CtrlFlow:** 12.6% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 0.251; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (87.3%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (68.4%), Guard Balance (formerly Safety Score) (54.4%)
- **Documentation Coverage:** 99.2188% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `findRoomsWithCriteria` **(Compute Cores)** (Impact: 78.7)
  * `findRoomsByVisitorIdAndMessageWithCriteria` **(Compute Cores)** (Impact: 34.1)
  * `saveRoomById` **(Compute Cores)** (Impact: 28.8)
  * `getQueueMetrics` **(I/O & Config Routines)** (Impact: 27.8)
  * `findAllRooms` **(Compute Cores)** (Impact: 25.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 91 instances
* *State Mutation (weighted view):* 280
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 255`, Structural Keywords (return/def/void/export) `structural_boundaries: 143`, Calls & Signatures With Arguments `args: 133`, Function Declarations `func_start: 130`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 98`
* *Architecture:* Public / Exported Surface `api: 127`, Async & Concurrency `concurrency: 50`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.251
  * `Betweenness (structural):` 1.3e-05 | `Closeness (structural):` 0.023199
  * `Imports (Out-Degree: 5):` readSecondaryPreferred, updater, BaseRaw, core-typings, model-typings, string-helpers, mongodb
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packages/model-typings/src/models/IUsersModel.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.493)
- **Top Global Matches:** file_cluster_5: 9.493, file_cluster_7: 13.408, file_cluster_12: 14.106
- **Magnitude:** 1061.78 | **LOC:** 438 | **CtrlFlow:** 40.6% | **Authorship Centralization:** 28.6%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 0.209; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (97.5%), Guard Balance (formerly Safety Score) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `findPaginatedByActiveUsersExcept` **(Generic / Templated Code)** (Impact: 21.6)
  * `getNextLeastBusyAgent` **(Compute Cores)** (Impact: 16.0)
  * `getLastAvailableAgentRouted` **(Compute Cores)** (Impact: 16.0)
  * `findByActiveUsersExcept` **(Generic / Templated Code)** (Impact: 13.6)
  * `findPaginatedByActiveLocalUsersExcept` **(Generic / Templated Code)** (Impact: 12.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 152`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 220`, Function Declarations `func_start: 220`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 219`, Async & Concurrency `concurrency: 157`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.209
  * `Betweenness (structural):` 1.3e-05 | `Closeness (structural):` 0.023799
  * `Imports (Out-Degree: 3):` DocumentWithProjection, IBaseModel, core-typings, mongodb
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/models/src/models/Subscriptions.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.82)
- **Top Global Matches:** file_cluster_0: 5.82, file_cluster_15: 9.011, file_cluster_12: 9.971
- **Magnitude:** 1042.72 | **LOC:** 2180 | **CtrlFlow:** 7.2% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **8**; blast radius 0.535; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (73.1%), Guard Balance (formerly Safety Score) (50.9%)
- **Documentation Coverage:** 96.5398% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `findConnectedUsersExcept` **(Many-Argument Workhorses)** (Impact: 37.6)
  * `findByRoomIdAndNotAlertOrOpenExcludingUserIds` **(Defensive Guards)** (Impact: 18.6)
  * `addUnreadThreadByRoomIdAndUserIds` **(Many-Argument Workhorses)** (Impact: 14.6)
    * *Intent:* // ////////////////////////////////////////////////////////////////// // threads
  * `createWithRoomAndUser` **(Generic / Templated Code)** (Impact: 13.7)
    * *Intent:* // INSERT
  * `findUsersInRoles` **(Generic / Templated Code)** (Impact: 12.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 204
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 213`, Calls & Signatures With Arguments `args: 151`, Function Declarations `func_start: 147`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 17`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 143`, Async & Concurrency `concurrency: 154`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.535
  * `Betweenness (structural):` 3.6e-05 | `Closeness (structural):` 0.023705
  * `Imports (Out-Degree: 6):` index, BaseRaw, core-typings, model-typings, string-helpers, lodash, mem, mongodb
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `packages/apps-engine/src/server/AppManager.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.081)
- **Top Global Matches:** file_cluster_15: 8.081, file_cluster_16: 8.274, file_cluster_11: 8.536
- **Magnitude:** 1006.88 | **LOC:** 1241 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **38** in-repo importer(s); it depends on **24**; blast radius 2.691; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (98.3%), Complexity Load (formerly Cognitive Load) (74.5%), Connectivity (formerly Api Exposure) (56.1%)
- **Documentation Coverage:** 54.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get` **(Callbacks & Closures)** (Impact: 26.6)
    * *Intent:* /** Gets the Apps which match the filter passed in. */
  * `update` **(Many-Argument Workhorses)** (Impact: 22.3)
  * `changeStatus` **(Compute Cores)** (Impact: 19.3)
  * `updateAppsMarketplaceInfo` **(Defensive Guards)** (Impact: 17.6)
  * `constructor` **(I/O & Config Routines)** (Impact: 16.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 60 instances
* *Amplified Cascading Flux:* 35 instances
* *Async & Concurrency (weighted view):* 492
* *State Mutation (weighted view):* 150
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 111`, Structural Keywords (return/def/void/export) `structural_boundaries: 298`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 80`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 48`, Async & Concurrency `concurrency: 192`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 22`, Immutability (const/readonly/final) `immutability_locks: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.691
  * `Betweenness (structural):` 0.004972 | `Closeness (structural):` 0.032074
  * `Imports (Out-Degree: 35):` AppStatus, metadata, IPermission, users, IGetAppsFilter, ProxiedApp, bridges, IInternalPersistenceBridge...
  * `Imported By (In-Degree: 38):` (Excluded from Brief to save tokens)

### `packages/models/src/models/Rooms.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.688)
- **Top Global Matches:** file_cluster_0: 6.688, file_cluster_15: 10.34, file_cluster_11: 11.018
- **Magnitude:** 1001.56 | **LOC:** 2368 | **CtrlFlow:** 4.9% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **8**; blast radius 0.514; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (98.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (74.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (57.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `findChildrenOfTeam` **(Many-Argument Workhorses)** (Impact: 46.3)
  * `findByNameOrFnameContainingAndTypes` **(Many-Argument Workhorses)** (Impact: 26.6)
  * `getChannelsWithNumberOfMessagesBetweenDateQuery` **(I/O & Config Routines)** (Impact: 21.7)
  * `findAllByTypesAndDiscussionAndTeam` **(Generic / Templated Code)** (Impact: 13.4)
  * `findPaginatedByNameOrFNameAndRoomIdsIncludingTeamRooms` **(Many-Argument Workhorses)** (Impact: 11.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 19 instances
* *Async & Concurrency (weighted view):* 165
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 224`, Calls & Signatures With Arguments `args: 162`, Function Declarations `func_start: 159`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 20`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 155`, Async & Concurrency `concurrency: 140`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.514
  * `Betweenness (structural):` 7.6e-05 | `Closeness (structural):` 0.023846
  * `Imports (Out-Degree: 7):` index, readSecondaryPreferred, updater, BaseRaw, core-typings, model-typings, string-helpers, mongodb
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `packages/models/src/models/Messages.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.789)
- **Top Global Matches:** file_cluster_0: 5.789, file_cluster_15: 8.545, file_cluster_12: 9.44
- **Magnitude:** 912.5 | **LOC:** 1876 | **CtrlFlow:** 7.8% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **7**; blast radius 0.33; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (69.3%), Guard Balance (formerly Safety Score) (52.3%)
- **Documentation Coverage:** 99.0338% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `removeByIdPinnedTimestampLimitAndUsers` **(Many-Argument Workhorses)** (Impact: 21.1)
  * `findVisibleByRoomIdBetweenTimestampsNotContainingTypes` **(Many-Argument Workhorses)** (Impact: 18.8)
  * `findVisibleByRoomIdNotContainingTypesAndUsers` **(Many-Argument Workhorses)** (Impact: 18.7)
  * `findVisibleByRoomIdBeforeTimestampNotContainingTypes` **(Many-Argument Workhorses)** (Impact: 17.6)
  * `countVisibleByRoomIdBetweenTimestampsNotContainingTypes` **(Many-Argument Workhorses)** (Impact: 17.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 29 instances
* *Async & Concurrency (weighted view):* 148
* *State Mutation (weighted view):* 89
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 154`, Calls & Signatures With Arguments `args: 109`, Function Declarations `func_start: 105`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 31`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 102`, Async & Concurrency `concurrency: 103`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.33
  * `Betweenness (structural):` 0.003611 | `Closeness (structural):` 0.023519
  * `Imports (Out-Degree: 5):` readSecondaryPreferred, BaseRaw, core-typings, model-typings, rest-typings, string-helpers, mongodb
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `packages/media-signaling/src/lib/Call.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.095)
- **Top Global Matches:** file_cluster_16: 7.095, file_cluster_15: 8.195, file_cluster_4: 8.363
- **Magnitude:** 904.2 | **LOC:** 1381 | **CtrlFlow:** 29.1% | **Authorship Centralization:** 72.7%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 0.608; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.1%), Concurrency Surface (formerly Concurrency) (97.7%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (61.0%)
- **Documentation Coverage:** 89.8551% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `initializeRemoteCall` **(Many-Argument Workhorses)** (Impact: 49.1)
    * *Intent:* /** initialize a call with the data received from the server on a 'new' signal; this gets executed o...
  * `processSignal` **(Defensive Guards)** (Impact: 26.1)
  * `addStateTimeout` **(Stateful Encapsulated Methods)** (Impact: 21.6)
  * `setContractState` **(Defensive Guards)** (Impact: 21.4)
  * `onWebRTCConnectionStateChange` **(Stateful Encapsulated Methods)** (Impact: 20.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 46 instances
* *Async & Concurrency (weighted view):* 78
* *State Mutation (weighted view):* 169
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 244`, Structural Keywords (return/def/void/export) `structural_boundaries: 236`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 86`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 77`
* *Architecture:* Public / Exported Surface `api: 57`, Async & Concurrency `concurrency: 38`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 71`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.608
  * `Betweenness (structural):` 0.000354 | `Closeness (structural):` 0.021909
  * `Imports (Out-Degree: 11):` definition, call, client, logger, media, services, server, NegotiationManager...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `ee/packages/federation-matrix/src/FederationMatrix.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.034)
- **Top Global Matches:** file_cluster_4: 7.034, file_cluster_6: 10.052, file_cluster_9: 12.386
- **Magnitude:** 773.14 | **LOC:** 1026 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 56.2%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 0.236; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (88.9%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (78.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleThreadedMessage` **(Defensive Guards)** (Impact: 39.6)
  * `removeReaction` **(Many-Argument Workhorses)** (Impact: 31.7)
  * `created` **(I/O & Config Routines)** (Impact: 28.1)
  * `getQuoteMessage` **(Stateful Encapsulated Methods)** (Impact: 26.5)
  * `notifyRoomRead` **(Defensive Guards)** (Impact: 24.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 23 instances
* *Amplified Cascading Flux:* 10 instances
* *Async & Concurrency (weighted view):* 271
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 140`, Structural Keywords (return/def/void/export) `structural_boundaries: 212`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 16`, TODO / Stub Markers `planned_debt: 7`
* *Architecture:* Public / Exported Surface `api: 24`, Async & Concurrency `concurrency: 156`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 66`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.236
  * `Betweenness (structural):` 8.7e-05 | `Closeness (structural):` 0.001541
  * `Imports (Out-Degree: 18):` createOrUpdateFederatedUser, extractDomainFromMatrixUserId, message.parsers, validateFederatedUsername, MatrixMediaService, core-services, core-typings, federation-sdk...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `ee/packages/federation-matrix/tests/end-to-end/ban.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.368)
- **Top Global Matches:** file_cluster_12: 7.368, file_cluster_7: 7.889, file_cluster_10: 8.073
- **Magnitude:** 771.53 | **LOC:** 315 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.147; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (48.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (15.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 37 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 252
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 21`
* *Architecture:* Async & Concurrency `concurrency: 67`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 53`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` rooms.ts, api-data, rooms.helper, users.helper, constants, retry, config, synapse-client...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/omni-core/src/visitor/create.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.394)
- **Top Global Matches:** file_cluster_0: 8.394, file_cluster_12: 8.639, file_cluster_2: 9.103
- **Magnitude:** 749.69 | **LOC:** 117 | **CtrlFlow:** 44.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 0.277; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.8%), Guard Balance (formerly Safety Score) (63.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 13 instances
* *Async & Concurrency (weighted view):* 35
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.277
  * `Betweenness (structural):` 0.000105 | `Closeness (structural):` 0.001132
  * `Imports (Out-Degree: 11):` core-typings, logger, models, patch-injection, tools
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/model-typings/src/models/IRoomsModel.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.704)
- **Top Global Matches:** file_cluster_0: 8.704, file_cluster_5: 10.542, file_cluster_12: 12.983
- **Magnitude:** 727.96 | **LOC:** 350 | **CtrlFlow:** 30.7% | **Authorship Centralization:** 37.5%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 0.268; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (94.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `findChildrenOfTeam` **(Generic / Templated Code)** (Impact: 11.0)
  * `findAllByTypesAndDiscussionAndTeam` **(Generic / Templated Code)** (Impact: 10.8)
  * `findByNameOrFnameContainingAndTypes` **(Generic / Templated Code)** (Impact: 10.1)
  * `findByNameOrFNameAndTypesNotInIds` **(Generic / Templated Code)** (Impact: 7.7)
  * `findOneByNameAndType` **(Generic / Templated Code)** (Impact: 7.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 90`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 156`, Function Declarations `func_start: 156`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 156`, Async & Concurrency `concurrency: 113`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.268
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.023998
  * `Imports (Out-Degree: 3):` updater, IBaseModel, core-typings, mongodb
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/apps-engine/src/server/managers/AppListenerManager.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.394)
- **Top Global Matches:** file_cluster_16: 7.394, file_cluster_10: 9.195, file_cluster_15: 9.464
- **Magnitude:** 724.06 | **LOC:** 1284 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **20**; blast radius 0.319; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (95.8%), Guard Balance (formerly Safety Score) (49.1%), Mutation Surface (formerly State Flux) (45.2%)
- **Documentation Coverage:** 98.5294% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `executeListener` **(Type Conversions)** (Impact: 98.2)
    * *Intent:* /* eslint-disable-next-line complexity */
  * `executeUIKitInteraction` **(Defensive Guards)** (Impact: 25.0)
  * `executePostMessageSent` **(Stateful Encapsulated Methods)** (Impact: 17.7)
  * `executePreMessageSentPrevent` **(Stateful Encapsulated Methods)** (Impact: 9.9)
    * *Intent:* // Messages
  * `executePreMessageDeletePrevent` **(Stateful Encapsulated Methods)** (Impact: 9.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 17 instances
* *Async & Concurrency (weighted view):* 225
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 178`, Structural Keywords (return/def/void/export) `structural_boundaries: 314`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 23`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 165`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.319
  * `Betweenness (structural):` 0.00013 | `Closeness (structural):` 0.023014
  * `Imports (Out-Degree: 7):` email, exceptions, externalComponent, livechat, ILivechatEventContext, messages, metadata, rooms...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `HISTORY.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 710.54 | **LOC:** 35527 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/model-typings/src/models/ISubscriptionsModel.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.737)
- **Top Global Matches:** file_cluster_0: 8.737, file_cluster_5: 9.614, file_cluster_12: 12.174
- **Magnitude:** 673.04 | **LOC:** 348 | **CtrlFlow:** 26.4% | **Authorship Centralization:** 20.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 0.209; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Connectivity (formerly Api Exposure) (96.5%), Complexity Load (formerly Cognitive Load) (91.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `findConnectedUsersExcept` **(Many-Argument Workhorses)** (Impact: 19.5)
  * `setAsReadByRoomIdAndUserId` **(Generic / Templated Code)** (Impact: 10.1)
  * `findByRoomIdAndNotAlertOrOpenExcludingUserIds` **(Generic / Templated Code)** (Impact: 7.4)
  * `incGroupMentionsAndUnreadForRoomIdExcludingUserId` **(Generic / Templated Code)** (Impact: 7.0)
  * `incUserMentionsAndUnreadForRoomIdAndUserIds` **(Generic / Templated Code)** (Impact: 7.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 73`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 147`, Function Declarations `func_start: 147`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`
* *Architecture:* Public / Exported Surface `api: 142`, Async & Concurrency `concurrency: 101`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.209
  * `Betweenness (structural):` 1.3e-05 | `Closeness (structural):` 0.023799
  * `Imports (Out-Degree: 3):` DocumentWithProjection, IBaseModel, core-typings, mongodb
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ee/packages/federation-matrix/src/helpers/message.parsers.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.283)
- **Top Global Matches:** file_cluster_10: 4.283, file_cluster_2: 5.078, file_cluster_17: 6.39
- **Magnitude:** 663.4 | **LOC:** 1751 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.147; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 135`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 76`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 128`, Imports & Includes `import: 1`
* *Defense:* Test Assertions `test: 137`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` message.parsers
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `packages/random/src/RandomGenerator.ts` (TYPESCRIPT) | Magnitude: 29.52 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 8)
- `packages/apps-engine/src/server/bridges/SchedulerBridge.ts` (TYPESCRIPT) | Magnitude: 54.98 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Async & Concurrency (concurrency: 15), Calls & Signatures With Arguments (args: 11)
- `packages/fuselage-ui-kit/src/surfaces/Surface.tsx` (TYPESCRIPT) | Magnitude: 2.78 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Tab Indentation (indent_tabs: 3), Variable Declarations (core_var_decl: 3), UI Components (ui_framework: 2)
- `packages/core-services/src/types/IOmnichannelAnalyticsService.ts` (TYPESCRIPT) | Magnitude: 18.62 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Public / Exported Surface (api: 10), Branches & Conditionals (branch: 9)
- `packages/gazzodown/src/Markup.spec.tsx` (TYPESCRIPT) | Magnitude: 213.73 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 268), Structural Keywords (return/def/void/export) (structural_boundaries: 94), Test Assertions (test: 56), Variable Declarations (core_var_decl: 30)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `packages/message-parser/tests/phoneNumber.test.ts` (TYPESCRIPT) | Magnitude: 15.5 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Imports & Includes (import: 2), Calls & Signatures With Arguments (args: 1)
- `apps/uikit-playground/src/Components/PrototypeRender/PrototypeRender.tsx` (TYPESCRIPT) | Magnitude: 28.42 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 25), UI Components (ui_framework: 18), Variable Declarations (core_var_decl: 15)
- `packages/gazzodown/src/mentions/ChannelMentionElement.tsx` (TYPESCRIPT) | Magnitude: 15.82 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Tab Indentation (indent_tabs: 14), Branches & Conditionals (branch: 8), UI Components (ui_framework: 7)
- `packages/fuselage-ui-kit/src/blocks/ContextBlock.tsx` (TYPESCRIPT) | Magnitude: 3.92 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Tab Indentation (indent_tabs: 16), UI Components (ui_framework: 6), Imports & Includes (import: 6)
- `packages/media-signaling/src/lib/media/MediaStreamManager.ts` (TYPESCRIPT) | Magnitude: 80.76 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 91), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Calls & Signatures With Arguments (args: 22), Public / Exported Surface (api: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `packages/core-services/src/lib/ServiceStarter.ts` (TYPESCRIPT) | Magnitude: 120.2 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Async & Concurrency (concurrency: 20), Branches & Conditionals (branch: 10)
- `packages/apps-engine/src/server/accessors/LivechatMessageBuilder.ts` (TYPESCRIPT) | Magnitude: 130.14 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 136), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Public / Exported Surface (api: 33), Calls & Signatures With Arguments (args: 31)
- `packages/apps-engine/tests/server/managers/AppListenerManager.test.ts` (TYPESCRIPT) | Magnitude: 5.62 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Calls & Signatures With Arguments (args: 8), Imports & Includes (import: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `packages/core-typings/src/IOembed.ts` (TYPESCRIPT) | Magnitude: 8.12 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Public / Exported Surface (api: 6), Variable Declarations (core_var_decl: 6)
- `ee/packages/federation-matrix/tests/end-to-end/messaging.spec.ts` (TYPESCRIPT) | Magnitude: 46542.72 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1005), Branches & Conditionals (branch: 405), Defensive Checks (assert/try/guards) (safety: 402), Structural Keywords (return/def/void/export) (structural_boundaries: 347)
- `ee/packages/omni-core-ee/src/outbound-communication/validators/canSendMessage.spec.ts` (TYPESCRIPT) | Magnitude: 34.6 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 127), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Test Assertions (test: 44), Async & Concurrency (concurrency: 30)
- `ee/packages/omnichannel-services/src/OmnichannelTranscript.spec.ts` (TYPESCRIPT) | Magnitude: 142.81 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 137), Test Assertions (test: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Calls & Signatures With Arguments (args: 14)
- `packages/apps-engine/src/server/managers/AppVideoConfProvider.ts` (TYPESCRIPT) | Magnitude: 73.3 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Async & Concurrency (concurrency: 24), Public / Exported Surface (api: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `packages/apps-engine/tests/test-data/bridges/environmentalVariableBridge.ts` (TYPESCRIPT) | Magnitude: 12.94 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Public / Exported Surface (api: 4), Calls & Signatures With Arguments (args: 3)
- `packages/apps-engine/src/server/bridges/IInternalFederationBridge.ts` (TYPESCRIPT) | Magnitude: 7.28 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Public / Exported Surface (api: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)
- `packages/apps-engine/src/server/bridges/AppBridges.ts` (TYPESCRIPT) | Magnitude: 62.48 | Delta: **0.195** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 60), Tab Indentation (indent_tabs: 53), Public / Exported Surface (api: 30), Calls & Signatures With Arguments (args: 28)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `packages/agenda/src/lib/noCallback.ts` (TYPESCRIPT) | Magnitude: 4.8 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Tab Indentation (indent_tabs: 3), Branches & Conditionals (branch: 1), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `packages/apps-engine/src/server/accessors/LivechatUpdater.ts` (TYPESCRIPT) | Magnitude: 18.94 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Calls & Signatures With Arguments (args: 5), Public / Exported Surface (api: 5)
- `packages/release-action/src/gitUtils.ts` (TYPESCRIPT) | Magnitude: 67.36 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 22), Async & Concurrency (concurrency: 20), Tab Indentation (indent_tabs: 19), Calls & Signatures With Arguments (args: 9)
- `packages/apps-engine/deno-runtime/handlers/app/handleSetStatus.ts` (TYPESCRIPT) | Magnitude: 12.58 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 7), Branches & Conditionals (branch: 3)
- `ee/packages/pdf-worker/src/strategies/ChatTranscript.ts` (TYPESCRIPT) | Magnitude: 58.42 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 88), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Short-Circuit Boolean Operators (short_circuit: 13), Branches & Conditionals (branch: 9)
- `packages/apps-engine/src/server/bridges/ListenerBridge.ts` (TYPESCRIPT) | Magnitude: 16.68 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Tab Indentation (indent_tabs: 8), Async & Concurrency (concurrency: 6), Calls & Signatures With Arguments (args: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `packages/apps-engine/src/server/bridges/AppDetailChangesBridge.ts` (TYPESCRIPT) | Magnitude: 5.86 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Tab Indentation (indent_tabs: 4), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)
- `packages/apps-engine/src/server/managers/AppVideoConfProviderManager.ts` (TYPESCRIPT) | Magnitude: 139.04 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 157), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Branches & Conditionals (branch: 26), Calls & Signatures With Arguments (args: 17)
- `packages/apps-engine/src/server/accessors/EmailCreator.ts` (TYPESCRIPT) | Magnitude: 8.74 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Tab Indentation (indent_tabs: 7), Public / Exported Surface (api: 3), Imports & Includes (import: 3)
- `packages/apps-engine/src/server/accessors/SlashCommandsExtend.ts` (TYPESCRIPT) | Magnitude: 9.74 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Tab Indentation (indent_tabs: 7), Public / Exported Surface (api: 3), Async & Concurrency (concurrency: 3)
- `packages/apps-engine/src/server/accessors/ApiExtend.ts` (TYPESCRIPT) | Magnitude: 8.74 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Tab Indentation (indent_tabs: 7), Public / Exported Surface (api: 3), Imports & Includes (import: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/ui-voip/src/views/MediaCallWidget/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Branches & Conditionals (branch: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `packages/core-typings/src/ldap/index.ts` (TYPESCRIPT) | Magnitude: 19.12 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 6), Imports & Includes (import: 6)
- `packages/media-signaling/src/definition/signals/server/index.ts` (TYPESCRIPT) | Magnitude: 19.12 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 6), Imports & Includes (import: 6)
- `packages/fuselage-ui-kit/src/stories/payloads/index.ts` (TYPESCRIPT) | Magnitude: 25.2 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Public / Exported Surface (api: 10), Imports & Includes (import: 10)
- `apps/uikit-playground/src/Components/FlowContainer/UIKitWrapper/UIKitWrapper.scss` (CSS) | Magnitude: 0.68 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Immutability (const/readonly/final) (immutability_locks: 5), Space Indentation (indent_spaces: 5), Class / Struct Declarations (class_start: 1), UI Components (ui_framework: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `packages/core-typings/src/omnichannel/index.ts` (TYPESCRIPT) | Magnitude: 19.12 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Public / Exported Surface (api: 6), Imports & Includes (import: 6)
- `packages/media-signaling/src/definition/index.ts` (TYPESCRIPT) | Magnitude: 19.12 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Public / Exported Surface (api: 6), Imports & Includes (import: 6)
- `packages/ui-client/src/methods.d.ts` (TYPESCRIPT) | Magnitude: 0.51 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Branches & Conditionals (branch: 4), Calls & Signatures With Arguments (args: 3)
- `packages/apps/src/index.ts` (TYPESCRIPT) | Magnitude: 18.12 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 6), Public / Exported Surface (api: 5)
- `packages/omni-core/src/isDepartmentCreationAvailable.ts` (TYPESCRIPT) | Magnitude: 16.6 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Async & Concurrency (concurrency: 3), Imports & Includes (import: 2), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `packages/ui-contexts/src/AvatarUrlContext.ts` (TYPESCRIPT) | Magnitude: 4.48 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Branches & Conditionals (branch: 3), Calls & Signatures With Arguments (args: 3)
- `packages/core-typings/src/ldap/ILDAPLoginRequest.ts` (TYPESCRIPT) | Magnitude: 14.12 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 4), Branches & Conditionals (branch: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Class / Struct Declarations (class_start: 1)
- `packages/release-changelog/src/getGitHubInfo.ts` (TYPESCRIPT) | Magnitude: 50.86 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 140), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Branches & Conditionals (branch: 14), Calls & Signatures With Arguments (args: 11)
- `packages/core-typings/src/import/IImportMessage.ts` (TYPESCRIPT) | Magnitude: 18.88 | Delta: **0.103** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 36), Branches & Conditionals (branch: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Class / Struct Declarations (class_start: 4)
- `packages/ui-client/src/components/Contextualbar/ContextualbarResizable.tsx` (TYPESCRIPT) | Magnitude: 6.12 | Delta: **0.142** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 10), camelCase Names (design_camel_case: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `ee/packages/abac/src/index.ts` (TYPESCRIPT) | Magnitude: 524.7 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 472), Structural Keywords (return/def/void/export) (structural_boundaries: 158), Branches & Conditionals (branch: 111), Async & Concurrency (concurrency: 91)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `packages/apps-engine/deno-runtime/lib/accessors/tests/ModifyUpdater.test.ts` (TYPESCRIPT) | Magnitude: 55.8 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 171), Structural Keywords (return/def/void/export) (structural_boundaries: 65), Calls & Signatures With Arguments (args: 42), Closures & Lambdas (closures: 39)
- `ee/apps/omnichannel-transcript/src/i18n.ts` (TYPESCRIPT) | Magnitude: 16.44 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 5), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `packages/apps-engine/src/server/managers/AppLicenseManager.ts` (TYPESCRIPT) | Magnitude: 62.68 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Branches & Conditionals (branch: 15), Imports & Includes (import: 8)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `ee/packages/federation-matrix/src/FederationMatrix.ts` -> Churn: **78.18%** | Cog Load: 88.942% | Debt: 11.0874%
- `ee/packages/federation-matrix/tests/end-to-end/dms.spec.ts` -> Churn: **72.77%** | Cog Load: 100.0% | Debt: 0.0%
- `ee/packages/federation-matrix/src/events/member.ts` -> Churn: **63.41%** | Cog Load: 74.7451% | Debt: 14.6746%
- `packages/media-signaling/src/lib/Call.ts` -> Churn: **61.03%** | Cog Load: 54.1239% | Debt: 0.0%
- `packages/core-services/src/types/IRoomService.ts` -> Churn: **60.29%** | Cog Load: 98.8881% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `packages/apps-engine/src/server/AppManager.ts` -> **Douglas Gubert** (100.0% isolated ownership) | Magnitude: 1006.88
- `ee/packages/federation-matrix/tests/end-to-end/ban.spec.ts` -> **Guilherme Gazzo** (100.0% isolated ownership) | Magnitude: 771.53
- `packages/omni-core/src/visitor/create.ts` -> **Kevin Aleman** (100.0% isolated ownership) | Magnitude: 749.69
- `packages/apps-engine/src/server/managers/AppListenerManager.ts` -> **Douglas Gubert** (100.0% isolated ownership) | Magnitude: 724.06
- `packages/agenda/src/Agenda.ts` -> **Kevin Aleman** (100.0% isolated ownership) | Magnitude: 663.36

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packages/apps-engine/src/server/AppManager.ts` -> **Severity: 0.489** (Bridge: 0.005 * Flux: 98.3398%)
- `packages/models/src/models/BaseRaw.ts` -> **Severity: 0.162** (Bridge: 0.0025 * Flux: 63.8387%)
- `packages/core-services/src/lib/Api.ts` -> **Severity: 0.16** (Bridge: 0.0016 * Flux: 97.5913%)
- `packages/models/src/models/Messages.ts` -> **Severity: 0.158** (Bridge: 0.0036 * Flux: 43.8539%)
- `packages/apps-engine/src/server/managers/AppAccessorManager.ts` -> **Severity: 0.155** (Bridge: 0.0016 * Flux: 98.4303%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/core-typings/src/utils.ts` -> **Severity: 9.42** (Embedded: 0.1177 * Error Risk: 80.0%)
- `packages/core-typings/src/IIntegrationHistory.ts` -> **Severity: 8.538** (Embedded: 0.1067 * Error Risk: 80.0%)
- `packages/core-typings/src/IMethodConnection.ts` -> **Severity: 6.404** (Embedded: 0.1067 * Error Risk: 60.0%)
- `packages/core-typings/src/IUser.ts` -> **Severity: 6.267** (Embedded: 0.1197 * Error Risk: 52.3574%)
- `packages/core-typings/src/IServerEvent.ts` -> **Severity: 5.862** (Embedded: 0.1068 * Error Risk: 54.8709%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `packages/rest-typings/src/v1/Ajv.ts` -> **Severity: 2197.2** (Blast Radius: 21.972 * Doc Risk: 100.0%)
- `packages/model-typings/src/models/IBaseModel.ts` -> **Severity: 739.0** (Blast Radius: 7.39 * Doc Risk: 100.0%)
- `packages/core-typings/src/IUser.ts` -> **Severity: 622.2** (Blast Radius: 6.222 * Doc Risk: 100.0%)
- `apps/uikit-playground/src/Context/reducer.ts` -> **Severity: 577.0** (Blast Radius: 5.77 * Doc Risk: 100.0%)
- `packages/models/src/models/BaseRaw.ts` -> **Severity: 379.991** (Blast Radius: 4.015 * Doc Risk: 94.6429%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 373 literal sites + 2 sites through wrappers = 375
- **`panics_and_aborts`:** 1005 literal sites + 2 sites through wrappers = 1007

- `error` (function, debug_prints, primitive): 1 call sites in 1 files -- `packages/ui-voip/src/providers/MediaCallLogger.ts`
- `queryCapabilities` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `packages/mock-providers/src/MockedAppRootBuilder.tsx`
- `queryPreferences` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `packages/mock-providers/src/MockedAppRootBuilder.tsx`
- `warn` (function, debug_prints, primitive): 1 call sites in 1 files -- `packages/ui-voip/src/providers/MediaCallLogger.ts`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 20086 call pairs -- scoped 35.9%, unique 0.0%, ambiguous 14.7%, external 49.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 19840 | 36.2% | 0.0% | 14.7% | 49.1% |
| javascript | 217 | 4.6% | 0.0% | 19.8% | 75.6% |
| shell | 29 | 34.5% | 0.0% | 0.0% | 65.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1633 source files by call graph, 0 headers by include count, 1257 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/mock-providers/src/index.ts` | 38 | 2 | 0 |
| `packages/mock-providers/src/MockedAppRootBuilder.tsx` | 33 (+35 possible) | 2 | 1 |
| `packages/ui-contexts/src/hooks/useSetting.ts` | 29 | 28 | 27 |
| `packages/apps-engine/src/server/errors/PermissionDeniedError.ts` | 26 | 38 | 6 |
| `packages/apps-engine/src/server/managers/AppPermissionManager.ts` | 23 (+3 possible) | 35 | 41 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| react | 564 | 564 | 0 |
| @rocket.chat/core-typings | 385 | 385 | 0 |
| @rocket.chat/fuselage | 321 | 322 | 0 |
| mongodb | 190 | 190 | 0 |
| @rocket.chat/ui-kit | 108 | 108 | 0 |
| @rocket.chat/ui-contexts | 96 | 96 | 0 |
| @rocket.chat/model-typings | 87 | 87 | 0 |
| react-i18next | 80 | 80 | 0 |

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
