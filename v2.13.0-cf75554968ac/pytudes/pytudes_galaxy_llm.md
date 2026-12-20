# ARCHITECTURAL_BRIEF: pytudes
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/norvig/pytudes.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 47 analyzed artifact(s), 7447 LOC.
- **Load-bearing artifact:** `py/lis.py` -- 2 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `ipynb/evs.html` -- pulls in 33 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `ipynb/usecs.txt` at magnitude 973.94 (structural weight, not risk).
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
| Total Artifacts | 205 |
| Analyzed Artifacts (Scanned) | 47 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 158 |
| Total LOC | 7447 |
| Volatility Index | 0.043 |
| % Scanned of codebase = | 22.9% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.1837 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.6413 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.0 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 20 | 2602 | 42.6% |
| PLAINTEXT | 11 | 2 | 23.4% |
| CSV | 6 | 1581 | 12.8% |
| MARKDOWN | 4 | 0 | 8.5% |
| YAML | 2 | 70 | 4.3% |
| HTML | 2 | 2491 | 4.3% |
| JAVA | 2 | 701 | 4.3% |

## 4.1 SOURCE ENCODINGS
All 47 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 53%, Large Core Modules (3) 26%, Compute Cores Files 11%, Parameter Forwarders Files 6%, Generic / Templated Code Files 2%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 32 | 68.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 13 | 27.7% |
| Static: Minified & Vendor Opaque Mass | 2 | 4.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 158*

**Composition by Extension & Reason:**
- `.ipynb`: 106x Excluded (Unsupported Extension: '.ipynb')
- `.txt`: 1x Excluded (Lexical Monotony: High structural repetition detected in 128458 LOC), 1x Excluded (Monolithic Amalgamation: 333334 LOC exceeds the 150000 LOC backstop), 1x Excluded (Monolithic Amalgamation: 286359 LOC exceeds the 150000 LOC backstop)
- `.png`: 12x Excluded (Explicitly Denied Extension: '.png')
- `.tsv`: 2x Excluded (Saturation: Line 2 exceeds 500 chars), 1x Excluded (Massive Static Asset Blob: 8655 LOC), 1x Excluded (Massive Static Asset Blob: 42173 LOC)
- `.jpg`: 7x Excluded (Explicitly Denied Extension: '.jpg')
- `.class`: 3x Excluded (Explicitly Denied Extension: '.class')
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.zip`: 1x Excluded (Explicitly Denied Extension: '.zip')
- `.md`: 1x Excluded (Lexical Monotony: High structural repetition detected in 49079 LOC)
- `.csv`: 1x Excluded (Massive Static Asset Blob: 6454 LOC)
- `.svg`: 1x Excluded (Static Asset Blob without Intent: 1904 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 92.6 | 37.5 | 41.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 86.0 | 49.6 | 63.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 90.4 | 4.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 38.7 | 2.6 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 69.8 | 31.9 | 26.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 68.7 | 100.0 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.6 | 0.3 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 5.6 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 56.3 | 72.1 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 97 | 19 | 7 | `py/ibol.py` |
| cleanup | 23 | 10 | 2 | `py/lettercount.py` |
| guards | 216 | 21 | 17 | `ipynb/Sudoku.java` |
| danger | 118 | 18 | 9 | `py/lispy.py` |
| concurrency | 16 | 5 | 0 | `py/ngrams.py` |
| connectivity | 433 | 24 | 22 | `ipynb/evs.html` |
| io | 210 | 18 | 5 | `ipynb/evs.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 19 | 7 | 2 | `ipynb/Sudoku.java` |
| serialization | 0 | 0 | 0 | - |
| regex | 20 | 13 | 1 | `py/py2html.py` |
| events | 5 | 1 | 0 | `ipynb/evs.html` |
| tests | 3 | 1 | 0 | `ipynb/Sudoku.java` |
| docs | 131 | 21 | 7 | `ipynb/Sudoku.java` |
| debt | 114 | 22 | 7 | `py/ibol.py` |
| mutation | 1980 | 23 | 92 | `ipynb/evs.html` |
| dead_code | 12 | 4 | 0 | `py/ngrams.py` |
| credential | 16 | 2 | 0 | `ipynb/evs.html` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 38 | 1 | 0 | `ipynb/evs.html` |
| ui | 33 | 1 | 0 | `ipynb/evs.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `ipynb/evs.html` (Hits: 136)
- `py/lispy.py` (Hits: 14)
- `py/py2html.py` (Hits: 9)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **lis.py** (`py/lis.py`) — 2 inbound connections
2. **lispy.py** (`py/lispy.py`) — 2 inbound connections
3. **pal3.py** (`py/pal3.py`) — 2 inbound connections
4. **SET.py** (`py/SET.py`) — 1 inbound connections
5. **beal.py** (`py/beal.py`) — 1 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **evs.html** (`ipynb/evs.html`) — 33 outbound dependencies
2. **README.md** (`README.md`) — 18 outbound dependencies
3. **ngrams.py** (`py/ngrams.py`) — 10 outbound dependencies
4. **Sudoku.java** (`ipynb/Sudoku.java`) — 6 outbound dependencies
5. **Sudoku.java** (`py/Sudoku.java`) — 6 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `expand` **(Compute Cores)** (@ `py/lispy.py`) -> Impact: **45.9** | LOC: 51
  * *Intent:* ################ expand
- `copyblock` **(Many-Argument Workhorses)** (@ `py/yaptu.py`) -> Impact: **38.4** | LOC: 48
- `editsR` **(Compute Cores)** (@ `py/ngrams.py`) -> Impact: **37.0** | LOC: 25
- `main` **(Compute Cores)** (@ `py/Sudoku.java`) -> Impact: **31.0** | LOC: 26
  * *Intent:* /** Parse command line args and solve puzzles in files. **/
- `creport` **(Compute Cores)** (@ `py/ibol.py`) -> Impact: **29.9** | LOC: 43
- `eval` **(Compute Cores)** (@ `py/lispy.py`) -> Impact: **29.5** | LOC: 36
  * *Intent:* ################ eval (tail recursive)
- `edits` **(Compute Cores)** (@ `py/ngrams.py`) -> Impact: **29.3** | LOC: 31
- `main` **(Compute Cores)** (@ `ipynb/Sudoku.java`) -> Impact: **28.1** | LOC: 25
  * *Intent:* /** Parse command line args and solve puzzles in files. **/
- `eliminate` **(Compute Cores)** (@ `py/sudoku.py`) -> Impact: **25.1** | LOC: 23
  * *Intent:* """Eliminate d from values[s]; propagate when values or places <= 2. Return values, except return False if a contradiction is detected."""
- `naked_pairs` **(Compute Cores)** (@ `ipynb/Sudoku.java`) -> Impact: **22.0** | LOC: 24
  * *Intent:* /** Look for two squares in a unit with the same two possible values, and no other values. ** For example, if s and s2 both have the possible values 8...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `py` | 23 | 3893.86 | 47.8% | 6.0% |
| `ipynb` | 16 | 1824.68 | 5.98% | 1.14% |
| `data` | 1 | 40.4 | 0.0% | 0.0% |
| `__monolith__` | 3 | 7.6 | 0.0% | 0.0% |
| `.github/workflows` | 1 | 6.02 | 4.42% | 0.0% |
| `txt` | 2 | 2.0 | 0.0% | 0.0% |
| `data/ngrams` | 1 | 1.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `py/ngrams.py` -> **90.351%** Exposure
- `py/parse.py` -> **37.7541%** Exposure
- `py/Sudoku.java` -> **9.8621%** Exposure
- `ipynb/Sudoku.java` -> **9.826%** Exposure
- `ipynb/evs.html` -> **8.4932%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `ipynb/portman.py` -> **100.0%** Exposure
- `py/SET.py` -> **100.0%** Exposure
- `py/beal.py` -> **100.0%** Exposure
- `py/docex.py` -> **100.0%** Exposure
- `py/ibol.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `py/ngrams.py` -> **9** Orphaned Functions | **0** Duplicates
- `ipynb/Sudoku.java` -> **1** Orphaned Functions | **0** Duplicates
- `py/Sudoku.java` -> **1** Orphaned Functions | **0** Duplicates
- `py/parse.py` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `51` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `144` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `ipynb/usecs.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 973.94 | **LOC:** 48697 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 20.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `py/lettercount.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.141)
- **Top Global Matches:** file_cluster_15: 6.141, file_cluster_12: 7.587, file_cluster_11: 8.287
- **Magnitude:** 412.84 | **LOC:** 445 | **CtrlFlow:** 30.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 21.154; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.1%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.9%)
- **Documentation Coverage:** 86.4865% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `stats` **(Compute Cores)** (Impact: 16.3)
  * `columns` **(Compute Cores)** (Impact: 15.9)
  * `getcount` **(Compute Cores)** (Impact: 13.9)
    * *Intent:* """The count for letter sequence s (one or two letters) starting at position i of words of length le...
  * `makecsv` **(Compute Cores)** (Impact: 13.3)
  * `substr` **(Compute Cores)** (Impact: 12.4)
    * *Intent:* """Return the substr of word of given length starting/ending at pos; or None."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 177
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 37`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 65`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 37`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.154
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.021739
  * `Imports (Out-Degree: 0):` __future__, collections, glob, itertools, time
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `py/lispy.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.562)
- **Top Global Matches:** file_cluster_4: 8.562, file_cluster_12: 11.036, file_cluster_6: 12.612
- **Magnitude:** 380.5 | **LOC:** 317 | **CtrlFlow:** 35.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 30.145; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.8%), Complexity Load (formerly Cognitive Load) (80.8%), Connectivity (formerly Api Exposure) (69.8%)
- **Documentation Coverage:** 96.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expand` **(Compute Cores)** (Impact: 45.9)
    * *Intent:* ################ expand
  * `eval` **(Compute Cores)** (Impact: 29.5)
    * *Intent:* ################ eval (tail recursive)
  * `read` **(Compute Cores)** (Impact: 14.9)
  * `read_ahead` **(Compute Cores)** (Impact: 13.3)
  * `repl` **(Defensive Guards)** (Impact: 12.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 41 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 10
* *State Mutation (weighted view):* 135
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 81`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 53`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 26`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 30.145
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.043478
  * `Imports (Out-Degree: 0):` cmath, io, math, operator, re, sys
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `py/Sudoku.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.48)
- **Top Global Matches:** file_cluster_12: 8.48, file_cluster_4: 9.179, file_cluster_7: 10.442
- **Magnitude:** 350.46 | **LOC:** 482 | **CtrlFlow:** 35.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 20.147; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.0%), Complexity Load (formerly Cognitive Load) (35.0%)
- **Documentation Coverage:** 8.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Compute Cores)** (Impact: 31.0)
    * *Intent:* /** Parse command line args and solve puzzles in files. **/
  * `naked_pairs` **(Compute Cores)** (Impact: 20.2)
    * *Intent:* /** Look for two squares in a unit with the same two possible values, and no other values. ** For ex...
  * `dual_consistent` **(Compute Cores)** (Impact: 16.9)
    * *Intent:* /** After we eliminate d from possibilities for grid[s], check each unit of s ** and make sure there...
  * `solveList` **(Compute Cores)** (Impact: 16.6)
    * *Intent:* /** Solve a list of puzzles in a single thread. ** repeat -R<number> times; print each puzzle's stat...
  * `isSolution` **(Compute Cores)** (Impact: 14.6)
    * *Intent:* /** Check if grid is a solution to the puzzle. **/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 99`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 35`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 22`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 17`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 20.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` java.io.*, java.lang.Integer.*, java.lang.StringBuilder, java.util.*, java.util.concurrent.CountDownLatch, java.util.stream.*
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ipynb/Sudoku.java` (JAVA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.436)
- **Top Global Matches:** file_cluster_12: 8.436, file_cluster_4: 8.886, file_cluster_7: 10.55
- **Magnitude:** 336.36 | **LOC:** 488 | **CtrlFlow:** 33.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 20.147; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.2%), Complexity Load (formerly Cognitive Load) (32.2%)
- **Documentation Coverage:** 4.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Compute Cores)** (Impact: 28.1)
    * *Intent:* /** Parse command line args and solve puzzles in files. **/
  * `naked_pairs` **(Compute Cores)** (Impact: 22.0)
    * *Intent:* /** Look for two squares in a unit with the same two possible values, and no other values. ** For ex...
  * `dual_consistent` **(Compute Cores)** (Impact: 16.9)
    * *Intent:* /** After we eliminate d from possibilities for grid[s], check each unit of s ** and make sure there...
  * `verify` **(Compute Cores)** (Impact: 16.5)
    * *Intent:* /** Verify that grid is a solution to the puzzle. **/
  * `solveList` **(Compute Cores)** (Impact: 15.1)
    * *Intent:* /** Solve a list of puzzles in a single thread. ** repeat -R<number> times; print each puzzle's stat...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 98
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 98`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 34`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 22`, Test Assertions `test: 3`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 16`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 20.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` java.io.*, java.lang.Integer.*, java.lang.StringBuilder, java.util.*, java.util.concurrent.CountDownLatch, java.util.stream.*
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `py/ngrams.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.493)
- **Top Global Matches:** file_cluster_4: 7.493, file_cluster_12: 8.021, file_cluster_15: 9.058
- **Magnitude:** 326.5 | **LOC:** 261 | **CtrlFlow:** 26.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 20.147; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (90.4%), Complexity Load (formerly Cognitive Load) (83.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 97.1831% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `editsR` **(Compute Cores)** (Impact: 37.0)
  * `edits` **(Compute Cores)** (Impact: 29.3)
  * `neighboring_msgs` **(Compute Cores)** (Impact: 13.4)
  * `hillclimb` **(Many-Argument Workhorses)** (Impact: 9.5)
  * `__init__` **(Type Conversions)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 101
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 41`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 20.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, collections, doctest, glob, heapq, math, operator, random...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `py/pal2.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.506)
- **Top Global Matches:** file_cluster_12: 6.506, file_cluster_7: 8.385, file_cluster_5: 9.655
- **Magnitude:** 325.74 | **LOC:** 269 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 21.154; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.5%), Connectivity (formerly Api Exposure) (64.5%)
- **Documentation Coverage:** 88.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_k_startingwith` **(Stateful Encapsulated Methods)** (Impact: 20.9)
  * `search` **(Compute Cores)** (Impact: 18.0)
  * `consider_candidates` **(Compute Cores)** (Impact: 9.5)
    * *Intent:* """Push a new state with a set of candidate words onto stack."""
  * `reversible_words` **(Compute Cores)** (Impact: 9.0)
  * `anpdictshort` **(Type Conversions)** (Impact: 8.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 48 instances
* *State Mutation (weighted view):* 157
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 61`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 26`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.154
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.021739
  * `Imports (Out-Degree: 0):` __future__, bisect, random, re, time
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `py/ibol.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.211)
- **Top Global Matches:** file_cluster_4: 8.211, file_cluster_15: 9.077, file_cluster_12: 9.51
- **Magnitude:** 280.88 | **LOC:** 195 | **CtrlFlow:** 42.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 21.154; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.8%)
- **Documentation Coverage:** 95.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `creport` **(Compute Cores)** (Impact: 29.9)
  * `closure` **(Compute Cores)** (Impact: 12.6)
  * `pct_near_another` **(Compute Cores)** (Impact: 10.8)
    * *Intent:* #table(lambda cl: sum(nspecies(c) > 1 for c in cl))
  * `compare` **(Compute Cores)** (Impact: 10.6)
  * `greport` **(Type Conversions)** (Impact: 10.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 34`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 22`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.154
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.021739
  * `Imports (Out-Degree: 0):` __future__, collections, re
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `py/pal.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.316)
- **Top Global Matches:** file_cluster_12: 6.316, file_cluster_15: 7.211, file_cluster_16: 9.345
- **Magnitude:** 245.36 | **LOC:** 156 | **CtrlFlow:** 27.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 21.154; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.5%)
- **Documentation Coverage:** 78.3784% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Compute Cores)** (Impact: 11.5)
  * `extend` **(Compute Cores)** (Impact: 10.8)
  * `search` **(Compute Cores)** (Impact: 9.2)
  * `__init__` **(Compute Cores)** (Impact: 9.0)
  * `k_startingwith` **(Compute Cores)** (Impact: 8.6)
    * *Intent:* """Choose up to k words that match the prefix (choose randomly if > k)."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 45`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 19`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.154
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.021739
  * `Imports (Out-Degree: 1):` __future__, bisect, os, random, re, string
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `py/pal3.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.718)
- **Top Global Matches:** file_cluster_12: 6.718, file_cluster_15: 7.802, file_cluster_5: 9.29
- **Magnitude:** 227.6 | **LOC:** 171 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 39.136; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.8%), Connectivity (formerly Api Exposure) (65.1%)
- **Documentation Coverage:** 94.1176% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Compute Cores)** (Impact: 10.7)
  * `check` **(Compute Cores)** (Impact: 10.3)
  * `search` **(Defensive Guards)** (Impact: 9.5)
    * *Intent:* """Depth-first search for palindromes. From the current state, find all applicable actions. Do the f...
  * `applicable_actions` **(Compute Cores)** (Impact: 7.8)
  * `do` **(Compute Cores)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 119
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 51`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 18`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 39.136
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.043478
  * `Imports (Out-Degree: 0):` collections, re
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `py/docex.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.785)
- **Top Global Matches:** file_cluster_12: 6.785, file_cluster_15: 8.711, file_cluster_7: 9.746
- **Magnitude:** 203.74 | **LOC:** 238 | **CtrlFlow:** 28.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 21.154; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.7%), Connectivity (formerly Api Exposure) (54.9%)
- **Documentation Coverage:** 46.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_string` **(Defensive Guards)** (Impact: 18.4)
    * *Intent:* """Run a test string, printing inputs and results."""
  * `__init__` **(Many-Argument Workhorses)** (Impact: 13.1)
  * `main` **(Compute Cores)** (Impact: 12.3)
    * *Intent:* """Run Docex. args should be a list of python filenames. If the first arg is a non-python filename, ...
  * `run_module` **(Defensive Guards)** (Impact: 11.3)
    * *Intent:* """Run the docstrings, and then all members of the module."""
  * `run_docstring` **(Defensive Guards)** (Impact: 10.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 28 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 34`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 13`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.154
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.021739
  * `Imports (Out-Degree: 0):` __future__, glob, re, sys, types
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `ipynb/evs.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.24)
- **Top Global Matches:** file_cluster_13: 8.24, file_cluster_12: 8.584, file_cluster_11: 9.129
- **Magnitude:** 194.82 | **LOC:** 1284 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **33**; blast radius 20.147; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.5%), Complexity Load (formerly Cognitive Load) (21.5%), Mutation Surface (formerly State Flux) (18.3%), Connectivity (formerly Api Exposure) (13.4%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `itemblur` **(State Mutators)** (Impact: 1.9)
  * `itemfocus` **(State Mutators)** (Impact: 1.9)
  * `loadChartbeat` **(Interface Declarations)** (Impact: 1.4)
  * `style` **(State Mutators)** (Impact: 1.1)
  * `gtag` **(State Mutators)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 407`, Calls & Signatures With Arguments `args: 210`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 38`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 20`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 136`, Public / Exported Surface `api: 118`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 20.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` morningconsult.com, s.w.org, apple-touch-icon.png, favicon-16x16.png, favicon-32x32.png, favicon.ico, manifest.json, safari-pinned-tab.svg...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ipynb/portman.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.879)
- **Top Global Matches:** file_cluster_5: 7.879, file_cluster_12: 8.604, file_cluster_0: 8.947
- **Magnitude:** 189.38 | **LOC:** 139 | **CtrlFlow:** 41.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 20.147; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.3%), Complexity Load (formerly Cognitive Load) (42.0%)
- **Documentation Coverage:** 3.125% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_bridges` **(Compute Cores)** (Impact: 19.0)
    * *Intent:* """A table of bridges[pre][suf] == (excess, (overlap, word)), e.g. bridges['ar']['c'] == (0, (2, 'ar...
  * `try_bridge` **(Many-Argument Workhorses)** (Impact: 10.9)
    * *Intent:* """Store a new bridge if it has less excess than the previous bridges[pre][suf]."""
  * `natalie` **(Compute Cores)** (Impact: 9.3)
    * *Intent:* """Return a portmantout path containing all words in W."""
  * `bridging_steps` **(Generic / Templated Code)** (Impact: 9.0)
    * *Intent:* """The steps from the shortest bridge that bridges from a suffix of prev_word to a prefix of an unus...
  * `used` **(Defensive Guards)** (Impact: 7.4)
    * *Intent:* """Remove word from `W.unused` and, for each prefix, from `W.startswith[pre]`."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 29`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 17`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 20.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` collections, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `py/sudoku.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.159)
- **Top Global Matches:** file_cluster_15: 7.159, file_cluster_16: 9.217, file_cluster_11: 9.637
- **Magnitude:** 179.74 | **LOC:** 162 | **CtrlFlow:** 48.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 21.154; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.1%), Connectivity (formerly Api Exposure) (59.0%)
- **Documentation Coverage:** 69.2308% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eliminate` **(Compute Cores)** (Impact: 25.1)
    * *Intent:* """Eliminate d from values[s]; propagate when values or places <= 2. Return values, except return Fa...
  * `search` **(Compute Cores)** (Impact: 11.9)
  * `display` **(Compute Cores)** (Impact: 8.9)
    * *Intent:* ################ Display as 2-D grid ################
  * `assign` **(Compute Cores)** (Impact: 8.4)
    * *Intent:* ################ Constraint Propagation ################ """Eliminate all the other values (except d...
  * `parse_grid` **(Type Conversions)** (Impact: 7.5)
    * *Intent:* ################ Parse a Grid ################ """Convert grid to a dict of possible values, {square...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 25`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 13`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.154
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.021739
  * `Imports (Out-Degree: 0):` time
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `py/yaptu.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.744)
- **Top Global Matches:** file_cluster_6: 8.744, file_cluster_4: 10.11, file_cluster_12: 15.617
- **Magnitude:** 151.54 | **LOC:** 172 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 21.154; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `copyblock` **(Many-Argument Workhorses)** (Impact: 38.4)
  * `preproc` **(Many-Argument Workhorses)** (Impact: 10.3)
  * `repl` **(Defensive Guards)** (Impact: 9.3)
  * `execute` **(Defensive Guards)** (Impact: 3.9)
  * `copyfile` **(Parameter Forwarders)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 21 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 31`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 8`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.154
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.021739
  * `Imports (Out-Degree: 0):` __future__, os, os.path, re, sys
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `py/py2html.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.365)
- **Top Global Matches:** file_cluster_12: 6.365, file_cluster_15: 8.351, file_cluster_7: 8.788
- **Magnitude:** 147.68 | **LOC:** 116 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 21.154; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (59.4%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `convert_files` **(Many-Argument Workhorses)** (Impact: 19.9)
  * `num_cmp` **(Type Conversions)** (Impact: 5.5)
  * `num` **(Type Conversions)** (Impact: 4.4)
  * `modulelink` **(Parameter Forwarders)** (Impact: 3.7)
    * *Intent:* """Hyperlink to a module, either locally or on python.org"""
  * `find1` **(Parameter Forwarders)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 83
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 31`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 11`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.154
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.021739
  * `Imports (Out-Degree: 0):` glob, os, re, string, sys, time
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `py/beal.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.763)
- **Top Global Matches:** file_cluster_15: 6.763, file_cluster_12: 7.256, file_cluster_16: 8.892
- **Magnitude:** 141.4 | **LOC:** 160 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 21.154; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (57.5%), Guard Balance (formerly Safety Score) (52.1%)
- **Documentation Coverage:** 68.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `beal_modp` **(Defensive Guards)** (Impact: 14.8)
    * *Intent:* ############################################################################## """See if any A ** x ...
  * `beal` **(Compute Cores)** (Impact: 9.4)
    * *Intent:* """See if any A ** x + B ** y equals some C ** z, with gcd(A, B) == 1. Consider any 1 <= A,B <= max_...
  * `exponents_upto` **(Compute Cores)** (Impact: 8.8)
  * `make_Apowers_modp` **(Compute Cores)** (Impact: 8.2)
  * `make_Apowers` **(Compute Cores)** (Impact: 7.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 20`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.154
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.021739
  * `Imports (Out-Degree: 0):` __future__, collections, fractions, itertools, math
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `py/lis.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.562)
- **Top Global Matches:** file_cluster_12: 7.562, file_cluster_7: 9.84, file_cluster_15: 10.278
- **Magnitude:** 112.54 | **LOC:** 133 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 30.145; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.6%), Guard Balance (formerly Safety Score) (75.7%), Connectivity (formerly Api Exposure) (61.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eval` **(Defensive Guards)** (Impact: 18.5)
    * *Intent:* ################ eval
  * `read_from_tokens` **(Compute Cores)** (Impact: 9.2)
  * `repl` **(Compute Cores)** (Impact: 4.5)
    * *Intent:* ################ Interaction: A REPL
  * `lispstr` **(Defensive Guards)** (Impact: 4.5)
  * `standard_env` **(Callbacks & Closures)** (Impact: 2.5)
    * *Intent:* ################ Global Environment
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 14 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 23`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 11`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 30.145
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.043478
  * `Imports (Out-Degree: 0):` collections, math, operator
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `py/SET.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.346)
- **Top Global Matches:** file_cluster_15: 6.346, file_cluster_10: 8.164, file_cluster_11: 8.681
- **Magnitude:** 109.48 | **LOC:** 135 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 21.154; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.3%), Connectivity (formerly Api Exposure) (57.6%), Complexity Load (formerly Cognitive Load) (56.5%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tally_game_play` **(Compute Cores)** (Impact: 9.2)
  * `tally_initial_layout_no_prior_sets` **(Type Conversions)** (Impact: 7.5)
    * *Intent:* """Simulate N initial deals for each size, keeping tallies for Sets and NoSets, but only when there ...
  * `is_set` **(Compute Cores)** (Impact: 6.0)
  * `show` **(Type Conversions)** (Impact: 5.7)
  * `tally_initial_layout` **(Type Conversions)** (Impact: 5.6)
    * *Intent:* #### Three experiments
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.154
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.021739
  * `Imports (Out-Degree: 0):` collections, itertools, random
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `py/spell.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.213)
- **Top Global Matches:** file_cluster_15: 6.213, file_cluster_16: 8.728, file_cluster_11: 8.796
- **Magnitude:** 100.48 | **LOC:** 107 | **CtrlFlow:** 28.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 21.154; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (66.8%), Connectivity (formerly Api Exposure) (56.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `edits1` **(Compute Cores)** (Impact: 16.0)
  * `spelltest` **(Compute Cores)** (Impact: 7.8)
  * `Testset` **(Compute Cores)** (Impact: 5.9)
  * `candidates` **(Compute Cores)** (Impact: 5.8)
  * `known` **(Type Conversions)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 14`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 9`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.154
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.021739
  * `Imports (Out-Degree: 0):` collections, re, time
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `py/pytudes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.406)
- **Top Global Matches:** file_cluster_15: 5.406, file_cluster_11: 6.247, file_cluster_10: 7.58
- **Magnitude:** 80.48 | **LOC:** 280 | **CtrlFlow:** 4.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 21.154; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (97.0%), Guard Balance (formerly Safety Score) (56.0%), Connectivity (formerly Api Exposure) (51.8%)
- **Documentation Coverage:** 8.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_newest` **(Callbacks & Closures)** (Impact: 8.3)
    * *Intent:* """Mutate `notebooks['New']` to have a collection of newest notebooks."""
  * `format_notebook` **(Many-Argument Workhorses)** (Impact: 5.1)
    * *Intent:* """Make a markdown table entry for a jupyter/ipython notebook."""
  * `format_python` **(Parameter Forwarders)** (Impact: 4.2)
    * *Intent:* """Make a markdown table entry for a .py file."""
  * `show` **(Compute Cores)** (Impact: 3.5)
  * `format_category` **(Parameter Forwarders)** (Impact: 3.1)
    * *Intent:* """Make a table of multiple jupyter/ipython notebooks, under a header."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 19`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 12`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.154
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.021739
  * `Imports (Out-Degree: 0):` re, urllib.request
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `py/parse.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.204)
- **Top Global Matches:** file_cluster_15: 6.204, file_cluster_16: 7.454, file_cluster_2: 7.508
- **Magnitude:** 54.54 | **LOC:** 54 | **CtrlFlow:** 29.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 20.147; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (75.4%), Guard Balance (formerly Safety Score) (63.2%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Compute Cores)** (Impact: 14.7)
  * `match` **(Compute Cores)** (Impact: 7.1)
  * `mklist` **(Compute Cores)** (Impact: 4.4)
  * `category` **(Compute Cores)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 20.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `data/latlong.htm` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.729)
- **Top Global Matches:** file_cluster_2: 2.729, file_cluster_17: 5.002, file_cluster_15: 6.333
- **Magnitude:** 40.4 | **LOC:** 1381 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (15.8%), Test Surface (formerly Verification) (2.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (1.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Calls & Signatures With Arguments `args: 40`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 20.147
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `py/lispytest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.6)
- **Top Global Matches:** file_cluster_12: 6.6, file_cluster_7: 7.818, file_cluster_2: 9.519
- **Magnitude:** 29.46 | **LOC:** 123 | **CtrlFlow:** 4.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 21.154; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.5%), Guard Balance (formerly Safety Score) (57.3%), Complexity Load (formerly Cognitive Load) (18.5%), Connectivity (formerly Api Exposure) (16.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test` **(Defensive Guards)** (Impact: 9.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 5 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.154
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.021739
  * `Imports (Out-Degree: 2):` __future__, lis, lispy
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `py/testaccum.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.031)
- **Top Global Matches:** file_cluster_12: 7.031, file_cluster_15: 8.338, file_cluster_7: 9.842
- **Magnitude:** 28.96 | **LOC:** 75 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 21.154; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.0%), Guard Balance (formerly Safety Score) (54.3%), Connectivity (formerly Api Exposure) (36.4%), Complexity Load (formerly Cognitive Load) (24.3%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test` **(I/O & Config Routines)** (Impact: 11.8)
  * `test1` **(Defensive Guards)** (Impact: 2.0)
  * `expand_accumulations` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* """Replace any accumulation displays in program_text with calls to accumulation. Used to simulate a ...
  * `def` **(Parameter Forwarders)** (Impact: 1.6)
  * `f` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.154
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.021739
  * `Imports (Out-Degree: 0):` __future__, accum, re
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

*No file sits within 2% of a second archetype -- no mixed-responsibility candidates.*

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `py/pytudes.py` -> **Peter Norvig** (100.0% isolated ownership) | Magnitude: 80.48

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `py/lispy.py` -> **Severity: 3.558** (Embedded: 0.0435 * Error Risk: 81.8425%)
- `py/lis.py` -> **Severity: 3.289** (Embedded: 0.0435 * Error Risk: 75.655%)
- `py/pal3.py` -> **Severity: 3.253** (Embedded: 0.0435 * Error Risk: 74.8199%)
- `py/pal.py` -> **Severity: 1.87** (Embedded: 0.0217 * Error Risk: 86.0011%)
- `py/py2html.py` -> **Severity: 1.791** (Embedded: 0.0217 * Error Risk: 82.3651%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `py/pal3.py` -> **Severity: 3683.386** (Blast Radius: 39.136 * Doc Risk: 94.1176%)
- `py/lis.py` -> **Severity: 3014.5** (Blast Radius: 30.145 * Doc Risk: 100.0%)
- `py/lispy.py` -> **Severity: 2893.92** (Blast Radius: 30.145 * Doc Risk: 96.0%)
- `py/lispytest.py` -> **Severity: 2115.4** (Blast Radius: 21.154 * Doc Risk: 100.0%)
- `py/spell.py` -> **Severity: 2115.4** (Blast Radius: 21.154 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 113 literal sites + 14 sites through wrappers = 127

- `test1` (function, debug_prints, primitive): 14 call sites in 1 files -- `py/testaccum.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1314 call pairs -- scoped 32.7%, unique 0.0%, ambiguous 2.7%, external 64.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1136 | 32.7% | 0.0% | 3.1% | 64.3% |
| java | 143 | 39.9% | 0.0% | 0.0% | 60.1% |
| html | 35 | 5.7% | 0.0% | 0.0% | 94.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 25 source files by call graph, 0 headers by include count, 22 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `py/pal2.py` | 4 | 7 | 12 |
| `py/pal.py` | 2 | 1 | 2 |
| `py/lis.py` | 1 | 1 | 0 |
| `py/lispy.py` | 1 | 1 | 8 |
| `py/ngrams.py` | 1 | 2 | 8 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| accum | 1 | 1 | 0 |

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
