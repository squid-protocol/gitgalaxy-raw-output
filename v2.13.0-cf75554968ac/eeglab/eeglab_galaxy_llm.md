# ARCHITECTURAL_BRIEF: eeglab
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/sccn/eeglab` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 688 analyzed artifact(s), 85452 LOC.
- **Load-bearing artifact:** `functions/@eegobj/isfield.m` -- 179 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Heaviest artifact:** `functions/supportfiles/channel_location_files/neuroscan/cap128.asc` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 825 |
| Analyzed Artifacts (Scanned) | 688 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 137 |
| Total LOC | 85452 |
| Volatility Index | 0.003 |
| % Scanned of codebase = | 83.4% |
| Dominant Lang | MATLAB |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3908 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1924 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 2.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.0003 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 55 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| MATLAB | 653 | 85269 | 94.9% |
| PLAINTEXT | 12 | 1 | 1.7% |
| XML | 7 | 0 | 1.0% |
| MARKDOWN | 6 | 0 | 0.9% |
| JSON | 3 | 39 | 0.4% |
| CSV | 3 | 45 | 0.4% |
| BATCH | 2 | 5 | 0.3% |
| SCALA | 1 | 78 | 0.1% |
| SHELL | 1 | 15 | 0.1% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 687 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Many-Argument Workhorses Files 49%, Large Core Modules (2) 20%, Data / Markup / Trivial 14%, Compute Cores Files 12%, Declarative / Non-Code 2%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 670 | 97.4% |
| Unknown | 1 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 17 | 2.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 137*

**Composition by Extension & Reason:**
- `.sfp`: 45x Excluded (Unsupported Extension: '.sfp')
- `.ced`: 12x Excluded (Unsupported Extension: '.ced')
- `.locs`: 12x Excluded (Unsupported Extension: '.locs')
- `no_extension`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Unsupported Format (.undeterminable), 1x Excluded (Binary Format Detected)
- `.elp`: 7x Excluded (Unsupported Extension: '.elp')
- `.dat`: 4x Excluded (Unsupported Extension: '.dat'), 3x Excluded (Unsupported Extension: '.DAT')
- `.m`: 1x Excluded (Machine-Generated Source Code Signature: 17 LOC), 1x Excluded (Machine-Generated Source Code Signature: 31 LOC), 1x Excluded (Saturation: Line 83 exceeds 500 chars)
- `.xyz`: 3x Excluded (Unsupported Extension: '.xyz')
- `.loc`: 3x Excluded (Unsupported Extension: '.loc')
- `.map`: 3x Excluded (Binary Format Detected)
- `.mat`: 3x Excluded (Unsupported Extension: '.mat')
- `.fdt`: 3x Excluded (Unsupported Extension: '.fdt')
- `.set`: 3x Excluded (Unsupported Extension: '.set')
- `.txt`: 1x Excluded (Machine-Generated Source Code Signature: 17 LOC), 1x Excluded (Machine-Generated Source Code Signature: 25 LOC)
- `.col`: 2x Excluded (Unsupported Extension: '.col')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 98.0 | 60.5 | 71.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 95.8 | 64.7 | 72.2 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.3 | 26.5 | 27.2 | 37.8 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 30.7 | 2.6 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 9.0 | 3.3 | 3.2 | 3.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 81.9 | 0.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 87.4 | 100.0 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 92.1 | 2.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.6 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 0.4 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 91.9 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1404 | 311 | 4 | `functions/studyfunc/std_serialize.m` |
| cleanup | 308 | 137 | 1 | `functions/studyfunc/std_limoresults.m` |
| guards | 7001 | 473 | 27 | `functions/adminfunc/eeg_checkset.m` |
| danger | 1614 | 353 | 6 | `functions/sigprocfunc/runica.m` |
| concurrency | 16 | 11 | 0 | `functions/miscfunc/runicalowmem.m` |
| connectivity | 1072 | 627 | 3 | `functions/studyfunc/std_serialize.m` |
| io | 388 | 106 | 1 | `functions/studyfunc/std_limoresults.m` |
| crypto | 0 | 0 | 0 | - |
| ipc | 7 | 5 | 0 | `functions/studyfunc/std_precomp.m` |
| time | 42 | 13 | 0 | `functions/miscfunc/icademo.m` |
| serialization | 149 | 43 | 0 | `functions/studyfunc/std_limoresults.m` |
| regex | 15 | 6 | 0 | `functions/popfunc/pop_topochansel.m` |
| events | 0 | 0 | 0 | - |
| tests | 0 | 0 | 0 | - |
| docs | 51 | 21 | 0 | `functions/studyfunc/std_lm_getvars.m` |
| debt | 2977 | 369 | 10 | `functions/miscfunc/runicatest.m` |
| mutation | 54008 | 629 | 185 | `eeglab.m` |
| dead_code | 944 | 617 | 3 | `functions/studyfunc/std_createclust.m` |
| credential | 2 | 2 | 0 | `functions/adminfunc/eeg_checkset.m` |
| threat | 3 | 1 | 0 | `functions/sigprocfunc/headplot.m` |
| ml_ai | 961 | 159 | 4 | `functions/timefreqfunc/newcrossf.m` |
| ui | 730 | 144 | 2 | `functions/sigprocfunc/eegplot.m` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.3333**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `functions/studyfunc/std_limoresults.m` (Hits: 37)
- `functions/sigprocfunc/readegihdr.m` (Hits: 21)
- `functions/timefreqfunc/crossf.m` (Hits: 21)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **isfield.m** (`functions/@eegobj/isfield.m`) — 179 inbound connections
2. **mmo.m** (`functions/@mmo/mmo.m`) — 162 inbound connections
3. **finputcheck.m** (`functions/guifunc/finputcheck.m`) — 106 inbound connections
4. **vararg2str.m** (`functions/adminfunc/vararg2str.m`) — 85 inbound connections
5. **inputgui.m** (`functions/guifunc/inputgui.m`) — 84 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
No file in this repository declares an import that GitGalaxy resolved, so there is no coupling ranking to report. See the note above -- the same caveat applies.


## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `runica` **(Many-Argument Workhorses)** (@ `functions/sigprocfunc/runica_ml.m`) -> Impact: **1445.5** | LOC: 976
  * *Intent:* % 02-27-98 use PINV instead of INV to rank order comps if ncomps < chans -sm % 04-28-98 added 'posact' and 'pca' flags -sm % 07-16-98 reduced length o...
- `runica` **(Many-Argument Workhorses)** (@ `functions/sigprocfunc/runica_ml2.m`) -> Impact: **1434.5** | LOC: 976
  * *Intent:* % 02-27-98 use PINV instead of INV to rank order comps if ncomps < chans -sm % 04-28-98 added 'posact' and 'pca' flags -sm % 07-16-98 reduced length o...
- `runica` **(Many-Argument Workhorses)** (@ `functions/sigprocfunc/runica_mlb.m`) -> Impact: **1390.0** | LOC: 961
  * *Intent:* % 02-27-98 use PINV instead of INV to rank order comps if ncomps < chans -sm % 04-28-98 added 'posact' and 'pca' flags -sm % 07-16-98 reduced length o...
- `runica` **(Many-Argument Workhorses)** (@ `functions/miscfunc/runicatest.m`) -> Impact: **1377.4** | LOC: 929
  * *Intent:* % 02-27-98 use PINV instead of INV to rank order comps if ncomps < chans -sm % 04-28-98 added 'posact' and 'pca' flags -sm % 07-16-98 reduced length o...
- `toporeplot` **(Many-Argument Workhorses)** (@ `functions/studyfunc/toporeplot.m`) -> Impact: **1002.6** | LOC: 727
  * *Intent:* % and/or other materials provided with the distribution. % % THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" % AND ANY EXP...
- `topoplot` **(Many-Argument Workhorses)** (@ `functions/sigprocfunc/topoplot.m`) -> Impact: **915.0** | LOC: 1539
  * *Intent:* % 2-26-98 Revised by Colin % -changed image back to surface command % -added fill and blank styles % -removed extra background colormap entry (now use...
- `eeg_checkset` **(Many-Argument Workhorses)** (@ `functions/adminfunc/eeg_checkset.m`) -> Impact: **793.2** | LOC: 1245
  * *Intent:* % THE POSSIBILITY OF SUCH DAMAGE. % 01-25-02 reformated help & license -ad % 01-26-02 chandeg events and trial condition format -ad % 01-27-02 debug w...
- `timef` **(Many-Argument Workhorses)** (@ `functions/timefreqfunc/timef.m`) -> Impact: **779.0** | LOC: 922
  * *Intent:* % 02-28-00 added NOTE on formula derivation below -sm % 03-16-00 added AXCOPY feature -sm & tpj % 04-16-00 added multiple marktimes loop -sm % 04-20-0...
- `newcrossf` **(Many-Argument Workhorses)** (@ `functions/timefreqfunc/newcrossf.m`) -> Impact: **695.7** | LOC: 676
  * *Intent:* % There are 3 "objects" Tf, Coher and Boot which are handled % - by specific functions under Matlab % (Tf) function Tf = tfinit(...) - create object T...
- `runica` **(Many-Argument Workhorses)** (@ `functions/sigprocfunc/runica.m`) -> Impact: **670.6** | LOC: 1426
  * *Intent:* % 02-27-98 use PINV instead of INV to rank order comps if ncomps < chans -sm % 04-28-98 added 'posact' and 'pca' flags -sm % 07-16-98 reduced length o...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `functions/sigprocfunc` | 115 | 32925.38 | 64.59% | 28.44% |
| `functions/popfunc` | 131 | 31613.86 | 70.63% | 24.42% |
| `functions/studyfunc` | 133 | 31395.1 | 65.84% | 24.67% |
| `functions/miscfunc` | 110 | 19783.2 | 62.49% | 30.63% |
| `functions/timefreqfunc` | 24 | 8117.14 | 65.54% | 26.25% |
| `functions/adminfunc` | 66 | 6631.18 | 45.83% | 22.3% |
| `functions/supportfiles/channel_location_files/neuroscan` | 2 | 5001.0 | 0.0% | 0.0% |
| `functions/statistics` | 16 | 2506.4 | 73.29% | 32.25% |
| `__monolith__` | 5 | 1788.34 | 18.53% | 1.69% |
| `functions/guifunc` | 10 | 1646.46 | 55.67% | 21.46% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `functions/sigprocfunc/textsc.m` -> **99.3307%** Exposure
- `functions/studyfunc/std_savedat.m` -> **99.3307%** Exposure
- `functions/@mmo/mmo.m` -> **99.2373%** Exposure
- `functions/sigprocfunc/movav.m` -> **97.2598%** Exposure
- `functions/statistics/anova1_cell.m` -> **96.9302%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `eeglab.m` -> **100.0%** Exposure
- `functions/@eegobj/subsasgn.m` -> **100.0%** Exposure
- `functions/@memmapdata/size.m` -> **100.0%** Exposure
- `functions/@memmapdata/subsref.m` -> **100.0%** Exposure
- `functions/@memmapdata/sum.m` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `functions/@mmo/mmo.m` -> **7** Orphaned Functions | **0** Duplicates
- `functions/timefreqfunc/newcrossf.m` -> **6** Orphaned Functions | **0** Duplicates
- `functions/studyfunc/pop_addindepvar.m` -> **4** Orphaned Functions | **0** Duplicates
- `functions/studyfunc/pop_studydesign.m` -> **4** Orphaned Functions | **0** Duplicates
- `functions/adminfunc/pop_editoptions.m` -> **3** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `7` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `0` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `functions/supportfiles/channel_location_files/neuroscan/cap128.asc` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.677
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `functions/sigprocfunc/runica_ml.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.673)
- **Top Global Matches:** file_cluster_1: 5.673, file_cluster_3: 48.272, file_cluster_8: 70.107
- **Magnitude:** 2128.8 | **LOC:** 1113 | **CtrlFlow:** 31.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runica` **(Many-Argument Workhorses)** (Impact: 1445.5)
    * *Intent:* % 02-27-98 use PINV instead of INV to rank order comps if ncomps < chans -sm % 04-28-98 added 'posac...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 204 instances
* *Manual Memory Allocation (weighted view):* 19
* *State Mutation (weighted view):* 666
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 219`, Structural Keywords (return/def/void/export) `structural_boundaries: 197`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 258`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.677
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `functions/sigprocfunc/runica_ml2.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.668)
- **Top Global Matches:** file_cluster_1: 5.668, file_cluster_3: 48.272, file_cluster_8: 70.106
- **Magnitude:** 2123.84 | **LOC:** 1113 | **CtrlFlow:** 30.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runica` **(Many-Argument Workhorses)** (Impact: 1434.5)
    * *Intent:* % 02-27-98 use PINV instead of INV to rank order comps if ncomps < chans -sm % 04-28-98 added 'posac...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 206 instances
* *Manual Memory Allocation (weighted view):* 19
* *State Mutation (weighted view):* 672
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 219`, Structural Keywords (return/def/void/export) `structural_boundaries: 197`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 260`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.677
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `functions/sigprocfunc/topoplot.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.119)
- **Top Global Matches:** file_cluster_8: 7.119, file_cluster_6: 17.479, file_cluster_3: 20.11
- **Magnitude:** 2084.5 | **LOC:** 1804 | **CtrlFlow:** 34.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); blast radius 3.317; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.8%), Complexity Load (formerly Cognitive Load) (80.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `topoplot` **(Many-Argument Workhorses)** (Impact: 915.0)
    * *Intent:* % 2-26-98 Revised by Colin % -changed image back to surface command % -added fill and blank styles %...
  * `gdatav4` **(Many-Argument Workhorses)** (Impact: 9.2)
    * *Intent:* % % X(2:size(X,1)-1,2:size(X,2)-1) = NaN; % X(isnan(X(:))) = []; % X(1:2:end) = []; % X(1:2:end) = [...
  * `disk` **(Many-Argument Workhorses)** (Impact: 9.0)
    * *Intent:* % %%%%%%%%%%%%% Draw circle %%%%%%%%%%%%%%%%%%%%%%%% %
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 332 instances
* *State Mutation (weighted view):* 1124
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 367`, Structural Keywords (return/def/void/export) `structural_boundaries: 243`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 460`, Commented-Out Code `dead_code: 8`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 77`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.317
  * `Betweenness (structural):` 0.003639 | `Closeness (structural):` 0.050678
  * `Imports (Out-Degree: 8):` None
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `functions/sigprocfunc/runica_mlb.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.619)
- **Top Global Matches:** file_cluster_1: 5.619, file_cluster_3: 48.265, file_cluster_8: 70.102
- **Magnitude:** 2061.96 | **LOC:** 1098 | **CtrlFlow:** 30.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runica` **(Many-Argument Workhorses)** (Impact: 1390.0)
    * *Intent:* % 02-27-98 use PINV instead of INV to rank order comps if ncomps < chans -sm % 04-28-98 added 'posac...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 200 instances
* *Manual Memory Allocation (weighted view):* 15
* *State Mutation (weighted view):* 655
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 211`, Structural Keywords (return/def/void/export) `structural_boundaries: 191`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 255`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.677
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `functions/miscfunc/runicatest.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.595)
- **Top Global Matches:** file_cluster_1: 5.595, file_cluster_3: 48.262, file_cluster_8: 70.1
- **Magnitude:** 1994.96 | **LOC:** 1062 | **CtrlFlow:** 31.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runica` **(Many-Argument Workhorses)** (Impact: 1377.4)
    * *Intent:* % 02-27-98 use PINV instead of INV to rank order comps if ncomps < chans -sm % 04-28-98 added 'posac...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 182 instances
* *Manual Memory Allocation (weighted view):* 16
* *State Mutation (weighted view):* 601
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 209`, Structural Keywords (return/def/void/export) `structural_boundaries: 190`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 237`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.677
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `functions/sigprocfunc/eegplot.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 15.229)
- **Top Global Matches:** file_cluster_3: 15.229, file_cluster_1: 33.616, file_cluster_8: 36.663
- **Magnitude:** 1792.02 | **LOC:** 2222 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); blast radius 2.796; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.6%), Complexity Load (formerly Cognitive Load) (70.2%), Debt Markers (formerly Tech Debt) (8.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eegplot` **(Many-Argument Workhorses)** (Impact: 640.9)
    * *Intent:* % 1 - winlength % 2 - srate % 3 - children % 'backeeg' axis % 1 - trialtag % 2 - g.winrej % 3 - nest...
  * `defmotion` **(Compute Cores)** (Impact: 26.6)
    * *Intent:* % Function to show the value and electrode at mouse position
  * `myhistc` **(Compute Cores)** (Impact: 4.2)
    * *Intent:* % function not supported under Mac % --------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 317 instances
* *State Mutation (weighted view):* 1086
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 304`, Structural Keywords (return/def/void/export) `structural_boundaries: 333`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 452`, Commented-Out Code `dead_code: 4`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 164`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.796
  * `Betweenness (structural):` 0.001246 | `Closeness (structural):` 0.02329
  * `Imports (Out-Degree: 14):` None
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `functions/sigprocfunc/runica.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.793)
- **Top Global Matches:** file_cluster_3: 6.793, file_cluster_8: 20.635, file_cluster_6: 33.51
- **Magnitude:** 1774.74 | **LOC:** 1582 | **CtrlFlow:** 30.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.7%), Complexity Load (formerly Cognitive Load) (73.7%), Debt Markers (formerly Tech Debt) (10.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runica` **(Many-Argument Workhorses)** (Impact: 670.6)
    * *Intent:* % 02-27-98 use PINV instead of INV to rank order comps if ncomps < chans -sm % 04-28-98 added 'posac...
  * `icaprintf` **(Defensive Guards)** (Impact: 6.3)
    * *Intent:* % printing functions % ------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 318 instances
* *State Mutation (weighted view):* 1073
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 297`, Structural Keywords (return/def/void/export) `structural_boundaries: 225`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 437`, Commented-Out Code `dead_code: 5`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.677
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `eeglab.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.609)
- **Top Global Matches:** file_cluster_8: 6.609, file_cluster_6: 14.951, file_cluster_3: 22.703
- **Magnitude:** 1763.58 | **LOC:** 2293 | **CtrlFlow:** 23.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.821; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.7%), Guard Balance (formerly Safety Score) (73.6%), Debt Markers (formerly Tech Debt) (8.4%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eeglab` **(Many-Argument Workhorses)** (Impact: 319.4)
    * *Intent:* % and/or other materials provided with the distribution. % % THIS SOFTWARE IS PROVIDED BY THE COPYRI...
  * `updatemenu` **(I/O & Config Routines)** (Impact: 200.4)
    * *Intent:* % Update EEGLAB GUI (list of datasets) % -----------------
  * `eeg_mainfig` **(Compute Cores)** (Impact: 35.0)
    * *Intent:* % REMOVED MENUS %eegmenu( false, tools_m, 'Label', 'Automatic comp. reject', 'enable', 'off', 'CallB...
  * `parsepluginname` **(Defensive Guards)** (Impact: 29.4)
    * *Intent:* % parse plugin function name % --------------------------
  * `myaddpath` **(Defensive Guards)** (Impact: 13.1)
    * *Intent:* % find a function path and add path if not present % -----------------------------------------------...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 286 instances
* *State Mutation (weighted view):* 1083
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 330`, Structural Keywords (return/def/void/export) `structural_boundaries: 310`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 511`, Commented-Out Code `dead_code: 4`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 136`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.821
  * `Betweenness (structural):` 0.000144 | `Closeness (structural):` 0.001456
  * `Imports (Out-Degree: 22):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `functions/sigprocfunc/eegplotlegacy.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 15.225)
- **Top Global Matches:** file_cluster_3: 15.225, file_cluster_1: 33.614, file_cluster_8: 36.661
- **Magnitude:** 1759.54 | **LOC:** 2187 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.847; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.7%), Complexity Load (formerly Cognitive Load) (69.6%), Debt Markers (formerly Tech Debt) (8.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eegplotlegacy` **(Many-Argument Workhorses)** (Impact: 627.2)
    * *Intent:* % 1 - winlength % 2 - srate % 3 - children % 'backeeg' axis % 1 - trialtag % 2 - g.winrej % 3 - nest...
  * `defmotion` **(Compute Cores)** (Impact: 25.1)
    * *Intent:* % Function to show the value and electrode at mouse position
  * `myhistc` **(Compute Cores)** (Impact: 4.2)
    * *Intent:* % function not supported under Mac % --------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 310 instances
* *State Mutation (weighted view):* 1069
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 297`, Structural Keywords (return/def/void/export) `structural_boundaries: 320`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 449`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 157`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.847
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.012748
  * `Imports (Out-Degree: 12):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `functions/timefreqfunc/newcrossf.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.315)
- **Top Global Matches:** file_cluster_8: 6.315, file_cluster_6: 14.324, file_cluster_4: 22.927
- **Magnitude:** 1711.84 | **LOC:** 1468 | **CtrlFlow:** 37.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `newcrossf` **(Many-Argument Workhorses)** (Impact: 695.7)
    * *Intent:* % There are 3 "objects" Tf, Coher and Boot which are handled % - by specific functions under Matlab ...
  * `plotall` **(Many-Argument Workhorses)** (Impact: 201.7)
    * *Intent:* % ------------------ % plotting functions % ------------------
  * `plotallcurves` **(Many-Argument Workhorses)** (Impact: 68.4)
    * *Intent:* % --------------- % Plotting curves % --------------- % compute angles % -------------- Rangle = ang...
  * `ampcorr` **(Many-Argument Workhorses)** (Impact: 24.6)
    * *Intent:* % *********************************************************************** % ------------------------...
  * `coher2conddiff` **(Many-Argument Workhorses)** (Impact: 14.0)
    * *Intent:* % function for 2 conditions coherence calculation % -----------------------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 208 instances
* *State Mutation (weighted view):* 640
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 310`, Structural Keywords (return/def/void/export) `structural_boundaries: 233`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 224`, Commented-Out Code `dead_code: 5`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 128`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.677
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 17):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `functions/timefreqfunc/crossf.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.526)
- **Top Global Matches:** file_cluster_6: 7.526, file_cluster_8: 10.704, file_cluster_4: 15.003
- **Magnitude:** 1700.36 | **LOC:** 1458 | **CtrlFlow:** 32.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `crossf` **(Many-Argument Workhorses)** (Impact: 548.8)
    * *Intent:* % Note: 3 "objects" (Tf, Coher and Boot) are handled by specific functions under Matlab % (Tf) funct...
  * `plotall` **(Many-Argument Workhorses)** (Impact: 133.7)
    * *Intent:* % % CROSSF plotting functions % --------------------------------------------------------------------...
  * `bootcomppost` **(Many-Argument Workhorses)** (Impact: 65.1)
    * *Intent:* % handle other trial bootstrap types % ----------------------------------
  * `tfinit` **(Many-Argument Workhorses)** (Impact: 32.0)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% TIME FREQUENCY %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%% %%%%%%%%%%%%%%%%%%%%...
  * `tfcomp` **(Many-Argument Workhorses)** (Impact: 28.1)
    * *Intent:* % function for time freq decomposition % ------------------------------------ % tf is an structure c...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 232 instances
* *Manual Memory Allocation (weighted view):* 22
* *State Mutation (weighted view):* 763
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 272`, Structural Keywords (return/def/void/export) `structural_boundaries: 197`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 299`, Commented-Out Code `dead_code: 12`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 21`, Public / Exported Surface `api: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 96`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.677
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `functions/miscfunc/runicalowmem.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.424)
- **Top Global Matches:** file_cluster_8: 7.424, file_cluster_6: 17.566, file_cluster_3: 20.26
- **Magnitude:** 1663.5 | **LOC:** 1504 | **CtrlFlow:** 28.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runica` **(Many-Argument Workhorses)** (Impact: 607.2)
    * *Intent:* % 02-27-98 use PINV instead of INV to rank order comps if ncomps < chans -sm % 04-28-98 added 'posac...
  * `icaprintf` **(Defensive Guards)** (Impact: 6.6)
    * *Intent:* % printing functions % ------------------
  * `mycov` **(Defensive Guards)** (Impact: 4.9)
    * *Intent:* % this function compute covariance % without using much memory (no need to transpose a) % ----------...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 304 instances
* *Manual Memory Allocation (weighted view):* 32
* *State Mutation (weighted view):* 1020
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 269`, Structural Keywords (return/def/void/export) `structural_boundaries: 246`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 412`, Commented-Out Code `dead_code: 5`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.677
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `functions/adminfunc/eeg_checkset.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.21)
- **Top Global Matches:** file_cluster_8: 7.21, file_cluster_6: 17.711, file_cluster_3: 19.883
- **Magnitude:** 1555.52 | **LOC:** 1444 | **CtrlFlow:** 42.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **57** in-repo importer(s); blast radius 7.68; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.0%), Guard Balance (formerly Safety Score) (62.3%), Debt Markers (formerly Tech Debt) (8.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eeg_checkset` **(Many-Argument Workhorses)** (Impact: 793.2)
    * *Intent:* % THE POSSIBILITY OF SUCH DAMAGE. % 01-25-02 reformated help & license -ad % 01-26-02 chandeg events...
  * `mycellfun` **(Defensive Guards)** (Impact: 18.8)
  * `popask` **(Compute Cores)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 225 instances
* *State Mutation (weighted view):* 714
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 371`, Structural Keywords (return/def/void/export) `structural_boundaries: 345`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 264`, Commented-Out Code `dead_code: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 226`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.68
  * `Betweenness (structural):` 0.008627 | `Closeness (structural):` 0.099123
  * `Imports (Out-Degree: 20):` None
  * `Imported By (In-Degree: 57):` (Excluded from Brief to save tokens)

### `functions/studyfunc/toporeplot.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.024)
- **Top Global Matches:** file_cluster_1: 5.024, file_cluster_3: 48.197, file_cluster_8: 70.054
- **Magnitude:** 1514.92 | **LOC:** 849 | **CtrlFlow:** 36.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.808; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.0%), Complexity Load (formerly Cognitive Load) (81.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `toporeplot` **(Many-Argument Workhorses)** (Impact: 1002.6)
    * *Intent:* % and/or other materials provided with the distribution. % % THIS SOFTWARE IS PROVIDED BY THE COPYRI...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 151 instances
* *State Mutation (weighted view):* 500
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 160`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 198`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.808
  * `Betweenness (structural):` 0.000287 | `Closeness (structural):` 0.002799
  * `Imports (Out-Degree: 4):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `functions/timefreqfunc/timef.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.427)
- **Top Global Matches:** file_cluster_8: 7.427, file_cluster_6: 17.488, file_cluster_3: 20.329
- **Magnitude:** 1358.98 | **LOC:** 1130 | **CtrlFlow:** 35.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.989; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `timef` **(Many-Argument Workhorses)** (Impact: 779.0)
    * *Intent:* % 02-28-00 added NOTE on formula derivation below -sm % 03-16-00 added AXCOPY feature -sm & tpj % 04...
  * `hanning` **(Compute Cores)** (Impact: 4.7)
    * *Intent:* % symmetric Hanning tapering function % -----------------------------------
  * `myprintf` **(Parameter Forwarders)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 172 instances
* *State Mutation (weighted view):* 553
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 250`, Structural Keywords (return/def/void/export) `structural_boundaries: 177`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 209`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 102`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.989
  * `Betweenness (structural):` 0.000169 | `Closeness (structural):` 0.003684
  * `Imports (Out-Degree: 9):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `functions/popfunc/pop_chanedit.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.89)
- **Top Global Matches:** file_cluster_6: 5.89, file_cluster_4: 10.547, file_cluster_8: 15.006
- **Magnitude:** 1321.82 | **LOC:** 1170 | **CtrlFlow:** 30.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.713; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pop_chanedit` **(Many-Argument Workhorses)** (Impact: 531.2)
    * *Intent:* % AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE % IMPLIED WARRANTIES OF ...
  * `add_locfiles` **(Many-Argument Workhorses)** (Impact: 27.9)
    * *Intent:* % adding channel location file % ----------------------------
  * `reformat` **(Defensive Guards)** (Impact: 7.5)
    * *Intent:* % format the output field % -----------------------
  * `popask` **(Compute Cores)** (Impact: 6.2)
    * *Intent:* % ask for confirmation % --------------------
  * `update_datafield` **(Defensive Guards)** (Impact: 6.2)
    * *Intent:* % for multiple dataset processing % -------------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 214 instances
* *State Mutation (weighted view):* 715
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 237`, Structural Keywords (return/def/void/export) `structural_boundaries: 211`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 287`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 116`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.713
  * `Betweenness (structural):` 5.2e-05 | `Closeness (structural):` 0.001456
  * `Imports (Out-Degree: 24):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `functions/sigprocfunc/envtopo.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.724)
- **Top Global Matches:** file_cluster_3: 6.724, file_cluster_8: 21.055, file_cluster_6: 33.956
- **Magnitude:** 1217.52 | **LOC:** 1284 | **CtrlFlow:** 30.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 0.898; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.0%), Complexity Load (formerly Cognitive Load) (77.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `envtopo` **(Many-Argument Workhorses)** (Impact: 556.0)
    * *Intent:* % 01-21-00 added 'bold' option for colorfile arg -sm % 02-28-00 added fill_comp_env arg -sm % 03-16-...
  * `envelope` **(Compute Cores)** (Impact: 11.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 201 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 631
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 229`, Structural Keywords (return/def/void/export) `structural_boundaries: 172`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 229`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.898
  * `Betweenness (structural):` 0.000113 | `Closeness (structural):` 0.002911
  * `Imports (Out-Degree: 8):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `functions/sigprocfunc/spectopo.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.461)
- **Top Global Matches:** file_cluster_8: 11.461, file_cluster_3: 14.019, file_cluster_6: 23.648
- **Magnitude:** 1083.8 | **LOC:** 994 | **CtrlFlow:** 32.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 0.79; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `spectopo` **(Many-Argument Workhorses)** (Impact: 444.0)
    * *Intent:* % CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) % ARISING IN ANY WAY OUT O...
  * `spectcomp` **(Many-Argument Workhorses)** (Impact: 100.6)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%%%%%%%% % function computing spectrum %%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  * `plotcolbar` **(Defensive Guards)** (Impact: 3.7)
    * *Intent:* %%%%%%%%%%%%%%%% % Plot color bar %%%%%%%%%%%%%%%%
  * `myfprintf` **(Parameter Forwarders)** (Impact: 3.7)
  * `closestplot` **(Parameter Forwarders)** (Impact: 2.5)
    * *Intent:* %%%%%%%%%%%%%%%%%%%%%%% % function closest plot %%%%%%%%%%%%%%%%%%%%%%%
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 165 instances
* *Manual Memory Allocation (weighted view):* 8
* *State Mutation (weighted view):* 512
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 193`, Structural Keywords (return/def/void/export) `structural_boundaries: 145`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 182`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.79
  * `Betweenness (structural):` 0.000205 | `Closeness (structural):` 0.004755
  * `Imports (Out-Degree: 12):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `functions/studyfunc/std_dipplot.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.697)
- **Top Global Matches:** file_cluster_6: 7.697, file_cluster_4: 12.296, file_cluster_8: 15.239
- **Magnitude:** 983.44 | **LOC:** 839 | **CtrlFlow:** 24.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.768; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `std_dipplot` **(Many-Argument Workhorses)** (Impact: 219.9)
    * *Intent:* % and/or other materials provided with the distribution. % % THIS SOFTWARE IS PROVIDED BY THE COPYRI...
  * `dipgroups` **(Many-Argument Workhorses)** (Impact: 38.2)
    * *Intent:* % first, extract the subject number for n = 1:length(comp_to_disp) subjectnum(n,1) = str2num(comp_to...
  * `std_plotcompdip` **(Many-Argument Workhorses)** (Impact: 37.4)
    * *Intent:* % and/or other materials provided with the distribution. % % THIS SOFTWARE IS PROVIDED BY THE COPYRI...
  * `std_centroid` **(Many-Argument Workhorses)** (Impact: 29.6)
    * *Intent:* % ----------------------- % load all dipoles and % compute dipole centroid % DEVELOPMENT: this funct...
  * `computecentroid` **(Defensive Guards)** (Impact: 11.6)
    * *Intent:* % -------------------------------- % new function to compute centroid % was programmed to debug the ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 174 instances
* *State Mutation (weighted view):* 627
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 127`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 279`, Commented-Out Code `dead_code: 4`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.768
  * `Betweenness (structural):` 2.3e-05 | `Closeness (structural):` 0.002911
  * `Imports (Out-Degree: 5):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `functions/studyfunc/pop_clustedit.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.353)
- **Top Global Matches:** file_cluster_3: 6.353, file_cluster_8: 20.406, file_cluster_6: 33.317
- **Magnitude:** 948.86 | **LOC:** 969 | **CtrlFlow:** 26.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pop_clustedit` **(Many-Argument Workhorses)** (Impact: 291.2)
    * *Intent:* % and/or other materials provided with the distribution. % % THIS SOFTWARE IS PROVIDED BY THE COPYRI...
  * `renameclust` **(Parameter Forwarders)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 171 instances
* *State Mutation (weighted view):* 640
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 150`, Structural Keywords (return/def/void/export) `structural_boundaries: 136`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 298`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.677
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 21):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `functions/studyfunc/std_limo.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 15.34)
- **Top Global Matches:** file_cluster_3: 15.34, file_cluster_1: 33.692, file_cluster_8: 36.698
- **Magnitude:** 945.48 | **LOC:** 755 | **CtrlFlow:** 31.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.76; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.2%), Complexity Load (formerly Cognitive Load) (81.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `std_limo` **(Many-Argument Workhorses)** (Impact: 341.5)
    * *Intent:* % and/or other materials provided with the distribution. % % THIS SOFTWARE IS PROVIDED BY THE COPYRI...
  * `rel2fullpath` **(Defensive Guards)** (Impact: 36.3)
    * *Intent:* % ------------------------------------------------------------------------- % Return full path if 'f...
  * `getfilename` **(Compute Cores)** (Impact: 7.7)
    * *Intent:* % get file base name (from std_precomp) % ------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 167 instances
* *State Mutation (weighted view):* 546
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 153`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 212`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.76
  * `Betweenness (structural):` 4.5e-05 | `Closeness (structural):` 0.001456
  * `Imports (Out-Degree: 17):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `functions/studyfunc/std_plotcurve.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.587)
- **Top Global Matches:** file_cluster_8: 7.587, file_cluster_6: 17.7, file_cluster_3: 20.267
- **Magnitude:** 941.52 | **LOC:** 637 | **CtrlFlow:** 68.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.762; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `std_plotcurve` **(Many-Argument Workhorses)** (Impact: 627.0)
    * *Intent:* % and/or other materials provided with the distribution. % % THIS SOFTWARE IS PROVIDED BY THE COPYRI...
  * `mysubplot` **(Many-Argument Workhorses)** (Impact: 12.8)
    * *Intent:* % mysubplot (allow to transpose if necessary) % -------------------------------------------
  * `myfilt` **(Many-Argument Workhorses)** (Impact: 7.8)
    * *Intent:* % rapid filtering for ERP % -----------------------
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 92 instances
* *Manual Memory Allocation (weighted view):* 11
* *State Mutation (weighted view):* 282
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 234`, Structural Keywords (return/def/void/export) `structural_boundaries: 169`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 98`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.762
  * `Betweenness (structural):` 9.3e-05 | `Closeness (structural):` 0.005175
  * `Imports (Out-Degree: 7):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `functions/popfunc/eeg_context.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.147)
- **Top Global Matches:** file_cluster_1: 5.147, file_cluster_3: 48.214, file_cluster_8: 70.067
- **Magnitude:** 891.22 | **LOC:** 679 | **CtrlFlow:** 34.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.6%), Guard Balance (formerly Safety Score) (79.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eeg_context` **(Many-Argument Workhorses)** (Impact: 454.8)
    * *Intent:* % CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) % ARISING IN ANY WAY OUT O...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 139 instances
* *Manual Memory Allocation (weighted view):* 12
* *State Mutation (weighted view):* 426
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 149`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 148`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.677
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `functions/miscfunc/eegplotold.m` (MATLAB | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 4.858)
- **Top Global Matches:** file_cluster_1: 4.858, file_cluster_3: 48.17, file_cluster_8: 70.029
- **Magnitude:** 844.52 | **LOC:** 1026 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.8%), Complexity Load (formerly Cognitive Load) (62.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eegplotold` **(Many-Argument Workhorses)** (Impact: 330.9)
    * *Intent:* % % RCS-recorded version number, date, editor and comments % $Log: eegplotold.m,v $ % Revision 1.3 2...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 139 instances
* *State Mutation (weighted view):* 497
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 97`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 219`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.677
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `functions/@mmo/unitaryopp.m` (MATLAB) | Magnitude: 29.4 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), State Mutation (state_mutation: 9), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 7)
- `functions/@eegobj/length.m` (MATLAB) | Magnitude: 16.7 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Variable Declarations (core_var_decl: 5), snake_case Names (design_snake_case: 5), State Mutation (state_mutation: 4)
- `functions/sigprocfunc/compvar.m` (MATLAB) | Magnitude: 42.02 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 11), State Mutation (state_mutation: 10), Space Indentation (indent_spaces: 6)
- `functions/miscfunc/datlim.m` (MATLAB) | Magnitude: 4.72 | Delta: **0.122** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Space Indentation (indent_spaces: 2), Branches & Conditionals (branch: 1), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `functions/studyfunc/compute_ersp_times.m` (MATLAB) | Magnitude: 36.0 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), State Mutation (state_mutation: 8), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6)
- `functions/miscfunc/averef.m` (MATLAB) | Magnitude: 49.2 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: State Mutation (state_mutation: 12), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 9), Tab Indentation (indent_tabs: 7)
- `functions/studyfunc/std_clustmaxelec.m` (MATLAB) | Magnitude: 22.9 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), State Mutation (state_mutation: 6), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6)
- `functions/@mmo/double.m` (MATLAB) | Magnitude: 2.64 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `functions/miscfunc/help2html2.m` (MATLAB) | Magnitude: 483.4 | Delta: **0.139** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 104), Variable Declarations (core_var_decl: 104), State Mutation (state_mutation: 102), snake_case Names (design_snake_case: 101)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `functions/miscfunc/zica.m` (MATLAB) | Magnitude: 76.92 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: State Mutation (state_mutation: 18), Variable Declarations (core_var_decl: 18), snake_case Names (design_snake_case: 18), Space Indentation (indent_spaces: 17)
- `functions/popfunc/pop_fileiodir.m` (MATLAB) | Magnitude: 59.5 | Delta: **0.157** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Variable Declarations (core_var_decl: 15), State Mutation (state_mutation: 14), snake_case Names (design_snake_case: 14)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `functions/sigprocfunc/readeetraklocs.m` -> Churn: **100.0%** | Cog Load: 76.8525% | Debt: 37.7541%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `functions/studyfunc/pop_chanplot.m` -> **Arnaud Delorme** (100.0% isolated ownership) | Magnitude: 524.94
- `functions/popfunc/pop_loadset.m` -> **Arnaud Delorme** (100.0% isolated ownership) | Magnitude: 458.86
- `functions/adminfunc/plugin_askinstall.m` -> **Arnaud Delorme** (100.0% isolated ownership) | Magnitude: 73.86
- `functions/sigprocfunc/readeetraklocs.m` -> **Arnaud Delorme** (100.0% isolated ownership) | Magnitude: 68.32

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `functions/adminfunc/eeg_checkset.m` -> **Severity: 0.863** (Bridge: 0.0086 * Flux: 100.0%)
- `functions/@mmo/mmo.m` -> **Severity: 0.419** (Bridge: 0.0042 * Flux: 100.0%)
- `functions/adminfunc/eeg_getdatact.m` -> **Severity: 0.395** (Bridge: 0.0039 * Flux: 100.0%)
- `functions/sigprocfunc/readlocs.m` -> **Severity: 0.384** (Bridge: 0.0038 * Flux: 100.0%)
- `functions/sigprocfunc/topoplot.m` -> **Severity: 0.364** (Bridge: 0.0036 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `functions/@mmo/mmo.m` -> **Severity: 20.832** (Embedded: 0.2792 * Error Risk: 74.6165%)
- `functions/guifunc/finputcheck.m` -> **Severity: 14.774** (Embedded: 0.225 * Error Risk: 65.6639%)
- `functions/@mmo/var.m` -> **Severity: 12.307** (Embedded: 0.1738 * Error Risk: 70.8005%)
- `functions/@eegobj/rmfield.m` -> **Severity: 11.935** (Embedded: 0.2353 * Error Risk: 50.7142%)
- `functions/@mmo/binaryopp.m` -> **Severity: 11.522** (Embedded: 0.1716 * Error Risk: 67.1347%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `functions/@mmo/mmo.m` -> **Severity: 8177.0** (Blast Radius: 81.77 * Doc Risk: 100.0%)
- `functions/@eegobj/isfield.m` -> **Severity: 5303.2** (Blast Radius: 53.032 * Doc Risk: 100.0%)
- `functions/@eegobj/rmfield.m` -> **Severity: 2419.4** (Blast Radius: 24.194 * Doc Risk: 100.0%)
- `functions/@eegobj/fieldnames.m` -> **Severity: 2326.4** (Blast Radius: 23.264 * Doc Risk: 100.0%)
- `functions/@eegobj/isstruct.m` -> **Severity: 2177.7** (Blast Radius: 21.777 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 2902 literal sites + 20 sites through wrappers = 2922
- **`panics_and_aborts`:** 1152 literal sites + 20 sites through wrappers = 1172

- `mywhich` (function, debug_prints, primitive): 17 call sites in 1 files -- `eeglab.m`
- `mywhich` (function, panics_and_aborts, primitive): 17 call sites in 1 files -- `eeglab.m`
- `mywhich` (function, debug_prints, primitive): 3 call sites in 1 files -- `functions/adminfunc/eeglab_update.m`
- `mywhich` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `functions/adminfunc/eeglab_update.m`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 17771 call pairs -- scoped 2.5%, unique 13.0%, ambiguous 9.2%, external 75.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| matlab | 17769 | 2.5% | 13.0% | 9.2% | 75.3% |
| shell | 2 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 627 source files by call graph, 0 headers by include count, 61 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `functions/@eegobj/isfield.m` | 179 | 214 | 281 |
| `functions/@mmo/mmo.m` | 157 | 185 | 187 |
| `functions/guifunc/finputcheck.m` | 106 | 106 | 243 |
| `functions/adminfunc/vararg2str.m` | 85 | 86 | 128 |
| `functions/guifunc/inputgui.m` | 84 | 87 | 124 |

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
