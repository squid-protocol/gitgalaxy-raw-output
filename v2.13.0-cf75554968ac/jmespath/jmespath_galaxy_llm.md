# ARCHITECTURAL_BRIEF: jmespath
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
- **Scope:** 20 analyzed artifact(s), 1970 LOC.
- **Load-bearing artifact:** `jmespath-1.1.0/jmespath/exceptions.py` -- 7 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `jmespath-1.1.0/tests/test_compliance.py` -- pulls in 6 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `jmespath-1.1.0/jmespath/parser.py` at magnitude 462.76 (structural weight, not risk).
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
| Total Artifacts | 25 |
| Analyzed Artifacts (Scanned) | 20 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 5 |
| Total LOC | 1970 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 80.0% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2419 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1585 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.7 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 0 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 16 | 1970 | 80.0% |
| PLAINTEXT | 4 | 0 | 20.0% |

## 4.1 SOURCE ENCODINGS
All 20 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Parameter Forwarders Files 35%, Data / Markup / Trivial 25%, Encapsulated Accessors Files 15%, Large Core Modules (2) 10%, Type Conversions Files 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 16 | 80.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 4 | 20.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 5*

**Composition by Extension & Reason:**
- `no_extension`: 2x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rst`: 1x Excluded (Unsupported Extension: '.rst')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 90.0 | 32.3 | 26.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 79.2 | 49.7 | 51.8 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 7.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 16.0 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 55.2 | 19.9 | 13.0 | 3.4 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 40.8 | 2.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 42.9 | 8.4 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 6.1 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 93.5 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 45 | 6 | 8 | `jmespath-1.1.0/tests/test_lexer.py` |
| cleanup | 16 | 6 | 4 | `jmespath-1.1.0/tests/test_lexer.py` |
| guards | 186 | 10 | 33 | `jmespath-1.1.0/jmespath/parser.py` |
| danger | 65 | 8 | 12 | `jmespath-1.1.0/jmespath/parser.py` |
| concurrency | 26 | 4 | 2 | `jmespath-1.1.0/jmespath/lexer.py` |
| connectivity | 235 | 15 | 32 | `jmespath-1.1.0/tests/test_parser.py` |
| io | 24 | 3 | 2 | `jmespath-1.1.0/bin/jp.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 3 | 1 | 0 | `jmespath-1.1.0/tests/test_functions.py` |
| serialization | 10 | 4 | 1 | `jmespath-1.1.0/tests/test_compliance.py` |
| regex | 1 | 1 | 0 | `jmespath-1.1.0/tests/test_parser.py` |
| events | 0 | 0 | 0 | - |
| tests | 180 | 6 | 19 | `jmespath-1.1.0/tests/test_parser.py` |
| docs | 4 | 2 | 0 | `jmespath-1.1.0/jmespath/parser.py` |
| debt | 3 | 2 | 0 | `jmespath-1.1.0/tests/test_parser.py` |
| mutation | 762 | 15 | 110 | `jmespath-1.1.0/jmespath/parser.py` |
| dead_code | 102 | 9 | 20 | `jmespath-1.1.0/tests/test_parser.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.2143**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `jmespath-1.1.0/bin/jp.py` (Hits: 19)
- `jmespath-1.1.0/tests/test_compliance.py` (Hits: 3)
- `jmespath-1.1.0/setup.py` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **exceptions.py** (`jmespath-1.1.0/jmespath/exceptions.py`) — 7 inbound connections
2. **visitor.py** (`jmespath-1.1.0/jmespath/visitor.py`) — 6 inbound connections
3. **__init__.py** (`jmespath-1.1.0/jmespath/__init__.py`) — 4 inbound connections
4. **compat.py** (`jmespath-1.1.0/jmespath/compat.py`) — 4 inbound connections
5. **functions.py** (`jmespath-1.1.0/jmespath/functions.py`) — 3 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_compliance.py** (`jmespath-1.1.0/tests/test_compliance.py`) — 6 outbound dependencies
2. **test_parser.py** (`jmespath-1.1.0/tests/test_parser.py`) — 6 outbound dependencies
3. **jp.py** (`jmespath-1.1.0/bin/jp.py`) — 5 outbound dependencies
4. **test_search.py** (`jmespath-1.1.0/tests/test_search.py`) — 5 outbound dependencies
5. **functions.py** (`jmespath-1.1.0/jmespath/functions.py`) — 4 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `tokenize` **(Many-Argument Workhorses)** (@ `jmespath-1.1.0/jmespath/lexer.py`) -> Impact: **52.8** | LOC: 86
- `_subtype_check` **(Stateful Encapsulated Methods)** (@ `jmespath-1.1.0/jmespath/functions.py`) -> Impact: **28.3** | LOC: 27
- `_func_type` **(Stateful Encapsulated Methods)** (@ `jmespath-1.1.0/jmespath/functions.py`) -> Impact: **12.8** | LOC: 13
- `_compliance_tests` **(Stateful Encapsulated Methods)** (@ `jmespath-1.1.0/tests/test_compliance.py`) -> Impact: **12.0** | LOC: 14
- `_validate_arguments` **(Stateful Encapsulated Methods)** (@ `jmespath-1.1.0/jmespath/functions.py`) -> Impact: **11.6** | LOC: 9
- `_parse_projection_rhs` **(Stateful Encapsulated Methods)** (@ `jmespath-1.1.0/jmespath/parser.py`) -> Impact: **11.2** | LOC: 16
  * *Intent:* # Parse the right hand side of the projection. if self.BINDING_POWER[self._current_token()] < self._PROJECTION_STOP: # BP of 10 are all the tokens tha...
- `_parse_slice_expression` **(Stateful Encapsulated Methods)** (@ `jmespath-1.1.0/jmespath/parser.py`) -> Impact: **11.0** | LOC: 23
  * *Intent:* # [start:end:step] # Where start, end, and step are optional. # The last colon is optional as well. parts = [None, None, None] index = 0 current_token...
- `test_thread_safety_of_cache` **(Defensive Guards)** (@ `jmespath-1.1.0/tests/test_parser.py`) -> Impact: **11.0** | LOC: 23
- `visit_comparator` **(Compute Cores)** (@ `jmespath-1.1.0/jmespath/visitor.py`) -> Impact: **10.9** | LOC: 19
  * *Intent:* # Common case: comparator is == or != comparator_func = self.COMPARATOR_FUNC[node['value']] if node['value'] in self._EQUALITY_OPS: return comparator_...
- `visit_filter_projection` **(Defensive Guards)** (@ `jmespath-1.1.0/jmespath/visitor.py`) -> Impact: **10.6** | LOC: 12

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `jmespath-1.1.0/jmespath` | 8 | 1499.78 | 45.97% | 15.11% |
| `jmespath-1.1.0/tests` | 6 | 501.04 | 15.07% | 0.0% |
| `jmespath-1.1.0/bin` | 1 | 26.94 | 57.93% | 0.0% |
| `jmespath-1.1.0` | 2 | 16.64 | 0.0% | 0.0% |
| `jmespath-1.1.0/jmespath.egg-info` | 3 | 3.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `jmespath-1.1.0/jmespath/ast.py` -> **100.0%** Exposure
- `jmespath-1.1.0/jmespath/lexer.py` -> **12.3526%** Exposure
- `jmespath-1.1.0/jmespath/parser.py` -> **8.5401%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `jmespath-1.1.0/jmespath/lexer.py` -> **100.0%** Exposure
- `jmespath-1.1.0/jmespath/parser.py` -> **100.0%** Exposure
- `jmespath-1.1.0/jmespath/visitor.py` -> **100.0%** Exposure
- `jmespath-1.1.0/bin/jp.py` -> **99.9997%** Exposure
- `jmespath-1.1.0/jmespath/functions.py` -> **99.9859%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `jmespath-1.1.0/tests/test_parser.py` -> **42** Orphaned Functions | **2** Duplicates
- `jmespath-1.1.0/jmespath/ast.py` -> **21** Orphaned Functions | **0** Duplicates
- `jmespath-1.1.0/tests/test_lexer.py` -> **20** Orphaned Functions | **0** Duplicates
- `jmespath-1.1.0/tests/test_search.py` -> **7** Orphaned Functions | **0** Duplicates
- `jmespath-1.1.0/tests/test_functions.py` -> **5** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `53` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `jmespath-1.1.0/jmespath/parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.15)
- **Top Global Matches:** file_cluster_12: 6.15, file_cluster_16: 6.346, file_cluster_15: 8.349
- **Magnitude:** 462.76 | **LOC:** 535 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 62.479; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.6%)
- **Documentation Coverage:** 95.3488% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parse_projection_rhs` **(Stateful Encapsulated Methods)** (Impact: 11.2)
    * *Intent:* # Parse the right hand side of the projection. if self.BINDING_POWER[self._current_token()] < self._...
  * `_parse_slice_expression` **(Stateful Encapsulated Methods)** (Impact: 11.0)
    * *Intent:* # [start:end:step] # Where start, end, and step are optional. # The last colon is optional as well. ...
  * `_parse_dot_rhs` **(Stateful Encapsulated Methods)** (Impact: 10.0)
    * *Intent:* # From the grammar: # expression '.' ( identifier / # multi-select-list / # multi-select-hash / # fu...
  * `_token_led_lbracket` **(Stateful Encapsulated Methods)** (Impact: 9.6)
  * `_token_nud_lbracket` **(Stateful Encapsulated Methods)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 60 instances
* *State Mutation (weighted view):* 218
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 129`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 98`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 62.479
  * `Betweenness (structural):` 0.047758 | `Closeness (structural):` 0.23445
  * `Imports (Out-Degree: 5):` jmespath, jmespath.compat
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `jmespath-1.1.0/jmespath/visitor.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.271)
- **Top Global Matches:** file_cluster_12: 6.271, file_cluster_7: 7.693, file_cluster_5: 8.825
- **Magnitude:** 387.6 | **LOC:** 329 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **4**; blast radius 86.387; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.2%), Complexity Load (formerly Cognitive Load) (68.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_comparator` **(Compute Cores)** (Impact: 10.9)
    * *Intent:* # Common case: comparator is == or != comparator_func = self.COMPARATOR_FUNC[node['value']] if node[...
  * `visit_filter_projection` **(Defensive Guards)** (Impact: 10.6)
  * `visit_flatten` **(Defensive Guards)** (Impact: 10.6)
  * `_is_special_number_case` **(Stateful Encapsulated Methods)** (Impact: 9.7)
    * *Intent:* # We need to special case comparing 0 or 1 to # True/False. While normally comparing any # integer o...
  * `__init__` **(Encapsulated Accessors)** (Impact: 9.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 52 instances
* *State Mutation (weighted view):* 171
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 67`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 86.387
  * `Betweenness (structural):` 0.024366 | `Closeness (structural):` 0.336842
  * `Imports (Out-Degree: 2):` jmespath, jmespath.compat, numbers, operator
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `jmespath-1.1.0/jmespath/functions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.672)
- **Top Global Matches:** file_cluster_12: 6.672, file_cluster_16: 7.909, file_cluster_7: 9.325
- **Magnitude:** 315.18 | **LOC:** 363 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 73.45; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.7%), Complexity Load (formerly Cognitive Load) (53.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_subtype_check` **(Stateful Encapsulated Methods)** (Impact: 28.3)
  * `_func_type` **(Stateful Encapsulated Methods)** (Impact: 12.8)
  * `_validate_arguments` **(Stateful Encapsulated Methods)** (Impact: 11.6)
  * `_func_to_number` **(Stateful Encapsulated Methods)** (Impact: 9.4)
  * `_type_check_single` **(Stateful Encapsulated Methods)** (Impact: 7.8)
    * *Intent:* # Type checking involves checking the top level type, # and in the case of arrays, potentially check...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 80
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 36`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 73.45
  * `Betweenness (structural):` 0.011696 | `Closeness (structural):` 0.250774
  * `Imports (Out-Degree: 2):` jmespath, jmespath.compat, json, math
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `jmespath-1.1.0/tests/test_parser.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.449)
- **Top Global Matches:** file_cluster_12: 6.449, file_cluster_15: 8.114, file_cluster_7: 9.449
- **Magnitude:** 260.38 | **LOC:** 395 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 23.448; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.3%), Concurrency Surface (formerly Concurrency) (40.8%), Complexity Load (formerly Cognitive Load) (34.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_thread_safety_of_cache` **(Defensive Guards)** (Impact: 11.0)
  * `test_compile_lots_of_expressions` **(Compute Cores)** (Impact: 7.9)
    * *Intent:* # We have to be careful here because this is an implementation detail # that should be abstracted fr...
  * `assert_error_message` **(Defensive Guards)** (Impact: 5.2)
  * `test_wildcard_with_multiselect` **(I/O & Config Routines)** (Impact: 2.4)
  * `worker` **(Defensive Guards)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 10 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 66`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 42`
* *Architecture:* Public / Exported Surface `api: 57`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 103`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.448
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` jmespath, random, re, string, tests, threading
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jmespath-1.1.0/jmespath/lexer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.178)
- **Top Global Matches:** file_cluster_4: 7.178, file_cluster_6: 9.418, file_cluster_16: 12.017
- **Magnitude:** 187.1 | **LOC:** 209 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 44.035; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.0%), Guard Balance (formerly Safety Score) (69.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tokenize` **(Many-Argument Workhorses)** (Impact: 52.8)
  * `_consume_until` **(Stateful Encapsulated Methods)** (Impact: 7.9)
    * *Intent:* # Consume until the delimiter is reached, # allowing for the delimiter to be escaped with "\". start...
  * `_match_or_else` **(Stateful Encapsulated Methods)** (Impact: 5.0)
  * `_next` **(Encapsulated Accessors)** (Impact: 4.6)
  * `_initialize_for_expression` **(Encapsulated Accessors)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 98
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 46`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 44.035
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.213158
  * `Imports (Out-Degree: 1):` jmespath.exceptions, json, string, warnings
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `jmespath-1.1.0/tests/test_compliance.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.436)
- **Top Global Matches:** file_cluster_9: 7.436, file_cluster_12: 9.08, file_cluster_16: 9.717
- **Magnitude:** 91.22 | **LOC:** 119 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 23.448; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (63.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (35.3%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_compliance_tests` **(Stateful Encapsulated Methods)** (Impact: 12.0)
  * `load_cases` **(Compute Cores)** (Impact: 10.6)
  * `test_error_expression` **(Defensive Guards)** (Impact: 7.9)
  * `_walk_files` **(Stateful Encapsulated Methods)** (Impact: 7.7)
    * *Intent:* # Check for a shortcut when running the tests interactively. # If a JMESPATH_TEST is defined, that f...
  * `test_expression` **(Defensive Guards)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 23`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 3`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Test Assertions `test: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.448
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` jmespath.parser, jmespath.visitor, os, pprint, pytest, tests
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jmespath-1.1.0/tests/test_lexer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.864)
- **Top Global Matches:** file_cluster_15: 7.864, file_cluster_12: 7.889, file_cluster_11: 8.739
- **Magnitude:** 87.4 | **LOC:** 161 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 23.448; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.3%), Complexity Load (formerly Cognitive Load) (17.3%), Connectivity (formerly Api Exposure) (12.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assert_tokens` **(Many-Argument Workhorses)** (Impact: 4.8)
    * *Intent:* # The expected tokens only need to specify the # type and value. The line/column numbers are not # c...
  * `test_space_separated` **(Type Conversions)** (Impact: 2.2)
  * `test_position_multiple_tokens` **(Type Conversions)** (Impact: 2.1)
  * `test_number_expressions` **(Type Conversions)** (Impact: 1.9)
  * `test_adds_quotes_when_invalid_json` **(Type Conversions)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 20`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 32`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.448
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` jmespath, jmespath.exceptions, tests
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jmespath-1.1.0/jmespath/exceptions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.566)
- **Top Global Matches:** file_cluster_15: 5.566, file_cluster_13: 6.352, file_cluster_16: 6.864
- **Magnitude:** 68.08 | **LOC:** 123 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **1**; blast radius 137.595; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (60.8%), Complexity Load (formerly Cognitive Load) (55.8%), Connectivity (formerly Api Exposure) (55.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_pluralize` **(Encapsulated Accessors)** (Impact: 6.2)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.9)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.9)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.7)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 137.595
  * `Betweenness (structural):` 0.012671 | `Closeness (structural):` 0.44582
  * `Imports (Out-Degree: 1):` jmespath.compat
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `jmespath-1.1.0/jmespath/ast.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.594)
- **Top Global Matches:** file_cluster_11: 5.594, file_cluster_15: 5.7, file_cluster_2: 7.435
- **Magnitude:** 58.98 | **LOC:** 91 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 39.052; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (13.9%), Test Surface (formerly Verification) (2.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `comparator` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* # AST nodes have this structure: # {"type": <node type>", children: [], "value": ""}
  * `filter_projection` **(Parameter Forwarders)** (Impact: 2.1)
  * `slice` **(Parameter Forwarders)** (Impact: 2.1)
  * `function_expression` **(Parameter Forwarders)** (Impact: 1.8)
  * `key_val_pair` **(Parameter Forwarders)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* Public / Exported Surface `api: 22`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 39.052
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.187135
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `jmespath-1.1.0/bin/jp.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 7.933)
- **Top Global Matches:** file_cluster_2: 7.933, file_cluster_15: 8.068, file_cluster_11: 8.609
- **Magnitude:** 26.94 | **LOC:** 55 | **CtrlFlow:** 8.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 23.448; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (57.9%), Guard Balance (formerly Safety Score) (56.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Defensive Guards)** (Impact: 6.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 6 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 7`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.448
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` argparse, jmespath, json, pprint, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jmespath-1.1.0/tests/test_search.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.165)
- **Top Global Matches:** file_cluster_13: 7.165, file_cluster_15: 8.102, file_cluster_16: 8.205
- **Magnitude:** 26.56 | **LOC:** 65 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 23.448; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.1%), Connectivity (formerly Api Exposure) (8.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_can_provide_custom_functions` **(C Struct Operations)** (Impact: 2.9)
  * `_func_custom_add` **(Encapsulated Accessors)** (Impact: 2.1)
  * `_func_my_subtract` **(Encapsulated Accessors)** (Impact: 2.1)
  * `test_can_provide_dict_cls` **(Parameter Forwarders)** (Impact: 1.7)
  * `test_can_compare_strings` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* # This is python specific behavior that's not in the official spec # yet, but this was regression fr...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.448
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` decimal, jmespath, jmespath.functions, sys, tests
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jmespath-1.1.0/tests/test_functions.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 8.724)
- **Top Global Matches:** file_cluster_2: 8.724, file_cluster_15: 8.787, file_cluster_13: 8.818
- **Magnitude:** 22.12 | **LOC:** 58 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 23.448; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.8%), Connectivity (formerly Api Exposure) (9.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_type_error_messages` **(Type Conversions)** (Impact: 2.1)
  * `test_can_max_datetimes` **(Type Conversions)** (Impact: 1.8)
    * *Intent:* # This is python specific behavior, but JMESPath does not specify what # you should do with language...
  * `test_singular_in_error_message` **(Type Conversions)** (Impact: 1.8)
  * `test_error_message_is_pluralized` **(Type Conversions)** (Impact: 1.8)
  * `test_variadic_is_pluralized` **(Type Conversions)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 19`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.448
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` datetime, jmespath, json, tests
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jmespath-1.1.0/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.517)
- **Top Global Matches:** file_cluster_2: 2.517, file_cluster_17: 4.819, file_cluster_13: 5.653
- **Magnitude:** 15.64 | **LOC:** 37 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 23.448; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.448
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` io, setuptools
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jmespath-1.1.0/tests/test_custom_functions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.385)
- **Top Global Matches:** file_cluster_15: 7.385, file_cluster_13: 7.389, file_cluster_16: 7.915
- **Magnitude:** 13.36 | **LOC:** 26 | **CtrlFlow:** 5.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 23.448; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.9%), Connectivity (formerly Api Exposure) (6.5%), Complexity Load (formerly Cognitive Load) (3.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_func_length0` **(Encapsulated Accessors)** (Impact: 3.6)
  * `test_null_to_nonetype` **(Parameter Forwarders)** (Impact: 1.9)
  * `setUp` **(Parameter Forwarders)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 23.448
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` jmespath, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jmespath-1.1.0/jmespath/compat.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.817)
- **Top Global Matches:** file_cluster_15: 5.817, file_cluster_11: 7.16, file_cluster_2: 7.329
- **Magnitude:** 13.34 | **LOC:** 20 | **CtrlFlow:** 8.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **3**; blast radius 218.956; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (69.0%), Guard Balance (formerly Safety Score) (52.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (46.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_methods` **(Parameter Forwarders)** (Impact: 3.0)
  * `with_str_method` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* # In python3, we don't need to do anything, we return a str type. return cls def with_repr_method(cl...
  * `with_repr_method` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 218.956
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.404306
  * `Imports (Out-Degree: 0):` inspect, itertools, sys
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `jmespath-1.1.0/jmespath/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.712)
- **Top Global Matches:** file_cluster_15: 5.712, file_cluster_11: 6.931, file_cluster_2: 7.139
- **Magnitude:** 6.74 | **LOC:** 13 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **2**; blast radius 56.666; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (41.3%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `search` **(Parameter Forwarders)** (Impact: 2.1)
  * `compile` **(Parameter Forwarders)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 56.666
  * `Betweenness (structural):` 0.046784 | `Closeness (structural):` 0.210526
  * `Imports (Out-Degree: 2):` jmespath, jmespath.visitor
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `jmespath-1.1.0/MANIFEST.in` (PLAINTEXT | Tier 2)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 3 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.448
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jmespath-1.1.0/jmespath.egg-info/SOURCES.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 24 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.448
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jmespath-1.1.0/jmespath.egg-info/dependency_links.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.448
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jmespath-1.1.0/jmespath.egg-info/top_level.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 23.448
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `jmespath-1.1.0/jmespath/ast.py` (PYTHON) | Magnitude: 58.98 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 44), Calls & Signatures With Arguments (args: 22), Function Declarations (func_start: 22), Public / Exported Surface (api: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `jmespath-1.1.0/tests/test_custom_functions.py` (PYTHON) | Magnitude: 13.36 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Test Assertions (test: 5), Public / Exported Surface (api: 4)
- `jmespath-1.1.0/tests/test_lexer.py` (PYTHON) | Magnitude: 87.4 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Test Assertions (test: 32), Public / Exported Surface (api: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `jmespath-1.1.0/tests/test_functions.py` (PYTHON) | Magnitude: 22.12 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Test Assertions (test: 19), Explicit Casts & Conversions (explicit_casts: 8)
- `jmespath-1.1.0/bin/jp.py` (PYTHON) | Magnitude: 26.94 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 20), File & Network I/O (io: 19), Variable Declarations (core_var_decl: 11)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `jmespath-1.1.0/jmespath/parser.py` -> **Severity: 4.776** (Bridge: 0.0478 * Flux: 100.0%)
- `jmespath-1.1.0/jmespath/visitor.py` -> **Severity: 2.437** (Bridge: 0.0244 * Flux: 100.0%)
- `jmespath-1.1.0/jmespath/exceptions.py` -> **Severity: 1.267** (Bridge: 0.0127 * Flux: 99.9736%)
- `jmespath-1.1.0/jmespath/functions.py` -> **Severity: 1.169** (Bridge: 0.0117 * Flux: 99.9859%)
- `jmespath-1.1.0/jmespath/__init__.py` -> **Severity: 0.786** (Bridge: 0.0468 * Flux: 16.7982%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `jmespath-1.1.0/jmespath/exceptions.py` -> **Severity: 27.103** (Embedded: 0.4458 * Error Risk: 60.7925%)
- `jmespath-1.1.0/jmespath/visitor.py` -> **Severity: 26.663** (Embedded: 0.3368 * Error Risk: 79.1568%)
- `jmespath-1.1.0/jmespath/compat.py` -> **Severity: 21.369** (Embedded: 0.4043 * Error Risk: 52.854%)
- `jmespath-1.1.0/jmespath/parser.py` -> **Severity: 17.482** (Embedded: 0.2344 * Error Risk: 74.564%)
- `jmespath-1.1.0/jmespath/functions.py` -> **Severity: 15.219** (Embedded: 0.2508 * Error Risk: 60.6879%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `jmespath-1.1.0/jmespath/compat.py` -> **Severity: 21895.6** (Blast Radius: 218.956 * Doc Risk: 100.0%)
- `jmespath-1.1.0/jmespath/exceptions.py` -> **Severity: 13759.5** (Blast Radius: 137.595 * Doc Risk: 100.0%)
- `jmespath-1.1.0/jmespath/visitor.py` -> **Severity: 8638.7** (Blast Radius: 86.387 * Doc Risk: 100.0%)
- `jmespath-1.1.0/jmespath/functions.py` -> **Severity: 7345.0** (Blast Radius: 73.45 * Doc Risk: 100.0%)
- `jmespath-1.1.0/jmespath/parser.py` -> **Severity: 5957.298** (Blast Radius: 62.479 * Doc Risk: 95.3488%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 645 call pairs -- scoped 57.7%, unique 0.0%, ambiguous 0.8%, external 41.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 645 | 57.7% | 0.0% | 0.8% | 41.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 15 source files by call graph, 0 headers by include count, 5 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `jmespath-1.1.0/jmespath/visitor.py` | 6 | 9 | 7 |
| `jmespath-1.1.0/jmespath/ast.py` | 3 | 31 | 18 |
| `jmespath-1.1.0/jmespath/exceptions.py` | 3 | 16 | 36 |
| `jmespath-1.1.0/jmespath/functions.py` | 3 | 2 | 4 |
| `jmespath-1.1.0/jmespath/lexer.py` | 2 | 20 | 25 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 1 | 1 | 0 |
| setuptools | 1 | 1 | 0 |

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
