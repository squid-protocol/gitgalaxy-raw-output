# ARCHITECTURAL_BRIEF: langchain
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
- **Scope:** 123 analyzed artifact(s), 24603 LOC.
- **Load-bearing artifact:** `langchain-1.2.15/langchain/agents/middleware/types.py` -- 44 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `langchain-1.2.15/langchain/agents/middleware/shell_tool.py` -- pulls in 28 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `langchain-1.2.15/langchain/agents/factory.py` at magnitude 1798.2 (structural weight, not risk).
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
| Total Artifacts | 145 |
| Analyzed Artifacts (Scanned) | 123 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 22 |
| Total LOC | 24603 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 84.8% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3514 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2517 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.5828 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 11 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 116 | 24347 | 94.3% |
| YAML | 2 | 33 | 1.6% |
| JSON | 2 | 135 | 1.6% |
| MAKEFILE | 1 | 88 | 0.8% |
| MARKDOWN | 1 | 0 | 0.8% |
| PLAINTEXT | 1 | 0 | 0.8% |

## 4.1 SOURCE ENCODINGS
All 123 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 25%, Large Core Modules (2) 23%, Generic / Templated Code Files 14%, Many-Argument Workhorses Files 10%, Large Core Modules (3) 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 121 | 98.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 1.6% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 22*

**Composition by Extension & Reason:**
- `.ambr`: 10x Excluded (Unsupported Extension: '.ambr')
- `.gz`: 6x Excluded (Explicitly Denied Extension: '.gz')
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 95.8 | 21.0 | 16.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 48.5 | 52.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.8 | 2.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 7.7 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 88.1 | 13.5 | 10.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 30.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 21.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 97.2 | 0.8 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 40.0 | 34.8 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 98.2 | 0.8 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 215 | 47 | 7 | `langchain-1.2.15/tests/unit_tests/agents/middleware/implementations/test_file_search.py` |
| cleanup | 195 | 36 | 6 | `langchain-1.2.15/tests/unit_tests/agents/middleware/implementations/test_shell_tool.py` |
| guards | 2942 | 86 | 74 | `langchain-1.2.15/tests/unit_tests/agents/middleware/implementations/test_summarization.py` |
| danger | 1785 | 81 | 36 | `langchain-1.2.15/langchain/agents/middleware/types.py` |
| concurrency | 573 | 47 | 19 | `langchain-1.2.15/tests/unit_tests/agents/middleware/core/test_framework.py` |
| connectivity | 1990 | 98 | 42 | `langchain-1.2.15/tests/unit_tests/agents/middleware/core/test_wrap_model_call.py` |
| io | 56 | 13 | 1 | `langchain-1.2.15/tests/unit_tests/agents/middleware/implementations/test_file_search.py` |
| crypto | 1 | 1 | 0 | `langchain-1.2.15/langchain/agents/middleware/_redaction.py` |
| ipc | 36 | 5 | 0 | `langchain-1.2.15/tests/unit_tests/agents/middleware/implementations/test_shell_execution_policies.py` |
| time | 24 | 6 | 0 | `langchain-1.2.15/langchain/agents/middleware/shell_tool.py` |
| serialization | 9 | 7 | 0 | `langchain-1.2.15/tests/unit_tests/agents/test_response_format.py` |
| regex | 16 | 4 | 0 | `langchain-1.2.15/langchain/agents/middleware/_redaction.py` |
| events | 11 | 1 | 0 | `langchain-1.2.15/langchain/agents/middleware/shell_tool.py` |
| tests | 1077 | 59 | 32 | `langchain-1.2.15/tests/unit_tests/agents/middleware/implementations/test_pii.py` |
| docs | 1368 | 95 | 32 | `langchain-1.2.15/tests/unit_tests/agents/middleware/core/test_wrap_model_call.py` |
| debt | 264 | 29 | 8 | `langchain-1.2.15/tests/unit_tests/agents/middleware/core/test_framework.py` |
| mutation | 11188 | 98 | 283 | `langchain-1.2.15/tests/unit_tests/agents/middleware/core/test_wrap_model_call.py` |
| dead_code | 803 | 60 | 25 | `langchain-1.2.15/tests/unit_tests/agents/test_react_agent.py` |
| credential | 2 | 1 | 0 | `langchain-1.2.15/tests/unit_tests/agents/test_create_agent_tool_validation.py` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 433 | 86 | 8 | `langchain-1.2.15/langchain/agents/factory.py` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.625**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `langchain-1.2.15/tests/unit_tests/agents/middleware/implementations/test_file_search.py` (Hits: 36)
- `langchain-1.2.15/langchain/agents/middleware/shell_tool.py` (Hits: 4)
- `langchain-1.2.15/langchain/agents/middleware/file_search.py` (Hits: 3)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **types.py** (`langchain-1.2.15/langchain/agents/middleware/types.py`) — 44 inbound connections
2. **factory.py** (`langchain-1.2.15/langchain/agents/factory.py`) — 37 inbound connections
3. **model.py** (`langchain-1.2.15/tests/unit_tests/agents/model.py`) — 25 inbound connections
4. **__init__.py** (`langchain-1.2.15/langchain/agents/__init__.py`) — 23 inbound connections
5. **__init__.py** (`langchain-1.2.15/langchain/tools/__init__.py`) — 11 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **shell_tool.py** (`langchain-1.2.15/langchain/agents/middleware/shell_tool.py`) — 28 outbound dependencies
2. **factory.py** (`langchain-1.2.15/langchain/agents/factory.py`) — 22 outbound dependencies
3. **test_summarization.py** (`langchain-1.2.15/tests/unit_tests/agents/middleware/implementations/test_summarization.py`) — 20 outbound dependencies
4. **test_response_format.py** (`langchain-1.2.15/tests/unit_tests/agents/test_response_format.py`) — 20 outbound dependencies
5. **test_framework.py** (`langchain-1.2.15/tests/unit_tests/agents/middleware/core/test_framework.py`) — 19 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `create_agent` **(Many-Argument Workhorses)** (@ `langchain-1.2.15/langchain/agents/factory.py`) -> Impact: **633.5** | LOC: 973
- `__init__` **(Many-Argument Workhorses)** (@ `langchain-1.2.15/langchain/agents/middleware/summarization.py`) -> Impact: **57.5** | LOC: 130
- `before_model` **(Many-Argument Workhorses)** (@ `langchain-1.2.15/langchain/agents/middleware/pii.py`) -> Impact: **44.6** | LOC: 93
- `apply` **(Many-Argument Workhorses)** (@ `langchain-1.2.15/langchain/agents/middleware/context_editing.py`) -> Impact: **41.9** | LOC: 77
- `_get_bound_model` **(Many-Argument Workhorses)** (@ `langchain-1.2.15/langchain/agents/factory.py`) -> Impact: **41.8** | LOC: 128
- `after_model` **(Many-Argument Workhorses)** (@ `langchain-1.2.15/langchain/agents/middleware/tool_call_limit.py`) -> Impact: **40.9** | LOC: 138
- `before_agent` **(Many-Argument Workhorses)** (@ `langchain-1.2.15/langchain/agents/middleware/types.py`) -> Impact: **38.0** | LOC: 172
- `init_chat_model` **(Many-Argument Workhorses)** (@ `langchain-1.2.15/langchain/chat_models/base.py`) -> Impact: **36.9** | LOC: 281
  * *Intent:* # FOR CONTRIBUTORS: If adding support for a new provider, please append the provider # name to the supported list in the docstring below. Do *not* cha...
- `_apply_mask_strategy` **(Stateful Encapsulated Methods)** (@ `langchain-1.2.15/langchain/agents/middleware/_redaction.py`) -> Impact: **36.8** | LOC: 44
- `before_model` **(Many-Argument Workhorses)** (@ `langchain-1.2.15/langchain/agents/middleware/types.py`) -> Impact: **36.8** | LOC: 149

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `langchain-1.2.15/tests/unit_tests/agents/middleware/implementations` | 17 | 4847.3 | 37.05% | 0.0% |
| `langchain-1.2.15/langchain/agents/middleware` | 19 | 4664.8 | 38.76% | 15.21% |
| `langchain-1.2.15/tests/unit_tests/agents/middleware/core` | 12 | 4549.1 | 35.71% | 0.0% |
| `langchain-1.2.15/tests/unit_tests/agents` | 25 | 2378.1 | 10.28% | 0.0% |
| `langchain-1.2.15/langchain/agents` | 3 | 2022.28 | 35.71% | 3.73% |
| `langchain-1.2.15/langchain/chat_models` | 2 | 490.12 | 22.59% | 4.1% |
| `langchain-1.2.15/tests/unit_tests/agents/middleware_typing` | 4 | 322.2 | 10.96% | 0.0% |
| `langchain-1.2.15/tests/unit_tests` | 6 | 211.54 | 7.99% | 0.0% |
| `langchain-1.2.15/langchain/embeddings` | 2 | 106.62 | 15.95% | 0.0% |
| `langchain-1.2.15/tests/integration_tests/agents/middleware` | 2 | 95.48 | 16.02% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `langchain-1.2.15/langchain/agents/middleware/todo.py` -> **99.821%** Exposure
- `langchain-1.2.15/langchain/agents/middleware/context_editing.py` -> **94.6665%** Exposure
- `langchain-1.2.15/langchain/agents/middleware/types.py` -> **81.1826%** Exposure
- `langchain-1.2.15/langchain/agents/middleware/__init__.py` -> **13.2964%** Exposure
- `langchain-1.2.15/langchain/agents/factory.py` -> **11.1966%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `langchain-1.2.15/langchain/agents/factory.py` -> **100.0%** Exposure
- `langchain-1.2.15/langchain/agents/middleware/_execution.py` -> **100.0%** Exposure
- `langchain-1.2.15/langchain/agents/middleware/_redaction.py` -> **100.0%** Exposure
- `langchain-1.2.15/langchain/agents/middleware/_retry.py` -> **100.0%** Exposure
- `langchain-1.2.15/langchain/agents/middleware/context_editing.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `langchain-1.2.15/tests/unit_tests/agents/middleware/core/test_wrap_model_call.py` -> **46** Orphaned Functions | **18** Duplicates
- `langchain-1.2.15/tests/unit_tests/agents/middleware/implementations/test_pii.py` -> **53** Orphaned Functions | **2** Duplicates
- `langchain-1.2.15/tests/unit_tests/agents/middleware/implementations/test_summarization.py` -> **34** Orphaned Functions | **20** Duplicates
- `langchain-1.2.15/tests/unit_tests/agents/middleware/core/test_framework.py` -> **25** Orphaned Functions | **26** Duplicates
- `langchain-1.2.15/tests/unit_tests/agents/middleware/core/test_decorators.py` -> **30** Orphaned Functions | **8** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `langchain-1.2.15/tests/unit_tests/agents/test_create_agent_tool_validation.py` -> **98.2321%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `843` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `langchain-1.2.15/langchain/agents/factory.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.11)
- **Top Global Matches:** file_cluster_5: 10.11, file_cluster_4: 11.415, file_cluster_12: 11.621
- **Magnitude:** 1798.2 | **LOC:** 1870 | **CtrlFlow:** 22.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **37** in-repo importer(s); it depends on **22**; blast radius 54.571; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (88.4%), Guard Balance (formerly Safety Score) (76.5%), Complexity Load (formerly Cognitive Load) (61.5%)
- **Documentation Coverage:** 78.481% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_agent` **(Many-Argument Workhorses)** (Impact: 633.5)
  * `_get_bound_model` **(Many-Argument Workhorses)** (Impact: 41.8)
  * `_handle_model_output` **(Many-Argument Workhorses)** (Impact: 32.9)
  * `_make_model_to_tools_edge` **(Many-Argument Workhorses)** (Impact: 24.9)
  * `_supports_provider_strategy` **(Stateful Encapsulated Methods)** (Impact: 24.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 180 instances
* *Async & Concurrency (weighted view):* 60
* *State Mutation (weighted view):* 563
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 220`, Structural Keywords (return/def/void/export) `structural_boundaries: 218`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 78`, State Mutation `state_mutation: 203`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 15`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Documentation Blocks `doc: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 54.571
  * `Betweenness (structural):` 0.006819 | `Closeness (structural):` 0.304078
  * `Imports (Out-Degree: 4):` __future__, collections.abc, dataclasses, itertools, langchain.agents.middleware.types, langchain.agents.structured_output, langchain.chat_models, langchain_core.language_models.chat_models...
  * `Imported By (In-Degree: 37):` (Excluded from Brief to save tokens)

### `langchain-1.2.15/tests/unit_tests/agents/middleware/core/test_wrap_model_call.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 5.907)
- **Top Global Matches:** file_cluster_5: 5.907, file_cluster_12: 8.784, file_cluster_7: 9.607
- **Magnitude:** 1014.08 | **LOC:** 1601 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 4.253; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (94.9%), Guard Balance (formerly Safety Score) (58.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (44.0%)
- **Documentation Coverage:** 61.039% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_decorator_complex_retry_logic` **(Stateful Encapsulated Methods)** (Impact: 7.9)
    * *Intent:* """Test decorator with complex retry logic and backoff."""
  * `test_retry_with_state_tracking` **(Stateful Encapsulated Methods)** (Impact: 7.8)
    * *Intent:* """Test middleware that tracks retry count in state."""
  * `test_max_attempts_limit` **(Stateful Encapsulated Methods)** (Impact: 7.2)
    * *Intent:* """Test that middleware controls termination via retry limits."""
  * `test_cache_short_circuit` **(Defensive Guards)** (Impact: 7.1)
    * *Intent:* """Test middleware that short-circuits with cached response."""
  * `wrap_model_call` **(Defensive Guards)** (Impact: 6.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 31 instances
* *Async & Concurrency (weighted view):* 75
* *State Mutation (weighted view):* 338
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 401`, Calls & Signatures With Arguments `args: 128`, Function Declarations `func_start: 128`, Class / Struct Declarations `class_start: 68`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 62`, State Mutation `state_mutation: 276`, Duplicated Logic `duplicate_logic: 18`, Unreferenced Definitions `unreferenced_by_name: 46`
* *Architecture:* Public / Exported Surface `api: 171`, Async & Concurrency `concurrency: 20`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 105`, Documentation Blocks `doc: 61`, Test Assertions `test: 54`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.253
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` collections.abc, langchain.agents, langchain.agents.middleware.types, langchain_core.callbacks, langchain_core.language_models.chat_models, langchain_core.language_models.fake_chat_models, langchain_core.messages, langchain_core.outputs...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `langchain-1.2.15/langchain/agents/middleware/types.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.954)
- **Top Global Matches:** file_cluster_5: 7.954, file_cluster_7: 10.42, file_cluster_14: 11.012
- **Magnitude:** 813.48 | **LOC:** 2053 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **44** in-repo importer(s); it depends on **17**; blast radius 101.339; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Connectivity (formerly Api Exposure) (88.1%), Concurrency Surface (formerly Concurrency) (83.5%), Debt Markers (formerly Tech Debt) (81.2%)
- **Documentation Coverage:** 88.3721% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `before_agent` **(Many-Argument Workhorses)** (Impact: 38.0)
  * `before_model` **(Many-Argument Workhorses)** (Impact: 36.8)
  * `after_agent` **(Many-Argument Workhorses)** (Impact: 36.3)
  * `after_model` **(Many-Argument Workhorses)** (Impact: 36.2)
  * `wrap_model_call` **(Many-Argument Workhorses)** (Impact: 27.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 53 instances
* *Async & Concurrency (weighted view):* 38
* *State Mutation (weighted view):* 179
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 202`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 115`, State Mutation `state_mutation: 73`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 69`, Async & Concurrency `concurrency: 23`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 57`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 101.339
  * `Betweenness (structural):` 0.002213 | `Closeness (structural):` 0.388266
  * `Imports (Out-Degree: 1):` __future__, collections.abc, dataclasses, inspect, langchain.agents.structured_output, langchain_core.language_models.chat_models, langchain_core.messages, langchain_core.tools...
  * `Imported By (In-Degree: 44):` (Excluded from Brief to save tokens)

### `langchain-1.2.15/tests/unit_tests/agents/middleware/core/test_framework.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.416)
- **Top Global Matches:** file_cluster_5: 8.416, file_cluster_7: 9.981, file_cluster_14: 10.906
- **Magnitude:** 770.18 | **LOC:** 1042 | **CtrlFlow:** 3.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 4.253; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (68.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 75.3846% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_hook_execution` **(Generic / Templated Code)** (Impact: 20.8)
    * *Intent:* """Test that agent hooks are called in both sync and async modes."""
  * `test_hook_with_class_inheritance` **(Generic / Templated Code)** (Impact: 18.2)
    * *Intent:* """Test agent hooks using class inheritance in both sync and async modes."""
  * `test_execution_order` **(Defensive Guards)** (Impact: 10.3)
    * *Intent:* """Test that before_agent executes before after_agent in both sync and async modes."""
  * `test_tools_to_model_edge_with_structured_and_regular_tool_calls` **(Defensive Guards)** (Impact: 8.8)
    * *Intent:* """Test tools to model edge with structured and regular tool calls. Test that when there are both st...
  * `test_create_agent_invoke` **(Many-Argument Workhorses)** (Impact: 6.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 28 instances
* *Amplified Cascading Flux:* 18 instances
* *Async & Concurrency (weighted view):* 185
* *State Mutation (weighted view):* 158
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 276`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 98`, Class / Struct Declarations `class_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 114`, State Mutation `state_mutation: 122`, Duplicated Logic `duplicate_logic: 26`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* Public / Exported Surface `api: 126`, Async & Concurrency `concurrency: 45`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 63`, Documentation Blocks `doc: 28`, Test Assertions `test: 31`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.253
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` collections.abc, langchain.agents.factory, langchain.agents.middleware.types, langchain.agents.structured_output, langchain.tools, langchain_core.language_models, langchain_core.messages, langchain_core.tools...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `langchain-1.2.15/langchain/agents/middleware/shell_tool.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.703)
- **Top Global Matches:** file_cluster_5: 6.703, file_cluster_12: 7.36, file_cluster_7: 9.636
- **Magnitude:** 631.54 | **LOC:** 883 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **28**; blast radius 10.972; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (87.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.0%)
- **Documentation Coverage:** 69.0476% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_collect_output` **(Many-Argument Workhorses)** (Impact: 33.4)
  * `_run_shell_tool` **(Many-Argument Workhorses)** (Impact: 29.3)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 27.4)
  * `_collect_output_after_exit` **(Many-Argument Workhorses)** (Impact: 22.7)
    * *Intent:* """Collect output after the shell exited unexpectedly. Called when a `BrokenPipeError` occurs while ...
  * `_drain_remaining_stderr` **(Stateful Encapsulated Methods)** (Impact: 14.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 89 instances
* *Async & Concurrency (weighted view):* 34
* *State Mutation (weighted view):* 301
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 73`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 123`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 23`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.972
  * `Betweenness (structural):` 0.00168 | `Closeness (structural):` 0.040164
  * `Imports (Out-Degree: 5):` __future__, collections.abc, contextlib, dataclasses, langchain.agents.middleware._execution, langchain.agents.middleware._redaction, langchain.agents.middleware.types, langchain.tools...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `langchain-1.2.15/tests/unit_tests/agents/middleware/implementations/test_summarization.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.306)
- **Top Global Matches:** file_cluster_5: 6.306, file_cluster_12: 8.407, file_cluster_7: 9.74
- **Magnitude:** 555.36 | **LOC:** 1290 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 4.253; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (61.3%), Guard Balance (formerly Safety Score) (52.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (48.7%)
- **Documentation Coverage:** 54.0323% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_summarization_middleware_profile_inference_triggers_summary` **(Defensive Guards)** (Impact: 10.2)
    * *Intent:* """Ensure automatic profile inference triggers summarization when limits are exceeded."""
  * `test_summarization_middleware_keep_messages` **(Defensive Guards)** (Impact: 7.5)
    * *Intent:* """Test SummarizationMiddleware with keep parameter specifying messages."""
  * `test_summarization_middleware_profile_edge_cases` **(Encapsulated Accessors)** (Impact: 6.5)
    * *Intent:* """Test profile retrieval with various edge cases."""
  * `test_summarization_middleware_full_workflow` **(Defensive Guards)** (Impact: 6.1)
    * *Intent:* """Test SummarizationMiddleware complete summarization workflow."""
  * `test_summarization_middleware_full_workflow_async` **(Stateful Encapsulated Methods)** (Impact: 6.0)
    * *Intent:* """Test SummarizationMiddleware complete summarization workflow."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 46 instances
* *Async & Concurrency (weighted view):* 29
* *State Mutation (weighted view):* 243
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 299`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, State Mutation `state_mutation: 151`, Duplicated Logic `duplicate_logic: 20`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* Public / Exported Surface `api: 60`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 127`, Documentation Blocks `doc: 32`, Test Assertions `test: 48`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.253
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` collections.abc, langchain.agents, langchain.agents.middleware.summarization, langchain.chat_models, langchain_core.callbacks, langchain_core.language_models, langchain_core.language_models.base, langchain_core.language_models.chat_models...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `langchain-1.2.15/tests/unit_tests/agents/middleware/core/test_wrap_model_call_state_update.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.812)
- **Top Global Matches:** file_cluster_0: 7.812, file_cluster_12: 8.656, file_cluster_5: 8.798
- **Magnitude:** 548.12 | **LOC:** 918 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 4.253; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (51.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.4%)
- **Documentation Coverage:** 55.7377% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_async_inner_command_retry_safe` **(Generic / Templated Code)** (Impact: 5.1)
    * *Intent:* """Async: when outer retries, only last inner command is used."""
  * `test_non_reducer_key_conflict_raises` **(Compute Cores)** (Impact: 4.3)
    * *Intent:* """Multiple Commands setting the same non-reducer key raises. LastValue channels (like custom_key) c...
  * `test_outer_command_messages_added_alongside_model` **(Defensive Guards)** (Impact: 4.1)
    * *Intent:* """Outer middleware's command messages are added alongside model messages."""
  * `test_inner_command_propagated_through_composition` **(Defensive Guards)** (Impact: 4.0)
    * *Intent:* """Inner middleware's ExtendedModelResponse command is propagated. When inner middleware returns Ext...
  * `test_inner_state_preserved_when_outer_has_no_conflict` **(Generic / Templated Code)** (Impact: 3.7)
    * *Intent:* """Inner's command keys are preserved when outer doesn't conflict."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 119
* *State Mutation (weighted view):* 140
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 241`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 47`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 138`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* Public / Exported Surface `api: 108`, Async & Concurrency `concurrency: 39`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 56`, Documentation Blocks `doc: 37`, Test Assertions `test: 36`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.253
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` collections.abc, langchain.agents, langchain.agents.middleware.types, langchain_core.language_models.fake_chat_models, langchain_core.messages, langgraph.errors, langgraph.types, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `langchain-1.2.15/tests/unit_tests/agents/middleware/core/test_decorators.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.275)
- **Top Global Matches:** file_cluster_5: 9.275, file_cluster_14: 10.045, file_cluster_7: 10.314
- **Magnitude:** 514.94 | **LOC:** 823 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 4.253; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (53.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 60.6742% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_async_middleware_with_can_jump_to_graph_snapshot` **(Annotated & Test Methods)** (Impact: 7.6)
    * *Intent:* """Test async middleware with can_jump_to graph snapshot. Test that async middleware with `can_jump_...
  * `before_model` **(Generic / Templated Code)** (Impact: 4.3)
  * `conditional_before` **(Generic / Templated Code)** (Impact: 4.3)
  * `conditional_after` **(Generic / Templated Code)** (Impact: 4.3)
  * `async_conditional_before` **(Generic / Templated Code)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 135
* *State Mutation (weighted view):* 82
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 273`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 85`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 109`, State Mutation `state_mutation: 70`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* Public / Exported Surface `api: 90`, Async & Concurrency `concurrency: 40`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 106`, Documentation Blocks `doc: 33`, Test Assertions `test: 33`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.253
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` collections.abc, langchain.agents.factory, langchain.agents.middleware.types, langchain_core.messages, langchain_core.tools, langgraph.prebuilt.tool_node, langgraph.runtime, langgraph.types...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `langchain-1.2.15/langchain/agents/middleware/summarization.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.05)
- **Top Global Matches:** file_cluster_5: 9.05, file_cluster_12: 10.142, file_cluster_4: 10.739
- **Magnitude:** 483.92 | **LOC:** 659 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 5.368; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (88.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.3%)
- **Documentation Coverage:** 42.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 57.5)
  * `_should_summarize` **(Stateful Encapsulated Methods)** (Impact: 29.4)
    * *Intent:* """Determine whether summarization should run for the current token usage."""
  * `_find_token_based_cutoff` **(Stateful Encapsulated Methods)** (Impact: 28.4)
    * *Intent:* """Find cutoff index based on target token retention."""
  * `_find_safe_cutoff_point` **(Stateful Encapsulated Methods)** (Impact: 22.5)
    * *Intent:* """Find a safe cutoff point that doesn't split AI/Tool message pairs. If the message at `cutoff_inde...
  * `_should_summarize_based_on_reported_tokens` **(Stateful Encapsulated Methods)** (Impact: 18.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 70 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 226
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 86`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 23`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.368
  * `Betweenness (structural):` 0.000158 | `Closeness (structural):` 0.025615
  * `Imports (Out-Degree: 3):` collections.abc, functools, langchain.agents.middleware.types, langchain.chat_models, langchain_core.messages, langchain_core.messages.human, langchain_core.messages.utils, langgraph.graph.message...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `langchain-1.2.15/tests/unit_tests/agents/middleware/implementations/test_tool_retry.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.295)
- **Top Global Matches:** file_cluster_12: 6.295, file_cluster_15: 8.472, file_cluster_13: 8.906
- **Magnitude:** 480.48 | **LOC:** 1012 | **CtrlFlow:** 7.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 4.253; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (95.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.4%), Complexity Load (formerly Cognitive Load) (33.4%)
- **Documentation Coverage:** 6.5217% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_tool_retry_specific_exceptions` **(I/O & Config Routines)** (Impact: 9.8)
    * *Intent:* """Test ToolRetryMiddlewareonly retries specific exception types."""
  * `test_tool_retry_specific_tools_only` **(Defensive Guards)** (Impact: 9.2)
    * *Intent:* """Test ToolRetryMiddlewareonly applies to specific tools."""
  * `test_tool_retry_specific_tools_with_base_tool` **(Defensive Guards)** (Impact: 9.2)
    * *Intent:* """Test ToolRetryMiddleware accepts BaseTool instances for filtering."""
  * `test_tool_retry_custom_exception_filter` **(I/O & Config Routines)** (Impact: 8.2)
    * *Intent:* """Test ToolRetryMiddlewarewith custom exception filter function."""
  * `test_tool_retry_multiple_middleware_composition` **(Defensive Guards)** (Impact: 7.2)
    * *Intent:* """Test ToolRetryMiddlewarecomposes correctly with other middleware."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 36 instances
* *Async & Concurrency (weighted view):* 48
* *State Mutation (weighted view):* 208
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 185`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 136`, Duplicated Logic `duplicate_logic: 5`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* Public / Exported Surface `api: 46`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 103`, Documentation Blocks `doc: 47`, Test Assertions `test: 42`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.253
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` collections.abc, langchain.agents.factory, langchain.agents.middleware._retry, langchain.agents.middleware.tool_retry, langchain.agents.middleware.types, langchain_core.messages, langchain_core.tools, langgraph.checkpoint.memory...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `langchain-1.2.15/tests/unit_tests/agents/middleware/implementations/test_shell_tool.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.317)
- **Top Global Matches:** file_cluster_12: 7.317, file_cluster_7: 7.834, file_cluster_5: 8.188
- **Magnitude:** 476.86 | **LOC:** 549 | **CtrlFlow:** 4.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 4.253; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (80.3%), Guard Balance (formerly Safety Score) (71.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (40.6%)
- **Documentation Coverage:** 37.037% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_shell_middleware_resumable_after_interrupt` **(Defensive Guards)** (Impact: 6.9)
    * *Intent:* """Test that shell middleware is resumable after an interrupt. This test simulates a scenario where:...
  * `test_nonzero_exit_code_returns_error` **(Defensive Guards)** (Impact: 4.0)
    * *Intent:* """Test that non-zero exit codes are marked as errors."""
  * `test_executes_command_and_persists_state` **(Defensive Guards)** (Impact: 3.9)
  * `test_restart_resets_session_environment` **(Defensive Guards)** (Impact: 3.9)
  * `test_redaction_policy_applies` **(Defensive Guards)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 93 instances
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 336
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 150`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* Public / Exported Surface `api: 27`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 64`, Documentation Blocks `doc: 18`, Test Assertions `test: 34`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.253
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, gc, langchain.agents.middleware.shell_tool, langchain_core.messages, langchain_core.tools.base, langgraph.runtime, pathlib, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `langchain-1.2.15/langchain/chat_models/base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.55)
- **Top Global Matches:** file_cluster_5: 7.55, file_cluster_7: 10.616, file_cluster_12: 11.107
- **Magnitude:** 476.56 | **LOC:** 1008 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **16**; blast radius 46.106; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Concurrency Surface (formerly Concurrency) (80.6%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 92.1875% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init_chat_model` **(Many-Argument Workhorses)** (Impact: 36.9)
    * *Intent:* # FOR CONTRIBUTORS: If adding support for a new provider, please append the provider # name to the s...
  * `abatch_as_completed` **(Many-Argument Workhorses)** (Impact: 23.6)
  * `_attempt_infer_model_provider` **(Compute Cores)** (Impact: 21.6)
    * *Intent:* """Attempt to infer model provider from model name. Args: model_name: The name of the model to infer...
  * `batch_as_completed` **(Many-Argument Workhorses)** (Impact: 18.5)
  * `with_config` **(Many-Argument Workhorses)** (Impact: 17.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 40 instances
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 66`, State Mutation `state_mutation: 51`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 24`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 46.106
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.216267
  * `Imports (Out-Degree: 0):` __future__, collections.abc, functools, importlib, langchain_core.language_models, langchain_core.messages, langchain_core.prompt_values, langchain_core.runnables...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `langchain-1.2.15/tests/unit_tests/agents/test_injected_runtime_create_agent.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.938)
- **Top Global Matches:** file_cluster_5: 6.938, file_cluster_12: 7.462, file_cluster_7: 7.941
- **Magnitude:** 436.92 | **LOC:** 845 | **CtrlFlow:** 5.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 4.253; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.6%), Complexity Load (formerly Cognitive Load) (23.2%)
- **Documentation Coverage:** 10.8108% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_combined_injected_state_runtime_store_async` **(Defensive Guards)** (Impact: 10.0)
    * *Intent:* """Test that all injection mechanisms work together in async execution. This async version verifies ...
  * `test_combined_injected_state_runtime_store` **(Defensive Guards)** (Impact: 8.9)
    * *Intent:* """Test that all injection mechanisms work together in create_agent. This test verifies that a tool ...
  * `test_tool_runtime_error_handling` **(Defensive Guards)** (Impact: 8.4)
    * *Intent:* """Test error handling with ToolRuntime injection."""
  * `test_tool_runtime_parallel_execution` **(Defensive Guards)** (Impact: 7.3)
    * *Intent:* """Test ToolRuntime injection works with parallel tool execution."""
  * `test_tool_runtime_with_multiple_tools` **(Defensive Guards)** (Impact: 7.2)
    * *Intent:* """Test multiple tools can all access ToolRuntime."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 30 instances
* *Async & Concurrency (weighted view):* 62
* *State Mutation (weighted view):* 178
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 202`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 118`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 42`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 131`, Documentation Blocks `doc: 36`, Test Assertions `test: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.253
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` __future__, langchain.agents, langchain.agents.middleware.types, langchain.tools, langchain_core.messages, langchain_core.tools, langgraph.prebuilt, langgraph.runtime...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `langchain-1.2.15/tests/unit_tests/agents/middleware/core/test_wrap_tool_call.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.084)
- **Top Global Matches:** file_cluster_5: 7.084, file_cluster_7: 8.334, file_cluster_12: 10.007
- **Magnitude:** 427.38 | **LOC:** 868 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 4.253; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (27.5%), Connectivity (formerly Api Exposure) (11.6%)
- **Documentation Coverage:** 53.0612% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_wrap_tool_call_retry_on_error` **(Defensive Guards)** (Impact: 7.9)
    * *Intent:* """Test retry logic with wrap_tool_call decorator on failing tool."""
  * `test_wrap_tool_call_caching_pattern` **(Defensive Guards)** (Impact: 7.8)
    * *Intent:* """Test caching pattern with wrap_tool_call decorator."""
  * `test_wrap_tool_call_inner_short_circuits` **(Annotated & Test Methods)** (Impact: 6.9)
    * *Intent:* """Test composition when inner middleware short-circuits."""
  * `retry_middleware` **(Defensive Guards)** (Impact: 6.5)
  * `test_wrap_tool_call_mixed_passthrough_and_intercepting` **(Annotated & Test Methods)** (Impact: 6.3)
    * *Intent:* """Test composition with mix of pass-through and intercepting handlers."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 192
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 159`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 70`, State Mutation `state_mutation: 128`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Public / Exported Surface `api: 49`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 80`, Documentation Blocks `doc: 24`, Test Assertions `test: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.253
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` collections.abc, langchain.agents.factory, langchain.agents.middleware.types, langchain_core.messages, langchain_core.tools, langgraph.checkpoint.memory, langgraph.types, tests.unit_tests.agents.model...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `langchain-1.2.15/tests/unit_tests/agents/test_system_message.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.218)
- **Top Global Matches:** file_cluster_5: 7.218, file_cluster_7: 7.605, file_cluster_12: 8.238
- **Magnitude:** 426.9 | **LOC:** 1064 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 4.253; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (72.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (11.7%), Complexity Load (formerly Cognitive Load) (9.4%)
- **Documentation Coverage:** 48.2143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_middleware_can_switch_between_formats` **(Defensive Guards)** (Impact: 10.0)
  * `test_setattr_system_prompt_deprecated` **(Defensive Guards)** (Impact: 9.3)
  * `test_create_with_various_system_inputs` **(Defensive Guards)** (Impact: 8.7)
  * `test_system_message_content_variations` **(Defensive Guards)** (Impact: 8.0)
  * `test_override_methods` **(Defensive Guards)** (Impact: 7.2)
    * *Intent:* """Test override() with system_message and system_prompt parameters."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 162
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 214`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 69`, State Mutation `state_mutation: 122`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* Public / Exported Surface `api: 63`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 108`, Documentation Blocks `doc: 57`, Test Assertions `test: 38`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.253
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` collections.abc, dataclasses, langchain.agents.factory, langchain.agents.middleware.types, langchain_core.language_models.fake_chat_models, langchain_core.messages, langgraph.runtime, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `langchain-1.2.15/tests/unit_tests/agents/middleware/implementations/test_tool_call_limit.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.417)
- **Top Global Matches:** file_cluster_12: 7.417, file_cluster_7: 7.906, file_cluster_5: 9.324
- **Magnitude:** 377.18 | **LOC:** 818 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 4.253; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.9%), Complexity Load (formerly Cognitive Load) (46.4%), Connectivity (formerly Api Exposure) (9.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_parallel_tool_calls_with_limit_end_mode` **(Defensive Guards)** (Impact: 16.4)
    * *Intent:* """Test parallel tool calls with a limit of 1 in 'end' mode. When the model proposes 3 tool calls wi...
  * `test_end_behavior_creates_artificial_messages` **(Defensive Guards)** (Impact: 15.1)
    * *Intent:* """Test that 'end' behavior creates an AI message explaining why execution stopped. Verifies that wh...
  * `test_run_limit_with_multiple_human_messages` **(Defensive Guards)** (Impact: 13.7)
    * *Intent:* """Test that run limits reset between invocations. Verifies that when using run_limit, the count res...
  * `test_exit_behavior_continue` **(Defensive Guards)** (Impact: 13.3)
    * *Intent:* """Test that exit_behavior='continue' blocks only the exceeded tool, not others. Verifies that when ...
  * `test_parallel_tool_calls_with_limit_continue_mode` **(Defensive Guards)** (Impact: 12.8)
    * *Intent:* """Test parallel tool calls with a limit of 1 in 'continue' mode. When the model proposes 3 tool cal...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 40 instances
* *State Mutation (weighted view):* 201
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 167`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 121`, Duplicated Logic `duplicate_logic: 9`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 128`, Documentation Blocks `doc: 28`, Test Assertions `test: 25`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.253
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` langchain.agents.factory, langchain.agents.middleware.tool_call_limit, langchain_core.messages, langchain_core.tools, langgraph.checkpoint.memory, pytest, tests.unit_tests.agents.model
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `langchain-1.2.15/tests/unit_tests/agents/middleware/implementations/test_model_retry.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.189)
- **Top Global Matches:** file_cluster_12: 7.189, file_cluster_5: 7.493, file_cluster_7: 8.172
- **Magnitude:** 368.94 | **LOC:** 699 | **CtrlFlow:** 7.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 4.253; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (53.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (46.2%)
- **Documentation Coverage:** 16.0714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_model_retry_custom_exception_filter` **(I/O & Config Routines)** (Impact: 8.8)
    * *Intent:* """Test ModelRetryMiddleware with custom exception filter function."""
  * `_generate` **(Stateful Encapsulated Methods)** (Impact: 6.3)
  * `_generate` **(Stateful Encapsulated Methods)** (Impact: 6.1)
  * `test_model_retry_multiple_middleware_composition` **(Defensive Guards)** (Impact: 4.8)
    * *Intent:* """Test ModelRetryMiddleware composes correctly with other middleware."""
  * `test_model_retry_failing_model_returns_message` **(Defensive Guards)** (Impact: 4.5)
    * *Intent:* """Test ModelRetryMiddleware with failing model returns error message."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 25 instances
* *Async & Concurrency (weighted view):* 72
* *State Mutation (weighted view):* 150
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 129`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 100`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* Public / Exported Surface `api: 30`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 69`, Documentation Blocks `doc: 32`, Test Assertions `test: 33`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.253
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` collections.abc, langchain.agents.factory, langchain.agents.middleware._retry, langchain.agents.middleware.model_retry, langchain.agents.middleware.types, langchain_core.callbacks, langchain_core.messages, langchain_core.outputs...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `langchain-1.2.15/tests/unit_tests/agents/middleware/implementations/test_pii.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.338)
- **Top Global Matches:** file_cluster_7: 7.338, file_cluster_5: 8.183, file_cluster_12: 8.231
- **Magnitude:** 364.76 | **LOC:** 699 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 4.253; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.7%), Complexity Load (formerly Cognitive Load) (42.6%), Connectivity (formerly Api Exposure) (13.0%)
- **Documentation Coverage:** 75.4386% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_custom_callable_detector` **(Defensive Guards)** (Impact: 4.2)
    * *Intent:* # Custom detector function def detect_custom(content: str) -> list[PIIMatch]: matches = [] if "CONFI...
  * `test_custom_callable_detector_with_text_key_hash` **(Defensive Guards)** (Impact: 4.2)
    * *Intent:* """Custom detectors returning 'text' instead of 'value' must work with hash strategy. Regression tes...
  * `test_multiple_pii_middleware_with_create_agent` **(Defensive Guards)** (Impact: 4.1)
    * *Intent:* """Test that multiple PIIMiddleware instances work together in create_agent."""
  * `test_custom_callable_detector_with_text_key_mask` **(Defensive Guards)** (Impact: 3.9)
    * *Intent:* """Custom detectors returning 'text' instead of 'value' must work with mask strategy."""
  * `test_with_agent` **(Type Conversions)** (Impact: 3.6)
    * *Intent:* """Test PIIMiddleware integrated with create_agent."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 165
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 216`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 36`, State Mutation `state_mutation: 149`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 53`
* *Architecture:* Public / Exported Surface `api: 69`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 116`, Documentation Blocks `doc: 27`, Test Assertions `test: 59`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.253
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` langchain.agents, langchain.agents.factory, langchain.agents.middleware.pii, langchain_core.messages, langgraph.runtime, pytest, re, tests.unit_tests.agents.model...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `langchain-1.2.15/tests/unit_tests/agents/middleware/implementations/test_todo.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.107)
- **Top Global Matches:** file_cluster_12: 6.107, file_cluster_7: 8.241, file_cluster_5: 8.823
- **Magnitude:** 349.12 | **LOC:** 847 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 4.253; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.3%), Complexity Load (formerly Cognitive Load) (39.8%)
- **Documentation Coverage:** 36.4865% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_todo_middleware_on_model_call` **(Defensive Guards)** (Impact: 3.5)
  * `test_todo_middleware_custom_system_prompt_and_tool_description` **(Defensive Guards)** (Impact: 3.2)
    * *Intent:* """Test that TodoListMiddleware can be initialized with both custom prompts."""
  * `test_todo_middleware_agent_creation_with_middleware` **(I/O & Config Routines)** (Impact: 3.0)
    * *Intent:* """Test that an agent can be created with the planning middleware."""
  * `test_parallel_write_todos_calls_rejected_async` **(I/O & Config Routines)** (Impact: 3.0)
    * *Intent:* """Test async version - parallel write_todos calls are rejected with error messages."""
  * `test_parallel_write_todos_with_other_tools_async` **(I/O & Config Routines)** (Impact: 3.0)
    * *Intent:* """Test async version - parallel write_todos calls are rejected but other tool calls remain."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 20 instances
* *Async & Concurrency (weighted view):* 120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 38`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 103`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 9`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* Public / Exported Surface `api: 36`, Async & Concurrency `concurrency: 20`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Documentation Blocks `doc: 28`, Test Assertions `test: 31`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.253
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, langchain.agents.factory, langchain.agents.middleware.todo, langchain.agents.middleware.types, langchain_core.language_models.fake_chat_models, langchain_core.messages, langgraph.runtime, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `langchain-1.2.15/langchain/agents/middleware/_redaction.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.104)
- **Top Global Matches:** file_cluster_4: 8.104, file_cluster_5: 9.753, file_cluster_12: 9.891
- **Magnitude:** 334.06 | **LOC:** 455 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 8.476; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 29.6296% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_apply_mask_strategy` **(Stateful Encapsulated Methods)** (Impact: 36.8)
  * `detect_url` **(Compute Cores)** (Impact: 19.9)
    * *Intent:* """Detect URLs in content using regex and stdlib validation. Args: content: The text content to scan...
  * `apply_strategy` **(Many-Argument Workhorses)** (Impact: 13.6)
  * `resolve_detector` **(Stateful Encapsulated Methods)** (Impact: 13.2)
    * *Intent:* """Return a callable detector for the given configuration. Args: pii_type: The PII type name. detect...
  * `_passes_luhn` **(Stateful Encapsulated Methods)** (Impact: 10.6)
    * *Intent:* """Validate credit card number using the Luhn checksum."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 178
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 68`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 8.476
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.039032
  * `Imports (Out-Degree: 0):` __future__, collections.abc, dataclasses, hashlib, ipaddress, operator, re, typing...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `langchain-1.2.15/tests/unit_tests/agents/middleware/implementations/test_tool_emulator.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.192)
- **Top Global Matches:** file_cluster_12: 6.192, file_cluster_5: 7.357, file_cluster_7: 8.438
- **Magnitude:** 333.5 | **LOC:** 624 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 4.253; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (54.6%), Complexity Load (formerly Cognitive Load) (52.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 11.6279% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bind_tools` **(Defensive Guards)** (Impact: 15.8)
  * `test_mixed_emulated_and_real_tools` **(Defensive Guards)** (Impact: 8.9)
    * *Intent:* """Test that some tools can be emulated while others execute normally."""
  * `test_async_mixed_emulated_and_real_tools` **(Defensive Guards)** (Impact: 8.9)
    * *Intent:* """Test that some tools can be emulated while others execute normally in async mode."""
  * `test_non_emulated_tools_execute_normally` **(Defensive Guards)** (Impact: 7.4)
    * *Intent:* """Test that tools not in tools_to_emulate execute normally."""
  * `test_empty_tools_to_emulate_does_nothing` **(Defensive Guards)** (Impact: 7.4)
    * *Intent:* """Test that empty tools_to_emulate list means no emulation occurs."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 18 instances
* *Async & Concurrency (weighted view):* 73
* *State Mutation (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 91`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 26`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Documentation Blocks `doc: 26`, Test Assertions `test: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.253
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` collections.abc, itertools, langchain.agents, langchain.agents.middleware, langchain.messages, langchain_core.language_models, langchain_core.language_models.chat_models, langchain_core.language_models.fake_chat_models...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `langchain-1.2.15/tests/unit_tests/agents/middleware/core/test_dynamic_tools.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 5.726)
- **Top Global Matches:** file_cluster_5: 5.726, file_cluster_7: 9.384, file_cluster_12: 9.939
- **Magnitude:** 322.06 | **LOC:** 410 | **CtrlFlow:** 5.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 4.253; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (69.6%), Complexity Load (formerly Cognitive Load) (53.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 67.7966% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_handle_tool` **(Stateful Encapsulated Methods)** (Impact: 5.6)
    * *Intent:* """Return updated request if this is a dynamic tool, else None."""
  * `test_dynamic_tool_chained_middleware` **(Generic / Templated Code)** (Impact: 4.6)
    * *Intent:* """Test dynamic tools work with multiple middleware in chain."""
  * `wrap_tool_call` **(Generic / Templated Code)** (Impact: 4.4)
  * `awrap_tool_call` **(Generic / Templated Code)** (Impact: 4.4)
  * `wrap_model_call` **(Generic / Templated Code)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 130
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 121`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 38`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 33`, Async & Concurrency `concurrency: 35`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 16`, Test Assertions `test: 19`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.253
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` asyncio, collections.abc, langchain.agents.factory, langchain.agents.middleware.types, langchain_core.messages, langchain_core.tools, langgraph.checkpoint.memory, langgraph.types...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `langchain-1.2.15/langchain/agents/middleware/file_search.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.321)
- **Top Global Matches:** file_cluster_5: 10.321, file_cluster_12: 10.589, file_cluster_9: 11.418
- **Magnitude:** 307.04 | **LOC:** 388 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 8.26; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (35.2%)
- **Documentation Coverage:** 57.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 32.9)
  * `_python_search` **(Many-Argument Workhorses)** (Impact: 24.5)
  * `grep_search` **(Many-Argument Workhorses)** (Impact: 16.1)
  * `_ripgrep_search` **(Many-Argument Workhorses)** (Impact: 16.0)
  * `glob_search` **(Defensive Guards)** (Impact: 14.2)
    * *Intent:* # Create tool instances as closures that capture self """Fast file pattern matching tool that works ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 43 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 138
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 52`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 5`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 12`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.26
  * `Betweenness (structural):` 0.000135 | `Closeness (structural):` 0.025615
  * `Imports (Out-Degree: 1):` __future__, contextlib, datetime, fnmatch, json, langchain.agents.middleware.types, langchain_core.tools, pathlib...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `langchain-1.2.15/tests/unit_tests/agents/middleware/implementations/test_model_fallback.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.492)
- **Top Global Matches:** file_cluster_5: 7.492, file_cluster_12: 9.241, file_cluster_7: 9.625
- **Magnitude:** 279.24 | **LOC:** 427 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 4.253; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (62.5%), Complexity Load (formerly Cognitive Load) (54.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 54.5455% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_model_fallback_middleware_exhausted_with_agent` **(Annotated & Test Methods)** (Impact: 3.9)
    * *Intent:* """Test ModelFallbackMiddleware with agent.invoke when all models fail."""
  * `test_model_fallback_middleware_with_agent` **(Encapsulated Accessors)** (Impact: 3.7)
    * *Intent:* """Test ModelFallbackMiddleware with agent.invoke and fallback models only."""
  * `test_model_request_is_frozen` **(Defensive Guards)** (Impact: 3.1)
    * *Intent:* """Test that ModelRequest raises deprecation warning on direct attribute assignment."""
  * `_generate` **(Stateful Encapsulated Methods)** (Impact: 2.9)
  * `_generate` **(Stateful Encapsulated Methods)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Async & Concurrency (weighted view):* 79
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 85`, Duplicated Logic `duplicate_logic: 14`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 29`, Async & Concurrency `concurrency: 19`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 17`, Test Assertions `test: 20`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.253
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, langchain.agents.factory, langchain.agents.middleware.model_fallback, langchain.agents.middleware.types, langchain_core.callbacks, langchain_core.language_models.chat_models, langchain_core.language_models.fake_chat_models, langchain_core.messages...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `langchain-1.2.15/tests/unit_tests/agents/middleware/core/test_sync_async_wrappers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.772)
- **Top Global Matches:** file_cluster_5: 6.772, file_cluster_7: 8.706, file_cluster_12: 10.243
- **Magnitude:** 278.34 | **LOC:** 491 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 4.253; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (59.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_sync_only_middleware_works_on_sync_path` **(Defensive Guards)** (Impact: 6.0)
    * *Intent:* """Middleware with only sync wrap_tool_call works on sync path."""
  * `test_async_only_middleware_works_on_async_path` **(Defensive Guards)** (Impact: 6.0)
    * *Intent:* """Middleware with only async awrap_tool_call works on async path."""
  * `test_decorator_sync_only_works_both_paths` **(Defensive Guards)** (Impact: 5.9)
    * *Intent:* """Decorator-created sync-only middleware works on both paths."""
  * `test_decorator_async_only_works_async_path` **(Defensive Guards)** (Impact: 5.8)
    * *Intent:* """Decorator-created async-only middleware works on async path."""
  * `test_mixed_middleware_composition_async_path_fails_with_sync_only` **(Generic / Templated Code)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 83
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 53`, Duplicated Logic `duplicate_logic: 14`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 41`, Async & Concurrency `concurrency: 28`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 16`, Test Assertions `test: 19`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.253
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` collections.abc, langchain.agents.factory, langchain.agents.middleware.types, langchain_core.messages, langchain_core.tools, langgraph.checkpoint.memory, langgraph.types, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `langchain-1.2.15/tests/unit_tests/agents/test_create_agent_tool_validation.py` (PYTHON) | Magnitude: 126.5 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 212), Structural Keywords (return/def/void/export) (structural_boundaries: 72), Variable Declarations (core_var_decl: 43), snake_case Names (design_snake_case: 43)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `langchain-1.2.15/tests/unit_tests/agents/middleware/implementations/test_human_in_the_loop.py` (PYTHON) | Magnitude: 216.18 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 561), Structural Keywords (return/def/void/export) (structural_boundaries: 196), Variable Declarations (core_var_decl: 177), snake_case Names (design_snake_case: 177)
- `langchain-1.2.15/tests/unit_tests/agents/memory_assert.py` (PYTHON) | Magnitude: 30.48 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Imports & Includes (import: 10), State Mutation (state_mutation: 6)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `langchain-1.2.15/langchain/agents/factory.py` -> **Severity: 0.682** (Bridge: 0.0068 * Flux: 100.0%)
- `langchain-1.2.15/langchain/agents/middleware/types.py` -> **Severity: 0.221** (Bridge: 0.0022 * Flux: 99.8335%)
- `langchain-1.2.15/langchain/agents/middleware/shell_tool.py` -> **Severity: 0.168** (Bridge: 0.0017 * Flux: 100.0%)
- `langchain-1.2.15/langchain/agents/middleware/__init__.py` -> **Severity: 0.046** (Bridge: 0.0036 * Flux: 13.0108%)
- `langchain-1.2.15/langchain/agents/middleware/tool_retry.py` -> **Severity: 0.033** (Bridge: 0.0003 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `langchain-1.2.15/langchain/agents/middleware/types.py` -> **Severity: 31.061** (Embedded: 0.3883 * Error Risk: 80.0%)
- `langchain-1.2.15/langchain/agents/factory.py` -> **Severity: 23.255** (Embedded: 0.3041 * Error Risk: 76.4781%)
- `langchain-1.2.15/langchain/agents/structured_output.py` -> **Severity: 21.182** (Embedded: 0.2648 * Error Risk: 80.0%)
- `langchain-1.2.15/langchain/chat_models/base.py` -> **Severity: 17.301** (Embedded: 0.2163 * Error Risk: 80.0%)
- `langchain-1.2.15/tests/unit_tests/agents/model.py` -> **Severity: 15.557** (Embedded: 0.2049 * Error Risk: 75.9184%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `langchain-1.2.15/langchain/agents/middleware/types.py` -> **Severity: 8955.54** (Blast Radius: 101.339 * Doc Risk: 88.3721%)
- `langchain-1.2.15/langchain/agents/factory.py` -> **Severity: 4282.787** (Blast Radius: 54.571 * Doc Risk: 78.481%)
- `langchain-1.2.15/langchain/chat_models/base.py` -> **Severity: 4250.397** (Blast Radius: 46.106 * Doc Risk: 92.1875%)
- `langchain-1.2.15/langchain/agents/structured_output.py` -> **Severity: 3841.425** (Blast Radius: 110.441 * Doc Risk: 34.7826%)
- `langchain-1.2.15/tests/unit_tests/agents/model.py` -> **Severity: 2839.1** (Blast Radius: 28.391 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 6496 call pairs -- scoped 33.3%, unique 0.0%, ambiguous 5.8%, external 60.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 6496 | 33.3% | 0.0% | 5.8% | 60.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 90 source files by call graph, 0 headers by include count, 33 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `langchain-1.2.15/langchain/agents/factory.py` | 36 | 337 | 336 |
| `langchain-1.2.15/langchain/agents/middleware/types.py` | 22 (+2 possible) | 111 | 32 |
| `langchain-1.2.15/langchain/chat_models/base.py` | 9 | 22 | 391 |
| `langchain-1.2.15/langchain/agents/structured_output.py` | 8 | 54 | 335 |
| `langchain-1.2.15/langchain/agents/middleware/_redaction.py` | 5 | 32 | 91 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| langchain_core | 72 | 164 | 0 |
| langgraph | 46 | 89 | 0 |
| pytest | 42 | 42 | 0 |
| typing_extensions | 26 | 26 | 0 |
| pydantic | 22 | 24 | 0 |
| syrupy | 4 | 4 | 0 |
| langchain_openai | 3 | 3 | 0 |
| langchain_tests | 2 | 2 | 0 |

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
