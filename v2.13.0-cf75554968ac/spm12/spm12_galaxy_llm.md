# ARCHITECTURAL_BRIEF: spm12
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/spm/spm12` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2588 analyzed artifact(s), 237191 LOC.
- **Load-bearing artifact:** `@meeg/isempty.m` -- 769 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `@file_array/private/file2mat.c` -- pulls in 14 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `@nifti/private/nifti_stats.c` at magnitude 10581.92 (structural weight, not risk).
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
| Total Artifacts | 5154 |
| Analyzed Artifacts (Scanned) | 2588 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 2566 |
| Total LOC | 237191 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 50.2% |
| Dominant Lang | MATLAB |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4535 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1716 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.9556 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 136 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| MATLAB | 2479 | 204715 | 95.8% |
| C | 84 | 31157 | 3.2% |
| PLAINTEXT | 9 | 0 | 0.3% |
| MAKEFILE | 7 | 413 | 0.3% |
| MARKDOWN | 2 | 0 | 0.1% |
| SHELL | 2 | 95 | 0.1% |
| HTML | 2 | 86 | 0.1% |
| CPP | 2 | 691 | 0.1% |
| CSS | 1 | 34 | 0.0% |

## 4.1 SOURCE ENCODINGS
All 2588 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Many-Argument Workhorses Files 41%, Data / Markup / Trivial 14%, Compute Cores Files 13%, Large Core Modules (2) 9%, Large Core Modules 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 2577 | 99.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 11 | 0.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 2566*

**Composition by Extension & Reason:**
- `.m`: 1649x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Zero-Density Threshold (LOC: 54, Signals: 0), 2x Zero-Density Threshold (LOC: 52, Signals: 0)
- `.png`: 230x Excluded (Explicitly Denied Extension: '.png')
- `.mexa64`: 40x Excluded (Unsupported Extension: '.mexa64'), 40x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.mexw64`: 40x Excluded (Unsupported Extension: '.mexw64'), 40x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.mexmaci64`: 40x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 39x Excluded (Unsupported Extension: '.mexmaci64')
- `.mexw32`: 40x Excluded (Unsupported Extension: '.mexw32'), 35x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.c`: 50x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.mat`: 41x Excluded (Unsupported Extension: '.mat'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.tex`: 40x Excluded (Unsupported Extension: '.tex')
- `.nii`: 37x Excluded (Unsupported Extension: '.nii')
- `no_extension`: 33x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.p`: 26x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.pdf`: 19x Excluded (Explicitly Denied Extension: '.pdf')
- `.lut`: 13x Excluded (Unsupported Extension: '.lut')
- `.sfp`: 13x Excluded (Unsupported Extension: '.sfp')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 46.8 | 56.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 97.0 | 67.4 | 72.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 27.9 | 37.8 | 37.8 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 15.0 | 2.4 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 92.9 | 3.8 | 3.5 | 3.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 85.3 | 100.0 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 85.0 | 3.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 78.3 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 6395 | 1213 | 6 | `src/shoot_diffeo3d.c` |
| cleanup | 805 | 327 | 1 | `toolbox/Longitudinal/spm_groupwise_ls.m` |
| guards | 12454 | 1401 | 12 | `@nifti/private/nifti_stats.c` |
| danger | 2497 | 722 | 2 | `src/spm_diffeo.c` |
| concurrency | 77 | 27 | 0 | `spm_reorder_contrasts.m` |
| connectivity | 4735 | 2413 | 3 | `@gifti/private/miniz.c` |
| io | 1336 | 427 | 1 | `spm_ecat2nifti.m` |
| crypto | 0 | 0 | 0 | - |
| ipc | 19 | 12 | 0 | `@xmltree/convert.m` |
| time | 226 | 70 | 0 | `tests/test_spm_openmp.m` |
| serialization | 749 | 353 | 1 | `config/spm_run_dcm_bms.m` |
| regex | 101 | 36 | 0 | `spm_BIDS.m` |
| events | 2 | 2 | 0 | `spm_orthviews/spm_ov_browser.m` |
| tests | 270 | 43 | 0 | `tests/test_spm_jsonread.m` |
| docs | 372 | 76 | 0 | `src/shoot_regularisers.c` |
| debt | 2765 | 747 | 3 | `spm_check_installation.m` |
| mutation | 180217 | 2517 | 163 | `@nifti/private/nifti_stats.c` |
| dead_code | 3546 | 2388 | 2 | `spm_eeg_prep_ui.m` |
| credential | 354 | 4 | 0 | `man/batch/face_single_subject.m` |
| threat | 4 | 2 | 0 | `toolbox/MEEGtools/spm_eeg_headplot.m` |
| ml_ai | 5667 | 895 | 5 | `@nifti/private/nifti_stats.c` |
| ui | 3167 | 550 | 4 | `toolbox/FieldMap/FieldMap.m` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.5**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `spm_ecat2nifti.m` (Hits: 123)
- `spm_dicom_header.m` (Hits: 72)
- `compat/spm_read_hdr.m` (Hits: 53)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **isempty.m** (`@meeg/isempty.m`) — 769 inbound connections
2. **numel.m** (`@file_array/numel.m`) — 765 inbound connections
3. **find.m** (`@xmltree/find.m`) — 460 inbound connections
4. **spm_figure.m** (`spm_figure.m`) — 351 inbound connections
5. **plot.m** (`@gifti/plot.m`) — 349 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **file2mat.c** (`@file_array/private/file2mat.c`) — 14 outbound dependencies
2. **spm_diffeo.c** (`src/spm_diffeo.c`) — 11 outbound dependencies
3. **spm_mapping.c** (`src/spm_mapping.c`) — 11 outbound dependencies
4. **mat2file.c** (`@file_array/private/mat2file.c`) — 9 outbound dependencies
5. **miniz.c** (`@gifti/private/miniz.c`) — 9 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `spm_sp` **(Many-Argument Workhorses)** (@ `spm_sp.m`) -> Impact: **563.8** | LOC: 1094
  * *Intent:* % Orthogonal (design) matrix space setting & manipulation % FORMAT varargout = spm_spc(action,varargin) % % This function computes the different proje...
- `load_Callback` **(Many-Argument Workhorses)** (@ `toolbox/dcm_meeg/spm_api_erp.m`) -> Impact: **508.5** | LOC: 1494
  * *Intent:* %-DCM files and directories: Load and save %========================================================================== % --- Executes on button press ...
- `mrqcof` **(Many-Argument Workhorses)** (@ `src/spm_brainwarp.c`) -> Impact: **441.6** | LOC: 405
- `FieldMap` **(Many-Argument Workhorses)** (@ `toolbox/FieldMap/FieldMap.m`) -> Impact: **422.5** | LOC: 2227
  * *Intent:* % FieldMap is an SPM Toolbox for creating field maps and unwarping EPI. % A full description of the toolbox and a usage manual can be found in % Field...
- `spm_groupwise_ls` **(Many-Argument Workhorses)** (@ `toolbox/Longitudinal/spm_groupwise_ls.m`) -> Impact: **411.4** | LOC: 818
  * *Intent:* % Groupwise registration via least squares % FORMAT out = spm_groupwise_ls(Nii, output, prec, w_settings, b_settings, s_settings, ord) % Nii - a nifti...
- `spm_conman` **(Many-Argument Workhorses)** (@ `spm_conman.m`) -> Impact: **405.3** | LOC: 1798
  * *Intent:* % Contrast manager: GUI for defining valid contrasts % FORMAT varargout=spm_conman(varargin) % - An embedded callback, multi-function function % - For...
- `spm` **(Many-Argument Workhorses)** (@ `spm.m`) -> Impact: **403.6** | LOC: 1228
  * *Intent:* % SPM: Statistical Parametric Mapping (startup function) %_______________________________________________________________________ % ___ ____ __ __ % /...
- `spm_MDP_VB_X` **(Many-Argument Workhorses)** (@ `toolbox/DEM/spm_MDP_VB_X.m`) -> Impact: **399.2** | LOC: 1264
  * *Intent:* % active inference and learning using variational message passing % FORMAT [MDP] = spm_MDP_VB_X(MDP,OPTIONS) % % Input; MDP(m,n) - structure array of ...
- `spm_results_nidm` **(Many-Argument Workhorses)** (@ `spm_results_nidm.m`) -> Impact: **391.6** | LOC: 1169
  * *Intent:* % Export SPM stats results using the Neuroimaging Data Model (NIDM) % FORMAT [nidmfile, prov] = spm_results_nidm(SPM,xSPM,TabDat,opts) % SPM - structu...
- `cfg_util` **(Many-Argument Workhorses)** (@ `matlabbatch/cfg_util.m`) -> Impact: **383.8** | LOC: 1094
  * *Intent:* % This is the command line interface to the batch system. It manages the % following structures: % * Generic configuration structure c0. This structur...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `__monolith__` | 750 | 127929.82 | 57.66% | 29.49% |
| `toolbox/DEM` | 272 | 32263.14 | 43.1% | 26.16% |
| `src` | 72 | 30813.26 | 50.08% | 17.0% |
| `config` | 119 | 20530.0 | 29.7% | 22.7% |
| `toolbox/dcm_meeg` | 108 | 13158.86 | 53.45% | 33.55% |
| `@nifti/private` | 21 | 11865.68 | 53.54% | 28.41% |
| `@gifti/private` | 18 | 10363.84 | 66.25% | 30.77% |
| `toolbox/DAiSS` | 68 | 9379.84 | 54.08% | 22.51% |
| `toolbox/FieldMap` | 38 | 8235.74 | 51.86% | 27.23% |
| `matlabbatch` | 24 | 6313.36 | 60.34% | 30.39% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `spm_eeg_read_bsa.m` -> **99.9925%** Exposure
- `src/spm_getdata.c` -> **99.9925%** Exposure
- `matlabbatch/cfg_job.m` -> **99.8629%** Exposure
- `@nifti/Contents.m` -> **99.8499%** Exposure
- `spm_eeg_inv_imag_api.m` -> **99.4196%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `@file_array/cat.m` -> **100.0%** Exposure
- `@file_array/isnan.m` -> **100.0%** Exposure
- `@file_array/private/datatypes.m` -> **100.0%** Exposure
- `@file_array/private/dtype.m` -> **100.0%** Exposure
- `@file_array/size.m` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `spm_eeg_inv_imag_api.m` -> **24** Orphaned Functions | **0** Duplicates
- `spm_eeg_inv_visu3D_api.m` -> **22** Orphaned Functions | **0** Duplicates
- `toolbox/dcm_meeg/spm_api_erp.m` -> **18** Orphaned Functions | **0** Duplicates
- `src/shoot_diffeo3d.c` -> **18** Orphaned Functions | **0** Duplicates
- `tests/test_spm_openmp.m` -> **9** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `200` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `296` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `@nifti/private/nifti_stats.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.683)
- **Top Global Matches:** file_cluster_6: 6.683, file_cluster_4: 10.678, file_cluster_8: 15.518
- **Magnitude:** 10581.92 | **LOC:** 11278 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 0.143; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.4%), Guard Balance (formerly Safety Score) (89.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 99.9041% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `gaminv` **(Many-Argument Workhorses)** (Impact: 198.0)
    * *Intent:* } /* END */ /***=====================================================================***/
  * `cdfbin` **(Many-Argument Workhorses)** (Impact: 189.2)
    * *Intent:* } /* END */ /***=====================================================================***/
  * `cdfbet` **(Many-Argument Workhorses)** (Impact: 180.0)
    * *Intent:* } /* END */ /***=====================================================================***/
  * `cdfnbn` **(Many-Argument Workhorses)** (Impact: 179.8)
    * *Intent:* } /* END */ /***=====================================================================***/
  * `E0000` **(Many-Argument Workhorses)** (Impact: 167.4)
    * *Intent:* } /* END */ /***=====================================================================***/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2155 instances
* *State Mutation (weighted view):* 6720
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1060`, Structural Keywords (return/def/void/export) `structural_boundaries: 557`, Calls & Signatures With Arguments `args: 214`, Function Declarations `func_start: 132`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 2410`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 10`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 19`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.143
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000385
  * `Imports (Out-Degree: 1):` ctype.h, math.h, nifti1.h, stdio.h, stdlib.h, string.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `@gifti/private/miniz.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.933)
- **Top Global Matches:** file_cluster_6: 5.933, file_cluster_4: 8.839, file_cluster_8: 16.532
- **Magnitude:** 8303.62 | **LOC:** 8891 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 0.186; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tinfl_decompress` **(Many-Argument Workhorses)** (Impact: 345.7)
  * `mz_zip_writer_add_mem_ex_v2` **(Many-Argument Workhorses)** (Impact: 331.8)
  * `mz_zip_writer_add_cfile` **(Many-Argument Workhorses)** (Impact: 278.2)
  * `mz_zip_writer_add_from_zip_reader` **(Many-Argument Workhorses)** (Impact: 142.1)
    * *Intent:* /* TODO: This func is now pretty freakin complex due to zip64, split it up? */
  * `mz_zip_reader_extract_to_callback` **(Many-Argument Workhorses)** (Impact: 134.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 1156 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 3902
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1137`, Structural Keywords (return/def/void/export) `structural_boundaries: 974`, Calls & Signatures With Arguments `args: 332`, Function Declarations `func_start: 177`, Class / Struct Declarations `class_start: 48`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 70`, State Mutation `state_mutation: 1590`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 13`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 290`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 311`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.186
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000385
  * `Imports (Out-Degree: 0):` assert.h, stddef.h, stdio.h, stdlib.h, string.h, stat.h, utime.h, time.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/shoot_dartel.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.359)
- **Top Global Matches:** file_cluster_6: 6.359, file_cluster_8: 11.754, file_cluster_4: 13.623
- **Magnitude:** 2514.74 | **LOC:** 1565 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.106; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (94.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (64.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dartel_mexFunction` **(Many-Argument Workhorses)** (Impact: 107.4)
  * `iteration` **(Many-Argument Workhorses)** (Impact: 71.0)
  * `exp_mexFunction` **(Many-Argument Workhorses)** (Impact: 54.9)
  * `smalldef_objfun_mn` **(Many-Argument Workhorses)** (Impact: 50.4)
  * `initialise_objfun_mn` **(Many-Argument Workhorses)** (Impact: 41.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 449 instances
* *State Mutation (weighted view):* 1859
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 167`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 961`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 7`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.106
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000385
  * `Imports (Out-Degree: 8):` math.h, mex.h, shoot_boundary.h, shoot_diffeo3d.h, shoot_optim3d.h, shoot_regularisers.h, stdio.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `spm_orthviews.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.945)
- **Top Global Matches:** file_cluster_4: 5.945, file_cluster_6: 10.028, file_cluster_15: 11.677
- **Magnitude:** 2446.74 | **LOC:** 2292 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **48** in-repo importer(s); blast radius 1.024; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.9%), Guard Balance (formerly Safety Score) (83.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `spm_orthviews` **(Many-Argument Workhorses)** (Impact: 188.2)
    * *Intent:* % Display orthogonal views of a set of images % FORMAT H = spm_orthviews('Image',filename[,area[,F]]...
  * `c_menu` **(Compute Cores)** (Impact: 173.5)
    * *Intent:* %========================================================================== % function c_menu(vararg...
  * `redraw` **(Many-Argument Workhorses)** (Impact: 109.1)
    * *Intent:* %========================================================================== % function redraw(arg1) ...
  * `addcontext` **(Compute Cores)** (Impact: 33.2)
    * *Intent:* %========================================================================== % function item_parent =...
  * `zoom_op` **(Compute Cores)** (Impact: 21.2)
    * *Intent:* %========================================================================== % function zoom_op(fov,r...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 455 instances
* *State Mutation (weighted view):* 1548
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 404`, Structural Keywords (return/def/void/export) `structural_boundaries: 317`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 44`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 638`, Commented-Out Code `dead_code: 42`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 94`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.024
  * `Betweenness (structural):` 0.006186 | `Closeness (structural):` 0.138194
  * `Imports (Out-Degree: 32):` None
  * `Imported By (In-Degree: 48):` (Excluded from Brief to save tokens)

### `spm_dicom_convert.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.028)
- **Top Global Matches:** file_cluster_8: 6.028, file_cluster_6: 16.15, file_cluster_3: 20.912
- **Magnitude:** 2394.0 | **LOC:** 1982 | **CtrlFlow:** 30.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.122; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.3%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ConvertMultiframe` **(Many-Argument Workhorses)** (Impact: 196.8)
    * *Intent:* %========================================================================== % function out = Convert...
  * `getfilelocation` **(Many-Argument Workhorses)** (Impact: 134.6)
    * *Intent:* %========================================================================== % function fname = getfi...
  * `WriteVolume` **(Many-Argument Workhorses)** (Impact: 123.5)
    * *Intent:* %========================================================================== % function fname = Write...
  * `SortIntoVolumes` **(Defensive Guards)** (Impact: 80.9)
    * *Intent:* %========================================================================== % function [SortedHeader...
  * `WriteSpectroscopyVolume` **(Many-Argument Workhorses)** (Impact: 57.7)
    * *Intent:* %========================================================================== % function fname = Write...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 422 instances
* *Manual Memory Allocation (weighted view):* 23
* *State Mutation (weighted view):* 1355
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 342`, Structural Keywords (return/def/void/export) `structural_boundaries: 283`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 511`, Commented-Out Code `dead_code: 32`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 129`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.122
  * `Betweenness (structural):` 1.4e-05 | `Closeness (structural):` 0.000385
  * `Imports (Out-Degree: 22):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `spm_eeg_review_callbacks.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 11.947)
- **Top Global Matches:** file_cluster_3: 11.947, file_cluster_8: 32.847, file_cluster_1: 37.713
- **Magnitude:** 2375.86 | **LOC:** 2030 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); blast radius 0.121; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (60.6%)
- **Documentation Coverage:** 16.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `spm_eeg_review_callbacks` **(Many-Argument Workhorses)** (Impact: 249.0)
    * *Intent:* % Callbacks of the M/EEG Review facility %__________________________________________________________...
  * `updateDisp` **(Many-Argument Workhorses)** (Impact: 209.4)
    * *Intent:* %% Main update display % This function updates the display of the data and events. if ~exist('flags'...
  * `getUItable` **(Defensive Guards)** (Impact: 125.3)
    * *Intent:* % try,str{7} = ['Time onset: ',num2str(D.timeOnset),' sec'];end %% extracting data from spm_uitable ...
  * `plotScalpData` **(Many-Argument Workhorses)** (Impact: 42.8)
    * *Intent:* %% plot Scalp Data
  * `getInfo4Inv` **(Defensive Guards)** (Impact: 31.3)
    * *Intent:* %% Get info about source reconstruction
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 478 instances
* *Manual Memory Allocation (weighted view):* 10
* *State Mutation (weighted view):* 1633
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 340`, Structural Keywords (return/def/void/export) `structural_boundaries: 254`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 677`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 140`, Documentation Blocks `doc: 26`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.121
  * `Betweenness (structural):` 9.4e-05 | `Closeness (structural):` 0.001833
  * `Imports (Out-Degree: 41):` None
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/shoot_regularisers.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 8.735)
- **Top Global Matches:** file_cluster_3: 8.735, file_cluster_8: 15.966, file_cluster_6: 28.802
- **Magnitude:** 2020.28 | **LOC:** 1659 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 0.133; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (92.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (31.6%)
- **Documentation Coverage:** 31.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `relax_all` **(Many-Argument Workhorses)** (Impact: 71.2)
    * *Intent:* /************************************************************************************************/ /...
  * `relax_be` **(Many-Argument Workhorses)** (Impact: 69.0)
    * *Intent:* /************************************************************************************************/ /...
  * `sumsq` **(Many-Argument Workhorses)** (Impact: 50.2)
    * *Intent:* * \param[in] s[4] Parameter of the membrane energy (penalizes * elements of the Jacobian matrix -> 1...
  * `relax_le` **(Many-Argument Workhorses)** (Impact: 50.1)
    * *Intent:* * smoothness) * \param[in] s[5] Parameter of the bending energy (penalizes * elements of the Hessian...
  * `relax_me` **(Many-Argument Workhorses)** (Impact: 49.5)
    * *Intent:* /************************************************************************************************/ /...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 382 instances
* *State Mutation (weighted view):* 1607
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 101`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 843`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 58`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.133
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001154
  * `Imports (Out-Degree: 2):` math.h, shoot_boundary.h, spm_mex.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `matlabbatch/cfg_util.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.207)
- **Top Global Matches:** file_cluster_4: 8.207, file_cluster_6: 9.062, file_cluster_9: 12.637
- **Magnitude:** 1994.9 | **LOC:** 1862 | **CtrlFlow:** 26.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); blast radius 0.373; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.0%), Guard Balance (formerly Safety Score) (86.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 93.0233% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cfg_util` **(Many-Argument Workhorses)** (Impact: 383.8)
    * *Intent:* % This is the command line interface to the batch system. It manages the % following structures: % *...
  * `local_runcj` **(Many-Argument Workhorses)** (Impact: 62.4)
    * *Intent:* %----------------------------------------------------------------------- %--------------------------...
  * `local_gencode` **(Many-Argument Workhorses)** (Impact: 32.8)
    * *Intent:* %----------------------------------------------------------------------- %--------------------------...
  * `local_addapp` **(Many-Argument Workhorses)** (Impact: 29.8)
    * *Intent:* %% Local functions % These are the internal implementations of commands. %--------------------------...
  * `local_getcjid2subs` **(Compute Cores)** (Impact: 21.2)
    * *Intent:* %----------------------------------------------------------------------- %--------------------------...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 394 instances
* *Manual Memory Allocation (weighted view):* 26
* *State Mutation (weighted view):* 1281
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 258`, Structural Keywords (return/def/void/export) `structural_boundaries: 191`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 18`
* *Risk/State:* State Mutation `state_mutation: 493`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 81`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.373
  * `Betweenness (structural):` 0.001871 | `Closeness (structural):` 0.095406
  * `Imports (Out-Degree: 21):` None
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/spm_diffeo.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 13.731)
- **Top Global Matches:** file_cluster_3: 13.731, file_cluster_8: 30.652, file_cluster_6: 43.089
- **Magnitude:** 1974.02 | **LOC:** 1180 | **CtrlFlow:** 46.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.101; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.0%), Complexity Load (formerly Cognitive Load) (86.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mexFunction` **(Many-Argument Workhorses)** (Impact: 173.5)
  * `comp_mexFunction` **(Many-Argument Workhorses)** (Impact: 98.8)
  * `pushc_grads_mexFunction` **(Many-Argument Workhorses)** (Impact: 87.1)
  * `fmg3_mexFunction` **(Many-Argument Workhorses)** (Impact: 85.3)
  * `push_mexFunction` **(Many-Argument Workhorses)** (Impact: 69.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 238 instances
* *State Mutation (weighted view):* 794
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 280`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 94`, State Mutation `state_mutation: 318`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 11`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 40`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.101
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 17):` math.h, mex.h, shoot_boundary.h, shoot_bsplines.h, shoot_dartel.h, shoot_diffeo3d.h, shoot_multiscale.h, shoot_optim3d.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/shoot_diffeo3d.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.44)
- **Top Global Matches:** file_cluster_6: 7.44, file_cluster_8: 10.697, file_cluster_4: 14.75
- **Magnitude:** 1863.82 | **LOC:** 1268 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 0.117; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (93.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (62.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pushc_grads` **(Many-Argument Workhorses)** (Impact: 74.6)
    * *Intent:* /* This should perhaps be tidied up and generalised in line with the pushpull function */
  * `pushpull` **(Many-Argument Workhorses)** (Impact: 73.0)
  * `grad1` **(Many-Argument Workhorses)** (Impact: 61.7)
  * `composition_stuff` **(Many-Argument Workhorses)** (Impact: 61.0)
    * *Intent:* /* * Composition operations, possibly along with Jacobian matrices. * Done using B(A) = U(A) + A, wh...
  * `def2jac_neuman` **(Many-Argument Workhorses)** (Impact: 46.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 330 instances
* *State Mutation (weighted view):* 1363
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 105`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 23`
* *Risk/State:* State Mutation `state_mutation: 703`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.117
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000769
  * `Imports (Out-Degree: 6):` math.h, shoot_boundary.h, shoot_expm3.h, shoot_optim3d.h, spm_mex.h, stdio.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `spm_results_nidm.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.84)
- **Top Global Matches:** file_cluster_4: 6.84, file_cluster_6: 9.149, file_cluster_9: 13.155
- **Magnitude:** 1622.74 | **LOC:** 1922 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 0.144; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `spm_results_nidm` **(Many-Argument Workhorses)** (Impact: 391.6)
    * *Intent:* % Export SPM stats results using the Neuroimaging Data Model (NIDM) % FORMAT [nidmfile, prov] = spm_...
  * `upload_to_neurovault` **(Many-Argument Workhorses)** (Impact: 43.7)
    * *Intent:* %========================================================================== % Upload to NeuroVault %...
  * `http_request` **(Defensive Guards)** (Impact: 27.1)
    * *Intent:* %========================================================================== % HTTP requests with mis...
  * `http_request2` **(Defensive Guards)** (Impact: 26.6)
    * *Intent:* %========================================================================== % HTTP requests with MAT...
  * `nidm_conv` **(Defensive Guards)** (Impact: 24.6)
    * *Intent:* %========================================================================== % function out = nidm_co...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 292 instances
* *Manual Memory Allocation (weighted view):* 19
* *State Mutation (weighted view):* 955
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 232`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 19`
* *Risk/State:* State Mutation `state_mutation: 371`, Commented-Out Code `dead_code: 16`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.144
  * `Betweenness (structural):` 0.016427 | `Closeness (structural):` 0.09347
  * `Imports (Out-Degree: 38):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `toolbox/dcm_meeg/spm_api_erp.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.639)
- **Top Global Matches:** file_cluster_6: 6.639, file_cluster_4: 12.357, file_cluster_8: 13.536
- **Magnitude:** 1569.08 | **LOC:** 1554 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.11; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load_Callback` **(Many-Argument Workhorses)** (Impact: 508.5)
    * *Intent:* %-DCM files and directories: Load and save %========================================================...
  * `connections_Callback` **(Many-Argument Workhorses)** (Impact: 96.3)
    * *Intent:* %-Connectivity %========================================================================== % Draw bu...
  * `estimate_Callback` **(Many-Argument Workhorses)** (Impact: 50.1)
    * *Intent:* %-Estimate, initialise and review %=================================================================...
  * `Datafile_Callback` **(Many-Argument Workhorses)** (Impact: 39.6)
    * *Intent:* % Data selection and design %=======================================================================...
  * `spatial_ok_Callback` **(Many-Argument Workhorses)** (Impact: 37.3)
    * *Intent:* % spatial model specification %=====================================================================...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 169 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 579
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 193`, Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 241`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 104`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.11
  * `Betweenness (structural):` 5.5e-05 | `Closeness (structural):` 0.000513
  * `Imports (Out-Degree: 36):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `spm_provenance.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.322)
- **Top Global Matches:** file_cluster_4: 6.322, file_cluster_6: 8.811, file_cluster_15: 12.522
- **Magnitude:** 1515.14 | **LOC:** 1114 | **CtrlFlow:** 29.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 0.122; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.1%), Guard Balance (formerly Safety Score) (81.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `serialize_jsonld` **(Many-Argument Workhorses)** (Impact: 157.6)
  * `serialize_json` **(Many-Argument Workhorses)** (Impact: 79.7)
  * `serialize_ttl` **(Defensive Guards)** (Impact: 57.9)
  * `serialize_provn` **(Defensive Guards)** (Impact: 57.4)
  * `serialize_dot` **(Many-Argument Workhorses)** (Impact: 41.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 262 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 845
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 256`, Structural Keywords (return/def/void/export) `structural_boundaries: 313`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 321`, Commented-Out Code `dead_code: 24`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 73`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.122
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.074838
  * `Imports (Out-Degree: 9):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `toolbox/FieldMap/FieldMap.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.838)
- **Top Global Matches:** file_cluster_6: 6.838, file_cluster_8: 12.094, file_cluster_4: 13.548
- **Magnitude:** 1487.3 | **LOC:** 2332 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); blast radius 0.182; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `FieldMap` **(Many-Argument Workhorses)** (Impact: 422.5)
    * *Intent:* % FieldMap is an SPM Toolbox for creating field maps and unwarping EPI. % A full description of the ...
  * `loaduint8` **(Compute Cores)** (Impact: 13.3)
    * *Intent:* %======================================================================= % % Load data function requ...
  * `paccuracy` **(Compute Cores)** (Impact: 9.2)
  * `smoothing_kernel` **(Many-Argument Workhorses)** (Impact: 3.6)
    * *Intent:* %_______________________________________________________________________ %__________________________...
  * `smooth_uint8` **(Parameter Forwarders)** (Impact: 2.5)
    * *Intent:* %======================================================================= % % Smoothing functions req...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 298 instances
* *Manual Memory Allocation (weighted view):* 20
* *State Mutation (weighted view):* 1005
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 209`, Structural Keywords (return/def/void/export) `structural_boundaries: 116`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 409`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 58`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.182
  * `Betweenness (structural):` 0.000103 | `Closeness (structural):` 0.001603
  * `Imports (Out-Degree: 31):` None
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/spm_brainwarp.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 12.746)
- **Top Global Matches:** file_cluster_8: 12.746, file_cluster_3: 15.231, file_cluster_6: 24.165
- **Magnitude:** 1465.02 | **LOC:** 688 | **CtrlFlow:** 26.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.101; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (97.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mrqcof` **(Many-Argument Workhorses)** (Impact: 441.6)
  * `mexFunction` **(Many-Argument Workhorses)** (Impact: 115.4)
  * `matmul` **(Stateful Encapsulated Methods)** (Impact: 11.2)
    * *Intent:* */
  * `scale` **(Encapsulated Accessors)** (Impact: 4.3)
  * `transform_grads` **(Encapsulated Accessors)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 278 instances
* *State Mutation (weighted view):* 877
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 116`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 321`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.101
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` math.h, mex.h, spm_mapping.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `toolbox/DEM/spm_MDP_VB_X.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.206)
- **Top Global Matches:** file_cluster_6: 8.206, file_cluster_8: 10.351, file_cluster_4: 15.683
- **Magnitude:** 1460.9 | **LOC:** 1675 | **CtrlFlow:** 29.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); blast radius 0.263; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.3%), Guard Balance (formerly Safety Score) (82.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `spm_MDP_VB_X` **(Many-Argument Workhorses)** (Impact: 399.2)
    * *Intent:* % active inference and learning using variational message passing % FORMAT [MDP] = spm_MDP_VB_X(MDP,...
  * `spm_MDP_VB_VOX` **(Many-Argument Workhorses)** (Impact: 83.4)
    * *Intent:* % FORMAT L = spm_MDP_VB_VOX(MDP,L,t) % returns likelihoods from voice recognition (and articulates r...
  * `spm_MDP_get_M` **(Many-Argument Workhorses)** (Impact: 25.1)
    * *Intent:* % FORMAT [M,MDP] = spm_MDP_get_M(MDP,T,Ng) % returns an update matrix for multiple models % MDP(m) -...
  * `spm_MDP_get_T` **(Defensive Guards)** (Impact: 18.7)
    * *Intent:* % FORMAT [T,V,HMM] = spm_MDP_get_T(MDP) % returns number of policies, policy cell array and HMM flag...
  * `spm_ind2sub` **(Compute Cores)** (Impact: 4.2)
    * *Intent:* % subscripts from linear index %--------------------------------------------------------------------...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 280 instances
* *State Mutation (weighted view):* 896
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 235`, Structural Keywords (return/def/void/export) `structural_boundaries: 257`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 336`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 112`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.263
  * `Betweenness (structural):` 0.000236 | `Closeness (structural):` 0.006648
  * `Imports (Out-Degree: 24):` None
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `matlabbatch/cfg_getfile.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.228)
- **Top Global Matches:** file_cluster_4: 6.228, file_cluster_6: 9.268, file_cluster_15: 12.2
- **Magnitude:** 1407.82 | **LOC:** 1553 | **CtrlFlow:** 19.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); blast radius 0.756; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.9%), Complexity Load (formerly Cognitive Load) (69.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `selector` **(Many-Argument Workhorses)** (Impact: 141.0)
    * *Intent:* %======================================================================= %==========================...
  * `cfg_getfile` **(Compute Cores)** (Impact: 70.7)
    * *Intent:* % File selector % FORMAT [t,sts] = cfg_getfile(n,typ,mesg,sel,wd,filt,prms) % n - Number of files % ...
  * `listfiles` **(Many-Argument Workhorses)** (Impact: 48.5)
    * *Intent:* %======================================================================= %==========================...
  * `reg_filter` **(Many-Argument Workhorses)** (Impact: 38.6)
    * *Intent:* %======================================================================= %==========================...
  * `cpath` **(Compute Cores)** (Impact: 30.4)
    * *Intent:* %======================================================================= %==========================...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 234 instances
* *State Mutation (weighted view):* 782
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 188`, Structural Keywords (return/def/void/export) `structural_boundaries: 174`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 39`
* *Risk/State:* State Mutation `state_mutation: 314`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.756
  * `Betweenness (structural):` 0.001658 | `Closeness (structural):` 0.126507
  * `Imports (Out-Degree: 16):` None
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `toolbox/DEM/spm_MDP_VB_XX.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.76)
- **Top Global Matches:** file_cluster_6: 6.76, file_cluster_4: 12.104, file_cluster_8: 13.952
- **Magnitude:** 1370.42 | **LOC:** 1607 | **CtrlFlow:** 27.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 0.12; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.0%), Guard Balance (formerly Safety Score) (83.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `spm_MDP_VB_XX` **(Many-Argument Workhorses)** (Impact: 316.8)
    * *Intent:* % active inference and learning using belief propagation % FORMAT [MDP] = spm_MDP_VB_XX(MDP,OPTIONS)...
  * `spm_MDP_VB_VOX` **(Many-Argument Workhorses)** (Impact: 83.4)
    * *Intent:* % FORMAT L = spm_MDP_VB_VOX(MDP,L,t) % returns likelihoods from voice recognition (and articulates r...
  * `spm_forwards` **(Many-Argument Workhorses)** (Impact: 55.3)
    * *Intent:* % auxillary functions %========================================================================== % ...
  * `spm_MDP_get_M` **(Many-Argument Workhorses)** (Impact: 25.1)
    * *Intent:* % FORMAT [M,MDP] = spm_MDP_get_M(MDP,T,Ng) % returns an update matrix for multiple models % MDP(m) -...
  * `spm_backwards` **(Many-Argument Workhorses)** (Impact: 12.8)
    * *Intent:* % Backwards smoothing to evaluate posterior over initial states %-----------------------------------...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 263 instances
* *State Mutation (weighted view):* 832
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 208`, Structural Keywords (return/def/void/export) `structural_boundaries: 230`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 306`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 93`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.12
  * `Betweenness (structural):` 2.3e-05 | `Closeness (structural):` 0.000769
  * `Imports (Out-Degree: 27):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `toolbox/Longitudinal/spm_groupwise_ls.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 12.117)
- **Top Global Matches:** file_cluster_8: 12.117, file_cluster_3: 14.516, file_cluster_6: 23.986
- **Magnitude:** 1341.96 | **LOC:** 1001 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 0.128; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.3%), Guard Balance (formerly Safety Score) (90.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `spm_groupwise_ls` **(Many-Argument Workhorses)** (Impact: 411.4)
    * *Intent:* % Groupwise registration via least squares % FORMAT out = spm_groupwise_ls(Nii, output, prec, w_sett...
  * `compute_mean` **(Many-Argument Workhorses)** (Impact: 53.8)
    * *Intent:* %__________________________________________________________________________ %_______________________...
  * `transform_warp` **(Type Conversions)** (Impact: 2.1)
    * *Intent:* %__________________________________________________________________________ %_______________________...
  * `identity` **(Type Conversions)** (Impact: 1.8)
    * *Intent:* %__________________________________________________________________________ %_______________________...
  * `se3_basis` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* %__________________________________________________________________________ %_______________________...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 21 instances
* *Amplified Cascading Flux:* 234 instances
* *Manual Memory Allocation (weighted view):* 31
* *State Mutation (weighted view):* 852
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 142`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 384`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Resource Cleanup (close/free/dispose) `cleanup: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.128
  * `Betweenness (structural):` 3.4e-05 | `Closeness (structural):` 0.000769
  * `Imports (Out-Degree: 20):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/spm_vol_utils.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.165)
- **Top Global Matches:** file_cluster_6: 8.165, file_cluster_4: 12.59, file_cluster_8: 15.495
- **Magnitude:** 1308.28 | **LOC:** 799 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.101; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SLICE` **(Many-Argument Workhorses)** (Impact: 153.9)
    * *Intent:* /* Extract a slice through the image */
  * `RESAMPLE_D_1` **(Many-Argument Workhorses)** (Impact: 63.6)
    * *Intent:* /* First order hold resampling - trilinear interpolation */
  * `SLICE_1` **(Many-Argument Workhorses)** (Impact: 62.1)
    * *Intent:* /* First order hold resampling - trilinear interpolation */
  * `RESAMPLE_1` **(Many-Argument Workhorses)** (Impact: 56.3)
    * *Intent:* /* First order hold resampling - trilinear interpolation */
  * `SLICE_POLY` **(Many-Argument Workhorses)** (Impact: 53.9)
    * *Intent:* /* Sinc resampling */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 199 instances
* *State Mutation (weighted view):* 664
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 75`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 266`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.101
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` math.h, spm_getdata.h, spm_make_lookup.h, stdlib.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/shoot_optimN.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.633)
- **Top Global Matches:** file_cluster_4: 7.633, file_cluster_6: 7.677, file_cluster_16: 13.875
- **Magnitude:** 1284.66 | **LOC:** 768 | **CtrlFlow:** 15.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 0.115; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (93.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `relax` **(Many-Argument Workhorses)** (Impact: 91.0)
  * `fmg` **(Many-Argument Workhorses)** (Impact: 46.2)
    * *Intent:* */
  * `LtLf` **(Many-Argument Workhorses)** (Impact: 46.0)
  * `sumsq` **(Many-Argument Workhorses)** (Impact: 37.9)
  * `solve` **(Many-Argument Workhorses)** (Impact: 28.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 284 instances
* *State Mutation (weighted view):* 927
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 99`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 16`
* *Risk/State:* State Mutation `state_mutation: 359`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.115
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000385
  * `Imports (Out-Degree: 4):` math.h, shoot_boundary.h, shoot_multiscale.h, spm_mex.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `spm_preproc8.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.563)
- **Top Global Matches:** file_cluster_4: 7.563, file_cluster_6: 10.558, file_cluster_15: 12.634
- **Magnitude:** 1282.72 | **LOC:** 1000 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.106; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.2%), Guard Balance (formerly Safety Score) (93.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `spm_preproc8` **(Many-Argument Workhorses)** (Impact: 248.1)
    * *Intent:* % Combined Segmentation and Spatial Normalisation % % FORMAT results = spm_preproc8(obj) % % obj is ...
  * `latent` **(Many-Argument Workhorses)** (Impact: 9.7)
    * *Intent:* %======================================================================= %==========================...
  * `log_likelihoods` **(Many-Argument Workhorses)** (Impact: 8.2)
    * *Intent:* %======================================================================= %==========================...
  * `transf` **(Defensive Guards)** (Impact: 7.3)
    * *Intent:* %======================================================================= %==========================...
  * `log_likelihoods_nonpar` **(Compute Cores)** (Impact: 6.8)
    * *Intent:* %======================================================================= %==========================...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 36 instances
* *Amplified Cascading Flux:* 293 instances
* *Manual Memory Allocation (weighted view):* 27
* *State Mutation (weighted view):* 961
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 139`, Structural Keywords (return/def/void/export) `structural_boundaries: 138`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 375`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.106
  * `Betweenness (structural):` 3.8e-05 | `Closeness (structural):` 0.004958
  * `Imports (Out-Degree: 15):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `spm_deformations.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.252)
- **Top Global Matches:** file_cluster_6: 8.252, file_cluster_4: 8.322, file_cluster_9: 14.833
- **Magnitude:** 1233.72 | **LOC:** 818 | **CtrlFlow:** 26.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); blast radius 0.123; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.2%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `push_def` **(Many-Argument Workhorses)** (Impact: 129.4)
    * *Intent:* %========================================================================== % function out = push_de...
  * `pull_def` **(Many-Argument Workhorses)** (Impact: 113.1)
    * *Intent:* %========================================================================== % function out = pull_de...
  * `get_sn2def` **(Compute Cores)** (Impact: 21.6)
    * *Intent:* %========================================================================== % function [Def,mat] = g...
  * `get_job` **(Compute Cores)** (Impact: 15.6)
    * *Intent:* %========================================================================== % function [Def,mat] = g...
  * `spm_deformations` **(Compute Cores)** (Impact: 14.8)
    * *Intent:* % Various deformation field utilities % FORMAT out = spm_deformations(job) % job - a job created via...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 253 instances
* *Manual Memory Allocation (weighted view):* 19
* *State Mutation (weighted view):* 836
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 143`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`
* *Risk/State:* State Mutation `state_mutation: 330`, Commented-Out Code `dead_code: 15`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.123
  * `Betweenness (structural):` 3.9e-05 | `Closeness (structural):` 0.001603
  * `Imports (Out-Degree: 28):` None
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `spm_sp.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.361)
- **Top Global Matches:** file_cluster_15: 8.361, file_cluster_4: 8.768, file_cluster_16: 9.403
- **Magnitude:** 1207.62 | **LOC:** 1416 | **CtrlFlow:** 52.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); blast radius 0.298; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.1%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `spm_sp` **(Many-Argument Workhorses)** (Impact: 563.8)
    * *Intent:* % Orthogonal (design) matrix space setting & manipulation % FORMAT varargout = spm_spc(action,vararg...
  * `sf_rY` **(Compute Cores)** (Impact: 11.7)
    * *Intent:* %======================================================================= % r = spm_sp('r',sX[,Y]) % ...
  * `sf_n` **(Compute Cores)** (Impact: 11.4)
    * *Intent:* %======================================================================= % if the null space is in s...
  * `sf_jbY` **(Compute Cores)** (Impact: 6.6)
    * *Intent:* %======================================================================= r = sX.rk; if r > 0 y = ( s...
  * `sf_jbp` **(Compute Cores)** (Impact: 5.6)
    * *Intent:* %======================================================================= r = sX.rk; if r > 0 px = sX...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 155 instances
* *State Mutation (weighted view):* 473
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 400`, Structural Keywords (return/def/void/export) `structural_boundaries: 180`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 32`
* *Risk/State:* State Mutation `state_mutation: 163`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.298
  * `Betweenness (structural):` 0.000162 | `Closeness (structural):` 0.076832
  * `Imports (Out-Degree: 4):` None
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `spm_eeg_prep_ui.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.859)
- **Top Global Matches:** file_cluster_15: 6.859, file_cluster_11: 7.855, file_cluster_12: 8.124
- **Magnitude:** 1165.54 | **LOC:** 1605 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.103; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (62.4%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update_menu` **(I/O & Config Routines)** (Impact: 38.5)
    * *Intent:* %========================================================================== % function update_menu %...
  * `match_fiducials` **(Compute Cores)** (Impact: 17.2)
    * *Intent:* %========================================================================== % function match_fiducia...
  * `LoadEEGSensCB` **(I/O & Config Routines)** (Impact: 16.8)
    * *Intent:* %========================================================================== % function LoadEEGSensCB...
  * `ChanTypeCB` **(I/O & Config Routines)** (Impact: 12.1)
    * *Intent:* %========================================================================== % function ChanTypeCB %=...
  * `plot_sensors2D` **(Many-Argument Workhorses)** (Impact: 11.1)
    * *Intent:* %========================================================================== % function plot_sensors2...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 239 instances
* *State Mutation (weighted view):* 849
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 179`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 44`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 371`, Commented-Out Code `dead_code: 43`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.103
  * `Betweenness (structural):` 5e-05 | `Closeness (structural):` 0.001246
  * `Imports (Out-Degree: 35):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `toolbox/DEM/DEMO_AI_NLSI.m` (MATLAB) | Magnitude: 17.32 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: State Mutation (state_mutation: 12), Variable Declarations (core_var_decl: 4), Short Names (design_short_vars: 3), Manual Memory Allocation (memory_alloc: 2)
- `toolbox/dcm_meeg/spm_fp_cmc_tfm.m` (MATLAB) | Magnitude: 34.72 | Delta: **0.148** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: State Mutation (state_mutation: 17), Variable Declarations (core_var_decl: 16), Short Names (design_short_vars: 15), Math & Scientific Calls (scientific: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tests/test_spm_run_dcm_bms.m` (MATLAB) | Magnitude: 134.0 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 48), State Mutation (state_mutation: 46), snake_case Names (design_snake_case: 30), Short Names (design_short_vars: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `tests/ROBOT_DCM_fMRI.m` (MATLAB) | Magnitude: 77.48 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), State Mutation (state_mutation: 27), Variable Declarations (core_var_decl: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `matlabbatch/@cfg_item/gencode.m` (MATLAB) | Magnitude: 24.42 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: State Mutation (state_mutation: 5), Variable Declarations (core_var_decl: 5), snake_case Names (design_snake_case: 5), Branches & Conditionals (branch: 2)
- `spm_extrapolate_def.m` (MATLAB) | Magnitude: 45.42 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), State Mutation (state_mutation: 13), Variable Declarations (core_var_decl: 12), Short Names (design_short_vars: 10)
- `config/spm_cfg_eeg_inv_optimize.m` (MATLAB) | Magnitude: 217.04 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: State Mutation (state_mutation: 118), Variable Declarations (core_var_decl: 56), Space Indentation (indent_spaces: 41), snake_case Names (design_snake_case: 23)
- `spm_mesh_edges.m` (MATLAB) | Magnitude: 15.66 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 5), UPPER_CASE Names (design_upper_case: 5), Short Names (design_short_vars: 5), State Mutation (state_mutation: 3)
- `toolbox/Neural_Models/spm_mfa_bi.m` (MATLAB) | Magnitude: 33.88 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 10), Short Names (design_short_vars: 10), State Mutation (state_mutation: 7), Space Indentation (indent_spaces: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/Makefile.var` (MAKEFILE) | Magnitude: 28.48 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 48), Space Indentation (indent_spaces: 34), Variable Declarations (core_var_decl: 33), UPPER_CASE Names (design_upper_case: 33)
- `src/shoot_diffeo3d.h` (C) | Magnitude: 34.46 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 19), Calls & Signatures With Arguments (args: 19), Public / Exported Surface (api: 19), Pointers & Addressing (pointers: 17)
- `src/shoot_optimN.h` (C) | Magnitude: 16.08 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 4), Public / Exported Surface (api: 4), Pointers & Addressing (pointers: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `matlabbatch/cfg_basicio/cfg_vout_dir_move.m` (MATLAB) | Magnitude: 24.6 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: State Mutation (state_mutation: 6), Space Indentation (indent_spaces: 5), Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 4)
- `matlabbatch/cfg_basicio/cfg_vout_file_move.m` (MATLAB) | Magnitude: 24.6 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: State Mutation (state_mutation: 6), Space Indentation (indent_spaces: 5), Variable Declarations (core_var_decl: 4), snake_case Names (design_snake_case: 4)
- `matlabbatch/cfg_basicio/cfg_vout_mkdir.m` (MATLAB) | Magnitude: 24.6 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: State Mutation (state_mutation: 6), Variable Declarations (core_var_decl: 3), snake_case Names (design_snake_case: 3), Branches & Conditionals (branch: 2)
- `toolbox/DEM/spm_voice_iQ.m` (MATLAB) | Magnitude: 8.7 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Defensive Checks (assert/try/guards) (safety: 8), Variable Declarations (core_var_decl: 8), Short Names (design_short_vars: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `toolbox/dcm_meeg/spm_dcm_tfm_multimodal.m` (MATLAB) | Magnitude: 145.74 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: State Mutation (state_mutation: 94), Variable Declarations (core_var_decl: 37), Short Names (design_short_vars: 25), Defensive Checks (assert/try/guards) (safety: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/shoot_optimN.c` (C) | Magnitude: 1284.66 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 584), State Mutation (state_mutation: 359), Variable Declarations (core_var_decl: 127), snake_case Names (design_snake_case: 127)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `spm_deformations.m` (MATLAB) | Magnitude: 1233.72 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 450), State Mutation (state_mutation: 330), Variable Declarations (core_var_decl: 272), snake_case Names (design_snake_case: 192)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tests/test_spm_get_data.m` (MATLAB) | Magnitude: 12.76 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Test Assertions (test: 7), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6), State Mutation (state_mutation: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `@gifti/private/read_freesurfer_file.m` (MATLAB) | Magnitude: 162.94 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: State Mutation (state_mutation: 44), File & Network I/O (io: 27), Variable Declarations (core_var_decl: 26), snake_case Names (design_snake_case: 25)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `spm.m` -> **Severity: 2.285** (Bridge: 0.0228 * Flux: 100.0%)
- `spm_check_installation.m` -> **Severity: 1.653** (Bridge: 0.0165 * Flux: 100.0%)
- `spm_results_nidm.m` -> **Severity: 1.643** (Bridge: 0.0164 * Flux: 100.0%)
- `spm_figure.m` -> **Severity: 1.266** (Bridge: 0.0127 * Flux: 100.0%)
- `spm_list.m` -> **Severity: 0.967** (Bridge: 0.0097 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `@xmltree/find.m` -> **Severity: 22.895** (Embedded: 0.3034 * Error Risk: 75.4724%)
- `@gifti/struct.m` -> **Severity: 20.551** (Embedded: 0.3787 * Error Risk: 54.2752%)
- `@file_array/reshape.m` -> **Severity: 17.271** (Embedded: 0.2953 * Error Risk: 58.4884%)
- `@xmltree/private/xml_parser.m` -> **Severity: 17.167** (Embedded: 0.2015 * Error Risk: 85.1833%)
- `spm.m` -> **Severity: 15.301** (Embedded: 0.19 * Error Risk: 80.5142%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `@gifti/struct.m` -> **Severity: 21958.2** (Blast Radius: 219.582 * Doc Risk: 100.0%)
- `@file_array/reshape.m` -> **Severity: 19312.0** (Blast Radius: 193.12 * Doc Risk: 100.0%)
- `@meeg/isempty.m` -> **Severity: 4214.3** (Blast Radius: 42.143 * Doc Risk: 100.0%)
- `@file_array/numel.m` -> **Severity: 3576.9** (Blast Radius: 35.769 * Doc Risk: 100.0%)
- `@xmltree/find.m` -> **Severity: 1609.6** (Blast Radius: 16.096 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`memory_alloc`:** 4673 literal sites + 10 sites through wrappers = 4683
- **`panics_and_aborts`:** 1839 literal sites + 1 sites through wrappers = 1840

- `MZ_MALLOC` (macro, memory_alloc, primitive): 7 call sites in 1 files -- `@gifti/private/miniz.c`
- `MZ_REALLOC` (macro, memory_alloc, primitive): 3 call sites in 1 files -- `@gifti/private/miniz.c`
- `equalise_colourmap` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `spm_colourmap.m`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 60130 call pairs -- scoped 4.2%, unique 24.5%, ambiguous 8.9%, external 62.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| matlab | 56957 | 2.7% | 25.9% | 9.4% | 62.1% |
| c | 3028 | 32.1% | 0.3% | 0.1% | 67.5% |
| cpp | 106 | 45.3% | 0.0% | 0.0% | 54.7% |
| makefile | 18 | 0.0% | 0.0% | 0.0% | 100.0% |
| html | 11 | 0.0% | 0.0% | 0.0% | 100.0% |
| shell | 10 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 2398 source files by call graph, 21 headers by include count, 169 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `@meeg/isempty.m` | 769 | 1038 | 2137 |
| `@file_array/numel.m` | 765 | 1035 | 1857 |
| `@xmltree/find.m` | 460 | 519 | 1546 |
| `spm_figure.m` | 351 | 360 | 866 |
| `@gifti/plot.m` | 349 | 330 | 357 |

| Header | Files that include it |
|---|---|
| `src/spm_mapping.h` | 10 |
| `src/spm_mex.h` | 9 |
| `src/shoot_boundary.h` | 8 |
| `src/shoot_optim3d.h` | 4 |
| `src/bsplines.h` | 3 |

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
