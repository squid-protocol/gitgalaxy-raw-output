# ARCHITECTURAL_BRIEF: azure-identity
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
- **Scope:** 195 analyzed artifact(s), 21688 LOC.
- **Load-bearing artifact:** `azure_identity-1.25.3/azure/identity/__init__.py` -- 85 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `azure_identity-1.25.3/azure/identity/_credentials/__init__.py` -- pulls in 19 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `azure_identity-1.25.3/tests/test_managed_identity_async.py` at magnitude 1202.46 (structural weight, not risk).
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
| Total Artifacts | 203 |
| Analyzed Artifacts (Scanned) | 195 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 8 |
| Total LOC | 21688 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 96.1% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3564 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1819 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 12.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.1135 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 5 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 183 | 21688 | 93.8% |
| MARKDOWN | 7 | 0 | 3.6% |
| PLAINTEXT | 5 | 0 | 2.6% |

## 4.1 SOURCE ENCODINGS
All 195 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 26%, Parameter Forwarders Files 14%, Large Core Modules (3) 12%, Declarative / Non-Code 10%, Encapsulated Accessors Files 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 183 | 93.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 12 | 6.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 8*

**Composition by Extension & Reason:**
- `no_extension`: 2x Excluded (Saturation: Line 72 exceeds 500 chars), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.py`: 1x Excluded (Saturation: Line 7 exceeds 500 chars), 1x Excluded (Saturation: Line 37 exceeds 500 chars)
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 29.3 | 27.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 89.9 | 57.8 | 55.5 | 80.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 1.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 10.5 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 94.2 | 22.6 | 11.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 35.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 42.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 68.5 | 77.8 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 99.1 | 2.7 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 540 | 99 | 8 | `azure_identity-1.25.3/tests/test_managed_identity_async.py` |
| cleanup | 975 | 101 | 15 | `azure_identity-1.25.3/tests/test_managed_identity_async.py` |
| guards | 2445 | 151 | 36 | `azure_identity-1.25.3/tests/test_managed_identity_async.py` |
| danger | 798 | 106 | 15 | `azure_identity-1.25.3/azure/identity/_internal/shared_token_cache.py` |
| concurrency | 1249 | 66 | 19 | `azure_identity-1.25.3/tests/test_managed_identity_async.py` |
| connectivity | 1580 | 178 | 19 | `azure_identity-1.25.3/tests/test_shared_cache_credential.py` |
| io | 78 | 21 | 1 | `azure_identity-1.25.3/tests/test_managed_identity_async.py` |
| crypto | 19 | 4 | 0 | `azure_identity-1.25.3/azure/identity/_credentials/certificate.py` |
| ipc | 37 | 11 | 0 | `azure_identity-1.25.3/azure/identity/_credentials/azd_cli.py` |
| time | 162 | 42 | 2 | `azure_identity-1.25.3/tests/test_managed_identity_async.py` |
| serialization | 68 | 22 | 1 | `azure_identity-1.25.3/tests/test_azd_cli_credential.py` |
| regex | 8 | 4 | 0 | `azure_identity-1.25.3/tests/test_powershell_credential_async.py` |
| events | 285 | 35 | 4 | `azure_identity-1.25.3/tests/test_aad_client_async.py` |
| tests | 3342 | 81 | 55 | `azure_identity-1.25.3/tests/test_managed_identity_async.py` |
| docs | 692 | 132 | 9 | `azure_identity-1.25.3/tests/test_azd_cli_credential.py` |
| debt | 101 | 28 | 2 | `azure_identity-1.25.3/tests/integration/azure-kubernetes-service/app.py` |
| mutation | 12569 | 181 | 178 | `azure_identity-1.25.3/tests/test_shared_cache_credential.py` |
| dead_code | 648 | 77 | 13 | `azure_identity-1.25.3/tests/test_managed_identity_async.py` |
| credential | 39 | 19 | 0 | `azure_identity-1.25.3/tests/integration/azure-vms/app.py` |
| threat | 8 | 5 | 0 | `azure_identity-1.25.3/tests/test_cli_credential.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.8**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.1538**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `azure_identity-1.25.3/tests/test_managed_identity_async.py` (Hits: 11)
- `azure_identity-1.25.3/tests/test_obo_async.py` (Hits: 8)
- `azure_identity-1.25.3/tests/test_certificate_credential_async.py` (Hits: 7)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`azure_identity-1.25.3/azure/identity/__init__.py`) — 85 inbound connections
2. **_constants.py** (`azure_identity-1.25.3/azure/identity/_constants.py`) — 64 inbound connections
3. **helpers.py** (`azure_identity-1.25.3/tests/helpers.py`) — 52 inbound connections
4. **__init__.py** (`azure_identity-1.25.3/azure/identity/_internal/__init__.py`) — 44 inbound connections
5. **_exceptions.py** (`azure_identity-1.25.3/azure/identity/_exceptions.py`) — 35 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **__init__.py** (`azure_identity-1.25.3/azure/identity/_credentials/__init__.py`) — 19 outbound dependencies
2. **default.py** (`azure_identity-1.25.3/azure/identity/_credentials/default.py`) — 18 outbound dependencies
3. **test_imds_credential_async.py** (`azure_identity-1.25.3/tests/test_imds_credential_async.py`) — 18 outbound dependencies
4. **test_powershell_credential_async.py** (`azure_identity-1.25.3/tests/test_powershell_credential_async.py`) — 18 outbound dependencies
5. **aad_client_base.py** (`azure_identity-1.25.3/azure/identity/_internal/aad_client_base.py`) — 17 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Many-Argument Workhorses)** (@ `azure_identity-1.25.3/azure/identity/_credentials/default.py`) -> Impact: **43.1** | LOC: 170
- `__init__` **(Stateful Encapsulated Methods)** (@ `azure_identity-1.25.3/azure/identity/_credentials/managed_identity.py`) -> Impact: **42.0** | LOC: 79
- `__init__` **(Stateful Encapsulated Methods)** (@ `azure_identity-1.25.3/azure/identity/aio/_credentials/managed_identity.py`) -> Impact: **41.9** | LOC: 78
- `_process_response` **(Many-Argument Workhorses)** (@ `azure_identity-1.25.3/azure/identity/_internal/aad_client_base.py`) -> Impact: **36.9** | LOC: 68
- `assert_matches` **(Compute Cores)** (@ `azure_identity-1.25.3/tests/helpers.py`) -> Impact: **35.1** | LOC: 44
- `__init__` **(Stateful Encapsulated Methods)** (@ `azure_identity-1.25.3/azure/identity/_internal/msal_credentials.py`) -> Impact: **33.5** | LOC: 37
- `__init__` **(Many-Argument Workhorses)** (@ `azure_identity-1.25.3/azure/identity/aio/_credentials/default.py`) -> Impact: **32.8** | LOC: 136
- `_process_response` **(Many-Argument Workhorses)** (@ `azure_identity-1.25.3/azure/identity/_internal/managed_identity_client.py`) -> Impact: **32.5** | LOC: 50
- `__init__` **(Many-Argument Workhorses)** (@ `azure_identity-1.25.3/azure/identity/_credentials/on_behalf_of.py`) -> Impact: **32.3** | LOC: 49
- `_get_token_base` **(Many-Argument Workhorses)** (@ `azure_identity-1.25.3/azure/identity/aio/_credentials/azure_cli.py`) -> Impact: **31.7** | LOC: 52

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `azure_identity-1.25.3/tests` | 70 | 14344.64 | 24.6% | 0.0% |
| `azure_identity-1.25.3/azure/identity/_credentials` | 28 | 2696.56 | 38.68% | 3.19% |
| `azure_identity-1.25.3/azure/identity/_internal` | 18 | 2352.2 | 41.86% | 0.0% |
| `azure_identity-1.25.3/azure/identity/aio/_credentials` | 23 | 2019.82 | 44.74% | 0.0% |
| `azure_identity-1.25.3/azure/identity/aio/_internal` | 6 | 422.06 | 34.56% | 0.0% |
| `azure_identity-1.25.3/samples` | 6 | 338.72 | 15.79% | 22.96% |
| `azure_identity-1.25.3/azure/identity` | 8 | 275.44 | 13.9% | 0.0% |
| `azure_identity-1.25.3/tests/integration/azure-kubernetes-service` | 1 | 104.58 | 37.15% | 0.0% |
| `azure_identity-1.25.3/tests/perfstress_tests` | 4 | 101.06 | 0.0% | 0.0% |
| `azure_identity-1.25.3/tests/managed-identity-live` | 5 | 89.24 | 10.22% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `azure_identity-1.25.3/samples/credential_creation_code_snippets.py` -> **100.0%** Exposure
- `azure_identity-1.25.3/azure/identity/_credentials/shared_cache.py` -> **89.375%** Exposure
- `azure_identity-1.25.3/samples/custom_credentials.py` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `azure_identity-1.25.3/azure/identity/_constants.py` -> **100.0%** Exposure
- `azure_identity-1.25.3/azure/identity/_credentials/azd_cli.py` -> **100.0%** Exposure
- `azure_identity-1.25.3/azure/identity/_credentials/azure_cli.py` -> **100.0%** Exposure
- `azure_identity-1.25.3/azure/identity/_credentials/azure_ml.py` -> **100.0%** Exposure
- `azure_identity-1.25.3/azure/identity/_credentials/azure_powershell.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `azure_identity-1.25.3/tests/test_managed_identity_async.py` -> **38** Orphaned Functions | **4** Duplicates
- `azure_identity-1.25.3/tests/test_shared_cache_credential_async.py` -> **35** Orphaned Functions | **3** Duplicates
- `azure_identity-1.25.3/samples/credential_creation_code_snippets.py` -> **31** Orphaned Functions | **2** Duplicates
- `azure_identity-1.25.3/tests/test_interactive_credential.py` -> **16** Orphaned Functions | **10** Duplicates
- `azure_identity-1.25.3/tests/test_cli_credential_async.py` -> **25** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `azure_identity-1.25.3/azure/identity/_credentials/certificate.py` -> **99.1439%** Exposure
- `azure_identity-1.25.3/tests/test_environment_credential_async.py` -> **88.0797%** Exposure
- `azure_identity-1.25.3/tests/test_auth_code.py` -> **74.9953%** Exposure
- `azure_identity-1.25.3/tests/test_auth_code_async.py` -> **71.8495%** Exposure
- `azure_identity-1.25.3/tests/test_certificate_credential.py` -> **70.287%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1111` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `azure_identity-1.25.3/tests/test_managed_identity_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.587)
- **Top Global Matches:** file_cluster_13: 7.587, file_cluster_15: 8.37, file_cluster_10: 8.547
- **Magnitude:** 1202.46 | **LOC:** 1520 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 1.954; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.3%), Complexity Load (formerly Cognitive Load) (42.3%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_token_exchange` **(Many-Argument Workhorses)** (Impact: 7.1)
  * `test_azure_arc_tenant_id` **(Defensive Guards)** (Impact: 6.2)
  * `test_token_exchange_tenant_id` **(Many-Argument Workhorses)** (Impact: 6.1)
  * `test_azure_ml_tenant_id` **(I/O & Config Routines)** (Impact: 5.4)
    * *Intent:* """Azure ML: MSI_ENDPOINT, MSI_SECRET set (like App Service 2017-09-01 but with a different response...
  * `test_app_service_2019_08_01_tenant_id` **(Defensive Guards)** (Impact: 5.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 105 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 649
* *State Mutation (weighted view):* 326
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 301`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 46`
* *Risk/State:* State Mutation `state_mutation: 280`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 38`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 46`, Async & Concurrency `concurrency: 124`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 107`, Documentation Blocks `doc: 20`, Test Assertions `test: 179`, Resource Cleanup (close/free/dispose) `cleanup: 63`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.954
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` azure.core.exceptions, azure.identity, azure.identity._constants, azure.identity._credentials.imds, azure.identity._internal, azure.identity._internal.user_agent, azure.identity.aio, helpers...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_identity-1.25.3/tests/test_shared_cache_credential_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.461)
- **Top Global Matches:** file_cluster_13: 7.461, file_cluster_15: 8.863, file_cluster_11: 9.328
- **Magnitude:** 1048.2 | **LOC:** 882 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 1.954; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (51.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (29.1%)
- **Documentation Coverage:** 30.5344% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multitenant_authentication` **(Defensive Guards)** (Impact: 7.9)
  * `test_multitenant_authentication_not_allowed` **(Defensive Guards)** (Impact: 6.3)
  * `test_claims_skips_cached_access_token` **(Defensive Guards)** (Impact: 5.9)
    * *Intent:* """When claims are provided, the credential should skip cached access tokens and request a new one""...
  * `test_authority_aliases` **(Defensive Guards)** (Impact: 5.8)
    * *Intent:* """the credential should use a refresh token valid for any known alias of its authority"""
  * `test_within_dac_refresh_token_error` **(Annotated & Test Methods)** (Impact: 5.6)
    * *Intent:* """When within DAC context and refresh token fails, should raise CredentialUnavailableError"""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 89 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 569
* *State Mutation (weighted view):* 301
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 236`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 255`, Duplicated Logic `duplicate_logic: 3`, Unreferenced Definitions `unreferenced_by_name: 35`
* *Architecture:* Public / Exported Surface `api: 41`, Async & Concurrency `concurrency: 124`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Documentation Blocks `doc: 27`, Test Assertions `test: 140`, Resource Cleanup (close/free/dispose) `cleanup: 30`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.954
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` azure.core.exceptions, azure.core.pipeline.policies, azure.identity, azure.identity._constants, azure.identity._internal, azure.identity._internal.shared_token_cache, azure.identity._internal.user_agent, azure.identity.aio...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_identity-1.25.3/tests/test_shared_cache_credential.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.34)
- **Top Global Matches:** file_cluster_13: 7.34, file_cluster_15: 8.098, file_cluster_10: 8.638
- **Magnitude:** 745.76 | **LOC:** 1231 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 2.399; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (71.9%), Guard Balance (formerly Safety Score) (55.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (31.8%)
- **Documentation Coverage:** 40.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_account_event` **(Many-Argument Workhorses)** (Impact: 13.1)
  * `test_multitenant_authentication_auth_record` **(Defensive Guards)** (Impact: 10.0)
  * `test_multitenant_authentication` **(Defensive Guards)** (Impact: 8.0)
  * `test_multitenant_authentication_not_allowed` **(Defensive Guards)** (Impact: 6.5)
  * `send` **(Defensive Guards)** (Impact: 6.0)
    * *Intent:* # ensure the `claims` and `tenant_id` keywords from credential's `get_token` method don't make it to...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 50 instances
* *State Mutation (weighted view):* 471
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 249`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 371`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 58`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 103`, Documentation Blocks `doc: 31`, Test Assertions `test: 153`, Resource Cleanup (close/free/dispose) `cleanup: 41`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.399
  * `Betweenness (structural):` 0.000241 | `Closeness (structural):` 0.015464
  * `Imports (Out-Degree: 10):` azure.core.exceptions, azure.core.pipeline.policies, azure.identity, azure.identity._constants, azure.identity._internal, azure.identity._internal.shared_token_cache, azure.identity._internal.user_agent, helpers...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `azure_identity-1.25.3/tests/test_client_secret_credential_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.573)
- **Top Global Matches:** file_cluster_13: 7.573, file_cluster_15: 8.99, file_cluster_10: 9.28
- **Magnitude:** 564.58 | **LOC:** 425 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 1.954; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.7%), Credential Material (formerly Secrets Risk) (42.8%)
- **Documentation Coverage:** 65.5738% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multitenant_authentication` **(Defensive Guards)** (Impact: 7.6)
  * `test_multitenant_authentication_not_allowed` **(Defensive Guards)** (Impact: 7.4)
  * `test_request_url` **(Defensive Guards)** (Impact: 4.8)
    * *Intent:* """the credential should accept an authority, with or without scheme, as an argument or environment ...
  * `test_token_cache_persistent` **(Defensive Guards)** (Impact: 4.6)
    * *Intent:* """the credential should use persistent cache if passed in cache options."""
  * `test_token_cache` **(Defensive Guards)** (Impact: 4.4)
    * *Intent:* """the credential should default to an in memory cache, and optionally use a persistent cache"""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 52 instances
* *Amplified Cascading Flux:* 29 instances
* *Async & Concurrency (weighted view):* 317
* *State Mutation (weighted view):* 155
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 143`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`
* *Risk/State:* State Mutation `state_mutation: 97`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 57`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Documentation Blocks `doc: 6`, Test Assertions `test: 62`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.954
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` azure.core.credentials, azure.core.pipeline.policies, azure.identity, azure.identity._constants, azure.identity._internal.user_agent, azure.identity.aio, helpers, helpers_async...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_identity-1.25.3/tests/test_cli_credential_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.636)
- **Top Global Matches:** file_cluster_13: 8.636, file_cluster_11: 9.119, file_cluster_15: 9.516
- **Magnitude:** 558.7 | **LOC:** 464 | **CtrlFlow:** 5.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 1.954; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.7%), Complexity Load (formerly Cognitive Load) (25.0%)
- **Documentation Coverage:** 22.7273% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multitenant_authentication` **(Defensive Guards)** (Impact: 10.6)
  * `test_multitenant_authentication_not_allowed` **(Defensive Guards)** (Impact: 8.6)
  * `fake_exec` **(Defensive Guards)** (Impact: 7.6)
  * `fake_exec` **(Defensive Guards)** (Impact: 7.6)
  * `test_empty_claims_does_not_raise_error` **(Defensive Guards)** (Impact: 6.0)
    * *Intent:* """The credential should not raise error when claims parameter is empty or None"""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 44 instances
* *Amplified Cascading Flux:* 29 instances
* *Async & Concurrency (weighted view):* 282
* *State Mutation (weighted view):* 143
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 173`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`
* *Risk/State:* State Mutation `state_mutation: 85`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* Public / Exported Surface `api: 30`, Async & Concurrency `concurrency: 62`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 23`, Test Assertions `test: 114`, Resource Cleanup (close/free/dispose) `cleanup: 50`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.954
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` asyncio, azure.core.exceptions, azure.identity, azure.identity._constants, azure.identity._credentials.azure_cli, azure.identity.aio, datetime, helpers...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_identity-1.25.3/tests/test_certificate_credential_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.761)
- **Top Global Matches:** file_cluster_13: 7.761, file_cluster_15: 9.145, file_cluster_10: 9.462
- **Magnitude:** 539.08 | **LOC:** 455 | **CtrlFlow:** 4.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 1.954; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.7%), Complexity Load (formerly Cognitive Load) (36.9%)
- **Documentation Coverage:** 58.4615% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multitenant_authentication` **(Defensive Guards)** (Impact: 10.1)
  * `test_multitenant_authentication_backcompat` **(Defensive Guards)** (Impact: 9.8)
  * `test_request_body` **(Defensive Guards)** (Impact: 8.6)
  * `test_token_cache_persistent` **(Defensive Guards)** (Impact: 6.1)
    * *Intent:* """the credential should optionally use a persistent cache, and default to an in memory cache"""
  * `test_request_url` **(Defensive Guards)** (Impact: 5.9)
    * *Intent:* """the credential should accept an authority, with or without scheme, as an argument or environment ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 45 instances
* *Amplified Cascading Flux:* 28 instances
* *Async & Concurrency (weighted view):* 279
* *State Mutation (weighted view):* 142
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 157`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`
* *Risk/State:* State Mutation `state_mutation: 86`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 54`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 58`, Documentation Blocks `doc: 9`, Test Assertions `test: 78`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.954
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` azure.core.pipeline.policies, azure.identity, azure.identity._constants, azure.identity._internal.user_agent, azure.identity.aio, helpers, helpers_async, msal...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_identity-1.25.3/tests/test_powershell_credential_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.856)
- **Top Global Matches:** file_cluster_13: 7.856, file_cluster_15: 8.675, file_cluster_12: 9.377
- **Magnitude:** 532.1 | **LOC:** 466 | **CtrlFlow:** 5.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 1.954; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (50.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (25.0%)
- **Documentation Coverage:** 31.7073% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multitenant_authentication` **(Defensive Guards)** (Impact: 7.5)
  * `test_unexpected_error` **(Annotated & Test Methods)** (Impact: 7.0)
    * *Intent:* """The credential should log stderr when Get-AzAccessToken returns an unexpected error"""
  * `test_windows_powershell_fallback` **(Defensive Guards)** (Impact: 6.6)
    * *Intent:* """On Windows, the credential should fall back to powershell.exe when pwsh.exe isn't on the path"""
  * `mock_exec` **(Defensive Guards)** (Impact: 6.0)
  * `fake_exec` **(Defensive Guards)** (Impact: 6.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 34 instances
* *Amplified Cascading Flux:* 33 instances
* *Async & Concurrency (weighted view):* 225
* *State Mutation (weighted view):* 178
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 162`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 112`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* Public / Exported Surface `api: 28`, Async & Concurrency `concurrency: 55`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 18`, Test Assertions `test: 99`, Resource Cleanup (close/free/dispose) `cleanup: 34`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.954
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` asyncio, azure.core.exceptions, azure.identity, azure.identity._constants, azure.identity._credentials.azure_powershell, azure.identity.aio, base64, credscan_ignore...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_identity-1.25.3/tests/test_azd_cli_credential_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.886)
- **Top Global Matches:** file_cluster_13: 8.886, file_cluster_11: 9.134, file_cluster_15: 9.436
- **Magnitude:** 527.88 | **LOC:** 450 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 1.954; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.5%), Complexity Load (formerly Cognitive Load) (25.0%)
- **Documentation Coverage:** 32.5581% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multitenant_authentication` **(Defensive Guards)** (Impact: 10.6)
  * `test_multitenant_authentication_not_allowed` **(Defensive Guards)** (Impact: 8.6)
  * `fake_exec` **(Defensive Guards)** (Impact: 7.6)
  * `fake_exec` **(Defensive Guards)** (Impact: 7.6)
  * `test_empty_claims_does_not_raise_error` **(Defensive Guards)** (Impact: 6.1)
    * *Intent:* """The credential should not raise error when claims parameter is empty or None"""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 38 instances
* *Amplified Cascading Flux:* 30 instances
* *Async & Concurrency (weighted view):* 247
* *State Mutation (weighted view):* 147
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 171`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`
* *Risk/State:* State Mutation `state_mutation: 87`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* Public / Exported Surface `api: 30`, Async & Concurrency `concurrency: 57`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 19`, Test Assertions `test: 106`, Resource Cleanup (close/free/dispose) `cleanup: 48`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.954
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` asyncio, azure.core.exceptions, azure.identity, azure.identity._constants, azure.identity._credentials.azd_cli, azure.identity.aio, datetime, helpers...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_identity-1.25.3/azure/identity/_internal/aad_client_base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.425)
- **Top Global Matches:** file_cluster_5: 6.425, file_cluster_12: 8.415, file_cluster_7: 9.576
- **Magnitude:** 522.7 | **LOC:** 453 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **17**; blast radius 16.275; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_process_response` **(Many-Argument Workhorses)** (Impact: 36.9)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 19.3)
  * `_get_on_behalf_of_request` **(Stateful Encapsulated Methods)** (Impact: 16.3)
  * `_get_refresh_token_on_behalf_of_request` **(Stateful Encapsulated Methods)** (Impact: 16.2)
  * `_initialize_cache` **(Stateful Encapsulated Methods)** (Impact: 14.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 86 instances
* *State Mutation (weighted view):* 277
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 93`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 105`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.275
  * `Betweenness (structural):` 0.001407 | `Closeness (structural):` 0.284654
  * `Imports (Out-Degree: 3):` .._persistent_cache, .aadclient_certificate, .utils, abc, azure.core.credentials, azure.core.exceptions, azure.core.pipeline, azure.core.pipeline.policies...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `azure_identity-1.25.3/tests/test_certificate_credential.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.901)
- **Top Global Matches:** file_cluster_13: 7.901, file_cluster_12: 8.407, file_cluster_15: 8.43
- **Magnitude:** 468.16 | **LOC:** 633 | **CtrlFlow:** 8.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **17**; blast radius 3.39; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (70.3%), Connectivity (formerly Api Exposure) (70.1%), Guard Balance (formerly Safety Score) (52.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 46.5753% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validate_jwt_ps256` **(Many-Argument Workhorses)** (Impact: 24.4)
    * *Intent:* """Validate the request meets Microsoft Entra ID's expectations for a client credential grant using ...
  * `validate_jwt` **(Defensive Guards)** (Impact: 24.2)
    * *Intent:* """Validate the request meets Microsoft Entra ID's expectations for a client credential grant using ...
  * `test_multitenant_authentication` **(Defensive Guards)** (Impact: 12.2)
  * `test_multitenant_authentication_backcompat` **(Defensive Guards)** (Impact: 12.0)
  * `test_token_cache_persistent` **(Defensive Guards)** (Impact: 8.1)
    * *Intent:* """the credential should use a persistent cache if cache_persistence_options are configured"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 67 instances
* *State Mutation (weighted view):* 275
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 173`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 141`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 25`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 86`, Documentation Blocks `doc: 14`, Test Assertions `test: 78`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.39
  * `Betweenness (structural):` 0.003153 | `Closeness (structural):` 0.030928
  * `Imports (Out-Degree: 8):` azure.core.pipeline.policies, azure.identity, azure.identity._constants, azure.identity._credentials.certificate, azure.identity._enums, azure.identity._internal.user_agent, cryptography, cryptography.hazmat.backends...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `azure_identity-1.25.3/tests/test_managed_identity.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.884)
- **Top Global Matches:** file_cluster_13: 7.884, file_cluster_11: 8.119, file_cluster_15: 8.187
- **Magnitude:** 452.92 | **LOC:** 1216 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 2.121; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (58.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.1%), Complexity Load (formerly Cognitive Load) (28.5%)
- **Documentation Coverage:** 60.9524% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_token_exchange` **(Many-Argument Workhorses)** (Impact: 7.1)
  * `test_token_exchange_tenant_id` **(Many-Argument Workhorses)** (Impact: 6.0)
  * `test_azure_ml_tenant_id` **(I/O & Config Routines)** (Impact: 5.2)
  * `test_app_service_2019_08_01_tenant_id` **(Defensive Guards)** (Impact: 5.2)
    * *Intent:* """App Service 2019-08-01: IDENTITY_ENDPOINT, IDENTITY_HEADER set"""
  * `test_claims_propagated` **(Defensive Guards)** (Impact: 5.0)
    * *Intent:* """Test that claims passed are forwarded to MSAL's acquire_token_for_client."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 270
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 209`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 37`
* *Risk/State:* State Mutation `state_mutation: 224`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 37`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 96`, Documentation Blocks `doc: 16`, Test Assertions `test: 116`, Resource Cleanup (close/free/dispose) `cleanup: 47`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.121
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.005155
  * `Imports (Out-Degree: 7):` azure.core.exceptions, azure.identity, azure.identity._constants, azure.identity._credentials.imds, azure.identity._credentials.managed_identity, azure.identity._internal, azure.identity._internal.user_agent, helpers...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `azure_identity-1.25.3/tests/test_imds_credential_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.807)
- **Top Global Matches:** file_cluster_12: 7.807, file_cluster_13: 9.038, file_cluster_11: 9.466
- **Magnitude:** 442.54 | **LOC:** 401 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 1.954; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.7%), Complexity Load (formerly Cognitive Load) (42.0%)
- **Documentation Coverage:** 73.2143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_imds_retry_policy` **(Defensive Guards)** (Impact: 9.2)
  * `test_imds_credential_uses_custom_retry_policy` **(Defensive Guards)** (Impact: 4.5)
  * `test_system_assigned_tenant_id` **(Defensive Guards)** (Impact: 4.4)
  * `test_user_assigned_tenant_id` **(Defensive Guards)** (Impact: 4.4)
  * `test_retries` **(Defensive Guards)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 38 instances
* *Amplified Cascading Flux:* 17 instances
* *Async & Concurrency (weighted view):* 232
* *State Mutation (weighted view):* 121
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 87`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 42`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 5`, Test Assertions `test: 62`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.954
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` azure.core.exceptions, azure.core.pipeline, azure.core.pipeline.policies, azure.core.rest, azure.identity, azure.identity._constants, azure.identity._credentials.imds, azure.identity._internal.user_agent...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_identity-1.25.3/tests/test_obo_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.568)
- **Top Global Matches:** file_cluster_13: 7.568, file_cluster_11: 8.447, file_cluster_10: 8.961
- **Magnitude:** 432.48 | **LOC:** 378 | **CtrlFlow:** 5.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 1.954; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.9%), Complexity Load (formerly Cognitive Load) (36.6%)
- **Documentation Coverage:** 63.6364% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_refresh_token` **(Defensive Guards)** (Impact: 8.8)
  * `test_multitenant_authentication` **(Defensive Guards)** (Impact: 8.1)
  * `send` **(Defensive Guards)** (Impact: 5.9)
    * *Intent:* # ensure the `claims` and `tenant_id` keywords from credential's `get_token` method don't make it to...
  * `load_settings` **(I/O & Config Routines)** (Impact: 5.3)
  * `test_authority` **(Defensive Guards)** (Impact: 5.2)
    * *Intent:* """the credential should accept an authority, with or without scheme, as an argument or environment ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 33 instances
* *Amplified Cascading Flux:* 22 instances
* *Async & Concurrency (weighted view):* 209
* *State Mutation (weighted view):* 120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 76`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 44`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 8`, Test Assertions `test: 54`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.954
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` azure.core.pipeline.policies, azure.identity, azure.identity._constants, azure.identity._internal.aad_client_base, azure.identity._internal.user_agent, azure.identity.aio, devtools_testutils, devtools_testutils.aio...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_identity-1.25.3/tests/test_azd_cli_credential.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.1)
- **Top Global Matches:** file_cluster_13: 8.1, file_cluster_15: 8.904, file_cluster_11: 9.509
- **Magnitude:** 348.3 | **LOC:** 600 | **CtrlFlow:** 4.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 2.192; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (68.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.9%), Complexity Load (formerly Cognitive Load) (24.3%)
- **Documentation Coverage:** 23.0769% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multitenant_authentication` **(Defensive Guards)** (Impact: 10.5)
  * `fake_check_output` **(Defensive Guards)** (Impact: 7.6)
  * `fake_check_output` **(Defensive Guards)** (Impact: 7.6)
  * `test_multitenant_authentication_class` **(Defensive Guards)** (Impact: 7.2)
  * `test_empty_claims_does_not_raise_error` **(Defensive Guards)** (Impact: 6.1)
    * *Intent:* """The credential should not raise error when claims parameter is empty or None"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 167
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 174`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 111`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 45`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 36`, Test Assertions `test: 116`, Resource Cleanup (close/free/dispose) `cleanup: 49`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.192
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.005155
  * `Imports (Out-Degree: 4):` azure.core.exceptions, azure.identity, azure.identity._constants, azure.identity._credentials.azd_cli, datetime, helpers, json, pytest...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `azure_identity-1.25.3/tests/test_auth_code_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.576)
- **Top Global Matches:** file_cluster_13: 7.576, file_cluster_11: 7.967, file_cluster_15: 8.441
- **Magnitude:** 343.28 | **LOC:** 267 | **CtrlFlow:** 3.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 1.954; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Credential Material (formerly Secrets Risk) (71.8%), Guard Balance (formerly Safety Score) (56.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 92.3077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multitenant_authentication_not_allowed` **(Defensive Guards)** (Impact: 9.2)
  * `test_multitenant_authentication` **(Defensive Guards)** (Impact: 7.8)
  * `test_auth_code_credential` **(Defensive Guards)** (Impact: 4.7)
  * `send` **(Defensive Guards)** (Impact: 3.9)
    * *Intent:* # ensure the `claims` and `tenant_id` keywords from credential's `get_token` method don't make it to...
  * `send` **(Defensive Guards)** (Impact: 3.9)
    * *Intent:* # ensure the `claims` and `tenant_id` keywords from credential's `get_token` method don't make it to...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 29 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 175
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 62`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 30`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 1`, Test Assertions `test: 26`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.954
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` azure.core.exceptions, azure.core.pipeline.policies, azure.identity._constants, azure.identity._internal.user_agent, azure.identity.aio, helpers, helpers_async, msal...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_identity-1.25.3/azure/identity/_internal/shared_token_cache.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.072)
- **Top Global Matches:** file_cluster_5: 8.072, file_cluster_7: 10.711, file_cluster_12: 11.417
- **Magnitude:** 324.86 | **LOC:** 292 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **11**; blast radius 3.243; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (57.5%)
- **Documentation Coverage:** 88.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_account` **(Stateful Encapsulated Methods)** (Impact: 26.3)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 15.9)
  * `_initialize_cache` **(Stateful Encapsulated Methods)** (Impact: 15.1)
    * *Intent:* # If no cache options were provided, the default cache will be used. This credential accepts the # u...
  * `_get_cached_access_token` **(Stateful Encapsulated Methods)** (Impact: 14.7)
  * `_filtered_accounts` **(Stateful Encapsulated Methods)** (Impact: 13.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 178
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 66`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.243
  * `Betweenness (structural):` 0.00014 | `Closeness (structural):` 0.155429
  * `Imports (Out-Degree: 6):` ..CredentialUnavailableError, .._constants, .._internal, .._persistent_cache, abc, azure.core.credentials, msal, platform...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `azure_identity-1.25.3/tests/test_default_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.418)
- **Top Global Matches:** file_cluster_13: 8.418, file_cluster_10: 8.699, file_cluster_11: 9.012
- **Magnitude:** 317.64 | **LOC:** 427 | **CtrlFlow:** 4.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 1.954; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.7%), Complexity Load (formerly Cognitive Load) (35.7%)
- **Documentation Coverage:** 58.6957% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_authority` **(Type Conversions)** (Impact: 11.2)
    * *Intent:* """the credential should accept authority configuration by keyword argument or environment"""
  * `test_initialization` **(Defensive Guards)** (Impact: 7.8)
  * `assert_credentials_not_present` **(Defensive Guards)** (Impact: 5.8)
  * `test_exclude_options` **(Defensive Guards)** (Impact: 5.7)
  * `get_credential_for_shared_cache_test` **(Callbacks & Closures)** (Impact: 5.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 20 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 128
* *State Mutation (weighted view):* 99
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 146`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 18`
* *Risk/State:* State Mutation `state_mutation: 77`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 28`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 8`, Test Assertions `test: 78`, Resource Cleanup (close/free/dispose) `cleanup: 37`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.954
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` azure.core.credentials, azure.core.exceptions, azure.identity, azure.identity._constants, azure.identity.aio, azure.identity.aio._credentials.default, helpers, helpers_async...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_identity-1.25.3/tests/test_client_secret_credential.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.255)
- **Top Global Matches:** file_cluster_13: 7.255, file_cluster_15: 8.298, file_cluster_10: 8.519
- **Magnitude:** 308.28 | **LOC:** 456 | **CtrlFlow:** 6.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 1.954; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.9%), Credential Material (formerly Secrets Risk) (40.2%), Complexity Load (formerly Cognitive Load) (30.5%)
- **Documentation Coverage:** 53.9683% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multitenant_authentication` **(Defensive Guards)** (Impact: 9.1)
  * `test_multitenant_authentication_not_allowed` **(Defensive Guards)** (Impact: 8.7)
  * `test_regional_authority` **(Defensive Guards)** (Impact: 6.8)
    * *Intent:* """the credential should configure MSAL with a regional authority specified via kwarg or environment...
  * `test_token_cache_persistent` **(Defensive Guards)** (Impact: 6.2)
    * *Intent:* """the credential should use a persistent cache if cache_persistence_options are configured"""
  * `send` **(Defensive Guards)** (Impact: 5.8)
    * *Intent:* # ensure the `claims` and `tenant_id` keywords from credential's `get_token` method don't make it to...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 40 instances
* *State Mutation (weighted view):* 191
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 20`
* *Risk/State:* State Mutation `state_mutation: 111`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 63`, Documentation Blocks `doc: 9`, Test Assertions `test: 64`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.954
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` azure.core.pipeline.policies, azure.identity, azure.identity._constants, azure.identity._enums, azure.identity._internal.user_agent, helpers, itertools, msal...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_identity-1.25.3/tests/test_aad_client_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.319)
- **Top Global Matches:** file_cluster_15: 8.319, file_cluster_13: 8.748, file_cluster_11: 9.271
- **Magnitude:** 300.3 | **LOC:** 327 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 1.954; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (43.5%), Guard Balance (formerly Safety Score) (40.2%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_error_reporting` **(Defensive Guards)** (Impact: 4.3)
  * `test_request_url` **(Annotated & Test Methods)** (Impact: 4.1)
  * `test_exceptions_do_not_expose_secrets` **(Annotated & Test Methods)** (Impact: 3.6)
  * `test_multitenant_cache` **(I/O & Config Routines)** (Impact: 3.1)
  * `test_authorization_code` **(Defensive Guards)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 22 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 147
* *State Mutation (weighted view):* 85
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`
* *Risk/State:* State Mutation `state_mutation: 83`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 37`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Documentation Blocks `doc: 3`, Test Assertions `test: 42`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.954
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` azure.core.exceptions, azure.identity._constants, azure.identity._internal, azure.identity.aio._internal.aad_client, functools, helpers, helpers_async, msal...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_identity-1.25.3/tests/test_get_token_mixin_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.996)
- **Top Global Matches:** file_cluster_13: 7.996, file_cluster_15: 9.213, file_cluster_11: 9.674
- **Magnitude:** 293.98 | **LOC:** 223 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.954; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.2%), Complexity Load (formerly Cognitive Load) (25.0%)
- **Documentation Coverage:** 21.7391% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_retry_delay` **(Annotated & Test Methods)** (Impact: 3.5)
    * *Intent:* """A credential should wait between requests when trying to refresh a token"""
  * `test_token_acquisition_failure` **(Annotated & Test Methods)** (Impact: 3.3)
    * *Intent:* """When the credential has no token cached, every get_token call should prompt a token request"""
  * `test_tenant_id` **(Annotated & Test Methods)** (Impact: 3.2)
  * `_acquire_token_silently` **(Encapsulated Accessors)** (Impact: 2.1)
  * `_request_token` **(Encapsulated Accessors)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 27 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 168
* *State Mutation (weighted view):* 67
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 51`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 33`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 12`, Test Assertions `test: 37`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.954
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` azure.core.credentials, azure.identity._constants, azure.identity.aio._internal.get_token_mixin, helpers, pytest, time, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_identity-1.25.3/tests/test_default.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.375)
- **Top Global Matches:** file_cluster_13: 8.375, file_cluster_15: 8.392, file_cluster_11: 8.588
- **Magnitude:** 290.26 | **LOC:** 584 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 1.954; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.0%), Complexity Load (formerly Cognitive Load) (22.1%), Connectivity (formerly Api Exposure) (10.6%)
- **Documentation Coverage:** 53.7313% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_authority` **(Defensive Guards)** (Impact: 11.1)
    * *Intent:* """the credential should accept authority configuration by keyword argument or environment"""
  * `test_exclude_options` **(Defensive Guards)** (Impact: 9.8)
  * `test_initialization` **(Defensive Guards)** (Impact: 7.8)
  * `assert_credentials_not_present` **(Defensive Guards)** (Impact: 5.8)
  * `get_credential_for_shared_cache_test` **(Many-Argument Workhorses)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 158
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 187`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 28`
* *Risk/State:* State Mutation `state_mutation: 108`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 54`, Documentation Blocks `doc: 14`, Test Assertions `test: 88`, Resource Cleanup (close/free/dispose) `cleanup: 46`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.954
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` azure.core.credentials, azure.core.exceptions, azure.identity, azure.identity._constants, azure.identity._credentials.azd_cli, azure.identity._credentials.azure_cli, azure.identity._credentials.broker, azure.identity._credentials.default...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_identity-1.25.3/tests/test_cli_credential.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.074)
- **Top Global Matches:** file_cluster_13: 8.074, file_cluster_15: 8.978, file_cluster_11: 9.08
- **Magnitude:** 281.92 | **LOC:** 461 | **CtrlFlow:** 6.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 2.192; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (63.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.1%), Complexity Load (formerly Cognitive Load) (24.5%)
- **Documentation Coverage:** 28.0899% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multitenant_authentication` **(Defensive Guards)** (Impact: 10.5)
  * `test_multitenant_authentication_not_allowed` **(Defensive Guards)** (Impact: 8.6)
  * `fake_check_output` **(Defensive Guards)** (Impact: 7.6)
  * `fake_check_output` **(Defensive Guards)** (Impact: 7.6)
  * `fake_check_output` **(Defensive Guards)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 139
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 141`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`
* *Risk/State:* State Mutation `state_mutation: 79`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 21`, Test Assertions `test: 107`, Resource Cleanup (close/free/dispose) `cleanup: 51`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.192
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.005155
  * `Imports (Out-Degree: 4):` azure.core.exceptions, azure.identity, azure.identity._constants, azure.identity._credentials.azure_cli, datetime, helpers, itertools, json...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `azure_identity-1.25.3/tests/test_chained_token_credential_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.3)
- **Top Global Matches:** file_cluster_12: 8.3, file_cluster_13: 9.378, file_cluster_10: 9.379
- **Magnitude:** 270.28 | **LOC:** 307 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 1.954; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.8%), Guard Balance (formerly Safety Score) (38.5%)
- **Documentation Coverage:** 77.2727% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_chain_attempts_all_credentials` **(Annotated & Test Methods)** (Impact: 4.2)
  * `test_context_manager` **(Annotated & Test Methods)** (Impact: 3.5)
  * `test_managed_identity_imds_probe` **(Annotated & Test Methods)** (Impact: 3.5)
  * `test_close` **(Annotated & Test Methods)** (Impact: 3.4)
  * `test_chain_raises_for_unexpected_error` **(Annotated & Test Methods)** (Impact: 3.0)
    * *Intent:* """the chain should not continue after an unexpected error (i.e. anything but CredentialUnavailableE...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 22 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 149
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 47`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 39`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 4`, Test Assertions `test: 96`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.954
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` azure.core.credentials, azure.core.exceptions, azure.identity, azure.identity._credentials.imds, azure.identity._internal.user_agent, azure.identity.aio, helpers, helpers_async...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `azure_identity-1.25.3/azure/identity/aio/_credentials/azure_cli.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.103)
- **Top Global Matches:** file_cluster_12: 8.103, file_cluster_5: 8.386, file_cluster_7: 10.42
- **Magnitude:** 253.0 | **LOC:** 253 | **CtrlFlow:** 22.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **13**; blast radius 2.813; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_token_base` **(Many-Argument Workhorses)** (Impact: 31.7)
  * `_run_command` **(Stateful Encapsulated Methods)** (Impact: 24.9)
    * *Intent:* # Ensure executable exists in PATH first. This avoids a subprocess call that would fail anyway. if s...
  * `get_token` **(Many-Argument Workhorses)** (Impact: 14.1)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 10.6)
  * `get_token_info` **(Defensive Guards)** (Impact: 7.2)
    * *Intent:* """Request an access token for `scopes`. This is an alternative to `get_token` to enable certain sce...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 24 instances
* *Async & Concurrency (weighted view):* 76
* *State Mutation (weighted view):* 79
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 31`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 21`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.813
  * `Betweenness (structural):` 0.001193 | `Closeness (structural):` 0.063072
  * `Imports (Out-Degree: 8):` ...CredentialUnavailableError, ..._credentials.azure_cli, ..._internal, .._internal, .._internal.decorators, asyncio, azure.core.credentials, azure.core.exceptions...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `azure_identity-1.25.3/tests/test_interactive_credential.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.781)
- **Top Global Matches:** file_cluster_12: 7.781, file_cluster_13: 8.87, file_cluster_16: 8.999
- **Magnitude:** 251.86 | **LOC:** 468 | **CtrlFlow:** 2.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 1.954; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.7%), Complexity Load (formerly Cognitive Load) (26.0%), Connectivity (formerly Api Exposure) (9.4%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multitenant_authentication` **(Defensive Guards)** (Impact: 8.3)
  * `__init__` **(Encapsulated Accessors)** (Impact: 7.5)
  * `test_multitenant_authentication_not_allowed` **(Defensive Guards)** (Impact: 6.4)
  * `test_token_cache_persistent` **(Defensive Guards)** (Impact: 5.3)
    * *Intent:* """the credential should default to an in memory cache, and optionally use a persistent cache"""
  * `test_disable_automatic_authentication` **(Annotated & Test Methods)** (Impact: 4.2)
    * *Intent:* """When silent auth fails the credential should raise, if it's configured not to authenticate automa...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 117
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 139`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 79`, Duplicated Logic `duplicate_logic: 10`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 15`, Test Assertions `test: 73`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.954
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` azure.core.exceptions, azure.identity, azure.identity._constants, azure.identity._internal, helpers, msal, pytest, unittest.mock...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `azure_identity-1.25.3/tests/test_auth_record.py` (PYTHON) | Magnitude: 17.06 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Defensive Checks (assert/try/guards) (safety: 8), State Mutation (state_mutation: 6)
- `azure_identity-1.25.3/tests/test_default.py` (PYTHON) | Magnitude: 290.26 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 337), Structural Keywords (return/def/void/export) (structural_boundaries: 187), Variable Declarations (core_var_decl: 134), snake_case Names (design_snake_case: 133)
- `azure_identity-1.25.3/tests/test_persistent_cache.py` (PYTHON) | Magnitude: 12.42 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 20), Space Indentation (indent_spaces: 19), Test Assertions (test: 10), Resource Cleanup (close/free/dispose) (cleanup: 6)
- `azure_identity-1.25.3/tests/test_workload_identity_credential_async.py` (PYTHON) | Magnitude: 38.66 | Delta: **0.155** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `azure_identity-1.25.3/tests/test_token_credentials_env_async.py` (PYTHON) | Magnitude: 149.46 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 134), Structural Keywords (return/def/void/export) (structural_boundaries: 81), Test Assertions (test: 37), Variable Declarations (core_var_decl: 36)
- `azure_identity-1.25.3/tests/test_vscode_credential.py` (PYTHON) | Magnitude: 42.62 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 122), Structural Keywords (return/def/void/export) (structural_boundaries: 71), Resource Cleanup (close/free/dispose) (cleanup: 40), Test Assertions (test: 33)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `azure_identity-1.25.3/azure/identity/_credentials/__init__.py` (PYTHON) | Magnitude: 17.82 | Delta: **0.167** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 38), Space Indentation (indent_spaces: 20), Imports & Includes (import: 19), Public / Exported Surface (api: 1)
- `azure_identity-1.25.3/azure/identity/aio/_credentials/__init__.py` (PYTHON) | Magnitude: 17.68 | Delta: **0.193** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 32), Imports & Includes (import: 16), Space Indentation (indent_spaces: 16), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `azure_identity-1.25.3/tests/test_initialization.py` (PYTHON) | Magnitude: 7.3 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Defensive Checks (assert/try/guards) (safety: 72), Space Indentation (indent_spaces: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Test Assertions (test: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `azure_identity-1.25.3/azure/identity/_credentials/chained.py` (PYTHON) | Magnitude: 123.96 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 127), Structural Keywords (return/def/void/export) (structural_boundaries: 29), State Mutation (state_mutation: 29), Variable Declarations (core_var_decl: 22)
- `azure_identity-1.25.3/azure/identity/aio/_bearer_token_provider.py` (PYTHON) | Magnitude: 21.88 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 17), Space Indentation (indent_spaces: 7), Imports & Includes (import: 5), Calls & Signatures With Arguments (args: 3)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `azure_identity-1.25.3/azure/identity/_credentials/managed_identity.py` -> **Severity: 3.873** (Bridge: 0.0387 * Flux: 100.0%)
- `azure_identity-1.25.3/azure/identity/__init__.py` -> **Severity: 2.827** (Bridge: 0.103 * Flux: 27.4596%)
- `azure_identity-1.25.3/azure/identity/_internal/__init__.py` -> **Severity: 2.329** (Bridge: 0.0235 * Flux: 99.1837%)
- `azure_identity-1.25.3/azure/identity/_credentials/__init__.py` -> **Severity: 1.496** (Bridge: 0.089 * Flux: 16.7982%)
- `azure_identity-1.25.3/azure/identity/aio/_credentials/managed_identity.py` -> **Severity: 1.267** (Bridge: 0.0127 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `azure_identity-1.25.3/azure/identity/_constants.py` -> **Severity: 34.692** (Embedded: 0.4654 * Error Risk: 74.5411%)
- `azure_identity-1.25.3/azure/identity/_persistent_cache.py` -> **Severity: 26.211** (Embedded: 0.3317 * Error Risk: 79.0196%)
- `azure_identity-1.25.3/azure/identity/_internal/aad_client_base.py` -> **Severity: 23.955** (Embedded: 0.2847 * Error Risk: 84.1542%)
- `azure_identity-1.25.3/azure/identity/_internal/utils.py` -> **Severity: 23.227** (Embedded: 0.3602 * Error Risk: 64.4844%)
- `azure_identity-1.25.3/azure/identity/_enums.py` -> **Severity: 22.294** (Embedded: 0.2785 * Error Risk: 80.0592%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `azure_identity-1.25.3/azure/identity/_constants.py` -> **Severity: 7283.7** (Blast Radius: 72.837 * Doc Risk: 100.0%)
- `azure_identity-1.25.3/tests/helpers.py` -> **Severity: 1872.08** (Blast Radius: 23.401 * Doc Risk: 80.0%)
- `azure_identity-1.25.3/azure/identity/_internal/utils.py` -> **Severity: 1814.668** (Blast Radius: 43.552 * Doc Risk: 41.6667%)
- `azure_identity-1.25.3/azure/identity/_persistent_cache.py` -> **Severity: 1774.9** (Blast Radius: 17.749 * Doc Risk: 100.0%)
- `azure_identity-1.25.3/azure/identity/_internal/aad_client_base.py` -> **Severity: 1627.5** (Blast Radius: 16.275 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 6377 call pairs -- scoped 38.6%, unique 0.0%, ambiguous 3.3%, external 58.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 6377 | 38.6% | 0.0% | 3.3% | 58.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 171 source files by call graph, 0 headers by include count, 24 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `azure_identity-1.25.3/azure/identity/_internal/msal_client.py` | 88 | 142 | 217 |
| `azure_identity-1.25.3/azure/identity/_internal/utils.py` | 19 (+6 possible) | 24 | 99 |
| `azure_identity-1.25.3/azure/identity/_persistent_cache.py` | 16 | 20 | 5 |
| `azure_identity-1.25.3/azure/identity/_internal/msal_credentials.py` | 13 | 16 | 0 |
| `azure_identity-1.25.3/azure/identity/_internal/aad_client_base.py` | 11 | 27 | 35 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 73 | 73 | 0 |
| msal | 22 | 22 | 0 |
| devtools_testutils | 11 | 13 | 0 |
| cryptography | 4 | 18 | 0 |
| dotenv | 2 | 2 | 0 |
| msal_extensions | 2 | 2 | 0 |
| credscan_ignore | 1 | 1 | 0 |
| flask | 1 | 1 | 0 |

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
