# ARCHITECTURAL_BRIEF: moment
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/moment/moment.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 642 analyzed artifact(s), 294274 LOC.
- **Load-bearing artifact:** `src/moment.js` -- 327 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/lib/moment/prototype.js` -- pulls in 32 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `min/tests.js` at magnitude 50484.3 (structural weight, not risk).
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
| Total Artifacts | 795 |
| Analyzed Artifacts (Scanned) | 642 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 153 |
| Total LOC | 294274 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 80.8% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5742 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.5092 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.5562 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 12 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 621 | 291903 | 96.7% |
| MARKDOWN | 7 | 0 | 1.1% |
| JSON | 6 | 239 | 0.9% |
| TYPESCRIPT | 4 | 2056 | 0.6% |
| YAML | 2 | 40 | 0.3% |
| PLAINTEXT | 1 | 0 | 0.2% |
| SHELL | 1 | 36 | 0.2% |

## 4.1 SOURCE ENCODINGS
All 642 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Compute Cores Files 30%, State Mutators Files 25%, Declarative / Non-Code 13%, Parameter Forwarders Files 8%, Data / Markup / Trivial 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 634 | 98.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 8 | 1.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 153*

**Composition by Extension & Reason:**
- `.js`: 138x Excluded (ignored directory: dist), 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.map`: 3x Excluded (Saturation: Line 1 exceeds 500 chars)
- `.json`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Massive Static Asset Blob: 12060 LOC)
- `.nuspec`: 1x Excluded (Unsupported Extension: '.nuspec')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 92.8 | 14.4 | 9.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 96.7 | 38.2 | 47.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 20.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 10.1 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 91.1 | 7.0 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 98.8 | 2.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 23.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 58.5 | 0.7 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 84.9 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 2 | 2 | 0 | `min/tests.js` |
| cleanup | 16 | 5 | 0 | `min/tests.js` |
| guards | 51 | 14 | 0 | `min/tests.js` |
| danger | 694 | 19 | 0 | `min/tests.js` |
| concurrency | 55 | 19 | 0 | `tasks/transpile.js` |
| connectivity | 704 | 286 | 1 | `moment.d.ts` |
| io | 22 | 4 | 0 | `scripts/npm_prepublish.sh` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 2479 | 186 | 1 | `min/tests.js` |
| serialization | 11 | 5 | 0 | `min/tests.js` |
| regex | 1712 | 288 | 3 | `min/moment-with-locales.js` |
| events | 2 | 1 | 0 | `scripts/locales.js` |
| tests | 45984 | 194 | 110 | `min/tests.js` |
| docs | 75 | 12 | 0 | `moment.d.ts` |
| debt | 3344 | 34 | 0 | `min/tests.js` |
| mutation | 50964 | 548 | 93 | `min/tests.js` |
| dead_code | 786 | 276 | 4 | `min/tests.js` |
| credential | 2 | 1 | 0 | `.travis.yml` |
| threat | 332 | 6 | 0 | `min/tests.js` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `scripts/npm_prepublish.sh` (Hits: 15)
- `scripts/locales.js` (Hits: 4)
- `.travis.yml` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **moment.js** (`src/moment.js`) — 327 inbound connections
2. **qunit.js** (`src/test/qunit.js`) — 192 inbound connections
3. **moment.js** (`moment.js`) — 155 inbound connections
4. **qunit-locale.js** (`src/test/qunit-locale.js`) — 138 inbound connections
5. **format.js** (`src/lib/format/format.js`) — 19 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **prototype.js** (`src/lib/moment/prototype.js`) — 32 outbound dependencies
2. **from-anything.js** (`src/lib/create/from-anything.js`) — 17 outbound dependencies
3. **units.js** (`src/lib/units/units.js`) — 16 outbound dependencies
4. **month.js** (`src/lib/units/month.js`) — 15 outbound dependencies
5. **offset.js** (`src/lib/units/offset.js`) — 15 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `processRelativeTime` **(Compute Cores)** (@ `locale/sl.js`) -> Impact: **225.5** | LOC: 83
  * *Intent:* //! moment.js locale configuration
- `processRelativeTime` **(Compute Cores)** (@ `src/locale/sl.js`) -> Impact: **225.5** | LOC: 83
- `translate` **(Many-Argument Workhorses)** (@ `locale/is.js`) -> Impact: **115.6** | LOC: 75
- `translate` **(Many-Argument Workhorses)** (@ `src/locale/is.js`) -> Impact: **115.6** | LOC: 75
- `translate` **(Compute Cores)** (@ `locale/cs.js`) -> Impact: **114.5** | LOC: 53
- `translate` **(Compute Cores)** (@ `locale/sk.js`) -> Impact: **114.5** | LOC: 53
- `translate` **(Compute Cores)** (@ `src/locale/cs.js`) -> Impact: **114.5** | LOC: 53
- `translate` **(Compute Cores)** (@ `src/locale/sk.js`) -> Impact: **114.5** | LOC: 53
- `processRelativeTime$9` **(Compute Cores)** (@ `min/locales.js`) -> Impact: **103.2** | LOC: 83
  * *Intent:* //! moment.js locale configuration
- `processRelativeTime$9` **(Compute Cores)** (@ `min/moment-with-locales.js`) -> Impact: **103.2** | LOC: 83
  * *Intent:* //! moment.js locale configuration

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `min` | 3 | 63578.9 | 21.49% | 65.34% |
| `__monolith__` | 15 | 4692.16 | 6.92% | 15.18% |
| `meteor` | 5 | 4574.14 | 15.69% | 2.04% |
| `src/test/moment` | 52 | 2059.74 | 3.39% | 0.0% |
| `src/lib/units` | 21 | 1490.78 | 26.7% | 1.36% |
| `src/lib/moment` | 19 | 980.94 | 40.89% | 3.89% |
| `src/lib/create` | 12 | 851.82 | 53.93% | 21.48% |
| `src/lib/duration` | 13 | 633.14 | 36.44% | 0.0% |
| `src/lib/utils` | 27 | 342.18 | 19.8% | 0.0% |
| `tasks` | 7 | 303.6 | 25.4% | 31.42% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `benchmarks/query.js` -> **100.0%** Exposure
- `ts3.1-typings/moment.d.ts` -> **99.9923%** Exposure
- `benchmarks/isObjectEmpty.js` -> **99.9918%** Exposure
- `moment.d.ts` -> **99.9904%** Exposure
- `src/locale/gl.js` -> **99.7697%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `meteor/moment.js` -> **100.0%** Exposure
- `moment.js` -> **100.0%** Exposure
- `src/lib/create/from-anything.js` -> **100.0%** Exposure
- `src/lib/create/from-array.js` -> **100.0%** Exposure
- `src/lib/create/from-string-and-array.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `min/tests.js` -> **1** Orphaned Functions | **3002** Duplicates
- `min/moment-with-locales.js` -> **2** Orphaned Functions | **91** Duplicates
- `min/locales.js` -> **0** Orphaned Functions | **89** Duplicates
- `moment.d.ts` -> **0** Orphaned Functions | **26** Duplicates
- `ts3.1-typings/moment.d.ts` -> **0** Orphaned Functions | **26** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `3` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `25` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `min/tests.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.905)
- **Top Global Matches:** file_cluster_4: 8.905, file_cluster_15: 9.314, file_cluster_10: 9.448
- **Magnitude:** 50484.3 | **LOC:** 149293 | **CtrlFlow:** 5.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.562; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.7%), Mutation Surface (formerly State Flux) (99.5%), Guard Balance (formerly Safety Score) (50.2%), Complexity Load (formerly Cognitive Load) (23.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `defineCommonLocaleTests` **(Many-Argument Workhorses)** (Impact: 44.2)
  * `defineCommonLocaleTests` **(Many-Argument Workhorses)** (Impact: 44.2)
  * `defineCommonLocaleTests` **(Many-Argument Workhorses)** (Impact: 44.2)
  * `defineCommonLocaleTests` **(Many-Argument Workhorses)** (Impact: 44.2)
  * `defineCommonLocaleTests` **(Many-Argument Workhorses)** (Impact: 44.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5583 instances
* *State Mutation (weighted view):* 26552
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6089`, Structural Keywords (return/def/void/export) `structural_boundaries: 5957`, Calls & Signatures With Arguments `args: 7871`, Function Declarations `func_start: 3097`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 15386`, Commented-Out Code `dead_code: 74`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 3002`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Imports & Includes `import: 190`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Test Assertions `test: 26055`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.562
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` moment
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `min/moment-with-locales.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.087)
- **Top Global Matches:** file_cluster_4: 9.087, file_cluster_15: 10.643, file_cluster_16: 11.713
- **Magnitude:** 8806.64 | **LOC:** 18473 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.2%), Debt Markers (formerly Tech Debt) (40.1%)
- **Documentation Coverage:** 99.5951% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processRelativeTime$9` **(Compute Cores)** (Impact: 103.2)
    * *Intent:* //! moment.js locale configuration
  * `translate` **(Compute Cores)** (Impact: 87.0)
  * `relativeTimeMr` **(Many-Argument Workhorses)** (Impact: 69.0)
  * `translate$5` **(Compute Cores)** (Impact: 53.8)
  * `translate$1` **(Compute Cores)** (Impact: 52.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 770 instances
* *State Mutation (weighted view):* 2753
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2396`, Structural Keywords (return/def/void/export) `structural_boundaries: 1811`, Calls & Signatures With Arguments `args: 735`, Function Declarations `func_start: 663`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 1213`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 12`, Duplicated Logic `duplicate_logic: 91`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.562
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `meteor/moment.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.868)
- **Top Global Matches:** file_cluster_4: 5.868, file_cluster_15: 9.06, file_cluster_11: 10.374
- **Magnitude:** 4530.04 | **LOC:** 5689 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.4%), Guard Balance (formerly Safety Score) (71.8%)
- **Documentation Coverage:** 96.6079% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `localeWeekdaysParse` **(Many-Argument Workhorses)** (Impact: 45.3)
  * `createDuration` **(Many-Argument Workhorses)** (Impact: 43.4)
  * `getSetOffset` **(Many-Argument Workhorses)** (Impact: 42.1)
    * *Intent:* // MOMENTS // keepLocalTime = true means only change the timezone, without // affecting the local ho...
  * `checkOverflow` **(Compute Cores)** (Impact: 38.9)
  * `localeMonthsParse` **(Many-Argument Workhorses)** (Impact: 38.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 596 instances
* *State Mutation (weighted view):* 2161
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 804`, Structural Keywords (return/def/void/export) `structural_boundaries: 713`, Calls & Signatures With Arguments `args: 346`, Function Declarations `func_start: 283`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 969`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 10`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.562
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `moment.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.868)
- **Top Global Matches:** file_cluster_4: 5.868, file_cluster_15: 9.06, file_cluster_11: 10.374
- **Magnitude:** 4530.04 | **LOC:** 5689 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **155** in-repo importer(s); blast radius 74.361; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.4%), Guard Balance (formerly Safety Score) (71.8%)
- **Documentation Coverage:** 49.8596% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `localeWeekdaysParse` **(Many-Argument Workhorses)** (Impact: 45.3)
  * `createDuration` **(Many-Argument Workhorses)** (Impact: 43.4)
  * `getSetOffset` **(Many-Argument Workhorses)** (Impact: 42.1)
    * *Intent:* // MOMENTS // keepLocalTime = true means only change the timezone, without // affecting the local ho...
  * `checkOverflow` **(Compute Cores)** (Impact: 38.9)
  * `localeMonthsParse` **(Many-Argument Workhorses)** (Impact: 38.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 596 instances
* *State Mutation (weighted view):* 2161
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 804`, Structural Keywords (return/def/void/export) `structural_boundaries: 713`, Calls & Signatures With Arguments `args: 346`, Function Declarations `func_start: 283`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 969`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 10`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 74.361
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.24181
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 155):` (Excluded from Brief to save tokens)

### `min/locales.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.647)
- **Top Global Matches:** file_cluster_4: 9.647, file_cluster_15: 9.794, file_cluster_16: 10.898
- **Magnitude:** 4287.96 | **LOC:** 12801 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.562; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (56.2%), Guard Balance (formerly Safety Score) (52.4%), Mutation Surface (formerly State Flux) (38.8%)
- **Documentation Coverage:** 99.4845% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processRelativeTime$9` **(Compute Cores)** (Impact: 103.2)
    * *Intent:* //! moment.js locale configuration
  * `translate` **(Compute Cores)** (Impact: 87.0)
  * `relativeTimeMr` **(Many-Argument Workhorses)** (Impact: 69.0)
  * `translate$5` **(Compute Cores)** (Impact: 53.8)
  * `translate$1` **(Compute Cores)** (Impact: 52.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 174 instances
* *State Mutation (weighted view):* 592
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1594`, Structural Keywords (return/def/void/export) `structural_boundaries: 1099`, Calls & Signatures With Arguments `args: 393`, Function Declarations `func_start: 380`
* *Risk/State:* State Mutation `state_mutation: 244`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 89`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.562
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` moment
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/lib/units/day-of-week.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.33)
- **Top Global Matches:** file_cluster_4: 7.33, file_cluster_6: 7.379, file_cluster_15: 14.238
- **Magnitude:** 376.58 | **LOC:** 433 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **10**; blast radius 1.963; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleStrictParse` **(Many-Argument Workhorses)** (Impact: 53.6)
  * `localeWeekdaysParse` **(Many-Argument Workhorses)** (Impact: 45.3)
  * `weekdaysRegex` **(Compute Cores)** (Impact: 13.7)
  * `weekdaysShortRegex` **(Compute Cores)** (Impact: 13.7)
  * `weekdaysMinRegex` **(Compute Cores)** (Impact: 13.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 149
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 16`
* *Risk/State:* State Mutation `state_mutation: 65`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 10`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.963
  * `Betweenness (structural):` 0.001552 | `Closeness (structural):` 0.190362
  * `Imports (Out-Degree: 10):` parsing-flags, utc, format, get-set, regex, token, has-own-prop, index-of...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/lib/units/month.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.248)
- **Top Global Matches:** file_cluster_4: 6.248, file_cluster_6: 10.626, file_cluster_9: 10.851
- **Magnitude:** 290.74 | **LOC:** 341 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **15**; blast radius 2.561; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `localeMonthsParse` **(Many-Argument Workhorses)** (Impact: 38.6)
  * `handleStrictParse` **(Many-Argument Workhorses)** (Impact: 32.3)
  * `setMonth` **(Compute Cores)** (Impact: 15.2)
    * *Intent:* // MOMENTS
  * `monthsShortRegex` **(Compute Cores)** (Impact: 13.7)
  * `monthsRegex` **(Compute Cores)** (Impact: 13.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 50`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 15`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.561
  * `Betweenness (structural):` 0.00352 | `Closeness (structural):` 0.193449
  * `Imports (Out-Degree: 15):` parsing-flags, utc, format, get-set, regex, token, has-own-prop, hooks...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `src/lib/units/era.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.198)
- **Top Global Matches:** file_cluster_15: 6.198, file_cluster_9: 7.377, file_cluster_16: 8.096
- **Magnitude:** 235.06 | **LOC:** 294 | **CtrlFlow:** 23.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 0.858; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.2%), Guard Balance (formerly Safety Score) (69.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `localeErasParse` **(Many-Argument Workhorses)** (Impact: 30.1)
  * `localeEras` **(Compute Cores)** (Impact: 15.2)
  * `getEraYear` **(I/O & Config Routines)** (Impact: 8.2)
  * `localeErasConvertYear` **(Compute Cores)** (Impact: 7.3)
  * `getEraName` **(I/O & Config Routines)** (Impact: 7.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 112
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 44`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.858
  * `Betweenness (structural):` 4.5e-05 | `Closeness (structural):` 0.132319
  * `Imports (Out-Degree: 8):` parsing-flags, format, locales, regex, token, has-own-prop, hooks, constants
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tasks/transpile.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.861)
- **Top Global Matches:** file_cluster_4: 7.861, file_cluster_6: 10.74, file_cluster_10: 11.833
- **Magnitude:** 219.86 | **LOC:** 363 | **CtrlFlow:** 6.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.562; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.6%), Concurrency Surface (formerly Concurrency) (85.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exports` **(Callbacks & Closures)** (Impact: 50.6)
  * `transpile` **(Compute Cores)** (Impact: 11.2)
  * `rollupBundle` **(Callbacks & Closures)** (Impact: 7.5)
  * `generateLocales` **(Many-Argument Workhorses)** (Impact: 7.5)
  * `transpileCode` **(Compute Cores)** (Impact: 5.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 69
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 23`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 29`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.562
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` moment-with-locales.custom.js, es6-promise, path, rollup
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/lib/units/offset.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.96)
- **Top Global Matches:** file_cluster_4: 6.96, file_cluster_15: 9.053, file_cluster_11: 10.056
- **Magnitude:** 201.3 | **LOC:** 250 | **CtrlFlow:** 27.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **15**; blast radius 4.799; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.9%), Guard Balance (formerly Safety Score) (66.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getSetOffset` **(Many-Argument Workhorses)** (Impact: 42.1)
    * *Intent:* // MOMENTS // keepLocalTime = true means only change the timezone, without // affecting the local ho...
  * `offsetFromString` **(Compute Cores)** (Impact: 12.9)
  * `cloneWithOffset` **(Compute Cores)** (Impact: 9.5)
    * *Intent:* // Return a moment from input, that is local/utc/zone equivalent to model.
  * `getSetZone` **(Compute Cores)** (Impact: 7.6)
  * `isDaylightSavingTimeShifted` **(I/O & Config Routines)** (Impact: 7.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 16`
* *Risk/State:* State Mutation `state_mutation: 26`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 15`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.799
  * `Betweenness (structural):` 0.006481 | `Closeness (structural):` 0.183784
  * `Imports (Out-Degree: 15):` from-anything, local, utc, create, format, add-subtract, constructor, regex...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/lib/create/from-array.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 15.601)
- **Top Global Matches:** file_cluster_3: 15.601, file_cluster_1: 33.826, file_cluster_8: 36.77
- **Magnitude:** 176.8 | **LOC:** 188 | **CtrlFlow:** 30.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 1.553; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.8%), Guard Balance (formerly Safety Score) (77.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `configFromArray` **(Compute Cores)** (Impact: 38.3)
    * *Intent:* // convert an array to a date. // the array should mirror the parameters below // note: all values p...
  * `dayOfYearFromWeekInfo` **(Compute Cores)** (Impact: 31.3)
  * `currentDateArray` **(Parameter Forwarders)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 34`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.553
  * `Betweenness (structural):` 0.001307 | `Closeness (structural):` 0.119759
  * `Imports (Out-Degree: 8):` constants, week-calendar-utils, year, defaults, hooks, date-from-array, local, parsing-flags
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/test/moment/create.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.828)
- **Top Global Matches:** file_cluster_10: 6.828, file_cluster_15: 6.83, file_cluster_2: 7.784
- **Magnitude:** 176.42 | **LOC:** 2920 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.562; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (42.9%), Dead Code Surface (formerly Dead Code) (7.5%), Complexity Load (formerly Cognitive Load) (3.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `offStr` **(Compute Cores)** (Impact: 4.7)
  * `extend` **(Parameter Forwarders)** (Impact: 3.8)
  * `getVerifier` **(Callbacks & Closures)** (Impact: 3.4)
  * `pad` **(Parameter Forwarders)** (Impact: 3.1)
  * `parseTwoDigitYear` **(Parameter Forwarders)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 104
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 52`, Commented-Out Code `dead_code: 3`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 490`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.562
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` moment, each-own-prop, has-own-prop, qunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/lib/create/from-string.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.302)
- **Top Global Matches:** file_cluster_4: 7.302, file_cluster_6: 7.747, file_cluster_15: 13.71
- **Magnitude:** 172.74 | **LOC:** 259 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 1.24; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.6%), Guard Balance (formerly Safety Score) (66.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `configFromISO` **(Compute Cores)** (Impact: 29.7)
    * *Intent:* // date from iso format
  * `configFromString` **(Compute Cores)** (Impact: 12.7)
    * *Intent:* // date from 1) ASP.NET, 2) ISO, 3) RFC 2822 formats, or 4) optional fallback if parsing isn't stric...
  * `calculateOffset` **(Compute Cores)** (Impact: 10.7)
  * `configFromRFC2822` **(Compute Cores)** (Impact: 7.0)
    * *Intent:* // date and time from ref 2822 format
  * `checkWeekday` **(Compute Cores)** (Impact: 6.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 84
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 34`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.24
  * `Betweenness (structural):` 0.000211 | `Closeness (structural):` 0.119493
  * `Imports (Out-Degree: 7):` day-of-week, month, deprecate, hooks, date-from-array, from-string-and-format, parsing-flags
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/lib/moment/start-end-of.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.214)
- **Top Global Matches:** file_cluster_8: 11.214, file_cluster_3: 13.872, file_cluster_6: 23.474
- **Magnitude:** 163.14 | **LOC:** 165 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.627; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.8%), Guard Balance (formerly Safety Score) (73.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `endOf` **(Compute Cores)** (Impact: 27.4)
  * `startOf` **(Compute Cores)** (Impact: 27.1)
  * `localStartOfDate` **(Compute Cores)** (Impact: 8.4)
  * `utcStartOfDate` **(Compute Cores)** (Impact: 8.4)
  * `mod` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* // actual modulo - handles negative numbers (for dates before 1970):
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 85
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.627
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.130461
  * `Imports (Out-Degree: 2):` aliases, hooks
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/test/moment/add_subtract.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.796)
- **Top Global Matches:** file_cluster_2: 4.796, file_cluster_10: 4.809, file_cluster_17: 6.336
- **Magnitude:** 152.94 | **LOC:** 546 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.562; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (45.5%), Complexity Load (formerly Cognitive Load) (14.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 17`
* *Risk/State:* State Mutation `state_mutation: 128`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 175`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.562
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` moment, qunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/lib/duration/humanize.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.076)
- **Top Global Matches:** file_cluster_6: 6.076, file_cluster_8: 11.709, file_cluster_4: 13.154
- **Magnitude:** 151.16 | **LOC:** 115 | **CtrlFlow:** 40.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 4.128; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `relativeTime` **(Many-Argument Workhorses)** (Impact: 64.4)
  * `humanize` **(Compute Cores)** (Impact: 15.5)
  * `getSetRelativeTimeThreshold` **(Compute Cores)** (Impact: 7.6)
    * *Intent:* // This function allows you to set a threshold for relative time strings
  * `substituteTimeAgo` **(Parameter Forwarders)** (Impact: 5.0)
    * *Intent:* // helper function for moment.fn.from, moment.fn.fromNow, and moment.duration.fn.humanize
  * `getSetRelativeTimeRounding` **(Compute Cores)** (Impact: 4.7)
    * *Intent:* // This function allows you to set the rounding function for relative time strings
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.128
  * `Betweenness (structural):` 1.8e-05 | `Closeness (structural):` 0.17386
  * `Imports (Out-Degree: 1):` create
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/lib/duration/create.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.431)
- **Top Global Matches:** file_cluster_8: 8.431, file_cluster_6: 10.041, file_cluster_4: 18.041
- **Magnitude:** 148.72 | **LOC:** 134 | **CtrlFlow:** 27.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **9**; blast radius 10.23; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.9%), Complexity Load (formerly Cognitive Load) (78.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createDuration` **(Many-Argument Workhorses)** (Impact: 43.4)
  * `momentsDifference` **(Compute Cores)** (Impact: 9.5)
  * `parseIso` **(Compute Cores)** (Impact: 5.6)
  * `positiveMomentsDifference` **(Compute Cores)** (Impact: 4.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 83
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 9`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.23
  * `Betweenness (structural):` 0.002663 | `Closeness (structural):` 0.184682
  * `Imports (Out-Degree: 9):` local, constants, offset, abs-round, has-own-prop, is-number, to-int, constructor...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/test/helpers/common-locale.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.806)
- **Top Global Matches:** file_cluster_8: 7.806, file_cluster_6: 17.663, file_cluster_3: 20.46
- **Magnitude:** 139.94 | **LOC:** 266 | **CtrlFlow:** 7.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 5.345; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (56.8%), Complexity Load (formerly Cognitive Load) (48.8%), Connectivity (formerly Api Exposure) (14.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `defineCommonLocaleTests` **(Many-Argument Workhorses)** (Impact: 44.2)
  * `tester` **(I/O & Config Routines)** (Impact: 6.2)
  * `tester` **(I/O & Config Routines)** (Impact: 5.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 42`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.345
  * `Betweenness (structural):` 0.001016 | `Closeness (structural):` 0.108816
  * `Imports (Out-Degree: 3):` moment, qunit, each-own-prop
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/lib/moment/get-set.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 14.198)
- **Top Global Matches:** file_cluster_8: 14.198, file_cluster_3: 16.458, file_cluster_6: 24.961
- **Magnitude:** 139.5 | **LOC:** 118 | **CtrlFlow:** 45.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **5**; blast radius 2.402; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set` **(Compute Cores)** (Impact: 42.0)
  * `get` **(Compute Cores)** (Impact: 36.1)
  * `stringSet` **(Compute Cores)** (Impact: 9.5)
  * `makeGetSet` **(Callbacks & Closures)** (Impact: 5.7)
  * `stringGet` **(Parameter Forwarders)** (Impact: 3.2)
    * *Intent:* // MOMENTS
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 12`, Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 5`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.402
  * `Betweenness (structural):` 0.001088 | `Closeness (structural):` 0.153845
  * `Imports (Out-Degree: 5):` aliases, priorities, year, hooks, is-function
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/lib/create/from-anything.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.181)
- **Top Global Matches:** file_cluster_9: 8.181, file_cluster_15: 11.765, file_cluster_16: 12.174
- **Magnitude:** 127.04 | **LOC:** 118 | **CtrlFlow:** 36.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **17**; blast radius 10.826; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createLocalOrUTC` **(Many-Argument Workhorses)** (Impact: 23.5)
  * `prepareConfig` **(Compute Cores)** (Impact: 22.8)
  * `configFromInput` **(Compute Cores)** (Impact: 19.5)
  * `createFromConfig` **(Compute Cores)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 22`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 18`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 10.826
  * `Betweenness (structural):` 0.00885 | `Closeness (structural):` 0.149741
  * `Imports (Out-Degree: 17):` locales, constructor, hooks, is-array, is-date, is-number, is-object, is-object-empty...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `ts3.1-typing-tests/moment-tests.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.551)
- **Top Global Matches:** file_cluster_10: 6.551, file_cluster_15: 6.949, file_cluster_2: 7.478
- **Magnitude:** 122.78 | **LOC:** 550 | **CtrlFlow:** 6.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.562; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (60.8%), Guard Balance (formerly Safety Score) (53.4%), Complexity Load (formerly Cognitive Load) (10.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `meridiem` **(Compute Cores)** (Impact: 22.6)
  * `meridiem` **(Compute Cores)** (Impact: 22.6)
  * `ordinal` **(Compute Cores)** (Impact: 7.5)
  * `ordinal` **(Compute Cores)** (Impact: 7.4)
  * `months` **(Callbacks & Closures)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 28`, Commented-Out Code `dead_code: 1`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.562
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` moment, moment.d.ts
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `typing-tests/moment-tests.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.592)
- **Top Global Matches:** file_cluster_10: 6.592, file_cluster_15: 6.973, file_cluster_2: 7.514
- **Magnitude:** 120.82 | **LOC:** 558 | **CtrlFlow:** 6.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.562; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (56.5%), Guard Balance (formerly Safety Score) (53.2%), Complexity Load (formerly Cognitive Load) (10.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `meridiem` **(Compute Cores)** (Impact: 22.6)
  * `meridiem` **(Compute Cores)** (Impact: 22.6)
  * `ordinal` **(Compute Cores)** (Impact: 7.5)
  * `ordinal` **(Compute Cores)** (Impact: 7.4)
  * `months` **(Callbacks & Closures)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 28`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.562
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` moment, moment.d.ts
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/lib/create/from-string-and-format.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.852)
- **Top Global Matches:** file_cluster_8: 8.852, file_cluster_6: 10.631, file_cluster_4: 18.494
- **Magnitude:** 118.9 | **LOC:** 136 | **CtrlFlow:** 24.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 1.442; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.7%), Guard Balance (formerly Safety Score) (71.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `configFromStringAndFormat` **(Compute Cores)** (Impact: 31.3)
    * *Intent:* // date from string and format string
  * `meridiemFixWrap` **(Compute Cores)** (Impact: 21.2)
  * `ISO_8601` **(State Mutators)** (Impact: 1.1)
    * *Intent:* // constant that refers to the ISO standard
  * `RFC_2822` **(State Mutators)** (Impact: 1.1)
    * *Intent:* // constant that refers to the RFC 2822 form
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 21`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 9`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.442
  * `Betweenness (structural):` 0.000171 | `Closeness (structural):` 0.119559
  * `Imports (Out-Degree: 9):` format, regex, token, constants, hooks, check-overflow, from-array, from-string...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/lib/moment/diff.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 5.808)
- **Top Global Matches:** file_cluster_9: 5.808, file_cluster_15: 7.661, file_cluster_16: 8.355
- **Magnitude:** 102.62 | **LOC:** 80 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 0.627; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.5%), Complexity Load (formerly Cognitive Load) (75.3%), Connectivity (formerly Api Exposure) (18.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `diff` **(Many-Argument Workhorses)** (Impact: 30.4)
  * `monthDiff` **(Compute Cores)** (Impact: 10.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 20`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.627
  * `Betweenness (structural):` 4.9e-05 | `Closeness (structural):` 0.130461
  * `Imports (Out-Degree: 3):` aliases, offset, abs-floor
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/test/moment/zones.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.654)
- **Top Global Matches:** file_cluster_10: 6.654, file_cluster_2: 7.303, file_cluster_13: 8.04
- **Magnitude:** 102.28 | **LOC:** 823 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.562; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (40.7%), Complexity Load (formerly Cognitive Load) (4.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateOffset` **(State Mutators)** (Impact: 7.4)
  * `updateOffset` **(State Mutators)** (Impact: 7.3)
  * `updateOffset` **(State Mutators)** (Impact: 6.0)
  * `updateOffset` **(State Mutators)** (Impact: 5.5)
  * `setup` **(I/O & Config Routines)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 47`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 197`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.562
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` moment, qunit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `src/test/locale/yo.js` (JAVASCRIPT) | Magnitude: 0.08 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 392), Test Assertions (test: 104), State Mutation (state_mutation: 49), Variable Declarations (core_var_decl: 17)
- `src/test/moment/create.js` (JAVASCRIPT) | Magnitude: 176.42 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2550), Test Assertions (test: 490), Calls & Signatures With Arguments (args: 92), Closures & Lambdas (closures: 91)
- `src/test/locale/si.js` (JAVASCRIPT) | Magnitude: 0.08 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 371), Test Assertions (test: 98), State Mutation (state_mutation: 49), Variable Declarations (core_var_decl: 41)
- `src/test/locale/en-sg.js` (JAVASCRIPT) | Magnitude: 0.08 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 379), Test Assertions (test: 103), State Mutation (state_mutation: 49), Variable Declarations (core_var_decl: 41)
- `src/test/locale/af.js` (JAVASCRIPT) | Magnitude: 0.08 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 393), Test Assertions (test: 104), State Mutation (state_mutation: 49), Variable Declarations (core_var_decl: 41)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `src/lib/units/year.js` (JAVASCRIPT) | Magnitude: 24.2 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 20), Space Indentation (indent_spaces: 18), Imports & Includes (import: 9), Calls & Signatures With Arguments (args: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/locale/en-ca.js` (JAVASCRIPT) | Magnitude: 0.01 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Branches & Conditionals (branch: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Bitwise Operations (bitwise_ops: 2)
- `src/locale/en-il.js` (JAVASCRIPT) | Magnitude: 0.01 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Branches & Conditionals (branch: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Bitwise Operations (bitwise_ops: 2)
- `src/locale/fil.js` (JAVASCRIPT) | Magnitude: 0.0 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Authorship Tags (ownership: 2), Branches & Conditionals (branch: 1)
- `src/locale/tl-ph.js` (JAVASCRIPT) | Magnitude: 0.0 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Branches & Conditionals (branch: 1), Calls & Signatures With Arguments (args: 1)
- `locale/x-pseudo.js` (JAVASCRIPT) | Magnitude: 0.01 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), Branches & Conditionals (branch: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Short-Circuit Boolean Operators (short_circuit: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/lib/units/units.js` (JAVASCRIPT) | Magnitude: 16.34 | Delta: **0.2** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 17), Imports & Includes (import: 16), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/locale/tet.js` (JAVASCRIPT) | Magnitude: 0.01 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Branches & Conditionals (branch: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Authorship Tags (ownership: 3)
- `src/test/locale/lt.js` (JAVASCRIPT) | Magnitude: 0.1 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 446), Test Assertions (test: 115), State Mutation (state_mutation: 57), Variable Declarations (core_var_decl: 49)
- `src/test/locale/ms-my.js` (JAVASCRIPT) | Magnitude: 0.09 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 396), Test Assertions (test: 104), State Mutation (state_mutation: 52), Variable Declarations (core_var_decl: 41)
- `src/test/locale/ms.js` (JAVASCRIPT) | Magnitude: 0.09 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 396), Test Assertions (test: 104), State Mutation (state_mutation: 52), Variable Declarations (core_var_decl: 41)
- `src/test/locale/se.js` (JAVASCRIPT) | Magnitude: 0.09 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 396), Test Assertions (test: 104), State Mutation (state_mutation: 52), Variable Declarations (core_var_decl: 41)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/lib/units/day-of-week.js` (JAVASCRIPT) | Magnitude: 376.58 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 308), Branches & Conditionals (branch: 85), Structural Keywords (return/def/void/export) (structural_boundaries: 81), State Mutation (state_mutation: 65)
- `min/locales.js` (JAVASCRIPT) | Magnitude: 4287.96 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12185), Branches & Conditionals (branch: 1594), Structural Keywords (return/def/void/export) (structural_boundaries: 1099), Calls & Signatures With Arguments (args: 393)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/moment.js` -> **Severity: 8.785** (Bridge: 0.0879 * Flux: 99.9998%)
- `src/lib/moment/calendar.js` -> **Severity: 1.051** (Bridge: 0.0105 * Flux: 100.0%)
- `src/lib/moment/prototype.js` -> **Severity: 0.954** (Bridge: 0.0095 * Flux: 100.0%)
- `src/lib/create/from-anything.js` -> **Severity: 0.885** (Bridge: 0.0089 * Flux: 100.0%)
- `src/lib/duration/prototype.js` -> **Severity: 0.731** (Bridge: 0.0073 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/moment.js` -> **Severity: 33.065** (Embedded: 0.5102 * Error Risk: 64.8061%)
- `moment.js` -> **Severity: 17.362** (Embedded: 0.2418 * Error Risk: 71.8%)
- `src/lib/moment/calendar.js` -> **Severity: 17.108** (Embedded: 0.2598 * Error Risk: 65.8618%)
- `src/lib/utils/hooks.js` -> **Severity: 15.408** (Embedded: 0.3038 * Error Risk: 50.7142%)
- `src/lib/moment/constructor.js` -> **Severity: 15.384** (Embedded: 0.195 * Error Risk: 78.8879%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/test/qunit.js` -> **Severity: 4057.7** (Blast Radius: 40.577 * Doc Risk: 100.0%)
- `moment.js` -> **Severity: 3707.61** (Blast Radius: 74.361 * Doc Risk: 49.8596%)
- `src/lib/utils/hooks.js` -> **Severity: 2568.0** (Blast Radius: 25.68 * Doc Risk: 100.0%)
- `src/test/helpers/deprecation-handler.js` -> **Severity: 2257.7** (Blast Radius: 22.577 * Doc Risk: 100.0%)
- `src/test/qunit-locale.js` -> **Severity: 2253.4** (Blast Radius: 22.534 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 28 literal sites + 5 sites through wrappers = 33

- `handleBody` (function, debug_prints, primitive): 3 call sites in 1 files -- `scripts/locales.js`
- `handleCommenters` (function, debug_prints, primitive): 2 call sites in 1 files -- `scripts/locales.js`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 20864 call pairs -- scoped 19.2%, unique 0.0%, ambiguous 0.1%, external 80.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 20713 | 19.3% | 0.0% | 0.1% | 80.7% |
| typescript | 146 | 6.2% | 0.0% | 0.0% | 93.8% |
| shell | 5 | 0.0% | 0.0% | 0.0% | 100.0% |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| benchmark | 12 | 12 | 0 |
| es6-promise | 1 | 1 | 0 |
| load-grunt-tasks | 1 | 1 | 0 |
| node-qunit | 1 | 1 | 0 |
| rollup | 1 | 1 | 0 |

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
