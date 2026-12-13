# ARCHITECTURAL_BRIEF: jquery
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/jquery/jquery.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 307 analyzed artifact(s), 34811 LOC.
- **Load-bearing artifact:** `src/core.js` -- 62 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/selector.js` -- pulls in 26 dependencies, the widest assembly point in the scan.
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
| Total Artifacts | 351 |
| Analyzed Artifacts (Scanned) | 307 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 44 |
| Total LOC | 34811 |
| Volatility Index | 0.02 |
| % Scanned of codebase = | 87.5% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5501 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2727 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.5467 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 16 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 214 | 31605 | 69.7% |
| HTML | 61 | 2206 | 19.9% |
| YAML | 11 | 597 | 3.6% |
| MARKDOWN | 7 | 0 | 2.3% |
| PLAINTEXT | 7 | 1 | 2.3% |
| XML | 3 | 0 | 1.0% |
| PHP | 2 | 274 | 0.7% |
| CSS | 2 | 128 | 0.7% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 306 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 57%, Large Core Modules (3) 10%, Compute Cores Files 7%, Declarative / Non-Code 7%, State Mutators Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 293 | 95.4% |
| Unknown | 1 | 0.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 13 | 4.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 44*

**Composition by Extension & Reason:**
- `.js`: 19x Excluded (ignored directory: build), 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: dist)
- `no_extension`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.json`: 1x Excluded (ignored directory: dist), 1x Excluded (Massive Static Asset Blob: 11486 LOC), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 2x Excluded (ignored directory: build)
- `.sh`: 2x Excluded (ignored directory: build)
- `.cjs`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.jpg`: 1x Excluded (Explicitly Denied Extension: '.jpg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.1 | 16.3 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 88.6 | 31.3 | 44.8 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.9 | 3.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 8.1 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 85.7 | 12.5 | 9.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 9.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 21.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 72.9 | 0.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.2 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 90.1 | 4.1 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 47.1 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 12 | 4 | 0 | `test/unit/css.js` |
| cleanup | 35 | 16 | 0 | `test/unit/selector.js` |
| guards | 358 | 54 | 2 | `test/data/qunit-fixture.html` |
| danger | 124 | 55 | 1 | `src/selector.js` |
| concurrency | 424 | 58 | 2 | `test/unit/deferred.js` |
| connectivity | 712 | 202 | 3 | `test/data/qunit-fixture.html` |
| io | 242 | 66 | 2 | `test/data/qunit-fixture.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 1 | 1 | 0 | `test/data/event/onbeforeunload.html` |
| time | 20 | 11 | 0 | `test/unit/core.js` |
| serialization | 20 | 9 | 0 | `test/middleware-mockserver.cjs` |
| regex | 1098 | 89 | 4 | `test/unit/manipulation.js` |
| events | 349 | 37 | 1 | `test/unit/event.js` |
| tests | 6809 | 35 | 1 | `test/unit/selector.js` |
| docs | 102 | 69 | 1 | `src/selector.js` |
| debt | 235 | 32 | 1 | `test/unit/ajax.js` |
| mutation | 8734 | 254 | 58 | `test/unit/manipulation.js` |
| dead_code | 69 | 31 | 0 | `test/middleware-mockserver.cjs` |
| credential | 5 | 3 | 0 | `.github/workflows/browser-tests.yml` |
| threat | 10 | 2 | 0 | `test/unit/selector.js` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 256 | 34 | 1 | `test/unit/manipulation.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `test/data/qunit-fixture.html` (Hits: 47)
- `test/data/mock.php` (Hits: 13)
- `test/index.html` (Hits: 12)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **core.js** (`src/core.js`) — 62 inbound connections
2. **iframeTest.js** (`test/data/iframeTest.js`) — 42 inbound connections
3. **document.js** (`src/var/document.js`) — 13 inbound connections
4. **init.js** (`src/core/init.js`) — 11 inbound connections
5. **whitespace.js** (`src/var/whitespace.js`) — 11 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **selector.js** (`src/selector.js`) — 26 outbound dependencies
2. **css.js** (`src/css.js`) — 18 outbound dependencies
3. **effects.js** (`src/effects.js`) — 17 outbound dependencies
4. **manipulation.js** (`src/manipulation.js`) — 17 outbound dependencies
5. **selector-native.js** (`src/selector-native.js`) — 15 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `ajax` **(Many-Argument Workhorses)** (@ `src/ajax.js`) -> Impact: **201.6** | LOC: 464
  * *Intent:* // Main method
- `trigger` **(Many-Argument Workhorses)** (@ `src/event/trigger.js`) -> Impact: **127.9** | LOC: 144
- `CHILD` **(Many-Argument Workhorses)** (@ `src/selector.js`) -> Impact: **125.6** | LOC: 111
- `defaultPrefilter` **(Many-Argument Workhorses)** (@ `src/effects.js`) -> Impact: **104.3** | LOC: 167
- `find` **(Many-Argument Workhorses)** (@ `src/selector.js`) -> Impact: **98.0** | LOC: 126
- `setMatcher` **(Many-Argument Workhorses)** (@ `src/selector.js`) -> Impact: **94.9** | LOC: 98
- `superMatcher` **(Many-Argument Workhorses)** (@ `src/selector.js`) -> Impact: **91.4** | LOC: 113
- `remove` **(Many-Argument Workhorses)** (@ `src/event.js`) -> Impact: **86.9** | LOC: 72
  * *Intent:* // Detach an event or set of events from an element
- `done` **(Many-Argument Workhorses)** (@ `src/ajax.js`) -> Impact: **80.2** | LOC: 129
  * *Intent:* // Callback for when everything is done
- `add` **(Many-Argument Workhorses)** (@ `src/event.js`) -> Impact: **74.1** | LOC: 110

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src` | 23 | 6247.22 | 62.69% | 17.85% |
| `test/unit` | 24 | 6151.48 | 18.49% | 0.0% |
| `__monolith__` | 11 | 5070.86 | 0.45% | 0.79% |
| `test/data` | 38 | 1342.73 | 2.94% | 0.0% |
| `test` | 6 | 439.6 | 6.35% | 0.0% |
| `src/attributes` | 4 | 434.02 | 71.56% | 0.0% |
| `src/core` | 15 | 409.66 | 34.3% | 0.0% |
| `test/data/offset` | 8 | 383.98 | 0.27% | 0.0% |
| `src/css` | 8 | 335.26 | 38.15% | 4.72% |
| `src/manipulation` | 6 | 319.94 | 38.61% | 13.63% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/ajax/script.js` -> **99.8783%** Exposure
- `.github/workflows/browser-tests.yml` -> **99.8388%** Exposure
- `src/data.js` -> **96.5285%** Exposure
- `.github/workflows/browser-tests-beta.yml` -> **81.9164%** Exposure
- `src/deprecated.js` -> **81.7574%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/ajax.js` -> **100.0%** Exposure
- `src/ajax/jsonp.js` -> **100.0%** Exposure
- `src/ajax/load.js` -> **100.0%** Exposure
- `src/attributes/classes.js` -> **100.0%** Exposure
- `src/attributes/val.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test/unit/ajax.js` -> **0** Orphaned Functions | **79** Duplicates
- `test/middleware-mockserver.cjs` -> **23** Orphaned Functions | **0** Duplicates
- `test/unit/core.js` -> **0** Orphaned Functions | **10** Duplicates
- `test/unit/effects.js` -> **0** Orphaned Functions | **8** Duplicates
- `test/unit/animation.js` -> **2** Orphaned Functions | **2** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `116` packages imported that bypass the dependency whitelist.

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/selector.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.449)
- **Top Global Matches:** file_cluster_6: 6.449, file_cluster_8: 12.64, file_cluster_4: 12.879
- **Magnitude:** 1346.7 | **LOC:** 1377 | **CtrlFlow:** 36.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **26**; blast radius 5.818; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.3%), Guard Balance (formerly Safety Score) (74.0%)
- **Documentation Coverage:** 88.0597% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CHILD` **(Many-Argument Workhorses)** (Impact: 125.6)
  * `find` **(Many-Argument Workhorses)** (Impact: 98.0)
  * `setMatcher` **(Many-Argument Workhorses)** (Impact: 94.9)
  * `superMatcher` **(Many-Argument Workhorses)** (Impact: 91.4)
  * `matcherFromGroupMatchers` **(Many-Argument Workhorses)** (Impact: 68.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 150 instances
* *State Mutation (weighted view):* 477
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 184`, Structural Keywords (return/def/void/export) `structural_boundaries: 172`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 41`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 177`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.818
  * `Betweenness (structural):` 0.009147 | `Closeness (structural):` 0.0387
  * `Imports (Out-Degree: 26):` attr.js, core.js, nodeName.js, createCache.js, escapeSelector.js, filterMatchExpr.js, preFilter.js, rbuggyQSA.js...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `test/unit/ajax.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.557)
- **Top Global Matches:** file_cluster_10: 8.557, file_cluster_15: 10.09, file_cluster_11: 10.329
- **Magnitude:** 939.78 | **LOC:** 4142 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 75.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (80.9%), Concurrency Surface (formerly Concurrency) (60.3%), Guard Balance (formerly Safety Score) (44.3%), Connectivity (formerly Api Exposure) (23.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `request` **(Callbacks & Closures)** (Impact: 6.5)
  * `error` **(Callbacks & Closures)** (Impact: 6.2)
  * `success` **(Many-Argument Workhorses)** (Impact: 5.0)
  * `request` **(Callbacks & Closures)** (Impact: 4.5)
  * `request` **(Callbacks & Closures)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 22 instances
* *Async & Concurrency (weighted view):* 116
* *State Mutation (weighted view):* 176
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 336`, Calls & Signatures With Arguments `args: 625`, Function Declarations `func_start: 331`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 132`, Duplicated Logic `duplicate_logic: 79`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 56`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 601`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/ajax.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.895)
- **Top Global Matches:** file_cluster_6: 6.895, file_cluster_8: 10.993, file_cluster_4: 14.195
- **Magnitude:** 865.7 | **LOC:** 889 | **CtrlFlow:** 33.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **11**; blast radius 6.879; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ajax` **(Many-Argument Workhorses)** (Impact: 201.6)
    * *Intent:* // Main method
  * `done` **(Many-Argument Workhorses)** (Impact: 80.2)
    * *Intent:* // Callback for when everything is done
  * `ajaxConvert` **(Many-Argument Workhorses)** (Impact: 65.1)
    * *Intent:* /* Chain conversions given the request and the original response * Also sets the responseXXX fields ...
  * `ajaxHandleResponses` **(Many-Argument Workhorses)** (Impact: 36.7)
    * *Intent:* /* Handles responses to an ajax request: * - finds the right dataType (mediates between content-type...
  * `inspectPrefiltersOrTransports` **(Many-Argument Workhorses)** (Impact: 21.4)
    * *Intent:* // Base inspection function for prefilters and transports
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 108 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 337
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 111`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 19`
* *Risk/State:* State Mutation `state_mutation: 121`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.879
  * `Betweenness (structural):` 0.00377 | `Closeness (structural):` 0.023239
  * `Imports (Out-Degree: 11):` location.js, nonce.js, rquery.js, core.js, init.js, parseXML.js, deferred.js, trigger.js...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `src/event.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.666)
- **Top Global Matches:** file_cluster_4: 7.666, file_cluster_6: 8.242, file_cluster_15: 14.291
- **Magnitude:** 807.04 | **LOC:** 881 | **CtrlFlow:** 30.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 3.674; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `remove` **(Many-Argument Workhorses)** (Impact: 86.9)
    * *Intent:* // Detach an event or set of events from an element
  * `add` **(Many-Argument Workhorses)** (Impact: 74.1)
  * `on` **(Many-Argument Workhorses)** (Impact: 45.3)
  * `leverageNative` **(Many-Argument Workhorses)** (Impact: 30.9)
    * *Intent:* // Ensure the presence of an event listener that handles manually-triggered // synthetic events by i...
  * `dispatch` **(Compute Cores)** (Impact: 30.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 113 instances
* *State Mutation (weighted view):* 350
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 32`
* *Risk/State:* State Mutation `state_mutation: 124`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 11`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.674
  * `Betweenness (structural):` 0.002705 | `Closeness (structural):` 0.023903
  * `Imports (Out-Degree: 11):` core.js, init.js, nodeName.js, acceptData.js, dataPriv.js, selector.js, documentElement.js, isIE.js...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/effects.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.822)
- **Top Global Matches:** file_cluster_6: 6.822, file_cluster_4: 8.988, file_cluster_15: 16.393
- **Magnitude:** 758.54 | **LOC:** 688 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **17**; blast radius 2.944; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `defaultPrefilter` **(Many-Argument Workhorses)** (Impact: 104.3)
  * `Animation` **(Many-Argument Workhorses)** (Impact: 44.0)
  * `stop` **(Many-Argument Workhorses)** (Impact: 40.6)
  * `speed` **(Many-Argument Workhorses)** (Impact: 40.1)
  * `finish` **(Compute Cores)** (Impact: 19.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 118 instances
* *Async & Concurrency (weighted view):* 9
* *State Mutation (weighted view):* 363
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 100`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 127`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.944
  * `Betweenness (structural):` 0.001357 | `Closeness (structural):` 0.006536
  * `Imports (Out-Degree: 17):` core.js, init.js, css.js, adjustCSS.js, cssCamelCase.js, showHide.js, cssExpand.js, isHiddenWithinTree.js...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `test/unit/deferred.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.657)
- **Top Global Matches:** file_cluster_10: 6.657, file_cluster_11: 8.979, file_cluster_15: 9.569
- **Magnitude:** 718.78 | **LOC:** 1146 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Guard Balance (formerly Safety Score) (47.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onFulfilled` **(Callbacks & Closures)** (Impact: 4.9)
  * `onFulfilled` **(Callbacks & Closures)** (Impact: 4.9)
  * `onRejected` **(Callbacks & Closures)** (Impact: 4.8)
  * `onRejected` **(Callbacks & Closures)** (Impact: 4.8)
  * `createDeferred` **(Parameter Forwarders)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 79 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 489
* *State Mutation (weighted view):* 169
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 192`, Function Declarations `func_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 155`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Async & Concurrency `concurrency: 94`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 208`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/unit/event.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.859)
- **Top Global Matches:** file_cluster_10: 6.859, file_cluster_15: 8.746, file_cluster_11: 8.993
- **Magnitude:** 695.68 | **LOC:** 3636 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (61.4%), Guard Balance (formerly Safety Score) (44.9%), Connectivity (formerly Api Exposure) (31.4%), Complexity Load (formerly Cognitive Load) (21.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handler` **(Compute Cores)** (Impact: 6.0)
  * `handler` **(State Mutators)** (Impact: 6.0)
  * `handlerWithData` **(State Mutators)** (Impact: 6.0)
  * `addEventListener` **(Parameter Forwarders)** (Impact: 5.8)
    * *Intent:* // Support: Firefox 124+ // In Firefox, alert displayed just before blurring an element // dispatche...
  * `patchAddEventListener` **(Callbacks & Closures)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 39 instances
* *Async & Concurrency (weighted view):* 83
* *State Mutation (weighted view):* 421
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 148`, Calls & Signatures With Arguments `args: 412`, Function Declarations `func_start: 70`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 343`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Test Assertions `test: 663`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/unit/manipulation.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.714)
- **Top Global Matches:** file_cluster_10: 7.714, file_cluster_15: 8.492, file_cluster_11: 9.318
- **Magnitude:** 680.6 | **LOC:** 3227 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (73.6%), Guard Balance (formerly Safety Score) (44.5%), Complexity Load (formerly Cognitive Load) (23.0%), Connectivity (formerly Api Exposure) (11.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setup` **(Compute Cores)** (Impact: 19.9)
  * `testAppend` **(Many-Argument Workhorses)** (Impact: 17.1)
  * `testAppendForObject` **(Many-Argument Workhorses)** (Impact: 11.7)
  * `verify` **(Compute Cores)** (Impact: 10.1)
  * `testHtml` **(Many-Argument Workhorses)** (Impact: 8.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 44 instances
* *Async & Concurrency (weighted view):* 87
* *State Mutation (weighted view):* 420
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 165`, Calls & Signatures With Arguments `args: 271`, Function Declarations `func_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 332`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 669`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/unit/effects.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.541)
- **Top Global Matches:** file_cluster_10: 6.541, file_cluster_15: 7.932, file_cluster_11: 8.476
- **Magnitude:** 549.62 | **LOC:** 2616 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (46.2%), Concurrency Surface (formerly Concurrency) (42.4%), Connectivity (formerly Api Exposure) (21.5%), Complexity Load (formerly Cognitive Load) (17.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `progress` **(Compute Cores)** (Impact: 7.5)
  * `step` **(State Mutators)** (Impact: 7.4)
  * `step` **(State Mutators)** (Impact: 7.3)
  * `progress` **(State Mutators)** (Impact: 6.5)
  * `step` **(Compute Cores)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 45 instances
* *Async & Concurrency (weighted view):* 45
* *State Mutation (weighted view):* 311
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 152`, Calls & Signatures With Arguments `args: 311`, Function Declarations `func_start: 79`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 221`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 10`
* *Defense:* Test Assertions `test: 480`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/css.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.285)
- **Top Global Matches:** file_cluster_6: 8.285, file_cluster_8: 10.224, file_cluster_4: 15.853
- **Magnitude:** 383.76 | **LOC:** 405 | **CtrlFlow:** 35.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **18**; blast radius 3.122; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `style` **(Many-Argument Workhorses)** (Impact: 68.6)
    * *Intent:* // Get and set the style property on a DOM Node
  * `boxModelAdjustment` **(Many-Argument Workhorses)** (Impact: 43.2)
  * `getWidthOrHeight` **(Many-Argument Workhorses)** (Impact: 37.6)
  * `css` **(Many-Argument Workhorses)** (Impact: 31.0)
  * `set` **(Many-Argument Workhorses)** (Impact: 15.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 49 instances
* *State Mutation (weighted view):* 150
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 52`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.122
  * `Betweenness (structural):` 0.001835 | `Closeness (structural):` 0.014706
  * `Imports (Out-Degree: 18):` core.js, access.js, init.js, nodeName.js, ready.js, adjustCSS.js, cssCamelCase.js, curCSS.js...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `test/unit/core.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.315)
- **Top Global Matches:** file_cluster_10: 7.315, file_cluster_15: 8.071, file_cluster_11: 8.305
- **Magnitude:** 379.9 | **LOC:** 1632 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (41.1%), Complexity Load (formerly Cognitive Load) (28.4%), Connectivity (formerly Api Exposure) (27.2%), Concurrency Surface (formerly Concurrency) (25.8%)
- **Documentation Coverage:** 96.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `iframeDone` **(State Mutators)** (Impact: 3.8)
  * `callback` **(Compute Cores)** (Impact: 3.8)
  * `callback` **(Compute Cores)** (Impact: 3.2)
  * `Two` **(State Mutators)** (Impact: 1.9)
  * `callback` **(State Mutators)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 58 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 15
* *State Mutation (weighted view):* 296
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 129`, Function Declarations `func_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 180`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 1`, Test Assertions `test: 475`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/unit/selector.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.671)
- **Top Global Matches:** file_cluster_10: 7.671, file_cluster_15: 7.77, file_cluster_11: 8.651
- **Magnitude:** 378.58 | **LOC:** 2555 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (35.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (34.9%), Concurrency Surface (formerly Concurrency) (21.4%), Connectivity (formerly Api Exposure) (12.5%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assertNoMatch` **(State Mutators)** (Impact: 8.7)
  * `testLang` **(Many-Argument Workhorses)** (Impact: 8.6)
  * `mixCase` **(Compute Cores)** (Impact: 4.7)
  * `getUniqueSortFixtures` **(I/O & Config Routines)** (Impact: 4.0)
  * `get` **(Parameter Forwarders)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 59 instances
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 276
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 103`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 158`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 2`, Test Assertions `test: 881`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/unit/css.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.566)
- **Top Global Matches:** file_cluster_10: 7.566, file_cluster_15: 7.797, file_cluster_11: 7.843
- **Magnitude:** 362.68 | **LOC:** 1914 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (47.1%), Complexity Load (formerly Cognitive Load) (20.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (18.2%), Concurrency Surface (formerly Concurrency) (17.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add` **(Many-Argument Workhorses)** (Impact: 4.8)
  * `getUnits` **(State Mutators)** (Impact: 2.0)
  * `round` **(Parameter Forwarders)** (Impact: 1.9)
  * `hide` **(Interface Declarations)** (Impact: 1.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 63 instances
* *Async & Concurrency (weighted view):* 8
* *State Mutation (weighted view):* 315
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 4`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 189`
* *Architecture:* Async & Concurrency `concurrency: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 408`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/deferred.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.397)
- **Top Global Matches:** file_cluster_6: 8.397, file_cluster_8: 11.577, file_cluster_4: 15.166
- **Magnitude:** 326.54 | **LOC:** 393 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **3**; blast radius 4.33; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.1%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (74.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Deferred` **(Compute Cores)** (Impact: 60.1)
  * `then` **(Many-Argument Workhorses)** (Impact: 52.2)
  * `resolve` **(Many-Argument Workhorses)** (Impact: 48.7)
  * `adoptValue` **(Many-Argument Workhorses)** (Impact: 17.1)
  * `mightThrow` **(I/O & Config Routines)** (Impact: 15.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 74
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 28`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Locks & Synchronization `sync_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.33
  * `Betweenness (structural):` 0.000275 | `Closeness (structural):` 0.031885
  * `Imports (Out-Degree: 3):` callbacks.js, core.js, slice.js
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `test/data/testinit.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.103)
- **Top Global Matches:** file_cluster_4: 8.103, file_cluster_10: 9.01, file_cluster_15: 9.165
- **Magnitude:** 314.9 | **LOC:** 447 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 2.677; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.8%), Guard Balance (formerly Safety Score) (66.7%), Connectivity (formerly Api Exposure) (44.7%), Complexity Load (formerly Cognitive Load) (38.6%)
- **Documentation Coverage:** 73.8095% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ajaxTest` **(Many-Argument Workhorses)** (Impact: 46.2)
    * *Intent:* // Ajax testing helper
  * `loadTests` **(I/O & Config Routines)** (Impact: 17.7)
  * `testIframe` **(Many-Argument Workhorses)** (Impact: 17.1)
  * `callIfDefined` **(Compute Cores)** (Impact: 11.0)
  * `loadDep` **(I/O & Config Routines)** (Impact: 7.2)
    * *Intent:* // Ensure load order (to preserve test numbers)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 37 instances
* *Async & Concurrency (weighted view):* 30
* *State Mutation (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 20`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 53`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 6`, Test Assertions `test: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.677
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.003268
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/core.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.425)
- **Top Global Matches:** file_cluster_15: 8.425, file_cluster_4: 8.611, file_cluster_10: 8.967
- **Magnitude:** 313.26 | **LOC:** 420 | **CtrlFlow:** 28.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **62** in-repo importer(s); it depends on **14**; blast radius 48.865; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.9%), Connectivity (formerly Api Exposure) (85.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `extend` **(I/O & Config Routines)** (Impact: 27.6)
  * `map` **(Many-Argument Workhorses)** (Impact: 15.5)
    * *Intent:* // arg is for internal usage only
  * `each` **(Compute Cores)** (Impact: 13.1)
  * `text` **(Compute Cores)** (Impact: 12.8)
    * *Intent:* // Retrieve the text value of an array of DOM nodes
  * `contains` **(Compute Cores)** (Impact: 12.7)
    * *Intent:* // Note: an element does not contain itself
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 28`
* *Risk/State:* State Mutation `state_mutation: 45`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 48.865
  * `Betweenness (structural):` 0.010865 | `Closeness (structural):` 0.200958
  * `Imports (Out-Degree: 14):` DOMEval.js, isArrayLike.js, ObjectFunctionString.js, arr.js, class2type.js, flat.js, fnToString.js, getProto.js...
  * `Imported By (In-Degree: 62):` (Excluded from Brief to save tokens)

### `src/manipulation.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.602)
- **Top Global Matches:** file_cluster_15: 7.602, file_cluster_10: 7.83, file_cluster_12: 8.634
- **Magnitude:** 291.68 | **LOC:** 336 | **CtrlFlow:** 27.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **17**; blast radius 2.653; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.4%), Guard Balance (formerly Safety Score) (73.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `clone` **(Many-Argument Workhorses)** (Impact: 32.4)
  * `html` **(Defensive Guards)** (Impact: 18.9)
  * `remove` **(Compute Cores)** (Impact: 17.0)
  * `cleanData` **(Compute Cores)** (Impact: 14.4)
  * `cloneCopyEvent` **(Compute Cores)** (Impact: 11.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 45 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 135
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 45`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.653
  * `Betweenness (structural):` 0.000835 | `Closeness (structural):` 0.011671
  * `Imports (Out-Degree: 17):` core.js, access.js, init.js, isAttached.js, nodeName.js, acceptData.js, dataPriv.js, dataUser.js...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `test/data/qunit-fixture.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.79)
- **Top Global Matches:** file_cluster_13: 5.79, file_cluster_2: 7.14, file_cluster_17: 7.328
- **Magnitude:** 282.68 | **LOC:** 310 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (19.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 167`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 47`, Public / Exported Surface `api: 262`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 69`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/event/trigger.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.389)
- **Top Global Matches:** file_cluster_6: 8.389, file_cluster_8: 13.266, file_cluster_4: 14.071
- **Magnitude:** 251.56 | **LOC:** 193 | **CtrlFlow:** 40.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 3.056; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.1%), Guard Balance (formerly Safety Score) (80.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `trigger` **(Many-Argument Workhorses)** (Impact: 127.9)
  * `triggerHandler` **(Parameter Forwarders)** (Impact: 3.8)
  * `simulate` **(Parameter Forwarders)** (Impact: 2.6)
    * *Intent:* // Piggyback on a donor event to simulate a different one // Used only for `focus(in | out)` events
  * `trigger` **(Callbacks & Closures)** (Impact: 2.0)
  * `stopPropagationCallback` **(State Mutators)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 109
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 37`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 7`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.056
  * `Betweenness (structural):` 0.001204 | `Closeness (structural):` 0.018155
  * `Imports (Out-Degree: 7):` core.js, acceptData.js, dataPriv.js, event.js, document.js, hasOwn.js, isWindow.js
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `test/unit/attributes.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.032)
- **Top Global Matches:** file_cluster_10: 7.032, file_cluster_15: 7.79, file_cluster_2: 9.157
- **Magnitude:** 244.52 | **LOC:** 1901 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (36.0%), Concurrency Surface (formerly Concurrency) (13.1%), Complexity Load (formerly Cognitive Load) (6.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testToggleClass` **(Compute Cores)** (Impact: 8.4)
  * `testAddClass` **(Many-Argument Workhorses)** (Impact: 7.4)
  * `testFalseSetter` **(Callbacks & Closures)** (Impact: 6.0)
  * `expectClasses` **(Parameter Forwarders)** (Impact: 4.3)
  * `testRemoveClass` **(I/O & Config Routines)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 170
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 122`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 138`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Async & Concurrency `concurrency: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Test Assertions `test: 549`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/middleware-mockserver.cjs` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.717)
- **Top Global Matches:** file_cluster_10: 6.717, file_cluster_15: 7.131, file_cluster_2: 8.687
- **Magnitude:** 235.12 | **LOC:** 426 | **CtrlFlow:** 11.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.879; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (98.8%), Guard Balance (formerly Safety Score) (53.6%), Complexity Load (formerly Cognitive Load) (22.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (18.2%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `jsonp` **(Defensive Guards)** (Impact: 17.2)
  * `script` **(Compute Cores)** (Impact: 15.1)
  * `json` **(State Mutators)** (Impact: 9.6)
  * `errorWithScript` **(State Mutators)** (Impact: 9.3)
  * `xml` **(Compute Cores)** (Impact: 8.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 33
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 36`
* *Risk/State:* State Mutation `state_mutation: 14`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` multiparty, node:fs, node:url, raw-body
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/callbacks.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.779)
- **Top Global Matches:** file_cluster_4: 7.779, file_cluster_10: 9.644, file_cluster_15: 9.786
- **Magnitude:** 221.28 | **LOC:** 231 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 3.65; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Callbacks` **(Compute Cores)** (Impact: 56.3)
    * *Intent:* * * Possible options: * * once: will ensure the callback list can only be fired once (like a Deferre...
  * `add` **(I/O & Config Routines)** (Impact: 14.4)
    * *Intent:* // Add a callback or a collection of callbacks to the list
  * `fire` **(I/O & Config Routines)** (Impact: 12.2)
    * *Intent:* // Fire callbacks
  * `add` **(Compute Cores)** (Impact: 12.0)
  * `fireWith` **(Compute Cores)** (Impact: 9.2)
    * *Intent:* // Call all callbacks with the given context and arguments
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 84
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 16`
* *Risk/State:* State Mutation `state_mutation: 30`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.65
  * `Betweenness (structural):` 0.000122 | `Closeness (structural):` 0.023767
  * `Imports (Out-Degree: 3):` core.js, toType.js, rnothtmlwhite.js
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `test/data/mock.php` (PHP | Tier 0)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.879)
- **Top Global Matches:** file_cluster_16: 5.879, file_cluster_15: 7.957, file_cluster_11: 8.198
- **Magnitude:** 220.8 | **LOC:** 328 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 3.476; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.6%), Connectivity (formerly Api Exposure) (30.6%), Complexity Load (formerly Cognitive Load) (21.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (18.2%)
- **Documentation Coverage:** 98.3051% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `script` **(Stateful Encapsulated Methods)** (Impact: 12.7)
  * `json` **(Stateful Encapsulated Methods)** (Impact: 7.8)
  * `jsonp` **(Stateful Encapsulated Methods)** (Impact: 7.8)
  * `etag` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `ims` **(Stateful Encapsulated Methods)** (Impact: 6.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 29`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.476
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006536
  * `Imports (Out-Degree: 0):` -trusted-types-for 'script'
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/offset.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.709)
- **Top Global Matches:** file_cluster_9: 6.709, file_cluster_15: 9.499, file_cluster_10: 9.574
- **Magnitude:** 171.96 | **LOC:** 202 | **CtrlFlow:** 30.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.879; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setOffset` **(Many-Argument Workhorses)** (Impact: 28.4)
  * `fn[ method ]` **(Compute Cores)** (Impact: 15.4)
  * `position` **(I/O & Config Routines)** (Impact: 15.2)
    * *Intent:* // position() relates an element's margin box to its offset parent's padding box // This corresponds...
  * `offset` **(Compute Cores)** (Impact: 8.8)
    * *Intent:* // offset() relates an element's border box to the document origin
  * `offsetParent` **(Callbacks & Closures)** (Impact: 4.5)
    * *Intent:* // This method will return documentElement in the following cases: // 1) For the element inside the ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 96
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 34`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.879
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` core.js, access.js, init.js, css.js, documentElement.js, isWindow.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `test/data/ajax/xmlDocCrossDomainDetection.xhtml` (HTML) | Magnitude: 8.46 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 26), Variable Declarations (core_var_decl: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6), snake_case Names (design_snake_case: 6)
- `src/exports/global.js` (JAVASCRIPT) | Magnitude: 21.52 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 10), Global State (globals: 8), State Mutation (state_mutation: 5), Branches & Conditionals (branch: 3)
- `test/unit/serialize.js` (JAVASCRIPT) | Magnitude: 46.48 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 206), Test Assertions (test: 58), Variable Declarations (core_var_decl: 43), State Mutation (state_mutation: 39)
- `test/networkerror.html` (HTML) | Magnitude: 3.72 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 5)
- `test/unit/tween.js` (JAVASCRIPT) | Magnitude: 78.24 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 209), Test Assertions (test: 88), State Mutation (state_mutation: 53), Variable Declarations (core_var_decl: 38)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `src/deprecated.js` (JAVASCRIPT) | Magnitude: 49.3 | Delta: **0.103** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 20), State Mutation (state_mutation: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `test/data/selector/html5_selector.html` (HTML) | Magnitude: 151.03 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 58), Variable Declarations (core_var_decl: 39), snake_case Names (design_snake_case: 39), Public / Exported Surface (api: 27)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/queue.js` (JAVASCRIPT) | Magnitude: 152.0 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 101), State Mutation (state_mutation: 29), Variable Declarations (core_var_decl: 24), snake_case Names (design_snake_case: 23)
- `src/deprecated/event.js` (JAVASCRIPT) | Magnitude: 29.82 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 7), Closures & Lambdas (closures: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/var/ObjectFunctionString.js` (JAVASCRIPT) | Magnitude: 12.04 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Public / Exported Surface (api: 1), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 1), Imports & Includes (import: 1)
- `src/selector/selectorError.js` (JAVASCRIPT) | Magnitude: 2.68 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Public / Exported Surface (api: 1)
- `src/var/getProto.js` (JAVASCRIPT) | Magnitude: 11.52 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Public / Exported Surface (api: 1), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 1), Variable Declarations (core_var_decl: 1)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `.github/workflows/browser-tests-beta.yml` -> Churn: **90.08%** | Cog Load: 5.6208% | Debt: 81.9164%
- `.github/workflows/browser-tests.yml` -> Churn: **69.7%** | Cog Load: 3.6275% | Debt: 99.8388%
- `src/ajax.js` -> Churn: **55.23%** | Cog Load: 96.5937% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `test/unit/selector.js` -> **Michał Gołębiowski-Owczarek** (100.0% isolated ownership) | Magnitude: 378.58
- `test/unit/css.js` -> **Apoorv Darshan** (100.0% isolated ownership) | Magnitude: 362.68
- `test/middleware-mockserver.cjs` -> **Apoorv Darshan** (100.0% isolated ownership) | Magnitude: 235.12
- `test/data/mock.php` -> **Apoorv Darshan** (100.0% isolated ownership) | Magnitude: 220.8
- `test/unit/data.js` -> **Michał Gołębiowski-Owczarek** (100.0% isolated ownership) | Magnitude: 115.7

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/core.js` -> **Severity: 1.087** (Bridge: 0.0109 * Flux: 100.0%)
- `src/selector.js` -> **Severity: 0.915** (Bridge: 0.0091 * Flux: 100.0%)
- `src/ajax.js` -> **Severity: 0.377** (Bridge: 0.0038 * Flux: 100.0%)
- `src/core/init.js` -> **Severity: 0.369** (Bridge: 0.0037 * Flux: 100.0%)
- `src/traversing/findFilter.js` -> **Severity: 0.321** (Bridge: 0.0032 * Flux: 99.9624%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/core.js` -> **Severity: 14.034** (Embedded: 0.201 * Error Risk: 69.8379%)
- `test/data/iframeTest.js` -> **Severity: 7.029** (Embedded: 0.1373 * Error Risk: 51.214%)
- `src/core/DOMEval.js` -> **Severity: 6.755** (Embedded: 0.1079 * Error Risk: 62.5811%)
- `src/core/isArrayLike.js` -> **Severity: 5.628** (Embedded: 0.1079 * Error Risk: 52.1415%)
- `src/core/init.js` -> **Severity: 3.77** (Embedded: 0.0526 * Error Risk: 71.6785%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `test/data/iframeTest.js` -> **Severity: 6071.4** (Blast Radius: 60.714 * Doc Risk: 100.0%)
- `src/core.js` -> **Severity: 4886.5** (Blast Radius: 48.865 * Doc Risk: 100.0%)
- `src/data/Data.js` -> **Severity: 929.2** (Blast Radius: 9.292 * Doc Risk: 100.0%)
- `src/core/toType.js` -> **Severity: 744.1** (Blast Radius: 7.441 * Doc Risk: 100.0%)
- `src/ajax.js` -> **Severity: 687.9** (Blast Radius: 6.879 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 4336 call pairs -- scoped 8.7%, unique 0.0%, ambiguous 2.1%, external 89.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 4022 | 9.2% | 0.0% | 2.3% | 88.6% |
| html | 259 | 1.2% | 0.0% | 0.0% | 98.8% |
| php | 55 | 7.3% | 0.0% | 0.0% | 92.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 148 source files by call graph, 0 headers by include count, 159 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/core/nodeName.js` | 8 | 18 | 11 |
| `src/core/toType.js` | 5 | 5 | 7 |
| `src/data/var/acceptData.js` | 4 | 4 | 0 |
| `src/var/isWindow.js` | 4 | 4 | 4 |
| `src/core/camelCase.js` | 3 | 5 | 3 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| jsdom | 11 | 11 | 0 |
| jquery | 5 | 14 | 0 |
| @rollup/plugin-node-resolve | 2 | 2 | 0 |
| @rollup/plugin-commonjs | 1 | 1 | 0 |
| eslint-config-jquery | 1 | 1 | 0 |
| eslint-plugin-import | 1 | 1 | 0 |
| globals | 1 | 1 | 0 |
| multiparty | 1 | 1 | 0 |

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
