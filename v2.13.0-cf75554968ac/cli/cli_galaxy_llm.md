# ARCHITECTURAL_BRIEF: cli
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/npm/cli.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 399 analyzed artifact(s), 79113 LOC.
- **Load-bearing artifact:** `test/fixtures/mock-npm.js` -- 89 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `docs/lib/content/using-npm/scripts.md` -- pulls in 17 dependencies, the widest assembly point in the scan.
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
| Total Artifacts | 6752 |
| Analyzed Artifacts (Scanned) | 399 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 6353 |
| Total LOC | 79113 |
| Volatility Index | 0.003 |
| % Scanned of codebase = | 5.9% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6634 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1967 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.5251 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 46 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 301 | 71949 | 75.4% |
| YAML | 32 | 3877 | 8.0% |
| MARKDOWN | 23 | 0 | 5.8% |
| HTML | 11 | 851 | 2.8% |
| PLAINTEXT | 10 | 1 | 2.5% |
| JSON | 10 | 2063 | 2.5% |
| SHELL | 7 | 257 | 1.8% |
| BATCH | 3 | 35 | 0.8% |
| POWERSHELL | 2 | 80 | 0.5% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 398 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Callbacks & Closures Files 25%, Data / Markup / Trivial 25%, Declarative / Non-Code 20%, Compute Cores Files 8%, Large Core Modules (2) 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 366 | 91.7% |
| Unknown | 1 | 0.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 32 | 8.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 6353*

**Composition by Extension & Reason:**
- `.json`: 3743x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 194x Excluded (ignored directory: node_modules), 1x Excluded (Massive Static Asset Blob: 14810 LOC)
- `.js`: 767x Excluded (ignored directory: node_modules), 343x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 1497 LOC)
- `.tgz`: 783x Excluded (Explicitly Denied Extension: '.tgz')
- `.md`: 90x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 50x Excluded (ignored directory: node_modules), 3x Excluded (Machine-Generated Source Code Signature: 22 LOC)
- `no_extension`: 109x Excluded (ignored directory: node_modules), 52x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.py`: 58x Excluded (ignored directory: node_modules)
- `.cjs`: 35x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Excluded (ignored directory: node_modules), 1x Zero-Density Threshold (LOC: 59, Signals: 0)
- `.mjs`: 5x Excluded (ignored directory: node_modules)
- `.lock`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cmd`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: node_modules)
- `.sh`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: node_modules)
- `.txt`: 2x Excluded (ignored directory: node_modules)
- `.cc`: 2x Excluded (ignored directory: node_modules)
- `.cts`: 2x Excluded (ignored directory: node_modules)
- `.mts`: 2x Excluded (ignored directory: node_modules)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 26.4 | 8.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 87.2 | 38.3 | 50.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 12.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 9.8 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 70.8 | 7.8 | 0.7 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 53.3 | 76.9 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 30.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 7.8 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.7 | 0.2 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 63.0 | 6.4 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 67.3 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 1.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 34 | 16 | 0 | `lib/commands/ls.js` |
| cleanup | 24 | 16 | 0 | `lib/commands/cache.js` |
| guards | 562 | 124 | 5 | `lib/commands/outdated.js` |
| danger | 440 | 130 | 4 | `lib/utils/completion.sh` |
| concurrency | 6439 | 219 | 47 | `test/lib/commands/ls.js` |
| connectivity | 474 | 198 | 2 | `scripts/template-oss/node-integration-yml.hbs` |
| io | 335 | 57 | 2 | `test/lib/commands/cache.js` |
| crypto | 2 | 2 | 0 | `lib/utils/sbom-cyclonedx.js` |
| ipc | 0 | 0 | 0 | - |
| time | 53 | 21 | 0 | `test/lib/commands/token.js` |
| serialization | 1130 | 97 | 5 | `test/lib/commands/ls.js` |
| regex | 3940 | 190 | 27 | `test/lib/commands/ls.js` |
| events | 127 | 43 | 1 | `test/lib/commands/publish.js` |
| tests | 246 | 63 | 1 | `test/lib/utils/reify-finish.js` |
| docs | 236 | 39 | 0 | `docs/lib/content/nav.yml` |
| debt | 479 | 103 | 3 | `.github/workflows/node-integration.yml` |
| mutation | 9774 | 313 | 66 | `test/lib/commands/audit.js` |
| dead_code | 119 | 79 | 1 | `lib/commands/fund.js` |
| credential | 73 | 14 | 0 | `test/lib/commands/ls.js` |
| threat | 1 | 1 | 0 | `lib/cli/entry.js` |
| ml_ai | 7 | 2 | 0 | `docs/lib/template.html` |
| ui | 5 | 1 | 0 | `docs/lib/transform-html.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `test/lib/commands/cache.js` (Hits: 64)
- `test/lib/commands/rebuild.js` (Hits: 20)
- `docs/lib/build.js` (Hits: 18)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **mock-npm.js** (`test/fixtures/mock-npm.js`) — 89 inbound connections
2. **base-cmd.js** (`lib/base-cmd.js`) — 49 inbound connections
3. **index.js** (`mock-registry/lib/index.js`) — 31 inbound connections
4. **clean-snapshot.js** (`test/fixtures/clean-snapshot.js`) — 23 inbound connections
5. **tmock.js** (`test/fixtures/tmock.js`) — 21 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **scripts.md** (`docs/lib/content/using-npm/scripts.md`) — 17 outbound dependencies
2. **npm.js** (`lib/npm.js`) — 17 outbound dependencies
3. **package-json.md** (`docs/lib/content/configuring-npm/package-json.md`) — 15 outbound dependencies
4. **publish.js** (`lib/commands/publish.js`) — 15 outbound dependencies
5. **cache.js** (`lib/commands/cache.js`) — 14 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `errorMessage` **(Many-Argument Workhorses)** (@ `lib/utils/error-message.js`) -> Impact: **169.0** | LOC: 367
- `prettyView` **(Many-Argument Workhorses)** (@ `lib/commands/view.js`) -> Impact: **64.5** | LOC: 112
- `exec` **(Compute Cores)** (@ `lib/commands/ls.js`) -> Impact: **61.8** | LOC: 162
- `publish` **(Many-Argument Workhorses)** (@ `lib/commands/publish.js`) -> Impact: **60.8** | LOC: 142
- `toCyclonedxItem` **(Defensive Guards)** (@ `lib/utils/sbom-cyclonedx.js`) -> Impact: **55.1** | LOC: 98
- `getUsage` **(Many-Argument Workhorses)** (@ `lib/base-cmd.js`) -> Impact: **54.0** | LOC: 111
- `exec` **(Many-Argument Workhorses)** (@ `lib/commands/unpublish.js`) -> Impact: **51.1** | LOC: 87
- `setKeys` **(Defensive Guards)** (@ `lib/utils/queryable.js`) -> Impact: **51.0** | LOC: 84
- `exports` **(Callbacks & Closures)** (@ `smoke-tests/test/fixtures/setup.js`) -> Impact: **46.0** | LOC: 193
- `execCommandClass` **(Many-Argument Workhorses)** (@ `lib/npm.js`) -> Impact: **44.1** | LOC: 82
  * *Intent:* // Unified command execution for both top-level commands and subcommands // Supports n-depth subcommands, workspaces, and definitions

*Function archetypes referenced above:*
  * **Callbacks & Closures**: built around closures/callbacks (handlers, async continuations)
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `test/lib/commands` | 67 | 7287.72 | 14.53% | 0.0% |
| `lib/commands` | 67 | 6161.72 | 51.37% | 33.77% |
| `__monolith__` | 13 | 5134.98 | 4.5% | 0.0% |
| `lib/utils` | 35 | 2803.22 | 44.93% | 4.62% |
| `test/lib/utils` | 21 | 1390.78 | 37.65% | 0.0% |
| `lib` | 7 | 888.02 | 50.98% | 12.21% |
| `scripts` | 13 | 834.32 | 51.02% | 4.3% |
| `test/lib` | 8 | 825.04 | 31.66% | 0.0% |
| `.github/workflows` | 25 | 657.62 | 3.89% | 75.74% |
| `docs/lib` | 5 | 610.16 | 56.22% | 2.72% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/workflows/ci.yml` -> **100.0%** Exposure
- `.github/workflows/ci-npmcli-docs.yml` -> **99.9999%** Exposure
- `.github/workflows/ci-libnpmaccess.yml` -> **99.9997%** Exposure
- `.github/workflows/ci-libnpmdiff.yml` -> **99.9997%** Exposure
- `.github/workflows/ci-libnpmexec.yml` -> **99.9997%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `bin/npm` -> **100.0%** Exposure
- `bin/npx` -> **100.0%** Exposure
- `lib/utils/completion.sh` -> **100.0%** Exposure
- `scripts/smoke-tests.sh` -> **100.0%** Exposure
- `docs/lib/check-nav.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test/lib/commands/profile.js` -> **2** Orphaned Functions | **42** Duplicates
- `.github/workflows/ci.yml` -> **0** Orphaned Functions | **20** Duplicates
- `test/lib/base-cmd.js` -> **0** Orphaned Functions | **16** Duplicates
- `.github/workflows/ci-release.yml` -> **0** Orphaned Functions | **13** Duplicates
- `.github/workflows/ci-npmcli-docs.yml` -> **0** Orphaned Functions | **10** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `mock-registry/lib/provenance.js` -> **99.9989%** Exposure
- `mock-registry/lib/index.js` -> **99.9943%** Exposure
- `test/lib/commands/publish.js` -> **99.2179%** Exposure
- `test/lib/utils/display.js` -> **61.0229%** Exposure
- `test/lib/commands/token.js` -> **29.3829%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `932` packages imported that bypass the dependency whitelist.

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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/lib/commands/unpublish.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.002)
- **Top Global Matches:** file_cluster_10: 5.002, file_cluster_2: 5.614, file_cluster_17: 6.704
- **Magnitude:** 565.5 | **LOC:** 654 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 1.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (50.4%), Complexity Load (formerly Cognitive Load) (19.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (9.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Async & Concurrency (weighted view):* 122
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Async & Concurrency `concurrency: 102`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` mock-npm, mock-registry, tap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/lib/commands/profile.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.32)
- **Top Global Matches:** file_cluster_10: 7.32, file_cluster_11: 8.003, file_cluster_15: 8.354
- **Magnitude:** 544.74 | **LOC:** 1160 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (51.5%), Complexity Load (formerly Cognitive Load) (48.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `password` **(Compute Cores)** (Impact: 12.0)
  * `set` **(Compute Cores)** (Impact: 10.7)
  * `password` **(Compute Cores)** (Impact: 10.6)
  * `mockProfile` **(Callbacks & Closures)** (Impact: 9.0)
  * `set` **(I/O & Config Routines)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 26 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 345
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 242`, Calls & Signatures With Arguments `args: 136`, Function Declarations `func_start: 77`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 16`, FIXME / HACK Markers `fragile_debt: 5`, Duplicated Logic `duplicate_logic: 42`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Async & Concurrency `concurrency: 215`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` mock-npm, tmock, node:util, tap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/lib/commands/ls.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.893)
- **Top Global Matches:** file_cluster_10: 6.893, file_cluster_2: 7.844, file_cluster_15: 8.32
- **Magnitude:** 526.88 | **LOC:** 5408 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (97.0%), Guard Balance (formerly Safety Score) (50.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.1%), Connectivity (formerly Api Exposure) (9.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `redactCwdObj` **(Callbacks & Closures)** (Impact: 7.7)
  * `mock` **(Many-Argument Workhorses)** (Impact: 7.0)
  * `mock` **(Many-Argument Workhorses)** (Impact: 6.7)
  * `mockWorkspaces` **(Many-Argument Workhorses)** (Impact: 5.5)
  * `mockLs` **(Callbacks & Closures)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 407`, Calls & Signatures With Arguments `args: 152`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 2`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 382`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Locks & Synchronization `sync_locks: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` clean-snapshot, mock-npm.js, node:fs, node:path, tap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/commands/ls.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.92)
- **Top Global Matches:** file_cluster_6: 7.92, file_cluster_4: 8.288, file_cluster_15: 15.043
- **Magnitude:** 501.0 | **LOC:** 589 | **CtrlFlow:** 28.5% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 2.762; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (92.1%), Complexity Load (formerly Cognitive Load) (84.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exec` **(Compute Cores)** (Impact: 61.8)
  * `getHumanOutputItem` **(Compute Cores)** (Impact: 41.2)
  * `getJsonOutputItem` **(Compute Cores)** (Impact: 37.6)
  * `filterBySelectedWorkspaces` **(Compute Cores)** (Impact: 18.2)
  * `mapEdgesToNodes` **(Compute Cores)** (Impact: 14.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 53 instances
* *Async & Concurrency (weighted view):* 27
* *State Mutation (weighted view):* 164
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 58`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.762
  * `Betweenness (structural):` 5.4e-05 | `Closeness (structural):` 0.004878
  * `Imports (Out-Degree: 2):` arborist-cmd.js, installed-deep.js, string-locale-compare, arborist, archy, node:path, npm-package-arg, proc-log...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `mock-registry/lib/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.719)
- **Top Global Matches:** file_cluster_15: 6.719, file_cluster_12: 6.914, file_cluster_10: 7.132
- **Magnitude:** 465.62 | **LOC:** 674 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **31** in-repo importer(s); it depends on **8**; blast radius 30.786; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (98.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 97.3684% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tnock` **(Defensive Guards)** (Impact: 22.2)
  * `publish` **(Compute Cores)** (Impact: 13.0)
  * `mocks` **(Callbacks & Closures)** (Impact: 12.7)
    * *Intent:* // Used in Arborist to mock the registry from fixture data on disk // Will eat up all GET requests t...
  * `noMatch` **(Defensive Guards)** (Impact: 12.3)
  * `putPackagePayload` **(Defensive Guards)** (Impact: 11.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 43 instances
* *Async & Concurrency (weighted view):* 49
* *State Mutation (weighted view):* 154
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 68`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 28`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 30.786
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.143143
  * `Imports (Out-Degree: 0):` arborist, json-stringify-safe, nock, node:fs, promises, node:path, npm-package-arg, pacote
  * `Imported By (In-Degree: 31):` (Excluded from Brief to save tokens)

### `lib/utils/error-message.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.716)
- **Top Global Matches:** file_cluster_8: 6.716, file_cluster_6: 17.514, file_cluster_3: 19.723
- **Magnitude:** 450.7 | **LOC:** 454 | **CtrlFlow:** 24.9% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **9**; blast radius 4.793; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.7%), Guard Balance (formerly Safety Score) (75.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `errorMessage` **(Many-Argument Workhorses)** (Impact: 169.0)
  * `getError` **(Defensive Guards)** (Impact: 18.9)
  * `getExitCodeFromError` **(Defensive Guards)** (Impact: 6.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 78 instances
* *State Mutation (weighted view):* 248
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 92`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.793
  * `Betweenness (structural):` 0.001346 | `Closeness (structural):` 0.090344
  * `Imports (Out-Degree: 2):` did-you-mean.js, explain-eresolve.js, redact, node:fs, node:path, node:util, parse-conflict-json, proc-log...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `lib/commands/view.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.226)
- **Top Global Matches:** file_cluster_6: 7.226, file_cluster_4: 9.343, file_cluster_9: 15.968
- **Magnitude:** 400.76 | **LOC:** 489 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 66.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 1.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (91.3%), Complexity Load (formerly Cognitive Load) (83.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prettyView` **(Many-Argument Workhorses)** (Impact: 64.5)
  * `packageOutput` **(Compute Cores)** (Impact: 32.3)
  * `getData` **(Many-Argument Workhorses)** (Impact: 24.3)
  * `viewPackage` **(Compute Cores)** (Impact: 23.4)
  * `cleanup` **(Compute Cores)** (Impact: 20.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 46 instances
* *Async & Concurrency (weighted view):* 23
* *State Mutation (weighted view):* 141
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 49`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` base-cmd.js, error-message.js, format-bytes.js, output-error.js, queryable.js, json-parse-even-better-errors, promises, node:path...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/base-cmd.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.799)
- **Top Global Matches:** file_cluster_6: 6.799, file_cluster_4: 12.414, file_cluster_8: 13.587
- **Magnitude:** 351.0 | **LOC:** 436 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **49** in-repo importer(s); it depends on **8**; blast radius 46.026; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getUsage` **(Many-Argument Workhorses)** (Impact: 54.0)
  * `validateFlags` **(Many-Argument Workhorses)** (Impact: 39.0)
    * *Intent:* // Validate flags and throw errors for unknown flags or unexpected positionals
  * `flags` **(Compute Cores)** (Impact: 36.8)
  * `checkExpected` **(Compute Cores)** (Impact: 12.1)
    * *Intent:* // Compare the number of entries with what was expected
  * `checkDevEngines` **(Callbacks & Closures)** (Impact: 8.8)
    * *Intent:* // Checks the devEngines entry in the package.json at this.localPrefix
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 49 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 151
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 53`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 46.026
  * `Betweenness (structural):` 0.000977 | `Closeness (structural):` 0.137997
  * `Imports (Out-Degree: 2):` cmd-list, get-workspaces.js, definitions, package-json, node:path, nopt, npm-install-checks, proc-log
  * `Imported By (In-Degree: 49):` (Excluded from Brief to save tokens)

### `lib/commands/cache.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.231)
- **Top Global Matches:** file_cluster_9: 6.231, file_cluster_15: 9.785, file_cluster_16: 10.379
- **Magnitude:** 344.48 | **LOC:** 364 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 66.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 1.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (98.7%), Mutation Surface (formerly State Flux) (85.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `searchCachePackage` **(Many-Argument Workhorses)** (Impact: 28.6)
  * `npxInfo` **(Compute Cores)** (Impact: 22.3)
  * `exec` **(Compute Cores)** (Impact: 16.4)
  * `completion` **(Compute Cores)** (Impact: 10.6)
  * `ls` **(Callbacks & Closures)** (Impact: 9.6)
    * *Intent:* // npm cache ls [<spec> ...]
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 26 instances
* *Async & Concurrency (weighted view):* 117
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 29`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 42`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` base-cmd.js, string-locale-compare, arborist, package-json, abbrev, cacache, json-parse-even-better-errors, promises...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/commands/config.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.529)
- **Top Global Matches:** file_cluster_4: 7.529, file_cluster_9: 10.762, file_cluster_10: 11.203
- **Magnitude:** 325.92 | **LOC:** 415 | **CtrlFlow:** 22.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 1.902; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `completion` **(Compute Cores)** (Impact: 23.1)
  * `list` **(I/O & Config Routines)** (Impact: 19.8)
  * `exec` **(Compute Cores)** (Impact: 19.7)
  * `set` **(Compute Cores)** (Impact: 14.3)
  * `isProtected` **(Compute Cores)** (Impact: 12.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 33 instances
* *Async & Concurrency (weighted view):* 83
* *State Mutation (weighted view):* 102
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 36`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 28`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.902
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004878
  * `Imports (Out-Degree: 1):` base-cmd.js, string-locale-compare, definitions, package-json, redact, ini, node:child_process, promises...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `test/lib/commands/audit.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.623)
- **Top Global Matches:** file_cluster_10: 6.623, file_cluster_15: 7.788, file_cluster_2: 7.801
- **Magnitude:** 318.06 | **LOC:** 2241 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (50.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (27.0%), Complexity Load (formerly Cognitive Load) (9.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `manifestWithValidSigs` **(I/O & Config Routines)** (Impact: 2.5)
  * `manifestWithInvalidSigs` **(I/O & Config Routines)** (Impact: 2.4)
  * `manifestWithValidAttestations` **(Parameter Forwarders)** (Impact: 2.2)
  * `manifestWithMultipleValidAttestations` **(Parameter Forwarders)** (Impact: 2.2)
  * `manifestWithoutSigs` **(Parameter Forwarders)** (Impact: 1.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 247`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 3`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 14`, Async & Concurrency `concurrency: 256`, Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` mock-npm, mock-registry, repo-mock, node:fs, node:path, node:zlib, tap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/lib/cli/exit-handler.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.337)
- **Top Global Matches:** file_cluster_10: 6.337, file_cluster_15: 8.257, file_cluster_2: 9.355
- **Magnitude:** 298.94 | **LOC:** 739 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 1.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (52.0%), Complexity Load (formerly Cognitive Load) (45.3%), Connectivity (formerly Api Exposure) (33.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mockExitHandler` **(Callbacks & Closures)** (Impact: 21.4)
  * `err` **(Compute Cores)** (Impact: 8.6)
    * *Intent:* // Create errors with properties to be used in tests
  * `exitHandler` **(Callbacks & Closures)** (Impact: 7.6)
    * *Intent:* // Make it async to make testing ergonomics a little easier so we don't need // to t.plan() every te...
  * `formatSnapshot` **(Defensive Guards)** (Impact: 4.6)
  * `writeFileSync` **(Callbacks & Closures)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 175
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 158`, Calls & Signatures With Arguments `args: 72`, Function Declarations `func_start: 22`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 12`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 115`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` exec.js, error-message.js, package.json, clean-snapshot, mock-npm, tmock, mock-globals, fs-minipass...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/lib/npm.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.136)
- **Top Global Matches:** file_cluster_10: 6.136, file_cluster_2: 8.507, file_cluster_13: 8.983
- **Magnitude:** 290.04 | **LOC:** 789 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 1.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (51.6%), Complexity Load (formerly Cognitive Load) (40.6%), Connectivity (formerly Api Exposure) (14.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exec` **(State Mutators)** (Impact: 2.0)
  * `execWorkspaces` **(State Mutators)** (Impact: 2.0)
  * `globals` **(Callbacks & Closures)** (Impact: 1.8)
  * `config` **(Callbacks & Closures)** (Impact: 1.6)
  * `cleanSnapshot` **(Callbacks & Closures)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 22 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 237
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 149`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 21`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 127`, Imports & Includes `import: 12`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` base-cmd.js, npm.js, cmd-list.js, mock-npm.js, definition.js, mock-globals, promises, node:path...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/npm.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.897)
- **Top Global Matches:** file_cluster_11: 6.897, file_cluster_10: 7.399, file_cluster_15: 7.55
- **Magnitude:** 276.36 | **LOC:** 526 | **CtrlFlow:** 12.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **17**; blast radius 15.935; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (97.2%), Complexity Load (formerly Cognitive Load) (89.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `execCommandClass` **(Many-Argument Workhorses)** (Impact: 44.1)
    * *Intent:* // Unified command execution for both top-level commands and subcommands // Supports n-depth subcomm...
  * `load` **(I/O & Config Routines)** (Impact: 16.2)
  * `exec` **(Compute Cores)** (Impact: 8.0)
    * *Intent:* // Call an npm command
  * `exec` **(Defensive Guards)** (Impact: 5.8)
  * `handleError` **(Callbacks & Closures)** (Impact: 5.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 16 instances
* *Async & Concurrency (weighted view):* 62
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 25`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 22`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.935
  * `Betweenness (structural):` 0.007151 | `Closeness (structural):` 0.131902
  * `Imports (Out-Degree: 8):` package.json, cmd-list.js, display.js, error-message.js, log-file.js, npm-usage.js, output-error.js, timers.js...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `test/lib/commands/diff.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.935)
- **Top Global Matches:** file_cluster_10: 7.935, file_cluster_15: 8.862, file_cluster_16: 9.639
- **Magnitude:** 272.04 | **LOC:** 1045 | **CtrlFlow:** 2.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (51.9%), Complexity Load (formerly Cognitive Load) (16.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assertFoo` **(Compute Cores)** (Impact: 21.7)
    * *Intent:* // a more specific helper to call diff against a local package and a registry package // and assert ...
  * `mockDiff` **(Many-Argument Workhorses)** (Impact: 17.2)
    * *Intent:* // generic helper to call diff with a specified dir contents and registry calls
  * `jsonifyTestdir` **(Compute Cores)** (Impact: 10.5)
  * `mockWorkspaces` **(Many-Argument Workhorses)** (Impact: 5.5)
  * `mockOptions` **(Callbacks & Closures)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 13 instances
* *Async & Concurrency (weighted view):* 144
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 133`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 14`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Async & Concurrency `concurrency: 114`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` mock-npm, mock-registry, node:path, tap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/commands/profile.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.052)
- **Top Global Matches:** file_cluster_8: 10.052, file_cluster_3: 16.193, file_cluster_6: 21.72
- **Magnitude:** 250.24 | **LOC:** 367 | **CtrlFlow:** 29.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 1.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (96.3%), Complexity Load (formerly Cognitive Load) (80.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `enable2fa` **(Compute Cores)** (Impact: 44.0)
  * `get` **(Compute Cores)** (Impact: 29.8)
  * `set` **(Compute Cores)** (Impact: 27.1)
  * `exec` **(Compute Cores)** (Impact: 21.1)
  * `completion` **(Compute Cores)** (Impact: 15.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 52
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 14`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 27`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` base-cmd.js, auth.js, read-user-info.js, node:url, node:util, npm-profile, proc-log, qrcode-terminal
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/utils/queryable.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.453)
- **Top Global Matches:** file_cluster_6: 8.453, file_cluster_4: 9.01, file_cluster_12: 14.9
- **Magnitude:** 237.06 | **LOC:** 288 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 2.969; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (59.1%), Guard Balance (formerly Safety Score) (58.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setKeys` **(Defensive Guards)** (Impact: 51.0)
  * `setter` **(Defensive Guards)** (Impact: 42.8)
  * `getter` **(Defensive Guards)** (Impact: 19.4)
  * `parseKeys` **(Compute Cores)** (Impact: 12.6)
  * `next` **(Defensive Guards)** (Impact: 12.2)
    * *Intent:* // retrieves the next data object to recursively iterate on // throws if trying to override a litera...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 56
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 20`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.969
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.007317
  * `Imports (Out-Degree: 0):` node:util
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `test/lib/commands/init.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.131)
- **Top Global Matches:** file_cluster_10: 6.131, file_cluster_2: 8.945, file_cluster_15: 9.213
- **Magnitude:** 231.98 | **LOC:** 584 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (50.6%), Complexity Load (formerly Cognitive Load) (48.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mockNpm` **(Callbacks & Closures)** (Impact: 7.7)
  * `initPackageJson` **(Callbacks & Closures)** (Impact: 3.2)
  * `initPackageJson` **(Callbacks & Closures)** (Impact: 1.8)
  * `libnpmexec` **(Callbacks & Closures)** (Impact: 1.8)
  * `libnpmexec` **(Callbacks & Closures)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Async & Concurrency (weighted view):* 178
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 134`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 20`
* *Risk/State:* State Mutation `state_mutation: 6`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`, Async & Concurrency `concurrency: 123`, Imports & Includes `import: 21`
* *Defense:* Locks & Synchronization `sync_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` clean-snapshot, mock-npm, promises, node:path, tap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/utils/verify-signatures.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.254)
- **Top Global Matches:** file_cluster_4: 6.254, file_cluster_6: 10.824, file_cluster_15: 11.367
- **Magnitude:** 231.34 | **LOC:** 393 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 25.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 1.472; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(I/O & Config Routines)** (Impact: 36.5)
  * `getVerifiedInfo` **(Compute Cores)** (Impact: 22.0)
  * `getValidPackageInfo` **(Compute Cores)** (Impact: 17.4)
  * `getEdgesOut` **(Compute Cores)** (Impact: 15.0)
  * `setKeys` **(Callbacks & Closures)** (Impact: 14.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 33
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 30`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.472
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002439
  * `Imports (Out-Degree: 0):` string-locale-compare, tuf, npm-package-arg, npm-registry-fetch, p-map, pacote, proc-log
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/lib/commands/publish.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.123)
- **Top Global Matches:** file_cluster_10: 6.123, file_cluster_15: 7.821, file_cluster_2: 7.877
- **Magnitude:** 228.1 | **LOC:** 1606 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 1.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Credential Material (formerly Secrets Risk) (99.2%), Guard Balance (formerly Safety Score) (50.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (17.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Parameter Forwarders)** (Impact: 3.2)
  * `init` **(Callbacks & Closures)** (Impact: 2.1)
  * `cleanSnapshot` **(Callbacks & Closures)** (Impact: 1.5)
  * `chdir` **(Callbacks & Closures)** (Impact: 1.5)
  * `cleanSnapshot` **(Callbacks & Closures)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 180
* *State Mutation (weighted view):* 5
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 183`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 10`, Async & Concurrency `concurrency: 160`, Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` clean-snapshot, mock-npm, mock-oidc, arborist, mock-globals, provenance, node:fs, node:path...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/lib/build.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.597)
- **Top Global Matches:** file_cluster_10: 6.597, file_cluster_15: 9.249, file_cluster_16: 9.701
- **Magnitude:** 220.48 | **LOC:** 440 | **CtrlFlow:** 8.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 1.73; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (93.6%), Mutation Surface (formerly State Flux) (93.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `autoGenerateMissingDocs` **(Many-Argument Workhorses)** (Impact: 27.7)
    * *Intent:* // Auto-generate doc templates for commands without docs
  * `generateNav` **(Many-Argument Workhorses)** (Impact: 18.8)
    * *Intent:* // Generate nav.yml from the filesystem
  * `run` **(Callbacks & Closures)** (Impact: 17.8)
  * `readSectionDocs` **(Callbacks & Closures)** (Impact: 12.3)
    * *Intent:* // Helper to read docs from a section directory
  * `dirExists` **(Defensive Guards)** (Impact: 1.8)
    * *Intent:* // Helper to check if a directory exists
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 10 instances
* *Async & Concurrency (weighted view):* 78
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 107`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 22`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 53`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.73
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.002439
  * `Imports (Out-Degree: 2):` check-nav.js, index.js, front-matter, promises, ignore-walk, path, rehype-stringify, remark-gfm...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/lib/commands/view.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.018)
- **Top Global Matches:** file_cluster_10: 8.018, file_cluster_15: 8.701, file_cluster_16: 9.849
- **Magnitude:** 210.68 | **LOC:** 843 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (50.6%), Complexity Load (formerly Cognitive Load) (20.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (15.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `packument` **(Many-Argument Workhorses)** (Impact: 22.4)
  * `loadMockNpm` **(Parameter Forwarders)** (Impact: 2.5)
  * `cleanSnapshot` **(Callbacks & Closures)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 168`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 159`, Imports & Includes `import: 2`
* *Defense:* Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` mock-npm.js, tap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/lib/commands/config.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.376)
- **Top Global Matches:** file_cluster_10: 6.376, file_cluster_2: 8.652, file_cluster_15: 8.836
- **Magnitude:** 207.62 | **LOC:** 761 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (60.3%), Guard Balance (formerly Safety Score) (51.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (6.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testComp` **(Defensive Guards)** (Impact: 6.6)
  * `loadMockNpmWithPublishConfig` **(Callbacks & Closures)** (Impact: 2.3)
  * `loadMockNpm` **(Callbacks & Closures)** (Impact: 2.2)
  * `cleanSnapshot` **(Callbacks & Closures)** (Impact: 2.0)
  * `replaceJsonOrIni` **(Callbacks & Closures)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 159
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 154`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 8`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 16`, Async & Concurrency `concurrency: 144`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` clean-snapshot.js, mock-npm, tspawk, ini, promises, node:path, tap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/lib/commands/install.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.779)
- **Top Global Matches:** file_cluster_10: 5.779, file_cluster_2: 7.694, file_cluster_15: 8.483
- **Magnitude:** 206.1 | **LOC:** 1043 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 33.3%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (49.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.3%), Complexity Load (formerly Cognitive Load) (15.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mockComp` **(Callbacks & Closures)** (Impact: 4.0)
  * `reify` **(Callbacks & Closures)** (Impact: 1.6)
  * `cleanSnapshot` **(Callbacks & Closures)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 172
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 163`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 157`, Imports & Includes `import: 6`
* *Defense:* Test Assertions `test: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` clean-snapshot.js, mock-npm, tspawk, node:fs, node:path, tap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `test/lib/commands/exec.js` (JAVASCRIPT) | Magnitude: 115.42 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 248), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Async & Concurrency (concurrency: 42), Variable Declarations (core_var_decl: 35)
- `lib/commands/pkg.js` (JAVASCRIPT) | Magnitude: 114.5 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 93), Variable Declarations (core_var_decl: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 18)
- `lib/utils/display.js` (JAVASCRIPT) | Magnitude: 194.52 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 391), Branches & Conditionals (branch: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Calls & Signatures With Arguments (args: 40)
- `test/lib/commands/ci.js` (JAVASCRIPT) | Magnitude: 90.1 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 370), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Async & Concurrency (concurrency: 50), Variable Declarations (core_var_decl: 36)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `lib/commands/doctor.js` (JAVASCRIPT) | Magnitude: 204.86 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 275), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Variable Declarations (core_var_decl: 44), Branches & Conditionals (branch: 38)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `lib/commands/stars.js` (JAVASCRIPT) | Magnitude: 33.98 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 5), Branches & Conditionals (branch: 4)
- `lib/commands/sbom.js` (JAVASCRIPT) | Magnitude: 60.26 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Variable Declarations (core_var_decl: 30), snake_case Names (design_snake_case: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 16)
- `lib/utils/timers.js` (JAVASCRIPT) | Magnitude: 41.16 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 8), Variable Declarations (core_var_decl: 8)
- `lib/commands/uninstall.js` (JAVASCRIPT) | Magnitude: 30.84 | Delta: **0.136** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `.github/actions/create-check/action.yml` (YAML) | Magnitude: 8.36 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Calls & Signatures With Arguments (args: 11), Short-Circuit Boolean Operators (short_circuit: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `mock-registry/lib/provenance.js` (JAVASCRIPT) | Magnitude: 8.88 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Variable Declarations (core_var_decl: 7), camelCase Names (design_camel_case: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `test/lib/commands/restart.js` (JAVASCRIPT) | Magnitude: 18.58 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 5), Regex & String Matching (regex_execution: 4)
- `test/lib/commands/start.js` (JAVASCRIPT) | Magnitude: 18.58 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 5), Regex & String Matching (regex_execution: 4)
- `test/lib/commands/stop.js` (JAVASCRIPT) | Magnitude: 18.58 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 5), Regex & String Matching (regex_execution: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `lib/cli/update-notifier.js` (JAVASCRIPT) | Magnitude: 65.52 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Variable Declarations (core_var_decl: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 18), snake_case Names (design_snake_case: 16)
- `lib/commands/dist-tag.js` (JAVASCRIPT) | Magnitude: 141.44 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 152), Variable Declarations (core_var_decl: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 29), snake_case Names (design_snake_case: 24)
- `lib/utils/explain-dep.js` (JAVASCRIPT) | Magnitude: 89.48 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Variable Declarations (core_var_decl: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Branches & Conditionals (branch: 22)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `test/lib/commands/unpublish.js` -> **Umesh More** (100.0% isolated ownership) | Magnitude: 565.5
- `mock-registry/lib/index.js` -> **Reggi** (100.0% isolated ownership) | Magnitude: 465.62
- `test/lib/cli/exit-handler.js` -> **Mateusz Burzyński** (100.0% isolated ownership) | Magnitude: 298.94
- `test/lib/npm.js` -> **Reggi** (100.0% isolated ownership) | Magnitude: 290.04
- `lib/commands/profile.js` -> **Gar** (100.0% isolated ownership) | Magnitude: 250.24

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `lib/npm.js` -> **Severity: 0.695** (Bridge: 0.0072 * Flux: 97.2159%)
- `lib/utils/error-message.js` -> **Severity: 0.135** (Bridge: 0.0013 * Flux: 100.0%)
- `lib/base-cmd.js` -> **Severity: 0.098** (Bridge: 0.001 * Flux: 100.0%)
- `lib/utils/display.js` -> **Severity: 0.089** (Bridge: 0.0009 * Flux: 97.7502%)
- `lib/utils/explain-eresolve.js` -> **Severity: 0.064** (Bridge: 0.0006 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `test/fixtures/mock-npm.js` -> **Severity: 11.777** (Embedded: 0.2171 * Error Risk: 54.2544%)
- `lib/base-cmd.js` -> **Severity: 9.489** (Embedded: 0.138 * Error Risk: 68.7593%)
- `mock-registry/lib/index.js` -> **Severity: 8.863** (Embedded: 0.1431 * Error Risk: 61.9142%)
- `lib/utils/cmd-list.js` -> **Severity: 8.809** (Embedded: 0.1675 * Error Risk: 52.5839%)
- `mock-globals/lib/index.js` -> **Severity: 7.324** (Embedded: 0.1284 * Error Risk: 57.0186%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `test/fixtures/mock-npm.js` -> **Severity: 5201.24** (Blast Radius: 53.87 * Doc Risk: 96.5517%)
- `lib/base-cmd.js` -> **Severity: 4602.6** (Blast Radius: 46.026 * Doc Risk: 100.0%)
- `mock-registry/lib/index.js` -> **Severity: 2997.584** (Blast Radius: 30.786 * Doc Risk: 97.3684%)
- `lib/utils/cmd-list.js` -> **Severity: 2872.2** (Blast Radius: 28.722 * Doc Risk: 100.0%)
- `lib/utils/get-workspaces.js` -> **Severity: 2247.6** (Blast Radius: 22.476 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 342 literal sites + 1 sites through wrappers = 343

- `access` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `test/lib/commands/doctor.js`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 6541 call pairs -- scoped 19.1%, unique 0.0%, ambiguous 13.3%, external 67.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 6506 | 19.2% | 0.0% | 13.4% | 67.4% |
| shell | 35 | 11.4% | 0.0% | 0.0% | 88.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 250 source files by call graph, 0 headers by include count, 149 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `mock-registry/lib/index.js` | 42 (+15 possible) | 23 | 36 |
| `lib/base-cmd.js` | 36 (+1 possible) | 84 | 39 |
| `lib/utils/format-search-stream.js` | 34 | 4 | 6 |
| `mock-globals/lib/index.js` | 17 (+1 possible) | 13 | 23 |
| `lib/utils/auth.js` | 16 | 23 | 9 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| proc-log | 80 | 80 | 0 |
| @npmcli/mock-registry | 32 | 32 | 0 |
| npm-package-arg | 27 | 27 | 0 |
| @npmcli/arborist | 26 | 26 | 0 |
| @npmcli/package-json | 21 | 21 | 0 |
| @npmcli/config | 19 | 25 | 0 |
| pacote | 18 | 18 | 0 |
| npm-registry-fetch | 17 | 17 | 0 |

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
