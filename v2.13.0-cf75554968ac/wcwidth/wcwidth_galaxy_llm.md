# ARCHITECTURAL_BRIEF: wcwidth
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
- **Scope:** 37 analyzed artifact(s), 5789 LOC.
- **Load-bearing artifact:** `wcwidth-0.6.0/wcwidth/__init__.py` -- 17 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `wcwidth-0.6.0/bin/update-tables.py` -- pulls in 19 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `wcwidth-0.6.0/wcwidth/wcwidth.py` at magnitude 947.66 (structural weight, not risk).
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
| Total Artifacts | 60 |
| Analyzed Artifacts (Scanned) | 37 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 23 |
| Total LOC | 5789 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 61.7% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2105 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.6259 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 10.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.9008 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 32 | 5769 | 86.5% |
| M4 | 4 | 20 | 10.8% |
| PLAINTEXT | 1 | 0 | 2.7% |

## 4.1 SOURCE ENCODINGS
All 37 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 30%, Declarative / Non-Code 24%, Data / Markup / Trivial 16%, Encapsulated Accessors Files 8%, Compute Cores Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 36 | 97.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1 | 2.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 23*

**Composition by Extension & Reason:**
- `.rst`: 6x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.j2`: 4x Excluded (Unsupported Extension: '.j2')
- `.txt`: 1x Excluded (Machine-Generated Source Code Signature: 64 LOC), 1x Excluded (Machine-Generated Source Code Signature: 38 LOC), 1x Excluded (Machine-Generated Source Code Signature: 65 LOC)
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 181 LOC), 1x Excluded (Embedded Hex Payload: 4354 hex tokens in 2295 LOC)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 69.7 | 16.4 | 4.8 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 89.6 | 44.6 | 50.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 23.3 | 1.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 12.3 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 22.5 | 6.7 | 6.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 35.1 | 4.6 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 20.7 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 114 | 15 | 7 | `wcwidth-0.6.0/bin/update-tables.py` |
| cleanup | 32 | 8 | 2 | `wcwidth-0.6.0/bin/update-tables.py` |
| guards | 514 | 20 | 38 | `wcwidth-0.6.0/tests/test_sgr_state.py` |
| danger | 89 | 19 | 6 | `wcwidth-0.6.0/wcwidth/textwrap.py` |
| concurrency | 37 | 5 | 2 | `wcwidth-0.6.0/bin/update-tables.py` |
| connectivity | 382 | 24 | 28 | `wcwidth-0.6.0/bin/update-tables.py` |
| io | 36 | 6 | 1 | `wcwidth-0.6.0/bin/update-tables.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 3 | 1 | 0 | `wcwidth-0.6.0/bin/update-tables.py` |
| serialization | 1 | 1 | 0 | `wcwidth-0.6.0/bin/new-wide-by-version.py` |
| regex | 23 | 7 | 3 | `wcwidth-0.6.0/wcwidth/sgr_state.py` |
| events | 4 | 2 | 0 | `wcwidth-0.6.0/bin/verify-table-integrity.py` |
| tests | 326 | 12 | 30 | `wcwidth-0.6.0/tests/test_benchmarks.py` |
| docs | 350 | 31 | 25 | `wcwidth-0.6.0/tests/test_benchmarks.py` |
| debt | 37 | 6 | 1 | `wcwidth-0.6.0/bin/update-tables.py` |
| mutation | 2578 | 29 | 184 | `wcwidth-0.6.0/bin/update-tables.py` |
| dead_code | 241 | 13 | 22 | `wcwidth-0.6.0/tests/test_benchmarks.py` |
| credential | 0 | 0 | 0 | - |
| threat | 34 | 7 | 2 | `wcwidth-0.6.0/tests/test_core.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 6 | 1 | 0 | `wcwidth-0.6.0/bin/update-tables.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.9444**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `wcwidth-0.6.0/bin/update-tables.py` (Hits: 29)
- `wcwidth-0.6.0/tests/test_benchmarks.py` (Hits: 2)
- `wcwidth-0.6.0/tests/test_emojis.py` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`wcwidth-0.6.0/wcwidth/__init__.py`) — 17 inbound connections
2. **wcwidth.py** (`wcwidth-0.6.0/wcwidth/wcwidth.py`) — 14 inbound connections
3. **grapheme.py** (`wcwidth-0.6.0/wcwidth/grapheme.py`) — 6 inbound connections
4. **sgr_state.py** (`wcwidth-0.6.0/wcwidth/sgr_state.py`) — 4 inbound connections
5. **textwrap.py** (`wcwidth-0.6.0/wcwidth/textwrap.py`) — 4 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **update-tables.py** (`wcwidth-0.6.0/bin/update-tables.py`) — 19 outbound dependencies
2. **wcwidth.py** (`wcwidth-0.6.0/wcwidth/wcwidth.py`) — 16 outbound dependencies
3. **wcwidth-browser.py** (`wcwidth-0.6.0/bin/wcwidth-browser.py`) — 9 outbound dependencies
4. **textwrap.py** (`wcwidth-0.6.0/wcwidth/textwrap.py`) — 9 outbound dependencies
5. **grapheme.py** (`wcwidth-0.6.0/wcwidth/grapheme.py`) — 7 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `width` **(Many-Argument Workhorses)** (@ `wcwidth-0.6.0/wcwidth/wcwidth.py`) -> Impact: **139.5** | LOC: 240
- `clip` **(Many-Argument Workhorses)** (@ `wcwidth-0.6.0/wcwidth/wcwidth.py`) -> Impact: **115.5** | LOC: 160
- `_wrap_chunks` **(Many-Argument Workhorses)** (@ `wcwidth-0.6.0/wcwidth/textwrap.py`) -> Impact: **100.8** | LOC: 180
  * *Intent:* """ Wrap chunks into lines using sequence-aware width. Override TextWrapper._wrap_chunks to use _width instead of len. Follows stdlib's algorithm: gre...
- `wcswidth` **(Many-Argument Workhorses)** (@ `wcwidth-0.6.0/wcwidth/wcwidth.py`) -> Impact: **71.5** | LOC: 134
- `_sgr_state_update` **(Many-Argument Workhorses)** (@ `wcwidth-0.6.0/wcwidth/sgr_state.py`) -> Impact: **64.6** | LOC: 79
  * *Intent:* # pylint: disable=too-many-branches,too-complex,too-many-statements # NOTE: When minimum Python version is 3.10+, this can be simplified using match/c...
- `_process_keystroke_commands` **(Many-Argument Workhorses)** (@ `wcwidth-0.6.0/bin/wcwidth-browser.py`) -> Impact: **58.8** | LOC: 103
  * *Intent:* """Process keystrokes that issue commands (side effects)."""
- `_should_break` **(Many-Argument Workhorses)** (@ `wcwidth-0.6.0/wcwidth/grapheme.py`) -> Impact: **52.2** | LOC: 65
- `_process_keystroke_movement` **(Stateful Encapsulated Methods)** (@ `wcwidth-0.6.0/bin/wcwidth-browser.py`) -> Impact: **39.6** | LOC: 32
  * *Intent:* """Process keystrokes that adjust index and offset."""
- `_split` **(Many-Argument Workhorses)** (@ `wcwidth-0.6.0/wcwidth/textwrap.py`) -> Impact: **37.6** | LOC: 93
- `_handle_long_word` **(Many-Argument Workhorses)** (@ `wcwidth-0.6.0/wcwidth/textwrap.py`) -> Impact: **36.7** | LOC: 48

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `wcwidth-0.6.0/wcwidth` | 14 | 2444.68 | 19.01% | 0.81% |
| `wcwidth-0.6.0/bin` | 5 | 1899.08 | 42.56% | 7.85% |
| `wcwidth-0.6.0/tests` | 13 | 1335.34 | 8.56% | 0.0% |
| `wcwidth-0.6.0` | 5 | 51.4 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `wcwidth-0.6.0/bin/wcwidth-browser.py` -> **23.2655%** Exposure
- `wcwidth-0.6.0/bin/update-tables.py` -> **15.9702%** Exposure
- `wcwidth-0.6.0/wcwidth/textwrap.py` -> **11.3426%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `wcwidth-0.6.0/bin/update-tables.py` -> **100.0%** Exposure
- `wcwidth-0.6.0/bin/verify-table-integrity.py` -> **100.0%** Exposure
- `wcwidth-0.6.0/bin/wcwidth-browser.py` -> **100.0%** Exposure
- `wcwidth-0.6.0/bin/wcwidth-libc-comparator.py` -> **100.0%** Exposure
- `wcwidth-0.6.0/wcwidth/grapheme.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `wcwidth-0.6.0/tests/test_benchmarks.py` -> **64** Orphaned Functions | **0** Duplicates
- `wcwidth-0.6.0/tests/test_width.py` -> **32** Orphaned Functions | **0** Duplicates
- `wcwidth-0.6.0/tests/test_clip.py` -> **28** Orphaned Functions | **0** Duplicates
- `wcwidth-0.6.0/tests/test_sgr_state.py` -> **24** Orphaned Functions | **0** Duplicates
- `wcwidth-0.6.0/tests/test_core.py` -> **22** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `96` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `wcwidth-0.6.0/wcwidth/wcwidth.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.04)
- **Top Global Matches:** file_cluster_8: 8.04, file_cluster_6: 9.561, file_cluster_4: 17.875
- **Magnitude:** 947.66 | **LOC:** 1031 | **CtrlFlow:** 31.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **16**; blast radius 105.906; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.7%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `width` **(Many-Argument Workhorses)** (Impact: 139.5)
  * `clip` **(Many-Argument Workhorses)** (Impact: 115.5)
  * `wcswidth` **(Many-Argument Workhorses)** (Impact: 71.5)
  * `wcwidth` **(Many-Argument Workhorses)** (Impact: 22.4)
    * *Intent:* # maxsize=1024: western scripts need ~64 unique codepoints per session, but # CJK sessions may use ~...
  * `iter_sequences` **(I/O & Config Routines)** (Impact: 13.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 170 instances
* *State Mutation (weighted view):* 521
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 113`, Structural Keywords (return/def/void/export) `structural_boundaries: 88`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 181`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 17`
* *Defense:* Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 105.906
  * `Betweenness (structural):` 0.122487 | `Closeness (structural):` 0.409091
  * `Imports (Out-Degree: 12):` .bisearch, .control_codes, .escape_sequences, .grapheme, .sgr_state, .table_ambiguous, .table_grapheme, .table_mc...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `wcwidth-0.6.0/bin/wcwidth-browser.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.531)
- **Top Global Matches:** file_cluster_4: 7.531, file_cluster_12: 7.549, file_cluster_15: 9.698
- **Magnitude:** 914.38 | **LOC:** 1035 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 13.92; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.2%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 4.0541% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_process_keystroke_commands` **(Many-Argument Workhorses)** (Impact: 58.8)
    * *Intent:* """Process keystrokes that issue commands (side effects)."""
  * `_process_keystroke_movement` **(Stateful Encapsulated Methods)** (Impact: 39.6)
    * *Intent:* """Process keystrokes that adjust index and offset."""
  * `__init__` **(Many-Argument Workhorses)** (Impact: 32.3)
    * *Intent:* # pylint: disable=R0903 # Too few public methods (0/2) """ Class constructor. :param int base_width:...
  * `text_entry` **(Many-Argument Workhorses)** (Impact: 24.4)
    * *Intent:* """ Display a single column segment row describing ``(ucs, name)``. :param str ucs: target unicode p...
  * `validate_args` **(Defensive Guards)** (Impact: 20.6)
    * *Intent:* """Validate result of parse_args() and return keyword arguments for main()."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 153 instances
* *State Mutation (weighted view):* 488
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 131`, Structural Keywords (return/def/void/export) `structural_boundaries: 121`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 182`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 34`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 51`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.92
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` argparse, blessed, functools, os, signal, string, sys, unicodedata...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wcwidth-0.6.0/bin/update-tables.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.741)
- **Top Global Matches:** file_cluster_12: 7.741, file_cluster_5: 7.924, file_cluster_0: 9.319
- **Magnitude:** 827.18 | **LOC:** 1292 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 13.92; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 43.6975% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `replace_if_modified` **(Compute Cores)** (Impact: 17.4)
    * *Intent:* """ Replace original file with new file only if there are significant changes. If only the 'This cod...
  * `parse_indic_conjunct_breaks` **(Type Conversions)** (Impact: 17.2)
    * *Intent:* """Parse DerivedCoreProperties.txt for all Indic_Conjunct_Break properties."""
  * `parse_indic_syllabic_category` **(Type Conversions)** (Impact: 15.9)
    * *Intent:* """ Parse IndicSyllabicCategory.txt for Consonant property. See https://www.unicode.org/reports/tr44...
  * `filter_by_category_width` **(Compute Cores)** (Impact: 15.5)
    * *Intent:* """ Return whether entry matches displayed width. Parses both DerivedGeneralCategory.txt and EastAsi...
  * `parse_derived_core_property` **(Type Conversions)** (Impact: 15.2)
    * *Intent:* """Parse DerivedCoreProperties.txt for a specific property."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 103 instances
* *State Mutation (weighted view):* 413
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 215`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 207`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 29`, Public / Exported Surface `api: 71`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 42`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 13.92
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, argparse, dataclasses, datetime, dateutil.parser, difflib, functools, io...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wcwidth-0.6.0/wcwidth/textwrap.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.249)
- **Top Global Matches:** file_cluster_4: 10.249, file_cluster_6: 10.878, file_cluster_5: 13.977
- **Magnitude:** 621.06 | **LOC:** 657 | **CtrlFlow:** 32.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **9**; blast radius 48.312; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.6%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 38.0952% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_wrap_chunks` **(Many-Argument Workhorses)** (Impact: 100.8)
    * *Intent:* """ Wrap chunks into lines using sequence-aware width. Override TextWrapper._wrap_chunks to use _wid...
  * `_split` **(Many-Argument Workhorses)** (Impact: 37.6)
  * `_handle_long_word` **(Many-Argument Workhorses)** (Impact: 36.7)
  * `_rstrip_visible` **(Stateful Encapsulated Methods)** (Impact: 16.5)
    * *Intent:* """Strip trailing visible whitespace, preserving trailing sequences."""
  * `wrap` **(Many-Argument Workhorses)** (Impact: 14.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 109 instances
* *State Mutation (weighted view):* 342
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 124`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 18`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 48.312
  * `Betweenness (structural):` 0.004497 | `Closeness (structural):` 0.28125
  * `Imports (Out-Degree: 4):` .escape_sequences, .grapheme, .sgr_state, .wcwidth, __future__, re, secrets, textwrap...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `wcwidth-0.6.0/wcwidth/grapheme.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.505)
- **Top Global Matches:** file_cluster_6: 5.505, file_cluster_4: 11.766, file_cluster_8: 13.401
- **Magnitude:** 349.0 | **LOC:** 429 | **CtrlFlow:** 32.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **7**; blast radius 69.037; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 57.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_should_break` **(Many-Argument Workhorses)** (Impact: 52.2)
  * `_find_cluster_start` **(Stateful Encapsulated Methods)** (Impact: 30.2)
    * *Intent:* """ Find the start of the grapheme cluster containing the character before pos. Scans backwards from...
  * `_simple_break_check` **(Stateful Encapsulated Methods)** (Impact: 26.5)
    * *Intent:* """ Check simple GCB-pair-based break rules (cacheable). Returns BreakResult for rules that can be d...
  * `_grapheme_cluster_break` **(Stateful Encapsulated Methods)** (Impact: 21.4)
    * *Intent:* # All lru_cache sizes in this file use maxsize=1024, chosen by benchmarking UDHR data (500+ # langua...
  * `iter_graphemes` **(Many-Argument Workhorses)** (Impact: 19.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 52 instances
* *State Mutation (weighted view):* 163
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 59`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 69.037
  * `Betweenness (structural):` 0.00172 | `Closeness (structural):` 0.3
  * `Imports (Out-Degree: 2):` .bisearch, .table_grapheme, __future__, collections.abc, enum, functools, typing
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `wcwidth-0.6.0/wcwidth/sgr_state.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.788)
- **Top Global Matches:** file_cluster_6: 9.788, file_cluster_4: 13.952, file_cluster_8: 16.495
- **Magnitude:** 330.46 | **LOC:** 339 | **CtrlFlow:** 39.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **4**; blast radius 58.191; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.3%), Complexity Load (formerly Cognitive Load) (52.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_sgr_state_update` **(Many-Argument Workhorses)** (Impact: 64.6)
    * *Intent:* # pylint: disable=too-many-branches,too-complex,too-many-statements # NOTE: When minimum Python vers...
  * `_sgr_state_is_active` **(Stateful Encapsulated Methods)** (Impact: 17.5)
    * *Intent:* """ Return True if any attributes are set. :param state: The SGR state to check. :returns: True if a...
  * `_parse_extended_color` **(Stateful Encapsulated Methods)** (Impact: 15.2)
  * `_parse_sgr_params` **(Stateful Encapsulated Methods)** (Impact: 14.1)
  * `propagate_sgr` **(Compute Cores)** (Impact: 13.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 188
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 82`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 58.191
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.294935
  * `Imports (Out-Degree: 0):` __future__, enum, re, typing
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `wcwidth-0.6.0/tests/test_benchmarks.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.047)
- **Top Global Matches:** file_cluster_12: 7.047, file_cluster_10: 8.189, file_cluster_15: 8.317
- **Magnitude:** 309.98 | **LOC:** 440 | **CtrlFlow:** 6.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 13.92; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (21.4%), Connectivity (formerly Api Exposure) (13.4%)
- **Documentation Coverage:** 3.0303% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_width_wcswidth_consistency_udhr` **(Defensive Guards)** (Impact: 7.8)
    * *Intent:* """Verify width() and wcswidth() agree for printable multilingual text."""
  * `check` **(Compute Cores)** (Impact: 5.5)
  * `test_width_fastpath_integrity_udhr` **(Annotated & Test Methods)** (Impact: 4.9)
    * *Intent:* """Verify width() produces identical results with and without the fast path."""
  * `check` **(Interface Declarations)** (Impact: 3.3)
  * `test_wrap_udhr` **(Annotated & Test Methods)** (Impact: 3.1)
    * *Intent:* """Benchmark wrap() with multilingual UDHR text."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 114
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 82`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 66`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 68`, Unreferenced Definitions `unreferenced_by_name: 64`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 66`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 65`, Test Assertions `test: 66`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.92
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` os, pytest, sys, unicodedata, wcwidth
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wcwidth-0.6.0/tests/test_textwrap.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.61)
- **Top Global Matches:** file_cluster_13: 6.61, file_cluster_15: 7.451, file_cluster_16: 7.543
- **Magnitude:** 190.68 | **LOC:** 524 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 13.92; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.3%), Complexity Load (formerly Cognitive Load) (17.8%), Connectivity (formerly Api Exposure) (9.0%)
- **Documentation Coverage:** 72.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_adjust_stdlib_result` **(Stateful Encapsulated Methods)** (Impact: 14.8)
    * *Intent:* """ Adjust stdlib textwrap result for known bugs in older Python versions. CPython #140627: Older ve...
  * `test_wrap_matches_stdlib` **(Defensive Guards)** (Impact: 7.7)
  * `test_wrap_unicode` **(Defensive Guards)** (Impact: 4.7)
  * `_colorize` **(Encapsulated Accessors)** (Impact: 4.5)
  * `_strip` **(Encapsulated Accessors)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 85
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`
* *Risk/State:* State Mutation `state_mutation: 61`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 8`, Test Assertions `test: 43`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.92
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` platform, pytest, sys, textwrap, wcwidth, wcwidth.textwrap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wcwidth-0.6.0/tests/test_core.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.852)
- **Top Global Matches:** file_cluster_11: 7.852, file_cluster_13: 7.949, file_cluster_15: 8.091
- **Magnitude:** 174.78 | **LOC:** 496 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 13.92; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.8%), Complexity Load (formerly Cognitive Load) (20.5%), Connectivity (formerly Api Exposure) (9.3%)
- **Documentation Coverage:** 31.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_mc_width_consistency` **(Defensive Guards)** (Impact: 7.2)
    * *Intent:* # width(), wcswidth(), and per-grapheme width sums must all agree. # # The repeat parameter ensures ...
  * `test_devanagari_script` **(I/O & Config Routines)** (Impact: 3.4)
    * *Intent:* """ Attempt to test the measurement width of Devanagari script. I believe this 'phrase' should be le...
  * `test_balinese_script` **(Defensive Guards)** (Impact: 2.4)
    * *Intent:* """ Balinese kapal (ship) is length 3. This may be an example that is not yet correctly rendered by ...
  * `test_kr_jamo` **(I/O & Config Routines)** (Impact: 2.4)
    * *Intent:* """ Test basic combining of HANGUL CHOSEONG and JUNGSEONG. Example and from Raymond Chen's blog post...
  * `test_control_c0_width_negative_1` **(I/O & Config Routines)** (Impact: 2.1)
    * *Intent:* """ How the API reacts to CSI (Control sequence initiate). An example of bad fortune, this terminal ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`
* *Risk/State:* State Mutation `state_mutation: 92`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 16`, Test Assertions `test: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.92
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` importlib.metadata, pytest, sys, wcwidth
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wcwidth-0.6.0/tests/test_emojis.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.765)
- **Top Global Matches:** file_cluster_12: 7.765, file_cluster_13: 8.251, file_cluster_15: 9.318
- **Magnitude:** 153.08 | **LOC:** 259 | **CtrlFlow:** 7.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 13.92; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.3%), Complexity Load (formerly Cognitive Load) (20.5%), Connectivity (formerly Api Exposure) (10.8%)
- **Documentation Coverage:** 26.3158% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_recommended_variation_16_sequences` **(Defensive Guards)** (Impact: 8.1)
    * *Intent:* """Test wcswidth of all of the unicode.org-published emoji-variation-sequences.txt."""
  * `read_sequences_from_file` **(Compute Cores)** (Impact: 7.4)
  * `test_recommended_emoji_zwj_sequences` **(Annotated & Test Methods)** (Impact: 5.2)
    * *Intent:* """Test wcswidth of all of the unicode.org-published emoji-zwj-sequences.txt."""
  * `measure_all` **(I/O & Config Routines)** (Impact: 3.6)
  * `measure_all` **(I/O & Config Routines)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 79
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 45`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 19`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 15`, Test Assertions `test: 30`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.92
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` os, pytest, wcwidth
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wcwidth-0.6.0/tests/test_grapheme.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.504)
- **Top Global Matches:** file_cluster_12: 7.504, file_cluster_7: 8.748, file_cluster_5: 9.61
- **Magnitude:** 136.18 | **LOC:** 260 | **CtrlFlow:** 8.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 13.92; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (21.5%), Connectivity (formerly Api Exposure) (9.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_grapheme_break_test_line` **(Defensive Guards)** (Impact: 18.9)
    * *Intent:* """Parse a line from GraphemeBreakTest.txt."""
  * `read_grapheme_break_test` **(I/O & Config Routines)** (Impact: 6.8)
    * *Intent:* """Read and parse GraphemeBreakTest.txt."""
  * `test_iter_graphemes_slice` **(Type Conversions)** (Impact: 2.4)
    * *Intent:* """Grapheme iteration with start/end parameters."""
  * `test_grapheme_boundary_before_basic` **(Annotated & Test Methods)** (Impact: 2.1)
    * *Intent:* """Basic grapheme_boundary_before tests."""
  * `test_grapheme_boundary_before_unicode` **(Annotated & Test Methods)** (Impact: 2.1)
    * *Intent:* """grapheme_boundary_before with emoji and wide Unicode."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 33`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 13`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 14`, Test Assertions `test: 29`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.92
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` os, pytest, wcwidth
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wcwidth-0.6.0/tests/test_width.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.099)
- **Top Global Matches:** file_cluster_13: 7.099, file_cluster_15: 8.303, file_cluster_11: 8.695
- **Magnitude:** 114.74 | **LOC:** 452 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 13.92; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (26.7%), Connectivity (formerly Api Exposure) (11.4%), Complexity Load (formerly Cognitive Load) (2.8%)
- **Documentation Coverage:** 6.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_zero_width_sequences_matched_by_pattern` **(Defensive Guards)** (Impact: 3.7)
    * *Intent:* """Verify zero-width terminfo sequences are matched by ZERO_WIDTH_PATTERN."""
  * `test_width_tabsize` **(Annotated & Test Methods)** (Impact: 2.4)
    * *Intent:* """Tabsize parameter controls tab width calculation."""
  * `test_zwj_with_non_emoji_chars` **(Defensive Guards)** (Impact: 2.2)
    * *Intent:* """ZWJ with non-emoji characters and trailing VS16."""
  * `test_modern_sequences` **(Annotated & Test Methods)** (Impact: 2.2)
    * *Intent:* """Modern terminal sequences are recognized as zero-width."""
  * `test_width_basic` **(Annotated & Test Methods)** (Impact: 2.1)
    * *Intent:* """Basic width measurement tests."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`
* *Risk/State:* State Mutation `state_mutation: 22`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`, Documentation Blocks `doc: 31`, Test Assertions `test: 49`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.92
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` pytest, wcwidth, wcwidth.escape_sequences
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wcwidth-0.6.0/tests/test_sgr_state.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.49)
- **Top Global Matches:** file_cluster_15: 7.49, file_cluster_11: 7.931, file_cluster_13: 8.088
- **Magnitude:** 93.74 | **LOC:** 257 | **CtrlFlow:** 6.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 13.92; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (11.6%), Guard Balance (formerly Safety Score) (9.6%), Complexity Load (formerly Cognitive Load) (6.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_sgr_state_parse_boolean_attributes_off` **(Defensive Guards)** (Impact: 4.8)
    * *Intent:* """_sgr_state_update parses all boolean attribute off codes."""
  * `test_sgr_state_parse_compound_and_reset` **(Defensive Guards)** (Impact: 3.6)
    * *Intent:* """_sgr_state_update handles compound sequences and reset."""
  * `test_sgr_state_to_sequence_all_attributes` **(Defensive Guards)** (Impact: 3.4)
    * *Intent:* """_sgr_state_to_sequence handles all attributes."""
  * `test_wrap_propagates_sgr` **(Defensive Guards)** (Impact: 2.8)
    * *Intent:* """Wrap() propagates SGR codes across lines by default."""
  * `test_wrap_preserves_non_sgr_sequences` **(Defensive Guards)** (Impact: 2.3)
    * *Intent:* """Wrap() preserves non-SGR sequences (OSC hyperlinks)."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 127`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`
* *Risk/State:* State Mutation `state_mutation: 19`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 96`, Documentation Blocks `doc: 25`, Test Assertions `test: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.92
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, re, wcwidth, wcwidth.sgr_state
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wcwidth-0.6.0/tests/test_clip.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.444)
- **Top Global Matches:** file_cluster_13: 6.444, file_cluster_15: 8.118, file_cluster_2: 8.137
- **Magnitude:** 81.24 | **LOC:** 263 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 13.92; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (24.0%), Connectivity (formerly Api Exposure) (12.1%)
- **Documentation Coverage:** 96.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_clip_tab_expansion` **(Annotated & Test Methods)** (Impact: 2.5)
  * `test_clip_basic` **(Annotated & Test Methods)** (Impact: 2.3)
  * `test_clip_cjk` **(Annotated & Test Methods)** (Impact: 2.3)
  * `test_clip_cjk_width_consistency` **(Annotated & Test Methods)** (Impact: 2.3)
  * `test_clip_control_chars_zero_width` **(Annotated & Test Methods)** (Impact: 2.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`
* *Risk/State:* State Mutation `state_mutation: 9`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Documentation Blocks `doc: 2`, Test Assertions `test: 37`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.92
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` pytest, wcwidth
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wcwidth-0.6.0/bin/verify-table-integrity.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 5.818)
- **Top Global Matches:** file_cluster_9: 5.818, file_cluster_15: 12.037, file_cluster_16: 12.311
- **Magnitude:** 79.14 | **LOC:** 136 | **CtrlFlow:** 28.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 13.92; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Compute Cores)** (Impact: 16.0)
    * *Intent:* # local from wcwidth import ZERO_WIDTH, WIDE_EASTASIAN, list_versions reversed_uni_versions = list(r...
  * `bisearch_pair` **(Compute Cores)** (Impact: 13.0)
    * *Intent:* """A copy of wcwidth._bisearch() but also returns the range of matched values."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 17`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.92
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` logging, wcwidth
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wcwidth-0.6.0/bin/wcwidth-libc-comparator.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.365)
- **Top Global Matches:** file_cluster_12: 6.365, file_cluster_15: 8.404, file_cluster_16: 8.804
- **Magnitude:** 50.88 | **LOC:** 125 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 13.92; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (58.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (48.0%)
- **Documentation Coverage:** 27.2727% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Defensive Guards)** (Impact: 13.2)
    * *Intent:* """ Program entry point. Load the entire Unicode table into memory, excluding those that: - are not ...
  * `report_ucs_msg` **(Parameter Forwarders)** (Impact: 3.0)
    * *Intent:* """ Return string report of combining character differences. :param ucs: unicode point. :type ucs: u...
  * `_is_equal_wcwidth` **(Encapsulated Accessors)** (Impact: 2.2)
  * `is_named` **(Defensive Guards)** (Impact: 1.9)
    * *Intent:* """ Whether the unicode point ``ucs`` has a name. :rtype bool """
  * `is_not_combining` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.92
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ctypes.util, locale, sys, unicodedata, warnings, wcwidth
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wcwidth-0.6.0/wcwidth/bisearch.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.975)
- **Top Global Matches:** file_cluster_9: 6.975, file_cluster_15: 12.895, file_cluster_0: 13.05
- **Magnitude:** 29.7 | **LOC:** 30 | **CtrlFlow:** 40.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 74.308; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (60.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (28.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bisearch` **(Compute Cores)** (Impact: 13.4)
    * *Intent:* """ Binary search in interval table. :param ucs: Ordinal value of unicode character. :param table: T...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 74.308
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.286508
  * `Imports (Out-Degree: 0):` __future__
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `wcwidth-0.6.0/tests/test_ambiguous.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.062)
- **Top Global Matches:** file_cluster_13: 7.062, file_cluster_15: 8.502, file_cluster_11: 8.585
- **Magnitude:** 29.26 | **LOC:** 81 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 13.92; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (23.7%), Connectivity (formerly Api Exposure) (10.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_wcwidth_ambiguous_default` **(Annotated & Test Methods)** (Impact: 1.9)
    * *Intent:* """Ambiguous characters return width 1 by default."""
  * `test_wcwidth_ambiguous_wide` **(Annotated & Test Methods)** (Impact: 1.9)
    * *Intent:* """Ambiguous characters return width 2 when ambiguous_width=2."""
  * `test_wide_not_affected_by_ambiguous` **(Defensive Guards)** (Impact: 1.3)
    * *Intent:* """Wide characters remain wide regardless of ambiguous_width."""
  * `test_wcswidth_mixed_ambiguous_and_wide` **(Defensive Guards)** (Impact: 1.2)
    * *Intent:* """Mixed CJK and ambiguous characters."""
  * `test_width_ambiguous` **(Defensive Guards)** (Impact: 1.2)
    * *Intent:* """Width() respects ambiguous_width parameter."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 10`, Test Assertions `test: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.92
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` pytest, wcwidth
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wcwidth-0.6.0/bin/new-wide-by-version.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 10.082)
- **Top Global Matches:** file_cluster_9: 10.082, file_cluster_12: 12.427, file_cluster_7: 13.026
- **Magnitude:** 27.5 | **LOC:** 49 | **CtrlFlow:** 28.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 13.92; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (36.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 8.0)
    * *Intent:* """List new WIDE characters at each unicode version."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 6`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.92
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` json, sys, wcwidth
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wcwidth-0.6.0/wcwidth/escape_sequences.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.768)
- **Top Global Matches:** file_cluster_2: 2.768, file_cluster_17: 5.117, file_cluster_13: 6.143
- **Magnitude:** 23.78 | **LOC:** 70 | **CtrlFlow:** 2.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 35.631; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.2%), Guard Balance (formerly Safety Score) (55.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (16.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 35.631
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.257123
  * `Imports (Out-Degree: 0):` re
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `wcwidth-0.6.0/wcwidth/table_zero.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.572)
- **Top Global Matches:** file_cluster_2: 2.572, file_cluster_17: 5.146, file_cluster_13: 6.439
- **Magnitude:** 22.82 | **LOC:** 351 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 21.421; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (9.3%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.421
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.24458
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `wcwidth-0.6.0/wcwidth/control_codes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.299)
- **Top Global Matches:** file_cluster_2: 5.299, file_cluster_17: 6.067, file_cluster_15: 7.271
- **Magnitude:** 22.52 | **LOC:** 47 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 21.421; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.2%), Guard Balance (formerly Safety Score) (54.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (11.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.421
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.24458
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `wcwidth-0.6.0/tests/test_ucslevel.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.808)
- **Top Global Matches:** file_cluster_15: 7.808, file_cluster_11: 7.976, file_cluster_2: 8.063
- **Magnitude:** 21.2 | **LOC:** 59 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 13.92; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (23.5%), Connectivity (formerly Api Exposure) (9.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_env_var_ignored` **(Defensive Guards)** (Impact: 1.7)
    * *Intent:* """UNICODE_VERSION environment variable is ignored."""
  * `test_wcmatch_version_always_latest` **(Defensive Guards)** (Impact: 1.6)
    * *Intent:* """_wcmatch_version always returns latest regardless of input."""
  * `test_unicode_version_param_ignored` **(Defensive Guards)** (Impact: 1.6)
    * *Intent:* """unicode_version parameter is ignored in wcwidth/wcswidth."""
  * `test_list_versions_single` **(Defensive Guards)** (Impact: 1.2)
    * *Intent:* """list_versions returns only the latest version."""
  * `test_latest` **(Defensive Guards)** (Impact: 1.2)
    * *Intent:* """wcwidth._wcmatch_version('latest') returns the latest version."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 7`, Test Assertions `test: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.92
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` wcwidth
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `wcwidth-0.6.0/wcwidth/table_mc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.947)
- **Top Global Matches:** file_cluster_2: 2.947, file_cluster_17: 5.35, file_cluster_13: 6.585
- **Magnitude:** 19.94 | **LOC:** 207 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 21.421; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (10.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.421
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.24458
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `wcwidth-0.6.0/wcwidth/table_ambiguous.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.051)
- **Top Global Matches:** file_cluster_2: 3.051, file_cluster_17: 5.409, file_cluster_13: 6.63
- **Magnitude:** 19.6 | **LOC:** 190 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 21.421; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (10.2%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.421
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.24458
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `wcwidth-0.6.0/tests/test_core.py` (PYTHON) | Magnitude: 174.78 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 195), State Mutation (state_mutation: 92), Variable Declarations (core_var_decl: 92), snake_case Names (design_snake_case: 90)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `wcwidth-0.6.0/tests/test_justify.py` (PYTHON) | Magnitude: 15.46 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 43), Space Indentation (indent_spaces: 39), Defensive Checks (assert/try/guards) (safety: 38), Variable Declarations (core_var_decl: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `wcwidth-0.6.0/bin/wcwidth-browser.py` (PYTHON) | Magnitude: 914.38 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 548), State Mutation (state_mutation: 182), Variable Declarations (core_var_decl: 144), snake_case Names (design_snake_case: 140)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `wcwidth-0.6.0/wcwidth/wcwidth.py` -> **Severity: 12.249** (Bridge: 0.1225 * Flux: 100.0%)
- `wcwidth-0.6.0/wcwidth/__init__.py` -> **Severity: 1.817** (Bridge: 0.0586 * Flux: 31.0026%)
- `wcwidth-0.6.0/wcwidth/textwrap.py` -> **Severity: 0.45** (Bridge: 0.0045 * Flux: 100.0%)
- `wcwidth-0.6.0/wcwidth/grapheme.py` -> **Severity: 0.172** (Bridge: 0.0017 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `wcwidth-0.6.0/wcwidth/wcwidth.py` -> **Severity: 36.645** (Embedded: 0.4091 * Error Risk: 89.5771%)
- `wcwidth-0.6.0/wcwidth/__init__.py` -> **Severity: 26.312** (Embedded: 0.4737 * Error Risk: 55.5485%)
- `wcwidth-0.6.0/wcwidth/textwrap.py` -> **Severity: 25.213** (Embedded: 0.2812 * Error Risk: 89.6475%)
- `wcwidth-0.6.0/wcwidth/sgr_state.py` -> **Severity: 25.148** (Embedded: 0.2949 * Error Risk: 85.2679%)
- `wcwidth-0.6.0/wcwidth/grapheme.py` -> **Severity: 23.747** (Embedded: 0.3 * Error Risk: 79.1568%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `wcwidth-0.6.0/wcwidth/wcwidth.py` -> **Severity: 9077.659** (Blast Radius: 105.906 * Doc Risk: 85.7143%)
- `wcwidth-0.6.0/wcwidth/sgr_state.py` -> **Severity: 4156.502** (Blast Radius: 58.191 * Doc Risk: 71.4286%)
- `wcwidth-0.6.0/wcwidth/grapheme.py` -> **Severity: 3944.974** (Blast Radius: 69.037 * Doc Risk: 57.1429%)
- `wcwidth-0.6.0/wcwidth/textwrap.py` -> **Severity: 1840.455** (Blast Radius: 48.312 * Doc Risk: 38.0952%)
- `wcwidth-0.6.0/tests/test_justify.py` -> **Severity: 1392.0** (Blast Radius: 13.92 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1272 call pairs -- scoped 37.7%, unique 0.0%, ambiguous 5.2%, external 57.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1272 | 37.7% | 0.0% | 5.2% | 57.2% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 23 source files by call graph, 0 headers by include count, 14 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `wcwidth-0.6.0/wcwidth/wcwidth.py` | 13 | 136 | 118 |
| `wcwidth-0.6.0/wcwidth/grapheme.py` | 5 | 20 | 57 |
| `wcwidth-0.6.0/wcwidth/sgr_state.py` | 3 | 17 | 71 |
| `wcwidth-0.6.0/wcwidth/textwrap.py` | 3 | 23 | 25 |
| `wcwidth-0.6.0/wcwidth/unicode_versions.py` | 3 | 2 | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 9 | 9 | 0 |
| blessed | 1 | 1 | 0 |
| dateutil | 1 | 1 | 0 |
| jinja2 | 1 | 1 | 0 |
| pytest_codspeed | 1 | 1 | 0 |
| requests | 1 | 1 | 0 |
| typing_extensions | 1 | 1 | 0 |
| urllib3 | 1 | 1 | 0 |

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
