# ARCHITECTURAL_BRIEF: pyparsing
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
- **Scope:** 204 analyzed artifact(s), 63903 LOC.
- **Load-bearing artifact:** `pyparsing-3.3.2/pyparsing/__init__.py` -- 126 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pyparsing-3.3.2/examples/README.md` -- pulls in 106 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pyparsing-3.3.2/pyparsing/core.py` at magnitude 5455.8 (structural weight, not risk).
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
| Total Artifacts | 278 |
| Analyzed Artifacts (Scanned) | 204 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 74 |
| Total LOC | 63903 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 73.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2185 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.5585 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 7.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.5625 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 8 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 153 | 28793 | 75.0% |
| HTML | 30 | 34409 | 14.7% |
| MARKDOWN | 9 | 0 | 4.4% |
| PLAINTEXT | 5 | 0 | 2.5% |
| BATCH | 2 | 102 | 1.0% |
| MAKEFILE | 1 | 10 | 0.5% |
| CSS | 1 | 40 | 0.5% |
| YAML | 1 | 15 | 0.5% |
| SHELL | 1 | 112 | 0.5% |
| C | 1 | 422 | 0.5% |

## 4.1 SOURCE ENCODINGS
All 204 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 30%, Declarative / Non-Code 18%, Parameter Forwarders Files 17%, Large Core Modules (3) 11%, Large Core Modules (2) 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 190 | 93.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 14 | 6.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 74*

**Composition by Extension & Reason:**
- `.png`: 28x Excluded (Explicitly Denied Extension: '.png')
- `.rst`: 11x Excluded (Unsupported Extension: '.rst')
- `.tiny`: 11x Excluded (Unsupported Extension: '.tiny')
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.pystate`: 4x Excluded (Unsupported Extension: '.pystate')
- `.ini`: 3x Excluded (Unsupported Extension: '.ini')
- `.html`: 1x Excluded (Saturation: Line 93 exceeds 500 chars), 1x Packed Payload Guard (Impossible Density: 3.14 hits/line), 1x Packed Payload Guard (Impossible Density: 4.85 hits/line)
- `.jpg`: 2x Excluded (Explicitly Denied Extension: '.jpg')
- `.dfm`: 2x Excluded (Unsupported Extension: '.dfm')
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.puml`: 1x Excluded (Unsupported Extension: '.puml')
- `.g`: 1x Excluded (Unsupported Extension: '.g')
- `.ics`: 1x Excluded (Unsupported Extension: '.ics')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 88.4 | 27.5 | 24.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 91.0 | 49.5 | 58.5 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 69.7 | 0.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.0 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 79.1 | 20.2 | 9.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 8.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 92.3 | 0.7 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 35.8 | 50.0 | 50.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 511 | 69 | 6 | `pyparsing-3.3.2/tests/test_unit.py` |
| cleanup | 429 | 59 | 2 | `pyparsing-3.3.2/tests/test_unit.py` |
| guards | 1127 | 78 | 9 | `pyparsing-3.3.2/pyparsing/core.py` |
| danger | 688 | 81 | 6 | `pyparsing-3.3.2/pyparsing/core.py` |
| concurrency | 86 | 16 | 0 | `pyparsing-3.3.2/pyparsing/core.py` |
| connectivity | 2435 | 138 | 27 | `pyparsing-3.3.2/tests/test_unit.py` |
| io | 3083 | 55 | 18 | `pyparsing-3.3.2/examples/decaf_parser_diagram.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 2 | 1 | 0 | `pyparsing-3.3.2/tests/test_unit.py` |
| time | 123 | 13 | 0 | `pyparsing-3.3.2/examples/delta_time.py` |
| serialization | 8 | 1 | 0 | `pyparsing-3.3.2/tests/test_unit.py` |
| regex | 32 | 8 | 0 | `pyparsing-3.3.2/pyparsing/core.py` |
| events | 0 | 0 | 0 | - |
| tests | 1073 | 16 | 0 | `pyparsing-3.3.2/tests/test_unit.py` |
| docs | 576 | 73 | 4 | `pyparsing-3.3.2/tests/test_unit.py` |
| debt | 1265 | 113 | 8 | `pyparsing-3.3.2/tests/test_unit.py` |
| mutation | 24600 | 180 | 221 | `pyparsing-3.3.2/tests/test_unit.py` |
| dead_code | 480 | 30 | 1 | `pyparsing-3.3.2/tests/test_unit.py` |
| credential | 17 | 8 | 0 | `pyparsing-3.3.2/tests/test_unit.py` |
| threat | 1 | 1 | 0 | `pyparsing-3.3.2/examples/mozillaCalendarParser.py` |
| ml_ai | 39262 | 30 | 297 | `pyparsing-3.3.2/examples/antlr_grammar_diagram.html` |
| ui | 34 | 3 | 0 | `pyparsing-3.3.2/dest/index.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pyparsing-3.3.2/examples/decaf_parser_diagram.html` (Hits: 510)
- `pyparsing-3.3.2/examples/antlr_grammar_diagram.html` (Hits: 478)
- `pyparsing-3.3.2/examples/lua_parser_diagram.html` (Hits: 428)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`pyparsing-3.3.2/pyparsing/__init__.py`) — 126 inbound connections
2. **core.py** (`pyparsing-3.3.2/pyparsing/core.py`) — 121 inbound connections
3. **helpers.py** (`pyparsing-3.3.2/pyparsing/helpers.py`) — 60 inbound connections
4. **results.py** (`pyparsing-3.3.2/pyparsing/results.py`) — 50 inbound connections
5. **exceptions.py** (`pyparsing-3.3.2/pyparsing/exceptions.py`) — 21 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **README.md** (`pyparsing-3.3.2/examples/README.md`) — 106 outbound dependencies
2. **test_unit.py** (`pyparsing-3.3.2/tests/test_unit.py`) — 35 outbound dependencies
3. **core.py** (`pyparsing-3.3.2/pyparsing/core.py`) — 26 outbound dependencies
4. **test_diagram.py** (`pyparsing-3.3.2/tests/test_diagram.py`) — 16 outbound dependencies
5. **__init__.py** (`pyparsing-3.3.2/pyparsing/__init__.py`) — 13 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_to_diagram_element` **(Many-Argument Workhorses)** (@ `pyparsing-3.3.2/pyparsing/diagram/__init__.py`) -> Impact: **224.5** | LOC: 252
- `run_tests` **(Many-Argument Workhorses)** (@ `pyparsing-3.3.2/pyparsing/core.py`) -> Impact: **156.1** | LOC: 241
- `__init__` **(Many-Argument Workhorses)** (@ `pyparsing-3.3.2/pyparsing/core.py`) -> Impact: **142.0** | LOC: 120
- `with_line_numbers` **(Many-Argument Workhorses)** (@ `pyparsing-3.3.2/pyparsing/testing.py`) -> Impact: **91.4** | LOC: 121
- `_parseNoCache` **(Many-Argument Workhorses)** (@ `pyparsing-3.3.2/pyparsing/core.py`) -> Impact: **90.7** | LOC: 100
  * *Intent:* # @profile
- `make_compressed_re` **(Many-Argument Workhorses)** (@ `pyparsing-3.3.2/pyparsing/util.py`) -> Impact: **87.4** | LOC: 93
- `__init__` **(Many-Argument Workhorses)** (@ `pyparsing-3.3.2/pyparsing/core.py`) -> Impact: **85.4** | LOC: 126
- `one_of` **(Many-Argument Workhorses)** (@ `pyparsing-3.3.2/pyparsing/helpers.py`) -> Impact: **77.9** | LOC: 138
- `infix_notation` **(Many-Argument Workhorses)** (@ `pyparsing-3.3.2/pyparsing/helpers.py`) -> Impact: **77.2** | LOC: 203
- `parseImpl` **(Many-Argument Workhorses)** (@ `pyparsing-3.3.2/pyparsing/core.py`) -> Impact: **71.4** | LOC: 86

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pyparsing-3.3.2/examples` | 133 | 9325.62 | 27.8% | 0.0% |
| `pyparsing-3.3.2/pyparsing` | 11 | 8332.06 | 37.58% | 11.01% |
| `pyparsing-3.3.2/tests` | 17 | 6172.66 | 10.95% | 0.0% |
| `pyparsing-3.3.2/dest` | 3 | 1366.97 | 54.74% | 0.0% |
| `pyparsing-3.3.2/examples/regex_inverter` | 3 | 1366.97 | 54.74% | 0.0% |
| `pyparsing-3.3.2/examples/tiny` | 7 | 1132.72 | 31.39% | 0.0% |
| `pyparsing-3.3.2/pyparsing/diagram` | 1 | 673.76 | 55.67% | 10.16% |
| `pyparsing-3.3.2/examples/statemachine` | 6 | 365.8 | 31.86% | 0.0% |
| `pyparsing-3.3.2` | 6 | 191.9 | 7.59% | 0.0% |
| `pyparsing-3.3.2/examples/tiny/tests` | 3 | 190.78 | 9.09% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `pyparsing-3.3.2/pyparsing/util.py` -> **69.7059%** Exposure
- `pyparsing-3.3.2/pyparsing/core.py` -> **43.2144%** Exposure
- `pyparsing-3.3.2/docs/Makefile` -> **37.7541%** Exposure
- `pyparsing-3.3.2/pyparsing/diagram/__init__.py` -> **10.1608%** Exposure
- `pyparsing-3.3.2/pyparsing/helpers.py` -> **8.2347%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `pyparsing-3.3.2/pyparsing/actions.py` -> **100.0%** Exposure
- `pyparsing-3.3.2/pyparsing/core.py` -> **100.0%** Exposure
- `pyparsing-3.3.2/pyparsing/diagram/__init__.py` -> **100.0%** Exposure
- `pyparsing-3.3.2/pyparsing/exceptions.py` -> **100.0%** Exposure
- `pyparsing-3.3.2/pyparsing/helpers.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pyparsing-3.3.2/tests/test_unit.py` -> **314** Orphaned Functions | **15** Duplicates
- `pyparsing-3.3.2/tests/test_pre_pep8_deprecation_warnings.py` -> **45** Orphaned Functions | **0** Duplicates
- `pyparsing-3.3.2/pyparsing/core.py` -> **0** Orphaned Functions | **20** Duplicates
- `pyparsing-3.3.2/tests/test_examples.py` -> **19** Orphaned Functions | **0** Duplicates
- `pyparsing-3.3.2/examples/tiny/tests/test_tiny_ast_nodes.py` -> **15** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `434` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pyparsing-3.3.2/pyparsing/core.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.038)
- **Top Global Matches:** file_cluster_12: 8.038, file_cluster_5: 8.77, file_cluster_4: 9.212
- **Magnitude:** 5455.8 | **LOC:** 6952 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **121** in-repo importer(s); it depends on **26**; blast radius 115.006; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.2%), Connectivity (formerly Api Exposure) (55.5%)
- **Documentation Coverage:** 72.9339% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_tests` **(Many-Argument Workhorses)** (Impact: 156.1)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 142.0)
  * `_parseNoCache` **(Many-Argument Workhorses)** (Impact: 90.7)
    * *Intent:* # @profile
  * `__init__` **(Many-Argument Workhorses)** (Impact: 85.4)
  * `parseImpl` **(Many-Argument Workhorses)** (Impact: 71.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 724 instances
* *State Mutation (weighted view):* 2462
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 701`, Structural Keywords (return/def/void/export) `structural_boundaries: 779`, Calls & Signatures With Arguments `args: 304`, Function Declarations `func_start: 290`, Class / Struct Declarations `class_start: 62`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 99`, State Mutation `state_mutation: 1014`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 20`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 230`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 221`, Documentation Blocks `doc: 131`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 115.006
  * `Betweenness (structural):` 0.024108 | `Closeness (structural):` 0.602363
  * `Imports (Out-Degree: 8):` .actions, .diagram, .exceptions, .results, .testing, .unicode, .util, .warnings...
  * `Imported By (In-Degree: 121):` (Excluded from Brief to save tokens)

### `pyparsing-3.3.2/tests/test_unit.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.678)
- **Top Global Matches:** file_cluster_15: 9.678, file_cluster_12: 10.008, file_cluster_11: 11.02
- **Magnitude:** 5082.78 | **LOC:** 11447 | **CtrlFlow:** 4.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **35**; blast radius 7.154; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (60.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (30.0%), Connectivity (formerly Api Exposure) (13.0%)
- **Documentation Coverage:** 42.0678% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testQuotedStrings` **(Compute Cores)** (Impact: 58.9)
  * `testNumericExpressions` **(Compute Cores)** (Impact: 31.5)
    * *Intent:* # disable parse actions that do type conversion so we don't accidentally trigger # conversion except...
  * `testRepeater` **(I/O & Config Routines)** (Impact: 26.4)
  * `testNestedExpressionRandom` **(Compute Cores)** (Impact: 23.7)
  * `testInfixNotationEvalBoolExprUsingAstClasses` **(Compute Cores)** (Impact: 21.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 368 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 14
* *State Mutation (weighted view):* 2650
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 350`, Structural Keywords (return/def/void/export) `structural_boundaries: 1075`, Calls & Signatures With Arguments `args: 520`, Function Declarations `func_start: 456`, Class / Struct Declarations `class_start: 51`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 45`, Process Exit, Eval & Shell Execution `high_risk_execution: 17`, State Mutation `state_mutation: 1914`, Commented-Out Code `dead_code: 4`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 15`, Unreferenced Definitions `unreferenced_by_name: 314`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 456`, Imports & Includes `import: 55`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 137`, Documentation Blocks `doc: 137`, Test Assertions `test: 778`, Resource Cleanup (close/free/dispose) `cleanup: 280`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.154
  * `Betweenness (structural):` 0.023578 | `Closeness (structural):` 0.229268
  * `Imports (Out-Degree: 18):` ast, collections, contextlib, datetime, examples, examples.fourFn, examples.jsonParser, examples.simpleSQL...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pyparsing-3.3.2/dest/index.html` (HTML | Tier 1)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.688)
- **Top Global Matches:** file_cluster_12: 5.688, file_cluster_7: 6.418, file_cluster_2: 7.346
- **Magnitude:** 1121.59 | **LOC:** 250 | **CtrlFlow:** 8.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.596; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (79.4%), Guard Balance (formerly Safety Score) (66.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 21 instances
* *Async & Concurrency (weighted view):* 30
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 31`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.596
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` core.css, core.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyparsing-3.3.2/examples/regex_inverter/index.html` (HTML | Tier 1)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.688)
- **Top Global Matches:** file_cluster_12: 5.688, file_cluster_7: 6.418, file_cluster_2: 7.346
- **Magnitude:** 1121.59 | **LOC:** 250 | **CtrlFlow:** 8.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 1.614; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (79.4%), Guard Balance (formerly Safety Score) (66.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (7.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 21 instances
* *Async & Concurrency (weighted view):* 30
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 31`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.614
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004878
  * `Imports (Out-Degree: 0):` core.css, core.js
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyparsing-3.3.2/pyparsing/helpers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.637)
- **Top Global Matches:** file_cluster_4: 7.637, file_cluster_6: 9.683, file_cluster_12: 12.94
- **Magnitude:** 777.62 | **LOC:** 1221 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **60** in-repo importer(s); it depends on **8**; blast radius 37.468; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.2%), Complexity Load (formerly Cognitive Load) (62.8%)
- **Documentation Coverage:** 71.1538% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `one_of` **(Many-Argument Workhorses)** (Impact: 77.9)
  * `infix_notation` **(Many-Argument Workhorses)** (Impact: 77.2)
  * `nested_expr` **(Many-Argument Workhorses)** (Impact: 54.5)
  * `indentedBlock` **(Many-Argument Workhorses)** (Impact: 38.9)
    * *Intent:* """ .. deprecated:: 3.0.0 Use the :class:`IndentedBlock` class instead. Note that `IndentedBlock` ha...
  * `_makeTags` **(Many-Argument Workhorses)** (Impact: 14.0)
    * *Intent:* """Internal helper to construct opening and closing tag expressions, given a tag name"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 103 instances
* *State Mutation (weighted view):* 367
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 161`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 37.468
  * `Betweenness (structural):` 0.001078 | `Closeness (structural):` 0.418019
  * `Imports (Out-Degree: 5):` .__diag__, .core, .util, html.entities, operator, re, sys, typing
  * `Imported By (In-Degree: 60):` (Excluded from Brief to save tokens)

### `pyparsing-3.3.2/examples/adventureEngine.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.638)
- **Top Global Matches:** file_cluster_12: 6.638, file_cluster_15: 7.916, file_cluster_16: 8.197
- **Magnitude:** 712.84 | **LOC:** 745 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 1.614; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (88.4%), Guard Balance (formerly Safety Score) (76.9%), Connectivity (formerly Api Exposure) (58.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 49.1228% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createRooms` **(Compute Cores)** (Impact: 28.3)
    * *Intent:* """ create rooms, using multiline string showing map layout string contains symbols for the followin...
  * `_do_command` **(Stateful Encapsulated Methods)** (Impact: 16.5)
  * `_do_command` **(Stateful Encapsulated Methods)** (Impact: 12.8)
  * `_do_command` **(Stateful Encapsulated Methods)** (Impact: 12.8)
  * `_do_command` **(Stateful Encapsulated Methods)** (Impact: 10.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 86 instances
* *State Mutation (weighted view):* 346
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 89`, Structural Keywords (return/def/void/export) `structural_boundaries: 129`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 72`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 174`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 60`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.614
  * `Betweenness (structural):` 8e-06 | `Closeness (structural):` 0.004878
  * `Imports (Out-Degree: 4):` contextlib, pyparsing, random, string
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyparsing-3.3.2/pyparsing/diagram/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.225)
- **Top Global Matches:** file_cluster_12: 8.225, file_cluster_4: 8.438, file_cluster_5: 8.822
- **Magnitude:** 673.76 | **LOC:** 762 | **CtrlFlow:** 24.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 14.347; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.3%), Complexity Load (formerly Cognitive Load) (55.7%)
- **Documentation Coverage:** 55.2632% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_to_diagram_element` **(Many-Argument Workhorses)** (Impact: 224.5)
  * `to_railroad` **(Many-Argument Workhorses)** (Impact: 35.0)
  * `mark_for_extraction` **(Many-Argument Workhorses)** (Impact: 21.0)
  * `_inner` **(Many-Argument Workhorses)** (Impact: 17.6)
  * `extract_into_diagram` **(Compute Cores)** (Impact: 12.0)
    * *Intent:* """ Used when we encounter the same token twice in the same tree. When this happens, we replace all ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 87 instances
* *State Mutation (weighted view):* 270
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 88`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 96`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 19`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.347
  * `Betweenness (structural):` 3.5e-05 | `Closeness (structural):` 0.324349
  * `Imports (Out-Degree: 2):` __future__, dataclasses, inspect, io, itertools, jinja2, pyparsing, railroad...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pyparsing-3.3.2/pyparsing/results.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.113)
- **Top Global Matches:** file_cluster_12: 6.113, file_cluster_5: 8.176, file_cluster_15: 8.998
- **Magnitude:** 644.26 | **LOC:** 929 | **CtrlFlow:** 27.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **50** in-repo importer(s); it depends on **6**; blast radius 56.281; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 67.4419% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 39.1)
    * *Intent:* # Performance tuning: we construct a *lot* of these, so keep this # constructor as small and fast as...
  * `dump` **(Many-Argument Workhorses)** (Impact: 38.1)
    * *Intent:* """ Diagnostic method for listing out the contents of a :class:`ParseResults`. Accepts an optional `...
  * `pop` **(Many-Argument Workhorses)** (Impact: 21.1)
    * *Intent:* """ Removes and returns item at specified index (default= ``last``). Supports both ``list`` and ``di...
  * `get_name` **(Compute Cores)** (Impact: 16.8)
  * `__delitem__` **(Defensive Guards)** (Impact: 15.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 84 instances
* *State Mutation (weighted view):* 267
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 104`, Structural Keywords (return/def/void/export) `structural_boundaries: 127`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 99`
* *Architecture:* Public / Exported Surface `api: 36`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 19`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 56.281
  * `Betweenness (structural):` 0.000294 | `Closeness (structural):` 0.409837
  * `Imports (Out-Degree: 1):` .util, __future__, collections, collections.abc, pprint, typing
  * `Imported By (In-Degree: 50):` (Excluded from Brief to save tokens)

### `pyparsing-3.3.2/pyparsing/util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.694)
- **Top Global Matches:** file_cluster_5: 7.694, file_cluster_12: 8.142, file_cluster_7: 9.227
- **Magnitude:** 479.6 | **LOC:** 515 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **9**; blast radius 96.264; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.0%)
- **Documentation Coverage:** 89.8305% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make_compressed_re` **(Many-Argument Workhorses)** (Impact: 87.4)
  * `_collapse_string_to_ranges` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `replaced_by_pep8` **(Stateful Encapsulated Methods)** (Impact: 14.3)
    * *Intent:* # Unwrap staticmethod/classmethod fn = getattr(fn, "__func__", fn) # (Presence of 'self' arg in sign...
  * `deprecate_argument` **(Many-Argument Workhorses)** (Impact: 9.7)
  * `_set` **(Stateful Encapsulated Methods)** (Impact: 8.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 215
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 93`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 96.264
  * `Betweenness (structural):` 0.000156 | `Closeness (structural):` 0.362732
  * `Imports (Out-Degree: 1):` .warnings, contextlib, functools, inspect, itertools, re, types, typing...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `pyparsing-3.3.2/examples/delta_time.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.405)
- **Top Global Matches:** file_cluster_4: 7.405, file_cluster_16: 7.892, file_cluster_15: 8.924
- **Magnitude:** 412.26 | **LOC:** 596 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 2.97; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (77.4%), Complexity Load (formerly Cognitive Load) (57.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (32.3%)
- **Documentation Coverage:** 45.122% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_all_tests` **(I/O & Config Routines)** (Impact: 26.7)
  * `offset_weekday` **(Compute Cores)** (Impact: 19.6)
  * `_convert_abs_day_reference_to_date` **(Stateful Encapsulated Methods)** (Impact: 17.1)
  * `make_weekday_time_references` **(I/O & Config Routines)** (Impact: 13.4)
  * `_compute_timestamp` **(Stateful Encapsulated Methods)** (Impact: 11.3)
    * *Intent:* # accumulate values from parsed time and day subexpressions - fill in defaults for omitted parts now...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 243
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 121`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.97
  * `Betweenness (structural):` 0.000488 | `Closeness (structural):` 0.009756
  * `Imports (Out-Degree: 5):` calendar, contextlib, datetime, itertools, pyparsing, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pyparsing-3.3.2/pyparsing/testing.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.79)
- **Top Global Matches:** file_cluster_6: 5.79, file_cluster_4: 10.155, file_cluster_8: 15.162
- **Magnitude:** 377.12 | **LOC:** 399 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **6**; blast radius 24.876; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.2%), Connectivity (formerly Api Exposure) (52.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `with_line_numbers` **(Many-Argument Workhorses)** (Impact: 91.4)
  * `assertRunTestResults` **(Many-Argument Workhorses)** (Impact: 52.8)
  * `restore` **(Compute Cores)** (Impact: 11.7)
    * *Intent:* # reset pyparsing global state if ( ParserElement.DEFAULT_WHITE_CHARS != self._save_context["default...
  * `assertRaisesParseException` **(Defensive Guards)** (Impact: 9.5)
  * `assertParseAndCheckList` **(Many-Argument Workhorses)** (Impact: 8.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 48 instances
* *State Mutation (weighted view):* 153
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 57`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 8`, Test Assertions `test: 12`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 24.876
  * `Betweenness (structural):` 0.026703 | `Closeness (structural):` 0.340282
  * `Imports (Out-Degree: 4):` .core, .core_builtin_exprs, contextlib, re, typing, unittest
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `pyparsing-3.3.2/tests/perf_pyparsing.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.159)
- **Top Global Matches:** file_cluster_12: 6.159, file_cluster_5: 8.479, file_cluster_15: 8.883
- **Magnitude:** 350.66 | **LOC:** 361 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 1.596; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (82.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (44.0%), Connectivity (formerly Api Exposure) (11.3%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `gen_expr_sequence` **(Compute Cores)** (Impact: 19.0)
  * `main` **(I/O & Config Routines)** (Impact: 16.2)
    * *Intent:* # ---------- Main suite ----------
  * `gen_csv` **(Type Conversions)** (Impact: 12.8)
    * *Intent:* # ---------- Corpora generators ----------
  * `make_term` **(Type Conversions)** (Impact: 10.8)
    * *Intent:* # base integer t = str(rnd.randint(0, 1000)) # with some probability, turn it into a small subexpres...
  * `bench_matchfirst_vs_or` **(Compute Cores)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 197
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 87`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 27`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.596
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` contextlib, datetime, io, littletable, os, pathlib, pyparsing, random...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyparsing-3.3.2/examples/tiny/tiny_engine.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.769)
- **Top Global Matches:** file_cluster_12: 7.769, file_cluster_5: 7.945, file_cluster_4: 9.914
- **Magnitude:** 346.16 | **LOC:** 417 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 2.352; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (66.5%), Complexity Load (formerly Cognitive Load) (51.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (43.1%)
- **Documentation Coverage:** 37.7358% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eval_expr` **(Many-Argument Workhorses)** (Impact: 32.3)
    * *Intent:* # ----- Expression Evaluation ----- """Evaluate an expression built by pyparsing's infix_notation an...
  * `_apply_op` **(Stateful Encapsulated Methods)** (Impact: 30.9)
    * *Intent:* # Boolean ops if op in {"&&", "||"}: lv = bool(lhs) rv = bool(rhs) return _op_map[op](lv, rv) # Rela...
  * `call_function` **(Many-Argument Workhorses)** (Impact: 13.4)
    * *Intent:* # ----- Functions API (execution helper to share with CallStmtNode) ----- """Call a user-defined fun...
  * `assign_var` **(Defensive Guards)** (Impact: 13.2)
    * *Intent:* """Assign to an existing variable; if undeclared, declare using inferred type."""
  * `declare_var` **(Many-Argument Workhorses)** (Impact: 9.8)
    * *Intent:* # ----- Variables API -----
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 124
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 48`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.352
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.014634
  * `Imports (Out-Degree: 2):` .tiny_ast, __future__, operator, pyparsing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pyparsing-3.3.2/examples/LAparser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.719)
- **Top Global Matches:** file_cluster_16: 7.719, file_cluster_12: 8.381, file_cluster_9: 8.808
- **Magnitude:** 333.18 | **LOC:** 577 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 1.614; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (64.9%), Complexity Load (formerly Cognitive Load) (63.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (11.0%)
- **Documentation Coverage:** 36.9565% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_expfunc` **(Stateful Encapsulated Methods)** (Impact: 25.1)
    * *Intent:* ## The '^' operator is used for exponentiation on scalars and ## as a marker for unary operations on...
  * `_mulfunc` **(Stateful Encapsulated Methods)** (Impact: 25.0)
  * `post_test` **(Defensive Guards)** (Impact: 15.0)
    * *Intent:* # copy exprStack to evaluate and clear before running next test parsed_stack = exprStack[:] exprStac...
  * `test` **(I/O & Config Routines)** (Impact: 14.9)
    * *Intent:* ##----------------------------------------------------------------------------------- """ Tests the ...
  * `_assignfunc` **(Stateful Encapsulated Methods)** (Impact: 14.4)
    * *Intent:* ## The '=' operator is used for assignment if _isscalar(a) and _isscalar(b): return "%s=%s" % (a, b)...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 34 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 139
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 71`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 6`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.614
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.004878
  * `Imports (Out-Degree: 2):` os, pyparsing, re, sys
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyparsing-3.3.2/examples/verilog_parse.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 7.1)
- **Top Global Matches:** file_cluster_2: 7.1, file_cluster_15: 7.569, file_cluster_16: 8.181
- **Magnitude:** 285.28 | **LOC:** 948 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 1.614; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (65.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.8%), Connectivity (formerly Api Exposure) (26.7%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 11.8)
  * `make_verilog_bnf` **(I/O & Config Routines)** (Impact: 5.0)
  * `test` **(Defensive Guards)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 248
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 208`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 4`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.614
  * `Betweenness (structural):` 1.1e-05 | `Closeness (structural):` 0.004878
  * `Imports (Out-Degree: 5):` gc, pathlib, pprint, pyparsing, sys, time
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyparsing-3.3.2/examples/lua_parser_diagram.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.99)
- **Top Global Matches:** file_cluster_13: 7.99, file_cluster_2: 8.129, file_cluster_17: 9.381
- **Magnitude:** 279.08 | **LOC:** 4364 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.614; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (65.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `style` **(I/O & Config Routines)** (Impact: 1.2)
  * `style` **(I/O & Config Routines)** (Impact: 1.2)
  * `style` **(I/O & Config Routines)** (Impact: 1.2)
  * `style` **(I/O & Config Routines)** (Impact: 1.2)
  * `style` **(I/O & Config Routines)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 363`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 91`, Class / Struct Declarations `class_start: 91`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 428`, Public / Exported Surface `api: 90`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.614
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004878
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyparsing-3.3.2/examples/tiny/tiny_ast.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.361)
- **Top Global Matches:** file_cluster_5: 7.361, file_cluster_7: 9.801, file_cluster_12: 10.889
- **Magnitude:** 270.98 | **LOC:** 474 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 3.351; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Connectivity (formerly Api Exposure) (79.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (34.9%)
- **Documentation Coverage:** 41.2281% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_parsed` **(Compute Cores)** (Impact: 11.2)
  * `from_parsed` **(Type Conversions)** (Impact: 10.9)
  * `execute` **(Type Conversions)** (Impact: 9.2)
    * *Intent:* # Repeat-Until is a do-while: execute body, then check condition; stop when condition is true while ...
  * `from_parsed` **(Generic / Templated Code)** (Impact: 9.1)
  * `execute` **(Type Conversions)** (Impact: 7.3)
    * *Intent:* # Evaluate branches in order for cond, nodes in self.branches: if bool(engine.eval_expr(cond)): for ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *Api Near Db Sink:* 2 instances
* *State Mutation (weighted view):* 100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 38`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 39`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 18`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.351
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.019512
  * `Imports (Out-Degree: 1):` __future__, abc, dataclasses, pyparsing, typing
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `pyparsing-3.3.2/examples/decaf_parser_diagram.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.22)
- **Top Global Matches:** file_cluster_13: 8.22, file_cluster_2: 8.327, file_cluster_17: 9.618
- **Magnitude:** 268.68 | **LOC:** 4264 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 1.614; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (65.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `style` **(I/O & Config Routines)** (Impact: 1.2)
  * `style` **(I/O & Config Routines)** (Impact: 1.2)
  * `style` **(I/O & Config Routines)** (Impact: 1.2)
  * `style` **(I/O & Config Routines)** (Impact: 1.2)
  * `style` **(I/O & Config Routines)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 343`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 86`, Class / Struct Declarations `class_start: 86`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 510`, Public / Exported Surface `api: 85`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.614
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004878
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyparsing-3.3.2/examples/statemachine/statemachine.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.808)
- **Top Global Matches:** file_cluster_12: 5.808, file_cluster_15: 8.429, file_cluster_7: 8.941
- **Magnitude:** 250.4 | **LOC:** 373 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **8**; blast radius 8.379; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (76.9%), Complexity Load (formerly Cognitive Load) (56.8%), Connectivity (formerly Api Exposure) (56.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 82.6087% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expand_named_state_definition` **(Many-Argument Workhorses)** (Impact: 34.8)
    * *Intent:* """ Parse action to convert statemachine with named transitions to corresponding Python classes and ...
  * `expand_state_definition` **(Many-Argument Workhorses)** (Impact: 13.1)
    * *Intent:* """ Parse action to convert statemachine to corresponding Python classes and methods """
  * `find_module` **(Compute Cores)** (Impact: 6.3)
  * `load_module` **(Defensive Guards)** (Impact: 6.0)
  * `checkpath_iter` **(Defensive Guards)** (Impact: 5.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *State Mutation (weighted view):* 147
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 61`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 13`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.379
  * `Betweenness (structural):` 0.002391 | `Closeness (structural):` 0.02439
  * `Imports (Out-Degree: 3):` importlib, importlib.machinery, keyword, os, pyparsing, sys, types, urllib.parse
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `pyparsing-3.3.2/examples/tiny/tiny_repl.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.524)
- **Top Global Matches:** file_cluster_6: 9.524, file_cluster_8: 14.21, file_cluster_4: 15.008
- **Magnitude:** 247.86 | **LOC:** 332 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 1.596; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (71.6%), Complexity Load (formerly Cognitive Load) (61.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (3.4%)
- **Documentation Coverage:** 47.3684% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_meta_command` **(Many-Argument Workhorses)** (Impact: 44.5)
    * *Intent:* # normalize to lowercase, and collapse whitespace lower = " ".join(cmd.lower().split()) line = cmd.s...
  * `repl` **(I/O & Config Routines)** (Impact: 23.6)
  * `_load_functions_from_file` **(Many-Argument Workhorses)** (Impact: 18.6)
  * `_print_functions` **(Stateful Encapsulated Methods)** (Impact: 5.5)
  * `_build_nodes_from_stmt_seq` **(Stateful Encapsulated Methods)** (Impact: 4.8)
    * *Intent:* """Convert a parsed `stmt_seq` group into prebuilt `TinyNode` instances."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 129
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 51`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 6`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.596
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` .tiny_ast, .tiny_engine, .tiny_parser, .tiny_run, __future__, pathlib, pyparsing, sys...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyparsing-3.3.2/examples/mongodb_query_expression.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.55)
- **Top Global Matches:** file_cluster_12: 6.55, file_cluster_15: 7.487, file_cluster_9: 8.698
- **Magnitude:** 247.44 | **LOC:** 671 | **CtrlFlow:** 12.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 1.614; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (64.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (48.6%), Connectivity (formerly Api Exposure) (48.1%)
- **Documentation Coverage:** 20.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `binary_array_comparison_op` **(Defensive Guards)** (Impact: 26.8)
    * *Intent:* """ Parse action to handle array membership tests, such as 'in', 'not in', etc. """
  * `binary_multi_op` **(Compute Cores)** (Impact: 18.1)
    * *Intent:* """ Parse action to handle binary Boolean operators 'and' and 'or', combining 2 or more condition ex...
  * `regex_comparison_op` **(Many-Argument Workhorses)** (Impact: 14.6)
    * *Intent:* """ Parse action to handle regex and wildcard ("LIKE" syntax) matching. """
  * `binary_comparison_op` **(Many-Argument Workhorses)** (Impact: 12.9)
    * *Intent:* """ Parse action called for '<', '>', '<=', and '>=' comparisons. Includes logic to handle chained i...
  * `main` **(I/O & Config Routines)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 126
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 66`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.614
  * `Betweenness (structural):` 2.4e-05 | `Closeness (structural):` 0.004878
  * `Imports (Out-Degree: 6):` contextlib, datetime, pprint, pyparsing, re, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyparsing-3.3.2/examples/antlr_grammar_diagram.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.455)
- **Top Global Matches:** file_cluster_13: 8.455, file_cluster_2: 8.61, file_cluster_17: 9.895
- **Magnitude:** 247.18 | **LOC:** 4161 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (10.4%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `style` **(I/O & Config Routines)** (Impact: 1.2)
  * `style` **(I/O & Config Routines)** (Impact: 1.2)
  * `style` **(I/O & Config Routines)** (Impact: 1.2)
  * `style` **(I/O & Config Routines)** (Impact: 1.2)
  * `style` **(I/O & Config Routines)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 307`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 77`
* *Risk/State:* TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 478`, Public / Exported Surface `api: 76`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.596
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyparsing-3.3.2/dest/inv_regex.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.471)
- **Top Global Matches:** file_cluster_15: 5.471, file_cluster_11: 6.408, file_cluster_12: 7.163
- **Magnitude:** 244.18 | **LOC:** 349 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 1.596; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.0%)
- **Documentation Coverage:** 51.1321% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_repetition` **(Type Conversions)** (Impact: 12.3)
  * `handle_macro` **(Type Conversions)** (Impact: 12.3)
  * `make_generator` **(Compute Cores)** (Impact: 9.2)
  * `handle_literal` **(Compute Cores)** (Impact: 9.0)
  * `recurse_list` **(Compute Cores)** (Impact: 7.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 95
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 43`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.596
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` pyparsing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyparsing-3.3.2/examples/inv_regex.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.471)
- **Top Global Matches:** file_cluster_15: 5.471, file_cluster_11: 6.408, file_cluster_12: 7.163
- **Magnitude:** 244.18 | **LOC:** 349 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 1.614; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (84.8%), Guard Balance (formerly Safety Score) (68.0%), Connectivity (formerly Api Exposure) (65.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 48.2456% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_repetition` **(Type Conversions)** (Impact: 12.3)
  * `handle_macro` **(Type Conversions)** (Impact: 12.3)
  * `make_generator` **(Compute Cores)** (Impact: 9.2)
  * `handle_literal` **(Compute Cores)** (Impact: 9.0)
  * `recurse_list` **(Compute Cores)** (Impact: 7.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 95
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 43`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.614
  * `Betweenness (structural):` 1.1e-05 | `Closeness (structural):` 0.004878
  * `Imports (Out-Degree: 5):` pyparsing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyparsing-3.3.2/examples/regex_inverter/inv_regex.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.471)
- **Top Global Matches:** file_cluster_15: 5.471, file_cluster_11: 6.408, file_cluster_12: 7.163
- **Magnitude:** 244.18 | **LOC:** 349 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 1.596; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (84.8%), Guard Balance (formerly Safety Score) (68.0%), Connectivity (formerly Api Exposure) (65.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 51.1321% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_repetition` **(Type Conversions)** (Impact: 12.3)
  * `handle_macro` **(Type Conversions)** (Impact: 12.3)
  * `make_generator` **(Compute Cores)** (Impact: 9.2)
  * `handle_literal` **(Compute Cores)** (Impact: 9.0)
  * `recurse_list` **(Compute Cores)** (Impact: 7.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 95
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 43`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.596
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` pyparsing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `pyparsing-3.3.2/tests/test_pre_pep8_deprecation_warnings.py` (PYTHON) | Magnitude: 215.32 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 235), Structural Keywords (return/def/void/export) (structural_boundaries: 175), Variable Declarations (core_var_decl: 141), snake_case Names (design_snake_case: 140)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `pyparsing-3.3.2/examples/simpleWiki.py` (PYTHON) | Magnitude: 16.8 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 8), Variable Declarations (core_var_decl: 8), State Mutation (state_mutation: 7)
- `pyparsing-3.3.2/examples/getNTPserversNew.py` (PYTHON) | Magnitude: 30.68 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Variable Declarations (core_var_decl: 12), State Mutation (state_mutation: 11), snake_case Names (design_snake_case: 7)
- `pyparsing-3.3.2/pyparsing/tools/cvt_pyparsing_pep8_names.py` (PYTHON) | Magnitude: 0.06 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 78), Variable Declarations (core_var_decl: 27), snake_case Names (design_snake_case: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 19)
- `pyparsing-3.3.2/examples/position.py` (PYTHON) | Magnitude: 26.08 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Branches & Conditionals (branch: 8), State Mutation (state_mutation: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7)
- `pyparsing-3.3.2/examples/oc.py` (PYTHON) | Magnitude: 35.4 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), State Mutation (state_mutation: 25), Variable Declarations (core_var_decl: 24), snake_case Names (design_snake_case: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `pyparsing-3.3.2/examples/rosettacode_diagram.html` (HTML) | Magnitude: 136.38 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Math & Scientific Calls (scientific: 1691), Tab Indentation (indent_tabs: 1232), Variable Declarations (core_var_decl: 515), snake_case Names (design_snake_case: 515)
- `pyparsing-3.3.2/examples/complex_chemical_formulas_diagram.html` (HTML) | Magnitude: 34.34 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Math & Scientific Calls (scientific: 421), Tab Indentation (indent_tabs: 308), Variable Declarations (core_var_decl: 132), snake_case Names (design_snake_case: 132)
- `pyparsing-3.3.2/examples/bf_diagram.html` (HTML) | Magnitude: 6.7 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Math & Scientific Calls (scientific: 169), Tab Indentation (indent_tabs: 56), Variable Declarations (core_var_decl: 37), snake_case Names (design_snake_case: 37)
- `pyparsing-3.3.2/examples/range_check.html` (HTML) | Magnitude: 12.58 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Math & Scientific Calls (scientific: 130), Tab Indentation (indent_tabs: 112), Variable Declarations (core_var_decl: 45), snake_case Names (design_snake_case: 45)
- `pyparsing-3.3.2/examples/spy_grammar.html` (HTML) | Magnitude: 194.86 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Math & Scientific Calls (scientific: 2353), Tab Indentation (indent_tabs: 1764), Variable Declarations (core_var_decl: 722), snake_case Names (design_snake_case: 722)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `pyparsing-3.3.2/examples/chemical_formulas.py` (PYTHON) | Magnitude: 52.16 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Variable Declarations (core_var_decl: 26), snake_case Names (design_snake_case: 26), State Mutation (state_mutation: 17)
- `pyparsing-3.3.2/examples/select_parser.py` (PYTHON) | Magnitude: 76.12 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 100), State Mutation (state_mutation: 48), Variable Declarations (core_var_decl: 43), snake_case Names (design_snake_case: 32)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `pyparsing-3.3.2/examples/ebnftest_diagram.html` (HTML) | Magnitude: 47.04 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Math & Scientific Calls (scientific: 683), Tab Indentation (indent_tabs: 420), Variable Declarations (core_var_decl: 195), snake_case Names (design_snake_case: 195)
- `pyparsing-3.3.2/examples/greet.html` (HTML) | Magnitude: 6.38 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Math & Scientific Calls (scientific: 59), Tab Indentation (indent_tabs: 56), Variable Declarations (core_var_decl: 21), snake_case Names (design_snake_case: 21)
- `pyparsing-3.3.2/examples/chemical_formulas.html` (HTML) | Magnitude: 9.46 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Math & Scientific Calls (scientific: 86), Tab Indentation (indent_tabs: 84), Variable Declarations (core_var_decl: 32), snake_case Names (design_snake_case: 32)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pyparsing-3.3.2/pyparsing/__init__.py` -> **Severity: 2.716** (Bridge: 0.0277 * Flux: 97.9592%)
- `pyparsing-3.3.2/pyparsing/testing.py` -> **Severity: 2.67** (Bridge: 0.0267 * Flux: 100.0%)
- `pyparsing-3.3.2/pyparsing/core.py` -> **Severity: 2.411** (Bridge: 0.0241 * Flux: 100.0%)
- `pyparsing-3.3.2/pyparsing/helpers.py` -> **Severity: 0.108** (Bridge: 0.0011 * Flux: 100.0%)
- `pyparsing-3.3.2/pyparsing/tools/cvt_pyparsing_pep8_names.py` -> **Severity: 0.048** (Bridge: 0.0005 * Flux: 99.9994%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pyparsing-3.3.2/pyparsing/core.py` -> **Severity: 47.093** (Embedded: 0.6024 * Error Risk: 78.1804%)
- `pyparsing-3.3.2/pyparsing/__init__.py` -> **Severity: 37.972** (Embedded: 0.6177 * Error Risk: 61.4718%)
- `pyparsing-3.3.2/pyparsing/helpers.py` -> **Severity: 32.279** (Embedded: 0.418 * Error Risk: 77.2179%)
- `pyparsing-3.3.2/pyparsing/results.py` -> **Severity: 30.007** (Embedded: 0.4098 * Error Risk: 73.216%)
- `pyparsing-3.3.2/pyparsing/util.py` -> **Severity: 29.77** (Embedded: 0.3627 * Error Risk: 82.0722%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pyparsing-3.3.2/pyparsing/util.py` -> **Severity: 8647.443** (Blast Radius: 96.264 * Doc Risk: 89.8305%)
- `pyparsing-3.3.2/pyparsing/core.py` -> **Severity: 8387.836** (Blast Radius: 115.006 * Doc Risk: 72.9339%)
- `pyparsing-3.3.2/pyparsing/__init__.py` -> **Severity: 6910.717** (Blast Radius: 96.75 * Doc Risk: 71.4286%)
- `pyparsing-3.3.2/pyparsing/results.py` -> **Severity: 3795.698** (Blast Radius: 56.281 * Doc Risk: 67.4419%)
- `pyparsing-3.3.2/pyparsing/helpers.py` -> **Severity: 2665.991** (Blast Radius: 37.468 * Doc Risk: 71.1538%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1178 literal sites + 6 sites through wrappers = 1184

- `test_parse` (function, debug_prints, primitive): 5 call sites in 1 files -- `pyparsing-3.3.2/tests/test_unit.py`
- `test` (function, debug_prints, primitive): 1 call sites in 1 files -- `pyparsing-3.3.2/examples/verilog_parse.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 7711 call pairs -- scoped 49.6%, unique 0.0%, ambiguous 6.5%, external 43.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 7670 | 49.9% | 0.0% | 6.6% | 43.6% |
| html | 30 | 0.0% | 0.0% | 0.0% | 100.0% |
| shell | 11 | 9.1% | 0.0% | 0.0% | 90.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 133 source files by call graph, 1 headers by include count, 70 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pyparsing-3.3.2/pyparsing/core.py` | 127 (+3 possible) | 541 | 645 |
| `pyparsing-3.3.2/pyparsing/results.py` | 69 (+1 possible) | 216 | 350 |
| `pyparsing-3.3.2/pyparsing/helpers.py` | 58 | 83 | 28 |
| `pyparsing-3.3.2/pyparsing/actions.py` | 15 | 12 | 34 |
| `pyparsing-3.3.2/pyparsing/exceptions.py` | 12 | 20 | 74 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 7 | 7 | 0 |
| railroad | 2 | 2 | 0 |
| coverage | 1 | 2 | 0 |
| documentsignoffstate | 1 | 1 | 0 |
| jinja2 | 1 | 1 | 0 |
| librarybookstate | 1 | 1 | 0 |
| littletable | 1 | 1 | 0 |
| matplotlib | 1 | 1 | 0 |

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
