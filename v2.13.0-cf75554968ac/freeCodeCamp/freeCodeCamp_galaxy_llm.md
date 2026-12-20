# ARCHITECTURAL_BRIEF: freeCodeCamp
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/freeCodeCamp/freeCodeCamp.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1387 analyzed artifact(s), 135584 LOC.
- **Load-bearing artifact:** `client/src/redux/prop-types.ts` -- 92 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `api/src/schemas.ts` -- pulls in 47 dependencies, the widest assembly point in the scan.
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
| Total Artifacts | 18529 |
| Analyzed Artifacts (Scanned) | 1387 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 17142 |
| Total LOC | 135584 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 7.5% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7105 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0862 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.1839 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 223 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 909 | 90292 | 65.5% |
| JAVASCRIPT | 157 | 23687 | 11.3% |
| MARKDOWN | 100 | 0 | 7.2% |
| CSS | 86 | 7655 | 6.2% |
| JSON | 69 | 10210 | 5.0% |
| YAML | 32 | 2571 | 2.3% |
| PLAINTEXT | 18 | 1 | 1.3% |
| XML | 10 | 1006 | 0.7% |
| DOCKERFILE | 2 | 98 | 0.1% |
| SHELL | 2 | 13 | 0.1% |
| HTML | 1 | 18 | 0.1% |
| HCL | 1 | 33 | 0.1% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 1386 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 29%, Data / Markup / Trivial 23%, Callbacks & Closures Files 14%, Generic / Templated Code Files 9%, Large Core Modules 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1259 | 90.8% |
| Unknown | 1 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 117 | 8.4% |
| Static: Minified & Vendor Opaque Mass | 10 | 0.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 17142*

**Composition by Extension & Reason:**
- `.md`: 15846x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 1083x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 11x Excluded (Static Asset Blob without Intent: 1531 LOC), 5x Excluded (Massive Static Asset Blob: 10022 LOC)
- `.yml`: 32x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 30 exceeds 500 chars), 1x Excluded (Saturation: Line 62 exceeds 500 chars)
- `.woff`: 23x Excluded (Explicitly Denied Extension: '.woff')
- `.js`: 21x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.snap`: 17x Unsupported Format (.snap), 1x Excluded (Saturation: Line 6 exceeds 500 chars), 1x Excluded (Saturation: Line 59 exceeds 500 chars)
- `no_extension`: 18x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.ts`: 14x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable), 1x Packed Payload Guard (Impossible Density: 3.45 hits/line)
- `.mjs`: 14x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 14x Excluded (Explicitly Denied Extension: '.png')
- `.tsx`: 2x Excluded (Saturation: Line 18 exceeds 500 chars), 2x Excluded (Saturation: Line 17 exceeds 500 chars), 1x Excluded (Saturation: Line 21 exceeds 500 chars)
- `.woff2`: 5x Excluded (Explicitly Denied Extension: '.woff2')
- `.prisma`: 3x Excluded (Unsupported Extension: '.prisma')
- `.css`: 1x Excluded (Saturation: Line 74 exceeds 500 chars), 1x Excluded (Saturation: Line 28 exceeds 500 chars)
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Massive Static Asset Blob: 31800 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 10.4 | 5.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 81.9 | 23.4 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 3.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.4 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 13.8 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 23.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 18.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 97.5 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.8 | 0.5 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 69.5 | 6.1 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 50.8 | 66.7 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 258 | 108 | 0 | `client/src/templates/Introduction/components/block.test.tsx` |
| cleanup | 115 | 57 | 0 | `client/src/templates/Challenges/classic/show.tsx` |
| guards | 1489 | 295 | 3 | `api/src/routes/protected/settings.ts` |
| danger | 704 | 199 | 1 | `api/__mocks__/exam-environment-exam.ts` |
| concurrency | 6587 | 378 | 13 | `api/src/routes/protected/challenge.test.ts` |
| connectivity | 2030 | 748 | 3 | `client/src/components/layouts/variables.css` |
| io | 237 | 65 | 0 | `docker/devcontainer/Dockerfile` |
| crypto | 16 | 16 | 0 | `tools/client-plugins/gatsby-source-challenges/create-challenge-nodes.js` |
| ipc | 52 | 10 | 0 | `packages/challenge-builder/src/worker-executor.test.js` |
| time | 210 | 57 | 0 | `api/src/exam-environment/routes/exam-environment.test.ts` |
| serialization | 104 | 46 | 0 | `api/src/exam-environment/routes/exam-environment.ts` |
| regex | 438 | 142 | 1 | `client/src/components/formHelpers/form-ip-utils.ts` |
| events | 455 | 108 | 0 | `api/src/exam-environment/routes/exam-environment.ts` |
| tests | 6939 | 298 | 14 | `api/src/routes/protected/challenge.test.ts` |
| docs | 496 | 167 | 1 | `api/src/exam-environment/routes/exam-environment.test.ts` |
| debt | 615 | 201 | 1 | `.github/workflows/deploy-client.yml` |
| mutation | 17385 | 1000 | 35 | `client/src/assets/icons/top-contributor-badge-emblem.tsx` |
| dead_code | 124 | 60 | 0 | `client/src/templates/Introduction/super-block-intro.test.tsx` |
| credential | 23 | 14 | 0 | `api/src/routes/protected/settings.test.ts` |
| threat | 9 | 3 | 0 | `api/src/routes/protected/challenge.test.ts` |
| ml_ai | 67 | 31 | 0 | `api/src/exam-environment/routes/exam-environment.ts` |
| ui | 5083 | 361 | 11 | `client/src/components/Footer/index.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `docker/devcontainer/Dockerfile` (Hits: 30)
- `docker/api/Dockerfile` (Hits: 20)
- `client/src/components/layouts/fonts.css` (Hits: 16)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **prop-types.ts** (`client/src/redux/prop-types.ts`) — 92 inbound connections
2. **index.ts** (`client/src/components/helpers/index.ts`) — 66 inbound connections
3. **selectors.js** (`client/src/redux/selectors.js`) — 58 inbound connections
4. **env.ts** (`api/src/utils/env.ts`) — 48 inbound connections
5. **actions.js** (`client/src/templates/Challenges/redux/actions.js`) — 47 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **schemas.ts** (`api/src/schemas.ts`) — 47 outbound dependencies
2. **show.tsx** (`client/src/templates/Challenges/classic/show.tsx`) — 46 outbound dependencies
3. **default.tsx** (`client/src/components/layouts/default.tsx`) — 39 outbound dependencies
4. **show.tsx** (`client/src/templates/Challenges/codeally/show.tsx`) — 36 outbound dependencies
5. **show.tsx** (`client/src/templates/Challenges/generic/show.tsx`) — 35 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `Editor` **(Many-Argument Workhorses)** (@ `client/src/templates/Challenges/classic/editor.tsx`) -> Impact: **281.7** | LOC: 1166
- `challengeRoutes` **(Many-Argument Workhorses)** (@ `api/src/routes/protected/challenge.ts`) -> Impact: **203.5** | LOC: 830
  * *Intent:* /** * Plugin for the challenge submission endpoints. * * @param fastify The Fastify instance. * @param _options Options passed to the plugin via `fast...
- `settingRoutes` **(Many-Argument Workhorses)** (@ `api/src/routes/protected/settings.ts`) -> Impact: **122.2** | LOC: 645
  * *Intent:* /** * Plugin for all endpoints related to user settings. * * @param fastify The Fastify instance. * @param _options Fastify options I guess? * @param ...
- `DesktopLayout` **(Compute Cores)** (@ `client/src/templates/Challenges/classic/desktop-layout.tsx`) -> Impact: **112.8** | LOC: 304
- `userRoutes` **(Many-Argument Workhorses)** (@ `api/src/routes/protected/user.ts`) -> Impact: **103.2** | LOC: 505
  * *Intent:* /** * Wrapper for endpoints related to user account management, * such as account deletion. * * @param fastify The Fastify instance. * @param _options...
- `ExperienceSettings` **(Compute Cores)** (@ `client/src/components/profile/components/experience.tsx`) -> Impact: **93.9** | LOC: 379
- `Scene` **(Compute Cores)** (@ `client/src/templates/Challenges/components/scene/scene.tsx`) -> Impact: **80.0** | LOC: 413
- `PortfolioSettings` **(Compute Cores)** (@ `client/src/components/profile/components/portfolio.tsx`) -> Impact: **75.3** | LOC: 319
- `createLanguageBlock` **(Many-Argument Workhorses)** (@ `tools/challenge-helper-scripts/create-language-block.ts`) -> Impact: **68.5** | LOC: 73
- `editorDidMount` **(Many-Argument Workhorses)** (@ `client/src/templates/Challenges/classic/editor.tsx`) -> Impact: **67.6** | LOC: 244

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `e2e` | 122 | 15389.47 | 29.81% | 0.87% |
| `api/src/routes/protected` | 11 | 7281.7 | 15.04% | 8.05% |
| `__monolith__` | 10 | 5094.12 | 0.0% | 0.0% |
| `client/src/templates/Challenges/components` | 65 | 2272.88 | 10.29% | 0.52% |
| `api/src/routes/public` | 21 | 1673.43 | 4.14% | 2.48% |
| `client/src/templates/Challenges/classic` | 17 | 1637.84 | 15.89% | 4.64% |
| `api/src/plugins` | 28 | 1609.18 | 7.75% | 4.43% |
| `api/src/exam-environment/routes` | 2 | 1420.86 | 6.8% | 5.34% |
| `api/src/exam-environment/utils` | 3 | 1286.2 | 6.35% | 3.61% |
| `client/src/components/profile/components` | 30 | 1253.84 | 6.05% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/workflows/node.js-tests.yml` -> **99.9999%** Exposure
- `api/src/utils/create-user.ts` -> **99.956%** Exposure
- `api/src/utils/error-formatting.ts` -> **99.9498%** Exposure
- `client/gatsby-browser.tsx` -> **99.593%** Exposure
- `api/src/utils/exam-schemas.ts` -> **98.1564%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `packages/challenge-builder/src/worker-executor.js` -> **100.0%** Exposure
- `tools/challenge-parser/parser/plugins/utils/before-heading.js` -> **100.0%** Exposure
- `tools/challenge-parser/parser/plugins/utils/find-all.js` -> **100.0%** Exposure
- `tools/challenge-parser/parser/plugins/utils/get-file-visitor.js` -> **100.0%** Exposure
- `tools/scripts/seed-exams/add-nano-ids.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `client/src/templates/Introduction/super-block-intro.test.tsx` -> **12** Orphaned Functions | **4** Duplicates
- `.github/workflows/node.js-tests.yml` -> **0** Orphaned Functions | **11** Duplicates
- `client/src/components/Intro/intro.test.tsx` -> **2** Orphaned Functions | **4** Duplicates
- `api/src/routes/protected/challenge.ts` -> **0** Orphaned Functions | **5** Duplicates
- `api/src/utils/exam-schemas.ts` -> **5** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `17` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `2529` packages imported that bypass the dependency whitelist.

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `api/src/routes/protected/settings.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.861)
- **Top Global Matches:** file_cluster_10: 4.861, file_cluster_2: 6.792, file_cluster_13: 7.45
- **Magnitude:** 4720.59 | **LOC:** 1598 | **CtrlFlow:** 2.6% | **Authorship Centralization:** 25.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.418; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (38.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (23.1%), Complexity Load (formerly Cognitive Load) (22.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Async & Concurrency (weighted view):* 241
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 282`, Calls & Signatures With Arguments `args: 109`, Function Declarations `func_start: 73`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 5`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Async & Concurrency `concurrency: 201`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Documentation Blocks `doc: 3`, Test Assertions `test: 284`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` vitest.utils.js, redirect-with-message.js, create-user.js, env.js, auth-helpers.js, settings.js, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `api/src/exam-environment/routes/exam-environment.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.998)
- **Top Global Matches:** file_cluster_12: 6.998, file_cluster_10: 7.795, file_cluster_7: 7.975
- **Magnitude:** 1090.72 | **LOC:** 1470 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.418; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (48.6%), Mutation Surface (formerly State Flux) (36.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (6.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 70 instances
* *Async & Concurrency (weighted view):* 532
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 214`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 44`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 56`
* *Architecture:* Async & Concurrency `concurrency: 182`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 27`, Test Assertions `test: 170`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` exam-environment-exam.js, vitest.utils.js, env.js, exam-environment-exam-attempt.js, index.js, exam-environment.js, type-provider-typebox, client...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `api/src/exam-environment/utils/exam-environment.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.52)
- **Top Global Matches:** file_cluster_10: 6.52, file_cluster_12: 6.732, file_cluster_7: 8.21
- **Magnitude:** 1000.64 | **LOC:** 544 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.418; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (63.9%), Guard Balance (formerly Safety Score) (46.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (14.3%), Mutation Surface (formerly State Flux) (11.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 2`
* *Architecture:* Async & Concurrency `concurrency: 16`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 59`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` exam-environment-exam.js, vitest.utils.js, index.js, exam-environment.js, type-provider-typebox, client, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `client/src/templates/Challenges/classic/editor.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.627)
- **Top Global Matches:** file_cluster_15: 8.627, file_cluster_4: 8.704, file_cluster_10: 8.991
- **Magnitude:** 814.08 | **LOC:** 1462 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 42.9%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **34**; blast radius 0.571; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (94.9%), Guard Balance (formerly Safety Score) (54.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (48.5%), Complexity Load (formerly Cognitive Load) (42.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Editor` **(Many-Argument Workhorses)** (Impact: 281.7)
  * `editorDidMount` **(Many-Argument Workhorses)** (Impact: 67.6)
  * `editorWillMount` **(Defensive Guards)** (Impact: 18.3)
  * `createDescription` **(Compute Cores)** (Impact: 15.7)
  * `onChange` **(Defensive Guards)** (Impact: 14.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 43 instances
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 157
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 148`, Structural Keywords (return/def/void/export) `structural_boundaries: 179`, Calls & Signatures With Arguments `args: 106`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 71`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.571
  * `Betweenness (structural):` 0.000213 | `Closeness (structural):` 0.005343
  * `Imports (Out-Degree: 19):` env.json, green-pass, helpers, actions, prop-types, selectors, types, curriculum-layout...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `e2e/lower-jaw.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.572)
- **Top Global Matches:** file_cluster_10: 4.572, file_cluster_2: 5.939, file_cluster_13: 6.762
- **Magnitude:** 664.07 | **LOC:** 251 | **CtrlFlow:** 4.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.418; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (100.0%), Guard Balance (formerly Safety Score) (44.8%), Mutation Surface (formerly State Flux) (33.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 22 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 181
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Async & Concurrency `concurrency: 71`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 33`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` editor, logout, test
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `e2e/header.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.53)
- **Top Global Matches:** file_cluster_10: 4.53, file_cluster_2: 6.539, file_cluster_13: 7.152
- **Magnitude:** 637.67 | **LOC:** 305 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 40.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.418; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (76.0%), Guard Balance (formerly Safety Score) (43.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (42.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 86
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 14`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 1`
* *Architecture:* Async & Concurrency `concurrency: 76`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 58`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` links.json, translations.json, i18n, test, child_process
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `e2e/quiz-challenge.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.188)
- **Top Global Matches:** file_cluster_10: 5.188, file_cluster_2: 6.919, file_cluster_13: 7.491
- **Magnitude:** 602.76 | **LOC:** 335 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.418; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (99.4%), Guard Balance (formerly Safety Score) (42.5%), Mutation Surface (formerly State Flux) (36.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 152
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* File & Network I/O `io: 6`, Async & Concurrency `concurrency: 92`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 50`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` url, test, fs, path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `e2e/completion-modal.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.706)
- **Top Global Matches:** file_cluster_10: 4.706, file_cluster_2: 7.029, file_cluster_13: 7.49
- **Magnitude:** 556.34 | **LOC:** 196 | **CtrlFlow:** 4.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.418; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (88.5%), Guard Balance (formerly Safety Score) (42.2%), Mutation Surface (formerly State Flux) (10.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 71
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 14`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 1`
* *Architecture:* Async & Concurrency `concurrency: 61`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 48`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` translations.json, request, url, test, node:child_process
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `api/src/routes/public/email-subscription.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.93)
- **Top Global Matches:** file_cluster_10: 4.93, file_cluster_2: 6.348, file_cluster_12: 7.102
- **Magnitude:** 512.92 | **LOC:** 283 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.418; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.8%), Guard Balance (formerly Safety Score) (43.8%), Complexity Load (formerly Cognitive Load) (8.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Async & Concurrency `concurrency: 28`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 39`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` vitest.utils.js, create-user.js, env.js, client, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `api/src/routes/protected/challenge.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.388)
- **Top Global Matches:** file_cluster_4: 6.388, file_cluster_15: 9.079, file_cluster_16: 9.636
- **Magnitude:** 477.42 | **LOC:** 1268 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 0.499; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (92.2%), Guard Balance (formerly Safety Score) (48.2%), Debt Markers (formerly Tech Debt) (41.1%), Connectivity (formerly Api Exposure) (17.5%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `challengeRoutes` **(Many-Argument Workhorses)** (Impact: 203.5)
    * *Intent:* /** * Plugin for the challenge submission endpoints. * * @param fastify The Fastify instance. * @par...
  * `postCoderoadChallengeCompleted` **(Many-Argument Workhorses)** (Impact: 34.1)
  * `postDailyCodingChallengeCompleted` **(Many-Argument Workhorses)** (Impact: 29.4)
  * `postModernChallengeCompleted` **(Many-Argument Workhorses)** (Impact: 13.0)
  * `challengeTokenRoutes` **(Compute Cores)** (Impact: 7.2)
    * *Intent:* /** * Plugin for challenge submissions behind AuthZ, not AuthN. * * @param fastify The Fastify insta...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 62
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 103`, Structural Keywords (return/def/void/export) `structural_boundaries: 196`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 9`, TODO / Stub Markers `planned_debt: 6`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 47`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.499
  * `Betweenness (structural):` 0.000146 | `Closeness (structural):` 0.005204
  * `Imports (Out-Degree: 11):` schemas.js, common-challenge-functions.js, env.js, error-formatting.js, exam-schemas.js, exam.js, get-challenges.js, index.js...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `api/src/routes/protected/challenge.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.368)
- **Top Global Matches:** file_cluster_10: 7.368, file_cluster_12: 7.918, file_cluster_15: 9.152
- **Magnitude:** 400.42 | **LOC:** 2556 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 60.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.418; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (42.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (42.3%), Complexity Load (formerly Cognitive Load) (13.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createMSUsernameRecord` **(Parameter Forwarders)** (Impact: 1.9)
  * `submitExam` **(Callbacks & Closures)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 338
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 366`, Calls & Signatures With Arguments `args: 155`, Function Declarations `func_start: 82`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 12`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Async & Concurrency `concurrency: 268`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 6`, Test Assertions `test: 383`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` exam.js, vitest.utils.js, get-session-user.js, exam-types.js, challenge-helpers, challenge-helpers.js, type-provider-typebox, challenge-types...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `e2e/portfolio.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.754)
- **Top Global Matches:** file_cluster_10: 4.754, file_cluster_2: 6.678, file_cluster_13: 7.336
- **Magnitude:** 383.68 | **LOC:** 196 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 66.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.418; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (92.5%), Guard Balance (formerly Safety Score) (53.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (17.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 39 instances
* *Async & Concurrency (weighted view):* 253
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 8`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 20`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 58`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 30`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` translations.json, test, child_process
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `api/src/routes/protected/certificate.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 3.978)
- **Top Global Matches:** file_cluster_10: 3.978, file_cluster_2: 5.194, file_cluster_13: 6.337
- **Magnitude:** 378.21 | **LOC:** 477 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 25.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.418; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.7%), Guard Balance (formerly Safety Score) (45.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (23.1%), Mutation Surface (formerly State Flux) (11.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 4`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Async & Concurrency `concurrency: 34`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 3`, Test Assertions `test: 44`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` vitest.utils.js, get-challenges.js, certificate.js, certification-settings, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `api/src/routes/protected/user.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.618)
- **Top Global Matches:** file_cluster_10: 6.618, file_cluster_11: 6.86, file_cluster_2: 8.276
- **Magnitude:** 367.82 | **LOC:** 1704 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 60.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.418; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (42.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (42.3%), Complexity Load (formerly Cognitive Load) (21.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `json` **(Interface Declarations)** (Impact: 1.2)
  * `json` **(Interface Declarations)** (Impact: 1.2)
  * `json` **(Interface Declarations)** (Impact: 1.2)
  * `json` **(Interface Declarations)** (Impact: 1.2)
  * `json` **(Interface Declarations)** (Impact: 1.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Async & Concurrency (weighted view):* 320
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 304`, Calls & Signatures With Arguments `args: 126`, Function Declarations `func_start: 66`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 11`, TODO / Stub Markers `planned_debt: 7`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 240`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 3`, Test Assertions `test: 226`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` exam-environment-exam.js, vitest.utils.js, create-user.js, env, env.js, user.js, client, jsonwebtoken...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `e2e/settings.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.728)
- **Top Global Matches:** file_cluster_10: 4.728, file_cluster_2: 5.732, file_cluster_13: 6.744
- **Magnitude:** 358.4 | **LOC:** 357 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.418; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (49.7%), Complexity Load (formerly Cognitive Load) (31.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 69
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 4`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 2`
* *Architecture:* Async & Concurrency `concurrency: 59`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 56`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` translations.json, alerts, certification-settings, test, child_process
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `client/src/templates/Challenges/components/pinyin-to-hanzi-input.test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.974)
- **Top Global Matches:** file_cluster_10: 5.974, file_cluster_0: 6.331, file_cluster_2: 7.596
- **Magnitude:** 357.48 | **LOC:** 365 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.418; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (40.4%), Complexity Load (formerly Cognitive Load) (22.2%), Mutation Surface (formerly State Flux) (10.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Async & Concurrency (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Async & Concurrency `concurrency: 23`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 62`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` pinyin-to-hanzi-input, react, user-event, react, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `api/src/routes/protected/user.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.555)
- **Top Global Matches:** file_cluster_8: 6.555, file_cluster_6: 17.09, file_cluster_3: 20.026
- **Magnitude:** 353.56 | **LOC:** 893 | **CtrlFlow:** 9.0% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **19**; blast radius 0.558; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Guard Balance (formerly Safety Score) (46.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (38.0%), Connectivity (formerly Api Exposure) (34.9%)
- **Documentation Coverage:** 46.1538% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `userRoutes` **(Many-Argument Workhorses)** (Impact: 103.2)
    * *Intent:* /** * Wrapper for endpoints related to user account management, * such as account deletion. * * @par...
  * `userGetRoutes` **(Many-Argument Workhorses)** (Impact: 42.3)
    * *Intent:* /** * Plugin containing GET routes for user account management. They are kept * separate because the...
  * `getSessionUserHandler` **(Many-Argument Workhorses)** (Impact: 36.8)
  * `examEnvironmentTokenHandler` **(Many-Argument Workhorses)** (Impact: 22.8)
    * *Intent:* /** * Generate a new authorization token for the given user, and invalidates any existing tokens. * ...
  * `getExamEnvironmentToken` **(Many-Argument Workhorses)** (Impact: 11.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 86
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 135`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 6`, TODO / Stub Markers `planned_debt: 9`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 46`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.558
  * `Betweenness (structural):` 0.000123 | `Closeness (structural):` 0.005363
  * `Imports (Out-Degree: 14):` exam-environment.js, index.js, errors.js, schemas.js, create-user.js, email-templates.js, env.js, ids.js...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `api/src/exam-environment/routes/exam-environment.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.988)
- **Top Global Matches:** file_cluster_4: 6.988, file_cluster_6: 9.449, file_cluster_9: 12.035
- **Magnitude:** 330.14 | **LOC:** 1154 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 0.507; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (83.1%), Guard Balance (formerly Safety Score) (52.1%), Mutation Surface (formerly State Flux) (37.5%), Connectivity (formerly Api Exposure) (33.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `postExamGeneratedExamHandler` **(Many-Argument Workhorses)** (Impact: 66.8)
    * *Intent:* /** * Generates an exam for the user. * * Requires token to be validated and TODO: live longer than ...
  * `getExams` **(Many-Argument Workhorses)** (Impact: 36.4)
    * *Intent:* /** * Get all the public information about all exams. * @returns Public information about exams + wh...
  * `postExamAttemptHandler` **(Many-Argument Workhorses)** (Impact: 36.0)
    * *Intent:* /** * Handles updates to an exam attempt. * * Requires token to be validated. * * TODO: Consider val...
  * `getExamAttemptsHandler` **(Many-Argument Workhorses)** (Impact: 15.1)
    * *Intent:* /** * Gets all exam attempts owned by authz user. * * If an attempt is completed, the result is incl...
  * `getExamChallenge` **(Many-Argument Workhorses)** (Impact: 14.1)
    * *Intent:* /** * Gets all the relations for a given challenge and exam(s). */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 13 instances
* *Async & Concurrency (weighted view):* 43
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 172`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 18`, TODO / Stub Markers `planned_debt: 7`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 33`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.507
  * `Betweenness (structural):` 0.000103 | `Closeness (structural):` 0.007437
  * `Imports (Out-Degree: 6):` env.js, index.js, validation.js, index.js, errors.js, exam-environment.js, type-provider-typebox, client...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `api/src/routes/public/user.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 3.908)
- **Top Global Matches:** file_cluster_10: 3.908, file_cluster_2: 5.185, file_cluster_17: 6.357
- **Magnitude:** 304.59 | **LOC:** 648 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 40.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.418; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (98.0%), Guard Balance (formerly Safety Score) (44.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (23.4%), Mutation Surface (formerly State Flux) (9.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 2`, TODO / Stub Markers `planned_debt: 8`
* *Architecture:* Async & Concurrency `concurrency: 35`, Imports & Includes `import: 7`
* *Defense:* Test Assertions `test: 70`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` vitest.utils.js, create-user.js, user.js, client, lodash-es, mongodb, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `e2e/username-change.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.897)
- **Top Global Matches:** file_cluster_10: 4.897, file_cluster_2: 6.77, file_cluster_13: 7.465
- **Magnitude:** 301.62 | **LOC:** 183 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.418; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (51.4%), Mutation Surface (formerly State Flux) (46.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (13.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 28 instances
* *Async & Concurrency (weighted view):* 182
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 10`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 9`
* *Architecture:* Async & Concurrency `concurrency: 42`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 28`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` translations.json, test, child_process
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `e2e/independent-lower-jaw.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.593)
- **Top Global Matches:** file_cluster_10: 4.593, file_cluster_2: 6.492, file_cluster_13: 7.121
- **Magnitude:** 297.41 | **LOC:** 158 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.418; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (100.0%), Guard Balance (formerly Safety Score) (44.2%), Mutation Surface (formerly State Flux) (37.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 17 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 134
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Async & Concurrency `concurrency: 49`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` editor, test
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `e2e/challenge-reset-modal.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.733)
- **Top Global Matches:** file_cluster_10: 5.733, file_cluster_2: 8.01, file_cluster_13: 8.602
- **Magnitude:** 289.64 | **LOC:** 344 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.418; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (100.0%), Guard Balance (formerly Safety Score) (49.5%), Mutation Surface (formerly State Flux) (29.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expectToRenderResetModal` **(Callbacks & Closures)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 36 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 272
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 8`
* *Architecture:* File & Network I/O `io: 1`, Async & Concurrency `concurrency: 92`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 37`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.418
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` translations.json, alerts, editor, test, child_process
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `api/src/exam-environment/utils/exam-environment.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.613)
- **Top Global Matches:** file_cluster_4: 7.613, file_cluster_9: 11.582, file_cluster_10: 11.764
- **Magnitude:** 280.36 | **LOC:** 969 | **CtrlFlow:** 10.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 0.816; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (73.9%), Guard Balance (formerly Safety Score) (53.6%), Connectivity (formerly Api Exposure) (41.1%), Concurrency Surface (formerly Concurrency) (16.9%)
- **Documentation Coverage:** 8.6957% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generateExam` **(Callbacks & Closures)** (Impact: 66.6)
    * *Intent:* /** * Generates an exam for the user, based on the exam configuration. */
  * `constructEnvExamAttempt` **(Many-Argument Workhorses)** (Impact: 28.5)
    * *Intent:* /* eslint-enable jsdoc/require-description-complete-sentence */ /** * From an exam attempt, construc...
  * `calculateScore` **(Many-Argument Workhorses)** (Impact: 19.4)
    * *Intent:* /** * Calculates the number of correct questions over the number of the total questions given for an...
  * `validateAttempt` **(Compute Cores)** (Impact: 14.1)
    * *Intent:* /** * Ensures all questions and answers in the attempt are from the generated exam. */
  * `checkAttemptAgainstGeneratedExam` **(Callbacks & Closures)** (Impact: 14.0)
    * *Intent:* /** * Checks all question sets and questions in the generated exam are in the attempt. * * TODO: Con...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 164`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 25`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.816
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.006489
  * `Imports (Out-Degree: 4):` index.js, exam-environment-exam-attempt.js, index.js, errors.js, type-provider-typebox, client, fastify, lodash-es
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `api/src/routes/protected/settings.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.669)
- **Top Global Matches:** file_cluster_4: 6.669, file_cluster_15: 10.853, file_cluster_6: 11.474
- **Magnitude:** 269.88 | **LOC:** 898 | **CtrlFlow:** 9.2% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 0.558; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (97.7%), Guard Balance (formerly Safety Score) (43.8%), Connectivity (formerly Api Exposure) (37.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.4%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `settingRoutes` **(Many-Argument Workhorses)** (Impact: 122.2)
    * *Intent:* /** * Plugin for all endpoints related to user settings. * * @param fastify The Fastify instance. * ...
  * `settingRedirectRoutes` **(Many-Argument Workhorses)** (Impact: 29.6)
    * *Intent:* /** * Plugin for endpoints that redirect if the user is not authenticated. * * @param fastify The Fa...
  * `errorHandler` **(Compute Cores)** (Impact: 6.5)
  * `isPictureWithProtocol` **(Defensive Guards)** (Impact: 6.1)
    * *Intent:* /** * Validate an image url. * * @param picture The url to check. * @returns Whether the url is a pi...
  * `isValidPictureUrl` **(Callbacks & Closures)** (Impact: 5.9)
    * *Intent:* /** * Validate that a picture URL is valid. A valid picture URL either: * - is empty/undefined (no u...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 193`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 45`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 30`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.558
  * `Betweenness (structural):` 8.6e-05 | `Closeness (structural):` 0.005363
  * `Imports (Out-Degree: 5):` schemas.js, env.js, redirection.js, tokens.js, is-restricted.js, type-provider-typebox, validate, date-fns...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `client/src/client-only-routes/show-profile-or-four-oh-four.tsx` (TYPESCRIPT) | Magnitude: 16.48 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Imports & Includes (import: 11), Calls & Signatures With Arguments (args: 10)
- `client/src/components/landing/components/big-call-to-action.tsx` (TYPESCRIPT) | Magnitude: 11.06 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Branches & Conditionals (branch: 4), Imports & Includes (import: 3)
- `client/src/components/Donation/donate-form.tsx` (TYPESCRIPT) | Magnitude: 69.22 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 274), Variable Declarations (core_var_decl: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 56), camelCase Names (design_camel_case: 34)
- `e2e/utils/email.ts` (TYPESCRIPT) | Magnitude: 19.14 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Space Indentation (indent_spaces: 14), Async & Concurrency (concurrency: 9), Variable Declarations (core_var_decl: 8)
- `client/src/components/landing/components/two-button-cta.test.tsx` (TYPESCRIPT) | Magnitude: 5.26 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Test Assertions (test: 10), Imports & Includes (import: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `api/src/app.ts` (TYPESCRIPT) | Magnitude: 67.64 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 145), Structural Keywords (return/def/void/export) (structural_boundaries: 91), Dependency Injection (dependency_injection: 45), Imports & Includes (import: 31)
- `client/src/templates/Introduction/super-block-intro.test.tsx` (TYPESCRIPT) | Magnitude: 55.18 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 324), Structural Keywords (return/def/void/export) (structural_boundaries: 97), Calls & Signatures With Arguments (args: 64), Closures & Lambdas (closures: 37)
- `client/src/templates/Introduction/components/super-block-accordion.test.tsx` (TYPESCRIPT) | Magnitude: 18.16 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 145), Variable Declarations (core_var_decl: 38), camelCase Names (design_camel_case: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 12)
- `client/src/templates/Challenges/components/pinyin-tone-input.test.tsx` (TYPESCRIPT) | Magnitude: 246.15 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 216), Variable Declarations (core_var_decl: 73), Test Assertions (test: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 54)
- `client/src/components/helpers/link.test.tsx` (TYPESCRIPT) | Magnitude: 15.34 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Test Assertions (test: 7), UI Components (ui_framework: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `packages/challenge-builder/src/typescript-worker-handler.ts` (TYPESCRIPT) | Magnitude: 56.66 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Branches & Conditionals (branch: 7), Calls & Signatures With Arguments (args: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `e2e/iframe-script.spec.ts` (TYPESCRIPT) | Magnitude: 63.64 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Async & Concurrency (concurrency: 7), Test Assertions (test: 4)
- `client/src/components/Header/components/universal-nav.css` (CSS) | Magnitude: 1.4 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 220), Class / Struct Declarations (class_start: 106), UI Components (ui_framework: 21), Documentation Blocks (doc: 19)
- `client/src/components/helpers/use-claimable-certs-notification.tsx` (TYPESCRIPT) | Magnitude: 9.88 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 5), UI Components (ui_framework: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `api/src/routes/helpers/challenge-helpers.ts` (TYPESCRIPT) | Magnitude: 45.86 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Variable Declarations (core_var_decl: 15), Branches & Conditionals (branch: 12)
- `client/src/templates/Challenges/classic/editor.tsx` (TYPESCRIPT) | Magnitude: 814.08 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1105), Structural Keywords (return/def/void/export) (structural_boundaries: 179), Variable Declarations (core_var_decl: 158), Branches & Conditionals (branch: 148)
- `packages/challenge-builder/src/builders.ts` (TYPESCRIPT) | Magnitude: 15.78 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Branches & Conditionals (branch: 10), Variable Declarations (core_var_decl: 8)
- `tools/challenge-parser/parser/plugins/utils/before-heading.js` (JAVASCRIPT) | Magnitude: 0.01 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Variable Declarations (core_var_decl: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), State Mutation (state_mutation: 2)
- `client/src/redux/settings/settings-sagas.js` (JAVASCRIPT) | Magnitude: 42.68 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 193), Structural Keywords (return/def/void/export) (structural_boundaries: 69), Lazy Evaluation & Generators (lazy_evaluation: 51), Defensive Checks (assert/try/guards) (safety: 31)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `api/src/schemas.ts` (TYPESCRIPT) | Magnitude: 63.06 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 47), Public / Exported Surface (api: 47), Imports & Includes (import: 47), Space Indentation (indent_spaces: 4)
- `client/src/components/helpers/index.ts` (TYPESCRIPT) | Magnitude: 22.16 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 8), Imports & Includes (import: 8), Branches & Conditionals (branch: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `client/src/redux/root-reducer.ts` (TYPESCRIPT) | Magnitude: 16.66 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 10), Branches & Conditionals (branch: 1)
- `.github/workflows/github-labeler.yaml` (YAML) | Magnitude: 16.38 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Short-Circuit Boolean Operators (short_circuit: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2)
- `client/utils/tags.tsx` (TYPESCRIPT) | Magnitude: 14.64 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), Variable Declarations (core_var_decl: 37), snake_case Names (design_snake_case: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `packages/shared/src/utils/shuffle-array.ts` (TYPESCRIPT) | Magnitude: 7.66 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Variable Declarations (core_var_decl: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Math & Scientific Calls (scientific: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `client/src/templates/Challenges/components/tool-panel.css` (CSS) | Magnitude: 0.14 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Class / Struct Declarations (class_start: 9), UI Components (ui_framework: 2), Branches & Conditionals (branch: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `.github/workflows/deploy-client.yml` (YAML) | Magnitude: 74.68 | Delta: **0.142** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 320), Global State (globals: 69), Print / Console Output (debug_prints: 49), Variable Declarations (core_var_decl: 28)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `.github/workflows/node.js-tests.yml` -> Churn: **69.54%** | Cog Load: 6.5024% | Debt: 99.9999%
- `tools/challenge-helper-scripts/create-language-block.ts` -> Churn: **51.69%** | Cog Load: 74.7779% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `api/src/exam-environment/routes/exam-environment.test.ts` -> **Shaun Hamilton** (100.0% isolated ownership) | Magnitude: 1090.72
- `e2e/lower-jaw.spec.ts` -> **Ahmad Abdolsaheb** (100.0% isolated ownership) | Magnitude: 664.07
- `e2e/completion-modal.spec.ts` -> **Oliver Eyton-Williams** (100.0% isolated ownership) | Magnitude: 556.34
- `api/src/routes/protected/challenge.ts` -> **Oliver Eyton-Williams** (100.0% isolated ownership) | Magnitude: 477.42
- `api/src/exam-environment/utils/exam-environment.ts` -> **Shaun Hamilton** (100.0% isolated ownership) | Magnitude: 280.36

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `api/vitest.utils.ts` -> **Severity: 0.101** (Bridge: 0.0013 * Flux: 77.6271%)
- `tools/challenge-parser/parser/index.js` -> **Severity: 0.024** (Bridge: 0.0003 * Flux: 88.5385%)
- `client/src/templates/Challenges/classic/editor.tsx` -> **Severity: 0.02** (Bridge: 0.0002 * Flux: 94.9143%)
- `api/src/app.ts` -> **Severity: 0.018** (Bridge: 0.0014 * Flux: 13.2485%)
- `client/src/components/Donation/donation-modal.tsx` -> **Severity: 0.014** (Bridge: 0.0005 * Flux: 31.3786%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `client/src/redux/types.ts` -> **Severity: 3.266** (Embedded: 0.0638 * Error Risk: 51.2046%)
- `client/src/components/Flash/redux/flash-messages.ts` -> **Severity: 2.548** (Embedded: 0.0505 * Error Risk: 50.5%)
- `client/src/redux/selectors.js` -> **Severity: 2.531** (Embedded: 0.0583 * Error Risk: 43.4344%)
- `client/src/components/helpers/full-width-row.tsx` -> **Severity: 2.273** (Embedded: 0.0436 * Error Risk: 52.1415%)
- `client/src/components/helpers/loader.tsx` -> **Severity: 2.24** (Embedded: 0.043 * Error Risk: 52.1415%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `api/src/utils/env.ts` -> **Severity: 1345.8** (Blast Radius: 13.458 * Doc Risk: 100.0%)
- `client/src/redux/selectors.js` -> **Severity: 659.6** (Blast Radius: 6.596 * Doc Risk: 100.0%)
- `client/src/components/helpers/link.tsx` -> **Severity: 644.3** (Blast Radius: 6.443 * Doc Risk: 100.0%)
- `tools/challenge-helper-scripts/helpers/get-project-info.ts` -> **Severity: 578.5** (Blast Radius: 5.785 * Doc Risk: 100.0%)
- `client/src/components/helpers/full-width-row.tsx` -> **Severity: 531.4** (Blast Radius: 5.314 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 289 literal sites + 1 sites through wrappers = 290
- **`panics_and_aborts`:** 240 literal sites + 10 sites through wrappers = 250

- `withTrace` (function, panics_and_aborts, primitive): 5 call sites in 5 files -- `tools/challenge-helper-scripts/helpers/utils.ts`
- `buildChallengeData` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `client/src/templates/Challenges/redux/execute-challenge-saga.js`
- `init` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `packages/challenge-builder/src/worker-executor.test.js`
- `reportClientSideError` (function, debug_prints, primitive): 1 call sites in 1 files -- `client/src/utils/report-error.ts`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 13197 call pairs -- scoped 18.7%, unique 0.0%, ambiguous 1.7%, external 79.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 11232 | 18.3% | 0.0% | 1.7% | 80.0% |
| javascript | 1961 | 20.7% | 0.0% | 1.6% | 77.8% |
| shell | 4 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 706 source files by call graph, 0 headers by include count, 681 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `client/src/templates/Challenges/classic/xterm.tsx` | 35 | 39 | 5 |
| `client/src/components/helpers/full-width-row.tsx` | 27 | 32 | 20 |
| `client/src/components/Flash/redux/index.ts` | 21 | 39 | 12 |
| `e2e/shortcuts-modal.spec.ts` | 21 | 34 | 3 |
| `api/vitest.utils.ts` | 20 (+3 possible) | 2 | 3 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| vitest | 180 | 180 | 0 |
| @freecodecamp/ui | 142 | 143 | 0 |
| @freecodecamp/shared | 133 | 176 | 0 |
| @playwright/test | 123 | 123 | 0 |
| react-redux | 100 | 100 | 0 |
| @fastify/type-provider-typebox | 79 | 79 | 0 |
| reselect | 59 | 59 | 0 |
| i18next | 50 | 50 | 0 |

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
