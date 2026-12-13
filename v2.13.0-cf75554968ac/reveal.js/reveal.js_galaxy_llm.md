# ARCHITECTURAL_BRIEF: reveal.js
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/hakimel/reveal.js.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 164 analyzed artifact(s), 20190 LOC.
- **Load-bearing artifact:** `css/theme/template/theme.scss` -- 15 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `js/reveal.js` -- pulls in 25 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `js/reveal.js` at magnitude 1392.3 (structural weight, not risk).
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
| Total Artifacts | 228 |
| Analyzed Artifacts (Scanned) | 164 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 64 |
| Total LOC | 20190 |
| Volatility Index | 0.006 |
| % Scanned of codebase = | 71.9% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7524 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4314 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.4091 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 10 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 47 | 3791 | 28.7% |
| JAVASCRIPT | 40 | 6636 | 24.4% |
| HTML | 32 | 5614 | 19.5% |
| CSS | 24 | 3109 | 14.6% |
| MARKDOWN | 8 | 0 | 4.9% |
| JSON | 6 | 995 | 3.7% |
| PLAINTEXT | 4 | 0 | 2.4% |
| YAML | 3 | 45 | 1.8% |

## 4.1 SOURCE ENCODINGS
All 164 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 38%, Declarative / Non-Code 27%, Large Core Modules (3) 9%, Callbacks & Closures Files 7%, State Mutators Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 152 | 92.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 12 | 7.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 64*

**Composition by Extension & Reason:**
- `.css`: 18x Excluded (ignored directory: dist), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ts`: 13x Excluded (ignored directory: dist)
- `.js`: 7x Excluded (ignored directory: dist)
- `.mjs`: 7x Excluded (ignored directory: dist)
- `no_extension`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.woff`: 5x Excluded (Explicitly Denied Extension: '.woff')
- `.png`: 2x Excluded (Explicitly Denied Extension: '.png')
- `.json`: 1x Excluded (Massive Static Asset Blob: 3895 LOC), 1x Excluded (Massive Static Asset Blob: 3959 LOC)
- `.wav`: 1x Excluded (Explicitly Denied Extension: '.wav')
- `.mp4`: 1x Excluded (Explicitly Denied Extension: '.mp4')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.1 | 15.7 | 4.2 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 82.6 | 28.5 | 19.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 21.1 | 0.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 11.8 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 19.0 | 7.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 15.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 28.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 6.7 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.6 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 78.9 | 9.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 27.5 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 72 | 23 | 1 | `react/src/components/deck.test.tsx` |
| cleanup | 102 | 25 | 1 | `js/reveal.js` |
| guards | 233 | 32 | 4 | `css/print/paper.scss` |
| danger | 120 | 35 | 3 | `plugin/notes/speaker-view.html` |
| concurrency | 312 | 49 | 4 | `react/src/components/deck.test.tsx` |
| connectivity | 577 | 105 | 8 | `js/reveal.d.ts` |
| io | 314 | 25 | 3 | `demo.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 23 | 5 | 0 | `plugin/notes/speaker-view.html` |
| time | 15 | 4 | 0 | `plugin/notes/speaker-view.html` |
| serialization | 21 | 6 | 0 | `plugin/notes/speaker-view.html` |
| regex | 281 | 40 | 4 | `test/test.html` |
| events | 200 | 40 | 3 | `js/reveal.js` |
| tests | 633 | 23 | 8 | `test/test.html` |
| docs | 585 | 89 | 7 | `js/reveal.d.ts` |
| debt | 37 | 16 | 0 | `scripts/test.js` |
| mutation | 3971 | 108 | 70 | `js/reveal.js` |
| dead_code | 2 | 2 | 0 | `js/controllers/location.js` |
| credential | 47 | 1 | 0 | `react/demo/package-lock.json` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 5 | 3 | 0 | `react/demo/src/demo-app.tsx` |
| ui | 563 | 47 | 6 | `react/src/components/deck.test.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `demo.html` (Hits: 100)
- `examples/auto-animate.html` (Hits: 41)
- `examples/layout-helpers.html` (Hits: 40)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **theme.scss** (`css/theme/template/theme.scss`) — 15 inbound connections
2. **mixins.scss** (`css/theme/template/mixins.scss`) — 14 inbound connections
3. **settings.scss** (`css/theme/template/settings.scss`) — 14 inbound connections
4. **util.ts** (`js/utils/util.ts`) — 12 inbound connections
5. **types.ts** (`react/src/types.ts`) — 9 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **reveal.js** (`js/reveal.js`) — 25 outbound dependencies
2. **demo.html** (`demo.html`) — 10 outbound dependencies
3. **index.ts** (`react/src/index.ts`) — 9 outbound dependencies
4. **markdown.html** (`examples/markdown.html`) — 8 outbound dependencies
5. **scroll.html** (`examples/scroll.html`) — 8 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `onDocumentKeyDown` **(Compute Cores)** (@ `js/controllers/keyboard.js`) -> Impact: **194.7** | LOC: 273
  * *Intent:* /** * Handler for the document level 'keydown' event. * */
- `Plugin` **(I/O & Config Routines)** (@ `plugin/markdown/plugin.js`) -> Impact: **101.8** | LOC: 456
- `slide` **(Many-Argument Workhorses)** (@ `js/reveal.js`) -> Impact: **94.7** | LOC: 194
  * *Intent:* /** * Steps from the current point in the presentation to the * slide which matches the specified horizontal and vertical * indices. * * target slide ...
- `autoAnimateElements` **(Many-Argument Workhorses)** (@ `js/controllers/autoanimate.js`) -> Impact: **57.6** | LOC: 123
  * *Intent:* /** * Creates a FLIP animation where the `to` element starts out * in the `from` element position and animates to its original * state. * * auto-anima...
- `load` **(Many-Argument Workhorses)** (@ `js/controllers/slidecontent.js`) -> Impact: **56.0** | LOC: 150
  * *Intent:* /** * Called when the given slide is within the configured view * distance. Shows the slide element and loads any content * that is set to load lazily...
- `Plugin` **(I/O & Config Routines)** (@ `plugin/search/plugin.js`) -> Impact: **54.8** | LOC: 236
  * *Intent:* /*! * Handles finding a text string anywhere in the slides and showing the next occurrence to the user * by navigatating to that slide and highlightin...
- `onTouchMove` **(Compute Cores)** (@ `js/controllers/touch.js`) -> Impact: **52.6** | LOC: 90
  * *Intent:* /** * Handler for the 'touchmove' event. * */
- `update` **(Compute Cores)** (@ `js/controllers/backgrounds.js`) -> Impact: **52.1** | LOC: 136
  * *Intent:* /** * Updates the background elements to reflect the current * slide. * * all vertical slides (not just the present) will be updated. */
- `updateSlides` **(Many-Argument Workhorses)** (@ `js/reveal.js`) -> Impact: **50.9** | LOC: 117
  * *Intent:* /** * Updates one dimension of slides by showing the slide * with the specified index. * * the group of slides we are working with * shown * * might d...
- `Code` **(Compute Cores)** (@ `react/src/components/code.tsx`) -> Impact: **47.1** | LOC: 94

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `js/controllers` | 19 | 3522.96 | 47.55% | 2.58% |
| `js` | 4 | 1453.32 | 21.47% | 0.0% |
| `examples` | 13 | 1357.3 | 0.0% | 0.0% |
| `test` | 17 | 1336.15 | 3.01% | 0.0% |
| `react/src/components` | 12 | 1059.45 | 13.45% | 0.0% |
| `__monolith__` | 9 | 561.56 | 1.58% | 0.0% |
| `plugin/notes` | 4 | 514.02 | 23.67% | 0.0% |
| `plugin/markdown` | 3 | 502.6 | 25.6% | 2.95% |
| `react/src/utils` | 2 | 309.28 | 35.41% | 0.0% |
| `plugin/search` | 3 | 293.16 | 28.21% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `js/controllers/location.js` -> **21.1002%** Exposure
- `js/controllers/touch.js` -> **17.4995%** Exposure
- `js/controllers/slidecontent.js` -> **10.4529%** Exposure
- `plugin/markdown/plugin.js` -> **8.8628%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `js/components/playback.js` -> **100.0%** Exposure
- `js/controllers/autoanimate.js` -> **100.0%** Exposure
- `js/controllers/backgrounds.js` -> **100.0%** Exposure
- `js/controllers/controls.js` -> **100.0%** Exposure
- `js/controllers/fragments.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `react/src/components/deck.test.tsx` -> **0** Orphaned Functions | **5** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `203` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `js/reveal.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.302)
- **Top Global Matches:** file_cluster_4: 7.302, file_cluster_15: 9.069, file_cluster_10: 9.777
- **Magnitude:** 1392.3 | **LOC:** 2962 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **25**; blast radius 6.161; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.8%), Connectivity (formerly Api Exposure) (46.2%)
- **Documentation Coverage:** 23.6842% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `slide` **(Many-Argument Workhorses)** (Impact: 94.7)
    * *Intent:* /** * Steps from the current point in the presentation to the * slide which matches the specified ho...
  * `updateSlides` **(Many-Argument Workhorses)** (Impact: 50.9)
    * *Intent:* /** * Updates one dimension of slides by showing the slide * with the specified index. * * the group...
  * `updateSlidesVisibility` **(I/O & Config Routines)** (Impact: 31.5)
    * *Intent:* /** * Optimization method; hide all slides that are far away * from the present slide. */
  * `cueAutoSlide` **(I/O & Config Routines)** (Impact: 28.6)
    * *Intent:* /** * Cues a new automated slide if enabled in the config. */
  * `layout` **(I/O & Config Routines)** (Impact: 24.7)
    * *Intent:* /** * Applies JavaScript-controlled layout rules to the * presentation. */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 161 instances
* *Async & Concurrency (weighted view):* 27
* *State Mutation (weighted view):* 519
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 286`, Structural Keywords (return/def/void/export) `structural_boundaries: 201`, Calls & Signatures With Arguments `args: 123`, Function Declarations `func_start: 99`
* *Risk/State:* State Mutation `state_mutation: 197`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 25`
* *Defense:* Documentation Blocks `doc: 81`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.161
  * `Betweenness (structural):` 0.000985 | `Closeness (structural):` 0.006135
  * `Imports (Out-Degree: 25):` package.json, playback, config.ts, autoanimate, backgrounds, controls, focus, fragments...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `js/controllers/scrollview.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.033)
- **Top Global Matches:** file_cluster_10: 8.033, file_cluster_4: 8.495, file_cluster_15: 8.995
- **Magnitude:** 471.28 | **LOC:** 924 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 4.533; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.2%), Complexity Load (formerly Cognitive Load) (47.7%)
- **Documentation Coverage:** 36.1702% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createPageElement` **(Many-Argument Workhorses)** (Impact: 32.0)
    * *Intent:* // Creates a new page element and appends the given slide/bg // to it.
  * `syncPages` **(I/O & Config Routines)** (Impact: 25.9)
    * *Intent:* /** * Updates our pages to match the latest configuration and * presentation size. */
  * `activate` **(I/O & Config Routines)** (Impact: 24.4)
    * *Intent:* /** * Activates the scroll view. This rearranges the presentation DOM * by—among other things—wrappi...
  * `syncScrollPosition` **(I/O & Config Routines)** (Impact: 17.8)
    * *Intent:* /** * Reads the current scroll position and updates our active * trigger states accordingly. */
  * `toggle` **(State Mutators)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 56 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 229
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 117`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 24`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00818
  * `Imports (Out-Degree: 2):` constants, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `plugin/markdown/plugin.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.796)
- **Top Global Matches:** file_cluster_4: 7.796, file_cluster_6: 9.241, file_cluster_9: 13.541
- **Magnitude:** 470.7 | **LOC:** 488 | **CtrlFlow:** 26.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 7.998; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (97.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.2%)
- **Documentation Coverage:** 55.1724% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Plugin` **(I/O & Config Routines)** (Impact: 101.8)
  * `addAttributes` **(Many-Argument Workhorses)** (Impact: 46.0)
    * *Intent:* /** * Add attributes to the parent element of a text node, * or the element of an attribute node. */
  * `slidify` **(Many-Argument Workhorses)** (Impact: 24.1)
    * *Intent:* /** * Parses a data string into multiple slides based * on the passed in separator arguments. */
  * `init` **(Compute Cores)** (Impact: 17.8)
    * *Intent:* /** * Starts processing and converting Markdown within the * current reveal.js deck. */
  * `loadExternalMarkdown` **(Defensive Guards)** (Impact: 13.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 42 instances
* *Async & Concurrency (weighted view):* 22
* *State Mutation (weighted view):* 142
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 18`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 58`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006135
  * `Imports (Out-Degree: 0):` marked, marked-smartypants
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/test-markdown.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.984)
- **Top Global Matches:** file_cluster_10: 4.984, file_cluster_13: 6.198, file_cluster_2: 6.824
- **Magnitude:** 460.49 | **LOC:** 516 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (44.7%), Connectivity (formerly Api Exposure) (3.5%), Complexity Load (formerly Cognitive Load) (3.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 42`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 4.323
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `demo.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.141)
- **Top Global Matches:** file_cluster_13: 5.141, file_cluster_2: 5.835, file_cluster_17: 6.496
- **Magnitude:** 448.12 | **LOC:** 701 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 4.323; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (38.5%), Connectivity (formerly Api Exposure) (9.6%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 180`, Calls & Signatures With Arguments `args: 91`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* File & Network I/O `io: 100`, Public / Exported Surface `api: 22`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 4.323
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` highlight.js, monokai.css, markdown.js, notes.js, search.js, zoom.js, reset.css, reveal.css...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `js/controllers/slidecontent.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.279)
- **Top Global Matches:** file_cluster_4: 7.279, file_cluster_10: 11.318, file_cluster_15: 11.636
- **Magnitude:** 403.82 | **LOC:** 747 | **CtrlFlow:** 24.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 4.533; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.2%)
- **Documentation Coverage:** 22.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load` **(Many-Argument Workhorses)** (Impact: 56.0)
    * *Intent:* /** * Called when the given slide is within the configured view * distance. Shows the slide element ...
  * `startEmbeddedContent` **(Compute Cores)** (Impact: 32.5)
    * *Intent:* /** * Start playback of any embedded content inside of * the given element. * */
  * `stopEmbeddedContent` **(Compute Cores)** (Impact: 26.9)
    * *Intent:* /** * Stop playback of any embedded content inside of * the targeted slide. * */
  * `startEmbeddedIframe` **(Compute Cores)** (Impact: 20.4)
    * *Intent:* /** * "Starts" the content of an embedded iframe using the * postMessage API. * */
  * `playMediaElement` **(Defensive Guards)** (Impact: 17.6)
    * *Intent:* /** * Plays the given HTMLMediaElement and handles any playback * errors, such as the browser not al...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 32 instances
* *Async & Concurrency (weighted view):* 39
* *State Mutation (weighted view):* 118
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 54`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 16`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00818
  * `Imports (Out-Degree: 2):` device, util, fitty
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `js/controllers/autoanimate.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.247)
- **Top Global Matches:** file_cluster_8: 7.247, file_cluster_6: 12.012, file_cluster_4: 20.292
- **Magnitude:** 402.22 | **LOC:** 627 | **CtrlFlow:** 24.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 4.533; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.8%), Complexity Load (formerly Cognitive Load) (54.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `autoAnimateElements` **(Many-Argument Workhorses)** (Impact: 57.6)
    * *Intent:* /** * Creates a FLIP animation where the `to` element starts out * in the `from` element position an...
  * `getAutoAnimatableProperties` **(Many-Argument Workhorses)** (Impact: 39.6)
    * *Intent:* /** * Returns an object containing all of the properties * that can be auto-animated for the given e...
  * `run` **(Many-Argument Workhorses)** (Impact: 36.1)
    * *Intent:* /** * Runs an auto-animation between the given slides. * */
  * `findAutoAnimateMatches` **(Many-Argument Workhorses)** (Impact: 29.0)
    * *Intent:* /** * Finds matching elements between two slides. * * a stringified ID based on its contents */...
  * `getAutoAnimateOptions` **(Compute Cores)** (Impact: 12.0)
    * *Intent:* /** * Returns the auto-animate options for the given element. * * from, either a slide or an animati...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 53 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 180
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 74`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00818
  * `Imports (Out-Degree: 1):` util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `examples/auto-animate.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 4.816)
- **Top Global Matches:** file_cluster_13: 4.816, file_cluster_2: 5.375, file_cluster_17: 5.987
- **Magnitude:** 354.22 | **LOC:** 443 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 4.323; role: Isolated/Orphan
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (12.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 3`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 41`, Public / Exported Surface `api: 45`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 4.323
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` highlight.js, monokai.css, reveal.css, reveal.js, black.css
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `plugin/notes/speaker-view.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.093)
- **Top Global Matches:** file_cluster_12: 7.093, file_cluster_15: 8.064, file_cluster_10: 8.126
- **Magnitude:** 309.56 | **LOC:** 911 | **CtrlFlow:** 9.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.2%), Complexity Load (formerly Cognitive Load) (40.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setupTimer` **(I/O & Config Routines)** (Impact: 21.1)
    * *Intent:* /** * Create the timer and clock and start updating them * at an interval. */
  * `getTimings` **(Callbacks & Closures)** (Impact: 18.1)
  * `_displayTime` **(Many-Argument Workhorses)** (Impact: 16.8)
  * `handleStateMessage` **(I/O & Config Routines)** (Impact: 8.6)
    * *Intent:* /** * Called when the main window sends an updated state. */
  * `_updatePacing` **(Callbacks & Closures)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 34 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 7
* *Async & Concurrency (weighted view):* 32
* *State Mutation (weighted view):* 129
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 89`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 61`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 4.323
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `js/controllers/backgrounds.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.488)
- **Top Global Matches:** file_cluster_6: 7.488, file_cluster_8: 12.622, file_cluster_4: 13.686
- **Magnitude:** 300.2 | **LOC:** 471 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 4.533; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.8%), Complexity Load (formerly Cognitive Load) (56.4%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(Compute Cores)** (Impact: 52.1)
    * *Intent:* /** * Updates the background elements to reflect the current * slide. * * all vertical slides (not j...
  * `sync` **(I/O & Config Routines)** (Impact: 34.0)
    * *Intent:* /** * Renders all of the visual properties of a slide background * based on the various background a...
  * `getContrastClass` **(Compute Cores)** (Impact: 15.9)
    * *Intent:* /** * Returns a class name that can be applied to a slide to indicate * if it has a light or dark ba...
  * `updateParallax` **(I/O & Config Routines)** (Impact: 12.7)
    * *Intent:* /** * Updates the position of the parallax background based * on the current slide index. */
  * `bubbleSlideContrastClassToElement` **(Callbacks & Closures)** (Impact: 5.8)
    * *Intent:* /** * Bubble the 'has-light-background'/'has-dark-background' classes. */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 42 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 148
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 64`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.533
  * `Betweenness (structural):` 7.6e-05 | `Closeness (structural):` 0.00818
  * `Imports (Out-Degree: 2):` color, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `js/controllers/keyboard.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.356)
- **Top Global Matches:** file_cluster_4: 7.356, file_cluster_15: 11.342, file_cluster_6: 11.396
- **Magnitude:** 286.14 | **LOC:** 415 | **CtrlFlow:** 52.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 4.533; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (60.5%), Guard Balance (formerly Safety Score) (58.8%)
- **Documentation Coverage:** 16.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onDocumentKeyDown` **(Compute Cores)** (Impact: 194.7)
    * *Intent:* /** * Handler for the document level 'keydown' event. * */
  * `addKeyBinding` **(State Mutators)** (Impact: 7.8)
    * *Intent:* /** * Add a custom key binding with optional description to * be added to the help screen. */
  * `configure` **(State Mutators)** (Impact: 6.3)
    * *Intent:* /** * Called when the reveal.js config is updated. */
  * `constructor` **(State Mutators)** (Impact: 2.1)
  * `registerKeyboardShortcut` **(State Mutators)** (Impact: 2.0)
    * *Intent:* /** * Registers a new shortcut to include in the help overlay * */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 90`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00818
  * `Imports (Out-Degree: 1):` util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `react/src/components/code.test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.393)
- **Top Global Matches:** file_cluster_5: 7.393, file_cluster_12: 8.575, file_cluster_7: 8.894
- **Magnitude:** 285.73 | **LOC:** 145 | **CtrlFlow:** 4.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 4.323; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (53.2%), Guard Balance (formerly Safety Score) (46.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.5%), Complexity Load (formerly Cognitive Load) (4.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 3`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.323
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` reveal-context, code, react, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `react/src/utils/markdown.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.949)
- **Top Global Matches:** file_cluster_6: 6.949, file_cluster_4: 9.16, file_cluster_9: 16.174
- **Magnitude:** 280.46 | **LOC:** 339 | **CtrlFlow:** 24.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 6.263; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (60.6%), Connectivity (formerly Api Exposure) (58.0%), Complexity Load (formerly Cognitive Load) (56.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addAttributes` **(Many-Argument Workhorses)** (Impact: 47.1)
  * `createMarkedInstance` **(Defensive Guards)** (Impact: 27.8)
  * `buildMarkdownNodes` **(Many-Argument Workhorses)** (Impact: 27.8)
  * `addAttributeInElement` **(Many-Argument Workhorses)** (Impact: 17.4)
  * `code` **(Defensive Guards)** (Impact: 13.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 74
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.263
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.018788
  * `Imports (Out-Degree: 1):` types, marked, marked-smartypants, react
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `plugin/search/plugin.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.529)
- **Top Global Matches:** file_cluster_6: 9.529, file_cluster_8: 10.73, file_cluster_4: 16.595
- **Magnitude:** 268.3 | **LOC:** 245 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 7.998; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.4%), Guard Balance (formerly Safety Score) (73.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Plugin` **(I/O & Config Routines)** (Impact: 54.8)
    * *Intent:* /*! * Handles finding a text string anywhere in the slides and showing the next occurrence to the us...
  * `Hilitor` **(Compute Cores)** (Impact: 44.4)
    * *Intent:* // Original JavaScript code by Chirp Internet: www.chirp.com.au // Please acknowledge use of this co...
  * `hiliteWords` **(Compute Cores)** (Impact: 26.4)
    * *Intent:* // recursively apply word highlighting
  * `doSearch` **(I/O & Config Routines)** (Impact: 10.4)
  * `render` **(I/O & Config Routines)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 92
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 13`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 50`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006135
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `react/src/components/markdown.test.tsx` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.12)
- **Top Global Matches:** file_cluster_0: 8.12, file_cluster_10: 8.383, file_cluster_5: 8.431
- **Magnitude:** 261.56 | **LOC:** 223 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 4.323; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (39.3%), Concurrency Surface (formerly Concurrency) (26.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.5%), Complexity Load (formerly Cognitive Load) (2.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* Async & Concurrency `concurrency: 2`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 45`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.323
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` reveal-context, markdown, react, vitest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `plugin/highlight/plugin.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.458)
- **Top Global Matches:** file_cluster_15: 8.458, file_cluster_9: 8.459, file_cluster_10: 8.577
- **Magnitude:** 230.48 | **LOC:** 440 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 7.998; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.0%), Complexity Load (formerly Cognitive Load) (58.5%)
- **Documentation Coverage:** 31.5789% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `scrollHighlightedLineIntoView` **(Many-Argument Workhorses)** (Impact: 18.9)
    * *Intent:* /** * Animates scrolling to the first highlighted line * in the given code block. */
  * `init` **(Compute Cores)** (Impact: 18.5)
    * *Intent:* /** * Highlights code blocks within the given deck. * * Note that this can be called multiple times ...
  * `highlightBlock` **(Compute Cores)** (Impact: 17.6)
    * *Intent:* /** * Highlights a code block. If the <code> node has the * 'data-line-numbers' attribute we also ge...
  * `betterTrim` **(Callbacks & Closures)** (Impact: 16.3)
    * *Intent:* // Function to perform a better "data-trim" on code snippets // Will slice an indentation amount on ...
  * `highlightLines` **(Compute Cores)** (Impact: 13.7)
    * *Intent:* /** * Visually emphasize specific lines within a code block. * This only works on blocks with line n...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 29 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 13`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 33`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006135
  * `Imports (Out-Degree: 0):` highlight.js
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `js/controllers/overlay.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.598)
- **Top Global Matches:** file_cluster_4: 7.598, file_cluster_15: 10.769, file_cluster_10: 10.959
- **Magnitude:** 216.68 | **LOC:** 391 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 4.533; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.1%), Complexity Load (formerly Cognitive Load) (52.4%)
- **Documentation Coverage:** 60.8696% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onSlidesClicked` **(Compute Cores)** (Impact: 29.2)
  * `previewMedia` **(Many-Argument Workhorses)** (Impact: 28.4)
    * *Intent:* /** * Opens a lightbox window that provides a larger view of the * given image/video. * */
  * `setState` **(Compute Cores)** (Impact: 12.4)
  * `toggleHelp` **(Compute Cores)** (Impact: 9.2)
    * *Intent:* /** * Open or close help overlay window. * * toggle logic and forcibly sets the desired state. True ...
  * `showHelp` **(I/O & Config Routines)** (Impact: 8.3)
    * *Intent:* /** * Opens an overlay window with help material. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 51`
* *Architecture:* Public / Exported Surface `api: 8`
* *Defense:* Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00818
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `plugin/zoom/plugin.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.739)
- **Top Global Matches:** file_cluster_10: 8.739, file_cluster_15: 9.117, file_cluster_9: 9.2
- **Magnitude:** 195.54 | **LOC:** 265 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 7.998; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (96.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.5%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `magnify` **(Many-Argument Workhorses)** (Impact: 23.7)
    * *Intent:* /** * Applies the CSS required to zoom in, prefers the use of CSS3 * transforms but falls back on zo...
  * `to` **(Compute Cores)** (Impact: 16.4)
    * *Intent:* /** * Zooms in on either a rectangle or HTML element. * * - element: HTML element to zoom in on * OR...
  * `init` **(Compute Cores)** (Impact: 9.5)
  * `pan` **(I/O & Config Routines)** (Impact: 8.2)
    * *Intent:* /** * Pan the document when the mouse cursor approaches the edges * of the window. */
  * `getScrollOffset` **(Interface Declarations)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 35 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 110
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 40`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 2`
* *Defense:* Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006135
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `js/controllers/printview.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.403)
- **Top Global Matches:** file_cluster_8: 9.403, file_cluster_6: 18.333, file_cluster_3: 21.185
- **Magnitude:** 195.06 | **LOC:** 239 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 4.533; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.6%), Complexity Load (formerly Cognitive Load) (77.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `activate` **(I/O & Config Routines)** (Impact: 31.5)
    * *Intent:* /** * Configures the presentation for printing to a static * PDF. */
  * `constructor` **(State Mutators)** (Impact: 1.7)
  * `isActive` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* /** * Checks if the print mode is/should be activated. */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 29 instances
* *Async & Concurrency (weighted view):* 58
* *State Mutation (weighted view):* 96
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 38`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00818
  * `Imports (Out-Degree: 2):` constants, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `plugin/notes/plugin.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.147)
- **Top Global Matches:** file_cluster_4: 8.147, file_cluster_6: 10.691, file_cluster_12: 12.748
- **Magnitude:** 183.84 | **LOC:** 272 | **CtrlFlow:** 21.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 7.998; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.6%)
- **Documentation Coverage:** 23.0769% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Plugin` **(I/O & Config Routines)** (Impact: 45.7)
    * *Intent:* /** * Handles opening of and synchronization with the reveal.js * notes window. * * Handshake proces...
  * `post` **(Compute Cores)** (Impact: 15.4)
    * *Intent:* /** * Posts the current slide data to the notes window. */
  * `init` **(Defensive Guards)** (Impact: 14.7)
  * `onPostMessage` **(Defensive Guards)** (Impact: 13.7)
  * `reconnectSpeakerWindow` **(State Mutators)** (Impact: 6.3)
    * *Intent:* /** * Reconnect with an existing speaker view window. */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.998
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006135
  * `Imports (Out-Degree: 0):` speaker-view.html?raw, marked
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/test-mathjax4.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.873)
- **Top Global Matches:** file_cluster_10: 4.873, file_cluster_13: 6.582, file_cluster_2: 6.759
- **Magnitude:** 183.72 | **LOC:** 199 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 4.323; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (16.0%), Connectivity (formerly Api Exposure) (4.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Async & Concurrency (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 4`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 25`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Test Assertions `test: 23`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 4.323
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` math.js, reveal.css, reveal.js, qunit.css, qunit.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `js/controllers/plugins.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.84)
- **Top Global Matches:** file_cluster_10: 7.84, file_cluster_15: 8.007, file_cluster_11: 9.118
- **Magnitude:** 179.06 | **LOC:** 254 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 4.533; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.9%)
- **Documentation Coverage:** 35.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load` **(Compute Cores)** (Impact: 27.0)
    * *Intent:* /** * Loads reveal.js dependencies, registers and * initializes plugins. * * Plugins are direct refe...
  * `registerPlugin` **(Compute Cores)** (Impact: 17.2)
    * *Intent:* /** * Registers a new plugin with this reveal.js instance. * * reveal.js waits for all registered pl...
  * `initPlugins` **(I/O & Config Routines)** (Impact: 12.8)
    * *Intent:* /** * Initializes our plugins and waits for them to be ready * before proceeding. */
  * `initNextPlugin` **(I/O & Config Routines)** (Impact: 7.0)
    * *Intent:* // Initialize plugins serially
  * `scriptLoadedCallback` **(Callbacks & Closures)** (Impact: 6.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 34
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 20`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.533
  * `Betweenness (structural):` 7.6e-05 | `Closeness (structural):` 0.00818
  * `Imports (Out-Degree: 1):` loader
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `js/controllers/location.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.169)
- **Top Global Matches:** file_cluster_4: 7.169, file_cluster_6: 9.809, file_cluster_12: 12.938
- **Magnitude:** 171.44 | **LOC:** 249 | **CtrlFlow:** 36.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 4.533; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (98.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.1%)
- **Documentation Coverage:** 57.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getIndicesFromHash` **(Many-Argument Workhorses)** (Impact: 27.1)
    * *Intent:* /** * Returns the slide indices for the given hash link. * * find the indices for * */
  * `getHash` **(Compute Cores)** (Impact: 24.4)
    * *Intent:* /** * Return a hash URL that will resolve to the given slide location. * */
  * `writeURL` **(Compute Cores)** (Impact: 15.0)
    * *Intent:* /** * Updates the page URL (hash) to reflect the current * state. * * writing the hash */
  * `readURL` **(I/O & Config Routines)** (Impact: 8.8)
    * *Intent:* /** * Reads the current URL (hash) and navigates accordingly. */
  * `debouncedReplaceState` **(Callbacks & Closures)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 20 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 65
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 25`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00818
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `js/controllers/controls.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.578)
- **Top Global Matches:** file_cluster_4: 9.578, file_cluster_10: 10.065, file_cluster_15: 11.623
- **Magnitude:** 167.8 | **LOC:** 290 | **CtrlFlow:** 26.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 4.533; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.6%), Guard Balance (formerly Safety Score) (70.3%)
- **Documentation Coverage:** 46.1538% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(Callbacks & Closures)** (Impact: 39.1)
    * *Intent:* /** * Updates the state of all control/navigation arrows. */
  * `configure` **(State Mutators)** (Impact: 9.3)
    * *Intent:* /** * Called when the reveal.js config is updated. */
  * `onNavigateLeftClicked` **(State Mutators)** (Impact: 4.9)
    * *Intent:* /** * Event handlers for navigation control buttons. */
  * `onNavigateRightClicked` **(State Mutators)** (Impact: 4.9)
  * `render` **(I/O & Config Routines)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 77
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 39`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00818
  * `Imports (Out-Degree: 2):` device, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `js/utils/util.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.32)
- **Top Global Matches:** file_cluster_5: 8.32, file_cluster_12: 8.702, file_cluster_7: 9.212
- **Magnitude:** 164.66 | **LOC:** 302 | **CtrlFlow:** 27.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); blast radius 33.43; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (73.4%), Guard Balance (formerly Safety Score) (72.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deserialize` **(Compute Cores)** (Impact: 13.2)
    * *Intent:* /** * Utility for deserializing a value. * * @param {*} value * @return {*} */
  * `enterFullscreen` **(Compute Cores)** (Impact: 12.1)
    * *Intent:* /** * Handling the fullscreen functionality via the fullscreen API * * @see http://fullscreen.spec.w...
  * `getRemainingHeight` **(Compute Cores)** (Impact: 11.9)
    * *Intent:* /** * Returns the remaining height within the parent of the * target element. * * remaining height =...
  * `closest` **(Compute Cores)** (Impact: 9.6)
    * *Intent:* /** * Find the closest parent that matches the given * selector. * * @param {HTMLElement} target The...
  * `createSingletonNode` **(Many-Argument Workhorses)** (Impact: 8.0)
    * *Intent:* /** * Creates an HTML element and returns a reference to it. * If the element already exists the exi...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 33.43
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.074058
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `react/src/components/deck.test.tsx` (TYPESCRIPT) | Magnitude: 123.14 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 392), Structural Keywords (return/def/void/export) (structural_boundaries: 112), Async & Concurrency (concurrency: 89), UI Components (ui_framework: 87)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `test/test-dependencies.html` (HTML) | Magnitude: 39.08 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8)
- `test/test-multiple-instances.html` (HTML) | Magnitude: 59.01 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `plugin/highlight/plugin.js` (JAVASCRIPT) | Magnitude: 230.48 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 222), Structural Keywords (return/def/void/export) (structural_boundaries: 57), Branches & Conditionals (branch: 45), Variable Declarations (core_var_decl: 40)
- `vite.config.ts` (TYPESCRIPT) | Magnitude: 11.5 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 4), Branches & Conditionals (branch: 3)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `js/reveal.js` -> **Hakim El Hattab** (100.0% isolated ownership) | Magnitude: 1392.3
- `plugin/markdown/plugin.js` -> **Hakim El Hattab** (100.0% isolated ownership) | Magnitude: 470.7
- `demo.html` -> **Hakim El Hattab** (100.0% isolated ownership) | Magnitude: 448.12
- `react/src/components/code.test.tsx` -> **Hakim El Hattab** (100.0% isolated ownership) | Magnitude: 285.73
- `react/src/utils/markdown.ts` -> **Hakim El Hattab** (100.0% isolated ownership) | Magnitude: 280.46

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `js/reveal.js` -> **Severity: 0.098** (Bridge: 0.001 * Flux: 99.9987%)
- `react/src/components/slide.tsx` -> **Severity: 0.032** (Bridge: 0.0003 * Flux: 100.0%)
- `js/controllers/backgrounds.js` -> **Severity: 0.008** (Bridge: 0.0001 * Flux: 100.0%)
- `js/controllers/plugins.js` -> **Severity: 0.008** (Bridge: 0.0001 * Flux: 99.9994%)
- `react/src/components/markdown.tsx` -> **Severity: 0.007** (Bridge: 0.0005 * Flux: 14.7321%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `js/utils/util.ts` -> **Severity: 5.387** (Embedded: 0.0741 * Error Risk: 72.7425%)
- `react/src/components/slide.tsx` -> **Severity: 1.658** (Embedded: 0.0301 * Error Risk: 55.154%)
- `react/src/utils/slide-attributes.ts` -> **Severity: 1.621** (Embedded: 0.0292 * Error Risk: 55.4725%)
- `react/src/components/markdown.tsx` -> **Severity: 1.142** (Embedded: 0.0245 * Error Risk: 46.5362%)
- `react/src/utils/markdown.ts` -> **Severity: 1.138** (Embedded: 0.0188 * Error Risk: 60.5761%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `plugin/vite-plugin-dts.ts` -> **Severity: 1534.8** (Blast Radius: 15.348 * Doc Risk: 100.0%)
- `react/demo/src/demo-app.tsx` -> **Severity: 1112.1** (Blast Radius: 11.121 * Doc Risk: 100.0%)
- `react/src/components/slide.tsx` -> **Severity: 1096.8** (Blast Radius: 10.968 * Doc Risk: 100.0%)
- `react/src/components/fragment.tsx` -> **Severity: 1004.9** (Blast Radius: 10.049 * Doc Risk: 100.0%)
- `vite.config.ts` -> **Severity: 1004.25** (Blast Radius: 15.348 * Doc Risk: 65.432%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2672 call pairs -- scoped 21.9%, unique 0.0%, ambiguous 4.2%, external 73.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 1765 | 28.0% | 0.0% | 5.3% | 66.7% |
| typescript | 461 | 13.0% | 0.0% | 3.9% | 83.1% |
| html | 446 | 7.2% | 0.0% | 0.4% | 92.4% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 65 source files by call graph, 0 headers by include count, 99 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `js/utils/util.ts` | 12 | 50 | 45 |
| `js/controllers/focus.js` | 6 | 8 | 4 |
| `plugin/vite-plugin-dts.ts` | 6 | 0 | 0 |
| `js/controllers/fragments.js` | 5 (+2 possible) | 7 | 16 |
| `js/controllers/keyboard.js` | 4 | 3 | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| reveal.js | 12 | 23 | 0 |
| vite | 11 | 11 | 0 |
| vitest | 7 | 7 | 0 |
| @testing-library/react | 6 | 6 | 0 |
| marked | 4 | 4 | 0 |
| @vitejs/plugin-react | 3 | 3 | 0 |
| glob | 2 | 2 | 0 |
| highlight.js | 2 | 2 | 0 |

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
