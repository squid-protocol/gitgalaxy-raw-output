# ARCHITECTURAL_BRIEF: fieldtrip
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/fieldtrip/fieldtrip` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 3210 analyzed artifact(s), 266296 LOC.
- **Load-bearing artifact:** `utilities/dccnpath.m` -- 537 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/rfbevent.c` -- pulls in 18 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `fileio/ft_filetype.m` at magnitude 4706.26 (structural weight, not risk).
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
| Total Artifacts | 8018 |
| Analyzed Artifacts (Scanned) | 3210 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 4808 |
| Total LOC | 266296 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 40.0% |
| Dominant Lang | MATLAB |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4811 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 1.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.7723 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 199 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| MATLAB | 2913 | 240338 | 90.7% |
| C | 90 | 11811 | 2.8% |
| CPP | 70 | 9573 | 2.2% |
| MARKDOWN | 64 | 0 | 2.0% |
| PLAINTEXT | 39 | 0 | 1.2% |
| MAKEFILE | 20 | 1644 | 0.6% |
| SHELL | 6 | 2654 | 0.2% |
| YAML | 4 | 79 | 0.1% |
| PYTHON | 2 | 112 | 0.1% |
| HTML | 1 | 54 | 0.0% |
| BATCH | 1 | 31 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 6 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 3204 |
| cp1252 | cp1252-fallback | 6 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules 35%, Many-Argument Workhorses Files 30%, Data / Markup / Trivial 11%, Compute Cores Files 8%, Large Core Modules (2) 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 3107 | 96.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 103 | 3.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 4808*

**Composition by Extension & Reason:**
- `.m`: 2299x Excluded (ignored directory: external), 68x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 10x Excluded (Saturation: Line 10 exceeds 500 chars)
- `no_extension`: 95x Excluded (Binary Format Detected), 93x Excluded (ignored directory: external), 30x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.mexa64`: 90x Excluded (ignored directory: external), 73x Excluded (Unsupported Extension: '.mexa64'), 34x Excluded (Binary Format Detected)
- `.mexmaci64`: 89x Excluded (ignored directory: external), 64x Excluded (Unsupported Extension: '.mexmaci64'), 30x Excluded (Binary Format Detected)
- `.mexw64`: 69x Excluded (ignored directory: external), 55x Excluded (Unsupported Extension: '.mexw64'), 29x Excluded (Binary Format Detected)
- `.mexw32`: 64x Excluded (ignored directory: external), 59x Excluded (Unsupported Extension: '.mexw32'), 29x Excluded (Binary Format Detected)
- `.mat`: 124x Excluded (Unsupported Extension: '.mat'), 22x Excluded (ignored directory: external), 1x Excluded (Binary Format Detected)
- `.mexmaca64`: 75x Excluded (Unsupported Extension: '.mexmaca64'), 34x Excluded (ignored directory: external), 30x Excluded (Binary Format Detected)
- `.c`: 73x Excluded (ignored directory: external), 64x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.mexglx`: 55x Excluded (Unsupported Extension: '.mexglx'), 51x Excluded (ignored directory: external), 24x Excluded (Binary Format Detected)
- `.mexmaci`: 54x Excluded (Unsupported Extension: '.mexmaci'), 45x Excluded (ignored directory: external), 27x Excluded (Binary Format Detected)
- `.txt`: 92x Excluded (ignored directory: external), 17x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.h`: 56x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 39x Excluded (ignored directory: external)
- `.p`: 84x Excluded (ignored directory: external), 1x Excluded (Unsupported Extension: '.p')
- `.exe`: 62x Excluded (Explicitly Denied Extension: '.exe')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.9 | 41.9 | 43.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 98.2 | 67.9 | 69.8 | 52.1 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 22.1 | 17.7 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 14.7 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 97.7 | 3.8 | 3.4 | 3.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 57.7 | 99.9 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 93.2 | 2.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.6 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 0.8 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 94.9 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 6197 | 1289 | 5 | `fileio/private/read_besa_besa.m` |
| cleanup | 1723 | 646 | 2 | `fileio/private/read_besa_besa.m` |
| guards | 18507 | 1861 | 16 | `fileio/ft_read_event.m` |
| danger | 1982 | 582 | 1 | `test/test_ft_timelockanalysis_new.m` |
| concurrency | 172 | 65 | 0 | `realtime/src/acquisition/gtec/gdsnetworkinterfacedemo_platform_specific.hpp` |
| connectivity | 4846 | 3009 | 2 | `ft_electrodeplacement.m` |
| io | 3139 | 606 | 1 | `fileio/private/read_4d_hdr.m` |
| crypto | 0 | 0 | 0 | - |
| ipc | 179 | 58 | 0 | `src/rfbevent.c` |
| time | 437 | 127 | 0 | `test/invalid/failed_old_specest_vs_oldimplementation.m` |
| serialization | 663 | 379 | 1 | `test/test_ft_freqanalysis.m` |
| regex | 425 | 129 | 0 | `utilities/ft_channelselection.m` |
| events | 51 | 17 | 0 | `realtime/src/acquisition/neuralynx/nlx2ft.cc` |
| tests | 2 | 1 | 0 | `test/test_nanstat.m` |
| docs | 561 | 133 | 0 | `realtime/online_eeg/private/portmidi.h` |
| debt | 4537 | 992 | 3 | `ft_volumerealign.m` |
| mutation | 206710 | 3047 | 147 | `bin/synchronize-private.sh` |
| dead_code | 4115 | 3002 | 2 | `realtime/src/acquisition/siemens/include/nifti1.h` |
| credential | 14 | 9 | 0 | `test/test_bug2096.m` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 8202 | 830 | 4 | `fileio/private/ft_warp_apply.m` |
| ui | 2730 | 408 | 1 | `test/test_ft_plot_sens.m` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `fileio/private/read_4d_hdr.m` (Hits: 158)
- `fileio/private/read_besa_besa.m` (Hits: 130)
- `fileio/private/read_itab_mhd.m` (Hits: 111)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **dccnpath.m** (`utilities/dccnpath.m`) — 537 inbound connections
2. **any.m** (`compat/matlablt2010b/@uint64/any.m`) — 472 inbound connections
3. **all.m** (`compat/matlablt2010b/@uint64/all.m`) — 387 inbound connections
4. **max.m** (`compat/matlablt2010b/@uint64/max.m`) — 354 inbound connections
5. **abs.m** (`compat/matlablt2010b/@uint64/abs.m`) — 315 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **rfbevent.c** (`src/rfbevent.c`) — 18 outbound dependencies
2. **opengl_client.cc** (`realtime/src/acquisition/siemens/src/opengl_client.cc`) — 18 outbound dependencies
3. **viewer.cc** (`realtime/src/utilities/viewer/viewer.cc`) — 16 outbound dependencies
4. **gdsnetworkinterfacedemo_platform_specific.hpp** (`realtime/src/acquisition/gtec/gdsnetworkinterfacedemo_platform_specific.hpp`) — 15 outbound dependencies
5. **main.cpp** (`realtime/src/acquisition/gtec/main.cpp`) — 15 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `ft_filetype` **(Many-Argument Workhorses)** (@ `fileio/ft_filetype.m`) -> Impact: **1551.7** | LOC: 1713
  * *Intent:* % FT_FILETYPE determines the filetype of many EEG/MEG/MRI data files by % looking at the name, extension and optionally (part of) its contents. % It t...
- `ft_read_event` **(Many-Argument Workhorses)** (@ `fileio/ft_read_event.m`) -> Impact: **1166.8** | LOC: 2689
  * *Intent:* % FT_READ_EVENT reads all events from an EEG, MEG or other time series dataset and % returns them in a common data-independent structure. The supporte...
- `ft_read_header` **(Many-Argument Workhorses)** (@ `fileio/ft_read_header.m`) -> Impact: **1075.3** | LOC: 3007
  * *Intent:* % FT_READ_HEADER reads header information from a variety of EEG, MEG and other time % series data files and represents the header information in a com...
- `ft_read_data` **(Many-Argument Workhorses)** (@ `fileio/ft_read_data.m`) -> Impact: **800.6** | LOC: 1774
  * *Intent:* % FT_READ_DATA reads data from a variety of EEG, MEG and other time series data files % and represents it in a common data-independent format. The sup...
- `ft_sourceplot` **(Many-Argument Workhorses)** (@ `ft_sourceplot.m`) -> Impact: **748.2** | LOC: 1564
  * *Intent:* % FT_SOURCEPLOT plots functional source reconstruction data on slices or on a surface, % optionally as an overlay on anatomical MRI data, where statis...
- `ft_read_headshape` **(Many-Argument Workhorses)** (@ `fileio/ft_read_headshape.m`) -> Impact: **733.1** | LOC: 1671
  * *Intent:* % FT_READ_HEADSHAPE reads the fiducials and/or the measured headshape and/or meshes % that describe headsurfaces, headmodels or cortical sheets from a...
- `ft_connectivityanalysis` **(Many-Argument Workhorses)** (@ `ft_connectivityanalysis.m`) -> Impact: **706.7** | LOC: 1351
  * *Intent:* % FT_CONNECTIVITYANALYSIS computes various measures of connectivity between % MEG/EEG channels or between source-level signals. % % Use as % stat = ft...
- `ft_sourcedescriptives` **(Many-Argument Workhorses)** (@ `ft_sourcedescriptives.m`) -> Impact: **643.1** | LOC: 1118
  * *Intent:* % FT_SOURCEDESCRIPTIVES computes descriptive parameters of the source % analysis results. % % Use as % [source] = ft_sourcedescriptives(cfg, source) %...
- `getdimord` **(Many-Argument Workhorses)** (@ `fileio/private/getdimord.m`) -> Impact: **613.8** | LOC: 755
  * *Intent:* % GETDIMORD determine the dimensions and order of a data field in a FieldTrip % structure. % % Use as % dimord = getdimord(data, field) % % See also G...
- `getdimord` **(Many-Argument Workhorses)** (@ `forward/private/getdimord.m`) -> Impact: **613.8** | LOC: 755
  * *Intent:* % GETDIMORD determine the dimensions and order of a data field in a FieldTrip % structure. % % Use as % dimord = getdimord(data, field) % % See also G...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `__monolith__` | 163 | 69369.64 | 70.18% | 30.79% |
| `fileio/private` | 372 | 58868.06 | 62.18% | 36.36% |
| `private` | 321 | 39224.02 | 54.04% | 38.64% |
| `fileio` | 34 | 27539.82 | 58.64% | 34.08% |
| `utilities` | 96 | 19185.22 | 59.74% | 36.51% |
| `plotting/private` | 91 | 11788.06 | 54.1% | 36.45% |
| `forward/private` | 96 | 11755.32 | 54.35% | 38.9% |
| `utilities/private` | 119 | 11321.08 | 54.83% | 35.99% |
| `plotting` | 32 | 9223.68 | 69.47% | 26.91% |
| `src` | 72 | 7583.66 | 44.24% | 33.03% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `utilities/ft_affinecoordinates.m` -> **100.0%** Exposure
- `fileio/private/fetch_url.m` -> **99.9999%** Exposure
- `fileio/private/netmeg2grad.m` -> **99.9999%** Exposure
- `fileio/private/dimlength.m` -> **99.9986%** Exposure
- `private/dimlength.m` -> **99.9986%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `.github/scripts/suggest_tests.py` -> **100.0%** Exposure
- `realtime/src/acquisition/siemens/python/fakeScanner.py` -> **100.0%** Exposure
- `besa2fieldtrip.m` -> **100.0%** Exposure
- `compat/matlablt2010b/iscolumn.m` -> **100.0%** Exposure
- `compat/matlablt2010b/ismatrix.m` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `realtime/src/acquisition/amp/AmpServerClient.cpp` -> **21** Orphaned Functions | **0** Duplicates
- `realtime/src/acquisition/tmsi/Feature.cpp` -> **20** Orphaned Functions | **0** Duplicates
- `test/invalid/failed_ft_sourceanalysis.m` -> **19** Orphaned Functions | **0** Duplicates
- `realtime/src/acquisition/siemens/src/PixelDataGrabber.cc` -> **17** Orphaned Functions | **0** Duplicates
- `realtime/src/acquisition/gtec/Transceiver.cpp` -> **9** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `utilities/ft_trackusage.m` -> **99.9999%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `715` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `738` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `fileio/ft_filetype.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.549)
- **Top Global Matches:** file_cluster_4: 7.549, file_cluster_15: 11.337, file_cluster_16: 12.074
- **Magnitude:** 4706.26 | **LOC:** 1873 | **CtrlFlow:** 50.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **46** in-repo importer(s); blast radius 4.645; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.7%), Guard Balance (formerly Safety Score) (98.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ft_filetype` **(Many-Argument Workhorses)** (Impact: 1551.7)
    * *Intent:* % FT_FILETYPE determines the filetype of many EEG/MEG/MRI data files by % looking at the name, exten...
  * `filetype_check_neuralynx_cds` **(Compute Cores)** (Impact: 8.5)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION that ch...
  * `filetype_check_spmeeg_mat` **(Compute Cores)** (Impact: 7.7)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION that ch...
  * `filetype_header_contains` **(Defensive Guards)** (Impact: 6.8)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION that ch...
  * `filetype_check_ascii` **(Compute Cores)** (Impact: 5.9)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION that ch...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1017 instances
* *State Mutation (weighted view):* 3062
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 369`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 1028`, FIXME / HACK Markers `fragile_debt: 10`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.645
  * `Betweenness (structural):` 0.000555 | `Closeness (structural):` 0.143925
  * `Imports (Out-Degree: 7):` None
  * `Imported By (In-Degree: 46):` (Excluded from Brief to save tokens)

### `fileio/ft_read_header.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.423)
- **Top Global Matches:** file_cluster_6: 6.423, file_cluster_4: 10.891, file_cluster_8: 15.127
- **Magnitude:** 4210.6 | **LOC:** 3097 | **CtrlFlow:** 24.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **157** in-repo importer(s); blast radius 5.542; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.2%), Guard Balance (formerly Safety Score) (91.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ft_read_header` **(Many-Argument Workhorses)** (Impact: 1075.3)
    * *Intent:* % FT_READ_HEADER reads header information from a variety of EEG, MEG and other time % series data fi...
  * `recursive_read_header` **(Defensive Guards)** (Impact: 15.0)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION to dete...
  * `fixlabels` **(Defensive Guards)** (Impact: 4.9)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION to fill...
  * `fixchantype` **(Defensive Guards)** (Impact: 3.4)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION to fill...
  * `filesize` **(Compute Cores)** (Impact: 3.3)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION to dete...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 950 instances
* *Manual Memory Allocation (weighted view):* 23
* *State Mutation (weighted view):* 3055
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 503`, Structural Keywords (return/def/void/export) `structural_boundaries: 334`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 1155`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 10`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 183`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.542
  * `Betweenness (structural):` 0.009398 | `Closeness (structural):` 0.101553
  * `Imports (Out-Degree: 102):` None
  * `Imported By (In-Degree: 157):` (Excluded from Brief to save tokens)

### `fileio/ft_read_event.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.308)
- **Top Global Matches:** file_cluster_1: 5.308, file_cluster_3: 48.231, file_cluster_8: 70.078
- **Magnitude:** 3769.42 | **LOC:** 2690 | **CtrlFlow:** 30.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **94** in-repo importer(s); blast radius 3.217; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ft_read_event` **(Many-Argument Workhorses)** (Impact: 1166.8)
    * *Intent:* % FT_READ_EVENT reads all events from an EEG, MEG or other time series dataset and % returns them in...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 818 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 23
* *State Mutation (weighted view):* 2563
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 542`, Structural Keywords (return/def/void/export) `structural_boundaries: 588`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 927`, Commented-Out Code `dead_code: 5`, FIXME / HACK Markers `fragile_debt: 12`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 222`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.217
  * `Betweenness (structural):` 0.00106 | `Closeness (structural):` 0.033548
  * `Imports (Out-Degree: 67):` None
  * `Imported By (In-Degree: 94):` (Excluded from Brief to save tokens)

### `fileio/private/ft_checkdata.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.812)
- **Top Global Matches:** file_cluster_4: 7.812, file_cluster_6: 9.404, file_cluster_9: 12.469
- **Magnitude:** 3044.56 | **LOC:** 1911 | **CtrlFlow:** 34.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.7%), Guard Balance (formerly Safety Score) (91.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ft_checkdata` **(Many-Argument Workhorses)** (Impact: 434.4)
    * *Intent:* % FT_CHECKDATA checks the input data of the main FieldTrip functions, e.g. whether the % type of dat...
  * `fixcsd` **(Many-Argument Workhorses)** (Impact: 382.2)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % represent the cros...
  * `source2volume` **(Defensive Guards)** (Impact: 21.8)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % convert between dat...
  * `freq2raw` **(Defensive Guards)** (Impact: 20.9)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % convert between dat...
  * `chan2source` **(Defensive Guards)** (Impact: 20.3)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % convert between dat...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 636 instances
* *Manual Memory Allocation (weighted view):* 39
* *State Mutation (weighted view):* 1978
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 411`, Structural Keywords (return/def/void/export) `structural_boundaries: 265`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 706`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 9`
* *Architecture:* Public / Exported Surface `api: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 122`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.15
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 19):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `utilities/ft_checkdata.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.812)
- **Top Global Matches:** file_cluster_4: 7.812, file_cluster_6: 9.404, file_cluster_9: 12.469
- **Magnitude:** 3044.56 | **LOC:** 1911 | **CtrlFlow:** 34.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.7%), Guard Balance (formerly Safety Score) (91.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ft_checkdata` **(Many-Argument Workhorses)** (Impact: 434.4)
    * *Intent:* % FT_CHECKDATA checks the input data of the main FieldTrip functions, e.g. whether the % type of dat...
  * `fixcsd` **(Many-Argument Workhorses)** (Impact: 382.2)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % represent the cros...
  * `source2volume` **(Defensive Guards)** (Impact: 21.8)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % convert between dat...
  * `freq2raw` **(Defensive Guards)** (Impact: 20.9)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % convert between dat...
  * `chan2source` **(Defensive Guards)** (Impact: 20.3)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % convert between dat...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 636 instances
* *Manual Memory Allocation (weighted view):* 39
* *State Mutation (weighted view):* 1978
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 411`, Structural Keywords (return/def/void/export) `structural_boundaries: 265`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 706`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 9`
* *Architecture:* Public / Exported Surface `api: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 122`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.15
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 19):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ft_sourceplot.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.224)
- **Top Global Matches:** file_cluster_8: 6.224, file_cluster_6: 14.26, file_cluster_4: 22.873
- **Magnitude:** 2792.58 | **LOC:** 2164 | **CtrlFlow:** 34.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **66** in-repo importer(s); blast radius 1.858; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.7%), Guard Balance (formerly Safety Score) (86.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ft_sourceplot` **(Many-Argument Workhorses)** (Impact: 748.2)
    * *Intent:* % FT_SOURCEPLOT plots functional source reconstruction data on slices or on a surface, % optionally ...
  * `cb_redraw` **(Many-Argument Workhorses)** (Impact: 195.2)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%...
  * `cb_keyboard` **(Many-Argument Workhorses)** (Impact: 125.3)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%...
  * `cb_getposition` **(Many-Argument Workhorses)** (Impact: 17.7)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%...
  * `cb_buttonpress` **(Compute Cores)** (Impact: 9.6)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Cascading Flux:* 499 instances
* *Manual Memory Allocation (weighted view):* 8
* *State Mutation (weighted view):* 1641
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 404`, Structural Keywords (return/def/void/export) `structural_boundaries: 252`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 643`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 102`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.858
  * `Betweenness (structural):` 0.001053 | `Closeness (structural):` 0.020585
  * `Imports (Out-Degree: 26):` None
  * `Imported By (In-Degree: 66):` (Excluded from Brief to save tokens)

### `ft_databrowser.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.488)
- **Top Global Matches:** file_cluster_8: 7.488, file_cluster_3: 17.553, file_cluster_6: 19.25
- **Magnitude:** 2652.44 | **LOC:** 2391 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **55** in-repo importer(s); blast radius 1.958; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.6%), Guard Balance (formerly Safety Score) (87.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ft_databrowser` **(Many-Argument Workhorses)** (Impact: 262.8)
    * *Intent:* % FT_DATABROWSER can be used for visual inspection of data. Artifacts that were % detected by artifa...
  * `redraw_cb` **(Many-Argument Workhorses)** (Impact: 256.1)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%...
  * `keypress_cb` **(Many-Argument Workhorses)** (Impact: 142.5)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%...
  * `select_range_cb` **(Many-Argument Workhorses)** (Impact: 52.6)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%...
  * `definetrial_cb` **(Many-Argument Workhorses)** (Impact: 35.7)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 8 instances
* *Amplified Cascading Flux:* 533 instances
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 1795
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 346`, Structural Keywords (return/def/void/export) `structural_boundaries: 233`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 729`, Commented-Out Code `dead_code: 14`, FIXME / HACK Markers `fragile_debt: 20`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 88`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.958
  * `Betweenness (structural):` 0.001286 | `Closeness (structural):` 0.017139
  * `Imports (Out-Degree: 38):` None
  * `Imported By (In-Degree: 55):` (Excluded from Brief to save tokens)

### `fileio/private/read_besa_besa.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.648)
- **Top Global Matches:** file_cluster_8: 8.648, file_cluster_6: 10.877, file_cluster_4: 18.961
- **Magnitude:** 2475.38 | **LOC:** 2073 | **CtrlFlow:** 29.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 0.228; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.8%)
- **Documentation Coverage:** 77.4194% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read_BFMI` **(Many-Argument Workhorses)** (Impact: 179.3)
    * *Intent:* %% Read file main info block % file_info [structure] - Existing or blank BFMI structure % Blank need...
  * `read_BCAL` **(Many-Argument Workhorses)** (Impact: 92.8)
    * *Intent:* %% Read channel info block % channel_info [structure] - Existing or blank BCAL structure % Blank nee...
  * `read_BDAT` **(Many-Argument Workhorses)** (Impact: 91.3)
    * *Intent:* %% DATA BLOCK FUNCTIONS %% Read data block % % fif - file ID % file_length - total length of the fil...
  * `read_besa_besa` **(Many-Argument Workhorses)** (Impact: 86.3)
    * *Intent:* % READ_BESA_BESA reads data and header information from a BESA file % See formatting document <a hre...
  * `read_besa_besa_header` **(Compute Cores)** (Impact: 79.1)
    * *Intent:* % READ_BESA_BESA_HEADER reads header information from a BESA fileheader and skips data %% Open file ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 8 instances
* *Amplified Cascading Flux:* 406 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 1377
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 387`, Structural Keywords (return/def/void/export) `structural_boundaries: 253`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`
* *Risk/State:* State Mutation `state_mutation: 565`, TODO / Stub Markers `planned_debt: 10`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 130`, Public / Exported Surface `api: 28`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 70`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.228
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.074635
  * `Imports (Out-Degree: 3):` com.mathworks.mlwidgets.io.InterruptibleStreamCopier
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `fileio/ft_read_data.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.384)
- **Top Global Matches:** file_cluster_1: 5.384, file_cluster_3: 48.24, file_cluster_8: 70.083
- **Magnitude:** 2403.08 | **LOC:** 1775 | **CtrlFlow:** 33.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **95** in-repo importer(s); blast radius 3.064; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.5%), Complexity Load (formerly Cognitive Load) (80.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ft_read_data` **(Many-Argument Workhorses)** (Impact: 800.6)
    * *Intent:* % FT_READ_DATA reads data from a variety of EEG, MEG and other time series data files % and represen...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Cascading Flux:* 509 instances
* *Manual Memory Allocation (weighted view):* 22
* *State Mutation (weighted view):* 1577
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 363`, Structural Keywords (return/def/void/export) `structural_boundaries: 183`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 559`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 56`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.064
  * `Betweenness (structural):` 0.004414 | `Closeness (structural):` 0.07555
  * `Imports (Out-Degree: 81):` None
  * `Imported By (In-Degree: 95):` (Excluded from Brief to save tokens)

### `ft_prepare_layout.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.482)
- **Top Global Matches:** file_cluster_8: 8.482, file_cluster_3: 17.12, file_cluster_6: 20.121
- **Magnitude:** 2383.18 | **LOC:** 1843 | **CtrlFlow:** 30.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **59** in-repo importer(s); blast radius 1.992; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.0%), Guard Balance (formerly Safety Score) (86.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ft_prepare_layout` **(Many-Argument Workhorses)** (Impact: 566.4)
    * *Intent:* % FT_PREPARE_LAYOUT loads or creates a 2-D layout of the channel locations. This % layout is require...
  * `sens2lay` **(Many-Argument Workhorses)** (Impact: 144.2)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION % conve...
  * `outline_headshape` **(Many-Argument Workhorses)** (Impact: 63.9)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION generat...
  * `opto2lay` **(Many-Argument Workhorses)** (Impact: 48.9)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION % conve...
  * `shiftxy` **(Many-Argument Workhorses)** (Impact: 12.2)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION % shift...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 444 instances
* *Manual Memory Allocation (weighted view):* 25
* *State Mutation (weighted view):* 1493
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 317`, Structural Keywords (return/def/void/export) `structural_boundaries: 226`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 605`, Commented-Out Code `dead_code: 4`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 135`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.992
  * `Betweenness (structural):` 0.003406 | `Closeness (structural):` 0.039604
  * `Imports (Out-Degree: 18):` None
  * `Imported By (In-Degree: 59):` (Excluded from Brief to save tokens)

### `ft_volumerealign.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.184)
- **Top Global Matches:** file_cluster_6: 6.184, file_cluster_4: 11.674, file_cluster_8: 14.026
- **Magnitude:** 2345.76 | **LOC:** 2147 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); blast radius 0.533; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.7%), Guard Balance (formerly Safety Score) (87.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ft_volumerealign` **(Many-Argument Workhorses)** (Impact: 381.2)
    * *Intent:* % FT_VOLUMEREALIGN spatially aligns an anatomical MRI with head coordinates based on % external fidu...
  * `cb_keyboard_ortho` **(Many-Argument Workhorses)** (Impact: 168.0)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%...
  * `cb_redraw_ortho` **(Many-Argument Workhorses)** (Impact: 120.4)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%...
  * `cb_keyboard_surface` **(Many-Argument Workhorses)** (Impact: 27.0)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%...
  * `cb_getposition` **(Compute Cores)** (Impact: 13.9)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 429 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 1494
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 302`, Structural Keywords (return/def/void/export) `structural_boundaries: 150`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 17`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 636`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.533
  * `Betweenness (structural):` 0.00024 | `Closeness (structural):` 0.005298
  * `Imports (Out-Degree: 25):` None
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `fileio/ft_read_headshape.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.846)
- **Top Global Matches:** file_cluster_3: 6.846, file_cluster_8: 20.663, file_cluster_6: 33.528
- **Magnitude:** 2264.16 | **LOC:** 1720 | **CtrlFlow:** 30.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **60** in-repo importer(s); blast radius 2.378; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ft_read_headshape` **(Many-Argument Workhorses)** (Impact: 733.1)
    * *Intent:* % FT_READ_HEADSHAPE reads the fiducials and/or the measured headshape and/or meshes % that describe ...
  * `simnibs_labels` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION %%%%%...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 484 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 1503
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 322`, Structural Keywords (return/def/void/export) `structural_boundaries: 202`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 535`, Commented-Out Code `dead_code: 6`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 139`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.378
  * `Betweenness (structural):` 0.006095 | `Closeness (structural):` 0.063614
  * `Imports (Out-Degree: 39):` None
  * `Imported By (In-Degree: 60):` (Excluded from Brief to save tokens)

### `ft_electrodeplacement.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.104)
- **Top Global Matches:** file_cluster_4: 6.104, file_cluster_6: 10.517, file_cluster_15: 11.284
- **Magnitude:** 1983.92 | **LOC:** 2086 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); blast radius 0.252; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.1%), Guard Balance (formerly Safety Score) (83.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cb_keyboard` **(Many-Argument Workhorses)** (Impact: 196.9)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%...
  * `ft_electrodeplacement` **(Many-Argument Workhorses)** (Impact: 151.0)
    * *Intent:* % FT_ELECTRODEPLACEMENT allows manual placement of electrodes on a MRI scan, CT scan % or on a trian...
  * `cb_redraw_volume` **(Many-Argument Workhorses)** (Impact: 68.8)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%...
  * `cb_redraw_scatter` **(Many-Argument Workhorses)** (Impact: 29.5)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%...
  * `cb_getposition` **(Defensive Guards)** (Impact: 28.9)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 337 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Manual Memory Allocation (weighted view):* 10
* *State Mutation (weighted view):* 1273
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 231`, Structural Keywords (return/def/void/export) `structural_boundaries: 149`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 34`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 599`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Resource Cleanup (close/free/dispose) `cleanup: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.252
  * `Betweenness (structural):` 5.6e-05 | `Closeness (structural):` 0.001246
  * `Imports (Out-Degree: 17):` None
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `bin/synchronize-private.sh` (SHELL | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.437)
- **Top Global Matches:** file_cluster_2: 6.437, file_cluster_15: 7.19, file_cluster_17: 8.198
- **Magnitude:** 1982.46 | **LOC:** 4226 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 33.3%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.2%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (51.6%), Complexity Load (formerly Cognitive Load) (50.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sync` **(Compute Cores)** (Impact: 6.2)
    * *Intent:* #!/usr/bin/env bash ################################################################################...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 1927
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1919`
* *Architecture:* File & Network I/O `io: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.15
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `utilities/ft_selectdata.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 5.634)
- **Top Global Matches:** file_cluster_3: 5.634, file_cluster_8: 23.822, file_cluster_6: 36.859
- **Magnitude:** 1873.3 | **LOC:** 1399 | **CtrlFlow:** 40.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **142** in-repo importer(s); blast radius 7.625; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.2%), Complexity Load (formerly Cognitive Load) (84.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ft_selectdata` **(Many-Argument Workhorses)** (Impact: 247.4)
    * *Intent:* % FT_SELECTDATA makes a selection in the input data along specific data % dimensions, such as channe...
  * `makeselection` **(Many-Argument Workhorses)** (Impact: 136.8)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTIONS %%%%%%%%%...
  * `getselection_time` **(Many-Argument Workhorses)** (Impact: 88.3)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % possible specification...
  * `cellmatselect` **(Many-Argument Workhorses)** (Impact: 72.7)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION to make a ...
  * `getselection_freq` **(Many-Argument Workhorses)** (Impact: 55.7)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % possible specification...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 317 instances
* *Manual Memory Allocation (weighted view):* 26
* *State Mutation (weighted view):* 1001
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 319`, Structural Keywords (return/def/void/export) `structural_boundaries: 244`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 367`, Commented-Out Code `dead_code: 21`, FIXME / HACK Markers `fragile_debt: 12`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 80`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.625
  * `Betweenness (structural):` 0.000321 | `Closeness (structural):` 0.109871
  * `Imports (Out-Degree: 12):` None
  * `Imported By (In-Degree: 142):` (Excluded from Brief to save tokens)

### `ft_connectivityanalysis.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.199)
- **Top Global Matches:** file_cluster_3: 6.199, file_cluster_8: 20.443, file_cluster_6: 33.381
- **Magnitude:** 1835.22 | **LOC:** 1372 | **CtrlFlow:** 39.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **44** in-repo importer(s); blast radius 1.564; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.8%), Complexity Load (formerly Cognitive Load) (83.1%), Debt Markers (formerly Tech Debt) (82.2%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ft_connectivityanalysis` **(Many-Argument Workhorses)** (Impact: 706.7)
    * *Intent:* % FT_CONNECTIVITYANALYSIS computes various measures of connectivity between % MEG/EEG channels or be...
  * `catnan` **(Compute Cores)** (Impact: 7.9)
    * *Intent:* %------------------------------------------------------------------------------- %subfunction to con...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 352 instances
* *Manual Memory Allocation (weighted view):* 8
* *State Mutation (weighted view):* 1100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 304`, Structural Keywords (return/def/void/export) `structural_boundaries: 185`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 396`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 16`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 123`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.564
  * `Betweenness (structural):` 0.000607 | `Closeness (structural):` 0.013856
  * `Imports (Out-Degree: 29):` None
  * `Imported By (In-Degree: 44):` (Excluded from Brief to save tokens)

### `compat/obsolete/ft_selectdata_new.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.995)
- **Top Global Matches:** file_cluster_8: 5.995, file_cluster_6: 12.882, file_cluster_4: 21.527
- **Magnitude:** 1830.02 | **LOC:** 1360 | **CtrlFlow:** 37.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.17; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.5%), Complexity Load (formerly Cognitive Load) (82.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ft_selectdata_new` **(Many-Argument Workhorses)** (Impact: 314.4)
    * *Intent:* % FT_SELECTDATA_NEW is deprecated, please use FT_SELECTDATA instead. %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%...
  * `getselection_freq` **(Many-Argument Workhorses)** (Impact: 57.9)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % possible specification...
  * `makeselection` **(Many-Argument Workhorses)** (Impact: 55.6)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTIONS %%%%%%%%%%%%...
  * `getselection_time` **(Many-Argument Workhorses)** (Impact: 44.6)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % possible specification...
  * `cellmatselect` **(Many-Argument Workhorses)** (Impact: 44.0)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION to make a ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 328 instances
* *Manual Memory Allocation (weighted view):* 27
* *State Mutation (weighted view):* 1025
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 300`, Structural Keywords (return/def/void/export) `structural_boundaries: 230`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`
* *Risk/State:* State Mutation `state_mutation: 369`, Commented-Out Code `dead_code: 20`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 9`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 64`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.17
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.000415
  * `Imports (Out-Degree: 11):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ft_sourceanalysis.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 4.925)
- **Top Global Matches:** file_cluster_1: 4.925, file_cluster_3: 48.192, file_cluster_8: 70.052
- **Magnitude:** 1599.36 | **LOC:** 1344 | **CtrlFlow:** 33.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **57** in-repo importer(s); blast radius 1.5; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ft_sourceanalysis` **(Many-Argument Workhorses)** (Impact: 605.1)
    * *Intent:* % FT_SOURCEANALYSIS performs beamformer dipole analysis on EEG or MEG data % after preprocessing and...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 299 instances
* *State Mutation (weighted view):* 977
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 209`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 379`, Commented-Out Code `dead_code: 7`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.5
  * `Betweenness (structural):` 0.000559 | `Closeness (structural):` 0.017763
  * `Imports (Out-Degree: 25):` None
  * `Imported By (In-Degree: 57):` (Excluded from Brief to save tokens)

### `ft_sourcedescriptives.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.305)
- **Top Global Matches:** file_cluster_6: 8.305, file_cluster_4: 9.657, file_cluster_15: 16.232
- **Magnitude:** 1531.24 | **LOC:** 1172 | **CtrlFlow:** 40.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); blast radius 0.572; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.5%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ft_sourcedescriptives` **(Many-Argument Workhorses)** (Impact: 643.1)
    * *Intent:* % FT_SOURCEDESCRIPTIVES computes descriptive parameters of the source % analysis results. % % Use as...
  * `powmethod_lambda1` **(Compute Cores)** (Impact: 4.0)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % helper function to ...
  * `powmethod_trace` **(Parameter Forwarders)** (Impact: 4.0)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % helper function to ...
  * `powmethod_regular` **(Compute Cores)** (Impact: 4.0)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % helper function to ...
  * `csd2fa` **(State Mutators)** (Impact: 1.9)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % helper function to compute fa from a csd-matrix...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 258 instances
* *State Mutation (weighted view):* 847
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 287`, Structural Keywords (return/def/void/export) `structural_boundaries: 244`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 331`, Commented-Out Code `dead_code: 6`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 132`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.572
  * `Betweenness (structural):` 1.7e-05 | `Closeness (structural):` 0.004674
  * `Imports (Out-Degree: 11):` None
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `fileio/private/read_nervus_header.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.957)
- **Top Global Matches:** file_cluster_6: 6.957, file_cluster_8: 11.002, file_cluster_4: 14.286
- **Magnitude:** 1447.88 | **LOC:** 1000 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 0.228; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (64.3%)
- **Documentation Coverage:** 68.4211% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read_nervus_header_dynamicpackets` **(Many-Argument Workhorses)** (Impact: 118.8)
  * `read_nervus_header_staticpackets` **(Compute Cores)** (Impact: 77.6)
    * *Intent:* % Get StaticPackets structure and Channel IDS fseek(h, 172,'bof'); NrStaticPackets = fread(h,1, 'uin...
  * `compareTsInfoPackets` **(Compute Cores)** (Impact: 40.6)
  * `read_nervus_header_events` **(Many-Argument Workhorses)** (Impact: 30.5)
    * *Intent:* %% Get events - Andrei Barborica, Dec 2015 % Find sequence of events, that are stored in the section...
  * `read_nervus_header` **(Compute Cores)** (Impact: 29.2)
    * *Intent:* % read_nervus_header Returns header information from Nicolet file. % % FILENAME is the file name of ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 262 instances
* *Manual Memory Allocation (weighted view):* 19
* *State Mutation (weighted view):* 990
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 186`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`
* *Risk/State:* State Mutation `state_mutation: 466`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 92`, Public / Exported Surface `api: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.228
  * `Betweenness (structural):` 8.1e-05 | `Closeness (structural):` 0.074635
  * `Imports (Out-Degree: 3):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `realtime/src/acquisition/openbci/openbci2ft.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.515)
- **Top Global Matches:** file_cluster_8: 8.515, file_cluster_6: 17.832, file_cluster_3: 20.851
- **Magnitude:** 1442.24 | **LOC:** 1097 | **CtrlFlow:** 35.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.15; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.7%), Complexity Load (formerly Cognitive Load) (81.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Many-Argument Workhorses)** (Impact: 370.7)
  * `iniHandler` **(Many-Argument Workhorses)** (Impact: 309.3)
  * `interpret24bitAsInt32` **(Compute Cores)** (Impact: 4.9)
  * `interpret16bitAsInt32` **(Compute Cores)** (Impact: 4.8)
  * `serialWriteSlow` **(Parameter Forwarders)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 205 instances
* *State Mutation (weighted view):* 722
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 317`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 312`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 12`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 67`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.15
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` buffer.h, ini.h, math.h, platform.h, serial.h, signal.h, socketserver.h, stdio.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fileio/private/getdimord.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.712)
- **Top Global Matches:** file_cluster_8: 7.712, file_cluster_6: 9.794, file_cluster_4: 18.196
- **Magnitude:** 1415.54 | **LOC:** 837 | **CtrlFlow:** 48.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.6%), Guard Balance (formerly Safety Score) (87.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getdimord` **(Many-Argument Workhorses)** (Impact: 613.8)
    * *Intent:* % GETDIMORD determine the dimensions and order of a data field in a FieldTrip % structure. % % Use a...
  * `check_trailingdimsunitlength` **(Defensive Guards)** (Impact: 13.0)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION %%%%%%%%%%...
  * `warning_dimord_could_not_be_determined` **(Compute Cores)** (Impact: 10.2)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION %%%%%%%%%%...
  * `isequalwithoutnans` **(Compute Cores)** (Impact: 6.1)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION %%%%%%%%%%...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 246 instances
* *State Mutation (weighted view):* 756
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 246`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 264`, Commented-Out Code `dead_code: 3`
* *Architecture:* Public / Exported Surface `api: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.15
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `forward/private/getdimord.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.712)
- **Top Global Matches:** file_cluster_8: 7.712, file_cluster_6: 9.794, file_cluster_4: 18.196
- **Magnitude:** 1415.54 | **LOC:** 837 | **CtrlFlow:** 48.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.6%), Guard Balance (formerly Safety Score) (87.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getdimord` **(Many-Argument Workhorses)** (Impact: 613.8)
    * *Intent:* % GETDIMORD determine the dimensions and order of a data field in a FieldTrip % structure. % % Use a...
  * `check_trailingdimsunitlength` **(Defensive Guards)** (Impact: 13.0)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION %%%%%%%%%%...
  * `warning_dimord_could_not_be_determined` **(Compute Cores)** (Impact: 10.2)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION %%%%%%%%%%...
  * `isequalwithoutnans` **(Compute Cores)** (Impact: 6.1)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION %%%%%%%%%%...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 246 instances
* *State Mutation (weighted view):* 756
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 246`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 264`, Commented-Out Code `dead_code: 3`
* *Architecture:* Public / Exported Surface `api: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.15
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `private/getdimord.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.712)
- **Top Global Matches:** file_cluster_8: 7.712, file_cluster_6: 9.794, file_cluster_4: 18.196
- **Magnitude:** 1415.54 | **LOC:** 837 | **CtrlFlow:** 48.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.6%), Guard Balance (formerly Safety Score) (87.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getdimord` **(Many-Argument Workhorses)** (Impact: 613.8)
    * *Intent:* % GETDIMORD determine the dimensions and order of a data field in a FieldTrip % structure. % % Use a...
  * `check_trailingdimsunitlength` **(Defensive Guards)** (Impact: 13.0)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION %%%%%%%%%%...
  * `warning_dimord_could_not_be_determined` **(Compute Cores)** (Impact: 10.2)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION %%%%%%%%%%...
  * `isequalwithoutnans` **(Compute Cores)** (Impact: 6.1)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION %%%%%%%%%%...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 246 instances
* *State Mutation (weighted view):* 756
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 246`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 264`, Commented-Out Code `dead_code: 3`
* *Architecture:* Public / Exported Surface `api: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.15
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/private/getdimord.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.712)
- **Top Global Matches:** file_cluster_8: 7.712, file_cluster_6: 9.794, file_cluster_4: 18.196
- **Magnitude:** 1415.54 | **LOC:** 837 | **CtrlFlow:** 48.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (87.5%), Complexity Load (formerly Cognitive Load) (48.8%), Dead Code Surface (formerly Dead Code) (6.4%), Connectivity (formerly Api Exposure) (4.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getdimord` **(Many-Argument Workhorses)** (Impact: 613.8)
    * *Intent:* % GETDIMORD determine the dimensions and order of a data field in a FieldTrip % structure. % % Use a...
  * `check_trailingdimsunitlength` **(Defensive Guards)** (Impact: 13.0)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION %%%%%%%%%%...
  * `warning_dimord_could_not_be_determined` **(Compute Cores)** (Impact: 10.2)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION %%%%%%%%%%...
  * `isequalwithoutnans` **(Compute Cores)** (Impact: 6.1)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% % SUBFUNCTION %%%%%%%%%%...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 246 instances
* *State Mutation (weighted view):* 756
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 246`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 264`, Commented-Out Code `dead_code: 3`
* *Architecture:* Public / Exported Surface `api: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.15
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `test/test_warning_once.m` (MATLAB) | Magnitude: 2.85 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), State Mutation (state_mutation: 17), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 14)
- `forward/private/meg_ini.m` (MATLAB) | Magnitude: 125.08 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 47), snake_case Names (design_snake_case: 47), State Mutation (state_mutation: 35), Space Indentation (indent_spaces: 28)
- `test/test_bug1351.m` (MATLAB) | Magnitude: 1.42 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Print / Console Output (debug_prints: 8), State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `test/test_bug2415.m` (MATLAB) | Magnitude: 1.41 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 6), Branches & Conditionals (branch: 2)
- `inverse/private/SAM_costfun.m` (MATLAB) | Magnitude: 35.62 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: State Mutation (state_mutation: 12), Variable Declarations (core_var_decl: 11), PascalCase Names (design_pascal_case: 4), Branches & Conditionals (branch: 2)
- `test/private/test_nicolet_reading_onefile.m` (MATLAB) | Magnitude: 35.54 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Defensive Checks (assert/try/guards) (safety: 24), Print / Console Output (debug_prints: 17), Variable Declarations (core_var_decl: 12)
- `test/test_bug1856.m` (MATLAB) | Magnitude: 1.11 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Defensive Checks (assert/try/guards) (safety: 9), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6)
- `fileio/ft_create_buffer.m` (MATLAB) | Magnitude: 12.28 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Branches & Conditionals (branch: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Defensive Checks (assert/try/guards) (safety: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `realtime/src/acquisition/siemens/src/unixtime.c` (C) | Magnitude: 10.6 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), State Mutation (state_mutation: 5), Preprocessor Directives & Macros (macros: 4), Tab Indentation (indent_tabs: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `private/volumesmooth.m` (MATLAB) | Magnitude: 14.04 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: State Mutation (state_mutation: 2), Variable Declarations (core_var_decl: 2), snake_case Names (design_snake_case: 2), Branches & Conditionals (branch: 1)
- `utilities/private/volumesmooth.m` (MATLAB) | Magnitude: 14.04 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: State Mutation (state_mutation: 2), Variable Declarations (core_var_decl: 2), snake_case Names (design_snake_case: 2), Branches & Conditionals (branch: 1)
- `private/isfunction.m` (MATLAB) | Magnitude: 2.96 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 2), snake_case Names (design_snake_case: 2), Short Names (design_short_vars: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 1)
- `test/invalid/failed_corrupt_matfiles.m` (MATLAB) | Magnitude: 45.0 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 15), State Mutation (state_mutation: 13), Space Indentation (indent_spaces: 11)
- `test/test_ft_sourcedepth.m` (MATLAB) | Magnitude: 1.26 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Defensive Checks (assert/try/guards) (safety: 10), State Mutation (state_mutation: 10), Space Indentation (indent_spaces: 6), Variable Declarations (core_var_decl: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `realtime/online_eeg/private/midiOut.c` (C) | Magnitude: 300.86 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 205), Branches & Conditionals (branch: 65), State Mutation (state_mutation: 43), Variable Declarations (core_var_decl: 37)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `fileio/private/read_bti_ascii.m` (MATLAB) | Magnitude: 60.68 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), State Mutation (state_mutation: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 9)
- `fileio/private/write_off.m` (MATLAB) | Magnitude: 47.4 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 14), State Mutation (state_mutation: 11), Space Indentation (indent_spaces: 11)
- `src/mxDeserialize_cpp.cpp` (CPP) | Magnitude: 10.48 | Delta: **0.122** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 7), Calls & Signatures With Arguments (args: 4)
- `compat/matlablt2010b/@uint64/abs.c` (C) | Magnitude: 37.96 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), State Mutation (state_mutation: 8), Branches & Conditionals (branch: 4), Variable Declarations (core_var_decl: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `test/test_printstruct.m` (MATLAB) | Magnitude: 4.63 | Delta: **0.129** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Variable Declarations (core_var_decl: 21), snake_case Names (design_snake_case: 21), State Mutation (state_mutation: 19)
- `fileio/private/read_mayo_mef30.m` (MATLAB) | Magnitude: 90.14 | Delta: **0.131** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 27), snake_case Names (design_snake_case: 27), State Mutation (state_mutation: 25), Space Indentation (indent_spaces: 24)
- `private/sphsplint.m` (MATLAB) | Magnitude: 67.76 | Delta: **0.153** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 24), State Mutation (state_mutation: 20), snake_case Names (design_snake_case: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 12)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `qsub/qsubget.m` -> Churn: **100.0%** | Cog Load: 78.4202% | Debt: 13.5306%
- `ft_statistics_mvpa.m` -> Churn: **81.91%** | Cog Load: 82.6854% | Debt: 18.6976%
- `plotting/ft_plot_mesh.m` -> Churn: **66.67%** | Cog Load: 85.7144% | Debt: 9.4673%
- `ft_electrodeplacement.m` -> Churn: **60.3%** | Cog Load: 91.0743% | Debt: 13.7653%
- `private/equidistant_locate.m` -> Churn: **60.3%** | Cog Load: 66.6169% | Debt: 77.73%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `fileio/ft_filetype.m` -> **schoffelen** (100.0% isolated ownership) | Magnitude: 4706.26
- `ft_volumerealign.m` -> **Robert Oostenveld** (100.0% isolated ownership) | Magnitude: 2345.76
- `fileio/ft_read_headshape.m` -> **Robert Oostenveld** (100.0% isolated ownership) | Magnitude: 2264.16
- `ft_electrodeplacement.m` -> **Robert Oostenveld** (100.0% isolated ownership) | Magnitude: 1983.92
- `ft_artifact_zvalue.m` -> **Jan Mathijs Schoffelen** (100.0% isolated ownership) | Magnitude: 1224.58

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `fileio/ft_read_header.m` -> **Severity: 0.94** (Bridge: 0.0094 * Flux: 100.0%)
- `fileio/ft_read_headshape.m` -> **Severity: 0.609** (Bridge: 0.0061 * Flux: 100.0%)
- `ft_preprocessing.m` -> **Severity: 0.483** (Bridge: 0.0048 * Flux: 100.0%)
- `fileio/ft_read_data.m` -> **Severity: 0.441** (Bridge: 0.0044 * Flux: 100.0%)
- `ft_prepare_layout.m` -> **Severity: 0.341** (Bridge: 0.0034 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `compat/matlablt2010b/@uint64/any.m` -> **Severity: 18.194** (Embedded: 0.3005 * Error Risk: 60.5532%)
- `contrib/misc/ft_nonlinearassociation.m` -> **Severity: 15.908** (Embedded: 0.1841 * Error Risk: 86.4075%)
- `compat/matlablt2010b/@uint64/all.m` -> **Severity: 14.956** (Embedded: 0.247 * Error Risk: 60.5532%)
- `compat/matlablt2010b/@uint64/max.m` -> **Severity: 14.584** (Embedded: 0.2523 * Error Risk: 57.7931%)
- `fileio/ft_filetype.m` -> **Severity: 14.134** (Embedded: 0.1439 * Error Risk: 98.206%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `compat/matlablt2010b/@uint64/any.m` -> **Severity: 6985.0** (Blast Radius: 69.85 * Doc Risk: 100.0%)
- `compat/matlablt2010b/@uint64/all.m` -> **Severity: 2894.9** (Blast Radius: 28.949 * Doc Risk: 100.0%)
- `compat/matlablt2010b/@uint64/max.m` -> **Severity: 2644.7** (Blast Radius: 26.447 * Doc Risk: 100.0%)
- `compat/matlablt2010b/@uint64/abs.m` -> **Severity: 2177.4** (Blast Radius: 21.774 * Doc Risk: 100.0%)
- `utilities/dccnpath.m` -> **Severity: 2059.0** (Blast Radius: 20.59 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 3558 literal sites + 8 sites through wrappers = 3566
- **`panics_and_aborts`:** 1053 literal sites + 5 sites through wrappers = 1058

- `diep` (function, debug_prints, primitive): 5 call sites in 1 files -- `realtime/src/acquisition/jaga/jaga2ft.c`
- `diep` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `realtime/src/acquisition/jaga/jaga2ft.c`
- `issue_warning` (function, debug_prints, primitive): 1 call sites in 1 files -- `test/invalid/failed_bug2225.m`
- `myCleanupFun` (function, debug_prints, primitive): 1 call sites in 1 files -- `realtime/example/ft_realtime_sensysproxy.m`
- `refinepatch` (function, debug_prints, primitive): 1 call sites in 1 files -- `private/prepare_mesh_headshape.m`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 60965 call pairs -- scoped 3.2%, unique 14.6%, ambiguous 9.7%, external 72.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| matlab | 57819 | 2.5% | 15.3% | 10.1% | 72.1% |
| cpp | 1728 | 20.4% | 0.1% | 2.3% | 77.2% |
| c | 1347 | 9.7% | 0.7% | 0.7% | 88.8% |
| python | 30 | 3.3% | 0.0% | 0.0% | 96.7% |
| makefile | 20 | 0.0% | 0.0% | 0.0% | 100.0% |
| shell | 18 | 16.7% | 0.0% | 0.0% | 83.3% |
| html | 3 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 3029 source files by call graph, 44 headers by include count, 137 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `utilities/dccnpath.m` | 537 | 534 | 535 |
| `compat/matlablt2010b/@uint64/any.m` | 472 | 517 | 1415 |
| `compat/matlablt2010b/@uint64/all.m` | 387 | 436 | 1084 |
| `compat/matlablt2010b/@uint64/max.m` | 354 | 414 | 996 |
| `compat/matlablt2010b/@uint64/abs.m` | 315 | 360 | 800 |

| Header | Files that include it |
|---|---|
| `realtime/src/acquisition/siemens/include/platform.h` | 12 |
| `realtime/src/acquisition/gtec/XMLDefinitions.hpp` | 7 |
| `realtime/src/acquisition/gtec/XMLSTLConversions.hpp` | 7 |
| `realtime/src/acquisition/siemens/include/nifti1.h` | 7 |
| `realtime/src/acquisition/siemens/include/siemensap.h` | 7 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| FL | 5 | 18 | 0 |
| Fl | 2 | 15 | 0 |
| SADIO.H | 1 | 1 | 0 |
| dircache | 1 | 1 | 0 |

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
