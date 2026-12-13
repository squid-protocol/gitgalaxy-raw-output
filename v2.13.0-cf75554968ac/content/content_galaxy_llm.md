# ARCHITECTURAL_BRIEF: content
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/mdn/content.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 14493 analyzed artifact(s), 7903 LOC.
- **Load-bearing artifact:** `scripts/filecheck/fixtures/html/script.svg` -- 45 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `files/en-us/web/html/reference/global_attributes/index.md` -- pulls in 165 dependencies, the widest assembly point in the scan.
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
| Total Artifacts | 15935 |
| Analyzed Artifacts (Scanned) | 14493 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1442 |
| Total LOC | 7903 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 91.0% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.9326 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.298 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.0472 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 43 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| MARKDOWN | 14245 | 0 | 98.3% |
| XML | 175 | 451 | 1.2% |
| YAML | 42 | 3277 | 0.3% |
| JAVASCRIPT | 18 | 1943 | 0.1% |
| JSON | 9 | 2228 | 0.1% |
| PLAINTEXT | 3 | 1 | 0.0% |
| HTML | 1 | 3 | 0.0% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 14492 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 100%, Declarative / Non-Code 0%, Large Core Modules (2) 0%, Large Core Modules (3) 0%, Callbacks & Closures Files 0%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 130 | 0.9% |
| Unknown | 1 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 14247 | 98.3% |
| Static: Minified & Vendor Opaque Mass | 115 | 0.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1442*

**Composition by Extension & Reason:**
- `.png`: 1165x Excluded (Explicitly Denied Extension: '.png')
- `.jpg`: 126x Excluded (Explicitly Denied Extension: '.jpg')
- `.gif`: 63x Excluded (Explicitly Denied Extension: '.gif')
- `.md`: 14x Excluded (ignored directory: target), 7x Excluded (ignored directory: classes), 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yaml`: 2x Zero-Density Threshold (LOC: 56, Signals: 0), 1x Zero-Density Threshold (LOC: 233, Signals: 0), 1x Zero-Density Threshold (LOC: 85, Signals: 0)
- `.json`: 2x Excluded (ignored directory: .vscode), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Massive Static Asset Blob: 126708 LOC)
- `no_extension`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.txt`: 6x Excluded (ignored directory: .vscode), 1x Excluded (Machine-Generated Source Code Signature: 17495 LOC)
- `.jpeg`: 5x Excluded (Explicitly Denied Extension: '.jpeg')
- `.yml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Zero-Density Threshold (LOC: 122, Signals: 0)
- `.jsonc`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.svg`: 1x Excluded (Static Asset Blob without Intent: 1797 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.5 | 3.6 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 63.7 | 6.0 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.9 | 1.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 1.3 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 64.1 | 1.4 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 4.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 6.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 5.4 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 57.1 | 2.5 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 9.9 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 5 | 3 | 0 | `scripts/analyze-pr-build.js` |
| cleanup | 4 | 3 | 0 | `scripts/filecheck/checker.js` |
| guards | 101 | 32 | 0 | `scripts/analyze-pr-build.js` |
| danger | 59 | 14 | 0 | `scripts/filecheck/checker.js` |
| concurrency | 137 | 15 | 0 | `scripts/analyze-pr-build.js` |
| connectivity | 41 | 21 | 0 | `scripts/utils.js` |
| io | 59 | 13 | 0 | `scripts/content/release-firefox.js` |
| crypto | 1 | 1 | 0 | `scripts/analyze-pr-build.js` |
| ipc | 0 | 0 | 0 | - |
| time | 6 | 2 | 0 | `scripts/analyze-pr-build.js` |
| serialization | 7 | 5 | 0 | `scripts/update-interface-data.js` |
| regex | 60 | 11 | 0 | `scripts/log-url-issues.js` |
| events | 10 | 5 | 0 | `.github/dependabot.yml` |
| tests | 26 | 5 | 0 | `scripts/filecheck/checker.test.js` |
| docs | 82 | 30 | 0 | `scripts/filecheck/checker.js` |
| debt | 156 | 24 | 0 | `.github/workflows/pr-check-lint_content.yml` |
| mutation | 646 | 34 | 0 | `scripts/analyze-pr-build.js` |
| dead_code | 0 | 0 | 0 | - |
| credential | 6 | 1 | 0 | `files/jsondata/L10n-Template.json` |
| threat | 3 | 2 | 0 | `files/en-us/web/http/guides/compression/httpenco1.svg` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `scripts/content/release-firefox.js` (Hits: 10)
- `scripts/filecheck/checker.js` (Hits: 7)
- `scripts/filecheck/checker.test.js` (Hits: 7)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **script.svg** (`scripts/filecheck/fixtures/html/script.svg`) — 45 inbound connections
2. **step.svg** (`files/en-us/web/css/reference/values/easing-function/step.svg`) — 13 inbound connections
3. **values.md** (`tests/front-matter_test_files/values.md`) — 9 inbound connections
4. **env.js** (`scripts/filecheck/env.js`) — 9 inbound connections
5. **test.yml** (`.github/workflows/test.yml`) — 3 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.md** (`files/en-us/web/html/reference/global_attributes/index.md`) — 165 outbound dependencies
2. **index.md** (`files/en-us/web/accessibility/aria/guides/techniques/index.md`) — 115 outbound dependencies
3. **index.md** (`files/en-us/mdn/writing_guidelines/page_structures/page_types/page_type_key/index.md`) — 106 outbound dependencies
4. **index.md** (`files/en-us/web/accessibility/aria/reference/roles/index.md`) — 84 outbound dependencies
5. **index.md** (`files/en-us/web/javascript/guide/language_overview/index.md`) — 81 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `postAboutDangerousContent` **(Many-Argument Workhorses)** (@ `scripts/analyze-pr-build.js`) -> Impact: **77.0** | LOC: 100
  * *Intent:* /** * Constructs a comment reporting any dangerous external URLs. */
- `postAboutFlaws` **(Compute Cores)** (@ `scripts/analyze-pr-build.js`) -> Impact: **47.7** | LOC: 88
  * *Intent:* /** * Constructs a comment reporting document flaws. */
- `checkFile` **(Many-Argument Workhorses)** (@ `scripts/filecheck/checker.js`) -> Impact: **46.4** | LOC: 131
  * *Intent:* /** * Check a single file for naming, type, reference, and compression rules. */
- `analyzePR` **(Many-Argument Workhorses)** (@ `scripts/analyze-pr-build.js`) -> Impact: **41.3** | LOC: 99
  * *Intent:* /** */ /** * Main function to analyze a PR build directory and post (or print) a comment. */
- `checkFrontMatter` **(Many-Argument Workhorses)** (@ `scripts/front-matter_utils.js`) -> Impact: **40.1** | LOC: 74
- `checkCompression` **(Many-Argument Workhorses)** (@ `scripts/filecheck/checker.js`) -> Impact: **35.4** | LOC: 85
  * *Intent:* /** * Compresses an image (if supported) and optionally saves the result, * enforcing size and compression delta constraints. */
- `getDeletedSlugs` **(Callbacks & Closures)** (@ `scripts/log-url-issues.js`) -> Impact: **17.7** | LOC: 43
- `resolveDirectory` **(Callbacks & Closures)** (@ `scripts/front-matter_linter.js`) -> Impact: **16.7** | LOC: 23
- `main` **(I/O & Config Routines)** (@ `scripts/content/release-firefox.js`) -> Impact: **16.3** | LOC: 86
  * *Intent:* /** * Main function */
- `execGit` **(Many-Argument Workhorses)** (@ `scripts/utils.js`) -> Impact: **15.3** | LOC: 26

*Function archetypes referenced above:*
  * **Callbacks & Closures**: built around closures/callbacks (handlers, async continuations)
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `__monolith__` | 8 | 5041.4 | 0.0% | 0.0% |
| `scripts` | 10 | 986.44 | 59.4% | 0.0% |
| `.github/workflows` | 25 | 434.4 | 5.47% | 7.72% |
| `scripts/filecheck` | 6 | 299.94 | 11.15% | 0.0% |
| `files/sidebars` | 14 | 243.8 | 1.04% | 0.0% |
| `tests` | 1 | 113.14 | 0.0% | 0.0% |
| `files/jsondata` | 5 | 104.74 | 0.0% | 0.0% |
| `scripts/content` | 2 | 97.92 | 28.22% | 0.0% |
| `files/en-us/web/api/ui_events/keyboard_event_key_values` | 1 | 93.34 | 0.0% | 0.0% |
| `files/en-us/web/css/guides/flexible_box_layout/basic_concepts` | 8 | 82.5 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/workflows/pr-check_scripts.yml` -> **99.8629%** Exposure
- `.github/workflows/pr-check-lint_content.yml` -> **81.5982%** Exposure
- `.github/ISSUE_TEMPLATE/content-bug.yml` -> **62.2459%** Exposure
- `.github/ISSUE_TEMPLATE/page-report.yml` -> **53.2847%** Exposure
- `.github/workflows/pr-test.yml` -> **11.5811%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `scripts/front-matter_utils.js` -> **99.9998%** Exposure
- `scripts/sort_and_unique_file_lines.js` -> **99.9997%** Exposure
- `scripts/analyze-pr-build.js` -> **99.9829%** Exposure
- `scripts/update-moved-file-links.js` -> **99.8364%** Exposure
- `scripts/log-url-issues.js` -> **99.7159%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `.github/workflows/pr-check_scripts.yml` -> **0** Orphaned Functions | **4** Duplicates
- `.github/workflows/pr-check-lint_content.yml` -> **0** Orphaned Functions | **3** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `41` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `39055` packages imported that bypass the dependency whitelist.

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scripts/analyze-pr-build.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.585)
- **Top Global Matches:** file_cluster_6: 6.585, file_cluster_8: 12.065, file_cluster_4: 13.288
- **Magnitude:** 474.76 | **LOC:** 620 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.068; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (68.6%), Guard Balance (formerly Safety Score) (60.7%)
- **Documentation Coverage:** 20.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `postAboutDangerousContent` **(Many-Argument Workhorses)** (Impact: 77.0)
    * *Intent:* /** * Constructs a comment reporting any dangerous external URLs. */
  * `postAboutFlaws` **(Compute Cores)** (Impact: 47.7)
    * *Intent:* /** * Constructs a comment reporting document flaws. */
  * `analyzePR` **(Many-Argument Workhorses)** (Impact: 41.3)
    * *Intent:* /** */ /** * Main function to analyze a PR build directory and post (or print) a comment. */
  * `getPatchLines` **(Defensive Guards)** (Impact: 12.3)
    * *Intent:* /** * Extracts added (new) lines from patch objects. */
  * `getBuiltDocs` **(Defensive Guards)** (Impact: 10.1)
    * *Intent:* /** * Recursively finds and returns the parsed JSON document objects from all index.json files. */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 46 instances
* *Async & Concurrency (weighted view):* 76
* *State Mutation (weighted view):* 142
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 100`, Structural Keywords (return/def/void/export) `structural_boundaries: 82`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 16`
* *Risk/State:* State Mutation `state_mutation: 50`
* *Architecture:* Async & Concurrency `concurrency: 21`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` rest, node-html-parser, node:crypto, node:fs, promises, node:path, parse-diff, yargs...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scripts/filecheck/checker.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.388)
- **Top Global Matches:** file_cluster_6: 8.388, file_cluster_8: 10.79, file_cluster_4: 15.5
- **Magnitude:** 192.04 | **LOC:** 399 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **19**; blast radius 0.146; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (73.6%), Guard Balance (formerly Safety Score) (52.5%), Complexity Load (formerly Cognitive Load) (28.2%)
- **Documentation Coverage:** 16.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `checkFile` **(Many-Argument Workhorses)** (Impact: 46.4)
    * *Intent:* /** * Check a single file for naming, type, reference, and compression rules. */
  * `checkCompression` **(Many-Argument Workhorses)** (Impact: 35.4)
    * *Intent:* /** * Compresses an image (if supported) and optionally saves the result, * enforcing size and compr...
  * `resolveDirectory` **(Callbacks & Closures)** (Impact: 9.3)
    * *Intent:* /** * Resolve a path to a list of files that should be checked. */
  * `runChecker` **(Callbacks & Closures)** (Impact: 7.1)
    * *Intent:* /** * Run the checker across a set of files or directories. */
  * `formatSize` **(Compute Cores)** (Impact: 4.7)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 46
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 21`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 16`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.146
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000138
  * `Imports (Out-Degree: 3):` constants.js, env.js, utils.js, async, cheerio, cli-progress, fdir, file-type...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tests/front-matter_linter.test.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.737)
- **Top Global Matches:** file_cluster_10: 6.737, file_cluster_15: 7.563, file_cluster_2: 8.188
- **Magnitude:** 113.14 | **LOC:** 117 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.068; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (51.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getPath` **(Parameter Forwarders)** (Impact: 1.6)
  * `getContent` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Async & Concurrency (weighted view):* 96
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 12`
* *Architecture:* File & Network I/O `io: 3`, Async & Concurrency `concurrency: 21`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` front-matter_utils.js, strict, node:fs, node:test, node:url
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scripts/update-moved-file-links.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.421)
- **Top Global Matches:** file_cluster_12: 8.421, file_cluster_10: 8.58, file_cluster_15: 9.007
- **Magnitude:** 98.86 | **LOC:** 146 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.068; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.8%), Complexity Load (formerly Cognitive Load) (90.6%), Guard Balance (formerly Safety Score) (60.3%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `movedFiles` **(Many-Argument Workhorses)** (Impact: 10.9)
    * *Intent:* // convert file paths to slugs
  * `getImageSlug` **(Defensive Guards)** (Impact: 7.6)
    * *Intent:* /** * Try to get slug for an image from file path */
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 7 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 51
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 12`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` utils.js, promises, node:path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scripts/content/release-firefox.js` (JAVASCRIPT | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.267)
- **Top Global Matches:** file_cluster_15: 7.267, file_cluster_11: 7.965, file_cluster_2: 8.816
- **Magnitude:** 96.24 | **LOC:** 282 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.068; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (68.2%), Complexity Load (formerly Cognitive Load) (56.4%), Guard Balance (formerly Safety Score) (51.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 16.3)
    * *Intent:* /** * Main function */
  * `updateReleaseNotes` **(Many-Argument Workhorses)** (Impact: 7.5)
    * *Intent:* /** * Update a release notes file with new status and date */
  * `deactivatePreviousStable` **(Defensive Guards)** (Impact: 2.9)
    * *Intent:* /** * Remove active status from a previous stable release */
  * `createNightlyPage` **(Parameter Forwarders)** (Impact: 2.5)
    * *Intent:* /** * Create a new Nightly release notes page */
  * `formatDate` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* /** * Format date for front matter */
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 46
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 12`
* *Architecture:* File & Network I/O `io: 10`, Async & Concurrency `concurrency: 21`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` promises, node:path, node:url
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `files/en-us/web/api/ui_events/keyboard_event_key_values/index.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 93.34 | **LOC:** 4667 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.068; role: Isolated/Orphan
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` key
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scripts/front-matter_utils.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.197)
- **Top Global Matches:** file_cluster_8: 9.197, file_cluster_6: 10.586, file_cluster_4: 18.218
- **Magnitude:** 92.14 | **LOC:** 101 | **CtrlFlow:** 23.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 0.184; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.0%), Concurrency Surface (formerly Concurrency) (97.6%), Guard Balance (formerly Safety Score) (63.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `checkFrontMatter` **(Many-Argument Workhorses)** (Impact: 40.1)
  * `areAttributesInOrder` **(Callbacks & Closures)** (Impact: 2.0)
  * `getAjvValidator` **(Parameter Forwarders)** (Impact: 1.7)
  * `getRelativePath` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 8
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 12`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.184
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000138
  * `Imports (Out-Degree: 0):` better-ajv-errors, ajv, ajv-formats, gray-matter, promises, node:path, prettier, yaml
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `scripts/front-matter_linter.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.7)
- **Top Global Matches:** file_cluster_9: 7.7, file_cluster_10: 12.664, file_cluster_15: 13.23
- **Magnitude:** 80.16 | **LOC:** 125 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.068; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (95.9%), Complexity Load (formerly Cognitive Load) (92.0%), Guard Balance (formerly Safety Score) (54.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolveDirectory` **(Callbacks & Closures)** (Impact: 16.7)
  * `lintFrontMatter` **(Defensive Guards)** (Impact: 14.3)
    * *Intent:* // lint front matter
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 32
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* Async & Concurrency `concurrency: 12`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` front-matter_utils.js, async, cli-progress, fdir, promises, node:os, node:path, yargs...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scripts/log-url-issues.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.413)
- **Top Global Matches:** file_cluster_10: 8.413, file_cluster_9: 9.007, file_cluster_15: 9.415
- **Magnitude:** 79.68 | **LOC:** 219 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.068; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Guard Balance (formerly Safety Score) (57.8%), Complexity Load (formerly Cognitive Load) (36.2%), Concurrency Surface (formerly Concurrency) (16.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getDeletedSlugs` **(Callbacks & Closures)** (Impact: 17.7)
  * `getFragmentDetails` **(Callbacks & Closures)** (Impact: 12.6)
  * `getFileAnchors` **(Callbacks & Closures)** (Impact: 3.4)
  * `getFileContent` **(Parameter Forwarders)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 12 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 4`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 14`
* *Architecture:* File & Network I/O `io: 4`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` utils.js, node:fs
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `.github/workflows/pr-check-lint_content.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.243)
- **Top Global Matches:** file_cluster_11: 7.243, file_cluster_2: 7.287, file_cluster_15: 7.554
- **Magnitude:** 78.36 | **LOC:** 228 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 42.9%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.068; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (82.3%), Debt Markers (formerly Tech Debt) (81.6%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (57.1%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Fail if any issues pending` **(I/O & Config Routines)** (Impact: 12.9)
  * `Collect artifact files` **(I/O & Config Routines)** (Impact: 5.8)
  * `Get changed files` **(I/O & Config Routines)** (Impact: 5.3)
  * `Diff` **(I/O & Config Routines)** (Impact: 4.5)
  * `Check CRLF line endings` **(I/O & Config Routines)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 8`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` checkout@de0fac2e4500dabe0009e67214ff5f5447ce83dd, setup-node@53b83947a5a98c8d113130e565377fae1a50d02f, upload-artifact@bbbca2ddaa5d8feaa63e36b76fdaad77386f024f
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `files/en-us/web/api/ui_events/keyboard_event_code_values/index.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 67.08 | **LOC:** 3354 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `files/en-us/web/api/keyboardevent/keycode/index.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 66.06 | **LOC:** 3303 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `scripts/utils.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.901)
- **Top Global Matches:** file_cluster_15: 6.901, file_cluster_10: 7.588, file_cluster_11: 8.052
- **Magnitude:** 55.82 | **LOC:** 92 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 0.184; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (78.3%), Connectivity (formerly Api Exposure) (64.1%), Guard Balance (formerly Safety Score) (53.6%), Concurrency Surface (formerly Concurrency) (39.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `execGit` **(Many-Argument Workhorses)** (Impact: 15.3)
  * `getLocations` **(Callbacks & Closures)** (Impact: 9.9)
    * *Intent:* /* * Returns locations (line and column numbers) of 'searchValue' in the given 'content'. */
  * `walkSync` **(Compute Cores)** (Impact: 6.2)
  * `stringToFragment` **(Parameter Forwarders)** (Impact: 3.2)
    * *Intent:* /* * Convert Markdown header into URL slug. */
  * `isImagePath` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.184
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000138
  * `Imports (Out-Degree: 0):` node:child_process, promises, node:path
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `scripts/update-interface-data.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.043)
- **Top Global Matches:** file_cluster_10: 6.043, file_cluster_2: 7.528, file_cluster_13: 8.35
- **Magnitude:** 50.6 | **LOC:** 36 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.068; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (99.5%), Mutation Surface (formerly State Flux) (69.0%), Guard Balance (formerly Safety Score) (57.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 31
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 2`
* *Architecture:* File & Network I/O `io: 4`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` promises, node:path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `.github/workflows/pr-review-companion.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.585)
- **Top Global Matches:** file_cluster_2: 6.585, file_cluster_15: 7.21, file_cluster_17: 7.281
- **Magnitude:** 42.32 | **LOC:** 173 | **CtrlFlow:** 11.0% | **Authorship Centralization:** 85.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.068; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (87.9%), Guard Balance (formerly Safety Score) (55.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (47.4%), Complexity Load (formerly Cognitive Load) (17.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Mark status as success` **(I/O & Config Routines)** (Impact: 3.5)
  * `Mark status as failure` **(I/O & Config Routines)** (Impact: 3.5)
  * `Check for artifacts` **(I/O & Config Routines)** (Impact: 3.2)
  * `Analyze PR build` **(I/O & Config Routines)** (Impact: 2.9)
  * `Mark status as pending` **(I/O & Config Routines)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* Async & Concurrency `concurrency: 1`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` checkout@de0fac2e4500dabe0009e67214ff5f5447ce83dd, download-artifact@3e5f45b2cfb9172054b4087a40e8e0b5a5461e7c, setup-node@53b83947a5a98c8d113130e565377fae1a50d02f, auth@7c6bc770dae815cd3e89ee6cdf493a5fab2cc093, setup-gcloud@aa5489c8933f4cc7a4f7d45035b3b1440c9c10db, upload-cloud-storage@6397bd7208e18d13ba2619ee21b9873edc94427a
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `files/en-us/learn_web_development/extensions/forms/how_to_build_custom_form_controls/index.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 41.22 | **LOC:** 2061 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.068; role: Isolated/Orphan
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Advanced_form_styling, Example_1, Example_2, Example_3, Example_4, Example_5, tabIndex, ARIA...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `.github/workflows/pr-test.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.222)
- **Top Global Matches:** file_cluster_11: 7.222, file_cluster_2: 7.82, file_cluster_15: 7.829
- **Magnitude:** 41.14 | **LOC:** 172 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 83.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.068; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.3%), Guard Balance (formerly Safety Score) (56.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (40.0%), Complexity Load (formerly Cognitive Load) (19.3%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Get changed files` **(I/O & Config Routines)** (Impact: 12.2)
  * `run` **(I/O & Config Routines)** (Impact: 3.0)
  * `Check changed files` **(I/O & Config Routines)** (Impact: 2.5)
  * `Install` **(Interface Declarations)** (Impact: 2.2)
  * `Show final disk usage size of build` **(I/O & Config Routines)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` checkout@de0fac2e4500dabe0009e67214ff5f5447ce83dd, setup-node@53b83947a5a98c8d113130e565377fae1a50d02f, upload-artifact@bbbca2ddaa5d8feaa63e36b76fdaad77386f024f
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `files/en-us/web/media/guides/formats/video_codecs/index.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 38.66 | **LOC:** 1933 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.068; role: Isolated/Orphan
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` MediaStream_Recording_API, WebRTC_API, Audio_codecs, Containers, Support_issues, WebRTC_codecs, contouring-effect.jpg, mosquito-effect-sm.png...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `.github/workflows/pr-reviewdog.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 7.029)
- **Top Global Matches:** file_cluster_2: 7.029, file_cluster_12: 7.564, file_cluster_15: 7.681
- **Magnitude:** 38.28 | **LOC:** 135 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.068; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.5%), Guard Balance (formerly Safety Score) (56.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.0%), Complexity Load (formerly Cognitive Load) (14.5%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Add PR review with comments for errors in markdownlint output` **(I/O & Config Routines)** (Impact: 4.8)
  * `Check for artifact` **(I/O & Config Routines)** (Impact: 4.2)
  * `Add PR review with suggested changes using `git diff` output` **(I/O & Config Routines)** (Impact: 3.9)
  * `Mark status as success` **(I/O & Config Routines)** (Impact: 2.5)
  * `Mark status as failure` **(I/O & Config Routines)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 7`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` checkout@de0fac2e4500dabe0009e67214ff5f5447ce83dd, download-artifact@3e5f45b2cfb9172054b4087a40e8e0b5a5461e7c, action-setup@d8a7baabd7f3e8544ee4dbde3ee41d0011c3a93f
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `files/en-us/web/api/webgl_api/webgl_model_view_projection/index.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 34.06 | **LOC:** 1703 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.068; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` WebGL_API, Matrix_math_for_the_web, camera_view_frustum.svg, clip_space_graph.svg, fullcamerafov.svg, part4.png
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `.github/workflows/pr-check_scripts.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.578)
- **Top Global Matches:** file_cluster_11: 6.578, file_cluster_15: 7.929, file_cluster_2: 8.177
- **Magnitude:** 29.8 | **LOC:** 145 | **CtrlFlow:** 2.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.068; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.9%), Guard Balance (formerly Safety Score) (52.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (26.7%), Mutation Surface (formerly State Flux) (11.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Debug server's stdout and stderr if tests failed` **(I/O & Config Routines)** (Impact: 3.4)
  * `Wait for Rari (localhost:8083)` **(I/O & Config Routines)** (Impact: 2.1)
  * `Test Fred (localhost:5042)` **(I/O & Config Routines)** (Impact: 1.3)
  * `npm ci` **(Interface Declarations)** (Impact: 1.2)
  * `npm ci` **(Interface Declarations)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 1`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` checkout@de0fac2e4500dabe0009e67214ff5f5447ce83dd, setup-node@53b83947a5a98c8d113130e565377fae1a50d02f
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `files/en-us/learn_web_development/extensions/forms/ui_pseudo-classes/index.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 29.76 | **LOC:** 1488 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 0.068; role: Isolated/Orphan
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Handling_conflicts, Advanced_form_styling, Form_validation, change_event, Generated_content, Selectors, appearance, Constraint_validation...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `files/en-us/mozilla/add-ons/webextensions/manifest.json/theme/index.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 29.52 | **LOC:** 1476 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.068; role: Isolated/Orphan
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` color_value, theme.png
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `files/en-us/web/html/reference/attributes/index.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 29.36 | **LOC:** 1468 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.068; role: Isolated/Orphan
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.068
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Events, click_event, Elements, Functions
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `.github/workflows/pr-check-lint_content.yml` (YAML) | Magnitude: 78.36 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 183), Print / Console Output (debug_prints: 37), Global State (globals: 33), Branches & Conditionals (branch: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `scripts/update-moved-file-links.js` (JAVASCRIPT) | Magnitude: 98.86 | Delta: **0.159** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Variable Declarations (core_var_decl: 24), Branches & Conditionals (branch: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `.github/workflows/pr-labeler.yml` (YAML) | Magnitude: 15.82 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Calls & Signatures With Arguments (args: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Documentation Blocks (doc: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `.github/workflows/new-issues.yml` (YAML) | Magnitude: 16.34 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Branches & Conditionals (branch: 1)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `.github/workflows/pr-check-lint_content.yml` -> Churn: **57.09%** | Cog Load: 18.8517% | Debt: 81.5982%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `scripts/analyze-pr-build.js` -> **Claas Augner** (100.0% isolated ownership) | Magnitude: 474.76
- `scripts/front-matter_linter.js` -> **Claas Augner** (100.0% isolated ownership) | Magnitude: 80.16

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `scripts/filecheck/utils.js` -> **Severity: 0.021** (Embedded: 0.0004 * Error Risk: 51.4282%)
- `scripts/front-matter_utils.js` -> **Severity: 0.009** (Embedded: 0.0001 * Error Risk: 63.6626%)
- `scripts/filecheck/checker.js` -> **Severity: 0.007** (Embedded: 0.0001 * Error Risk: 52.5299%)
- `scripts/utils.js` -> **Severity: 0.007** (Embedded: 0.0001 * Error Risk: 53.6394%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `scripts/filecheck/utils.js` -> **Severity: 55.0** (Blast Radius: 0.55 * Doc Risk: 100.0%)
- `scripts/front-matter_utils.js` -> **Severity: 18.4** (Blast Radius: 0.184 * Doc Risk: 100.0%)
- `scripts/utils.js` -> **Severity: 18.4** (Blast Radius: 0.184 * Doc Risk: 100.0%)
- `scripts/front-matter_linter.js` -> **Severity: 6.8** (Blast Radius: 0.068 * Doc Risk: 100.0%)
- `scripts/log-url-issues.js` -> **Severity: 6.8** (Blast Radius: 0.068 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 498 call pairs -- scoped 13.3%, unique 0.0%, ambiguous 0.8%, external 85.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 498 | 13.3% | 0.0% | 0.8% | 85.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 29 source files by call graph, 0 headers by include count, 14464 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `scripts/filecheck/checker.js` | 4 | 4 | 6 |
| `scripts/filecheck/utils.js` | 2 | 0 | 0 |
| `scripts/front-matter_utils.js` | 2 | 1 | 1 |
| `scripts/utils.js` | 2 | 4 | 4 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| yargs | 3 | 6 | 0 |
| cli-progress | 2 | 2 | 0 |
| fdir | 2 | 2 | 0 |
| @apideck/better-ajv-errors | 1 | 1 | 0 |
| @mdn/fred | 1 | 1 | 0 |
| @octokit/rest | 1 | 1 | 0 |
| ajv | 1 | 1 | 0 |
| ajv-formats | 1 | 1 | 0 |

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
