# ARCHITECTURAL_BRIEF: tomlkit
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
- **Scope:** 186 analyzed artifact(s), 9284 LOC.
- **Load-bearing artifact:** `tomlkit-0.14.0/tomlkit/container.py` -- 12 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `tomlkit-0.14.0/tomlkit/items.py` -- pulls in 17 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `tomlkit-0.14.0/tomlkit/items.py` at magnitude 1972.6 (structural weight, not risk).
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
| Total Artifacts | 797 |
| Analyzed Artifacts (Scanned) | 186 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 611 |
| Total LOC | 9284 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 23.3% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2664 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.1821 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 2.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.7525 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JSON | 106 | 2437 | 57.0% |
| YAML | 39 | 157 | 21.0% |
| PYTHON | 28 | 5798 | 15.1% |
| GO | 5 | 855 | 2.7% |
| MARKDOWN | 4 | 0 | 2.2% |
| MAKEFILE | 1 | 9 | 0.5% |
| BATCH | 1 | 26 | 0.5% |
| M4 | 1 | 2 | 0.5% |
| PLAINTEXT | 1 | 0 | 0.5% |

## 4.1 SOURCE ENCODINGS
All 186 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 82%, Large Core Modules (2) 5%, Large Core Modules (3) 4%, Declarative / Non-Code 3%, Large Core Modules 2%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 181 | 97.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 5 | 2.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 611*

**Composition by Extension & Reason:**
- `.toml`: 500x Excluded (Unsupported Extension: '.toml')
- `.yaml`: 81x Excluded: Neighborhood Micro-Mass Limit Exceeded, 2x Excluded (Static Asset Blob without Intent: 1004 LOC), 2x Excluded (Saturation: Line 1 exceeds 500 chars)
- `no_extension`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Unsupported Format (.undeterminable)
- `.rst`: 3x Excluded (Unsupported Extension: '.rst')
- `.multi`: 3x Excluded (Unsupported Extension: '.multi')
- `.txt`: 1x Excluded (Machine-Generated Source Code Signature: 64 LOC)
- `.mod`: 1x Excluded (Unsupported Extension: '.mod')
- `.sum`: 1x Excluded (Unsupported Extension: '.sum')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 77.1 | 4.2 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 86.8 | 9.3 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 39.7 | 0.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 1.9 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 78.7 | 3.6 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 6.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 5.9 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 12.0 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 97 | 13 | 0 | `tomlkit-0.14.0/tomlkit/items.py` |
| cleanup | 104 | 17 | 0 | `tomlkit-0.14.0/tests/test_items.py` |
| guards | 923 | 27 | 4 | `tomlkit-0.14.0/tests/test_items.py` |
| danger | 208 | 18 | 0 | `tomlkit-0.14.0/tomlkit/items.py` |
| concurrency | 9 | 2 | 0 | `tomlkit-0.14.0/tomlkit/items.py` |
| connectivity | 524 | 27 | 4 | `tomlkit-0.14.0/tomlkit/items.py` |
| io | 74 | 8 | 0 | `tomlkit-0.14.0/tests/test_toml_file.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 1 | 1 | 0 | `tomlkit-0.14.0/tests/toml-test/runner.go` |
| time | 72 | 8 | 0 | `tomlkit-0.14.0/tests/test_items.py` |
| serialization | 39 | 6 | 0 | `tomlkit-0.14.0/tests/test_items.py` |
| regex | 19 | 5 | 0 | `tomlkit-0.14.0/tomlkit/items.py` |
| events | 0 | 0 | 0 | - |
| tests | 239 | 11 | 0 | `tomlkit-0.14.0/tests/test_items.py` |
| docs | 200 | 20 | 1 | `tomlkit-0.14.0/tomlkit/items.py` |
| debt | 40 | 10 | 0 | `tomlkit-0.14.0/tests/toml-test/cmd/toml-test/main.go` |
| mutation | 2798 | 33 | 16 | `tomlkit-0.14.0/tomlkit/items.py` |
| dead_code | 193 | 14 | 0 | `tomlkit-0.14.0/tests/test_items.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 2 | 1 | 0 | `tomlkit-0.14.0/tests/toml-test/toml.go` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tomlkit-0.14.0/tests/test_toml_file.py` (Hits: 41)
- `tomlkit-0.14.0/tests/conftest.py` (Hits: 10)
- `tomlkit-0.14.0/tests/test_toml_spec_tests.py` (Hits: 10)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **container.py** (`tomlkit-0.14.0/tomlkit/container.py`) — 12 inbound connections
2. **exceptions.py** (`tomlkit-0.14.0/tomlkit/exceptions.py`) — 11 inbound connections
3. **_utils.py** (`tomlkit-0.14.0/tomlkit/_utils.py`) — 9 inbound connections
4. **api.py** (`tomlkit-0.14.0/tomlkit/api.py`) — 9 inbound connections
5. **__init__.py** (`tomlkit-0.14.0/tomlkit/__init__.py`) — 8 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **items.py** (`tomlkit-0.14.0/tomlkit/items.py`) — 17 outbound dependencies
2. **test_toml_document.py** (`tomlkit-0.14.0/tests/test_toml_document.py`) — 12 outbound dependencies
3. **parser.py** (`tomlkit-0.14.0/tomlkit/parser.py`) — 12 outbound dependencies
4. **test_items.py** (`tomlkit-0.14.0/tests/test_items.py`) — 11 outbound dependencies
5. **api.py** (`tomlkit-0.14.0/tomlkit/api.py`) — 11 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `append` **(Many-Argument Workhorses)** (@ `tomlkit-0.14.0/tomlkit/container.py`) -> Impact: **150.6** | LOC: 150
- `_parse_table` **(Many-Argument Workhorses)** (@ `tomlkit-0.14.0/tomlkit/parser.py`) -> Impact: **85.7** | LOC: 154
- `_render_table` **(Many-Argument Workhorses)** (@ `tomlkit-0.14.0/tomlkit/container.py`) -> Impact: **75.3** | LOC: 75
- `item` **(Many-Argument Workhorses)** (@ `tomlkit-0.14.0/tomlkit/items.py`) -> Impact: **71.9** | LOC: 118
  * *Intent:* """Create a TOML item from a Python object. :Example: >>> item(42) 42 >>> item([1, 2, 3]) [1, 2, 3] >>> item({'a': 1, 'b': 2})
- `add_line` **(Many-Argument Workhorses)** (@ `tomlkit-0.14.0/tomlkit/items.py`) -> Impact: **67.2** | LOC: 75
- `_parse_string` **(Many-Argument Workhorses)** (@ `tomlkit-0.14.0/tomlkit/parser.py`) -> Impact: **64.5** | LOC: 113
  * *Intent:* # only keep parsing for string if the current character matches the delim if self._current != delim.unit: raise self.parse_error( InternalParserError,...
- `__delitem__` **(Many-Argument Workhorses)** (@ `tomlkit-0.14.0/tomlkit/items.py`) -> Impact: **64.2** | LOC: 72
- `_replace_at` **(Many-Argument Workhorses)** (@ `tomlkit-0.14.0/tomlkit/container.py`) -> Impact: **61.5** | LOC: 67
- `insert` **(Many-Argument Workhorses)** (@ `tomlkit-0.14.0/tomlkit/items.py`) -> Impact: **46.5** | LOC: 49
- `_parse_value` **(Defensive Guards)** (@ `tomlkit-0.14.0/tomlkit/parser.py`) -> Impact: **41.5** | LOC: 123
  * *Intent:* """ Attempts to parse a value at the current position. """

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `tomlkit-0.14.0/tomlkit` | 13 | 5032.92 | 37.02% | 8.24% |
| `tomlkit-0.14.0/tests` | 13 | 1494.82 | 14.03% | 0.0% |
| `tomlkit-0.14.0/tests/toml-spec-tests/values` | 45 | 522.18 | 0.0% | 0.0% |
| `tomlkit-0.14.0/tests/toml-test` | 6 | 488.18 | 8.47% | 0.0% |
| `tomlkit-0.14.0/tests/toml-test/tests/valid/array` | 17 | 258.78 | 0.0% | 0.0% |
| `tomlkit-0.14.0/tests/toml-test/tests/valid/table` | 15 | 212.88 | 0.0% | 0.0% |
| `tomlkit-0.14.0/tests/toml-test/tests/valid/string` | 13 | 189.84 | 0.0% | 0.0% |
| `tomlkit-0.14.0/tests/toml-test/tests/valid/key` | 12 | 175.56 | 0.0% | 0.0% |
| `tomlkit-0.14.0/tests/toml-test/tests/valid` | 9 | 136.32 | 0.0% | 0.0% |
| `tomlkit-0.14.0/tests/toml-test/cmd/toml-test` | 2 | 131.54 | 26.03% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `tomlkit-0.14.0/tomlkit/container.py` -> **39.6623%** Exposure
- `tomlkit-0.14.0/docs/Makefile` -> **37.7541%** Exposure
- `tomlkit-0.14.0/tomlkit/exceptions.py` -> **26.8941%** Exposure
- `tomlkit-0.14.0/tomlkit/items.py` -> **21.3935%** Exposure
- `tomlkit-0.14.0/tomlkit/api.py` -> **11.1073%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `tomlkit-0.14.0/tomlkit/_utils.py` -> **100.0%** Exposure
- `tomlkit-0.14.0/tomlkit/container.py` -> **100.0%** Exposure
- `tomlkit-0.14.0/tomlkit/exceptions.py` -> **100.0%** Exposure
- `tomlkit-0.14.0/tomlkit/items.py` -> **100.0%** Exposure
- `tomlkit-0.14.0/tomlkit/parser.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tomlkit-0.14.0/tests/test_items.py` -> **67** Orphaned Functions | **2** Duplicates
- `tomlkit-0.14.0/tests/test_toml_document.py` -> **51** Orphaned Functions | **0** Duplicates
- `tomlkit-0.14.0/tests/test_api.py` -> **38** Orphaned Functions | **0** Duplicates
- `tomlkit-0.14.0/tests/test_toml_file.py` -> **8** Orphaned Functions | **0** Duplicates
- `tomlkit-0.14.0/tomlkit/items.py` -> **0** Orphaned Functions | **7** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `173` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `tomlkit-0.14.0/tomlkit/items.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.493)
- **Top Global Matches:** file_cluster_12: 7.493, file_cluster_5: 8.179, file_cluster_7: 9.934
- **Magnitude:** 1972.6 | **LOC:** 2027 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **17**; blast radius 21.606; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (74.4%), Connectivity (formerly Api Exposure) (68.9%), Complexity Load (formerly Cognitive Load) (61.8%)
- **Documentation Coverage:** 84.8238% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `item` **(Many-Argument Workhorses)** (Impact: 71.9)
    * *Intent:* """Create a TOML item from a Python object. :Example: >>> item(42) 42 >>> item([1, 2, 3]) [1, 2, 3] ...
  * `add_line` **(Many-Argument Workhorses)** (Impact: 67.2)
  * `__delitem__` **(Many-Argument Workhorses)** (Impact: 64.2)
  * `insert` **(Many-Argument Workhorses)** (Impact: 46.5)
  * `insert` **(Many-Argument Workhorses)** (Impact: 33.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 235 instances
* *State Mutation (weighted view):* 812
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 224`, Structural Keywords (return/def/void/export) `structural_boundaries: 530`, Calls & Signatures With Arguments `args: 230`, Function Declarations `func_start: 227`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 49`, State Mutation `state_mutation: 342`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* Public / Exported Surface `api: 151`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 80`, Documentation Blocks `doc: 50`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.606
  * `Betweenness (structural):` 0.000396 | `Closeness (structural):` 0.056633
  * `Imports (Out-Degree: 5):` __future__, abc, collections.abc, copy, dataclasses, datetime, enum, inspect...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `tomlkit-0.14.0/tomlkit/container.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.299)
- **Top Global Matches:** file_cluster_4: 8.299, file_cluster_12: 10.409, file_cluster_5: 11.134
- **Magnitude:** 1293.92 | **LOC:** 954 | **CtrlFlow:** 37.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **10**; blast radius 31.292; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.9%), Complexity Load (formerly Cognitive Load) (77.1%)
- **Documentation Coverage:** 74.359% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `append` **(Many-Argument Workhorses)** (Impact: 150.6)
  * `_render_table` **(Many-Argument Workhorses)** (Impact: 75.3)
  * `_replace_at` **(Many-Argument Workhorses)** (Impact: 61.5)
  * `_insert_at` **(Many-Argument Workhorses)** (Impact: 38.0)
  * `_insert_after` **(Many-Argument Workhorses)** (Impact: 31.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 184 instances
* *State Mutation (weighted view):* 571
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 207`, Structural Keywords (return/def/void/export) `structural_boundaries: 167`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 203`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 76`, Documentation Blocks `doc: 14`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 31.292
  * `Betweenness (structural):` 0.000715 | `Closeness (structural):` 0.066483
  * `Imports (Out-Degree: 5):` .items, __future__, collections.abc, copy, tomlkit._compat, tomlkit._types, tomlkit._utils, tomlkit.exceptions...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `tomlkit-0.14.0/tomlkit/parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.967)
- **Top Global Matches:** file_cluster_6: 6.967, file_cluster_4: 7.955, file_cluster_16: 15.229
- **Magnitude:** 1024.84 | **LOC:** 1141 | **CtrlFlow:** 29.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 8.512; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.9%), Complexity Load (formerly Cognitive Load) (66.6%)
- **Documentation Coverage:** 43.4783% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parse_table` **(Many-Argument Workhorses)** (Impact: 85.7)
  * `_parse_string` **(Many-Argument Workhorses)** (Impact: 64.5)
    * *Intent:* # only keep parsing for string if the current character matches the delim if self._current != delim....
  * `_parse_value` **(Defensive Guards)** (Impact: 41.5)
    * *Intent:* """ Attempts to parse a value at the current position. """
  * `_parse_comment_trail` **(Many-Argument Workhorses)** (Impact: 39.4)
    * *Intent:* """ Returns (comment_ws, comment, trail) If there is no comment, comment_ws and comment will simply ...
  * `_parse_number` **(Many-Argument Workhorses)** (Impact: 34.3)
    * *Intent:* # Leading zeros are not allowed sign = "" if raw.startswith(("+", "-")): sign = raw[0] raw = raw[1:]...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 165 instances
* *State Mutation (weighted view):* 504
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 174`, Structural Keywords (return/def/void/export) `structural_boundaries: 249`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 174`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Documentation Blocks `doc: 22`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.512
  * `Betweenness (structural):` 0.000856 | `Closeness (structural):` 0.035767
  * `Imports (Out-Degree: 8):` __future__, datetime, re, string, tomlkit._compat, tomlkit._utils, tomlkit.container, tomlkit.exceptions...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tomlkit-0.14.0/tests/test_items.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.678)
- **Top Global Matches:** file_cluster_11: 7.678, file_cluster_15: 7.841, file_cluster_12: 8.317
- **Magnitude:** 541.72 | **LOC:** 1202 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 3.956; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (34.9%), Guard Balance (formerly Safety Score) (34.5%), Connectivity (formerly Api Exposure) (12.5%)
- **Documentation Coverage:** 95.0311% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `encode_custom_dict` **(Defensive Guards)** (Impact: 6.5)
  * `test_custom_encoders_for_complex_objects` **(Annotated & Test Methods)** (Impact: 4.6)
    * *Intent:* """Test custom encoders that need to encode nested structures."""
  * `encode_decimal_with_context` **(Defensive Guards)** (Impact: 4.3)
  * `test_items_are_pickable` **(Defensive Guards)** (Impact: 3.8)
  * `encode_decimal_with_kwargs` **(Defensive Guards)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 11 instances
* *Amplified Cascading Flux:* 20 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 276
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 385`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 236`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 67`
* *Architecture:* Public / Exported Surface `api: 83`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 225`, Documentation Blocks `doc: 9`, Test Assertions `test: 75`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.956
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` copy, datetime, decimal, math, pickle, pytest, tests.util, tomlkit...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tomlkit-0.14.0/tests/test_toml_document.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.668)
- **Top Global Matches:** file_cluster_11: 7.668, file_cluster_15: 7.981, file_cluster_2: 8.564
- **Magnitude:** 439.62 | **LOC:** 1317 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 3.956; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (40.9%), Guard Balance (formerly Safety Score) (39.6%), Connectivity (formerly Api Exposure) (11.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_document_is_a_dict` **(Defensive Guards)** (Impact: 6.9)
  * `test_build_table_with_dotted_key` **(I/O & Config Routines)** (Impact: 5.3)
  * `test_replace_with_comment` **(Defensive Guards)** (Impact: 4.4)
  * `test_values_can_still_be_set_for_out_of_order_tables` **(I/O & Config Routines)** (Impact: 3.9)
  * `test_no_spurious_whitespaces` **(I/O & Config Routines)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 17 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 260
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 241`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 51`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 226`, Unreferenced Definitions `unreferenced_by_name: 51`
* *Architecture:* Public / Exported Surface `api: 51`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 165`, Test Assertions `test: 56`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.956
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` copy, datetime, json, pickle, pytest, tests.util, textwrap, tomlkit...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tomlkit-0.14.0/tests/toml-test/runner.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.922)
- **Top Global Matches:** file_cluster_15: 5.922, file_cluster_11: 7.4, file_cluster_12: 7.431
- **Magnitude:** 239.08 | **LOC:** 392 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 44.22; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (13.1%), Connectivity (formerly Api Exposure) (9.7%)
- **Documentation Coverage:** 28.7879% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runValid` **(Defensive Guards)** (Impact: 25.1)
  * `findTOML` **(Defensive Guards)** (Impact: 13.1)
    * *Intent:* // find all TOML files in 'path' relative to the test directory.
  * `findTests` **(I/O & Config Routines)** (Impact: 12.1)
    * *Intent:* // Expand RunTest glob patterns, or return all tests if RunTests if empty.
  * `runInvalid` **(Defensive Guards)** (Impact: 11.4)
  * `Run` **(I/O & Config Routines)** (Impact: 7.3)
    * *Intent:* // Run all tests listed in t.RunTests. // // TODO: give option to: // - Run all tests with \n replac...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 26 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 79
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 27`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 36`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 13`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 44.22
  * `Betweenness (structural):` 5.6e-05 | `Closeness (structural):` 0.015873
  * `Imports (Out-Degree: 2):` bytes, embed, json, errors, fmt, toml, fs, os...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tomlkit-0.14.0/tomlkit/_utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.071)
- **Top Global Matches:** file_cluster_9: 8.071, file_cluster_12: 9.404, file_cluster_15: 9.538
- **Magnitude:** 189.6 | **LOC:** 159 | **CtrlFlow:** 20.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **5**; blast radius 20.946; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.8%), Complexity Load (formerly Cognitive Load) (69.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_rfc3339` **(Type Conversions)** (Impact: 18.3)
  * `escape_string` **(Compute Cores)** (Impact: 15.2)
  * `merge_dicts` **(Defensive Guards)** (Impact: 10.7)
  * `flush` **(Parameter Forwarders)** (Impact: 3.1)
  * `_unicode_escape` **(Encapsulated Accessors)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *State Mutation (weighted view):* 133
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 47`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 20.946
  * `Betweenness (structural):` 8e-05 | `Closeness (structural):` 0.063668
  * `Imports (Out-Degree: 1):` __future__, collections.abc, datetime, re, tomlkit._compat
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `tomlkit-0.14.0/tomlkit/source.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.466)
- **Top Global Matches:** file_cluster_5: 6.466, file_cluster_12: 7.468, file_cluster_7: 9.194
- **Magnitude:** 146.76 | **LOC:** 181 | **CtrlFlow:** 11.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 4.86; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 65.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `consume` **(Many-Argument Workhorses)** (Impact: 11.8)
    * *Intent:* """ Consume chars until min/max is satisfied is valid. """
  * `__exit__` **(Compute Cores)** (Impact: 9.3)
    * *Intent:* # Exiting this context manager - restore the prior state if self.restore or exception_type: self._so...
  * `_to_linecol` **(Stateful Encapsulated Methods)** (Impact: 4.7)
  * `inc` **(Stateful Encapsulated Methods)** (Impact: 4.3)
    * *Intent:* """ Increments the parser if the end of the input has not been reached. Returns whether or not it wa...
  * `inc_n` **(Generic / Templated Code)** (Impact: 4.3)
    * *Intent:* """ Increments the parser by n characters if the end of the input has not been reached. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.86
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.026591
  * `Imports (Out-Degree: 2):` __future__, copy, tomlkit.exceptions, tomlkit.toml_char, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tomlkit-0.14.0/tests/test_api.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.23)
- **Top Global Matches:** file_cluster_13: 7.23, file_cluster_15: 8.315, file_cluster_11: 8.667
- **Magnitude:** 143.18 | **LOC:** 474 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 3.956; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (31.9%), Connectivity (formerly Api Exposure) (12.0%), Complexity Load (formerly Cognitive Load) (3.9%)
- **Documentation Coverage:** 84.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `json_serial` **(Defensive Guards)** (Impact: 3.1)
    * *Intent:* """JSON serializer for objects not serializable by default json code"""
  * `test_parsed_document_are_properly_json_representable` **(Annotated & Test Methods)** (Impact: 2.4)
  * `test_parse_raises_errors_for_invalid_toml_files` **(Annotated & Test Methods)** (Impact: 2.2)
  * `test_create_string` **(Annotated & Test Methods)** (Impact: 2.1)
  * `test_original_string_and_dumped_string_are_equal` **(Annotated & Test Methods)** (Impact: 2.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 157`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`
* *Risk/State:* State Mutation `state_mutation: 39`, Unreferenced Definitions `unreferenced_by_name: 38`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 39`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`, Documentation Blocks `doc: 18`, Test Assertions `test: 61`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.956
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` datetime, io, json, os, pytest, tomlkit, tomlkit.exceptions, tomlkit.items...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tomlkit-0.14.0/tests/toml-test/json.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.991)
- **Top Global Matches:** file_cluster_15: 5.991, file_cluster_16: 7.897, file_cluster_9: 8.27
- **Magnitude:** 130.18 | **LOC:** 264 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 34.066; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (6.9%)
- **Documentation Coverage:** 45.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cmpJSONMaps` **(Compute Cores)** (Impact: 26.5)
  * `cmpJSONValues` **(Compute Cores)** (Impact: 21.1)
  * `cmpFloats` **(Defensive Guards)** (Impact: 13.6)
  * `cmpJSONArrays` **(Compute Cores)** (Impact: 11.6)
  * `cmpAsDatetimes` **(Defensive Guards)** (Impact: 11.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 3 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 3`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 34.066
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.015873
  * `Imports (Out-Degree: 1):` strconv, strings, time
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tomlkit-0.14.0/tomlkit/exceptions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.124)
- **Top Global Matches:** file_cluster_15: 6.124, file_cluster_13: 6.7, file_cluster_16: 7.294
- **Magnitude:** 118.5 | **LOC:** 235 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **2**; blast radius 21.138; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (78.7%), Guard Balance (formerly Safety Score) (65.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 5.6)
  * `__init__` **(Encapsulated Accessors)** (Impact: 4.9)
  * `__init__` **(Parameter Forwarders)** (Impact: 4.8)
  * `__init__` **(Generic / Templated Code)** (Impact: 2.5)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* State Mutation `state_mutation: 25`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.138
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.068216
  * `Imports (Out-Degree: 0):` __future__, collections.abc
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `tomlkit-0.14.0/tests/toml-test/cmd/toml-test/main.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.08)
- **Top Global Matches:** file_cluster_6: 7.08, file_cluster_4: 8.93, file_cluster_15: 15.646
- **Magnitude:** 115.34 | **LOC:** 207 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 3.956; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (60.0%), Complexity Load (formerly Cognitive Load) (52.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseFlags` **(I/O & Config Routines)** (Impact: 26.4)
  * `main` **(I/O & Config Routines)** (Impact: 11.6)
  * `detailed` **(Compute Cores)** (Impact: 11.6)
  * `short` **(Compute Cores)** (Impact: 9.9)
  * `showStream` **(Parameter Forwarders)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 18`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.956
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` fmt, toml-test, fs, os, filepath, strings, zli
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tomlkit-0.14.0/tomlkit/api.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.055)
- **Top Global Matches:** file_cluster_12: 7.055, file_cluster_15: 7.122, file_cluster_11: 7.938
- **Magnitude:** 113.08 | **LOC:** 328 | **CtrlFlow:** 8.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **11**; blast radius 20.857; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Connectivity (formerly Api Exposure) (71.8%), Guard Balance (formerly Safety Score) (51.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 4.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dumps` **(Defensive Guards)** (Impact: 6.0)
    * *Intent:* """ Dumps a TOMLDocument into a string. """
  * `key` **(Defensive Guards)** (Impact: 5.0)
    * *Intent:* """Create a key from a string. When a list of string is given, it will create a dotted key. :Example...
  * `value` **(Compute Cores)** (Impact: 3.7)
    * *Intent:* """Parse a simple value from a string. :Example: >>> value("1") 1 >>> value("true") True >>> value("...
  * `string` **(Many-Argument Workhorses)** (Impact: 3.3)
  * `date` **(Defensive Guards)** (Impact: 3.2)
    * *Intent:* """Create a TOML date."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 11`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 25`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 25`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.857
  * `Betweenness (structural):` 0.001635 | `Closeness (structural):` 0.049247
  * `Imports (Out-Degree: 6):` __future__, collections.abc, contextlib, datetime, tomlkit._utils, tomlkit.container, tomlkit.exceptions, tomlkit.items...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `tomlkit-0.14.0/tests/toml-test/toml.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 5.968)
- **Top Global Matches:** file_cluster_9: 5.968, file_cluster_15: 10.35, file_cluster_16: 10.555
- **Magnitude:** 88.5 | **LOC:** 132 | **CtrlFlow:** 28.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 22.732; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (58.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (19.6%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deepEqual` **(Type Conversions)** (Impact: 16.6)
    * *Intent:* // reflect.DeepEqual() that deals with NaN != NaN
  * `cmpTOMLMap` **(Compute Cores)** (Impact: 15.3)
  * `cmpTOML` **(Compute Cores)** (Impact: 15.2)
    * *Intent:* // cmpTOML consumes the recursive structure of both want and have // simultaneously. If anything is ...
  * `cmpTOMLArrays` **(Compute Cores)** (Impact: 13.7)
  * `isTomlValue` **(Type Conversions)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 7`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 22.732
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.009524
  * `Imports (Out-Degree: 2):` math, reflect
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tomlkit-0.14.0/tests/conftest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.809)
- **Top Global Matches:** file_cluster_12: 6.809, file_cluster_7: 9.101, file_cluster_16: 9.205
- **Magnitude:** 79.66 | **LOC:** 106 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 3.956; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (67.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (44.7%), Connectivity (formerly Api Exposure) (4.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_tomltest_cases` **(Defensive Guards)** (Impact: 13.6)
  * `pytest_generate_tests` **(Type Conversions)** (Impact: 6.7)
  * `_example` **(Encapsulated Accessors)** (Impact: 1.8)
  * `_example` **(Encapsulated Accessors)** (Impact: 1.7)
  * `_example` **(Encapsulated Accessors)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 15`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 5`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 3.956
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` os, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tomlkit-0.14.0/tests/test_toml_spec_tests.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.02)
- **Top Global Matches:** file_cluster_12: 8.02, file_cluster_13: 9.359, file_cluster_15: 9.517
- **Magnitude:** 67.64 | **LOC:** 112 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 3.956; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (62.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (34.8%), Connectivity (formerly Api Exposure) (6.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `untag` **(Defensive Guards)** (Impact: 17.7)
  * `test_valid_decode` **(Defensive Guards)** (Impact: 5.1)
  * `to_bool` **(Defensive Guards)** (Impact: 1.6)
  * `test_invalid_decode` **(Annotated & Test Methods)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 18`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 4`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 6`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.956
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` json, os, pytest, re, tomlkit, tomlkit._compat, tomlkit._utils, tomlkit.exceptions...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tomlkit-0.14.0/tests/test_toml_file.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.37)
- **Top Global Matches:** file_cluster_15: 8.37, file_cluster_2: 8.45, file_cluster_11: 8.64
- **Magnitude:** 60.82 | **LOC:** 118 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 3.956; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (9.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_toml_file` **(Defensive Guards)** (Impact: 2.3)
  * `test_consistent_eol_2` **(Defensive Guards)** (Impact: 2.1)
  * `test_keep_old_eol` **(Defensive Guards)** (Impact: 2.0)
  * `test_keep_old_eol_2` **(Defensive Guards)** (Impact: 2.0)
  * `test_consistent_eol` **(Defensive Guards)** (Impact: 2.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 35`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 41`, Public / Exported Surface `api: 8`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Test Assertions `test: 8`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.956
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` os, tomlkit.toml_document, tomlkit.toml_file
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tomlkit-0.14.0/tests/test_build.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.48)
- **Top Global Matches:** file_cluster_2: 6.48, file_cluster_15: 6.852, file_cluster_11: 7.136
- **Magnitude:** 56.46 | **LOC:** 145 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 3.956; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (62.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (6.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_build_example` **(I/O & Config Routines)** (Impact: 3.4)
  * `test_add_remove` **(Defensive Guards)** (Impact: 1.8)
  * `test_top_level_keys_are_put_at_the_root_of_the_document` **(I/O & Config Routines)** (Impact: 1.8)
  * `test_append_table_after_multiple_indices` **(I/O & Config Routines)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 42`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.956
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` datetime, tomlkit, tomlkit._utils
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tomlkit-0.14.0/tomlkit/toml_file.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.246)
- **Top Global Matches:** file_cluster_16: 7.246, file_cluster_15: 8.64, file_cluster_0: 9.035
- **Magnitude:** 55.42 | **LOC:** 60 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 5.076; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (32.7%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read` **(Stateful Encapsulated Methods)** (Impact: 8.0)
    * *Intent:* """Read the file content as a :class:`tomlkit.toml_document.TOMLDocument`."""
  * `write` **(Compute Cores)** (Impact: 5.8)
    * *Intent:* """Write the TOMLDocument to the file."""
  * `__init__` **(Encapsulated Accessors)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 13`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 4`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.076
  * `Betweenness (structural):` 0.000113 | `Closeness (structural):` 0.005291
  * `Imports (Out-Degree: 3):` _typeshed, os, re, tomlkit.api, tomlkit.toml_document, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tomlkit-0.14.0/tomlkit/_types.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.404)
- **Top Global Matches:** file_cluster_5: 7.404, file_cluster_7: 8.095, file_cluster_12: 9.653
- **Magnitude:** 39.88 | **LOC:** 83 | **CtrlFlow:** 6.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 11.45; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (33.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wrapper` **(Parameter Forwarders)** (Impact: 4.2)
  * `wrap_method` **(Generic / Templated Code)** (Impact: 3.3)
  * `__add__` **(Parameter Forwarders)** (Impact: 1.9)
  * `__iadd__` **(Parameter Forwarders)** (Impact: 1.9)
  * `__or__` **(Parameter Forwarders)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 16`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.45
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.045113
  * `Imports (Out-Degree: 0):` __future__, builtins, collections.abc, numbers, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tomlkit-0.14.0/tests/test_toml_tests.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.174)
- **Top Global Matches:** file_cluster_15: 8.174, file_cluster_11: 9.739, file_cluster_16: 9.961
- **Magnitude:** 36.1 | **LOC:** 63 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 3.956; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.3%), Complexity Load (formerly Cognitive Load) (19.8%), Connectivity (formerly Api Exposure) (8.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `untag` **(Defensive Guards)** (Impact: 17.7)
  * `test_valid_decode` **(Defensive Guards)** (Impact: 1.7)
  * `to_bool` **(Defensive Guards)** (Impact: 1.6)
  * `test_invalid_decode` **(Parameter Forwarders)** (Impact: 1.6)
  * `test_invalid_encode` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 5`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 6`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.956
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` json, pytest, tomlkit, tomlkit._compat, tomlkit._utils, tomlkit.exceptions
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tomlkit-0.14.0/tomlkit/toml_char.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.152)
- **Top Global Matches:** file_cluster_15: 5.152, file_cluster_11: 6.66, file_cluster_2: 6.905
- **Magnitude:** 32.38 | **LOC:** 53 | **CtrlFlow:** 4.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 6.926; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Connectivity (formerly Api Exposure) (67.2%), Guard Balance (formerly Safety Score) (56.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 14.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Parameter Forwarders)** (Impact: 3.7)
  * `is_bare_key_char` **(Parameter Forwarders)** (Impact: 1.7)
    * *Intent:* """ Whether the character is a valid bare key name or not. """
  * `is_kv_sep` **(Parameter Forwarders)** (Impact: 1.7)
    * *Intent:* """ Whether the character is a valid key/value separator or not. """
  * `is_int_float_char` **(Parameter Forwarders)** (Impact: 1.7)
    * *Intent:* """ Whether the character if a valid integer or float value character or not. """
  * `is_ws` **(Parameter Forwarders)** (Impact: 1.7)
    * *Intent:* """ Whether the character is a whitespace character or not. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.926
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.029762
  * `Imports (Out-Degree: 0):` string
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tomlkit-0.14.0/docs/conf.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 4.002)
- **Top Global Matches:** file_cluster_7: 4.002, file_cluster_12: 7.283, file_cluster_5: 8.448
- **Magnitude:** 25.3 | **LOC:** 61 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 3.956; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Guard Balance (formerly Safety Score) (59.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.956
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` os, sys, tomlkit
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tomlkit-0.14.0/tests/toml-test/gen-multi.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.499)
- **Top Global Matches:** file_cluster_2: 5.499, file_cluster_17: 6.775, file_cluster_13: 7.114
- **Magnitude:** 24.24 | **LOC:** 15 | **CtrlFlow:** 33.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 3.956; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (11.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* File & Network I/O `io: 5`, Imports & Includes `import: 2`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 3.956
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` glob, os.path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tomlkit-0.14.0/tests/test_parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.165)
- **Top Global Matches:** file_cluster_11: 7.165, file_cluster_15: 8.331, file_cluster_13: 8.659
- **Magnitude:** 19.42 | **LOC:** 52 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 3.956; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.9%), Connectivity (formerly Api Exposure) (8.1%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_parser_should_raise_an_error_for_empty_tables` **(Defensive Guards)** (Impact: 1.6)
  * `test_parser_should_raise_an_internal_error_if_parsing_wrong_type_of_string` **(Defensive Guards)** (Impact: 1.4)
  * `test_parser_should_raise_an_error_if_equal_not_found` **(Interface Declarations)** (Impact: 1.4)
  * `test_parse_multiline_string_ignore_the_first_newline` **(Defensive Guards)** (Impact: 1.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 9`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 2`, Test Assertions `test: 8`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.956
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` pytest, tomlkit.exceptions, tomlkit.items, tomlkit.parser
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `tomlkit-0.14.0/tomlkit/api.py` (PYTHON) | Magnitude: 113.08 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 124), Space Indentation (indent_spaces: 58), Imports & Includes (import: 35), Calls & Signatures With Arguments (args: 25)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `tomlkit-0.14.0/tests/test_toml_file.py` (PYTHON) | Magnitude: 60.82 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Structural Keywords (return/def/void/export) (structural_boundaries: 50), File & Network I/O (io: 41), State Mutation (state_mutation: 35)
- `tomlkit-0.14.0/tests/test_write.py` (PYTHON) | Magnitude: 17.64 | Delta: **0.143** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Space Indentation (indent_spaces: 16), Defensive Checks (assert/try/guards) (safety: 8), State Mutation (state_mutation: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tomlkit-0.14.0/tomlkit/_compat.py` (PYTHON) | Magnitude: 14.76 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 11), Space Indentation (indent_spaces: 7), Imports & Includes (import: 4), Variable Declarations (core_var_decl: 4)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `tomlkit-0.14.0/tomlkit/api.py` -> **Severity: 0.163** (Bridge: 0.0016 * Flux: 99.7536%)
- `tomlkit-0.14.0/tomlkit/parser.py` -> **Severity: 0.086** (Bridge: 0.0009 * Flux: 100.0%)
- `tomlkit-0.14.0/tomlkit/container.py` -> **Severity: 0.072** (Bridge: 0.0007 * Flux: 100.0%)
- `tomlkit-0.14.0/tomlkit/items.py` -> **Severity: 0.04** (Bridge: 0.0004 * Flux: 100.0%)
- `tomlkit-0.14.0/tomlkit/toml_file.py` -> **Severity: 0.011** (Bridge: 0.0001 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `tomlkit-0.14.0/tomlkit/_utils.py` -> **Severity: 5.528** (Embedded: 0.0637 * Error Risk: 86.8266%)
- `tomlkit-0.14.0/tomlkit/container.py` -> **Severity: 5.244** (Embedded: 0.0665 * Error Risk: 78.8795%)
- `tomlkit-0.14.0/tomlkit/exceptions.py` -> **Severity: 4.497** (Embedded: 0.0682 * Error Risk: 65.926%)
- `tomlkit-0.14.0/tomlkit/items.py` -> **Severity: 4.213** (Embedded: 0.0566 * Error Risk: 74.3877%)
- `tomlkit-0.14.0/tomlkit/_types.py` -> **Severity: 3.609** (Embedded: 0.0451 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `tomlkit-0.14.0/tomlkit/_compat.py` -> **Severity: 3128.2** (Blast Radius: 31.282 * Doc Risk: 100.0%)
- `tomlkit-0.14.0/tomlkit/container.py` -> **Severity: 2326.842** (Blast Radius: 31.292 * Doc Risk: 74.359%)
- `tomlkit-0.14.0/tomlkit/exceptions.py` -> **Severity: 2113.8** (Blast Radius: 21.138 * Doc Risk: 100.0%)
- `tomlkit-0.14.0/tomlkit/_utils.py` -> **Severity: 2094.6** (Blast Radius: 20.946 * Doc Risk: 100.0%)
- `tomlkit-0.14.0/tomlkit/items.py` -> **Severity: 1832.703** (Blast Radius: 21.606 * Doc Risk: 84.8238%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1874 call pairs -- scoped 51.0%, unique 0.0%, ambiguous 9.6%, external 39.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1681 | 51.8% | 0.0% | 10.6% | 37.6% |
| go | 193 | 43.5% | 0.0% | 0.5% | 56.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 28 source files by call graph, 0 headers by include count, 158 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `tomlkit-0.14.0/tomlkit/api.py` | 10 (+1 possible) | 80 | 26 |
| `tomlkit-0.14.0/tomlkit/items.py` | 7 (+3 possible) | 54 | 85 |
| `tomlkit-0.14.0/tomlkit/_compat.py` | 6 | 12 | 17 |
| `tomlkit-0.14.0/tomlkit/_utils.py` | 5 | 11 | 40 |
| `tomlkit-0.14.0/tomlkit/toml_file.py` | 5 | 16 | 4 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 8 | 8 | 0 |
| _typeshed | 1 | 1 | 0 |
| github.com/BurntSushi/toml | 1 | 1 | 0 |
| github.com/BurntSushi/toml-test | 1 | 1 | 0 |
| yaml | 1 | 1 | 0 |
| zgo.at/zli | 1 | 1 | 0 |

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
