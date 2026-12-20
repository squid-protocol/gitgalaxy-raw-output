# ARCHITECTURAL_BRIEF: rdkit
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/rdkit/rdkit.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2396 analyzed artifact(s), 514920 LOC.
- **Load-bearing artifact:** `Code/GraphMol/RDKitBase.h` -- 432 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `Code/MinimalLib/common.h` -- pulls in 51 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `Code/GraphMol/Wrap/rough_test.py` at magnitude 5366.08 (structural weight, not risk).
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
| Total Artifacts | 6141 |
| Analyzed Artifacts (Scanned) | 2396 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 3745 |
| Total LOC | 514920 |
| Volatility Index | 0.004 |
| % Scanned of codebase = | 39.0% |
| Dominant Lang | CPP |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4556 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0799 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 10.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.3392 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 81 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| CPP | 1311 | 401056 | 54.7% |
| PYTHON | 520 | 72670 | 21.7% |
| PLAINTEXT | 281 | 0 | 11.7% |
| JAVA | 53 | 8280 | 2.2% |
| MARKDOWN | 43 | 0 | 1.8% |
| CSV | 40 | 3422 | 1.7% |
| POSTGRESQL | 25 | 4000 | 1.0% |
| C | 20 | 8741 | 0.8% |
| CSHARP | 17 | 1087 | 0.7% |
| JSON | 15 | 276 | 0.6% |
| MAKEFILE | 13 | 441 | 0.5% |
| SQLITE | 9 | 143 | 0.4% |
| HTML | 7 | 866 | 0.3% |
| POWERSHELL | 7 | 5929 | 0.3% |
| XML | 7 | 0 | 0.3% |
| YAML | 6 | 372 | 0.3% |
| YACC | 6 | 2712 | 0.3% |
| SHELL | 5 | 112 | 0.2% |
| JAVASCRIPT | 4 | 4528 | 0.2% |
| M4 | 3 | 62 | 0.1% |
| FORTRAN | 2 | 183 | 0.1% |
| DB2_SQL | 1 | 8 | 0.0% |
| CSS | 1 | 32 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 2 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 2381 |
| utf-8 | bom | 13 |
| cp1252 | cp1252-fallback | 2 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 21%, Large Core Modules (3) 18%, Declarative / Non-Code 11%, Parameter Forwarders Files 11%, Many-Argument Workhorses Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 2068 | 86.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 324 | 13.5% |
| Static: Minified & Vendor Opaque Mass | 4 | 0.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 3745*

**Composition by Extension & Reason:**
- `.sdf`: 743x Excluded (Unsupported Extension: '.sdf'), 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.mol`: 561x Excluded (Unsupported Extension: '.mol'), 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.mrv`: 412x Excluded (Unsupported Extension: '.mrv')
- `.cxsmi`: 357x Excluded (Unsupported Extension: '.cxsmi')
- `.rst`: 271x Excluded (Unsupported Extension: '.rst')
- `.png`: 243x Excluded (Explicitly Denied Extension: '.png')
- `no_extension`: 69x Unsupported Format (.undeterminable), 57x Excluded: Neighborhood Micro-Mass Limit Exceeded, 19x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cdx`: 119x Excluded (Unsupported Extension: '.CDX'), 7x Excluded (Unsupported Extension: '.cdx')
- `.i`: 101x Unsupported Format (.undeterminable)
- `.xyz`: 91x Excluded (Unsupported Extension: '.xyz')
- `.cdxml`: 5x Zero-Density Threshold (LOC: 208, Signals: 0), 4x Zero-Density Threshold (LOC: 124, Signals: 0), 2x Zero-Density Threshold (LOC: 98, Signals: 0)
- `.smi`: 55x Excluded (Unsupported Extension: '.smi')
- `.pdb`: 48x Excluded (Unsupported Extension: '.pdb')
- `.rxn`: 22x Excluded (Unsupported Extension: '.rxn'), 21x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.pkl`: 42x Excluded (Unsupported Extension: '.pkl')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 98.4 | 28.1 | 17.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 96.8 | 45.4 | 53.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 26.9 | 8.6 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 18.2 | 2.3 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 9.5 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 56.0 | 85.2 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 1.7 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.5 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 94.6 | 3.4 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 70.9 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 10068 | 1010 | 10 | `Code/PgSQL/rdkit/sql/rdkit-91.sql` |
| cleanup | 2599 | 452 | 2 | `Code/MinimalLib/cffi_test.c` |
| guards | 36425 | 1492 | 39 | `Code/MinimalLib/cffi_test.c` |
| danger | 4459 | 701 | 5 | `Code/GraphMol/FileParsers/MolFileParser.cpp` |
| concurrency | 384 | 103 | 0 | `Code/GraphMol/DistGeomHelpers/Embedder.cpp` |
| connectivity | 7345 | 970 | 8 | `Code/GraphMol/Wrap/rough_test.py` |
| io | 1941 | 326 | 1 | `Code/GraphMol/MolDraw2D/catch_tests.cpp` |
| crypto | 2 | 2 | 0 | `rdkit/Chem/MolKey/MolKey.py` |
| ipc | 157 | 17 | 0 | `Code/GraphMol/molopstest.cpp` |
| time | 217 | 39 | 0 | `Regress/Scripts/timings.py` |
| serialization | 559 | 80 | 0 | `Code/MinimalLib/tests/tests.js` |
| regex | 504 | 78 | 0 | `Code/GraphMol/MolDraw2D/catch_tests.cpp` |
| events | 352 | 57 | 0 | `Regress/Scripts/timings.py` |
| tests | 33698 | 376 | 16 | `Code/GraphMol/molopstest.cpp` |
| docs | 5287 | 593 | 5 | `Code/GraphMol/MolOps.h` |
| debt | 2965 | 480 | 3 | `Code/GraphMol/MolDraw2D/test1.cpp` |
| mutation | 156858 | 1806 | 163 | `Code/GraphMol/test_data/CDXML/chemdraw_template5.cdxml` |
| dead_code | 6905 | 1085 | 8 | `Code/GraphMol/Wrap/rough_test.py` |
| credential | 15 | 8 | 0 | `Code/GraphMol/MolStandardize/Pipeline.h` |
| threat | 10 | 2 | 0 | `Code/DataStructs/Wrap/testFPB.py` |
| ml_ai | 213 | 95 | 0 | `Code/GraphMol/MolTransforms/MolTransforms.cpp` |
| ui | 215 | 19 | 0 | `rdkit/sping/SVG/pidSVG.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.134**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `Code/GraphMol/MolDraw2D/catch_tests.cpp` (Hits: 307)
- `Code/GraphMol/Wrap/rough_test.py` (Hits: 148)
- `Code/GraphMol/MolDraw2D/test1.cpp` (Hits: 134)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **RDKitBase.h** (`Code/GraphMol/RDKitBase.h`) — 432 inbound connections
2. **ROMol.h** (`Code/GraphMol/ROMol.h`) — 402 inbound connections
3. **export.h** (`External/GA/util/export.h`) — 396 inbound connections
4. **ROMol.cpp** (`Code/GraphMol/ROMol.cpp`) — 320 inbound connections
5. **RDProps.h** (`Code/RDGeneral/RDProps.h`) — 281 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **common.h** (`Code/MinimalLib/common.h`) — 51 outbound dependencies
2. **adapter.cpp** (`Code/PgSQL/rdkit/adapter.cpp`) — 43 outbound dependencies
3. **cffiwrapper.cpp** (`Code/MinimalLib/cffiwrapper.cpp`) — 40 outbound dependencies
4. **MolFileParser.cpp** (`Code/GraphMol/FileParsers/MolFileParser.cpp`) — 34 outbound dependencies
5. **Embedder.cpp** (`Code/GraphMol/DistGeomHelpers/Embedder.cpp`) — 32 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `parseFragment` **(Many-Argument Workhorses)** (@ `External/ChemDraw/fragment.cpp`) -> Impact: **2299.7** | LOC: 973
- `MMFFMolProperties::setMMFFHeavyAtomType` **(Many-Argument Workhorses)** (@ `Code/GraphMol/ForceFieldHelpers/MMFF/AtomTyper.cpp`) -> Impact: **934.4** | LOC: 1575
  * *Intent:* // sets the MMFF atomType for a heavy atom
- `EmbeddedFrag::matchToTemplate` **(Many-Argument Workhorses)** (@ `Code/GraphMol/Depictor/EmbeddedFrag.cpp`) -> Impact: **613.5** | LOC: 1704
- `getTPSAAtomContribs` **(Many-Argument Workhorses)** (@ `Code/GraphMol/Descriptors/MolSurf.cpp`) -> Impact: **586.9** | LOC: 244
- `mmffValidationSuite` **(Many-Argument Workhorses)** (@ `Code/ForceField/MMFF/testMMFFForceField.cpp`) -> Impact: **560.1** | LOC: 1191
- `GenerateFP` **(Many-Argument Workhorses)** (@ `Code/GraphMol/Fingerprints/MACCS.cpp`) -> Impact: **495.4** | LOC: 625
- `addAtomChargeFlags` **(Many-Argument Workhorses)** (@ `Code/GraphMol/ForceFieldHelpers/UFF/AtomTyper.cpp`) -> Impact: **435.3** | LOC: 386
  * *Intent:* // ---------------------------------------------------------------
- `parseNode` **(Many-Argument Workhorses)** (@ `External/ChemDraw/node.cpp`) -> Impact: **356.7** | LOC: 289
- `parse_fragment` **(Many-Argument Workhorses)** (@ `Code/GraphMol/FileParsers/CDXMLParser.cpp`) -> Impact: **336.1** | LOC: 353
- `AddMol` **(Many-Argument Workhorses)** (@ `rdkit/Chem/Draw/MolDrawing.py`) -> Impact: **329.2** | LOC: 238

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `Code/GraphMol` | 99 | 36383.3 | 32.43% | 21.52% |
| `Code/GraphMol/FileParsers` | 75 | 24124.62 | 34.42% | 22.94% |
| `rdkit/Chem` | 71 | 14254.82 | 44.73% | 51.53% |
| `Code/GraphMol/MolDraw2D` | 54 | 12183.54 | 30.79% | 35.31% |
| `Code/GraphMol/SmilesParse` | 26 | 11441.72 | 33.32% | 12.9% |
| `Code/GraphMol/Wrap` | 56 | 9401.9 | 17.22% | 26.72% |
| `Code/GraphMol/Descriptors` | 70 | 8347.36 | 25.81% | 18.73% |
| `Code/GraphMol/Fingerprints` | 29 | 6100.48 | 26.6% | 28.44% |
| `Code/GraphMol/MolStandardize` | 27 | 5818.06 | 25.63% | 20.66% |
| `Code/PgSQL/rdkit` | 21 | 5715.1 | 33.16% | 17.66% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `Code/Features/Feature.h` -> **100.0%** Exposure
- `Code/GraphMol/CIPLabeler/Edge.cpp` -> **100.0%** Exposure
- `Code/GraphMol/CIPLabeler/Node.cpp` -> **100.0%** Exposure
- `rdkit/Chem/FragmentMatcher.py` -> **100.0%** Exposure
- `Code/Demos/boost/smartPtrsAndIters/test.py` -> **99.9999%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `Code/DataManip/MetricMatrixCalc/testMatCalc.cpp` -> **100.0%** Exposure
- `Code/DataStructs/DiscreteDistMat.cpp` -> **100.0%** Exposure
- `Code/DataStructs/SparseIntVect.h` -> **100.0%** Exposure
- `Code/DataStructs/Utils.cpp` -> **100.0%** Exposure
- `Code/DataStructs/base64.cpp` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `Code/GraphMol/Wrap/rough_test.py` -> **288** Orphaned Functions | **8** Duplicates
- `Code/GraphMol/MarvinParse/MarvinDefs.cpp` -> **135** Orphaned Functions | **0** Duplicates
- `Code/MinimalLib/minilib.cpp` -> **101** Orphaned Functions | **0** Duplicates
- `Code/PgSQL/rdkit/adapter.cpp` -> **89** Orphaned Functions | **0** Duplicates
- `Code/GraphMol/AtomIterators.cpp` -> **77** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `18` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `12363` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `Code/GraphMol/Wrap/rough_test.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.751)
- **Top Global Matches:** file_cluster_15: 7.751, file_cluster_12: 8.068, file_cluster_16: 9.248
- **Magnitude:** 5366.08 | **LOC:** 8717 | **CtrlFlow:** 6.6% | **Authorship Centralization:** 28.6%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **22**; blast radius 0.144; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (94.6%), Complexity Load (formerly Cognitive Load) (78.6%)
- **Documentation Coverage:** 90.8824% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test25SDMolSupplier` **(I/O & Config Routines)** (Impact: 32.2)
  * `test88QueryAtoms` **(Type Conversions)** (Impact: 27.7)
  * `testContextManagers` **(Compute Cores)** (Impact: 26.5)
  * `testBondSetStereoAllHalogens` **(Compute Cores)** (Impact: 23.7)
    * *Intent:* # can't get much more brutal than this test from itertools import combinations, permutations halogen...
  * `test7Atom` **(Compute Cores)** (Impact: 21.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Amplified Cascading Flux:* 607 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 12
* *State Mutation (weighted view):* 3368
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 425`, Structural Keywords (return/def/void/export) `structural_boundaries: 650`, Calls & Signatures With Arguments `args: 367`, Function Declarations `func_start: 341`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, Process Exit, Eval & Shell Execution `high_risk_execution: 17`, State Mutation `state_mutation: 2154`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 288`
* *Architecture:* File & Network I/O `io: 148`, Public / Exported Surface `api: 337`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 66`, Documentation Blocks `doc: 32`, Test Assertions `test: 2239`, Resource Cleanup (close/free/dispose) `cleanup: 128`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.144
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` contextlib, copy, datetime, doctest, gc, gzip, importlib.util, io...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Code/GraphMol/Chirality.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.671)
- **Top Global Matches:** file_cluster_8: 5.671, file_cluster_6: 15.841, file_cluster_3: 21.013
- **Magnitude:** 3857.22 | **LOC:** 3958 | **CtrlFlow:** 36.8% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **55** in-repo importer(s); it depends on **19**; blast radius 0.48; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.6%), Guard Balance (formerly Safety Score) (68.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (31.9%)
- **Documentation Coverage:** 98.7179% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assignNontetrahedralChiralTypeFrom3D` **(Many-Argument Workhorses)** (Impact: 237.5)
    * *Intent:* // The tolerance here is pretty high in order to accomodate things coming from // the dgeom code As ...
  * `legacyStereoPerception` **(Many-Argument Workhorses)** (Impact: 220.1)
    * *Intent:* */
  * `atomChiralTypeFromBondDirPseudo3D` **(Many-Argument Workhorses)** (Impact: 184.9)
  * `updateDoubleBondNeighbors` **(Many-Argument Workhorses)** (Impact: 137.8)
  * `assignChiralTypesFrom3D` **(Many-Argument Workhorses)** (Impact: 96.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 398 instances
* *State Mutation (weighted view):* 1216
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 900`, Structural Keywords (return/def/void/export) `structural_boundaries: 338`, Calls & Signatures With Arguments `args: 148`, Function Declarations `func_start: 78`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 420`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 179`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.48
  * `Betweenness (structural):` 0.000382 | `Closeness (structural):` 0.075678
  * `Imports (Out-Degree: 31):` Chirality.h, point.h, Atropisomers.h, QueryOps.h, RDKitBase.h, new_canon.h, Invariant.h, RDLog.h...
  * `Imported By (In-Degree: 55):` (Excluded from Brief to save tokens)

### `Code/GraphMol/ForceFieldHelpers/MMFF/AtomTyper.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.586)
- **Top Global Matches:** file_cluster_6: 6.586, file_cluster_4: 11.328, file_cluster_8: 14.738
- **Magnitude:** 3616.68 | **LOC:** 3731 | **CtrlFlow:** 39.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **9**; blast radius 0.205; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MMFFMolProperties::setMMFFHeavyAtomType` **(Many-Argument Workhorses)** (Impact: 934.4)
    * *Intent:* // sets the MMFF atomType for a heavy atom
  * `MMFFMolProperties::getMMFFTorsionEmpiricalRuleParams` **(Many-Argument Workhorses)** (Impact: 205.4)
    * *Intent:* // empirical rule to compute torsional parameters if // tabulated parameters could not be found // t...
  * `MMFFMolProperties::computeMMFFCharges` **(Many-Argument Workhorses)** (Impact: 168.0)
    * *Intent:* // populates the MMFFMolProperties object with MMFF // formal and partial charges
  * `getMMFFAngleBendEmpiricalRuleParams` **(Many-Argument Workhorses)** (Impact: 147.9)
    * *Intent:* // empirical rule to compute angle bending parameters if // tabulated parameters could not be found....
  * `MMFFMolProperties::setMMFFHydrogenType` **(Compute Cores)** (Impact: 98.8)
    * *Intent:* // finds the MMFF atomType for a hydrogen atom
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 467 instances
* *State Mutation (weighted view):* 1441
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 732`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 507`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 237`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.205
  * `Betweenness (structural):` 7.3e-05 | `Closeness (structural):` 0.004625
  * `Imports (Out-Degree: 21):` AtomTyper.h, Nonbonded.h, MolOps.h, QueryOps.h, RDKitBase.h, Invariant.h, RDLog.h, dynamic_bitset.hpp...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `Code/GraphMol/FileParsers/MolFileParser.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.578)
- **Top Global Matches:** file_cluster_8: 5.578, file_cluster_6: 12.992, file_cluster_4: 21.745
- **Magnitude:** 3514.68 | **LOC:** 3779 | **CtrlFlow:** 28.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **34**; blast radius 0.173; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.9%), Guard Balance (formerly Safety Score) (62.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ParseV3000AtomProps` **(Many-Argument Workhorses)** (Impact: 270.9)
  * `ParseMolBlockProperties` **(Many-Argument Workhorses)** (Impact: 234.5)
  * `ParseV3000CTAB` **(Many-Argument Workhorses)** (Impact: 219.9)
  * `ParseV3000BondBlock` **(Many-Argument Workhorses)** (Impact: 175.9)
  * `ParseMolFileAtomLine` **(Many-Argument Workhorses)** (Impact: 169.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 13 instances
* *Amplified Cascading Flux:* 347 instances
* *Manual Memory Allocation (weighted view):* 24
* *State Mutation (weighted view):* 1093
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 773`, Structural Keywords (return/def/void/export) `structural_boundaries: 174`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 59`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 399`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 137`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 72`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.173
  * `Betweenness (structural):` 0.000415 | `Closeness (structural):` 0.017712
  * `Imports (Out-Degree: 44):` FileParserUtils.h, FileParsers.h, Atropisomers.h, Chirality.h, MolFileStereochem.h, GenericGroups.h, QueryOps.h, RDKitQueries.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Code/GraphMol/MolDraw2D/DrawMol.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.254)
- **Top Global Matches:** file_cluster_6: 7.254, file_cluster_8: 10.543, file_cluster_4: 14.723
- **Magnitude:** 3391.34 | **LOC:** 4077 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **23**; blast radius 0.215; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.4%), Guard Balance (formerly Safety Score) (71.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DrawMol::getAtomSymbol` **(Many-Argument Workhorses)** (Impact: 110.8)
    * *Intent:* // ****************************************************************************
  * `DrawMol::makeQueryBond` **(Many-Argument Workhorses)** (Impact: 59.1)
    * *Intent:* // ****************************************************************************
  * `DrawMol::transformAll` **(Many-Argument Workhorses)** (Impact: 58.0)
    * *Intent:* // ****************************************************************************
  * `DrawMol::getAtomOrientation` **(Compute Cores)** (Impact: 57.1)
    * *Intent:* // ****************************************************************************
  * `DrawMol::bondNonRing` **(Many-Argument Workhorses)** (Impact: 51.5)
    * *Intent:* // **************************************************************************** // bond is not in a ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 485 instances
* *Manual Memory Allocation (weighted view):* 32
* *State Mutation (weighted view):* 1614
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 725`, Structural Keywords (return/def/void/export) `structural_boundaries: 378`, Calls & Signatures With Arguments `args: 121`, Function Declarations `func_start: 106`
* *Risk/State:* State Mutation `state_mutation: 644`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 73`
* *Architecture:* Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Immutability (const/readonly/final) `immutability_locks: 239`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.215
  * `Betweenness (structural):` 0.000147 | `Closeness (structural):` 0.00815
  * `Imports (Out-Degree: 56):` Transform2D.h, Transform3D.h, Atropisomers.h, Chirality.h, RDDepictor.h, FileParserUtils.h, MolFileStereochem.h, MolSGroupParsing.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `Code/GraphMol/SmilesParse/CXSmilesOps.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.846)
- **Top Global Matches:** file_cluster_8: 11.846, file_cluster_3: 12.719, file_cluster_6: 24.377
- **Magnitude:** 2950.18 | **LOC:** 2650 | **CtrlFlow:** 37.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 0.144; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.4%), Guard Balance (formerly Safety Score) (65.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_it` **(Many-Argument Workhorses)** (Impact: 236.3)
  * `get_bond_config_block` **(Many-Argument Workhorses)** (Impact: 192.5)
  * `parse_polymer_sgroup` **(Many-Argument Workhorses)** (Impact: 108.5)
  * `parse_wedged_bonds` **(Many-Argument Workhorses)** (Impact: 98.3)
  * `get_ringbond_cistrans_block` **(Many-Argument Workhorses)** (Impact: 76.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 254 instances
* *State Mutation (weighted view):* 766
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 635`, Structural Keywords (return/def/void/export) `structural_boundaries: 369`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 54`
* *Risk/State:* State Mutation `state_mutation: 258`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Immutability (const/readonly/final) `immutability_locks: 119`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.144
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 33):` Atropisomers.h, Chirality.h, MolFileStereochem.h, LinkNode.h, RDKitBase.h, RDKitQueries.h, BoostEndInclude.h, BoostStartInclude.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `rdkit/Chem/fmcs/fmcs.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.153)
- **Top Global Matches:** file_cluster_4: 7.153, file_cluster_12: 9.538, file_cluster_15: 11.745
- **Magnitude:** 2636.78 | **LOC:** 2825 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 0.376; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.8%), Guard Balance (formerly Safety Score) (87.3%), Connectivity (formerly Api Exposure) (54.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Many-Argument Workhorses)** (Impact: 88.0)
  * `enumerate_subgraphs` **(Many-Argument Workhorses)** (Impact: 87.5)
    * *Intent:* ###### The engine of the entire system. Enumerate subgraphs and see if they match. #####
  * `fmcs` **(Many-Argument Workhorses)** (Impact: 76.7)
  * `check_completeRingsOnly` **(Many-Argument Workhorses)** (Impact: 49.1)
    * *Intent:* ### Check if there are any ring atoms; used in --complete-rings-only # This is (yet) another depth-f...
  * `compute_mcs` **(Many-Argument Workhorses)** (Impact: 42.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 451 instances
* *State Mutation (weighted view):* 1498
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 351`, Structural Keywords (return/def/void/export) `structural_boundaries: 292`, Calls & Signatures With Arguments `args: 108`, Function Declarations `func_start: 100`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 43`, State Mutation `state_mutation: 596`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* File & Network I/O `io: 21`, Public / Exported Surface `api: 94`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.376
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.000799
  * `Imports (Out-Degree: 1):` argparse, collections, copy, fractions, heapq, itertools, rdkit, re...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `Code/GraphMol/MarvinParse/MarvinDefs.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.583)
- **Top Global Matches:** file_cluster_4: 7.583, file_cluster_15: 10.132, file_cluster_11: 11.226
- **Magnitude:** 2369.84 | **LOC:** 4286 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 0.151; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.5%), Debt Markers (formerly Tech Debt) (85.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MarvinMolBase::parseAtomsAndBonds` **(Many-Argument Workhorses)** (Impact: 210.0)
  * `MarvinSuperatomSgroup::convertFromOneSuperAtom` **(I/O & Config Routines)** (Impact: 50.7)
  * `MarvinSuperatomSgroupExpanded::convertToOneSuperAtom` **(I/O & Config Routines)** (Impact: 48.9)
  * `MarvinMultipleSgroup::contractOneMultipleSgroup` **(I/O & Config Routines)** (Impact: 48.0)
  * `MarvinMultipleSgroup::expandOneMultipleSgroup` **(I/O & Config Routines)** (Impact: 38.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 6 instances
* *Amplified Cascading Flux:* 325 instances
* *Manual Memory Allocation (weighted view):* 18
* *State Mutation (weighted view):* 1057
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 539`, Structural Keywords (return/def/void/export) `structural_boundaries: 420`, Calls & Signatures With Arguments `args: 115`, Function Declarations `func_start: 169`
* *Risk/State:* State Mutation `state_mutation: 407`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 135`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Immutability (const/readonly/final) `immutability_locks: 133`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.151
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000899
  * `Imports (Out-Degree: 8):` MarvinDefs.h, BoostEndInclude.h, BoostStartInclude.h, RDLog.h, string.hpp
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `Code/GraphMol/FileParsers/SequenceParsers.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 11.511)
- **Top Global Matches:** file_cluster_3: 11.511, file_cluster_8: 13.06, file_cluster_6: 25.683
- **Magnitude:** 2360.18 | **LOC:** 1907 | **CtrlFlow:** 40.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **8**; blast radius 0.178; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CreateAminoAcid` **(Many-Argument Workhorses)** (Impact: 322.4)
    * *Intent:* // aa is a three letter PDB residue code
  * `LookupHELMPeptideMonomer` **(Compute Cores)** (Impact: 223.7)
  * `AASequenceToMol` **(Many-Argument Workhorses)** (Impact: 211.8)
  * `ParseHELM` **(Many-Argument Workhorses)** (Impact: 211.2)
  * `ParseHELMNucleic` **(Many-Argument Workhorses)** (Impact: 103.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 227 instances
* *State Mutation (weighted view):* 821
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 604`, Structural Keywords (return/def/void/export) `structural_boundaries: 145`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 367`, Commented-Out Code `dead_code: 1`
* *Architecture:* Imports & Includes `import: 8`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 37`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.178
  * `Betweenness (structural):` 1.7e-05 | `Closeness (structural):` 0.002398
  * `Imports (Out-Degree: 12):` GraphMol.h, MolOps.h, MonomerInfo.h, SequenceParsers.h, cstring, map, string, vector
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `Code/GraphMol/Depictor/EmbeddedFrag.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.05)
- **Top Global Matches:** file_cluster_6: 6.05, file_cluster_4: 10.622, file_cluster_8: 14.879
- **Magnitude:** 2342.28 | **LOC:** 2159 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 0.152; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.1%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (75.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `EmbeddedFrag::matchToTemplate` **(Many-Argument Workhorses)** (Impact: 613.5)
  * `checkStereoChemistry` **(Many-Argument Workhorses)** (Impact: 83.2)
    * *Intent:* // check if the stereochemistry of the template matches the stereochemistry of // the molecule
  * `EmbeddedFrag::randomSampleFlipsAndPermutations` **(Many-Argument Workhorses)** (Impact: 60.8)
  * `EmbeddedFrag::openAngles` **(Many-Argument Workhorses)** (Impact: 58.0)
  * `EmbeddedFrag::mergeWithCommon` **(Many-Argument Workhorses)** (Impact: 46.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 273 instances
* *State Mutation (weighted view):* 882
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 344`, Structural Keywords (return/def/void/export) `structural_boundaries: 371`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 53`
* *Risk/State:* State Mutation `state_mutation: 336`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 38`
* *Architecture:* Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 130`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.152
  * `Betweenness (structural):` 1.4e-05 | `Closeness (structural):` 0.011003
  * `Imports (Out-Degree: 24):` DepictUtils.h, EmbeddedFrag.h, Transform2D.h, point.h, Bond.h, MolOps.h, ROMol.h, RWMol.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Code/GraphMol/MolInteractionFields/MIFDescriptors.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.934)
- **Top Global Matches:** file_cluster_6: 6.934, file_cluster_8: 10.125, file_cluster_4: 14.62
- **Magnitude:** 2322.06 | **LOC:** 1983 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **14**; blast radius 0.163; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `HBond::findAcceptorsUnfixed` **(Many-Argument Workhorses)** (Impact: 160.9)
  * `HBond::findDonorsUnfixed` **(Many-Argument Workhorses)** (Impact: 157.8)
  * `HBond::findAcceptors` **(Many-Argument Workhorses)** (Impact: 114.8)
    * *Intent:* /* General structure of findAcceptors, findAcceptorsUnfixed, findDonors, * findDonorsUnfixed functio...
  * `CoulombDielectric::CoulombDielectric` **(Many-Argument Workhorses)** (Impact: 95.9)
  * `CoulombDielectric::CoulombDielectric` **(Many-Argument Workhorses)** (Impact: 87.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 373 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 1193
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 407`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 41`
* *Risk/State:* State Mutation `state_mutation: 447`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Immutability (const/readonly/final) `immutability_locks: 84`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.163
  * `Betweenness (structural):` 3.2e-05 | `Closeness (structural):` 0.000799
  * `Imports (Out-Degree: 30):` Nonbonded.h, Nonbonded.h, Params.h, UniformRealValueGrid3D.h, point.h, AtomTyper.h, RDKitBase.h, SmilesParse.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `Code/GraphMol/DistGeomHelpers/BoundsMatrixBuilder.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.259)
- **Top Global Matches:** file_cluster_6: 6.259, file_cluster_8: 11.721, file_cluster_4: 13.348
- **Magnitude:** 2231.16 | **LOC:** 2251 | **CtrlFlow:** 26.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **16**; blast radius 0.16; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.5%), Complexity Load (formerly Cognitive Load) (67.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_setChain14Bounds` **(Many-Argument Workhorses)** (Impact: 167.6)
  * `set13Bounds` **(Many-Argument Workhorses)** (Impact: 115.8)
  * `_setMacrocycleAllInSameRing14Bounds` **(Many-Argument Workhorses)** (Impact: 108.6)
  * `_setInRing14Bounds` **(Many-Argument Workhorses)** (Impact: 102.5)
  * `set14Bounds` **(Many-Argument Workhorses)** (Impact: 93.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 277 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 920
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 306`, Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 366`, Commented-Out Code `dead_code: 5`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 16`
* *Defense:* Documentation Blocks `doc: 15`, Immutability (const/readonly/final) `immutability_locks: 153`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.16
  * `Betweenness (structural):` 1.4e-05 | `Closeness (structural):` 0.001599
  * `Imports (Out-Degree: 26):` BoundsMatrixBuilder.h, BoundsMatrix.h, TriangleSmooth.h, BondStretch.h, Utils.h, Chirality.h, AtomTyper.h, RDKitBase.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `Scripts/patch_rdkit_docstrings/__init__.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.859)
- **Top Global Matches:** file_cluster_4: 7.859, file_cluster_6: 9.214, file_cluster_12: 13.61
- **Magnitude:** 2136.12 | **LOC:** 1580 | **CtrlFlow:** 36.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **17**; blast radius 0.327; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.4%), Connectivity (formerly Api Exposure) (62.2%), Complexity Load (formerly Cognitive Load) (43.2%)
- **Documentation Coverage:** 12.6126% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_no_arg` **(Many-Argument Workhorses)** (Impact: 162.3)
    * *Intent:* """Insert the appropriate python::args where needed based on the C++ method parameter names. Args: i...
  * `find_cpp_func_r` **(Many-Argument Workhorses)** (Impact: 88.3)
    * *Intent:* """Find the C++ function corresponding to this cursor. Args: cursor (Cursor): current cursor positio...
  * `find_func_name_r` **(Many-Argument Workhorses)** (Impact: 82.0)
    * *Intent:* """Find the Python function name connected to this cursor. Args: cursor (Cursor): current cursor pos...
  * `find_cpp_func_params_r` **(Many-Argument Workhorses)** (Impact: 75.9)
  * `parse_ast` **(Many-Argument Workhorses)** (Impact: 42.7)
    * *Intent:* """Parse AST file generated by clang++. Args: arg1_func_byclass_dict (dict): dict relating class nam...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 312 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 1034
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 288`, Structural Keywords (return/def/void/export) `structural_boundaries: 224`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 410`
* *Architecture:* File & Network I/O `io: 39`, Public / Exported Surface `api: 55`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 54`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.327
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000799
  * `Imports (Out-Degree: 1):` clang.cindex, glob, importlib, itertools, json, logging, multiprocessing, os...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `Code/GraphMol/MolPickler.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.148)
- **Top Global Matches:** file_cluster_6: 7.148, file_cluster_8: 11.018, file_cluster_4: 14.386
- **Magnitude:** 2082.82 | **LOC:** 2769 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **41** in-repo importer(s); it depends on **18**; blast radius 0.799; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.1%), Complexity Load (formerly Cognitive Load) (53.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MolPickler::_depickle` **(Many-Argument Workhorses)** (Impact: 187.7)
  * `buildBaseQuery` **(Many-Argument Workhorses)** (Impact: 134.4)
  * `MolPickler::_addAtomFromPickle` **(Many-Argument Workhorses)** (Impact: 104.3)
  * `MolPickler::_pickle` **(Many-Argument Workhorses)** (Impact: 72.1)
    * *Intent:* //-------------------------------------- // // Molecules // //--------------------------------------...
  * `MolPickler::_addBondFromPickle` **(Many-Argument Workhorses)** (Impact: 70.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 203 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 627
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 533`, Structural Keywords (return/def/void/export) `structural_boundaries: 216`, Calls & Signatures With Arguments `args: 103`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 221`, Commented-Out Code `dead_code: 8`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Test Assertions `test: 2`, Locks & Synchronization `sync_locks: 21`, Immutability (const/readonly/final) `immutability_locks: 192`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.799
  * `Betweenness (structural):` 0.001205 | `Closeness (structural):` 0.118617
  * `Imports (Out-Degree: 43):` DatastructsStreamOps.h, MolPickler.h, MonomerInfo.h, QueryOps.h, RDKitBase.h, RDKitQueries.h, StereoGroup.h, SubstanceGroup.h...
  * `Imported By (In-Degree: 41):` (Excluded from Brief to save tokens)

### `Code/GraphMol/MolDraw2D/catch_tests.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.206)
- **Top Global Matches:** file_cluster_15: 7.206, file_cluster_2: 8.734, file_cluster_16: 8.755
- **Magnitude:** 2046.84 | **LOC:** 11099 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **24**; blast radius 0.144; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (50.0%), Guard Balance (formerly Safety Score) (48.2%), Mutation Surface (formerly State Flux) (39.5%), Complexity Load (formerly Cognitive Load) (9.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TEST_CASE` **(Many-Argument Workhorses)** (Impact: 47.5)
  * `TEST_CASE` **(Many-Argument Workhorses)** (Impact: 40.5)
  * `TEST_CASE` **(Compute Cores)** (Impact: 23.2)
  * `TEST_CASE` **(Compute Cores)** (Impact: 20.2)
  * `TEST_CASE` **(Many-Argument Workhorses)** (Impact: 19.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 145 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 560
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 132`, Structural Keywords (return/def/void/export) `structural_boundaries: 556`, Calls & Signatures With Arguments `args: 501`, Function Declarations `func_start: 275`
* *Risk/State:* State Mutation `state_mutation: 270`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 9`
* *Architecture:* File & Network I/O `io: 307`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Test Assertions `test: 867`, Immutability (const/readonly/final) `immutability_locks: 97`, Resource Cleanup (close/free/dispose) `cleanup: 219`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.144
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 44):` point.h, CIPLabeler.h, Reaction.h, ReactionParser.h, Chirality.h, RDDepictor.h, FileParsers.h, PNGParser.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Code/GraphMol/molopstest.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.566)
- **Top Global Matches:** file_cluster_15: 8.566, file_cluster_4: 9.646, file_cluster_16: 9.745
- **Magnitude:** 1979.5 | **LOC:** 8008 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 80.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 0.144; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (81.5%), Guard Balance (formerly Safety Score) (40.7%), Complexity Load (formerly Cognitive Load) (29.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TEST_CASE` **(Compute Cores)** (Impact: 52.0)
  * `TEST_CASE` **(Compute Cores)** (Impact: 45.8)
  * `TEST_CASE` **(Compute Cores)** (Impact: 39.3)
  * `TEST_CASE` **(I/O & Config Routines)** (Impact: 32.8)
  * `TEST_CASE` **(I/O & Config Routines)** (Impact: 30.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 18 instances
* *Amplified Cascading Flux:* 188 instances
* *Manual Memory Allocation (weighted view):* 136
* *State Mutation (weighted view):* 1215
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 155`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 448`, Function Declarations `func_start: 122`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 839`, Commented-Out Code `dead_code: 7`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Test Assertions `test: 2479`, Immutability (const/readonly/final) `immutability_locks: 410`, Resource Cleanup (close/free/dispose) `cleanup: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.144
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 45):` Chirality.h, FileParsers.h, MolSupplier.h, MolWriters.h, QueryOps.h, RDKitBase.h, RDKitQueries.h, SmartsWrite.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Code/ForceField/MMFF/testMMFFForceField.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.57)
- **Top Global Matches:** file_cluster_4: 6.57, file_cluster_15: 8.456, file_cluster_16: 9.834
- **Magnitude:** 1793.82 | **LOC:** 1885 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **22**; blast radius 0.144; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mmffValidationSuite` **(Many-Argument Workhorses)** (Impact: 560.1)
  * `sortTorsionInstanceVec` **(Compute Cores)** (Impact: 16.7)
  * `sortAngleBendInstanceVec` **(Compute Cores)** (Impact: 13.1)
  * `sortStretchBendInstanceVec` **(Compute Cores)** (Impact: 13.1)
  * `sortOopBendInstanceVec` **(Compute Cores)** (Impact: 13.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 340 instances
* *Manual Memory Allocation (weighted view):* 34
* *State Mutation (weighted view):* 1069
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 289`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 19`
* *Risk/State:* State Mutation `state_mutation: 389`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 28`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.144
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 34):` AngleConstraints.h, DistanceConstraints.h, ForceField.h, Params.h, PositionConstraint.h, TorsionConstraint.h, Embedder.h, FileParsers.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Code/GraphMol/FileParsers/file_parsers_catch.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.021)
- **Top Global Matches:** file_cluster_15: 8.021, file_cluster_16: 9.537, file_cluster_2: 9.668
- **Magnitude:** 1659.56 | **LOC:** 8062 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **27**; blast radius 0.144; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (63.9%), Guard Balance (formerly Safety Score) (40.3%), Mutation Surface (formerly State Flux) (14.9%), Debt Markers (formerly Tech Debt) (8.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TEST_CASE` **(Many-Argument Workhorses)** (Impact: 54.0)
  * `TEST_CASE` **(Many-Argument Workhorses)** (Impact: 42.6)
  * `SECTION` **(Compute Cores)** (Impact: 31.9)
  * `check_roundtripped_properties` **(Type Conversions)** (Impact: 30.2)
  * `SECTION` **(I/O & Config Routines)** (Impact: 24.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 40 instances
* *Manual Memory Allocation (weighted view):* 30
* *State Mutation (weighted view):* 157
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 91`, Structural Keywords (return/def/void/export) `structural_boundaries: 411`, Calls & Signatures With Arguments `args: 371`, Function Declarations `func_start: 349`
* *Risk/State:* State Mutation `state_mutation: 77`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 16`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 103`, Documentation Blocks `doc: 1`, Test Assertions `test: 1421`, Immutability (const/readonly/final) `immutability_locks: 70`, Resource Cleanup (close/free/dispose) `cleanup: 55`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.144
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 57):` Chirality.h, RDDepictor.h, FileParsers.h, MolFileStereochem.h, MolSupplier.h, MolWriters.h, PNGParser.h, SequenceParsers.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Code/PgSQL/rdkit/adapter.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.847)
- **Top Global Matches:** file_cluster_12: 7.847, file_cluster_4: 9.505, file_cluster_7: 10.237
- **Magnitude:** 1654.16 | **LOC:** 2472 | **CtrlFlow:** 13.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **43**; blast radius 0.414; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.8%), Complexity Load (formerly Cognitive Load) (86.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `computeNMMolHash` **(Many-Argument Workhorses)** (Impact: 67.0)
  * `calcSparseStringDiceSml` **(Many-Argument Workhorses)** (Impact: 45.8)
  * `parseMolCTAB` **(Many-Argument Workhorses)** (Impact: 34.0)
  * `molcmp` **(Compute Cores)** (Impact: 32.8)
  * `ReactionSubstruct` **(Compute Cores)** (Impact: 29.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 238 instances
* *State Mutation (weighted view):* 810
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 239`, Structural Keywords (return/def/void/export) `structural_boundaries: 252`, Calls & Signatures With Arguments `args: 342`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 73`, State Mutation `state_mutation: 334`, Commented-Out Code `dead_code: 16`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 89`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 154`, Immutability (const/readonly/final) `immutability_locks: 81`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.414
  * `Betweenness (structural):` 0.000564 | `Closeness (structural):` 0.003237
  * `Imports (Out-Degree: 63):` AvalonTools.h, BitOps.h, SparseIntVect.h, Reaction.h, ReactionFingerprints.h, ReactionParser.h, ReactionPickler.h, ReactionUtils.h...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `Code/GraphMol/FMCS/Wrap/testFMCS.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.411)
- **Top Global Matches:** file_cluster_15: 6.411, file_cluster_16: 8.199, file_cluster_10: 8.548
- **Magnitude:** 1587.42 | **LOC:** 1322 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.144; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (96.6%), Complexity Load (formerly Cognitive Load) (94.7%), Guard Balance (formerly Safety Score) (78.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test4RingMatches` **(Many-Argument Workhorses)** (Impact: 49.9)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 24.5)
  * `test7Seed` **(Compute Cores)** (Impact: 23.1)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 19.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 275 instances
* *State Mutation (weighted view):* 922
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 147`, Structural Keywords (return/def/void/export) `structural_boundaries: 179`, Calls & Signatures With Arguments `args: 110`, Function Declarations `func_start: 100`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* State Mutation `state_mutation: 372`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 48`
* *Architecture:* Public / Exported Surface `api: 105`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Test Assertions `test: 191`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.144
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` rdkit, rdkit.Chem, sys, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Code/MinimalLib/cffi_test.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.922)
- **Top Global Matches:** file_cluster_4: 7.922, file_cluster_15: 8.578, file_cluster_16: 9.315
- **Magnitude:** 1544.3 | **LOC:** 4184 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 0.172; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Complexity Load (formerly Cognitive Load) (49.8%), Guard Balance (formerly Safety Score) (42.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (25.2%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_png_metadata` **(I/O & Config Routines)** (Impact: 63.5)
  * `find_wedged_bonds` **(Many-Argument Workhorses)** (Impact: 36.8)
  * `_get_coord_array` **(Many-Argument Workhorses)** (Impact: 23.4)
  * `test_get_mol_remove_hs` **(Defensive Guards)** (Impact: 20.2)
  * `extract_bond_coords` **(Many-Argument Workhorses)** (Impact: 16.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 18 instances
* *Amplified Cascading Flux:* 177 instances
* *Manual Memory Allocation (weighted view):* 6
* *State Mutation (weighted view):* 982
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 100`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 166`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 628`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 56`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 804`, Immutability (const/readonly/final) `immutability_locks: 68`, Resource Cleanup (close/free/dispose) `cleanup: 394`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.172
  * `Betweenness (structural):` 3.4e-05 | `Closeness (structural):` 0.001249
  * `Imports (Out-Degree: 2):` assert.h, cffiwrapper.h, fcntl.h, io.h, math.h, poll.h, stdio.h, stdlib.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `Code/GraphMol/Canon.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.347)
- **Top Global Matches:** file_cluster_8: 5.347, file_cluster_6: 14.683, file_cluster_3: 22.189
- **Magnitude:** 1518.68 | **LOC:** 1760 | **CtrlFlow:** 28.5% | **Authorship Centralization:** 88.9%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **12**; blast radius 0.18; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (93.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `canonicalizeFragment` **(Many-Argument Workhorses)** (Impact: 247.7)
  * `canonicalizeDoubleBond` **(Many-Argument Workhorses)** (Impact: 159.7)
    * *Intent:* // FIX: this may only be of interest from the SmilesWriter, should we // move it there? // //
  * `dfsBuildStack` **(Many-Argument Workhorses)** (Impact: 105.3)
  * `handleDirConflictsAcrossDoubleBond` **(Many-Argument Workhorses)** (Impact: 89.0)
  * `dfsFindCycles` **(Many-Argument Workhorses)** (Impact: 82.1)
    * *Intent:* // finds cycles
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 112 instances
* *State Mutation (weighted view):* 358
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 285`, Structural Keywords (return/def/void/export) `structural_boundaries: 172`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 26`
* *Risk/State:* State Mutation `state_mutation: 134`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 104`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.18
  * `Betweenness (structural):` 7.1e-05 | `Closeness (structural):` 0.023367
  * `Imports (Out-Degree: 24):` Canon.h, Chirality.h, RDKitBase.h, RDKitQueries.h, SmilesParseOps.h, new_canon.h, Exceptions.h, hash.hpp...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `Code/GraphMol/catch_chirality.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.091)
- **Top Global Matches:** file_cluster_15: 8.091, file_cluster_16: 9.877, file_cluster_13: 9.953
- **Magnitude:** 1500.68 | **LOC:** 6557 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.144; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (39.2%), Guard Balance (formerly Safety Score) (35.9%), Mutation Surface (formerly State Flux) (10.2%), Debt Markers (formerly Tech Debt) (9.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TEST_CASE` **(Compute Cores)** (Impact: 42.4)
  * `TEST_CASE` **(Compute Cores)** (Impact: 25.9)
  * `TEST_CASE` **(Compute Cores)** (Impact: 23.7)
  * `TEST_CASE` **(Many-Argument Workhorses)** (Impact: 23.1)
  * `TEST_CASE` **(Compute Cores)** (Impact: 19.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 111`, Structural Keywords (return/def/void/export) `structural_boundaries: 576`, Calls & Signatures With Arguments `args: 525`, Function Declarations `func_start: 343`
* *Risk/State:* State Mutation `state_mutation: 48`, Commented-Out Code `dead_code: 6`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Test Assertions `test: 1737`, Immutability (const/readonly/final) `immutability_locks: 63`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.144
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 31):` CIPLabeler.h, Chirality.h, FileParsers.h, MolFileStereochem.h, MolSupplier.h, MolOps.h, RDKitBase.h, SmilesParse.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Code/GraphMol/FileParsers/MolFileWriter.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.345)
- **Top Global Matches:** file_cluster_8: 7.345, file_cluster_6: 10.664, file_cluster_4: 19.084
- **Magnitude:** 1461.12 | **LOC:** 1478 | **CtrlFlow:** 31.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **24**; blast radius 0.156; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.1%), Guard Balance (formerly Safety Score) (69.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AtomGetMolFileSymbol` **(Many-Argument Workhorses)** (Impact: 143.2)
  * `outputMolToMolBlock` **(Many-Argument Workhorses)** (Impact: 113.6)
    * *Intent:* //------------------------------------------------ // // gets a mol block as a string // //---------...
  * `GetV3000MolFileAtomLine` **(Many-Argument Workhorses)** (Impact: 98.8)
  * `getQueryBondSymbol` **(Compute Cores)** (Impact: 52.3)
    * *Intent:* // returns 0 if there's a basic bond-order query
  * `GetV3000MolFileBondLine` **(Many-Argument Workhorses)** (Impact: 38.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 176 instances
* *State Mutation (weighted view):* 552
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 304`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 200`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 80`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.156
  * `Betweenness (structural):` 3e-05 | `Closeness (structural):` 0.001665
  * `Imports (Out-Degree: 42):` FileParserUtils.h, FileParsers.h, Atropisomers.h, Chirality.h, RDDepictor.h, MolFileStereochem.h, GenericGroups.h, RDKitQueries.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `Code/GraphMol/MolAlign/O3AAlignMolecules.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.114)
- **Top Global Matches:** file_cluster_8: 7.114, file_cluster_6: 11.816, file_cluster_4: 20.286
- **Magnitude:** 1444.76 | **LOC:** 1721 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **15**; blast radius 0.154; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.8%), Complexity Load (formerly Cognitive Load) (64.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `O3A::O3A` **(Many-Argument Workhorses)** (Impact: 155.3)
  * `LAP::computeMinCostPath` **(I/O & Config Routines)** (Impact: 77.2)
    * *Intent:* //---------------------------------------------------- // Taken from Jonker, R.; Volgenant, A. // A ...
  * `O3A::O3A` **(Many-Argument Workhorses)** (Impact: 68.7)
  * `LAP::computeCostMatrix` **(Many-Argument Workhorses)** (Impact: 50.4)
  * `SDM::fillFromDist` **(Many-Argument Workhorses)** (Impact: 41.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 268 instances
* *Async & Concurrency (weighted view):* 7
* *Manual Memory Allocation (weighted view):* 18
* *State Mutation (weighted view):* 825
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 184`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 289`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Async & Concurrency `concurrency: 2`, Imports & Includes `import: 15`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 82`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.154
  * `Betweenness (structural):` 3e-06 | `Closeness (structural):` 0.000799
  * `Imports (Out-Degree: 20):` AtomIterators.h, Conformer.h, MolOps.h, MolTransforms.h, ROMol.h, SubstructMatch.h, AlignPoints.h, Vector.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `Code/GraphMol/Fingerprints/RDKitFPGenerator.h` (CPP) | Magnitude: 8.0 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Immutability (const/readonly/final) (immutability_locks: 32), Pointers & Addressing (pointers: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 22)
- `Code/GraphMol/FileParsers/MultithreadedMolSupplier.h` (CPP) | Magnitude: 33.26 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Variable Declarations (core_var_decl: 16), Immutability (const/readonly/final) (immutability_locks: 14)
- `Code/JavaWrappers/gmwrapper/src-test/org/RDKit/SuppliersTests.java` (JAVA) | Magnitude: 92.86 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 106), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Variable Declarations (core_var_decl: 31), snake_case Names (design_snake_case: 24)
- `External/GA/ga/LinkedPopLinearSel.h` (CPP) | Magnitude: 0.21 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 231), Structural Keywords (return/def/void/export) (structural_boundaries: 80), Pointers & Addressing (pointers: 56), State Mutation (state_mutation: 50)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `rdkit/Chem/Pharm3D/UnitTestPharmacophore.py` (PYTHON) | Magnitude: 34.92 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Test Assertions (test: 51), Variable Declarations (core_var_decl: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 16)
- `Code/GraphMol/catch_queries.cpp` (CPP) | Magnitude: 17.42 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 77), Pointers & Addressing (pointers: 60), Test Assertions (test: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `Code/GraphMol/MolStandardize/Wrap/Normalize.cpp` (CPP) | Magnitude: 9.84 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Pointers & Addressing (pointers: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Function Declarations (func_start: 5)
- `Code/SimDivPickers/Wrap/MaxMinPicker.cpp` (CPP) | Magnitude: 82.86 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 192), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Imports & Includes (import: 12), Pointers & Addressing (pointers: 12)
- `rdkit/VLib/UnitTestVLib.py` (PYTHON) | Magnitude: 60.48 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 92), Test Assertions (test: 45), Variable Declarations (core_var_decl: 27), snake_case Names (design_snake_case: 27)
- `Code/GraphMol/MolProcessing/MolProcessing.cpp` (CPP) | Magnitude: 51.56 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Pointers & Addressing (pointers: 26), Variable Declarations (core_var_decl: 12)
- `Code/GraphMol/MolStandardize/TransformCatalog/TransformCatalogEntry.cpp` (CPP) | Magnitude: 13.3 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Calls & Signatures With Arguments (args: 7), Imports & Includes (import: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `Code/GraphMol/MMPA/Wrap/testMMPA.py` (PYTHON) | Magnitude: 124.2 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 119), Test Assertions (test: 57), State Mutation (state_mutation: 40), Variable Declarations (core_var_decl: 39)
- `Scripts/gen_rdkit_stubs/__init__.py` (PYTHON) | Magnitude: 607.88 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 332), State Mutation (state_mutation: 149), Variable Declarations (core_var_decl: 120), snake_case Names (design_snake_case: 100)
- `rdkit/Chem/Subshape/UnitTestSubshape.py` (PYTHON) | Magnitude: 136.5 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), State Mutation (state_mutation: 37), Variable Declarations (core_var_decl: 27), snake_case Names (design_snake_case: 16)
- `Code/PgSQL/rdkit/sql/fpgist.sql` (POSTGRESQL) | Magnitude: 24.24 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Explicit Casts & Conversions (explicit_casts: 16), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9)
- `Code/GraphMol/ReducedGraphs/Wrap/rdReducedGraphs.cpp` (CPP) | Magnitude: 22.38 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Pointers & Addressing (pointers: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `Code/GraphMol/catch_periodictable.cpp` (CPP) | Magnitude: 7.62 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Test Assertions (test: 13), Calls & Signatures With Arguments (args: 7), Pointers & Addressing (pointers: 7)
- `Code/GraphMol/GeneralizedSubstruct/Wrap/testGeneralizedSubstruct.py` (PYTHON) | Magnitude: 76.22 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 104), State Mutation (state_mutation: 50), Test Assertions (test: 49), Variable Declarations (core_var_decl: 47)
- `Code/JavaWrappers/gmwrapper/src-test/org/RDKit/GraphMolTestSuite.java` (JAVA) | Magnitude: 16.68 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 31), Tab Indentation (indent_tabs: 27), Decorators, Annotations & Attributes (decorators: 2), Imports & Includes (import: 2)
- `Code/JavaWrappers/gmwrapper/src-test/org/RDKit/ForceFieldsTests.java` (JAVA) | Magnitude: 503.92 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 812), State Mutation (state_mutation: 349), Variable Declarations (core_var_decl: 223), Test Assertions (test: 195)
- `Code/GraphMol/SLNParse/Wrap/testSLN.py` (PYTHON) | Magnitude: 15.7 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Test Assertions (test: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 11), State Mutation (state_mutation: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `Code/GraphMol/FileParsers/XYZFileParserCatchTest.cpp` (CPP) | Magnitude: 64.72 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), Test Assertions (test: 48), Pointers & Addressing (pointers: 36), Variable Declarations (core_var_decl: 21)
- `rdkit/Chem/UnitTestPandasTools.py` (PYTHON) | Magnitude: 278.68 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 330), Test Assertions (test: 146), State Mutation (state_mutation: 109), Variable Declarations (core_var_decl: 104)
- `rdkit/Chem/Pharm2D/__init__.py` (PYTHON) | Magnitude: 13.62 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 5), Imports & Includes (import: 4)
- `Code/GraphMol/Atom.h` (CPP) | Magnitude: 89.72 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 146), Structural Keywords (return/def/void/export) (structural_boundaries: 81), Immutability (const/readonly/final) (immutability_locks: 56), Calls & Signatures With Arguments (args: 47)
- `Code/GraphMol/Wrap/test_subset.py` (PYTHON) | Magnitude: 51.58 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), State Mutation (state_mutation: 20), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `rdkit/sping/PDF/pidPDF.py` (PYTHON) | Magnitude: 558.98 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 356), Variable Declarations (core_var_decl: 84), Branches & Conditionals (branch: 81), State Mutation (state_mutation: 79)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `Code/GraphMol/MolAlign/AlignMolecules.h` (CPP) | Magnitude: 17.26 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Documentation Blocks (doc: 101), Space Indentation (indent_spaces: 70), Pointers & Addressing (pointers: 49), Immutability (const/readonly/final) (immutability_locks: 38)
- `Code/GraphMol/Substruct/SubstructMatch.h` (CPP) | Magnitude: 71.6 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), Pointers & Addressing (pointers: 46), Immutability (const/readonly/final) (immutability_locks: 41), Variable Declarations (core_var_decl: 34)
- `Code/JavaWrappers/MorganFingerprints.h` (CPP) | Magnitude: 3.48 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Imports & Includes (import: 6), Pointers & Addressing (pointers: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `External/INCHI-API/inchi.h` (CPP) | Magnitude: 0.0 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Documentation Blocks (doc: 13), Space Indentation (indent_spaces: 13), Pointers & Addressing (pointers: 12), Immutability (const/readonly/final) (immutability_locks: 8)
- `Docs/Book/C++Examples/example13.cpp` (CPP) | Magnitude: 14.34 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Pointers & Addressing (pointers: 8), Imports & Includes (import: 7), Variable Declarations (core_var_decl: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `Code/Fuzz/standalone_fuzz_target_runner.cpp` (CPP) | Magnitude: 7.7 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Imports & Includes (import: 3), Pointers & Addressing (pointers: 3), Calls & Signatures With Arguments (args: 2)
- `Code/GraphMol/PartialCharges/test1.cpp` (CPP) | Magnitude: 4.74 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Pointers & Addressing (pointers: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 5)
- `External/ChemDraw/test-chiral.cpp` (CPP) | Magnitude: 0.01 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 14), Variable Declarations (core_var_decl: 13)
- `Code/GraphMol/Descriptors/testAUTOCORR2D.cpp` (CPP) | Magnitude: 29.8 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Imports & Includes (import: 12), Variable Declarations (core_var_decl: 10), State Mutation (state_mutation: 7)
- `Contrib/ConformerParser/Wrap/rdConformerParser.cpp` (CPP) | Magnitude: 0.14 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Imports & Includes (import: 4), Variable Declarations (core_var_decl: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `Code/GraphMol/FileParsers/testMolSupplier.cpp` (CPP) | Magnitude: 712.88 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2117), Test Assertions (test: 545), Pointers & Addressing (pointers: 478), Variable Declarations (core_var_decl: 284)
- `Code/GraphMol/Resonance.cpp` (CPP) | Magnitude: 1386.3 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1251), Pointers & Addressing (pointers: 505), Branches & Conditionals (branch: 257), State Mutation (state_mutation: 242)
- `Code/GraphMol/RGroupDecomposition/Wrap/test_rgroups.py` (PYTHON) | Magnitude: 646.68 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 553), State Mutation (state_mutation: 225), Variable Declarations (core_var_decl: 177), snake_case Names (design_snake_case: 151)
- `External/ChemDraw/test.cpp` (CPP) | Magnitude: 0.49 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1069), Variable Declarations (core_var_decl: 636), snake_case Names (design_snake_case: 328), Short Names (design_short_vars: 269)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `Code/GraphMol/FMCS/Seed.cpp` (CPP) | Magnitude: 316.36 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 307), Pointers & Addressing (pointers: 71), Branches & Conditionals (branch: 70), Variable Declarations (core_var_decl: 65)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `Code/PgSQL/rdkit/bfp_gin.c` (C) | Magnitude: 148.74 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 87), State Mutation (state_mutation: 31), Branches & Conditionals (branch: 21), Variable Declarations (core_var_decl: 19)
- `Code/PgSQL/rdkit/sql/btree.sql` (POSTGRESQL) | Magnitude: 114.0 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 72), Variable Declarations (core_var_decl: 39), snake_case Names (design_snake_case: 39), Branches & Conditionals (branch: 36)
- `Code/GraphMol/SynthonSpaceSearch/SynthonSpaceFingerprintSearcher.h` (CPP) | Magnitude: 16.54 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Pointers & Addressing (pointers: 12), Immutability (const/readonly/final) (immutability_locks: 11), Defensive Checks (assert/try/guards) (safety: 9)
- `rdkit/Chem/SpacialScore.py` (PYTHON) | Magnitude: 96.82 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 32), State Mutation (state_mutation: 25), Variable Declarations (core_var_decl: 15)
- `Code/GraphMol/MolAlign/O3AAlignMolecules.h` (CPP) | Magnitude: 121.32 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 231), Pointers & Addressing (pointers: 130), Immutability (const/readonly/final) (immutability_locks: 97), Structural Keywords (return/def/void/export) (structural_boundaries: 68)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `Code/GraphMol/Wrap/rough_test.py` -> Churn: **94.64%** | Cog Load: 78.6426% | Debt: 98.8702%
- `Code/GraphMol/Canon.cpp` -> Churn: **93.91%** | Cog Load: 60.9323% | Debt: 9.4507%
- `Code/GraphMol/FindRings.cpp` -> Churn: **81.55%** | Cog Load: 73.885% | Debt: 9.298%
- `Code/GraphMol/MolStandardize/Tautomer.cpp` -> Churn: **63.09%** | Cog Load: 60.5532% | Debt: 46.2477%
- `Code/GraphMol/MolStandardize/Wrap/testMolStandardize.py` -> Churn: **63.09%** | Cog Load: 84.7044% | Debt: 78.2369%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `Code/GraphMol/FileParsers/MolFileParser.cpp` -> **Ricardo Rodriguez** (100.0% isolated ownership) | Magnitude: 3514.68
- `Code/GraphMol/Depictor/EmbeddedFrag.cpp` -> **Nic Zonta** (100.0% isolated ownership) | Magnitude: 2342.28
- `Code/GraphMol/DistGeomHelpers/BoundsMatrixBuilder.cpp` -> **Katharina Buchthal** (100.0% isolated ownership) | Magnitude: 2231.16
- `Scripts/patch_rdkit_docstrings/__init__.py` -> **Ricardo Rodriguez** (100.0% isolated ownership) | Magnitude: 2136.12
- `Code/MinimalLib/cffi_test.c` -> **Yakov Pechersky** (100.0% isolated ownership) | Magnitude: 1544.3

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `Code/GraphMol/ROMol.cpp` -> **Severity: 0.231** (Bridge: 0.0023 * Flux: 98.3807%)
- `Code/GraphMol/MolOps.cpp` -> **Severity: 0.161** (Bridge: 0.0016 * Flux: 99.9535%)
- `Code/GraphMol/Atom.cpp` -> **Severity: 0.128** (Bridge: 0.0013 * Flux: 97.6582%)
- `Code/GraphMol/MolPickler.cpp` -> **Severity: 0.12** (Bridge: 0.0012 * Flux: 99.8445%)
- `Code/GraphMol/Substruct/SubstructMatch.cpp` -> **Severity: 0.115** (Bridge: 0.0012 * Flux: 97.8288%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `Code/GraphMol/ROMol.h` -> **Severity: 11.024** (Embedded: 0.1935 * Error Risk: 56.9652%)
- `Code/RDGeneral/RDLog.cpp` -> **Severity: 10.654** (Embedded: 0.1666 * Error Risk: 63.9649%)
- `Code/RDGeneral/RDProps.h` -> **Severity: 10.563** (Embedded: 0.1814 * Error Risk: 58.2295%)
- `Code/Numerics/Vector.h` -> **Severity: 10.3** (Embedded: 0.1332 * Error Risk: 77.3452%)
- `Code/RDGeneral/RDLog.h` -> **Severity: 10.251** (Embedded: 0.1829 * Error Risk: 56.0598%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `rdkit/__init__.py` -> **Severity: 1958.0** (Blast Radius: 19.58 * Doc Risk: 100.0%)
- `rdkit/Chem/__init__.py` -> **Severity: 1821.825** (Blast Radius: 24.291 * Doc Risk: 75.0%)
- `Code/RDGeneral/Invariant.h` -> **Severity: 1492.2** (Blast Radius: 14.922 * Doc Risk: 100.0%)
- `rdkit/RDLogger.py` -> **Severity: 1050.2** (Blast Radius: 10.502 * Doc Risk: 100.0%)
- `Code/RDGeneral/types.h` -> **Severity: 996.5** (Blast Radius: 9.965 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 2502 literal sites + 73 sites through wrappers = 2575
- **`memory_alloc`:** 2841 literal sites + 547 sites through wrappers = 3388
- **`panics_and_aborts`:** 1842 literal sites + 11 sites through wrappers = 1853

- `CreateAABond` (function, memory_alloc, primitive): 264 call sites in 1 files -- `Code/GraphMol/FileParsers/SequenceParsers.cpp`
- `LPT_OPT_GET` (macro, memory_alloc, via get): 60 call sites in 1 files -- `Code/MinimalLib/common.h`
- `REGISTER_DESCRIPTOR` (macro, memory_alloc, primitive): 43 call sites in 1 files -- `Code/GraphMol/Descriptors/RegisterDescriptor.h`
- `printTime` (function, debug_prints, primitive): 28 call sites in 1 files -- `Code/GraphMol/FMCS/testFMCS_Unit.cpp`
- `printTime` (function, debug_prints, primitive): 22 call sites in 1 files -- `Code/GraphMol/FMCS/Test/testFMCS.cpp`
- `makeBondOrderEqualsQuery` (function, memory_alloc, primitive): 20 call sites in 8 files -- `Code/GraphMol/QueryOps.cpp`
- `makeAtomNullQuery` (function, memory_alloc, primitive): 19 call sites in 11 files -- `Code/GraphMol/QueryOps.cpp`
- `LPT_OPT_GET2` (macro, memory_alloc, via get): 12 call sites in 1 files -- `Code/MinimalLib/common.h`
- `makeBondNullQuery` (function, memory_alloc, primitive): 11 call sites in 6 files -- `Code/GraphMol/QueryOps.cpp`
- `makeBondIsInRingQuery` (function, memory_alloc, primitive): 8 call sites in 5 files -- `Code/GraphMol/QueryOps.cpp`
- `makeSingleOrAromaticBondQuery` (function, memory_alloc, primitive): 8 call sites in 5 files -- `Code/GraphMol/QueryOps.cpp`
- `molFromBlobArg` (function, memory_alloc, primitive): 7 call sites in 1 files -- `Code/Demos/sqlite/rdk_funcs.cpp`
*(+64 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 117535 call pairs -- scoped 38.1%, unique 0.5%, ambiguous 13.7%, external 47.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| cpp | 85238 | 47.1% | 0.3% | 17.4% | 35.2% |
| python | 24866 | 16.0% | 0.0% | 4.0% | 80.0% |
| java | 2959 | 2.0% | 0.0% | 0.2% | 97.8% |
| c | 1823 | 23.5% | 11.5% | 0.0% | 65.0% |
| javascript | 860 | 13.4% | 0.0% | 0.0% | 86.6% |
| postgresql | 836 | 4.8% | 14.8% | 0.0% | 80.4% |
| yacc | 439 | 8.7% | 4.8% | 64.0% | 22.6% |
| csharp | 294 | 2.0% | 0.0% | 0.0% | 98.0% |
| html | 195 | 11.8% | 0.0% | 0.0% | 88.2% |
| shell | 19 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1326 source files by call graph, 518 headers by include count, 552 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `Code/GraphMol/ROMol.cpp` | 198 (+128 possible) | 647 | 1086 |
| `Code/GraphMol/Atom.cpp` | 145 (+34 possible) | 461 | 657 |
| `Code/GraphMol/Bond.cpp` | 118 (+15 possible) | 318 | 442 |
| `Code/RDGeneral/RDLog.cpp` | 88 (+144 possible) | 111 | 45 |
| `rdkit/sping/PDF/pdfdoc.py` | 83 | 171 | 115 |

| Header | Files that include it |
|---|---|
| `Code/GraphMol/RDKitBase.h` | 427 |
| `External/GA/util/export.h` | 396 |
| `Code/GraphMol/SmilesParse/SmilesParse.h` | 264 |
| `Code/GraphMol/SmilesParse/SmilesWrite.h` | 195 |
| `Code/RDGeneral/Invariant.h` | 192 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| org.junit | 53 | 109 | 0 |
| Eigen | 11 | 19 | 0 |
| QPainter | 7 | 7 | 0 |
| IPython | 6 | 7 | 0 |
| Tkinter | 4 | 4 | 0 |
| pandas | 4 | 4 | 0 |
| win32com | 4 | 5 | 0 |
| Image | 3 | 3 | 0 |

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
