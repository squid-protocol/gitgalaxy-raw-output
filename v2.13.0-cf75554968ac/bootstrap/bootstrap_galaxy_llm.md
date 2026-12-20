# ARCHITECTURAL_BRIEF: bootstrap
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/twbs/bootstrap.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 499 analyzed artifact(s), 40155 LOC.
- **Load-bearing artifact:** `js/src/util/index.js` -- 31 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `site/src/content/docs/migration.mdx` -- pulls in 53 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `js/tests/unit/dropdown.spec.js` at magnitude 586.98 (structural weight, not risk).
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
| Total Artifacts | 790 |
| Analyzed Artifacts (Scanned) | 499 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 291 |
| Total LOC | 40155 |
| Volatility Index | 0.002 |
| % Scanned of codebase = | 63.2% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7271 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.411 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.6933 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 31 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CSS | 147 | 9996 | 29.5% |
| MARKDOWN | 110 | 0 | 22.0% |
| HTML | 96 | 10236 | 19.2% |
| JAVASCRIPT | 81 | 17841 | 16.2% |
| YAML | 30 | 902 | 6.0% |
| TYPESCRIPT | 24 | 1110 | 4.8% |
| XML | 6 | 5 | 1.2% |
| JSON | 3 | 65 | 0.6% |
| PLAINTEXT | 2 | 0 | 0.4% |

## 4.1 SOURCE ENCODINGS
All 499 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 58%, Declarative / Non-Code 23%, Callbacks & Closures Files 6%, Large Core Modules 4%, Large Core Modules (3) 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 383 | 76.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 112 | 22.4% |
| Static: Minified & Vendor Opaque Mass | 4 | 0.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 291*

**Composition by Extension & Reason:**
- `.png`: 111x Excluded (Explicitly Denied Extension: '.png')
- `.map`: 48x Excluded (ignored directory: dist)
- `.js`: 32x Excluded (ignored directory: dist), 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.css`: 16x Excluded (ignored directory: dist), 2x Excluded (Saturation: Line 15 exceeds 500 chars)
- `.mdx`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Saturation: Line 23 exceeds 500 chars), 1x Excluded (Saturation: Line 3 exceeds 500 chars)
- `.astro`: 4x Excluded (Saturation: Line 9 exceeds 500 chars), 2x Excluded (Saturation: Line 19 exceeds 500 chars), 1x Excluded (Saturation: Line 34 exceeds 500 chars)
- `no_extension`: 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.json`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: .vscode), 1x Excluded (Massive Static Asset Blob: 20135 LOC)
- `.mjs`: 8x Excluded (ignored directory: build)
- `.html`: 2x Excluded (Saturation: Line 41 exceeds 500 chars), 1x Excluded (Saturation: Line 31 exceeds 500 chars), 1x Excluded (Saturation: Line 32 exceeds 500 chars)
- `.scss`: 1x Excluded (ignored directory: vendor), 1x Zero-Density Threshold (LOC: 63, Signals: 0), 1x Zero-Density Threshold (LOC: 57, Signals: 0)
- `.jpg`: 3x Excluded (Explicitly Denied Extension: '.jpg')
- `.yml`: 1x Zero-Density Threshold (LOC: 52, Signals: 0), 1x Zero-Density Threshold (LOC: 135, Signals: 0), 1x Zero-Density Threshold (LOC: 146, Signals: 0)
- `.nuspec`: 2x Excluded (Unsupported Extension: '.nuspec')
- `.sh`: 1x Excluded (ignored directory: build)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 79.9 | 4.5 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 13.8 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.1 | 2.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 1.8 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 81.7 | 6.1 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 6.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 9.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 7.8 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 52.5 | 2.1 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 27.8 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 99.9 | 0.3 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 27 | 20 | 0 | `js/tests/unit/dom/selector-engine.spec.js` |
| cleanup | 62 | 27 | 0 | `js/tests/unit/tooltip.spec.js` |
| guards | 554 | 103 | 3 | `site/src/assets/examples/cheatsheet/index.astro` |
| danger | 757 | 69 | 1 | `js/tests/unit/tooltip.spec.js` |
| concurrency | 591 | 41 | 0 | `js/tests/unit/dropdown.spec.js` |
| connectivity | 962 | 150 | 4 | `site/src/assets/examples/cheatsheet-rtl/index.astro` |
| io | 1790 | 73 | 2 | `site/src/assets/examples/cheatsheet-rtl/index.astro` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 7 | 4 | 0 | `js/tests/karma.conf.js` |
| serialization | 2 | 2 | 0 | `js/src/dom/manipulator.js` |
| regex | 63 | 25 | 0 | `js/src/dom/event-handler.js` |
| events | 610 | 51 | 1 | `js/tests/unit/dropdown.spec.js` |
| tests | 2713 | 27 | 0 | `js/tests/unit/dropdown.spec.js` |
| docs | 427 | 96 | 2 | `site/src/assets/examples/cheatsheet-rtl/index.astro` |
| debt | 89 | 41 | 0 | `js/tests/unit/util/backdrop.spec.js` |
| mutation | 10742 | 202 | 51 | `site/src/assets/examples/cheatsheet-rtl/index.astro` |
| dead_code | 18 | 14 | 0 | `site/src/libs/examples.ts` |
| credential | 7 | 2 | 0 | `config.yml` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 197 | 34 | 0 | `site/src/assets/examples/dropdowns/index.astro` |
| ui | 1208 | 134 | 5 | `site/src/assets/examples/cheatsheet/index.astro` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `site/src/assets/examples/cheatsheet-rtl/index.astro` (Hits: 293)
- `site/src/assets/examples/cheatsheet/index.astro` (Hits: 293)
- `site/src/assets/examples/navbars/index.astro` (Hits: 195)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.js** (`js/src/util/index.js`) — 31 inbound connections
2. **event-handler.js** (`js/src/dom/event-handler.js`) — 28 inbound connections
3. **fixture.js** (`js/tests/helpers/fixture.js`) — 25 inbound connections
4. **api.mdx** (`site/src/content/docs/utilities/api.mdx`) — 18 inbound connections
5. **base-component.js** (`js/src/base-component.js`) — 13 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **migration.mdx** (`site/src/content/docs/migration.mdx`) — 53 outbound dependencies
2. **bootstrap.scss** (`scss/bootstrap.scss`) — 40 outbound dependencies
3. **_mixins.scss** (`scss/_mixins.scss`) — 25 outbound dependencies
4. **docs.scss** (`site/src/scss/docs.scss`) — 24 outbound dependencies
5. **bootstrap-grid.scss** (`scss/bootstrap-grid.scss`) — 14 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `addHandler` **(Many-Argument Workhorses)** (@ `js/src/dom/event-handler.js`) -> Impact: **34.0** | LOC: 44
- `lineWrapPlugin` **(Compute Cores)** (@ `site/src/libs/prism.ts`) -> Impact: **32.1** | LOC: 77
  * *Intent:* // A plugin to wrap each line in a .line span, except for comments and empty lines
- `off` **(Many-Argument Workhorses)** (@ `js/src/dom/event-handler.js`) -> Impact: **28.6** | LOC: 35
- `clearMenus` **(Compute Cores)** (@ `js/src/dropdown.js`) -> Impact: **25.9** | LOC: 37
- `sanitizeHtml` **(Many-Argument Workhorses)** (@ `js/src/util/sanitizer.js`) -> Impact: **21.6** | LOC: 33
- `_slide` **(Compute Cores)** (@ `js/src/carousel.js`) -> Impact: **20.9** | LOC: 71
- `remarkBsConfigPlugin` **(Compute Cores)** (@ `site/src/libs/remark.ts`) -> Impact: **20.8** | LOC: 35
- `trigger` **(Many-Argument Workhorses)** (@ `js/src/dom/event-handler.js`) -> Impact: **19.9** | LOC: 39
- `getPlaceholder` **(Compute Cores)** (@ `site/src/libs/placeholder.ts`) -> Impact: **19.3** | LOC: 47
  * *Intent:* /** * Generates all the placeholder attributes and options required to render a placeholder. * @see src/components/shortcodes/Placeholder.astro */
- `_onInteraction` **(Compute Cores)** (@ `js/src/toast.js`) -> Impact: **18.9** | LOC: 31

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `js/tests/unit` | 13 | 2872.6 | 14.42% | 0.0% |
| `js/src` | 13 | 1367.02 | 21.28% | 5.22% |
| `site/src/libs` | 17 | 634.18 | 20.55% | 12.95% |
| `js/tests/visual` | 8 | 612.94 | 0.79% | 0.0% |
| `js/src/util` | 9 | 509.3 | 17.73% | 2.03% |
| `js/src/dom` | 4 | 372.5 | 34.95% | 5.53% |
| `js/tests/unit/util` | 9 | 308.92 | 9.24% | 0.0% |
| `js/tests/unit/dom` | 4 | 266.92 | 0.0% | 0.0% |
| `site/src/components/home` | 7 | 213.46 | 0.0% | 0.0% |
| `site/src/components/shortcodes` | 14 | 190.66 | 0.38% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/ISSUE_TEMPLATE/bug_report.yml` -> **99.1491%** Exposure
- `site/src/libs/examples.ts` -> **93.5379%** Exposure
- `.github/workflows/issue-labeled.yml` -> **62.2459%** Exposure
- `scss/helpers/_color-bg.scss` -> **62.2459%** Exposure
- `scss/helpers/_colored-links.scss` -> **62.2459%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `js/src/util/backdrop.js` -> **100.0%** Exposure
- `js/src/util/focustrap.js` -> **100.0%** Exposure
- `js/src/util/index.js` -> **100.0%** Exposure
- `js/src/util/swipe.js` -> **100.0%** Exposure
- `js/src/util/template-factory.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `js/tests/unit/util/backdrop.spec.js` -> **1** Orphaned Functions | **8** Duplicates
- `js/tests/unit/tooltip.spec.js` -> **1** Orphaned Functions | **5** Duplicates
- `js/tests/unit/dom/event-handler.spec.js` -> **1** Orphaned Functions | **2** Duplicates
- `js/tests/unit/modal.spec.js` -> **0** Orphaned Functions | **3** Duplicates
- `js/tests/unit/scrollspy.spec.js` -> **0** Orphaned Functions | **3** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `config.yml` -> **99.9462%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `554` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `js/tests/unit/dropdown.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.467)
- **Top Global Matches:** file_cluster_10: 6.467, file_cluster_11: 9.089, file_cluster_2: 9.596
- **Magnitude:** 586.98 | **LOC:** 2437 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (61.9%), Complexity Load (formerly Cognitive Load) (39.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expectDropdownToBeOpened` **(Callbacks & Closures)** (Impact: 4.7)
  * `test` **(Callbacks & Closures)** (Impact: 2.1)
  * `onFirstUpdate` **(State Mutators)** (Impact: 1.8)
  * `getBoundingClientRect` **(Interface Declarations)** (Impact: 1.5)
  * `handleArrowDown` **(Callbacks & Closures)** (Impact: 1.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 65 instances
* *Async & Concurrency (weighted view):* 412
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 358`, Calls & Signatures With Arguments `args: 290`, Function Declarations `func_start: 9`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 83`, State Mutation `state_mutation: 119`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 87`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 297`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` event-handler.js, dropdown.js, index.js, fixture.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `js/tests/unit/tooltip.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.418)
- **Top Global Matches:** file_cluster_10: 6.418, file_cluster_11: 9.337, file_cluster_15: 9.674
- **Magnitude:** 403.48 | **LOC:** 1586 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (67.9%), Complexity Load (formerly Cognitive Load) (29.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onFirstUpdate` **(State Mutators)** (Impact: 1.8)
  * `firstCallback` **(Callbacks & Closures)** (Impact: 1.8)
  * `title` **(Parameter Forwarders)** (Impact: 1.6)
  * `expectedDone` **(Callbacks & Closures)** (Impact: 1.3)
  * `assertDone` **(Callbacks & Closures)** (Impact: 1.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Race Conditions:* 41 instances
* *Amplified Cascading Flux:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 80
* *Async & Concurrency (weighted view):* 264
* *State Mutation (weighted view):* 100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 280`, Calls & Signatures With Arguments `args: 234`, Function Declarations `func_start: 12`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 84`, State Mutation `state_mutation: 98`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 59`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 274`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` event-handler.js, tooltip.js, index.js, fixture.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `js/tests/unit/modal.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.789)
- **Top Global Matches:** file_cluster_10: 5.789, file_cluster_2: 9.305, file_cluster_13: 9.725
- **Magnitude:** 366.8 | **LOC:** 1330 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (66.2%), Complexity Load (formerly Cognitive Load) (34.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `shownCallback` **(Callbacks & Closures)** (Impact: 1.3)
  * `shownCallback` **(Callbacks & Closures)** (Impact: 1.3)
  * `shownCallback` **(Callbacks & Closures)** (Impact: 1.3)
  * `shownCallback` **(Callbacks & Closures)** (Impact: 1.3)
  * `shownCallback` **(Callbacks & Closures)** (Impact: 1.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 39 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 250
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 249`, Calls & Signatures With Arguments `args: 205`, Function Declarations `func_start: 12`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 57`, State Mutation `state_mutation: 79`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Async & Concurrency `concurrency: 55`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 185`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` event-handler.js, modal.js, scrollbar.js, fixture.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `js/tests/unit/carousel.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.25)
- **Top Global Matches:** file_cluster_10: 5.25, file_cluster_2: 8.319, file_cluster_13: 8.996
- **Magnitude:** 303.58 | **LOC:** 1573 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (65.4%), Complexity Load (formerly Cognitive Load) (17.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onSlide` **(Callbacks & Closures)** (Impact: 2.0)
  * `onSlid` **(Callbacks & Closures)** (Impact: 2.0)
  * `onSlide2` **(Callbacks & Closures)** (Impact: 1.6)
  * `onSlid2` **(Callbacks & Closures)** (Impact: 1.6)
  * `doneTest` **(Callbacks & Closures)** (Impact: 1.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 25 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 159
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 185`, Calls & Signatures With Arguments `args: 143`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 63`, State Mutation `state_mutation: 100`
* *Architecture:* Async & Concurrency `concurrency: 34`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 216`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` carousel.js, event-handler.js, index.js, swipe.js, fixture.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `js/src/tooltip.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.349)
- **Top Global Matches:** file_cluster_15: 6.349, file_cluster_11: 6.778, file_cluster_10: 6.935
- **Magnitude:** 284.76 | **LOC:** 634 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **7**; blast radius 2.526; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (60.8%), Connectivity (formerly Api Exposure) (49.1%), Complexity Load (formerly Cognitive Load) (36.5%)
- **Documentation Coverage:** 98.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `show` **(I/O & Config Routines)** (Impact: 13.8)
  * `_setListeners` **(Callbacks & Closures)** (Impact: 13.1)
  * `hide` **(I/O & Config Routines)** (Impact: 9.1)
  * `_configAfterMerge` **(Compute Cores)** (Impact: 8.1)
  * `_getConfig` **(Compute Cores)** (Impact: 8.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 33 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 109
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 43`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.526
  * `Betweenness (structural):` 0.000116 | `Closeness (structural):` 0.008267
  * `Imports (Out-Degree: 7):` base-component.js, event-handler.js, manipulator.js, index.js, sanitizer.js, template-factory.js, core
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `js/src/dom/event-handler.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.984)
- **Top Global Matches:** file_cluster_15: 5.984, file_cluster_11: 8.194, file_cluster_10: 8.242
- **Magnitude:** 220.32 | **LOC:** 318 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **28** in-repo importer(s); it depends on **1**; blast radius 12.383; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.8%), Guard Balance (formerly Safety Score) (56.9%), Connectivity (formerly Api Exposure) (52.0%), Complexity Load (formerly Cognitive Load) (34.2%)
- **Documentation Coverage:** 96.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addHandler` **(Many-Argument Workhorses)** (Impact: 34.0)
  * `off` **(Many-Argument Workhorses)** (Impact: 28.6)
  * `trigger` **(Many-Argument Workhorses)** (Impact: 19.9)
  * `bootstrapDelegationHandler` **(Compute Cores)** (Impact: 13.1)
  * `handler` **(Compute Cores)** (Impact: 9.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 19`
* *Risk/State:* State Mutation `state_mutation: 19`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.383
  * `Betweenness (structural):` 1.1e-05 | `Closeness (structural):` 0.059174
  * `Imports (Out-Degree: 1):` index.js
  * `Imported By (In-Degree: 28):` (Excluded from Brief to save tokens)

### `js/tests/unit/tab.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.677)
- **Top Global Matches:** file_cluster_10: 5.677, file_cluster_2: 8.473, file_cluster_13: 9.216
- **Magnitude:** 220.32 | **LOC:** 1253 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (62.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expectDone` **(Callbacks & Closures)** (Impact: 1.3)
  * `expectDone` **(Callbacks & Closures)** (Impact: 1.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 20 instances
* *Async & Concurrency (weighted view):* 128
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 149`, Calls & Signatures With Arguments `args: 123`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 46`, State Mutation `state_mutation: 69`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Async & Concurrency `concurrency: 28`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 180`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` tab.js, fixture.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `js/tests/unit/offcanvas.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.133)
- **Top Global Matches:** file_cluster_10: 6.133, file_cluster_2: 9.342, file_cluster_13: 9.809
- **Magnitude:** 219.56 | **LOC:** 915 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (68.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expectEnd` **(Callbacks & Closures)** (Impact: 1.3)
  * `expectEnd` **(Callbacks & Closures)** (Impact: 1.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 22 instances
* *Async & Concurrency (weighted view):* 136
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 160`, Calls & Signatures With Arguments `args: 132`, Function Declarations `func_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 47`, State Mutation `state_mutation: 67`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Async & Concurrency `concurrency: 26`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 166`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` event-handler.js, offcanvas.js, index.js, scrollbar.js, fixture.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `js/tests/unit/collapse.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.925)
- **Top Global Matches:** file_cluster_10: 5.925, file_cluster_2: 8.88, file_cluster_13: 9.286
- **Magnitude:** 216.14 | **LOC:** 1063 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 1.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (61.3%), Complexity Load (formerly Cognitive Load) (18.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `target2Shown` **(Callbacks & Closures)** (Impact: 2.9)
  * `handlerNestedCollapseOne` **(Callbacks & Closures)** (Impact: 1.8)
  * `el` **(Callbacks & Closures)** (Impact: 1.5)
  * `firstTest` **(I/O & Config Routines)** (Impact: 1.4)
  * `secondTest` **(State Mutators)** (Impact: 1.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 20 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 122
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 123`, Function Declarations `func_start: 8`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 40`, State Mutation `state_mutation: 54`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Async & Concurrency `concurrency: 22`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 183`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` collapse.js, event-handler.js, fixture.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `js/src/carousel.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.603)
- **Top Global Matches:** file_cluster_10: 6.603, file_cluster_15: 6.651, file_cluster_11: 7.175
- **Magnitude:** 183.5 | **LOC:** 475 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 1.69; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.5%), Concurrency Surface (formerly Concurrency) (66.1%), Guard Balance (formerly Safety Score) (55.5%), Connectivity (formerly Api Exposure) (40.3%)
- **Documentation Coverage:** 97.2973% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_slide` **(Compute Cores)** (Impact: 20.9)
  * `to` **(Compute Cores)** (Impact: 9.5)
  * `jQueryInterface` **(Compute Cores)** (Impact: 9.4)
    * *Intent:* // Static
  * `_directionToOrder` **(Compute Cores)** (Impact: 6.0)
  * `_orderToDirection` **(Compute Cores)** (Impact: 6.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 10 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 20`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.69
  * `Betweenness (structural):` 3e-05 | `Closeness (structural):` 0.005952
  * `Imports (Out-Degree: 6):` base-component.js, event-handler.js, manipulator.js, selector-engine.js, index.js, swipe.js
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `site/src/assets/examples/cheatsheet-rtl/index.astro` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.715)
- **Top Global Matches:** file_cluster_13: 5.715, file_cluster_2: 7.421, file_cluster_17: 8.055
- **Magnitude:** 179.62 | **LOC:** 1599 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (13.3%), Concurrency Surface (formerly Concurrency) (13.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 629`, Calls & Signatures With Arguments `args: 436`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 293`, Public / Exported Surface `api: 132`, Async & Concurrency `concurrency: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 53`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `site/src/assets/examples/cheatsheet/index.astro` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.785)
- **Top Global Matches:** file_cluster_13: 5.785, file_cluster_2: 7.486, file_cluster_17: 8.098
- **Magnitude:** 178.94 | **LOC:** 1563 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (13.3%), Concurrency Surface (formerly Concurrency) (13.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 614`, Calls & Signatures With Arguments `args: 473`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 293`, Public / Exported Surface `api: 132`, Async & Concurrency `concurrency: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 53`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `js/tests/unit/scrollspy.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.28)
- **Top Global Matches:** file_cluster_10: 6.28, file_cluster_12: 8.448, file_cluster_2: 8.882
- **Magnitude:** 172.6 | **LOC:** 981 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 1.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (98.4%), Guard Balance (formerly Safety Score) (64.7%), Complexity Load (formerly Cognitive Load) (17.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testElementIsActiveAfterScroll` **(Callbacks & Closures)** (Impact: 5.4)
  * `onScrollStop` **(Callbacks & Closures)** (Impact: 4.8)
  * `expectToBeCloseToArray` **(Callbacks & Closures)** (Impact: 3.8)
    * *Intent:* // See https://stackoverflow.com/a/45592926
  * `getElementScrollSpy` **(Callbacks & Closures)** (Impact: 3.0)
  * `onScroll` **(Callbacks & Closures)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 64
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 37`, State Mutation `state_mutation: 55`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Async & Concurrency `concurrency: 14`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 123`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` event-handler.js, scrollspy.js, fixture.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `js/tests/visual/dropdown.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.526)
- **Top Global Matches:** file_cluster_13: 5.526, file_cluster_2: 7.288, file_cluster_17: 8.074
- **Magnitude:** 169.33 | **LOC:** 206 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.289; role: Isolated/Orphan
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (7.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 62`, Public / Exported Surface `api: 6`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` bootstrap.min.css, bootstrap.bundle.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `js/src/dropdown.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.659)
- **Top Global Matches:** file_cluster_4: 7.659, file_cluster_15: 8.499, file_cluster_11: 8.598
- **Magnitude:** 161.18 | **LOC:** 456 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 1.745; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (73.2%), Guard Balance (formerly Safety Score) (53.9%), Connectivity (formerly Api Exposure) (40.6%), Complexity Load (formerly Cognitive Load) (16.2%)
- **Documentation Coverage:** 92.3077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `clearMenus` **(Compute Cores)** (Impact: 25.9)
  * `dataApiKeydownHandler` **(Compute Cores)** (Impact: 16.1)
  * `_getPlacement` **(I/O & Config Routines)** (Impact: 9.4)
  * `show` **(I/O & Config Routines)** (Impact: 8.7)
  * `_completeHide` **(Compute Cores)** (Impact: 8.3)
    * *Intent:* // Private
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 14`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.745
  * `Betweenness (structural):` 2.6e-05 | `Closeness (structural):` 0.005952
  * `Imports (Out-Degree: 5):` base-component.js, event-handler.js, manipulator.js, selector-engine.js, index.js, core
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `js/src/util/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.309)
- **Top Global Matches:** file_cluster_10: 6.309, file_cluster_15: 8.239, file_cluster_12: 8.572
- **Magnitude:** 160.78 | **LOC:** 307 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **31** in-repo importer(s); blast radius 32.041; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (58.2%), Complexity Load (formerly Cognitive Load) (33.5%), Connectivity (formerly Api Exposure) (32.5%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getNextActiveElement` **(Many-Argument Workhorses)** (Impact: 14.3)
    * *Intent:* /** * Return the previous/next element of a list. * */
  * `isVisible` **(Compute Cores)** (Impact: 12.6)
  * `findShadowRoot` **(Compute Cores)** (Impact: 9.6)
  * `executeAfterTransition` **(Callbacks & Closures)** (Impact: 9.4)
  * `isDisabled` **(Compute Cores)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 13`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 1`
* *Defense:* Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 32.041
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.070057
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 31):` (Excluded from Brief to save tokens)

### `js/tests/unit/dom/event-handler.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.529)
- **Top Global Matches:** file_cluster_10: 6.529, file_cluster_11: 9.21, file_cluster_2: 9.826
- **Magnitude:** 153.34 | **LOC:** 481 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 1.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (63.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `moveMouse` **(Callbacks & Closures)** (Impact: 2.3)
  * `oneListener` **(State Mutators)** (Impact: 1.1)
  * `oneListener` **(State Mutators)** (Impact: 1.1)
  * `handler` **(Callbacks & Closures)** (Impact: 1.1)
  * `handler` **(Callbacks & Closures)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Async & Concurrency (weighted view):* 105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 7`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 17`, State Mutation `state_mutation: 32`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 25`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 60`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` event-handler.js, index.js, fixture.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `js/tests/unit/toast.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.83)
- **Top Global Matches:** file_cluster_10: 5.83, file_cluster_2: 9.121, file_cluster_13: 9.639
- **Magnitude:** 151.68 | **LOC:** 673 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (65.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expected` **(Callbacks & Closures)** (Impact: 1.6)
  * `assertDone` **(Callbacks & Closures)** (Impact: 1.3)
  * `assertDone` **(Callbacks & Closures)** (Impact: 1.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Async & Concurrency (weighted view):* 98
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 28`, State Mutation `state_mutation: 39`
* *Architecture:* Async & Concurrency `concurrency: 23`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 95`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` toast.js, fixture.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `js/src/scrollspy.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.582)
- **Top Global Matches:** file_cluster_10: 6.582, file_cluster_11: 6.953, file_cluster_15: 7.026
- **Magnitude:** 137.98 | **LOC:** 297 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 1.836; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.5%), Complexity Load (formerly Cognitive Load) (36.6%), Connectivity (formerly Api Exposure) (36.1%)
- **Documentation Coverage:** 95.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_observerCallback` **(Compute Cores)** (Impact: 14.6)
    * *Intent:* // The logic of selection
  * `jQueryInterface` **(Callbacks & Closures)** (Impact: 7.8)
    * *Intent:* // Static
  * `_activateParents` **(Compute Cores)** (Impact: 6.5)
  * `_configAfterMerge` **(Callbacks & Closures)** (Impact: 6.3)
    * *Intent:* // Private
  * `_maybeEnableSmoothScroll` **(I/O & Config Routines)** (Impact: 6.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 22`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.836
  * `Betweenness (structural):` 2.6e-05 | `Closeness (structural):` 0.005952
  * `Imports (Out-Degree: 4):` base-component.js, event-handler.js, selector-engine.js, index.js
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `js/src/modal.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.577)
- **Top Global Matches:** file_cluster_10: 6.577, file_cluster_15: 6.583, file_cluster_11: 6.934
- **Magnitude:** 131.66 | **LOC:** 379 | **CtrlFlow:** 13.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 1.745; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Guard Balance (formerly Safety Score) (58.6%), Connectivity (formerly Api Exposure) (38.5%), Complexity Load (formerly Cognitive Load) (34.2%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_addEventListeners` **(Callbacks & Closures)** (Impact: 10.9)
  * `_adjustDialog` **(I/O & Config Routines)** (Impact: 7.8)
    * *Intent:* /** * The following methods are used to handle overflowing modals */
  * `_showElement` **(Compute Cores)** (Impact: 7.4)
  * `show` **(Compute Cores)** (Impact: 6.9)
  * `_triggerBackdropTransition` **(Callbacks & Closures)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.745
  * `Betweenness (structural):` 4.5e-05 | `Closeness (structural):` 0.005952
  * `Imports (Out-Degree: 8):` base-component.js, event-handler.js, selector-engine.js, backdrop.js, component-functions.js, focustrap.js, index.js, scrollbar.js
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `js/tests/unit/popover.spec.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.016)
- **Top Global Matches:** file_cluster_10: 7.016, file_cluster_11: 9.003, file_cluster_15: 9.588
- **Magnitude:** 129.36 | **LOC:** 512 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 1.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (66.3%), Complexity Load (formerly Cognitive Load) (29.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `title` **(Parameter Forwarders)** (Impact: 1.6)
  * `content` **(Parameter Forwarders)** (Impact: 1.6)
  * `title` **(Callbacks & Closures)** (Impact: 1.1)
  * `content` **(Callbacks & Closures)** (Impact: 1.1)
  * `title` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 72
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 25`, State Mutation `state_mutation: 38`
* *Architecture:* Async & Concurrency `concurrency: 12`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 107`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` event-handler.js, popover.js, fixture.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `site/src/libs/remark.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.29)
- **Top Global Matches:** file_cluster_9: 8.29, file_cluster_10: 8.715, file_cluster_12: 8.912
- **Magnitude:** 129.3 | **LOC:** 162 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 1.554; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.9%), Complexity Load (formerly Cognitive Load) (56.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `remarkBsConfigPlugin` **(Compute Cores)** (Impact: 20.8)
  * `replaceInFrontmatter` **(Compute Cores)** (Impact: 13.0)
  * `remarkBsConfig` **(Callbacks & Closures)** (Impact: 12.8)
    * *Intent:* // A remark plugin to replace config values embedded in markdown (or MDX) files. // For example, [[c...
  * `remarkBsDocsrefPlugin` **(Compute Cores)** (Impact: 11.4)
  * `getConfigValueAtPath` **(Defensive Guards)** (Impact: 7.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.554
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002646
  * `Imports (Out-Degree: 2):` config, path, mdast, mdast-util-mdx-jsx, unified, unist-util-visit
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `js/src/collapse.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.595)
- **Top Global Matches:** file_cluster_15: 6.595, file_cluster_10: 6.988, file_cluster_11: 7.124
- **Magnitude:** 112.64 | **LOC:** 298 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **4**; blast radius 1.943; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Guard Balance (formerly Safety Score) (58.3%), Connectivity (formerly Api Exposure) (36.1%), Complexity Load (formerly Cognitive Load) (23.3%)
- **Documentation Coverage:** 89.4737% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Compute Cores)** (Impact: 11.8)
  * `show` **(I/O & Config Routines)** (Impact: 10.7)
  * `hide` **(I/O & Config Routines)** (Impact: 9.0)
  * `jQueryInterface` **(Compute Cores)** (Impact: 8.0)
    * *Intent:* // Static
  * `_addAriaAndCollapsedClass` **(Compute Cores)** (Impact: 5.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 20`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.943
  * `Betweenness (structural):` 8.1e-05 | `Closeness (structural):` 0.008267
  * `Imports (Out-Degree: 4):` base-component.js, event-handler.js, selector-engine.js, index.js
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `js/src/tab.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.21)
- **Top Global Matches:** file_cluster_15: 6.21, file_cluster_10: 6.405, file_cluster_11: 7.243
- **Magnitude:** 108.08 | **LOC:** 316 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 2.019; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (64.4%), Guard Balance (formerly Safety Score) (53.2%), Connectivity (formerly Api Exposure) (24.4%), Debt Markers (formerly Tech Debt) (11.6%)
- **Documentation Coverage:** 95.2381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_keydown` **(Compute Cores)** (Impact: 9.6)
  * `jQueryInterface` **(Callbacks & Closures)** (Impact: 7.8)
    * *Intent:* // Static
  * `show` **(I/O & Config Routines)** (Impact: 7.1)
    * *Intent:* // Public
  * `_activate` **(Compute Cores)** (Impact: 6.4)
    * *Intent:* // Private
  * `_deactivate` **(Compute Cores)** (Impact: 6.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.019
  * `Betweenness (structural):` 3.2e-05 | `Closeness (structural):` 0.005952
  * `Imports (Out-Degree: 4):` base-component.js, event-handler.js, selector-engine.js, index.js
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `site/src/libs/placeholder.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.955)
- **Top Global Matches:** file_cluster_9: 6.955, file_cluster_15: 8.686, file_cluster_0: 8.747
- **Magnitude:** 105.78 | **LOC:** 252 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 1.289; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.2%), Complexity Load (formerly Cognitive Load) (23.4%)
- **Documentation Coverage:** 55.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getPlaceholder` **(Compute Cores)** (Impact: 19.3)
    * *Intent:* /** * Generates all the placeholder attributes and options required to render a placeholder. * @see ...
  * `sanitizeHtmlAttributesFromMdx` **(Compute Cores)** (Impact: 12.2)
  * `renderPlaceholderToString` **(Compute Cores)** (Impact: 9.9)
  * `replacePlaceholdersInHtml` **(Callbacks & Closures)** (Impact: 8.0)
    * *Intent:* * Replaces placeholders described using the `<Placeholder />` component in HTML markup with the expe...
  * `getPlaceholderSrc` **(Many-Argument Workhorses)** (Impact: 7.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 13`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.289
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` data, types, htmlparser2
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `js/src/modal.js` (JAVASCRIPT) | Magnitude: 131.66 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 225), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Variable Declarations (core_var_decl: 45), Calls & Signatures With Arguments (args: 33)
- `js/tests/visual/modal.html` (HTML) | Magnitude: 58.98 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 236), Variable Declarations (core_var_decl: 90), Decorators, Annotations & Attributes (decorators: 88), Structural Keywords (return/def/void/export) (structural_boundaries: 84)
- `scss/mixins/_clearfix.scss` (CSS) | Magnitude: 0.68 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Closures & Lambdas (closures: 1)
- `js/src/carousel.js` (JAVASCRIPT) | Magnitude: 183.5 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 281), Variable Declarations (core_var_decl: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Branches & Conditionals (branch: 43)
- `js/src/util/swipe.js` (JAVASCRIPT) | Magnitude: 72.6 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 20), Calls & Signatures With Arguments (args: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `site/src/libs/path.ts` (TYPESCRIPT) | Magnitude: 30.48 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 7)
- `js/tests/unit/util/component-functions.spec.js` (JAVASCRIPT) | Magnitude: 9.96 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), Variable Declarations (core_var_decl: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Test Assertions (test: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `js/tests/visual/toast.html` (HTML) | Magnitude: 80.67 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Variable Declarations (core_var_decl: 23), snake_case Names (design_snake_case: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 22)
- `site/src/pages/docs/[version]/examples/index.astro` (HTML) | Magnitude: 15.6 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8), Decorators, Annotations & Attributes (decorators: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `js/src/util/template-factory.js` (JAVASCRIPT) | Magnitude: 67.54 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 98), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Calls & Signatures With Arguments (args: 15), Function Declarations (func_start: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `.github/workflows/codeql.yml` (YAML) | Magnitude: 16.76 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Calls & Signatures With Arguments (args: 5), Imports & Includes (import: 4), Immutability (const/readonly/final) (immutability_locks: 4)
- `.github/workflows/cspell.yml` (YAML) | Magnitude: 17.58 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Calls & Signatures With Arguments (args: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Imports & Includes (import: 2)
- `.github/workflows/calibreapp-image-actions.yml` (YAML) | Magnitude: 16.52 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Documentation Blocks (doc: 2)
- `.github/workflows/scorecard.yml` (YAML) | Magnitude: 15.74 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Calls & Signatures With Arguments (args: 8), Imports & Includes (import: 4), Immutability (const/readonly/final) (immutability_locks: 4)
- `site/src/types/auto-import.d.ts` (TYPESCRIPT) | Magnitude: 1.41 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 26), Public / Exported Surface (api: 13), Branches & Conditionals (branch: 12), Imports & Includes (import: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `.github/workflows/issue-labeled.yml` (YAML) | Magnitude: 16.44 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Branches & Conditionals (branch: 3), Calls & Signatures With Arguments (args: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `scss/helpers/_color-bg.scss` (CSS) | Magnitude: 0.66 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 4), Immutability (const/readonly/final) (immutability_locks: 2), Class / Struct Declarations (class_start: 1), Defensive Checks (assert/try/guards) (safety: 1)
- `site/src/components/header/LinkItem.astro` (HTML) | Magnitude: 16.42 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Variable Declarations (core_var_decl: 2), snake_case Names (design_snake_case: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1)
- `.github/workflows/js.yml` (YAML) | Magnitude: 12.72 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Calls & Signatures With Arguments (args: 5), Function Declarations (func_start: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `scss/_helpers.scss` (CSS) | Magnitude: 0.76 | Delta: **0.162** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Imports & Includes (import: 12)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `.github/workflows/issue-labeled.yml` -> Churn: **52.53%** | Cog Load: 4.7619% | Debt: 62.2459%

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `js/src/base-component.js` -> **Severity: 0.026** (Bridge: 0.0003 * Flux: 99.9977%)
- `js/src/tooltip.js` -> **Severity: 0.012** (Bridge: 0.0001 * Flux: 99.8907%)
- `js/src/collapse.js` -> **Severity: 0.008** (Bridge: 0.0001 * Flux: 99.4087%)
- `js/src/modal.js` -> **Severity: 0.004** (Bridge: 0.0 * Flux: 99.4578%)
- `js/src/toast.js` -> **Severity: 0.004** (Bridge: 0.0 * Flux: 97.3739%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `js/src/util/index.js` -> **Severity: 4.076** (Embedded: 0.0701 * Error Risk: 58.1846%)
- `js/src/dom/event-handler.js` -> **Severity: 3.369** (Embedded: 0.0592 * Error Risk: 56.9283%)
- `js/tests/helpers/fixture.js` -> **Severity: 3.137** (Embedded: 0.0496 * Error Risk: 63.2477%)
- `js/src/base-component.js` -> **Severity: 2.23** (Embedded: 0.0364 * Error Risk: 61.1959%)
- `js/src/dom/selector-engine.js` -> **Severity: 2.221** (Embedded: 0.038 * Error Risk: 58.4751%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `js/src/util/index.js` -> **Severity: 2563.28** (Blast Radius: 32.041 * Doc Risk: 80.0%)
- `site/src/libs/validation.ts` -> **Severity: 1245.4** (Blast Radius: 12.454 * Doc Risk: 100.0%)
- `js/src/dom/event-handler.js` -> **Severity: 1197.024** (Blast Radius: 12.383 * Doc Risk: 96.6667%)
- `site/src/libs/config.ts` -> **Severity: 1194.1** (Blast Radius: 11.941 * Doc Risk: 100.0%)
- `js/tests/helpers/fixture.js` -> **Severity: 1122.2** (Blast Radius: 11.222 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2759 call pairs -- scoped 29.1%, unique 0.0%, ambiguous 2.1%, external 68.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 2449 | 30.1% | 0.0% | 2.4% | 67.6% |
| typescript | 240 | 27.5% | 0.0% | 0.0% | 72.5% |
| html | 70 | 1.4% | 0.0% | 0.0% | 98.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 114 source files by call graph, 0 headers by include count, 385 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `js/src/base-component.js` | 27 | 36 | 27 |
| `js/src/util/index.js` | 24 | 38 | 50 |
| `site/src/libs/config.ts` | 9 | 12 | 6 |
| `js/src/util/scrollbar.js` | 6 | 5 | 8 |
| `site/src/libs/path.ts` | 6 | 12 | 9 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| zod | 4 | 4 | 0 |
| @libs/config | 2 | 2 | 0 |
| @libs/path | 2 | 2 | 0 |
| @popperjs/core | 2 | 2 | 0 |
| @stackblitz/sdk | 2 | 2 | 0 |
| astro:content | 2 | 2 | 0 |
| hast | 2 | 2 | 0 |
| js-yaml | 2 | 2 | 0 |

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
