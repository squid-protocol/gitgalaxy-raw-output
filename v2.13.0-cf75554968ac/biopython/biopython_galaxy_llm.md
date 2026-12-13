# ARCHITECTURAL_BRIEF: biopython
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/biopython/biopython.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1138 analyzed artifact(s), 343914 LOC.
- **Load-bearing artifact:** `Bio/__init__.py` -- 149 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `Bio/PDB/__init__.py` -- pulls in 22 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `Bio/Align/_pairwisealigner.c` at magnitude 7550.34 (structural weight, not risk).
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
| Total Artifacts | 2414 |
| Analyzed Artifacts (Scanned) | 1138 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1276 |
| Total LOC | 343914 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 47.1% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5752 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0848 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 8.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.0636 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 48 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 531 | 321079 | 46.7% |
| PLAINTEXT | 420 | 19 | 36.9% |
| XML | 131 | 0 | 11.5% |
| C | 17 | 18503 | 1.5% |
| MARKDOWN | 12 | 0 | 1.1% |
| HTML | 11 | 2547 | 1.0% |
| JSON | 5 | 5 | 0.4% |
| YAML | 3 | 343 | 0.3% |
| SHELL | 2 | 73 | 0.2% |
| SQLITE | 2 | 717 | 0.2% |
| CSV | 2 | 610 | 0.2% |
| MAKEFILE | 1 | 15 | 0.1% |
| CSS | 1 | 3 | 0.1% |

## 4.1 SOURCE ENCODINGS
> 15 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 1122 |
| cp1252 | cp1252-fallback | 15 |
| utf-8 | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 53%, Large Core Modules (3) 12%, Parameter Forwarders Files 10%, Many-Argument Workhorses Files 6%, Large Core Modules 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 701 | 61.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 431 | 37.9% |
| Static: Minified & Vendor Opaque Mass | 6 | 0.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1276*

**Composition by Extension & Reason:**
- `.dtd`: 204x Excluded (Unsupported Extension: '.dtd')
- `.ent`: 83x Excluded (Unsupported Extension: '.ent')
- `.fastq`: 59x Excluded (Unsupported Extension: '.fastq')
- `no_extension`: 42x Unsupported Format (.undeterminable), 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 4x Unresolved Ambiguity (No Retainable Structure)
- `.exn`: 52x Excluded (Unsupported Extension: '.exn')
- `.xml`: 3x Excluded (Saturation: Line 30 exceeds 500 chars), 2x Excluded (Saturation: Line 49 exceeds 500 chars), 2x Excluded (Saturation: Line 50 exceeds 500 chars)
- `.fa`: 44x Excluded (Unsupported Extension: '.fa')
- `.ctl`: 42x Excluded (Unsupported Extension: '.ctl')
- `.png`: 39x Excluded (Explicitly Denied Extension: '.png')
- `.gb`: 38x Excluded (Unsupported Extension: '.gb')
- `.rst`: 36x Excluded (Unsupported Extension: '.rst'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.bb`: 29x Excluded (Unsupported Extension: '.bb')
- `.id`: 27x Excluded (Unsupported Extension: '.id')
- `.cif`: 19x Excluded (Unsupported Extension: '.cif')
- `.aln`: 18x Excluded (Unsupported Extension: '.aln')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 97.9 | 22.6 | 16.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 97.1 | 49.0 | 56.2 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 11.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 22.2 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 93.1 | 12.8 | 7.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 99.9 | 0.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 42.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 16.8 | 0.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.7 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 2.2 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 21.4 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 77.2 | 0.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 7179 | 364 | 12 | `Tests/test_Align_tabular.py` |
| cleanup | 2808 | 272 | 5 | `Tests/test_pairwise_aligner.py` |
| guards | 8207 | 401 | 16 | `Bio/Align/_pairwisealigner.c` |
| danger | 4645 | 401 | 12 | `Bio/Align/__init__.py` |
| concurrency | 330 | 112 | 0 | `Tests/test_GenBank.py` |
| connectivity | 8021 | 507 | 17 | `Tests/test_SeqIO.py` |
| io | 3863 | 297 | 7 | `Doc/cookbook/Restriction/Restriction.html` |
| crypto | 2 | 2 | 0 | `Bio/SeqIO/GfaIO.py` |
| ipc | 42 | 13 | 0 | `Bio/PDB/DSSP.py` |
| time | 43 | 22 | 0 | `Scripts/Performance/biosql_performance_read.py` |
| serialization | 51 | 21 | 0 | `Tests/test_SearchIO_model.py` |
| regex | 366 | 61 | 0 | `Bio/Phylo/PAML/_parse_codeml.py` |
| events | 11 | 4 | 0 | `Scripts/xbbtools/xbb_widget.py` |
| tests | 109618 | 205 | 36 | `Tests/test_Align_tabular.py` |
| docs | 7325 | 542 | 18 | `Bio/Restriction/Restriction.py` |
| debt | 1049 | 204 | 2 | `Bio/Restriction/Restriction.py` |
| mutation | 103380 | 536 | 258 | `Bio/Align/_pairwisealigner.c` |
| dead_code | 3118 | 326 | 7 | `Tests/test_seq.py` |
| credential | 63 | 7 | 0 | `Tests/test_Blast_parser.py` |
| threat | 17 | 4 | 0 | `Tests/test_SeqIO_SffIO.py` |
| ml_ai | 242 | 109 | 0 | `Bio/Cluster/cluster.c` |
| ui | 183 | 8 | 0 | `Tests/Rebase/bamii.htm` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `Doc/cookbook/Restriction/Restriction.html` (Hits: 297)
- `Bio/Blast/_writers.py` (Hits: 159)
- `Tests/test_GenBank.py` (Hits: 145)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`Bio/__init__.py`) — 149 inbound connections
2. **__init__.py** (`Bio/Align/__init__.py`) — 130 inbound connections
3. **Seq.py** (`Bio/Seq.py`) — 127 inbound connections
4. **SeqRecord.py** (`Bio/SeqRecord.py`) — 105 inbound connections
5. **_utils.py** (`Bio/_utils.py`) — 84 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **__init__.py** (`Bio/PDB/__init__.py`) — 22 outbound dependencies
2. **test_PDB_internal_coords.py** (`Tests/test_PDB_internal_coords.py`) — 18 outbound dependencies
3. **__init__.py** (`Bio/Align/__init__.py`) — 16 outbound dependencies
4. **common_BioSQL.py** (`Tests/common_BioSQL.py`) — 16 outbound dependencies
5. **run_tests.py** (`Tests/run_tests.py`) — 16 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_get_atom_radius` **(Compute Cores)** (@ `Bio/PDB/ResidueDepth.py`) -> Impact: **441.8** | LOC: 384
  * *Intent:* # Table 2: Resname/Aname to Atom Type # MSMS uses an awk/gawk pattern matching strategy that we cannot replicate # We will take advantage of our parse...
- `read_PIC` **(Many-Argument Workhorses)** (@ `Bio/PDB/PICIO.py`) -> Impact: **405.5** | LOC: 775
  * *Intent:* # @profile
- `clusterdistance` **(Many-Argument Workhorses)** (@ `Bio/Cluster/cluster.c`) -> Impact: **325.3** | LOC: 376
  * *Intent:* /* ******************************************************************** */
- `svd` **(Many-Argument Workhorses)** (@ `Bio/Cluster/cluster.c`) -> Impact: **318.1** | LOC: 483
  * *Intent:* /* ********************************************************************* */
- `AlignmentCounts_new` **(Many-Argument Workhorses)** (@ `Bio/Align/_alignmentcounts.c`) -> Impact: **296.1** | LOC: 483
- `somworker` **(Many-Argument Workhorses)** (@ `Bio/Cluster/cluster.c`) -> Impact: **215.6** | LOC: 202
  * *Intent:* /* ******************************************************************* */
- `_write_SCAD` **(Many-Argument Workhorses)** (@ `Bio/PDB/internal_coords.py`) -> Impact: **208.5** | LOC: 250
  * *Intent:* """Write self to file fp as OpenSCAD data matrices. See `OpenSCAD <https://www.openscad.org>`_. Works with :func:`.write_SCAD` and embedded OpenSCAD r...
- `check_reading_psl_34_001` **(Many-Argument Workhorses)** (@ `Tests/test_Align_psl.py`) -> Impact: **200.2** | LOC: 3375
  * *Intent:* """Check parsing psl_34_001.psl or pslx_34_001.pslx."""
- `check_reading_psl_34_005` **(Many-Argument Workhorses)** (@ `Tests/test_Align_psl.py`) -> Impact: **200.2** | LOC: 3374
  * *Intent:* """Check parsing psl_34_005.psl or pslx_34_005.pslx."""
- `write_nexus_data` **(Many-Argument Workhorses)** (@ `Bio/Nexus/Nexus.py`) -> Impact: **199.3** | LOC: 169

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `Tests` | 206 | 52792.34 | 12.64% | 0.0% |
| `Bio/Align` | 29 | 29258.48 | 56.06% | 29.02% |
| `Bio/PDB` | 44 | 16801.74 | 41.55% | 7.57% |
| `Bio/Cluster` | 4 | 9888.64 | 44.29% | 5.19% |
| `Bio/SeqIO` | 23 | 8718.36 | 39.36% | 46.0% |
| `Bio` | 9 | 6571.34 | 46.6% | 39.78% |
| `Bio/Phylo` | 15 | 6438.02 | 31.54% | 13.5% |
| `Bio/Nexus` | 6 | 4749.9 | 41.82% | 21.34% |
| `Bio/Graphics/GenomeDiagram` | 11 | 4615.06 | 37.43% | 11.16% |
| `Bio/Blast` | 5 | 4216.02 | 54.97% | 23.74% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/workflows/ci.yml` -> **100.0%** Exposure
- `BioSQL/BioSeqDatabase.py` -> **99.9995%** Exposure
- `Bio/ExPASy/__init__.py` -> **99.9925%** Exposure
- `Bio/SeqFeature.py` -> **99.9868%** Exposure
- `Bio/AlignIO/Interfaces.py` -> **99.9447%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `Bio/Affy/CelFile.py` -> **100.0%** Exposure
- `Bio/Align/__init__.py` -> **100.0%** Exposure
- `Bio/Align/a2m.py` -> **100.0%** Exposure
- `Bio/Align/analysis.py` -> **100.0%** Exposure
- `Bio/Align/bed.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `Tests/test_seq.py` -> **111** Orphaned Functions | **0** Duplicates
- `Tests/test_SearchIO_model.py` -> **102** Orphaned Functions | **2** Duplicates
- `Tests/test_GenBank.py` -> **94** Orphaned Functions | **0** Duplicates
- `Tests/test_pairwise_aligner.py` -> **68** Orphaned Functions | **10** Duplicates
- `Tests/test_Seq_objs.py` -> **68** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `Tests/test_Entrez_online.py` -> **77.196%** Exposure
- `Tests/test_Entrez.py` -> **47.6761%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `4` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `2564` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `Bio/Align/_pairwisealigner.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.454)
- **Top Global Matches:** file_cluster_4: 6.454, file_cluster_6: 7.497, file_cluster_16: 13.247
- **Magnitude:** 7550.34 | **LOC:** 7741 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.485; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.9%), Complexity Load (formerly Cognitive Load) (75.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PathGenerator_next_waterman_smith_beyer_global` **(Compute Cores)** (Impact: 107.7)
  * `PathGenerator_next_waterman_smith_beyer_local` **(Compute Cores)** (Impact: 105.7)
  * `Aligner_score` **(Many-Argument Workhorses)** (Impact: 85.8)
  * `Aligner_align` **(Many-Argument Workhorses)** (Impact: 85.8)
  * `PathGenerator_next_gotoh_global` **(Compute Cores)** (Impact: 75.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1303 instances
* *State Mutation (weighted view):* 4897
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1153`, Structural Keywords (return/def/void/export) `structural_boundaries: 943`, Calls & Signatures With Arguments `args: 506`, Function Declarations `func_start: 173`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 2291`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 314`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.485
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Python.h, _pairwisealigner.h, float.h, stdbool.h, _arraycore.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Bio/Cluster/cluster.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 9.405)
- **Top Global Matches:** file_cluster_3: 9.405, file_cluster_8: 15.475, file_cluster_6: 28.232
- **Magnitude:** 7494.44 | **LOC:** 5075 | **CtrlFlow:** 30.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 0.691; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (95.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `clusterdistance` **(Many-Argument Workhorses)** (Impact: 325.3)
    * *Intent:* /* ******************************************************************** */
  * `svd` **(Many-Argument Workhorses)** (Impact: 318.1)
    * *Intent:* /* ********************************************************************* */
  * `somworker` **(Many-Argument Workhorses)** (Impact: 215.6)
    * *Intent:* /* ******************************************************************* */
  * `kendall` **(Many-Argument Workhorses)** (Impact: 170.1)
    * *Intent:* /* ********************************************************************* */
  * `kmedians` **(Many-Argument Workhorses)** (Impact: 136.9)
    * *Intent:* /* ---------------------------------------------------------------------- */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1475 instances
* *State Mutation (weighted view):* 4479
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 838`, Structural Keywords (return/def/void/export) `structural_boundaries: 213`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 47`
* *Risk/State:* State Mutation `state_mutation: 1529`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 115`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.691
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000876
  * `Imports (Out-Degree: 1):` Python.h, cluster.h, float.h, limits.h, math.h, stdlib.h, string.h, time.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Bio/Align/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.943)
- **Top Global Matches:** file_cluster_6: 8.943, file_cluster_4: 9.554, file_cluster_12: 15.134
- **Magnitude:** 4364.82 | **LOC:** 4968 | **CtrlFlow:** 26.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **130** in-repo importer(s); it depends on **16**; blast radius 21.105; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.6%), Connectivity (formerly Api Exposure) (56.5%), Complexity Load (formerly Cognitive Load) (49.0%)
- **Documentation Coverage:** 25.3425% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_format_pretty` **(Many-Argument Workhorses)** (Impact: 121.9)
    * *Intent:* """Return default string representation (PRIVATE). Helper for self.format(). Arguments: - matrix - O...
  * `_get_row_cols_slice` **(Many-Argument Workhorses)** (Impact: 86.8)
  * `map` **(Many-Argument Workhorses)** (Impact: 76.3)
  * `from_alignments_with_same_reference` **(Many-Argument Workhorses)** (Impact: 56.1)
  * `counts` **(Many-Argument Workhorses)** (Impact: 51.4)
    * *Intent:* """Count the number of identities, mismatches, and gaps of an alignment. This method takes a single ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 872 instances
* *State Mutation (weighted view):* 2733
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 599`, Structural Keywords (return/def/void/export) `structural_boundaries: 348`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 86`, State Mutation `state_mutation: 989`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 54`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 203`, Documentation Blocks `doc: 83`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.105
  * `Betweenness (structural):` 0.004792 | `Closeness (structural):` 0.129662
  * `Imports (Out-Degree: 8):` Bio, Bio.Align, Bio.Data, Bio.Seq, Bio.SeqRecord, Bio._utils, abc, copy...
  * `Imported By (In-Degree: 130):` (Excluded from Brief to save tokens)

### `Bio/PDB/internal_coords.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.267)
- **Top Global Matches:** file_cluster_4: 8.267, file_cluster_12: 11.217, file_cluster_5: 12.009
- **Magnitude:** 3867.46 | **LOC:** 4942 | **CtrlFlow:** 26.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **11**; blast radius 1.742; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.3%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (48.5%)
- **Documentation Coverage:** 16.9231% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_write_SCAD` **(Many-Argument Workhorses)** (Impact: 208.5)
    * *Intent:* """Write self to file fp as OpenSCAD data matrices. See `OpenSCAD <https://www.openscad.org>`_. Work...
  * `_write_PIC` **(Many-Argument Workhorses)** (Impact: 103.6)
  * `_hedraDict2chain` **(Many-Argument Workhorses)** (Impact: 74.7)
  * `_cmp` **(Many-Argument Workhorses)** (Impact: 72.1)
    * *Intent:* # @profile """Comparison function ranking self vs. other. Priority is lower value, i.e. (CA, CB) giv...
  * `_create_edra` **(Many-Argument Workhorses)** (Impact: 70.6)
    * *Intent:* # @profile """Create IC_Chain and IC_Residue di/hedra for atom coordinates. AllBonds handled here. :...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 594 instances
* *State Mutation (weighted view):* 2063
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 581`, Structural Keywords (return/def/void/export) `structural_boundaries: 384`, Calls & Signatures With Arguments `args: 121`, Function Declarations `func_start: 121`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 88`, State Mutation `state_mutation: 875`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 36`, Public / Exported Surface `api: 72`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 87`, Documentation Blocks `doc: 157`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.742
  * `Betweenness (structural):` 0.000306 | `Closeness (structural):` 0.044992
  * `Imports (Out-Degree: 5):` Bio.Data.PDBData, Bio.PDB.Atom, Bio.PDB.Residue, Bio.PDB.ic_data, Bio.PDB.vectors, collections, copy, numbers...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `Bio/Align/bigbed.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.177)
- **Top Global Matches:** file_cluster_4: 5.177, file_cluster_6: 9.777, file_cluster_12: 11.344
- **Magnitude:** 2971.46 | **LOC:** 2244 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 1.432; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.1%), Complexity Load (formerly Cognitive Load) (83.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 91.129% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_extract_fields` **(Many-Argument Workhorses)** (Impact: 80.1)
  * `_search_index` **(Many-Argument Workhorses)** (Impact: 75.5)
    * *Intent:* # Supplemental Table 12: Binary BED-data format # chromId 4 bytes, unsigned # chromStart 4 bytes, un...
  * `_create_alignment` **(Many-Argument Workhorses)** (Impact: 72.4)
  * `rTreeFromChromRangeArray` **(Many-Argument Workhorses)** (Impact: 57.8)
  * `write_alignments` **(Many-Argument Workhorses)** (Impact: 50.9)
    * *Intent:* """Write alignments to the output file, and return the number of alignments. alignments - A list or ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 561 instances
* *State Mutation (weighted view):* 1877
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 334`, Structural Keywords (return/def/void/export) `structural_boundaries: 228`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 755`
* *Architecture:* File & Network I/O `io: 62`, Public / Exported Surface `api: 50`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.432
  * `Betweenness (structural):` 1.5e-05 | `Closeness (structural):` 0.054964
  * `Imports (Out-Degree: 4):` Bio.Align, Bio.Seq, Bio.SeqRecord, collections, copy, io, itertools, numpy...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `Bio/Nexus/Nexus.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.74)
- **Top Global Matches:** file_cluster_6: 8.74, file_cluster_4: 9.1, file_cluster_12: 14.861
- **Magnitude:** 2958.42 | **LOC:** 2134 | **CtrlFlow:** 36.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **13**; blast radius 1.018; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.4%), Debt Markers (formerly Tech Debt) (82.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 22.9508% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write_nexus_data` **(Many-Argument Workhorses)** (Impact: 199.3)
  * `append_sets` **(Many-Argument Workhorses)** (Impact: 121.4)
  * `_matrix` **(Many-Argument Workhorses)** (Impact: 75.5)
    * *Intent:* """Create a matrix for NEXUS object (PRIVATE)."""
  * `_format` **(Many-Argument Workhorses)** (Impact: 67.5)
    * *Intent:* # print options # we first need to test respectcase, then symbols (which depends on respectcase) # t...
  * `constant` **(Many-Argument Workhorses)** (Impact: 56.6)
    * *Intent:* """Return a list with all constant characters."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 446 instances
* *State Mutation (weighted view):* 1412
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 514`, Structural Keywords (return/def/void/export) `structural_boundaries: 250`, Calls & Signatures With Arguments `args: 88`, Function Declarations `func_start: 86`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 54`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 520`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 37`
* *Architecture:* File & Network I/O `io: 39`, Public / Exported Surface `api: 40`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Documentation Blocks `doc: 71`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.018
  * `Betweenness (structural):` 0.001008 | `Closeness (structural):` 0.056553
  * `Imports (Out-Degree: 8):` .cnexus, Bio, Bio.Data, Bio.Nexus.StandardData, Bio.Nexus.Trees, Bio.Seq, Bio._utils, copy...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `Tests/test_pairwise_aligner.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.239)
- **Top Global Matches:** file_cluster_15: 7.239, file_cluster_2: 7.941, file_cluster_11: 8.732
- **Magnitude:** 2526.88 | **LOC:** 22443 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.485; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (40.4%), Complexity Load (formerly Cognitive Load) (13.7%), Connectivity (formerly Api Exposure) (9.7%)
- **Documentation Coverage:** 98.0952% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_aligner_property_gapscores_deprecated` **(I/O & Config Routines)** (Impact: 33.5)
  * `test_aligner_array_errors` **(I/O & Config Routines)** (Impact: 13.9)
  * `test_gap_here_only_1` **(I/O & Config Routines)** (Impact: 9.2)
  * `test_gap_here_only_2` **(I/O & Config Routines)** (Impact: 9.2)
    * *Intent:* # Force a bad alignment. # # Forces a bad alignment by having a very expensive gap penalty # where o...
  * `test_gap_here_only_local_1` **(I/O & Config Routines)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 1797
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 428`, Calls & Signatures With Arguments `args: 105`, Function Declarations `func_start: 105`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 1725`, Duplicated Logic `duplicate_logic: 10`, Unreferenced Definitions `unreferenced_by_name: 68`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 128`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 14`, Test Assertions `test: 3750`, Resource Cleanup (close/free/dispose) `cleanup: 212`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.485
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` Bio, Bio.Align, Bio.Align.substitution_matrices, Bio.Seq, Bio.SeqRecord, array, numpy, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Tests/test_SeqIO.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.246)
- **Top Global Matches:** file_cluster_15: 8.246, file_cluster_2: 9.211, file_cluster_16: 9.303
- **Magnitude:** 2277.56 | **LOC:** 5912 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **13**; blast radius 0.915; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (82.9%), Guard Balance (formerly Safety Score) (58.6%), Complexity Load (formerly Cognitive Load) (21.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (13.4%)
- **Documentation Coverage:** 85.3107% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_simple_write_read` **(Many-Argument Workhorses)** (Impact: 128.9)
  * `perform_test` **(Many-Argument Workhorses)** (Impact: 106.4)
  * `compare_record` **(Many-Argument Workhorses)** (Impact: 25.1)
    * *Intent:* """Compare old SeqRecord to new SeqRecord."""
  * `test_empty_file` **(Type Conversions)** (Impact: 9.6)
    * *Intent:* """Check parsers can cope with an empty file."""
  * `get_mode` **(Defensive Guards)** (Impact: 8.0)
    * *Intent:* """Determine if file mode should be text ("t") or binary ("b") based on format."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 80 instances
* *State Mutation (weighted view):* 1224
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 280`, Calls & Signatures With Arguments `args: 177`, Function Declarations `func_start: 177`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 1064`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 27`, Public / Exported Surface `api: 182`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 32`, Test Assertions `test: 258`, Resource Cleanup (close/free/dispose) `cleanup: 31`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.915
  * `Betweenness (structural):` 6.5e-05 | `Closeness (structural):` 0.007466
  * `Imports (Out-Degree: 8):` Bio, Bio.Align, Bio.AlignIO, Bio.PDB.PDBExceptions, Bio.Seq, Bio.SeqRecord, contextlib, copy...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `Tests/test_Align_tabular.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.841)
- **Top Global Matches:** file_cluster_6: 9.841, file_cluster_8: 13.275, file_cluster_4: 15.554
- **Magnitude:** 2005.5 | **LOC:** 43593 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.485; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (23.4%), Connectivity (formerly Api Exposure) (5.9%), Complexity Load (formerly Cognitive Load) (3.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_m8CB` **(Many-Argument Workhorses)** (Impact: 57.8)
  * `test_m8CC` **(I/O & Config Routines)** (Impact: 49.4)
    * *Intent:* # Alignment file obtained by running # fasta36 -q -m 8CB seq/mgstm1.aa seq/prot_test.lseg # in the f...
  * `test_m8CB` **(I/O & Config Routines)** (Impact: 49.4)
    * *Intent:* # Alignment file obtained by running # fasta36 -m 8CB seq/mgstm1.nt seq/gst.nlib # in the fasta36 so...
  * `test_m8CC` **(I/O & Config Routines)** (Impact: 49.4)
    * *Intent:* # Alignment file obtained by running # fasta36 -m 8CC seq/mgstm1.nt seq/gst.nlib # in the fasta36 so...
  * `test_2226_tblastn_005` **(I/O & Config Routines)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 1116
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 99`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 1006`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 23`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Test Assertions `test: 19245`, Resource Cleanup (close/free/dispose) `cleanup: 36`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.485
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` Bio, Bio.Align, Bio.Seq, io, numpy, os, tempfile, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Bio/codonalign/codonseq.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.694)
- **Top Global Matches:** file_cluster_8: 6.694, file_cluster_6: 14.714, file_cluster_3: 23.038
- **Magnitude:** 1938.38 | **LOC:** 1320 | **CtrlFlow:** 33.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 0.641; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (53.3%)
- **Documentation Coverage:** 24.4898% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_count_diff_YN00` **(Many-Argument Workhorses)** (Impact: 129.6)
    * *Intent:* """Count differences between two codons (three-letter string; PRIVATE). The function will weighted m...
  * `_yn00` **(Many-Argument Workhorses)** (Impact: 65.8)
    * *Intent:* ################################################################# # private functions for YN00 metho...
  * `_count_diff_NG86` **(Many-Argument Workhorses)** (Impact: 61.0)
    * *Intent:* """Count differences between two codons, three-letter string (PRIVATE). The function will take multi...
  * `_q` **(Many-Argument Workhorses)** (Impact: 58.0)
    * *Intent:* """Q matrix for codon substitution (PRIVATE). Arguments: - i, j : three letter codon string - pi : e...
  * `_diff_codon` **(Many-Argument Workhorses)** (Impact: 52.1)
    * *Intent:* """Count number of different substitution types between two codons (PRIVATE). returns tuple (P0, P2,...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 321 instances
* *State Mutation (weighted view):* 987
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 283`, Structural Keywords (return/def/void/export) `structural_boundaries: 134`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 345`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 32`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.641
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002627
  * `Imports (Out-Degree: 4):` Bio.Data, Bio.Seq, Bio.SeqRecord, Bio._utils, collections, itertools, math, numpy...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `Bio/Align/analysis.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.105)
- **Top Global Matches:** file_cluster_8: 8.105, file_cluster_6: 16.988, file_cluster_3: 21.613
- **Magnitude:** 1929.6 | **LOC:** 1300 | **CtrlFlow:** 30.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 0.53; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (55.1%)
- **Documentation Coverage:** 17.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_count_diff_YN00` **(Many-Argument Workhorses)** (Impact: 104.0)
    * *Intent:* """Count differences between two codons (three-letter string; PRIVATE). The function will weighted m...
  * `_q` **(Many-Argument Workhorses)** (Impact: 58.0)
    * *Intent:* """Q matrix for codon substitution (PRIVATE). Arguments: - codon1, codon2 : three letter codon strin...
  * `calculate_dn_ds` **(Many-Argument Workhorses)** (Impact: 52.5)
    * *Intent:* """Calculate dN and dS of the given two sequences. Available methods: - NG86 - `Nei and Gojobori (19...
  * `_yn00` **(Many-Argument Workhorses)** (Impact: 51.2)
    * *Intent:* ################################################################# # private functions for YN00 metho...
  * `count_TV` **(Many-Argument Workhorses)** (Impact: 50.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 350 instances
* *State Mutation (weighted view):* 1099
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 274`, Structural Keywords (return/def/void/export) `structural_boundaries: 135`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, State Mutation `state_mutation: 399`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 28`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.53
  * `Betweenness (structural):` 1.3e-05 | `Closeness (structural):` 0.000876
  * `Imports (Out-Degree: 4):` Bio.Align, Bio.Data, Bio.Phylo.TreeConstruction, Bio._utils, collections, heapq, itertools, math...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Tests/test_Blast_parser.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.91)
- **Top Global Matches:** file_cluster_4: 8.91, file_cluster_15: 9.616, file_cluster_2: 10.789
- **Magnitude:** 1810.0 | **LOC:** 15168 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.485; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (30.8%), Connectivity (formerly Api Exposure) (9.2%), Complexity Load (formerly Cognitive Load) (5.8%)
- **Documentation Coverage:** 35.5263% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_xml_21500_blastn_001_record` **(Many-Argument Workhorses)** (Impact: 154.5)
  * `check_xml_21500_blastp_001_record` **(Many-Argument Workhorses)** (Impact: 93.5)
  * `check_xml_21500_tblastn_001_record` **(Many-Argument Workhorses)** (Impact: 70.0)
  * `check_xml_21500_psiblast_001_record` **(Many-Argument Workhorses)** (Impact: 65.6)
  * `check_xml_2222_blastx_001` **(Many-Argument Workhorses)** (Impact: 29.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 818
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 177`, Structural Keywords (return/def/void/export) `structural_boundaries: 472`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 76`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 728`, Unreferenced Definitions `unreferenced_by_name: 49`
* *Architecture:* File & Network I/O `io: 122`, Public / Exported Surface `api: 84`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 58`, Test Assertions `test: 5010`, Resource Cleanup (close/free/dispose) `cleanup: 136`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.485
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` Bio, Bio.SeqRecord, io, numpy, os, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Bio/Seq.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.761)
- **Top Global Matches:** file_cluster_12: 7.761, file_cluster_15: 8.221, file_cluster_16: 9.012
- **Magnitude:** 1784.14 | **LOC:** 3279 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **127** in-repo importer(s); it depends on **10**; blast radius 26.954; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (88.2%), Guard Balance (formerly Safety Score) (64.4%), Complexity Load (formerly Cognitive Load) (46.2%)
- **Documentation Coverage:** 15.1111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_translate_str` **(Many-Argument Workhorses)** (Impact: 88.0)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 56.1)
  * `__getitem__` **(Compute Cores)** (Impact: 51.6)
  * `count_overlap` **(Many-Argument Workhorses)** (Impact: 21.5)
    * *Intent:* """Return an overlapping count. Returns an integer, the number of occurrences of substring argument ...
  * `__add__` **(Defensive Guards)** (Impact: 18.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 219 instances
* *State Mutation (weighted view):* 693
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 301`, Structural Keywords (return/def/void/export) `structural_boundaries: 389`, Calls & Signatures With Arguments `args: 136`, Function Declarations `func_start: 136`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 255`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 93`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 178`, Documentation Blocks `doc: 116`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 26.954
  * `Betweenness (structural):` 0.00222 | `Closeness (structural):` 0.140485
  * `Imports (Out-Degree: 5):` Bio, Bio.Data, Bio.SeqRecord, Bio._utils, abc, collections, doctest, numbers...
  * `Imported By (In-Degree: 127):` (Excluded from Brief to save tokens)

### `Bio/Restriction/Restriction.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.034)
- **Top Global Matches:** file_cluster_12: 8.034, file_cluster_15: 8.775, file_cluster_16: 9.016
- **Magnitude:** 1631.12 | **LOC:** 2639 | **CtrlFlow:** 28.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 1.222; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.6%)
- **Documentation Coverage:** 2.027% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `elucidate` **(Compute Cores)** (Impact: 40.1)
    * *Intent:* """Return a string representing the recognition site and cuttings. Return a representation of the si...
  * `show_only_between` **(Many-Argument Workhorses)** (Impact: 23.3)
    * *Intent:* """Return only results from within start, end. Enzymes must cut inside start/end and may also cut ou...
  * `search` **(Defensive Guards)** (Impact: 21.5)
    * *Intent:* """Return a dic of cutting sites in the seq for the batch enzymes."""
  * `_drop` **(Stateful Encapsulated Methods)** (Impact: 18.3)
    * *Intent:* """Remove cuts that are outsite of the sequence (PRIVATE). For internal use only. Drop the site that...
  * `catalyse` **(Many-Argument Workhorses)** (Impact: 18.3)
    * *Intent:* """List the sequence fragments after cutting dna with enzyme. Return a tuple of dna as will be produ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 187 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 579
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 272`, Structural Keywords (return/def/void/export) `structural_boundaries: 425`, Calls & Signatures With Arguments `args: 166`, Function Declarations `func_start: 166`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 205`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 25`, Duplicated Logic `duplicate_logic: 21`
* *Architecture:* Public / Exported Surface `api: 148`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Documentation Blocks `doc: 185`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.222
  * `Betweenness (structural):` 6.1e-05 | `Closeness (structural):` 0.002802
  * `Imports (Out-Degree: 3):` Bio, Bio.Restriction.PrintFormat, Bio.Restriction.Restriction_Dictionary, Bio.Seq, itertools, re, string, warnings
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `Bio/Graphics/GenomeDiagram/_LinearDrawer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.724)
- **Top Global Matches:** file_cluster_4: 7.724, file_cluster_6: 11.348, file_cluster_12: 11.47
- **Magnitude:** 1619.78 | **LOC:** 1585 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 0.693; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (52.0%)
- **Documentation Coverage:** 6.9767% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `draw_cross_link` **(Many-Argument Workhorses)** (Impact: 129.8)
    * *Intent:* """Draw cross-link between two features."""
  * `draw_scale` **(Many-Argument Workhorses)** (Impact: 53.3)
    * *Intent:* """Draw scale. Argument: - track Track object Returns a tuple of (list of elements in the scale, lis...
  * `get_feature_sigil` **(Many-Argument Workhorses)** (Impact: 45.5)
    * *Intent:* """Get feature sigil. Arguments: - feature Feature object - x0 Start X coordinate on diagram - x1 En...
  * `draw_tick` **(Many-Argument Workhorses)** (Impact: 40.1)
    * *Intent:* """Draw tick. Arguments: - tickpos Int, position of the tick on the sequence - ctr Float, Y co-ord o...
  * `draw_greytrack` **(Many-Argument Workhorses)** (Impact: 28.1)
    * *Intent:* """Draw greytrack. Arguments: - track Track object Put in a grey background to the current track in ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 307 instances
* *State Mutation (weighted view):* 1037
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 184`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 423`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 26`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.693
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.003408
  * `Imports (Out-Degree: 3):` ._AbstractDrawer, ._FeatureSet, ._GraphSet, math, reportlab.graphics.shapes, reportlab.lib
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Tests/test_Align_psl.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.368)
- **Top Global Matches:** file_cluster_6: 8.368, file_cluster_4: 10.325, file_cluster_15: 16.932
- **Magnitude:** 1617.18 | **LOC:** 13780 | **CtrlFlow:** 4.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.485; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (34.0%), Connectivity (formerly Api Exposure) (7.3%), Complexity Load (formerly Cognitive Load) (7.0%)
- **Documentation Coverage:** 11.1111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_reading_psl_34_001` **(Many-Argument Workhorses)** (Impact: 200.2)
    * *Intent:* """Check parsing psl_34_001.psl or pslx_34_001.pslx."""
  * `check_reading_psl_34_005` **(Many-Argument Workhorses)** (Impact: 200.2)
    * *Intent:* """Check parsing psl_34_005.psl or pslx_34_005.pslx."""
  * `check_reading_psl_34_004` **(Many-Argument Workhorses)** (Impact: 173.4)
    * *Intent:* """Check parsing psl_34_004.psl or pslx_34_004.pslx."""
  * `check_reading_psl_35_001` **(Many-Argument Workhorses)** (Impact: 61.3)
    * *Intent:* """Check parsing psl_35_001.psl or pslx_35_001.pslx."""
  * `check_reading_psl_34_003` **(Many-Argument Workhorses)** (Impact: 30.5)
    * *Intent:* """Check parsing psl_34_003.psl or pslx_34_003.pslx."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 134 instances
* *State Mutation (weighted view):* 625
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 337`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 357`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* File & Network I/O `io: 41`, Public / Exported Surface `api: 31`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 25`, Test Assertions `test: 3049`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.485
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` Bio, Bio.Align, Bio.Seq, Bio.SeqFeature, Bio.SeqRecord, io, numpy, tempfile...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Bio/Graphics/GenomeDiagram/_CircularDrawer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.175)
- **Top Global Matches:** file_cluster_6: 6.175, file_cluster_4: 9.746, file_cluster_8: 16.228
- **Magnitude:** 1577.12 | **LOC:** 1732 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 0.693; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (49.7%)
- **Documentation Coverage:** 25.5814% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_draw_arc_arrow` **(Many-Argument Workhorses)** (Impact: 88.7)
  * `get_feature_sigil` **(Many-Argument Workhorses)** (Impact: 55.4)
    * *Intent:* """Return graphics for feature, and any required label for it. Arguments: - feature Feature object -...
  * `draw_scale` **(Many-Argument Workhorses)** (Impact: 52.9)
    * *Intent:* """Return list of elements in the scale and list of their labels. Arguments: - track Track object ""...
  * `_draw_sigil_jaggy` **(Many-Argument Workhorses)** (Impact: 47.0)
  * `draw_cross_link` **(Many-Argument Workhorses)** (Impact: 46.1)
    * *Intent:* """Draw a cross-link between features."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 274 instances
* *State Mutation (weighted view):* 962
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 162`, Structural Keywords (return/def/void/export) `structural_boundaries: 109`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 414`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 28`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.693
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.003408
  * `Imports (Out-Degree: 3):` ._AbstractDrawer, ._FeatureSet, ._GraphSet, math, reportlab.graphics.shapes, reportlab.lib
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Bio/GenBank/Scanner.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.201)
- **Top Global Matches:** file_cluster_8: 5.201, file_cluster_6: 13.713, file_cluster_4: 22.602
- **Magnitude:** 1492.92 | **LOC:** 1930 | **CtrlFlow:** 29.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 0.884; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.5%), Complexity Load (formerly Cognitive Load) (59.4%)
- **Documentation Coverage:** 36.9565% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_feed_header_lines` **(Many-Argument Workhorses)** (Impact: 150.7)
    * *Intent:* # Following dictionary maps GenBank lines to the associated # consumer methods - the special cases l...
  * `_feed_first_line` **(Many-Argument Workhorses)** (Impact: 130.8)
    * *Intent:* """Scan over and parse GenBank LOCUS line (PRIVATE). This must cope with several variants, primarily...
  * `_feed_header_lines` **(Many-Argument Workhorses)** (Impact: 62.4)
  * `parse_feature` **(Many-Argument Workhorses)** (Impact: 52.8)
  * `parse_features` **(Many-Argument Workhorses)** (Impact: 42.4)
    * *Intent:* """Return list of tuples for the features (if present). Each feature is returned as a tuple (key, lo...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 198 instances
* *State Mutation (weighted view):* 656
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 309`, Structural Keywords (return/def/void/export) `structural_boundaries: 135`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 260`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 9`, FIXME / HACK Markers `fragile_debt: 6`
* *Architecture:* File & Network I/O `io: 25`, Public / Exported Surface `api: 17`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 27`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.884
  * `Betweenness (structural):` 0.00071 | `Closeness (structural):` 0.059053
  * `Imports (Out-Degree: 6):` Bio, Bio.File, Bio.GenBank, Bio.GenBank.utils, Bio.Seq, Bio.SeqRecord, collections, re...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `Tests/test_GenBank.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.075)
- **Top Global Matches:** file_cluster_15: 7.075, file_cluster_12: 7.809, file_cluster_2: 7.945
- **Magnitude:** 1476.3 | **LOC:** 8642 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.485; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.5%), Connectivity (formerly Api Exposure) (10.4%), Complexity Load (formerly Cognitive Load) (8.3%)
- **Documentation Coverage:** 47.5728% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `perform_feature_parser_test` **(Many-Argument Workhorses)** (Impact: 24.7)
  * `perform_record_parser_test` **(Many-Argument Workhorses)** (Impact: 21.4)
  * `do_comparison` **(Compute Cores)** (Impact: 16.9)
    * *Intent:* """Compare two records to see if they are the same. This compares the two GenBank records line by li...
  * `test_topology_genbank` **(I/O & Config Routines)** (Impact: 11.6)
    * *Intent:* """Check GenBank LOCUS line parsing."""
  * `test_write_format` **(Compute Cores)** (Impact: 8.6)
    * *Intent:* """Test writing to the difference formats."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 839
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 335`, Calls & Signatures With Arguments `args: 103`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 781`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 94`
* *Architecture:* File & Network I/O `io: 145`, Public / Exported Surface `api: 110`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 60`, Test Assertions `test: 318`, Resource Cleanup (close/free/dispose) `cleanup: 112`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.485
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` Bio, Bio.Seq, Bio.SeqFeature, Bio.SeqRecord, datetime, io, os, sys...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Bio/pairwise2.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.211)
- **Top Global Matches:** file_cluster_6: 5.211, file_cluster_4: 10.885, file_cluster_8: 14.16
- **Magnitude:** 1436.24 | **LOC:** 1442 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 1.063; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (48.1%)
- **Documentation Coverage:** 14.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_recover_alignments` **(Many-Argument Workhorses)** (Impact: 136.1)
  * `_make_score_matrix_fast` **(Many-Argument Workhorses)** (Impact: 111.3)
  * `_make_score_matrix_generic` **(Many-Argument Workhorses)** (Impact: 98.7)
  * `_align` **(Many-Argument Workhorses)** (Impact: 60.0)
  * `_find_gap_open` **(Many-Argument Workhorses)** (Impact: 50.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 239 instances
* *State Mutation (weighted view):* 757
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 162`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 279`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 10`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 29`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.063
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.002627
  * `Imports (Out-Degree: 3):` .cpairwise2, Bio, Bio.Align, Bio._utils, collections, warnings
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `Bio/Align/sam.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 21.337)
- **Top Global Matches:** file_cluster_1: 21.337, file_cluster_3: 28.778, file_cluster_8: 50.218
- **Magnitude:** 1403.12 | **LOC:** 766 | **CtrlFlow:** 28.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.485; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (93.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.3%)
- **Documentation Coverage:** 28.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_read_next_alignment` **(Many-Argument Workhorses)** (Impact: 160.7)
  * `format_alignment` **(Many-Argument Workhorses)** (Impact: 154.7)
    * *Intent:* """Return a string with a single alignment formatted as one SAM line."""
  * `write_header` **(Many-Argument Workhorses)** (Impact: 43.0)
    * *Intent:* """Write the SAM header."""
  * `_read_header` **(Stateful Encapsulated Methods)** (Impact: 42.8)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.5)
    * *Intent:* """Create an AlignmentWriter object. Arguments: - md - If True, calculate the MD tag from the alignm...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 318 instances
* *State Mutation (weighted view):* 982
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 194`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 346`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 4`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.485
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` Bio.Align, Bio.Seq, Bio.SeqRecord, copy, itertools, numpy
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Bio/PDB/PICIO.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.962)
- **Top Global Matches:** file_cluster_8: 8.962, file_cluster_6: 12.305, file_cluster_4: 20.475
- **Magnitude:** 1373.84 | **LOC:** 1120 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **15**; blast radius 0.556; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (57.6%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read_PIC` **(Many-Argument Workhorses)** (Impact: 405.5)
    * *Intent:* # @profile
  * `write_PIC` **(Many-Argument Workhorses)** (Impact: 62.5)
  * `dihedra_check` **(Compute Cores)** (Impact: 58.7)
    * *Intent:* """Look for required dihedra in residue, generate defaults if set."""
  * `default_dihedron` **(Many-Argument Workhorses)** (Impact: 53.7)
    * *Intent:* """Create Dihedron based on same residue class dihedra in ref database. Adds Dihedron to current Cha...
  * `default_hedron` **(Many-Argument Workhorses)** (Impact: 30.5)
    * *Intent:* """Create Hedron based on same re_class hedra in ref database. Adds Hedron to current Chain.internal...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 170 instances
* *State Mutation (weighted view):* 551
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 197`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 211`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 17`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 18`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.556
  * `Betweenness (structural):` 6.4e-05 | `Closeness (structural):` 0.001751
  * `Imports (Out-Degree: 10):` Bio, Bio.Data.PDBData, Bio.File, Bio.PDB.PDBExceptions, Bio.PDB.Residue, Bio.PDB.Structure, Bio.PDB.StructureBuilder, Bio.PDB.ic_data...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `Bio/Entrez/Parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.138)
- **Top Global Matches:** file_cluster_12: 7.138, file_cluster_4: 9.007, file_cluster_15: 9.714
- **Magnitude:** 1370.12 | **LOC:** 1166 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 1.942; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (68.8%)
- **Documentation Coverage:** 4.0404% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `elementDecl` **(Many-Argument Workhorses)** (Impact: 63.7)
    * *Intent:* """Call a call-back function for each element declaration in a DTD. This is used for each element de...
  * `startElementHandler` **(Many-Argument Workhorses)** (Impact: 60.3)
    * *Intent:* """Handle start of an XML element."""
  * `parse` **(Defensive Guards)** (Impact: 26.8)
    * *Intent:* """Set up the parser and let it read the XML results."""
  * `parse_xsd` **(Defensive Guards)** (Impact: 26.6)
    * *Intent:* """Parse an XSD file."""
  * `read` **(Defensive Guards)** (Impact: 18.0)
    * *Intent:* """Set up the parser and let it read the XML results."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 242 instances
* *State Mutation (weighted view):* 805
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 160`, Structural Keywords (return/def/void/export) `structural_boundaries: 194`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 321`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* File & Network I/O `io: 22`, Public / Exported Surface `api: 46`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 67`, Documentation Blocks `doc: 70`, Immutability (const/readonly/final) `immutability_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.942
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.006812
  * `Imports (Out-Degree: 2):` Bio, collections, io, os, platform, urllib.parse, urllib.request, warnings...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `Bio/Nexus/Trees.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.829)
- **Top Global Matches:** file_cluster_6: 6.829, file_cluster_4: 9.039, file_cluster_12: 16.045
- **Magnitude:** 1368.96 | **LOC:** 996 | **CtrlFlow:** 34.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 2.111; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (47.6%)
- **Documentation Coverage:** 10.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `to_string` **(Many-Argument Workhorses)** (Impact: 103.9)
  * `is_compatible` **(Many-Argument Workhorses)** (Impact: 54.3)
    * *Intent:* """Compare branches with support>threshold for compatibility. result = is_compatible(self,tree2,thre...
  * `root_with_outgroup` **(Compute Cores)** (Impact: 50.7)
    * *Intent:* """Define a tree's root with a reference group outgroup."""
  * `_parse` **(Many-Argument Workhorses)** (Impact: 43.0)
    * *Intent:* """Parse (a,b,c...)[[[xx]:]yy] into subcomponents and travels down recursively (PRIVATE)."""
  * `consensus` **(Many-Argument Workhorses)** (Impact: 39.9)
    * *Intent:* """Compute a majority rule consensus tree of all clades with relative frequency>=threshold from a li...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 193 instances
* *State Mutation (weighted view):* 603
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 226`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 217`, Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 36`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 45`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.111
  * `Betweenness (structural):` 0.000426 | `Closeness (structural):` 0.048731
  * `Imports (Out-Degree: 1):` .Nodes, random, re, sys
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `Bio/Blast/_parser.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.512)
- **Top Global Matches:** file_cluster_16: 7.512, file_cluster_12: 8.574, file_cluster_15: 9.366
- **Magnitude:** 1340.84 | **LOC:** 1227 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 0.566; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (74.9%), Guard Balance (formerly Safety Score) (68.6%), Connectivity (formerly Api Exposure) (27.5%)
- **Documentation Coverage:** 96.4187% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_end_hsp` **(Defensive Guards)** (Impact: 40.2)
  * `_startElementHandler` **(Many-Argument Workhorses)** (Impact: 28.6)
    * *Intent:* """Found XML start tag. Arguments: - name -- name of the tag - attributes -- tag attributes """...
  * `_end_query_frame` **(Stateful Encapsulated Methods)** (Impact: 14.8)
  * `_end_hit_frame` **(Stateful Encapsulated Methods)** (Impact: 14.6)
  * `__repr__` **(Defensive Guards)** (Impact: 9.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 100 instances
* *State Mutation (weighted view):* 635
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 388`, Calls & Signatures With Arguments `args: 188`, Function Declarations `func_start: 188`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 435`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 174`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 137`, Documentation Blocks `doc: 14`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.566
  * `Betweenness (structural):` 1.3e-05 | `Closeness (structural):` 0.001168
  * `Imports (Out-Degree: 6):` Bio, Bio.Align, Bio.Blast, Bio.Seq, Bio.SeqFeature, Bio.SeqRecord, collections, html...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `Tests/test_PDB_PSEA.py` (PYTHON) | Magnitude: 60.6 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 107), Structural Keywords (return/def/void/export) (structural_boundaries: 32), State Mutation (state_mutation: 20), Test Assertions (test: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `Tests/test_Phylo_matplotlib.py` (PYTHON) | Magnitude: 40.74 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Variable Declarations (core_var_decl: 26), snake_case Names (design_snake_case: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 17)
- `Bio/KEGG/Gene/__init__.py` (PYTHON) | Magnitude: 141.5 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), State Mutation (state_mutation: 41), Variable Declarations (core_var_decl: 24), snake_case Names (design_snake_case: 24)
- `Bio/codonalign/codonalignment.py` (PYTHON) | Magnitude: 601.92 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 317), State Mutation (state_mutation: 132), Variable Declarations (core_var_decl: 92), Branches & Conditionals (branch: 91)
- `Bio/PopGen/GenePop/__init__.py` (PYTHON) | Magnitude: 247.74 | Delta: **0.134** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 118), State Mutation (state_mutation: 60), Branches & Conditionals (branch: 33), Variable Declarations (core_var_decl: 27)
- `Bio/PDB/__init__.py` (PYTHON) | Magnitude: 16.02 | Delta: **0.22** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 83), Imports & Includes (import: 40), Space Indentation (indent_spaces: 9), Defensive Checks (assert/try/guards) (safety: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `Tests/test_SCOP_Astral.py` (PYTHON) | Magnitude: 27.54 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Test Assertions (test: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 11), State Mutation (state_mutation: 10)
- `Tests/test_Enzyme.py` (PYTHON) | Magnitude: 47.44 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 111), Test Assertions (test: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 26), State Mutation (state_mutation: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `Tests/test_Pathway.py` (PYTHON) | Magnitude: 74.68 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 171), Test Assertions (test: 69), State Mutation (state_mutation: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 23)
- `Tests/test_ExPASy_offline.py` (PYTHON) | Magnitude: 6.9 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 6), File & Network I/O (io: 3), State Mutation (state_mutation: 3)
- `Tests/test_align_substitution_matrices.py` (PYTHON) | Magnitude: 342.6 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2324), Test Assertions (test: 2160), State Mutation (state_mutation: 108), Variable Declarations (core_var_decl: 82)
- `Tests/test_Align_bigmaf.py` (PYTHON) | Magnitude: 890.46 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9877), Test Assertions (test: 4449), State Mutation (state_mutation: 636), Variable Declarations (core_var_decl: 428)
- `Bio/GenBank/utils.py` (PYTHON) | Magnitude: 22.52 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Public / Exported Surface (api: 5), State Mutation (state_mutation: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `Bio/Graphics/Comparative.py` (PYTHON) | Magnitude: 107.2 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 81), State Mutation (state_mutation: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Variable Declarations (core_var_decl: 18)
- `Bio/Graphics/GenomeDiagram/_CrossLink.py` (PYTHON) | Magnitude: 53.84 | Delta: **0.139** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Defensive Checks (assert/try/guards) (safety: 16), State Mutation (state_mutation: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `Tests/test_Align_exonerate.py` (PYTHON) | Magnitude: 1101.68 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5374), Test Assertions (test: 2461), Variable Declarations (core_var_decl: 565), snake_case Names (design_snake_case: 565)
- `Tests/test_PDB_QCPSuperimposer.py` (PYTHON) | Magnitude: 76.06 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 124), Variable Declarations (core_var_decl: 51), snake_case Names (design_snake_case: 51), Test Assertions (test: 39)
- `Tests/requires_internet.py` (PYTHON) | Magnitude: 12.24 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Defensive Checks (assert/try/guards) (safety: 4), State Mutation (state_mutation: 3)
- `Tests/test_SearchIO_exonerate.py` (PYTHON) | Magnitude: 446.96 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2377), Test Assertions (test: 1316), Variable Declarations (core_var_decl: 148), State Mutation (state_mutation: 144)
- `Tests/test_PDB_Superimposer.py` (PYTHON) | Magnitude: 36.6 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `Bio/SeqFeature.py` (PYTHON) | Magnitude: 994.94 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 738), Structural Keywords (return/def/void/export) (structural_boundaries: 288), Variable Declarations (core_var_decl: 151), snake_case Names (design_snake_case: 150)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `Bio/UniProt/__init__.py` (PYTHON) | Magnitude: 96.18 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Branches & Conditionals (branch: 16), State Mutation (state_mutation: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `Bio/AlignIO/MafIO.py` (PYTHON) | Magnitude: 586.14 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 475), State Mutation (state_mutation: 120), Variable Declarations (core_var_decl: 106), snake_case Names (design_snake_case: 105)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `Bio/Phylo/CDAO.py` (PYTHON) | Magnitude: 17.66 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6)
- `Bio/PDB/NACCESS.py` (PYTHON) | Magnitude: 219.98 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 129), State Mutation (state_mutation: 62), Variable Declarations (core_var_decl: 55), snake_case Names (design_snake_case: 55)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `Tests/search_tests_common.py` (PYTHON) | Magnitude: 139.08 | Delta: **0.166** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 88), Variable Declarations (core_var_decl: 26), snake_case Names (design_snake_case: 26), State Mutation (state_mutation: 23)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `.github/deploy_docs.sh` -> Churn: **100.0%** | Cog Load: 28.0003% | Debt: 84.1131%
- `.github/workflows/ci.yml` -> Churn: **77.4%** | Cog Load: 7.1194% | Debt: 100.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `Bio/Align/__init__.py` -> **Peter J. A. Cock** (100.0% isolated ownership) | Magnitude: 4364.82
- `Bio/PDB/internal_coords.py` -> **Peter J. A. Cock** (100.0% isolated ownership) | Magnitude: 3867.46
- `Tests/test_SeqIO.py` -> **mdehoon** (100.0% isolated ownership) | Magnitude: 2277.56
- `Bio/Nexus/Trees.py` -> **Peter J. A. Cock** (100.0% isolated ownership) | Magnitude: 1368.96
- `Bio/codonalign/__init__.py` -> **Peter J. A. Cock** (100.0% isolated ownership) | Magnitude: 1136.36

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `Bio/SeqIO/__init__.py` -> **Severity: 1.104** (Bridge: 0.0111 * Flux: 99.8959%)
- `Bio/SeqRecord.py` -> **Severity: 0.885** (Bridge: 0.0089 * Flux: 100.0%)
- `Bio/Align/__init__.py` -> **Severity: 0.479** (Bridge: 0.0048 * Flux: 100.0%)
- `Bio/AlignIO/__init__.py` -> **Severity: 0.409** (Bridge: 0.0041 * Flux: 99.9993%)
- `Bio/SeqIO/PdbIO.py` -> **Severity: 0.331** (Bridge: 0.0033 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `Bio/_utils.py` -> **Severity: 12.316** (Embedded: 0.1539 * Error Risk: 80.0%)
- `Bio/Align/__init__.py` -> **Severity: 11.611** (Embedded: 0.1297 * Error Risk: 89.5518%)
- `Bio/__init__.py` -> **Severity: 11.372** (Embedded: 0.1958 * Error Risk: 58.0716%)
- `Bio/SeqRecord.py` -> **Severity: 9.896** (Embedded: 0.1338 * Error Risk: 73.9684%)
- `Bio/Seq.py` -> **Severity: 9.044** (Embedded: 0.1405 * Error Risk: 64.3764%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `Bio/Data/IUPACData.py` -> **Severity: 1709.7** (Blast Radius: 17.097 * Doc Risk: 100.0%)
- `Bio/SeqRecord.py` -> **Severity: 811.936** (Blast Radius: 23.989 * Doc Risk: 33.8462%)
- `Bio/Align/__init__.py` -> **Severity: 534.853** (Blast Radius: 21.105 * Doc Risk: 25.3425%)
- `Bio/Seq.py` -> **Severity: 407.305** (Blast Radius: 26.954 * Doc Risk: 15.1111%)
- `Tests/requires_internet.py` -> **Severity: 296.5** (Blast Radius: 2.965 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 38025 call pairs -- scoped 28.7%, unique 0.0%, ambiguous 20.7%, external 50.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 36573 | 29.1% | 0.0% | 21.5% | 49.4% |
| c | 1433 | 18.5% | 0.0% | 0.0% | 81.5% |
| shell | 18 | 0.0% | 0.0% | 0.0% | 100.0% |
| html | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 500 source files by call graph, 3 headers by include count, 635 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `Bio/Seq.py` | 355 (+37 possible) | 1746 | 1289 |
| `Bio/SeqRecord.py` | 89 (+34 possible) | 190 | 64 |
| `Bio/_utils.py` | 82 | 0 | 0 |
| `Bio/bgzf.py` | 78 (+141 possible) | 328 | 418 |
| `Bio/Align/__init__.py` | 75 (+63 possible) | 375 | 260 |

| Header | Files that include it |
|---|---|
| `Bio/Align/substitution_matrices/_arraycore.h` | 3 |
| `Bio/Align/_pairwisealigner.h` | 2 |
| `Bio/Cluster/cluster.h` | 2 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| numpy | 101 | 110 | 0 |
| reportlab | 25 | 58 | 0 |
| scipy | 6 | 14 | 0 |
| PIL | 5 | 5 | 0 |
| Image | 2 | 2 | 0 |
| com | 2 | 2 | 0 |
| igraph | 2 | 2 | 0 |
| matplotlib | 2 | 3 | 0 |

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
