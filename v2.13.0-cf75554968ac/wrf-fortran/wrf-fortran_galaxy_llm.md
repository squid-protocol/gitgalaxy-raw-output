# ARCHITECTURAL_BRIEF: wrf-fortran
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/wrf-model/WRF.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 3507 analyzed artifact(s), 1176568 LOC.
- **Load-bearing artifact:** `var/da/da_tracing/da_trace_exit.inc` -- 960 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `phys/module_physics_init.F` -- pulls in 117 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `phys/module_mp_nssl_2mom.F` at magnitude 49905.12 (structural weight, not risk).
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
| Total Artifacts | 4912 |
| Analyzed Artifacts (Scanned) | 3507 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1405 |
| Total LOC | 1176568 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 71.4% |
| Dominant Lang | FORTRAN |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6957 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2159 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 1.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.7258 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 169 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| FORTRAN | 2739 | 1078782 | 78.1% |
| C | 317 | 66857 | 9.0% |
| MAKEFILE | 162 | 7586 | 4.6% |
| PLAINTEXT | 129 | 7 | 3.7% |
| SHELL | 83 | 13930 | 2.4% |
| MARKDOWN | 26 | 0 | 0.7% |
| PYTHON | 13 | 2243 | 0.4% |
| CPP | 9 | 1993 | 0.3% |
| MATLAB | 8 | 160 | 0.2% |
| M4 | 6 | 683 | 0.2% |
| PERL | 4 | 1321 | 0.1% |
| YACC | 4 | 1589 | 0.1% |
| YAML | 2 | 186 | 0.1% |
| OBJECTIVE-C | 2 | 18 | 0.1% |
| HTML | 1 | 1134 | 0.0% |
| CSV | 1 | 8 | 0.0% |
| SCHEME | 1 | 71 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 11 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 3489 |
| latin-1 | latin-1-fallback | 7 |
| unknown | unknown | 7 |
| cp1252 | cp1252-fallback | 4 |

> 2 guessed file(s) read as double-byte text that decodes strictly as shift_jis / gbk: if that is the estate's code page, rescan with `--source-encoding shift_jis` (or the right one of those). E.g. `var/convertor/wave2grid_kma/OUTZ.inc`, `var/convertor/wave2grid_kma/PRESUB.inc`.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Many-Argument Workhorses Files 50%, Data / Markup / Trivial 16%, Large Core Modules (2) 11%, Declarative / Non-Code 8%, Large Core Modules 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 3248 | 92.6% |
| Unknown | 7 | 0.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 252 | 7.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1405*

**Composition by Extension & Reason:**
- `.f90`: 387x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.f`: 179x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (Embedded Array/Matrix Payload: 9753 commas in 2194 LOC), 2x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `no_extension`: 50x Unresolved Ambiguity (No Retainable Structure), 35x Unsupported Format (.undeterminable), 22x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.eqn`: 48x Excluded (Unsupported Extension: '.eqn')
- `.kpp`: 47x Excluded (Unsupported Extension: '.kpp')
- `.spc`: 47x Excluded (Unsupported Extension: '.spc')
- `.info`: 42x Excluded (Unsupported Extension: '.info')
- `.equiv`: 30x Excluded (Unsupported Extension: '.equiv')
- `.code`: 28x Excluded (Unsupported Extension: '.code')
- `.tbl`: 17x Excluded (Unsupported Extension: '.TBL'), 7x Excluded (Unsupported Extension: '.tbl')
- `.ncl`: 19x Excluded (Unsupported Extension: '.ncl')
- `.input`: 17x Excluded (Unsupported Extension: '.input')
- `.h`: 10x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 428 LOC), 1x Excluded (Embedded Array/Matrix Payload: 10679 commas in 2279 LOC)
- `.c`: 10x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 2406 LOC)
- `.mk`: 11x Excluded (ignored directory: build)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 43.0 | 55.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 98.2 | 52.4 | 60.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 19.6 | 14.2 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 25.9 | 2.5 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 8.3 | 3.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 5.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 70.7 | 100.0 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 4.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.1 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 79.4 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 41957 | 1088 | 14 | `phys/module_sf_clm.F` |
| cleanup | 7614 | 755 | 3 | `phys/module_sf_clm.F` |
| guards | 110158 | 2190 | 58 | `phys/module_sf_clm.F` |
| danger | 9654 | 683 | 3 | `tools/regtest_hwrf.csh` |
| concurrency | 9182 | 319 | 0 | `arch/md_calls.inc` |
| connectivity | 14639 | 2642 | 9 | `phys/module_sf_clm.F` |
| io | 23333 | 1226 | 13 | `external/io_pio/wrf_io.F90` |
| crypto | 0 | 0 | 0 | - |
| ipc | 449 | 41 | 0 | `hydro/MPP/mpp_land.F90` |
| time | 151 | 42 | 0 | `var/scripts/gen_be/gen_be.ksh` |
| serialization | 1050 | 169 | 0 | `phys/module_mp_full_sbm.F` |
| regex | 842 | 38 | 0 | `arch/Config.pl` |
| events | 18 | 6 | 0 | `tools/manage_externals/manic/utils.py` |
| tests | 6 | 4 | 0 | `tools/manage_externals/manic/externals_description.py` |
| docs | 2335 | 214 | 0 | `arch/md_calls.inc` |
| debt | 12023 | 717 | 5 | `chem/chemics_init.F` |
| mutation | 642231 | 2833 | 347 | `phys/module_sf_clm.F` |
| dead_code | 10028 | 2423 | 5 | `wrftladj/module_em_ad.F` |
| credential | 2 | 2 | 0 | `share/module_check_a_mundo.F` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 20663 | 1038 | 8 | `phys/module_ra_rrtmg_lw.F` |
| ui | 125 | 3 | 0 | `external/io_phdf5/INSTALL.htm` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **3.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `external/io_pio/wrf_io.F90` (Hits: 934)
- `var/da/da_setup_structures/da_setup_be_regional.inc` (Hits: 733)
- `tools/regtest.csh` (Hits: 646)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **da_trace_exit.inc** (`var/da/da_tracing/da_trace_exit.inc`) — 960 inbound connections
2. **da_trace_entry.inc** (`var/da/da_tracing/da_trace_entry.inc`) — 959 inbound connections
3. **module_configure.F** (`frame/module_configure.F`) — 210 inbound connections
4. **da_error.inc** (`var/da/da_reporting/da_error.inc`) — 203 inbound connections
5. **module_fr_fire_util.F** (`phys/module_fr_fire_util.F`) — 163 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **module_physics_init.F** (`phys/module_physics_init.F`) — 117 outbound dependencies
2. **module_sf_clm.F** (`phys/module_sf_clm.F`) — 93 outbound dependencies
3. **chem_driver.F** (`chem/chem_driver.F`) — 43 outbound dependencies
4. **module_microphysics_driver.F** (`phys/module_microphysics_driver.F`) — 41 outbound dependencies
5. **solve_em_ad.F** (`wrftladj/solve_em_ad.F`) — 41 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `surface_driver` **(Many-Argument Workhorses)** (@ `phys/module_surface_driver.F`) -> Impact: **22658.4** | LOC: 4497
- `nssl_2mom_gs` **(Many-Argument Workhorses)** (@ `phys/module_mp_nssl_2mom.F`) -> Impact: **17501.1** | LOC: 12544
- `chem_init` **(Many-Argument Workhorses)** (@ `chem/chemics_init.F`) -> Impact: **11599.5** | LOC: 2090
- `radiation_driver` **(Many-Argument Workhorses)** (@ `phys/module_radiation_driver.F`) -> Impact: **11596.8** | LOC: 3272
- `microphysics_driver` **(Many-Argument Workhorses)** (@ `phys/module_microphysics_driver.F`) -> Impact: **10326.7** | LOC: 2927
- `lsm_mosaic` **(Many-Argument Workhorses)** (@ `phys/module_sf_noahdrv.F`) -> Impact: **6025.0** | LOC: 2592
- `pbl_driver` **(Many-Argument Workhorses)** (@ `phys/module_pbl_driver.F`) -> Impact: **5441.1** | LOC: 2274
- `bio_emissions_megan2` **(Many-Argument Workhorses)** (@ `chem/module_bioemi_megan2.F`) -> Impact: **5429.6** | LOC: 1821
- `phy_init` **(Many-Argument Workhorses)** (@ `phys/module_physics_init.F`) -> Impact: **5032.9** | LOC: 1712
- `nssl_2mom_driver` **(Many-Argument Workhorses)** (@ `phys/module_mp_nssl_2mom.F`) -> Impact: **4581.8** | LOC: 1209

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `phys` | 231 | 860361.9 | 62.65% | 4.3% |
| `chem` | 190 | 315752.78 | 48.45% | 5.05% |
| `dyn_em` | 39 | 111295.92 | 57.24% | 10.16% |
| `share` | 55 | 63152.3 | 47.19% | 13.5% |
| `wrftladj` | 29 | 47123.76 | 50.57% | 16.5% |
| `hydro/Routing` | 18 | 35242.46 | 58.89% | 9.72% |
| `run` | 12 | 35126.94 | 0.0% | 0.0% |
| `var/da/da_radiance` | 109 | 31913.78 | 62.49% | 21.17% |
| `var/da/da_obs_io` | 40 | 22387.74 | 65.57% | 15.41% |
| `frame` | 59 | 19072.54 | 24.74% | 14.52% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `frame/module_dm_stubs.F` -> **100.0%** Exposure
- `share/bobrand.c` -> **100.0%** Exposure
- `frame/clog.c` -> **99.9999%** Exposure
- `frame/hires_timer.c` -> **99.9999%** Exposure
- `var/external/bufr/cread.c` -> **99.9999%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `arch/Config.pl` -> **100.0%** Exposure
- `tools/subinfo` -> **100.0%** Exposure
- `arch/configure_reader.py` -> **100.0%** Exposure
- `tools/manage_externals/manic/externals_description.py` -> **100.0%** Exposure
- `tools/manage_externals/manic/externals_status.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `external/io_pio/wrf_io.F90` -> **83** Orphaned Functions | **0** Duplicates
- `hydro/MPP/mpp_land.F90` -> **70** Orphaned Functions | **0** Duplicates
- `external/io_grib1/io_grib1.F` -> **64** Orphaned Functions | **0** Duplicates
- `external/io_grib2/io_grib2.F` -> **64** Orphaned Functions | **0** Duplicates
- `frame/xxx_template_ioapi.F` -> **64** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `81` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `5253` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `phys/module_mp_nssl_2mom.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 9.677)
- **Top Global Matches:** file_cluster_3: 9.677, file_cluster_8: 16.567, file_cluster_6: 29.154
- **Magnitude:** 49905.12 | **LOC:** 25164 | **CtrlFlow:** 28.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 0.134; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.1%), Guard Balance (formerly Safety Score) (87.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `nssl_2mom_gs` **(Many-Argument Workhorses)** (Impact: 17501.1)
  * `nssl_2mom_driver` **(Many-Argument Workhorses)** (Impact: 4581.8)
  * `NUCOND` **(Many-Argument Workhorses)** (Impact: 2409.8)
  * `setvtz` **(Many-Argument Workhorses)** (Impact: 2155.9)
  * `ziegfall1d` **(Many-Argument Workhorses)** (Impact: 1649.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 5108 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 16387
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3364`, Structural Keywords (return/def/void/export) `structural_boundaries: 2208`, Calls & Signatures With Arguments `args: 196`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 6171`, Commented-Out Code `dead_code: 156`, FIXME / HACK Markers `fragile_debt: 16`
* *Architecture:* File & Network I/O `io: 415`, Public / Exported Surface `api: 26`, Async & Concurrency `concurrency: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 548`, Documentation Blocks `doc: 92`, Immutability (const/readonly/final) `immutability_locks: 290`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.134
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000983
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `phys/module_sf_clm.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.502)
- **Top Global Matches:** file_cluster_8: 9.502, file_cluster_6: 10.978, file_cluster_4: 18.607
- **Magnitude:** 46785.58 | **LOC:** 61486 | **CtrlFlow:** 11.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **93**; blast radius 0.282; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `clminit` **(Many-Argument Workhorses)** (Impact: 1985.9)
  * `clmdrv` **(Many-Argument Workhorses)** (Impact: 1508.1)
  * `CNiniTimeVar` **(Many-Argument Workhorses)** (Impact: 917.5)
  * `FrictionVelocity` **(Many-Argument Workhorses)** (Impact: 600.3)
  * `SNICAR_RT` **(Many-Argument Workhorses)** (Impact: 491.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 1452 instances
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 6795 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Async & Concurrency (weighted view):* 110
* *Manual Memory Allocation (weighted view):* 1434
* *State Mutation (weighted view):* 26142
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4102`, Structural Keywords (return/def/void/export) `structural_boundaries: 10616`, Calls & Signatures With Arguments `args: 1639`, Function Declarations `func_start: 291`, Class / Struct Declarations `class_start: 173`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 12552`, Commented-Out Code `dead_code: 184`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 72`, Public / Exported Surface `api: 554`, Async & Concurrency `concurrency: 45`, Imports & Includes `import: 670`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1916`, Documentation Blocks `doc: 10`, Immutability (const/readonly/final) `immutability_locks: 1048`, Resource Cleanup (close/free/dispose) `cleanup: 1447`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.282
  * `Betweenness (structural):` 9e-06 | `Closeness (structural):` 0.002394
  * `Imports (Out-Degree: 9):` BalanceCheckMod, BareGroundFluxesMod, Biogeophysics1Mod, Biogeophysics2Mod, BiogeophysicsLakeMod, C13SummaryMod, CASAMod, CASAPhenologyMod...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `dyn_em/module_advect_em.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 23.625)
- **Top Global Matches:** file_cluster_3: 23.625, file_cluster_1: 25.542, file_cluster_8: 45.172
- **Magnitude:** 29576.84 | **LOC:** 13047 | **CtrlFlow:** 30.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 1.827; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (92.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `advect_v` **(Many-Argument Workhorses)** (Impact: 2629.8)
  * `advect_scalar_pd` **(Many-Argument Workhorses)** (Impact: 2552.0)
    * *Intent:* #endif
  * `advect_u` **(Many-Argument Workhorses)** (Impact: 2535.3)
  * `advect_w` **(Many-Argument Workhorses)** (Impact: 2441.6)
  * `advect_scalar` **(Many-Argument Workhorses)** (Impact: 2211.6)
    * *Intent:* #endif
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 3513 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 11280
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2255`, Structural Keywords (return/def/void/export) `structural_boundaries: 397`, Calls & Signatures With Arguments `args: 137`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 4254`, Commented-Out Code `dead_code: 51`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 16`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 158`, Immutability (const/readonly/final) `immutability_locks: 121`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.827
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.037961
  * `Imports (Out-Degree: 3):` advection_kernel, module_bc, module_model_constants, module_wrf_error
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `phys/module_surface_driver.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 8.021)
- **Top Global Matches:** file_cluster_3: 8.021, file_cluster_8: 25.001, file_cluster_6: 37.836
- **Magnitude:** 26540.42 | **LOC:** 7289 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **35**; blast radius 0.136; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `surface_driver` **(Many-Argument Workhorses)** (Impact: 22658.4)
  * `sfclayrev_seaice_wrapper` **(Many-Argument Workhorses)** (Impact: 248.2)
  * `sfclay_seaice_wrapper` **(Many-Argument Workhorses)** (Impact: 239.1)
  * `mynn_seaice_wrapper` **(Many-Argument Workhorses)** (Impact: 178.2)
  * `myjsfc_seaice_wrapper` **(Many-Argument Workhorses)** (Impact: 171.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 587 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 2304
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 616`, Structural Keywords (return/def/void/export) `structural_boundaries: 1070`, Calls & Signatures With Arguments `args: 1224`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1130`, Commented-Out Code `dead_code: 10`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 13`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 964`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 315`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.136
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.000562
  * `Imports (Out-Degree: 30):` module_cpl, module_irrigation, module_model_constants, module_ra_gfdleta, module_sf_clm, module_sf_ctsm, module_sf_fogdes, module_sf_gfs...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `phys/module_mp_full_sbm.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.02)
- **Top Global Matches:** file_cluster_8: 6.02, file_cluster_6: 15.764, file_cluster_3: 21.345
- **Magnitude:** 20305.88 | **LOC:** 13487 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **1**; blast radius 1.111; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SBM` **(Many-Argument Workhorses)** (Impact: 3179.0)
  * `MELTING` **(Many-Argument Workhorses)** (Impact: 1073.8)
  * `ONECOND3` **(Many-Argument Workhorses)** (Impact: 746.0)
  * `ONECOND2` **(Many-Argument Workhorses)** (Impact: 355.6)
  * `SHEDDING` **(Many-Argument Workhorses)** (Impact: 343.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 32 instances
* *Amplified Cascading Flux:* 3093 instances
* *Async & Concurrency (weighted view):* 249
* *State Mutation (weighted view):* 10484
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1551`, Structural Keywords (return/def/void/export) `structural_boundaries: 782`, Calls & Signatures With Arguments `args: 188`, Function Declarations `func_start: 85`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 36`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 4298`, Commented-Out Code `dead_code: 89`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 107`, Public / Exported Surface `api: 78`, Async & Concurrency `concurrency: 89`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 150`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 86`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.111
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.003512
  * `Imports (Out-Degree: 1):` module_mp_radar
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `phys/module_radiation_driver.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 9.71)
- **Top Global Matches:** file_cluster_3: 9.71, file_cluster_8: 29.722, file_cluster_1: 41.148
- **Magnitude:** 17732.96 | **LOC:** 5711 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **25**; blast radius 0.232; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.0%), Complexity Load (formerly Cognitive Load) (72.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `radiation_driver` **(Many-Argument Workhorses)** (Impact: 11596.8)
  * `toposhad` **(Many-Argument Workhorses)** (Impact: 461.7)
  * `cal_cldfra1` **(Many-Argument Workhorses)** (Impact: 244.5)
  * `toposhad_init` **(Many-Argument Workhorses)** (Impact: 225.8)
  * `find_cloudLayers` **(Many-Argument Workhorses)** (Impact: 207.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 6 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 1044 instances
* *Async & Concurrency (weighted view):* 28
* *Manual Memory Allocation (weighted view):* 12
* *State Mutation (weighted view):* 3567
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 791`, Structural Keywords (return/def/void/export) `structural_boundaries: 475`, Calls & Signatures With Arguments `args: 372`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1479`, Commented-Out Code `dead_code: 24`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 374`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 181`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.232
  * `Betweenness (structural):` 0.00019 | `Closeness (structural):` 0.004874
  * `Imports (Out-Degree: 24):` module_bc, module_comm_dm, module_dm, module_domain, module_model_constants, module_mp_thompson, module_ra_aerosol, module_ra_cam...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `dyn_em/module_diffusion_em.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 24.329)
- **Top Global Matches:** file_cluster_1: 24.329, file_cluster_3: 24.924, file_cluster_8: 46.473
- **Magnitude:** 17271.82 | **LOC:** 8483 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 0.146; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cal_deform_and_div` **(Many-Argument Workhorses)** (Impact: 1973.4)
  * `vertical_diffusion_implicit` **(Many-Argument Workhorses)** (Impact: 1791.2)
  * `cal_helicity` **(Many-Argument Workhorses)** (Impact: 653.0)
  * `nonlocal_flux` **(Many-Argument Workhorses)** (Impact: 592.3)
  * `vertical_diffusion_2` **(Many-Argument Workhorses)** (Impact: 583.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1877 instances
* *State Mutation (weighted view):* 5828
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1271`, Structural Keywords (return/def/void/export) `structural_boundaries: 619`, Calls & Signatures With Arguments `args: 450`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2074`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Public / Exported Surface `api: 38`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 430`, Immutability (const/readonly/final) `immutability_locks: 301`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.146
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000899
  * `Imports (Out-Degree: 3):` module_bc, module_big_step_utilities_em, module_model_constants, module_state_description
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `chem/module_isofwd.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.256)
- **Top Global Matches:** file_cluster_8: 8.256, file_cluster_6: 13.678, file_cluster_4: 21.954
- **Magnitude:** 17214.94 | **LOC:** 18724 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 0.185; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (93.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ISRP4F2p1` **(Many-Argument Workhorses)** (Impact: 216.4)
  * `ISRP3F2p1` **(Many-Argument Workhorses)** (Impact: 110.8)
  * `FUNCP52p1` **(I/O & Config Routines)** (Impact: 63.1)
  * `FUNCP42p1` **(I/O & Config Routines)** (Impact: 63.1)
  * `FUNCP32p1` **(I/O & Config Routines)** (Impact: 63.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3563 instances
* *State Mutation (weighted view):* 13307
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1499`, Structural Keywords (return/def/void/export) `structural_boundaries: 408`, Calls & Signatures With Arguments `args: 164`, Function Declarations `func_start: 164`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 110`, State Mutation `state_mutation: 6181`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 105`, Imports & Includes `import: 164`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.185
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000281
  * `Imports (Out-Degree: 1):` module_isrpia_inc.F
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `phys/module_ra_gfdleta.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.962)
- **Top Global Matches:** file_cluster_3: 7.962, file_cluster_8: 27.209, file_cluster_6: 40.183
- **Magnitude:** 17068.7 | **LOC:** 10164 | **CtrlFlow:** 19.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **3**; blast radius 0.186; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SWR93` **(Many-Argument Workhorses)** (Impact: 1885.4)
  * `FST88` **(Many-Argument Workhorses)** (Impact: 1479.2)
  * `SPA88` **(Many-Argument Workhorses)** (Impact: 1146.5)
  * `RADTN` **(Many-Argument Workhorses)** (Impact: 1054.2)
  * `LWR88` **(Many-Argument Workhorses)** (Impact: 503.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 94 instances
* *Amplified Race Conditions:* 18 instances
* *Amplified Cascading Flux:* 2640 instances
* *Async & Concurrency (weighted view):* 117
* *Manual Memory Allocation (weighted view):* 10
* *State Mutation (weighted view):* 8116
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1260`, Structural Keywords (return/def/void/export) `structural_boundaries: 1030`, Calls & Signatures With Arguments `args: 245`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 2836`, Commented-Out Code `dead_code: 26`
* *Architecture:* File & Network I/O `io: 57`, Public / Exported Surface `api: 33`, Async & Concurrency `concurrency: 27`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 794`, Immutability (const/readonly/final) `immutability_locks: 655`, Resource Cleanup (close/free/dispose) `cleanup: 56`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.186
  * `Betweenness (structural):` 7e-06 | `Closeness (structural):` 0.00502
  * `Imports (Out-Degree: 3):` MODULE_CONFIGURE, MODULE_MODEL_CONSTANTS, MODULE_MP_ETANEW
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `chem/module_mosaic_therm.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.084)
- **Top Global Matches:** file_cluster_6: 8.084, file_cluster_8: 13.569, file_cluster_4: 13.68
- **Magnitude:** 15748.12 | **LOC:** 17136 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.142; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.6%), Complexity Load (formerly Cognitive Load) (88.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `map_mosaic_species` **(Many-Argument Workhorses)** (Impact: 1416.0)
  * `equilibrium` **(Many-Argument Workhorses)** (Impact: 156.4)
  * `ions_to_electrolytes` **(Many-Argument Workhorses)** (Impact: 129.9)
  * `load_kappa_nonelectro` **(Compute Cores)** (Impact: 112.5)
  * `ASTEM_flux_mix` **(Compute Cores)** (Impact: 77.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2292 instances
* *State Mutation (weighted view):* 11765
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1538`, Structural Keywords (return/def/void/export) `structural_boundaries: 737`, Calls & Signatures With Arguments `args: 253`, Function Declarations `func_start: 123`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 7181`, Commented-Out Code `dead_code: 47`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 61`, Public / Exported Surface `api: 106`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 23`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.142
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.00136
  * `Imports (Out-Degree: 6):` module_data_mosaic_asect, module_data_mosaic_other, module_data_mosaic_therm, module_mosaic_gly, module_mosaic_movesect, module_peg_util, module_state_description
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `phys/module_mp_ntu.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.545)
- **Top Global Matches:** file_cluster_8: 6.545, file_cluster_6: 14.902, file_cluster_3: 22.765
- **Magnitude:** 15537.6 | **LOC:** 6907 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **1**; blast radius 0.326; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.7%), Complexity Load (formerly Cognitive Load) (90.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LARGE_DT` **(Many-Argument Workhorses)** (Impact: 2816.2)
  * `NTU_MICRO` **(Many-Argument Workhorses)** (Impact: 1626.0)
  * `SMALL_DT` **(Many-Argument Workhorses)** (Impact: 1289.8)
  * `SOLVE_AFAI` **(Many-Argument Workhorses)** (Impact: 246.4)
  * `SOLVE_AFAS` **(Many-Argument Workhorses)** (Impact: 181.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2346 instances
* *State Mutation (weighted view):* 8239
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 969`, Structural Keywords (return/def/void/export) `structural_boundaries: 432`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 3547`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 222`, Immutability (const/readonly/final) `immutability_locks: 184`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.326
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.001889
  * `Imports (Out-Degree: 2):` module_wrf_error
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `phys/module_mp_fast_sbm.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.706)
- **Top Global Matches:** file_cluster_3: 6.706, file_cluster_8: 23.972, file_cluster_6: 36.891
- **Magnitude:** 14203.44 | **LOC:** 9054 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 0.134; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `FAST_SBM` **(Many-Argument Workhorses)** (Impact: 2439.3)
  * `ONECOND2` **(Many-Argument Workhorses)** (Impact: 369.6)
  * `COAL_BOTT_NEW` **(Many-Argument Workhorses)** (Impact: 366.8)
  * `ONECOND3` **(Many-Argument Workhorses)** (Impact: 363.1)
  * `FAST_HUCMINIT` **(Many-Argument Workhorses)** (Impact: 302.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 17 instances
* *Amplified Race Conditions:* 24 instances
* *Amplified Cascading Flux:* 2180 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *Async & Concurrency (weighted view):* 159
* *Manual Memory Allocation (weighted view):* 91
* *State Mutation (weighted view):* 7206
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1138`, Structural Keywords (return/def/void/export) `structural_boundaries: 728`, Calls & Signatures With Arguments `args: 261`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 2846`, Commented-Out Code `dead_code: 21`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 113`, Public / Exported Surface `api: 43`, Async & Concurrency `concurrency: 39`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 413`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 199`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.134
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000983
  * `Imports (Out-Degree: 2):` module_dm, module_domain, module_mp_SBM_Auxiliary, module_mp_SBM_BreakUp, module_mp_SBM_Collision, module_mp_SBM_Nucleation, module_mp_SBM_polar_radar, scatt_tables
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `phys/module_physics_init.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 12.54)
- **Top Global Matches:** file_cluster_3: 12.54, file_cluster_8: 14.257, file_cluster_6: 26.449
- **Magnitude:** 13753.0 | **LOC:** 5751 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **117**; blast radius 0.135; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (60.2%), Guard Balance (formerly Safety Score) (50.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `phy_init` **(Many-Argument Workhorses)** (Impact: 5032.9)
  * `bl_init` **(Many-Argument Workhorses)** (Impact: 4490.9)
  * `mp_init` **(Many-Argument Workhorses)** (Impact: 643.7)
  * `ra_init` **(Many-Argument Workhorses)** (Impact: 619.8)
  * `landuse_init` **(Many-Argument Workhorses)** (Impact: 369.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 455 instances
* *Async & Concurrency (weighted view):* 100
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 1470
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 603`, Structural Keywords (return/def/void/export) `structural_boundaries: 1043`, Calls & Signatures With Arguments `args: 1094`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 560`, Commented-Out Code `dead_code: 21`
* *Architecture:* File & Network I/O `io: 35`, Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 25`, Imports & Includes `import: 126`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 692`, Immutability (const/readonly/final) `immutability_locks: 246`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.135
  * `Betweenness (structural):` 2.1e-05 | `Closeness (structural):` 0.000375
  * `Imports (Out-Degree: 106):` MODULE_CU_BMJ, constituents, microphy_p3, modal_aero_data, modal_aero_initialize_data_phys, module_bl_acm, module_bl_boulac, module_bl_camuwpbl_driver...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `phys/module_ra_rrtmg_lwf.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.059)
- **Top Global Matches:** file_cluster_6: 8.059, file_cluster_4: 10.909, file_cluster_8: 16.653
- **Magnitude:** 13676.28 | **LOC:** 18237 | **CtrlFlow:** 10.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **39**; blast radius 0.187; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `RRTMG_LWRAD_FAST` **(Many-Argument Workhorses)** (Impact: 1929.0)
  * `deallocateGPUrtrnmcg` **(Many-Argument Workhorses)** (Impact: 704.9)
  * `mcica_subcol_lwg` **(Many-Argument Workhorses)** (Impact: 425.3)
  * `copyGPUcldprmcg` **(Many-Argument Workhorses)** (Impact: 209.6)
  * `rrtmg_lw_part` **(Many-Argument Workhorses)** (Impact: 165.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Mitigated Memory Allocs:* 53 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 2579 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 18
* *Async & Concurrency (weighted view):* 76
* *Manual Memory Allocation (weighted view):* 52
* *State Mutation (weighted view):* 8606
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1120`, Structural Keywords (return/def/void/export) `structural_boundaries: 2108`, Calls & Signatures With Arguments `args: 607`, Function Declarations `func_start: 136`, Class / Struct Declarations `class_start: 47`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, Process Exit, Eval & Shell Execution `high_risk_execution: 22`, State Mutation `state_mutation: 3448`, Commented-Out Code `dead_code: 39`
* *Architecture:* File & Network I/O `io: 48`, Public / Exported Surface `api: 139`, Async & Concurrency `concurrency: 56`, Imports & Includes `import: 256`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 632`, Immutability (const/readonly/final) `immutability_locks: 330`, Resource Cleanup (close/free/dispose) `cleanup: 52`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.187
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.004252
  * `Imports (Out-Degree: 3):` MODULE_RA_CLWRF_SUPPORT, MersenneTwister_f, cudadevice, cudafor, gpu_mcica_subcol_gen_lw, gpu_rrtmg_lw_cldprmc, gpu_rrtmg_lw_rtrnmc, gpu_rrtmg_lw_setcoef...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `phys/module_cu_mskf.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.303)
- **Top Global Matches:** file_cluster_8: 6.303, file_cluster_6: 14.773, file_cluster_3: 22.757
- **Magnitude:** 13403.68 | **LOC:** 8042 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 0.136; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.3%), Complexity Load (formerly Cognitive Load) (87.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MSKF_eta_PARA` **(Many-Argument Workhorses)** (Impact: 3021.8)
  * `mskf_mphy` **(Many-Argument Workhorses)** (Impact: 1685.6)
  * `MSKF_CPS` **(Many-Argument Workhorses)** (Impact: 792.0)
  * `MSKF_CMT` **(Many-Argument Workhorses)** (Impact: 681.3)
  * `mskf_nucleati` **(Many-Argument Workhorses)** (Impact: 122.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 1927 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 6554
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 735`, Structural Keywords (return/def/void/export) `structural_boundaries: 731`, Calls & Signatures With Arguments `args: 140`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 2700`, Commented-Out Code `dead_code: 20`
* *Architecture:* File & Network I/O `io: 46`, Public / Exported Surface `api: 22`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 144`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 74`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.136
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000946
  * `Imports (Out-Degree: 3):` error_function, module_cu_mp, module_wrf_error, shr_kind_mod
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `phys/module_ra_rrtmg_lw.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.38)
- **Top Global Matches:** file_cluster_8: 10.38, file_cluster_3: 16.662, file_cluster_6: 21.655
- **Magnitude:** 13363.76 | **LOC:** 14634 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **37**; blast radius 0.198; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `RRTMG_LWRAD` **(Many-Argument Workhorses)** (Impact: 2234.5)
  * `generate_stochastic_clouds` **(Many-Argument Workhorses)** (Impact: 344.3)
  * `setcoef` **(Many-Argument Workhorses)** (Impact: 256.3)
  * `rtrnmc` **(Many-Argument Workhorses)** (Impact: 190.0)
  * `inatm` **(Many-Argument Workhorses)** (Impact: 147.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 2558 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 21
* *Async & Concurrency (weighted view):* 76
* *State Mutation (weighted view):* 8333
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1032`, Structural Keywords (return/def/void/export) `structural_boundaries: 1502`, Calls & Signatures With Arguments `args: 513`, Function Declarations `func_start: 85`, Class / Struct Declarations `class_start: 39`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, Process Exit, Eval & Shell Execution `high_risk_execution: 24`, State Mutation `state_mutation: 3217`, Commented-Out Code `dead_code: 30`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 43`, Public / Exported Surface `api: 90`, Async & Concurrency `concurrency: 56`, Imports & Includes `import: 177`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 557`, Immutability (const/readonly/final) `immutability_locks: 331`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.198
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.004252
  * `Imports (Out-Degree: 3):` MODULE_RA_CLWRF_SUPPORT, MersenneTwister, mcica_random_numbers, mcica_subcol_gen_lw, module_model_constants, module_state_description, module_wrf_error, parkind...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `var/obsproc/MAP_plot/Dir_map/plots.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.714)
- **Top Global Matches:** file_cluster_3: 6.714, file_cluster_8: 23.98, file_cluster_6: 36.884
- **Magnitude:** 13059.2 | **LOC:** 14120 | **CtrlFlow:** 30.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 0.284; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mrddet` **(Many-Argument Workhorses)** (Impact: 719.1)
  * `crddet` **(Many-Argument Workhorses)** (Impact: 608.8)
  * `crdclt` **(Many-Argument Workhorses)** (Impact: 572.2)
  * `mpdrml` **(Many-Argument Workhorses)** (Impact: 446.6)
  * `crdprt` **(Many-Argument Workhorses)** (Impact: 352.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2034 instances
* *State Mutation (weighted view):* 6372
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1844`, Structural Keywords (return/def/void/export) `structural_boundaries: 614`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 62`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 159`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 2304`, Commented-Out Code `dead_code: 4`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 152`, Public / Exported Surface `api: 62`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 27`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.284
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001003
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `chem/module_isrpia.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.283)
- **Top Global Matches:** file_cluster_8: 8.283, file_cluster_6: 10.37, file_cluster_4: 18.491
- **Magnitude:** 12793.66 | **LOC:** 14988 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.13; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (92.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ISRP3R` **(Many-Argument Workhorses)** (Impact: 124.5)
  * `ISRP3F` **(Many-Argument Workhorses)** (Impact: 110.7)
  * `CALCR1` **(I/O & Config Routines)** (Impact: 86.8)
  * `ISOROPIA` **(Many-Argument Workhorses)** (Impact: 78.5)
  * `ADJUST` **(Compute Cores)** (Impact: 67.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 2666 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 9494
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1224`, Structural Keywords (return/def/void/export) `structural_boundaries: 949`, Calls & Signatures With Arguments `args: 310`, Function Declarations `func_start: 155`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 4162`, Commented-Out Code `dead_code: 65`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* File & Network I/O `io: 36`, Public / Exported Surface `api: 129`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 160`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` module_data_isrpia
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `dyn_em/module_big_step_utilities_em.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.214)
- **Top Global Matches:** file_cluster_3: 6.214, file_cluster_8: 23.985, file_cluster_6: 36.959
- **Magnitude:** 12747.78 | **LOC:** 6759 | **CtrlFlow:** 27.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **5**; blast radius 0.619; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (64.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rhs_ph` **(Many-Argument Workhorses)** (Impact: 1218.5)
  * `phy_prep_part2` **(Many-Argument Workhorses)** (Impact: 934.0)
  * `curvature` **(Many-Argument Workhorses)** (Impact: 596.8)
  * `horizontal_diffusion` **(Many-Argument Workhorses)** (Impact: 395.0)
  * `sixth_order_diffusion` **(Many-Argument Workhorses)** (Impact: 376.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1466 instances
* *State Mutation (weighted view):* 4515
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 987`, Structural Keywords (return/def/void/export) `structural_boundaries: 499`, Calls & Signatures With Arguments `args: 377`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1583`, Commented-Out Code `dead_code: 15`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 43`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 336`, Documentation Blocks `doc: 72`, Immutability (const/readonly/final) `immutability_locks: 232`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.619
  * `Betweenness (structural):` 1.2e-05 | `Closeness (structural):` 0.006518
  * `Imports (Out-Degree: 5):` module_configure, module_llxy, module_model_constants, module_state_description, module_wrf_error
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `chem/module_isorev.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 8.679)
- **Top Global Matches:** file_cluster_3: 8.679, file_cluster_8: 28.504, file_cluster_6: 41.511
- **Magnitude:** 12716.02 | **LOC:** 11875 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.13; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (94.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ISRP4R2p1` **(Many-Argument Workhorses)** (Impact: 213.1)
  * `ISRP3R2p1` **(Many-Argument Workhorses)** (Impact: 124.5)
  * `CALCU12p1` **(I/O & Config Routines)** (Impact: 87.5)
  * `CALCR12p1` **(I/O & Config Routines)** (Impact: 86.8)
  * `ISRP2R2p1` **(Many-Argument Workhorses)** (Impact: 65.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2741 instances
* *State Mutation (weighted view):* 10331
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1000`, Structural Keywords (return/def/void/export) `structural_boundaries: 228`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 69`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 4849`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 68`, Imports & Includes `import: 69`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.13
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` module_isrpia_inc.F
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `phys/module_sf_noahdrv.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 7.109)
- **Top Global Matches:** file_cluster_1: 7.109, file_cluster_3: 48.399, file_cluster_8: 70.171
- **Magnitude:** 12683.68 | **LOC:** 5355 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 0.135; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.5%), Complexity Load (formerly Cognitive Load) (71.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lsm_mosaic` **(Many-Argument Workhorses)** (Impact: 6025.0)
  * `lsm` **(Many-Argument Workhorses)** (Impact: 3032.4)
  * `lsm_mosaic_init` **(Many-Argument Workhorses)** (Impact: 462.0)
  * `LSMINIT` **(Many-Argument Workhorses)** (Impact: 225.1)
    * *Intent:* #if defined(wrfmodel)
  * `SOIL_VEG_GEN_PARM` **(Many-Argument Workhorses)** (Impact: 105.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 725 instances
* *State Mutation (weighted view):* 2680
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 445`, Structural Keywords (return/def/void/export) `structural_boundaries: 682`, Calls & Signatures With Arguments `args: 650`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1230`, Commented-Out Code `dead_code: 23`
* *Architecture:* File & Network I/O `io: 97`, Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 72`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 407`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 159`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.135
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.000946
  * `Imports (Out-Degree: 8):` module_data_gocart_dust, module_ra_gfdleta, module_sf_bep, module_sf_bep_bem, module_sf_noahlsm, module_sf_noahlsm_glacial_only, module_sf_urban, module_wrf_error...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `chem/chemics_init.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.815)
- **Top Global Matches:** file_cluster_3: 7.815, file_cluster_8: 21.23, file_cluster_6: 33.985
- **Magnitude:** 12492.2 | **LOC:** 3538 | **CtrlFlow:** 33.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **33**; blast radius 0.135; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Complexity Load (formerly Cognitive Load) (80.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `chem_init` **(Many-Argument Workhorses)** (Impact: 11599.5)
  * `print_chem_species_index` **(I/O & Config Routines)** (Impact: 52.3)
    * *Intent:* #ifdef CHEM_DBG_I
  * `termite_initialize` **(Many-Argument Workhorses)** (Impact: 13.7)
  * `VPRM_par_initialize` **(Many-Argument Workhorses)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 213 instances
* *State Mutation (weighted view):* 752
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 967`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 326`, Commented-Out Code `dead_code: 15`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 4`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.135
  * `Betweenness (structural):` 1e-05 | `Closeness (structural):` 0.000375
  * `Imports (Out-Degree: 32):` module_HLawConst, module_aerosols_soa_vbs, module_aerosols_soa_vbs_het, module_aerosols_sorgam, module_aerosols_sorgam_vbs, module_cam_mam_init, module_cam_mam_initmixrats, module_cam_mam_wetscav...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `phys/module_ra_rrtmg_swf.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 8.979)
- **Top Global Matches:** file_cluster_3: 8.979, file_cluster_8: 17.777, file_cluster_6: 30.374
- **Magnitude:** 12451.48 | **LOC:** 13799 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **35**; blast radius 0.139; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.0%), Complexity Load (formerly Cognitive Load) (65.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `RRTMG_SWRAD_FAST` **(Many-Argument Workhorses)** (Impact: 2421.2)
  * `rrtmg_sw_sub` **(Many-Argument Workhorses)** (Impact: 632.2)
  * `spcvmc_sw` **(Many-Argument Workhorses)** (Impact: 386.6)
  * `cldprmc_sw` **(Many-Argument Workhorses)** (Impact: 305.0)
  * `mcica_sw` **(Many-Argument Workhorses)** (Impact: 198.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 1695 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 14
* *Async & Concurrency (weighted view):* 89
* *State Mutation (weighted view):* 5754
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 908`, Structural Keywords (return/def/void/export) `structural_boundaries: 1642`, Calls & Signatures With Arguments `args: 813`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, Process Exit, Eval & Shell Execution `high_risk_execution: 15`, State Mutation `state_mutation: 2364`, Commented-Out Code `dead_code: 34`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 59`, Public / Exported Surface `api: 64`, Async & Concurrency `concurrency: 74`, Imports & Includes `import: 163`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 861`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 598`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.139
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.004154
  * `Imports (Out-Degree: 4):` MODULE_RA_CLWRF_SUPPORT, cudafor, mcica_random_numbers_f, mcica_subcol_gen_sw_f, module_model_constants, module_ra_rrtmg_lwf, module_wrf_error, parrrsw_f...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `phys/module_cu_sas.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 9.981)
- **Top Global Matches:** file_cluster_3: 9.981, file_cluster_8: 30.492, file_cluster_1: 40.133
- **Magnitude:** 12214.58 | **LOC:** 5606 | **CtrlFlow:** 27.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **6**; blast radius 0.263; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (92.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sascnvn` **(Many-Argument Workhorses)** (Impact: 2273.1)
  * `SASCNV` **(Many-Argument Workhorses)** (Impact: 1995.8)
  * `shalcnv` **(Many-Argument Workhorses)** (Impact: 1416.8)
  * `CU_SAS` **(Many-Argument Workhorses)** (Impact: 474.0)
  * `OLD_ARW_SHALCV` **(Many-Argument Workhorses)** (Impact: 135.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1733 instances
* *State Mutation (weighted view):* 5627
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 989`, Structural Keywords (return/def/void/export) `structural_boundaries: 177`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 2161`, Commented-Out Code `dead_code: 24`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 10`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 64`, Immutability (const/readonly/final) `immutability_locks: 40`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.263
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.001899
  * `Imports (Out-Degree: 3):` MODULE_GFS_FUNCPHYS, MODULE_GFS_MACHINE, MODULE_GFS_PHYSCONS, MODULE_GFS_funcphys, MODULE_GFS_machine, MODULE_GFS_physcons
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `dyn_em/module_initialize_real.F` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.307)
- **Top Global Matches:** file_cluster_8: 7.307, file_cluster_6: 12.098, file_cluster_4: 20.403
- **Magnitude:** 12122.08 | **LOC:** 9207 | **CtrlFlow:** 28.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **16**; blast radius 0.203; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.2%), Guard Balance (formerly Safety Score) (83.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init_domain_rk` **(Many-Argument Workhorses)** (Impact: 1925.6)
  * `vert_interp` **(Many-Argument Workhorses)** (Impact: 1278.6)
  * `sfcprs` **(Many-Argument Workhorses)** (Impact: 486.3)
  * `compute_eta` **(Many-Argument Workhorses)** (Impact: 307.3)
    * *Intent:* #endif
  * `filter_topo_old` **(Many-Argument Workhorses)** (Impact: 238.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 13 instances
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 1820 instances
* *Async & Concurrency (weighted view):* 43
* *Manual Memory Allocation (weighted view):* 13
* *State Mutation (weighted view):* 5861
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1678`, Structural Keywords (return/def/void/export) `structural_boundaries: 796`, Calls & Signatures With Arguments `args: 219`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 2221`, Commented-Out Code `dead_code: 16`
* *Architecture:* File & Network I/O `io: 63`, Public / Exported Surface `api: 41`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 251`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 176`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.203
  * `Betweenness (structural):` 0.000176 | `Closeness (structural):` 0.004323
  * `Imports (Out-Degree: 16):` module_bc, module_comm_dm, module_configure, module_date_time, module_dm, module_domain, module_io_domain, module_llxy...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `hydro/IO/netcdf_layer.F90` (FORTRAN) | Magnitude: 24.68 | Delta: **0.141** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Calls & Signatures With Arguments (args: 30), Defensive Checks (assert/try/guards) (safety: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `frame/module_nesting.F` (FORTRAN) | Magnitude: 64.82 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 23), State Mutation (state_mutation: 13), Variable Declarations (core_var_decl: 12)
- `chem/KPP/kpp/kpp-2.1/util/util.c` (C) | Magnitude: 0.04 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Branches & Conditionals (branch: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Function Declarations (func_start: 6)
- `share/module_get_file_names.F` (FORTRAN) | Magnitude: 92.1 | Delta: **0.119** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 89), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Variable Declarations (core_var_decl: 24), State Mutation (state_mutation: 14)
- `frame/module_driver_constants.F` (FORTRAN) | Magnitude: 18.34 | Delta: **0.145** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 52), Space Indentation (indent_spaces: 50), Defensive Checks (assert/try/guards) (safety: 42), Variable Declarations (core_var_decl: 38)
- `phys/module_cam_upper_bc.F` (FORTRAN) | Magnitude: 22.54 | Delta: **0.148** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Calls & Signatures With Arguments (args: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Defensive Checks (assert/try/guards) (safety: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `external/io_grib1/test_write_grib.c` (C) | Magnitude: 0.05 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Pointers & Addressing (pointers: 27), State Mutation (state_mutation: 24), Variable Declarations (core_var_decl: 19)
- `var/external/bufr/lcmgdf.f` (FORTRAN) | Magnitude: 0.03 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 6), State Mutation (state_mutation: 4), Variable Declarations (core_var_decl: 4)
- `frame/pack_utils.c` (C) | Magnitude: 435.5 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 197), State Mutation (state_mutation: 100), Preprocessor Directives & Macros (macros: 69), Pointers & Addressing (pointers: 60)
- `tools/manage_externals/manic/repository.py` (PYTHON) | Magnitude: 0.07 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 24), State Mutation (state_mutation: 13), Documentation Blocks (doc: 12)
- `external/io_grib2/g2lib/enc_png.c` (C) | Magnitude: 0.09 | Delta: **0.14** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Pointers & Addressing (pointers: 25), State Mutation (state_mutation: 20), Variable Declarations (core_var_decl: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `frame/wrf_debug.F` (FORTRAN) | Magnitude: 20.64 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Calls & Signatures With Arguments (args: 9), Defensive Checks (assert/try/guards) (safety: 6)
- `var/da/da_radar/da_radzicevar_rain_adj.inc` (FORTRAN) | Magnitude: 11.62 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 7), State Mutation (state_mutation: 5), Variable Declarations (core_var_decl: 5)
- `var/da/da_radar/da_radzicevar_parameter_zrx.inc` (FORTRAN) | Magnitude: 11.96 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), State Mutation (state_mutation: 6), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6)
- `var/external/wavelet/l2norm.c` (C) | Magnitude: 0.03 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), State Mutation (state_mutation: 8), Variable Declarations (core_var_decl: 5), snake_case Names (design_snake_case: 5)
- `var/da/da_radar/da_radzicevar_dryice_adj.inc` (FORTRAN) | Magnitude: 10.3 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 7), State Mutation (state_mutation: 4), Variable Declarations (core_var_decl: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `hydro/Routing/Subsurface/module_subsurface_input.F90` (FORTRAN) | Magnitude: 6.94 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Calls & Signatures With Arguments (args: 8), Defensive Checks (assert/try/guards) (safety: 7)
- `hydro/Routing/Subsurface/module_subsurface_output.F90` (FORTRAN) | Magnitude: 6.94 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Calls & Signatures With Arguments (args: 8), Defensive Checks (assert/try/guards) (safety: 7)
- `var/da/da_minimisation/da_sensitivity.inc` (FORTRAN) | Magnitude: 42.38 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Calls & Signatures With Arguments (args: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Defensive Checks (assert/try/guards) (safety: 15)
- `var/da/da_transfer_model/da_get_2nd_firstguess.inc` (FORTRAN) | Magnitude: 9.48 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Explicit Casts & Conversions (explicit_casts: 6), Preprocessor Directives & Macros (macros: 5)
- `var/da/da_radiance/da_crtm_k.inc` (FORTRAN) | Magnitude: 21.38 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Calls & Signatures With Arguments (args: 12), Defensive Checks (assert/try/guards) (safety: 10), Immutability (const/readonly/final) (immutability_locks: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `var/external/bufr/cmsgini.f` (FORTRAN) | Magnitude: 0.05 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Variable Declarations (core_var_decl: 15), UPPER_CASE Names (design_upper_case: 15), State Mutation (state_mutation: 13)
- `var/external/bufr/igetntbl.f` (FORTRAN) | Magnitude: 0.02 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Variable Declarations (core_var_decl: 4), UPPER_CASE Names (design_upper_case: 4)
- `var/obsproc/MAP_plot/Dir_map/DA_Setup_Obs_Structures.inc` (FORTRAN) | Magnitude: 5.76 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Variable Declarations (core_var_decl: 3), Calls & Signatures With Arguments (args: 2)
- `var/external/bufr/writdx.f` (FORTRAN) | Magnitude: 0.01 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Branches & Conditionals (branch: 1), Calls & Signatures With Arguments (args: 1)
- `var/da/da_radar/da_radzicevar_rain_tl.inc` (FORTRAN) | Magnitude: 7.84 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `var/external/bufr/wrtree.f` (FORTRAN) | Magnitude: 0.07 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Branches & Conditionals (branch: 13), State Mutation (state_mutation: 13), Variable Declarations (core_var_decl: 9)
- `var/external/bufr/openmg.f` (FORTRAN) | Magnitude: 0.02 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Branches & Conditionals (branch: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), State Mutation (state_mutation: 2)
- `var/external/bufr/pkc.f` (FORTRAN) | Magnitude: 0.07 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), State Mutation (state_mutation: 17), Bitwise Operations (bitwise_ops: 12), Variable Declarations (core_var_decl: 12)
- `var/external/bufr/ufbmns.f` (FORTRAN) | Magnitude: 0.02 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 4), State Mutation (state_mutation: 3), Variable Declarations (core_var_decl: 3)
- `chem/KPP/util/create_inc_files.csh` (SHELL) | Magnitude: 11.84 | Delta: **0.165** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Branches & Conditionals (branch: 7), File & Network I/O (io: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_8
- `dyn_em/module_em.F` (FORTRAN) | Magnitude: 4326.5 | Delta: **0.246** (centroid distance) | Secondary Pull: `file_cluster_3`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2233), State Mutation (state_mutation: 472), Variable Declarations (core_var_decl: 381), Structural Keywords (return/def/void/export) (structural_boundaries: 321)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `external/atm_ocn/atm_comm_pom.F` (FORTRAN) | Magnitude: 0.48 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 373), Structural Keywords (return/def/void/export) (structural_boundaries: 105), Variable Declarations (core_var_decl: 77), State Mutation (state_mutation: 66)
- `var/external/bufr/gettagpr.f` (FORTRAN) | Magnitude: 0.04 | Delta: **0.223** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 9), State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `phys/module_diag_functions.F` -> Churn: **100.0%** | Cog Load: 89.1121% | Debt: 74.3889%
- `share/wrf_timeseries.F` -> Churn: **100.0%** | Cog Load: 99.6857% | Debt: 9.2205%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `share/wrf_timeseries.F` -> **Massimo D'isidoro** (100.0% isolated ownership) | Magnitude: 1463.28
- `phys/module_diag_functions.F` -> **Yuxuan Xie** (100.0% isolated ownership) | Magnitude: 1002.88

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `frame/module_io.F` -> **Severity: 0.102** (Bridge: 0.001 * Flux: 99.3372%)
- `frame/module_domain.F` -> **Severity: 0.1** (Bridge: 0.001 * Flux: 100.0%)
- `external/io_grib2/io_grib2.F` -> **Severity: 0.078** (Bridge: 0.0008 * Flux: 99.9999%)
- `external/RSL_LITE/module_dm.F` -> **Severity: 0.058** (Bridge: 0.0006 * Flux: 100.0%)
- `share/module_io_domain.F` -> **Severity: 0.047** (Bridge: 0.0005 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `var/da/da_tracing/da_trace_entry.inc` -> **Severity: 19.391** (Embedded: 0.2696 * Error Risk: 71.9196%)
- `var/da/da_tracing/da_trace_exit.inc` -> **Severity: 17.418** (Embedded: 0.2699 * Error Risk: 64.5365%)
- `var/da/da_reporting/da_error.inc` -> **Severity: 7.939** (Embedded: 0.1566 * Error Risk: 50.7142%)
- `frame/module_wrf_error.F` -> **Severity: 7.871** (Embedded: 0.1587 * Error Risk: 49.6079%)
- `phys/module_fr_fire_util.F` -> **Severity: 4.185** (Embedded: 0.0537 * Error Risk: 77.9362%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `frame/module_wrf_error.F` -> **Severity: 8456.9** (Blast Radius: 84.569 * Doc Risk: 100.0%)
- `var/da/da_reporting/da_error.inc` -> **Severity: 8155.0** (Blast Radius: 81.55 * Doc Risk: 100.0%)
- `var/da/da_tracing/da_trace_exit.inc` -> **Severity: 4405.1** (Blast Radius: 44.051 * Doc Risk: 100.0%)
- `var/da/da_tracing/da_trace_entry.inc` -> **Severity: 4401.5** (Blast Radius: 44.015 * Doc Risk: 100.0%)
- `var/external/bufr/errwrt.f` -> **Severity: 1225.2** (Blast Radius: 12.252 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 11078 literal sites + 175 sites through wrappers = 11253
- **`memory_alloc`:** 13356 literal sites + 143 sites through wrappers = 13499
- **`panics_and_aborts`:** 1040 literal sites + 133 sites through wrappers = 1173

- `wrf_error_fatal` (function, debug_prints, primitive): 74 call sites in 1 files -- `dyn_em/module_initialize_real.F`
- `wrf_error_fatal` (function, panics_and_aborts, primitive): 74 call sites in 1 files -- `dyn_em/module_initialize_real.F`
- `wrf_message` (function, debug_prints, primitive): 49 call sites in 1 files -- `dyn_em/module_initialize_real.F`
- `fatal_error` (function, panics_and_aborts, primitive): 46 call sites in 8 files -- `tools/manage_externals/manic/utils.py`
- `WRF_ERROR_FATAL` (function, debug_prints, primitive): 26 call sites in 9 files -- `external/atm_ocn/mpi_more.F`
- `AllocIntegerVector` (function, memory_alloc, primitive): 23 call sites in 1 files -- `chem/KPP/kpp/kpp-2.1/src.org/gen.c`
- `AllocIntegerVector` (function, memory_alloc, primitive): 23 call sites in 1 files -- `chem/KPP/kpp/kpp-2.1/src.org/gen_org.c`
- `AllocIntegerVector` (function, memory_alloc, primitive): 23 call sites in 1 files -- `chem/KPP/kpp/kpp-2.1/src/gen.c`
- `AllocIntegerVector` (function, memory_alloc, primitive): 23 call sites in 1 files -- `chem/KPP/kpp/kpp-2.1/src/gen_org.c`
- `new_node` (function, memory_alloc, primitive): 21 call sites in 3 files -- `tools/data.c`
- `wrf_error_fatal` (function, debug_prints, primitive): 12 call sites in 1 files -- `dyn_em/module_advect_em.F`
- `wrf_error_fatal` (function, panics_and_aborts, primitive): 12 call sites in 1 files -- `dyn_em/module_advect_em.F`
*(+12 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 52174 call pairs -- scoped 27.4%, unique 17.9%, ambiguous 5.4%, external 49.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| fortran | 43774 | 27.4% | 19.2% | 6.2% | 47.2% |
| c | 6558 | 32.0% | 13.6% | 0.0% | 54.4% |
| shell | 949 | 0.2% | 0.0% | 0.0% | 99.8% |
| python | 613 | 37.2% | 0.0% | 2.4% | 60.4% |
| yacc | 145 | 0.0% | 22.8% | 66.2% | 11.0% |
| matlab | 85 | 0.0% | 0.0% | 0.0% | 100.0% |
| m4 | 50 | 2.0% | 0.0% | 0.0% | 98.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 2678 source files by call graph, 73 headers by include count, 756 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `var/da/da_tracing/da_trace_exit.inc` | 960 | 969 | 495 |
| `var/da/da_tracing/da_trace_entry.inc` | 959 | 977 | 498 |
| `var/da/da_reporting/da_error.inc` | 203 | 204 | 1001 |
| `phys/module_fr_fire_util.F` | 163 | 182 | 161 |
| `var/external/bufr/bort.f` | 125 | 125 | 148 |

| Header | Files that include it |
|---|---|
| `tools/protos.h` | 36 |
| `external/io_grib1/MEL_grib1/gribfuncs.h` | 35 |
| `external/io_grib1/MEL_grib1/dprints.h` | 31 |
| `tools/registry.h` | 29 |
| `tools/data.h` | 26 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| ConfigParser | 1 | 1 | 0 |
| gribsize.incl | 1 | 1 | 0 |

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
