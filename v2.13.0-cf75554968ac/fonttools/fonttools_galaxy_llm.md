# ARCHITECTURAL_BRIEF: fonttools
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `N/A` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 743 analyzed artifact(s), 136404 LOC.
- **Load-bearing artifact:** `fonttools-4.62.1/Lib/fontTools/ttLib/__init__.py` -- 176 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `fonttools-4.62.1/Lib/fontTools/ttLib/tables/__init__.py` -- pulls in 83 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `fonttools-4.62.1/Lib/fontTools/subset/__init__.py` at magnitude 4966.96 (structural weight, not risk).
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
| Total Artifacts | 2571 |
| Analyzed Artifacts (Scanned) | 743 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1828 |
| Total LOC | 136404 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 28.9% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4545 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2468 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 19.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.2307 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 51 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 532 | 136366 | 71.6% |
| XML | 160 | 0 | 21.5% |
| PLAINTEXT | 44 | 0 | 5.9% |
| MARKDOWN | 4 | 0 | 0.5% |
| MAKEFILE | 1 | 10 | 0.1% |
| BATCH | 1 | 27 | 0.1% |
| JSON | 1 | 1 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 743 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 38%, Parameter Forwarders Files 15%, Large Core Modules (3) 15%, Large Core Modules (2) 13%, Many-Argument Workhorses Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 694 | 93.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 48 | 6.5% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1828*

**Composition by Extension & Reason:**
- `.ttx`: 415x Excluded (Unsupported Extension: '.ttx')
- `.glif`: 302x Excluded (Unsupported Extension: '.glif')
- `.otf`: 214x Excluded (Explicitly Denied Extension: '.otf')
- `.rst`: 210x Excluded (Unsupported Extension: '.rst')
- `.fea`: 162x Excluded (Unsupported Extension: '.fea')
- `.gdef`: 153x Excluded (Unsupported Extension: '.GDEF')
- `.gsub`: 108x Excluded (Unsupported Extension: '.GSUB')
- `.gpos`: 102x Excluded (Unsupported Extension: '.GPOS')
- `.designspace`: 67x Excluded (Unsupported Extension: '.designspace')
- `.cmap`: 21x Excluded (Unsupported Extension: '.cmap')
- `.ttf`: 16x Excluded (Explicitly Denied Extension: '.ttf')
- `.bin`: 6x Excluded (Unsupported Extension: '.bin')
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable)
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 192 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 5234 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 3640 LOC)
- `.pdf`: 4x Excluded (Explicitly Denied Extension: '.pdf')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 98.3 | 25.6 | 11.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 95.6 | 44.4 | 52.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 5.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 16.5 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 20.2 | 9.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 16.9 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 39.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 11.0 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 49.9 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 55.1 | 79.5 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 2654 | 265 | 7 | `fonttools-4.62.1/Lib/fontTools/ufoLib/__init__.py` |
| cleanup | 1027 | 209 | 4 | `fonttools-4.62.1/Tests/ttLib/woff2_test.py` |
| guards | 6644 | 372 | 21 | `fonttools-4.62.1/Tests/colorLib/builder_test.py` |
| danger | 3601 | 375 | 10 | `fonttools-4.62.1/Lib/fontTools/ufoLib/glifLib.py` |
| concurrency | 166 | 45 | 0 | `fonttools-4.62.1/Lib/fontTools/cffLib/specializer.py` |
| connectivity | 8407 | 484 | 27 | `fonttools-4.62.1/Lib/fontTools/ttLib/tables/otConverters.py` |
| io | 789 | 120 | 2 | `fonttools-4.62.1/Tests/designspaceLib/designspace_test.py` |
| crypto | 3 | 3 | 0 | `fonttools-4.62.1/Lib/fontTools/pens/hashPointPen.py` |
| ipc | 20 | 7 | 0 | `fonttools-4.62.1/Lib/fontTools/diff/__init__.py` |
| time | 24 | 12 | 0 | `fonttools-4.62.1/Lib/fontTools/misc/timeTools.py` |
| serialization | 34 | 17 | 0 | `fonttools-4.62.1/Lib/fontTools/ufoLib/glifLib.py` |
| regex | 132 | 39 | 0 | `fonttools-4.62.1/Lib/fontTools/ttLib/tables/ttProgram.py` |
| events | 434 | 85 | 1 | `fonttools-4.62.1/Lib/fontTools/subset/__init__.py` |
| tests | 6629 | 176 | 19 | `fonttools-4.62.1/Tests/feaLib/parser_test.py` |
| docs | 1861 | 312 | 5 | `fonttools-4.62.1/Lib/fontTools/designspaceLib/__init__.py` |
| debt | 641 | 149 | 2 | `fonttools-4.62.1/Lib/fontTools/misc/psCharStrings.py` |
| mutation | 64072 | 465 | 208 | `fonttools-4.62.1/Lib/fontTools/ttLib/tables/otTables.py` |
| dead_code | 2557 | 205 | 8 | `fonttools-4.62.1/Tests/feaLib/parser_test.py` |
| credential | 0 | 0 | 0 | - |
| threat | 82 | 18 | 0 | `fonttools-4.62.1/Tests/ttLib/tables/C_O_L_R_test.py` |
| ml_ai | 10 | 6 | 0 | `fonttools-4.62.1/Lib/fontTools/varLib/plot.py` |
| ui | 11 | 3 | 0 | `fonttools-4.62.1/Tests/pens/pointInsidePen_test.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0714**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `fonttools-4.62.1/Tests/designspaceLib/designspace_test.py` (Hits: 50)
- `fonttools-4.62.1/Tests/ufoLib/UFOConversion_test.py` (Hits: 30)
- `fonttools-4.62.1/Lib/fontTools/cffLib/__init__.py` (Hits: 29)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`fonttools-4.62.1/Lib/fontTools/ttLib/__init__.py`) — 176 inbound connections
2. **ttFont.py** (`fonttools-4.62.1/Lib/fontTools/ttLib/ttFont.py`) — 164 inbound connections
3. **textTools.py** (`fonttools-4.62.1/Lib/fontTools/misc/textTools.py`) — 123 inbound connections
4. **DefaultTable.py** (`fonttools-4.62.1/Lib/fontTools/ttLib/tables/DefaultTable.py`) — 73 inbound connections
5. **testTools.py** (`fonttools-4.62.1/Lib/fontTools/misc/testTools.py`) — 58 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **__init__.py** (`fonttools-4.62.1/Lib/fontTools/ttLib/tables/__init__.py`) — 83 outbound dependencies
2. **__init__.py** (`fonttools-4.62.1/Lib/fontTools/varLib/__init__.py`) — 38 outbound dependencies
3. **__init__.py** (`fonttools-4.62.1/Lib/fontTools/varLib/instancer/__init__.py`) — 29 outbound dependencies
4. **__init__.py** (`fonttools-4.62.1/Lib/fontTools/subset/__init__.py`) — 28 outbound dependencies
5. **otTables.py** (`fonttools-4.62.1/Lib/fontTools/ttLib/tables/otTables.py`) — 28 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `test_gen` **(Many-Argument Workhorses)** (@ `fonttools-4.62.1/Lib/fontTools/varLib/interpolatable.py`) -> Impact: **301.4** | LOC: 456
- `draw_glyph` **(Many-Argument Workhorses)** (@ `fonttools-4.62.1/Lib/fontTools/varLib/interpolatablePlot.py`) -> Impact: **208.7** | LOC: 273
- `instantiateCFF2` **(Many-Argument Workhorses)** (@ `fonttools-4.62.1/Lib/fontTools/varLib/instancer/__init__.py`) -> Impact: **201.0** | LOC: 263
- `instantiateVariableFont` **(Many-Argument Workhorses)** (@ `fonttools-4.62.1/Lib/fontTools/varLib/mutator.py`) -> Impact: **197.0** | LOC: 273
  * *Intent:* """Generate a static instance from a variable TTFont and a dictionary defining the desired location along the variable font's axes. The location value...
- `main` **(Many-Argument Workhorses)** (@ `fonttools-4.62.1/Lib/fontTools/varLib/interpolatable.py`) -> Impact: **196.6** | LOC: 594
  * *Intent:* """Test for interpolatability issues between fonts"""
- `specializeCommands` **(Many-Argument Workhorses)** (@ `fonttools-4.62.1/Lib/fontTools/cffLib/specializer.py`) -> Impact: **181.6** | LOC: 300
- `_extractSubSpace` **(Many-Argument Workhorses)** (@ `fonttools-4.62.1/Lib/fontTools/designspaceLib/split.py`) -> Impact: **135.1** | LOC: 214
- `_read` **(Many-Argument Workhorses)** (@ `fonttools-4.62.1/Lib/fontTools/tfmLib.py`) -> Impact: **130.9** | LOC: 263
- `_readGlyphFromTreeFormat2` **(Many-Argument Workhorses)** (@ `fonttools-4.62.1/Lib/fontTools/ufoLib/glifLib.py`) -> Impact: **113.0** | LOC: 105
- `add_problem` **(Many-Argument Workhorses)** (@ `fonttools-4.62.1/Lib/fontTools/varLib/interpolatablePlot.py`) -> Impact: **109.9** | LOC: 337

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `fonttools-4.62.1/Lib/fontTools/ttLib/tables` | 96 | 26510.88 | 39.21% | 7.27% |
| `fonttools-4.62.1/Lib/fontTools/varLib` | 23 | 12958.92 | 57.41% | 10.87% |
| `fonttools-4.62.1/Lib/fontTools/misc` | 36 | 8436.42 | 40.93% | 6.35% |
| `fonttools-4.62.1/Lib/fontTools/feaLib` | 10 | 7863.24 | 32.25% | 16.87% |
| `fonttools-4.62.1/Lib/fontTools/cffLib` | 6 | 6013.38 | 74.26% | 16.58% |
| `fonttools-4.62.1/Lib/fontTools/ttLib` | 13 | 5775.48 | 43.9% | 6.3% |
| `fonttools-4.62.1/Lib/fontTools/subset` | 5 | 5522.7 | 49.51% | 7.93% |
| `fonttools-4.62.1/Tests/ttLib/tables` | 47 | 5219.04 | 16.5% | 0.0% |
| `fonttools-4.62.1/Lib/fontTools/ufoLib` | 11 | 4999.26 | 32.91% | 15.56% |
| `fonttools-4.62.1/Lib/fontTools/pens` | 29 | 4200.26 | 43.21% | 29.54% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `fonttools-4.62.1/Lib/fontTools/misc/psCharStrings.py` -> **99.9994%** Exposure
- `fonttools-4.62.1/Lib/fontTools/pens/qtPen.py` -> **99.9925%** Exposure
- `fonttools-4.62.1/Lib/fontTools/pens/wxPen.py` -> **99.9925%** Exposure
- `fonttools-4.62.1/Snippets/print-json.py` -> **99.9666%** Exposure
- `fonttools-4.62.1/Lib/fontTools/ttLib/tables/L_T_S_H_.py` -> **99.8499%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `fonttools-4.62.1/Lib/fontTools/afmLib.py` -> **100.0%** Exposure
- `fonttools-4.62.1/Lib/fontTools/cffLib/CFF2ToCFF.py` -> **100.0%** Exposure
- `fonttools-4.62.1/Lib/fontTools/cffLib/CFFToCFF2.py` -> **100.0%** Exposure
- `fonttools-4.62.1/Lib/fontTools/cffLib/__init__.py` -> **100.0%** Exposure
- `fonttools-4.62.1/Lib/fontTools/cffLib/specializer.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `fonttools-4.62.1/Tests/feaLib/parser_test.py` -> **209** Orphaned Functions | **0** Duplicates
- `fonttools-4.62.1/Tests/ttLib/woff2_test.py` -> **95** Orphaned Functions | **2** Duplicates
- `fonttools-4.62.1/Tests/ufoLib/GLIF2_test.py` -> **94** Orphaned Functions | **0** Duplicates
- `fonttools-4.62.1/Tests/subset/subset_test.py` -> **87** Orphaned Functions | **0** Duplicates
- `fonttools-4.62.1/Tests/ttx/ttx_test.py` -> **87** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `2905` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `fonttools-4.62.1/Lib/fontTools/subset/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.941)
- **Top Global Matches:** file_cluster_4: 6.941, file_cluster_6: 9.258, file_cluster_12: 13.011
- **Magnitude:** 4966.96 | **LOC:** 4097 | **CtrlFlow:** 34.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **28**; blast radius 1.275; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.8%)
- **Documentation Coverage:** 88.3085% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `closure_glyphs` **(Many-Argument Workhorses)** (Impact: 97.5)
  * `subset_glyphs` **(Many-Argument Workhorses)** (Impact: 75.4)
  * `_closure_glyphs` **(Many-Argument Workhorses)** (Impact: 72.7)
  * `parse_opts` **(Many-Argument Workhorses)** (Impact: 65.8)
  * `subset_glyphs` **(Compute Cores)** (Impact: 65.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 769 instances
* *State Mutation (weighted view):* 2415
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 906`, Structural Keywords (return/def/void/export) `structural_boundaries: 522`, Calls & Signatures With Arguments `args: 198`, Function Declarations `func_start: 179`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 877`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 26`, FIXME / HACK Markers `fragile_debt: 6`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 172`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Documentation Blocks `doc: 23`, Immutability (const/readonly/final) `immutability_locks: 18`, Resource Cleanup (close/free/dispose) `cleanup: 40`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.275
  * `Betweenness (structural):` 0.000618 | `Closeness (structural):` 0.008423
  * `Imports (Out-Degree: 22):` __future__, array, collections, fontTools, fontTools.colorLib.builder, fontTools.colorLib.unbuilder, fontTools.misc.cliTools, fontTools.misc.loggingTools...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/cffLib/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.474)
- **Top Global Matches:** file_cluster_12: 6.474, file_cluster_15: 8.014, file_cluster_4: 8.466
- **Magnitude:** 3642.6 | **LOC:** 3695 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **14**; blast radius 2.391; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (91.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.9%)
- **Documentation Coverage:** 93.2161% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fromXML` **(Many-Argument Workhorses)** (Impact: 64.6)
    * *Intent:* """Reads data from the XML element into the ``CFFFontSet`` object."""
  * `compile` **(Many-Argument Workhorses)** (Impact: 45.6)
    * *Intent:* """Write the object back into binary representation onto the given file. ``file`` should be a file h...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 40.5)
  * `getChildren` **(Defensive Guards)** (Impact: 37.4)
  * `_read` **(Many-Argument Workhorses)** (Impact: 36.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 625 instances
* *State Mutation (weighted view):* 2010
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 412`, Structural Keywords (return/def/void/export) `structural_boundaries: 494`, Calls & Signatures With Arguments `args: 216`, Function Declarations `func_start: 216`, Class / Struct Declarations `class_start: 47`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 51`, State Mutation `state_mutation: 760`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 22`
* *Architecture:* File & Network I/O `io: 29`, Public / Exported Surface `api: 219`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 107`, Documentation Blocks `doc: 30`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.391
  * `Betweenness (structural):` 0.005618 | `Closeness (structural):` 0.116321
  * `Imports (Out-Degree: 12):` .CFF2ToCFF, .CFFToCFF2, .transforms, array, fontTools.misc, fontTools.misc.arrayTools, fontTools.misc.textTools, fontTools.ttLib...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/ttLib/tables/otTables.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.663)
- **Top Global Matches:** file_cluster_12: 6.663, file_cluster_7: 9.185, file_cluster_5: 9.391
- **Magnitude:** 3626.46 | **LOC:** 2704 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **39** in-repo importer(s); it depends on **28**; blast radius 9.698; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.0%), Connectivity (formerly Api Exposure) (88.1%), Complexity Load (formerly Cognitive Load) (84.3%)
- **Documentation Coverage:** 97.2973% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decompile` **(Many-Argument Workhorses)** (Impact: 45.9)
  * `splitPairPos` **(Many-Argument Workhorses)** (Impact: 39.5)
  * `fromXML` **(Many-Argument Workhorses)** (Impact: 35.9)
  * `toXML` **(Many-Argument Workhorses)** (Impact: 31.1)
  * `fromXML` **(Many-Argument Workhorses)** (Impact: 30.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 640 instances
* *State Mutation (weighted view):* 2161
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 446`, Structural Keywords (return/def/void/export) `structural_boundaries: 400`, Calls & Signatures With Arguments `args: 152`, Function Declarations `func_start: 135`, Class / Struct Declarations `class_start: 35`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 78`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 881`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 148`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 74`, Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.698
  * `Betweenness (structural):` 0.011523 | `Closeness (structural):` 0.142582
  * `Imports (Out-Degree: 17):` .otBase, .otConverters, .otData, array, collections, copy, enum, fontTools.feaLib.lookupDebugInfo...
  * `Imported By (In-Degree: 39):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/designspaceLib/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.698)
- **Top Global Matches:** file_cluster_12: 7.698, file_cluster_4: 7.912, file_cluster_5: 9.215
- **Magnitude:** 3170.98 | **LOC:** 3347 | **CtrlFlow:** 24.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **16**; blast radius 5.886; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.0%), Connectivity (formerly Api Exposure) (84.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 48.0315% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_readSingleInstanceElement` **(Many-Argument Workhorses)** (Impact: 76.9)
  * `write` **(Many-Argument Workhorses)** (Impact: 61.8)
  * `_addInstance` **(Many-Argument Workhorses)** (Impact: 58.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 55.5)
  * `_addSource` **(Many-Argument Workhorses)** (Impact: 41.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 505 instances
* *State Mutation (weighted view):* 1699
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 426`, Structural Keywords (return/def/void/export) `structural_boundaries: 302`, Calls & Signatures With Arguments `args: 136`, Function Declarations `func_start: 136`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 53`, State Mutation `state_mutation: 689`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 122`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 176`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 5.886
  * `Betweenness (structural):` 0.002024 | `Closeness (structural):` 0.124276
  * `Imports (Out-Degree: 5):` __future__, argparse, collections, copy, fontTools.misc, fontTools.misc.loggingTools, fontTools.misc.textTools, fontTools.varLib.models...
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/otlLib/builder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.124)
- **Top Global Matches:** file_cluster_12: 7.124, file_cluster_7: 8.824, file_cluster_5: 9.34
- **Magnitude:** 3121.14 | **LOC:** 3482 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **17**; blast radius 1.68; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.2%), Connectivity (formerly Api Exposure) (82.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 68.4685% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `promote_lookup_type` **(Many-Argument Workhorses)** (Impact: 57.6)
    * *Intent:* # https://github.com/fonttools/fonttools/issues/612 # A multiple substitution may have a single dest...
  * `buildLookup` **(Many-Argument Workhorses)** (Impact: 35.3)
    * *Intent:* """Turns a collection of rules into a lookup. A Lookup (as defined in the `OpenType Spec <https://do...
  * `buildFormat2Subtable` **(Many-Argument Workhorses)** (Impact: 35.1)
  * `_buildMathGlyphInfo` **(Many-Argument Workhorses)** (Impact: 34.6)
  * `buildSinglePos` **(Many-Argument Workhorses)** (Impact: 28.2)
    * *Intent:* """Builds a list of single adjustment (GPOS1) subtables. This builds a list of SinglePos subtables f...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 517 instances
* *State Mutation (weighted view):* 1725
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 357`, Structural Keywords (return/def/void/export) `structural_boundaries: 408`, Calls & Signatures With Arguments `args: 177`, Function Declarations `func_start: 171`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 87`, State Mutation `state_mutation: 691`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 12`
* *Architecture:* Public / Exported Surface `api: 156`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 71`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.68
  * `Betweenness (structural):` 0.002307 | `Closeness (structural):` 0.079055
  * `Imports (Out-Degree: 10):` __future__, collections, copy, fontTools, fontTools.feaLib.ast, fontTools.misc.fixedTools, fontTools.misc.loggingTools, fontTools.misc.roundTools...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/ttLib/tables/_g_l_y_f.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.113)
- **Top Global Matches:** file_cluster_4: 5.113, file_cluster_12: 10.051, file_cluster_6: 10.752
- **Magnitude:** 3029.34 | **LOC:** 2303 | **CtrlFlow:** 25.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **26**; blast radius 1.98; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (68.1%)
- **Documentation Coverage:** 58.8235% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `draw` **(Many-Argument Workhorses)** (Impact: 58.8)
    * *Intent:* """Draws the glyph using the supplied pen object. Arguments: pen: An object conforming to the pen pr...
  * `trim` **(Many-Argument Workhorses)** (Impact: 53.1)
    * *Intent:* """Remove padding and, if requested, hinting, from a glyph. This works on both expanded and compacte...
  * `fromXML` **(Many-Argument Workhorses)** (Impact: 46.3)
  * `compileDeltasForSpeed` **(Many-Argument Workhorses)** (Impact: 44.8)
    * *Intent:* # uses widest representation needed, for all deltas. compressedFlags = bytearray() compressedXs = by...
  * `compile` **(Many-Argument Workhorses)** (Impact: 42.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 569 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 1815
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 385`, Structural Keywords (return/def/void/export) `structural_boundaries: 317`, Calls & Signatures With Arguments `args: 103`, Function Declarations `func_start: 101`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 677`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* Public / Exported Surface `api: 73`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 76`, Documentation Blocks `doc: 48`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.98
  * `Betweenness (structural):` 0.002683 | `Closeness (structural):` 0.156123
  * `Imports (Out-Degree: 17):` .DefaultTable, .ttProgram, array, collections, doctest, enum, fontTools, fontTools.misc...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/feaLib/parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.837)
- **Top Global Matches:** file_cluster_4: 5.837, file_cluster_12: 9.999, file_cluster_15: 10.152
- **Magnitude:** 2630.2 | **LOC:** 2396 | **CtrlFlow:** 24.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 0.778; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (78.9%), Guard Balance (formerly Safety Score) (77.3%)
- **Documentation Coverage:** 93.1373% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_block_` **(Many-Argument Workhorses)** (Impact: 91.2)
  * `parse_substitute_` **(Compute Cores)** (Impact: 80.2)
  * `parse_glyphclass_` **(Many-Argument Workhorses)** (Impact: 57.0)
    * *Intent:* # Parses a glyph class, either named or anonymous, or (if # ``bool(accept_glyphname)``) a glyph name...
  * `parse_glyph_pattern_` **(Many-Argument Workhorses)** (Impact: 47.9)
    * *Intent:* # Parses a glyph pattern, including lookups and context, e.g.:: # # a b # a b c' d e # a b c' lookup...
  * `parse_valuerecord_` **(Many-Argument Workhorses)** (Impact: 36.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 416 instances
* *State Mutation (weighted view):* 1325
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 434`, Structural Keywords (return/def/void/export) `structural_boundaries: 308`, Calls & Signatures With Arguments `args: 104`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 493`
* *Architecture:* Public / Exported Surface `api: 103`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.778
  * `Betweenness (structural):` 0.000191 | `Closeness (structural):` 0.01279
  * `Imports (Out-Degree: 7):` fontTools.feaLib.ast, fontTools.feaLib.error, fontTools.feaLib.lexer, fontTools.feaLib.variableScalar, fontTools.misc.encodingTools, fontTools.misc.loggingTools, fontTools.misc.textTools, logging...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/feaLib/builder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.303)
- **Top Global Matches:** file_cluster_4: 8.303, file_cluster_12: 8.778, file_cluster_7: 10.826
- **Magnitude:** 2483.82 | **LOC:** 1839 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **26**; blast radius 1.28; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (88.3%), Guard Balance (formerly Safety Score) (85.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 92.0213% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build` **(Many-Argument Workhorses)** (Impact: 63.0)
  * `build_feature_aalt_` **(Compute Cores)** (Impact: 39.3)
  * `build_OS_2` **(Compute Cores)** (Impact: 38.1)
  * `makeTable` **(Many-Argument Workhorses)** (Impact: 38.1)
  * `build_STAT` **(Compute Cores)** (Impact: 29.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 370 instances
* *State Mutation (weighted view):* 1263
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 365`, Structural Keywords (return/def/void/export) `structural_boundaries: 229`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 58`, State Mutation `state_mutation: 523`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 92`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 10`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.28
  * `Betweenness (structural):` 0.00064 | `Closeness (structural):` 0.017969
  * `Imports (Out-Degree: 19):` __future__, collections, copy, fontTools.feaLib.ast, fontTools.feaLib.error, fontTools.feaLib.lookupDebugInfo, fontTools.feaLib.parser, fontTools.feaLib.variableScalar...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/ttLib/tables/otConverters.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.382)
- **Top Global Matches:** file_cluster_12: 6.382, file_cluster_15: 8.053, file_cluster_16: 8.837
- **Magnitude:** 2430.02 | **LOC:** 2071 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **15**; blast radius 1.665; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.0%), Connectivity (formerly Api Exposure) (89.7%), Guard Balance (formerly Safety Score) (78.0%)
- **Documentation Coverage:** 96.1003% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `buildConverters` **(Many-Argument Workhorses)** (Impact: 42.9)
    * *Intent:* """Given a table spec from otData.py, build a converter object for each field of the table. This is ...
  * `xmlRead` **(Many-Argument Workhorses)** (Impact: 37.8)
  * `write` **(Many-Argument Workhorses)** (Impact: 31.8)
  * `write` **(Many-Argument Workhorses)** (Impact: 30.9)
  * `read` **(Many-Argument Workhorses)** (Impact: 25.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 295 instances
* *State Mutation (weighted view):* 1067
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 249`, Structural Keywords (return/def/void/export) `structural_boundaries: 442`, Calls & Signatures With Arguments `args: 196`, Function Declarations `func_start: 185`, Class / Struct Declarations `class_start: 57`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 477`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* File & Network I/O `io: 23`, Public / Exported Surface `api: 222`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.665
  * `Betweenness (structural):` 0.002737 | `Closeness (structural):` 0.105159
  * `Imports (Out-Degree: 10):` .otBase, .otTables, fontTools.misc.fixedTools, fontTools.misc.lazyTools, fontTools.misc.roundTools, fontTools.misc.textTools, fontTools.ttLib, fontTools.ttLib.tables.TupleVariation...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/varLib/merger.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.369)
- **Top Global Matches:** file_cluster_4: 7.369, file_cluster_6: 10.997, file_cluster_12: 11.629
- **Magnitude:** 2381.42 | **LOC:** 1718 | **CtrlFlow:** 31.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **20**; blast radius 0.987; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.8%), Complexity Load (formerly Cognitive Load) (84.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 97.7401% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `merge` **(Many-Argument Workhorses)** (Impact: 70.9)
  * `_MarkBasePosFormat1_merge` **(Many-Argument Workhorses)** (Impact: 63.0)
  * `_PairPosFormat2_align_matrices` **(Many-Argument Workhorses)** (Impact: 48.5)
  * `merge` **(Many-Argument Workhorses)** (Impact: 43.0)
  * `_merge_GlyphOrders` **(Stateful Encapsulated Methods)** (Impact: 37.5)
    * *Intent:* """Takes font and list of glyph lists (must be sorted by glyph id), and returns two things: - Combin...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 414 instances
* *State Mutation (weighted view):* 1288
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 374`, Structural Keywords (return/def/void/export) `structural_boundaries: 226`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, State Mutation `state_mutation: 460`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 53`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.987
  * `Betweenness (structural):` 0.00334 | `Closeness (structural):` 0.090514
  * `Imports (Out-Degree: 15):` .errors, copy, enum, fontTools.colorLib.builder, fontTools.misc, fontTools.misc.roundTools, fontTools.misc.treeTools, fontTools.otlLib.builder...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/feaLib/ast.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.091)
- **Top Global Matches:** file_cluster_15: 6.091, file_cluster_12: 6.539, file_cluster_16: 8.404
- **Magnitude:** 2153.58 | **LOC:** 2144 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **7**; blast radius 1.655; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (94.3%), Guard Balance (formerly Safety Score) (78.7%), Debt Markers (formerly Tech Debt) (71.7%)
- **Documentation Coverage:** 69.9115% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `asFea` **(Compute Cores)** (Impact: 29.9)
  * `build` **(Defensive Guards)** (Impact: 25.8)
    * *Intent:* """Calls the builder object's ``add_multiple_subst`` callback."""
  * `asFea` **(Compute Cores)** (Impact: 23.6)
  * `asFea` **(Compute Cores)** (Impact: 23.6)
  * `asFea` **(Compute Cores)** (Impact: 21.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 281 instances
* *State Mutation (weighted view):* 986
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 225`, Structural Keywords (return/def/void/export) `structural_boundaries: 390`, Calls & Signatures With Arguments `args: 203`, Function Declarations `func_start: 202`, Class / Struct Declarations `class_start: 68`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 424`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 13`
* *Architecture:* Public / Exported Surface `api: 205`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 115`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.655
  * `Betweenness (structural):` 0.001584 | `Closeness (structural):` 0.067543
  * `Imports (Out-Degree: 5):` collections, fontTools.feaLib.error, fontTools.feaLib.location, fontTools.misc.encodingTools, fontTools.misc.textTools, itertools, weakref
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/varLib/instancer/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.137)
- **Top Global Matches:** file_cluster_4: 7.137, file_cluster_12: 9.454, file_cluster_5: 11.328
- **Magnitude:** 2040.46 | **LOC:** 2050 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **29**; blast radius 2.246; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.6%)
- **Documentation Coverage:** 81.0811% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `instantiateCFF2` **(Many-Argument Workhorses)** (Impact: 201.0)
  * `instantiateVariableFont` **(Many-Argument Workhorses)** (Impact: 82.8)
  * `_instantiateVHVAR` **(Many-Argument Workhorses)** (Impact: 48.2)
    * *Intent:* # TODO(anthrotype) Add support for HVAR/VVAR in CFF2
  * `normalize` **(Many-Argument Workhorses)** (Impact: 33.2)
    * *Intent:* """Return a new NormalizedAxisLimits with normalized -1..0..+1 values. If usingAvar is True, the ava...
  * `instantiateOTL` **(Compute Cores)** (Impact: 30.6)
    * *Intent:* # TODO(anthrotype) Support partial instancing of JSTF and BASE tables if ( "GDEF" not in varfont or ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 311 instances
* *State Mutation (weighted view):* 1001
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 328`, Structural Keywords (return/def/void/export) `structural_boundaries: 273`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, State Mutation `state_mutation: 379`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 57`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 22`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.246
  * `Betweenness (structural):` 0.001388 | `Closeness (structural):` 0.008086
  * `Imports (Out-Degree: 25):` .featureVars, argparse, collections, contextlib, copy, dataclasses, enum, fontTools...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/ufoLib/glifLib.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.758)
- **Top Global Matches:** file_cluster_5: 9.758, file_cluster_4: 10.22, file_cluster_12: 10.689
- **Magnitude:** 2000.08 | **LOC:** 2124 | **CtrlFlow:** 27.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **19**; blast radius 2.544; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.2%), Complexity Load (formerly Cognitive Load) (62.3%)
- **Documentation Coverage:** 77.305% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_readGlyphFromTreeFormat2` **(Many-Argument Workhorses)** (Impact: 113.0)
  * `_validateAndMassagePointStructures` **(Many-Argument Workhorses)** (Impact: 101.3)
    * *Intent:* # all formats
  * `addPoint` **(Many-Argument Workhorses)** (Impact: 79.3)
  * `_readGlyphFromTreeFormat1` **(Many-Argument Workhorses)** (Impact: 59.5)
  * `_writeGlyphToBytes` **(Many-Argument Workhorses)** (Impact: 53.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 249 instances
* *State Mutation (weighted view):* 796
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 323`, Structural Keywords (return/def/void/export) `structural_boundaries: 212`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 72`, State Mutation `state_mutation: 298`
* *Architecture:* Public / Exported Surface `api: 47`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 78`, Documentation Blocks `doc: 31`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.544
  * `Betweenness (structural):` 0.000846 | `Closeness (structural):` 0.015694
  * `Imports (Out-Degree: 12):` __future__, collections, collections.abc, doctest, fontTools.annotations, fontTools.misc, fontTools.misc.filesystem, fontTools.misc.filesystem._base...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/ttLib/tables/_c_m_a_p.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.071)
- **Top Global Matches:** file_cluster_4: 8.071, file_cluster_12: 9.104, file_cluster_7: 11.064
- **Magnitude:** 1962.82 | **LOC:** 1598 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **9**; blast radius 1.578; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.0%)
- **Documentation Coverage:** 88.2353% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compile` **(Many-Argument Workhorses)** (Impact: 62.6)
  * `decompile` **(Many-Argument Workhorses)** (Impact: 47.9)
    * *Intent:* # we usually get here indirectly from the subtable __getattr__ function, in which case both args mus...
  * `splitRange` **(Many-Argument Workhorses)** (Impact: 47.9)
    * *Intent:* # uint16 endCode[segCount] # Ending character code for each segment, last = 0xFFFF. # uint16 reserve...
  * `compile` **(Many-Argument Workhorses)** (Impact: 40.1)
  * `compile` **(Many-Argument Workhorses)** (Impact: 29.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 355 instances
* *State Mutation (weighted view):* 1212
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 223`, Structural Keywords (return/def/void/export) `structural_boundaries: 170`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 46`, State Mutation `state_mutation: 502`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 62`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 63`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.578
  * `Betweenness (structural):` 0.000974 | `Closeness (structural):` 0.15106
  * `Imports (Out-Degree: 6):` .DefaultTable, array, fontTools.misc.encodingTools, fontTools.misc.textTools, fontTools.ttLib, fontTools.unicode, logging, struct...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/mtiLib/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.399)
- **Top Global Matches:** file_cluster_12: 7.399, file_cluster_4: 9.349, file_cluster_7: 9.66
- **Magnitude:** 1885.3 | **LOC:** 1401 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **15**; blast radius 1.234; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.6%)
- **Documentation Coverage:** 97.861% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parsePair` **(Many-Argument Workhorses)** (Impact: 54.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 53.0)
  * `parseContext` **(Many-Argument Workhorses)** (Impact: 44.3)
  * `parseGSUBGPOS` **(Many-Argument Workhorses)** (Impact: 31.2)
  * `parseScriptList` **(Many-Argument Workhorses)** (Impact: 25.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 357 instances
* *State Mutation (weighted view):* 1182
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 199`, Structural Keywords (return/def/void/export) `structural_boundaries: 273`, Calls & Signatures With Arguments `args: 103`, Function Declarations `func_start: 78`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 42`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 468`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 81`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 73`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.234
  * `Betweenness (structural):` 0.000371 | `Closeness (structural):` 0.002695
  * `Imports (Out-Degree: 11):` argparse, contextlib, fontTools, fontTools.feaLib.lookupDebugInfo, fontTools.misc, fontTools.misc.testTools, fontTools.otlLib, fontTools.ttLib...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/ttLib/woff2.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.226)
- **Top Global Matches:** file_cluster_4: 5.226, file_cluster_16: 8.615, file_cluster_15: 9.104
- **Magnitude:** 1879.36 | **LOC:** 1681 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **17**; blast radius 1.223; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (53.4%)
- **Documentation Coverage:** 49.5726% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 40.6)
    * *Intent:* """Data class that holds the WOFF2 header major/minor version, any metadata or private data (as byte...
  * `reconstruct` **(Many-Argument Workhorses)** (Impact: 39.6)
  * `transform` **(Many-Argument Workhorses)** (Impact: 36.8)
  * `_encodeTriplets` **(Many-Argument Workhorses)** (Impact: 30.5)
  * `_decodeTriplets` **(Many-Argument Workhorses)** (Impact: 29.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 347 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 1163
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 236`, Structural Keywords (return/def/void/export) `structural_boundaries: 181`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 469`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 37`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Documentation Blocks `doc: 35`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.223
  * `Betweenness (structural):` 0.000904 | `Closeness (structural):` 0.10874
  * `Imports (Out-Degree: 12):` argparse, array, brotli, brotlicffi, collections, fontTools, fontTools.misc, fontTools.misc.arrayTools...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/misc/psCharStrings.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.059)
- **Top Global Matches:** file_cluster_12: 6.059, file_cluster_15: 7.461, file_cluster_16: 8.962
- **Magnitude:** 1846.42 | **LOC:** 1512 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **6**; blast radius 2.8; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (83.7%)
- **Documentation Coverage:** 95.3623% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `encodeFloat` **(Compute Cores)** (Impact: 28.0)
    * *Intent:* # For CFF only, used in cffLib if f == 0.0: # 0.0 == +0.0 == -0.0 return realZeroBytes # Note: 14 de...
  * `toXML` **(Many-Argument Workhorses)** (Impact: 27.9)
  * `compile` **(Defensive Guards)** (Impact: 26.4)
  * `execute` **(Many-Argument Workhorses)** (Impact: 25.6)
  * `encodeInt` **(Many-Argument Workhorses)** (Impact: 23.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 270 instances
* *Api Near Db Sink:* 8 instances
* *State Mutation (weighted view):* 985
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 157`, Structural Keywords (return/def/void/export) `structural_boundaries: 281`, Calls & Signatures With Arguments `args: 175`, Function Declarations `func_start: 174`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 445`, Commented-Out Code `dead_code: 6`, FIXME / HACK Markers `fragile_debt: 6`, Duplicated Logic `duplicate_logic: 42`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 175`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.8
  * `Betweenness (structural):` 0.001186 | `Closeness (structural):` 0.11161
  * `Imports (Out-Degree: 4):` fontTools.encodings.StandardEncoding, fontTools.misc.fixedTools, fontTools.misc.textTools, fontTools.pens.boundsPen, logging, struct
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/ufoLib/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.894)
- **Top Global Matches:** file_cluster_4: 9.894, file_cluster_5: 10.003, file_cluster_12: 10.673
- **Magnitude:** 1729.7 | **LOC:** 2576 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **19**; blast radius 2.093; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 49.2308% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 89.7)
  * `getGlyphSet` **(Many-Argument Workhorses)** (Impact: 48.5)
  * `renameGlyphSet` **(Many-Argument Workhorses)** (Impact: 40.7)
  * `writeKerning` **(Many-Argument Workhorses)** (Impact: 36.8)
    * *Intent:* # kerning.plist
  * `_getGlyphSetFormatVersion3` **(Many-Argument Workhorses)** (Impact: 36.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 233 instances
* *State Mutation (weighted view):* 759
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 303`, Structural Keywords (return/def/void/export) `structural_boundaries: 383`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 76`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 79`, State Mutation `state_mutation: 293`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 56`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 92`, Documentation Blocks `doc: 57`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.093
  * `Betweenness (structural):` 0.000337 | `Closeness (structural):` 0.015204
  * `Imports (Out-Degree: 11):` __future__, collections, copy, doctest, enum, fontTools.annotations, fontTools.misc, fontTools.misc.filesystem._base...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/varLib/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.452)
- **Top Global Matches:** file_cluster_8: 6.452, file_cluster_6: 13.217, file_cluster_4: 21.89
- **Magnitude:** 1717.74 | **LOC:** 1583 | **CtrlFlow:** 26.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **38**; blast radius 1.687; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.2%)
- **Documentation Coverage:** 78.9474% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build` **(Many-Argument Workhorses)** (Impact: 106.1)
  * `load_designspace` **(Many-Argument Workhorses)** (Impact: 88.4)
    * *Intent:* # TODO: remove this and always assume 'designspace' is a DesignSpaceDocument, # never a file path, a...
  * `_add_avar` **(Many-Argument Workhorses)** (Impact: 80.7)
    * *Intent:* """ Add 'avar' table to font. axes is an ordered dictionary of AxisDescriptor objects. """
  * `_merge_TTHinting` **(Many-Argument Workhorses)** (Impact: 49.4)
    * *Intent:* # TODO: Modify gasp table to deactivate gridfitting for all ranges?
  * `_add_VHVAR` **(Many-Argument Workhorses)** (Impact: 42.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 285 instances
* *State Mutation (weighted view):* 909
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 267`, Structural Keywords (return/def/void/export) `structural_boundaries: 170`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 339`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 11`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 12`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.687
  * `Betweenness (structural):` 0.001964 | `Closeness (structural):` 0.027692
  * `Imports (Out-Degree: 31):` ..otlLib.builder, .cff, .errors, argparse, collections, copy, doctest, fontTools...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/ttLib/tables/otBase.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.416)
- **Top Global Matches:** file_cluster_12: 6.416, file_cluster_15: 9.232, file_cluster_7: 9.319
- **Magnitude:** 1671.16 | **LOC:** 1459 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **47** in-repo importer(s); it depends on **12**; blast radius 21.49; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 92.8315% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compile` **(Many-Argument Workhorses)** (Impact: 63.0)
  * `_gatherGraphForHarfbuzz` **(Many-Argument Workhorses)** (Impact: 39.8)
  * `_gatherTables` **(Many-Argument Workhorses)** (Impact: 36.7)
    * *Intent:* # Convert table references in self.items tree to a flat # list of tables in depth-first traversal or...
  * `decompile` **(Stateful Encapsulated Methods)** (Impact: 34.0)
  * `compile` **(Many-Argument Workhorses)** (Impact: 33.9)
    * *Intent:* """Compiles the table into binary. Called automatically on save."""
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 230 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 781
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 224`, Structural Keywords (return/def/void/export) `structural_boundaries: 316`, Calls & Signatures With Arguments `args: 128`, Function Declarations `func_start: 128`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 321`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 117`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 77`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.49
  * `Betweenness (structural):` 0.007825 | `Closeness (structural):` 0.140609
  * `Imports (Out-Degree: 4):` .DefaultTable, .otTables, array, enum, fontTools.config, fontTools.misc.textTools, functools, logging...
  * `Imported By (In-Degree: 47):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/ttLib/ttFont.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.305)
- **Top Global Matches:** file_cluster_5: 7.305, file_cluster_0: 9.179, file_cluster_12: 9.653
- **Magnitude:** 1495.4 | **LOC:** 1682 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **164** in-repo importer(s); it depends on **28**; blast radius 35.187; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (84.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.5%)
- **Documentation Coverage:** 82.9609% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 91.2)
  * `_saveXML` **(Many-Argument Workhorses)** (Impact: 56.4)
  * `getGlyphSet` **(Many-Argument Workhorses)** (Impact: 31.6)
  * `save` **(Many-Argument Workhorses)** (Impact: 30.8)
  * `_tableToXML` **(Stateful Encapsulated Methods)** (Impact: 23.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 155 instances
* *State Mutation (weighted view):* 490
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 164`, Structural Keywords (return/def/void/export) `structural_boundaries: 377`, Calls & Signatures With Arguments `args: 224`, Function Declarations `func_start: 224`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 180`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 132`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 42`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 35.187
  * `Betweenness (structural):` 0.077343 | `Closeness (structural):` 0.240915
  * `Imports (Out-Degree: 96):` .macUtils, .reorderGlyphs, .tables, .tables.DefaultTable, __future__, collections.abc, fontTools, fontTools.config...
  * `Imported By (In-Degree: 164):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/ttLib/tables/TupleVariation.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.072)
- **Top Global Matches:** file_cluster_12: 7.072, file_cluster_9: 9.181, file_cluster_7: 9.465
- **Magnitude:** 1325.78 | **LOC:** 887 | **CtrlFlow:** 26.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **9**; blast radius 2.116; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.2%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (79.6%)
- **Documentation Coverage:** 82.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decompileTupleVariation_` **(Many-Argument Workhorses)** (Impact: 44.6)
  * `encodeDeltaRunAsWords_` **(Many-Argument Workhorses)** (Impact: 31.6)
  * `compileTupleVariationStore` **(Many-Argument Workhorses)** (Impact: 30.1)
  * `decompilePoints_` **(Many-Argument Workhorses)** (Impact: 29.3)
    * *Intent:* """(numPoints, data, offset, tableTag) --> ([point1, point2, ...], newOffset)"""
  * `compileDeltaValues_` **(Many-Argument Workhorses)** (Impact: 28.6)
    * *Intent:* """[value1, value2, value3, ...] --> bytearray Emits a sequence of runs. Each run starts with a byte...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 252 instances
* *State Mutation (weighted view):* 793
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 162`, Structural Keywords (return/def/void/export) `structural_boundaries: 120`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 289`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 36`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.116
  * `Betweenness (structural):` 0.000141 | `Closeness (structural):` 0.12836
  * `Imports (Out-Degree: 3):` array, collections, fontTools.misc.fixedTools, fontTools.misc.textTools, fontTools.varLib.iup, logging, struct, sys...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/voltLib/voltToFea.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.575)
- **Top Global Matches:** file_cluster_6: 8.575, file_cluster_4: 13.717, file_cluster_8: 14.792
- **Magnitude:** 1322.5 | **LOC:** 912 | **CtrlFlow:** 33.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 1.141; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.4%)
- **Documentation Coverage:** 90.3226% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_gposLookup` **(Many-Argument Workhorses)** (Impact: 84.6)
  * `_buildFeatureFile` **(Many-Argument Workhorses)** (Impact: 66.7)
  * `_lookupDefinition` **(Many-Argument Workhorses)** (Impact: 54.9)
  * `_gsubLookup` **(Many-Argument Workhorses)** (Impact: 54.7)
  * `_collectStatements` **(Defensive Guards)** (Impact: 44.2)
    * *Intent:* # Collect glyph difinitions first, as we need them to map VOLT glyph names to font glyph name. for s...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 237 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 754
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 210`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 280`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 5`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.141
  * `Betweenness (structural):` 0.000335 | `Closeness (structural):` 0.002695
  * `Imports (Out-Degree: 7):` argparse, fontTools, fontTools.feaLib, fontTools.ttLib, fontTools.voltLib, fontTools.voltLib.parser, graphlib, io...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/ttLib/tables/S__i_l_f.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.596)
- **Top Global Matches:** file_cluster_4: 7.596, file_cluster_12: 10.125, file_cluster_9: 11.8
- **Magnitude:** 1274.24 | **LOC:** 1041 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 0.905; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fromXML` **(Many-Argument Workhorses)** (Impact: 74.4)
  * `fromXML` **(Many-Argument Workhorses)** (Impact: 74.3)
  * `fromXML` **(Many-Argument Workhorses)** (Impact: 32.9)
  * `decompile` **(Many-Argument Workhorses)** (Impact: 30.1)
  * `decompile` **(Many-Argument Workhorses)** (Impact: 29.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 222 instances
* *State Mutation (weighted view):* 733
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 177`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 289`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 28`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.905
  * `Betweenness (structural):` 0.000157 | `Closeness (structural):` 0.149444
  * `Imports (Out-Degree: 5):` .DefaultTable, .grUtils, array, fontTools.misc, fontTools.misc.fixedTools, fontTools.misc.textTools, functools, re...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `fonttools-4.62.1/Lib/fontTools/varLib/interpolatable.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.345)
- **Top Global Matches:** file_cluster_6: 7.345, file_cluster_8: 12.837, file_cluster_4: 13.594
- **Magnitude:** 1220.34 | **LOC:** 1210 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **28**; blast radius 0.715; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.5%)
- **Documentation Coverage:** 76.9231% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_gen` **(Many-Argument Workhorses)** (Impact: 301.4)
  * `main` **(Many-Argument Workhorses)** (Impact: 196.6)
    * *Intent:* """Test for interpolatability issues between fonts"""
  * `_populate` **(Defensive Guards)** (Impact: 11.4)
  * `grand_parent` **(Compute Cores)** (Impact: 9.1)
  * `draw` **(Compute Cores)** (Impact: 8.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 196 instances
* *State Mutation (weighted view):* 641
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 190`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 249`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 9`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 2`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.715
  * `Betweenness (structural):` 8.8e-05 | `Closeness (structural):` 0.001348
  * `Imports (Out-Degree: 18):` .interpolatableHelpers, .interpolatablePlot, .interpolatableTestContourOrder, .interpolatableTestStartingPoint, argparse, base64, collections, fontTools...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `fonttools-4.62.1/Tests/feaLib/error_test.py` (PYTHON) | Magnitude: 8.46 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 8), Test Assertions (test: 7), Imports & Includes (import: 4)
- `fonttools-4.62.1/Lib/fontTools/ttLib/tables/__init__.py` (PYTHON) | Magnitude: 8.1 | Delta: **0.232** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 164), Space Indentation (indent_spaces: 83), Imports & Includes (import: 82), Branches & Conditionals (branch: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `fonttools-4.62.1/Tests/pens/filterPen_test.py` (PYTHON) | Magnitude: 139.84 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 258), Structural Keywords (return/def/void/export) (structural_boundaries: 85), Variable Declarations (core_var_decl: 40), State Mutation (state_mutation: 38)
- `fonttools-4.62.1/Lib/fontTools/pens/svgPathPen.py` (PYTHON) | Magnitude: 212.5 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 139), State Mutation (state_mutation: 70), Variable Declarations (core_var_decl: 50), snake_case Names (design_snake_case: 49)
- `fonttools-4.62.1/Lib/fontTools/cffLib/transforms.py` (PYTHON) | Magnitude: 527.26 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 349), State Mutation (state_mutation: 102), Branches & Conditionals (branch: 88), Structural Keywords (return/def/void/export) (structural_boundaries: 76)
- `fonttools-4.62.1/Tests/feaLib/variableScalar_test.py` (PYTHON) | Magnitude: 72.3 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), Variable Declarations (core_var_decl: 40), snake_case Names (design_snake_case: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 39)
- `fonttools-4.62.1/Tests/ttLib/tables/_g_l_y_f_test.py` (PYTHON) | Magnitude: 654.02 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 863), State Mutation (state_mutation: 307), Structural Keywords (return/def/void/export) (structural_boundaries: 246), Variable Declarations (core_var_decl: 192)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `fonttools-4.62.1/Tests/ufoLib/filenames_test.py` (PYTHON) | Magnitude: 43.82 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Test Assertions (test: 41), State Mutation (state_mutation: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 14)
- `fonttools-4.62.1/Tests/ttLib/reorderGlyphs_test.py` (PYTHON) | Magnitude: 43.06 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), State Mutation (state_mutation: 27), Variable Declarations (core_var_decl: 26), snake_case Names (design_snake_case: 25)
- `fonttools-4.62.1/Tests/varLib/stat_test.py` (PYTHON) | Magnitude: 50.02 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 193), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Variable Declarations (core_var_decl: 10), State Mutation (state_mutation: 9)
- `fonttools-4.62.1/Tests/ttLib/sfnt_test.py` (PYTHON) | Magnitude: 47.9 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Defensive Checks (assert/try/guards) (safety: 20), State Mutation (state_mutation: 19)
- `fonttools-4.62.1/Lib/fontTools/ttLib/ttVisitor.py` (PYTHON) | Magnitude: 25.0 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Branches & Conditionals (branch: 4), Public / Exported Surface (api: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `fonttools-4.62.1/Tests/otlLib/mock_builder_test.py` (PYTHON) | Magnitude: 28.46 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 21), State Mutation (state_mutation: 11), Variable Declarations (core_var_decl: 9)
- `fonttools-4.62.1/Tests/encodings/codecs_test.py` (PYTHON) | Magnitude: 11.94 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Test Assertions (test: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 5)
- `fonttools-4.62.1/Tests/svgLib/path/parser_test.py` (PYTHON) | Magnitude: 60.12 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 316), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Variable Declarations (core_var_decl: 21), snake_case Names (design_snake_case: 21)
- `fonttools-4.62.1/Tests/ttLib/tables/V_A_R_C_test.py` (PYTHON) | Magnitude: 58.52 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Variable Declarations (core_var_decl: 30), snake_case Names (design_snake_case: 28), State Mutation (state_mutation: 26)
- `fonttools-4.62.1/Tests/misc/textTools_test.py` (PYTHON) | Magnitude: 2.44 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Defensive Checks (assert/try/guards) (safety: 5), Space Indentation (indent_spaces: 5), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `fonttools-4.62.1/Lib/fontTools/pens/basePen.py` (PYTHON) | Magnitude: 292.92 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 209), Structural Keywords (return/def/void/export) (structural_boundaries: 79), State Mutation (state_mutation: 58), Variable Declarations (core_var_decl: 45)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `fonttools-4.62.1/Tests/ttLib/tables/ttProgram_test.py` (PYTHON) | Magnitude: 42.84 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 100), Structural Keywords (return/def/void/export) (structural_boundaries: 32), State Mutation (state_mutation: 24), Variable Declarations (core_var_decl: 23)
- `fonttools-4.62.1/Tests/misc/timeTools_test.py` (PYTHON) | Magnitude: 10.94 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Defensive Checks (assert/try/guards) (safety: 9), Test Assertions (test: 6)
- `fonttools-4.62.1/Tests/pens/roundingPen_test.py` (PYTHON) | Magnitude: 24.64 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 18), State Mutation (state_mutation: 9), Variable Declarations (core_var_decl: 9)
- `fonttools-4.62.1/Tests/mtiLib/mti_test.py` (PYTHON) | Magnitude: 84.22 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 461), Variable Declarations (core_var_decl: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 33), snake_case Names (design_snake_case: 26)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `fonttools-4.62.1/Lib/fontTools/ufoLib/__init__.py` (PYTHON) | Magnitude: 1729.7 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1623), Structural Keywords (return/def/void/export) (structural_boundaries: 383), Variable Declarations (core_var_decl: 370), Branches & Conditionals (branch: 303)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `fonttools-4.62.1/Lib/fontTools/pens/pointPen.py` (PYTHON) | Magnitude: 640.74 | Delta: **0.124** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 390), State Mutation (state_mutation: 122), Branches & Conditionals (branch: 94), Variable Declarations (core_var_decl: 92)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `fonttools-4.62.1/Lib/fontTools/ttLib/tables/_l_t_a_g.py` (PYTHON) | Magnitude: 85.02 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), State Mutation (state_mutation: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Variable Declarations (core_var_decl: 15)
- `fonttools-4.62.1/Lib/fontTools/ttLib/tables/L_T_S_H_.py` (PYTHON) | Magnitude: 61.1 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 15), State Mutation (state_mutation: 13), Variable Declarations (core_var_decl: 10)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `fonttools-4.62.1/Lib/fontTools/ttLib/ttFont.py` -> **Severity: 7.734** (Bridge: 0.0773 * Flux: 99.9999%)
- `fonttools-4.62.1/Lib/fontTools/ttLib/tables/DefaultTable.py` -> **Severity: 1.781** (Bridge: 0.0179 * Flux: 99.6316%)
- `fonttools-4.62.1/Lib/fontTools/ttLib/tables/otTables.py` -> **Severity: 1.152** (Bridge: 0.0115 * Flux: 100.0%)
- `fonttools-4.62.1/Lib/fontTools/ttLib/tables/otBase.py` -> **Severity: 0.783** (Bridge: 0.0078 * Flux: 100.0%)
- `fonttools-4.62.1/Lib/fontTools/ttLib/ttGlyphSet.py` -> **Severity: 0.695** (Bridge: 0.0069 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `fonttools-4.62.1/Lib/fontTools/misc/textTools.py` -> **Severity: 21.086** (Embedded: 0.2808 * Error Risk: 75.0906%)
- `fonttools-4.62.1/Lib/fontTools/misc/loggingTools.py` -> **Severity: 19.486** (Embedded: 0.2234 * Error Risk: 87.239%)
- `fonttools-4.62.1/Lib/fontTools/ttLib/tables/DefaultTable.py` -> **Severity: 16.53** (Embedded: 0.2066 * Error Risk: 80.0%)
- `fonttools-4.62.1/Lib/fontTools/ttLib/ttFont.py` -> **Severity: 16.51** (Embedded: 0.2409 * Error Risk: 68.5294%)
- `fonttools-4.62.1/Lib/fontTools/misc/xmlWriter.py` -> **Severity: 14.496** (Embedded: 0.1834 * Error Risk: 79.0447%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `fonttools-4.62.1/Lib/fontTools/misc/textTools.py` -> **Severity: 4610.496** (Blast Radius: 58.003 * Doc Risk: 79.4872%)
- `fonttools-4.62.1/Lib/fontTools/ttLib/__init__.py` -> **Severity: 3349.5** (Blast Radius: 33.495 * Doc Risk: 100.0%)
- `fonttools-4.62.1/Lib/fontTools/ttLib/ttFont.py` -> **Severity: 2919.145** (Blast Radius: 35.187 * Doc Risk: 82.9609%)
- `fonttools-4.62.1/Lib/fontTools/ttLib/tables/DefaultTable.py` -> **Severity: 2301.1** (Blast Radius: 23.011 * Doc Risk: 100.0%)
- `fonttools-4.62.1/Lib/fontTools/ttLib/tables/otBase.py` -> **Severity: 1994.949** (Blast Radius: 21.49 * Doc Risk: 92.8315%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 183 literal sites + 7 sites through wrappers = 190
- **`panics_and_aborts`:** 1343 literal sites + 17 sites through wrappers = 1360

- `_raise_serialization_error` (function, panics_and_aborts, primitive): 6 call sites in 1 files -- `fonttools-4.62.1/Lib/fontTools/misc/etree.py`
- `raise_exception` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `fonttools-4.62.1/Tests/ttx/ttx_test.py`
- `_make_element` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `fonttools-4.62.1/Lib/fontTools/misc/plistlib/__init__.py`
- `dump` (function, debug_prints, primitive): 2 call sites in 1 files -- `fonttools-4.62.1/Tests/ttLib/tables/C_O_L_R_test.py`
- `usage` (function, debug_prints, primitive): 2 call sites in 1 files -- `fonttools-4.62.1/Lib/fontTools/subset/__init__.py`
- `usage` (function, debug_prints, primitive): 2 call sites in 1 files -- `fonttools-4.62.1/MetaTools/roundTrip.py`
- `usage` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `fonttools-4.62.1/MetaTools/roundTrip.py`
- `_raise_incompatible_point` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `fonttools-4.62.1/Lib/fontTools/qu2cu/qu2cu.py`
- `dump` (function, debug_prints, primitive): 1 call sites in 1 files -- `fonttools-4.62.1/Tests/ttLib/tables/S_V_G__test.py`
- `getFormatSwitchingBaseTableClass` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `fonttools-4.62.1/Lib/fontTools/ttLib/tables/otBase.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 32132 call pairs -- scoped 44.4%, unique 0.0%, ambiguous 18.6%, external 37.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 32132 | 44.4% | 0.0% | 18.6% | 37.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 444 source files by call graph, 0 headers by include count, 299 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `fonttools-4.62.1/Lib/fontTools/ttLib/ttFont.py` | 152 (+28 possible) | 567 | 423 |
| `fonttools-4.62.1/Lib/fontTools/misc/textTools.py` | 104 (+2 possible) | 298 | 530 |
| `fonttools-4.62.1/Lib/fontTools/cu2qu/ufo.py` | 81 | 186 | 209 |
| `fonttools-4.62.1/Lib/fontTools/misc/xmlWriter.py` | 74 | 188 | 196 |
| `fonttools-4.62.1/Lib/fontTools/misc/loggingTools.py` | 68 (+48 possible) | 171 | 449 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 85 | 85 | 0 |
| brotli | 3 | 3 | 0 |
| brotlicffi | 3 | 3 | 0 |
| lxml | 3 | 3 | 0 |
| matplotlib | 3 | 3 | 0 |
| pathops | 3 | 3 | 0 |
| unicodedata2 | 3 | 3 | 0 |
| AppKit | 2 | 2 | 0 |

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
