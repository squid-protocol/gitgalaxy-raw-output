# ARCHITECTURAL_BRIEF: dplyr
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/tidyverse/dplyr.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 308 analyzed artifact(s), 27595 LOC.
- **Load-bearing artifact:** `R/import-standalone-purrr.R` -- 35 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `.github/workflows/rhub.yaml` -- pulls in 6 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `R/across.R` at magnitude 280.4 (structural weight, not risk).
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
| Total Artifacts | 469 |
| Analyzed Artifacts (Scanned) | 308 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 161 |
| Total LOC | 27595 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 65.7% |
| Dominant Lang | R |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3678 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4165 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 6.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.743 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 9 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| R | 195 | 25402 | 63.3% |
| MARKDOWN | 77 | 0 | 25.0% |
| CPP | 14 | 1510 | 4.5% |
| XML | 10 | 10 | 3.2% |
| YAML | 9 | 585 | 2.9% |
| PLAINTEXT | 2 | 0 | 0.6% |
| CSV | 1 | 88 | 0.3% |

## 4.1 SOURCE ENCODINGS
All 308 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 38%, Declarative / Non-Code 20%, Parameter Forwarders Files 17%, Large Core Modules (3) 8%, Many-Argument Workhorses Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 219 | 71.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 79 | 25.6% |
| Static: Minified & Vendor Opaque Mass | 10 | 3.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 161*

**Composition by Extension & Reason:**
- `.rd`: 112x Excluded (Unsupported Extension: '.Rd')
- `.rmd`: 14x Excluded (Unsupported Extension: '.Rmd')
- `no_extension`: 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable), 1x Excluded (Machine-Generated Source Code Signature: 482 LOC)
- `.png`: 9x Excluded (Explicitly Denied Extension: '.png')
- `.rda`: 5x Excluded (Unsupported Extension: '.rda')
- `.json`: 3x Excluded (ignored directory: .vscode), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.csv`: 1x Excluded (Massive Static Asset Blob: 20780 LOC)
- `.rproj`: 1x Excluded (Unsupported Extension: '.Rproj')
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 76.3 | 4.7 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 86.1 | 15.2 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 29.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 13.2 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 61.8 | 0.4 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 98.8 | 0.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 11.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 23.1 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 47.8 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 36.4 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 211 | 65 | 2 | `tests/testthat/test-deprec-do.R` |
| cleanup | 16 | 11 | 0 | `R/mutate.R` |
| guards | 264 | 70 | 2 | `src/group_by.cpp` |
| danger | 258 | 74 | 3 | `R/join-by.R` |
| concurrency | 1 | 1 | 0 | `.github/workflows/pkgdown.yaml` |
| connectivity | 15 | 7 | 0 | `src/group_by.cpp` |
| io | 8 | 5 | 0 | `data-raw/storms.R` |
| crypto | 0 | 0 | 0 | - |
| ipc | 1 | 1 | 0 | `data-raw/starwars.R` |
| time | 37 | 10 | 0 | `tests/testthat/test-filter.R` |
| serialization | 0 | 0 | 0 | - |
| regex | 18 | 8 | 0 | `R/compat-name-repair.R` |
| events | 10 | 5 | 0 | `tests/testthat/test-conditions.R` |
| tests | 4956 | 84 | 55 | `tests/testthat/test-across.R` |
| docs | 6881 | 102 | 70 | `R/join.R` |
| debt | 88 | 33 | 1 | `R/across.R` |
| mutation | 4552 | 169 | 44 | `R/join.R` |
| dead_code | 466 | 113 | 4 | `R/dbplyr.R` |
| credential | 1 | 1 | 0 | `_pkgdown.yml` |
| threat | 2 | 2 | 0 | `tests/testthat/helper-encoding.R` |
| ml_ai | 80 | 25 | 0 | `tests/testthat/test-arrange.R` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `data-raw/storms.R` (Hits: 3)
- `R/doc-methods.R` (Hits: 2)
- `data-raw/starwars.R` (Hits: 1)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **import-standalone-purrr.R** (`R/import-standalone-purrr.R`) — 35 inbound connections
2. **group-data.R** (`R/group-data.R`) — 22 inbound connections
3. **utils.R** (`R/utils.R`) — 22 inbound connections
4. **generics.R** (`R/generics.R`) — 20 inbound connections
5. **group-by.R** (`R/group-by.R`) — 20 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **rhub.yaml** (`.github/workflows/rhub.yaml`) — 6 outbound dependencies
2. **R-CMD-check.yaml** (`.github/workflows/R-CMD-check.yaml`) — 5 outbound dependencies
3. **pkgdown.yaml** (`.github/workflows/pkgdown.yaml`) — 5 outbound dependencies
4. **pr-commands.yaml** (`.github/workflows/pr-commands.yaml`) — 5 outbound dependencies
5. **test-coverage.yaml** (`.github/workflows/test-coverage.yaml`) — 5 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `mutate_col` **(Many-Argument Workhorses)** (@ `R/mutate.R`) -> Impact: **75.4** | LOC: 166
- `obj_type_friendly` **(Many-Argument Workhorses)** (@ `R/import-standalone-obj-type.R`) -> Impact: **65.9** | LOC: 106
  * *Intent:* # - Added support for matrices and arrays (#141). # - Added documentation. # - Added changelog. # # nocov start #' Return English-friendly type #' lik...
- `as_fun_list` **(Many-Argument Workhorses)** (@ `R/colwise-funs.R`) -> Impact: **51.9** | LOC: 76
- `across` **(Many-Argument Workhorses)** (@ `R/across.R`) -> Impact: **50.9** | LOC: 136
  * *Intent:* #' #' # if_any() and if_all() ---------------------------------------------------- #' iris |> #' filter(if_any(ends_with("Width"), ~ . > 4)) #' iris |...
- `join_mutate` **(Many-Argument Workhorses)** (@ `R/join.R`) -> Impact: **50.7** | LOC: 116
  * *Intent:* # helpers -----------------------------------------------------------------
- `tbl_if_vars` **(Many-Argument Workhorses)** (@ `R/colwise.R`) -> Impact: **48.6** | LOC: 72
  * *Intent:* # Requires tbl_vars(), `[[`() and length() methods
- `.stop_not_number` **(Many-Argument Workhorses)** (@ `R/import-standalone-types-check.R`) -> Impact: **48.4** | LOC: 39
- `summarise_cols` **(Many-Argument Workhorses)** (@ `R/summarise.R`) -> Impact: **48.4** | LOC: 135
- `case_when_size_common` **(Many-Argument Workhorses)** (@ `R/case-when.R`) -> Impact: **46.0** | LOC: 73
  * *Intent:* # 2. `size_conditions == 1, size_values != 1` # # Use `size_values` for historical reasons, but warn against this. This is # people doing off-label us...
- `across_setup` **(Many-Argument Workhorses)** (@ `R/across.R`) -> Impact: **44.3** | LOC: 95

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `R` | 106 | 5524.54 | 4.68% | 58.7% |
| `tests/testthat` | 86 | 1451.6 | 0.45% | 0.0% |
| `src` | 14 | 1004.7 | 34.7% | 41.91% |
| `tests/testthat/_snaps` | 65 | 186.62 | 0.0% | 0.0% |
| `revdep` | 4 | 161.02 | 0.0% | 0.0% |
| `__monolith__` | 6 | 114.9 | 1.0% | 0.0% |
| `.github/workflows` | 7 | 68.92 | 5.38% | 0.0% |
| `data-raw` | 4 | 61.8 | 3.0% | 0.0% |
| `tests` | 1 | 11.56 | 0.0% | 0.0% |
| `man/figures` | 10 | 10.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `R/dbplyr.R` -> **100.0%** Exposure
- `R/defunct-lazyeval.R` -> **100.0%** Exposure
- `R/generics.R` -> **100.0%** Exposure
- `R/import-standalone-purrr.R` -> **100.0%** Exposure
- `R/utils.R` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/funs.cpp` -> **100.0%** Exposure
- `src/mask.cpp` -> **99.9946%** Exposure
- `src/group_data.cpp` -> **99.9849%** Exposure
- `src/group_by.cpp` -> **99.937%** Exposure
- `src/summarise.cpp` -> **99.924%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `R/dbplyr.R` -> **26** Orphaned Functions | **0** Duplicates
- `R/import-standalone-purrr.R` -> **22** Orphaned Functions | **4** Duplicates
- `R/data-mask.R` -> **22** Orphaned Functions | **0** Duplicates
- `R/conditions.R` -> **18** Orphaned Functions | **0** Duplicates
- `R/defunct-lazyeval.R` -> **16** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `68` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `R/across.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.631)
- **Top Global Matches:** file_cluster_4: 5.631, file_cluster_15: 9.456, file_cluster_16: 10.836
- **Magnitude:** 280.4 | **LOC:** 1049 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); blast radius 8.905; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (53.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.9%)
- **Documentation Coverage:** 89.1892% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `across` **(Many-Argument Workhorses)** (Impact: 50.9)
    * *Intent:* #' #' # if_any() and if_all() ---------------------------------------------------- #' iris |> #' fil...
  * `across_setup` **(Many-Argument Workhorses)** (Impact: 44.3)
  * `expand_across` **(I/O & Config Routines)** (Impact: 32.3)
  * `quo_eval_fns` **(Many-Argument Workhorses)** (Impact: 21.1)
    * *Intent:* # # Inlinable lambdas are eventually expanded in the surrounding call. # To distinguish inlinable la...
  * `expand_if_across` **(I/O & Config Routines)** (Impact: 14.4)
    * *Intent:* # Always guaranteed to be 1 quosure in, 1 quosure out, unlike `expand_across()`. # # For the dplyr b...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 5 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 28`
* *Risk/State:* State Mutation `state_mutation: 8`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 241`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.905
  * `Betweenness (structural):` 0.000896 | `Closeness (structural):` 0.080785
  * `Imports (Out-Degree: 5):` None
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `R/join-by.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.314)
- **Top Global Matches:** file_cluster_15: 5.314, file_cluster_16: 7.556, file_cluster_2: 7.677
- **Magnitude:** 255.1 | **LOC:** 1100 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); blast radius 4.299; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.3%), Debt Markers (formerly Tech Debt) (25.4%)
- **Documentation Coverage:** 85.1064% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_join_by_overlaps` **(Many-Argument Workhorses)** (Impact: 26.1)
  * `parse_join_by_expr` **(Many-Argument Workhorses)** (Impact: 23.3)
    * *Intent:* # ------------------------------------------------------------------------------ # In the parsing im...
  * `parse_join_by_between` **(Many-Argument Workhorses)** (Impact: 16.8)
  * `parse_join_by_within` **(Many-Argument Workhorses)** (Impact: 14.8)
  * `parse_join_by_closest` **(Many-Argument Workhorses)** (Impact: 10.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 46`
* *Risk/State:* State Mutation `state_mutation: 4`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 228`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.299
  * `Betweenness (structural):` 6.9e-05 | `Closeness (structural):` 0.016287
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `R/import-standalone-types-check.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.425)
- **Top Global Matches:** file_cluster_15: 6.425, file_cluster_2: 6.55, file_cluster_16: 7.022
- **Magnitude:** 253.9 | **LOC:** 494 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); blast radius 11.747; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (73.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (9.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `.stop_not_number` **(Many-Argument Workhorses)** (Impact: 48.4)
  * `.rlang_check_is_string` **(Many-Argument Workhorses)** (Impact: 21.1)
  * `check_number_decimal` **(Many-Argument Workhorses)** (Impact: 14.5)
  * `check_number_whole` **(Many-Argument Workhorses)** (Impact: 13.8)
  * `check_symbol` **(Many-Argument Workhorses)** (Impact: 13.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.747
  * `Betweenness (structural):` 0.000238 | `Closeness (structural):` 0.082101
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/group_by.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.611)
- **Top Global Matches:** file_cluster_15: 5.611, file_cluster_11: 7.026, file_cluster_16: 7.834
- **Magnitude:** 247.86 | **LOC:** 374 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 1.97; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Debt Markers (formerly Tech Debt) (95.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dplyr_validate_grouped_df` **(Compute Cores)** (Impact: 28.9)
  * `dplyr_validate_rowwise_df` **(Compute Cores)** (Impact: 23.7)
  * `VectorExpander` **(Many-Argument Workhorses)** (Impact: 16.9)
  * `FactorExpander` **(Many-Argument Workhorses)** (Impact: 14.7)
  * `expander` **(Type Conversions)** (Impact: 13.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 87
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 31`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.97
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` algorithm, dplyr.h, vector
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `R/slice.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.932)
- **Top Global Matches:** file_cluster_15: 5.932, file_cluster_16: 7.963, file_cluster_0: 8.247
- **Magnitude:** 241.2 | **LOC:** 675 | **CtrlFlow:** 12.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 2.549; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.7%), Debt Markers (formerly Tech Debt) (24.9%)
- **Documentation Coverage:** 51.7241% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_slice_n_prop` **(Defensive Guards)** (Impact: 31.2)
  * `get_slice_size` **(Many-Argument Workhorses)** (Impact: 28.4)
    * *Intent:* # Always returns an integer between 0 and the group size
  * `slice_eval` **(Many-Argument Workhorses)** (Impact: 23.2)
  * `slice_rank_idx` **(Many-Argument Workhorses)** (Impact: 17.5)
  * `check_slice_unnamed_n_prop` **(Many-Argument Workhorses)** (Impact: 12.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 29`
* *Risk/State:* State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 163`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.549
  * `Betweenness (structural):` 0.000209 | `Closeness (structural):` 0.006515
  * `Imports (Out-Degree: 5):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `R/join-rows.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.811)
- **Top Global Matches:** file_cluster_15: 4.811, file_cluster_10: 7.306, file_cluster_16: 7.458
- **Magnitude:** 202.46 | **LOC:** 491 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 4.517; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (93.8%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (9.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `standardise_join_incomplete` **(Compute Cores)** (Impact: 26.9)
  * `standardise_join_no_match` **(Compute Cores)** (Impact: 19.8)
  * `check_unmatched` **(Many-Argument Workhorses)** (Impact: 19.6)
  * `join_rows` **(Many-Argument Workhorses)** (Impact: 18.7)
  * `standardise_join_remaining` **(Compute Cores)** (Impact: 16.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 37`
* *Risk/State:* TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.517
  * `Betweenness (structural):` 3.2e-05 | `Closeness (structural):` 0.011633
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `R/join.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.264)
- **Top Global Matches:** file_cluster_15: 6.264, file_cluster_0: 7.703, file_cluster_16: 7.968
- **Magnitude:** 187.74 | **LOC:** 941 | **CtrlFlow:** 6.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 2.824; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.9%), Debt Markers (formerly Tech Debt) (26.0%)
- **Documentation Coverage:** 30.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `join_mutate` **(Many-Argument Workhorses)** (Impact: 50.7)
    * *Intent:* # helpers -----------------------------------------------------------------
  * `nest_join.data.frame` **(Many-Argument Workhorses)** (Impact: 26.8)
  * `join_filter` **(Many-Argument Workhorses)** (Impact: 25.3)
  * `is_cross_by` **(Compute Cores)** (Impact: 8.0)
  * `check_keep` **(Defensive Guards)** (Impact: 5.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`
* *Risk/State:* State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 358`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.824
  * `Betweenness (structural):` 0.000314 | `Closeness (structural):` 0.006515
  * `Imports (Out-Degree: 8):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `R/conditions.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.396)
- **Top Global Matches:** file_cluster_15: 4.396, file_cluster_11: 6.55, file_cluster_16: 7.609
- **Magnitude:** 175.64 | **LOC:** 432 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); blast radius 19.039; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dplyr_error_handler` **(Many-Argument Workhorses)** (Impact: 13.9)
  * `signal_warnings` **(Compute Cores)** (Impact: 12.2)
  * `new_error_context` **(Many-Argument Workhorses)** (Impact: 8.9)
  * `err_locs` **(Compute Cores)** (Impact: 8.2)
  * `mask_type` **(Compute Cores)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 34`
* *Risk/State:* State Mutation `state_mutation: 8`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.039
  * `Betweenness (structural):` 0.002884 | `Closeness (structural):` 0.096835
  * `Imports (Out-Degree: 6):` None
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `R/import-standalone-obj-type.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.054)
- **Top Global Matches:** file_cluster_6: 6.054, file_cluster_8: 11.883, file_cluster_4: 12.952
- **Magnitude:** 162.42 | **LOC:** 349 | **CtrlFlow:** 28.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); blast radius 14.688; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (16.1%), Complexity Load (formerly Cognitive Load) (6.6%)
- **Documentation Coverage:** 70.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `obj_type_friendly` **(Many-Argument Workhorses)** (Impact: 65.9)
    * *Intent:* # - Added support for matrices and arrays (#141). # - Added documentation. # - Added changelog. # # ...
  * `vec_type_friendly` **(Compute Cores)** (Impact: 35.6)
  * `stop_input_type` **(Many-Argument Workhorses)** (Impact: 13.8)
    * *Intent:* #' `obj_type_friendly()` is taken and mentioned in the error message. #' character vector of expecte...
  * `obj_type_oo` **(Defensive Guards)** (Impact: 12.2)
    * *Intent:* #' Return OO type #' `"R6"`, or `"R7"`. #' @noRd
  * `oxford_comma` **(Many-Argument Workhorses)** (Impact: 8.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 14.688
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.077492
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `R/recode.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.531)
- **Top Global Matches:** file_cluster_15: 6.531, file_cluster_16: 7.906, file_cluster_2: 8.049
- **Magnitude:** 157.22 | **LOC:** 459 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.986; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (57.7%), Debt Markers (formerly Tech Debt) (51.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 56.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `recode.factor` **(Many-Argument Workhorses)** (Impact: 17.7)
  * `recode.numeric` **(Many-Argument Workhorses)** (Impact: 14.8)
  * `recode_default.factor` **(Defensive Guards)** (Impact: 14.6)
  * `fmt_check_length_val` **(Many-Argument Workhorses)** (Impact: 14.3)
  * `replace_with` **(Many-Argument Workhorses)** (Impact: 11.9)
    * *Intent:* # ------------------------------------------------------------------------------ # Helpers
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`
* *Risk/State:* State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 176`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.986
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.003257
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `R/summarise.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.691)
- **Top Global Matches:** file_cluster_4: 6.691, file_cluster_12: 9.913, file_cluster_15: 10.718
- **Magnitude:** 156.54 | **LOC:** 495 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); blast radius 3.42; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (64.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.3%)
- **Documentation Coverage:** 69.2308% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `summarise_cols` **(Many-Argument Workhorses)** (Impact: 48.4)
  * `summarise.grouped_df` **(Many-Argument Workhorses)** (Impact: 26.4)
  * `summarise.rowwise_df` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `summarise_eval_one` **(Defensive Guards)** (Impact: 8.5)
  * `error` **(Defensive Guards)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 1`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 114`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.42
  * `Betweenness (structural):` 0.00064 | `Closeness (structural):` 0.020296
  * `Imports (Out-Degree: 13):` None
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `R/rows.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.977)
- **Top Global Matches:** file_cluster_15: 5.977, file_cluster_0: 7.609, file_cluster_2: 7.79
- **Magnitude:** 154.42 | **LOC:** 680 | **CtrlFlow:** 6.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.986; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (26.1%), Complexity Load (formerly Cognitive Load) (3.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rows_check_y_conflict` **(Many-Argument Workhorses)** (Impact: 16.5)
  * `rows_check_y_unmatched` **(Many-Argument Workhorses)** (Impact: 16.5)
  * `rows_check_by` **(Many-Argument Workhorses)** (Impact: 14.8)
    * *Intent:* # helpers -----------------------------------------------------------------
  * `rows_delete.data.frame` **(Many-Argument Workhorses)** (Impact: 11.0)
  * `rows_patch.data.frame` **(Many-Argument Workhorses)** (Impact: 8.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 135`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.986
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.003257
  * `Imports (Out-Degree: 7):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `R/mutate.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.515)
- **Top Global Matches:** file_cluster_4: 7.515, file_cluster_6: 10.508, file_cluster_12: 11.666
- **Magnitude:** 135.44 | **LOC:** 543 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); blast radius 7.987; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.5%), Mutation Surface (formerly State Flux) (35.7%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mutate_col` **(Many-Argument Workhorses)** (Impact: 75.4)
  * `mutate_keep` **(Many-Argument Workhorses)** (Impact: 10.7)
  * `mutate_relocate` **(Many-Argument Workhorses)** (Impact: 7.7)
    * *Intent:* # Helpers -----------------------------------------------------------------
  * `mutate_cols` **(Many-Argument Workhorses)** (Impact: 6.9)
  * `mutate.data.frame` **(Many-Argument Workhorses)** (Impact: 4.6)
    * *Intent:* #' * `"all"` retains all columns from `.data`. This is the default. #' * `"used"` retains only the c...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 5`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 171`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.987
  * `Betweenness (structural):` 0.002083 | `Closeness (structural):` 0.07203
  * `Imports (Out-Degree: 9):` None
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/summarise.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.252)
- **Top Global Matches:** file_cluster_4: 7.252, file_cluster_6: 7.912, file_cluster_15: 13.505
- **Magnitude:** 132.34 | **LOC:** 240 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.97; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.6%), Complexity Load (formerly Cognitive Load) (50.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dplyr_reframe_recycle_horizontally_in_place` **(Many-Argument Workhorses)** (Impact: 36.7)
  * `dplyr_mask_eval_all_summarise` **(Compute Cores)** (Impact: 19.7)
  * `dplyr_summarise_check_all_size_one` **(Compute Cores)** (Impact: 10.2)
  * `dplyr_extract_chunks` **(Compute Cores)** (Impact: 6.1)
  * `stop_reframe_incompatible_size` **(Parameter Forwarders)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 16`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.97
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` dplyr.h, utils.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/funs.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 4.985)
- **Top Global Matches:** file_cluster_9: 4.985, file_cluster_15: 8.605, file_cluster_16: 9.1
- **Magnitude:** 123.94 | **LOC:** 96 | **CtrlFlow:** 29.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 1.97; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.1%), Debt Markers (formerly Tech Debt) (84.1%), Complexity Load (formerly Cognitive Load) (76.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dplyr_cumany` **(Compute Cores)** (Impact: 17.5)
  * `dplyr_cumall` **(Compute Cores)** (Impact: 17.4)
  * `dplyr_cummean` **(Compute Cores)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 84
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 28`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.97
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` dplyr.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `R/case-when.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.75)
- **Top Global Matches:** file_cluster_4: 6.75, file_cluster_6: 8.683, file_cluster_15: 12.564
- **Magnitude:** 122.74 | **LOC:** 640 | **CtrlFlow:** 11.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); blast radius 5.356; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (53.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (42.9%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `case_when_size_common` **(Many-Argument Workhorses)** (Impact: 46.0)
    * *Intent:* # 2. `size_conditions == 1, size_values != 1` # # Use `size_values` for historical reasons, but warn...
  * `eval_formulas` **(Many-Argument Workhorses)** (Impact: 24.5)
  * `validate_and_split_formula` **(Many-Argument Workhorses)** (Impact: 16.4)
  * `case_when` **(Many-Argument Workhorses)** (Impact: 4.2)
  * `warn_case_when_scalar_lhs_vector_rhs` **(Many-Argument Workhorses)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 5`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 287`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.356
  * `Betweenness (structural):` 2.1e-05 | `Closeness (structural):` 0.013029
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `R/import-standalone-purrr.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.944)
- **Top Global Matches:** file_cluster_15: 5.944, file_cluster_10: 8.047, file_cluster_11: 8.468
- **Magnitude:** 121.78 | **LOC:** 233 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **35** in-repo importer(s); blast radius 78.021; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `transpose` **(Defensive Guards)** (Impact: 9.9)
  * `detect` **(Many-Argument Workhorses)** (Impact: 7.9)
  * `detect_index` **(Many-Argument Workhorses)** (Impact: 7.9)
  * `map2` **(Compute Cores)** (Impact: 7.2)
  * `.rlang_purrr_probe` **(Defensive Guards)** (Impact: 6.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 35`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 2`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 78.021
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.166909
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 35):` (Excluded from Brief to save tokens)

### `revdep/problems.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 114.34 | **LOC:** 5717 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 2.808; role: Pure Producer (Foundation)
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.808
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.003257
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `R/colwise-mutate.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.916)
- **Top Global Matches:** file_cluster_15: 4.916, file_cluster_16: 7.29, file_cluster_2: 7.396
- **Magnitude:** 110.04 | **LOC:** 528 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); blast radius 3.662; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.9%), Debt Markers (formerly Tech Debt) (42.7%)
- **Documentation Coverage:** 43.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `manip_apply_syms` **(Many-Argument Workhorses)** (Impact: 28.2)
  * `manip_all` **(Many-Argument Workhorses)** (Impact: 10.2)
    * *Intent:* # Helpers -----------------------------------------------------------------
  * `check_grouped` **(Many-Argument Workhorses)** (Impact: 10.0)
  * `check_dot_cols` **(Compute Cores)** (Impact: 9.1)
  * `manip_if` **(Many-Argument Workhorses)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 238`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.662
  * `Betweenness (structural):` 0.000531 | `Closeness (structural):` 0.016287
  * `Imports (Out-Degree: 11):` None
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/filter.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.038)
- **Top Global Matches:** file_cluster_15: 6.038, file_cluster_11: 7.956, file_cluster_16: 8.073
- **Magnitude:** 109.04 | **LOC:** 204 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.97; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eval_filter_one` **(Many-Argument Workhorses)** (Impact: 20.7)
  * `dplyr_mask_eval_all_filter` **(Many-Argument Workhorses)** (Impact: 15.2)
  * `filter_lgl_reduce` **(Compute Cores)** (Impact: 14.8)
    * *Intent:* // Reduces using logical `&`
  * `filter_is_valid_lgl` **(Compute Cores)** (Impact: 14.0)
  * `stop_filter_incompatible_size` **(Parameter Forwarders)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 11`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.97
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` dplyr.h, utils.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `R/data-mask.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.953)
- **Top Global Matches:** file_cluster_12: 6.953, file_cluster_10: 7.7, file_cluster_11: 7.994
- **Magnitude:** 103.86 | **LOC:** 357 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.986; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.9%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (59.8%), Guard Balance (formerly Safety Score) (59.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `initialize` **(Many-Argument Workhorses)** (Impact: 17.3)
  * `add_one` **(Compute Cores)** (Impact: 8.6)
  * `pick_current` **(Callbacks & Closures)** (Impact: 5.0)
  * `current_key` **(I/O & Config Routines)** (Impact: 3.6)
  * `get_current_data` **(Parameter Forwarders)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 15`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.986
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.003257
  * `Imports (Out-Degree: 4):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `R/colwise.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.797)
- **Top Global Matches:** file_cluster_4: 6.797, file_cluster_15: 10.419, file_cluster_0: 11.291
- **Magnitude:** 103.22 | **LOC:** 339 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); blast radius 7.763; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (96.7%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.5%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tbl_if_vars` **(Many-Argument Workhorses)** (Impact: 48.6)
    * *Intent:* # Requires tbl_vars(), `[[`() and length() methods
  * `tbl_at_vars` **(Many-Argument Workhorses)** (Impact: 26.0)
    * *Intent:* # Requires tbl_vars() method
  * `tbl_ptype.default` **(Defensive Guards)** (Impact: 4.7)
  * `tbl_if_syms` **(Many-Argument Workhorses)** (Impact: 3.5)
  * `as_inlined_function` **(Many-Argument Workhorses)** (Impact: 3.0)
    * *Intent:* # The lambda must inherit from: # - Execution environment (bound arguments with purrr lambda syntax)...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 136`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.763
  * `Betweenness (structural):` 0.001118 | `Closeness (structural):` 0.032382
  * `Imports (Out-Degree: 4):` None
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `R/deprec-do.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.872)
- **Top Global Matches:** file_cluster_15: 5.872, file_cluster_11: 7.602, file_cluster_16: 8.1
- **Magnitude:** 97.5 | **LOC:** 270 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 2.824; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (60.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.8%)
- **Documentation Coverage:** 54.5455% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do.grouped_df` **(Many-Argument Workhorses)** (Impact: 20.8)
  * `label_output_dataframe` **(Many-Argument Workhorses)** (Impact: 11.4)
  * `do.rowwise_df` **(Compute Cores)** (Impact: 10.8)
  * `named_args` **(Compute Cores)** (Impact: 9.4)
  * `do.data.frame` **(Defensive Guards)** (Impact: 8.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 52`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.824
  * `Betweenness (structural):` 0.000119 | `Closeness (structural):` 0.006515
  * `Imports (Out-Degree: 10):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `R/colwise-funs.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.85)
- **Top Global Matches:** file_cluster_4: 7.85, file_cluster_6: 8.54, file_cluster_15: 13.979
- **Magnitude:** 92.88 | **LOC:** 156 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); blast radius 6.605; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (64.6%), Guard Balance (formerly Safety Score) (50.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `as_fun_list` **(Many-Argument Workhorses)** (Impact: 51.9)
  * `as_fun` **(Many-Argument Workhorses)** (Impact: 12.4)
  * `fun_env` **(Compute Cores)** (Impact: 7.3)
  * `deparse_trunc` **(Compute Cores)** (Impact: 5.6)
  * `auto_name_formulas` **(Callbacks & Closures)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.605
  * `Betweenness (structural):` 0.000639 | `Closeness (structural):` 0.027524
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `R/join-cols.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.344)
- **Top Global Matches:** file_cluster_15: 5.344, file_cluster_2: 7.216, file_cluster_16: 7.487
- **Magnitude:** 91.7 | **LOC:** 236 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 2.624; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (41.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `join_cols` **(Many-Argument Workhorses)** (Impact: 32.3)
  * `check_join_vars` **(Many-Argument Workhorses)** (Impact: 15.8)
  * `standardise_join_suffix` **(Defensive Guards)** (Impact: 8.8)
  * `add_suffixes` **(Many-Argument Workhorses)** (Impact: 7.0)
    * *Intent:* # `join_cols()` checks that `x` and `y` are individually unique, # which plays into assumptions made...
  * `check_duplicate_vars` **(Many-Argument Workhorses)** (Impact: 5.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.624
  * `Betweenness (structural):` 1.1e-05 | `Closeness (structural):` 0.010423
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/testthat.R` (R) | Magnitude: 11.56 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Test Assertions (test: 2), Imports & Includes (import: 2), Math & Scientific Calls (scientific: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `tests/testthat/test-filter.R` (R) | Magnitude: 30.6 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 589), Test Assertions (test: 215), Variable Declarations (core_var_decl: 69), snake_case Names (design_snake_case: 65)
- `R/select-helpers.R` (R) | Magnitude: 16.26 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Documentation Blocks (doc: 43), Space Indentation (indent_spaces: 23), Branches & Conditionals (branch: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `R/n-distinct.R` (R) | Magnitude: 6.66 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 29), Space Indentation (indent_spaces: 16), Branches & Conditionals (branch: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1)
- `tests/testthat/test-join-by.R` (R) | Magnitude: 15.8 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 234), Test Assertions (test: 175), Variable Declarations (core_var_decl: 29), snake_case Names (design_snake_case: 29)
- `tests/testthat/test-deprec-do.R` (R) | Magnitude: 9.58 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 137), Test Assertions (test: 57), Manual Memory Allocation (memory_alloc: 25), Comprehensions & Collection Pipelines (comprehensions: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `R/colwise-distinct.R` (R) | Magnitude: 18.12 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Documentation Blocks (doc: 49), Space Indentation (indent_spaces: 49), Branches & Conditionals (branch: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/testthat/test-colwise-filter.R` (R) | Magnitude: 16.36 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Test Assertions (test: 29), Preprocessor Directives & Macros (macros: 8), Closures & Lambdas (closures: 3)
- `tests/testthat/test-rename.R` (R) | Magnitude: 4.62 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Test Assertions (test: 32), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 10)
- `tests/testthat/test-group-split.R` (R) | Magnitude: 4.76 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 101), Test Assertions (test: 42), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 10)
- `tests/testthat/test-colwise-mutate.R` (R) | Magnitude: 9.12 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 292), Test Assertions (test: 108), Closures & Lambdas (closures: 13), Branches & Conditionals (branch: 7)
- `R/recode-values.R` (R) | Magnitude: 39.34 | Delta: **0.129** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Documentation Blocks (doc: 301), Space Indentation (indent_spaces: 135), Variable Declarations (core_var_decl: 52), snake_case Names (design_snake_case: 52)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `R/across.R` -> **Davis Vaughan** (100.0% isolated ownership) | Magnitude: 280.4
- `R/join-by.R` -> **Davis Vaughan** (100.0% isolated ownership) | Magnitude: 255.1
- `R/import-standalone-types-check.R` -> **Davis Vaughan** (100.0% isolated ownership) | Magnitude: 253.9
- `R/slice.R` -> **Davis Vaughan** (100.0% isolated ownership) | Magnitude: 241.2
- `R/join-rows.R` -> **Davis Vaughan** (100.0% isolated ownership) | Magnitude: 202.46

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `R/generics.R` -> **Severity: 0.278** (Bridge: 0.004 * Flux: 69.9148%)
- `R/conditions.R` -> **Severity: 0.098** (Bridge: 0.0029 * Flux: 34.0544%)
- `R/grouped-df.R` -> **Severity: 0.082** (Bridge: 0.0048 * Flux: 17.1468%)
- `R/mutate.R` -> **Severity: 0.074** (Bridge: 0.0021 * Flux: 35.7059%)
- `R/arrange.R` -> **Severity: 0.028** (Bridge: 0.0017 * Flux: 16.9498%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `R/import-standalone-purrr.R` -> **Severity: 8.345** (Embedded: 0.1669 * Error Risk: 50.0%)
- `R/utils.R` -> **Severity: 6.453** (Embedded: 0.1233 * Error Risk: 52.3512%)
- `R/conditions.R` -> **Severity: 4.884** (Embedded: 0.0968 * Error Risk: 50.4386%)
- `R/context.R` -> **Severity: 4.371** (Embedded: 0.0968 * Error Risk: 45.1374%)
- `R/compat-name-repair.R` -> **Severity: 3.963** (Embedded: 0.0775 * Error Risk: 51.1492%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `R/import-standalone-purrr.R` -> **Severity: 7802.1** (Blast Radius: 78.021 * Doc Risk: 100.0%)
- `R/utils.R` -> **Severity: 3602.719** (Blast Radius: 38.429 * Doc Risk: 93.75%)
- `src/dplyr.h` -> **Severity: 2274.4** (Blast Radius: 22.744 * Doc Risk: 100.0%)
- `R/conditions.R` -> **Severity: 1745.242** (Blast Radius: 19.039 * Doc Risk: 91.6667%)
- `R/context.R` -> **Severity: 1278.667** (Blast Radius: 19.18 * Doc Risk: 66.6667%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 24 literal sites + 3 sites through wrappers = 27
- **`memory_alloc`:** 73 literal sites + 5 sites through wrappers = 78
- **`panics_and_aborts`:** 223 literal sites + 10 sites through wrappers = 233

- `expander` (function, memory_alloc, primitive): 5 call sites in 1 files -- `src/group_by.cpp`
- `cat_line` (function, debug_prints, primitive): 3 call sites in 1 files -- `R/progress.R`
- `check_constant` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `R/slice.R`
- `stop_mask_type` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `R/context.R`
- `stop_pick_empty` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `R/pick.R`
- `error_call` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `R/conditions.R`
- `stop_dplyr` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `R/join-rows.R`
- `stop_invalid_dollar_sign` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `R/join-by.R`
- `stop_invalid_namespaced_expression` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `R/join-by.R`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 5038 call pairs -- scoped 12.2%, unique 13.0%, ambiguous 0.2%, external 74.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| r | 4448 | 12.4% | 14.5% | 0.1% | 73.0% |
| cpp | 588 | 10.5% | 2.0% | 0.5% | 86.9% |
| yaml | 2 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 140 source files by call graph, 2 headers by include count, 166 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `R/import-standalone-purrr.R` | 34 | 50 | 84 |
| `R/group-data.R` | 21 | 32 | 52 |
| `R/utils.R` | 21 | 36 | 68 |
| `R/generics.R` | 19 | 32 | 51 |
| `R/group-by.R` | 19 | 32 | 27 |

| Header | Files that include it |
|---|---|
| `src/dplyr.h` | 13 |
| `src/utils.h` | 6 |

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
