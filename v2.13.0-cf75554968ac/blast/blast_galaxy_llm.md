# ARCHITECTURAL_BRIEF: blast
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/ncbi/ncbi-cxx-toolkit-public.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 779 analyzed artifact(s), 169235 LOC.
- **Load-bearing artifact:** `src/algo/blast/unit_tests/api/Makefile.blast_unit_test.app.unix` -- 47 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/algo/blast/unit_tests/api/traceback_unit_test.cpp` -- pulls in 44 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/algo/blast/core/blast_gapalign.c` at magnitude 6684.44 (structural weight, not risk).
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
| Total Artifacts | 10244 |
| Analyzed Artifacts (Scanned) | 779 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 9465 |
| Total LOC | 169235 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 7.6% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5272 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0143 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 6.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.7687 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 36 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CPP | 310 | 105400 | 39.8% |
| MAKEFILE | 184 | 1661 | 23.6% |
| PLAINTEXT | 180 | 1 | 23.1% |
| C | 90 | 59884 | 11.6% |
| MARKDOWN | 5 | 0 | 0.6% |
| SHELL | 4 | 118 | 0.5% |
| PERL | 2 | 2062 | 0.3% |
| YAML | 1 | 4 | 0.1% |
| BATCH | 1 | 5 | 0.1% |
| XML | 1 | 0 | 0.1% |
| PYTHON | 1 | 100 | 0.1% |

## 4.1 SOURCE ENCODINGS
> 1 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 777 |
| cp1252 | cp1252-fallback | 1 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 35%, Large Core Modules (3) 19%, Declarative / Non-Code 18%, State Mutators Files 8%, Many-Argument Workhorses Files 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 594 | 76.3% |
| Unknown | 1 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 184 | 23.6% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 9465*

**Composition by Extension & Reason:**
- `.cpp`: 1554x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.hpp`: 1212x Excluded: Neighborhood Micro-Mass Limit Exceeded, 2x Excluded (ignored directory: debug)
- `.c`: 771x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.gz`: 752x Excluded (Explicitly Denied Extension: '.gz')
- `.app`: 659x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.asn`: 546x Excluded: Neighborhood Micro-Mass Limit Exceeded, 29x Unsupported Format (.asn)
- `.txt`: 490x Excluded: Neighborhood Micro-Mass Limit Exceeded, 1x Excluded (ignored directory: third_party), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.h`: 397x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.errors`: 363x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `no_extension`: 248x Excluded: Neighborhood Micro-Mass Limit Exceeded, 36x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable)
- `.lib`: 268x Excluded (Explicitly Denied Extension: '.lib'), 1x Excluded (Explicitly Denied Extension: '.LIB')
- `.aln`: 173x Excluded: Neighborhood Micro-Mass Limit Exceeded, 2x Unsupported Format (.aln)
- `.msvc`: 163x Excluded: Neighborhood Micro-Mass Limit Exceeded, 4x Excluded (Unsupported Extension: '.msvc'), 1x Excluded (ignored directory: third_party)
- `.ini`: 51x Excluded: Neighborhood Micro-Mass Limit Exceeded, 35x Unsupported Format (.ini)
- `.in`: 81x Excluded: Neighborhood Micro-Mass Limit Exceeded, 1x Excluded (ignored directory: third_party), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 97.1 | 20.1 | 6.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 91.6 | 36.8 | 52.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 35.5 | 16.8 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 24.1 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 94.7 | 4.8 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 12.9 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 44.6 | 18.9 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 2.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.6 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.2 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 52.5 | 71.4 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 5452 | 295 | 18 | `src/algo/blast/core/blast_stat.c` |
| cleanup | 283 | 72 | 0 | `src/algo/blast/core/blast_nalookup.c` |
| guards | 9699 | 370 | 35 | `src/algo/blast/blastinput/unit_test/blastinput_unit_test.cpp` |
| danger | 1635 | 198 | 5 | `src/algo/blast/gumbel_params/sls_alp_sim.cpp` |
| concurrency | 23 | 7 | 0 | `src/algo/blast/api/blast_mtlock.cpp` |
| connectivity | 1599 | 194 | 6 | `src/algo/blast/api/blast_options_local_priv.hpp` |
| io | 53 | 12 | 0 | `src/app/blast/get_species_taxids.sh` |
| crypto | 0 | 0 | 0 | - |
| ipc | 77 | 7 | 0 | `src/algo/blast/core/blast_hspstream.c` |
| time | 2 | 1 | 0 | `src/app/blast/update_blastdb.pl` |
| serialization | 0 | 0 | 0 | - |
| regex | 158 | 9 | 0 | `src/app/blast/legacy_blast.pl` |
| events | 2 | 2 | 0 | `src/algo/blast/blastinput/blast_args.cpp` |
| tests | 8 | 1 | 0 | `src/app/blast/cleanup-blastdb-volumes.py` |
| docs | 5065 | 305 | 18 | `src/algo/blast/api/blast_setup.hpp` |
| debt | 591 | 113 | 1 | `src/app/blast/update_blastdb.pl` |
| mutation | 51870 | 490 | 172 | `src/algo/blast/core/blast_gapalign.c` |
| dead_code | 3693 | 338 | 12 | `src/algo/blast/api/blast_options_cxx.cpp` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 123 | 20 | 0 | `src/algo/blast/core/blast_stat.c` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `src/app/blast/get_species_taxids.sh` (Hits: 14)
- `src/algo/blast/core/blast_stat.c` (Hits: 7)
- `src/algo/blast/core/blast_filter.c` (Hits: 6)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Makefile.blast_unit_test.app.unix** (`src/algo/blast/unit_tests/api/Makefile.blast_unit_test.app.unix`) — 47 inbound connections
2. **blast_util.c** (`src/algo/blast/core/blast_util.c`) — 47 inbound connections
3. **blast_setup.hpp** (`src/algo/blast/api/blast_setup.hpp`) — 45 inbound connections
4. **blast_program.c** (`src/algo/blast/core/blast_program.c`) — 43 inbound connections
5. **test_objmgr.hpp** (`src/algo/blast/unit_tests/api/test_objmgr.hpp`) — 40 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **traceback_unit_test.cpp** (`src/algo/blast/unit_tests/api/traceback_unit_test.cpp`) — 44 outbound dependencies
2. **rmblast_traceback_unit_test.cpp** (`src/algo/blast/unit_tests/api/rmblast_traceback_unit_test.cpp`) — 40 outbound dependencies
3. **pssmcreate_unit_test.cpp** (`src/algo/blast/unit_tests/api/pssmcreate_unit_test.cpp`) — 37 outbound dependencies
4. **blastengine_unit_test.cpp** (`src/algo/blast/unit_tests/api/blastengine_unit_test.cpp`) — 35 outbound dependencies
5. **blastinput_unit_test.cpp** (`src/algo/blast/blastinput/unit_test/blastinput_unit_test.cpp`) — 32 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_PSIComputePositionExtents` **(Many-Argument Workhorses)** (@ `src/algo/blast/core/blast_psi_priv.c`) -> Impact: **617.5** | LOC: 1791
- `Blast_RedoAlignmentCore_MT` **(Many-Argument Workhorses)** (@ `src/algo/blast/core/blast_kappa.c`) -> Impact: **491.1** | LOC: 942
  * *Intent:* /** * Recompute alignments for each match found by the gapped BLAST * algorithm. */
- `_PSIGetAlignedSequencesForPosition` **(Many-Argument Workhorses)** (@ `src/algo/blast/core/blast_psi_priv.c`) -> Impact: **471.7** | LOC: 1274
- `s_OutOfFrameAlignWithTraceback` **(Many-Argument Workhorses)** (@ `src/algo/blast/core/blast_gapalign.c`) -> Impact: **431.7** | LOC: 598
  * *Intent:* * @param A The query sequence [in] * @param B The subject sequence [in] * @param M Maximal extension length in query [in] * @param N Maximal extension...
- `BlastNaExtendJumper` **(Many-Argument Workhorses)** (@ `src/algo/blast/core/jumper.c`) -> Impact: **410.0** | LOC: 568
  * *Intent:* /* for mapping this may only work if we hash genome and scan reads */
- `x_ProcessOneOption` **(Many-Argument Workhorses)** (@ `src/algo/blast/api/blast_options_builder.cpp`) -> Impact: **373.6** | LOC: 405
- `Blast_TracebackFromHSPList` **(Many-Argument Workhorses)** (@ `src/algo/blast/core/blast_traceback.c`) -> Impact: **362.2** | LOC: 466
  * *Intent:* */
- `s_BlastEvenGapLinkHSPs` **(Many-Argument Workhorses)** (@ `src/algo/blast/core/link_hsps.c`) -> Impact: **353.5** | LOC: 678
  * *Intent:* /** Perform even gap linking on a list of HSPs * @param program_number The blast program that generated the HSPs [in] * @param hsp_list List of HSPs t...
- `BLAST_GetGappedScore` **(Many-Argument Workhorses)** (@ `src/algo/blast/core/blast_gapalign.c`) -> Impact: **337.0** | LOC: 455
- `CIgBlast::x_FindDJAln` **(Many-Argument Workhorses)** (@ `src/algo/blast/igblast/igblast.cpp`) -> Impact: **303.8** | LOC: 195
  * *Intent:* */

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/algo/blast/core` | 80 | 71084.4 | 37.58% | 30.09% |
| `src/algo/blast/api` | 97 | 18892.88 | 19.58% | 61.72% |
| `src/algo/blast/unit_tests/api` | 221 | 13701.72 | 8.66% | 19.42% |
| `src/algo/blast/gumbel_params` | 45 | 10150.26 | 30.25% | 22.41% |
| `src/algo/blast/composition_adjustment` | 14 | 5151.84 | 25.06% | 24.0% |
| `src/sample/app/deployable_cgi/pkg` | 1 | 5000.0 | 0.0% | 0.0% |
| `src/app/blast` | 66 | 4975.54 | 7.96% | 19.22% |
| `src/algo/blast/format` | 14 | 4489.4 | 32.45% | 51.01% |
| `src/algo/blast/blastinput` | 25 | 4390.54 | 18.09% | 68.45% |
| `src/algo/blast/vdb` | 18 | 3138.34 | 22.58% | 26.15% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/algo/blast/api/blast_rps_options.cpp` -> **100.0%** Exposure
- `src/algo/blast/api/local_search.cpp` -> **100.0%** Exposure
- `src/algo/blast/core/blast_program.c` -> **100.0%** Exposure
- `src/algo/blast/unit_tests/api/mockseqsrc1_unit_test.cpp` -> **99.9999%** Exposure
- `src/algo/blast/api/tblastx_options.cpp` -> **99.9987%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/algo/blast/api/blast_options_handle.cpp` -> **100.0%** Exposure
- `src/algo/blast/api/blast_seqalign.cpp` -> **100.0%** Exposure
- `src/algo/blast/api/blast_setup_cxx.cpp` -> **100.0%** Exposure
- `src/algo/blast/api/blast_usage_report.cpp` -> **100.0%** Exposure
- `src/algo/blast/blastinput/blast_input_aux.cpp` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/algo/blast/api/blast_options_cxx.cpp` -> **195** Orphaned Functions | **0** Duplicates
- `src/algo/blast/unit_tests/seqdb_reader/seqdb_unit_test.cpp` -> **119** Orphaned Functions | **2** Duplicates
- `src/algo/blast/unit_tests/api/bl2seq_unit_test.cpp` -> **95** Orphaned Functions | **14** Duplicates
- `src/algo/blast/blastinput/unit_test/blastinput_unit_test.cpp` -> **96** Orphaned Functions | **2** Duplicates
- `src/algo/blast/blastinput/blast_args.cpp` -> **97** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3349` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/algo/blast/core/blast_gapalign.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 8.225)
- **Top Global Matches:** file_cluster_3: 8.225, file_cluster_8: 16.352, file_cluster_6: 29.204
- **Magnitude:** 6684.44 | **LOC:** 4781 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **8**; blast radius 1.298; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.6%)
- **Documentation Coverage:** 52.8302% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `s_OutOfFrameAlignWithTraceback` **(Many-Argument Workhorses)** (Impact: 431.7)
    * *Intent:* * @param A The query sequence [in] * @param B The subject sequence [in] * @param M Maximal extension...
  * `BLAST_GetGappedScore` **(Many-Argument Workhorses)** (Impact: 337.0)
  * `ALIGN_EX` **(Many-Argument Workhorses)** (Impact: 250.0)
  * `s_OutOfFrameGappedAlign` **(Many-Argument Workhorses)** (Impact: 244.3)
    * *Intent:* * @param B The subject sequence [in] * @param M Maximal extension length in query [in] * @param N Ma...
  * `s_RestrictedGappedAlign` **(Many-Argument Workhorses)** (Impact: 204.6)
    * *Intent:* * </PRE> * @param A The query sequence [in] * @param B The subject sequence [in] * @param M Maximal ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 1221 instances
* *Manual Memory Allocation (weighted view):* 39
* *State Mutation (weighted view):* 3833
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 699`, Structural Keywords (return/def/void/export) `structural_boundaries: 146`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, State Mutation `state_mutation: 1391`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 39`, Immutability (const/readonly/final) `immutability_locks: 78`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.298
  * `Betweenness (structural):` 0.001104 | `Closeness (structural):` 0.062615
  * `Imports (Out-Degree: 14):` blast_gapalign.h, blast_util.h, greedy_align.h, ncbi_math.h, blast_gapalign_priv.h, blast_hits_priv.h, blast_itree.h, jumper.h
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `src/algo/blast/core/jumper.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.325)
- **Top Global Matches:** file_cluster_8: 5.325, file_cluster_6: 15.783, file_cluster_3: 20.87
- **Magnitude:** 6273.3 | **LOC:** 4583 | **CtrlFlow:** 23.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **5**; blast radius 2.207; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BlastNaExtendJumper` **(Many-Argument Workhorses)** (Impact: 410.0)
    * *Intent:* /* for mapping this may only work if we hash genome and scan reads */
  * `JumperExtendRightCompressedWithTracebackOptimal` **(Many-Argument Workhorses)** (Impact: 243.9)
    * *Intent:* } /* JumperExtendRightCompressedWithTraceback */
  * `JumperExtendLeftCompressedWithTracebackOptimal` **(Many-Argument Workhorses)** (Impact: 214.1)
    * *Intent:* } /* JumperExtendLeftCompressedWithTraceback */
  * `JumperExtendRightCompressedWithTraceback` **(Many-Argument Workhorses)** (Impact: 210.9)
    * *Intent:* } /* JumperExtendRightCompressed */
  * `DoAnchoredScan` **(Many-Argument Workhorses)** (Impact: 192.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 12 instances
* *Amplified Cascading Flux:* 1004 instances
* *Manual Memory Allocation (weighted view):* 12
* *State Mutation (weighted view):* 3086
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 637`, Structural Keywords (return/def/void/export) `structural_boundaries: 252`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 50`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 1078`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Immutability (const/readonly/final) `immutability_locks: 64`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.207
  * `Betweenness (structural):` 0.003825 | `Closeness (structural):` 0.083041
  * `Imports (Out-Degree: 9):` blast_hits.h, blast_nalookup.h, hspfilter_mapper.h, blast_gapalign_priv.h, jumper.h
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/sample/app/deployable_cgi/pkg/.env` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.628
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/algo/blast/core/hspfilter_mapper.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.823)
- **Top Global Matches:** file_cluster_8: 6.823, file_cluster_3: 17.963, file_cluster_6: 18.596
- **Magnitude:** 4648.92 | **LOC:** 4942 | **CtrlFlow:** 24.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 0.899; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.6%), Complexity Load (formerly Cognitive Load) (69.0%)
- **Documentation Coverage:** 84.127% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `s_TrimHSP` **(Many-Argument Workhorses)** (Impact: 230.1)
    * *Intent:* /* Trim HSP by a number of bases on query or subject, either from the start or from the end */
  * `s_FindBestPairs` **(Many-Argument Workhorses)** (Impact: 216.2)
    * *Intent:* /* Find optimal pairs */
  * `s_FindSpliceJunctionsForOverlaps` **(Many-Argument Workhorses)** (Impact: 143.6)
    * *Intent:* */
  * `s_FindBestPath` **(Many-Argument Workhorses)** (Impact: 139.0)
    * *Intent:* /* Find the best scoring chain of HSPs for aligning a single RNA-Seq read to a genome on a single st...
  * `s_FindSpliceJunctionsForGap` **(Many-Argument Workhorses)** (Impact: 136.9)
    * *Intent:* */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 701 instances
* *Manual Memory Allocation (weighted view):* 20
* *State Mutation (weighted view):* 2252
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 621`, Structural Keywords (return/def/void/export) `structural_boundaries: 263`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 850`, FIXME / HACK Markers `fragile_debt: 16`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 17`, Immutability (const/readonly/final) `immutability_locks: 83`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.899
  * `Betweenness (structural):` 0.000431 | `Closeness (structural):` 0.065554
  * `Imports (Out-Degree: 6):` blast_hits.h, blast_util.h, hspfilter_mapper.h, spliced_hits.h, jumper.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/algo/blast/core/blast_stat.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.806)
- **Top Global Matches:** file_cluster_4: 6.806, file_cluster_6: 8.032, file_cluster_12: 14.128
- **Magnitude:** 4567.2 | **LOC:** 5271 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **35** in-repo importer(s); it depends on **4**; blast radius 7.691; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (45.9%)
- **Documentation Coverage:** 65.9574% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `s_GetNuclValuesArray` **(Many-Argument Workhorses)** (Impact: 180.7)
    * *Intent:* * the gap costs, beyond which the ungapped statistics can be applied. * @param reward Match reward s...
  * `BlastScoreBlkNucleotideMatrixRead` **(Many-Argument Workhorses)** (Impact: 94.4)
    * *Intent:* * * # FREQS A 0.255 C 0.245 G 0.245 T 0.255 * A R G C Y T K M S W N X * A 9 1 -5 -12 -12 -13 -9 -1 -...
  * `Blast_GetMatrixValues` **(Many-Argument Workhorses)** (Impact: 73.5)
    * *Intent:* * the given matrix. Also obtains arrays of Lambda, K, and H. Any of these fields that * are not requ...
  * `NlmKarlinLambdaNR` **(Many-Argument Workhorses)** (Impact: 66.9)
    * *Intent:* * prevents convergence to x = 0, if the function is incorrectly * called with probs[high] == 0). * 3...
  * `BlastScoreBlkProteinMatrixRead` **(Many-Argument Workhorses)** (Impact: 65.9)
    * *Intent:* /** Read in the matrix from the FILE *fp. * This function ASSUMES that the matrices are in the ncbis...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 842 instances
* *Manual Memory Allocation (weighted view):* 36
* *State Mutation (weighted view):* 2622
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 559`, Structural Keywords (return/def/void/export) `structural_boundaries: 279`, Calls & Signatures With Arguments `args: 119`, Function Declarations `func_start: 88`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 48`, State Mutation `state_mutation: 938`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 56`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 116`, Immutability (const/readonly/final) `immutability_locks: 74`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.691
  * `Betweenness (structural):` 0.003813 | `Closeness (structural):` 0.110273
  * `Imports (Out-Degree: 9):` blast_stat.h, ncbi_math.h, blast_psi_priv.h, boost_erf.h
  * `Imported By (In-Degree: 35):` (Excluded from Brief to save tokens)

### `src/algo/blast/core/blast_hits.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.825)
- **Top Global Matches:** file_cluster_6: 5.825, file_cluster_4: 7.192, file_cluster_16: 15.442
- **Magnitude:** 4274.94 | **LOC:** 3892 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **32** in-repo importer(s); it depends on **8**; blast radius 4.578; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (61.9%)
- **Documentation Coverage:** 80.814% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Blast_HSPListsMerge` **(Many-Argument Workhorses)** (Impact: 128.9)
  * `Blast_HSPReevaluateWithAmbiguitiesGapped` **(Many-Argument Workhorses)** (Impact: 98.5)
  * `Blast_HSPListReevaluateUngapped` **(Many-Argument Workhorses)** (Impact: 89.6)
  * `s_Blast_HSPGetOOFNumIdentitiesAndPositives` **(Many-Argument Workhorses)** (Impact: 82.5)
    * *Intent:* /** Calculate number of identities in an HSP for an out-of-frame alignment. * @param query The query...
  * `s_Blast_HSPGetNumIdentitiesAndPositives` **(Many-Argument Workhorses)** (Impact: 81.0)
    * *Intent:* /** Calculate number of identities in a regular HSP. * @param query The query sequence [in] * @param...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 749 instances
* *State Mutation (weighted view):* 2339
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 522`, Structural Keywords (return/def/void/export) `structural_boundaries: 296`, Calls & Signatures With Arguments `args: 118`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 841`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* Public / Exported Surface `api: 71`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 37`, Immutability (const/readonly/final) `immutability_locks: 137`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.578
  * `Betweenness (structural):` 0.001814 | `Closeness (structural):` 0.071583
  * `Imports (Out-Degree: 12):` blast_def.h, blast_hits.h, blast_hspstream.h, blast_util.h, ncbi_math.h, blast_hits_priv.h, blast_itree.h, jumper.h
  * `Imported By (In-Degree: 32):` (Excluded from Brief to save tokens)

### `src/algo/blast/core/blast_psi_priv.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.014)
- **Top Global Matches:** file_cluster_6: 6.014, file_cluster_4: 9.783, file_cluster_8: 15.999
- **Magnitude:** 3800.06 | **LOC:** 3177 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **7**; blast radius 2.737; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.7%), Complexity Load (formerly Cognitive Load) (73.5%)
- **Documentation Coverage:** 81.982% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_PSIComputePositionExtents` **(Many-Argument Workhorses)** (Impact: 617.5)
  * `_PSIGetAlignedSequencesForPosition` **(Many-Argument Workhorses)** (Impact: 471.7)
  * `_PSISaveDiagnostics` **(Many-Argument Workhorses)** (Impact: 83.5)
    * *Intent:* /****************************************************************************/
  * `_PSIScaleMatrix` **(Many-Argument Workhorses)** (Impact: 66.2)
    * *Intent:* */
  * `_PSIComputeFreqRatios` **(Many-Argument Workhorses)** (Impact: 65.0)
    * *Intent:* /****************************************************************************/ /******* Compute resi...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 466 instances
* *State Mutation (weighted view):* 1460
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 374`, Structural Keywords (return/def/void/export) `structural_boundaries: 226`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 528`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 43`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 41`, Immutability (const/readonly/final) `immutability_locks: 162`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.737
  * `Betweenness (structural):` 0.001688 | `Closeness (structural):` 0.081064
  * `Imports (Out-Degree: 11):` composition_constants.h, matrix_frequency_data.h, blast_util.h, ncbi_math.h, blast_dynarray.h, blast_posit.h, blast_psi_priv.h
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/algo/blast/core/blast_kappa.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.574)
- **Top Global Matches:** file_cluster_4: 6.574, file_cluster_6: 8.566, file_cluster_9: 13.306
- **Magnitude:** 3188.72 | **LOC:** 3925 | **CtrlFlow:** 15.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **22**; blast radius 0.683; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.0%), Complexity Load (formerly Cognitive Load) (51.9%)
- **Documentation Coverage:** 5.1948% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Blast_RedoAlignmentCore_MT` **(Many-Argument Workhorses)** (Impact: 491.1)
    * *Intent:* /** * Recompute alignments for each match found by the gapped BLAST * algorithm. */
  * `s_BlastScoreBlk_Copy` **(Many-Argument Workhorses)** (Impact: 109.2)
    * *Intent:* * Create a "deep" copy of a BlastScoreBlk structure. * * Non-pointer structure members are copied. P...
  * `s_ExtendRight` **(Many-Argument Workhorses)** (Impact: 63.8)
    * *Intent:* * alignment implemented in NCBI Magic * https://www.ncbi.nlm.nih.gov/IEB/Research/Acembly/Download/D...
  * `s_ExtendLeft` **(Many-Argument Workhorses)** (Impact: 63.5)
    * *Intent:* * mismatches or mismatches or gaps are not followed by two identical matches. * See description for ...
  * `s_SequenceGetProteinRange` **(Many-Argument Workhorses)** (Impact: 59.4)
    * *Intent:* * * @param self a protein sequence [in] * @param range the range to get [in] * @param seqData the re...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 481 instances
* *State Mutation (weighted view):* 1588
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 349`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 626`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 69`, Immutability (const/readonly/final) `immutability_locks: 85`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.683
  * `Betweenness (structural):` 0.000146 | `Closeness (structural):` 0.004833
  * `Imports (Out-Degree: 31):` compo_heap.h, matrix_frequency_data.h, nlm_linear_algebra.h, redo_alignment.h, unified_pvalues.h, blast_filter.h, blast_gapalign.h, blast_hits.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/algo/blast/igblast/igblast.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.124)
- **Top Global Matches:** file_cluster_6: 6.124, file_cluster_8: 11.975, file_cluster_4: 13.155
- **Magnitude:** 2774.32 | **LOC:** 2090 | **CtrlFlow:** 29.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.628; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.7%), Complexity Load (formerly Cognitive Load) (71.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CIgBlast::x_FindDJAln` **(Many-Argument Workhorses)** (Impact: 303.8)
    * *Intent:* */
  * `CIgBlast::x_AnnotateDomain` **(Many-Argument Workhorses)** (Impact: 146.9)
    * *Intent:* // query chain type and domain is annotated by germline alignment
  * `ITERATE` **(Many-Argument Workhorses)** (Impact: 137.7)
  * `ITERATE` **(Many-Argument Workhorses)** (Impact: 126.0)
  * `CIgBlast::x_ProcessDGeneResult` **(Many-Argument Workhorses)** (Impact: 99.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 257 instances
* *State Mutation (weighted view):* 798
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 367`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 66`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 284`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 30`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.628
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` bl2seq.hpp, local_blast.hpp, objmgr_query_data.hpp, remote_blast.hpp, composition_constants.h, igblast.hpp, ncbi_pch.hpp, object_manager.hpp...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/algo/blast/gumbel_params/sls_alp_sim.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.634)
- **Top Global Matches:** file_cluster_8: 8.634, file_cluster_6: 8.979, file_cluster_4: 17.197
- **Magnitude:** 2702.44 | **LOC:** 4176 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.759; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.3%), Complexity Load (formerly Cognitive Load) (59.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `alp_sim::calculate_main_parameters2m` **(Many-Argument Workhorses)** (Impact: 198.0)
  * `alp_sim::alp_sim` **(Many-Argument Workhorses)** (Impact: 175.8)
  * `alp_sim::get_minimal_simulation` **(Many-Argument Workhorses)** (Impact: 95.9)
  * `alp_sim::calculate_FSC` **(Many-Argument Workhorses)** (Impact: 95.4)
  * `alp_sim::calculate_C` **(Many-Argument Workhorses)** (Impact: 56.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 388 instances
* *State Mutation (weighted view):* 1608
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 278`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 832`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.759
  * `Betweenness (structural):` 7e-06 | `Closeness (structural):` 0.002311
  * `Imports (Out-Degree: 6):` ncbi_pch.hpp, sls_alp_sim.hpp
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/algo/blast/core/blast_nascan.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.892)
- **Top Global Matches:** file_cluster_4: 8.892, file_cluster_6: 10.875, file_cluster_12: 13.282
- **Magnitude:** 2449.0 | **LOC:** 3008 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 0.752; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (61.5%)
- **Documentation Coverage:** 4.8077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `s_MBScanSubject_Any` **(Many-Argument Workhorses)** (Impact: 66.0)
    * *Intent:* /** Scan the compressed subject sequence, returning 9-to-12 letter word hits * with arbitrary stride...
  * `s_BlastNaHashLookupRetieveHits` **(Many-Argument Workhorses)** (Impact: 48.9)
  * `s_MBChooseScanSubject` **(Type Conversions)** (Impact: 45.0)
    * *Intent:* /** Choose the most appropriate function to scan through * subject sequences, assuming a megablast l...
  * `s_SmallNaChooseScanSubject` **(Type Conversions)** (Impact: 43.6)
    * *Intent:* /** Choose the most appropriate function to scan through * subject sequences, assuming a small-query...
  * `s_BlastNaScanSubject_Any` **(Many-Argument Workhorses)** (Impact: 43.3)
    * *Intent:* /** Scan the compressed subject sequence, returning 4-to-8 letter word hits * at arbitrary stride. A...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 462 instances
* *State Mutation (weighted view):* 1473
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 311`, Structural Keywords (return/def/void/export) `structural_boundaries: 181`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 71`, State Mutation `state_mutation: 549`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 43`, Immutability (const/readonly/final) `immutability_locks: 98`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.752
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004621
  * `Imports (Out-Degree: 0):` blast_nalookup.h, blast_nascan.h, blast_util.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/algo/blast/core/na_ungapped.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.534)
- **Top Global Matches:** file_cluster_8: 8.534, file_cluster_3: 18.784, file_cluster_6: 19.237
- **Magnitude:** 2419.7 | **LOC:** 2332 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 0.728; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (60.4%)
- **Documentation Coverage:** 46.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `s_BlastnDiagHashExtendInitialHit` **(Many-Argument Workhorses)** (Impact: 147.6)
    * *Intent:* * @param q_off The offset in the query sequence [in] * @param s_off The offset in the subject sequen...
  * `JumperNaWordFinder` **(Many-Argument Workhorses)** (Impact: 143.5)
  * `s_BlastnDiagTableExtendInitialHit` **(Many-Argument Workhorses)** (Impact: 139.5)
    * *Intent:* * @param s_off The offset in the subject sequence [in] * @param query_mask Structure containing quer...
  * `s_BlastNaExtendAligned` **(Many-Argument Workhorses)** (Impact: 93.1)
    * *Intent:* * @param num_hits Size of the above arrays [in] * @param word_params Parameters for word extension [...
  * `s_NuclUngappedExtendExact` **(Many-Argument Workhorses)** (Impact: 67.0)
    * *Intent:* /** Perform ungapped extension of a word hit, using a score * matrix and extending one base at a tim...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 378 instances
* *State Mutation (weighted view):* 1183
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 270`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, State Mutation `state_mutation: 427`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 19`, Immutability (const/readonly/final) `immutability_locks: 33`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.728
  * `Betweenness (structural):` 4.9e-05 | `Closeness (structural):` 0.004012
  * `Imports (Out-Degree: 10):` blast_nalookup.h, blast_nascan.h, blast_util.h, mb_indexed_lookup.h, na_ungapped.h, index_ungapped.h, jumper.h, masksubj.inl
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/algo/blast/blastinput/blast_args.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.672)
- **Top Global Matches:** file_cluster_4: 6.672, file_cluster_6: 7.953, file_cluster_15: 13.519
- **Magnitude:** 2337.2 | **LOC:** 3844 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **21**; blast radius 2.55; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Debt Markers (formerly Tech Debt) (93.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.3%)
- **Documentation Coverage:** 93.9655% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CIgBlastArgs::ExtractAlgorithmOptions` **(Many-Argument Workhorses)** (Impact: 102.7)
  * `CBlastDatabaseArgs::ExtractAlgorithmOptions` **(Many-Argument Workhorses)** (Impact: 100.9)
  * `s_SetCompositionBasedStats` **(Many-Argument Workhorses)** (Impact: 94.9)
    * *Intent:* /** * @brief Auxiliary function to set the composition based statistics and smith * waterman options...
  * `CFormattingArgs::ExtractAlgorithmOptions` **(Many-Argument Workhorses)** (Impact: 82.3)
  * `CFormattingArgs::ParseFormattingString` **(Many-Argument Workhorses)** (Impact: 70.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 6 instances
* *Amplified Cascading Flux:* 217 instances
* *Manual Memory Allocation (weighted view):* 76
* *State Mutation (weighted view):* 721
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 480`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 205`, Function Declarations `func_start: 116`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 287`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 97`
* *Architecture:* Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 11`, Immutability (const/readonly/final) `immutability_locks: 112`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.55
  * `Betweenness (structural):` 0.000741 | `Closeness (structural):` 0.016977
  * `Imports (Out-Degree: 9):` blast_aux.hpp, blast_exception.hpp, msa_pssm_input.hpp, objmgr_query_data.hpp, pssm_engine.hpp, version.hpp, blast_args.hpp, blast_input.hpp...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/algo/blast/core/blast_nalookup.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.203)
- **Top Global Matches:** file_cluster_8: 6.203, file_cluster_6: 11.415, file_cluster_4: 20.178
- **Magnitude:** 2209.64 | **LOC:** 2346 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 1.069; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (59.8%)
- **Documentation Coverage:** 61.9048% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BlastChooseNaLookupTable` **(Many-Argument Workhorses)** (Impact: 116.7)
  * `BlastMBLookupTableNew` **(Many-Argument Workhorses)** (Impact: 85.2)
    * *Intent:* /* Documentation in mb_lookup.h */
  * `s_GetDiscTemplateType` **(Compute Cores)** (Impact: 78.0)
    * *Intent:* */
  * `s_FillDiscMBTable` **(Many-Argument Workhorses)** (Impact: 62.9)
    * *Intent:* /** Fills in the hashtable and next_pos fields of BlastMBLookupTable* * for the discontiguous case. ...
  * `s_BlastNaHashLookupFinalize` **(Many-Argument Workhorses)** (Impact: 59.3)
    * *Intent:* /** Pack the data structures comprising a nucleotide lookup table * into their final form * @param t...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Cascading Flux:* 411 instances
* *Manual Memory Allocation (weighted view):* 30
* *State Mutation (weighted view):* 1268
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 295`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 446`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 23`, Immutability (const/readonly/final) `immutability_locks: 35`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.069
  * `Betweenness (structural):` 0.000653 | `Closeness (structural):` 0.065239
  * `Imports (Out-Degree: 7):` blast_encoding.h, blast_filter.h, blast_nalookup.h, blast_util.h, lookup_util.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/algo/blast/core/link_hsps.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.169)
- **Top Global Matches:** file_cluster_6: 7.169, file_cluster_4: 9.806, file_cluster_9: 15.887
- **Magnitude:** 1884.34 | **LOC:** 1815 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **3**; blast radius 0.738; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (36.4%)
- **Documentation Coverage:** 9.0909% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `s_BlastEvenGapLinkHSPs` **(Many-Argument Workhorses)** (Impact: 353.5)
    * *Intent:* /** Perform even gap linking on a list of HSPs * @param program_number The blast program that genera...
  * `s_BlastUnevenGapLinkHSPs` **(Many-Argument Workhorses)** (Impact: 78.0)
    * *Intent:* * an HSP that produces the best sum e-value when added to the HSP set under * consideration. The nei...
  * `s_LinkedHSPSetsAdmissible` **(Many-Argument Workhorses)** (Impact: 49.3)
    * *Intent:* /** Checks if new candidate HSP is admissible to be linked to a set of HSPs on * the left. The new H...
  * `s_RevCompareHSPsTbx` **(Stateful Encapsulated Methods)** (Impact: 28.3)
    * *Intent:* /** Callback used by qsort to sort a list of HSPs (encapsulated in * LinkHSPStruct structures) in or...
  * `BLAST_LinkHsps` **(Many-Argument Workhorses)** (Impact: 28.2)
    * *Intent:* /* see description in link_hsps.h */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 338 instances
* *State Mutation (weighted view):* 1084
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 236`, Structural Keywords (return/def/void/export) `structural_boundaries: 137`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 408`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 58`, Immutability (const/readonly/final) `immutability_locks: 29`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.738
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.007551
  * `Imports (Out-Degree: 4):` blast_util.h, link_hsps.h, blast_hits_priv.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/algo/blast/core/blast_traceback.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.528)
- **Top Global Matches:** file_cluster_6: 5.528, file_cluster_4: 7.919, file_cluster_16: 16.009
- **Magnitude:** 1839.82 | **LOC:** 1855 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **18**; blast radius 0.772; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.8%), Complexity Load (formerly Cognitive Load) (77.6%)
- **Documentation Coverage:** 53.125% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Blast_TracebackFromHSPList` **(Many-Argument Workhorses)** (Impact: 362.2)
    * *Intent:* */
  * `BLAST_ComputeTraceback_MT` **(Many-Argument Workhorses)** (Impact: 219.5)
  * `s_RPSComputeTraceback` **(Many-Argument Workhorses)** (Impact: 157.7)
    * *Intent:* * @param rps_info Extra information about RPS database. [in] * @param results Results structure cont...
  * `s_PHITracebackFromHSPList` **(Many-Argument Workhorses)** (Impact: 50.4)
    * *Intent:* /** Performs traceback alignment for one HSP list in a PHI BLAST search. * @param program_number eBl...
  * `Blast_RunTracebackSearchWithInterrupt` **(Many-Argument Workhorses)** (Impact: 37.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 253 instances
* *State Mutation (weighted view):* 815
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 211`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 309`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 17`, Immutability (const/readonly/final) `immutability_locks: 69`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.772
  * `Betweenness (structural):` 0.000246 | `Closeness (structural):` 0.006846
  * `Imports (Out-Degree: 26):` blast_encoding.h, blast_kappa.h, blast_seqsrc.h, blast_seqsrc_impl.h, blast_setup.h, blast_sw.h, blast_traceback.h, blast_util.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/algo/blast/core/blast_util.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.785)
- **Top Global Matches:** file_cluster_6: 5.785, file_cluster_4: 10.56, file_cluster_8: 15.083
- **Magnitude:** 1789.72 | **LOC:** 1414 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **47** in-repo importer(s); it depends on **3**; blast radius 20.597; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.0%)
- **Documentation Coverage:** 95.6522% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BLAST_TranslateCompressedSequence` **(Many-Argument Workhorses)** (Impact: 120.2)
    * *Intent:* */
  * `BLAST_GetAllTranslations` **(Many-Argument Workhorses)** (Impact: 61.3)
  * `BlastProgram2Number` **(Compute Cores)** (Impact: 45.0)
  * `Blast_GetPartialTranslation` **(Many-Argument Workhorses)** (Impact: 40.2)
  * `BLAST_ContextToFrame` **(Compute Cores)** (Impact: 36.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 332 instances
* *Manual Memory Allocation (weighted view):* 18
* *State Mutation (weighted view):* 1080
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 238`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 416`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 21`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 20.597
  * `Betweenness (structural):` 0.004762 | `Closeness (structural):` 0.132543
  * `Imports (Out-Degree: 6):` blast_filter.h, blast_stat.h, blast_util.h
  * `Imported By (In-Degree: 47):` (Excluded from Brief to save tokens)

### `src/algo/blast/format/blast_format.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.738)
- **Top Global Matches:** file_cluster_6: 5.738, file_cluster_4: 9.932, file_cluster_8: 15.28
- **Magnitude:** 1776.32 | **LOC:** 2562 | **CtrlFlow:** 22.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **20**; blast radius 0.947; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (78.3%), Guard Balance (formerly Safety Score) (63.1%)
- **Documentation Coverage:** 95.082% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CBlastFormat::PrintOneResultSet` **(Many-Argument Workhorses)** (Impact: 205.2)
  * `CBlastFormat::PrintOneResultSet` **(Many-Argument Workhorses)** (Impact: 107.0)
  * `CBlastFormat::PrintPhiResult` **(Many-Argument Workhorses)** (Impact: 81.3)
  * `CBlastFormat::CBlastFormat` **(Many-Argument Workhorses)** (Impact: 75.1)
  * `CBlastFormat::x_PrintStructuredReport` **(Compute Cores)** (Impact: 47.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 167 instances
* *Manual Memory Allocation (weighted view):* 38
* *State Mutation (weighted view):* 571
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 358`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 62`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 237`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 60`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.947
  * `Betweenness (structural):` 0.000151 | `Closeness (structural):` 0.011883
  * `Imports (Out-Degree: 7):` objmgr_query_data.hpp, sseqloc.hpp, blast_stat.h, blast_format.hpp, blastxml2_format.hpp, blastxml_format.hpp, build_archive.hpp, data4xml2format.hpp...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/algo/blast/core/blast_options.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.335)
- **Top Global Matches:** file_cluster_4: 6.335, file_cluster_6: 7.671, file_cluster_12: 13.822
- **Magnitude:** 1713.5 | **LOC:** 2015 | **CtrlFlow:** 28.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **38** in-repo importer(s); it depends on **7**; blast radius 4.908; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (75.3%), Guard Balance (formerly Safety Score) (66.1%)
- **Documentation Coverage:** 94.5946% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `LookupTableOptionsValidate` **(Many-Argument Workhorses)** (Impact: 117.5)
  * `BlastScoringOptionsValidate` **(Many-Argument Workhorses)** (Impact: 56.6)
  * `BLAST_ValidateOptions` **(Many-Argument Workhorses)** (Impact: 48.5)
  * `s_BlastExtensionScoringOptionsValidate` **(Many-Argument Workhorses)** (Impact: 45.3)
    * *Intent:* /** Checks that the extension and scoring options are consistent with each other * @param program_nu...
  * `BLAST_GetSuggestedThreshold` **(Compute Cores)** (Impact: 43.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 161 instances
* *State Mutation (weighted view):* 503
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 317`, Structural Keywords (return/def/void/export) `structural_boundaries: 219`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 77`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 181`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 36`
* *Architecture:* Public / Exported Surface `api: 71`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 10`, Immutability (const/readonly/final) `immutability_locks: 47`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.908
  * `Betweenness (structural):` 0.000734 | `Closeness (structural):` 0.089893
  * `Imports (Out-Degree: 6):` composition_constants.h, blast_filter.h, blast_options.h, blast_stat.h, blast_util.h, hspfilter_besthit.h, hspfilter_collector.h
  * `Imported By (In-Degree: 38):` (Excluded from Brief to save tokens)

### `src/algo/blast/unit_tests/seqdb_reader/seqdb_unit_test.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.257)
- **Top Global Matches:** file_cluster_15: 7.257, file_cluster_16: 8.476, file_cluster_2: 8.599
- **Magnitude:** 1679.72 | **LOC:** 4617 | **CtrlFlow:** 7.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.628; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Debt Markers (formerly Tech Debt) (77.4%), Guard Balance (formerly Safety Score) (60.8%), Complexity Load (formerly Cognitive Load) (54.1%)
- **Documentation Coverage:** 98.773% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GiListOidRange` **(I/O & Config Routines)** (Impact: 38.1)
  * `OidRanges` **(I/O & Config Routines)** (Impact: 32.6)
  * `s_TestMaskingLimits` **(Many-Argument Workhorses)** (Impact: 31.2)
  * `s_MaskingTest` **(Compute Cores)** (Impact: 29.7)
  * `ComplexComputedList` **(I/O & Config Routines)** (Impact: 28.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 224 instances
* *Manual Memory Allocation (weighted view):* 27
* *State Mutation (weighted view):* 771
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 214`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 285`, Function Declarations `func_start: 163`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 323`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 119`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 80`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.628
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` algorithm, chrono, cmath, ncbifile.hpp, test_boost.hpp, ncbi_pch.hpp, defline_extra.hpp, seq__.hpp...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/algo/blast/core/blast_engine.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.39)
- **Top Global Matches:** file_cluster_8: 6.39, file_cluster_6: 11.375, file_cluster_4: 19.988
- **Magnitude:** 1647.66 | **LOC:** 1797 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **21**; blast radius 0.74; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.3%), Complexity Load (formerly Cognitive Load) (42.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BLAST_PreliminarySearchEngine` **(Many-Argument Workhorses)** (Impact: 213.1)
  * `s_BlastSearchEngineCore` **(Many-Argument Workhorses)** (Impact: 204.7)
    * *Intent:* * @param word_params Initial word finding and ungapped extension * parameters [in] * @param ext_para...
  * `s_BlastSearchEngineOneContext` **(Many-Argument Workhorses)** (Impact: 128.6)
    * *Intent:* * @param word_params Initial word finding and ungapped extension * parameters [in] * @param ext_para...
  * `s_BlastSetUpAuxStructures` **(Many-Argument Workhorses)** (Impact: 83.0)
    * *Intent:* /** Setup of the auxiliary BLAST structures; * also calculates internally used parameters from optio...
  * `s_RPSPreliminarySearchEngine` **(Many-Argument Workhorses)** (Impact: 49.6)
    * *Intent:* * @param word_params Parameters for processing initial word hits [in] * @param ext_params Parameters...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 214 instances
* *State Mutation (weighted view):* 690
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 203`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 262`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 46`, Immutability (const/readonly/final) `immutability_locks: 73`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.74
  * `Betweenness (structural):` 0.000132 | `Closeness (structural):` 0.001712
  * `Imports (Out-Degree: 21):` aa_ungapped.h, blast_aalookup.h, blast_aascan.h, blast_engine.h, blast_gapalign.h, blast_nalookup.h, blast_nascan.h, blast_parameters.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/algo/blast/api/blast_seqalign.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.008)
- **Top Global Matches:** file_cluster_4: 6.008, file_cluster_6: 8.946, file_cluster_15: 12.517
- **Magnitude:** 1585.96 | **LOC:** 2152 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **13**; blast radius 0.876; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.4%), Complexity Load (formerly Cognitive Load) (33.7%)
- **Documentation Coverage:** 35.8974% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `s_OOFBlastHSP2SeqAlign` **(Many-Argument Workhorses)** (Impact: 137.8)
    * *Intent:* /// This function is used for out-of-frame traceback conversion /// Converts an OOF editing script c...
  * `s_CollectSeqAlignData` **(Many-Argument Workhorses)** (Impact: 73.9)
    * *Intent:* /// Note that even though the edit_block is passed in, data for seqalign is /// collected from the e...
  * `s_BlastHSP2SeqAlign` **(Many-Argument Workhorses)** (Impact: 63.2)
    * *Intent:* /// Converts a traceback editing block to a Seq-align, provided the 2 sequence /// identifiers. /// ...
  * `MakeSplicedSeg` **(Many-Argument Workhorses)** (Impact: 59.5)
  * `s_BLAST_OneSubjectResults2CSeqAlign` **(Many-Argument Workhorses)** (Impact: 50.7)
    * *Intent:* /** Extracts results from the BlastHSPResults structure for only one subject * sequence, identified ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 209 instances
* *State Mutation (weighted view):* 689
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 238`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 271`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Imports & Includes `import: 13`
* *Defense:* Documentation Blocks `doc: 182`, Immutability (const/readonly/final) `immutability_locks: 58`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.876
  * `Betweenness (structural):` 6.5e-05 | `Closeness (structural):` 0.005135
  * `Imports (Out-Degree: 5):` jumper.h, blast_aux.hpp, query_data.hpp, algorithm, blast_seqalign.hpp, ncbi_pch.hpp, Object_id.hpp, User_object.hpp...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/app/blast/legacy_blast.pl` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.509)
- **Top Global Matches:** file_cluster_3: 7.509, file_cluster_8: 27.35, file_cluster_6: 40.396
- **Magnitude:** 1563.8 | **LOC:** 1360 | **CtrlFlow:** 30.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.628; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_megablast` **(Many-Argument Workhorses)** (Impact: 120.1)
  * `handle_blastpgp` **(Many-Argument Workhorses)** (Impact: 109.7)
  * `handle_blastall` **(Many-Argument Workhorses)** (Impact: 105.7)
    * *Intent:* # Handle the conversion from blastall arguments to the corresponding C++ # binaries
  * `handle_bl2seq` **(Many-Argument Workhorses)** (Impact: 70.7)
  * `handle_rpsblast` **(Many-Argument Workhorses)** (Impact: 57.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 283 instances
* *State Mutation (weighted view):* 860
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 358`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 14`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 294`, Commented-Out Code `dead_code: 4`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 14`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.628
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` File::Temp, Getopt::Long, Pod::Usage, constant, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/algo/blast/api/blast_setup_cxx.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.804)
- **Top Global Matches:** file_cluster_6: 5.804, file_cluster_4: 8.172, file_cluster_9: 15.848
- **Magnitude:** 1550.94 | **LOC:** 1776 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **11**; blast radius 2.404; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.5%), Debt Markers (formerly Tech Debt) (50.8%)
- **Documentation Coverage:** 69.3878% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SetupQueries_OMF` **(Many-Argument Workhorses)** (Impact: 96.1)
  * `SetupQueryInfo_OMF` **(Many-Argument Workhorses)** (Impact: 82.1)
  * `s_SeqLoc2MaskedSubjRanges` **(Many-Argument Workhorses)** (Impact: 72.9)
  * `SetupSubjects_OMF` **(Many-Argument Workhorses)** (Impact: 53.5)
  * `CBlastQueryFilteredFrames::x_VerifyFrame` **(Compute Cores)** (Impact: 44.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 199 instances
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 630
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 321`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 49`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 232`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 45`, Immutability (const/readonly/final) `immutability_locks: 42`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.404
  * `Betweenness (structural):` 0.001774 | `Closeness (structural):` 0.06425
  * `Imports (Out-Degree: 10):` blast_options.hpp, blast_setup.h, blast_util.h, gencode_singleton.h, blast_setup.hpp, metareg.hpp, ncbiapp.hpp, ncbi_pch.hpp...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/algo/blast/api/remote_blast.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.107)
- **Top Global Matches:** file_cluster_4: 6.107, file_cluster_15: 8.402, file_cluster_11: 9.779
- **Magnitude:** 1510.12 | **LOC:** 2699 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **24**; blast radius 2.389; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Debt Markers (formerly Tech Debt) (96.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.4%)
- **Documentation Coverage:** 96.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ITERATE` **(Compute Cores)** (Impact: 37.5)
  * `CRemoteBlast::x_PollUntilDone` **(Many-Argument Workhorses)** (Impact: 34.2)
    * *Intent:* // not know how long it has been since the request was submitted. In // this case, we check the resu...
  * `CRemoteBlast::x_SearchErrors` **(Compute Cores)** (Impact: 29.3)
  * `ExtractBlast4Request` **(Compute Cores)** (Impact: 29.2)
  * `CRemoteBlast::GetResultSet` **(I/O & Config Routines)** (Impact: 23.8)
    * *Intent:* /// Submit the search and return the results. /// @return Search results.
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 158 instances
* *Manual Memory Allocation (weighted view):* 56
* *State Mutation (weighted view):* 536
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 350`, Structural Keywords (return/def/void/export) `structural_boundaries: 183`, Calls & Signatures With Arguments `args: 165`, Function Declarations `func_start: 125`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 220`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 72`
* *Architecture:* Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 16`, Immutability (const/readonly/final) `immutability_locks: 74`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.389
  * `Betweenness (structural):` 0.000652 | `Closeness (structural):` 0.017196
  * `Imports (Out-Degree: 8):` blast_options_builder.hpp, objmgr_query_data.hpp, remote_blast.hpp, search_strategy.hpp, ncbi_system.hpp, ncbitime.hpp, stream_utils.hpp, ncbi_pch.hpp...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `src/algo/blast/vdb/blastn_vdb_args.cpp` (CPP) | Magnitude: 33.0 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 81), State Mutation (state_mutation: 20), Manual Memory Allocation (memory_alloc: 18), Immutability (const/readonly/final) (immutability_locks: 7)
- `src/algo/blast/unit_tests/api/pssmenginefreqratios_unit_test.cpp` (CPP) | Magnitude: 41.06 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 64), Pointers & Addressing (pointers: 19), Variable Declarations (core_var_decl: 13), Imports & Includes (import: 12)
- `src/algo/blast/api/psibl2seq.cpp` (CPP) | Magnitude: 19.88 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Function Declarations (func_start: 6), Imports & Includes (import: 6), Calls & Signatures With Arguments (args: 5)
- `src/algo/blast/blastinput/magicblast_args.cpp` (CPP) | Magnitude: 62.98 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 129), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Manual Memory Allocation (memory_alloc: 17), State Mutation (state_mutation: 15)
- `src/algo/blast/blastinput/demo/blastinput_demo.cpp` (CPP) | Magnitude: 36.56 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Pointers & Addressing (pointers: 17), Calls & Signatures With Arguments (args: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/algo/blast/unit_tests/api/seqalign_cmp.cpp` (CPP) | Magnitude: 216.78 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 250), Structural Keywords (return/def/void/export) (structural_boundaries: 42), Pointers & Addressing (pointers: 41), Branches & Conditionals (branch: 39)
- `src/algo/blast/unit_tests/api/bl2seq_unit_test.cpp` (CPP) | Magnitude: 1078.86 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2378), Pointers & Addressing (pointers: 920), Calls & Signatures With Arguments (args: 354), Variable Declarations (core_var_decl: 329)
- `src/algo/blast/unit_tests/api/hspstream_unit_test.cpp` (CPP) | Magnitude: 100.92 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), Variable Declarations (core_var_decl: 55), snake_case Names (design_snake_case: 48), State Mutation (state_mutation: 40)
- `src/algo/blast/unit_tests/api/stat_unit_test.cpp` (CPP) | Magnitude: 14.44 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 11), Imports & Includes (import: 5)
- `src/algo/blast/composition_adjustment/compo_heap.c` (C) | Magnitude: 311.06 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 219), Pointers & Addressing (pointers: 139), State Mutation (state_mutation: 67), Branches & Conditionals (branch: 37)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `src/algo/blast/core/lookup_util.c` (C) | Magnitude: 128.3 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), State Mutation (state_mutation: 25), Branches & Conditionals (branch: 15), Pointers & Addressing (pointers: 14)
- `src/algo/blast/core/blast_seg.c` (C) | Magnitude: 906.9 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1697), State Mutation (state_mutation: 224), Pointers & Addressing (pointers: 212), Variable Declarations (core_var_decl: 107)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/algo/blast/gumbel_params/unit_test/general_score_matrix_unit_test.cpp` (CPP) | Magnitude: 27.74 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 7), Branches & Conditionals (branch: 5)
- `src/algo/blast/unit_tests/api/hspfilter_besthit_unit_test.cpp` (CPP) | Magnitude: 14.68 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 15), Pointers & Addressing (pointers: 12)
- `src/algo/blast/unit_tests/api/hspfilter_culling_unit_test.cpp` (CPP) | Magnitude: 14.78 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 15), Pointers & Addressing (pointers: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/algo/blast/unit_tests/api/queryinfo_unit_test.cpp` (CPP) | Magnitude: 28.34 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 116), Pointers & Addressing (pointers: 50), Variable Declarations (core_var_decl: 28), Calls & Signatures With Arguments (args: 23)
- `src/algo/blast/unit_tests/api/subj_ranges_unit_test.cpp` (CPP) | Magnitude: 18.44 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Pointers & Addressing (pointers: 19), Immutability (const/readonly/final) (immutability_locks: 18), Variable Declarations (core_var_decl: 15)
- `src/algo/blast/gumbel_params/sls_alp.hpp` (CPP) | Magnitude: 36.16 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 180), Pointers & Addressing (pointers: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Calls & Signatures With Arguments (args: 16)
- `src/algo/blast/unit_tests/api/msa2pssm_unit_test.cpp` (CPP) | Magnitude: 43.3 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Pointers & Addressing (pointers: 28), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 10)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `src/algo/blast/unit_tests/api/remote_blast_unit_test.cpp` -> Churn: **100.0%** | Cog Load: 31.8096% | Debt: 97.4176%
- `src/algo/blast/api/blast_node.cpp` -> Churn: **75.66%** | Cog Load: 45.4096% | Debt: 94.0652%
- `src/algo/blast/api/rps_aux.cpp` -> Churn: **75.66%** | Cog Load: 18.9907% | Debt: 98.8688%
- `src/algo/blast/core/blast_filter.c` -> Churn: **59.44%** | Cog Load: 58.9274% | Debt: 17.1636%
- `src/algo/blast/core/blast_nalookup.c` -> Churn: **52.48%** | Cog Load: 59.8054% | Debt: 11.168%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/algo/blast/core/blast_gapalign.c` -> **Grzegorz (Greg) Boratyn** (100.0% isolated ownership) | Magnitude: 6684.44
- `src/algo/blast/core/hspfilter_mapper.c` -> **Grzegorz (Greg) Boratyn** (100.0% isolated ownership) | Magnitude: 4648.92
- `src/algo/blast/core/blast_stat.c` -> **Christiam Camacho** (100.0% isolated ownership) | Magnitude: 4567.2
- `src/algo/blast/core/na_ungapped.c` -> **Amelia Fong** (100.0% isolated ownership) | Magnitude: 2419.7
- `src/algo/blast/blastinput/blast_args.cpp` -> **Grzegorz (Greg) Boratyn** (100.0% isolated ownership) | Magnitude: 2337.2

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/algo/blast/api/blast_aux.cpp` -> **Severity: 0.733** (Bridge: 0.0077 * Flux: 95.7129%)
- `src/algo/blast/core/blast_filter.c` -> **Severity: 0.485** (Bridge: 0.0049 * Flux: 100.0%)
- `src/algo/blast/core/blast_util.c` -> **Severity: 0.476** (Bridge: 0.0048 * Flux: 100.0%)
- `src/algo/blast/api/blast_aux_priv.cpp` -> **Severity: 0.452** (Bridge: 0.0045 * Flux: 99.913%)
- `src/algo/blast/api/split_query_cxx.cpp` -> **Severity: 0.407** (Bridge: 0.0041 * Flux: 99.8657%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/algo/blast/core/blast_util.c` -> **Severity: 11.73** (Embedded: 0.1325 * Error Risk: 88.5019%)
- `src/algo/blast/gumbel_params/njn_ioutil.hpp` -> **Severity: 9.37** (Embedded: 0.1343 * Error Risk: 69.7777%)
- `src/algo/blast/core/blast_stat.c` -> **Severity: 8.995** (Embedded: 0.1103 * Error Risk: 81.5744%)
- `src/algo/blast/core/blast_filter.c` -> **Severity: 8.658** (Embedded: 0.109 * Error Risk: 79.4694%)
- `src/algo/blast/core/blast_query_info.c` -> **Severity: 8.157** (Embedded: 0.1014 * Error Risk: 80.4124%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/algo/blast/gumbel_params/njn_ioutil.hpp` -> **Severity: 6939.0** (Blast Radius: 69.39 * Doc Risk: 100.0%)
- `src/algo/blast/gumbel_params/njn_ioutil.cpp` -> **Severity: 6106.7** (Blast Radius: 61.067 * Doc Risk: 100.0%)
- `src/algo/blast/core/blast_util.c` -> **Severity: 1970.148** (Blast Radius: 20.597 * Doc Risk: 95.6522%)
- `src/algo/blast/gumbel_params/sls_alp_data.hpp` -> **Severity: 1739.1** (Blast Radius: 17.391 * Doc Risk: 100.0%)
- `src/algo/blast/core/blast_program.c` -> **Severity: 1170.586** (Blast Radius: 12.542 * Doc Risk: 93.3333%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 250 literal sites + 1 sites through wrappers = 251
- **`memory_alloc`:** 2890 literal sites + 232 sites through wrappers = 3122

- `BlastSeqLocNew` (function, memory_alloc, primitive): 49 call sites in 14 files -- `src/algo/blast/core/blast_filter.c`
- `Blast_KarlinBlkNew` (function, memory_alloc, primitive): 28 call sites in 9 files -- `src/algo/blast/core/blast_stat.c`
- `Blast_HSPNew` (function, memory_alloc, primitive): 19 call sites in 8 files -- `src/algo/blast/core/blast_hits.c`
- `Blast_HitListNew` (function, memory_alloc, primitive): 13 call sites in 7 files -- `src/algo/blast/core/blast_hits.c`
- `BLAST_InitHitListNew` (function, memory_alloc, primitive): 8 call sites in 4 files -- `src/algo/blast/core/blast_extend.c`
- `BlastHSPCollectorInfoNew` (function, memory_alloc, primitive): 8 call sites in 5 files -- `src/algo/blast/core/hspfilter_collector.c`
- `HSPContainerNew` (function, memory_alloc, primitive): 8 call sites in 2 files -- `src/algo/blast/core/spliced_hits.c`
- `BlastEffectiveLengthsParametersNew` (function, memory_alloc, primitive): 6 call sites in 5 files -- `src/algo/blast/core/blast_parameters.c`
- `x_MakeStream` (function, memory_alloc, via BlastHSPCollectorInfoNew): 6 call sites in 1 files -- `src/algo/blast/unit_tests/api/traceback_unit_test.cpp`
- `BlastHSPMappingInfoNew` (function, memory_alloc, primitive): 5 call sites in 3 files -- `src/algo/blast/core/blast_hits.c`
- `HSPChainNew` (function, memory_alloc, primitive): 5 call sites in 2 files -- `src/algo/blast/core/spliced_hits.c`
- `SDustOptionsNew` (function, memory_alloc, primitive): 5 call sites in 3 files -- `src/algo/blast/core/blast_options.c`
*(+54 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 35573 call pairs -- scoped 16.6%, unique 8.9%, ambiguous 19.3%, external 55.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| cpp | 30926 | 14.0% | 7.1% | 22.2% | 56.6% |
| c | 4351 | 34.3% | 22.2% | 0.2% | 43.3% |
| perl | 233 | 25.8% | 0.0% | 0.0% | 74.2% |
| python | 41 | 17.1% | 0.0% | 0.0% | 82.9% |
| shell | 22 | 31.8% | 0.0% | 0.0% | 68.2% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 333 source files by call graph, 78 headers by include count, 368 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/algo/blast/dbindex/dbindex_factory.cpp` | 133 (+2 possible) | 603 | 526 |
| `src/algo/blast/api/blast_aux.cpp` | 57 | 137 | 135 |
| `src/algo/blast/core/blast_util.c` | 47 | 123 | 200 |
| `src/algo/blast/core/blast_program.c` | 43 | 128 | 270 |
| `src/algo/blast/api/query_data.cpp` | 42 | 79 | 70 |

| Header | Files that include it |
|---|---|
| `src/algo/blast/unit_tests/api/test_objmgr.hpp` | 40 |
| `src/algo/blast/api/blast_setup.hpp` | 33 |
| `src/algo/blast/api/blast_objmgr_priv.hpp` | 31 |
| `src/algo/blast/unit_tests/api/blast_test_util.hpp` | 19 |
| `src/app/blast/blast_app_util.hpp` | 18 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| openssl | 33 | 56 | 2 |
| coretext | 31 | 39 | 15 |
| glib | 2 | 3 | 2 |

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
