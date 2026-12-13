# ARCHITECTURAL_BRIEF: azure-core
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
- **Scope:** 189 analyzed artifact(s), 26245 LOC.
- **Load-bearing artifact:** `azure_core-1.39.0/azure/core/pipeline/transport/__init__.py` -- 62 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `azure_core-1.39.0/azure/core/pipeline/transport/_aiohttp.py` -- pulls in 28 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `azure_core-1.39.0/tests/async_tests/test_authentication_async.py` at magnitude 1171.48 (structural weight, not risk).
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
| Total Artifacts | 209 |
| Analyzed Artifacts (Scanned) | 189 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 20 |
| Total LOC | 26245 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 90.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3561 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0506 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 25.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.0786 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 7 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 179 | 26245 | 94.7% |
| MARKDOWN | 5 | 0 | 2.6% |
| PLAINTEXT | 5 | 0 | 2.6% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 188 |
| utf-8 | bom | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 22%, Large Core Modules (2) 22%, Parameter Forwarders Files 16%, Data / Markup / Trivial 10%, Declarative / Non-Code 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 179 | 94.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 10 | 5.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 20*

**Composition by Extension & Reason:**
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 13 LOC), 1x Excluded (Machine-Generated Source Code Signature: 7 LOC), 1x Excluded (Machine-Generated Source Code Signature: 1270 LOC)
- `.rst`: 6x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 2x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 28.1 | 30.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 88.2 | 54.9 | 54.5 | 80.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 5.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 8.4 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 85.9 | 23.9 | 12.1 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 36.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 40.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 12.7 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 69.4 | 81.8 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 96.4 | 0.5 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 385 | 82 | 5 | `azure_core-1.39.0/tests/test_rest_headers.py` |
| cleanup | 618 | 106 | 9 | `azure_core-1.39.0/tests/async_tests/test_basic_transport_async.py` |
| guards | 4180 | 138 | 70 | `azure_core-1.39.0/tests/test_serialization.py` |
| danger | 1249 | 124 | 19 | `azure_core-1.39.0/azure/core/serialization.py` |
| concurrency | 1740 | 92 | 24 | `azure_core-1.39.0/tests/async_tests/test_authentication_async.py` |
| connectivity | 2688 | 174 | 34 | `azure_core-1.39.0/tests/test_serialization.py` |
| io | 119 | 45 | 2 | `azure_core-1.39.0/tests/test_rest_stream_responses.py` |
| crypto | 2 | 2 | 0 | `azure_core-1.39.0/azure/core/pipeline/transport/_aiohttp.py` |
| ipc | 6 | 2 | 0 | `azure_core-1.39.0/tests/async_tests/conftest.py` |
| time | 112 | 17 | 0 | `azure_core-1.39.0/tests/test_serialization.py` |
| serialization | 114 | 20 | 1 | `azure_core-1.39.0/tests/test_serialization.py` |
| regex | 16 | 4 | 0 | `azure_core-1.39.0/tests/test_universal_pipeline.py` |
| events | 147 | 30 | 2 | `azure_core-1.39.0/azure/core/pipeline/policies/_universal.py` |
| tests | 2231 | 74 | 40 | `azure_core-1.39.0/tests/test_authentication.py` |
| docs | 920 | 115 | 15 | `azure_core-1.39.0/azure/core/polling/base_polling.py` |
| debt | 281 | 51 | 4 | `azure_core-1.39.0/tests/test_serialization.py` |
| mutation | 12018 | 175 | 147 | `azure_core-1.39.0/tests/test_serialization.py` |
| dead_code | 1030 | 83 | 18 | `azure_core-1.39.0/tests/test_serialization.py` |
| credential | 62 | 9 | 0 | `azure_core-1.39.0/tests/test_basic_transport.py` |
| threat | 31 | 4 | 0 | `azure_core-1.39.0/tests/async_tests/test_universal_http_async.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.4583**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `azure_core-1.39.0/tests/test_rest_stream_responses.py` (Hits: 13)
- `azure_core-1.39.0/tests/async_tests/test_rest_stream_responses_async.py` (Hits: 11)
- `azure_core-1.39.0/azure/core/pipeline/transport/_aiohttp.py` (Hits: 8)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`azure_core-1.39.0/azure/core/pipeline/transport/__init__.py`) — 62 inbound connections
2. **exceptions.py** (`azure_core-1.39.0/azure/core/exceptions.py`) — 57 inbound connections
3. **__init__.py** (`azure_core-1.39.0/azure/core/pipeline/__init__.py`) — 55 inbound connections
4. **__init__.py** (`azure_core-1.39.0/azure/core/rest/__init__.py`) — 52 inbound connections
5. **_base.py** (`azure_core-1.39.0/azure/core/pipeline/transport/_base.py`) — 46 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **_aiohttp.py** (`azure_core-1.39.0/azure/core/pipeline/transport/_aiohttp.py`) — 28 outbound dependencies
2. **test_base_polling.py** (`azure_core-1.39.0/tests/test_base_polling.py`) — 23 outbound dependencies
3. **_universal.py** (`azure_core-1.39.0/azure/core/pipeline/policies/_universal.py`) — 19 outbound dependencies
4. **_requests_asyncio.py** (`azure_core-1.39.0/azure/core/pipeline/transport/_requests_asyncio.py`) — 18 outbound dependencies
5. **_requests_trio.py** (`azure_core-1.39.0/azure/core/pipeline/transport/_requests_trio.py`) — 18 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_build_pipeline` **(Many-Argument Workhorses)** (@ `azure_core-1.39.0/azure/core/_pipeline_client.py`) -> Impact: **63.4** | LOC: 81
- `_build_pipeline` **(Many-Argument Workhorses)** (@ `azure_core-1.39.0/azure/core/_pipeline_client_async.py`) -> Impact: **59.6** | LOC: 80
- `test_request_id_policy` **(Defensive Guards)** (@ `azure_core-1.39.0/tests/test_request_id_policy.py`) -> Impact: **54.9** | LOC: 39
- `distributed_trace` **(Many-Argument Workhorses)** (@ `azure_core-1.39.0/azure/core/tracing/decorator.py`) -> Impact: **52.0** | LOC: 109
- `distributed_trace_async` **(Many-Argument Workhorses)** (@ `azure_core-1.39.0/azure/core/tracing/decorator_async.py`) -> Impact: **51.7** | LOC: 104
- `increment` **(Many-Argument Workhorses)** (@ `azure_core-1.39.0/azure/core/pipeline/policies/_retry.py`) -> Impact: **48.9** | LOC: 84
- `end_span` **(Many-Argument Workhorses)** (@ `azure_core-1.39.0/azure/core/pipeline/policies/_distributed_tracing.py`) -> Impact: **45.7** | LOC: 64
- `__init__` **(Many-Argument Workhorses)** (@ `azure_core-1.39.0/azure/core/messaging.py`) -> Impact: **38.3** | LOC: 45
- `send` **(Many-Argument Workhorses)** (@ `azure_core-1.39.0/azure/core/pipeline/transport/_aiohttp.py`) -> Impact: **37.1** | LOC: 105
- `as_attribute_dict` **(Defensive Guards)** (@ `azure_core-1.39.0/azure/core/serialization.py`) -> Impact: **34.1** | LOC: 59
  * *Intent:* """Convert an object to a dictionary of its attributes. Made solely for backcompatibility with the legacy `.as_dict()` on msrest models. .. deprecated...

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `azure_core-1.39.0/tests/async_tests` | 29 | 9432.14 | 32.44% | 0.0% |
| `azure_core-1.39.0/tests` | 42 | 7370.08 | 18.92% | 0.0% |
| `azure_core-1.39.0/azure/core/pipeline/policies` | 14 | 2146.56 | 32.26% | 2.89% |
| `azure_core-1.39.0/azure/core` | 16 | 1671.2 | 27.44% | 10.14% |
| `azure_core-1.39.0/azure/core/pipeline/transport` | 9 | 1661.8 | 59.5% | 0.95% |
| `azure_core-1.39.0/azure/core/rest` | 9 | 1054.8 | 35.64% | 11.39% |
| `azure_core-1.39.0/azure/core/polling` | 6 | 885.72 | 32.02% | 9.25% |
| `azure_core-1.39.0/tests/perf_tests` | 8 | 683.78 | 40.69% | 0.0% |
| `azure_core-1.39.0/azure/core/tracing` | 7 | 674.92 | 25.33% | 1.59% |
| `azure_core-1.39.0/samples` | 11 | 662.3 | 25.68% | 54.66% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `azure_core-1.39.0/azure/core/credentials_async.py` -> **100.0%** Exposure
- `azure_core-1.39.0/samples/test_example_sansio.py` -> **99.678%** Exposure
- `azure_core-1.39.0/samples/test_example_sync.py` -> **99.3484%** Exposure
- `azure_core-1.39.0/samples/example_tracing.py` -> **98.783%** Exposure
- `azure_core-1.39.0/samples/example_tracing_async.py` -> **98.3%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `azure_core-1.39.0/azure/core/_pipeline_client.py` -> **100.0%** Exposure
- `azure_core-1.39.0/azure/core/_pipeline_client_async.py` -> **100.0%** Exposure
- `azure_core-1.39.0/azure/core/async_paging.py` -> **100.0%** Exposure
- `azure_core-1.39.0/azure/core/exceptions.py` -> **100.0%** Exposure
- `azure_core-1.39.0/azure/core/paging.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `azure_core-1.39.0/tests/test_serialization.py` -> **83** Orphaned Functions | **37** Duplicates
- `azure_core-1.39.0/tests/test_authentication.py` -> **42** Orphaned Functions | **26** Duplicates
- `azure_core-1.39.0/tests/async_tests/test_authentication_async.py` -> **26** Orphaned Functions | **32** Duplicates
- `azure_core-1.39.0/tests/test_rest_http_request.py` -> **49** Orphaned Functions | **3** Duplicates
- `azure_core-1.39.0/tests/test_pipeline.py` -> **40** Orphaned Functions | **2** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `azure_core-1.39.0/tests/test_messaging_cloud_event.py` -> **96.4402%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1075` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `azure_core-1.39.0/tests/async_tests/test_authentication_async.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.401)
- **Top Global Matches:** file_cluster_13: 8.401, file_cluster_15: 8.438, file_cluster_16: 8.902
- **Magnitude:** 1171.48 | **LOC:** 910 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 1.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.5%), Complexity Load (formerly Cognitive Load) (35.7%)
- **Documentation Coverage:** 76.4706% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(Defensive Guards)** (Impact: 9.5)
  * `send` **(Stateful Encapsulated Methods)** (Impact: 9.0)
  * `test_auth_header_stripped_after_cross_domain_redirect_with_retry` **(Defensive Guards)** (Impact: 7.5)
    * *Intent:* """After a cross-domain redirect, if the redirected-to endpoint returns a retryable status code, the...
  * `test_challenge_auth_header_stripped_after_redirect` **(Stateful Encapsulated Methods)** (Impact: 7.2)
    * *Intent:* """Assuming the SensitiveHeaderCleanupPolicy is in the pipeline, the authorization header should be ...
  * `test_async_bearer_policy_on_challenge_exception_chaining` **(Defensive Guards)** (Impact: 6.5)
    * *Intent:* """Test that exceptions during async on_challenge are chained with HttpResponseError"""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 84 instances
* *Amplified Cascading Flux:* 24 instances
* *Async & Concurrency (weighted view):* 562
* *State Mutation (weighted view):* 286
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 309`, Calls & Signatures With Arguments `args: 91`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* State Mutation `state_mutation: 238`, Duplicated Logic `duplicate_logic: 32`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* Public / Exported Surface `api: 82`, Async & Concurrency `concurrency: 142`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 71`, Documentation Blocks `doc: 18`, Test Assertions `test: 147`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` asyncio, azure.core.credentials, azure.core.credentials_async, azure.core.exceptions, azure.core.pipeline, azure.core.pipeline.policies, azure.core.pipeline.policies._authentication, azure.core.pipeline.transport...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_core-1.39.0/tests/test_serialization.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.508)
- **Top Global Matches:** file_cluster_12: 7.508, file_cluster_5: 7.712, file_cluster_7: 9.801
- **Magnitude:** 1020.64 | **LOC:** 2113 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 1.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (34.3%), Complexity Load (formerly Cognitive Load) (29.3%), Connectivity (formerly Api Exposure) (12.3%)
- **Documentation Coverage:** 81.0198% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_6c_flattened_with_readonly_exclusion` **(Defensive Guards)** (Impact: 14.2)
    * *Intent:* """Flattened model with readonly properties and exclude_readonly behavior"""
  * `test_6a_flattened_container_with_backcompat` **(Defensive Guards)** (Impact: 13.9)
    * *Intent:* """Flattened property where container has backcompat (keys_property → keys)"""
  * `test_6b_flattened_properties_with_backcompat` **(Defensive Guards)** (Impact: 13.7)
    * *Intent:* """Flattened properties themselves have backcompat (type_property → type)"""
  * `_expand_value` **(Stateful Encapsulated Methods)** (Impact: 9.3)
  * `__setattr__` **(Compute Cores)** (Impact: 8.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 354
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 734`, Calls & Signatures With Arguments `args: 169`, Function Declarations `func_start: 165`, Class / Struct Declarations `class_start: 69`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 49`, State Mutation `state_mutation: 318`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 37`, Unreferenced Definitions `unreferenced_by_name: 83`
* *Architecture:* Public / Exported Surface `api: 188`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 453`, Documentation Blocks `doc: 21`, Test Assertions `test: 96`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` azure.core.exceptions, azure.core.serialization, base64, dataclasses, datetime, enum, io, json...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_core-1.39.0/tests/async_tests/test_base_polling_async.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.276)
- **Top Global Matches:** file_cluster_15: 7.276, file_cluster_12: 7.839, file_cluster_13: 7.867
- **Magnitude:** 897.12 | **LOC:** 864 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 1.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (59.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (46.9%)
- **Documentation Coverage:** 95.0617% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mock_update` **(Many-Argument Workhorses)** (Impact: 19.9)
  * `test_post_final_state_via` **(Many-Argument Workhorses)** (Impact: 19.8)
    * *Intent:* # Test POST LRO with both Location and Operation-Location CLIENT.http_request_type = http_request CL...
  * `test_post` **(Many-Argument Workhorses)** (Impact: 18.5)
    * *Intent:* # Test POST LRO with both Location and Operation-Location # The initial response contains both Locat...
  * `mock_send` **(Many-Argument Workhorses)** (Impact: 17.9)
  * `test_post_resource_location` **(Many-Argument Workhorses)** (Impact: 10.9)
    * *Intent:* # ResourceLocation # The initial response contains both Location and Operation-Location, a 202 and n...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 54 instances
* *Amplified Cascading Flux:* 48 instances
* *Async & Concurrency (weighted view):* 342
* *State Mutation (weighted view):* 285
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 203`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 189`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 42`, Async & Concurrency `concurrency: 72`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 4`, Test Assertions `test: 61`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` azure.core, azure.core.exceptions, azure.core.pipeline, azure.core.pipeline._tools, azure.core.pipeline.transport, azure.core.polling, azure.core.polling.async_base_polling, azure.core.polling.base_polling...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_core-1.39.0/tests/async_tests/test_basic_transport_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.176)
- **Top Global Matches:** file_cluster_12: 7.176, file_cluster_13: 8.3, file_cluster_15: 8.318
- **Magnitude:** 849.9 | **LOC:** 1119 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 1.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (51.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_recursive_multipart_receive` **(Defensive Guards)** (Impact: 7.8)
  * `test_multipart_receive_with_multiple_changesets` **(Many-Argument Workhorses)** (Impact: 7.4)
  * `test_multipart_receive` **(Defensive Guards)** (Impact: 6.7)
  * `test_multipart_receive_with_combination_changeset_first` **(Defensive Guards)** (Impact: 6.4)
  * `test_multipart_receive_with_combination_changeset_middle` **(Defensive Guards)** (Impact: 6.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 74 instances
* *Amplified Cascading Flux:* 24 instances
* *Async & Concurrency (weighted view):* 478
* *State Mutation (weighted view):* 175
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 209`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 127`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 44`, Async & Concurrency `concurrency: 108`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Test Assertions `test: 92`, Resource Cleanup (close/free/dispose) `cleanup: 31`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` aiohttp, asyncio, azure.core.exceptions, azure.core.pipeline, azure.core.pipeline.policies, azure.core.pipeline.transport, azure.core.pipeline.transport._aiohttp, azure.core.rest._http_response_impl_async...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_core-1.39.0/tests/async_tests/test_rest_response_backcompat_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.413)
- **Top Global Matches:** file_cluster_13: 8.413, file_cluster_16: 9.01, file_cluster_15: 9.734
- **Magnitude:** 803.84 | **LOC:** 374 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_test_response_set_attrs` **(Stateful Encapsulated Methods)** (Impact: 7.6)
  * `test_response_stream_download` **(Defensive Guards)** (Impact: 6.5)
  * `test_response_stream_download_trio` **(Defensive Guards)** (Impact: 5.5)
  * `_test_response_attr_parity` **(Encapsulated Accessors)** (Impact: 5.4)
  * `test_response_parts` **(Annotated & Test Methods)** (Impact: 4.1)
    * *Intent:* # there's no support for trio + multipart rn old_request = _create_multiapart_request(PipelineTransp...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 88 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 548
* *State Mutation (weighted view):* 99
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 170`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 77`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* Public / Exported Surface `api: 35`, Async & Concurrency `concurrency: 108`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Test Assertions `test: 68`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` azure.core.pipeline, azure.core.pipeline.transport, azure.core.rest, pytest, pytest_asyncio, rest_client_async, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_core-1.39.0/tests/test_authentication.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.735)
- **Top Global Matches:** file_cluster_15: 7.735, file_cluster_13: 8.122, file_cluster_16: 8.287
- **Magnitude:** 712.84 | **LOC:** 1223 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 1.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.1%), Complexity Load (formerly Cognitive Load) (22.5%), Connectivity (formerly Api Exposure) (11.2%)
- **Documentation Coverage:** 60.2339% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(Defensive Guards)** (Impact: 9.5)
  * `send` **(Stateful Encapsulated Methods)** (Impact: 9.0)
  * `test_auth_header_stripped_after_cross_domain_redirect_with_retry` **(Defensive Guards)** (Impact: 7.3)
    * *Intent:* """After a cross-domain redirect, if the redirected-to endpoint returns a retryable status code, the...
  * `test_challenge_auth_header_stripped_after_redirect` **(Stateful Encapsulated Methods)** (Impact: 7.1)
    * *Intent:* """Assuming the SensitiveHeaderCleanupPolicy is in the pipeline, the authorization header should be ...
  * `test_bearer_policy_on_challenge_exception_chaining` **(Defensive Guards)** (Impact: 6.5)
    * *Intent:* """Test that exceptions during on_challenge are chained with HttpResponseError"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 360
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 327`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 312`, Duplicated Logic `duplicate_logic: 26`, Unreferenced Definitions `unreferenced_by_name: 42`
* *Architecture:* Public / Exported Surface `api: 90`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 125`, Documentation Blocks `doc: 34`, Test Assertions `test: 185`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` azure.core, azure.core.credentials, azure.core.exceptions, azure.core.pipeline, azure.core.pipeline.policies, azure.core.pipeline.policies._authentication, azure.core.pipeline.transport, base64...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_core-1.39.0/tests/async_tests/test_rest_stream_responses_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.84)
- **Top Global Matches:** file_cluster_12: 8.84, file_cluster_13: 9.874, file_cluster_7: 10.542
- **Magnitude:** 692.8 | **LOC:** 272 | **CtrlFlow:** 5.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 1.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_cannot_read_after_stream_consumed` **(Type Conversions)** (Impact: 4.0)
  * `test_iter_read_back_and_forth` **(Annotated & Test Methods)** (Impact: 3.7)
    * *Intent:* # thanks to McCoy Patiño for this test! # while this test may look like it's exposing buggy behavior...
  * `test_iter_bytes` **(Defensive Guards)** (Impact: 3.4)
  * `test_stream_with_return_pipeline_response` **(Defensive Guards)** (Impact: 3.4)
  * `test_compress_plain_no_header` **(Annotated & Test Methods)** (Impact: 3.3)
    * *Intent:* # thanks to Xiang Yan for this test! request = HttpRequest("GET", "/streams/string") async with clie...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 85 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 515
* *State Mutation (weighted view):* 99
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 136`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 53`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 90`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Test Assertions `test: 51`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` azure.core.exceptions, azure.core.rest, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_core-1.39.0/tests/test_base_polling.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.855)
- **Top Global Matches:** file_cluster_15: 6.855, file_cluster_12: 7.416, file_cluster_13: 7.691
- **Magnitude:** 597.22 | **LOC:** 1001 | **CtrlFlow:** 4.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 1.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (57.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (37.2%), Connectivity (formerly Api Exposure) (10.8%)
- **Documentation Coverage:** 86.9565% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_post_final_state_via` **(Many-Argument Workhorses)** (Impact: 20.9)
    * *Intent:* # Test POST LRO with both Location and Operation-Location CLIENT.http_request_type = http_request CL...
  * `mock_update` **(Many-Argument Workhorses)** (Impact: 20.1)
  * `test_post` **(Many-Argument Workhorses)** (Impact: 18.6)
    * *Intent:* # Test POST LRO with both Location and Operation-Location # The initial response contains both Locat...
  * `mock_send` **(Many-Argument Workhorses)** (Impact: 18.1)
  * `test_post_resource_location` **(Many-Argument Workhorses)** (Impact: 10.9)
    * *Intent:* # ResourceLocation # The initial response contains both Location and Operation-Location, a 202 and n...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 310
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 209`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 216`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* Public / Exported Surface `api: 45`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 71`, Documentation Blocks `doc: 8`, Test Assertions `test: 64`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 17):` azure.core, azure.core.exceptions, azure.core.pipeline, azure.core.pipeline._tools, azure.core.pipeline.policies._utils, azure.core.pipeline.transport, azure.core.polling, azure.core.polling.base_polling...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_core-1.39.0/tests/async_tests/test_rest_http_response_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.755)
- **Top Global Matches:** file_cluster_13: 7.755, file_cluster_11: 8.999, file_cluster_15: 9.259
- **Magnitude:** 560.64 | **LOC:** 317 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 1.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (22.5%), Connectivity (formerly Api Exposure) (10.9%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multipart_encode_non_seekable_filelike` **(C Struct Operations)** (Impact: 2.7)
    * *Intent:* """ Test that special readable but non-seekable filelike objects are supported, at the cost of readi...
  * `test_raise_for_status` **(Annotated & Test Methods)** (Impact: 2.4)
    * *Intent:* # response = await client.send_request( # HttpRequest("GET", "/basic/string"), # ) # response.raise_...
  * `test_response` **(Defensive Guards)** (Impact: 2.2)
  * `test_response_no_charset_with_ascii_content` **(Defensive Guards)** (Impact: 2.2)
    * *Intent:* """ A response with ascii encoded content should decode correctly, even with no charset specified. "...
  * `test_text_and_encoding` **(Defensive Guards)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 73 instances
* *Async & Concurrency (weighted view):* 442
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 138`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 33`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 28`, Async & Concurrency `concurrency: 77`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 63`, Documentation Blocks `doc: 7`, Test Assertions `test: 52`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` azure.core.exceptions, azure.core.pipeline.transport, azure.core.rest, azure.core.rest._aiohttp, io, pytest, utils, zlib
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_core-1.39.0/azure/core/pipeline/policies/_universal.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.853)
- **Top Global Matches:** file_cluster_5: 6.853, file_cluster_12: 8.959, file_cluster_7: 9.282
- **Magnitude:** 555.22 | **LOC:** 766 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **19**; blast radius 11.123; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 55.102% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deserialize_from_text` **(Many-Argument Workhorses)** (Impact: 28.2)
  * `on_request` **(Defensive Guards)** (Impact: 26.2)
  * `on_response` **(Many-Argument Workhorses)** (Impact: 24.2)
  * `on_request` **(Type Conversions)** (Impact: 16.8)
    * *Intent:* """Updates with the given request id before sending the request to the next policy. :param request: ...
  * `on_request` **(Defensive Guards)** (Impact: 14.2)
    * *Intent:* """Logs HTTP request to the DEBUG logger. :param request: The PipelineRequest object. :type request:...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 89 instances
* *State Mutation (weighted view):* 300
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, State Mutation `state_mutation: 122`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 26`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.123
  * `Betweenness (structural):` 0.016782 | `Closeness (structural):` 0.281771
  * `Imports (Out-Degree: 8):` ...rest, ...rest._rest_py3, ..transport, ..transport._base, ._base, azure.core, azure.core.exceptions, azure.core.pipeline...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `azure_core-1.39.0/azure/core/pipeline/transport/_base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.057)
- **Top Global Matches:** file_cluster_5: 7.057, file_cluster_7: 10.594, file_cluster_12: 11.156
- **Magnitude:** 458.88 | **LOC:** 866 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **46** in-repo importer(s); it depends on **17**; blast radius 53.792; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.1%), Connectivity (formerly Api Exposure) (70.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 43.2099% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_request` **(Many-Argument Workhorses)** (Impact: 33.0)
  * `set_formdata_body` **(Compute Cores)** (Impact: 18.1)
    * *Intent:* """Set form-encoded data as the body of the request. :param data: The request field data. :type data...
  * `format_url` **(Defensive Guards)** (Impact: 11.2)
    * *Intent:* """Format request URL with the client base URL, unless the supplied URL is already absolute. Note th...
  * `_urljoin` **(Stateful Encapsulated Methods)** (Impact: 10.1)
    * *Intent:* """Append to end of base URL without losing query parameters. :param str base_url: The base URL. :pa...
  * `_format_url_section` **(Stateful Encapsulated Methods)** (Impact: 10.0)
    * *Intent:* """String format the template with the kwargs, auto-skip sections of the template that are NOT in th...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 188
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 118`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 47`, State Mutation `state_mutation: 86`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 40`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 44`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 53.792
  * `Betweenness (structural):` 0.037524 | `Closeness (structural):` 0.376373
  * `Imports (Out-Degree: 7):` ...utils._pipeline_transport_rest_shared, ...utils._utils, __future__, abc, azure.core.exceptions, azure.core.pipeline, azure.core.pipeline.policies, azure.core.rest._helpers...
  * `Imported By (In-Degree: 46):` (Excluded from Brief to save tokens)

### `azure_core-1.39.0/azure/core/polling/base_polling.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.129)
- **Top Global Matches:** file_cluster_5: 6.129, file_cluster_12: 7.675, file_cluster_7: 8.859
- **Magnitude:** 457.12 | **LOC:** 1051 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **17**; blast radius 2.008; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (42.2%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_final_get_url` **(Compute Cores)** (Impact: 19.3)
  * `get_continuation_token` **(Defensive Guards)** (Impact: 15.9)
    * *Intent:* """Get a continuation token that can be used to recreate this poller. :rtype: str :return: An opaque...
  * `initialize` **(Stateful Encapsulated Methods)** (Impact: 11.1)
  * `from_continuation_token` **(Many-Argument Workhorses)** (Impact: 8.6)
  * `request_status` **(Type Conversions)** (Impact: 8.6)
    * *Intent:* """Do a simple GET to this status link. This method re-inject 'x-ms-client-request-id'. :param str s...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 48 instances
* *State Mutation (weighted view):* 200
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 162`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 104`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 61`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.008
  * `Betweenness (structural):` 0.001884 | `Closeness (structural):` 0.03258
  * `Imports (Out-Degree: 15):` ..PipelineClient, .._enum_meta, ..exceptions, ..pipeline, ..pipeline._tools, ..pipeline.policies._utils, ..pipeline.transport, ..rest...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `azure_core-1.39.0/tests/async_tests/test_retry_policy_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.059)
- **Top Global Matches:** file_cluster_12: 8.059, file_cluster_16: 8.809, file_cluster_15: 8.853
- **Magnitude:** 429.86 | **LOC:** 413 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 1.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.2%), Complexity Load (formerly Cognitive Load) (42.3%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(Stateful Encapsulated Methods)** (Impact: 20.8)
  * `test_retry_seekable_file` **(Stateful Encapsulated Methods)** (Impact: 16.5)
  * `send` **(Stateful Encapsulated Methods)** (Impact: 4.5)
  * `test_retry_seekable_stream` **(C Struct Operations)** (Impact: 4.4)
  * `test_timeout_defaults` **(Annotated & Test Methods)** (Impact: 3.8)
    * *Intent:* """When "timeout" is not set, the policy should not override the transport's timeout configuration""...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 26 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 171
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 151`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 93`, Duplicated Logic `duplicate_logic: 16`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 32`, Async & Concurrency `concurrency: 41`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Documentation Blocks `doc: 5`, Test Assertions `test: 42`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` asyncio, azure.core.configuration, azure.core.exceptions, azure.core.pipeline, azure.core.pipeline.policies, azure.core.pipeline.transport, cStringIO, io...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_core-1.39.0/tests/async_tests/test_tracing_decorator_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.498)
- **Top Global Matches:** file_cluster_12: 8.498, file_cluster_13: 9.007, file_cluster_15: 10.167
- **Magnitude:** 427.74 | **LOC:** 354 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 1.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (30.1%), Guard Balance (formerly Safety Score) (28.0%)
- **Documentation Coverage:** 66.1017% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 5.1)
  * `make_request` **(Parameter Forwarders)** (Impact: 4.5)
  * `verify_request` **(Defensive Guards)** (Impact: 3.7)
  * `test_decorator_raise_exception` **(Defensive Guards)** (Impact: 3.0)
    * *Intent:* """Test that an exception is recorded as an error event."""
  * `test_span_complicated` **(Defensive Guards)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 39 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 269
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 190`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 36`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 32`, Async & Concurrency `concurrency: 74`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 71`, Documentation Blocks `doc: 11`, Test Assertions `test: 56`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` azure.core.pipeline, azure.core.pipeline.policies, azure.core.pipeline.transport, azure.core.settings, azure.core.tracing, azure.core.tracing.decorator_async, mock, opentelemetry.trace...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_core-1.39.0/tests/test_basic_transport.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.208)
- **Top Global Matches:** file_cluster_12: 7.208, file_cluster_15: 8.121, file_cluster_13: 8.357
- **Magnitude:** 424.04 | **LOC:** 1385 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 1.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.1%), Complexity Load (formerly Cognitive Load) (16.1%), Connectivity (formerly Api Exposure) (9.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multipart_receive_with_empty_changeset` **(Defensive Guards)** (Impact: 13.3)
  * `test_multipart_receive_with_multiple_changesets` **(Many-Argument Workhorses)** (Impact: 7.4)
  * `test_multipart_receive_with_combination_changeset_last` **(Defensive Guards)** (Impact: 6.5)
  * `test_multipart_receive_with_combination_changeset_first` **(Defensive Guards)** (Impact: 6.4)
  * `test_multipart_receive_with_combination_changeset_middle` **(Defensive Guards)** (Impact: 6.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 222
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 233`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 172`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 38`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 108`, Test Assertions `test: 80`, Resource Cleanup (close/free/dispose) `cleanup: 30`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` azure.core.exceptions, azure.core.pipeline, azure.core.pipeline._tools, azure.core.pipeline.policies, azure.core.pipeline.transport, azure.core.pipeline.transport._base, azure.core.rest._http_response_impl, collections...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_core-1.39.0/tests/async_tests/test_pipeline_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.757)
- **Top Global Matches:** file_cluster_13: 8.757, file_cluster_15: 8.761, file_cluster_11: 8.87
- **Magnitude:** 421.24 | **LOC:** 412 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 1.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (48.3%), Guard Balance (formerly Safety Score) (44.7%)
- **Documentation Coverage:** 98.4127% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_add_custom_policy` **(Defensive Guards)** (Impact: 6.6)
  * `test_no_cleanup_policy_when_redirect_policy_is_empty` **(Defensive Guards)** (Impact: 3.4)
  * `test_sans_io_exception` **(Annotated & Test Methods)** (Impact: 2.9)
  * `test_conf_async_trio_auth_policy_concurrent` **(Annotated & Test Methods)** (Impact: 2.6)
  * `request` **(Defensive Guards)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 30 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 207
* *State Mutation (weighted view):* 105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 157`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 99`, Duplicated Logic `duplicate_logic: 3`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 36`, Async & Concurrency `concurrency: 57`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 1`, Test Assertions `test: 44`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 24):` aiohttp, azure.core, azure.core.configuration, azure.core.credentials, azure.core.exceptions, azure.core.pipeline, azure.core.pipeline.policies, azure.core.pipeline.transport...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_core-1.39.0/tests/async_tests/test_rest_headers_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.686)
- **Top Global Matches:** file_cluster_12: 8.686, file_cluster_13: 9.641, file_cluster_7: 10.94
- **Magnitude:** 418.32 | **LOC:** 229 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (24.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_response_headers` **(Encapsulated Accessors)** (Impact: 3.3)
  * `_get_response_headers` **(Encapsulated Accessors)** (Impact: 3.1)
  * `test_response_headers_case_insensitive` **(Defensive Guards)** (Impact: 2.7)
  * `test_headers_response` **(Defensive Guards)** (Impact: 2.5)
  * `test_headers_response_items` **(Defensive Guards)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 53 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 318
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 37`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 53`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 63`, Test Assertions `test: 36`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` aiohttp, azure.core.rest, azure.core.rest._aiohttp, platform, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_core-1.39.0/azure/core/pipeline/transport/_aiohttp.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.058)
- **Top Global Matches:** file_cluster_12: 7.058, file_cluster_5: 7.242, file_cluster_7: 9.931
- **Magnitude:** 406.58 | **LOC:** 605 | **CtrlFlow:** 12.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **28**; blast radius 10.826; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (69.4%), Guard Balance (formerly Safety Score) (64.6%)
- **Documentation Coverage:** 68.4211% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(Many-Argument Workhorses)** (Impact: 37.1)
  * `text` **(Defensive Guards)** (Impact: 19.2)
    * *Intent:* """Return the whole body as a string. If encoding is not provided, rely on aiohttp auto-detection. :...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 13.2)
  * `_build_ssl_config` **(Stateful Encapsulated Methods)** (Impact: 13.1)
    * *Intent:* """Build the SSL configuration. :param tuple cert: Cert information :param bool verify: SSL verifica...
  * `__anext__` **(Defensive Guards)** (Impact: 11.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 10 instances
* *Amplified Cascading Flux:* 39 instances
* *Async & Concurrency (weighted view):* 73
* *State Mutation (weighted view):* 153
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 75`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 23`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 14`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.826
  * `Betweenness (structural):` 0.010403 | `Closeness (structural):` 0.276539
  * `Imports (Out-Degree: 11):` ...rest, ...rest._aiohttp, ...utils._pipeline_transport_rest_shared, .._tools, .._tools_async, ._base, ._base_async, __future__...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `azure_core-1.39.0/tests/async_tests/test_streaming_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.507)
- **Top Global Matches:** file_cluster_13: 7.507, file_cluster_11: 8.731, file_cluster_15: 9.114
- **Magnitude:** 399.6 | **LOC:** 177 | **CtrlFlow:** 6.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (58.5%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_decompress_compressed_no_header_offline` **(Annotated & Test Methods)** (Impact: 4.1)
    * *Intent:* # expect compressed text client = AsyncPipelineClient("") async with client: request = http_request(...
  * `test_compress_compressed_no_header_offline` **(Annotated & Test Methods)** (Impact: 4.0)
    * *Intent:* # expect compressed text client = AsyncPipelineClient("") async with client: request = http_request(...
  * `test_decompress_plain_no_header_offline` **(Annotated & Test Methods)** (Impact: 4.0)
    * *Intent:* # expect plain text client = AsyncPipelineClient("") async with client: request = http_request(metho...
  * `test_compress_plain_header_offline` **(Annotated & Test Methods)** (Impact: 4.0)
    * *Intent:* # expect plain text client = AsyncPipelineClient("") async with client: request = http_request(metho...
  * `test_compress_compressed_header_offline` **(Annotated & Test Methods)** (Impact: 4.0)
    * *Intent:* # expect compressed text client = AsyncPipelineClient("") async with client: request = http_request(...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 45 instances
* *Amplified Cascading Flux:* 10 instances
* *Async & Concurrency (weighted view):* 273
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 53`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 48`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 35`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` azure.core, azure.core.exceptions, os, pytest, utils, zlib
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_core-1.39.0/azure/core/pipeline/policies/_retry.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.703)
- **Top Global Matches:** file_cluster_5: 8.703, file_cluster_12: 10.976, file_cluster_7: 11.04
- **Magnitude:** 365.46 | **LOC:** 577 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **13**; blast radius 7.38; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 43.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `increment` **(Many-Argument Workhorses)** (Impact: 48.9)
  * `send` **(Many-Argument Workhorses)** (Impact: 22.2)
    * *Intent:* """Sends the PipelineRequest object to the next policy. Uses retry settings if necessary. :param req...
  * `_configure_positions` **(Stateful Encapsulated Methods)** (Impact: 19.2)
  * `_configure_timeout` **(Stateful Encapsulated Methods)** (Impact: 15.0)
  * `is_retry` **(Many-Argument Workhorses)** (Impact: 13.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 163
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 81`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 18`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.38
  * `Betweenness (structural):` 0.005911 | `Closeness (structural):` 0.254281
  * `Imports (Out-Degree: 9):` ..._enum_meta, ._base, ._utils, azure.core.configuration, azure.core.exceptions, azure.core.pipeline, azure.core.pipeline.transport, azure.core.rest...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `azure_core-1.39.0/azure/core/serialization.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 11.777)
- **Top Global Matches:** file_cluster_5: 11.777, file_cluster_14: 12.074, file_cluster_7: 13.472
- **Magnitude:** 338.6 | **LOC:** 492 | **CtrlFlow:** 30.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 11.134; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (40.8%)
- **Documentation Coverage:** 37.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `as_attribute_dict` **(Defensive Guards)** (Impact: 34.1)
    * *Intent:* """Convert an object to a dictionary of its attributes. Made solely for backcompatibility with the l...
  * `_as_attribute_dict_value` **(Stateful Encapsulated Methods)** (Impact: 14.3)
  * `_timedelta_as_isostr` **(Stateful Encapsulated Methods)** (Impact: 14.0)
    * *Intent:* """Converts a datetime.timedelta object into an ISO 8601 formatted string, e.g. 'P4DT12H30M05S' Func...
  * `get_backcompat_attr_name` **(Compute Cores)** (Impact: 13.7)
    * *Intent:* """Get the backcompat attribute name for a given attribute. This function takes an attribute name an...
  * `get_deserializer` **(Compute Cores)** (Impact: 11.7)
    * *Intent:* """Gets the appropriate deserializer for a class. It first checks the type dictionary for a direct t...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 145
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 82`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 54`, State Mutation `state_mutation: 55`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.134
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.210797
  * `Imports (Out-Degree: 0):` base64, datetime, functools, json, typing
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `azure_core-1.39.0/tests/async_tests/test_rest_polling_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.908)
- **Top Global Matches:** file_cluster_13: 7.908, file_cluster_11: 10.207, file_cluster_16: 10.232
- **Magnitude:** 337.8 | **LOC:** 146 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (32.7%), Connectivity (formerly Api Exposure) (10.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_continuation_token` **(Annotated & Test Methods)** (Impact: 2.5)
  * `lro_poller` **(Encapsulated Accessors)** (Impact: 2.1)
  * `_callback` **(Encapsulated Accessors)** (Impact: 2.0)
  * `test_post_with_location_and_operation_location_headers` **(Annotated & Test Methods)** (Impact: 1.6)
  * `test_post_with_location_and_operation_location_headers_no_body` **(Annotated & Test Methods)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 43 instances
* *Async & Concurrency (weighted view):* 273
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`
* *Risk/State:* State Mutation `state_mutation: 17`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 58`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Test Assertions `test: 35`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` azure.core.exceptions, azure.core.polling, azure.core.polling.async_base_polling, azure.core.rest, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_core-1.39.0/tests/test_pipeline.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.686)
- **Top Global Matches:** file_cluster_13: 7.686, file_cluster_15: 7.73, file_cluster_11: 8.357
- **Magnitude:** 331.22 | **LOC:** 550 | **CtrlFlow:** 2.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 1.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.7%), Complexity Load (formerly Cognitive Load) (39.7%), Connectivity (formerly Api Exposure) (12.3%)
- **Documentation Coverage:** 98.8764% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_request_text` **(Defensive Guards)** (Impact: 9.5)
  * `test_add_custom_policy` **(Defensive Guards)** (Impact: 5.9)
  * `test_basic_requests_separate_session` **(Defensive Guards)** (Impact: 4.3)
  * `test_basic_requests` **(Defensive Guards)** (Impact: 4.1)
  * `test_basic_options_requests` **(Defensive Guards)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 180
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 177`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 152`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 40`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 48`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 83`, Documentation Blocks `doc: 1`, Test Assertions `test: 65`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 18):` azure.core, azure.core.configuration, azure.core.exceptions, azure.core.pipeline, azure.core.pipeline._base, azure.core.pipeline.policies, azure.core.pipeline.transport, azure.core.pipeline.transport._base...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_core-1.39.0/tests/test_tracing_policy.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.466)
- **Top Global Matches:** file_cluster_15: 7.466, file_cluster_12: 7.85, file_cluster_13: 8.197
- **Magnitude:** 315.9 | **LOC:** 669 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 1.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.7%), Connectivity (formerly Api Exposure) (10.3%)
- **Documentation Coverage:** 53.125% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_distributed_tracing_policy_with_user_agent` **(Defensive Guards)** (Impact: 4.9)
    * *Intent:* """Test policy working with user agent."""
  * `test_distributed_tracing_policy_solo` **(Defensive Guards)** (Impact: 4.6)
    * *Intent:* """Test policy with no other policy and happy path"""
  * `test_span_retry_attributes` **(Defensive Guards)** (Impact: 4.6)
    * *Intent:* """Test that the retry count is added to the span attributes."""
  * `test_span_namer` **(Defensive Guards)** (Impact: 4.3)
  * `test_distributed_tracing_policy_with_user_agent_policy` **(Defensive Guards)** (Impact: 4.3)
    * *Intent:* """Test policy when used with the UserAgentPolicy."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 238`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 173`, Duplicated Logic `duplicate_logic: 12`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 125`, Documentation Blocks `doc: 20`, Test Assertions `test: 44`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` azure.core.pipeline, azure.core.pipeline.policies, azure.core.pipeline.transport, azure.core.settings, azure.core.tracing._abstract_span, azure.core.tracing._models, logging, opentelemetry.instrumentation.requests...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_core-1.39.0/tests/test_rest_http_request.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.42)
- **Top Global Matches:** file_cluster_12: 6.42, file_cluster_15: 9.231, file_cluster_11: 9.356
- **Magnitude:** 286.6 | **LOC:** 611 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 1.32; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (35.7%), Complexity Load (formerly Cognitive Load) (18.5%), Connectivity (formerly Api Exposure) (12.5%)
- **Documentation Coverage:** 98.4615% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_request_policies_chain` **(Defensive Guards)** (Impact: 3.8)
  * `_comparer` **(Encapsulated Accessors)** (Impact: 3.6)
  * `test_per_call_policies_old_then_new` **(Defensive Guards)** (Impact: 3.2)
  * `test_iterator_content` **(Defensive Guards)** (Impact: 2.7)
    * *Intent:* # NOTE: in httpx, content reads out the actual value. Don't do that (yet) in azure rest def hello_wo...
  * `test_complicated_json` **(I/O & Config Routines)** (Impact: 2.6)
    * *Intent:* # thanks to Sean Kane for this test! input = { "EmptyByte": "", "EmptyUnicode": "", "SpacesOnlyByte"...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 208`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 88`, Duplicated Logic `duplicate_logic: 3`, Unreferenced Definitions `unreferenced_by_name: 49`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 71`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 94`, Documentation Blocks `doc: 3`, Test Assertions `test: 56`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.32
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` azure.core, azure.core.configuration, azure.core.pipeline._tools, azure.core.pipeline.policies, azure.core.rest, collections, collections.abc, io...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `azure_core-1.39.0/tests/test_rest_stream_responses.py` (PYTHON) | Magnitude: 200.4 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 166), Structural Keywords (return/def/void/export) (structural_boundaries: 122), Variable Declarations (core_var_decl: 66), snake_case Names (design_snake_case: 66)
- `azure_core-1.39.0/tests/test_polling.py` (PYTHON) | Magnitude: 128.34 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 156), Structural Keywords (return/def/void/export) (structural_boundaries: 98), State Mutation (state_mutation: 49), Variable Declarations (core_var_decl: 45)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `azure_core-1.39.0/tests/async_tests/test_pipeline_async.py` (PYTHON) | Magnitude: 421.24 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 248), Structural Keywords (return/def/void/export) (structural_boundaries: 157), Variable Declarations (core_var_decl: 116), snake_case Names (design_snake_case: 116)
- `azure_core-1.39.0/tests/async_tests/test_authentication_async.py` (PYTHON) | Magnitude: 1171.48 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 545), Structural Keywords (return/def/void/export) (structural_boundaries: 309), State Mutation (state_mutation: 238), Variable Declarations (core_var_decl: 203)
- `azure_core-1.39.0/tests/test_pipeline.py` (PYTHON) | Magnitude: 331.22 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 313), Structural Keywords (return/def/void/export) (structural_boundaries: 177), State Mutation (state_mutation: 152), Variable Declarations (core_var_decl: 149)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `azure_core-1.39.0/tests/testserver_tests/coretestserver/coretestserver/test_routes/__init__.py` (PYTHON) | Magnitude: 17.4 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Imports & Includes (import: 9), Space Indentation (indent_spaces: 9), Public / Exported Surface (api: 1)
- `azure_core-1.39.0/azure/core/pipeline/policies/__init__.py` (PYTHON) | Magnitude: 17.98 | Delta: **0.138** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Imports & Includes (import: 12), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `azure_core-1.39.0/tests/test_enums.py` (PYTHON) | Magnitude: 5.68 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 10), Defensive Checks (assert/try/guards) (safety: 9), Variable Declarations (core_var_decl: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `azure_core-1.39.0/azure/core/tracing/common.py` (PYTHON) | Magnitude: 31.24 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Branches & Conditionals (branch: 6), Imports & Includes (import: 6)
- `azure_core-1.39.0/azure/core/utils/_connection_string_parser.py` (PYTHON) | Magnitude: 33.64 | Delta: **0.215** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Branches & Conditionals (branch: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 5), State Mutation (state_mutation: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `azure_core-1.39.0/azure/core/pipeline/policies/_custom_hook.py` (PYTHON) | Magnitude: 46.08 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 16), State Mutation (state_mutation: 11), Branches & Conditionals (branch: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `azure_core-1.39.0/azure/core/pipeline/transport/__init__.py` -> **Severity: 5.16** (Bridge: 0.0516 * Flux: 99.9982%)
- `azure_core-1.39.0/azure/core/pipeline/transport/_base.py` -> **Severity: 3.752** (Bridge: 0.0375 * Flux: 100.0%)
- `azure_core-1.39.0/azure/core/exceptions.py` -> **Severity: 2.7** (Bridge: 0.027 * Flux: 100.0%)
- `azure_core-1.39.0/azure/core/pipeline/policies/_distributed_tracing.py` -> **Severity: 2.589** (Bridge: 0.0259 * Flux: 100.0%)
- `azure_core-1.39.0/azure/core/pipeline/policies/_universal.py` -> **Severity: 1.678** (Bridge: 0.0168 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `azure_core-1.39.0/azure/core/pipeline/__init__.py` -> **Severity: 31.83** (Embedded: 0.3607 * Error Risk: 88.2344%)
- `azure_core-1.39.0/azure/core/pipeline/transport/_base.py` -> **Severity: 30.505** (Embedded: 0.3764 * Error Risk: 81.0506%)
- `azure_core-1.39.0/azure/core/exceptions.py` -> **Severity: 30.367** (Embedded: 0.3791 * Error Risk: 80.1006%)
- `azure_core-1.39.0/azure/core/rest/_rest_py3.py` -> **Severity: 28.661** (Embedded: 0.3583 * Error Risk: 80.0%)
- `azure_core-1.39.0/azure/core/utils/_utils.py` -> **Severity: 25.342** (Embedded: 0.3081 * Error Risk: 82.2574%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `azure_core-1.39.0/azure/core/pipeline/transport/__init__.py` -> **Severity: 4562.5** (Blast Radius: 45.625 * Doc Risk: 100.0%)
- `azure_core-1.39.0/azure/core/pipeline/__init__.py` -> **Severity: 4546.364** (Blast Radius: 49.417 * Doc Risk: 92.0%)
- `azure_core-1.39.0/azure/core/exceptions.py` -> **Severity: 2839.249** (Blast Radius: 34.071 * Doc Risk: 83.3333%)
- `azure_core-1.39.0/azure/core/utils/_utils.py` -> **Severity: 2624.781** (Blast Radius: 32.305 * Doc Risk: 81.25%)
- `azure_core-1.39.0/azure/core/pipeline/transport/_base.py` -> **Severity: 2324.347** (Blast Radius: 53.792 * Doc Risk: 43.2099%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 7764 call pairs -- scoped 44.4%, unique 0.0%, ambiguous 11.4%, external 44.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 7764 | 44.4% | 0.0% | 11.4% | 44.2% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 165 source files by call graph, 0 headers by include count, 24 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `azure_core-1.39.0/azure/core/pipeline/__init__.py` | 50 (+1 possible) | 119 | 208 |
| `azure_core-1.39.0/azure/core/exceptions.py` | 28 (+34 possible) | 55 | 32 |
| `azure_core-1.39.0/azure/core/rest/_aiohttp.py` | 26 (+2 possible) | 54 | 132 |
| `azure_core-1.39.0/azure/core/pipeline/transport/_base.py` | 24 (+35 possible) | 96 | 45 |
| `azure_core-1.39.0/azure/core/pipeline/policies/_universal.py` | 20 | 57 | 7 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 68 | 68 | 0 |
| requests | 18 | 19 | 0 |
| flask | 11 | 11 | 0 |
| mock | 11 | 11 | 0 |
| typing_extensions | 9 | 9 | 0 |
| aiohttp | 8 | 9 | 0 |
| trio | 8 | 8 | 0 |
| devtools_testutils | 5 | 5 | 0 |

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
