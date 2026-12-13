# ARCHITECTURAL_BRIEF: angular
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/angular/angular.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 3938 analyzed artifact(s), 212156 LOC.
- **Load-bearing artifact:** `devtools/projects/protocol/index.ts` -- 119 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `adev/src/content/reference/errors/overview.md` -- pulls in 48 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `.github/actions/deploy-docs-site/main.js` at magnitude 30144.54 (structural weight, not risk).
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
| Total Artifacts | 9855 |
| Analyzed Artifacts (Scanned) | 3938 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 5917 |
| Total LOC | 212156 |
| Volatility Index | 0.003 |
| % Scanned of codebase = | 40.0% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.8935 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0999 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 2.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.5232 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 338 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 1690 | 101098 | 42.9% |
| MARKDOWN | 506 | 0 | 12.8% |
| CSS | 454 | 27891 | 11.5% |
| HTML | 423 | 21229 | 10.7% |
| JSON | 329 | 22293 | 8.4% |
| PLAINTEXT | 271 | 1 | 6.9% |
| XML | 87 | 167 | 2.2% |
| JAVASCRIPT | 80 | 35702 | 2.0% |
| YAML | 49 | 1330 | 1.2% |
| PYTHON | 32 | 1593 | 0.8% |
| SHELL | 10 | 670 | 0.3% |
| NIX | 7 | 182 | 0.2% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 3935 |
| utf-8 | bom | 2 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 52%, Declarative / Non-Code 24%, Callbacks & Closures Files 5%, State Mutators Files 4%, Large Core Modules (3) 2%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 3131 | 79.5% |
| Unknown | 1 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 776 | 19.7% |
| Static: Minified & Vendor Opaque Mass | 30 | 0.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 5917*

**Composition by Extension & Reason:**
- `.ts`: 3788x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 13 exceeds 500 chars), 1x Unsupported Format (.undeterminable)
- `.js`: 815x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.bazel`: 327x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 142x Excluded (Unsupported Extension: '.bazel'), 2x Excluded (ignored directory: third_party)
- `.png`: 180x Excluded (Explicitly Denied Extension: '.png')
- `.json`: 161x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Excluded (ignored directory: .vscode), 4x Excluded (Massive Static Asset Blob: 7696 LOC)
- `.md`: 114x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 5x Excluded (ignored directory: docs), 4x Excluded (Machine-Generated Source Code Signature: 28 LOC)
- `no_extension`: 56x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 19x Unsupported Format (.undeterminable), 1x Excluded (ignored directory: third_party)
- `.gif`: 36x Excluded (Explicitly Denied Extension: '.gif')
- `.ico`: 33x Excluded (Explicitly Denied Extension: '.ico')
- `.html`: 25x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 34 exceeds 500 chars), 1x Excluded (Saturation: Line 53 exceeds 500 chars)
- `.yaml`: 3x Zero-Density Threshold (LOC: 82, Signals: 0), 2x Excluded (Massive Static Asset Blob: 8745 LOC), 2x Excluded (Massive Static Asset Blob: 8722 LOC)
- `.jpg`: 16x Excluded (Explicitly Denied Extension: '.jpg')
- `.mjs`: 14x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.bzl`: 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.css`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: third_party)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 6.1 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 89.8 | 17.3 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 3.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.0 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 12.6 | 3.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 9.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 12.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 5.7 | 0.7 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 88.8 | 3.8 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 25.3 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 478 | 171 | 0 | `.github/actions/deploy-docs-site/main.js` |
| cleanup | 149 | 77 | 0 | `.github/actions/deploy-docs-site/main.js` |
| guards | 5450 | 889 | 3 | `.github/actions/deploy-docs-site/main.js` |
| danger | 2362 | 415 | 1 | `.github/actions/deploy-docs-site/main.js` |
| concurrency | 4030 | 419 | 1 | `.github/actions/deploy-docs-site/main.js` |
| connectivity | 5984 | 1801 | 4 | `.github/actions/deploy-docs-site/main.js` |
| io | 826 | 284 | 0 | `adev/src/app/core/layout/footer/footer.component.html` |
| crypto | 1 | 1 | 0 | `modules/utilities/perf_util.ts` |
| ipc | 78 | 24 | 0 | `devtools/projects/ng-devtools/src/lib/shared/signal-graph/devtools-signal-graph.ts` |
| time | 51 | 26 | 0 | `.github/actions/deploy-docs-site/main.js` |
| serialization | 178 | 65 | 0 | `.github/actions/deploy-docs-site/main.js` |
| regex | 1169 | 162 | 0 | `.github/actions/deploy-docs-site/main.js` |
| events | 971 | 299 | 0 | `.github/actions/deploy-docs-site/main.js` |
| tests | 4349 | 269 | 0 | `vscode-ng-language-service/integration/lsp/ivy_spec.ts` |
| docs | 2469 | 1031 | 1 | `.github/actions/deploy-docs-site/main.js` |
| debt | 1045 | 296 | 0 | `.github/actions/deploy-docs-site/main.js` |
| mutation | 32496 | 1810 | 14 | `.github/actions/deploy-docs-site/main.js` |
| dead_code | 442 | 187 | 0 | `.github/actions/deploy-docs-site/main.js` |
| credential | 32 | 28 | 0 | `vscode-ng-language-service/server/src/tests/text_render_spec.ts` |
| threat | 153 | 3 | 0 | `.github/actions/deploy-docs-site/main.js` |
| ml_ai | 652 | 56 | 0 | `integration/cli-hello-world-lazy/src/app/app.component.html` |
| ui | 3538 | 1097 | 1 | `adev/src/app/features/home/home.component.scss` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `adev/src/app/core/layout/footer/footer.component.html` (Hits: 36)
- `integration/trusted-types/src/app/app.component.html` (Hits: 28)
- `integration/cli-hello-world-lazy/src/app/app.component.html` (Hits: 24)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.ts** (`devtools/projects/protocol/index.ts`) — 119 inbound connections
2. **index.ts** (`adev/shared-docs/index.ts`) — 59 inbound connections
3. **renderables.mts** (`adev/shared-docs/pipeline/api-gen/rendering/entities/renderables.mts`) — 42 inbound connections
4. **index.ts** (`adev/shared-docs/interfaces/index.ts`) — 35 inbound connections
5. **_typography.scss** (`devtools/projects/ng-devtools/src/styles/_typography.scss`) — 34 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **overview.md** (`adev/src/content/reference/errors/overview.md`) — 48 outbound dependencies
2. **SKILL.md** (`skills/dev-skills/angular-developer/SKILL.md`) — 35 outbound dependencies
3. **include-all.ts** (`integration/typings_test_ts59/include-all.ts`) — 29 outbound dependencies
4. **include-all.ts** (`integration/typings_test_ts60/include-all.ts`) — 29 outbound dependencies
5. **include-all.ts** (`integration/nodenext_resolution/include-all.ts`) — 27 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `parse` **(Many-Argument Workhorses)** (@ `.github/actions/deploy-docs-site/main.js`) -> Impact: **624.8** | LOC: 787
- `usage` **(Compute Cores)** (@ `.github/actions/deploy-docs-site/main.js`) -> Impact: **266.2** | LOC: 509
- `stringifyPair` **(Many-Argument Workhorses)** (@ `.github/actions/deploy-docs-site/main.js`) -> Impact: **225.2** | LOC: 121
- `resolveFlowCollection` **(Many-Argument Workhorses)** (@ `.github/actions/deploy-docs-site/main.js`) -> Impact: **224.4** | LOC: 177
- `simpleSubset` **(Many-Argument Workhorses)** (@ `.github/actions/deploy-docs-site/main.js`) -> Impact: **189.6** | LOC: 112
- `validation` **(Many-Argument Workhorses)** (@ `.github/actions/deploy-docs-site/main.js`) -> Impact: **187.3** | LOC: 266
- `parse3` **(Many-Argument Workhorses)** (@ `.github/actions/deploy-docs-site/main.js`) -> Impact: **139.7** | LOC: 231
- `blockMap` **(Compute Cores)** (@ `.github/actions/deploy-docs-site/main.js`) -> Impact: **137.0** | LOC: 194
- `resolveBlockMap` **(Many-Argument Workhorses)** (@ `.github/actions/deploy-docs-site/main.js`) -> Impact: **114.9** | LOC: 93
- `foldFlowLines` **(Many-Argument Workhorses)** (@ `.github/actions/deploy-docs-site/main.js`) -> Impact: **114.8** | LOC: 104

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `.github/actions/deploy-docs-site` | 4 | 30191.4 | 21.97% | 7.85% |
| `__monolith__` | 20 | 5413.85 | 4.83% | 4.25% |
| `adev/src/app/editor` | 26 | 1714.29 | 22.5% | 7.57% |
| `vscode-ng-language-service/server/src` | 13 | 1060.68 | 21.84% | 3.05% |
| `devtools/projects/ng-devtools-backend/src/lib` | 16 | 1000.32 | 14.12% | 20.35% |
| `vscode-ng-language-service/server/src/handlers` | 15 | 936.78 | 16.66% | 1.11% |
| `vscode-ng-language-service/client/src` | 7 | 783.54 | 26.62% | 8.15% |
| `devtools/projects/ng-devtools/src/lib/shared/split` | 9 | 736.36 | 15.72% | 13.77% |
| `devtools/projects/shell-browser/src/app` | 20 | 714.47 | 15.92% | 0.0% |
| `adev/src/app/features/update` | 5 | 699.06 | 24.43% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/ISSUE_TEMPLATE/4-devtools.yaml` -> **100.0%** Exposure
- `.github/ISSUE_TEMPLATE/5-vscode.yaml` -> **100.0%** Exposure
- `devtools/src/app/demo-app/todo/home/todos.service.ts` -> **100.0%** Exposure
- `modules/playground/src/todo/main.ts` -> **100.0%** Exposure
- `.github/workflows/pr.yml` -> **99.9999%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `.agent/skills/pr_review/scripts/submit_pr_review.sh` -> **100.0%** Exposure
- `scripts/ci/publish-snapshot-build-artifacts.sh` -> **100.0%** Exposure
- `adev/shared-docs/components/breadcrumb/breadcrumb.component.ts` -> **100.0%** Exposure
- `adev/shared-docs/components/cookie-popup/cookie-popup.component.ts` -> **100.0%** Exposure
- `adev/shared-docs/components/tab-group/tab-group.component.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `.github/actions/deploy-docs-site/main.js` -> **102** Orphaned Functions | **107** Duplicates
- `.github/workflows/ci.yml` -> **0** Orphaned Functions | **9** Duplicates
- `adev/src/content/tutorials/playground/3-minigame/src/main.ts` -> **9** Orphaned Functions | **0** Duplicates
- `adev/shared-docs/pipeline/api-gen/rendering/entities/categorization.mts` -> **8** Orphaned Functions | **0** Duplicates
- `adev/src/app/editor/node-runtime-sandbox.service.spec.ts` -> **4** Orphaned Functions | **4** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `adev/src/app/environment.ts` -> **99.9997%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `78` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `4519` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `.github/actions/deploy-docs-site/main.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 15.461)
- **Top Global Matches:** file_cluster_4: 15.461, file_cluster_12: 17.755, file_cluster_15: 18.462
- **Magnitude:** 30144.54 | **LOC:** 33597 | **CtrlFlow:** 24.3% | **Authorship Centralization:** 92.3%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 0.428; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.0%), Complexity Load (formerly Cognitive Load) (87.9%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (69.1%)
- **Documentation Coverage:** 92.7743% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 624.8)
  * `usage` **(Compute Cores)** (Impact: 266.2)
  * `stringifyPair` **(Many-Argument Workhorses)** (Impact: 225.2)
  * `resolveFlowCollection` **(Many-Argument Workhorses)** (Impact: 224.4)
  * `simpleSubset` **(Many-Argument Workhorses)** (Impact: 189.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 93 instances
* *Amplified Cascading Flux:* 3234 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *Async & Concurrency (weighted view):* 699
* *State Mutation (weighted view):* 10766
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5752`, Structural Keywords (return/def/void/export) `structural_boundaries: 7033`, Calls & Signatures With Arguments `args: 2676`, Function Declarations `func_start: 1848`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 405`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 4298`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 107`, Unreferenced Definitions `unreferenced_by_name: 102`
* *Architecture:* File & Network I/O `io: 20`, Public / Exported Surface `api: 337`, Async & Concurrency `concurrency: 234`, Imports & Includes `import: 56`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 518`, Documentation Blocks `doc: 213`, Test Assertions `test: 9`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 16`, Resource Cleanup (close/free/dispose) `cleanup: 38`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.428
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001676
  * `Imports (Out-Degree: 0):` assert, child_process, fs, promises, module, node:child_process, node:fs, promises...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.157
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `integration/animations/e2e/src/animations.e2e-spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.218)
- **Top Global Matches:** file_cluster_12: 8.218, file_cluster_10: 8.219, file_cluster_7: 9.009
- **Magnitude:** 518.72 | **LOC:** 137 | **CtrlFlow:** 7.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.157; role: Isolated/Orphan
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (90.5%), Guard Balance (formerly Safety Score) (48.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 26 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 184
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 6`
* *Architecture:* Async & Concurrency `concurrency: 54`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 15`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.157
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` puppeteer
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `adev/src/app/editor/embedded-tutorial-manager.service.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.146)
- **Top Global Matches:** file_cluster_10: 5.146, file_cluster_2: 6.172, file_cluster_13: 7.192
- **Magnitude:** 506.93 | **LOC:** 501 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.157; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (71.3%), Guard Balance (formerly Safety Score) (48.9%), Complexity Load (formerly Cognitive Load) (38.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Async & Concurrency (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 33`
* *Architecture:* Async & Concurrency `concurrency: 36`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 51`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.157
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` constants, embedded-tutorial-manager.service, testing, docs, api
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `vscode-ng-language-service/client/src/client.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.214)
- **Top Global Matches:** file_cluster_4: 7.214, file_cluster_15: 7.963, file_cluster_16: 8.006
- **Magnitude:** 493.36 | **LOC:** 812 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 0.259; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (97.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.4%)
- **Documentation Coverage:** 79.5918% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Compute Cores)** (Impact: 52.1)
  * `constructArgs` **(I/O & Config Routines)** (Impact: 20.1)
    * *Intent:* /** * Construct the arguments that's used to spawn the server process. * @param ctx vscode extension...
  * `provideCompletionItem` **(Many-Argument Workhorses)** (Impact: 19.1)
  * `provideHover` **(Many-Argument Workhorses)** (Impact: 15.1)
  * `setAngularVersionAndShowMultipleVersionsWarning` **(Many-Argument Workhorses)** (Impact: 13.9)
    * *Intent:* // TODO(atscott): Now that language service resolves the version of Angular local to the project, do...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 29 instances
* *Async & Concurrency (weighted view):* 90
* *State Mutation (weighted view):* 104
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 46`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 60`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 8`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.259
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000507
  * `Imports (Out-Degree: 4):` notifications, requests, resolver, embedded_support, node:fs, node:path, vscode, node
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `devtools/projects/ng-devtools/src/lib/shared/split/split.component.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 10.565)
- **Top Global Matches:** file_cluster_6: 10.565, file_cluster_4: 11.876, file_cluster_12: 16.285
- **Magnitude:** 432.2 | **LOC:** 740 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **7**; blast radius 1.089; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (75.4%), Guard Balance (formerly Safety Score) (69.6%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build` **(Many-Argument Workhorses)** (Impact: 40.7)
  * `dragEvent` **(Compute Cores)** (Impact: 35.7)
  * `startDragging` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `refreshStyleSizes` **(Compute Cores)** (Impact: 31.2)
  * `notify` **(Compute Cores)** (Impact: 25.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 45 instances
* *Async & Concurrency (weighted view):* 23
* *State Mutation (weighted view):* 149
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, State Mutation `state_mutation: 59`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 17`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.089
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.002461
  * `Imports (Out-Degree: 3):` interface, splitArea.directive, utils, core, rxjs-interop, rxjs, operators
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `devtools/projects/ng-devtools-backend/src/lib/component-tree/component-tree.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.845)
- **Top Global Matches:** file_cluster_12: 6.845, file_cluster_5: 9.037, file_cluster_4: 9.375
- **Magnitude:** 419.18 | **LOC:** 818 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **10**; blast radius 0.578; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Connectivity (formerly Api Exposure) (66.7%), Guard Balance (formerly Safety Score) (58.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (37.6%)
- **Documentation Coverage:** 94.3396% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `serializeProviderRecord` **(Many-Argument Workhorses)** (Impact: 34.5)
  * `getDependenciesForDirective` **(Many-Argument Workhorses)** (Impact: 30.5)
  * `getDirectiveCdStrategy` **(Compute Cores)** (Impact: 18.3)
  * `getDirectiveMetadata` **(Defensive Guards)** (Impact: 17.1)
    * *Intent:* // Gets directive metadata. For newer versions of Angular (v12+) it uses // the global `getDirective...
  * `serializeInjector` **(Compute Cores)** (Impact: 14.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 112
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 167`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 40`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.578
  * `Betweenness (structural):` 1.3e-05 | `Closeness (structural):` 0.002484
  * `Imports (Out-Degree: 10):` protocol, index, interfaces, ng-debug-api, property-mutation, state-serializer, utils, core-enums...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `devtools/projects/ng-devtools/src/lib/shared/signals-visualizer/signals-visualizer.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.559)
- **Top Global Matches:** file_cluster_12: 7.559, file_cluster_16: 8.012, file_cluster_4: 8.331
- **Magnitude:** 410.38 | **LOC:** 798 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.187; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (59.8%), Guard Balance (formerly Safety Score) (59.4%)
- **Documentation Coverage:** 72.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateNodes` **(Compute Cores)** (Impact: 40.8)
  * `updateEdges` **(Stateful Encapsulated Methods)** (Impact: 20.7)
  * `getBodyText` **(Compute Cores)** (Impact: 20.5)
  * `highlightDependencies` **(Compute Cores)** (Impact: 17.8)
  * `updateClusters` **(Stateful Encapsulated Methods)** (Impact: 16.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 36 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 125
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 80`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 53`
* *Architecture:* Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.187
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000876
  * `Imports (Out-Degree: 4):` protocol, signal-graph, visualizer-types, d3, dagre-d3-es
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `adev/src/content/examples/form-validation/e2e/src/app.e2e-spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.358)
- **Top Global Matches:** file_cluster_10: 6.358, file_cluster_11: 8.375, file_cluster_13: 9.658
- **Magnitude:** 396.96 | **LOC:** 247 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.157; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (42.4%), Dead Code Surface (formerly Dead Code) (2.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tests` **(Callbacks & Closures)** (Impact: 5.5)
  * `crossValidationTests` **(Callbacks & Closures)** (Impact: 2.5)
  * `getPage` **(State Mutators)** (Impact: 2.4)
  * `asyncValidationTests` **(Callbacks & Closures)** (Impact: 2.2)
  * `bobTests` **(Callbacks & Closures)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 54 instances
* *Async & Concurrency (weighted view):* 362
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 29`
* *Risk/State:* State Mutation `state_mutation: 12`, Commented-Out Code `dead_code: 1`
* *Architecture:* Async & Concurrency `concurrency: 92`, Imports & Includes `import: 1`
* *Defense:* Test Assertions `test: 44`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.157
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` protractor
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `adev/src/app/editor/node-runtime-sandbox.service.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.431)
- **Top Global Matches:** file_cluster_12: 7.431, file_cluster_5: 7.964, file_cluster_7: 9.265
- **Magnitude:** 393.96 | **LOC:** 534 | **CtrlFlow:** 11.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **13**; blast radius 0.709; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (85.9%), Mutation Surface (formerly State Flux) (72.5%), Guard Balance (formerly Safety Score) (56.9%)
- **Documentation Coverage:** 45.2381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `startInteractiveTerminal` **(Stateful Encapsulated Methods)** (Impact: 10.3)
    * *Intent:* /** * Implemented based on: * https://webcontainers.io/tutorial/7-add-interactivity#_2-start-the-she...
  * `init` **(Defensive Guards)** (Impact: 8.9)
  * `initProject` **(Stateful Encapsulated Methods)** (Impact: 8.5)
    * *Intent:* /** * Initialize the WebContainer for an Angular project */
  * `write` **(Defensive Guards)** (Impact: 7.8)
  * `startDevServer` **(Callbacks & Closures)** (Impact: 7.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 22 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 213
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 121`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 15`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 103`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.709
  * `Betweenness (structural):` 3.9e-05 | `Closeness (structural):` 0.003757
  * `Imports (Out-Degree: 11):` alert-manager.service, embedded-tutorial-manager.service, loading-steps, error-filename-handler, node-runtime-errors, node-runtime-state.service, terminal-handler.service, typings-loader.service...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `adev/src/index.html` (HTML | Tier 1)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.802)
- **Top Global Matches:** file_cluster_2: 4.802, file_cluster_13: 5.248, file_cluster_17: 5.575
- **Magnitude:** 385.6 | **LOC:** 109 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.157; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (94.4%), Guard Balance (formerly Safety Score) (54.3%), Complexity Load (formerly Cognitive Load) (13.9%), Connectivity (formerly Api Exposure) (12.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.157
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` apple-touch-icon.png, favicon-16x16.png, favicon-32x32.png, favicon-48x48.png, favicon.ico, safari-pinned-tab.svg, site.webmanifest, 0...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `adev/shared-docs/pipeline/api-gen/rendering/transforms/code-transforms.mts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.943)
- **Top Global Matches:** file_cluster_4: 6.943, file_cluster_15: 7.767, file_cluster_12: 8.829
- **Magnitude:** 372.72 | **LOC:** 607 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **9**; blast radius 0.571; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.3%), Complexity Load (formerly Cognitive Load) (50.1%), Connectivity (formerly Api Exposure) (44.9%)
- **Documentation Coverage:** 53.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mapDocEntryToCode` **(Compute Cores)** (Impact: 45.7)
  * `printInitializerFunctionSignatureLine` **(Many-Argument Workhorses)** (Impact: 26.1)
    * *Intent:* /** Prints an initializer function signature into a single line. */
  * `appendPrefixAndSuffix` **(Compute Cores)** (Impact: 24.6)
  * `groupCodeLines` **(Defensive Guards)** (Impact: 16.9)
    * *Intent:* /** Group overloaded methods */
  * `getTags` **(Callbacks & Closures)** (Impact: 15.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 43 instances
* *Async & Concurrency (weighted view):* 8
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 87`, Structural Keywords (return/def/void/export) `structural_boundaries: 93`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 45`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.571
  * `Betweenness (structural):` 9e-06 | `Closeness (structural):` 0.003554
  * `Imports (Out-Degree: 9):` shiki.mjs, entities.mjs, categorization.mjs, renderables.mjs, traits.mjs, shiki.mjs, symbol-context.mjs, format-code.mjs...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `vscode-ng-language-service/integration/lsp/ivy_spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.71)
- **Top Global Matches:** file_cluster_7: 8.71, file_cluster_12: 9.916, file_cluster_5: 10.138
- **Magnitude:** 341.02 | **LOC:** 2757 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.157; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Guard Balance (formerly Safety Score) (72.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (33.0%), Complexity Load (formerly Cognitive Load) (16.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getDiagnosticsForFile` **(Callbacks & Closures)** (Impact: 4.2)
  * `initServer` **(Generic / Templated Code)** (Impact: 2.0)
  * `onSuggestStrictMode` **(Callbacks & Closures)** (Impact: 1.8)
  * `filter` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Async & Concurrency (weighted view):* 270
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 78`, Structural Keywords (return/def/void/export) `structural_boundaries: 502`, Calls & Signatures With Arguments `args: 274`, Function Declarations `func_start: 88`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 194`, State Mutation `state_mutation: 16`
* *Architecture:* File & Network I/O `io: 7`, Async & Concurrency `concurrency: 205`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Test Assertions `test: 392`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.157
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` notifications, requests, test_constants, test_utils.js, node:fs, promises, node:path, promises...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `adev/src/app/features/home/animation/animation.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.625)
- **Top Global Matches:** file_cluster_4: 7.625, file_cluster_12: 8.746, file_cluster_16: 9.003
- **Magnitude:** 312.1 | **LOC:** 508 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **6**; blast radius 0.991; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (67.8%), Concurrency Surface (formerly Concurrency) (67.8%), Complexity Load (formerly Cognitive Load) (43.1%)
- **Documentation Coverage:** 4.6875% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateFrame` **(Compute Cores)** (Impact: 26.8)
    * *Intent:* /** * Update the frame/animation by a given time. * * @param time Time at which the animation should...
  * `validateRules` **(Stateful Encapsulated Methods)** (Impact: 12.9)
    * *Intent:* /** Check whether the start and end styles match and the time frame is correct. */
  * `extractObjects` **(Stateful Encapsulated Methods)** (Impact: 12.4)
    * *Intent:* /** * Extracts all objects (layer elements and layer child elements) by their provided selectors. */
  * `setStyle` **(Stateful Encapsulated Methods)** (Impact: 10.8)
    * *Intent:* /** Set active style. */
  * `define` **(Callbacks & Closures)** (Impact: 10.6)
    * *Intent:* /** * Define the animation. * * @param definition Definition (i.e. `AnimationRule` array) * @returns...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 41 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 133
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 51`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 23`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.991
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.002304
  * `Imports (Out-Degree: 8):` animation-layer.directive, calculations, parser, types, types, core
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `devtools/projects/ng-devtools-backend/src/lib/hooks/capture.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.072)
- **Top Global Matches:** file_cluster_5: 9.072, file_cluster_12: 9.279, file_cluster_4: 10.328
- **Magnitude:** 308.62 | **LOC:** 388 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.176; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.6%), Complexity Load (formerly Cognitive Load) (53.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getHooks` **(Compute Cores)** (Impact: 31.9)
  * `prepareInitialFrame` **(Callbacks & Closures)** (Impact: 18.1)
  * `traverse` **(Compute Cores)** (Impact: 17.5)
  * `insertOrMerge` **(Defensive Guards)** (Impact: 17.0)
  * `insertElementProfile` **(Many-Argument Workhorses)** (Impact: 15.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 30 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 101
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 41`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.176
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000874
  * `Imports (Out-Degree: 8):` , protocol, highlighter, interfaces, utils, hooks, profiler
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `vscode-ng-language-service/server/src/session.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.807)
- **Top Global Matches:** file_cluster_15: 6.807, file_cluster_16: 6.813, file_cluster_12: 7.716
- **Magnitude:** 295.4 | **LOC:** 809 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **25**; blast radius 1.158; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (80.1%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (59.9%), Guard Balance (formerly Safety Score) (54.0%)
- **Documentation Coverage:** 55.8824% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onDidOpenTextDocument` **(Defensive Guards)** (Impact: 24.5)
  * `handleProjectServiceEvent` **(Stateful Encapsulated Methods)** (Impact: 19.6)
    * *Intent:* /** * An event handler that gets invoked whenever the program changes and * TS ProjectService sends ...
  * `sendPendingDiagnostics` **(Stateful Encapsulated Methods)** (Impact: 17.8)
    * *Intent:* /** * Execute diagnostics request for each of the specified `files`. * @param files files to be chec...
  * `createProjectService` **(I/O & Config Routines)** (Impact: 12.7)
  * `onDidChangeTextDocument` **(Stateful Encapsulated Methods)** (Impact: 12.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 16 instances
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 77`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 28`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 14`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.158
  * `Betweenness (structural):` 2.1e-05 | `Closeness (structural):` 0.003802
  * `Imports (Out-Degree: 21):` notifications, requests, config, diagnostic, code_actions, code_lens, completions, definitions...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `adev/src/app/features/update/update.component.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.082)
- **Top Global Matches:** file_cluster_10: 5.082, file_cluster_13: 8.036, file_cluster_2: 8.051
- **Magnitude:** 288.21 | **LOC:** 95 | **CtrlFlow:** 9.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.157; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (55.5%), Guard Balance (formerly Safety Score) (37.3%), Mutation Surface (formerly State Flux) (25.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Async & Concurrency (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Async & Concurrency `concurrency: 7`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.157
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` recommendations, update.component, http, testing, testing, platform-browser, router
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `devtools/projects/ng-devtools/src/lib/devtools-tabs/injector-tree/injector-tree-fns.spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.335)
- **Top Global Matches:** file_cluster_2: 3.335, file_cluster_17: 5.206, file_cluster_13: 6.167
- **Magnitude:** 252.44 | **LOC:** 11684 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 75.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.157; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (49.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.8%), Mutation Surface (formerly State Flux) (8.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (2.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 876`, Calls & Signatures With Arguments `args: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 5`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 64`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.157
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` protocol, injector-tree-fns
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `adev/src/app/features/update/recommendations.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.874)
- **Top Global Matches:** file_cluster_2: 2.874, file_cluster_17: 5.255, file_cluster_13: 6.525
- **Magnitude:** 250.88 | **LOC:** 2916 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 0.326; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (21.2%), Complexity Load (formerly Cognitive Load) (5.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (5.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (4.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.326
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000913
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `adev/src/content/examples/v21-game-world/e2e/src/app.e2e-spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.515)
- **Top Global Matches:** file_cluster_10: 7.515, file_cluster_11: 7.788, file_cluster_2: 9.053
- **Magnitude:** 246.66 | **LOC:** 173 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.157; role: Isolated/Orphan
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (46.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getCharacterPosition` **(Interface Declarations)** (Impact: 1.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 28 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 222
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* Async & Concurrency `concurrency: 82`, Imports & Includes `import: 1`
* *Defense:* Test Assertions `test: 30`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.157
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` protractor
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `devtools/projects/ng-devtools-backend/src/lib/client-event-subscribers.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.564)
- **Top Global Matches:** file_cluster_12: 7.564, file_cluster_5: 8.805, file_cluster_10: 9.848
- **Magnitude:** 240.48 | **LOC:** 689 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **17**; blast radius 0.378; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (81.7%), Guard Balance (formerly Safety Score) (56.7%), Connectivity (formerly Api Exposure) (46.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (29.1%)
- **Documentation Coverage:** 94.5946% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getTransferStateCallback` **(Defensive Guards)** (Impact: 17.4)
  * `getLatestComponentExplorerViewCallback` **(Compute Cores)** (Impact: 15.0)
  * `subscribeToClientEvents` **(Compute Cores)** (Impact: 13.4)
  * `getInjectorProvidersCallback` **(Callbacks & Closures)** (Impact: 12.5)
  * `logProvider` **(Compute Cores)** (Impact: 12.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 74`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 17`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.378
  * `Betweenness (structural):` 1.4e-05 | `Closeness (structural):` 0.001081
  * `Imports (Out-Degree: 17):` protocol, shared-utils, component-inspector, component-tree, highlighter, hooks, capture, hooks...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `vscode-ng-language-service/server/src/handlers/document_symbols.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.66)
- **Top Global Matches:** file_cluster_8: 8.66, file_cluster_3: 15.32, file_cluster_6: 21.137
- **Magnitude:** 238.92 | **LOC:** 441 | **CtrlFlow:** 29.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 0.204; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (92.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.5%), Concurrency Surface (formerly Concurrency) (21.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `filterNavigationItem` **(Many-Argument Workhorses)** (Impact: 44.0)
    * *Intent:* /** * Filters a single NavigationTree item. * - If it's a class with a template, return the class no...
  * `scriptElementKindToSymbolKind` **(Compute Cores)** (Impact: 40.9)
    * *Intent:* /** * Maps TypeScript's ScriptElementKind to LSP SymbolKind. */
  * `onDocumentSymbol` **(Many-Argument Workhorses)** (Impact: 33.3)
    * *Intent:* /** * Handles textDocument/documentSymbol requests. * * Returns a hierarchical list of symbols in th...
  * `mergeTemplateSymbolsIntoClass` **(Many-Argument Workhorses)** (Impact: 28.4)
    * *Intent:* /** * Merges Angular template symbols into the component class in the TypeScript symbol tree. * This...
  * `filterNavigationTreeToTemplateClasses` **(Many-Argument Workhorses)** (Impact: 17.6)
    * *Intent:* /** * Filters the TypeScript NavigationTree to only include classes that have Angular templates. * T...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 78`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 13`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.204
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001967
  * `Imports (Out-Degree: 3):` config, session, utils, api, tsserverlibrary, vscode-languageserver
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `devtools/projects/ng-devtools-backend/src/lib/highlighter.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.603)
- **Top Global Matches:** file_cluster_12: 7.603, file_cluster_9: 8.282, file_cluster_15: 8.55
- **Magnitude:** 238.44 | **LOC:** 285 | **CtrlFlow:** 25.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **3**; blast radius 0.547; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (77.3%), Guard Balance (formerly Safety Score) (66.5%), Connectivity (formerly Api Exposure) (52.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addHighlightForElement` **(Many-Argument Workhorses)** (Impact: 27.9)
  * `highlightHydrationElement` **(Defensive Guards)** (Impact: 23.2)
  * `positionOverlayContent` **(Many-Argument Workhorses)** (Impact: 22.1)
  * `createOverlaySvgElement` **(Generic / Templated Code)** (Impact: 10.7)
  * `findComponentAndHost` **(Compute Cores)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 94
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 46`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.547
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.002779
  * `Imports (Out-Degree: 2):` protocol, ng-debug-api, core
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `adev/src/content/examples/animations/e2e/src/app.e2e-spec.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.091)
- **Top Global Matches:** file_cluster_10: 6.091, file_cluster_2: 9.53, file_cluster_13: 9.672
- **Magnitude:** 228.3 | **LOC:** 308 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.157; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (41.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `newPageSleepFor` **(Callbacks & Closures)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 20 instances
* *Async & Concurrency (weighted view):* 218
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 141`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 17`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Async & Concurrency `concurrency: 118`, Imports & Includes `import: 11`
* *Defense:* Test Assertions `test: 51`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.157
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` auto.po, enter-leave.po, filter-stagger.po, hero-groups, open-close.po, querying.po, status-slider.po, toggle.po...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `devtools/projects/ng-devtools/src/lib/devtools-tabs/injector-tree/injector-tree-fns.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.029)
- **Top Global Matches:** file_cluster_4: 8.029, file_cluster_12: 9.356, file_cluster_10: 11.058
- **Magnitude:** 222.9 | **LOC:** 359 | **CtrlFlow:** 20.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 0.239; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Connectivity (formerly Api Exposure) (62.1%), Guard Balance (formerly Safety Score) (57.8%), Complexity Load (formerly Cognitive Load) (40.4%)
- **Documentation Coverage:** 74.1935% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `areInjectorTreesEqual` **(Defensive Guards)** (Impact: 33.0)
    * *Intent:* /** Returns whether injector trees (InjectorTreeNodes with children) are equal. */
  * `areInjectorTreeNodesEqual` **(Defensive Guards)** (Impact: 15.9)
    * *Intent:* /** Returns whether InjectorTreeNodes are equal (excl. children comparison). */
  * `transformInjectorResolutionPathsIntoTree` **(Compute Cores)** (Impact: 14.9)
  * `d3InjectorTreeNodeModifier` **(Defensive Guards)** (Impact: 10.8)
  * `d3InjectorTreeLinkModifier` **(Defensive Guards)** (Impact: 9.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.239
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001045
  * `Imports (Out-Degree: 3):` protocol, tree-visualizer, tree-visualizer.component
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `adev/src/content/tutorials/first-app/steps/11-details-page/src/app/housing-location/housing-location.ts` (TYPESCRIPT) | Magnitude: 17.46 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Variable Declarations (core_var_decl: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), snake_case Names (design_snake_case: 5)
- `devtools/projects/ng-devtools/src/lib/devtools-tabs/directive-explorer/directive-forest/filter/filter.component.ts` (TYPESCRIPT) | Magnitude: 18.3 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Variable Declarations (core_var_decl: 13), Calls & Signatures With Arguments (args: 8)
- `devtools/projects/ng-devtools/src/lib/shared/signal-graph/signal-graph-types.ts` (TYPESCRIPT) | Magnitude: 22.5 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Space Indentation (indent_spaces: 13), Documentation Blocks (doc: 10), Public / Exported Surface (api: 7)
- `devtools/projects/ng-devtools/src/lib/shared/object-tree-explorer/object-tree-explorer.component.ts` (TYPESCRIPT) | Magnitude: 10.28 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Variable Declarations (core_var_decl: 11), camelCase Names (design_camel_case: 10)
- `adev/src/app/editor/terminal/terminal.component.spec.ts` (TYPESCRIPT) | Magnitude: 47.12 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Async & Concurrency (concurrency: 15), Calls & Signatures With Arguments (args: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `adev/shared-docs/pipeline/tutorials/playground_index.mts` (TYPESCRIPT) | Magnitude: 19.14 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Async & Concurrency (concurrency: 10), Imports & Includes (import: 7)
- `adev/shared-docs/styles/docs/_alert.scss` (CSS) | Magnitude: 1.85 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 102), Public / Exported Surface (api: 20), Closures & Lambdas (closures: 13), Class / Struct Declarations (class_start: 12)
- `adev/shared-docs/styles/_split.scss` (CSS) | Magnitude: 0.77 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Class / Struct Declarations (class_start: 10), Closures & Lambdas (closures: 3), Immutability (const/readonly/final) (immutability_locks: 3)
- `adev/src/app/features/references/api-reference-details-page/api-reference-details-page.component.spec.ts` (TYPESCRIPT) | Magnitude: 17.16 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 8)
- `devtools/projects/ng-devtools/src/lib/shared/split/responsive-split.directive.ts` (TYPESCRIPT) | Magnitude: 19.82 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 12), Private Scope (private/static/_name) (encapsulation: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `adev/src/app/features/references/helpers/manifest.helper.ts` (TYPESCRIPT) | Magnitude: 21.26 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Calls & Signatures With Arguments (args: 6), Imports & Includes (import: 6)
- `modules/playground/src/hello_world/main.ts` (TYPESCRIPT) | Magnitude: 11.28 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Class / Struct Declarations (class_start: 4), Public / Exported Surface (api: 4)
- `adev/src/app/features/docs/docs.component.spec.ts` (TYPESCRIPT) | Magnitude: 11.94 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 6), Test Assertions (test: 4)
- `adev/shared-docs/components/search-dialog/search-dialog.component.ts` (TYPESCRIPT) | Magnitude: 23.9 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 14), Imports & Includes (import: 13)
- `devtools/projects/ng-devtools/src/lib/shared/split/responsive-split.directive.spec.ts` (TYPESCRIPT) | Magnitude: 25.9 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Calls & Signatures With Arguments (args: 14), Function Declarations (func_start: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `tools/saucelabs-daemon/background-service/ipc.ts` (TYPESCRIPT) | Magnitude: 0.03 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Calls & Signatures With Arguments (args: 8), Private Scope (private/static/_name) (encapsulation: 7)
- `integration/animations/e2e/src/animations.e2e-spec.ts` (TYPESCRIPT) | Magnitude: 518.72 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Async & Concurrency (concurrency: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Calls & Signatures With Arguments (args: 15)
- `devtools/projects/ng-devtools/src/lib/devtools-tabs/directive-explorer/property-pane/property-view/property-view-body/prop-actions-menu/prop-actions-menu.component.ts` (TYPESCRIPT) | Magnitude: 61.88 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 143), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Variable Declarations (core_var_decl: 26), Private Scope (private/static/_name) (encapsulation: 19)
- `vscode-ng-language-service/server/src/tests/config_spec.ts` (TYPESCRIPT) | Magnitude: 89.62 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 96), Variable Declarations (core_var_decl: 18), Test Assertions (test: 17), snake_case Names (design_snake_case: 16)
- `devtools/projects/ng-devtools/src/lib/shared/signal-details/signal-details.component.ts` (TYPESCRIPT) | Magnitude: 16.46 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Variable Declarations (core_var_decl: 21), Private Scope (private/static/_name) (encapsulation: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `adev/src/app/app.component.html` (HTML) | Magnitude: 19.56 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7), Class / Struct Declarations (class_start: 6)
- `modules/benchmarks/src/tree/baseline/index.html` (HTML) | Magnitude: 44.01 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7)
- `adev/src/content/examples/dynamic-form/src/app/question.service.ts` (TYPESCRIPT) | Magnitude: 6.34 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Imports & Includes (import: 5), Calls & Signatures With Arguments (args: 2)
- `devtools/projects/shell-browser/src/index.html` (HTML) | Magnitude: 25.02 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9), File & Network I/O (io: 5)
- `adev/src/content/tutorials/learn-angular/steps/12-enable-routing/src/app/app.ts` (TYPESCRIPT) | Magnitude: 16.28 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Imports & Includes (import: 2), Variable Declarations (core_var_decl: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `integration/platform-server/projects/ngmodule/src/main.ts` (TYPESCRIPT) | Magnitude: 12.6 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Imports & Includes (import: 2), Calls & Signatures With Arguments (args: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `devtools/projects/ng-devtools/src/lib/devtools-tabs/profiler/recording-timeline/recording-visualizer/recording-visualizer.component.ts` (TYPESCRIPT) | Magnitude: 5.48 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Imports & Includes (import: 11), Immutability (const/readonly/final) (immutability_locks: 9)
- `devtools/projects/ng-devtools/src/lib/devtools-tabs/profiler/recording-timeline/recording-visualizer/flamegraph-visualizer/flamegraph-visualizer.component.ts` (TYPESCRIPT) | Magnitude: 9.32 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 9), Imports & Includes (import: 7)
- `vscode-ng-language-service/server/src/session.ts` (TYPESCRIPT) | Magnitude: 295.4 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 527), Structural Keywords (return/def/void/export) (structural_boundaries: 119), Branches & Conditionals (branch: 77), Calls & Signatures With Arguments (args: 64)
- `devtools/projects/ng-devtools/src/lib/devtools-tabs/directive-explorer/directive-forest/directive-forest.component.ts` (TYPESCRIPT) | Magnitude: 166.92 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 316), Variable Declarations (core_var_decl: 74), Structural Keywords (return/def/void/export) (structural_boundaries: 69), camelCase Names (design_camel_case: 47)
- `vscode-ng-language-service/server/src/utils.ts` (TYPESCRIPT) | Magnitude: 116.48 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 148), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Calls & Signatures With Arguments (args: 23), Function Declarations (func_start: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `packages.bzl` (PYTHON) | Magnitude: 23.88 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 64), State Mutation (state_mutation: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Variable Declarations (core_var_decl: 6)
- `adev/shared-docs/services/navigation-state.service.ts` (TYPESCRIPT) | Magnitude: 83.04 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Calls & Signatures With Arguments (args: 14), Variable Declarations (core_var_decl: 14)
- `devtools/projects/ng-devtools/src/lib/devtools-tabs/profiler/recording-timeline/frame-selector/frame-selector.component.ts` (TYPESCRIPT) | Magnitude: 132.78 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 207), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Variable Declarations (core_var_decl: 43), Calls & Signatures With Arguments (args: 30)
- `adev/shared-docs/components/cookie-popup/cookie-popup.component.ts` (TYPESCRIPT) | Magnitude: 18.56 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Defensive Checks (assert/try/guards) (safety: 6), Public / Exported Surface (api: 4)
- `adev/src/app/core/services/header.service.ts` (TYPESCRIPT) | Magnitude: 8.56 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Variable Declarations (core_var_decl: 4), Documentation Blocks (doc: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `adev/shared-docs/providers/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `adev/shared-docs/utils/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `adev/shared-docs/index.ts` (TYPESCRIPT) | Magnitude: 22.16 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 8), Imports & Includes (import: 8)
- `adev/shared-docs/interfaces/index.ts` (TYPESCRIPT) | Magnitude: 23.68 | Delta: **0.157** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 9), Imports & Includes (import: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `adev/src/content/examples/aria/accordion/src/disabled-focusable/basic/app/app.ts` (TYPESCRIPT) | Magnitude: 16.28 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Imports & Includes (import: 2), Class / Struct Declarations (class_start: 1)
- `adev/src/content/examples/aria/accordion/src/disabled-focusable/material/app/app.ts` (TYPESCRIPT) | Magnitude: 16.28 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Imports & Includes (import: 2), Class / Struct Declarations (class_start: 1)
- `adev/src/content/examples/aria/accordion/src/disabled-focusable/retro/app/app.ts` (TYPESCRIPT) | Magnitude: 16.28 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Imports & Includes (import: 2), Class / Struct Declarations (class_start: 1)
- `adev/src/content/examples/aria/accordion/src/multi-expansion/basic/app/app.ts` (TYPESCRIPT) | Magnitude: 16.28 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Imports & Includes (import: 2), Class / Struct Declarations (class_start: 1)
- `adev/src/content/examples/aria/accordion/src/multi-expansion/material/app/app.ts` (TYPESCRIPT) | Magnitude: 16.28 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Imports & Includes (import: 2), Class / Struct Declarations (class_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `vscode-ng-language-service/server/src/handlers/inlay_hints.ts` (TYPESCRIPT) | Magnitude: 185.34 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 222), Variable Declarations (core_var_decl: 41), Branches & Conditionals (branch: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 32)
- `vscode-ng-language-service/server/src/handlers/completions.ts` (TYPESCRIPT) | Magnitude: 160.94 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 247), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Branches & Conditionals (branch: 52), Variable Declarations (core_var_decl: 44)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `devtools/projects/ng-devtools/src/lib/shared/object-tree-explorer/property-editor/property-editor.component.ts` (TYPESCRIPT) | Magnitude: 30.84 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 13), Calls & Signatures With Arguments (args: 10)
- `devtools/projects/ng-devtools/src/lib/devtools-tabs/directive-explorer/signal-graph-manager/signal-graph-manager.spec.ts` (TYPESCRIPT) | Magnitude: 21.0 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Test Assertions (test: 14), Calls & Signatures With Arguments (args: 12)
- `devtools/projects/ng-devtools/src/lib/shared/utils/debouncer.ts` (TYPESCRIPT) | Magnitude: 17.98 | Delta: **0.155** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Calls & Signatures With Arguments (args: 4), Documentation Blocks (doc: 4)
- `devtools/projects/ng-devtools-backend/src/lib/hooks/identity-tracker.ts` (TYPESCRIPT) | Magnitude: 76.66 | Delta: **0.179** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 95), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Calls & Signatures With Arguments (args: 18), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `scripts/ci/create-package-archives.sh` (SHELL) | Magnitude: 2.3 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 17), Variable Declarations (core_var_decl: 9), camelCase Names (design_camel_case: 9), Space Indentation (indent_spaces: 8)
- `devtools/src/app/demo-app/todo/routes/routes.component.ts` (TYPESCRIPT) | Magnitude: 23.4 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 18), Math & Scientific Calls (scientific: 12)
- `devtools/projects/ng-devtools-backend/src/lib/state-serializer/object-utils.ts` (TYPESCRIPT) | Magnitude: 17.22 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 7), camelCase Names (design_camel_case: 5)
- `modules/benchmarks/e2e_test.bzl` (PYTHON) | Magnitude: 7.72 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 12), State Mutation (state_mutation: 3)
- `devtools/projects/ng-devtools/src/lib/devtools-tabs/profiler/recording-timeline/visualizer-controls/visualizer-controls.component.scss` (CSS) | Magnitude: 0.79 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), UI Components (ui_framework: 6), Class / Struct Declarations (class_start: 5), Closures & Lambdas (closures: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `adev/shared-docs/pipeline/tutorials/metadata.mts` (TYPESCRIPT) | Magnitude: 37.5 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 8), Branches & Conditionals (branch: 7)
- `adev/shared-docs/pipeline/shared/linking.mts` (TYPESCRIPT) | Magnitude: 36.38 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Branches & Conditionals (branch: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Variable Declarations (core_var_decl: 8)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `.github/workflows/pr.yml` -> Churn: **88.75%** | Cog Load: 7.1649% | Debt: 99.9999%
- `.github/workflows/ci.yml` -> Churn: **88.45%** | Cog Load: 5.7768% | Debt: 99.9842%
- `.github/workflows/perf.yml` -> Churn: **84.38%** | Cog Load: 0.0% | Debt: 99.9447%
- `.github/actions/deploy-docs-site/main.js` -> Churn: **69.09%** | Cog Load: 87.8725% | Debt: 31.4085%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `.github/actions/deploy-docs-site/main.js` -> **Angular Robot** (92.3% isolated ownership) | Magnitude: 30144.54
- `integration/animations/e2e/src/animations.e2e-spec.ts` -> **Jessica Janiuk** (100.0% isolated ownership) | Magnitude: 518.72
- `devtools/projects/ng-devtools/src/lib/shared/split/split.component.ts` -> **hawkgs** (100.0% isolated ownership) | Magnitude: 432.2
- `devtools/projects/ng-devtools/src/lib/shared/signals-visualizer/signals-visualizer.ts` -> **hawkgs** (100.0% isolated ownership) | Magnitude: 410.38
- `devtools/projects/ng-devtools-backend/src/lib/hooks/capture.ts` -> **hawkgs** (100.0% isolated ownership) | Magnitude: 308.62

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `adev/shared-docs/pipeline/shared/marked/parse.mts` -> **Severity: 0.012** (Bridge: 0.0001 * Flux: 100.0%)
- `devtools/projects/ng-devtools/src/lib/devtools-tabs/devtools-tabs.component.ts` -> **Severity: 0.009** (Bridge: 0.0001 * Flux: 94.2394%)
- `adev/shared-docs/pipeline/api-gen/rendering/transforms/jsdoc-transforms.mts` -> **Severity: 0.006** (Bridge: 0.0001 * Flux: 91.0447%)
- `adev/src/app/editor/code-editor/code-mirror-editor.service.ts` -> **Severity: 0.005** (Bridge: 0.0 * Flux: 95.5818%)
- `devtools/projects/ng-devtools/src/lib/devtools-tabs/directive-explorer/directive-explorer.component.ts` -> **Severity: 0.004** (Bridge: 0.0001 * Flux: 85.1213%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `devtools/projects/protocol/src/lib/priority-aware-message-bus.ts` -> **Severity: 0.827** (Embedded: 0.0135 * Error Risk: 61.2467%)
- `devtools/projects/protocol/src/lib/message-bus.ts` -> **Severity: 0.703** (Embedded: 0.0135 * Error Risk: 51.9989%)
- `devtools/projects/protocol/src/lib/messages.ts` -> **Severity: 0.688** (Embedded: 0.0135 * Error Risk: 50.8996%)
- `adev/shared-docs/utils/navigation.utils.ts` -> **Severity: 0.545** (Embedded: 0.0096 * Error Risk: 56.7855%)
- `modules/benchmarks/src/util.ts` -> **Severity: 0.533** (Embedded: 0.0068 * Error Risk: 78.6111%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `devtools/projects/protocol/src/lib/message-bus.ts` -> **Severity: 398.925** (Blast Radius: 5.319 * Doc Risk: 75.0%)
- `devtools/projects/protocol/src/lib/priority-aware-message-bus.ts` -> **Severity: 376.4** (Blast Radius: 3.764 * Doc Risk: 100.0%)
- `modules/benchmarks/src/util.ts` -> **Severity: 331.075** (Blast Radius: 4.514 * Doc Risk: 73.344%)
- `modules/utilities/e2e_util.ts` -> **Severity: 174.35** (Blast Radius: 3.487 * Doc Risk: 50.0%)
- `modules/utilities/perf_util.ts` -> **Severity: 152.1** (Blast Radius: 2.028 * Doc Risk: 75.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 520 literal sites + 10 sites through wrappers = 530

- `logToConsole` (function, debug_prints, primitive): 4 call sites in 1 files -- `devtools/projects/ng-devtools-backend/src/lib/component-tree/component-tree.ts`
- `execTimed` (function, debug_prints, primitive): 2 call sites in 1 files -- `modules/benchmarks/src/expanding_rows/benchmark.ts`
- `issueCommand` (function, debug_prints, primitive): 2 call sites in 1 files -- `.github/actions/deploy-docs-site/main.js`
- `createReleaseBranch` (function, debug_prints, primitive): 1 call sites in 1 files -- `vscode-ng-language-service/tools/release.mts`
- `installDependencies` (function, debug_prints, primitive): 1 call sites in 1 files -- `vscode-ng-language-service/tools/release.mts`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 22364 call pairs -- scoped 21.1%, unique 0.0%, ambiguous 11.7%, external 67.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 15805 | 21.1% | 0.0% | 12.4% | 66.5% |
| javascript | 6156 | 21.8% | 0.0% | 10.7% | 67.5% |
| python | 309 | 3.2% | 0.0% | 2.3% | 94.5% |
| shell | 90 | 22.2% | 1.1% | 0.0% | 76.7% |
| html | 4 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1021 source files by call graph, 0 headers by include count, 2917 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `adev/src/app/editor/preview/preview.component.spec.ts` | 136 | 1 | 0 |
| `adev/shared-docs/directives/search-item/search-item.directive.ts` | 31 | 31 | 1 |
| `adev/shared-docs/pipeline/shared/marked/parse.mts` | 23 | 3 | 5 |
| `vscode-ng-language-service/server/src/utils.ts` | 18 (+17 possible) | 33 | 34 |
| `adev/shared-docs/testing/testing-helper.ts` | 16 (+26 possible) | 21 | 9 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @angular/core | 925 | 981 | 0 |
| @angular/platform-browser | 203 | 219 | 0 |
| @angular/router | 154 | 166 | 0 |
| @angular/common | 114 | 138 | 0 |
| @angular/aria | 111 | 142 | 0 |
| @angular/cdk | 106 | 122 | 0 |
| protractor | 78 | 78 | 0 |
| @angular/forms | 77 | 84 | 0 |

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
