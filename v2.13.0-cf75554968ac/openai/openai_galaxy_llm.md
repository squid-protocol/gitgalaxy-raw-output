# ARCHITECTURAL_BRIEF: openai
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
- **Scope:** 1228 analyzed artifact(s), 73398 LOC.
- **Load-bearing artifact:** `openai-2.30.0/src/openai/_models.py` -- 525 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `openai-2.30.0/src/openai/types/responses/__init__.py` -- pulls in 220 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `openai-2.30.0/src/openai/_base_client.py` at magnitude 1524.44 (structural weight, not risk).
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
| Total Artifacts | 1241 |
| Analyzed Artifacts (Scanned) | 1228 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 13 |
| Total LOC | 73398 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 99.0% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5512 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2497 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 61.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 6.5083 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 27 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 1214 | 73306 | 98.9% |
| MARKDOWN | 9 | 0 | 0.7% |
| SHELL | 3 | 26 | 0.2% |
| JSON | 1 | 66 | 0.1% |
| PLAINTEXT | 1 | 0 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 1228 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 58%, Data / Markup / Trivial 25%, Large Core Modules (2) 6%, Many-Argument Workhorses Files 3%, Encapsulated Accessors Files 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1218 | 99.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 10 | 0.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 13*

**Composition by Extension & Reason:**
- `no_extension`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.lock`: 2x Excluded (Unsupported Extension: '.lock')
- `.py`: 1x Excluded (Saturation: Line 44 exceeds 500 chars), 1x Excluded (Saturation: Line 32 exceeds 500 chars)
- `.json`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 1x Excluded (Lexical Monotony: High structural repetition detected in 3861 LOC)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 4.7 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 90.5 | 46.1 | 47.5 | 50.6 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 1.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.9 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 33.3 | 35.5 | 34.1 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 9.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 20.5 | 16.8 | 16.8 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 9.3 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 15.1 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 99.1 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1159 | 137 | 2 | `openai-2.30.0/src/openai/_base_client.py` |
| cleanup | 1193 | 103 | 0 | `openai-2.30.0/tests/api_resources/beta/threads/test_runs.py` |
| guards | 5527 | 696 | 6 | `openai-2.30.0/tests/test_models.py` |
| danger | 2814 | 180 | 5 | `openai-2.30.0/src/openai/_base_client.py` |
| concurrency | 3140 | 140 | 3 | `openai-2.30.0/tests/test_transform.py` |
| connectivity | 7102 | 1131 | 13 | `openai-2.30.0/tests/test_client.py` |
| io | 366 | 50 | 0 | `openai-2.30.0/tests/test_client.py` |
| crypto | 2 | 1 | 0 | `openai-2.30.0/src/openai/resources/webhooks/webhooks.py` |
| ipc | 5 | 1 | 0 | `openai-2.30.0/src/openai/cli/_tools/migrate.py` |
| time | 96 | 13 | 0 | `openai-2.30.0/tests/test_utils/test_datetime_parse.py` |
| serialization | 64 | 17 | 0 | `openai-2.30.0/tests/test_models.py` |
| regex | 9 | 4 | 0 | `openai-2.30.0/src/openai/_utils/_datetime_parse.py` |
| events | 132 | 16 | 0 | `openai-2.30.0/src/openai/_base_client.py` |
| tests | 2919 | 80 | 0 | `openai-2.30.0/tests/test_client.py` |
| docs | 7939 | 855 | 15 | `openai-2.30.0/src/openai/types/responses/response_input_item.py` |
| debt | 271 | 69 | 0 | `openai-2.30.0/tests/test_client.py` |
| mutation | 26157 | 1139 | 44 | `openai-2.30.0/src/openai/resources/responses/responses.py` |
| dead_code | 253 | 39 | 0 | `openai-2.30.0/tests/test_models.py` |
| credential | 1 | 1 | 0 | `openai-2.30.0/tests/api_resources/test_webhooks.py` |
| threat | 2 | 1 | 0 | `openai-2.30.0/tests/test_streaming.py` |
| ml_ai | 265 | 116 | 0 | `openai-2.30.0/tests/lib/chat/test_completions_streaming.py` |
| ui | 2 | 1 | 0 | `openai-2.30.0/examples/realtime/push_to_talk_app.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.1469**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `openai-2.30.0/tests/test_client.py` (Hits: 101)
- `openai-2.30.0/src/openai/lib/_validators.py` (Hits: 27)
- `openai-2.30.0/src/openai/cli/_api/chat/completions.py` (Hits: 16)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **_models.py** (`openai-2.30.0/src/openai/_models.py`) — 525 inbound connections
2. **__init__.py** (`openai-2.30.0/src/openai/_utils/__init__.py`) — 175 inbound connections
3. **_types.py** (`openai-2.30.0/src/openai/_types.py`) — 128 inbound connections
4. **_transform.py** (`openai-2.30.0/src/openai/_utils/_transform.py`) — 127 inbound connections
5. **__init__.py** (`openai-2.30.0/src/openai/__init__.py`) — 90 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **__init__.py** (`openai-2.30.0/src/openai/types/responses/__init__.py`) — 220 outbound dependencies
2. **__init__.py** (`openai-2.30.0/src/openai/types/realtime/__init__.py`) — 155 outbound dependencies
3. **__init__.py** (`openai-2.30.0/src/openai/types/__init__.py`) — 103 outbound dependencies
4. **__init__.py** (`openai-2.30.0/src/openai/types/beta/realtime/__init__.py`) — 71 outbound dependencies
5. **response_stream_event.py** (`openai-2.30.0/src/openai/types/responses/response_stream_event.py`) — 56 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `stream` **(Many-Argument Workhorses)** (@ `openai-2.30.0/src/openai/resources/responses/responses.py`) -> Impact: **105.1** | LOC: 156
- `stream` **(Many-Argument Workhorses)** (@ `openai-2.30.0/src/openai/resources/responses/responses.py`) -> Impact: **104.9** | LOC: 152
- `_emit_sse_event` **(Stateful Encapsulated Methods)** (@ `openai-2.30.0/src/openai/lib/streaming/_assistants.py`) -> Impact: **93.8** | LOC: 144
- `_emit_sse_event` **(Stateful Encapsulated Methods)** (@ `openai-2.30.0/src/openai/lib/streaming/_assistants.py`) -> Impact: **93.8** | LOC: 144
- `__init__` **(Many-Argument Workhorses)** (@ `openai-2.30.0/src/openai/lib/azure.py`) -> Impact: **92.4** | LOC: 105
- `__init__` **(Many-Argument Workhorses)** (@ `openai-2.30.0/src/openai/lib/azure.py`) -> Impact: **92.4** | LOC: 105
- `copy` **(Many-Argument Workhorses)** (@ `openai-2.30.0/src/openai/_client.py`) -> Impact: **78.7** | LOC: 54
- `copy` **(Many-Argument Workhorses)** (@ `openai-2.30.0/src/openai/_client.py`) -> Impact: **78.7** | LOC: 54
- `construct_type` **(Many-Argument Workhorses)** (@ `openai-2.30.0/src/openai/_models.py`) -> Impact: **77.9** | LOC: 118
  * *Intent:* """Loose coercion to the expected type with construction of nested values. If the given value does not match the expected type then it is returned as-...
- `assert_matches_type` **(Defensive Guards)** (@ `openai-2.30.0/tests/utils.py`) -> Impact: **74.0** | LOC: 94
  * *Intent:* # Note: the `path` argument is only used to improve error messages when `--showlocals` is used

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `openai-2.30.0/tests/api_resources` | 18 | 5549.9 | 8.19% | 0.0% |
| `openai-2.30.0/src/openai` | 19 | 5224.2 | 41.16% | 16.35% |
| `openai-2.30.0/src/openai/types/responses` | 220 | 4117.02 | 0.07% | 0.0% |
| `openai-2.30.0/tests` | 17 | 3297.14 | 19.22% | 0.0% |
| `openai-2.30.0/src/openai/types/realtime` | 155 | 2814.34 | 0.0% | 0.0% |
| `openai-2.30.0/src/openai/lib` | 7 | 1836.22 | 47.16% | 2.28% |
| `openai-2.30.0/src/openai/types` | 102 | 1830.82 | 0.04% | 0.0% |
| `openai-2.30.0/src/openai/resources` | 9 | 1688.86 | 10.21% | 7.44% |
| `openai-2.30.0/src/openai/types/beta/realtime` | 71 | 1346.56 | 0.0% | 0.0% |
| `openai-2.30.0/src/openai/resources/vector_stores` | 4 | 1298.4 | 28.54% | 2.24% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `openai-2.30.0/src/openai/pagination.py` -> **100.0%** Exposure
- `openai-2.30.0/src/openai/resources/chat/chat.py` -> **100.0%** Exposure
- `openai-2.30.0/src/openai/resources/fine_tuning/alpha/alpha.py` -> **100.0%** Exposure
- `openai-2.30.0/src/openai/resources/fine_tuning/checkpoints/checkpoints.py` -> **100.0%** Exposure
- `openai-2.30.0/src/openai/resources/beta/chatkit/chatkit.py` -> **99.9938%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `openai-2.30.0/src/openai/_exceptions.py` -> **100.0%** Exposure
- `openai-2.30.0/src/openai/_qs.py` -> **100.0%** Exposure
- `openai-2.30.0/src/openai/_streaming.py` -> **100.0%** Exposure
- `openai-2.30.0/src/openai/_utils/_datetime_parse.py` -> **100.0%** Exposure
- `openai-2.30.0/src/openai/_utils/_path.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `openai-2.30.0/tests/test_models.py` -> **48** Orphaned Functions | **0** Duplicates
- `openai-2.30.0/tests/test_transform.py` -> **28** Orphaned Functions | **0** Duplicates
- `openai-2.30.0/tests/test_client.py` -> **7** Orphaned Functions | **16** Duplicates
- `openai-2.30.0/tests/lib/chat/test_completions_streaming.py` -> **16** Orphaned Functions | **2** Duplicates
- `openai-2.30.0/tests/test_response.py` -> **18** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `openai-2.30.0/tests/api_resources/test_webhooks.py` -> **99.1181%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3009` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `openai-2.30.0/src/openai/_base_client.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.827)
- **Top Global Matches:** file_cluster_5: 6.827, file_cluster_12: 9.492, file_cluster_7: 10.345
- **Magnitude:** 1524.44 | **LOC:** 2164 | **CtrlFlow:** 13.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **61** in-repo importer(s); it depends on **34**; blast radius 10.805; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.0%), Complexity Load (formerly Cognitive Load) (81.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 96.9072% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_build_request` **(Many-Argument Workhorses)** (Impact: 59.1)
  * `request` **(Many-Argument Workhorses)** (Impact: 38.0)
  * `request` **(Many-Argument Workhorses)** (Impact: 35.3)
  * `_process_response` **(Many-Argument Workhorses)** (Impact: 31.6)
  * `_process_response` **(Many-Argument Workhorses)** (Impact: 31.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 129 instances
* *Async & Concurrency (weighted view):* 138
* *State Mutation (weighted view):* 448
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 176`, Structural Keywords (return/def/void/export) `structural_boundaries: 407`, Calls & Signatures With Arguments `args: 120`, Function Declarations `func_start: 120`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 113`, State Mutation `state_mutation: 190`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 7`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 80`, Async & Concurrency `concurrency: 58`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 53`, Documentation Blocks `doc: 16`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.805
  * `Betweenness (structural):` 0.003055 | `Closeness (structural):` 0.210057
  * `Imports (Out-Degree: 15):` ._compat, ._constants, ._exceptions, ._files, ._legacy_response, ._models, ._qs, ._response...
  * `Imported By (In-Degree: 61):` (Excluded from Brief to save tokens)

### `openai-2.30.0/tests/test_client.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.366)
- **Top Global Matches:** file_cluster_12: 7.366, file_cluster_5: 8.632, file_cluster_7: 9.45
- **Magnitude:** 1369.08 | **LOC:** 2210 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **24**; blast radius 0.211; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.4%), Guard Balance (formerly Safety Score) (44.3%)
- **Documentation Coverage:** 97.7186% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_copy_build_request` **(Compute Cores)** (Impact: 22.1)
  * `test_copy_build_request` **(Compute Cores)** (Impact: 22.1)
  * `add_leak` **(Compute Cores)** (Impact: 11.7)
  * `add_leak` **(Compute Cores)** (Impact: 11.7)
  * `test_retries_taken` **(Many-Argument Workhorses)** (Impact: 9.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 54 instances
* *Amplified Cascading Flux:* 45 instances
* *Async & Concurrency (weighted view):* 379
* *State Mutation (weighted view):* 367
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 575`, Calls & Signatures With Arguments `args: 134`, Function Declarations `func_start: 131`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 63`, State Mutation `state_mutation: 277`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 16`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 101`, Public / Exported Surface `api: 160`, Async & Concurrency `concurrency: 109`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 273`, Documentation Blocks `doc: 4`, Test Assertions `test: 209`, Resource Cleanup (close/free/dispose) `cleanup: 73`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.211
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` .utils, __future__, asyncio, dataclasses, gc, httpx, inspect, json...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `openai-2.30.0/src/openai/resources/responses/responses.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.724)
- **Top Global Matches:** file_cluster_0: 8.724, file_cluster_5: 8.918, file_cluster_12: 9.839
- **Magnitude:** 1101.68 | **LOC:** 4072 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **47**; blast radius 0.504; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (66.9%), Concurrency Surface (formerly Concurrency) (66.8%), Connectivity (formerly Api Exposure) (56.3%)
- **Documentation Coverage:** 41.8239% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `stream` **(Many-Argument Workhorses)** (Impact: 105.1)
  * `stream` **(Many-Argument Workhorses)** (Impact: 104.9)
  * `parse` **(Many-Argument Workhorses)** (Impact: 29.7)
  * `parse` **(Many-Argument Workhorses)** (Impact: 29.7)
  * `create` **(Many-Argument Workhorses)** (Impact: 21.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 38 instances
* *Async & Concurrency (weighted view):* 73
* *State Mutation (weighted view):* 166
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 286`, Calls & Signatures With Arguments `args: 88`, Function Declarations `func_start: 87`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 90`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 87`, Async & Concurrency `concurrency: 43`, Imports & Includes `import: 50`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 38`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.504
  * `Betweenness (structural):` 0.132112 | `Closeness (structural):` 0.15767
  * `Imports (Out-Degree: 37):` ..._base_client, ..._client, ..._compat, ..._exceptions, ..._legacy_response, ..._models, ..._resource, ..._response...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `openai-2.30.0/src/openai/resources/beta/threads/runs/runs.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.445)
- **Top Global Matches:** file_cluster_5: 7.445, file_cluster_12: 9.343, file_cluster_0: 10.32
- **Magnitude:** 974.3 | **LOC:** 3150 | **CtrlFlow:** 4.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **26**; blast radius 0.348; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (71.8%), Connectivity (formerly Api Exposure) (68.1%), Concurrency Surface (formerly Concurrency) (65.1%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `stream` **(Many-Argument Workhorses)** (Impact: 28.9)
  * `stream` **(Many-Argument Workhorses)** (Impact: 28.8)
  * `create` **(Many-Argument Workhorses)** (Impact: 28.4)
  * `create` **(Many-Argument Workhorses)** (Impact: 28.4)
  * `create_and_stream` **(Many-Argument Workhorses)** (Impact: 28.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 40 instances
* *Async & Concurrency (weighted view):* 74
* *State Mutation (weighted view):* 153
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 169`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 58`, State Mutation `state_mutation: 73`
* *Architecture:* Public / Exported Surface `api: 65`, Async & Concurrency `concurrency: 29`, Imports & Includes `import: 27`
* *Defense:* Documentation Blocks `doc: 56`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.348
  * `Betweenness (structural):` 0.00571 | `Closeness (structural):` 0.110399
  * `Imports (Out-Degree: 25):` ....._base_client, ....._compat, ....._legacy_response, ....._resource, ....._response, ....._streaming, ....._types, ....._utils...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `openai-2.30.0/src/openai/lib/_validators.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.445)
- **Top Global Matches:** file_cluster_5: 9.445, file_cluster_7: 9.785, file_cluster_12: 10.191
- **Magnitude:** 938.94 | **LOC:** 810 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 0.379; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.5%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (64.7%)
- **Documentation Coverage:** 58.1395% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write_out_file` **(Many-Argument Workhorses)** (Impact: 41.7)
    * *Intent:* """ This function will write out a dataframe to a file, if the user would like to proceed, and also ...
  * `apply_validators` **(Many-Argument Workhorses)** (Impact: 39.0)
  * `read_any_format` **(Many-Argument Workhorses)** (Impact: 37.3)
  * `common_prompt_suffix_validator` **(Compute Cores)** (Impact: 20.3)
    * *Intent:* """ This validator will suggest to add a common suffix to the prompt if one doesn't already exist in...
  * `common_completion_suffix_validator` **(Compute Cores)** (Impact: 18.9)
    * *Intent:* """ This validator will suggest to add a common suffix to the completion if one doesn't already exis...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 160 instances
* *State Mutation (weighted view):* 523
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 121`, Structural Keywords (return/def/void/export) `structural_boundaries: 123`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 61`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 203`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 27`, Public / Exported Surface `api: 44`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 20`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.379
  * `Betweenness (structural):` 2.5e-05 | `Closeness (structural):` 0.001467
  * `Imports (Out-Degree: 1):` .._extras, __future__, os, sys, typing, typing_extensions
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `openai-2.30.0/src/openai/lib/streaming/_assistants.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.827)
- **Top Global Matches:** file_cluster_5: 7.827, file_cluster_12: 8.622, file_cluster_7: 10.682
- **Magnitude:** 870.4 | **LOC:** 1039 | **CtrlFlow:** 26.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **13**; blast radius 0.707; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (68.0%), Guard Balance (formerly Safety Score) (65.8%)
- **Documentation Coverage:** 36.2319% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_emit_sse_event` **(Stateful Encapsulated Methods)** (Impact: 93.8)
  * `_emit_sse_event` **(Stateful Encapsulated Methods)** (Impact: 93.8)
  * `accumulate_delta` **(Defensive Guards)** (Impact: 39.3)
  * `accumulate_event` **(Type Conversions)** (Impact: 14.9)
  * `__text_deltas__` **(Compute Cores)** (Impact: 11.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 54 instances
* *Async & Concurrency (weighted view):* 161
* *State Mutation (weighted view):* 196
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 202`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 88`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 67`, Async & Concurrency `concurrency: 66`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 49`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.707
  * `Betweenness (structural):` 0.019072 | `Closeness (structural):` 0.114041
  * `Imports (Out-Degree: 9):` ..._compat, ..._models, ..._streaming, ..._utils, ...types.beta, ...types.beta.threads, ...types.beta.threads.runs, __future__...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `openai-2.30.0/src/openai/_client.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.365)
- **Top Global Matches:** file_cluster_13: 7.365, file_cluster_0: 8.235, file_cluster_16: 8.698
- **Magnitude:** 856.52 | **LOC:** 1419 | **CtrlFlow:** 8.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **39** in-repo importer(s); it depends on **49**; blast radius 7.196; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.4%), Connectivity (formerly Api Exposure) (88.3%), Guard Balance (formerly Safety Score) (57.8%), Debt Markers (formerly Tech Debt) (55.7%)
- **Documentation Coverage:** 57.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `copy` **(Many-Argument Workhorses)** (Impact: 78.7)
  * `copy` **(Many-Argument Workhorses)** (Impact: 78.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 41.4)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 41.4)
  * `_make_status_error` **(Stateful Encapsulated Methods)** (Impact: 24.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 46 instances
* *Async & Concurrency (weighted view):* 15
* *State Mutation (weighted view):* 149
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 629`, Calls & Signatures With Arguments `args: 146`, Function Declarations `func_start: 146`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 57`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* Public / Exported Surface `api: 141`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 159`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 66`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.196
  * `Betweenness (structural):` 0.522014 | `Closeness (structural):` 0.200902
  * `Imports (Out-Degree: 46):` ._base_client, ._compat, ._exceptions, ._models, ._qs, ._streaming, ._types, ._utils...
  * `Imported By (In-Degree: 39):` (Excluded from Brief to save tokens)

### `openai-2.30.0/tests/api_resources/beta/threads/test_runs.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.925)
- **Top Global Matches:** file_cluster_12: 7.925, file_cluster_7: 8.564, file_cluster_5: 9.789
- **Magnitude:** 732.94 | **LOC:** 1118 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.211; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (85.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.8%), Connectivity (formerly Api Exposure) (12.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_method_create_with_all_params_overload_1` **(Many-Argument Workhorses)** (Impact: 3.7)
  * `test_method_create_with_all_params_overload_2` **(Many-Argument Workhorses)** (Impact: 3.7)
  * `test_method_create_with_all_params_overload_1` **(Compute Cores)** (Impact: 3.7)
  * `test_method_create_with_all_params_overload_2` **(Compute Cores)** (Impact: 3.7)
  * `test_path_params_submit_tool_outputs_overload_2` **(Annotated & Test Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 56 instances
* *Async & Concurrency (weighted view):* 374
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 347`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 89`
* *Architecture:* Public / Exported Surface `api: 76`, Async & Concurrency `concurrency: 94`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 76`, Test Assertions `test: 177`, Resource Cleanup (close/free/dispose) `cleanup: 127`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.211
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` __future__, openai, openai.pagination, openai.types.beta.threads, os, pytest, tests.utils, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `openai-2.30.0/tests/api_resources/test_videos.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.375)
- **Top Global Matches:** file_cluster_7: 9.375, file_cluster_12: 9.54, file_cluster_5: 10.379
- **Magnitude:** 718.62 | **LOC:** 840 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.211; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (50.0%), Guard Balance (formerly Safety Score) (42.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_create_and_poll_method_in_sync` **(Annotated & Test Methods)** (Impact: 4.4)
  * `test_streaming_response_download_content` **(Defensive Guards)** (Impact: 2.6)
  * `test_streaming_response_download_content` **(Defensive Guards)** (Impact: 2.6)
  * `test_raw_response_download_content` **(Annotated & Test Methods)** (Impact: 2.5)
  * `test_method_download_content_with_all_params` **(Defensive Guards)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 55 instances
* *Async & Concurrency (weighted view):* 361
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 296`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 77`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, State Mutation `state_mutation: 95`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 79`, Async & Concurrency `concurrency: 86`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 112`, Test Assertions `test: 101`, Resource Cleanup (close/free/dispose) `cleanup: 30`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.211
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` __future__, httpx, openai, openai._legacy_response, openai._utils, openai.pagination, openai.types, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `openai-2.30.0/tests/api_resources/test_responses.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.364)
- **Top Global Matches:** file_cluster_12: 8.364, file_cluster_7: 9.159, file_cluster_5: 9.955
- **Magnitude:** 611.24 | **LOC:** 828 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.211; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.9%), Guard Balance (formerly Safety Score) (45.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_method_create_with_all_params_overload_2` **(Many-Argument Workhorses)** (Impact: 4.6)
  * `test_parse_method_in_sync` **(Annotated & Test Methods)** (Impact: 4.4)
  * `test_method_create_with_all_params_overload_1` **(Many-Argument Workhorses)** (Impact: 4.2)
  * `test_method_create_with_all_params_overload_1` **(Many-Argument Workhorses)** (Impact: 3.7)
  * `test_method_create_with_all_params_overload_2` **(Many-Argument Workhorses)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 50 instances
* *Async & Concurrency (weighted view):* 325
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 223`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, State Mutation `state_mutation: 69`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 63`, Async & Concurrency `concurrency: 75`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Test Assertions `test: 73`, Resource Cleanup (close/free/dispose) `cleanup: 34`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.211
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` __future__, openai, openai._utils, openai.types.responses, os, pytest, tests.utils, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `openai-2.30.0/src/openai/lib/azure.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.23)
- **Top Global Matches:** file_cluster_4: 9.23, file_cluster_6: 10.933, file_cluster_5: 13.131
- **Magnitude:** 605.08 | **LOC:** 648 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **14**; blast radius 16.437; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (92.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.9%)
- **Documentation Coverage:** 95.6522% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 92.4)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 92.4)
  * `copy` **(Many-Argument Workhorses)** (Impact: 19.7)
  * `copy` **(Many-Argument Workhorses)** (Impact: 19.7)
  * `_configure_realtime` **(Stateful Encapsulated Methods)** (Impact: 17.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 63 instances
* *Async & Concurrency (weighted view):* 31
* *State Mutation (weighted view):* 203
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 77`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.437
  * `Betweenness (structural):` 0.387196 | `Closeness (structural):` 0.238589
  * `Imports (Out-Degree: 9):` .._base_client, .._client, .._compat, .._exceptions, .._models, .._streaming, .._types, .._utils...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `openai-2.30.0/src/openai/_models.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 13.509)
- **Top Global Matches:** file_cluster_5: 13.509, file_cluster_4: 14.344, file_cluster_6: 15.266
- **Magnitude:** 574.34 | **LOC:** 916 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **525** in-repo importer(s); it depends on **14**; blast radius 134.724; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Connectivity (formerly Api Exposure) (73.7%), Complexity Load (formerly Cognitive Load) (68.6%)
- **Documentation Coverage:** 77.9661% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `construct_type` **(Many-Argument Workhorses)** (Impact: 77.9)
    * *Intent:* """Loose coercion to the expected type with construction of nested values. If the given value does n...
  * `model_dump` **(Many-Argument Workhorses)** (Impact: 42.2)
    * *Intent:* # we define aliases for some of the new pydantic v2 methods so # that we can just document these met...
  * `model_dump_json` **(Many-Argument Workhorses)** (Impact: 39.0)
  * `_build_discriminated_union_meta` **(Many-Argument Workhorses)** (Impact: 37.5)
  * `construct` **(Many-Argument Workhorses)** (Impact: 34.9)
    * *Intent:* # Override the 'construct' method in a way that supports recursive parsing without validation. # Bas...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 63 instances
* *State Mutation (weighted view):* 198
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 115`, Structural Keywords (return/def/void/export) `structural_boundaries: 146`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 73`, State Mutation `state_mutation: 72`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 134.724
  * `Betweenness (structural):` 0.338349 | `Closeness (structural):` 0.480708
  * `Imports (Out-Degree: 6):` ._compat, ._constants, ._types, ._utils, __future__, datetime, inspect, os...
  * `Imported By (In-Degree: 525):` (Excluded from Brief to save tokens)

### `openai-2.30.0/src/openai/_response.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.904)
- **Top Global Matches:** file_cluster_5: 8.904, file_cluster_7: 11.621, file_cluster_14: 11.971
- **Magnitude:** 545.1 | **LOC:** 852 | **CtrlFlow:** 13.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **53** in-repo importer(s); it depends on **19**; blast radius 28.428; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.9%), Connectivity (formerly Api Exposure) (90.7%), Guard Balance (formerly Safety Score) (80.0%)
- **Documentation Coverage:** 60.3306% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parse` **(Many-Argument Workhorses)** (Impact: 68.0)
  * `parse` **(Many-Argument Workhorses)** (Impact: 12.7)
    * *Intent:* """Returns the rich python representation of this response's data. For lower-level control, see `.re...
  * `parse` **(Many-Argument Workhorses)** (Impact: 12.6)
    * *Intent:* """Returns the rich python representation of this response's data. For lower-level control, see `.re...
  * `__exit__` **(Generic / Templated Code)** (Impact: 4.9)
  * `__aexit__` **(Generic / Templated Code)** (Impact: 4.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 99
* *State Mutation (weighted view):* 109
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 205`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 73`, State Mutation `state_mutation: 63`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 67`, Async & Concurrency `concurrency: 34`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 39`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 28.428
  * `Betweenness (structural):` 0.035614 | `Closeness (structural):` 0.263445
  * `Imports (Out-Degree: 10):` ._base_client, ._constants, ._exceptions, ._models, ._streaming, ._types, ._utils, __future__...
  * `Imported By (In-Degree: 53):` (Excluded from Brief to save tokens)

### `openai-2.30.0/tests/api_resources/fine_tuning/test_jobs.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.986)
- **Top Global Matches:** file_cluster_7: 7.986, file_cluster_12: 8.297, file_cluster_5: 9.539
- **Magnitude:** 533.3 | **LOC:** 691 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.211; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.1%), Connectivity (formerly Api Exposure) (12.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_method_create_with_all_params` **(Many-Argument Workhorses)** (Impact: 4.2)
  * `test_method_create_with_all_params` **(Many-Argument Workhorses)** (Impact: 3.7)
  * `test_streaming_response_create` **(Defensive Guards)** (Impact: 2.3)
  * `test_streaming_response_retrieve` **(Defensive Guards)** (Impact: 2.3)
  * `test_streaming_response_cancel` **(Defensive Guards)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 41 instances
* *Async & Concurrency (weighted view):* 270
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 211`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, State Mutation `state_mutation: 65`
* *Architecture:* Public / Exported Surface `api: 60`, Async & Concurrency `concurrency: 65`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 70`, Test Assertions `test: 71`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.211
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, openai, openai.pagination, openai.types.fine_tuning, os, pytest, tests.utils, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `openai-2.30.0/tests/api_resources/chat/test_completions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.467)
- **Top Global Matches:** file_cluster_12: 7.467, file_cluster_7: 8.069, file_cluster_5: 9.414
- **Magnitude:** 518.8 | **LOC:** 904 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.211; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.2%), Connectivity (formerly Api Exposure) (11.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_method_create_with_all_params_overload_2` **(Many-Argument Workhorses)** (Impact: 4.7)
  * `test_method_create_with_all_params_overload_1` **(Many-Argument Workhorses)** (Impact: 4.2)
  * `test_method_create_with_all_params_overload_1` **(Many-Argument Workhorses)** (Impact: 3.7)
  * `test_method_create_with_all_params_overload_2` **(Many-Argument Workhorses)** (Impact: 3.7)
  * `test_streaming_response_create_overload_1` **(Defensive Guards)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 41 instances
* *Async & Concurrency (weighted view):* 265
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 188`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, State Mutation `state_mutation: 65`
* *Architecture:* Public / Exported Surface `api: 54`, Async & Concurrency `concurrency: 60`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Test Assertions `test: 61`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.211
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` __future__, openai, openai.pagination, openai.types.chat, os, pydantic, pytest, tests.utils...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `openai-2.30.0/tests/api_resources/beta/test_threads.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.867)
- **Top Global Matches:** file_cluster_12: 7.867, file_cluster_7: 8.376, file_cluster_5: 9.687
- **Magnitude:** 514.64 | **LOC:** 821 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.211; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.4%), Connectivity (formerly Api Exposure) (11.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_method_create_and_run_with_all_params_overload_1` **(Many-Argument Workhorses)** (Impact: 4.5)
  * `test_method_create_and_run_with_all_params_overload_2` **(Many-Argument Workhorses)** (Impact: 4.5)
  * `test_method_create_and_run_with_all_params_overload_1` **(Many-Argument Workhorses)** (Impact: 4.2)
  * `test_method_create_and_run_with_all_params_overload_2` **(Many-Argument Workhorses)** (Impact: 4.2)
  * `test_method_create_with_all_params` **(Annotated & Test Methods)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 40 instances
* *Async & Concurrency (weighted view):* 260
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 233`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 69`
* *Architecture:* Public / Exported Surface `api: 52`, Async & Concurrency `concurrency: 60`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 58`, Test Assertions `test: 109`, Resource Cleanup (close/free/dispose) `cleanup: 74`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.211
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` __future__, openai, openai.types.beta, openai.types.beta.threads, os, pytest, tests.utils, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `openai-2.30.0/tests/api_resources/test_vector_stores.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.004)
- **Top Global Matches:** file_cluster_7: 8.004, file_cluster_12: 8.664, file_cluster_5: 9.638
- **Magnitude:** 506.74 | **LOC:** 556 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.211; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.9%), Connectivity (formerly Api Exposure) (12.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_method_search_with_all_params` **(Annotated & Test Methods)** (Impact: 2.6)
  * `test_method_search_with_all_params` **(Annotated & Test Methods)** (Impact: 2.6)
  * `test_method_create_with_all_params` **(Annotated & Test Methods)** (Impact: 2.4)
  * `test_method_create_with_all_params` **(Annotated & Test Methods)** (Impact: 2.4)
  * `test_streaming_response_retrieve` **(Defensive Guards)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 41 instances
* *Async & Concurrency (weighted view):* 263
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 186`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 69`
* *Architecture:* Public / Exported Surface `api: 54`, Async & Concurrency `concurrency: 58`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Test Assertions `test: 63`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.211
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, openai, openai.pagination, openai.types, os, pytest, tests.utils, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `openai-2.30.0/tests/api_resources/vector_stores/test_files.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.355)
- **Top Global Matches:** file_cluster_12: 8.355, file_cluster_7: 8.585, file_cluster_5: 9.658
- **Magnitude:** 506.24 | **LOC:** 650 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.211; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.9%), Guard Balance (formerly Safety Score) (44.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_upload_and_poll_method_in_sync` **(Annotated & Test Methods)** (Impact: 4.4)
  * `test_create_and_poll_method_in_sync` **(Annotated & Test Methods)** (Impact: 4.3)
  * `test_streaming_response_update` **(Defensive Guards)** (Impact: 2.4)
  * `test_path_params_update` **(Annotated & Test Methods)** (Impact: 2.4)
  * `test_streaming_response_update` **(Defensive Guards)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 38 instances
* *Async & Concurrency (weighted view):* 252
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 206`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 65`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 56`, Async & Concurrency `concurrency: 62`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Test Assertions `test: 79`, Resource Cleanup (close/free/dispose) `cleanup: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.211
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` __future__, openai, openai._utils, openai.pagination, openai.types.vector_stores, os, pytest, tests.utils...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `openai-2.30.0/tests/test_transform.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.142)
- **Top Global Matches:** file_cluster_5: 10.142, file_cluster_14: 11.316, file_cluster_7: 11.484
- **Magnitude:** 502.14 | **LOC:** 461 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.211; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_pydantic_mismatched_types` **(Annotated & Test Methods)** (Impact: 4.6)
  * `test_pydantic_mismatched_object_type` **(Annotated & Test Methods)** (Impact: 4.6)
  * `transform` **(Parameter Forwarders)** (Impact: 4.5)
  * `test_iso8601_format` **(Defensive Guards)** (Impact: 3.6)
  * `test_pydantic_default_field` **(Type Conversions)** (Impact: 2.3)
    * *Intent:* # should be excluded when defaults are used model = ModelWithDefaultField.construct() assert model.w...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 43 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 331
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 206`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 62`, State Mutation `state_mutation: 26`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 59`, Async & Concurrency `concurrency: 116`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 70`, Test Assertions `test: 60`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.211
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` __future__, datetime, io, openai._compat, openai._models, openai._types, openai._utils, pathlib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `openai-2.30.0/src/openai/resources/vector_stores/file_batches.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.218)
- **Top Global Matches:** file_cluster_12: 7.218, file_cluster_15: 8.305, file_cluster_16: 8.46
- **Magnitude:** 497.34 | **LOC:** 870 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **22**; blast radius 0.339; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (62.3%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `upload_and_poll` **(Many-Argument Workhorses)** (Impact: 23.4)
  * `list_files` **(Many-Argument Workhorses)** (Impact: 18.3)
  * `list_files` **(Many-Argument Workhorses)** (Impact: 18.3)
  * `poll` **(Many-Argument Workhorses)** (Impact: 17.5)
  * `poll` **(Many-Argument Workhorses)** (Impact: 17.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 28 instances
* *Async & Concurrency (weighted view):* 125
* *State Mutation (weighted view):* 111
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 55`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 27`, Async & Concurrency `concurrency: 30`, Imports & Includes `import: 22`
* *Defense:* Documentation Blocks `doc: 18`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.339
  * `Betweenness (structural):` 0.002884 | `Closeness (structural):` 0.12988
  * `Imports (Out-Degree: 17):` ..._base_client, ..._compat, ..._legacy_response, ..._resource, ..._response, ..._types, ..._utils, ...pagination...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `openai-2.30.0/src/openai/resources/realtime/realtime.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.03)
- **Top Global Matches:** file_cluster_5: 8.03, file_cluster_12: 8.128, file_cluster_7: 8.7
- **Magnitude:** 491.32 | **LOC:** 1084 | **CtrlFlow:** 4.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **29**; blast radius 0.722; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (72.6%)
- **Documentation Coverage:** 25.3968% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__aenter__` **(Stateful Encapsulated Methods)** (Impact: 14.2)
    * *Intent:* """ 👋 If your application doesn't work well with the context manager approach then you can call this...
  * `__enter__` **(Stateful Encapsulated Methods)** (Impact: 14.2)
    * *Intent:* """ 👋 If your application doesn't work well with the context manager approach then you can call this...
  * `_prepare_url` **(Stateful Encapsulated Methods)** (Impact: 6.2)
  * `_prepare_url` **(Stateful Encapsulated Methods)** (Impact: 6.2)
  * `__aexit__` **(Generic / Templated Code)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 28 instances
* *Async & Concurrency (weighted view):* 76
* *State Mutation (weighted view):* 119
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 218`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 63`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 81`, Async & Concurrency `concurrency: 41`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 42`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.722
  * `Betweenness (structural):` 0.092848 | `Closeness (structural):` 0.157747
  * `Imports (Out-Degree: 20):` ..._base_client, ..._client, ..._compat, ..._exceptions, ..._models, ..._resource, ..._types, ..._utils...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `openai-2.30.0/src/openai/resources/beta/threads/threads.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.099)
- **Top Global Matches:** file_cluster_5: 7.099, file_cluster_12: 9.732, file_cluster_7: 10.504
- **Magnitude:** 485.66 | **LOC:** 1960 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **26**; blast radius 0.34; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (72.3%), Connectivity (formerly Api Exposure) (63.9%), Guard Balance (formerly Safety Score) (58.6%)
- **Documentation Coverage:** 61.9048% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_and_run_stream` **(Many-Argument Workhorses)** (Impact: 22.1)
  * `create_and_run_stream` **(Many-Argument Workhorses)** (Impact: 22.0)
  * `create_and_run` **(Many-Argument Workhorses)** (Impact: 21.9)
  * `create_and_run` **(Many-Argument Workhorses)** (Impact: 21.9)
  * `update` **(Many-Argument Workhorses)** (Impact: 11.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 49
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 44`, State Mutation `state_mutation: 41`
* *Architecture:* Public / Exported Surface `api: 47`, Async & Concurrency `concurrency: 19`, Imports & Includes `import: 27`
* *Defense:* Documentation Blocks `doc: 40`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.34
  * `Betweenness (structural):` 0.036922 | `Closeness (structural):` 0.129906
  * `Imports (Out-Degree: 25):` ...._base_client, ...._compat, ...._legacy_response, ...._resource, ...._response, ...._streaming, ...._types, ...._utils...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `openai-2.30.0/src/openai/resources/vector_stores/files.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.123)
- **Top Global Matches:** file_cluster_15: 7.123, file_cluster_16: 7.411, file_cluster_13: 7.92
- **Magnitude:** 485.08 | **LOC:** 986 | **CtrlFlow:** 8.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **18**; blast radius 0.339; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Mutation Surface (formerly State Flux) (98.6%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (61.8%)
- **Documentation Coverage:** 84.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `poll` **(Many-Argument Workhorses)** (Impact: 31.1)
  * `poll` **(Many-Argument Workhorses)** (Impact: 31.1)
  * `update` **(Many-Argument Workhorses)** (Impact: 14.3)
  * `update` **(Many-Argument Workhorses)** (Impact: 14.3)
  * `list` **(Many-Argument Workhorses)** (Impact: 13.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 24 instances
* *Async & Concurrency (weighted view):* 72
* *State Mutation (weighted view):* 105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 109`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 57`
* *Architecture:* Public / Exported Surface `api: 31`, Async & Concurrency `concurrency: 22`, Imports & Includes `import: 18`
* *Defense:* Documentation Blocks `doc: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.339
  * `Betweenness (structural):` 0.003474 | `Closeness (structural):` 0.12988
  * `Imports (Out-Degree: 17):` ..._base_client, ..._compat, ..._legacy_response, ..._resource, ..._response, ..._types, ..._utils, ...pagination...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `openai-2.30.0/src/openai/resources/videos.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.809)
- **Top Global Matches:** file_cluster_12: 6.809, file_cluster_16: 8.13, file_cluster_15: 8.468
- **Magnitude:** 478.8 | **LOC:** 1276 | **CtrlFlow:** 5.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **21**; blast radius 0.389; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.2%), Mutation Surface (formerly State Flux) (96.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.4%)
- **Documentation Coverage:** 86.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `poll` **(Many-Argument Workhorses)** (Impact: 27.9)
  * `poll` **(Many-Argument Workhorses)** (Impact: 27.9)
  * `download_content` **(Many-Argument Workhorses)** (Impact: 10.7)
  * `download_content` **(Many-Argument Workhorses)** (Impact: 10.6)
  * `create` **(Many-Argument Workhorses)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 70
* *State Mutation (weighted view):* 113
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 85`
* *Architecture:* Public / Exported Surface `api: 35`, Async & Concurrency `concurrency: 30`, Imports & Includes `import: 21`
* *Defense:* Documentation Blocks `doc: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.389
  * `Betweenness (structural):` 0.007173 | `Closeness (structural):` 0.157824
  * `Imports (Out-Degree: 19):` .._base_client, .._compat, .._legacy_response, .._resource, .._response, .._types, .._utils, .._utils._utils...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `openai-2.30.0/src/openai/lib/streaming/chat/_completions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.823)
- **Top Global Matches:** file_cluster_5: 7.823, file_cluster_12: 9.512, file_cluster_4: 10.782
- **Magnitude:** 475.9 | **LOC:** 770 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **20**; blast radius 0.31; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (94.1%), Complexity Load (formerly Cognitive Load) (76.4%), Guard Balance (formerly Safety Score) (67.6%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_accumulate_chunk` **(Many-Argument Workhorses)** (Impact: 63.8)
  * `_build_events` **(Many-Argument Workhorses)** (Impact: 38.5)
  * `_content_done_events` **(Stateful Encapsulated Methods)** (Impact: 25.1)
  * `get_done_events` **(Many-Argument Workhorses)** (Impact: 19.9)
  * `_add_tool_done_event` **(Stateful Encapsulated Methods)** (Impact: 10.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 39 instances
* *Async & Concurrency (weighted view):* 34
* *State Mutation (weighted view):* 159
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 153`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 81`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 19`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 13`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.31
  * `Betweenness (structural):` 0.001856 | `Closeness (structural):` 0.11053
  * `Imports (Out-Degree: 17):` ...._compat, ...._exceptions, ...._models, ...._streaming, ...._types, ...._utils, ....types.chat, ....types.chat.chat_completion...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `openai-2.30.0/src/openai/types/realtime/realtime_client_event.py` (PYTHON) | Magnitude: 17.62 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 28), Imports & Includes (import: 14), Space Indentation (indent_spaces: 14), Variable Declarations (core_var_decl: 2)
- `openai-2.30.0/src/openai/types/responses/response.py` (PYTHON) | Magnitude: 18.28 | Delta: **0.149** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 51), Space Indentation (indent_spaces: 51), Documentation Blocks (doc: 37), Generics & Type Parameters (generics: 30)
- `openai-2.30.0/src/openai/types/realtime/realtime_server_event.py` (PYTHON) | Magnitude: 23.46 | Delta: **0.188** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 102), Space Indentation (indent_spaces: 67), Imports & Includes (import: 47), Documentation Blocks (doc: 16)
- `openai-2.30.0/src/openai/types/realtime/realtime_client_event_param.py` (PYTHON) | Magnitude: 17.56 | Delta: **0.188** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 28), Imports & Includes (import: 14), Space Indentation (indent_spaces: 11), Variable Declarations (core_var_decl: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `openai-2.30.0/tests/api_resources/beta/threads/test_messages.py` (PYTHON) | Magnitude: 447.64 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 500), Variable Declarations (core_var_decl: 222), snake_case Names (design_snake_case: 222), Structural Keywords (return/def/void/export) (structural_boundaries: 220)
- `openai-2.30.0/tests/api_resources/test_evals.py` (PYTHON) | Magnitude: 426.02 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 479), Structural Keywords (return/def/void/export) (structural_boundaries: 155), Variable Declarations (core_var_decl: 134), snake_case Names (design_snake_case: 134)
- `openai-2.30.0/tests/api_resources/evals/test_runs.py` (PYTHON) | Magnitude: 399.02 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 489), Variable Declarations (core_var_decl: 200), snake_case Names (design_snake_case: 200), Structural Keywords (return/def/void/export) (structural_boundaries: 171)
- `openai-2.30.0/tests/api_resources/audio/test_speech.py` (PYTHON) | Magnitude: 75.24 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 110), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Variable Declarations (core_var_decl: 50), snake_case Names (design_snake_case: 50)
- `openai-2.30.0/tests/api_resources/evals/runs/test_output_items.py` (PYTHON) | Magnitude: 169.58 | Delta: **0.137** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 208), Variable Declarations (core_var_decl: 114), snake_case Names (design_snake_case: 114), Structural Keywords (return/def/void/export) (structural_boundaries: 84)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `openai-2.30.0/tests/test_required_args.py` (PYTHON) | Magnitude: 47.92 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Variable Declarations (core_var_decl: 22), Test Assertions (test: 20)
- `openai-2.30.0/src/openai/resources/moderations.py` (PYTHON) | Magnitude: 52.62 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Variable Declarations (core_var_decl: 19), Imports & Includes (import: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `openai-2.30.0/src/openai/_compat.py` (PYTHON) | Magnitude: 131.02 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 124), Structural Keywords (return/def/void/export) (structural_boundaries: 116), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 41), Branches & Conditionals (branch: 30)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `openai-2.30.0/tests/test_websocket_connection_options.py` (PYTHON) | Magnitude: 6.76 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Space Indentation (indent_spaces: 8), Defensive Checks (assert/try/guards) (safety: 4), Calls & Signatures With Arguments (args: 3)
- `openai-2.30.0/src/openai/lib/_realtime.py` (PYTHON) | Magnitude: 57.58 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Variable Declarations (core_var_decl: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 29), snake_case Names (design_snake_case: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `openai-2.30.0/src/openai/types/fine_tuning/checkpoints/__init__.py` (PYTHON) | Magnitude: 14.16 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 23), Imports & Includes (import: 8)
- `openai-2.30.0/src/openai/types/webhooks/unwrap_webhook_event.py` (PYTHON) | Magnitude: 17.78 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 36), Imports & Includes (import: 18), Space Indentation (indent_spaces: 18), Variable Declarations (core_var_decl: 2)
- `openai-2.30.0/src/openai/types/beta/threads/__init__.py` (PYTHON) | Magnitude: 15.86 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 128), Imports & Includes (import: 43)
- `openai-2.30.0/src/openai/types/__init__.py` (PYTHON) | Magnitude: 17.56 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 325), Imports & Includes (import: 103), Space Indentation (indent_spaces: 21)
- `openai-2.30.0/src/openai/types/beta/realtime/__init__.py` (PYTHON) | Magnitude: 16.86 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 212), Imports & Includes (import: 71), Space Indentation (indent_spaces: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `openai-2.30.0/examples/parsing.py` (PYTHON) | Magnitude: 22.5 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Variable Declarations (core_var_decl: 6), snake_case Names (design_snake_case: 6)
- `openai-2.30.0/src/openai/_utils/__init__.py` (PYTHON) | Magnitude: 16.36 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 82), Space Indentation (indent_spaces: 52), Imports & Includes (import: 11)
- `openai-2.30.0/tests/compat/test_tool_param.py` (PYTHON) | Magnitude: 2.32 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Space Indentation (indent_spaces: 4), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `openai-2.30.0/src/openai/_utils/_transform.py` (PYTHON) | Magnitude: 382.7 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 212), Structural Keywords (return/def/void/export) (structural_boundaries: 113), Branches & Conditionals (branch: 61), Variable Declarations (core_var_decl: 51)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `openai-2.30.0/tests/test_utils/test_path.py` (PYTHON) | Magnitude: 9.62 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), Explicit Casts & Conversions (explicit_casts: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Test Assertions (test: 8)
- `openai-2.30.0/tests/test_utils/test_logging.py` (PYTHON) | Magnitude: 26.24 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Defensive Checks (assert/try/guards) (safety: 20), Test Assertions (test: 12)
- `openai-2.30.0/src/openai/resources/beta/realtime/realtime.py` (PYTHON) | Magnitude: 460.34 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 541), Structural Keywords (return/def/void/export) (structural_boundaries: 217), Public / Exported Surface (api: 85), Variable Declarations (core_var_decl: 75)
- `openai-2.30.0/src/openai/resources/realtime/realtime.py` (PYTHON) | Magnitude: 491.32 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 522), Structural Keywords (return/def/void/export) (structural_boundaries: 218), Variable Declarations (core_var_decl: 87), Public / Exported Surface (api: 81)
- `openai-2.30.0/src/openai/resources/conversations/items.py` (PYTHON) | Magnitude: 153.42 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 296), Variable Declarations (core_var_decl: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 75), snake_case Names (design_snake_case: 61)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `openai-2.30.0/tests/lib/test_old_api.py` (PYTHON) | Magnitude: 5.62 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 6), Test Assertions (test: 5), Imports & Includes (import: 3)
- `openai-2.30.0/src/openai/_utils/_typing.py` (PYTHON) | Magnitude: 78.7 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 65), Space Indentation (indent_spaces: 49), Calls & Signatures With Arguments (args: 11), Function Declarations (func_start: 11)
- `openai-2.30.0/src/openai/_utils/_json.py` (PYTHON) | Magnitude: 10.14 | Delta: **0.158** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 17), Space Indentation (indent_spaces: 14), Imports & Includes (import: 6), Variable Declarations (core_var_decl: 5)
- `openai-2.30.0/tests/api_resources/test_videos.py` (PYTHON) | Magnitude: 718.62 | Delta: **0.165** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 668), Structural Keywords (return/def/void/export) (structural_boundaries: 296), Variable Declarations (core_var_decl: 257), snake_case Names (design_snake_case: 256)
- `openai-2.30.0/tests/test_utils/test_typing.py` (PYTHON) | Magnitude: 26.94 | Delta: **0.167** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 30), Variable Declarations (core_var_decl: 22), snake_case Names (design_snake_case: 19)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `openai-2.30.0/src/openai/_client.py` -> **Severity: 51.356** (Bridge: 0.522 * Flux: 98.3802%)
- `openai-2.30.0/src/openai/lib/azure.py` -> **Severity: 38.72** (Bridge: 0.3872 * Flux: 99.9998%)
- `openai-2.30.0/src/openai/_utils/_utils.py` -> **Severity: 38.569** (Bridge: 0.3857 * Flux: 99.9928%)
- `openai-2.30.0/src/openai/_models.py` -> **Severity: 33.835** (Bridge: 0.3383 * Flux: 99.9991%)
- `openai-2.30.0/src/openai/resources/realtime/realtime.py` -> **Severity: 9.259** (Bridge: 0.0928 * Flux: 99.7168%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `openai-2.30.0/src/openai/_models.py` -> **Severity: 38.457** (Embedded: 0.4807 * Error Risk: 80.0%)
- `openai-2.30.0/src/openai/_compat.py` -> **Severity: 27.659** (Embedded: 0.3404 * Error Risk: 81.2435%)
- `openai-2.30.0/src/openai/_utils/_typing.py` -> **Severity: 25.425** (Embedded: 0.3178 * Error Risk: 80.0%)
- `openai-2.30.0/src/openai/_types.py` -> **Severity: 25.41** (Embedded: 0.3699 * Error Risk: 68.6929%)
- `openai-2.30.0/src/openai/_legacy_response.py` -> **Severity: 21.222** (Embedded: 0.2653 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `openai-2.30.0/src/openai/_models.py` -> **Severity: 10503.905** (Blast Radius: 134.724 * Doc Risk: 77.9661%)
- `openai-2.30.0/src/openai/_types.py` -> **Severity: 9200.6** (Blast Radius: 92.006 * Doc Risk: 100.0%)
- `openai-2.30.0/src/openai/_utils/_utils.py` -> **Severity: 4290.157** (Blast Radius: 55.057 * Doc Risk: 77.9221%)
- `openai-2.30.0/src/openai/_compat.py` -> **Severity: 2733.5** (Blast Radius: 27.335 * Doc Risk: 100.0%)
- `openai-2.30.0/src/openai/_utils/_typing.py` -> **Severity: 2536.528** (Blast Radius: 31.002 * Doc Risk: 81.8182%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 116 literal sites + 5 sites through wrappers = 121
- **`panics_and_aborts`:** 530 literal sites + 9 sites through wrappers = 539

- `extract_type_arg` (function, panics_and_aborts, primitive): 9 call sites in 6 files -- `openai-2.30.0/src/openai/_utils/_typing.py`
- `rich_print_str` (function, debug_prints, primitive): 5 call sites in 3 files -- `openai-2.30.0/tests/utils.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 11749 call pairs -- scoped 38.6%, unique 0.0%, ambiguous 29.7%, external 31.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 11744 | 38.6% | 0.0% | 29.7% | 31.7% |
| shell | 5 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 221 source files by call graph, 0 headers by include count, 1007 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `openai-2.30.0/src/openai/_utils/_transform.py` | 126 | 221 | 278 |
| `openai-2.30.0/src/openai/_base_client.py` | 62 (+53 possible) | 402 | 341 |
| `openai-2.30.0/src/openai/_response.py` | 50 | 102 | 126 |
| `openai-2.30.0/src/openai/_utils/_utils.py` | 45 (+4 possible) | 165 | 539 |
| `openai-2.30.0/src/openai/_utils/_path.py` | 37 | 225 | 373 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| typing_extensions | 909 | 909 | 0 |
| httpx | 80 | 81 | 0 |
| pytest | 70 | 70 | 0 |
| pydantic | 57 | 62 | 0 |
| rich | 15 | 15 | 0 |
| respx | 11 | 11 | 0 |
| anyio | 9 | 10 | 0 |
| numpy | 4 | 4 | 0 |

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
