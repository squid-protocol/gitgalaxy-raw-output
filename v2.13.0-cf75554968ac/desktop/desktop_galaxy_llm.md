# ARCHITECTURAL_BRIEF: desktop
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/desktop/desktop.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1264 analyzed artifact(s), 133269 LOC.
- **Load-bearing artifact:** `app/src/models/repository.ts` -- 213 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `app/src/ui/app.tsx` -- pulls in 153 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `app/.npmrc` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 2390 |
| Analyzed Artifacts (Scanned) | 1264 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1126 |
| Total LOC | 133269 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 52.9% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4889 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2026 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 20.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 6.2078 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 98 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 988 | 120258 | 78.2% |
| CSS | 176 | 10894 | 13.9% |
| MARKDOWN | 33 | 0 | 2.6% |
| XML | 24 | 25 | 1.9% |
| YAML | 12 | 620 | 0.9% |
| SHELL | 10 | 211 | 0.8% |
| JAVASCRIPT | 9 | 1005 | 0.7% |
| PLAINTEXT | 5 | 1 | 0.4% |
| JSON | 5 | 240 | 0.4% |
| HTML | 1 | 10 | 0.1% |
| BATCH | 1 | 5 | 0.1% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 1263 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 21%, Data / Markup / Trivial 17%, Callbacks & Closures Files 15%, Large Core Modules (3) 11%, Compute Cores Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1221 | 96.6% |
| Unknown | 1 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 37 | 2.9% |
| Static: Minified & Vendor Opaque Mass | 5 | 0.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1126*

**Composition by Extension & Reason:**
- `no_extension`: 390x Unsupported Format (.undeterminable), 354x Excluded (Binary Format Detected), 126x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 54x Excluded (ignored directory: docs), 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Excluded (ignored directory: vendor)
- `.ts`: 27x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 13x Excluded (ignored directory: vendor), 1x Excluded (Saturation: Line 82 exceeds 500 chars)
- `.json`: 8x Excluded (ignored directory: vendor), 3x Excluded (ignored directory: .vscode), 1x Excluded (Massive Static Asset Blob: 4781 LOC)
- `.png`: 11x Excluded (Explicitly Denied Extension: '.png')
- `.h`: 7x Excluded (ignored directory: vendor)
- `.yml`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 27 exceeds 500 chars)
- `.lock`: 3x Excluded (ignored directory: vendor), 2x Excluded (Unsupported Extension: '.lock')
- `.gyp`: 4x Excluded (ignored directory: vendor)
- `.c`: 4x Excluded (ignored directory: vendor)
- `.js`: 2x Excluded (ignored directory: vendor), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.sh`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.plist`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cpp`: 3x Excluded (ignored directory: vendor)
- `.car`: 2x Excluded (Unsupported Extension: '.car')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 11.1 | 4.8 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 24.0 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 1.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 11.0 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 21.7 | 20.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 26.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 18.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 23.1 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.9 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 71.6 | 2.3 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 37.6 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 338 | 163 | 1 | `app/test/unit/text-token-parser-test.ts` |
| cleanup | 137 | 74 | 0 | `app/src/ui/lib/tooltip.tsx` |
| guards | 9124 | 620 | 18 | `app/src/lib/stores/app-store.ts` |
| danger | 609 | 233 | 1 | `app/src/lib/api.ts` |
| concurrency | 6347 | 402 | 10 | `app/src/lib/stores/app-store.ts` |
| connectivity | 4811 | 883 | 7 | `app/styles/_variables.scss` |
| io | 307 | 89 | 0 | `app/test/unit/git/commit-test.ts` |
| crypto | 5 | 5 | 0 | `app/src/lib/commit-url.ts` |
| ipc | 7 | 4 | 0 | `app/src/lib/highlighter/worker.ts` |
| time | 109 | 58 | 0 | `app/src/lib/stores/helpers/repository-indicator-updater.ts` |
| serialization | 46 | 27 | 0 | `app/test/unit/accounts-store-test.ts` |
| regex | 440 | 140 | 1 | `app/src/lib/hooks/shell-escape.ts` |
| events | 532 | 92 | 0 | `app/src/main-process/main.ts` |
| tests | 1741 | 127 | 2 | `app/test/unit/git/diff-test.ts` |
| docs | 5099 | 686 | 10 | `app/src/ui/dispatcher/dispatcher.ts` |
| debt | 211 | 83 | 0 | `.github/skills/update-git/trigger-workflow.sh` |
| mutation | 23540 | 900 | 44 | `app/src/lib/stores/app-store.ts` |
| dead_code | 26 | 17 | 0 | `app/test/globals.mts` |
| credential | 4 | 3 | 0 | `.github/skills/update-git/trigger-workflow.sh` |
| threat | 2 | 2 | 0 | `app/app-info.ts` |
| ml_ai | 124 | 49 | 0 | `app/src/lib/format-relative.ts` |
| ui | 9438 | 451 | 20 | `app/src/ui/app.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `app/test/unit/git/commit-test.ts` (Hits: 26)
- `app/test/unit/git/diff-test.ts` (Hits: 20)
- `app/test/unit/parse-files-to-be-overwritten-test.ts` (Hits: 18)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **repository.ts** (`app/src/models/repository.ts`) — 213 inbound connections
2. **index.ts** (`app/src/ui/dialog/index.ts`) — 101 inbound connections
3. **index.ts** (`app/src/ui/dispatcher/index.ts`) — 101 inbound connections
4. **index.ts** (`app/src/ui/octicons/index.ts`) — 99 inbound connections
5. **api.ts** (`app/src/lib/api.ts`) — 94 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **app.tsx** (`app/src/ui/app.tsx`) — 153 outbound dependencies
2. **app-store.ts** (`app/src/lib/stores/app-store.ts`) — 115 outbound dependencies
3. **_ui.scss** (`app/styles/_ui.scss`) — 113 outbound dependencies
4. **index.ts** (`app/src/highlighter/index.ts`) — 61 outbound dependencies
5. **dispatcher.ts** (`app/src/ui/dispatcher/dispatcher.ts`) — 60 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `popupContent` **(Many-Argument Workhorses)** (@ `app/src/ui/app.tsx`) -> Impact: **236.4** | LOC: 1159
- `showTestUI` **(Many-Argument Workhorses)** (@ `app/src/ui/lib/test-ui-components/test-ui-components.ts`) -> Impact: **175.5** | LOC: 468
- `getStates` **(Compute Cores)** (@ `app/src/lib/actions-log-parser/action-log-parser.ts`) -> Impact: **136.9** | LOC: 192
  * *Intent:* /** * Parses the content into ANSII states * * @param content content to parse */
- `buildDefaultMenu` **(Many-Argument Workhorses)** (@ `app/src/main-process/menu/build-default-menu.ts`) -> Impact: **135.4** | LOC: 558
- `getDescriptionForError` **(Compute Cores)** (@ `app/src/lib/git/core.ts`) -> Impact: **116.1** | LOC: 140
- `expandTextDiffHunk` **(Many-Argument Workhorses)** (@ `app/src/ui/diff/text-diff-expansion.ts`) -> Impact: **94.8** | LOC: 231
  * *Intent:* /** * Expands a hunk in a text diff. Returns the new diff with the expanded hunk, * or undefined if anything went wrong. * * @param diff Original text...
- `parseLines` **(Compute Cores)** (@ `app/src/lib/actions-log-parser/action-log-parser.ts`) -> Impact: **81.9** | LOC: 224
  * *Intent:* /** * Parses the content into lines with nodes * * @param content content to parse */
- `getRepositoryMenuBuilder` **(Compute Cores)** (@ `app/src/lib/menu-update.ts`) -> Impact: **80.5** | LOC: 225
- `onMenuEvent` **(Compute Cores)** (@ `app/src/ui/app.tsx`) -> Impact: **79.4** | LOC: 117
- `git` **(Many-Argument Workhorses)** (@ `app/src/lib/git/core.ts`) -> Impact: **75.2** | LOC: 163

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `app/src/lib/stores` | 24 | 7688.58 | 30.39% | 4.82% |
| `app` | 8 | 5103.66 | 4.75% | 0.0% |
| `app/src/lib` | 102 | 4476.06 | 13.55% | 3.21% |
| `app/src/lib/git` | 57 | 4295.14 | 29.16% | 1.77% |
| `app/src/ui/lib` | 79 | 4053.56 | 11.49% | 1.65% |
| `app/test/unit/git` | 35 | 3332.47 | 17.12% | 0.0% |
| `app/test/unit` | 70 | 2417.36 | 3.46% | 0.0% |
| `app/src/ui` | 22 | 2343.8 | 16.79% | 1.59% |
| `app/src/ui/dispatcher` | 3 | 2080.78 | 12.38% | 2.74% |
| `app/src/ui/diff` | 16 | 2041.14 | 8.73% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `app/src/lib/stores/base-store.ts` -> **100.0%** Exposure
- `app/styles/ui/_scroll.scss` -> **99.821%** Exposure
- `.github/ISSUE_TEMPLATE/bug_report.yaml` -> **98.6851%** Exposure
- `app/styles/ui/window/_app-menu-bar.scss` -> **97.0688%** Exposure
- `eslint-rules/no-loosely-typed-webcontents-ipc.js` -> **97.0688%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `app/src/lib/actions-log-parser/action-log-parser.ts` -> **100.0%** Exposure
- `app/src/lib/create-terminal-stream.ts` -> **100.0%** Exposure
- `app/src/lib/git/git-delimiter-parser.ts` -> **100.0%** Exposure
- `app/src/lib/helpers/regex.ts` -> **100.0%** Exposure
- `app/src/lib/helpers/repo-rules.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `.github/workflows/ci.yml` -> **0** Orphaned Functions | **4** Duplicates
- `app/src/lib/stores/base-store.ts` -> **0** Orphaned Functions | **4** Duplicates
- `app/src/ui/history/commit-list.tsx` -> **0** Orphaned Functions | **4** Duplicates
- `app/test/globals.mts` -> **4** Orphaned Functions | **0** Duplicates
- `app/src/lib/actions-log-parser/action-log-parser.ts` -> **3** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `app/app-info.ts` -> **100.0%** Exposure
- `app/src/ui/diff/diff-helpers.tsx` -> **60.18%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1441` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `app/.npmrc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.334
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `app/src/lib/stores/app-store.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.664)
- **Top Global Matches:** file_cluster_15: 7.664, file_cluster_16: 7.763, file_cluster_10: 8.446
- **Magnitude:** 4223.22 | **LOC:** 8730 | **CtrlFlow:** 11.7% | **Authorship Centralization:** 36.8%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **115**; blast radius 0.598; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.6%), Mutation Surface (formerly State Flux) (52.9%)
- **Documentation Coverage:** 60.2076% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_recordCommitStats` **(Many-Argument Workhorses)** (Impact: 49.0)
  * `_undoMultiCommitOperation` **(Many-Argument Workhorses)** (Impact: 44.1)
    * *Intent:* /** This shouldn't be called directly. See `Dispatcher`. */
  * `_mergeBranch` **(Many-Argument Workhorses)** (Impact: 42.0)
  * `onGitStoreUpdated` **(Many-Argument Workhorses)** (Impact: 40.1)
  * `_findPullRequestBranch` **(Many-Argument Workhorses)** (Impact: 33.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 95 instances
* *Amplified Cascading Flux:* 129 instances
* *Async & Concurrency (weighted view):* 1135
* *State Mutation (weighted view):* 486
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 613`, Structural Keywords (return/def/void/export) `structural_boundaries: 1267`, Calls & Signatures With Arguments `args: 594`, Function Declarations `func_start: 356`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 228`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 240`, Async & Concurrency `concurrency: 660`, Imports & Includes `import: 115`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 107`, Documentation Blocks `doc: 144`, Immutability (const/readonly/final) `immutability_locks: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.598
  * `Betweenness (structural):` 0.035607 | `Closeness (structural):` 0.090164
  * `Imports (Out-Degree: 146):` , remote-parsing, account, app-menu, author, banner, branch, branches-tab...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `app/src/ui/dispatcher/dispatcher.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.603)
- **Top Global Matches:** file_cluster_15: 6.603, file_cluster_16: 7.957, file_cluster_11: 8.059
- **Magnitude:** 1773.94 | **LOC:** 4083 | **CtrlFlow:** 8.1% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **92** in-repo importer(s); it depends on **60**; blast radius 4.898; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.1%)
- **Documentation Coverage:** 21.9512% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rebase` **(Many-Argument Workhorses)** (Impact: 37.4)
    * *Intent:* /** Starts a rebase for the given base and target branch */
  * `performRetry` **(Compute Cores)** (Impact: 24.9)
    * *Intent:* /** Perform the given retry action. */
  * `getMultiCommitOperationSuccessBanner` **(Stateful Encapsulated Methods)** (Impact: 24.3)
  * `processMultiCommitOperationRebaseResult` **(Many-Argument Workhorses)** (Impact: 23.8)
    * *Intent:* /** * Processes the multi commit operation result * 1. Completes the operation with banner if succes...
  * `squash` **(Many-Argument Workhorses)** (Impact: 23.4)
    * *Intent:* /** * Starts a squash * * @param toSquash - commits to squash onto another commit * @param squashOnt...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 24 instances
* *Async & Concurrency (weighted view):* 367
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 204`, Structural Keywords (return/def/void/export) `structural_boundaries: 619`, Calls & Signatures With Arguments `args: 293`, Function Declarations `func_start: 276`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 25`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 259`, Async & Concurrency `concurrency: 297`, Imports & Includes `import: 60`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 207`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.898
  * `Betweenness (structural):` 0.027531 | `Closeness (structural):` 0.076893
  * `Imports (Out-Degree: 63):` api, app-shell, app-state, ci-checks, cli-action, custom-integration, drag-and-drop-manager, fatal-error...
  * `Imported By (In-Degree: 92):` (Excluded from Brief to save tokens)

### `app/src/ui/app.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 9.378)
- **Top Global Matches:** file_cluster_16: 9.378, file_cluster_0: 10.258, file_cluster_10: 10.332
- **Magnitude:** 1108.18 | **LOC:** 3761 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 30.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **153**; blast radius 0.356; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (60.2%), Guard Balance (formerly Safety Score) (50.7%), Concurrency Surface (formerly Concurrency) (27.7%)
- **Documentation Coverage:** 88.3871% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `popupContent` **(Many-Argument Workhorses)** (Impact: 236.4)
  * `onMenuEvent` **(Compute Cores)** (Impact: 79.4)
  * `onWindowKeyDown` **(Compute Cores)** (Impact: 35.9)
    * *Intent:* /** * On Windows pressing the Alt key and holding it down should * highlight the application menu. *...
  * `renderRepositoryToolbarButton` **(I/O & Config Routines)** (Impact: 17.9)
  * `renderRepository` **(I/O & Config Routines)** (Impact: 15.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 352`, Structural Keywords (return/def/void/export) `structural_boundaries: 631`, Calls & Signatures With Arguments `args: 175`, Function Declarations `func_start: 148`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 27`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 34`, Imports & Includes `import: 153`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 25`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.356
  * `Betweenness (structural):` 0.000694 | `Closeness (structural):` 0.001582
  * `Imports (Out-Degree: 201):` api, app-shell, app-state, branch, clamp, commit-url, custom-integration, drag-and-drop-manager...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `app/src/lib/stores/git-store.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 8.095)
- **Top Global Matches:** file_cluster_16: 8.095, file_cluster_10: 8.261, file_cluster_15: 8.309
- **Magnitude:** 1056.62 | **LOC:** 1775 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **34**; blast radius 0.822; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (84.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (60.0%)
- **Documentation Coverage:** 29.6875% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `discardChanges` **(Many-Argument Workhorses)** (Impact: 35.2)
  * `loadCommitAndCoAuthors` **(Compute Cores)** (Impact: 28.0)
    * *Intent:* /** * Attempt to restore both the commit message and any co-authors * in it after an undo operation....
  * `fetch` **(Compute Cores)** (Impact: 21.8)
    * *Intent:* /** * Fetch the default, current, and upstream remotes, using the given account for * authentication...
  * `emitUpdatesForChangedTags` **(Stateful Encapsulated Methods)** (Impact: 19.5)
    * *Intent:* /** * Calculates the commits that have changed based on the changes in existing tags * to emit the c...
  * `loadLocalCommits` **(Callbacks & Closures)** (Impact: 16.3)
    * *Intent:* /** * Load local commits into memory for the current repository. * * @param branch The branch to que...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 35 instances
* *Amplified Cascading Flux:* 76 instances
* *Async & Concurrency (weighted view):* 319
* *State Mutation (weighted view):* 244
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 145`, Structural Keywords (return/def/void/export) `structural_boundaries: 274`, Calls & Signatures With Arguments `args: 121`, Function Declarations `func_start: 71`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 92`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 61`, Async & Concurrency `concurrency: 144`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 51`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.822
  * `Betweenness (structural):` 0.004169 | `Closeness (structural):` 0.086937
  * `Imports (Out-Degree: 52):` git, author, branch, commit, commit-message, diff, git-author, progress...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `app/src/ui/diff/side-by-side-diff.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.478)
- **Top Global Matches:** file_cluster_16: 7.478, file_cluster_15: 7.774, file_cluster_10: 8.575
- **Magnitude:** 970.4 | **LOC:** 2151 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **19**; blast radius 0.354; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.6%), Complexity Load (formerly Cognitive Load) (23.9%)
- **Documentation Coverage:** 87.9121% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getModifiedRows` **(Many-Argument Workhorses)** (Impact: 31.2)
  * `getDiffRowsFromHunk` **(Many-Argument Workhorses)** (Impact: 28.4)
    * *Intent:* /** * Returns an array of rows with the needed data to render a side-by-side diff * with them. * * I...
  * `getDiscardLabel` **(Stateful Encapsulated Methods)** (Impact: 23.5)
  * `onDocumentSelectionChange` **(Compute Cores)** (Impact: 22.0)
  * `onUpdateSelection` **(Compute Cores)** (Impact: 22.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 85 instances
* *State Mutation (weighted view):* 277
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 234`, Structural Keywords (return/def/void/export) `structural_boundaries: 248`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 82`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 107`
* *Architecture:* Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 34`, Immutability (const/readonly/final) `immutability_locks: 29`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.354
  * `Betweenness (structural):` 0.000244 | `Closeness (structural):` 0.003526
  * `Imports (Out-Degree: 14):` fatal-error, types, menu-item, diff, aria-live-container, diff-contents-warning, diff-explorer, diff-helpers...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `app/src/lib/api.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.167)
- **Top Global Matches:** file_cluster_0: 8.167, file_cluster_15: 8.916, file_cluster_12: 9.341
- **Magnitude:** 779.8 | **LOC:** 2486 | **CtrlFlow:** 9.0% | **Authorship Centralization:** 88.9%
- **Blast Radius:** changing it is visible to **94** in-repo importer(s); it depends on **10**; blast radius 22.185; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Concurrency Surface (formerly Concurrency) (99.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (52.0%), Guard Balance (formerly Safety Score) (45.1%)
- **Documentation Coverage:** 14.7287% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `copilotRequest` **(Many-Argument Workhorses)** (Impact: 47.1)
    * *Intent:* /** * Make an authenticated request to the client's Copilot endpoint with its * token. Used for Copi...
  * `fetchAll` **(Stateful Encapsulated Methods)** (Impact: 20.4)
    * *Intent:* /** * Authenticated requests to a paginating resource such as issues. * * Follows the GitHub API hyp...
  * `isGitHubHost` **(Defensive Guards)** (Impact: 15.6)
    * *Intent:* /** * Attempts to determine whether or not the url belongs to a GitHub host. * * This is a best-effo...
  * `ghRequest` **(Stateful Encapsulated Methods)** (Impact: 15.4)
    * *Intent:* /** * Make an authenticated request to the client's endpoint with its token. * Used for GitHub API r...
  * `streamUserRepositories` **(Defensive Guards)** (Impact: 13.6)
    * *Intent:* /** * Fetch all repos a user has access to in a streaming fashion. The callback * will be called for...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 13 instances
* *Async & Concurrency (weighted view):* 197
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 116`, Structural Keywords (return/def/void/export) `structural_boundaries: 367`, Calls & Signatures With Arguments `args: 90`, Function Declarations `func_start: 71`, Class / Struct Declarations `class_start: 47`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 15`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 99`, Async & Concurrency `concurrency: 177`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 97`, Documentation Blocks `doc: 123`, Immutability (const/readonly/final) `immutability_locks: 161`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 22.185
  * `Betweenness (structural):` 0.028559 | `Closeness (structural):` 0.161744
  * `Imports (Out-Degree: 9):` account, bypass-push-protection-dialog, copilot-commit-message, copilot-error, endpoint-capabilities, http, http-status-code, remote-parsing...
  * `Imported By (In-Degree: 94):` (Excluded from Brief to save tokens)

### `app/src/ui/lib/list/list.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.228)
- **Top Global Matches:** file_cluster_4: 7.228, file_cluster_12: 9.9, file_cluster_16: 10.549
- **Magnitude:** 741.36 | **LOC:** 1758 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **15**; blast radius 1.311; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (79.3%), Guard Balance (formerly Safety Score) (55.3%), Concurrency Surface (formerly Concurrency) (19.5%)
- **Documentation Coverage:** 86.8852% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onKeyDown` **(Compute Cores)** (Impact: 73.6)
  * `onRowMouseDown` **(Many-Argument Workhorses)** (Impact: 62.2)
  * `getRowRenderer` **(Compute Cores)** (Impact: 28.6)
  * `onRowMouseUp` **(Compute Cores)** (Impact: 28.0)
  * `componentDidUpdate` **(Many-Argument Workhorses)** (Impact: 27.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 42 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 132
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 239`, Structural Keywords (return/def/void/export) `structural_boundaries: 156`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 48`
* *Architecture:* Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 56`, Immutability (const/readonly/final) `immutability_locks: 51`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.311
  * `Betweenness (structural):` 0.005082 | `Closeness (structural):` 0.066877
  * `Imports (Out-Degree: 10):` equality, non-fatal-exception, range, drag-drop, focus-container, id-pool, list-item-insertion-overlay, list-row...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `app/src/ui/lib/list/section-list.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.312)
- **Top Global Matches:** file_cluster_4: 8.312, file_cluster_12: 8.387, file_cluster_16: 9.102
- **Magnitude:** 733.52 | **LOC:** 1783 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **14**; blast radius 0.435; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (79.9%), Guard Balance (formerly Safety Score) (55.2%), Concurrency Surface (formerly Concurrency) (19.2%)
- **Documentation Coverage:** 89.0411% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onRowMouseDown` **(Many-Argument Workhorses)** (Impact: 60.6)
  * `onKeyDown` **(Compute Cores)** (Impact: 46.9)
  * `componentDidUpdate` **(Many-Argument Workhorses)** (Impact: 27.3)
  * `getRowRenderer` **(Many-Argument Workhorses)** (Impact: 26.9)
  * `onRowMouseUp` **(Compute Cores)** (Impact: 26.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 43 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 212`, Structural Keywords (return/def/void/export) `structural_boundaries: 159`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 48`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 46`, Immutability (const/readonly/final) `immutability_locks: 43`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.435
  * `Betweenness (structural):` 0.000668 | `Closeness (structural):` 0.010345
  * `Imports (Out-Degree: 10):` equality, non-fatal-exception, range, drag-drop, focus-container, id-pool, list-item-insertion-overlay, list-row...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `app/src/lib/actions-log-parser/action-log-parser.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.544)
- **Top Global Matches:** file_cluster_6: 6.544, file_cluster_4: 10.427, file_cluster_8: 15.521
- **Magnitude:** 723.28 | **LOC:** 741 | **CtrlFlow:** 30.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.334; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.5%), Complexity Load (formerly Cognitive Load) (78.2%)
- **Documentation Coverage:** 40.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getStates` **(Compute Cores)** (Impact: 136.9)
    * *Intent:* /** * Parses the content into ANSII states * * @param content content to parse */
  * `parseLines` **(Compute Cores)** (Impact: 81.9)
    * *Intent:* /** * Parses the content into lines with nodes * * @param content content to parse */
  * `parse` **(Compute Cores)** (Impact: 33.6)
    * *Intent:* /** * Converts the content to HTML with appropriate styles, escapes content to prevent XSS * * @para...
  * `parseCommandEnd` **(I/O & Config Routines)** (Impact: 17.4)
  * `updateLineMetaData` **(Stateful Encapsulated Methods)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 127 instances
* *State Mutation (weighted view):* 397
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 136`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 143`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.334
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` action-log-pipeline-commands, actions-log-parser-objects, actions-logs-ansii
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `app/src/ui/changes/commit-message.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.435)
- **Top Global Matches:** file_cluster_4: 7.435, file_cluster_16: 10.214, file_cluster_0: 10.88
- **Magnitude:** 682.28 | **LOC:** 1820 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 71.4%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **44**; blast radius 0.363; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (46.5%), Mutation Surface (formerly State Flux) (45.2%)
- **Documentation Coverage:** 95.122% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateRepoRulesCommitMessageFailures` **(Defensive Guards)** (Impact: 41.9)
  * `componentDidUpdate` **(Many-Argument Workhorses)** (Impact: 32.1)
  * `createCommit` **(Defensive Guards)** (Impact: 25.5)
  * `updateRepoRulesCommitAuthorFailures` **(Stateful Encapsulated Methods)** (Impact: 23.8)
  * `renderBranchProtectionsRepoRulesCommitWarning` **(I/O & Config Routines)** (Impact: 22.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 34 instances
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 115
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 193`, Structural Keywords (return/def/void/export) `structural_boundaries: 211`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 76`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 47`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 23`, Immutability (const/readonly/final) `immutability_locks: 68`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.363
  * `Betweenness (structural):` 0.000173 | `Closeness (structural):` 0.003989
  * `Imports (Out-Degree: 43):` app-state, email, endpoint-capabilities, fatal-error, feature-flag, format-commit-message, git, config...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `app/test/unit/git/multi-operation-terminal-output-test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.508)
- **Top Global Matches:** file_cluster_10: 4.508, file_cluster_2: 7.108, file_cluster_13: 7.612
- **Magnitude:** 497.73 | **LOC:** 156 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.334; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (54.9%), Complexity Load (formerly Cognitive Load) (49.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (8.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 52
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 10`
* *Architecture:* Async & Concurrency `concurrency: 17`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.334
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` git, multi-operation-terminal-output, node:assert, node:test
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `app/src/lib/stores/repositories-store.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.304)
- **Top Global Matches:** file_cluster_15: 8.304, file_cluster_16: 8.31, file_cluster_4: 8.342
- **Magnitude:** 438.64 | **LOC:** 742 | **CtrlFlow:** 13.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **11**; blast radius 0.777; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (66.9%), Complexity Load (formerly Cognitive Load) (61.5%)
- **Documentation Coverage:** 20.4082% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_upsertGitHubRepository` **(Stateful Encapsulated Methods)** (Impact: 38.2)
  * `putOwner` **(Stateful Encapsulated Methods)** (Impact: 23.8)
  * `getPermissionsString` **(Compute Cores)** (Impact: 15.0)
  * `toGitHubRepository` **(Stateful Encapsulated Methods)** (Impact: 14.2)
  * `updateBranchProtections` **(Compute Cores)** (Impact: 11.0)
    * *Intent:* /** Add or update the branch protections associated with a GitHub repository. */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 172
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 92`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 23`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.777
  * `Betweenness (structural):` 0.001054 | `Closeness (structural):` 0.087274
  * `Imports (Out-Degree: 11):` github-repository, owner, repository, workflow-preferences, api, repositories-database, equality, fatal-error...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `app/src/lib/git/diff.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.286)
- **Top Global Matches:** file_cluster_15: 7.286, file_cluster_0: 8.101, file_cluster_10: 8.478
- **Magnitude:** 406.16 | **LOC:** 853 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **20**; blast radius 0.672; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (63.7%), Guard Balance (formerly Safety Score) (52.8%)
- **Documentation Coverage:** 28.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getImageDiff` **(Many-Argument Workhorses)** (Impact: 32.9)
  * `getCommitRangeDiff` **(Many-Argument Workhorses)** (Impact: 27.2)
    * *Intent:* /** * Render the difference between two commits for a file * */
  * `getWorkingDirectoryDiff` **(Many-Argument Workhorses)** (Impact: 19.0)
    * *Intent:* /** * Render the diff for a file within the repository working directory. The file will be * compare...
  * `buildDiff` **(Many-Argument Workhorses)** (Impact: 18.3)
  * `buildSubmoduleDiff` **(Many-Argument Workhorses)** (Impact: 15.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 100
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 24`
* *Risk/State:* State Mutation `state_mutation: 15`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 55`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 21`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.672
  * `Betweenness (structural):` 0.004356 | `Closeness (structural):` 0.094852
  * `Imports (Out-Degree: 19):` diff, repository, status, diff-parser, fatal-error, feature-flag, get-old-path, status-parser...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `app/src/ui/changes/filter-changes-list.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.591)
- **Top Global Matches:** file_cluster_10: 8.591, file_cluster_0: 8.688, file_cluster_15: 9.376
- **Magnitude:** 405.98 | **LOC:** 1544 | **CtrlFlow:** 9.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **47**; blast radius 0.611; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (34.3%), Mutation Surface (formerly State Flux) (15.1%)
- **Documentation Coverage:** 98.8636% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getDefaultContextMenu` **(Compute Cores)** (Impact: 32.8)
  * `renderChangedFile` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `onContextMenu` **(Compute Cores)** (Impact: 15.9)
  * `renderCommitMessageForm` **(I/O & Config Routines)** (Impact: 13.5)
  * `getPlaceholderMessage` **(Stateful Encapsulated Methods)** (Impact: 13.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 90`, Structural Keywords (return/def/void/export) `structural_boundaries: 241`, Calls & Signatures With Arguments `args: 122`, Function Declarations `func_start: 84`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 22`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 50`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 22`, Immutability (const/readonly/final) `immutability_locks: 62`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.611
  * `Betweenness (structural):` 0.000695 | `Closeness (structural):` 0.003373
  * `Imports (Out-Degree: 43):` app-shell, app-state, equality, fuzzy-find, git, menu-item, path, status...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `app/src/lib/stats/stats-store.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.264)
- **Top Global Matches:** file_cluster_16: 7.264, file_cluster_15: 7.319, file_cluster_10: 7.726
- **Magnitude:** 395.96 | **LOC:** 1248 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **24**; blast radius 2.675; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.4%), Connectivity (formerly Api Exposure) (45.7%)
- **Documentation Coverage:** 52.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getDailyStats` **(Many-Argument Workhorses)** (Impact: 17.3)
    * *Intent:* /** Get the daily stats. */
  * `reportStats` **(Defensive Guards)** (Impact: 14.2)
    * *Intent:* /** Report any stats which are eligible for reporting. */
  * `recordOperationConflictsEncounteredCount` **(Compute Cores)** (Impact: 12.4)
  * `recordOperationSuccessful` **(Compute Cores)** (Impact: 12.4)
  * `recordOperationSuccessfulWithConflicts` **(Compute Cores)** (Impact: 12.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 95
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 77`, Structural Keywords (return/def/void/export) `structural_boundaries: 167`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 7`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 43`, Async & Concurrency `concurrency: 60`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 61`, Immutability (const/readonly/final) `immutability_locks: 32`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.675
  * `Betweenness (structural):` 0.028053 | `Closeness (structural):` 0.103782
  * `Imports (Out-Degree: 24):` merge, account, multi-commit-operation, repository, app-proxy, application-theme, diff-mode, ui-activity-monitor...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `app/src/ui/history/commit-list.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.788)
- **Top Global Matches:** file_cluster_4: 8.788, file_cluster_16: 9.088, file_cluster_15: 9.569
- **Magnitude:** 374.08 | **LOC:** 1046 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **26**; blast radius 0.39; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.9%), Mutation Surface (formerly State Flux) (28.4%), Debt Markers (formerly Tech Debt) (22.3%)
- **Documentation Coverage:** 94.8276% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getContextMenuForSingleCommit` **(Many-Argument Workhorses)** (Impact: 67.7)
  * `onDropDataInsertion` **(Compute Cores)** (Impact: 36.6)
  * `onRowContextMenu` **(Compute Cores)** (Impact: 11.9)
  * `renderRowFocusTooltip` **(Compute Cores)** (Impact: 11.7)
  * `renderCommit` **(Compute Cores)** (Impact: 10.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 125`, Structural Keywords (return/def/void/export) `structural_boundaries: 180`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 20`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 39`, Immutability (const/readonly/final) `immutability_locks: 41`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.39
  * `Betweenness (structural):` 0.009475 | `Closeness (structural):` 0.072269
  * `Imports (Out-Degree: 22):` api, emoji, equality, fatal-error, format-date, menu-item, account, avatar...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `app/src/lib/git/core.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.303)
- **Top Global Matches:** file_cluster_6: 7.303, file_cluster_4: 8.836, file_cluster_15: 16.058
- **Magnitude:** 361.6 | **LOC:** 609 | **CtrlFlow:** 29.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **60** in-repo importer(s); it depends on **10**; blast radius 8.93; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (92.9%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (74.5%), Guard Balance (formerly Safety Score) (50.8%)
- **Documentation Coverage:** 46.1538% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getDescriptionForError` **(Compute Cores)** (Impact: 116.1)
  * `git` **(Many-Argument Workhorses)** (Impact: 75.2)
  * `constructor` **(Many-Argument Workhorses)** (Impact: 19.4)
  * `processCallback` **(Defensive Guards)** (Impact: 16.8)
    * *Intent:* // Keep at most 256kb of combined stderr and stdout output. This is used // to provide more context ...
  * `isAuthFailureError` **(Compute Cores)** (Impact: 7.8)
    * *Intent:* /** * Determine whether the provided `error` is an authentication failure * as per our definition. N...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 141`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 28`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 24`, Immutability (const/readonly/final) `immutability_locks: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 8.93
  * `Betweenness (structural):` 0.03292 | `Closeness (structural):` 0.116877
  * `Imports (Out-Degree: 7):` git-perf, errno-exception, fatal-error, with-hooks-env, trampoline-environment, coerce-to-string, push-terminal-chunk, buffer...
  * `Imported By (In-Degree: 60):` (Excluded from Brief to save tokens)

### `app/src/lib/ci-checks/ci-checks.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.912)
- **Top Global Matches:** file_cluster_15: 7.912, file_cluster_0: 8.036, file_cluster_9: 8.553
- **Magnitude:** 353.34 | **LOC:** 723 | **CtrlFlow:** 19.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **5**; blast radius 1.253; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.7%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (75.1%), Concurrency Surface (formerly Concurrency) (73.1%)
- **Documentation Coverage:** 9.3023% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getCheckRunsGroupedByActionWorkflowNameAndEvent` **(Defensive Guards)** (Impact: 20.6)
    * *Intent:* /** * Groups check runs by their actions workflow name and actions workflow event type. * Event type...
  * `getCheckRunShortDescription` **(Many-Argument Workhorses)** (Impact: 17.6)
    * *Intent:* /** * Method to generate a user friendly short check run description such as * "Successful in xs", "...
  * `getCheckRunConclusionAdjective` **(Compute Cores)** (Impact: 16.9)
    * *Intent:* /** * Returns the user-facing adjective for a given check run conclusion. */
  * `getCheckRunActionsWorkflowRunsByCheckSuiteId` **(Many-Argument Workhorses)** (Impact: 15.6)
    * *Intent:* /** * Retrieves the action workflow runs by using the check suite id. * * If the check run is run us...
  * `getLatestPRWorkflowRunsLogsForCheckRun` **(Many-Argument Workhorses)** (Impact: 15.2)
    * *Intent:* /** * Retrieve GitHub Actions job and logs for the check runs. */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 27 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 27`
* *Architecture:* Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 24`, Immutability (const/readonly/final) `immutability_locks: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.253
  * `Betweenness (structural):` 0.000483 | `Closeness (structural):` 0.088959
  * `Imports (Out-Degree: 5):` account, github-repository, api, endpoint-capabilities, format-duration
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `app/src/ui/lib/tooltip.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.483)
- **Top Global Matches:** file_cluster_16: 7.483, file_cluster_10: 8.241, file_cluster_15: 8.453
- **Magnitude:** 343.16 | **LOC:** 842 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **7**; blast radius 7.921; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (74.2%), Guard Balance (formerly Safety Score) (52.8%), Concurrency Surface (formerly Concurrency) (46.3%)
- **Documentation Coverage:** 93.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getTooltipRectRelativeTo` **(Compute Cores)** (Impact: 23.6)
  * `getDirection` **(Many-Argument Workhorses)** (Impact: 23.3)
  * `componentDidUpdate` **(Compute Cores)** (Impact: 18.8)
  * `onTooltipRef` **(Defensive Guards)** (Impact: 14.4)
  * `removeFromTargetAriaDescribedBy` **(Stateful Encapsulated Methods)** (Impact: 12.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 18 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 108`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 27`
* *Architecture:* Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 29`, Immutability (const/readonly/final) `immutability_locks: 27`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.921
  * `Betweenness (structural):` 0.000564 | `Closeness (structural):` 0.114523
  * `Imports (Out-Degree: 4):` fatal-error, id-pool, observable-ref, rect, classnames, react, react-dom
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `app/src/ui/preferences/preferences.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.242)
- **Top Global Matches:** file_cluster_10: 8.242, file_cluster_16: 9.014, file_cluster_0: 9.114
- **Magnitude:** 341.88 | **LOC:** 919 | **CtrlFlow:** 8.6% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **31**; blast radius 0.619; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (73.7%), Guard Balance (formerly Safety Score) (55.0%)
- **Documentation Coverage:** 96.0784% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onSave` **(I/O & Config Routines)** (Impact: 29.4)
  * `renderActiveTab` **(I/O & Config Routines)** (Impact: 24.3)
  * `getTabId` **(Compute Cores)** (Impact: 17.2)
  * `componentWillMount` **(I/O & Config Routines)** (Impact: 16.4)
  * `constructor` **(I/O & Config Routines)** (Impact: 8.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 24 instances
* *Async & Concurrency (weighted view):* 45
* *State Mutation (weighted view):* 106
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 133`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 58`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 25`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 75`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.619
  * `Betweenness (structural):` 0.000272 | `Closeness (structural):` 0.001406
  * `Imports (Out-Degree: 36):` custom-integration, lookup, email, fatal-error, git, config, default-branch, config...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `app/test/unit/git/cherry-pick-test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.014)
- **Top Global Matches:** file_cluster_10: 6.014, file_cluster_15: 7.99, file_cluster_2: 8.417
- **Magnitude:** 340.72 | **LOC:** 726 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.334; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (48.9%), Guard Balance (formerly Safety Score) (48.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (7.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addThreeMoreCommitsOntoFeatureBranch` **(I/O & Config Routines)** (Impact: 3.2)
  * `setup` **(Callbacks & Closures)** (Impact: 2.3)
  * `makeConflictCommit` **(Callbacks & Closures)** (Impact: 2.2)
  * `getCommitOneLine` **(Parameter Forwarders)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 22 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 296
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 211`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 16`
* *Architecture:* File & Network I/O `io: 7`, Async & Concurrency `concurrency: 186`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 36`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.334
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` git, cherry-pick, status, manual-conflict-resolution, progress, repository, status, git...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `app/src/ui/lib/augmented-filter-list.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 9.1)
- **Top Global Matches:** file_cluster_0: 9.1, file_cluster_12: 9.717, file_cluster_4: 9.899
- **Magnitude:** 337.44 | **LOC:** 926 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 0.346; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.6%), Mutation Surface (formerly State Flux) (51.2%), Connectivity (formerly Api Exposure) (16.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onKeyDown` **(Compute Cores)** (Impact: 27.9)
  * `createStateUpdate` **(Many-Argument Workhorses)** (Impact: 27.7)
  * `onRowKeyDown` **(Compute Cores)** (Impact: 27.4)
  * `selectNextItem` **(Compute Cores)** (Impact: 18.0)
  * `componentDidUpdate` **(Callbacks & Closures)** (Impact: 14.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 122`, Structural Keywords (return/def/void/export) `structural_boundaries: 151`, Calls & Signatures With Arguments `args: 79`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 23`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 35`, Immutability (const/readonly/final) `immutability_locks: 45`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.346
  * `Betweenness (structural):` 1.5e-05 | `Closeness (structural):` 0.002728
  * `Imports (Out-Degree: 8):` fuzzy-find, aria-live-container, section-list, section-list-selection, row, text-box, octicons.generated, filter-list...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `app/test/unit/git/commit-test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.366)
- **Top Global Matches:** file_cluster_10: 6.366, file_cluster_2: 8.684, file_cluster_13: 9.204
- **Magnitude:** 333.38 | **LOC:** 915 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 66.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 0.334; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (47.4%), Complexity Load (formerly Cognitive Load) (46.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (28.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setup` **(Callbacks & Closures)** (Impact: 2.6)
  * `getTextDiff` **(Generic / Templated Code)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 21 instances
* *Async & Concurrency (weighted view):* 303
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 237`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 12`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 26`, Async & Concurrency `concurrency: 198`, Imports & Includes `import: 14`
* *Defense:* Test Assertions `test: 51`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.334
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` git, status, diff, manual-conflict-resolution, repository, status, path-exists, repositories...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `app/src/lib/git/rebase.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.334)
- **Top Global Matches:** file_cluster_4: 6.334, file_cluster_15: 10.668, file_cluster_9: 11.144
- **Magnitude:** 306.62 | **LOC:** 628 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **20**; blast radius 0.75; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (78.6%), Connectivity (formerly Api Exposure) (50.9%)
- **Documentation Coverage:** 13.6364% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `continueRebase` **(Many-Argument Workhorses)** (Impact: 49.8)
    * *Intent:* /** * Proceed with the current rebase operation and report back on whether it completed * * It is ex...
  * `rebaseInteractive` **(Many-Argument Workhorses)** (Impact: 36.4)
    * *Intent:* /** * Method for initiating interactive rebase in the app. * * In order to modify the interactive to...
  * `getRebaseSnapshot` **(Compute Cores)** (Impact: 23.8)
    * *Intent:* /** * Inspect the `.git/rebase-merge` folder and convert the current rebase state * into data that c...
  * `parse` **(Defensive Guards)** (Impact: 11.3)
  * `rebase` **(Many-Argument Workhorses)** (Impact: 11.1)
    * *Intent:* /** * A stub function to use for initiating rebase in the app. * * If the rebase fails, the reposito...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 10 instances
* *Async & Concurrency (weighted view):* 75
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 19`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 35`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 19`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.75
  * `Betweenness (structural):` 0.005888 | `Closeness (structural):` 0.097768
  * `Imports (Out-Degree: 15):` branch, commit, manual-conflict-resolution, progress, rebase, repository, status, path-exists...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `app/src/ui/check-runs/ci-check-run-list-item.tsx` (TYPESCRIPT) | Magnitude: 40.54 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 164), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Variable Declarations (core_var_decl: 40), UI Components (ui_framework: 28)
- `app/src/ui/main-process-proxy.ts` (TYPESCRIPT) | Magnitude: 123.38 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 105), Space Indentation (indent_spaces: 83), Public / Exported Surface (api: 62), Variable Declarations (core_var_decl: 54)
- `app/src/ui/clone-repository/group-repositories.ts` (TYPESCRIPT) | Magnitude: 26.34 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Branches & Conditionals (branch: 8), Calls & Signatures With Arguments (args: 8)
- `app/src/ui/stashing/stash-diff-viewer.tsx` (TYPESCRIPT) | Magnitude: 16.72 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 94), Variable Declarations (core_var_decl: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 34), camelCase Names (design_camel_case: 27)
- `app/src/ui/terminal.tsx` (TYPESCRIPT) | Magnitude: 32.56 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Branches & Conditionals (branch: 13), Public / Exported Surface (api: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `app/styles/ui/_text-box.scss` (CSS) | Magnitude: 0.8 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), UI Components (ui_framework: 7), Class / Struct Declarations (class_start: 6), Closures & Lambdas (closures: 6)
- `app/test/unit/group-branches-test.ts` (TYPESCRIPT) | Magnitude: 18.1 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Variable Declarations (core_var_decl: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 7), camelCase Names (design_camel_case: 6)
- `app/test/unit/stores/updates/update-remote-url-test.ts` (TYPESCRIPT) | Magnitude: 43.2 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 97), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Variable Declarations (core_var_decl: 22), Async & Concurrency (concurrency: 20)
- `app/src/lib/read-emoji.ts` (TYPESCRIPT) | Magnitude: 37.24 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 13), Branches & Conditionals (branch: 10)
- `app/src/ui/multi-commit-operation/rebase.tsx` (TYPESCRIPT) | Magnitude: 13.0 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 14), camelCase Names (design_camel_case: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `app/src/main-process/menu/build-spell-check-menu.ts` (TYPESCRIPT) | Magnitude: 64.28 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Branches & Conditionals (branch: 10), Calls & Signatures With Arguments (args: 9)
- `app/src/ui/lib/test-ui-components/test-ui-components.ts` (TYPESCRIPT) | Magnitude: 269.96 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 432), Structural Keywords (return/def/void/export) (structural_boundaries: 109), Branches & Conditionals (branch: 53), Calls & Signatures With Arguments (args: 29)
- `app/src/ui/lib/application-theme.ts` (TYPESCRIPT) | Magnitude: 39.66 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Branches & Conditionals (branch: 12), Variable Declarations (core_var_decl: 9)
- `app/src/ui/app-theme.tsx` (TYPESCRIPT) | Magnitude: 42.72 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Variable Declarations (core_var_decl: 9), camelCase Names (design_camel_case: 8)
- `app/src/ui/autocompletion/issues-autocompletion-provider.tsx` (TYPESCRIPT) | Magnitude: 20.88 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Public / Exported Surface (api: 7), Calls & Signatures With Arguments (args: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `app/styles/ui/dialogs/_thank-you.scss` (CSS) | Magnitude: 0.8 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Class / Struct Declarations (class_start: 10), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1), File & Network I/O (io: 1)
- `app/styles/ui/onboarding-tutorial/_done.scss` (CSS) | Magnitude: 0.29 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Class / Struct Declarations (class_start: 8), UI Components (ui_framework: 3), Branches & Conditionals (branch: 2)
- `app/styles/ui/dialogs/_repository-settings.scss` (CSS) | Magnitude: 0.79 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Class / Struct Declarations (class_start: 9), UI Components (ui_framework: 2), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)
- `app/src/lib/logging/renderer/install.ts` (TYPESCRIPT) | Magnitude: 25.52 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Branches & Conditionals (branch: 5), Calls & Signatures With Arguments (args: 5), Function Declarations (func_start: 5)
- `app/webpack.common.ts` (TYPESCRIPT) | Magnitude: 18.0 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 173), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Dependency Injection (dependency_injection: 12), Variable Declarations (core_var_decl: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `app/src/lib/stores/repositories-store.ts` (TYPESCRIPT) | Magnitude: 438.64 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 475), Structural Keywords (return/def/void/export) (structural_boundaries: 117), Async & Concurrency (concurrency: 92), Branches & Conditionals (branch: 58)
- `app/src/ui/branches/ci-status.tsx` (TYPESCRIPT) | Magnitude: 88.92 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 124), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Branches & Conditionals (branch: 30), UI Components (ui_framework: 19)
- `app/test/unit/diff-parser-test.ts` (TYPESCRIPT) | Magnitude: 29.06 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 243), Variable Declarations (core_var_decl: 62), snake_case Names (design_snake_case: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 35)
- `app/src/lib/git/interpret-trailers.ts` (TYPESCRIPT) | Magnitude: 63.78 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 10), Async & Concurrency (concurrency: 9)
- `app/src/lib/databases/pull-request-database.ts` (TYPESCRIPT) | Magnitude: 88.32 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 91), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Documentation Blocks (doc: 27), Async & Concurrency (concurrency: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `app/src/ui/repository.tsx` (TYPESCRIPT) | Magnitude: 176.8 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 568), Variable Declarations (core_var_decl: 187), UI Components (ui_framework: 149), camelCase Names (design_camel_case: 142)
- `app/src/ui/lib/sign-in.tsx` (TYPESCRIPT) | Magnitude: 19.88 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 13), UI Components (ui_framework: 11)
- `app/src/ui/lib/sandboxed-markdown.tsx` (TYPESCRIPT) | Magnitude: 198.6 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 260), Branches & Conditionals (branch: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Variable Declarations (core_var_decl: 43)
- `app/src/lib/stats/stats-store.ts` (TYPESCRIPT) | Magnitude: 395.96 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 813), Structural Keywords (return/def/void/export) (structural_boundaries: 167), Variable Declarations (core_var_decl: 84), Calls & Signatures With Arguments (args: 78)
- `app/src/ui/branches/branch-list.tsx` (TYPESCRIPT) | Magnitude: 115.38 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 277), Structural Keywords (return/def/void/export) (structural_boundaries: 82), Variable Declarations (core_var_decl: 63), camelCase Names (design_camel_case: 51)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `app/src/lib/progress/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `app/src/ui/branches/index.ts` (TYPESCRIPT) | Magnitude: 20.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 7), Imports & Includes (import: 7)
- `app/src/lib/app-state.ts` (TYPESCRIPT) | Magnitude: 51.66 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 260), Immutability (const/readonly/final) (immutability_locks: 198), Documentation Blocks (doc: 176), Structural Keywords (return/def/void/export) (structural_boundaries: 125)
- `app/src/lib/git/index.ts` (TYPESCRIPT) | Magnitude: 50.7 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 35), Public / Exported Surface (api: 35), Imports & Includes (import: 35)
- `app/styles/_ui.scss` (CSS) | Magnitude: 0.86 | Delta: **0.156** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Imports & Includes (import: 113)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `app/styles/ui/_progress.scss` (CSS) | Magnitude: 0.08 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Closures & Lambdas (closures: 3), Function Declarations (func_start: 1), Defensive Checks (assert/try/guards) (safety: 1)
- `app/styles/ui/window/_title-bar.scss` (CSS) | Magnitude: 0.86 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 109), Class / Struct Declarations (class_start: 11), Closures & Lambdas (closures: 11), UI Components (ui_framework: 3)
- `app/test/unit/email-test.ts` (TYPESCRIPT) | Magnitude: 21.32 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 307), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Test Assertions (test: 17), Calls & Signatures With Arguments (args: 14)
- `app/test/helpers/repository-builder-cherry-pick-test.ts` (TYPESCRIPT) | Magnitude: 14.52 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Async & Concurrency (concurrency: 9), Imports & Includes (import: 4)
- `app/src/lib/progress/checkout.ts` (TYPESCRIPT) | Magnitude: 3.24 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Public / Exported Surface (api: 2), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `app/src/ui/app-menu/app-menu-bar.tsx` (TYPESCRIPT) | Magnitude: 211.1 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 299), Branches & Conditionals (branch: 55), Variable Declarations (core_var_decl: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 45)
- `app/src/ui/lib/list/section-list.tsx` (TYPESCRIPT) | Magnitude: 733.52 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1159), Variable Declarations (core_var_decl: 227), Branches & Conditionals (branch: 212), UI Components (ui_framework: 169)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `app/src/ui/lib/list/list-row.tsx` (TYPESCRIPT) | Magnitude: 80.82 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 201), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Variable Declarations (core_var_decl: 39), Branches & Conditionals (branch: 33)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `app/src/ui/lib/rich-text.tsx` (TYPESCRIPT) | Magnitude: 87.12 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 98), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Branches & Conditionals (branch: 25), Variable Declarations (core_var_decl: 22)
- `app/src/ui/lib/popover.tsx` (TYPESCRIPT) | Magnitude: 155.04 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 327), Variable Declarations (core_var_decl: 56), Branches & Conditionals (branch: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 49)
- `app/src/ui/lib/branch-name-rule-validation.tsx` (TYPESCRIPT) | Magnitude: 54.96 | Delta: **0.15** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Branches & Conditionals (branch: 10), Variable Declarations (core_var_decl: 10)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `.github/workflows/ci.yml` -> Churn: **59.07%** | Cog Load: 8.1987% | Debt: 78.8648%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `app/src/lib/api.ts` -> **Sergio Padrino** (88.9% isolated ownership) | Magnitude: 779.8
- `app/test/unit/git/multi-operation-terminal-output-test.ts` -> **Markus Olsson** (100.0% isolated ownership) | Magnitude: 497.73
- `app/src/ui/changes/filter-changes-list.tsx` -> **copilot-swe-agent[bot]** (100.0% isolated ownership) | Magnitude: 405.98
- `app/src/lib/stats/stats-store.ts` -> **Markus Olsson** (100.0% isolated ownership) | Magnitude: 395.96
- `app/src/ui/history/commit-list.tsx` -> **Markus Olsson** (100.0% isolated ownership) | Magnitude: 374.08

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `app/src/lib/git/core.ts` -> **Severity: 2.451** (Bridge: 0.0329 * Flux: 74.4574%)
- `app/src/lib/trampoline/trampoline-environment.ts` -> **Severity: 2.105** (Bridge: 0.0233 * Flux: 90.3583%)
- `app/src/lib/stores/app-store.ts` -> **Severity: 1.882** (Bridge: 0.0356 * Flux: 52.8669%)
- `app/src/lib/git/interpret-trailers.ts` -> **Severity: 1.55** (Bridge: 0.0161 * Flux: 95.9675%)
- `app/src/lib/menu-update.ts` -> **Severity: 1.467** (Bridge: 0.0168 * Flux: 87.2318%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `app/src/lib/ipc-renderer.ts` -> **Severity: 8.912** (Embedded: 0.1114 * Error Risk: 80.0%)
- `app/src/models/repository.ts` -> **Severity: 8.677** (Embedded: 0.1863 * Error Risk: 46.5743%)
- `app/src/models/github-repository.ts` -> **Severity: 8.031** (Embedded: 0.167 * Error Risk: 48.0912%)
- `app/src/lib/http.ts` -> **Severity: 7.402** (Embedded: 0.129 * Error Risk: 57.3563%)
- `app/src/models/commit.ts` -> **Severity: 7.356** (Embedded: 0.1413 * Error Risk: 52.047%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `app/src/ui/lib/tooltip.tsx` -> **Severity: 742.594** (Blast Radius: 7.921 * Doc Risk: 93.75%)
- `app/src/ui/lib/observable-ref.ts` -> **Severity: 462.9** (Blast Radius: 9.258 * Doc Risk: 50.0%)
- `app/src/ui/dialog/ok-cancel-button-group.tsx` -> **Severity: 416.914** (Blast Radius: 4.864 * Doc Risk: 85.7143%)
- `app/src/lib/git/core.ts` -> **Severity: 412.153** (Blast Radius: 8.93 * Doc Risk: 46.1538%)
- `app/src/ui/dialog/dialog.tsx` -> **Severity: 338.897** (Blast Radius: 4.207 * Doc Risk: 80.5556%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 103 literal sites + 2 sites through wrappers = 105
- **`panics_and_aborts`:** 282 literal sites + 126 sites through wrappers = 408

- `assertNever` (function, panics_and_aborts, primitive): 105 call sites in 66 files -- `app/src/lib/fatal-error.ts`
- `fatalError` (function, panics_and_aborts, primitive): 19 call sites in 13 files -- `app/src/lib/fatal-error.ts`
- `boomtown` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `app/src/ui/lib/test-ui-components/test-ui-components.ts`
- `realpath` (function, debug_prints, primitive): 2 call sites in 1 files -- `app/static/darwin/github.sh`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 17045 call pairs -- scoped 54.6%, unique 0.0%, ambiguous 11.6%, external 33.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 16964 | 54.8% | 0.0% | 11.7% | 33.5% |
| javascript | 57 | 21.1% | 0.0% | 0.0% | 78.9% |
| shell | 24 | 4.2% | 4.2% | 0.0% | 91.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 817 source files by call graph, 0 headers by include count, 447 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `app/src/lib/fatal-error.ts` | 87 | 138 | 184 |
| `app/src/ui/dispatcher/dispatcher.ts` | 84 (+19 possible) | 273 | 122 |
| `app/src/ui/dialog/dialog.tsx` | 77 (+1 possible) | 77 | 1 |
| `app/src/ui/lib/button.tsx` | 65 | 81 | 43 |
| `app/src/models/repository.ts` | 64 | 67 | 120 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| react | 329 | 329 | 0 |
| classnames | 73 | 73 | 0 |
| dugite | 53 | 53 | 0 |
| electron | 34 | 35 | 0 |
| memoize-one | 31 | 31 | 0 |
| event-kit | 25 | 25 | 0 |
| lodash | 24 | 25 | 0 |
| desktop-notifications | 7 | 7 | 0 |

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
