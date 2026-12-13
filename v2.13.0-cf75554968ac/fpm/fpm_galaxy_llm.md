# ARCHITECTURAL_BRIEF: fpm
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/fortran-lang/fpm` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 293 analyzed artifact(s), 37242 LOC.
- **Load-bearing artifact:** `src/fpm/error.F90` -- 58 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/fpm/manifest/package.f90` -- pulls in 22 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/fpm_compiler.F90` at magnitude 1963.48 (structural weight, not risk).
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
| Total Artifacts | 419 |
| Analyzed Artifacts (Scanned) | 293 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 126 |
| Total LOC | 37242 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 69.9% |
| Dominant Lang | FORTRAN |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3988 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.106 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.1258 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 29 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| FORTRAN | 225 | 33956 | 76.8% |
| MARKDOWN | 20 | 0 | 6.8% |
| C | 17 | 465 | 5.8% |
| YAML | 15 | 1344 | 5.1% |
| SHELL | 10 | 1174 | 3.4% |
| CPP | 2 | 30 | 0.7% |
| MAKEFILE | 2 | 12 | 0.7% |
| PYTHON | 1 | 261 | 0.3% |
| PLAINTEXT | 1 | 0 | 0.3% |

## 4.1 SOURCE ENCODINGS
All 293 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 42%, Large Core Modules (2) 39%, Interface Declarations Files 8%, Large Core Modules 3%, Declarative / Non-Code 2%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 272 | 92.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 21 | 7.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 126*

**Composition by Extension & Reason:**
- `.toml`: 77x Excluded (Unsupported Extension: '.toml'), 2x Unsupported Format (.toml)
- `no_extension`: 34x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ico`: 2x Excluded (Explicitly Denied Extension: '.ico')
- `.c`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.nsi`: 1x Excluded (Unsupported Extension: '.nsi')
- `.patch`: 1x Excluded (Unsupported Extension: '.patch')
- `.h`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 91.6 | 10.8 | 2.4 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 84.0 | 25.9 | 30.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 97.1 | 14.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.9 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 92.2 | 12.4 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 29.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 11.5 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 62.9 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 690 | 68 | 6 | `test/fpm_test/test_toml.f90` |
| cleanup | 365 | 54 | 2 | `test/fpm_test/test_toml.f90` |
| guards | 8185 | 223 | 88 | `src/fpm/dependency.f90` |
| danger | 394 | 70 | 2 | `ci/test_features.sh` |
| concurrency | 250 | 16 | 0 | `src/metapackage/fpm_meta_mpi.f90` |
| connectivity | 1266 | 148 | 13 | `test/fpm_test/test_manifest.f90` |
| io | 783 | 82 | 7 | `test/fpm_test/test_features.f90` |
| crypto | 0 | 0 | 0 | - |
| ipc | 41 | 17 | 0 | `test/new_test/new_test.f90` |
| time | 1 | 1 | 0 | `src/fpm/cmd/new.f90` |
| serialization | 26 | 10 | 0 | `test/cli_test/cli_test.f90` |
| regex | 118 | 10 | 0 | `ci/test_features.sh` |
| events | 4 | 3 | 0 | `.github/workflows/CI.yml` |
| tests | 86 | 9 | 0 | `ci/run_tests.sh` |
| docs | 3808 | 101 | 47 | `src/fpm/dependency.f90` |
| debt | 698 | 115 | 4 | `ci/test_features.sh` |
| mutation | 9716 | 158 | 86 | `src/fpm_compiler.F90` |
| dead_code | 149 | 115 | 1 | `src/fpm_filesystem.F90` |
| credential | 5 | 3 | 0 | `ci/check_ai_attribution.py` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 71 | 20 | 0 | `src/fpm_os.F90` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `test/fpm_test/test_features.f90` (Hits: 114)
- `test/fpm_test/test_source_parsing.f90` (Hits: 83)
- `test/fpm_test/test_manifest.f90` (Hits: 45)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **error.F90** (`src/fpm/error.F90`) — 58 inbound connections
2. **fpm_strings.f90** (`src/fpm_strings.f90`) — 50 inbound connections
3. **fpm_filesystem.F90** (`src/fpm_filesystem.F90`) — 43 inbound connections
4. **iso_fortran_env.f90** (`example_packages/nonintrinsic/src/iso_fortran_env.f90`) — 39 inbound connections
5. **fpm_environment.f90** (`src/fpm_environment.f90`) — 37 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **package.f90** (`src/fpm/manifest/package.f90`) — 22 outbound dependencies
2. **test_toml.f90** (`test/fpm_test/test_toml.f90`) — 22 outbound dependencies
3. **test_manifest.f90** (`test/fpm_test/test_manifest.f90`) — 21 outbound dependencies
4. **fpm.f90** (`src/fpm.f90`) — 19 outbound dependencies
5. **fpm_meta.f90** (`src/fpm_meta.f90`) — 18 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `parse_f_source` **(Many-Argument Workhorses)** (@ `src/fpm_source_parsing.f90`) -> Impact: **210.7** | LOC: 412
- `get_command_line_settings` **(Many-Argument Workhorses)** (@ `src/fpm_command_line.f90`) -> Impact: **175.9** | LOC: 548
- `build_model` **(Many-Argument Workhorses)** (@ `src/fpm.f90`) -> Impact: **149.7** | LOC: 311
- `dump_to_toml` **(Many-Argument Workhorses)** (@ `src/fpm/manifest/feature.f90`) -> Impact: **128.4** | LOC: 208
- `build_target_list` **(Many-Argument Workhorses)** (@ `src/fpm_targets.f90`) -> Impact: **128.4** | LOC: 248
- `feature_is_same` **(Defensive Guards)** (@ `src/fpm/manifest/feature.f90`) -> Impact: **127.6** | LOC: 128
- `mpi_wrapper_query` **(Compute Cores)** (@ `src/metapackage/fpm_meta_mpi.f90`) -> Impact: **124.0** | LOC: 246
- `init_feature_components` **(Many-Argument Workhorses)** (@ `src/fpm/manifest/feature.f90`) -> Impact: **115.6** | LOC: 157
- `load_from_toml` **(Many-Argument Workhorses)** (@ `src/fpm/manifest/feature.f90`) -> Impact: **110.3** | LOC: 207
- `resolve_target_linking` **(Many-Argument Workhorses)** (@ `src/fpm_targets.f90`) -> Impact: **107.1** | LOC: 218

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src` | 22 | 12231.32 | 33.03% | 14.41% |
| `test/fpm_test` | 16 | 6149.74 | 8.98% | 0.0% |
| `src/fpm/manifest` | 15 | 4655.5 | 25.55% | 1.47% |
| `src/fpm` | 9 | 2848.56 | 26.27% | 3.82% |
| `src/metapackage` | 9 | 2156.36 | 27.03% | 5.65% |
| `src/fpm/cmd` | 5 | 566.66 | 39.81% | 3.31% |
| `ci` | 10 | 306.19 | 33.74% | 0.0% |
| `.github/workflows` | 6 | 269.2 | 9.5% | 8.48% |
| `example_packages/features_per_compiler/app` | 1 | 244.78 | 80.8% | 0.0% |
| `test/cli_test` | 1 | 230.56 | 40.1% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/ISSUE_TEMPLATE/01_bug.yaml` -> **97.0688%** Exposure
- `example_packages/version_file/app/main.f90` -> **97.0688%** Exposure
- `src/fpm_environment.c` -> **97.0688%** Exposure
- `example_packages/app_with_c/app/main.f90` -> **81.7574%** Exposure
- `example_packages/include_directory_with_spaces/app/main.f90` -> **81.7574%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `example_packages/link_external/src/wrapped_gemv.f90` -> **100.0%** Exposure
- `src/fpm.f90` -> **100.0%** Exposure
- `src/fpm/versioning.f90` -> **100.0%** Exposure
- `src/fpm_backend.F90` -> **100.0%** Exposure
- `src/fpm_compiler.F90` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/filesystem_utilities.c` -> **8** Orphaned Functions | **0** Duplicates
- `src/fpm_environment.c` -> **3** Orphaned Functions | **0** Duplicates
- `.github/workflows/CI.yml` -> **0** Orphaned Functions | **2** Duplicates
- `example_packages/app_with_c/app/main.f90` -> **2** Orphaned Functions | **0** Duplicates
- `example_packages/include_directory_with_spaces/app/main.f90` -> **2** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `787` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/fpm_compiler.F90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.844)
- **Top Global Matches:** file_cluster_4: 6.844, file_cluster_6: 10.435, file_cluster_9: 11.849
- **Magnitude:** 1963.48 | **LOC:** 2492 | **CtrlFlow:** 24.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **11**; blast radius 6.908; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (84.8%), Guard Balance (formerly Safety Score) (57.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 26.2295% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_feature_flag` **(Many-Argument Workhorses)** (Impact: 80.4)
  * `match_compiler_type` **(Compute Cores)** (Impact: 47.8)
  * `make_archive` **(Many-Argument Workhorses)** (Impact: 46.5)
  * `compile_object` **(Many-Argument Workhorses)** (Impact: 37.8)
  * `compiler_id_name` **(Defensive Guards)** (Impact: 36.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 261 instances
* *State Mutation (weighted view):* 889
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 391`, Structural Keywords (return/def/void/export) `structural_boundaries: 425`, Calls & Signatures With Arguments `args: 328`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 367`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 25`, Public / Exported Surface `api: 58`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 300`, Documentation Blocks `doc: 265`, Immutability (const/readonly/final) `immutability_locks: 143`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.908
  * `Betweenness (structural):` 0.000853 | `Closeness (structural):` 0.091379
  * `Imports (Out-Degree: 8):` fpm_compile_commands, fpm_environment, fpm_error, fpm_filesystem, fpm_strings, fpm_toml, fpm_versioning, iso_c_binding...
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `src/metapackage/fpm_meta_mpi.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.938)
- **Top Global Matches:** file_cluster_8: 6.938, file_cluster_6: 16.302, file_cluster_3: 21.483
- **Magnitude:** 1479.0 | **LOC:** 1292 | **CtrlFlow:** 34.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 1.989; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (57.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 5.1282% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mpi_wrapper_query` **(Compute Cores)** (Impact: 124.0)
  * `msmpi_init` **(Many-Argument Workhorses)** (Impact: 84.9)
  * `find_command_location` **(Many-Argument Workhorses)** (Impact: 55.6)
  * `mpi_wrappers` **(Many-Argument Workhorses)** (Impact: 54.2)
  * `mpi_compiler_match` **(Many-Argument Workhorses)** (Impact: 48.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Race Conditions:* 45 instances
* *Amplified Cascading Flux:* 141 instances
* *Async & Concurrency (weighted view):* 317
* *Manual Memory Allocation (weighted view):* 6
* *State Mutation (weighted view):* 440
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 246`, Structural Keywords (return/def/void/export) `structural_boundaries: 192`, Calls & Signatures With Arguments `args: 117`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 158`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 92`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 150`, Documentation Blocks `doc: 46`, Test Assertions `test: 3`, Immutability (const/readonly/final) `immutability_locks: 51`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.989
  * `Betweenness (structural):` 7.6e-05 | `Closeness (structural):` 0.012949
  * `Imports (Out-Degree: 11):` fpm_compiler, fpm_environment, fpm_error, fpm_filesystem, fpm_manifest_metapackages, fpm_meta_base, fpm_meta_util, fpm_os...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/fpm_source_parsing.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.247)
- **Top Global Matches:** file_cluster_6: 7.247, file_cluster_4: 11.129, file_cluster_8: 15.831
- **Magnitude:** 1437.78 | **LOC:** 1483 | **CtrlFlow:** 27.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 2.37; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.0%), Connectivity (formerly Api Exposure) (50.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 4.2553% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_f_source` **(Many-Argument Workhorses)** (Impact: 210.7)
  * `parse_use_statement` **(Many-Argument Workhorses)** (Impact: 53.6)
  * `parse_if_condition` **(Many-Argument Workhorses)** (Impact: 51.3)
  * `parse_sequence` **(Many-Argument Workhorses)** (Impact: 49.4)
  * `parse_cpp_condition` **(Many-Argument Workhorses)** (Impact: 37.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 229 instances
* *Manual Memory Allocation (weighted view):* 20
* *State Mutation (weighted view):* 699
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 221`, Structural Keywords (return/def/void/export) `structural_boundaries: 238`, Calls & Signatures With Arguments `args: 152`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 241`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 23`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 147`, Documentation Blocks `doc: 112`, Immutability (const/readonly/final) `immutability_locks: 51`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.37
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.023116
  * `Imports (Out-Degree: 6):` fpm_error, fpm_filesystem, fpm_manifest_preprocess, fpm_model, fpm_strings, iso_fortran_env
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/fpm/dependency.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.115)
- **Top Global Matches:** file_cluster_6: 7.115, file_cluster_4: 12.161, file_cluster_8: 14.494
- **Magnitude:** 1284.04 | **LOC:** 1870 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **15**; blast radius 3.05; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (34.8%), Guard Balance (formerly Safety Score) (33.6%)
- **Documentation Coverage:** 8.8608% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dependency_has_changed` **(Defensive Guards)** (Impact: 68.0)
  * `add_project_dependencies` **(Defensive Guards)** (Impact: 54.4)
  * `check_and_read_pkg_data` **(Many-Argument Workhorses)** (Impact: 51.1)
  * `resolve_dependency` **(Defensive Guards)** (Impact: 49.6)
  * `load_cache_from_toml` **(Defensive Guards)** (Impact: 43.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 11 instances
* *Amplified Cascading Flux:* 127 instances
* *Manual Memory Allocation (weighted view):* 9
* *State Mutation (weighted view):* 392
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 308`, Structural Keywords (return/def/void/export) `structural_boundaries: 376`, Calls & Signatures With Arguments `args: 217`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 138`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 27`, Public / Exported Surface `api: 36`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 370`, Documentation Blocks `doc: 290`, Immutability (const/readonly/final) `immutability_locks: 61`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.05
  * `Betweenness (structural):` 0.002087 | `Closeness (structural):` 0.050098
  * `Imports (Out-Degree: 13):` fpm_downloader, fpm_environment, fpm_error, fpm_filesystem, fpm_git, fpm_manifest, fpm_manifest_dependency, fpm_manifest_preprocess...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/fpm_targets.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.928)
- **Top Global Matches:** file_cluster_4: 6.928, file_cluster_6: 10.924, file_cluster_9: 11.426
- **Magnitude:** 1282.48 | **LOC:** 1719 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **12**; blast radius 3.973; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (70.0%), Guard Balance (formerly Safety Score) (57.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 31.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_target_list` **(Many-Argument Workhorses)** (Impact: 128.4)
  * `resolve_target_linking` **(Many-Argument Workhorses)** (Impact: 107.1)
  * `prune_build_targets` **(Many-Argument Workhorses)** (Impact: 59.6)
  * `info` **(Defensive Guards)** (Impact: 26.9)
  * `find_module_dependency` **(Defensive Guards)** (Impact: 24.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 184 instances
* *Manual Memory Allocation (weighted view):* 19
* *State Mutation (weighted view):* 595
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 238`, Structural Keywords (return/def/void/export) `structural_boundaries: 234`, Calls & Signatures With Arguments `args: 180`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 227`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 40`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 205`, Documentation Blocks `doc: 157`, Immutability (const/readonly/final) `immutability_locks: 70`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.973
  * `Betweenness (structural):` 0.001265 | `Closeness (structural):` 0.035025
  * `Imports (Out-Degree: 11):` fpm_compiler, fpm_environment, fpm_error, fpm_filesystem, fpm_manifest_library, fpm_manifest_preprocess, fpm_model, fpm_sources...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `src/fpm_strings.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.98)
- **Top Global Matches:** file_cluster_4: 6.98, file_cluster_15: 9.992, file_cluster_9: 10.36
- **Magnitude:** 1257.36 | **LOC:** 1701 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **50** in-repo importer(s); it depends on **2**; blast radius 55.199; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (87.6%), Guard Balance (formerly Safety Score) (66.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 32.9268% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `split` **(Many-Argument Workhorses)** (Impact: 88.9)
  * `join` **(Many-Argument Workhorses)** (Impact: 52.7)
  * `is_valid_feature_name` **(Compute Cores)** (Impact: 25.3)
  * `remove_characters_in_set` **(Defensive Guards)** (Impact: 22.0)
  * `notabs` **(Many-Argument Workhorses)** (Impact: 20.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 208 instances
* *Manual Memory Allocation (weighted view):* 11
* *State Mutation (weighted view):* 646
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 182`, Structural Keywords (return/def/void/export) `structural_boundaries: 280`, Calls & Signatures With Arguments `args: 192`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* State Mutation `state_mutation: 230`, Commented-Out Code `dead_code: 10`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 41`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 167`, Documentation Blocks `doc: 80`, Immutability (const/readonly/final) `immutability_locks: 92`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 55.199
  * `Betweenness (structural):` 9.1e-05 | `Closeness (structural):` 0.191555
  * `Imports (Out-Degree: 1):` iso_c_binding, iso_fortran_env
  * `Imported By (In-Degree: 50):` (Excluded from Brief to save tokens)

### `src/fpm_filesystem.F90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.876)
- **Top Global Matches:** file_cluster_4: 6.876, file_cluster_6: 9.122, file_cluster_15: 13.025
- **Magnitude:** 1163.52 | **LOC:** 1586 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **43** in-repo importer(s); it depends on **6**; blast radius 20.788; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (87.0%), Guard Balance (formerly Safety Score) (55.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 35.6322% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Many-Argument Workhorses)** (Impact: 80.9)
  * `run_argv` **(Many-Argument Workhorses)** (Impact: 76.4)
  * `getfile` **(Many-Argument Workhorses)** (Impact: 46.2)
  * `join_path` **(Many-Argument Workhorses)** (Impact: 39.2)
  * `list_files` **(Many-Argument Workhorses)** (Impact: 36.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 157 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 13
* *State Mutation (weighted view):* 476
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 227`, Structural Keywords (return/def/void/export) `structural_boundaries: 278`, Calls & Signatures With Arguments `args: 201`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 162`, Commented-Out Code `dead_code: 10`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 23`, Public / Exported Surface `api: 41`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 173`, Documentation Blocks `doc: 68`, Immutability (const/readonly/final) `immutability_locks: 65`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 20.788
  * `Betweenness (structural):` 0.000319 | `Closeness (structural):` 0.170275
  * `Imports (Out-Degree: 4):` fpm_environment, fpm_error, fpm_strings, iso_c_binding, iso_fortran_env, shlex_module
  * `Imported By (In-Degree: 43):` (Excluded from Brief to save tokens)

### `src/fpm/manifest/feature_collection.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.863)
- **Top Global Matches:** file_cluster_4: 6.863, file_cluster_6: 10.927, file_cluster_9: 11.342
- **Magnitude:** 994.46 | **LOC:** 1370 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **14**; blast radius 2.202; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.5%), Complexity Load (formerly Cognitive Load) (36.6%)
- **Documentation Coverage:** 4.4776% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `traverse_feature_table` **(Many-Argument Workhorses)** (Impact: 70.5)
  * `merge_feature_configs` **(Defensive Guards)** (Impact: 52.0)
  * `check_collection` **(Defensive Guards)** (Impact: 31.3)
  * `merge_preprocess_arrays` **(Defensive Guards)** (Impact: 29.2)
  * `merge_executable_arrays` **(Defensive Guards)** (Impact: 28.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 126 instances
* *Manual Memory Allocation (weighted view):* 34
* *State Mutation (weighted view):* 395
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 190`, Structural Keywords (return/def/void/export) `structural_boundaries: 211`, Calls & Signatures With Arguments `args: 158`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 143`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 31`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 254`, Documentation Blocks `doc: 61`, Immutability (const/readonly/final) `immutability_locks: 42`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.202
  * `Betweenness (structural):` 8.5e-05 | `Closeness (structural):` 0.035518
  * `Imports (Out-Degree: 13):` fpm_compiler, fpm_environment, fpm_error, fpm_manifest_dependency, fpm_manifest_example, fpm_manifest_executable, fpm_manifest_feature, fpm_manifest_metapackages...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/fpm.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.254)
- **Top Global Matches:** file_cluster_6: 7.254, file_cluster_4: 11.005, file_cluster_8: 15.97
- **Magnitude:** 945.32 | **LOC:** 1143 | **CtrlFlow:** 26.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **19**; blast radius 3.26; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (64.4%), Connectivity (formerly Api Exposure) (58.3%), Guard Balance (formerly Safety Score) (58.0%)
- **Documentation Coverage:** 43.2432% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_model` **(Many-Argument Workhorses)** (Impact: 149.7)
  * `cmd_run` **(Many-Argument Workhorses)** (Impact: 70.9)
  * `check_module_names` **(Many-Argument Workhorses)** (Impact: 34.0)
  * `set_library_path` **(Defensive Guards)** (Impact: 28.2)
  * `new_compiler_flags` **(Defensive Guards)** (Impact: 26.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 122 instances
* *Async & Concurrency (weighted view):* 36
* *Manual Memory Allocation (weighted view):* 14
* *State Mutation (weighted view):* 400
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 196`, Structural Keywords (return/def/void/export) `structural_boundaries: 127`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 156`
* *Architecture:* File & Network I/O `io: 27`, Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 132`, Documentation Blocks `doc: 18`, Locks & Synchronization `sync_locks: 16`, Immutability (const/readonly/final) `immutability_locks: 18`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.26
  * `Betweenness (structural):` 0.002307 | `Closeness (structural):` 0.025218
  * `Imports (Out-Degree: 18):` fpm_backend, fpm_build_lock, fpm_command_line, fpm_compiler, fpm_dependency, fpm_environment, fpm_error, fpm_filesystem...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `test/fpm_test/test_source_parsing.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.324)
- **Top Global Matches:** file_cluster_6: 8.324, file_cluster_4: 8.985, file_cluster_9: 14.167
- **Magnitude:** 924.76 | **LOC:** 2601 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 1.981; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (52.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.2%), Complexity Load (formerly Cognitive Load) (6.0%)
- **Documentation Coverage:** 5.1282% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_if_macro_truthy_from_define` **(Compute Cores)** (Impact: 39.1)
  * `test_conditional_if_defined` **(Defensive Guards)** (Impact: 33.1)
  * `test_conditional_compilation_post_elif` **(Compute Cores)** (Impact: 33.0)
  * `test_conditional_compilation_nested_elif` **(Defensive Guards)** (Impact: 29.2)
  * `test_use_statement` **(Defensive Guards)** (Impact: 28.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 25 instances
* *Amplified Cascading Flux:* 87 instances
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 273
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 265`, Structural Keywords (return/def/void/export) `structural_boundaries: 380`, Calls & Signatures With Arguments `args: 166`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 99`
* *Architecture:* File & Network I/O `io: 83`, Public / Exported Surface `api: 40`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 204`, Documentation Blocks `doc: 85`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 39`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.981
  * `Betweenness (structural):` 2.4e-05 | `Closeness (structural):` 0.003425
  * `Imports (Out-Degree: 7):` fpm_error, fpm_filesystem, fpm_manifest_preprocess, fpm_model, fpm_source_parsing, fpm_strings, testsuite
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/fpm_model.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.622)
- **Top Global Matches:** file_cluster_8: 6.622, file_cluster_6: 13.371, file_cluster_4: 21.94
- **Magnitude:** 851.4 | **LOC:** 1200 | **CtrlFlow:** 34.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **12**; blast radius 4.915; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (59.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (39.7%)
- **Documentation Coverage:** 28.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `model_is_same` **(Defensive Guards)** (Impact: 81.8)
  * `model_dump_to_toml` **(Defensive Guards)** (Impact: 60.9)
  * `model_load_from_toml` **(Many-Argument Workhorses)** (Impact: 60.0)
  * `srcfile_is_same` **(Defensive Guards)** (Impact: 49.2)
  * `package_load_from_toml` **(Defensive Guards)** (Impact: 42.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 85 instances
* *Manual Memory Allocation (weighted view):* 6
* *State Mutation (weighted view):* 267
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 261`, Structural Keywords (return/def/void/export) `structural_boundaries: 275`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 97`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 17`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 249`, Documentation Blocks `doc: 144`, Immutability (const/readonly/final) `immutability_locks: 35`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.915
  * `Betweenness (structural):` 0.002716 | `Closeness (structural):` 0.065458
  * `Imports (Out-Degree: 11):` fpm_compiler, fpm_dependency, fpm_environment, fpm_error, fpm_manifest_fortran, fpm_manifest_platform, fpm_manifest_preprocess, fpm_strings...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `src/fpm/manifest/feature.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.099)
- **Top Global Matches:** file_cluster_8: 10.099, file_cluster_3: 15.005, file_cluster_6: 22.264
- **Magnitude:** 843.84 | **LOC:** 1201 | **CtrlFlow:** 34.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **17**; blast radius 2.35; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (30.0%), Complexity Load (formerly Cognitive Load) (25.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dump_to_toml` **(Many-Argument Workhorses)** (Impact: 128.4)
  * `feature_is_same` **(Defensive Guards)** (Impact: 127.6)
  * `init_feature_components` **(Many-Argument Workhorses)** (Impact: 115.6)
  * `load_from_toml` **(Many-Argument Workhorses)** (Impact: 110.3)
  * `info` **(Defensive Guards)** (Impact: 45.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Cascading Flux:* 55 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 18
* *State Mutation (weighted view):* 166
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 275`, Structural Keywords (return/def/void/export) `structural_boundaries: 243`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 56`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 12`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 252`, Documentation Blocks `doc: 100`, Immutability (const/readonly/final) `immutability_locks: 20`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.35
  * `Betweenness (structural):` 0.000143 | `Closeness (structural):` 0.037182
  * `Imports (Out-Degree: 16):` fpm_compiler, fpm_environment, fpm_error, fpm_manifest_build, fpm_manifest_dependency, fpm_manifest_example, fpm_manifest_executable, fpm_manifest_fortran...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `test/fpm_test/test_features.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.938)
- **Top Global Matches:** file_cluster_4: 7.938, file_cluster_6: 10.516, file_cluster_9: 11.783
- **Magnitude:** 786.86 | **LOC:** 1897 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 1.981; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (51.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.8%), Complexity Load (formerly Cognitive Load) (9.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_dependency_features_specification` **(Defensive Guards)** (Impact: 30.6)
  * `test_feature_extract_test_configs` **(Defensive Guards)** (Impact: 28.6)
  * `test_feature_extract_example_configs` **(Defensive Guards)** (Impact: 28.6)
  * `test_feature_compiler_flags_integration` **(Defensive Guards)** (Impact: 28.0)
  * `test_feature_extract_dependencies_examples` **(Defensive Guards)** (Impact: 26.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 25 instances
* *Amplified Cascading Flux:* 88 instances
* *Manual Memory Allocation (weighted view):* 6
* *State Mutation (weighted view):* 274
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 203`, Structural Keywords (return/def/void/export) `structural_boundaries: 281`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 98`
* *Architecture:* File & Network I/O `io: 114`, Public / Exported Surface `api: 32`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 176`, Documentation Blocks `doc: 60`, Resource Cleanup (close/free/dispose) `cleanup: 30`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.981
  * `Betweenness (structural):` 0.000105 | `Closeness (structural):` 0.003425
  * `Imports (Out-Degree: 12):` fpm, fpm_command_line, fpm_compiler, fpm_environment, fpm_filesystem, fpm_manifest, fpm_manifest_feature, fpm_manifest_feature_collection...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/fpm_command_line.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.143)
- **Top Global Matches:** file_cluster_6: 6.143, file_cluster_4: 9.28, file_cluster_8: 16.208
- **Magnitude:** 757.68 | **LOC:** 1836 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **8**; blast radius 4.447; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 44.8276% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_command_line_settings` **(Many-Argument Workhorses)** (Impact: 175.9)
  * `build_settings` **(Many-Argument Workhorses)** (Impact: 65.7)
  * `parse_features` **(Defensive Guards)** (Impact: 10.6)
  * `check_jobs_flag` **(Compute Cores)** (Impact: 10.2)
  * `validate_build_dir` **(Defensive Guards)** (Impact: 10.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 111 instances
* *Manual Memory Allocation (weighted view):* 14
* *State Mutation (weighted view):* 385
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 150`, Structural Keywords (return/def/void/export) `structural_boundaries: 193`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* State Mutation `state_mutation: 163`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 12`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 83`, Documentation Blocks `doc: 45`, Immutability (const/readonly/final) `immutability_locks: 19`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.447
  * `Betweenness (structural):` 0.000477 | `Closeness (structural):` 0.054795
  * `Imports (Out-Degree: 7):` M_CLI2, fpm_environment, fpm_error, fpm_filesystem, fpm_os, fpm_release, fpm_strings, iso_fortran_env
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `test/fpm_test/test_toml.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.841)
- **Top Global Matches:** file_cluster_15: 6.841, file_cluster_2: 7.675, file_cluster_16: 7.724
- **Magnitude:** 709.48 | **LOC:** 1407 | **CtrlFlow:** 7.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **22**; blast radius 1.981; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (56.1%), Guard Balance (formerly Safety Score) (53.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (20.6%)
- **Documentation Coverage:** 25.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `string_array_roundtrip` **(Defensive Guards)** (Impact: 21.3)
  * `dependency_node_roundtrip` **(Defensive Guards)** (Impact: 20.5)
  * `package_roundtrip` **(Defensive Guards)** (Impact: 15.4)
  * `dependency_tree_roundtrip` **(Defensive Guards)** (Impact: 14.4)
  * `dependency_config_roundtrip` **(Defensive Guards)** (Impact: 13.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 51 instances
* *Amplified Cascading Flux:* 53 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 7
* *State Mutation (weighted view):* 446
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 157`, Calls & Signatures With Arguments `args: 112`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 340`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 38`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 176`, Documentation Blocks `doc: 84`, Immutability (const/readonly/final) `immutability_locks: 19`, Resource Cleanup (close/free/dispose) `cleanup: 47`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.981
  * `Betweenness (structural):` 0.0001 | `Closeness (structural):` 0.003425
  * `Imports (Out-Degree: 21):` fpm_compiler, fpm_dependency, fpm_environment, fpm_error, fpm_git, fpm_manifest_dependency, fpm_manifest_executable, fpm_manifest_feature_collection...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/fpm_test/test_package_dependencies.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.016)
- **Top Global Matches:** file_cluster_15: 7.016, file_cluster_16: 7.664, file_cluster_11: 7.924
- **Magnitude:** 697.76 | **LOC:** 1922 | **CtrlFlow:** 12.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 1.981; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (57.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.5%), Complexity Load (formerly Cognitive Load) (5.6%)
- **Documentation Coverage:** 48.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_fetch_only_test_project` **(Defensive Guards)** (Impact: 37.0)
  * `test_cache_preserves_features` **(Defensive Guards)** (Impact: 20.9)
  * `test_metapackage_override` **(Defensive Guards)** (Impact: 17.2)
  * `test_non_updated_dependencies` **(Defensive Guards)** (Impact: 16.8)
  * `test_update_dependencies` **(Defensive Guards)** (Impact: 16.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 49 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 207
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 165`, Structural Keywords (return/def/void/export) `structural_boundaries: 288`, Calls & Signatures With Arguments `args: 159`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 109`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 51`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 278`, Documentation Blocks `doc: 64`, Immutability (const/readonly/final) `immutability_locks: 12`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.981
  * `Betweenness (structural):` 6.7e-05 | `Closeness (structural):` 0.003425
  * `Imports (Out-Degree: 16):` fpm_cmd_update, fpm_command_line, fpm_dependency, fpm_downloader, fpm_environment, fpm_filesystem, fpm_manifest, fpm_manifest_dependency...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/fpm_test/test_module_dependencies.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.887)
- **Top Global Matches:** file_cluster_15: 7.887, file_cluster_16: 8.519, file_cluster_4: 8.561
- **Magnitude:** 687.16 | **LOC:** 1233 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 2.191; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (56.3%), Guard Balance (formerly Safety Score) (53.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (15.2%)
- **Documentation Coverage:** 10.3448% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_target` **(Many-Argument Workhorses)** (Impact: 52.5)
  * `test_scope` **(Defensive Guards)** (Impact: 15.1)
  * `test_scope` **(Defensive Guards)** (Impact: 15.0)
  * `test_tree_shake_module` **(Defensive Guards)** (Impact: 14.8)
  * `test_tree_shake_subprogram_with_module` **(Defensive Guards)** (Impact: 14.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 76 instances
* *State Mutation (weighted view):* 377
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 166`, Calls & Signatures With Arguments `args: 109`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 225`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 151`, Documentation Blocks `doc: 66`, Immutability (const/readonly/final) `immutability_locks: 32`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.191
  * `Betweenness (structural):` 0.000433 | `Closeness (structural):` 0.006849
  * `Imports (Out-Degree: 6):` fpm, fpm_compiler, fpm_model, fpm_strings, fpm_targets, testsuite
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/fpm/manifest/package.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 8.685)
- **Top Global Matches:** file_cluster_3: 8.685, file_cluster_8: 17.131, file_cluster_6: 29.887
- **Magnitude:** 584.06 | **LOC:** 924 | **CtrlFlow:** 30.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **22**; blast radius 2.48; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (36.9%), Complexity Load (formerly Cognitive Load) (32.9%)
- **Documentation Coverage:** 11.5385% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `info` **(Many-Argument Workhorses)** (Impact: 64.6)
  * `new_package` **(Many-Argument Workhorses)** (Impact: 59.3)
  * `load_from_toml` **(Defensive Guards)** (Impact: 41.6)
  * `manifest_is_same` **(Defensive Guards)** (Impact: 40.6)
  * `print_feature_collection` **(Defensive Guards)** (Impact: 35.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 10 instances
* *Amplified Cascading Flux:* 56 instances
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 169
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 165`, Structural Keywords (return/def/void/export) `structural_boundaries: 156`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 57`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 12`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 154`, Documentation Blocks `doc: 103`, Immutability (const/readonly/final) `immutability_locks: 26`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.48
  * `Betweenness (structural):` 0.002306 | `Closeness (structural):` 0.043944
  * `Imports (Out-Degree: 21):` fpm_compiler, fpm_environment, fpm_error, fpm_filesystem, fpm_manifest_build, fpm_manifest_dependency, fpm_manifest_example, fpm_manifest_executable...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `test/fpm_test/test_manifest.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.77)
- **Top Global Matches:** file_cluster_15: 6.77, file_cluster_16: 7.592, file_cluster_2: 7.634
- **Magnitude:** 500.08 | **LOC:** 1942 | **CtrlFlow:** 9.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **21**; blast radius 1.981; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (62.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (34.7%), Complexity Load (formerly Cognitive Load) (3.1%)
- **Documentation Coverage:** 7.8125% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_dependency_features_present` **(Defensive Guards)** (Impact: 30.7)
  * `test_dependency_profile_present` **(Defensive Guards)** (Impact: 22.9)
  * `test_valid_manifest` **(Defensive Guards)** (Impact: 21.7)
  * `test_profiles` **(Defensive Guards)** (Impact: 14.3)
  * `test_features_demo_serialization` **(Defensive Guards)** (Impact: 13.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 13 instances
* *Amplified Cascading Flux:* 13 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 59
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 118`, Structural Keywords (return/def/void/export) `structural_boundaries: 296`, Calls & Signatures With Arguments `args: 201`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 33`
* *Architecture:* File & Network I/O `io: 45`, Public / Exported Surface `api: 65`, Imports & Includes `import: 57`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 223`, Documentation Blocks `doc: 124`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.981
  * `Betweenness (structural):` 0.000104 | `Closeness (structural):` 0.003425
  * `Imports (Out-Degree: 20):` fpm_compiler, fpm_environment, fpm_error, fpm_filesystem, fpm_manifest, fpm_manifest_build, fpm_manifest_dependency, fpm_manifest_example...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/filesystem_utilities.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.148)
- **Top Global Matches:** file_cluster_6: 9.148, file_cluster_8: 11.451, file_cluster_4: 16.202
- **Magnitude:** 433.46 | **LOC:** 421 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 1.881; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.6%), Guard Balance (formerly Safety Score) (80.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `c_run_argv` **(Many-Argument Workhorses)** (Impact: 106.7)
  * `win_quote_arg` **(Compute Cores)** (Impact: 30.6)
    * *Intent:* /* Quote one argv token using the CommandLineToArgvW rules so that CreateProcess reconstructs the ex...
  * `c_lock_file` **(Compute Cores)** (Impact: 19.2)
    * *Intent:* other error. The lock lasts until c_unlock_file, or until the process exits. */
  * `c_mkdir_p` **(Compute Cores)** (Impact: 19.1)
  * `c_is_dir` **(Parameter Forwarders)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 76 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 232
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 80`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 9`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 14`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.881
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` dirent.h, errno.h, fcntl.h, spawn.h, stdint.h, stdlib.h, string.h, file.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/fpm/manifest/dependency.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.246)
- **Top Global Matches:** file_cluster_8: 10.246, file_cluster_3: 17.487, file_cluster_6: 21.288
- **Magnitude:** 430.48 | **LOC:** 709 | **CtrlFlow:** 30.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **10**; blast radius 5.346; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (26.6%), Complexity Load (formerly Cognitive Load) (26.5%)
- **Documentation Coverage:** 15.3846% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check` **(Defensive Guards)** (Impact: 47.7)
  * `new_dependency` **(Defensive Guards)** (Impact: 46.6)
  * `manifest_has_changed` **(Defensive Guards)** (Impact: 45.3)
  * `dependency_is_same` **(Defensive Guards)** (Impact: 44.0)
  * `new_dependencies` **(Many-Argument Workhorses)** (Impact: 33.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 17 instances
* *Amplified Cascading Flux:* 30 instances
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 122`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 31`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 10`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 155`, Documentation Blocks `doc: 98`, Immutability (const/readonly/final) `immutability_locks: 15`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.346
  * `Betweenness (structural):` 0.00062 | `Closeness (structural):` 0.069438
  * `Imports (Out-Degree: 9):` fpm_environment, fpm_error, fpm_filesystem, fpm_git, fpm_manifest_metapackages, fpm_manifest_preprocess, fpm_strings, fpm_toml...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `src/fpm_environment.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.792)
- **Top Global Matches:** file_cluster_4: 7.792, file_cluster_9: 10.157, file_cluster_15: 10.235
- **Magnitude:** 411.48 | **LOC:** 538 | **CtrlFlow:** 27.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **37** in-repo importer(s); it depends on **4**; blast radius 19.699; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (92.2%), Guard Balance (formerly Safety Score) (58.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 32.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_env` **(Defensive Guards)** (Impact: 27.7)
  * `get_os_type` **(I/O & Config Routines)** (Impact: 26.6)
  * `library_filename` **(Defensive Guards)** (Impact: 24.0)
  * `OS_NAME` **(Defensive Guards)** (Impact: 19.2)
  * `match_os_type` **(Defensive Guards)** (Impact: 17.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 63 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 198
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 72`, Commented-Out Code `dead_code: 2`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 31`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 66`, Documentation Blocks `doc: 37`, Immutability (const/readonly/final) `immutability_locks: 29`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 19.699
  * `Betweenness (structural):` 0.000127 | `Closeness (structural):` 0.152381
  * `Imports (Out-Degree: 3):` fpm_error, fpm_strings, iso_c_binding, iso_fortran_env
  * `Imported By (In-Degree: 37):` (Excluded from Brief to save tokens)

### `src/fpm/toml.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.065)
- **Top Global Matches:** file_cluster_15: 7.065, file_cluster_16: 7.721, file_cluster_17: 8.34
- **Magnitude:** 391.88 | **LOC:** 997 | **CtrlFlow:** 13.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **30** in-repo importer(s); it depends on **8**; blast radius 16.82; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (80.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (21.3%), Complexity Load (formerly Cognitive Load) (10.9%)
- **Documentation Coverage:** 6.7797% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_list` **(Many-Argument Workhorses)** (Impact: 23.0)
  * `get_list` **(Defensive Guards)** (Impact: 22.4)
  * `load_from_text` **(Defensive Guards)** (Impact: 19.7)
  * `check_keys` **(Defensive Guards)** (Impact: 16.6)
  * `set_character` **(Defensive Guards)** (Impact: 16.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 26 instances
* *Manual Memory Allocation (weighted view):* 11
* *State Mutation (weighted view):* 79
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 73`, Structural Keywords (return/def/void/export) `structural_boundaries: 202`, Calls & Signatures With Arguments `args: 203`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 27`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 30`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 204`, Documentation Blocks `doc: 179`, Immutability (const/readonly/final) `immutability_locks: 55`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.82
  * `Betweenness (structural):` 0.000308 | `Closeness (structural):` 0.127893
  * `Imports (Out-Degree: 4):` fpm_error, fpm_filesystem, fpm_strings, iso_fortran_env, jonquil, tomlf, tomlf_de_lexer, tomlf_de_parser
  * `Imported By (In-Degree: 30):` (Excluded from Brief to save tokens)

### `test/fpm_test/test_compiler.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.389)
- **Top Global Matches:** file_cluster_9: 6.389, file_cluster_15: 7.348, file_cluster_16: 8.045
- **Magnitude:** 373.02 | **LOC:** 739 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 1.981; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (50.0%), Guard Balance (formerly Safety Score) (49.4%), Complexity Load (formerly Cognitive Load) (11.1%)
- **Documentation Coverage:** 36.8421% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_check_fortran_source_runs` **(Compute Cores)** (Impact: 24.6)
  * `test_classic_flang` **(Defensive Guards)** (Impact: 19.9)
  * `test_archive_drops_stale_members` **(Defensive Guards)** (Impact: 18.5)
  * `test_check_cxx_source_runs` **(Defensive Guards)** (Impact: 18.4)
  * `test_check_c_source_runs` **(Defensive Guards)** (Impact: 16.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 99`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 52`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 64`, Documentation Blocks `doc: 61`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.981
  * `Betweenness (structural):` 1.5e-05 | `Closeness (structural):` 0.003425
  * `Imports (Out-Degree: 7):` fpm_command_line, fpm_compile_commands, fpm_compiler, fpm_environment, fpm_filesystem, fpm_strings, testsuite
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/fpm_test/test_backend.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 5.88)
- **Top Global Matches:** file_cluster_9: 5.88, file_cluster_15: 7.932, file_cluster_16: 8.623
- **Magnitude:** 364.6 | **LOC:** 703 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 1.981; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (47.4%), Complexity Load (formerly Cognitive Load) (17.0%)
- **Documentation Coverage:** 18.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_target_sort` **(Compute Cores)** (Impact: 18.7)
  * `test_schedule_targets` **(Defensive Guards)** (Impact: 16.0)
  * `test_target_sort_failed_link` **(Defensive Guards)** (Impact: 15.2)
  * `test_target_shared` **(Defensive Guards)** (Impact: 14.0)
  * `compile_commands_register_from_string` **(Defensive Guards)** (Impact: 13.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 57 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 175
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 88`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 61`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 17`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 31`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.981
  * `Betweenness (structural):` 5.1e-05 | `Closeness (structural):` 0.003425
  * `Imports (Out-Degree: 8):` fpm_backend, fpm_compile_commands, fpm_environment, fpm_filesystem, fpm_strings, fpm_targets, test_module_dependencies, testsuite
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `.github/workflows/release.yml` (YAML) | Magnitude: 36.34 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 144), Global State (globals: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Calls & Signatures With Arguments (args: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `example_packages/circular_example/src/greet_m.f90` (FORTRAN) | Magnitude: 5.0 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 3), Defensive Checks (assert/try/guards) (safety: 3)
- `example_packages/hello_complex_2/src/farewell_m.f90` (FORTRAN) | Magnitude: 5.0 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 3), Defensive Checks (assert/try/guards) (safety: 3)
- `example_packages/hello_complex_2/src/greet_m.f90` (FORTRAN) | Magnitude: 5.0 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Calls & Signatures With Arguments (args: 3), Defensive Checks (assert/try/guards) (safety: 3)
- `example_packages/hello_complex/source/farewell_m.f90` (FORTRAN) | Magnitude: 5.02 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 3), Defensive Checks (assert/try/guards) (safety: 3)
- `example_packages/hello_complex/source/greet_m.f90` (FORTRAN) | Magnitude: 5.02 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 3), Defensive Checks (assert/try/guards) (safety: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `example_packages/with_c/src/with_c.f90` (FORTRAN) | Magnitude: 7.14 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Calls & Signatures With Arguments (args: 6), Defensive Checks (assert/try/guards) (safety: 4)
- `example_packages/features_demo/app/debug_demo.f90` (FORTRAN) | Magnitude: 3.04 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Print / Console Output (debug_prints: 4), Preprocessor Directives & Macros (macros: 3)
- `example_packages/many_targets/src/file_mod.f90` (FORTRAN) | Magnitude: 4.62 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Calls & Signatures With Arguments (args: 4), File & Network I/O (io: 4)
- `example_packages/cpp_files/src/cpp_files.f90` (FORTRAN) | Magnitude: 3.06 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Calls & Signatures With Arguments (args: 5), Defensive Checks (assert/try/guards) (safety: 4)
- `example_packages/custom_module_dir/src/greeting.f90` (FORTRAN) | Magnitude: 3.88 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Calls & Signatures With Arguments (args: 3), Defensive Checks (assert/try/guards) (safety: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `example_packages/hello_complex/tests/farewell/farewell_test.f90` (FORTRAN) | Magnitude: 7.18 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Branches & Conditionals (branch: 2), Defensive Checks (assert/try/guards) (safety: 2)
- `example_packages/hello_complex/tests/greet/greet_test.f90` (FORTRAN) | Magnitude: 7.18 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Branches & Conditionals (branch: 2), Defensive Checks (assert/try/guards) (safety: 2)
- `example_packages/tree_shake/test/greet_test.f90` (FORTRAN) | Magnitude: 7.18 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Branches & Conditionals (branch: 2), Defensive Checks (assert/try/guards) (safety: 2)
- `example_packages/implicit-typing/app/main.f90` (FORTRAN) | Magnitude: 2.28 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 2), Branches & Conditionals (branch: 1), Function Declarations (func_start: 1)
- `example_packages/metapackage_stdlib/app/main.f90` (FORTRAN) | Magnitude: 9.42 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Branches & Conditionals (branch: 4), Process Exit, Eval & Shell Execution (high_risk_execution: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/fpm/manifest.f90` (FORTRAN) | Magnitude: 200.92 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 174), Defensive Checks (assert/try/guards) (safety: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Branches & Conditionals (branch: 39)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `install.sh` (SHELL) | Magnitude: 71.58 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 58), Print / Console Output (debug_prints: 24), Variable Declarations (core_var_decl: 18)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `ci/check_ai_attribution.py` -> **Federico Perini** (100.0% isolated ownership) | Magnitude: 246.92
- `example_packages/features_per_compiler/app/main.f90` -> **Federico Perini** (100.0% isolated ownership) | Magnitude: 244.78
- `example_packages/link_external/src/wrapped_gemv.f90` -> **Federico Perini** (100.0% isolated ownership) | Magnitude: 121.9
- `.github/workflows/CI.yml` -> **Federico Perini** (100.0% isolated ownership) | Magnitude: 104.36
- `.github/workflows/meta.yml` -> **Federico Perini** (100.0% isolated ownership) | Magnitude: 103.02

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/fpm/manifest.f90` -> **Severity: 0.354** (Bridge: 0.0035 * Flux: 99.9981%)
- `src/fpm_model.f90` -> **Severity: 0.272** (Bridge: 0.0027 * Flux: 99.9978%)
- `src/fpm.f90` -> **Severity: 0.231** (Bridge: 0.0023 * Flux: 100.0%)
- `src/fpm/manifest/package.f90` -> **Severity: 0.231** (Bridge: 0.0023 * Flux: 99.9795%)
- `src/metapackage/fpm_meta_base.f90` -> **Severity: 0.219** (Bridge: 0.0022 * Flux: 99.9883%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/fpm_strings.f90` -> **Severity: 12.706** (Embedded: 0.1916 * Error Risk: 66.3319%)
- `src/fpm_filesystem.F90` -> **Severity: 9.466** (Embedded: 0.1703 * Error Risk: 55.5942%)
- `src/fpm_environment.f90` -> **Severity: 8.835** (Embedded: 0.1524 * Error Risk: 57.9806%)
- `src/fpm/error.F90` -> **Severity: 7.409** (Embedded: 0.2104 * Error Risk: 35.2059%)
- `src/fpm/versioning.f90` -> **Severity: 5.393** (Embedded: 0.1007 * Error Risk: 53.5388%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/fpm/error.F90` -> **Severity: 2423.1** (Blast Radius: 48.462 * Doc Risk: 50.0%)
- `src/fpm_strings.f90` -> **Severity: 1817.526** (Blast Radius: 55.199 * Doc Risk: 32.9268%)
- `example_packages/many_targets/src/file_mod.f90` -> **Severity: 1626.9** (Blast Radius: 16.269 * Doc Risk: 100.0%)
- `example_packages/app_with_submodule/src/parent.f90` -> **Severity: 987.4** (Blast Radius: 9.874 * Doc Risk: 100.0%)
- `example_packages/submodule_tree_shake/src/parent.f90` -> **Severity: 827.5** (Blast Radius: 8.275 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 650 literal sites + 8 sites through wrappers = 658

- `stderr_local` (function, debug_prints, primitive): 3 call sites in 1 files -- `test/help_test/help_test.f90`
- `say_hello1` (function, debug_prints, primitive): 1 call sites in 1 files -- `example_packages/hello_fpm_path/crate/utils1/src/say_hello.f90`
- `say_hello1_1` (function, debug_prints, primitive): 1 call sites in 1 files -- `example_packages/hello_fpm_path/crate/utils1_1/src/say_hello.f90`
- `say_hello2` (function, debug_prints, primitive): 1 call sites in 1 files -- `example_packages/hello_fpm_path/crate/utils2/src/say_hello.f90`
- `show_compiler_info` (function, debug_prints, primitive): 1 call sites in 1 files -- `example_packages/features_demo/src/features_demo.f90`
- `show_model` (function, debug_prints, primitive): 1 call sites in 1 files -- `src/fpm_model.f90`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 3503 call pairs -- scoped 68.9%, unique 0.2%, ambiguous 0.3%, external 30.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| fortran | 3235 | 73.5% | 0.2% | 0.3% | 25.9% |
| shell | 134 | 14.9% | 0.0% | 0.0% | 85.1% |
| c | 79 | 1.3% | 0.0% | 0.0% | 98.7% |
| python | 47 | 31.9% | 0.0% | 0.0% | 68.1% |
| cpp | 8 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 235 source files by call graph, 5 headers by include count, 53 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/fpm/error.F90` | 53 | 180 | 323 |
| `src/fpm_filesystem.F90` | 42 | 246 | 307 |
| `src/fpm_environment.f90` | 26 | 84 | 199 |
| `src/fpm_strings.f90` | 22 (+1 possible) | 63 | 150 |
| `src/fpm/toml.f90` | 19 | 47 | 132 |

| Header | Files that include it |
|---|---|
| `example_packages/c_main_preprocess/src/val.h` | 2 |
| `example_packages/c_header_only/include/c_header.h` | 1 |
| `example_packages/c_includes/include/lib.h` | 1 |
| `example_packages/include_directory_with_spaces/headers one/payload.h` | 1 |
| `example_packages/preprocess_cpp_c/include/val.h` | 1 |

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
