# ARCHITECTURAL_BRIEF: aiobotocore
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
- **Scope:** 62 analyzed artifact(s), 9254 LOC.
- **Load-bearing artifact:** `aiobotocore-3.3.0/aiobotocore/_helpers.py` -- 8 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `aiobotocore-3.3.0/tests/test_patches.py` -- pulls in 28 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `aiobotocore-3.3.0/tests/test_basic_s3.py` at magnitude 1264.1 (structural weight, not risk).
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
| Total Artifacts | 69 |
| Analyzed Artifacts (Scanned) | 62 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 7 |
| Total LOC | 9254 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 89.9% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4679 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3956 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.2432 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 9 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 58 | 9254 | 93.5% |
| PLAINTEXT | 4 | 0 | 6.5% |

## 4.1 SOURCE ENCODINGS
All 62 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 26%, Encapsulated Accessors Files 15%, Many-Argument Workhorses Files 15%, Data / Markup / Trivial 13%, Parameter Forwarders Files 13%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 58 | 93.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 4 | 6.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 7*

**Composition by Extension & Reason:**
- `no_extension`: 2x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rst`: 2x Excluded (Unsupported Extension: '.rst')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 50.4 | 50.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 82.5 | 56.3 | 56.7 | 50.7 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 6.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 17.5 | 2.4 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 64.6 | 20.4 | 14.0 | 3.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 87.2 | 100.0 | 100.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 53.1 | 91.8 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 7.0 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 89.4 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 56 | 19 | 3 | `aiobotocore-3.3.0/tests/test_basic_s3.py` |
| cleanup | 108 | 28 | 3 | `aiobotocore-3.3.0/tests/test_plugin_context.py` |
| guards | 663 | 50 | 23 | `aiobotocore-3.3.0/aiobotocore/credentials.py` |
| danger | 200 | 34 | 10 | `aiobotocore-3.3.0/aiobotocore/credentials.py` |
| concurrency | 933 | 51 | 34 | `aiobotocore-3.3.0/tests/test_basic_s3.py` |
| connectivity | 461 | 55 | 18 | `aiobotocore-3.3.0/aiobotocore/credentials.py` |
| io | 50 | 12 | 3 | `aiobotocore-3.3.0/tests/test_basic_s3.py` |
| crypto | 5 | 4 | 0 | `aiobotocore-3.3.0/aiobotocore/httpxsession.py` |
| ipc | 3 | 1 | 0 | `aiobotocore-3.3.0/aiobotocore/credentials.py` |
| time | 10 | 5 | 0 | `aiobotocore-3.3.0/aiobotocore/credentials.py` |
| serialization | 7 | 4 | 0 | `aiobotocore-3.3.0/aiobotocore/utils.py` |
| regex | 3 | 1 | 0 | `aiobotocore-3.3.0/tests/test_version.py` |
| events | 93 | 22 | 4 | `aiobotocore-3.3.0/aiobotocore/utils.py` |
| tests | 278 | 23 | 12 | `aiobotocore-3.3.0/tests/test_basic_s3.py` |
| docs | 81 | 19 | 3 | `aiobotocore-3.3.0/tests/test_plugin_context.py` |
| debt | 42 | 17 | 2 | `aiobotocore-3.3.0/aiobotocore/httpchecksum.py` |
| mutation | 3714 | 56 | 127 | `aiobotocore-3.3.0/aiobotocore/credentials.py` |
| dead_code | 138 | 24 | 6 | `aiobotocore-3.3.0/tests/test_basic_s3.py` |
| credential | 0 | 0 | 0 | - |
| threat | 9 | 2 | 0 | `aiobotocore-3.3.0/tests/test_response.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.4592**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `aiobotocore-3.3.0/tests/test_basic_s3.py` (Hits: 16)
- `aiobotocore-3.3.0/tests/test_response.py` (Hits: 7)
- `aiobotocore-3.3.0/aiobotocore/httpchecksum.py` (Hits: 6)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **_helpers.py** (`aiobotocore-3.3.0/aiobotocore/_helpers.py`) — 8 inbound connections
2. **config.py** (`aiobotocore-3.3.0/aiobotocore/config.py`) — 6 inbound connections
3. **httpsession.py** (`aiobotocore-3.3.0/aiobotocore/httpsession.py`) — 6 inbound connections
4. **parsers.py** (`aiobotocore-3.3.0/aiobotocore/parsers.py`) — 5 inbound connections
5. **session.py** (`aiobotocore-3.3.0/aiobotocore/session.py`) — 5 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_patches.py** (`aiobotocore-3.3.0/tests/test_patches.py`) — 28 outbound dependencies
2. **client.py** (`aiobotocore-3.3.0/aiobotocore/client.py`) — 20 outbound dependencies
3. **test_version.py** (`aiobotocore-3.3.0/tests/test_version.py`) — 18 outbound dependencies
4. **httpxsession.py** (`aiobotocore-3.3.0/aiobotocore/httpxsession.py`) — 17 outbound dependencies
5. **credentials.py** (`aiobotocore-3.3.0/aiobotocore/credentials.py`) — 16 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Stateful Encapsulated Methods)** (@ `aiobotocore-3.3.0/aiobotocore/httpxsession.py`) -> Impact: **64.5** | LOC: 89
- `_create_client` **(Many-Argument Workhorses)** (@ `aiobotocore-3.3.0/aiobotocore/session.py`) -> Impact: **64.0** | LOC: 127
- `_build_endpoint_resolver` **(Many-Argument Workhorses)** (@ `aiobotocore-3.3.0/aiobotocore/args.py`) -> Impact: **50.1** | LOC: 73
- `_validate_connector_args` **(Defensive Guards)** (@ `aiobotocore-3.3.0/aiobotocore/config.py`) -> Impact: **44.7** | LOC: 62
- `redirect_from_error` **(Many-Argument Workhorses)** (@ `aiobotocore-3.3.0/aiobotocore/utils.py`) -> Impact: **37.9** | LOC: 122
- `sign` **(Many-Argument Workhorses)** (@ `aiobotocore-3.3.0/aiobotocore/signers.py`) -> Impact: **37.2** | LOC: 65
- `get_auth_instance` **(Many-Argument Workhorses)** (@ `aiobotocore-3.3.0/aiobotocore/signers.py`) -> Impact: **34.0** | LOC: 45
- `redirect_from_error` **(Many-Argument Workhorses)** (@ `aiobotocore-3.3.0/aiobotocore/utils.py`) -> Impact: **31.6** | LOC: 94
- `__anext__` **(Compute Cores)** (@ `aiobotocore-3.3.0/aiobotocore/paginate.py`) -> Impact: **28.0** | LOC: 79
- `_get_boto_module_versions` **(Defensive Guards)** (@ `aiobotocore-3.3.0/tests/test_version.py`) -> Impact: **24.9** | LOC: 48

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `aiobotocore-3.3.0/aiobotocore` | 30 | 7072.24 | 76.42% | 12.53% |
| `aiobotocore-3.3.0/tests` | 23 | 3367.4 | 15.36% | 0.0% |
| `aiobotocore-3.3.0/aiobotocore/retries` | 5 | 323.66 | 55.84% | 0.0% |
| `aiobotocore-3.3.0/aiobotocore.egg-info` | 4 | 4.34 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `aiobotocore-3.3.0/aiobotocore/httpchecksum.py` -> **99.9818%** Exposure
- `aiobotocore-3.3.0/aiobotocore/retryhandler.py` -> **99.7671%** Exposure
- `aiobotocore-3.3.0/aiobotocore/paginate.py` -> **75.458%** Exposure
- `aiobotocore-3.3.0/aiobotocore/stub.py` -> **37.7541%** Exposure
- `aiobotocore-3.3.0/aiobotocore/httpxsession.py` -> **14.1176%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `aiobotocore-3.3.0/aiobotocore/configprovider.py` -> **100.0%** Exposure
- `aiobotocore-3.3.0/aiobotocore/discovery.py` -> **100.0%** Exposure
- `aiobotocore-3.3.0/aiobotocore/handlers.py` -> **100.0%** Exposure
- `aiobotocore-3.3.0/aiobotocore/httpchecksum.py` -> **100.0%** Exposure
- `aiobotocore-3.3.0/aiobotocore/httpsession.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `aiobotocore-3.3.0/tests/test_basic_s3.py` -> **32** Orphaned Functions | **0** Duplicates
- `aiobotocore-3.3.0/tests/test_plugin_context.py` -> **23** Orphaned Functions | **0** Duplicates
- `aiobotocore-3.3.0/tests/test_response.py` -> **19** Orphaned Functions | **0** Duplicates
- `aiobotocore-3.3.0/tests/test_adaptive.py` -> **14** Orphaned Functions | **0** Duplicates
- `aiobotocore-3.3.0/tests/test_config.py` -> **7** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `303` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `aiobotocore-3.3.0/tests/test_basic_s3.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.189)
- **Top Global Matches:** file_cluster_15: 8.189, file_cluster_12: 8.206, file_cluster_13: 8.286
- **Magnitude:** 1264.1 | **LOC:** 672 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 8.677; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (55.7%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_get_object_stream_wrapper` **(Defensive Guards)** (Impact: 15.1)
  * `test_result_key_iters` **(Defensive Guards)** (Impact: 13.3)
  * `test_can_paginate_iterator` **(Defensive Guards)** (Impact: 10.8)
  * `test_presign_with_existing_query_string_values` **(Defensive Guards)** (Impact: 10.2)
    * *Intent:* # 'Content-Disposition' not supported by moto yet
  * `test_presign_sigv4` **(Defensive Guards)** (Impact: 10.1)
    * *Intent:* # moto host will be localhost
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 130 instances
* *Amplified Cascading Flux:* 59 instances
* *Async & Concurrency (weighted view):* 798
* *State Mutation (weighted view):* 249
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 221`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 131`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 33`, Async & Concurrency `concurrency: 148`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 65`, Test Assertions `test: 67`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.677
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` aiobotocore, aiobotocore.response, aiobotocore.retries.adaptive, aioitertools, base64, botocore.retries.adaptive, collections, hashlib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiobotocore-3.3.0/aiobotocore/credentials.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.17)
- **Top Global Matches:** file_cluster_16: 6.17, file_cluster_15: 6.859, file_cluster_12: 7.543
- **Magnitude:** 1178.14 | **LOC:** 1320 | **CtrlFlow:** 8.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **16**; blast radius 14.514; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 86.9919% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `refresh_credentials` **(Compute Cores)** (Impact: 18.2)
    * *Intent:* """Refreshes login credentials, including saving them to the cache."""
  * `_load_creds_via_assume_role` **(Stateful Encapsulated Methods)** (Impact: 12.7)
  * `create_credential_resolver` **(Many-Argument Workhorses)** (Impact: 12.5)
    * *Intent:* """Create a default credential resolver. This creates a pre-configured credential resolver that incl...
  * `_resolve_credentials_from_profile` **(Stateful Encapsulated Methods)** (Impact: 11.9)
  * `_get_provider` **(Stateful Encapsulated Methods)** (Impact: 10.5)
    * *Intent:* """Return a credential provider by its canonical name. :type canonical_name: str :param canonical_na...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 63 instances
* *Amplified Cascading Flux:* 98 instances
* *Async & Concurrency (weighted view):* 405
* *State Mutation (weighted view):* 377
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 271`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 181`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* Public / Exported Surface `api: 72`, Async & Concurrency `concurrency: 90`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 12`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.514
  * `Betweenness (structural):` 0.003402 | `Closeness (structural):` 0.080706
  * `Imports (Out-Degree: 4):` aiobotocore._helpers, aiobotocore.config, aiobotocore.tokens, aiobotocore.utils, asyncio, botocore, botocore.compat, botocore.credentials...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `aiobotocore-3.3.0/aiobotocore/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.607)
- **Top Global Matches:** file_cluster_16: 6.607, file_cluster_12: 7.14, file_cluster_15: 7.692
- **Magnitude:** 875.22 | **LOC:** 794 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **10**; blast radius 23.665; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 85.4545% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `redirect_from_error` **(Many-Argument Workhorses)** (Impact: 37.9)
  * `redirect_from_error` **(Many-Argument Workhorses)** (Impact: 31.6)
  * `_get_request` **(Stateful Encapsulated Methods)** (Impact: 17.4)
  * `_fetch_metadata_token` **(Defensive Guards)** (Impact: 15.0)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 13.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 53 instances
* *Amplified Cascading Flux:* 59 instances
* *Async & Concurrency (weighted view):* 351
* *State Mutation (weighted view):* 250
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 173`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 132`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 26`, Async & Concurrency `concurrency: 86`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 5`, Locks & Synchronization `sync_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 23.665
  * `Betweenness (structural):` 0.005237 | `Closeness (structural):` 0.10929
  * `Imports (Out-Degree: 1):` aiobotocore.httpsession, asyncio, botocore.awsrequest, botocore.exceptions, botocore.utils, contextlib, functools, inspect...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `aiobotocore-3.3.0/aiobotocore/signers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.375)
- **Top Global Matches:** file_cluster_12: 6.375, file_cluster_15: 7.877, file_cluster_16: 9.06
- **Magnitude:** 578.3 | **LOC:** 552 | **CtrlFlow:** 10.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 13.47; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sign` **(Many-Argument Workhorses)** (Impact: 37.2)
  * `get_auth_instance` **(Many-Argument Workhorses)** (Impact: 34.0)
  * `generate_presigned_post` **(Many-Argument Workhorses)** (Impact: 19.5)
  * `_choose_signer` **(Many-Argument Workhorses)** (Impact: 17.6)
  * `generate_presigned_post` **(Many-Argument Workhorses)** (Impact: 12.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 24 instances
* *Amplified Cascading Flux:* 67 instances
* *Async & Concurrency (weighted view):* 154
* *State Mutation (weighted view):* 232
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 98`
* *Architecture:* Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 34`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 13.47
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.063232
  * `Imports (Out-Degree: 0):` botocore, botocore.auth, botocore.compat, botocore.exceptions, botocore.signers, botocore.tokens, botocore.utils, datetime
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `aiobotocore-3.3.0/aiobotocore/client.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.111)
- **Top Global Matches:** file_cluster_16: 6.111, file_cluster_15: 6.832, file_cluster_12: 6.879
- **Magnitude:** 512.62 | **LOC:** 645 | **CtrlFlow:** 8.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **20**; blast radius 11.191; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 80.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_resolve_endpoint_ruleset` **(Many-Argument Workhorses)** (Impact: 22.1)
  * `_register_endpoint_discovery` **(Stateful Encapsulated Methods)** (Impact: 21.6)
  * `_make_api_call` **(Many-Argument Workhorses)** (Impact: 20.3)
  * `create_client` **(Many-Argument Workhorses)** (Impact: 18.1)
  * `_convert_to_request_dict` **(Many-Argument Workhorses)** (Impact: 15.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 17 instances
* *Amplified Cascading Flux:* 52 instances
* *Async & Concurrency (weighted view):* 117
* *State Mutation (weighted view):* 200
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 96`
* *Architecture:* Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 32`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.191
  * `Betweenness (structural):` 0.019217 | `Closeness (structural):` 0.053651
  * `Imports (Out-Degree: 11):` .args, .context, .credentials, .discovery, .httpchecksum, .paginate, .retries, .utils...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `aiobotocore-3.3.0/aiobotocore/httpchecksum.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.042)
- **Top Global Matches:** file_cluster_16: 6.042, file_cluster_15: 6.974, file_cluster_11: 9.088
- **Magnitude:** 433.92 | **LOC:** 302 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 12.886; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Complexity Load (formerly Cognitive Load) (99.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read` **(Stateful Encapsulated Methods)** (Impact: 18.5)
    * *Intent:* # Normalize "read all" size values to None if size is not None and size <= 0: size = None # If the u...
  * `handle_checksum_body` **(Many-Argument Workhorses)** (Impact: 17.7)
  * `_apply_request_trailer_checksum` **(Stateful Encapsulated Methods)** (Impact: 12.0)
  * `apply_request_checksum` **(Compute Cores)** (Impact: 11.0)
  * `readinto` **(Compute Cores)** (Impact: 9.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 59 instances
* *Async & Concurrency (weighted view):* 98
* *State Mutation (weighted view):* 191
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 73`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.886
  * `Betweenness (structural):` 0.001844 | `Closeness (structural):` 0.086578
  * `Imports (Out-Degree: 2):` aiobotocore._helpers, aiobotocore.response, botocore.httpchecksum, httpx, io
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `aiobotocore-3.3.0/tests/test_response.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.713)
- **Top Global Matches:** file_cluster_11: 7.713, file_cluster_12: 8.195, file_cluster_15: 8.237
- **Magnitude:** 421.96 | **LOC:** 209 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 8.677; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (50.3%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assert_lines` **(Defensive Guards)** (Impact: 3.9)
    * *Intent:* # https://github.com/boto/botocore/blob/develop/tests/unit/test_response.py
  * `read` **(Parameter Forwarders)** (Impact: 3.7)
  * `_tolist` **(Encapsulated Accessors)** (Impact: 3.1)
  * `test_streaming_line_iter_chunk_sizes` **(Interface Declarations)** (Impact: 2.4)
  * `test_streaming_line_abstruse_newline_standard` **(Interface Declarations)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 45 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 279
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 53`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 25`, Async & Concurrency `concurrency: 54`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Test Assertions `test: 27`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.677
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` aiobotocore, aiobotocore.response, asyncio, botocore.exceptions, io, pytest, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiobotocore-3.3.0/aiobotocore/endpoint.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.452)
- **Top Global Matches:** file_cluster_16: 6.452, file_cluster_15: 7.113, file_cluster_12: 7.357
- **Magnitude:** 378.06 | **LOC:** 351 | **CtrlFlow:** 8.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 15.738; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 88.2353% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_endpoint` **(Many-Argument Workhorses)** (Impact: 17.7)
  * `convert_to_response_dict` **(Compute Cores)** (Impact: 15.6)
    * *Intent:* """Convert an HTTP response object to a request dict. This converts the HTTP response object to a di...
  * `_send_request` **(Stateful Encapsulated Methods)** (Impact: 14.0)
  * `_do_get_response` **(Many-Argument Workhorses)** (Impact: 10.2)
  * `_needs_retry` **(Stateful Encapsulated Methods)** (Impact: 9.5)
    * *Intent:* # NOTE: The only line changed here changing time.sleep to asyncio.sleep
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 25 instances
* *Amplified Cascading Flux:* 26 instances
* *Async & Concurrency (weighted view):* 159
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 55`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 34`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.738
  * `Betweenness (structural):` 0.006603 | `Closeness (structural):` 0.081402
  * `Imports (Out-Degree: 4):` aiobotocore.httpchecksum, aiobotocore.httpsession, aiobotocore.parsers, aiobotocore.response, asyncio, botocore.endpoint, botocore.hooks, httpx
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `aiobotocore-3.3.0/aiobotocore/session.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.285)
- **Top Global Matches:** file_cluster_4: 7.285, file_cluster_12: 8.454, file_cluster_16: 8.724
- **Magnitude:** 293.68 | **LOC:** 284 | **CtrlFlow:** 7.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **15**; blast radius 29.573; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 87.8788% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_create_client` **(Many-Argument Workhorses)** (Impact: 64.0)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 5.6)
    * *Intent:* # noinspection PyMissingConstructor
  * `get_credentials` **(Encapsulated Accessors)** (Impact: 3.1)
  * `get_available_regions` **(Defensive Guards)** (Impact: 3.0)
  * `get_service_data` **(Parameter Forwarders)** (Impact: 2.8)
    * *Intent:* """ Retrieve the fully merged data associated with a service. """
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 14 instances
* *Amplified Cascading Flux:* 20 instances
* *Async & Concurrency (weighted view):* 87
* *State Mutation (weighted view):* 83
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 43`
* *Architecture:* Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 17`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 29.573
  * `Betweenness (structural):` 0.039891 | `Closeness (structural):` 0.081967
  * `Imports (Out-Degree: 10):` .__version__, .client, .configprovider, .context, .credentials, .hooks, .parsers, .retryhandler...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `aiobotocore-3.3.0/aiobotocore/httpsession.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.255)
- **Top Global Matches:** file_cluster_12: 7.255, file_cluster_5: 9.154, file_cluster_16: 9.459
- **Magnitude:** 279.22 | **LOC:** 293 | **CtrlFlow:** 12.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **14**; blast radius 43.722; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.3%), Guard Balance (formerly Safety Score) (71.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 24.6)
  * `send` **(Defensive Guards)** (Impact: 18.5)
  * `_create_connector` **(Stateful Encapsulated Methods)** (Impact: 15.2)
  * `_setup_proxy_ssl_context` **(Stateful Encapsulated Methods)** (Impact: 13.4)
  * `_chunked` **(Encapsulated Accessors)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 39 instances
* *Async & Concurrency (weighted view):* 53
* *State Mutation (weighted view):* 128
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 50`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 43.722
  * `Betweenness (structural):` 0.008151 | `Closeness (structural):` 0.136612
  * `Imports (Out-Degree: 3):` ._constants, ._endpoint_helpers, aiobotocore.awsrequest, aiohttp, aiohttp.client, asyncio, botocore.httpsession, concurrent.futures...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `aiobotocore-3.3.0/tests/test_adaptive.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.786)
- **Top Global Matches:** file_cluster_15: 7.786, file_cluster_12: 7.911, file_cluster_16: 8.734
- **Magnitude:** 265.46 | **LOC:** 200 | **CtrlFlow:** 3.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 8.677; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (52.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (46.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_can_change_max_capacity_lower` **(Defensive Guards)** (Impact: 4.9)
    * *Intent:* # Requests at 1 TPS. self.timestamp_sequences.extend([1, 2, 3, 4, 5]) token_bucket = self.create_tok...
  * `test_can_retrieve_at_max_send_rate` **(Defensive Guards)** (Impact: 4.8)
  * `test_can_acquire_amount` **(Defensive Guards)** (Impact: 3.6)
  * `test_acquiring_blocks_when_capacity_reached` **(Defensive Guards)** (Impact: 2.6)
    * *Intent:* # This is 1 token every 0.1 seconds. token_bucket = self.create_token_bucket(max_rate=10) self.times...
  * `create_token_bucket` **(Parameter Forwarders)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 24 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 147
* *State Mutation (weighted view):* 56
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 42`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 27`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 1`, Test Assertions `test: 20`, Locks & Synchronization `sync_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.677
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` aiobotocore.retries, botocore.exceptions, botocore.retries, pytest, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiobotocore-3.3.0/aiobotocore/response.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.145)
- **Top Global Matches:** file_cluster_15: 6.145, file_cluster_16: 7.32, file_cluster_11: 8.298
- **Magnitude:** 263.54 | **LOC:** 203 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 27.331; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.2%), Connectivity (formerly Api Exposure) (58.3%)
- **Documentation Coverage:** 60.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read` **(Defensive Guards)** (Impact: 9.9)
    * *Intent:* """Read at most amt bytes from the stream. If the amt argument is omitted, read all data. """
  * `iter_lines` **(Compute Cores)** (Impact: 8.7)
    * *Intent:* """Return an iterator to yield lines from the raw stream. This is achieved by reading chunk of bytes...
  * `get_response` **(Compute Cores)** (Impact: 8.0)
  * `readinto` **(Defensive Guards)** (Impact: 6.2)
    * *Intent:* """Read bytes into a pre-allocated, writable bytes-like object b, and return the number of bytes rea...
  * `iter_chunks` **(Compute Cores)** (Impact: 5.6)
    * *Intent:* """Return an iterator to yield chunks of chunk_size bytes from the raw stream. """
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 16 instances
* *Async & Concurrency (weighted view):* 124
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 23`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 29`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 27.331
  * `Betweenness (structural):` 0.002186 | `Closeness (structural):` 0.104918
  * `Imports (Out-Degree: 1):` aiobotocore, aiohttp, aiohttp.client_exceptions, asyncio, botocore.response, wrapt
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `aiobotocore-3.3.0/aiobotocore/httpxsession.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 10.256)
- **Top Global Matches:** file_cluster_6: 10.256, file_cluster_4: 11.527, file_cluster_12: 16.125
- **Magnitude:** 263.02 | **LOC:** 276 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **17**; blast radius 15.96; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (94.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 64.5)
  * `send` **(Defensive Guards)** (Impact: 24.3)
  * `__aenter__` **(Stateful Encapsulated Methods)** (Impact: 8.1)
  * `to_async_iterable` **(Defensive Guards)** (Impact: 7.5)
  * `__aexit__` **(Encapsulated Accessors)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 31 instances
* *Async & Concurrency (weighted view):* 39
* *State Mutation (weighted view):* 100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 38`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.96
  * `Betweenness (structural):` 0.001366 | `Closeness (structural):` 0.078689
  * `Imports (Out-Degree: 3):` ._constants, __future__, aiobotocore._endpoint_helpers, aiobotocore.awsrequest, asyncio, botocore, botocore.awsrequest, botocore.httpsession...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `aiobotocore-3.3.0/aiobotocore/retryhandler.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.867)
- **Top Global Matches:** file_cluster_12: 6.867, file_cluster_16: 6.938, file_cluster_15: 7.41
- **Magnitude:** 253.48 | **LOC:** 221 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 11.191; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.8%), Complexity Load (formerly Cognitive Load) (93.7%)
- **Documentation Coverage:** 95.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_call` **(Stateful Encapsulated Methods)** (Impact: 20.9)
  * `create_checker_from_retry_config` **(Compute Cores)** (Impact: 18.9)
  * `_should_retry` **(Stateful Encapsulated Methods)** (Impact: 9.9)
  * `_call` **(Stateful Encapsulated Methods)** (Impact: 9.4)
  * `_check_response` **(Stateful Encapsulated Methods)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 27 instances
* *Async & Concurrency (weighted view):* 53
* *State Mutation (weighted view):* 84
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 30`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.191
  * `Betweenness (structural):` 0.000328 | `Closeness (structural):` 0.053651
  * `Imports (Out-Degree: 1):` ._helpers, botocore.retryhandler
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `aiobotocore-3.3.0/tests/test_plugin_context.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.557)
- **Top Global Matches:** file_cluster_15: 7.557, file_cluster_13: 8.186, file_cluster_12: 8.504
- **Magnitude:** 239.44 | **LOC:** 427 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 8.677; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (30.0%), Complexity Load (formerly Cognitive Load) (24.8%)
- **Documentation Coverage:** 16.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_plugin_context_prevents_infinite_loops` **(Defensive Guards)** (Impact: 5.0)
    * *Intent:* """Test that plugin context prevents infinite loops in credential providers."""
  * `mock_create_client` **(Parameter Forwarders)** (Impact: 4.0)
  * `test_create_nested_client_manages_plugin_context` **(Annotated & Test Methods)** (Impact: 3.5)
  * `test_create_nested_client_passes_kwargs` **(Parameter Forwarders)** (Impact: 3.4)
    * *Intent:* """Test that create_nested_client passes through all kwargs."""
  * `test_create_nested_client_resets_context_on_exception` **(Annotated & Test Methods)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 88
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 139`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 44`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* Public / Exported Surface `api: 30`, Async & Concurrency `concurrency: 23`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Documentation Blocks `doc: 29`, Test Assertions `test: 47`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.677
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` aiobotocore.config, aiobotocore.credentials, aiobotocore.utils, botocore.utils, os, pytest, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiobotocore-3.3.0/aiobotocore/paginate.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.956)
- **Top Global Matches:** file_cluster_4: 7.956, file_cluster_6: 9.844, file_cluster_12: 12.56
- **Magnitude:** 231.36 | **LOC:** 200 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 9.542; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__anext__` **(Compute Cores)** (Impact: 28.0)
  * `build_full_result` **(Defensive Guards)** (Impact: 16.5)
  * `search` **(Defensive Guards)** (Impact: 9.1)
  * `__anext__` **(Compute Cores)** (Impact: 6.0)
  * `result_key_iters` **(Parameter Forwarders)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 32 instances
* *Async & Concurrency (weighted view):* 50
* *State Mutation (weighted view):* 102
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 38`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.542
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.044627
  * `Imports (Out-Degree: 1):` .context, aioitertools, botocore.exceptions, botocore.paginate, botocore.useragent, botocore.utils, functools, jmespath
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `aiobotocore-3.3.0/aiobotocore/parsers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.353)
- **Top Global Matches:** file_cluster_12: 6.353, file_cluster_16: 7.72, file_cluster_15: 8.598
- **Magnitude:** 196.3 | **LOC:** 208 | **CtrlFlow:** 9.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **3**; blast radius 43.076; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.9%), Guard Balance (formerly Safety Score) (68.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 19.6)
  * `_do_parse` **(Stateful Encapsulated Methods)** (Impact: 8.8)
  * `_do_parse` **(Stateful Encapsulated Methods)** (Impact: 8.6)
  * `_handle_event_stream` **(Stateful Encapsulated Methods)** (Impact: 2.8)
  * `_handle_event_stream` **(Stateful Encapsulated Methods)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 16 instances
* *Async & Concurrency (weighted view):* 55
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 38`
* *Architecture:* Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 43.076
  * `Betweenness (structural):` 0.006612 | `Closeness (structural):` 0.15622
  * `Imports (Out-Degree: 2):` ._helpers, .eventstream, botocore.parsers
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `aiobotocore-3.3.0/aiobotocore/tokens.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.948)
- **Top Global Matches:** file_cluster_12: 6.948, file_cluster_16: 7.409, file_cluster_15: 8.424
- **Magnitude:** 181.2 | **LOC:** 174 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 14.275; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.8%), Guard Balance (formerly Safety Score) (67.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_refresh_access_token` **(Stateful Encapsulated Methods)** (Impact: 9.8)
  * `_protected_refresh` **(Stateful Encapsulated Methods)** (Impact: 7.0)
    * *Intent:* # This should only be called after acquiring the refresh lock # Another task may have already refres...
  * `_refresh` **(Stateful Encapsulated Methods)** (Impact: 6.2)
    * *Intent:* # If we don't need to refresh just return refresh_type = self._should_refresh() if not refresh_type:...
  * `_refresher` **(Stateful Encapsulated Methods)** (Impact: 5.3)
  * `_attempt_create_token` **(Stateful Encapsulated Methods)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 13 instances
* *Async & Concurrency (weighted view):* 71
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 31`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.275
  * `Betweenness (structural):` 0.001821 | `Closeness (structural):` 0.082992
  * `Imports (Out-Degree: 2):` aiobotocore.config, aiobotocore.utils, asyncio, botocore, botocore.compat, botocore.exceptions, botocore.tokens, datetime...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `aiobotocore-3.3.0/tests/test_dynamodb.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.702)
- **Top Global Matches:** file_cluster_13: 7.702, file_cluster_16: 8.752, file_cluster_15: 9.197
- **Magnitude:** 168.52 | **LOC:** 132 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 8.677; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_batch_write_scan` **(Defensive Guards)** (Impact: 5.0)
  * `test_waiter_table_exists` **(Stateful Encapsulated Methods)** (Impact: 2.6)
  * `test_get_item` **(Annotated & Test Methods)** (Impact: 2.4)
  * `test_delete_table` **(Annotated & Test Methods)** (Impact: 2.4)
  * `test_create_waiter` **(Annotated & Test Methods)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 118
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 18`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 23`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 19`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.677
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` aiobotocore.waiter, anyio, pytest, uuid
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiobotocore-3.3.0/tests/test_eventstreams.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.149)
- **Top Global Matches:** file_cluster_12: 6.149, file_cluster_7: 8.63, file_cluster_15: 8.986
- **Magnitude:** 165.86 | **LOC:** 148 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 8.677; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (66.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_kinesis_stream_json_parser` **(Many-Argument Workhorses)** (Impact: 14.6)
  * `test_eventstream_chunking` **(Defensive Guards)** (Impact: 4.2)
    * *Intent:* # These are the options passed to the EventStream class # during a normal run with botocore. operati...
  * `test_eventstream_no_iter` **(Compute Cores)** (Impact: 3.6)
    * *Intent:* # These are the options passed to the EventStream class # during a normal run with botocore. operati...
  * `__init__` **(Parameter Forwarders)** (Impact: 1.9)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 73
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 30`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.677
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` aiobotocore.eventstream, aiobotocore.parsers, anyio, contextlib, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiobotocore-3.3.0/aiobotocore/args.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.272)
- **Top Global Matches:** file_cluster_9: 7.272, file_cluster_12: 8.308, file_cluster_15: 8.961
- **Magnitude:** 161.56 | **LOC:** 225 | **CtrlFlow:** 7.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 9.542; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.5%), Complexity Load (formerly Cognitive Load) (67.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_build_endpoint_resolver` **(Many-Argument Workhorses)** (Impact: 50.1)
  * `get_client_args` **(Many-Argument Workhorses)** (Impact: 21.7)
    * *Intent:* # NOTE: we override this so we can pull out the custom AioConfig params and # use an AioEndpointCrea...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 18 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 77
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 41`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.542
  * `Betweenness (structural):` 0.003734 | `Closeness (structural):` 0.044627
  * `Imports (Out-Degree: 5):` .config, .endpoint, .parsers, .regions, .signers, botocore.args, botocore.parsers, botocore.serialize...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `aiobotocore-3.3.0/tests/test_sns.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.01)
- **Top Global Matches:** file_cluster_12: 7.01, file_cluster_7: 9.399, file_cluster_15: 9.455
- **Magnitude:** 144.62 | **LOC:** 106 | **CtrlFlow:** 4.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 8.677; role: Isolated/Orphan
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (52.4%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_creating_subscription` **(Defensive Guards)** (Impact: 9.2)
  * `_get_topic_policy` **(Stateful Encapsulated Methods)** (Impact: 2.7)
  * `test_topic_attributes` **(Defensive Guards)** (Impact: 2.7)
  * `test_publish_to_http` **(Parameter Forwarders)** (Impact: 2.5)
  * `test_platform_applications` **(Defensive Guards)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 95
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 16`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 20`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 9`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.677
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` botocore, json, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `aiobotocore-3.3.0/aiobotocore/discovery.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.638)
- **Top Global Matches:** file_cluster_12: 7.638, file_cluster_16: 8.763, file_cluster_9: 9.084
- **Magnitude:** 133.52 | **LOC:** 88 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 9.542; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (100.0%), Guard Balance (formerly Safety Score) (77.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `describe_endpoint` **(Compute Cores)** (Impact: 19.4)
  * `discover_endpoint` **(Many-Argument Workhorses)** (Impact: 9.6)
  * `_refresh_current_endpoints` **(Stateful Encapsulated Methods)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 17 instances
* *Async & Concurrency (weighted view):* 42
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.542
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.044627
  * `Imports (Out-Degree: 0):` botocore.discovery, inspect
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `aiobotocore-3.3.0/aiobotocore/retries/bucket.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.463)
- **Top Global Matches:** file_cluster_12: 7.463, file_cluster_7: 9.174, file_cluster_5: 9.523
- **Magnitude:** 121.34 | **LOC:** 115 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 25.699; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.4%), Complexity Load (formerly Cognitive Load) (58.3%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_acquire` **(Stateful Encapsulated Methods)** (Impact: 11.1)
  * `_set_max_rate` **(Encapsulated Accessors)** (Impact: 6.0)
    * *Intent:* # Before we can change the rate we need to fill any pending # tokens we might have based on the curr...
  * `_refill` **(Encapsulated Accessors)** (Impact: 3.3)
  * `__init__` **(Encapsulated Accessors)** (Impact: 2.8)
  * `acquire` **(Parameter Forwarders)** (Impact: 2.5)
    * *Intent:* """Acquire token or return amount of time until next token available. If block is True, then this me...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 10 instances
* *Async & Concurrency (weighted view):* 36
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 23`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 11`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.699
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.056529
  * `Imports (Out-Degree: 0):` asyncio, botocore.exceptions, botocore.retries.bucket
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `aiobotocore-3.3.0/aiobotocore/regions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.368)
- **Top Global Matches:** file_cluster_12: 7.368, file_cluster_7: 8.778, file_cluster_5: 9.817
- **Magnitude:** 112.34 | **LOC:** 117 | **CtrlFlow:** 13.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 10.299; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (76.7%), Guard Balance (formerly Safety Score) (66.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `construct_endpoint` **(Many-Argument Workhorses)** (Impact: 22.8)
  * `_get_provider_params` **(Stateful Encapsulated Methods)** (Impact: 12.9)
  * `_get_customized_builtins` **(Stateful Encapsulated Methods)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 37
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.299
  * `Betweenness (structural):` 0.000137 | `Closeness (structural):` 0.040353
  * `Imports (Out-Degree: 1):` aiobotocore._helpers, botocore.exceptions, botocore.regions, copy, logging
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `aiobotocore-3.3.0/aiobotocore/retryhandler.py` (PYTHON) | Magnitude: 253.48 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 173), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Variable Declarations (core_var_decl: 37), snake_case Names (design_snake_case: 37)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `aiobotocore-3.3.0/tests/test_endpoint.py` (PYTHON) | Magnitude: 16.26 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Test Assertions (test: 3), Variable Declarations (core_var_decl: 3)
- `aiobotocore-3.3.0/tests/test_basic_s3.py` (PYTHON) | Magnitude: 1264.1 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 419), Structural Keywords (return/def/void/export) (structural_boundaries: 221), Variable Declarations (core_var_decl: 184), Async & Concurrency (concurrency: 148)
- `aiobotocore-3.3.0/tests/test_adaptive.py` (PYTHON) | Magnitude: 265.46 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 134), Structural Keywords (return/def/void/export) (structural_boundaries: 67), State Mutation (state_mutation: 42), Variable Declarations (core_var_decl: 28)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `aiobotocore-3.3.0/tests/test_sqs.py` (PYTHON) | Magnitude: 92.54 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 19), State Mutation (state_mutation: 12)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `aiobotocore-3.3.0/aiobotocore/session.py` -> **Severity: 3.989** (Bridge: 0.0399 * Flux: 99.9992%)
- `aiobotocore-3.3.0/aiobotocore/client.py` -> **Severity: 1.922** (Bridge: 0.0192 * Flux: 99.9999%)
- `aiobotocore-3.3.0/aiobotocore/config.py` -> **Severity: 0.854** (Bridge: 0.0134 * Flux: 63.5647%)
- `aiobotocore-3.3.0/aiobotocore/httpsession.py` -> **Severity: 0.815** (Bridge: 0.0082 * Flux: 100.0%)
- `aiobotocore-3.3.0/aiobotocore/parsers.py` -> **Severity: 0.661** (Bridge: 0.0066 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `aiobotocore-3.3.0/aiobotocore/parsers.py` -> **Severity: 10.741** (Embedded: 0.1562 * Error Risk: 68.7525%)
- `aiobotocore-3.3.0/aiobotocore/httpsession.py` -> **Severity: 9.714** (Embedded: 0.1366 * Error Risk: 71.1031%)
- `aiobotocore-3.3.0/aiobotocore/utils.py` -> **Severity: 7.184** (Embedded: 0.1093 * Error Risk: 65.7305%)
- `aiobotocore-3.3.0/aiobotocore/httpchecksum.py` -> **Severity: 7.143** (Embedded: 0.0866 * Error Risk: 82.5036%)
- `aiobotocore-3.3.0/aiobotocore/awsrequest.py` -> **Severity: 7.096** (Embedded: 0.1265 * Error Risk: 56.1121%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `aiobotocore-3.3.0/aiobotocore/_helpers.py` -> **Severity: 9573.6** (Blast Radius: 95.736 * Doc Risk: 100.0%)
- `aiobotocore-3.3.0/aiobotocore/httpsession.py` -> **Severity: 4372.2** (Blast Radius: 43.722 * Doc Risk: 100.0%)
- `aiobotocore-3.3.0/aiobotocore/parsers.py` -> **Severity: 4307.6** (Blast Radius: 43.076 * Doc Risk: 100.0%)
- `aiobotocore-3.3.0/aiobotocore/context.py` -> **Severity: 4081.3** (Blast Radius: 40.813 * Doc Risk: 100.0%)
- `aiobotocore-3.3.0/aiobotocore/eventstream.py` -> **Severity: 3067.4** (Blast Radius: 30.674 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1860 call pairs -- scoped 26.5%, unique 0.0%, ambiguous 5.8%, external 67.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1860 | 26.5% | 0.0% | 5.8% | 67.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 55 source files by call graph, 0 headers by include count, 7 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `aiobotocore-3.3.0/aiobotocore/_helpers.py` | 8 | 12 | 19 |
| `aiobotocore-3.3.0/aiobotocore/config.py` | 7 | 13 | 16 |
| `aiobotocore-3.3.0/aiobotocore/parsers.py` | 7 | 11 | 17 |
| `aiobotocore-3.3.0/aiobotocore/client.py` | 6 (+1 possible) | 17 | 3 |
| `aiobotocore-3.3.0/aiobotocore/utils.py` | 5 | 19 | 18 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| botocore | 42 | 115 | 0 |
| pytest | 18 | 18 | 0 |
| httpx | 6 | 6 | 0 |
| aiohttp | 5 | 8 | 0 |
| anyio | 3 | 3 | 0 |
| aioitertools | 2 | 2 | 0 |
| dateutil | 2 | 3 | 0 |
| multidict | 2 | 2 | 0 |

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
