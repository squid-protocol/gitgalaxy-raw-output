# ARCHITECTURAL_BRIEF: docstring-parser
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
- **Scope:** 23 analyzed artifact(s), 3770 LOC.
- **Load-bearing artifact:** `docstring_parser-0.17.0/docstring_parser/common.py` -- 13 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `docstring_parser-0.17.0/.github/workflows/build.yml` -- pulls in 6 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `docstring_parser-0.17.0/docstring_parser/google.py` at magnitude 520.34 (structural weight, not risk).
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
| Total Artifacts | 29 |
| Analyzed Artifacts (Scanned) | 23 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 6 |
| Total LOC | 3770 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 79.3% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.1843 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4037 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.5862 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 18 | 3667 | 78.3% |
| MARKDOWN | 3 | 0 | 13.0% |
| YAML | 2 | 103 | 8.7% |

## 4.1 SOURCE ENCODINGS
All 23 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 39%, Data / Markup / Trivial 26%, Large Core Modules (3) 9%, Many-Argument Workhorses Files 9%, Compute Cores Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 20 | 87.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 3 | 13.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 6*

**Composition by Extension & Reason:**
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.cfg`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 68.3 | 19.2 | 3.3 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 89.0 | 44.0 | 50.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 16.8 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 81.1 | 19.1 | 9.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 42.2 | 7.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 37.8 | 31.4 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 6 | 3 | 2 | `docstring_parser-0.17.0/docstring_parser/attrdoc.py` |
| cleanup | 13 | 5 | 3 | `docstring_parser-0.17.0/docstring_parser/tests/test_epydoc.py` |
| guards | 701 | 16 | 113 | `docstring_parser-0.17.0/docstring_parser/tests/test_google.py` |
| danger | 42 | 10 | 7 | `docstring_parser-0.17.0/docstring_parser/epydoc.py` |
| concurrency | 4 | 1 | 0 | `docstring_parser-0.17.0/docstring_parser/numpydoc.py` |
| connectivity | 156 | 18 | 17 | `docstring_parser-0.17.0/docstring_parser/tests/test_google.py` |
| io | 3 | 2 | 0 | `docstring_parser-0.17.0/.github/workflows/build.yml` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 41 | 4 | 12 | `docstring_parser-0.17.0/docstring_parser/numpydoc.py` |
| events | 0 | 0 | 0 | - |
| tests | 121 | 8 | 25 | `docstring_parser-0.17.0/docstring_parser/tests/test_google.py` |
| docs | 288 | 20 | 36 | `docstring_parser-0.17.0/docstring_parser/tests/test_google.py` |
| debt | 0 | 0 | 0 | - |
| mutation | 1035 | 17 | 160 | `docstring_parser-0.17.0/docstring_parser/google.py` |
| dead_code | 79 | 8 | 15 | `docstring_parser-0.17.0/docstring_parser/tests/test_google.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `docstring_parser-0.17.0/.github/workflows/build.yml` (Hits: 2)
- `docstring_parser-0.17.0/.github/workflows/apidocs.yml` (Hits: 1)
- `docstring_parser-0.17.0/CHANGELOG.md` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **common.py** (`docstring_parser-0.17.0/docstring_parser/common.py`) — 13 inbound connections
2. **parser.py** (`docstring_parser-0.17.0/docstring_parser/parser.py`) — 4 inbound connections
3. **epydoc.py** (`docstring_parser-0.17.0/docstring_parser/epydoc.py`) — 2 inbound connections
4. **google.py** (`docstring_parser-0.17.0/docstring_parser/google.py`) — 2 inbound connections
5. **numpydoc.py** (`docstring_parser-0.17.0/docstring_parser/numpydoc.py`) — 2 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **build.yml** (`docstring_parser-0.17.0/.github/workflows/build.yml`) — 6 outbound dependencies
2. **attrdoc.py** (`docstring_parser-0.17.0/docstring_parser/attrdoc.py`) — 6 outbound dependencies
3. **google.py** (`docstring_parser-0.17.0/docstring_parser/google.py`) — 6 outbound dependencies
4. **numpydoc.py** (`docstring_parser-0.17.0/docstring_parser/numpydoc.py`) — 6 outbound dependencies
5. **util.py** (`docstring_parser-0.17.0/docstring_parser/util.py`) — 6 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `compose` **(Many-Argument Workhorses)** (@ `docstring_parser-0.17.0/docstring_parser/numpydoc.py`) -> Impact: **111.6** | LOC: 152
  * *Intent:* # pylint: disable=W0613 docstring: Docstring, rendering_style: RenderingStyle = RenderingStyle.COMPACT, indent: str = " ", ) -> str: """Render a parse...
- `compose` **(Many-Argument Workhorses)** (@ `docstring_parser-0.17.0/docstring_parser/google.py`) -> Impact: **95.5** | LOC: 111
- `parse` **(Compute Cores)** (@ `docstring_parser-0.17.0/docstring_parser/epydoc.py`) -> Impact: **67.6** | LOC: 165
  * *Intent:* """Parse the epydoc-style docstring into its components. :returns: parsed docstring """
- `compose` **(Many-Argument Workhorses)** (@ `docstring_parser-0.17.0/docstring_parser/rest.py`) -> Impact: **60.1** | LOC: 82
- `compose` **(Many-Argument Workhorses)** (@ `docstring_parser-0.17.0/docstring_parser/epydoc.py`) -> Impact: **47.7** | LOC: 74
- `combine_docstrings` **(Many-Argument Workhorses)** (@ `docstring_parser-0.17.0/docstring_parser/util.py`) -> Impact: **42.0** | LOC: 124
- `parse` **(Defensive Guards)** (@ `docstring_parser-0.17.0/docstring_parser/rest.py`) -> Impact: **40.5** | LOC: 74
  * *Intent:* """Parse the ReST-style docstring into its components. :returns: parsed docstring """
- `parse` **(Many-Argument Workhorses)** (@ `docstring_parser-0.17.0/docstring_parser/google.py`) -> Impact: **39.1** | LOC: 89
  * *Intent:* """Parse the Google-style docstring into its components. :returns: parsed docstring """
- `_build_meta` **(Many-Argument Workhorses)** (@ `docstring_parser-0.17.0/docstring_parser/rest.py`) -> Impact: **36.7** | LOC: 75
- `process_one` **(Defensive Guards)** (@ `docstring_parser-0.17.0/docstring_parser/google.py`) -> Impact: **25.9** | LOC: 38

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `docstring_parser-0.17.0/docstring_parser` | 9 | 2184.92 | 41.05% | 0.0% |
| `docstring_parser-0.17.0/docstring_parser/tests` | 9 | 535.64 | 0.8% | 0.0% |
| `docstring_parser-0.17.0/.github/workflows` | 2 | 11.06 | 3.45% | 0.0% |
| `docstring_parser-0.17.0` | 3 | 3.64 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `docstring_parser-0.17.0/docstring_parser/attrdoc.py` -> **100.0%** Exposure
- `docstring_parser-0.17.0/docstring_parser/epydoc.py` -> **100.0%** Exposure
- `docstring_parser-0.17.0/docstring_parser/google.py` -> **100.0%** Exposure
- `docstring_parser-0.17.0/docstring_parser/numpydoc.py` -> **100.0%** Exposure
- `docstring_parser-0.17.0/docstring_parser/rest.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `docstring_parser-0.17.0/docstring_parser/tests/test_google.py` -> **22** Orphaned Functions | **0** Duplicates
- `docstring_parser-0.17.0/docstring_parser/tests/test_numpydoc.py` -> **17** Orphaned Functions | **0** Duplicates
- `docstring_parser-0.17.0/docstring_parser/tests/test_epydoc.py` -> **15** Orphaned Functions | **0** Duplicates
- `docstring_parser-0.17.0/docstring_parser/tests/test_rest.py` -> **14** Orphaned Functions | **0** Duplicates
- `docstring_parser-0.17.0/docstring_parser/tests/test_parse_from_object.py` -> **5** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `64` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `docstring_parser-0.17.0/docstring_parser/google.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.98)
- **Top Global Matches:** file_cluster_8: 6.98, file_cluster_6: 11.681, file_cluster_4: 20.148
- **Magnitude:** 520.34 | **LOC:** 415 | **CtrlFlow:** 29.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 43.971; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compose` **(Many-Argument Workhorses)** (Impact: 95.5)
  * `parse` **(Many-Argument Workhorses)** (Impact: 39.1)
    * *Intent:* """Parse the Google-style docstring into its components. :returns: parsed docstring """
  * `process_one` **(Defensive Guards)** (Impact: 25.9)
  * `_build_multi_meta` **(Stateful Encapsulated Methods)** (Impact: 22.1)
  * `_build_meta` **(Stateful Encapsulated Methods)** (Impact: 21.8)
    * *Intent:* """Build docstring element. :param text: docstring element text :param title: title of section conta...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 86 instances
* *State Mutation (weighted view):* 268
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 96`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 43.971
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.171329
  * `Imports (Out-Degree: 1):` .common, collections, enum, inspect, re, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `docstring_parser-0.17.0/docstring_parser/numpydoc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.629)
- **Top Global Matches:** file_cluster_4: 7.629, file_cluster_12: 8.709, file_cluster_16: 9.756
- **Magnitude:** 520.32 | **LOC:** 533 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 54.048; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.4%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 61.1111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compose` **(Many-Argument Workhorses)** (Impact: 111.6)
    * *Intent:* # pylint: disable=W0613 docstring: Docstring, rendering_style: RenderingStyle = RenderingStyle.COMPA...
  * `parse` **(Compute Cores)** (Impact: 22.9)
    * *Intent:* """Parse the numpy-style docstring into its components. :returns: parsed docstring """
  * `process_one` **(Defensive Guards)** (Impact: 18.2)
  * `_parse_item` **(Stateful Encapsulated Methods)** (Impact: 15.4)
  * `parse` **(Compute Cores)** (Impact: 13.3)
    * *Intent:* """Parse ``DocstringExample`` objects from the body of this section. :param text: section body text....
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 83 instances
* *State Mutation (weighted view):* 259
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 93`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 54.048
  * `Betweenness (structural):` 0.002165 | `Closeness (structural):` 0.171329
  * `Imports (Out-Degree: 1):` .common, inspect, itertools, re, textwrap, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `docstring_parser-0.17.0/docstring_parser/epydoc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 8.379)
- **Top Global Matches:** file_cluster_3: 8.379, file_cluster_8: 21.284, file_cluster_6: 33.881
- **Magnitude:** 376.58 | **LOC:** 270 | **CtrlFlow:** 28.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 43.971; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.0%), Complexity Load (formerly Cognitive Load) (68.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 55.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Compute Cores)** (Impact: 67.6)
    * *Intent:* """Parse the epydoc-style docstring into its components. :returns: parsed docstring """
  * `compose` **(Many-Argument Workhorses)** (Impact: 47.7)
  * `process_desc` **(Compute Cores)** (Impact: 12.8)
  * `_clean_str` **(Encapsulated Accessors)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 77 instances
* *State Mutation (weighted view):* 238
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 84`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 43.971
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.171329
  * `Imports (Out-Degree: 1):` .common, inspect, re, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `docstring_parser-0.17.0/docstring_parser/rest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 23.776)
- **Top Global Matches:** file_cluster_3: 23.776, file_cluster_1: 25.497, file_cluster_8: 45.296
- **Magnitude:** 360.8 | **LOC:** 260 | **CtrlFlow:** 32.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 43.971; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (51.2%)
- **Documentation Coverage:** 55.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compose` **(Many-Argument Workhorses)** (Impact: 60.1)
  * `parse` **(Defensive Guards)** (Impact: 40.5)
    * *Intent:* """Parse the ReST-style docstring into its components. :returns: parsed docstring """
  * `_build_meta` **(Many-Argument Workhorses)** (Impact: 36.7)
  * `process_desc` **(Compute Cores)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 69 instances
* *State Mutation (weighted view):* 207
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 69`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 43.971
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.171329
  * `Imports (Out-Degree: 1):` .common, inspect, re, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `docstring_parser-0.17.0/docstring_parser/tests/test_google.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.819)
- **Top Global Matches:** file_cluster_13: 6.819, file_cluster_11: 6.979, file_cluster_2: 7.316
- **Magnitude:** 122.6 | **LOC:** 1001 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 23.712; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (23.4%), Connectivity (formerly Api Exposure) (9.1%)
- **Documentation Coverage:** 9.0909% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_returns` **(Defensive Guards)** (Impact: 5.9)
    * *Intent:* """Test parsing returns."""
  * `test_params` **(Defensive Guards)** (Impact: 3.7)
    * *Intent:* """Test parsing params."""
  * `test_attributes` **(Defensive Guards)** (Impact: 3.7)
    * *Intent:* """Test parsing attributes."""
  * `test_google_parser_custom_sections` **(Defensive Guards)** (Impact: 3.4)
    * *Intent:* """Test parsing an unknown section with custom GoogleParser configuration. """
  * `test_meta_newlines` **(Defensive Guards)** (Impact: 3.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 199`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`
* *Risk/State:* State Mutation `state_mutation: 35`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 167`, Documentation Blocks `doc: 49`, Test Assertions `test: 32`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.712
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` docstring_parser.common, docstring_parser.google, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docstring_parser-0.17.0/docstring_parser/common.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.03)
- **Top Global Matches:** file_cluster_0: 7.03, file_cluster_5: 7.874, file_cluster_12: 9.152
- **Magnitude:** 121.88 | **LOC:** 230 | **CtrlFlow:** 11.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **2**; blast radius 299.159; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (81.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.8%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `description` **(Generic / Templated Code)** (Impact: 7.9)
    * *Intent:* """Return the full description of the function Returns None if the docstring did not include any des...
  * `returns` **(Defensive Guards)** (Impact: 4.7)
    * *Intent:* """Return a single information on function return. Takes the first return information. """
  * `raises` **(Defensive Guards)** (Impact: 4.6)
    * *Intent:* """Return a list of information on the exceptions that the function may raise. """
  * `many_returns` **(Defensive Guards)** (Impact: 4.5)
    * *Intent:* """Return a list of information on function return."""
  * `deprecation` **(Defensive Guards)** (Impact: 4.5)
    * *Intent:* """Return a single information on function deprecation notes."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 39`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 299.159
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.601604
  * `Imports (Out-Degree: 0):` enum, typing
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `docstring_parser-0.17.0/docstring_parser/util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 7.871)
- **Top Global Matches:** file_cluster_1: 7.871, file_cluster_3: 48.47, file_cluster_8: 70.197
- **Magnitude:** 119.54 | **LOC:** 146 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 43.363; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (77.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `combine_docstrings` **(Many-Argument Workhorses)** (Impact: 42.0)
  * `wrapper` **(Compute Cores)** (Impact: 25.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 17`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 43.363
  * `Betweenness (structural):` 0.012987 | `Closeness (structural):` 0.102273
  * `Imports (Out-Degree: 2):` .common, .parser, collections, inspect, itertools, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `docstring_parser-0.17.0/docstring_parser/tests/test_numpydoc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.257)
- **Top Global Matches:** file_cluster_15: 7.257, file_cluster_2: 7.35, file_cluster_13: 7.489
- **Magnitude:** 110.08 | **LOC:** 1089 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 23.712; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (27.7%), Connectivity (formerly Api Exposure) (8.3%), Complexity Load (formerly Cognitive Load) (2.0%)
- **Documentation Coverage:** 29.4118% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_returns` **(Defensive Guards)** (Impact: 6.0)
    * *Intent:* """Test parsing returns."""
  * `test_examples` **(Defensive Guards)** (Impact: 5.8)
  * `test_params` **(Defensive Guards)** (Impact: 4.1)
    * *Intent:* """Test parsing params."""
  * `test_attributes` **(Defensive Guards)** (Impact: 4.1)
    * *Intent:* """Test parsing attributes."""
  * `test_simple_sections` **(Defensive Guards)** (Impact: 3.2)
    * *Intent:* """Test parsing simple sections."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 180`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`
* *Risk/State:* State Mutation `state_mutation: 27`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 158`, Documentation Blocks `doc: 36`, Test Assertions `test: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.712
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` docstring_parser.numpydoc, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docstring_parser-0.17.0/docstring_parser/attrdoc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.182)
- **Top Global Matches:** file_cluster_12: 7.182, file_cluster_5: 8.134, file_cluster_15: 9.53
- **Magnitude:** 101.94 | **LOC:** 127 | **CtrlFlow:** 23.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 33.893; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (59.0%), Connectivity (formerly Api Exposure) (51.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 58.8235% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_attr_docs` **(Defensive Guards)** (Impact: 9.9)
  * `ast_get_attribute` **(Defensive Guards)** (Impact: 9.3)
  * `add_attribute_docstrings` **(Compute Cores)** (Impact: 8.1)
  * `visit` **(Defensive Guards)** (Impact: 7.5)
  * `ast_unparse` **(Defensive Guards)** (Impact: 6.2)
    * *Intent:* """Convert the AST node to source code as a string."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 17`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 33.893
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.136364
  * `Imports (Out-Degree: 1):` .common, ast, inspect, textwrap, types, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `docstring_parser-0.17.0/docstring_parser/tests/test_rest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.775)
- **Top Global Matches:** file_cluster_11: 6.775, file_cluster_13: 6.888, file_cluster_2: 7.398
- **Magnitude:** 79.92 | **LOC:** 543 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 23.712; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (22.2%), Connectivity (formerly Api Exposure) (8.6%)
- **Documentation Coverage:** 14.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_params` **(Defensive Guards)** (Impact: 4.2)
    * *Intent:* """Test parsing params."""
  * `test_meta_newlines` **(Defensive Guards)** (Impact: 3.4)
  * `test_returns` **(Defensive Guards)** (Impact: 3.4)
    * *Intent:* """Test parsing returns."""
  * `test_yields` **(Defensive Guards)** (Impact: 2.9)
    * *Intent:* """Test parsing yields."""
  * `test_long_description` **(Defensive Guards)** (Impact: 2.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 138`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`
* *Risk/State:* State Mutation `state_mutation: 25`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 113`, Documentation Blocks `doc: 45`, Test Assertions `test: 23`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.712
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` docstring_parser.common, docstring_parser.rest, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docstring_parser-0.17.0/docstring_parser/tests/test_util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.787)
- **Top Global Matches:** file_cluster_6: 8.787, file_cluster_8: 13.039, file_cluster_4: 14.801
- **Magnitude:** 76.5 | **LOC:** 65 | **CtrlFlow:** 45.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 23.712; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (8.6%), Complexity Load (formerly Cognitive Load) (3.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_combine_docstrings` **(Defensive Guards)** (Impact: 19.9)
    * *Intent:* """Test combine_docstrings wrapper."""
  * `decorated1` **(Defensive Guards)** (Impact: 16.2)
    * *Intent:* """ :param arg_e: decorated :param arg_f: decorated """
  * `decorated2` **(Defensive Guards)** (Impact: 16.0)
  * `fun2` **(Defensive Guards)** (Impact: 9.4)
    * *Intent:* """short_description: fun2 long_description: fun2 :param arg_b: fun2 :param arg_c: fun2 :param arg_e...
  * `fun1` **(Defensive Guards)** (Impact: 9.3)
    * *Intent:* """short_description: fun1 :param arg_a: fun1 :param arg_b: fun1 :return: fun1 """
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 15`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.712
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` docstring_parser.common, docstring_parser.util
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docstring_parser-0.17.0/docstring_parser/tests/test_epydoc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.569)
- **Top Global Matches:** file_cluster_13: 6.569, file_cluster_11: 6.681, file_cluster_2: 7.088
- **Magnitude:** 76.12 | **LOC:** 725 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 23.712; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (31.3%), Connectivity (formerly Api Exposure) (8.4%)
- **Documentation Coverage:** 13.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_params` **(Defensive Guards)** (Impact: 3.6)
    * *Intent:* """Test parsing params."""
  * `test_meta_newlines` **(Defensive Guards)** (Impact: 3.1)
  * `test_long_description` **(Defensive Guards)** (Impact: 2.8)
  * `test_returns` **(Defensive Guards)** (Impact: 2.5)
    * *Intent:* """Test parsing returns."""
  * `test_yields` **(Defensive Guards)** (Impact: 2.5)
    * *Intent:* """Test parsing yields."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 19`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 84`, Documentation Blocks `doc: 29`, Test Assertions `test: 26`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.712
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` docstring_parser.common, docstring_parser.epydoc, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docstring_parser-0.17.0/docstring_parser/parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.607)
- **Top Global Matches:** file_cluster_12: 7.607, file_cluster_5: 9.317, file_cluster_15: 9.716
- **Magnitude:** 44.92 | **LOC:** 99 | **CtrlFlow:** 13.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 71.87; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (39.4%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Defensive Guards)** (Impact: 9.9)
    * *Intent:* """Parse the docstring into its components. :param text: docstring text to parse :param style: docst...
  * `parse_from_object` **(Compute Cores)** (Impact: 6.6)
  * `compose` **(Many-Argument Workhorses)** (Impact: 5.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 71.87
  * `Betweenness (structural):` 0.055195 | `Closeness (structural):` 0.189394
  * `Imports (Out-Degree: 6):` docstring_parser, docstring_parser.attrdoc, docstring_parser.common, inspect, typing
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `docstring_parser-0.17.0/docstring_parser/tests/test_parse_from_object.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.106)
- **Top Global Matches:** file_cluster_12: 7.106, file_cluster_7: 8.266, file_cluster_5: 9.848
- **Magnitude:** 27.92 | **LOC:** 111 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 23.712; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (15.8%), Connectivity (formerly Api Exposure) (9.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_from_class_attribute_docstrings` **(Defensive Guards)** (Impact: 2.2)
    * *Intent:* """Test the parse of attribute docstrings from a class."""
  * `test_from_function` **(Defensive Guards)** (Impact: 2.1)
    * *Intent:* """Test the parse of a function docstring."""
  * `a_function` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* """Short description Args: param1: Description for param1 param2: Description for param2 """
  * `test_from_class_without_source` **(Defensive Guards)** (Impact: 1.9)
    * *Intent:* """Test the parse of class when source is unavailable."""
  * `test_from_class_attribute_docstrings_without_type` **(Defensive Guards)** (Impact: 1.8)
    * *Intent:* """Test the parse of untyped attribute docstrings."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Documentation Blocks `doc: 14`, Test Assertions `test: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.712
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .test_parse_from_object, docstring_parser, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docstring_parser-0.17.0/docstring_parser/tests/test_parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 7.296)
- **Top Global Matches:** file_cluster_2: 7.296, file_cluster_15: 7.553, file_cluster_11: 7.795
- **Magnitude:** 25.98 | **LOC:** 224 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 23.712; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (10.0%), Connectivity (formerly Api Exposure) (5.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_numpydoc` **(Defensive Guards)** (Impact: 5.2)
    * *Intent:* """Test numpydoc-style parser autodetection."""
  * `test_google` **(Defensive Guards)** (Impact: 3.8)
    * *Intent:* """Test Google-style parser autodetection."""
  * `test_rest` **(Defensive Guards)** (Impact: 3.6)
    * *Intent:* """Test ReST-style parser autodetection."""
  * `test_autodetection_error_detection` **(I/O & Config Routines)** (Impact: 2.0)
    * *Intent:* """Test autodection for the case where one of the parsers throws an error and another one succeeds. ...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 75`, Documentation Blocks `doc: 8`, Test Assertions `test: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.712
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` docstring_parser.common, docstring_parser.parser, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docstring_parser-0.17.0/docstring_parser/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.257)
- **Top Global Matches:** file_cluster_2: 3.257, file_cluster_17: 4.564, file_cluster_13: 5.397
- **Magnitude:** 18.6 | **LOC:** 35 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 33.789; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (31.0%), Connectivity (formerly Api Exposure) (21.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 6`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 33.789
  * `Betweenness (structural):` 0.003247 | `Closeness (structural):` 0.045455
  * `Imports (Out-Degree: 3):` .common, .parser, .util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `docstring_parser-0.17.0/docstring_parser/tests/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.712
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docstring_parser-0.17.0/.github/workflows/build.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.83)
- **Top Global Matches:** file_cluster_2: 4.83, file_cluster_17: 6.314, file_cluster_11: 6.471
- **Magnitude:** 6.78 | **LOC:** 76 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 23.712; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.6%), Mutation Surface (formerly State Flux) (13.9%), Connectivity (formerly Api Exposure) (3.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Build package` **(I/O & Config Routines)** (Impact: 1.2)
  * `Install package` **(I/O & Config Routines)** (Impact: 1.1)
  * `Run tests` **(I/O & Config Routines)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 4`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.712
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` checkout@v4, download-artifact@v4, setup-python@v5, upload-artifact@v4, action@v3.0.1, v1
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docstring_parser-0.17.0/docstring_parser/tests/_pydoctor.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 7.441)
- **Top Global Matches:** file_cluster_14: 7.441, file_cluster_7: 8.143, file_cluster_5: 11.57
- **Magnitude:** 6.0 | **LOC:** 23 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 23.712; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (5.6%), Complexity Load (formerly Cognitive Load) (1.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `privacyClass` **(Parameter Forwarders)** (Impact: 3.8)
    * *Intent:* """Report the privacy level for an object. Hide the module 'docstring_parser.tests'. """
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.712
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` pydoctor.model
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docstring_parser-0.17.0/.github/workflows/apidocs.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.591)
- **Top Global Matches:** file_cluster_2: 5.591, file_cluster_17: 6.92, file_cluster_15: 6.998
- **Magnitude:** 4.28 | **LOC:** 42 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 23.712; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (4.1%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Install requirements for documentation generation` **(I/O & Config Routines)** (Impact: 2.1)
  * `Generate API documentation with pydoctor` **(I/O & Config Routines)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.712
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` checkout@master, setup-python@v5, actions-gh-pages@v4
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docstring_parser-0.17.0/README.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.64 | **LOC:** 82 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.712
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docstring_parser-0.17.0/CHANGELOG.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 42 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.712
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docstring_parser-0.17.0/LICENSE.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 22 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.712
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `docstring_parser-0.17.0/docstring_parser/tests/test_rest.py` (PYTHON) | Magnitude: 79.92 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 313), Structural Keywords (return/def/void/export) (structural_boundaries: 138), Defensive Checks (assert/try/guards) (safety: 113), Documentation Blocks (doc: 45)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `docstring_parser-0.17.0/docstring_parser/tests/test_epydoc.py` (PYTHON) | Magnitude: 76.12 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 380), Structural Keywords (return/def/void/export) (structural_boundaries: 110), Defensive Checks (assert/try/guards) (safety: 84), Documentation Blocks (doc: 29)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `docstring_parser-0.17.0/docstring_parser/tests/test_numpydoc.py` (PYTHON) | Magnitude: 110.08 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 575), Structural Keywords (return/def/void/export) (structural_boundaries: 180), Defensive Checks (assert/try/guards) (safety: 158), Documentation Blocks (doc: 36)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `docstring_parser-0.17.0/docstring_parser/parser.py` -> **Severity: 5.519** (Bridge: 0.0552 * Flux: 99.9996%)
- `docstring_parser-0.17.0/docstring_parser/util.py` -> **Severity: 1.299** (Bridge: 0.013 * Flux: 100.0%)
- `docstring_parser-0.17.0/docstring_parser/numpydoc.py` -> **Severity: 0.216** (Bridge: 0.0022 * Flux: 100.0%)
- `docstring_parser-0.17.0/docstring_parser/__init__.py` -> **Severity: 0.101** (Bridge: 0.0032 * Flux: 31.0026%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `docstring_parser-0.17.0/docstring_parser/common.py` -> **Severity: 36.579** (Embedded: 0.6016 * Error Risk: 60.8027%)
- `docstring_parser-0.17.0/docstring_parser/epydoc.py` -> **Severity: 15.256** (Embedded: 0.1713 * Error Risk: 89.0455%)
- `docstring_parser-0.17.0/docstring_parser/rest.py` -> **Severity: 14.518** (Embedded: 0.1713 * Error Risk: 84.736%)
- `docstring_parser-0.17.0/docstring_parser/google.py` -> **Severity: 14.383** (Embedded: 0.1713 * Error Risk: 83.952%)
- `docstring_parser-0.17.0/docstring_parser/numpydoc.py` -> **Severity: 13.938** (Embedded: 0.1713 * Error Risk: 81.3518%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `docstring_parser-0.17.0/docstring_parser/common.py` -> **Severity: 9971.957** (Blast Radius: 299.159 * Doc Risk: 33.3333%)
- `docstring_parser-0.17.0/docstring_parser/parser.py` -> **Severity: 5390.25** (Blast Radius: 71.87 * Doc Risk: 75.0%)
- `docstring_parser-0.17.0/docstring_parser/util.py` -> **Severity: 4336.3** (Blast Radius: 43.363 * Doc Risk: 100.0%)
- `docstring_parser-0.17.0/docstring_parser/numpydoc.py` -> **Severity: 3302.933** (Blast Radius: 54.048 * Doc Risk: 61.1111%)
- `docstring_parser-0.17.0/docstring_parser/epydoc.py` -> **Severity: 2442.835** (Blast Radius: 43.971 * Doc Risk: 55.5556%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 447 call pairs -- scoped 42.3%, unique 0.0%, ambiguous 0.7%, external 57.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 447 | 42.3% | 0.0% | 0.7% | 57.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 18 source files by call graph, 0 headers by include count, 5 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `docstring_parser-0.17.0/docstring_parser/common.py` | 9 | 19 | 2 |
| `docstring_parser-0.17.0/docstring_parser/attrdoc.py` | 1 | 1 | 10 |
| `docstring_parser-0.17.0/docstring_parser/google.py` | 1 (+1 possible) | 4 | 0 |
| `docstring_parser-0.17.0/docstring_parser/parser.py` | 1 (+2 possible) | 5 | 0 |
| `docstring_parser-0.17.0/docstring_parser/util.py` | 1 | 1 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 5 | 5 | 0 |
| pydoctor | 1 | 1 | 0 |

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
