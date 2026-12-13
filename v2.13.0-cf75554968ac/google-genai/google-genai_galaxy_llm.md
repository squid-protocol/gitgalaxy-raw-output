# ARCHITECTURAL_BRIEF: google-genai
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
- **Scope:** 338 analyzed artifact(s), 44010 LOC.
- **Load-bearing artifact:** `google_genai-1.70.0/google/genai/__init__.py` -- 148 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `google_genai-1.70.0/google/genai/_interactions/types/__init__.py` -- pulls in 102 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `google_genai-1.70.0/google/genai/_api_client.py` at magnitude 2442.82 (structural weight, not risk).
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
| Total Artifacts | 356 |
| Analyzed Artifacts (Scanned) | 338 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 18 |
| Total LOC | 44010 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 94.9% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.542 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3837 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 35.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.7439 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 11 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 332 | 44010 | 98.2% |
| PLAINTEXT | 5 | 0 | 1.5% |
| MARKDOWN | 1 | 0 | 0.3% |

## 4.1 SOURCE ENCODINGS
All 338 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 36%, Large Core Modules (2) 23%, Data / Markup / Trivial 18%, Large Core Modules (3) 6%, Parameter Forwarders Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 332 | 98.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 6 | 1.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 18*

**Composition by Extension & Reason:**
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 1900 LOC), 1x Excluded (Machine-Generated Source Code Signature: 395 LOC), 1x Excluded (Machine-Generated Source Code Signature: 610 LOC)
- `no_extension`: 2x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 18.0 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 85.3 | 45.8 | 49.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.9 | 2.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.8 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 86.0 | 19.4 | 10.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 26.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 22.1 | 16.8 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 6.4 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 45.8 | 19.4 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.7 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 331 | 64 | 2 | `google_genai-1.70.0/google/genai/_interactions/_base_client.py` |
| cleanup | 508 | 90 | 5 | `google_genai-1.70.0/google/genai/tests/client/test_retries.py` |
| guards | 4099 | 208 | 29 | `google_genai-1.70.0/google/genai/tests/client/test_client_initialization.py` |
| danger | 1294 | 91 | 8 | `google_genai-1.70.0/google/genai/_interactions/_base_client.py` |
| concurrency | 1763 | 105 | 11 | `google_genai-1.70.0/google/genai/tests/live/test_live.py` |
| connectivity | 2763 | 278 | 22 | `google_genai-1.70.0/google/genai/tests/types/test_types.py` |
| io | 126 | 27 | 0 | `google_genai-1.70.0/google/genai/_api_client.py` |
| crypto | 4 | 4 | 0 | `google_genai-1.70.0/google/genai/_api_client.py` |
| ipc | 0 | 0 | 0 | - |
| time | 30 | 9 | 0 | `google_genai-1.70.0/google/genai/_interactions/_utils/_datetime_parse.py` |
| serialization | 98 | 23 | 0 | `google_genai-1.70.0/google/genai/_api_client.py` |
| regex | 31 | 9 | 0 | `google_genai-1.70.0/google/genai/_replay_api_client.py` |
| events | 161 | 15 | 0 | `google_genai-1.70.0/google/genai/tests/live/test_live.py` |
| tests | 2580 | 126 | 20 | `google_genai-1.70.0/google/genai/tests/live/test_live.py` |
| docs | 1261 | 271 | 10 | `google_genai-1.70.0/google/genai/tests/types/test_types.py` |
| debt | 135 | 36 | 1 | `google_genai-1.70.0/google/genai/_interactions/_client.py` |
| mutation | 17935 | 299 | 124 | `google_genai-1.70.0/google/genai/tests/types/test_types.py` |
| dead_code | 1204 | 122 | 10 | `google_genai-1.70.0/google/genai/tests/types/test_types.py` |
| credential | 23 | 7 | 0 | `google_genai-1.70.0/google/genai/tests/client/test_client_initialization.py` |
| threat | 13 | 9 | 0 | `google_genai-1.70.0/google/genai/tests/models/test_compute_tokens.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.2363**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `google_genai-1.70.0/google/genai/_api_client.py` (Hits: 17)
- `google_genai-1.70.0/google/genai/_interactions/_response.py` (Hits: 15)
- `google_genai-1.70.0/google/genai/tests/errors/test_api_error.py` (Hits: 9)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`google_genai-1.70.0/google/genai/__init__.py`) — 148 inbound connections
2. **pytest_helper.py** (`google_genai-1.70.0/google/genai/tests/pytest_helper.py`) — 91 inbound connections
3. **_models.py** (`google_genai-1.70.0/google/genai/_interactions/_models.py`) — 80 inbound connections
4. **__init__.py** (`google_genai-1.70.0/google/genai/_interactions/_utils/__init__.py`) — 39 inbound connections
5. **_types.py** (`google_genai-1.70.0/google/genai/_interactions/_types.py`) — 38 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **__init__.py** (`google_genai-1.70.0/google/genai/_interactions/types/__init__.py`) — 102 outbound dependencies
2. **_api_client.py** (`google_genai-1.70.0/google/genai/_api_client.py`) — 39 outbound dependencies
3. **_base_client.py** (`google_genai-1.70.0/google/genai/_interactions/_base_client.py`) — 33 outbound dependencies
4. **interaction.py** (`google_genai-1.70.0/google/genai/_interactions/types/interaction.py`) — 32 outbound dependencies
5. **interaction_create_params.py** (`google_genai-1.70.0/google/genai/_interactions/types/interaction_create_params.py`) — 30 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Stateful Encapsulated Methods)** (@ `google_genai-1.70.0/google/genai/_api_client.py`) -> Impact: **212.5** | LOC: 233
- `_parse_client_message` **(Many-Argument Workhorses)** (@ `google_genai-1.70.0/google/genai/live.py`) -> Impact: **165.1** | LOC: 301
- `_async_upload_fd` **(Many-Argument Workhorses)** (@ `google_genai-1.70.0/google/genai/_api_client.py`) -> Impact: **117.9** | LOC: 202
- `_parse_schema_from_parameter` **(Many-Argument Workhorses)** (@ `google_genai-1.70.0/google/genai/_automatic_function_calling_util.py`) -> Impact: **102.8** | LOC: 176
- `connect` **(Many-Argument Workhorses)** (@ `google_genai-1.70.0/google/genai/live.py`) -> Impact: **94.2** | LOC: 243
- `_build_request` **(Many-Argument Workhorses)** (@ `google_genai-1.70.0/google/genai/_api_client.py`) -> Impact: **93.5** | LOC: 106
- `construct_type` **(Many-Argument Workhorses)** (@ `google_genai-1.70.0/google/genai/_interactions/_models.py`) -> Impact: **77.9** | LOC: 118
  * *Intent:* """Loose coercion to the expected type with construction of nested values. If the given value does not match the expected type then it is returned as-...
- `process_schema` **(Many-Argument Workhorses)** (@ `google_genai-1.70.0/google/genai/_transformers.py`) -> Impact: **67.8** | LOC: 149
- `set_value_by_path` **(Many-Argument Workhorses)** (@ `google_genai-1.70.0/google/genai/_common.py`) -> Impact: **67.6** | LOC: 72
- `_pretty_repr` **(Many-Argument Workhorses)** (@ `google_genai-1.70.0/google/genai/_common.py`) -> Impact: **65.6** | LOC: 124

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `google_genai-1.70.0/google/genai` | 24 | 9220.78 | 43.64% | 19.43% |
| `google_genai-1.70.0/google/genai/_interactions` | 15 | 3975.9 | 43.63% | 15.91% |
| `google_genai-1.70.0/google/genai/tests/models` | 28 | 3361.0 | 37.28% | 0.0% |
| `google_genai-1.70.0/google/genai/tests/client` | 10 | 3102.3 | 43.24% | 0.0% |
| `google_genai-1.70.0/google/genai/tests/live` | 7 | 3076.9 | 52.93% | 0.0% |
| `google_genai-1.70.0/google/genai/_interactions/types` | 102 | 1849.82 | 0.11% | 0.8% |
| `google_genai-1.70.0/google/genai/tests/types` | 9 | 1491.42 | 10.92% | 0.0% |
| `google_genai-1.70.0/google/genai/_interactions/_utils` | 14 | 1160.78 | 30.26% | 1.87% |
| `google_genai-1.70.0/google/genai/tests/chats` | 4 | 1053.02 | 38.32% | 0.0% |
| `google_genai-1.70.0/google/genai/tests/afc` | 13 | 950.24 | 27.78% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `google_genai-1.70.0/google/genai/_interactions/_client.py` -> **99.9359%** Exposure
- `google_genai-1.70.0/google/genai/client.py` -> **97.8059%** Exposure
- `google_genai-1.70.0/google/genai/pagers.py` -> **94.8113%** Exposure
- `google_genai-1.70.0/google/genai/_test_api_client.py` -> **92.4142%** Exposure
- `google_genai-1.70.0/google/genai/_base_transformers.py` -> **81.7574%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `google_genai-1.70.0/google/genai/_api_client.py` -> **100.0%** Exposure
- `google_genai-1.70.0/google/genai/_automatic_function_calling_util.py` -> **100.0%** Exposure
- `google_genai-1.70.0/google/genai/_common.py` -> **100.0%** Exposure
- `google_genai-1.70.0/google/genai/_interactions/_qs.py` -> **100.0%** Exposure
- `google_genai-1.70.0/google/genai/_interactions/_streaming.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `google_genai-1.70.0/google/genai/tests/types/test_types.py` -> **92** Orphaned Functions | **11** Duplicates
- `google_genai-1.70.0/google/genai/tests/models/test_generate_content.py` -> **88** Orphaned Functions | **0** Duplicates
- `google_genai-1.70.0/google/genai/tests/client/test_client_initialization.py` -> **75** Orphaned Functions | **4** Duplicates
- `google_genai-1.70.0/google/genai/tests/live/test_live.py` -> **71** Orphaned Functions | **6** Duplicates
- `google_genai-1.70.0/google/genai/tests/chats/test_send_message.py` -> **42** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `google_genai-1.70.0/google/genai/tests/client/test_client_initialization.py` -> **100.0%** Exposure
- `google_genai-1.70.0/google/genai/pagers.py` -> **96.1253%** Exposure
- `google_genai-1.70.0/google/genai/tests/live/test_live.py` -> **50.3769%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `904` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `google_genai-1.70.0/google/genai/_api_client.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.289)
- **Top Global Matches:** file_cluster_4: 10.289, file_cluster_6: 11.581, file_cluster_5: 13.614
- **Magnitude:** 2442.82 | **LOC:** 2153 | **CtrlFlow:** 25.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **28** in-repo importer(s); it depends on **39**; blast radius 16.559; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.2%)
- **Documentation Coverage:** 76.8595% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 212.5)
  * `_async_upload_fd` **(Many-Argument Workhorses)** (Impact: 117.9)
  * `_build_request` **(Many-Argument Workhorses)** (Impact: 93.5)
  * `_async_request_once` **(Stateful Encapsulated Methods)** (Impact: 64.2)
  * `_upload_fd` **(Many-Argument Workhorses)** (Impact: 49.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 63 instances
* *Amplified Cascading Flux:* 271 instances
* *Async & Concurrency (weighted view):* 412
* *State Mutation (weighted view):* 866
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 303`, Structural Keywords (return/def/void/export) `structural_boundaries: 321`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 85`, State Mutation `state_mutation: 324`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 40`, Async & Concurrency `concurrency: 97`, Imports & Includes `import: 51`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 79`, Documentation Blocks `doc: 38`, Locks & Synchronization `sync_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.559
  * `Betweenness (structural):` 0.005962 | `Closeness (structural):` 0.232672
  * `Imports (Out-Degree: 5):` ._common, .errors, .types, .version, aiohttp, anyio, asyncio, certifi...
  * `Imported By (In-Degree: 28):` (Excluded from Brief to save tokens)

### `google_genai-1.70.0/google/genai/tests/live/test_live.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.903)
- **Top Global Matches:** file_cluster_13: 7.903, file_cluster_12: 8.125, file_cluster_15: 8.489
- **Magnitude:** 1910.5 | **LOC:** 2260 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **21**; blast radius 0.748; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Credential Material (formerly Secrets Risk) (50.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 98.8439% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mock_api_client` **(Many-Argument Workhorses)** (Impact: 13.8)
  * `test_bidi_setup_to_api_speech_config` **(I/O & Config Routines)** (Impact: 8.7)
  * `test_bidi_setup_to_api_with_config_mcp_session` **(Stateful Encapsulated Methods)** (Impact: 8.4)
  * `test_bidi_setup_to_api_with_config_mcp_tools` **(I/O & Config Routines)** (Impact: 7.9)
  * `test_bidi_setup_to_api_with_thinking_config` **(Annotated & Test Methods)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 171 instances
* *Amplified Cascading Flux:* 59 instances
* *Async & Concurrency (weighted view):* 1047
* *State Mutation (weighted view):* 445
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 379`, Calls & Signatures With Arguments `args: 91`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 327`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 71`
* *Architecture:* Public / Exported Surface `api: 84`, Async & Concurrency `concurrency: 192`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 149`, Documentation Blocks `doc: 2`, Test Assertions `test: 213`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.748
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` ...Client, ..._api_client, ..._common, ...client, ...live, ...types, ..pytest_helper, aiohttp...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_genai-1.70.0/google/genai/_interactions/_base_client.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.882)
- **Top Global Matches:** file_cluster_5: 6.882, file_cluster_12: 9.571, file_cluster_7: 10.411
- **Magnitude:** 1482.28 | **LOC:** 2137 | **CtrlFlow:** 13.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **33**; blast radius 4.81; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.1%), Complexity Load (formerly Cognitive Load) (81.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 96.9388% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_build_request` **(Many-Argument Workhorses)** (Impact: 51.8)
  * `request` **(Many-Argument Workhorses)** (Impact: 38.0)
  * `request` **(Many-Argument Workhorses)** (Impact: 35.3)
  * `_process_response` **(Many-Argument Workhorses)** (Impact: 28.1)
  * `_process_response` **(Many-Argument Workhorses)** (Impact: 28.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 123 instances
* *Async & Concurrency (weighted view):* 138
* *State Mutation (weighted view):* 430
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 168`, Structural Keywords (return/def/void/export) `structural_boundaries: 406`, Calls & Signatures With Arguments `args: 121`, Function Declarations `func_start: 121`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 111`, State Mutation `state_mutation: 184`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 7`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 81`, Async & Concurrency `concurrency: 58`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 16`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.81
  * `Betweenness (structural):` 0.057169 | `Closeness (structural):` 0.21249
  * `Imports (Out-Degree: 14):` ._compat, ._constants, ._exceptions, ._files, ._models, ._qs, ._response, ._streaming...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `google_genai-1.70.0/google/genai/tests/client/test_client_initialization.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.122)
- **Top Global Matches:** file_cluster_12: 7.122, file_cluster_15: 8.014, file_cluster_11: 8.505
- **Magnitude:** 1297.34 | **LOC:** 1776 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.748; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Credential Material (formerly Secrets Risk) (100.0%), Complexity Load (formerly Cognitive Load) (98.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_threaded_generate_content_locking` **(Defensive Guards)** (Impact: 13.9)
    * *Intent:* """Tests that synchronous API calls are thread-safe."""
  * `test_get_async_auth_lock_interleaved_with_auth_operations` **(Defensive Guards)** (Impact: 8.2)
    * *Intent:* """Tests _get_async_auth_lock working correctly with actual auth operations."""
  * `test_get_async_auth_lock_under_load` **(Defensive Guards)** (Impact: 7.8)
    * *Intent:* """Tests _get_async_auth_lock under heavy concurrent load."""
  * `test_get_async_auth_lock_doesnt_block_other_operations` **(Defensive Guards)** (Impact: 7.1)
    * *Intent:* """Tests that _get_async_auth_lock doesn't interfere with other async operations."""
  * `test_get_async_auth_lock_concurrent_access` **(Annotated & Test Methods)** (Impact: 6.2)
    * *Intent:* """Tests that concurrent access to _get_async_auth_lock is thread-safe."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 99 instances
* *Amplified Cascading Flux:* 38 instances
* *Async & Concurrency (weighted view):* 599
* *State Mutation (weighted view):* 360
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 460`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 87`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 284`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 75`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 87`, Async & Concurrency `concurrency: 104`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 324`, Documentation Blocks `doc: 14`, Test Assertions `test: 104`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.748
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` ...Client, ..._api_client, ..._base_url, ..._replay_api_client, ...types, aiohttp, asyncio, certifi...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_genai-1.70.0/google/genai/_transformers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.41)
- **Top Global Matches:** file_cluster_5: 9.41, file_cluster_12: 10.709, file_cluster_7: 11.565
- **Magnitude:** 1097.34 | **LOC:** 1360 | **CtrlFlow:** 31.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **30** in-repo importer(s); it depends on **20**; blast radius 8.065; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (72.3%), Guard Balance (formerly Safety Score) (71.9%), Connectivity (formerly Api Exposure) (69.7%)
- **Documentation Coverage:** 95.7447% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_schema` **(Many-Argument Workhorses)** (Impact: 67.8)
  * `t_contents` **(Stateful Encapsulated Methods)** (Impact: 42.1)
  * `_resource_name` **(Many-Argument Workhorses)** (Impact: 29.1)
  * `t_model` **(Compute Cores)** (Impact: 27.2)
  * `t_batch_job_source` **(Defensive Guards)** (Impact: 26.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 126 instances
* *State Mutation (weighted view):* 394
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 255`, Structural Keywords (return/def/void/export) `structural_boundaries: 262`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 72`, State Mutation `state_mutation: 142`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 75`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 8.065
  * `Betweenness (structural):` 0.001583 | `Closeness (structural):` 0.178648
  * `Imports (Out-Degree: 4):` ._api_client, ._common, ._mcp_utils, .types, PIL.Image, base64, collections.abc, enum...
  * `Imported By (In-Degree: 30):` (Excluded from Brief to save tokens)

### `google_genai-1.70.0/google/genai/live.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.429)
- **Top Global Matches:** file_cluster_6: 8.429, file_cluster_8: 13.453, file_cluster_4: 14.369
- **Magnitude:** 1039.54 | **LOC:** 1199 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **26**; blast radius 2.892; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.3%), Guard Balance (formerly Safety Score) (71.2%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parse_client_message` **(Many-Argument Workhorses)** (Impact: 165.1)
  * `connect` **(Many-Argument Workhorses)** (Impact: 94.2)
  * `send_realtime_input` **(Many-Argument Workhorses)** (Impact: 38.2)
  * `_t_live_connect_config` **(Stateful Encapsulated Methods)** (Impact: 30.3)
  * `_receive` **(Defensive Guards)** (Impact: 14.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 28 instances
* *Amplified Cascading Flux:* 128 instances
* *Async & Concurrency (weighted view):* 187
* *State Mutation (weighted view):* 422
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 128`, Structural Keywords (return/def/void/export) `structural_boundaries: 132`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 166`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 47`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 63`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.892
  * `Betweenness (structural):` 0.009109 | `Closeness (structural):` 0.203366
  * `Imports (Out-Degree: 9):` ._adapters, ._api_client, ._api_module, ._common, ._live_converters, ._mcp_utils, ._transformers, .errors...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `google_genai-1.70.0/google/genai/tests/types/test_types.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.465)
- **Top Global Matches:** file_cluster_12: 7.465, file_cluster_0: 8.029, file_cluster_5: 8.738
- **Magnitude:** 907.3 | **LOC:** 2904 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.748; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.9%), Connectivity (formerly Api Exposure) (13.4%), Complexity Load (formerly Cognitive Load) (11.8%)
- **Documentation Coverage:** 82.6531% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_function_with_return_type` **(Generic / Templated Code)** (Impact: 5.1)
  * `test_generic_alias_complex_array_with_default_value` **(I/O & Config Routines)** (Impact: 5.0)
  * `test_generic_alias_complex_array_with_default_value_all_py_versions` **(I/O & Config Routines)** (Impact: 5.0)
  * `test_type_union_with_default_value` **(I/O & Config Routines)** (Impact: 4.7)
  * `test_built_in_primitives_compounds` **(Annotated & Test Methods)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 246
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 793`, Calls & Signatures With Arguments `args: 197`, Function Declarations `func_start: 197`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 214`, Duplicated Logic `duplicate_logic: 11`, Unreferenced Definitions `unreferenced_by_name: 92`
* *Architecture:* Public / Exported Surface `api: 210`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 190`, Documentation Blocks `doc: 67`, Test Assertions `test: 133`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.748
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` ...types, PIL.Image, copy, json, mcp, pydantic, pytest, sys...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_genai-1.70.0/google/genai/tests/client/test_retries.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.168)
- **Top Global Matches:** file_cluster_12: 7.168, file_cluster_7: 8.432, file_cluster_5: 9.344
- **Magnitude:** 867.6 | **LOC:** 1364 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 0.748; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.3%)
- **Documentation Coverage:** 99.2701% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_retry_args_enabled_with_defaults` **(Defensive Guards)** (Impact: 4.8)
    * *Intent:* # Empty options means use the default values whereas None means no retries. args = api_client.retry_...
  * `test_retry_args_enabled_with_custom_values_are_not_overridden` **(Defensive Guards)** (Impact: 4.7)
  * `test_aiohttp_retries_streamed_failed_request_retries_unsuccessfully_at_request_level` **(Defensive Guards)** (Impact: 4.6)
  * `test_aiohttp_retries_streamed_failed_request_retries_successfully_at_request_level` **(Annotated & Test Methods)** (Impact: 4.5)
  * `test_aiohttp_retries_streamed_failed_request_retries_unsuccessfully` **(Defensive Guards)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 59 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 379
* *State Mutation (weighted view):* 207
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 275`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 71`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, State Mutation `state_mutation: 183`, Unreferenced Definitions `unreferenced_by_name: 41`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 66`, Async & Concurrency `concurrency: 84`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 126`, Documentation Blocks `doc: 2`, Test Assertions `test: 86`, Resource Cleanup (close/free/dispose) `cleanup: 37`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.748
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` ..._api_client, ...errors, ...types, aiohttp, asyncio, collections.abc, datetime, google.auth.aio.credentials...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_genai-1.70.0/google/genai/tests/models/test_generate_content.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.744)
- **Top Global Matches:** file_cluster_15: 6.744, file_cluster_13: 7.389, file_cluster_0: 7.689
- **Magnitude:** 841.24 | **LOC:** 2536 | **CtrlFlow:** 2.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 0.748; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (98.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.9%), Complexity Load (formerly Cognitive Load) (38.5%)
- **Documentation Coverage:** 98.8764% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_safety_settings_on_difference_stream` **(Compute Cores)** (Impact: 8.7)
  * `test_safety_settings_on_difference_stream_with_lower_enum` **(Compute Cores)** (Impact: 8.7)
  * `test_sync_stream_with_non_text_modality` **(Defensive Guards)** (Impact: 8.1)
  * `test_async_stream_with_non_text_modality` **(Defensive Guards)** (Impact: 8.0)
  * `test_catch_stack_trace_in_error_handling` **(Defensive Guards)** (Impact: 5.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 28 instances
* *Amplified Cascading Flux:* 27 instances
* *Async & Concurrency (weighted view):* 175
* *State Mutation (weighted view):* 190
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 400`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 89`, Class / Struct Declarations `class_start: 45`
* *Risk/State:* State Mutation `state_mutation: 136`, Unreferenced Definitions `unreferenced_by_name: 88`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 134`, Async & Concurrency `concurrency: 35`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 274`, Documentation Blocks `doc: 1`, Test Assertions `test: 117`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.748
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` ..._transformers, ...errors, ...types, ..pytest_helper, datetime, enum, json, logging...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_genai-1.70.0/google/genai/_common.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 11.202)
- **Top Global Matches:** file_cluster_6: 11.202, file_cluster_8: 14.413, file_cluster_4: 16.918
- **Magnitude:** 814.66 | **LOC:** 848 | **CtrlFlow:** 33.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **12**; blast radius 25.129; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.8%), Connectivity (formerly Api Exposure) (51.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 60.8696% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_value_by_path` **(Many-Argument Workhorses)** (Impact: 67.6)
  * `_pretty_repr` **(Many-Argument Workhorses)** (Impact: 65.6)
  * `_move_value_recursive` **(Many-Argument Workhorses)** (Impact: 49.2)
  * `get_value_by_path` **(Many-Argument Workhorses)** (Impact: 36.0)
  * `_format_collection` **(Many-Argument Workhorses)** (Impact: 34.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 104 instances
* *State Mutation (weighted view):* 322
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 153`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 114`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 22`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.129
  * `Betweenness (structural):` 0.011049 | `Closeness (structural):` 0.24055
  * `Imports (Out-Degree: 1):` base64, collections.abc, datetime, enum, functools, logging, pydantic, re...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `google_genai-1.70.0/google/genai/tests/models/test_generate_content_tools.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.291)
- **Top Global Matches:** file_cluster_15: 6.291, file_cluster_13: 7.646, file_cluster_2: 8.233
- **Magnitude:** 806.22 | **LOC:** 1906 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 0.96; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (69.7%), Connectivity (formerly Api Exposure) (68.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 86.747% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_automatic_function_calling_with_pydantic_model_in_list_type` **(Defensive Guards)** (Impact: 11.5)
  * `get_weather_from_list_of_cities` **(Compute Cores)** (Impact: 9.5)
  * `test_vai_search_stream_async` **(Compute Cores)** (Impact: 8.9)
  * `test_automatic_function_calling_async_with_pydantic_model` **(Defensive Guards)** (Impact: 8.3)
  * `test_automatic_function_calling_with_pydantic_model_in_union_type` **(Defensive Guards)** (Impact: 7.9)
    * *Intent:* # TODO(b/397404656): modify this test to pass in api mode
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 41 instances
* *Amplified Cascading Flux:* 22 instances
* *Async & Concurrency (weighted view):* 276
* *State Mutation (weighted view):* 128
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 242`, Calls & Signatures With Arguments `args: 83`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 84`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 90`, Async & Concurrency `concurrency: 71`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 75`, Documentation Blocks `doc: 11`, Test Assertions `test: 85`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.96
  * `Betweenness (structural):` 2.6e-05 | `Closeness (structural):` 0.002967
  * `Imports (Out-Degree: 4):` ..._transformers, ...errors, ...types, ..pytest_helper, collections, logging, os, pydantic...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `google_genai-1.70.0/google/genai/tests/chats/test_send_message.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.751)
- **Top Global Matches:** file_cluster_15: 6.751, file_cluster_13: 7.8, file_cluster_11: 8.617
- **Magnitude:** 800.56 | **LOC:** 942 | **CtrlFlow:** 7.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.748; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.0%)
- **Documentation Coverage:** 89.3617% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_thinking_budget_stream` **(Defensive Guards)** (Impact: 17.3)
    * *Intent:* """Tests that the thinking budget is respected and generates thoughts."""
  * `test_thinking_budget` **(Defensive Guards)** (Impact: 14.4)
    * *Intent:* """Tests that the thinking budget is respected and generates thoughts."""
  * `test_with_afc_multiple_remote_calls` **(Defensive Guards)** (Impact: 13.8)
  * `test_with_afc_multiple_remote_calls_async` **(Defensive Guards)** (Impact: 13.8)
  * `test_server_side_mcp_tools_stream` **(Compute Cores)** (Impact: 5.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 55 instances
* *Amplified Cascading Flux:* 48 instances
* *Async & Concurrency (weighted view):* 341
* *State Mutation (weighted view):* 209
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 234`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 47`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 113`, Unreferenced Definitions `unreferenced_by_name: 42`
* *Architecture:* Public / Exported Surface `api: 47`, Async & Concurrency `concurrency: 66`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 114`, Documentation Blocks `doc: 6`, Test Assertions `test: 62`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.748
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` ...errors, ...types, ..pytest_helper, json, mcp, os, pydantic, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_genai-1.70.0/google/genai/_extra_utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.862)
- **Top Global Matches:** file_cluster_5: 9.862, file_cluster_12: 11.114, file_cluster_4: 12.16
- **Magnitude:** 606.74 | **LOC:** 680 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **18**; blast radius 4.69; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (98.7%), Guard Balance (formerly Safety Score) (69.9%), Complexity Load (formerly Cognitive Load) (62.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `convert_if_exist_pydantic_model` **(Defensive Guards)** (Impact: 45.5)
  * `prepare_resumable_upload` **(Many-Argument Workhorses)** (Impact: 33.5)
  * `get_function_response_parts_async` **(Defensive Guards)** (Impact: 24.9)
  * `get_function_map` **(Many-Argument Workhorses)** (Impact: 23.7)
  * `should_disable_afc` **(Compute Cores)** (Impact: 19.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 69 instances
* *Async & Concurrency (weighted view):* 45
* *State Mutation (weighted view):* 221
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 126`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 83`
* *Architecture:* Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.69
  * `Betweenness (structural):` 0.003621 | `Closeness (structural):` 0.041543
  * `Imports (Out-Degree: 6):` ._adapters, ._common, ._mcp_utils, ._transformers, .errors, .types, asyncio, inspect...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `google_genai-1.70.0/google/genai/_replay_api_client.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.281)
- **Top Global Matches:** file_cluster_5: 7.281, file_cluster_12: 8.473, file_cluster_7: 10.117
- **Magnitude:** 583.5 | **LOC:** 696 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **15**; blast radius 8.826; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (98.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.0%)
- **Documentation Coverage:** 77.3585% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_verify_response` **(Defensive Guards)** (Impact: 32.1)
  * `_record_interaction` **(Many-Argument Workhorses)** (Impact: 18.4)
  * `_async_request` **(Stateful Encapsulated Methods)** (Impact: 14.8)
  * `_request` **(Stateful Encapsulated Methods)** (Impact: 14.7)
  * `_redact_request_body` **(Stateful Encapsulated Methods)** (Impact: 14.0)
    * *Intent:* """Redacts fields in the request body in place."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 76 instances
* *Async & Concurrency (weighted view):* 46
* *State Mutation (weighted view):* 246
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 94`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 14`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.826
  * `Betweenness (structural):` 0.000881 | `Closeness (structural):` 0.222471
  * `Imports (Out-Degree: 4):` ._api_client, ._common, .errors, .types, base64, contextlib, copy, enum...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `google_genai-1.70.0/google/genai/_interactions/_models.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 14.184)
- **Top Global Matches:** file_cluster_5: 14.184, file_cluster_4: 14.317, file_cluster_6: 14.683
- **Magnitude:** 552.96 | **LOC:** 889 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **80** in-repo importer(s); it depends on **14**; blast radius 102.958; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.6%)
- **Documentation Coverage:** 76.3636% of unit weight undocumented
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
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 191
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 143`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 68`, State Mutation `state_mutation: 69`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 102.958
  * `Betweenness (structural):` 0.076349 | `Closeness (structural):` 0.349963
  * `Imports (Out-Degree: 6):` ._compat, ._constants, ._types, ._utils, __future__, datetime, inspect, os...
  * `Imported By (In-Degree: 80):` (Excluded from Brief to save tokens)

### `google_genai-1.70.0/google/genai/_interactions/_response.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.658)
- **Top Global Matches:** file_cluster_5: 8.658, file_cluster_7: 11.489, file_cluster_14: 12.034
- **Magnitude:** 532.7 | **LOC:** 851 | **CtrlFlow:** 13.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **19**; blast radius 32.803; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 58.6207% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parse` **(Many-Argument Workhorses)** (Impact: 64.4)
  * `parse` **(Compute Cores)** (Impact: 10.9)
    * *Intent:* """Returns the rich python representation of this response's data. For lower-level control, see `.re...
  * `parse` **(Compute Cores)** (Impact: 10.8)
    * *Intent:* """Returns the rich python representation of this response's data. For lower-level control, see `.re...
  * `__exit__` **(Generic / Templated Code)** (Impact: 4.9)
  * `__aexit__` **(Generic / Templated Code)** (Impact: 4.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 99
* *State Mutation (weighted view):* 109
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 200`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 67`, State Mutation `state_mutation: 63`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 65`, Async & Concurrency `concurrency: 34`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 39`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 32.803
  * `Betweenness (structural):` 0.109317 | `Closeness (structural):` 0.23524
  * `Imports (Out-Degree: 10):` ._base_client, ._constants, ._exceptions, ._models, ._streaming, ._types, ._utils, __future__...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `google_genai-1.70.0/google/genai/tests/client/test_async_stream.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.504)
- **Top Global Matches:** file_cluster_12: 7.504, file_cluster_5: 8.29, file_cluster_7: 9.42
- **Magnitude:** 498.8 | **LOC:** 428 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.748; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (99.3%), Guard Balance (formerly Safety Score) (66.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 95.3488% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_async_read_line` **(Encapsulated Accessors)** (Impact: 6.3)
  * `__init__` **(Encapsulated Accessors)** (Impact: 3.9)
  * `test_aiohttp_multiple_json_chunks` **(Annotated & Test Methods)** (Impact: 3.7)
  * `_async_line_iterator` **(Encapsulated Accessors)** (Impact: 3.6)
  * `test_invalid_response_stream_type` **(Parameter Forwarders)** (Impact: 3.6)
    * *Intent:* """Tests that an invalid response stream type raises an error."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 38 instances
* *Amplified Cascading Flux:* 39 instances
* *Async & Concurrency (weighted view):* 234
* *State Mutation (weighted view):* 166
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 82`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 88`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 44`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 3`, Test Assertions `test: 45`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.748
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` ...Client, ..._api_client, ...errors, ...types, aiohttp, asyncio, httpx, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_genai-1.70.0/google/genai/_interactions/_client.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.685)
- **Top Global Matches:** file_cluster_4: 8.685, file_cluster_5: 9.783, file_cluster_12: 9.99
- **Magnitude:** 472.92 | **LOC:** 564 | **CtrlFlow:** 20.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **17**; blast radius 3.673; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `copy` **(Many-Argument Workhorses)** (Impact: 62.4)
  * `copy` **(Many-Argument Workhorses)** (Impact: 62.4)
  * `_make_status_error` **(Stateful Encapsulated Methods)** (Impact: 21.7)
  * `_make_status_error` **(Stateful Encapsulated Methods)** (Impact: 21.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 20.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 39 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 139`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 49`, Duplicated Logic `duplicate_logic: 16`
* *Architecture:* Public / Exported Surface `api: 25`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.673
  * `Betweenness (structural):` 0.07079 | `Closeness (structural):` 0.225532
  * `Imports (Out-Degree: 14):` ._base_client, ._client_adapter, ._compat, ._exceptions, ._models, ._qs, ._streaming, ._types...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `google_genai-1.70.0/google/genai/_interactions/resources/interactions.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.259)
- **Top Global Matches:** file_cluster_0: 7.259, file_cluster_13: 8.451, file_cluster_16: 8.751
- **Magnitude:** 417.7 | **LOC:** 1407 | **CtrlFlow:** 5.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **17**; blast radius 3.3; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (56.7%), Guard Balance (formerly Safety Score) (52.7%), Mutation Surface (formerly State Flux) (52.1%)
- **Documentation Coverage:** 86.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create` **(Many-Argument Workhorses)** (Impact: 45.5)
  * `create` **(Many-Argument Workhorses)** (Impact: 45.5)
  * `get` **(Many-Argument Workhorses)** (Impact: 18.6)
  * `get` **(Many-Argument Workhorses)** (Impact: 18.6)
  * `delete` **(Many-Argument Workhorses)** (Impact: 13.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 35`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 17`
* *Defense:* Documentation Blocks `doc: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.3
  * `Betweenness (structural):` 0.057305 | `Closeness (structural):` 0.176869
  * `Imports (Out-Degree: 15):` .._base_client, .._compat, .._resource, .._response, .._streaming, .._types, .._utils, ..types...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `google_genai-1.70.0/google/genai/chats.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.295)
- **Top Global Matches:** file_cluster_5: 7.295, file_cluster_12: 8.906, file_cluster_7: 10.514
- **Magnitude:** 404.44 | **LOC:** 530 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 2.615; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (98.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.6%)
- **Documentation Coverage:** 93.1034% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send_message_stream` **(Many-Argument Workhorses)** (Impact: 31.0)
  * `send_message_stream` **(Many-Argument Workhorses)** (Impact: 29.1)
  * `_extract_curated_history` **(Stateful Encapsulated Methods)** (Impact: 19.2)
  * `send_message` **(Many-Argument Workhorses)** (Impact: 14.6)
  * `send_message` **(Many-Argument Workhorses)** (Impact: 14.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 50 instances
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 159
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 59`
* *Architecture:* Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.615
  * `Betweenness (structural):` 0.00099 | `Closeness (structural):` 0.202786
  * `Imports (Out-Degree: 2):` ._transformers, .models, .types, collections.abc, sys, typing, typing_extensions
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `google_genai-1.70.0/google/genai/tests/models/test_generate_videos.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.949)
- **Top Global Matches:** file_cluster_15: 5.949, file_cluster_2: 7.749, file_cluster_16: 7.875
- **Magnitude:** 401.68 | **LOC:** 761 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.748; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Complexity Load (formerly Cognitive Load) (76.3%), Guard Balance (formerly Safety Score) (54.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_generated_video_extension_from_source_poll` **(Defensive Guards)** (Impact: 10.6)
    * *Intent:* # Gemini API only supports video extension on generated videos. if client.vertexai: return operation...
  * `test_generated_video_extension_from_source_dict_poll` **(Defensive Guards)** (Impact: 10.6)
    * *Intent:* # Gemini API only supports video extension on generated videos. if client.vertexai: return operation...
  * `test_generated_video_extension_poll` **(Defensive Guards)** (Impact: 10.5)
    * *Intent:* # Gemini API only supports video extension on generated videos. if client.vertexai: return operation...
  * `test_generated_video_extension_from_source_poll_async` **(Defensive Guards)** (Impact: 10.5)
    * *Intent:* # Gemini API only supports video extension on generated videos. if client.vertexai: return operation...
  * `test_image_to_video_frame_interpolation_poll` **(Defensive Guards)** (Impact: 9.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 46 instances
* *Async & Concurrency (weighted view):* 72
* *State Mutation (weighted view):* 159
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`
* *Risk/State:* State Mutation `state_mutation: 67`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 1`, Test Assertions `test: 22`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.748
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` ..._replay_api_client, ...types, ..pytest_helper, os, pytest, time
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_genai-1.70.0/google/genai/tests/live/test_live_music.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.536)
- **Top Global Matches:** file_cluster_13: 7.536, file_cluster_15: 8.839, file_cluster_10: 9.158
- **Magnitude:** 397.06 | **LOC:** 363 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 0.748; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_async_session_receive` **(Defensive Guards)** (Impact: 7.9)
  * `test_setup_to_api` **(Annotated & Test Methods)** (Impact: 6.6)
  * `mock_api_client` **(Compute Cores)** (Impact: 6.1)
  * `test_async_session_send_config` **(Defensive Guards)** (Impact: 4.7)
  * `test_async_session_send_weighted_prompts` **(Defensive Guards)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 35 instances
* *Amplified Cascading Flux:* 19 instances
* *Async & Concurrency (weighted view):* 218
* *State Mutation (weighted view):* 92
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 18`
* *Risk/State:* State Mutation `state_mutation: 54`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 43`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 1`, Test Assertions `test: 53`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.748
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` ...Client, ..._api_client, ..._common, ...client, ...live, ...live_music, ...types, ..pytest_helper...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_genai-1.70.0/google/genai/client.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.0)
- **Top Global Matches:** file_cluster_5: 8.0, file_cluster_12: 8.19, file_cluster_0: 8.453
- **Magnitude:** 387.54 | **LOC:** 647 | **CtrlFlow:** 13.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **26** in-repo importer(s); it depends on **25**; blast radius 29.435; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.8%), Concurrency Surface (formerly Concurrency) (87.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 93.1034% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_nextgen_client` **(Stateful Encapsulated Methods)** (Impact: 27.3)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 24.6)
  * `_nextgen_client` **(Stateful Encapsulated Methods)** (Impact: 22.3)
  * `_get_api_client` **(Many-Argument Workhorses)** (Impact: 10.2)
  * `async_get_auth_headers` **(Generic / Templated Code)** (Impact: 6.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 38 instances
* *Async & Concurrency (weighted view):* 21
* *State Mutation (weighted view):* 136
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 154`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 60`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* Public / Exported Surface `api: 42`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 29.435
  * `Betweenness (structural):` 0.110796 | `Closeness (structural):` 0.270466
  * `Imports (Out-Degree: 11):` ._api_client, ._base_url, ._common, ._interactions, ._interactions.resources, ._replay_api_client, .batches, .caches...
  * `Imported By (In-Degree: 26):` (Excluded from Brief to save tokens)

### `google_genai-1.70.0/google/genai/_interactions/_utils/_transform.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 12.113)
- **Top Global Matches:** file_cluster_4: 12.113, file_cluster_6: 12.193, file_cluster_5: 14.342
- **Magnitude:** 382.7 | **LOC:** 473 | **CtrlFlow:** 34.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **31** in-repo importer(s); it depends on **14**; blast radius 9.088; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.0%)
- **Documentation Coverage:** 91.3043% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_transform_recursive` **(Many-Argument Workhorses)** (Impact: 58.0)
  * `_async_transform_recursive` **(Many-Argument Workhorses)** (Impact: 58.0)
  * `_format_data` **(Stateful Encapsulated Methods)** (Impact: 23.2)
  * `_async_format_data` **(Stateful Encapsulated Methods)** (Impact: 23.2)
  * `_transform_typeddict` **(Stateful Encapsulated Methods)** (Impact: 9.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 33 instances
* *Async & Concurrency (weighted view):* 43
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 113`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 41`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.088
  * `Betweenness (structural):` 0.001783 | `Closeness (structural):` 0.210392
  * `Imports (Out-Degree: 5):` .._compat, .._files, ._compat, ._typing, ._utils, __future__, anyio, base64...
  * `Imported By (In-Degree: 31):` (Excluded from Brief to save tokens)

### `google_genai-1.70.0/google/genai/local_tokenizer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.781)
- **Top Global Matches:** file_cluster_5: 6.781, file_cluster_12: 8.184, file_cluster_7: 9.24
- **Magnitude:** 372.14 | **LOC:** 396 | **CtrlFlow:** 24.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 1.066; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.3%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 75.8621% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_schema` **(Compute Cores)** (Impact: 24.7)
    * *Intent:* """Processes a schema and adds relevant text to the accumulator. Args: schema: The schema to process...
  * `add_content` **(Compute Cores)** (Impact: 18.8)
  * `compute_tokens` **(Many-Argument Workhorses)** (Impact: 16.4)
  * `count_tokens` **(Many-Argument Workhorses)** (Impact: 15.9)
  * `_any_traverse` **(Stateful Encapsulated Methods)** (Impact: 11.3)
    * *Intent:* """Processes a value and adds relevant text to the accumulator. Args: value: The value to process. R...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 66 instances
* *State Mutation (weighted view):* 205
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 73`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.066
  * `Betweenness (structural):` 9.7e-05 | `Closeness (structural):` 0.002967
  * `Imports (Out-Degree: 4):` ._common, ._local_tokenizer_loader, ._transformers, .types, logging, sentencepiece, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `google_genai-1.70.0/google/genai/tests/shared/batches/test_list.py` (PYTHON) | Magnitude: 17.38 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 5)
- `google_genai-1.70.0/google/genai/tests/shared/models/test_compute_tokens.py` (PYTHON) | Magnitude: 17.38 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 12), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 5)
- `google_genai-1.70.0/google/genai/tests/shared/models/test_generate_videos.py` (PYTHON) | Magnitude: 17.38 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 5)
- `google_genai-1.70.0/google/genai/tests/shared/files/test_upload_get_delete.py` (PYTHON) | Magnitude: 14.3 | Delta: **0.143** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `google_genai-1.70.0/google/genai/tests/models/test_list.py` (PYTHON) | Magnitude: 112.28 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 149), Structural Keywords (return/def/void/export) (structural_boundaries: 71), Variable Declarations (core_var_decl: 60), snake_case Names (design_snake_case: 60)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `google_genai-1.70.0/google/genai/tests/mcp/test_set_mcp_usage_header.py` (PYTHON) | Magnitude: 32.48 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Imports & Includes (import: 8), State Mutation (state_mutation: 7)
- `google_genai-1.70.0/google/genai/tests/file_search_stores/test_import_file.py` (PYTHON) | Magnitude: 82.2 | Delta: **0.149** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Variable Declarations (core_var_decl: 38), snake_case Names (design_snake_case: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `google_genai-1.70.0/google/genai/tests/local_tokenizer/test_local_tokenizer_loader.py` (PYTHON) | Magnitude: 80.52 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 164), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Test Assertions (test: 33), State Mutation (state_mutation: 26)
- `google_genai-1.70.0/google/genai/tests/interactions/test_auth.py` (PYTHON) | Magnitude: 307.94 | Delta: **0.136** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 343), Structural Keywords (return/def/void/export) (structural_boundaries: 164), Variable Declarations (core_var_decl: 119), snake_case Names (design_snake_case: 118)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `google_genai-1.70.0/google/genai/tests/transformers/test_bytes.py` (PYTHON) | Magnitude: 3.28 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 4), Defensive Checks (assert/try/guards) (safety: 2), Imports & Includes (import: 2)
- `google_genai-1.70.0/google/genai/tests/types/test_schema_from_json_schema.py` (PYTHON) | Magnitude: 111.64 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 339), Variable Declarations (core_var_decl: 187), snake_case Names (design_snake_case: 187), Structural Keywords (return/def/void/export) (structural_boundaries: 107)
- `google_genai-1.70.0/google/genai/tests/afc/test_generate_content_stream_afc_thoughts.py` (PYTHON) | Magnitude: 49.1 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Variable Declarations (core_var_decl: 21), snake_case Names (design_snake_case: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 12)
- `google_genai-1.70.0/google/genai/_base_transformers.py` (PYTHON) | Magnitude: 4.1 | Delta: **0.1** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 3), Branches & Conditionals (branch: 1), Calls & Signatures With Arguments (args: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `google_genai-1.70.0/google/genai/_interactions/types/content_param.py` (PYTHON) | Magnitude: 17.92 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 46), Imports & Includes (import: 23), Space Indentation (indent_spaces: 20), Variable Declarations (core_var_decl: 2)
- `google_genai-1.70.0/google/genai/_interactions/types/content.py` (PYTHON) | Magnitude: 17.98 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 46), Imports & Includes (import: 23), Space Indentation (indent_spaces: 23), Variable Declarations (core_var_decl: 2)
- `google_genai-1.70.0/google/genai/_interactions/types/__init__.py` (PYTHON) | Magnitude: 17.04 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 305), Imports & Includes (import: 102)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `google_genai-1.70.0/google/genai/tests/tokens/test_create.py` (PYTHON) | Magnitude: 27.1 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 110), Variable Declarations (core_var_decl: 37), snake_case Names (design_snake_case: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 8)
- `google_genai-1.70.0/google/genai/tests/transformers/test_function_responses.py` (PYTHON) | Magnitude: 16.16 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Defensive Checks (assert/try/guards) (safety: 15), Variable Declarations (core_var_decl: 10)
- `google_genai-1.70.0/google/genai/_interactions/_utils/__init__.py` (PYTHON) | Magnitude: 16.3 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 77), Space Indentation (indent_spaces: 50), Imports & Includes (import: 10)
- `google_genai-1.70.0/google/genai/tests/shared/files/test_list.py` (PYTHON) | Magnitude: 17.4 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 5)
- `google_genai-1.70.0/google/genai/tests/models/test_generate_content_http_options.py` (PYTHON) | Magnitude: 16.44 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `google_genai-1.70.0/google/genai/_interactions/_utils/_transform.py` (PYTHON) | Magnitude: 382.7 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 212), Structural Keywords (return/def/void/export) (structural_boundaries: 113), Branches & Conditionals (branch: 61), Variable Declarations (core_var_decl: 51)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `google_genai-1.70.0/google/genai/_interactions/_compat.py` (PYTHON) | Magnitude: 122.16 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 118), Structural Keywords (return/def/void/export) (structural_boundaries: 108), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 38), Branches & Conditionals (branch: 28)
- `google_genai-1.70.0/google/genai/_interactions/_models.py` (PYTHON) | Magnitude: 552.96 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 499), Structural Keywords (return/def/void/export) (structural_boundaries: 143), Variable Declarations (core_var_decl: 130), Branches & Conditionals (branch: 110)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `google_genai-1.70.0/google/genai/_interactions/_utils/_json.py` (PYTHON) | Magnitude: 10.14 | Delta: **0.158** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 17), Space Indentation (indent_spaces: 14), Imports & Includes (import: 6), Variable Declarations (core_var_decl: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `google_genai-1.70.0/google/genai/client.py` -> **Severity: 11.079** (Bridge: 0.1108 * Flux: 99.9988%)
- `google_genai-1.70.0/google/genai/_interactions/_types.py` -> **Severity: 10.943** (Bridge: 0.1094 * Flux: 99.9999%)
- `google_genai-1.70.0/google/genai/_interactions/_response.py` -> **Severity: 10.922** (Bridge: 0.1093 * Flux: 99.9157%)
- `google_genai-1.70.0/google/genai/_interactions/_models.py` -> **Severity: 7.635** (Bridge: 0.0763 * Flux: 99.999%)
- `google_genai-1.70.0/google/genai/_interactions/_client.py` -> **Severity: 7.079** (Bridge: 0.0708 * Flux: 99.9959%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `google_genai-1.70.0/google/genai/_interactions/_models.py` -> **Severity: 27.997** (Embedded: 0.35 * Error Risk: 80.0%)
- `google_genai-1.70.0/google/genai/_interactions/_compat.py` -> **Severity: 20.714** (Embedded: 0.2568 * Error Risk: 80.6679%)
- `google_genai-1.70.0/google/genai/_interactions/_utils/_typing.py` -> **Severity: 19.849** (Embedded: 0.2481 * Error Risk: 80.0%)
- `google_genai-1.70.0/google/genai/_interactions/_types.py` -> **Severity: 19.019** (Embedded: 0.2722 * Error Risk: 69.872%)
- `google_genai-1.70.0/google/genai/_interactions/_response.py` -> **Severity: 18.819** (Embedded: 0.2352 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `google_genai-1.70.0/google/genai/_interactions/_models.py` -> **Severity: 7862.244** (Blast Radius: 102.958 * Doc Risk: 76.3636%)
- `google_genai-1.70.0/google/genai/_interactions/_types.py` -> **Severity: 7400.7** (Blast Radius: 74.007 * Doc Risk: 100.0%)
- `google_genai-1.70.0/google/genai/client.py` -> **Severity: 2740.499** (Blast Radius: 29.435 * Doc Risk: 93.1034%)
- `google_genai-1.70.0/google/genai/_interactions/_utils/_utils.py` -> **Severity: 2698.432** (Blast Radius: 35.176 * Doc Risk: 76.7123%)
- `google_genai-1.70.0/google/genai/_interactions/_response.py` -> **Severity: 1922.935** (Blast Radius: 32.803 * Doc Risk: 58.6207%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 290 literal sites + 14 sites through wrappers = 304

- `extract_type_arg` (function, panics_and_aborts, primitive): 7 call sites in 4 files -- `google_genai-1.70.0/google/genai/_interactions/_utils/_typing.py`
- `_async_record_on_api_error` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `google_genai-1.70.0/google/genai/_replay_api_client.py`
- `_record_on_api_error` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `google_genai-1.70.0/google/genai/_replay_api_client.py`
- `_raise_for_unsupported_schema_type` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `google_genai-1.70.0/google/genai/_transformers.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 8142 call pairs -- scoped 31.6%, unique 0.0%, ambiguous 6.1%, external 62.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 8142 | 31.6% | 0.0% | 6.1% | 62.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 175 source files by call graph, 0 headers by include count, 163 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `google_genai-1.70.0/google/genai/_interactions/_utils/_transform.py` | 30 | 4 | 12 |
| `google_genai-1.70.0/google/genai/_transformers.py` | 30 | 149 | 179 |
| `google_genai-1.70.0/google/genai/_interactions/_models.py` | 29 (+17 possible) | 35 | 31 |
| `google_genai-1.70.0/google/genai/_api_client.py` | 18 (+3 possible) | 137 | 95 |
| `google_genai-1.70.0/google/genai/client.py` | 17 (+2 possible) | 129 | 135 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| typing_extensions | 115 | 115 | 0 |
| pytest | 101 | 101 | 0 |
| pydantic | 42 | 47 | 0 |
| httpx | 20 | 21 | 0 |
| aiohttp | 10 | 10 | 0 |
| websockets | 8 | 13 | 0 |
| anyio | 7 | 8 | 0 |
| PIL | 4 | 4 | 0 |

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
