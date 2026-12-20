# ARCHITECTURAL_BRIEF: coverage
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
- **Scope:** 242 analyzed artifact(s), 28189 LOC.
- **Load-bearing artifact:** `coverage-7.13.5/tests/coveragetest.py` -- 40 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `coverage-7.13.5/tests/test_api.py` -- pulls in 25 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `coverage-7.13.5/tests/test_api.py` at magnitude 594.12 (structural weight, not risk).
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
| Total Artifacts | 339 |
| Analyzed Artifacts (Scanned) | 242 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 97 |
| Total LOC | 28189 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 71.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3364 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.5568 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.2462 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 9 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 121 | 17453 | 50.0% |
| HTML | 67 | 8169 | 27.7% |
| PLAINTEXT | 18 | 0 | 7.4% |
| YAML | 12 | 1036 | 5.0% |
| M4 | 8 | 61 | 3.3% |
| MARKDOWN | 5 | 0 | 2.1% |
| CSS | 4 | 465 | 1.7% |
| MAKEFILE | 2 | 248 | 0.8% |
| SHELL | 2 | 49 | 0.8% |
| JAVASCRIPT | 2 | 708 | 0.8% |
| XML | 1 | 0 | 0.4% |

## 4.1 SOURCE ENCODINGS
All 242 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 64%, Large Core Modules (2) 13%, Parameter Forwarders Files 5%, Declarative / Non-Code 5%, Large Core Modules (3) 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 219 | 90.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 23 | 9.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 97*

**Composition by Extension & Reason:**
- `.rst`: 41x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 13x Excluded (Unsupported Extension: 'no_extension'), 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Unsupported Format (.undeterminable)
- `.pip`: 9x Excluded (Unsupported Extension: '.pip')
- `.png`: 8x Excluded (Explicitly Denied Extension: '.png')
- `.html`: 1x Excluded (Saturation: Line 88 exceeds 500 chars), 1x Packed Payload Guard (Impossible Density: 4.43 hits/line), 1x Packed Payload Guard (Impossible Density: 4.44 hits/line)
- `.yaml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 2x Excluded (Unsupported Extension: '.toml')
- `.ini`: 2x Excluded (Unsupported Extension: '.ini')
- `.xml`: 1x Excluded (Machine-Generated Source Code Signature: 23 LOC), 1x Excluded (Machine-Generated Source Code Signature: 25 LOC)
- `.tok`: 2x Excluded (Unsupported Extension: '.tok')
- `.cff`: 1x Excluded (Unsupported Extension: '.cff')
- `.pth`: 1x Excluded (Unsupported Extension: '.pth')
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 261 LOC)
- `.dtd`: 1x Excluded (Unsupported Extension: '.dtd')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 78.3 | 7.4 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 87.7 | 26.8 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 89.9 | 1.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.2 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 96.3 | 8.1 | 9.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 99.8 | 3.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 9.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 12.7 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 27.4 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 220 | 45 | 2 | `coverage-7.13.5/tests/test_api.py` |
| cleanup | 453 | 45 | 6 | `coverage-7.13.5/tests/test_api.py` |
| guards | 1746 | 74 | 22 | `coverage-7.13.5/tests/test_report.py` |
| danger | 408 | 69 | 4 | `coverage-7.13.5/tests/test_json.py` |
| concurrency | 120 | 88 | 1 | `coverage-7.13.5/tests/test_concurrency.py` |
| connectivity | 2805 | 147 | 21 | `coverage-7.13.5/tests/test_arcs.py` |
| io | 2141 | 118 | 27 | `coverage-7.13.5/tests/test_process.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 14 | 5 | 0 | `coverage-7.13.5/tests/helpers.py` |
| time | 10 | 7 | 0 | `coverage-7.13.5/lab/show_pyc.py` |
| serialization | 43 | 16 | 0 | `coverage-7.13.5/tests/test_xml.py` |
| regex | 85 | 30 | 1 | `coverage-7.13.5/tests/js/tests.js` |
| events | 18 | 6 | 0 | `coverage-7.13.5/tests/gold/html/support/coverage_html_cb_bcae5fc4.js` |
| tests | 1722 | 47 | 17 | `coverage-7.13.5/tests/test_data.py` |
| docs | 700 | 154 | 9 | `coverage-7.13.5/tests/test_api.py` |
| debt | 244 | 57 | 2 | `coverage-7.13.5/igor.py` |
| mutation | 10819 | 168 | 86 | `coverage-7.13.5/tests/test_data.py` |
| dead_code | 1196 | 54 | 11 | `coverage-7.13.5/tests/test_arcs.py` |
| credential | 3 | 3 | 0 | `coverage-7.13.5/Makefile` |
| threat | 3 | 3 | 0 | `coverage-7.13.5/tests/test_execfile.py` |
| ml_ai | 2 | 2 | 0 | `coverage-7.13.5/Makefile` |
| ui | 367 | 71 | 6 | `coverage-7.13.5/tests/gold/html/support/coverage_html_cb_bcae5fc4.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `coverage-7.13.5/tests/test_process.py` (Hits: 51)
- `coverage-7.13.5/tests/test_data.py` (Hits: 45)
- `coverage-7.13.5/tests/gold/html/omit_1/main_py.html` (Hits: 41)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **coveragetest.py** (`coverage-7.13.5/tests/coveragetest.py`) — 40 inbound connections
2. **mixins.py** (`coverage-7.13.5/tests/mixins.py`) — 33 inbound connections
3. **helpers.py** (`coverage-7.13.5/tests/helpers.py`) — 27 inbound connections
4. **testenv.py** (`coverage-7.13.5/tests/testenv.py`) — 12 inbound connections
5. **goldtest.py** (`coverage-7.13.5/tests/goldtest.py`) — 5 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_api.py** (`coverage-7.13.5/tests/test_api.py`) — 25 outbound dependencies
2. **test_concurrency.py** (`coverage-7.13.5/tests/test_concurrency.py`) — 24 outbound dependencies
3. **test_html.py** (`coverage-7.13.5/tests/test_html.py`) — 23 outbound dependencies
4. **test_process.py** (`coverage-7.13.5/tests/test_process.py`) — 23 outbound dependencies
5. **coveragetest.py** (`coverage-7.13.5/tests/coveragetest.py`) — 22 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `one_file` **(Many-Argument Workhorses)** (@ `coverage-7.13.5/lab/parser.py`) -> Impact: **47.4** | LOC: 67
  * *Intent:* """Process just one file."""
- `check_coverage` **(Many-Argument Workhorses)** (@ `coverage-7.13.5/tests/coveragetest.py`) -> Impact: **40.8** | LOC: 86
- `_make_summary` **(Many-Argument Workhorses)** (@ `coverage-7.13.5/tests/test_json.py`) -> Impact: **34.4** | LOC: 65
- `assert_warnings` **(Many-Argument Workhorses)** (@ `coverage-7.13.5/tests/coveragetest.py`) -> Impact: **32.2** | LOC: 62
- `should_skip` **(Compute Cores)** (@ `coverage-7.13.5/igor.py`) -> Impact: **31.2** | LOC: 35
  * *Intent:* """Is there a reason to skip these tests? Return empty string to run tests, or a message about why we are skipping the tests. """
- `wire_up_filter` **(I/O & Config Routines)** (@ `coverage-7.13.5/tests/gold/html/support/coverage_html_cb_bcae5fc4.js`) -> Impact: **29.6** | LOC: 132
  * *Intent:* // Create the events for the filter box.
- `show_code` **(Many-Argument Workhorses)** (@ `coverage-7.13.5/lab/show_pyc.py`) -> Impact: **28.8** | LOC: 55
  * *Intent:* # fmt: on
- `find_not_partial_lines` **(Many-Argument Workhorses)** (@ `coverage-7.13.5/lab/warn_executed.py`) -> Impact: **28.5** | LOC: 50
- `arc_ascii_art` **(Compute Cores)** (@ `coverage-7.13.5/lab/parser.py`) -> Impact: **27.9** | LOC: 38
  * *Intent:* """Draw arcs as ascii art. Returns a dictionary mapping line numbers to ascii strings to draw for that line. """
- `make_file` **(Many-Argument Workhorses)** (@ `coverage-7.13.5/tests/helpers.py`) -> Impact: **27.7** | LOC: 63

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `coverage-7.13.5/tests` | 55 | 9507.4 | 10.79% | 0.0% |
| `coverage-7.13.5/lab` | 17 | 1174.0 | 35.41% | 8.95% |
| `coverage-7.13.5` | 9 | 605.6 | 6.43% | 7.24% |
| `coverage-7.13.5/tests/gold/html/support` | 2 | 514.35 | 47.94% | 0.0% |
| `coverage-7.13.5/ci` | 5 | 251.16 | 26.96% | 0.0% |
| `coverage-7.13.5/.github/workflows` | 8 | 237.32 | 7.68% | 0.0% |
| `coverage-7.13.5/requirements` | 7 | 92.44 | 0.0% | 0.0% |
| `coverage-7.13.5/doc` | 4 | 78.8 | 8.48% | 17.72% |
| `coverage-7.13.5/tests/modules/pkg1` | 6 | 75.28 | 0.0% | 0.0% |
| `coverage-7.13.5/tests/modules/process_test` | 2 | 74.16 | 11.34% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `coverage-7.13.5/lab/hack_pyc.py` -> **89.9121%** Exposure
- `coverage-7.13.5/doc/cog_helpers.py` -> **70.8855%** Exposure
- `coverage-7.13.5/igor.py` -> **65.1355%** Exposure
- `coverage-7.13.5/lab/extract_code.py` -> **62.2459%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `coverage-7.13.5/ci/comment_on_fixes.py` -> **100.0%** Exposure
- `coverage-7.13.5/ci/update_rtfd.py` -> **100.0%** Exposure
- `coverage-7.13.5/doc/cog_helpers.py` -> **100.0%** Exposure
- `coverage-7.13.5/igor.py` -> **100.0%** Exposure
- `coverage-7.13.5/lab/extract_code.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `coverage-7.13.5/tests/test_arcs.py` -> **112** Orphaned Functions | **0** Duplicates
- `coverage-7.13.5/tests/test_data.py` -> **80** Orphaned Functions | **0** Duplicates
- `coverage-7.13.5/tests/test_api.py` -> **79** Orphaned Functions | **0** Duplicates
- `coverage-7.13.5/tests/test_coverage.py` -> **71** Orphaned Functions | **0** Duplicates
- `coverage-7.13.5/tests/test_process.py` -> **70** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `969` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `coverage-7.13.5/tests/test_api.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.017)
- **Top Global Matches:** file_cluster_12: 7.017, file_cluster_5: 9.024, file_cluster_15: 9.343
- **Magnitude:** 594.12 | **LOC:** 1661 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **25**; blast radius 3.165; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.1%), Connectivity (formerly Api Exposure) (12.8%), Complexity Load (formerly Cognitive Load) (12.1%)
- **Documentation Coverage:** 83.8384% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `clean_files` **(Generic / Templated Code)** (Impact: 10.5)
    * *Intent:* """Remove names matching `pats` from `files`, a list of file names."""
  * `test_pretend_to_be_nose_with_cover` **(Many-Argument Workhorses)** (Impact: 9.7)
    * *Intent:* """This is what the nose --with-cover plugin does."""
  * `test_pretend_to_be_pytestcov` **(Many-Argument Workhorses)** (Impact: 7.2)
    * *Intent:* """Act like pytest-cov."""
  * `test_combining_bad_data` **(Many-Argument Workhorses)** (Impact: 7.0)
    * *Intent:* # If you try to combine a bad data file, then you will get a warning, # and the file will remain. se...
  * `test_stdlib` **(Defensive Guards)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 203
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 333`, Calls & Signatures With Arguments `args: 99`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 179`, Unreferenced Definitions `unreferenced_by_name: 79`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 113`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 113`, Documentation Blocks `doc: 31`, Test Assertions `test: 118`, Resource Cleanup (close/free/dispose) `cleanup: 49`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` __future__, collections.abc, colorsys, coverage, coverage.data, coverage.exceptions, coverage.files, coverage.misc...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/tests/test_process.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.145)
- **Top Global Matches:** file_cluster_15: 7.145, file_cluster_13: 7.885, file_cluster_12: 8.259
- **Magnitude:** 584.1 | **LOC:** 1772 | **CtrlFlow:** 2.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 3.165; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.0%), Complexity Load (formerly Cognitive Load) (19.1%), Connectivity (formerly Api Exposure) (12.1%)
- **Documentation Coverage:** 89.7436% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_pth_and_source_work_together` **(Many-Argument Workhorses)** (Impact: 19.7)
  * `test_execv_patch` **(Many-Argument Workhorses)** (Impact: 11.8)
  * `test_fork` **(Defensive Guards)** (Impact: 11.5)
  * `test_os_exit` **(Defensive Guards)** (Impact: 8.9)
  * `test_timid` **(Defensive Guards)** (Impact: 8.4)
    * *Intent:* # When meta-coverage testing, this test doesn't work, because it finds # coverage.py's own trace fun...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 237
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 303`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 78`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 177`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 70`
* *Architecture:* File & Network I/O `io: 51`, Public / Exported Surface `api: 90`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 149`, Documentation Blocks `doc: 24`, Test Assertions `test: 101`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, coverage, coverage.data, coverage.files, coverage.sqldata, csv, glob, itertools...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/tests/test_data.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.381)
- **Top Global Matches:** file_cluster_12: 7.381, file_cluster_5: 9.266, file_cluster_15: 9.869
- **Magnitude:** 581.88 | **LOC:** 1130 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 3.165; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (28.8%), Concurrency Surface (formerly Concurrency) (20.2%)
- **Documentation Coverage:** 92.0455% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make_data_files` **(Type Conversions)** (Impact: 14.9)
    * *Intent:* """Make a number data files. `spec` is a string dictating the data for each file. Same characters in...
  * `test_thread_stress` **(Defensive Guards)** (Impact: 6.6)
  * `test_meta_data` **(Defensive Guards)** (Impact: 5.2)
    * *Intent:* # TODO: do we care about this? # The metadata written to the data file shouldn't interfere with # ha...
  * `test_skipping_duplicates` **(Defensive Guards)** (Impact: 4.9)
    * *Intent:* # Check that DataFileClassifier correctly notices when data is # duplicated, and tells us to combine...
  * `DebugCoverageData` **(Defensive Guards)** (Impact: 4.5)
    * *Intent:* """Factory for CovergeData instances with debugging turned on. This lets us exercise the debugging l...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 20 instances
* *Api Near Db Sink:* 2 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 261
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 220`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 88`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 221`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 80`
* *Architecture:* File & Network I/O `io: 45`, Public / Exported Surface `api: 93`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 66`, Documentation Blocks `doc: 14`, Test Assertions `test: 117`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, collections.abc, coverage.data, coverage.exceptions, coverage.files, coverage.types, gc, glob...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/tests/test_html.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.111)
- **Top Global Matches:** file_cluster_12: 7.111, file_cluster_15: 7.181, file_cluster_0: 8.853
- **Magnitude:** 569.64 | **LOC:** 1573 | **CtrlFlow:** 4.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 3.165; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (14.4%), Connectivity (formerly Api Exposure) (12.3%)
- **Documentation Coverage:** 80.6061% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assert_valid_hrefs` **(Defensive Guards)** (Impact: 11.5)
    * *Intent:* """Assert that the hrefs in htmlcov/*.html are valid. Doesn't check external links (those with a pro...
  * `test_dynamic_contexts` **(Defensive Guards)** (Impact: 9.4)
  * `test_dynamic_contexts_relative_files` **(Defensive Guards)** (Impact: 9.3)
  * `handle_starttag` **(Defensive Guards)** (Impact: 8.7)
  * `test_filtered_dynamic_contexts` **(Defensive Guards)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 207
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 245`, Calls & Signatures With Arguments `args: 83`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 151`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 63`
* *Architecture:* File & Network I/O `io: 32`, Public / Exported Surface `api: 91`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 64`, Documentation Blocks `doc: 30`, Test Assertions `test: 71`, Resource Cleanup (close/free/dispose) `cleanup: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` __future__, collections, coverage, coverage.exceptions, coverage.files, coverage.html, coverage.report_core, coverage.types...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/tests/test_concurrency.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.943)
- **Top Global Matches:** file_cluster_12: 6.943, file_cluster_15: 7.363, file_cluster_11: 8.724
- **Magnitude:** 511.46 | **LOC:** 865 | **CtrlFlow:** 11.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **24**; blast radius 3.165; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.3%), Guard Balance (formerly Safety Score) (63.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (30.4%)
- **Documentation Coverage:** 81.0811% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_thread_safe_save_data` **(Compute Cores)** (Impact: 18.4)
    * *Intent:* # Non-regression test for: https://github.com/coveragepy/coveragepy/issues/581 # Create some Python ...
  * `cant_trace_msg` **(Compute Cores)** (Impact: 16.7)
    * *Intent:* """What might coverage.py say about a concurrency setting and imported module?"""
  * `try_multiprocessing_code` **(Many-Argument Workhorses)** (Impact: 14.3)
  * `test_sigterm_multiprocessing_saves_data` **(Many-Argument Workhorses)** (Impact: 12.8)
    * *Intent:* # A terminated process should save its coverage data. self.make_file( "clobbered.py", """\ import mu...
  * `try_some_code` **(Many-Argument Workhorses)** (Impact: 12.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 68 instances
* *Async & Concurrency (weighted view):* 40
* *State Mutation (weighted view):* 248
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 127`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 112`, Unreferenced Definitions `unreferenced_by_name: 29`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 42`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 16`, Test Assertions `test: 53`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, collections.abc, coverage, coverage.data, coverage.exceptions, coverage.files, coverage.misc, coverage.sqldata...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/tests/gold/html/support/coverage_html_cb_bcae5fc4.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.476)
- **Top Global Matches:** file_cluster_10: 8.476, file_cluster_15: 8.724, file_cluster_12: 9.342
- **Magnitude:** 507.66 | **LOC:** 736 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (78.3%), Guard Balance (formerly Safety Score) (73.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (23.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wire_up_filter` **(I/O & Config Routines)** (Impact: 29.6)
    * *Intent:* // Create the events for the filter box.
  * `sortColumn` **(Compute Cores)** (Impact: 19.6)
  * `select_line_or_chunk` **(Compute Cores)** (Impact: 13.2)
    * *Intent:* // Select line number lineno, or if it is in a colored chunk, select the // entire chunk
  * `getCellValue` **(Compute Cores)** (Impact: 11.0)
    * *Intent:* // Helpers for table sorting
  * `wire_up_sorting` **(I/O & Config Routines)** (Impact: 10.8)
    * *Intent:* // Set up the click-to-sort columns.
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 87 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 292
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 90`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 118`
* *Architecture:* File & Network I/O `io: 12`, Async & Concurrency `concurrency: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/tests/test_arcs.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.591)
- **Top Global Matches:** file_cluster_15: 7.591, file_cluster_11: 8.861, file_cluster_2: 9.163
- **Magnitude:** 443.42 | **LOC:** 2425 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 3.165; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.2%), Connectivity (formerly Api Exposure) (12.5%), Complexity Load (formerly Cognitive Load) (2.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_exception_group` **(I/O & Config Routines)** (Impact: 5.6)
    * *Intent:* # PyPy3.11 traces this incorrectly: https://github.com/pypy/pypy/issues/5354 if env.PYPY: missing = ...
  * `test_pathologically_long_code_object` **(Defensive Guards)** (Impact: 4.7)
    * *Intent:* # https://github.com/coveragepy/coveragepy/issues/359 # Long code objects sometimes cause problems. ...
  * `test_absurd_wildcards` **(Defensive Guards)** (Impact: 4.2)
    * *Intent:* # https://github.com/coveragepy/coveragepy/issues/1421 self.check_coverage( """\ def absurd(x): matc...
  * `test_async_for` **(I/O & Config Routines)** (Impact: 3.0)
  * `test_for_else` **(I/O & Config Routines)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 179`, Calls & Signatures With Arguments `args: 112`, Function Declarations `func_start: 112`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 22`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 112`
* *Architecture:* Public / Exported Surface `api: 127`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 17`, Test Assertions `test: 118`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, coverage, coverage.data, coverage.files, coverage.python, pytest, tests.coveragetest, tests.helpers...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/igor.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.958)
- **Top Global Matches:** file_cluster_4: 7.958, file_cluster_15: 8.176, file_cluster_12: 8.289
- **Magnitude:** 413.94 | **LOC:** 555 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 3.165; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.8%), Debt Markers (formerly Tech Debt) (65.1%)
- **Documentation Coverage:** 0.9804% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `should_skip` **(Compute Cores)** (Impact: 31.2)
    * *Intent:* """Is there a reason to skip these tests? Return empty string to run tests, or a message about why w...
  * `run_tests_with_coverage` **(Many-Argument Workhorses)** (Impact: 13.3)
    * *Intent:* """Run tests, but with coverage."""
  * `main` **(Compute Cores)** (Impact: 9.8)
    * *Intent:* """Main command-line execution for igor. Verbs are taken from the command line, and extra words take...
  * `do_test_with_core` **(Compute Cores)** (Impact: 9.5)
    * *Intent:* """Run tests with a particular core."""
  * `print_banner` **(Type Conversions)** (Impact: 7.7)
    * *Intent:* """Print the version of Python."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 67 instances
* *State Mutation (weighted view):* 244
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 110`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 24`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 25`, Test Assertions `test: 3`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` coverage, coverage.html, coverage.version, datetime, glob, inspect, itertools, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/tests/test_cmdline.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.206)
- **Top Global Matches:** file_cluster_12: 6.206, file_cluster_15: 8.814, file_cluster_7: 9.158
- **Magnitude:** 397.7 | **LOC:** 1664 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **22**; blast radius 3.165; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.5%), Connectivity (formerly Api Exposure) (11.8%), Complexity Load (formerly Cognitive Load) (7.7%)
- **Documentation Coverage:** 94.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mock_command_line` **(Many-Argument Workhorses)** (Impact: 13.5)
  * `command_line` **(Defensive Guards)** (Impact: 11.2)
    * *Intent:* """Stub for command_line, the arg determines what it will do."""
  * `cmd_executes` **(Many-Argument Workhorses)** (Impact: 11.1)
  * `cmd_help` **(Defensive Guards)** (Impact: 8.3)
  * `test_fail_under` **(Generic / Templated Code)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 14 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 106
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 201`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 71`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 78`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 53`
* *Architecture:* Public / Exported Surface `api: 79`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 69`, Documentation Blocks `doc: 17`, Test Assertions `test: 75`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, ast, collections.abc, coverage, coverage.cmdline, coverage.config, coverage.control, coverage.exceptions...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/tests/test_plugins.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.532)
- **Top Global Matches:** file_cluster_12: 6.532, file_cluster_5: 8.822, file_cluster_7: 9.316
- **Magnitude:** 389.96 | **LOC:** 1334 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 3.165; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.3%), Complexity Load (formerly Cognitive Load) (13.5%), Connectivity (formerly Api Exposure) (11.6%)
- **Documentation Coverage:** 83.0357% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_bad_plugin` **(Many-Argument Workhorses)** (Impact: 26.3)
  * `test_plugin_sys_info` **(Defensive Guards)** (Impact: 7.5)
  * `run_all_functions` **(Defensive Guards)** (Impact: 6.6)
    * *Intent:* """Run all functions in `suite_name` under coverage."""
  * `get_plugin_options` **(Compute Cores)** (Impact: 5.5)
    * *Intent:* """Just return the options for `plugin` if this is the right module."""
  * `make_render_and_caller` **(I/O & Config Routines)** (Impact: 5.2)
    * *Intent:* """Make the render.py and caller.py files we need."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 129
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 188`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 95`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 41`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 64`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 74`, Documentation Blocks `doc: 21`, Test Assertions `test: 51`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, collections.abc, coverage, coverage.data, coverage.exceptions, coverage.misc, coverage.plugin, coverage.plugin_support...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/tests/test_report.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.52)
- **Top Global Matches:** file_cluster_15: 6.52, file_cluster_11: 7.906, file_cluster_13: 7.909
- **Magnitude:** 388.64 | **LOC:** 1298 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 3.165; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (34.9%), Complexity Load (formerly Cognitive Load) (15.6%), Connectivity (formerly Api Exposure) (11.7%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_summary_text` **(Generic / Templated Code)** (Impact: 4.4)
    * *Intent:* """Get text output from the SummaryReporter. The arguments are tuples: (name, value) for Coverage.se...
  * `test_report_include_relative_files_and_wildcard_path` **(I/O & Config Routines)** (Impact: 4.2)
  * `test_report_precision` **(Defensive Guards)** (Impact: 4.2)
  * `test_run_omit_vs_report_omit` **(Defensive Guards)** (Impact: 4.0)
    * *Intent:* # https://github.com/coveragepy/coveragepy/issues/622 # report:omit shouldn't clobber run:omit. self...
  * `test_test_data` **(Defensive Guards)** (Impact: 4.0)
    * *Intent:* # We use our own test files as test data. Check that our assumptions # about them are still valid. W...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 269`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 136`, Unreferenced Definitions `unreferenced_by_name: 55`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 66`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 154`, Documentation Blocks `doc: 14`, Test Assertions `test: 75`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, coverage, coverage.control, coverage.data, coverage.exceptions, coverage.files, coverage.report, coverage.types...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/tests/coveragetest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.02)
- **Top Global Matches:** file_cluster_5: 7.02, file_cluster_12: 7.486, file_cluster_7: 9.836
- **Magnitude:** 372.88 | **LOC:** 527 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **40** in-repo importer(s); it depends on **22**; blast radius 50.451; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (96.3%), Guard Balance (formerly Safety Score) (69.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (22.0%)
- **Documentation Coverage:** 31.0345% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_coverage` **(Many-Argument Workhorses)** (Impact: 40.8)
  * `assert_warnings` **(Many-Argument Workhorses)** (Impact: 32.2)
  * `make_data_file` **(Many-Argument Workhorses)** (Impact: 16.9)
  * `run_command_status` **(Many-Argument Workhorses)** (Impact: 11.0)
    * *Intent:* """Run the command-line `cmd` in a subprocess, and print its output. Use this when you need to test ...
  * `get_report` **(Many-Argument Workhorses)** (Impact: 10.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 154
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 109`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 72`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 31`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 30`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 50.451
  * `Betweenness (structural):` 0.000335 | `Closeness (structural):` 0.163934
  * `Imports (Out-Degree: 2):` __future__, collections, collections.abc, contextlib, coverage, coverage.cmdline, coverage.data, coverage.misc...
  * `Imported By (In-Degree: 40):` (Excluded from Brief to save tokens)

### `coverage-7.13.5/tests/test_parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.811)
- **Top Global Matches:** file_cluster_15: 6.811, file_cluster_13: 7.404, file_cluster_11: 7.706
- **Magnitude:** 338.68 | **LOC:** 1323 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 3.165; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (34.0%), Connectivity (formerly Api Exposure) (11.7%)
- **Documentation Coverage:** 96.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_excluding_function` **(I/O & Config Routines)** (Impact: 7.4)
  * `test_excluding_bug1713` **(Defensive Guards)** (Impact: 4.2)
  * `test_excluding_else_suite` **(I/O & Config Routines)** (Impact: 3.3)
  * `test_excluding_try_except` **(Defensive Guards)** (Impact: 3.3)
  * `test_excluding_for_suite` **(Defensive Guards)** (Impact: 3.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 215`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 115`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 58`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 66`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 122`, Documentation Blocks `doc: 10`, Test Assertions `test: 73`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, ast, coverage, coverage.exceptions, coverage.parser, pytest, re, tests.coveragetest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/tests/test_config.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.122)
- **Top Global Matches:** file_cluster_15: 8.122, file_cluster_12: 8.382, file_cluster_13: 8.514
- **Magnitude:** 315.02 | **LOC:** 1142 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 3.165; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (31.4%), Connectivity (formerly Api Exposure) (11.9%), Complexity Load (formerly Cognitive Load) (8.2%)
- **Documentation Coverage:** 84.127% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_force_environment` **(Defensive Guards)** (Impact: 8.0)
  * `test_core_option` **(Defensive Guards)** (Impact: 4.2)
    * *Intent:* # Test that the core option can be set in the configuration file. self.del_environ("COVERAGE_CORE") ...
  * `assert_config_settings_are_correct` **(Defensive Guards)** (Impact: 4.1)
    * *Intent:* """Check that `cov` has all the settings from LOTSA_SETTINGS."""
  * `test_environment_vars_in_toml_config` **(Defensive Guards)** (Impact: 3.5)
    * *Intent:* # Config files can have $envvars in them. self.make_file( filename, """\ [tool.coverage.run] data_fi...
  * `test_tilde_in_toml_config` **(State Mutators)** (Impact: 3.5)
    * *Intent:* # Config entries that are file paths can be tilde-expanded. self.make_file( filename, """\ [tool.cov...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 248`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 80`, Unreferenced Definitions `unreferenced_by_name: 56`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 66`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 128`, Documentation Blocks `doc: 14`, Test Assertions `test: 107`, Resource Cleanup (close/free/dispose) `cleanup: 31`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, coverage, coverage.config, coverage.exceptions, coverage.tomlconfig, coverage.types, os, pathlib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/lab/parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.399)
- **Top Global Matches:** file_cluster_6: 7.399, file_cluster_4: 7.635, file_cluster_9: 14.418
- **Magnitude:** 308.04 | **LOC:** 221 | **CtrlFlow:** 38.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 3.165; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `one_file` **(Many-Argument Workhorses)** (Impact: 47.4)
    * *Intent:* """Process just one file."""
  * `arc_ascii_art` **(Compute Cores)** (Impact: 27.9)
    * *Intent:* """Draw arcs as ascii art. Returns a dictionary mapping line numbers to ascii strings to draw for th...
  * `main` **(Compute Cores)** (Impact: 16.9)
    * *Intent:* """A main function for trying the code from the command line."""
  * `disassemble` **(Compute Cores)** (Impact: 15.3)
    * *Intent:* """Disassemble code, for ad-hoc experimenting."""
  * `first_all_blanks` **(Type Conversions)** (Impact: 7.6)
    * *Intent:* """Find the first position that is all blank in the strings ss."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 168
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 58`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 9`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` collections, coverage.parser, coverage.python, dis, glob, optparse, os, re...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/tests/test_json.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.757)
- **Top Global Matches:** file_cluster_5: 7.757, file_cluster_7: 8.279, file_cluster_12: 9.325
- **Magnitude:** 279.88 | **LOC:** 567 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 3.165; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (76.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (22.5%), Connectivity (formerly Api Exposure) (3.8%)
- **Documentation Coverage:** 88.2353% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_make_summary` **(Many-Argument Workhorses)** (Impact: 34.4)
  * `_make_file_result` **(Many-Argument Workhorses)** (Impact: 16.6)
  * `test_line_and_branch_coverage` **(Many-Argument Workhorses)** (Impact: 12.7)
  * `test_regions` **(Many-Argument Workhorses)** (Impact: 10.4)
  * `_make_region` **(Many-Argument Workhorses)** (Impact: 10.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 163
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 89`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 7`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 8`, Test Assertions `test: 9`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, coverage, datetime, json, os, pytest, tests.coveragetest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/tests/test_coverage.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.95)
- **Top Global Matches:** file_cluster_15: 6.95, file_cluster_11: 8.342, file_cluster_2: 8.354
- **Magnitude:** 276.04 | **LOC:** 1860 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 3.165; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.3%), Connectivity (formerly Api Exposure) (11.7%), Complexity Load (formerly Cognitive Load) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_attribute_annotation` **(Compute Cores)** (Impact: 4.9)
  * `test_expression` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* # Bare expressions as statements are tricky: some implementations # optimize some of them away. All ...
  * `test_pass` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* # pass is tricky: if it's the only statement in a block, then it is # "executed". But if it is not t...
  * `test_return` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_strange_unexecuted_continue` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* # This used to be true, but no longer is: # Peephole optimization of jumps to jumps can mean that so...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 71`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 71`
* *Architecture:* Public / Exported Surface `api: 81`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 11`, Test Assertions `test: 79`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, coverage, coverage.exceptions, pytest, tests.coveragetest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/tests/test_files.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.875)
- **Top Global Matches:** file_cluster_12: 6.875, file_cluster_15: 7.746, file_cluster_13: 7.891
- **Magnitude:** 272.26 | **LOC:** 805 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 3.165; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.0%), Connectivity (formerly Api Exposure) (11.9%), Complexity Load (formerly Cognitive Load) (7.2%)
- **Documentation Coverage:** 89.1304% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `globs_to_regex_params` **(Many-Argument Workhorses)** (Impact: 9.1)
  * `assert_mapped` **(Defensive Guards)** (Impact: 7.4)
    * *Intent:* """Assert that `inp` mapped through `aliases` produces `out`. If the aliases are not relative, then ...
  * `test_multiple_patterns` **(Defensive Guards)** (Impact: 6.8)
    * *Intent:* # also test the debugfn... msgs: list[str] = [] aliases = PathAliases(debugfn=msgs.append, relative=...
  * `test_dot` **(Annotated & Test Methods)** (Impact: 5.8)
  * `test_windows_on_linux` **(Generic / Templated Code)** (Impact: 4.5)
    * *Intent:* # https://github.com/coveragepy/coveragepy/issues/618 aliases = PathAliases(relative=rel_yn) for pat...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 107`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 61`, Unreferenced Definitions `unreferenced_by_name: 41`
* *Architecture:* Public / Exported Surface `api: 52`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 13`, Test Assertions `test: 77`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, collections.abc, coverage, coverage.exceptions, coverage.files, itertools, os, os.path...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/tests/test_debug.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.369)
- **Top Global Matches:** file_cluster_12: 6.369, file_cluster_5: 8.809, file_cluster_7: 9.042
- **Magnitude:** 259.98 | **LOC:** 512 | **CtrlFlow:** 3.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 3.165; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.6%), Complexity Load (formerly Cognitive Load) (19.9%), Connectivity (formerly Api Exposure) (12.6%)
- **Documentation Coverage:** 86.3636% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_short_stack_full` **(Defensive Guards)** (Impact: 6.6)
  * `test_debug_sys_ctracer` **(Defensive Guards)** (Impact: 4.6)
  * `test_short_stack_frame_ids` **(Defensive Guards)** (Impact: 4.6)
  * `test_info_formatter_with_generator` **(Type Conversions)** (Impact: 3.2)
  * `f1_debug_output` **(Generic / Templated Code)** (Impact: 2.8)
    * *Intent:* """Runs some code with `debug` option, returns the debug output."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 162`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 72`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 50`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 74`, Documentation Blocks `doc: 15`, Test Assertions `test: 42`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, ast, collections.abc, coverage, coverage.debug, coverage.exceptions, io, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/tests/test_xml.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.224)
- **Top Global Matches:** file_cluster_12: 6.224, file_cluster_7: 8.84, file_cluster_15: 8.983
- **Magnitude:** 255.04 | **LOC:** 616 | **CtrlFlow:** 3.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 3.165; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (12.2%), Connectivity (formerly Api Exposure) (11.8%)
- **Documentation Coverage:** 76.9231% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make_tree` **(Many-Argument Workhorses)** (Impact: 12.4)
    * *Intent:* """Make a tree of packages. Makes `width` directories, named d0 .. d{width-1}. Each directory has __...
  * `package_and_class_tags` **(Generic / Templated Code)** (Impact: 9.0)
    * *Intent:* """Run an XML report on `cov`, and get the package and class tags."""
  * `unbackslash` **(Defensive Guards)** (Impact: 8.9)
    * *Intent:* """Find strings in `v`, and replace backslashes with slashes throughout."""
  * `test_relative_source` **(Defensive Guards)** (Impact: 7.5)
  * `assert_source` **(Defensive Guards)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 87
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 71`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 29`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 44`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 16`, Test Assertions `test: 38`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, collections.abc, coverage, coverage.exceptions, coverage.files, coverage.misc, os, os.path...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/tests/helpers.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.554)
- **Top Global Matches:** file_cluster_5: 7.554, file_cluster_7: 9.846, file_cluster_12: 10.091
- **Magnitude:** 244.36 | **LOC:** 417 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **21**; blast radius 92.72; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Connectivity (formerly Api Exposure) (74.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (23.1%)
- **Documentation Coverage:** 30.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make_file` **(Many-Argument Workhorses)** (Impact: 27.7)
  * `arcz_to_arcs` **(Defensive Guards)** (Impact: 10.2)
    * *Intent:* """Convert a compact textual representation of arcs to a list of pairs. The text has space-separated...
  * `assert_coverage_warnings` **(Defensive Guards)** (Impact: 7.9)
  * `__getattr__` **(Compute Cores)** (Impact: 7.3)
  * `re_lines` **(Defensive Guards)** (Impact: 6.5)
    * *Intent:* """Return a list of lines selected by `pat` in the string `text`. If `match` is false, the selection...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 101
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 47`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 23`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 26`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 92.72
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.130073
  * `Imports (Out-Degree: 0):` __future__, collections, collections.abc, contextlib, coverage, coverage.debug, coverage.exceptions, coverage.types...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `coverage-7.13.5/tests/test_oddball.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.479)
- **Top Global Matches:** file_cluster_12: 6.479, file_cluster_7: 8.389, file_cluster_13: 9.16
- **Magnitude:** 238.76 | **LOC:** 790 | **CtrlFlow:** 6.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 3.165; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (17.0%), Connectivity (formerly Api Exposure) (10.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_exception` **(I/O & Config Routines)** (Impact: 11.6)
    * *Intent:* # Python 2.3's trace function doesn't get called with "return" if the # scope is exiting due to an e...
  * `test_long_recursion_recovery` **(Defensive Guards)** (Impact: 9.7)
    * *Intent:* # Test the core of bug 93: https://github.com/coveragepy/coveragepy/issues/93 # When recovering from...
  * `test_setting_new_trace_function` **(I/O & Config Routines)** (Impact: 8.0)
    * *Intent:* # https://github.com/coveragepy/coveragepy/issues/436 if testenv.SETTRACE_CORE or not env.PYBEHAVIOR...
  * `test_for_leaks` **(I/O & Config Routines)** (Impact: 7.9)
    * *Intent:* # Our original bad memory leak only happened on line numbers > 255, so # make a code object with mor...
  * `test_eval_codeobject_leak` **(Annotated & Test Methods)** (Impact: 6.1)
    * *Intent:* # https://github.com/coveragepy/coveragepy/issues/1924 code = """\ for i in range(10_000): r = eval(...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 117
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 53`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 12`, Test Assertions `test: 30`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` __future__, coverage, coverage.data, coverage.files, coverage.misc, os.path, py_compile, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/tests/test_context.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.076)
- **Top Global Matches:** file_cluster_5: 7.076, file_cluster_7: 8.416, file_cluster_12: 8.822
- **Magnitude:** 194.04 | **LOC:** 312 | **CtrlFlow:** 6.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 3.165; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (71.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (29.0%), Connectivity (formerly Api Exposure) (12.7%)
- **Documentation Coverage:** 91.5254% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_combining_arc_contexts` **(Defensive Guards)** (Impact: 10.6)
  * `test_combining_line_contexts` **(Defensive Guards)** (Impact: 6.9)
  * `test_dynamic_alone` **(Generic / Templated Code)** (Impact: 3.9)
  * `test_static_and_dynamic` **(Generic / Templated Code)** (Impact: 3.9)
  * `get_qualname` **(Interface Declarations)** (Impact: 3.5)
    * *Intent:* """Helper to return qualname_from_frame for the caller."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 84
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 42`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 6`, Test Assertions `test: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, coverage, coverage.context, coverage.data, coverage.types, inspect, os.path, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/lab/warn_executed.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.537)
- **Top Global Matches:** file_cluster_5: 8.537, file_cluster_12: 9.451, file_cluster_7: 10.382
- **Magnitude:** 175.48 | **LOC:** 214 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 3.165; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.6%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 57.21% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_not_partial_lines` **(Many-Argument Workhorses)** (Impact: 28.5)
  * `analyze_warnings` **(Many-Argument Workhorses)** (Impact: 14.4)
    * *Intent:* """ Find lines that match warn-executed or warn-not-partial patterns. Args: coverage_file: Path to t...
  * `find_executed_excluded_lines` **(Type Conversions)** (Impact: 7.8)
  * `read_warn_patterns` **(Generic / Templated Code)** (Impact: 4.9)
    * *Intent:* """Read "warn-executed" and "warn-not-partial" patterns from a TOML config file."""
  * `main` **(I/O & Config Routines)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 38`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 5`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` coverage.parser, coverage.results, coverage.sqldata, linecache, os, sys, tomllib
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `coverage-7.13.5/tests/test_testing.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.637)
- **Top Global Matches:** file_cluster_12: 7.637, file_cluster_15: 8.204, file_cluster_13: 8.908
- **Magnitude:** 173.92 | **LOC:** 494 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 3.165; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.6%), Connectivity (formerly Api Exposure) (11.7%), Complexity Load (formerly Cognitive Load) (7.6%)
- **Documentation Coverage:** 95.4545% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_same_python_executable` **(Stateful Encapsulated Methods)** (Impact: 9.9)
    * *Intent:* """Determine if `e1` and `e2` refer to the same Python executable. Either path could include symboli...
  * `test_assert_warnings` **(I/O & Config Routines)** (Impact: 3.8)
  * `test_file_count` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_sub_python_is_this_python` **(Defensive Guards)** (Impact: 2.8)
    * *Intent:* # Try it with a Python command. self.set_environ("COV_FOOBAR", "XYZZY") self.make_file( "showme.py",...
  * `test_all_our_source_files` **(Defensive Guards)** (Impact: 2.8)
    * *Intent:* # We run some tests over all of our source files, using all_our_source_files() # to get them all. Th...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 147`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 37`, TODO / Stub Markers `planned_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 29`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 12`, Test Assertions `test: 71`, Resource Cleanup (close/free/dispose) `cleanup: 48`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.165
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, coverage, coverage.exceptions, coverage.files, coverage.types, datetime, os, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `coverage-7.13.5/tests/test_setup.py` (PYTHON) | Magnitude: 16.46 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Defensive Checks (assert/try/guards) (safety: 12), Imports & Includes (import: 8)
- `coverage-7.13.5/doc/cog_helpers.py` (PYTHON) | Magnitude: 48.08 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 21), State Mutation (state_mutation: 14), Variable Declarations (core_var_decl: 13)
- `coverage-7.13.5/tests/test_html.py` (PYTHON) | Magnitude: 569.64 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 915), Structural Keywords (return/def/void/export) (structural_boundaries: 245), Variable Declarations (core_var_decl: 233), snake_case Names (design_snake_case: 222)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `coverage-7.13.5/lab/show_pyc.py` (PYTHON) | Magnitude: 173.56 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 155), State Mutation (state_mutation: 36), Branches & Conditionals (branch: 34), Variable Declarations (core_var_decl: 34)
- `coverage-7.13.5/lab/run_sysmon.py` (PYTHON) | Magnitude: 72.8 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 55), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Calls & Signatures With Arguments (args: 12), Function Declarations (func_start: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `coverage-7.13.5/tests/modules/usepkgs.py` (PYTHON) | Magnitude: 12.6 | Delta: **0.162** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Imports & Includes (import: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `coverage-7.13.5/.github/workflows/codeql-analysis.yml` (YAML) | Magnitude: 17.84 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Imports & Includes (import: 4), Immutability (const/readonly/final) (immutability_locks: 4)
- `coverage-7.13.5/.github/workflows/dependency-review.yml` (YAML) | Magnitude: 17.56 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Calls & Signatures With Arguments (args: 3), Short-Circuit Boolean Operators (short_circuit: 2), Structural Keywords (return/def/void/export) (structural_boundaries: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `coverage-7.13.5/tests/modules/process_test/try_execfile.py` (PYTHON) | Magnitude: 63.64 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 15), State Mutation (state_mutation: 13)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `coverage-7.13.5/tests/coveragetest.py` -> **Severity: 11.388** (Embedded: 0.1639 * Error Risk: 69.4662%)
- `coverage-7.13.5/tests/helpers.py` -> **Severity: 10.406** (Embedded: 0.1301 * Error Risk: 80.0%)
- `coverage-7.13.5/tests/mixins.py` -> **Severity: 9.244** (Embedded: 0.1418 * Error Risk: 65.2113%)
- `coverage-7.13.5/tests/testenv.py` -> **Severity: 3.005** (Embedded: 0.0492 * Error Risk: 61.0979%)
- `coverage-7.13.5/tests/goldtest.py` -> **Severity: 1.487** (Embedded: 0.0205 * Error Risk: 72.5763%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `coverage-7.13.5/tests/helpers.py` -> **Severity: 2781.6** (Blast Radius: 92.72 * Doc Risk: 30.0%)
- `coverage-7.13.5/tests/coveragetest.py` -> **Severity: 1565.722** (Blast Radius: 50.451 * Doc Risk: 31.0345%)
- `coverage-7.13.5/tests/mixins.py` -> **Severity: 831.045** (Blast Radius: 54.018 * Doc Risk: 15.3846%)
- `coverage-7.13.5/tests/js/tests.js` -> **Severity: 585.5** (Blast Radius: 5.855 * Doc Risk: 100.0%)
- `coverage-7.13.5/tests/modules/plugins/a_plugin.py` -> **Severity: 316.5** (Blast Radius: 3.165 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 6027 call pairs -- scoped 21.0%, unique 0.0%, ambiguous 12.7%, external 66.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 5820 | 21.5% | 0.0% | 13.2% | 65.3% |
| javascript | 203 | 7.9% | 0.0% | 0.0% | 92.1% |
| shell | 4 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 83 source files by call graph, 0 headers by include count, 159 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `coverage-7.13.5/lab/hack_pyc.py` | 31 | 114 | 59 |
| `coverage-7.13.5/ci/session.py` | 3 | 4 | 2 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| hypothesis | 4 | 5 | 0 |
| cog | 1 | 1 | 0 |
| encoded_ | 1 | 1 | 0 |
| eventlet | 1 | 1 | 0 |
| gevent | 1 | 1 | 0 |
| greenlet | 1 | 1 | 0 |
| lnotab | 1 | 1 | 0 |
| main | 1 | 1 | 0 |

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
