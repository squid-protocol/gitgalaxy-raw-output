# ARCHITECTURAL_BRIEF: google-auth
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
- **Scope:** 168 analyzed artifact(s), 31260 LOC.
- **Load-bearing artifact:** `google_auth-2.49.1/google/auth/exceptions.py` -- 90 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `google_auth-2.49.1/google/auth/transport/requests.py` -- pulls in 18 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `google_auth-2.49.1/tests/test_external_account.py` at magnitude 782.6 (structural weight, not risk).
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
| Total Artifacts | 192 |
| Analyzed Artifacts (Scanned) | 168 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 24 |
| Total LOC | 31260 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 87.5% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3259 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1829 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.6314 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 7 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 141 | 31065 | 83.9% |
| JSON | 21 | 195 | 12.5% |
| PLAINTEXT | 6 | 0 | 3.6% |

## 4.1 SOURCE ENCODINGS
All 168 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 33%, Data / Markup / Trivial 23%, Large Core Modules (3) 12%, Parameter Forwarders Files 11%, Many-Argument Workhorses Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 162 | 96.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 6 | 3.6% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 24*

**Composition by Extension & Reason:**
- `.pem`: 9x Excluded (Unsupported Extension: '.pem')
- `no_extension`: 4x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 288 LOC), 1x Excluded (Machine-Generated Source Code Signature: 374 LOC), 1x Excluded (Saturation: Line 44 exceeds 500 chars)
- `.typed`: 2x Excluded (Unsupported Extension: '.typed')
- `.rst`: 1x Excluded (Unsupported Extension: '.rst')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.pickle`: 1x Excluded (Unsupported Extension: '.pickle')
- `.pub`: 1x Excluded (Unsupported Extension: '.pub')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 63.1 | 17.4 | 10.9 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 42.6 | 49.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 16.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 9.7 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 78.8 | 12.2 | 8.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 13.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 38.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 6.4 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 52.6 | 56.2 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 10.7 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 256 | 48 | 4 | `google_auth-2.49.1/tests/test__default.py` |
| cleanup | 765 | 82 | 16 | `google_auth-2.49.1/tests/test_pluggable.py` |
| guards | 4039 | 118 | 52 | `google_auth-2.49.1/tests/test__default.py` |
| danger | 737 | 113 | 11 | `google_auth-2.49.1/google/auth/pluggable.py` |
| concurrency | 405 | 32 | 4 | `google_auth-2.49.1/tests/transport/aio/test_sessions.py` |
| connectivity | 2760 | 130 | 40 | `google_auth-2.49.1/tests/test__default.py` |
| io | 286 | 55 | 5 | `google_auth-2.49.1/tests/test__default.py` |
| crypto | 47 | 22 | 1 | `google_auth-2.49.1/google/auth/crypt/es.py` |
| ipc | 52 | 8 | 0 | `google_auth-2.49.1/tests/test_pluggable.py` |
| time | 366 | 36 | 4 | `google_auth-2.49.1/tests/test_external_account.py` |
| serialization | 248 | 52 | 3 | `google_auth-2.49.1/tests/test__default.py` |
| regex | 17 | 6 | 0 | `google_auth-2.49.1/google/auth/transport/_mtls_helper.py` |
| events | 12 | 3 | 0 | `google_auth-2.49.1/tests/compute_engine/test__mtls.py` |
| tests | 4446 | 60 | 90 | `google_auth-2.49.1/tests/transport/test__mtls_helper.py` |
| docs | 865 | 96 | 13 | `google_auth-2.49.1/google/auth/credentials.py` |
| debt | 80 | 17 | 0 | `google_auth-2.49.1/google/oauth2/service_account.py` |
| mutation | 14513 | 134 | 211 | `google_auth-2.49.1/tests/test_external_account.py` |
| dead_code | 1346 | 90 | 22 | `google_auth-2.49.1/tests/test_external_account.py` |
| credential | 85 | 25 | 1 | `google_auth-2.49.1/tests/test_aws.py` |
| threat | 1 | 1 | 0 | `google_auth-2.49.1/tests/test_aws.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.8214**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `google_auth-2.49.1/tests/test__default.py` (Hits: 32)
- `google_auth-2.49.1/tests/test_identity_pool.py` (Hits: 19)
- `google_auth-2.49.1/tests/test_jwt.py` (Hits: 17)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **exceptions.py** (`google_auth-2.49.1/google/auth/exceptions.py`) — 90 inbound connections
2. **_helpers.py** (`google_auth-2.49.1/google/auth/_helpers.py`) — 55 inbound connections
3. **credentials.py** (`google_auth-2.49.1/google/auth/credentials.py`) — 37 inbound connections
4. **environment_vars.py** (`google_auth-2.49.1/google/auth/environment_vars.py`) — 24 inbound connections
5. **__init__.py** (`google_auth-2.49.1/google/auth/transport/__init__.py`) — 23 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **requests.py** (`google_auth-2.49.1/google/auth/transport/requests.py`) — 18 outbound dependencies
2. **_default.py** (`google_auth-2.49.1/google/auth/_default.py`) — 15 outbound dependencies
3. **sessions.py** (`google_auth-2.49.1/google/auth/aio/transport/sessions.py`) — 13 outbound dependencies
4. **aws.py** (`google_auth-2.49.1/google/auth/aws.py`) — 13 outbound dependencies
5. **urllib3.py** (`google_auth-2.49.1/google/auth/transport/urllib3.py`) — 13 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `assert_underlying_credentials_refresh` **(Many-Argument Workhorses)** (@ `google_auth-2.49.1/tests/test_identity_pool.py`) -> Impact: **84.3** | LOC: 136
- `get` **(Many-Argument Workhorses)** (@ `google_auth-2.49.1/google/auth/compute_engine/_metadata.py`) -> Impact: **61.2** | LOC: 149
- `__init__` **(Stateful Encapsulated Methods)** (@ `google_auth-2.49.1/google/auth/identity_pool.py`) -> Impact: **48.2** | LOC: 124
- `__init__` **(Many-Argument Workhorses)** (@ `google_auth-2.49.1/google/auth/aws.py`) -> Impact: **47.2** | LOC: 105
- `make_mock_request` **(Many-Argument Workhorses)** (@ `google_auth-2.49.1/tests/test_aws.py`) -> Impact: **45.6** | LOC: 88
- `__init__` **(Stateful Encapsulated Methods)** (@ `google_auth-2.49.1/google/auth/compute_engine/credentials.py`) -> Impact: **45.0** | LOC: 78
- `refresh_grant` **(Many-Argument Workhorses)** (@ `google_auth-2.49.1/google/oauth2/reauth.py`) -> Impact: **37.6** | LOC: 92
- `request` **(Many-Argument Workhorses)** (@ `google_auth-2.49.1/google/auth/transport/requests.py`) -> Impact: **37.3** | LOC: 146
- `decode` **(Many-Argument Workhorses)** (@ `google_auth-2.49.1/google/auth/jwt.py`) -> Impact: **36.1** | LOC: 86
  * *Intent:* """Decode and verify a JWT. Args: token (str): The encoded JWT. certs (Union[str, bytes, Mapping[str, Union[str, bytes]]]): The certificate used to va...
- `request` **(Many-Argument Workhorses)** (@ `google_auth-2.49.1/google/auth/transport/_aiohttp_requests.py`) -> Impact: **34.9** | LOC: 129

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `google_auth-2.49.1/tests` | 28 | 6172.34 | 13.19% | 0.0% |
| `google_auth-2.49.1/google/auth` | 31 | 4187.96 | 25.75% | 34.11% |
| `google_auth-2.49.1/google/oauth2` | 16 | 2117.7 | 28.91% | 35.21% |
| `google_auth-2.49.1/tests/oauth2` | 13 | 2043.4 | 9.77% | 0.0% |
| `google_auth-2.49.1/google/auth/transport` | 10 | 1372.1 | 32.58% | 25.31% |
| `google_auth-2.49.1/tests/transport` | 8 | 1134.28 | 7.82% | 0.0% |
| `google_auth-2.49.1/tests/compute_engine` | 4 | 1034.66 | 9.61% | 0.0% |
| `google_auth-2.49.1/tests/transport/aio` | 3 | 956.04 | 33.33% | 0.0% |
| `google_auth-2.49.1/google/auth/compute_engine` | 4 | 616.88 | 22.88% | 33.12% |
| `google_auth-2.49.1/google/auth/aio/transport` | 4 | 589.72 | 43.4% | 28.84% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `google_auth-2.49.1/google/auth/metrics.py` -> **100.0%** Exposure
- `google_auth-2.49.1/google/auth/transport/_aiohttp_requests.py` -> **99.9975%** Exposure
- `google_auth-2.49.1/google/auth/_helpers.py` -> **99.9952%** Exposure
- `google_auth-2.49.1/google/auth/aio/credentials.py` -> **99.9447%** Exposure
- `google_auth-2.49.1/google/auth/api_key.py` -> **99.9447%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `google_auth-2.49.1/google/auth/_cloud_sdk.py` -> **100.0%** Exposure
- `google_auth-2.49.1/google/auth/_default_async.py` -> **100.0%** Exposure
- `google_auth-2.49.1/google/auth/_exponential_backoff.py` -> **100.0%** Exposure
- `google_auth-2.49.1/google/auth/_helpers.py` -> **100.0%** Exposure
- `google_auth-2.49.1/google/auth/aws.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `google_auth-2.49.1/tests/test_external_account.py` -> **81** Orphaned Functions | **0** Duplicates
- `google_auth-2.49.1/tests/test_identity_pool.py` -> **79** Orphaned Functions | **0** Duplicates
- `google_auth-2.49.1/tests/test__helpers.py` -> **76** Orphaned Functions | **2** Duplicates
- `google_auth-2.49.1/tests/test_aws.py` -> **56** Orphaned Functions | **0** Duplicates
- `google_auth-2.49.1/tests/test_impersonated_credentials.py` -> **56** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `google_auth-2.49.1/google/auth/crypt/_python_rsa.py` -> **100.0%** Exposure
- `google_auth-2.49.1/google/auth/metrics.py` -> **100.0%** Exposure
- `google_auth-2.49.1/tests/test_aws.py` -> **100.0%** Exposure
- `google_auth-2.49.1/google/auth/transport/_mtls_helper.py` -> **99.9999%** Exposure
- `google_auth-2.49.1/tests/data/es256_service_account.json` -> **99.9999%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `806` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `google_auth-2.49.1/tests/test_external_account.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.099)
- **Top Global Matches:** file_cluster_12: 8.099, file_cluster_15: 8.307, file_cluster_13: 8.749
- **Magnitude:** 782.6 | **LOC:** 2429 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 2.971; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.5%), Connectivity (formerly Api Exposure) (12.3%), Complexity Load (formerly Cognitive Load) (11.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assert_token_request_kwargs` **(Defensive Guards)** (Impact: 10.5)
  * `make_mock_request` **(Many-Argument Workhorses)** (Impact: 10.4)
  * `assert_impersonation_request_kwargs` **(Defensive Guards)** (Impact: 8.0)
  * `test_get_project_id_cloud_resource_manager_success` **(Many-Argument Workhorses)** (Impact: 6.7)
  * `test_refresh_impersonation_with_mtls_success` **(Many-Argument Workhorses)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 350
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 375`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 89`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 334`, Unreferenced Definitions `unreferenced_by_name: 81`
* *Architecture:* Public / Exported Surface `api: 125`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 223`, Documentation Blocks `doc: 37`, Test Assertions `test: 157`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.971
  * `Betweenness (structural):` 0.000382 | `Closeness (structural):` 0.005988
  * `Imports (Out-Degree: 7):` datetime, google.auth, google.auth.credentials, http.client, json, os, pytest, unittest...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `google_auth-2.49.1/tests/test_aws.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.029)
- **Top Global Matches:** file_cluster_15: 8.029, file_cluster_13: 8.074, file_cluster_16: 8.481
- **Magnitude:** 718.82 | **LOC:** 2459 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 2.715; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Guard Balance (formerly Safety Score) (50.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (11.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make_mock_request` **(Many-Argument Workhorses)** (Impact: 45.6)
  * `assert_aws_metadata_request_kwargs` **(Defensive Guards)** (Impact: 10.4)
  * `make_serialized_aws_signed_request` **(Many-Argument Workhorses)** (Impact: 6.8)
  * `test_refresh_success_with_impersonation_ignore_default_scopes` **(Many-Argument Workhorses)** (Impact: 6.5)
  * `test_refresh_success_with_impersonation_use_default_scopes` **(Many-Argument Workhorses)** (Impact: 6.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 323
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 225`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 267`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 56`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 97`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 102`, Documentation Blocks `doc: 16`, Test Assertions `test: 117`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.715
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` datetime, google.auth, google.auth.credentials, http.client, json, os, pytest, unittest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_auth-2.49.1/tests/test_identity_pool.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.546)
- **Top Global Matches:** file_cluster_12: 8.546, file_cluster_15: 8.763, file_cluster_13: 9.109
- **Magnitude:** 710.32 | **LOC:** 1830 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 2.715; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.5%), Complexity Load (formerly Cognitive Load) (15.0%), Connectivity (formerly Api Exposure) (12.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assert_underlying_credentials_refresh` **(Many-Argument Workhorses)** (Impact: 84.3)
  * `make_mock_response` **(Defensive Guards)** (Impact: 6.4)
  * `get_subject_token` **(Defensive Guards)** (Impact: 6.3)
  * `make_mock_request` **(Many-Argument Workhorses)** (Impact: 5.4)
  * `assert_token_request_kwargs` **(Defensive Guards)** (Impact: 5.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 273
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 264`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 87`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 203`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 79`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 101`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 90`, Documentation Blocks `doc: 6`, Test Assertions `test: 133`, Resource Cleanup (close/free/dispose) `cleanup: 33`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.715
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` OpenSSL, base64, datetime, google.auth, google.auth.credentials, http.client, json, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_auth-2.49.1/tests/transport/aio/test_sessions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.25)
- **Top Global Matches:** file_cluster_13: 8.25, file_cluster_12: 8.555, file_cluster_11: 9.192
- **Magnitude:** 622.1 | **LOC:** 337 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 2.715; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Many-Argument Workhorses)** (Impact: 6.7)
  * `mocked_content` **(Annotated & Test Methods)** (Impact: 3.3)
    * *Intent:* # Wrap async fixture within a synchronous fixture to suppress pytest.PytestRemovedIn9Warning # See h...
  * `read` **(Parameter Forwarders)** (Impact: 3.0)
  * `__init__` **(Encapsulated Accessors)** (Impact: 2.5)
  * `test_timeout_with_simple_async_task_out_of_bounds` **(Annotated & Test Methods)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 71 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 441
* *State Mutation (weighted view):* 72
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 66`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 34`, Async & Concurrency `concurrency: 86`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Test Assertions `test: 63`, Resource Cleanup (close/free/dispose) `cleanup: 36`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.715
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` aioresponses, asyncio, google.auth.aio.credentials, google.auth.aio.transport, google.auth.exceptions, pytest, typing, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_auth-2.49.1/tests/test_impersonated_credentials.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.105)
- **Top Global Matches:** file_cluster_12: 7.105, file_cluster_15: 9.095, file_cluster_13: 9.856
- **Magnitude:** 557.9 | **LOC:** 1313 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 2.715; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.4%), Complexity Load (formerly Cognitive Load) (29.8%), Credential Material (formerly Secrets Risk) (24.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make_request` **(Many-Argument Workhorses)** (Impact: 8.8)
  * `test_refresh_source_credentials` **(Compute Cores)** (Impact: 6.8)
  * `test_refresh_success` **(Many-Argument Workhorses)** (Impact: 5.3)
  * `_test_id_token_helper` **(Many-Argument Workhorses)** (Impact: 4.5)
  * `test_refresh_trust_boundary_lookup_fails_with_cached_data2` **(Many-Argument Workhorses)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 292
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 281`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 282`, Unreferenced Definitions `unreferenced_by_name: 56`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 71`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 122`, Test Assertions `test: 115`, Resource Cleanup (close/free/dispose) `cleanup: 36`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.715
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` copy, datetime, google.auth, google.auth.impersonated_credentials, google.oauth2, http.client, json, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_auth-2.49.1/tests/test__default.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.365)
- **Top Global Matches:** file_cluster_13: 8.365, file_cluster_15: 9.13, file_cluster_11: 9.425
- **Magnitude:** 538.42 | **LOC:** 1465 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 3.176; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (76.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (27.5%), Complexity Load (formerly Cognitive Load) (12.8%)
- **Documentation Coverage:** 97.3545% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_get_gcloud_sdk_credentials_suppresses_deprecation_warning` **(Defensive Guards)** (Impact: 6.7)
  * `test_get_explicit_environ_credentials_suppresses_deprecation_warning` **(Defensive Guards)** (Impact: 4.9)
  * `get_project_id_side_effect` **(Parameter Forwarders)** (Impact: 3.7)
    * *Intent:* # If no scopes are set, this will always return None. if not self.scopes: return None return mock.se...
  * `test_default_environ_external_credentials_project_from_env` **(Defensive Guards)** (Impact: 3.1)
  * `test_default_environ_external_credentials_legacy_project_from_env` **(Defensive Guards)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 184
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 413`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 94`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 180`
* *Architecture:* File & Network I/O `io: 32`, Public / Exported Surface `api: 141`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 270`, Documentation Blocks `doc: 10`, Test Assertions `test: 182`, Resource Cleanup (close/free/dispose) `cleanup: 30`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.176
  * `Betweenness (structural):` 0.001391 | `Closeness (structural):` 0.005988
  * `Imports (Out-Degree: 16):` google.auth, google.oauth2, google.oauth2.credentials, json, os, pytest, sys, unittest...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `google_auth-2.49.1/tests/oauth2/test_service_account.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.398)
- **Top Global Matches:** file_cluster_12: 7.398, file_cluster_13: 7.975, file_cluster_15: 8.575
- **Magnitude:** 493.34 | **LOC:** 1124 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 2.715; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.1%), Connectivity (formerly Api Exposure) (13.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_refresh_trust_boundary_lookup_fails_with_cached_data` **(Many-Argument Workhorses)** (Impact: 4.6)
  * `test_refresh_success_with_valid_trust_boundary` **(Defensive Guards)** (Impact: 4.1)
  * `test_refresh_fetches_no_op_trust_boundary` **(Defensive Guards)** (Impact: 3.5)
  * `test_refresh_starts_with_no_op_trust_boundary_skips_lookup` **(Defensive Guards)** (Impact: 3.5)
  * `test_refresh_success` **(Defensive Guards)** (Impact: 3.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 294`, Calls & Signatures With Arguments `args: 72`, Function Declarations `func_start: 72`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 213`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 42`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 104`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 170`, Test Assertions `test: 120`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.715
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` datetime, google.auth, google.auth.credentials, google.oauth2, json, os, pytest, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_auth-2.49.1/tests/compute_engine/test_credentials.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.832)
- **Top Global Matches:** file_cluster_13: 7.832, file_cluster_12: 8.597, file_cluster_15: 9.168
- **Magnitude:** 493.32 | **LOC:** 1426 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 2.715; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.9%), Connectivity (formerly Api Exposure) (13.5%)
- **Documentation Coverage:** 96.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_refresh_trust_boundary_lookup_fails_with_cached_data` **(Many-Argument Workhorses)** (Impact: 4.7)
  * `test_refresh_trust_boundary_lookup_success` **(Many-Argument Workhorses)** (Impact: 4.2)
  * `test_refresh_with_agent_identity` **(Many-Argument Workhorses)** (Impact: 4.2)
  * `test_refresh_success_with_scopes` **(Defensive Guards)** (Impact: 4.0)
  * `test_refresh_success` **(Many-Argument Workhorses)** (Impact: 4.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 239`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 192`, Unreferenced Definitions `unreferenced_by_name: 40`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 132`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 139`, Documentation Blocks `doc: 2`, Test Assertions `test: 184`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.715
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` base64, datetime, google.auth, google.auth.compute_engine, google.auth.transport, google.oauth2, os, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_auth-2.49.1/tests/transport/test__mtls_helper.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.387)
- **Top Global Matches:** file_cluster_13: 8.387, file_cluster_15: 8.829, file_cluster_12: 9.339
- **Magnitude:** 473.98 | **LOC:** 995 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 2.715; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (99.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (33.9%), Complexity Load (formerly Cognitive Load) (16.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_cert_and_key` **(Compute Cores)** (Impact: 10.5)
  * `test_check_use_client_cert_config_fallback` **(Defensive Guards)** (Impact: 8.3)
    * *Intent:* # Test fallback for config file when determining if client cert should be used cloudsdk_path = "/pat...
  * `test_use_client_cert_fallback` **(Type Conversions)** (Impact: 5.1)
    * *Intent:* # Fallback to CLOUDSDK_CONTEXT_AWARE_USE_CLIENT_CERTIFICATE if GOOGLE_API_USE_CLIENT_CERTIFICATE is ...
  * `test_success_with_certificate_config_cloud_run_patch_skipped_if_cert_exists` **(Many-Argument Workhorses)** (Impact: 4.4)
  * `test_success_with_certificate_config_cloud_run_patch` **(Many-Argument Workhorses)** (Impact: 4.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 215`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 154`, Unreferenced Definitions `unreferenced_by_name: 52`
* *Architecture:* Public / Exported Surface `api: 140`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 93`, Test Assertions `test: 257`, Resource Cleanup (close/free/dispose) `cleanup: 33`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.715
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` OpenSSL, google.auth, google.auth.transport, os, pytest, re, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_auth-2.49.1/google/auth/aws.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.254)
- **Top Global Matches:** file_cluster_12: 6.254, file_cluster_16: 7.603, file_cluster_15: 8.734
- **Magnitude:** 453.16 | **LOC:** 864 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **13**; blast radius 4.837; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 48.2759% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 47.2)
  * `get_request_options` **(Many-Argument Workhorses)** (Impact: 27.2)
  * `_generate_authentication_header_map` **(Many-Argument Workhorses)** (Impact: 26.6)
  * `get_aws_region` **(Many-Argument Workhorses)** (Impact: 15.8)
    * *Intent:* # The AWS metadata server is not available in some AWS environments # such as AWS lambda. Instead, i...
  * `_get_metadata_security_credentials` **(Many-Argument Workhorses)** (Impact: 13.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 227
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 105`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.837
  * `Betweenness (structural):` 0.000889 | `Closeness (structural):` 0.055432
  * `Imports (Out-Degree: 5):` abc, dataclasses, google.auth, hashlib, hmac, http.client, json, os...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `google_auth-2.49.1/google/auth/external_account.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.464)
- **Top Global Matches:** file_cluster_12: 6.464, file_cluster_16: 7.223, file_cluster_15: 8.021
- **Magnitude:** 426.92 | **LOC:** 717 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **10**; blast radius 5.917; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.8%), Debt Markers (formerly Tech Debt) (65.7%)
- **Documentation Coverage:** 40.4255% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 33.9)
  * `_perform_refresh_token` **(Stateful Encapsulated Methods)** (Impact: 24.6)
  * `get_project_id` **(Stateful Encapsulated Methods)** (Impact: 16.2)
    * *Intent:* """Retrieves the project ID corresponding to the workload identity or workforce pool. For workforce ...
  * `_build_trust_boundary_lookup_url` **(Stateful Encapsulated Methods)** (Impact: 10.1)
    * *Intent:* """Builds and returns the URL for the trust boundary lookup API."""
  * `service_account_email` **(Compute Cores)** (Impact: 7.9)
    * *Intent:* """Returns the service account email if service account impersonation is used. Returns: Optional[str...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 58 instances
* *State Mutation (weighted view):* 222
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 88`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 106`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 20`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 22`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.917
  * `Betweenness (structural):` 0.006661 | `Closeness (structural):` 0.053892
  * `Imports (Out-Degree: 8):` abc, copy, dataclasses, datetime, functools, google.auth, google.oauth2, io...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `google_auth-2.49.1/google/oauth2/service_account.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.049)
- **Top Global Matches:** file_cluster_12: 7.049, file_cluster_16: 8.124, file_cluster_13: 8.612
- **Magnitude:** 395.8 | **LOC:** 881 | **CtrlFlow:** 10.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **4**; blast radius 7.767; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Guard Balance (formerly Safety Score) (69.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 53.4247% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_create_self_signed_jwt` **(Stateful Encapsulated Methods)** (Impact: 24.4)
    * *Intent:* """Create a self-signed JWT from the credentials if requirements are met. Args: audience (str): The ...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 22.1)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 20.8)
  * `_perform_refresh_token` **(Stateful Encapsulated Methods)** (Impact: 13.4)
  * `_with_use_iam_endpoint` **(Stateful Encapsulated Methods)** (Impact: 6.5)
    * *Intent:* """Create a copy of these credentials with the use_iam_endpoint value. Args: use_iam_endpoint (bool)...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 163
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 97`, Duplicated Logic `duplicate_logic: 16`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.767
  * `Betweenness (structural):` 0.006795 | `Closeness (structural):` 0.098802
  * `Imports (Out-Degree: 9):` copy, datetime, google.auth, google.oauth2
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `google_auth-2.49.1/google/auth/jwt.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.298)
- **Top Global Matches:** file_cluster_12: 7.298, file_cluster_7: 8.376, file_cluster_5: 9.05
- **Magnitude:** 393.98 | **LOC:** 878 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **9**; blast radius 9.32; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Guard Balance (formerly Safety Score) (69.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 34.4828% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decode` **(Many-Argument Workhorses)** (Impact: 36.1)
    * *Intent:* """Decode and verify a JWT. Args: token (str): The encoded JWT. certs (Union[str, bytes, Mapping[str...
  * `encode` **(Many-Argument Workhorses)** (Impact: 19.9)
    * *Intent:* """Make a signed JWT. Args: signer (google.auth.crypt.Signer): The signer used to sign the JWT. payl...
  * `with_claims` **(Many-Argument Workhorses)** (Impact: 13.7)
  * `_verify_iat_and_exp` **(Stateful Encapsulated Methods)** (Impact: 10.7)
    * *Intent:* """Verifies the ``iat`` (Issued At) and ``exp`` (Expires) claims in a token payload. Args: payload (...
  * `with_claims` **(Many-Argument Workhorses)** (Impact: 10.2)
    * *Intent:* """Returns a copy of these credentials with modified claims. Args: issuer (str): The `iss` claim. If...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 48 instances
* *State Mutation (weighted view):* 180
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 84`, Duplicated Logic `duplicate_logic: 12`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 29`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.32
  * `Betweenness (structural):` 0.013823 | `Closeness (structural):` 0.152437
  * `Imports (Out-Degree: 7):` collections, collections.abc, copy, datetime, google.auth, google.auth.credentials, google.auth.crypt, json...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `google_auth-2.49.1/tests/compute_engine/test__metadata.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.752)
- **Top Global Matches:** file_cluster_13: 7.752, file_cluster_11: 8.35, file_cluster_15: 8.486
- **Magnitude:** 391.04 | **LOC:** 972 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 2.715; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.0%), Credential Material (formerly Secrets Risk) (40.7%), Complexity Load (formerly Cognitive Load) (19.7%)
- **Documentation Coverage:** 98.2301% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make_request` **(Many-Argument Workhorses)** (Impact: 9.6)
  * `test_validate_gce_mds_configured_environment` **(Annotated & Test Methods)** (Impact: 7.4)
  * `test_get_universe_domain_retryable_error_success` **(Stateful Encapsulated Methods)** (Impact: 4.4)
    * *Intent:* # Test that if the universe domain endpoint returns a retryable error # we should retry. # # In this...
  * `request` **(Parameter Forwarders)** (Impact: 4.3)
  * `test_get_service_account_token_with_bound_token` **(Many-Argument Workhorses)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 155
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 164`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 143`, Unreferenced Definitions `unreferenced_by_name: 55`
* *Architecture:* Public / Exported Surface `api: 96`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`, Documentation Blocks `doc: 2`, Test Assertions `test: 107`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.715
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` datetime, google.auth, google.auth.compute_engine, google.auth.transport, http.client, importlib, json, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_auth-2.49.1/tests/oauth2/test_credentials.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.045)
- **Top Global Matches:** file_cluster_12: 8.045, file_cluster_13: 8.11, file_cluster_15: 8.141
- **Magnitude:** 390.32 | **LOC:** 1094 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 2.715; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (37.2%), Complexity Load (formerly Cognitive Load) (27.9%), Connectivity (formerly Api Exposure) (12.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_pickle_and_unpickle_with_refresh_handler` **(Defensive Guards)** (Impact: 8.3)
  * `test_pickle_and_unpickle` **(Defensive Guards)** (Impact: 6.3)
  * `test_credentials_with_scopes_refresh_different_granted_scopes` **(Defensive Guards)** (Impact: 5.2)
  * `test_credentials_with_scopes_requested_refresh_success` **(Defensive Guards)** (Impact: 5.1)
  * `test_refresh_with_refresh_token_and_refresh_handler` **(Many-Argument Workhorses)** (Impact: 5.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 248`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 185`, Unreferenced Definitions `unreferenced_by_name: 39`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 65`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 167`, Test Assertions `test: 88`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.715
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` datetime, google.auth, google.auth.credentials, google.oauth2, json, os, pickle, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_auth-2.49.1/tests/test_pluggable.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.431)
- **Top Global Matches:** file_cluster_12: 7.431, file_cluster_13: 9.371, file_cluster_7: 9.423
- **Magnitude:** 364.06 | **LOC:** 1262 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 2.715; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (50.0%), Connectivity (formerly Api Exposure) (10.9%), Complexity Load (formerly Cognitive Load) (10.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_retrieve_subject_token_successfully` **(Many-Argument Workhorses)** (Impact: 7.3)
  * `test_revoke_failed` **(I/O & Config Routines)** (Impact: 5.5)
  * `make_pluggable` **(Many-Argument Workhorses)** (Impact: 5.4)
  * `test_from_file_full_options` **(Many-Argument Workhorses)** (Impact: 3.7)
  * `test_retrieve_subject_token_file_cache_refresh_error_retry` **(Many-Argument Workhorses)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 165
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 194`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 159`, Unreferenced Definitions `unreferenced_by_name: 46`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 48`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 52`, Documentation Blocks `doc: 14`, Test Assertions `test: 131`, Resource Cleanup (close/free/dispose) `cleanup: 58`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.715
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` google.auth, google.auth.credentials, json, os, pytest, subprocess, tests.test__default, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_auth-2.49.1/tests/test__helpers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.39)
- **Top Global Matches:** file_cluster_12: 7.39, file_cluster_11: 8.106, file_cluster_15: 8.477
- **Magnitude:** 352.62 | **LOC:** 727 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 2.715; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (33.2%), Credential Material (formerly Secrets Risk) (23.7%), Complexity Load (formerly Cognitive Load) (18.2%)
- **Documentation Coverage:** 90.6433% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_get_bool_from_env` **(Defensive Guards)** (Impact: 5.5)
    * *Intent:* # Test default value when environment variable is not set. assert _helpers.get_bool_from_env("TEST_V...
  * `test_scopes_to_string` **(Defensive Guards)** (Impact: 3.7)
  * `test_request_log_debug_enabled` **(Defensive Guards)** (Impact: 2.9)
  * `test_request_log_plain_text_debug_enabled` **(Defensive Guards)** (Impact: 2.9)
  * `test_padded_urlsafe_b64decode` **(I/O & Config Routines)** (Impact: 2.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 113
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 228`, Calls & Signatures With Arguments `args: 86`, Function Declarations `func_start: 86`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 109`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 76`
* *Architecture:* Public / Exported Surface `api: 90`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 103`, Documentation Blocks `doc: 9`, Test Assertions `test: 100`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.715
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` datetime, google.auth, json, logging, pytest, unittest, urllib
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_auth-2.49.1/tests/test_jwt.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.905)
- **Top Global Matches:** file_cluster_12: 7.905, file_cluster_15: 8.03, file_cluster_13: 8.612
- **Magnitude:** 350.86 | **LOC:** 703 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 2.715; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (30.2%), Complexity Load (formerly Cognitive Load) (24.4%), Connectivity (formerly Api Exposure) (12.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `factory` **(Many-Argument Workhorses)** (Impact: 14.7)
  * `token_factory` **(Compute Cores)** (Impact: 13.4)
  * `test_before_request` **(Defensive Guards)** (Impact: 2.3)
  * `test_from_service_account_info_args` **(Defensive Guards)** (Impact: 2.2)
  * `test_from_service_account_file_args` **(Defensive Guards)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 125
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 280`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 119`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 69`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 136`, Test Assertions `test: 85`, Resource Cleanup (close/free/dispose) `cleanup: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.715
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` base64, datetime, google.auth, json, os, pytest, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_auth-2.49.1/google/oauth2/credentials.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.467)
- **Top Global Matches:** file_cluster_16: 6.467, file_cluster_15: 7.065, file_cluster_13: 7.265
- **Magnitude:** 342.94 | **LOC:** 618 | **CtrlFlow:** 11.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **7**; blast radius 6.116; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 31.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 30.5)
  * `refresh` **(Stateful Encapsulated Methods)** (Impact: 30.4)
  * `from_authorized_user_info` **(Many-Argument Workhorses)** (Impact: 16.7)
    * *Intent:* """Creates a Credentials instance from parsed authorized user info. Args: info (Mapping[str, str]): ...
  * `to_json` **(Compute Cores)** (Impact: 13.9)
    * *Intent:* """Utility function that creates a JSON representation of a Credentials object. Args: strip (Sequenc...
  * `refresh_handler` **(Stateful Encapsulated Methods)** (Impact: 5.8)
    * *Intent:* """Updates the current refresh handler. Args: value (Optional[Callable[[google.auth.transport.Reques...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 150
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 84`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 30`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 24`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.116
  * `Betweenness (structural):` 0.005757 | `Closeness (structural):` 0.077969
  * `Imports (Out-Degree: 7):` datetime, google.auth, google.oauth2, io, json, logging, warnings
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `google_auth-2.49.1/google/auth/identity_pool.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.324)
- **Top Global Matches:** file_cluster_12: 6.324, file_cluster_16: 7.165, file_cluster_15: 8.447
- **Magnitude:** 325.12 | **LOC:** 576 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 3.375; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Credential Material (formerly Secrets Risk) (92.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.0%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 48.2)
  * `get_subject_token` **(Many-Argument Workhorses)** (Impact: 15.6)
    * *Intent:* # Import OpennSSL inline because it is an extra import only required by customers # using mTLS. from...
  * `_validate_file_or_url_config` **(Stateful Encapsulated Methods)** (Impact: 11.6)
  * `_create_default_metrics_options` **(Stateful Encapsulated Methods)** (Impact: 9.2)
  * `_parse_token_data` **(Stateful Encapsulated Methods)** (Impact: 9.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 143
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 65`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 10`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 12`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.375
  * `Betweenness (structural):` 0.000419 | `Closeness (structural):` 0.024451
  * `Imports (Out-Degree: 6):` OpenSSL, abc, base64, collections, collections.abc, google.auth, google.auth.transport, json...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `google_auth-2.49.1/tests/test_downscoped.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.86)
- **Top Global Matches:** file_cluster_15: 6.86, file_cluster_12: 7.552, file_cluster_11: 8.238
- **Magnitude:** 317.1 | **LOC:** 794 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 2.715; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.1%), Complexity Load (formerly Cognitive Load) (20.5%), Connectivity (formerly Api Exposure) (11.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assert_request_kwargs` **(Defensive Guards)** (Impact: 5.1)
  * `test_before_request_expired` **(Defensive Guards)** (Impact: 4.3)
  * `refresh` **(Compute Cores)** (Impact: 3.9)
  * `test_refresh_on_custom_universe` **(Defensive Guards)** (Impact: 3.8)
  * `test_refresh_without_response_expires_in` **(Defensive Guards)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 144
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 214`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 142`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* Public / Exported Surface `api: 54`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 103`, Documentation Blocks `doc: 5`, Test Assertions `test: 60`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.715
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` datetime, google.auth, google.auth.credentials, http.client, json, pytest, unittest, urllib
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_auth-2.49.1/tests/oauth2/test__client.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.183)
- **Top Global Matches:** file_cluster_13: 8.183, file_cluster_11: 8.254, file_cluster_15: 8.697
- **Magnitude:** 314.96 | **LOC:** 808 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 2.715; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.5%), Complexity Load (formerly Cognitive Load) (26.5%), Connectivity (formerly Api Exposure) (12.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test__token_endpoint_request_no_throw_with_retry` **(Annotated & Test Methods)** (Impact: 5.2)
  * `test__can_retry_retryable` **(Defensive Guards)** (Impact: 4.3)
  * `verify_request_params` **(Defensive Guards)** (Impact: 3.8)
  * `test_lookup_trust_boundary_internal_failure_and_retry_failure_error` **(I/O & Config Routines)** (Impact: 3.4)
  * `test_refresh_grant_with_scopes` **(Defensive Guards)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 155
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 152`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 147`, Unreferenced Definitions `unreferenced_by_name: 39`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 55`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Test Assertions `test: 109`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.715
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` datetime, google.auth, google.oauth2, http.client, json, os, pytest, unittest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `google_auth-2.49.1/google/auth/aio/transport/sessions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.516)
- **Top Global Matches:** file_cluster_5: 7.516, file_cluster_12: 7.993, file_cluster_0: 9.808
- **Magnitude:** 312.06 | **LOC:** 577 | **CtrlFlow:** 7.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 4.061; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (64.6%), Complexity Load (formerly Cognitive Load) (63.1%)
- **Documentation Coverage:** 68.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `request` **(Many-Argument Workhorses)** (Impact: 32.4)
  * `configure_mtls_channel` **(Stateful Encapsulated Methods)** (Impact: 14.0)
    * *Intent:* """Configure the client certificate and key for SSL connection. The function does nothing unless `GO...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 10.9)
  * `_do_configure` **(Stateful Encapsulated Methods)** (Impact: 7.1)
    * *Intent:* # Run the blocking check in an executor use_client_cert = await mtls._run_in_executor( google.auth.t...
  * `get` **(Many-Argument Workhorses)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 18 instances
* *Amplified Cascading Flux:* 18 instances
* *Async & Concurrency (weighted view):* 123
* *State Mutation (weighted view):* 67
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 31`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 33`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 11`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.061
  * `Betweenness (structural):` 0.000613 | `Closeness (structural):` 0.011976
  * `Imports (Out-Degree: 7):` aiohttp, asyncio, contextlib, functools, google.auth, google.auth.aio, google.auth.aio.credentials, google.auth.aio.transport...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `google_auth-2.49.1/google/auth/_default.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.234)
- **Top Global Matches:** file_cluster_16: 6.234, file_cluster_12: 7.432, file_cluster_15: 7.624
- **Magnitude:** 279.08 | **LOC:** 753 | **CtrlFlow:** 11.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **15**; blast radius 4.784; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (56.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (37.1%)
- **Documentation Coverage:** 65.2174% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `default` **(Many-Argument Workhorses)** (Impact: 30.2)
  * `_load_credentials_from_info` **(Many-Argument Workhorses)** (Impact: 26.2)
  * `_get_external_account_credentials` **(Many-Argument Workhorses)** (Impact: 18.1)
  * `_apply_quota_project_id` **(Stateful Encapsulated Methods)** (Impact: 9.3)
  * `_get_explicit_environ_credentials` **(Stateful Encapsulated Methods)** (Impact: 8.8)
    * *Intent:* """Gets credentials from the GOOGLE_APPLICATION_CREDENTIALS environment variable."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 122
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 64`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 4`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 13`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.784
  * `Betweenness (structural):` 0.005114 | `Closeness (structural):` 0.021386
  * `Imports (Out-Degree: 20):` __future__, google.auth, google.auth.app_engine, google.auth.compute_engine, google.auth.credentials, google.auth.transport, google.auth.transport._http_client, google.auth.transport.requests...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `google_auth-2.49.1/google/auth/compute_engine/credentials.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.828)
- **Top Global Matches:** file_cluster_16: 6.828, file_cluster_15: 7.362, file_cluster_12: 7.516
- **Magnitude:** 276.14 | **LOC:** 557 | **CtrlFlow:** 9.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 5.436; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 60.4651% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 45.0)
  * `_retrieve_info` **(Stateful Encapsulated Methods)** (Impact: 8.1)
    * *Intent:* """Retrieve information about the service account. Updates the scopes and retrieves the full service...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 7.4)
  * `_build_trust_boundary_lookup_url` **(Stateful Encapsulated Methods)** (Impact: 7.2)
    * *Intent:* """Builds and returns the URL for the trust boundary lookup API for GCE."""
  * `with_target_audience` **(Compute Cores)** (Impact: 6.7)
    * *Intent:* """Create a copy of these credentials with the specified target audience. Args: target_audience (str...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 117
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 59`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.436
  * `Betweenness (structural):` 0.001786 | `Closeness (structural):` 0.033267
  * `Imports (Out-Degree: 9):` datetime, google.auth, google.auth.compute_engine, google.auth.transport, google.oauth2
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `google_auth-2.49.1/tests/test_external_account_authorized_user.py` (PYTHON) | Magnitude: 226.02 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 547), Structural Keywords (return/def/void/export) (structural_boundaries: 286), Defensive Checks (assert/try/guards) (safety: 203), Variable Declarations (core_var_decl: 168)
- `google_auth-2.49.1/tests/oauth2/test_credentials.py` (PYTHON) | Magnitude: 390.32 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 809), Variable Declarations (core_var_decl: 341), snake_case Names (design_snake_case: 333), Structural Keywords (return/def/void/export) (structural_boundaries: 248)
- `google_auth-2.49.1/google/auth/_credentials_async.py` (PYTHON) | Magnitude: 29.52 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Space Indentation (indent_spaces: 11), Documentation Blocks (doc: 9), Public / Exported Surface (api: 8)
- `google_auth-2.49.1/tests/test_jwt.py` (PYTHON) | Magnitude: 350.86 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 453), Structural Keywords (return/def/void/export) (structural_boundaries: 280), Variable Declarations (core_var_decl: 148), Defensive Checks (assert/try/guards) (safety: 136)
- `google_auth-2.49.1/tests/crypt/test_es.py` (PYTHON) | Magnitude: 90.2 | Delta: **0.151** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 91), Structural Keywords (return/def/void/export) (structural_boundaries: 75), Defensive Checks (assert/try/guards) (safety: 42), State Mutation (state_mutation: 40)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `google_auth-2.49.1/tests/transport/test_mtls.py` (PYTHON) | Magnitude: 92.42 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Test Assertions (test: 26), State Mutation (state_mutation: 23)
- `google_auth-2.49.1/tests/oauth2/test__client.py` (PYTHON) | Magnitude: 314.96 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 488), Variable Declarations (core_var_decl: 155), Structural Keywords (return/def/void/export) (structural_boundaries: 152), State Mutation (state_mutation: 147)
- `google_auth-2.49.1/tests/oauth2/test_webauthn_handler.py` (PYTHON) | Magnitude: 52.82 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 99), Structural Keywords (return/def/void/export) (structural_boundaries: 38), State Mutation (state_mutation: 30), Variable Declarations (core_var_decl: 30)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `google_auth-2.49.1/tests/test__cache.py` (PYTHON) | Magnitude: 36.46 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Defensive Checks (assert/try/guards) (safety: 25), State Mutation (state_mutation: 20)
- `google_auth-2.49.1/google/auth/aio/credentials.py` (PYTHON) | Magnitude: 47.5 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Public / Exported Surface (api: 11), Documentation Blocks (doc: 11)
- `google_auth-2.49.1/tests/transport/test_grpc.py` (PYTHON) | Magnitude: 186.84 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 329), Variable Declarations (core_var_decl: 90), State Mutation (state_mutation: 85), snake_case Names (design_snake_case: 84)
- `google_auth-2.49.1/tests/test_aws.py` (PYTHON) | Magnitude: 718.82 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 2048), Variable Declarations (core_var_decl: 547), snake_case Names (design_snake_case: 487), State Mutation (state_mutation: 267)
- `google_auth-2.49.1/google/oauth2/_credentials_async.py` (PYTHON) | Magnitude: 50.44 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 19), State Mutation (state_mutation: 8), Variable Declarations (core_var_decl: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `google_auth-2.49.1/tests/crypt/test_crypt.py` (PYTHON) | Magnitude: 15.34 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 14), State Mutation (state_mutation: 10), Variable Declarations (core_var_decl: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `google_auth-2.49.1/google/auth/_helpers.py` (PYTHON) | Magnitude: 261.68 | Delta: **0.142** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 158), Structural Keywords (return/def/void/export) (structural_boundaries: 75), State Mutation (state_mutation: 48), Variable Declarations (core_var_decl: 44)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `google_auth-2.49.1/tests/aio/test__helpers.py` (PYTHON) | Magnitude: 141.08 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Async & Concurrency (concurrency: 22), State Mutation (state_mutation: 17)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `google_auth-2.49.1/google/auth/credentials.py` -> **Severity: 1.64** (Bridge: 0.0164 * Flux: 99.8996%)
- `google_auth-2.49.1/google/auth/jwt.py` -> **Severity: 1.382** (Bridge: 0.0138 * Flux: 100.0%)
- `google_auth-2.49.1/google/oauth2/_client.py` -> **Severity: 1.154** (Bridge: 0.0115 * Flux: 100.0%)
- `google_auth-2.49.1/google/auth/crypt/__init__.py` -> **Severity: 1.065** (Bridge: 0.0106 * Flux: 99.9997%)
- `google_auth-2.49.1/google/auth/impersonated_credentials.py` -> **Severity: 0.85** (Bridge: 0.0085 * Flux: 99.9884%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `google_auth-2.49.1/google/auth/exceptions.py` -> **Severity: 26.841** (Embedded: 0.5542 * Error Risk: 48.4291%)
- `google_auth-2.49.1/google/auth/_helpers.py` -> **Severity: 25.876** (Embedded: 0.3703 * Error Risk: 69.8888%)
- `google_auth-2.49.1/google/auth/credentials.py` -> **Severity: 14.66** (Embedded: 0.2502 * Error Risk: 58.5947%)
- `google_auth-2.49.1/google/auth/environment_vars.py` -> **Severity: 14.183** (Embedded: 0.2337 * Error Risk: 60.6897%)
- `google_auth-2.49.1/google/oauth2/_client.py` -> **Severity: 12.023** (Embedded: 0.1841 * Error Risk: 65.293%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `google_auth-2.49.1/google/auth/exceptions.py` -> **Severity: 18483.5** (Blast Radius: 184.835 * Doc Risk: 100.0%)
- `google_auth-2.49.1/google/auth/metrics.py` -> **Severity: 1229.815** (Blast Radius: 13.323 * Doc Risk: 92.3077%)
- `google_auth-2.49.1/google/oauth2/webauthn_types.py` -> **Severity: 855.3** (Blast Radius: 11.404 * Doc Risk: 75.0%)
- `google_auth-2.49.1/google/auth/crypt/es.py` -> **Severity: 709.45** (Blast Radius: 12.162 * Doc Risk: 58.3333%)
- `google_auth-2.49.1/google/auth/_exponential_backoff.py` -> **Severity: 601.365** (Blast Radius: 7.864 * Doc Risk: 76.4706%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 7608 call pairs -- scoped 42.8%, unique 0.0%, ambiguous 6.6%, external 50.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 7608 | 42.8% | 0.0% | 6.6% | 50.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 126 source files by call graph, 0 headers by include count, 42 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `google_auth-2.49.1/google/auth/_helpers.py` | 54 | 228 | 103 |
| `google_auth-2.49.1/google/auth/aio/transport/sessions.py` | 38 (+1 possible) | 126 | 21 |
| `google_auth-2.49.1/google/auth/metrics.py` | 9 | 17 | 45 |
| `google_auth-2.49.1/google/auth/_exponential_backoff.py` | 8 | 13 | 11 |
| `google_auth-2.49.1/google/auth/credentials.py` | 7 (+21 possible) | 26 | 11 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 55 | 55 | 0 |
| cryptography | 10 | 22 | 0 |
| OpenSSL | 6 | 6 | 0 |
| aioresponses | 2 | 2 | 0 |
| certifi | 2 | 2 | 0 |
| oauth2client | 2 | 8 | 0 |
| pyasn1_modules | 2 | 4 | 0 |
| pyu2f | 2 | 4 | 0 |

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
