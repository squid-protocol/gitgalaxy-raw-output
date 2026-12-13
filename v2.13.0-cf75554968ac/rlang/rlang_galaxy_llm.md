# ARCHITECTURAL_BRIEF: rlang
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/r-lib/rlang.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 379 analyzed artifact(s), 45040 LOC.
- **Load-bearing artifact:** `src/rlang/rlang.h` -- 78 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/internal/internal.c` -- pulls in 35 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/internal/xxhash/xxhash.h` at magnitude 1668.86 (structural weight, not risk).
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
| Total Artifacts | 651 |
| Analyzed Artifacts (Scanned) | 379 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 272 |
| Total LOC | 45040 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 58.2% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4881 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3508 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 29.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.4564 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 37 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| R | 160 | 28055 | 42.2% |
| C | 140 | 16245 | 36.9% |
| MARKDOWN | 53 | 0 | 14.0% |
| YAML | 11 | 608 | 2.9% |
| XML | 10 | 10 | 2.6% |
| CPP | 3 | 42 | 0.8% |
| PLAINTEXT | 1 | 0 | 0.3% |
| MAKEFILE | 1 | 80 | 0.3% |

## 4.1 SOURCE ENCODINGS
All 379 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 29%, Parameter Forwarders Files 17%, Declarative / Non-Code 16%, Large Core Modules (3) 13%, Encapsulated Accessors Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 315 | 83.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 54 | 14.2% |
| Static: Minified & Vendor Opaque Mass | 10 | 2.6% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 272*

**Composition by Extension & Reason:**
- `.rd`: 222x Excluded (Unsupported Extension: '.Rd')
- `.rmd`: 22x Excluded (Unsupported Extension: '.Rmd')
- `no_extension`: 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 5x Unsupported Format (.undeterminable), 1x Excluded (Machine-Generated Source Code Signature: 554 LOC)
- `.png`: 7x Excluded (Explicitly Denied Extension: '.png')
- `.md`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 5203 LOC)
- `.json`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.note`: 1x Excluded (Unsupported Extension: '.note')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')
- `.rproj`: 1x Excluded (Unsupported Extension: '.Rproj')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 82.9 | 9.9 | 2.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 78.8 | 22.5 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 16.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 17.9 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 99.1 | 13.7 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 98.8 | 0.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 19.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 16.2 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 48.5 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 57.2 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 323 | 75 | 2 | `src/internal/xxhash/xxhash.h` |
| cleanup | 43 | 20 | 0 | `tests/testthat/test-weakref.R` |
| guards | 1854 | 193 | 10 | `src/internal/xxhash/xxhash.h` |
| danger | 527 | 97 | 4 | `tests/testthat/test-cnd-abort.R` |
| concurrency | 1 | 1 | 0 | `.github/workflows/pkgdown.yaml` |
| connectivity | 1211 | 129 | 9 | `src/internal/xxhash/xxhash.h` |
| io | 59 | 19 | 0 | `R/c-lib.R` |
| crypto | 0 | 0 | 0 | - |
| ipc | 2 | 1 | 0 | `tests/testthat/helper-rlang.R` |
| time | 4 | 3 | 0 | `R/cnd-signal.R` |
| serialization | 2 | 1 | 0 | `tests/testthat/test-fn.R` |
| regex | 67 | 24 | 0 | `R/trace.R` |
| events | 33 | 15 | 0 | `man/notes/handling-introspection.R` |
| tests | 5596 | 72 | 39 | `tests/testthat/test-c-api.R` |
| docs | 9639 | 71 | 78 | `R/cnd-abort.R` |
| debt | 386 | 62 | 2 | `tests/testthat/test-trace.R` |
| mutation | 6695 | 236 | 56 | `src/internal/xxhash/xxhash.h` |
| dead_code | 817 | 88 | 6 | `R/standalone-cli.R` |
| credential | 0 | 0 | 0 | - |
| threat | 1 | 1 | 0 | `tests/testthat/helper-locale.R` |
| ml_ai | 22 | 10 | 0 | `tests/testthat/test-cnd-message.R` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.1111**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `R/c-lib.R` (Hits: 12)
- `tests/testthat/test-cnd-message.R` (Hits: 12)
- `tests/testthat/test-hash.R` (Hits: 7)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **rlang.h** (`src/rlang/rlang.h`) — 78 inbound connections
2. **stack.R** (`R/stack.R`) — 58 inbound connections
3. **obj.h** (`src/rlang/obj.h`) — 57 inbound connections
4. **cnd-abort.R** (`R/cnd-abort.R`) — 53 inbound connections
5. **cnd.c** (`src/rlang/cnd.c`) — 50 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **internal.c** (`src/internal/internal.c`) — 35 outbound dependencies
2. **rlang.h** (`src/rlang/rlang.h`) — 35 outbound dependencies
3. **rlang.c** (`src/rlang/rlang.c`) — 32 outbound dependencies
4. **xxhash.h** (`src/internal/xxhash/xxhash.h`) — 14 outbound dependencies
5. **dots.c** (`src/internal/dots.c`) — 7 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `r_which_operator` **(Compute Cores)** (@ `src/internal/parse.c`) -> Impact: **233.5** | LOC: 314
- `abort` **(Many-Argument Workhorses)** (@ `R/cnd-abort.R`) -> Impact: **131.0** | LOC: 140
  * *Intent:* #' #' # You can also hard-code the call when it's not easy to #' # forward it from the caller #' f <- function() { #' abort("my message", call = call(...
- `XXH64_finalize` **(Many-Argument Workhorses)** (@ `src/internal/xxhash/xxhash.h`) -> Impact: **95.6** | LOC: 124
- `cnd_message_info` **(Many-Argument Workhorses)** (@ `R/cnd-abort.R`) -> Impact: **79.4** | LOC: 88
- `r_op_as_c_string` **(Compute Cores)** (@ `src/internal/parse.c`) -> Impact: **77.4** | LOC: 105
- `dots_unquote` **(Many-Argument Workhorses)** (@ `src/internal/dots.c`) -> Impact: **77.0** | LOC: 155
- `endots` **(Many-Argument Workhorses)** (@ `R/nse-defuse.R`) -> Impact: **67.8** | LOC: 108
- `obj_type_friendly` **(Many-Argument Workhorses)** (@ `R/standalone-obj-type.R`) -> Impact: **65.9** | LOC: 105
  * *Intent:* # - Added support for matrices and arrays (#141). # - Added documentation. # - Added changelog. # # nocov start #' Return English-friendly type #' lik...
- `abort_context` **(Many-Argument Workhorses)** (@ `R/cnd-abort.R`) -> Impact: **62.6** | LOC: 90
- `.rlang_downstream_check` **(Many-Argument Workhorses)** (@ `R/standalone-downstream-deps.R`) -> Impact: **61.4** | LOC: 117

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `R` | 76 | 7995.77 | 9.14% | 64.14% |
| `src/internal` | 46 | 5658.56 | 23.8% | 2.34% |
| `src/rlang` | 65 | 3678.72 | 15.95% | 0.55% |
| `tests/testthat` | 73 | 2192.31 | 3.24% | 0.0% |
| `src/internal/xxhash` | 2 | 1679.9 | 25.72% | 14.64% |
| `src/internal/decl` | 16 | 226.3 | 0.0% | 0.0% |
| `src` | 6 | 221.46 | 6.76% | 9.14% |
| `tests/testthat/_snaps` | 38 | 169.5 | 0.0% | 0.0% |
| `src/rlang/decl` | 9 | 119.98 | 0.0% | 0.0% |
| `__monolith__` | 7 | 98.02 | 0.7% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `R/c-lib.R` -> **100.0%** Exposure
- `R/node.R` -> **100.0%** Exposure
- `R/standalone-cli.R` -> **100.0%** Exposure
- `R/standalone-purrr.R` -> **100.0%** Exposure
- `R/types.R` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/internal/vec-raw.c` -> **100.0%** Exposure
- `src/rlang/dyn-array.c` -> **100.0%** Exposure
- `src/rlang/globals.c` -> **100.0%** Exposure
- `src/rlang/node.c` -> **100.0%** Exposure
- `src/rlang/vec-lgl.c` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `R/standalone-cli.R` -> **75** Orphaned Functions | **2** Duplicates
- `R/c-lib.R` -> **65** Orphaned Functions | **0** Duplicates
- `R/lifecycle-deprecated.R` -> **47** Orphaned Functions | **0** Duplicates
- `R/utils.R` -> **46** Orphaned Functions | **0** Duplicates
- `R/types.R` -> **38** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `416` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/internal/xxhash/xxhash.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 9.09)
- **Top Global Matches:** file_cluster_16: 9.09, file_cluster_12: 9.298, file_cluster_15: 9.37
- **Magnitude:** 1668.86 | **LOC:** 4767 | **CtrlFlow:** 7.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 0.994; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.1%), Connectivity (formerly Api Exposure) (57.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `XXH64_finalize` **(Many-Argument Workhorses)** (Impact: 95.6)
  * `XXH32_finalize` **(Many-Argument Workhorses)** (Impact: 52.7)
  * `XXH3_update` **(Many-Argument Workhorses)** (Impact: 23.0)
    * *Intent:* /* * Both XXH3_64bits_update and XXH3_128bits_update use this routine. */
  * `XXH32_update` **(Many-Argument Workhorses)** (Impact: 19.1)
  * `XXH64_update` **(Many-Argument Workhorses)** (Impact: 18.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 162 instances
* *State Mutation (weighted view):* 642
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 185`, Structural Keywords (return/def/void/export) `structural_boundaries: 429`, Calls & Signatures With Arguments `args: 426`, Function Declarations `func_start: 138`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 318`, Commented-Out Code `dead_code: 49`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 28`
* *Architecture:* Public / Exported Surface `api: 179`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 487`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.994
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.003968
  * `Imports (Out-Degree: 0):` altivec.h, arm_neon.h, assert.h, emmintrin.h, immintrin.h, intrin.h, limits.h, mmintrin.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/internal/dots.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.875)
- **Top Global Matches:** file_cluster_4: 5.875, file_cluster_16: 7.475, file_cluster_15: 8.262
- **Magnitude:** 764.66 | **LOC:** 1304 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **7**; blast radius 1.838; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.8%), Complexity Load (formerly Cognitive Load) (60.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dots_unquote` **(Many-Argument Workhorses)** (Impact: 77.0)
  * `big_bang_coerce_pairlist` **(Compute Cores)** (Impact: 37.2)
    * *Intent:* // Also used in nse-inject.c
  * `dots_big_bang_coerce` **(Stateful Encapsulated Methods)** (Impact: 30.2)
  * `dots_as_list` **(Many-Argument Workhorses)** (Impact: 27.2)
  * `dots_finalise` **(Compute Cores)** (Impact: 25.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 63 instances
* *State Mutation (weighted view):* 241
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 157`, Structural Keywords (return/def/void/export) `structural_boundaries: 211`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* State Mutation `state_mutation: 115`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 7`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.838
  * `Betweenness (structural):` 0.003027 | `Closeness (structural):` 0.026529
  * `Imports (Out-Degree: 38):` dots-decl.h, dots.h, internal.h, nse-inject.h, rlang.h, squash.h, utils.h
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/internal/exported.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.484)
- **Top Global Matches:** file_cluster_15: 4.484, file_cluster_16: 6.372, file_cluster_11: 6.667
- **Magnitude:** 575.04 | **LOC:** 1071 | **CtrlFlow:** 10.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.976; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (74.5%), Guard Balance (formerly Safety Score) (52.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ffi_is_string` **(Many-Argument Workhorses)** (Impact: 26.4)
  * `ffi_vec_resize` **(Compute Cores)** (Impact: 18.4)
  * `ffi_sexp_iterate` **(Compute Cores)** (Impact: 15.1)
  * `ffi_env_poke_parent` **(Compute Cores)** (Impact: 13.4)
    * *Intent:* // env.c
  * `ffi_env_bind_list` **(Many-Argument Workhorses)** (Impact: 13.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 84`, Structural Keywords (return/def/void/export) `structural_boundaries: 211`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 122`, Class / Struct Declarations `class_start: 33`
* *Risk/State:* State Mutation `state_mutation: 13`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 120`, Imports & Includes `import: 7`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.976
  * `Betweenness (structural):` 0.000202 | `Closeness (structural):` 0.003527
  * `Imports (Out-Degree: 35):` parse.h, quo.h, env.h, internal.h, rlang.h, utils.h, vec.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `R/cnd-abort.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.569)
- **Top Global Matches:** file_cluster_4: 5.569, file_cluster_6: 9.516, file_cluster_15: 11.113
- **Magnitude:** 562.52 | **LOC:** 1562 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **53** in-repo importer(s); blast radius 37.111; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (79.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.9%)
- **Documentation Coverage:** 80.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `abort` **(Many-Argument Workhorses)** (Impact: 131.0)
    * *Intent:* #' #' # You can also hard-code the call when it's not easy to #' # forward it from the caller #' f <...
  * `cnd_message_info` **(Many-Argument Workhorses)** (Impact: 79.4)
  * `abort_context` **(Many-Argument Workhorses)** (Impact: 62.6)
  * `format_onerror_backtrace` **(Many-Argument Workhorses)** (Impact: 23.5)
    * *Intent:* # Whenever the backtrace-on-error format is changed, the version in # `inst/backtrace-ver` and in `t...
  * `error_call_as_string` **(Compute Cores)** (Impact: 23.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 65
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 129`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 31`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 23`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 647`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 37.111
  * `Betweenness (structural):` 0.008463 | `Closeness (structural):` 0.172992
  * `Imports (Out-Degree: 28):` None
  * `Imported By (In-Degree: 53):` (Excluded from Brief to save tokens)

### `R/deparse.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.953)
- **Top Global Matches:** file_cluster_15: 4.953, file_cluster_16: 7.576, file_cluster_10: 7.867
- **Magnitude:** 477.68 | **LOC:** 1093 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); blast radius 6.328; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (72.5%), Guard Balance (formerly Safety Score) (52.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 97.0588% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new_lines` **(Many-Argument Workhorses)** (Impact: 39.3)
  * `line_push` **(Many-Argument Workhorses)** (Impact: 36.1)
  * `list_deparse` **(Many-Argument Workhorses)** (Impact: 19.4)
  * `op_deparse` **(Many-Argument Workhorses)** (Impact: 18.8)
  * `atom_deparse` **(Many-Argument Workhorses)** (Impact: 17.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 62`
* *Risk/State:* State Mutation `state_mutation: 29`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 95`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.328
  * `Betweenness (structural):` 0.000409 | `Closeness (structural):` 0.120477
  * `Imports (Out-Degree: 19):` None
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `R/trace.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.882)
- **Top Global Matches:** file_cluster_15: 5.882, file_cluster_4: 7.924, file_cluster_16: 8.105
- **Magnitude:** 475.48 | **LOC:** 1214 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); blast radius 4.238; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.9%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (71.9%), Guard Balance (formerly Safety Score) (53.0%)
- **Documentation Coverage:** 82.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `call_trace_context` **(Compute Cores)** (Impact: 34.1)
  * `trace_call_text` **(Many-Argument Workhorses)** (Impact: 28.3)
    * *Intent:* # FIXME: Add something like call_deparse_line()
  * `trace_as_tree` **(Many-Argument Workhorses)** (Impact: 25.9)
    * *Intent:* # Printing ----------------------------------------------------------------
  * `trace_find_bottom` **(Many-Argument Workhorses)** (Impact: 22.5)
  * `call_add_namespace` **(Compute Cores)** (Impact: 19.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 24 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 84
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 122`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 48`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 36`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* File & Network I/O `io: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 157`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.238
  * `Betweenness (structural):` 0.001191 | `Closeness (structural):` 0.116826
  * `Imports (Out-Degree: 27):` None
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `src/rlang/walk.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.16)
- **Top Global Matches:** file_cluster_6: 7.16, file_cluster_4: 11.718, file_cluster_8: 15.265
- **Magnitude:** 422.88 | **LOC:** 498 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 1.026; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.4%), Guard Balance (formerly Safety Score) (69.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `r_sexp_it_relation_as_c_string` **(Compute Cores)** (Impact: 39.9)
  * `sexp_next_incoming` **(Many-Argument Workhorses)** (Impact: 32.3)
  * `sexp_iterator_type` **(Stateful Encapsulated Methods)** (Impact: 27.3)
  * `sexp_node_cdr` **(C Struct Operations)** (Impact: 21.4)
  * `sexp_node_tag` **(C Struct Operations)** (Impact: 21.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 58 instances
* *State Mutation (weighted view):* 178
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 109`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 30`
* *Risk/State:* State Mutation `state_mutation: 62`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.026
  * `Betweenness (structural):` 0.000674 | `Closeness (structural):` 0.079122
  * `Imports (Out-Degree: 13):` walk-decl.h, rlang.h, walk.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `R/operators.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.377)
- **Top Global Matches:** file_cluster_2: 4.377, file_cluster_17: 5.033, file_cluster_15: 5.814
- **Magnitude:** 413.5 | **LOC:** 110 | **CtrlFlow:** 43.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); blast radius 1.19; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (12.7%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 71`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.19
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.096575
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `R/standalone-cli.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.367)
- **Top Global Matches:** file_cluster_15: 8.367, file_cluster_11: 9.584, file_cluster_16: 10.418
- **Magnitude:** 411.64 | **LOC:** 654 | **CtrlFlow:** 32.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **2**; blast radius 15.892; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.0%)
- **Documentation Coverage:** 87.3874% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `.rlang_cli_compat` **(Compute Cores)** (Impact: 21.8)
  * `.rlang_cli_format_fallback` **(I/O & Config Routines)** (Impact: 21.2)
  * `style_hyperlink` **(Defensive Guards)** (Impact: 14.8)
  * `.rlang_cli_style_inline` **(Defensive Guards)** (Impact: 14.6)
  * `.rlang_cli_format_inline_link` **(Compute Cores)** (Impact: 11.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 138`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 113`, Function Declarations `func_start: 107`
* *Risk/State:* State Mutation `state_mutation: 5`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 75`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 72`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.892
  * `Betweenness (structural):` 0.023719 | `Closeness (structural):` 0.142787
  * `Imports (Out-Degree: 75):` cli, rlang
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `src/internal/parse.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.797)
- **Top Global Matches:** file_cluster_8: 6.797, file_cluster_6: 13.097, file_cluster_4: 21.505
- **Magnitude:** 364.2 | **LOC:** 576 | **CtrlFlow:** 39.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **2**; blast radius 2.061; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.6%), Guard Balance (formerly Safety Score) (50.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `r_which_operator` **(Compute Cores)** (Impact: 233.5)
  * `r_op_as_c_string` **(Compute Cores)** (Impact: 77.4)
  * `op_has_precedence_impl` **(Compute Cores)** (Impact: 21.9)
  * `init_parse` **(Compute Cores)** (Impact: 4.9)
  * `r_op_has_precedence` **(Parameter Forwarders)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 207`, Structural Keywords (return/def/void/export) `structural_boundaries: 227`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.061
  * `Betweenness (structural):` 0.000114 | `Closeness (structural):` 0.016005
  * `Imports (Out-Degree: 7):` parse.h, rlang.h
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `R/standalone-vctrs.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.604)
- **Top Global Matches:** file_cluster_4: 6.604, file_cluster_15: 7.495, file_cluster_16: 9.417
- **Magnitude:** 347.4 | **LOC:** 670 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); blast radius 1.642; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (49.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `vec_ptype2` **(Many-Argument Workhorses)** (Impact: 34.3)
  * `vec_slice` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `vec_cast` **(Many-Argument Workhorses)** (Impact: 30.9)
  * `vec_recycle_common` **(Defensive Guards)** (Impact: 20.6)
  * `vec_assign` **(Defensive Guards)** (Impact: 17.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 40`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 12`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.642
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.103003
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/rlang/vec.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 4.242)
- **Top Global Matches:** file_cluster_16: 4.242, file_cluster_17: 7.283, file_cluster_15: 7.645
- **Magnitude:** 344.6 | **LOC:** 495 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **48** in-repo importer(s); it depends on **6**; blast radius 9.528; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (35.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `r_vec_resize0` **(C Struct Operations)** (Impact: 21.2)
  * `r_vec_n` **(Stateful Encapsulated Methods)** (Impact: 20.9)
  * `r_vec_cbegin0` **(Stateful Encapsulated Methods)** (Impact: 18.3)
  * `r_vec_elt_sizeof0` **(Stateful Encapsulated Methods)** (Impact: 15.1)
  * `r_vec_begin0` **(Stateful Encapsulated Methods)** (Impact: 14.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 162`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 3`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 52`, Imports & Includes `import: 6`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.528
  * `Betweenness (structural):` 0.002432 | `Closeness (structural):` 0.156584
  * `Imports (Out-Degree: 9):` c-utils.h, cnd.h, globals.h, obj.h, rlang-types.h, string.h
  * `Imported By (In-Degree: 48):` (Excluded from Brief to save tokens)

### `src/internal/eval-tidy.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.442)
- **Top Global Matches:** file_cluster_16: 6.442, file_cluster_4: 7.117, file_cluster_15: 7.505
- **Magnitude:** 317.82 | **LOC:** 624 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.976; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ffi_as_data_mask` **(Compute Cores)** (Impact: 25.9)
  * `tilde_eval` **(Many-Argument Workhorses)** (Impact: 22.8)
  * `mask_find` **(Stateful Encapsulated Methods)** (Impact: 21.9)
  * `ffi_as_data_pronoun` **(Compute Cores)** (Impact: 17.1)
  * `ffi_new_data_mask` **(Compute Cores)** (Impact: 12.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 52`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.976
  * `Betweenness (structural):` 3.3e-05 | `Closeness (structural):` 0.003527
  * `Imports (Out-Degree: 26):` env.h, internal.h, quo.h, rlang.h, utils.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/internal/nse-inject.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.376)
- **Top Global Matches:** file_cluster_4: 5.376, file_cluster_6: 9.796, file_cluster_16: 10.737
- **Magnitude:** 316.34 | **LOC:** 436 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **4**; blast radius 1.142; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.8%), Complexity Load (formerly Cognitive Load) (63.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `call_interp_impl` **(Many-Argument Workhorses)** (Impact: 38.5)
  * `which_expansion_op` **(Many-Argument Workhorses)** (Impact: 32.0)
  * `which_uq_op` **(Compute Cores)** (Impact: 19.0)
  * `maybe_poke_big_bang_op` **(Compute Cores)** (Impact: 13.5)
  * `which_bang_op` **(Compute Cores)** (Impact: 9.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* State Mutation `state_mutation: 44`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 4`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.142
  * `Betweenness (structural):` 0.000807 | `Closeness (structural):` 0.019896
  * `Imports (Out-Degree: 18):` ast-rotate.h, nse-inject.h, rlang.h, utils.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/internal/squash.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.754)
- **Top Global Matches:** file_cluster_16: 5.754, file_cluster_9: 7.808, file_cluster_15: 8.11
- **Magnitude:** 315.98 | **LOC:** 389 | **CtrlFlow:** 27.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 1.017; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `atom_squash` **(Many-Argument Workhorses)** (Impact: 36.6)
    * *Intent:* // Atomic squashing ---------------------------------------------------
  * `update_info_inner` **(Stateful Encapsulated Methods)** (Impact: 30.8)
  * `r_squash_if` **(Many-Argument Workhorses)** (Impact: 23.4)
    * *Intent:* // Export ------------------------------------------------------------
  * `list_squash` **(Many-Argument Workhorses)** (Impact: 23.1)
    * *Intent:* // List squashing -----------------------------------------------------
  * `squash_info` **(Stateful Encapsulated Methods)** (Impact: 19.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 71
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 5`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.017
  * `Betweenness (structural):` 0.000299 | `Closeness (structural):` 0.018366
  * `Imports (Out-Degree: 14):` dots.h, rlang.h, squash.h, utils.h, vec.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `R/call.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.251)
- **Top Global Matches:** file_cluster_15: 6.251, file_cluster_4: 7.168, file_cluster_16: 8.413
- **Magnitude:** 280.82 | **LOC:** 1077 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); blast radius 8.884; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (81.6%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.5%)
- **Documentation Coverage:** 41.1765% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `call_modify` **(Many-Argument Workhorses)** (Impact: 45.8)
    * *Intent:* #' call_modify(user_call, ncol = 1) #' #' #' # By default, arguments with the same name are kept. Th...
  * `call_match` **(Many-Argument Workhorses)** (Impact: 37.6)
    * *Intent:* #' - `dots_env` is inferred from the caller of the calling #' environment: `caller_env(2)`. #' #' If...
  * `is_namespaced_symbol` **(Compute Cores)** (Impact: 18.9)
  * `call_print_fine_type` **(Compute Cores)** (Impact: 18.7)
  * `is_call_simple` **(Compute Cores)** (Impact: 15.1)
    * *Intent:* #' is insensitive to namespaces. If `TRUE`, `is_call_simple()` #' detects namespaced calls. If `FALS...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 78`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 29`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 535`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.884
  * `Betweenness (structural):` 0.001253 | `Closeness (structural):` 0.129123
  * `Imports (Out-Degree: 22):` None
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `src/internal/env-binding.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.631)
- **Top Global Matches:** file_cluster_6: 5.631, file_cluster_4: 10.574, file_cluster_8: 14.743
- **Magnitude:** 274.94 | **LOC:** 378 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.976; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ffi_env_bind` **(Many-Argument Workhorses)** (Impact: 42.4)
  * `ffi_env_poke` **(Many-Argument Workhorses)** (Impact: 42.2)
  * `env_get_sym` **(Many-Argument Workhorses)** (Impact: 31.9)
    * *Intent:* // This util is a little more complex than it would be by calling `getVar()` // directly because it ...
  * `ffi_env_has` **(Many-Argument Workhorses)** (Impact: 17.6)
  * `ffi_env_get_list` **(Many-Argument Workhorses)** (Impact: 13.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.976
  * `Betweenness (structural):` 4e-05 | `Closeness (structural):` 0.003527
  * `Imports (Out-Degree: 22):` env-binding-decl.h, env.h, internal.h, quo.h, rlang.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `R/cnd.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.98)
- **Top Global Matches:** file_cluster_15: 5.98, file_cluster_4: 7.524, file_cluster_16: 8.28
- **Magnitude:** 233.9 | **LOC:** 645 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); blast radius 4.353; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (87.4%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.9%)
- **Documentation Coverage:** 37.931% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cnd_format` **(Many-Argument Workhorses)** (Impact: 56.8)
  * `format.rlang_error` **(Many-Argument Workhorses)** (Impact: 24.8)
  * `error_cnd` **(Many-Argument Workhorses)** (Impact: 18.7)
  * `error_cnd_fields` **(Many-Argument Workhorses)** (Impact: 15.2)
  * `cnd_fields` **(Many-Argument Workhorses)** (Impact: 14.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`
* *Risk/State:* State Mutation `state_mutation: 6`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 213`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.353
  * `Betweenness (structural):` 0.000834 | `Closeness (structural):` 0.118363
  * `Imports (Out-Degree: 12):` None
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `R/quo.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.129)
- **Top Global Matches:** file_cluster_15: 5.129, file_cluster_11: 7.427, file_cluster_0: 7.428
- **Magnitude:** 231.98 | **LOC:** 753 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); blast radius 6.823; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (98.7%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.2%)
- **Documentation Coverage:** 32.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new_quo_deparser` **(Many-Argument Workhorses)** (Impact: 25.4)
  * `quo_squash_impl` **(Many-Argument Workhorses)** (Impact: 20.1)
  * `Ops.quosure` **(Compute Cores)** (Impact: 17.5)
  * `quo_open_colour` **(Compute Cores)** (Impact: 15.1)
  * `as_quosure` **(Compute Cores)** (Impact: 11.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 55`
* *Risk/State:* State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 293`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.823
  * `Betweenness (structural):` 0.001237 | `Closeness (structural):` 0.126106
  * `Imports (Out-Degree: 20):` None
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `R/lifecycle-deprecated.R` (R | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.365)
- **Top Global Matches:** file_cluster_15: 4.365, file_cluster_11: 7.062, file_cluster_16: 7.462
- **Magnitude:** 219.38 | **LOC:** 1241 | **CtrlFlow:** 7.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); blast radius 3.982; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (9.0%)
- **Documentation Coverage:** 25.2874% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `invoke` **(Many-Argument Workhorses)** (Impact: 16.9)
    * *Intent:* # rlang 0.4.0: Soft-deprecation # rlang 1.1.0: Deprecation ## Eval #' Invoke a function with a list ...
  * `expr_interp` **(Compute Cores)** (Impact: 14.4)
    * *Intent:* #' Process unquote operators in a captured expression #' #' @description #' `r lifecycle::badge("dep...
  * `ctxt_frame` **(Defensive Guards)** (Impact: 8.1)
  * `call_standardise` **(Compute Cores)** (Impact: 7.9)
    * *Intent:* #' plucked from that environment. However in practice it is rare to #' use it with wrapped calls, an...
  * `as_integerish_type` **(Many-Argument Workhorses)** (Impact: 7.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 67`
* *Risk/State:* FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 47`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 574`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.982
  * `Betweenness (structural):` 0.001027 | `Closeness (structural):` 0.111057
  * `Imports (Out-Degree: 24):` None
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `src/internal/replace-na.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 3.999)
- **Top Global Matches:** file_cluster_1: 3.999, file_cluster_3: 48.058, file_cluster_8: 69.937
- **Magnitude:** 212.86 | **LOC:** 251 | **CtrlFlow:** 28.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 1.019; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.5%), Guard Balance (formerly Safety Score) (65.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ffi_replace_na` **(Many-Argument Workhorses)** (Impact: 53.8)
  * `replace_na_` **(Many-Argument Workhorses)** (Impact: 39.5)
  * `replace_na_vec_` **(Many-Argument Workhorses)** (Impact: 39.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.019
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.005952
  * `Imports (Out-Degree: 6):` rlang.h, vec.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/internal/hash.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.339)
- **Top Global Matches:** file_cluster_4: 6.339, file_cluster_6: 9.399, file_cluster_16: 12.215
- **Magnitude:** 211.12 | **LOC:** 446 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 0.976; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (66.1%), Guard Balance (formerly Safety Score) (56.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `hash_object` **(Many-Argument Workhorses)** (Impact: 51.0)
    * *Intent:* // ----------------------------------------------------------------------------- // Feed the type ta...
  * `hash_feed_vector_data` **(Many-Argument Workhorses)** (Impact: 43.8)
  * `hash_file_impl` **(Stateful Encapsulated Methods)** (Impact: 12.3)
  * `ffi_hasher_update` **(Compute Cores)** (Impact: 10.1)
  * `hash_attribs_cb` **(C Struct Operations)** (Impact: 6.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 10`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 7`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.976
  * `Betweenness (structural):` 4.5e-05 | `Closeness (structural):` 0.003527
  * `Imports (Out-Degree: 15):` hash-decl.h, file.h, inttypes.h, rlang.h, stdio.h, xxhash.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/rlang/vec.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.725)
- **Top Global Matches:** file_cluster_4: 5.725, file_cluster_15: 9.063, file_cluster_16: 9.683
- **Magnitude:** 209.68 | **LOC:** 280 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **3**; blast radius 3.63; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `r_vec_poke_n` **(Many-Argument Workhorses)** (Impact: 50.0)
    * *Intent:* // FIXME: Does this have a place in the library?
  * `_r_is_finite` **(Compute Cores)** (Impact: 20.2)
  * `r_list_of_as_ptr_ssize` **(Many-Argument Workhorses)** (Impact: 9.6)
  * `r_list_compact` **(I/O & Config Routines)** (Impact: 6.9)
  * `vec_shrink` **(Stateful Encapsulated Methods)** (Impact: 6.8)
    * *Intent:* // Assumption on older R: `new_size` smaller than `old_size`
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 28`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.63
  * `Betweenness (structural):` 0.000697 | `Closeness (structural):` 0.10562
  * `Imports (Out-Degree: 5):` math.h, rlang.h, stdint.h
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `src/rlang/dict.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.131)
- **Top Global Matches:** file_cluster_16: 5.131, file_cluster_15: 6.083, file_cluster_17: 7.47
- **Magnitude:** 191.9 | **LOC:** 341 | **CtrlFlow:** 11.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **3**; blast radius 1.176; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.1%), Guard Balance (formerly Safety Score) (63.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dict_push` **(C Struct Operations)** (Impact: 13.5)
  * `r_dict_resize` **(Compute Cores)** (Impact: 8.6)
  * `r_dict_del` **(Compute Cores)** (Impact: 7.9)
    * *Intent:* // Returns `true` if key existed and was deleted. Returns `false` if // the key could not be deleted...
  * `dict_find_node_info` **(C Struct Operations)** (Impact: 7.9)
    * *Intent:* // Also returns hash and parent node if any
  * `r_dict_next` **(Compute Cores)** (Impact: 6.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.176
  * `Betweenness (structural):` 0.000756 | `Closeness (structural):` 0.082322
  * `Imports (Out-Degree: 10):` dict-decl.h, dict.h, rlang.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/internal/vec.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.312)
- **Top Global Matches:** file_cluster_9: 7.312, file_cluster_15: 7.62, file_cluster_16: 8.23
- **Magnitude:** 187.9 | **LOC:** 228 | **CtrlFlow:** 32.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **3**; blast radius 1.306; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (59.1%), Guard Balance (formerly Safety Score) (53.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `list_match` **(C Struct Operations)** (Impact: 23.7)
  * `is_character` **(Many-Argument Workhorses)** (Impact: 21.9)
  * `r_is_integerish` **(Many-Argument Workhorses)** (Impact: 19.6)
  * `r_is_vector` **(Compute Cores)** (Impact: 18.0)
  * `r_is_atomic` **(Compute Cores)** (Impact: 16.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 5`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.306
  * `Betweenness (structural):` 0.000584 | `Closeness (structural):` 0.019444
  * `Imports (Out-Degree: 12):` vec-decl.h, rlang.h, vec.h
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `tests/testthat/test-cnd-abort.R` (R) | Magnitude: 178.3 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 668), Test Assertions (test: 152), Calls & Signatures With Arguments (args: 111), Structural Keywords (return/def/void/export) (structural_boundaries: 106)
- `tests/testthat/test-dots-info.R` (R) | Magnitude: 135.64 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 315), Test Assertions (test: 152), Structural Keywords (return/def/void/export) (structural_boundaries: 89), Calls & Signatures With Arguments (args: 89)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tests/testthat/fixtures/error-backtrace-parent.R` (R) | Magnitude: 0.01 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 7), Space Indentation (indent_spaces: 7)
- `tests/testthat/test-arg.R` (R) | Magnitude: 57.1 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 195), Test Assertions (test: 104), Structural Keywords (return/def/void/export) (structural_boundaries: 47), Calls & Signatures With Arguments (args: 47)
- `tests/testthat/fixtures/error-backtrace-empty.R` (R) | Magnitude: 0.0 | Delta: **0.139** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Global State (globals: 4), Branches & Conditionals (branch: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `man/notes/handling-introspection.R` (R) | Magnitude: 22.56 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Calls & Signatures With Arguments (args: 18), Function Declarations (func_start: 18), Space Indentation (indent_spaces: 12)
- `tests/testthat/test-call.R` (R) | Magnitude: 32.22 | Delta: **0.156** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 521), Test Assertions (test: 365), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 341), Variable Declarations (core_var_decl: 56)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/testthat.R` (R) | Magnitude: 12.08 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Imports & Includes (import: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Test Assertions (test: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/internal/eval.c` (C) | Magnitude: 13.42 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9), Imports & Includes (import: 3)
- `src/rlang/call.c` (C) | Magnitude: 50.88 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Branches & Conditionals (branch: 16), Function Declarations (func_start: 6)
- `tests/testthat/test-hash.R` (R) | Magnitude: 7.1 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 202), Test Assertions (test: 118), Variable Declarations (core_var_decl: 27), snake_case Names (design_snake_case: 27)
- `tests/testthat/test-types.R` (R) | Magnitude: 5.52 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 125), Test Assertions (test: 120), Variable Declarations (core_var_decl: 45), snake_case Names (design_snake_case: 45)
- `tests/testthat/helper-c-api.R` (R) | Magnitude: 14.4 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `src/rlang/state.h` (C) | Magnitude: 6.18 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Imports & Includes (import: 6), Space Indentation (indent_spaces: 6), Calls & Signatures With Arguments (args: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `src/internal/quo.h` (C) | Magnitude: 13.96 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Public / Exported Surface (api: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Preprocessor Directives & Macros (macros: 2), Function Declarations (func_start: 1)
- `src/rlang/attrib.h` (C) | Magnitude: 30.36 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Public / Exported Surface (api: 14), Calls & Signatures With Arguments (args: 10), Space Indentation (indent_spaces: 10)
- `src/rlang/attrib.c` (C) | Magnitude: 25.32 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7)
- `src/internal/internal.c` (C) | Magnitude: 31.86 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 408), Pointers & Addressing (pointers: 273), Imports & Includes (import: 35), Variable Declarations (core_var_decl: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `tests/sink.R` (R) | Magnitude: 13.12 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Defensive Checks (assert/try/guards) (safety: 1), File & Network I/O (io: 1)
- `src/rlang/stack.h` (C) | Magnitude: 7.34 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Public / Exported Surface (api: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 4), Preprocessor Directives & Macros (macros: 2)
- `tests/testthat/test-standalone.R` (R) | Magnitude: 17.26 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Test Assertions (test: 35), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 14), Preprocessor Directives & Macros (macros: 13)
- `src/rlang/rlang.h` (C) | Magnitude: 6.6 | Delta: **0.181** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Imports & Includes (import: 35), Preprocessor Directives & Macros (macros: 6), Public / Exported Surface (api: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 2)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `R/cnd-abort.R` -> **Seungtaek Oh** (100.0% isolated ownership) | Magnitude: 562.52
- `R/deparse.R` -> **Seungtaek Oh** (100.0% isolated ownership) | Magnitude: 477.68
- `R/trace.R` -> **Seungtaek Oh** (100.0% isolated ownership) | Magnitude: 475.48
- `R/operators.R` -> **Seungtaek Oh** (100.0% isolated ownership) | Magnitude: 413.5
- `R/standalone-cli.R` -> **Seungtaek Oh** (100.0% isolated ownership) | Magnitude: 411.64

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `R/cnd-abort.R` -> **Severity: 0.674** (Bridge: 0.0085 * Flux: 79.6192%)
- `R/standalone-cli.R` -> **Severity: 0.633** (Bridge: 0.0237 * Flux: 26.6762%)
- `src/rlang/rlang.c` -> **Severity: 0.407** (Bridge: 0.0162 * Flux: 25.1319%)
- `src/internal/dots.c` -> **Severity: 0.302** (Bridge: 0.003 * Flux: 99.8197%)
- `R/stack.R` -> **Severity: 0.222** (Bridge: 0.0071 * Flux: 31.3493%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/rlang/rlang-types.h` -> **Severity: 9.662** (Embedded: 0.1728 * Error Risk: 55.9244%)
- `src/rlang/obj.h` -> **Severity: 8.851** (Embedded: 0.1718 * Error Risk: 51.5301%)
- `R/stack.R` -> **Severity: 8.056** (Embedded: 0.1811 * Error Risk: 44.4764%)
- `src/rlang/vec.h` -> **Severity: 7.979** (Embedded: 0.1566 * Error Risk: 50.9573%)
- `R/cnd-abort.R` -> **Severity: 7.941** (Embedded: 0.173 * Error Risk: 45.9023%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/rlang/rlang-types.h` -> **Severity: 6497.0** (Blast Radius: 64.97 * Doc Risk: 100.0%)
- `R/cnd-abort.R` -> **Severity: 2989.499** (Blast Radius: 37.111 * Doc Risk: 80.5556%)
- `src/rlang/rlang.h` -> **Severity: 2375.6** (Blast Radius: 23.756 * Doc Risk: 100.0%)
- `R/standalone-purrr.R` -> **Severity: 1958.2** (Blast Radius: 19.582 * Doc Risk: 100.0%)
- `src/rlang/obj.h` -> **Severity: 1480.3** (Blast Radius: 14.803 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 126 literal sites + 11 sites through wrappers = 137
- **`memory_alloc`:** 52 literal sites + 3 sites through wrappers = 55
- **`panics_and_aborts`:** 382 literal sites + 20 sites through wrappers = 402

- `cat_line` (function, debug_prints, primitive): 9 call sites in 6 files -- `R/utils.R`
- `XXH_malloc` (function, memory_alloc, primitive): 3 call sites in 1 files -- `src/internal/xxhash/xxhash.h`
- `abort_call_input_type` (function, panics_and_aborts, primitive): 3 call sites in 2 files -- `R/call.R`
- `low` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `tests/testthat/test-cnd-abort.R`
- `new_environments` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `R/env.R`
- `new_list_of_conditions` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `R/cnd-last.R`
- `bar` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `tests/testthat/test-cnd-entrace.R`
- `c` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `tests/testthat/fixtures/error-backtrace-parent.R`
- `h` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `tests/testthat/fixtures/error-backtrace-conditionMessage.R`
- `h` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `tests/testthat/fixtures/error-backtrace-parent.R`
- `h` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `tests/testthat/fixtures/error-backtrace-rethrown.R`
- `h` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `tests/testthat/fixtures/error-backtrace.R`
*(+6 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 10741 call pairs -- scoped 34.8%, unique 20.3%, ambiguous 3.2%, external 41.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| r | 6451 | 15.8% | 32.9% | 4.9% | 46.4% |
| c | 4281 | 63.5% | 1.4% | 0.7% | 34.4% |
| cpp | 9 | 44.4% | 0.0% | 0.0% | 55.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 194 source files by call graph, 73 headers by include count, 112 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `R/stack.R` | 51 | 174 | 533 |
| `src/rlang/cnd.c` | 50 | 147 | 230 |
| `R/cnd-abort.R` | 47 | 158 | 381 |
| `R/types.R` | 40 | 116 | 336 |
| `R/arg.R` | 26 | 73 | 241 |

| Header | Files that include it |
|---|---|
| `src/rlang/rlang.h` | 78 |
| `src/rlang/rlang-types.h` | 32 |
| `src/internal/internal.h` | 12 |
| `src/internal/utils.h` | 12 |
| `src/internal/vec.h` | 6 |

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
