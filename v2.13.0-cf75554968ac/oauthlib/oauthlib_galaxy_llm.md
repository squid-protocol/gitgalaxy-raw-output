# ARCHITECTURAL_BRIEF: oauthlib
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
- **Scope:** 158 analyzed artifact(s), 11522 LOC.
- **Load-bearing artifact:** `oauthlib-3.3.1/tests/unittest/__init__.py` -- 53 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/endpoints/base.py` -- pulls in 16 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/signature.py` at magnitude 376.96 (structural weight, not risk).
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
| Total Artifacts | 164 |
| Analyzed Artifacts (Scanned) | 158 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 6 |
| Total LOC | 11522 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 96.3% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4399 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.204 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.4006 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 3 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 153 | 11522 | 96.8% |
| PLAINTEXT | 5 | 0 | 3.2% |

## 4.1 SOURCE ENCODINGS
All 158 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Parameter Forwarders Files 35%, Data / Markup / Trivial 23%, Many-Argument Workhorses Files 22%, Large Core Modules (3) 6%, Large Core Modules 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 153 | 96.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 5 | 3.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 6*

**Composition by Extension & Reason:**
- `no_extension`: 2x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rst`: 2x Excluded (Unsupported Extension: '.rst')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 94.2 | 17.5 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 84.2 | 43.5 | 52.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 3.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 8.3 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 24.1 | 11.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 27.1 | 0.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 34.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 6.1 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 56.8 | 66.7 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 8.6 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 92 | 29 | 2 | `oauthlib-3.3.1/oauthlib/common.py` |
| cleanup | 60 | 22 | 1 | `oauthlib-3.3.1/tests/oauth2/rfc6749/test_parameters.py` |
| guards | 244 | 50 | 5 | `oauthlib-3.3.1/oauthlib/common.py` |
| danger | 312 | 60 | 7 | `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/grant_types/authorization_code.py` |
| concurrency | 1 | 1 | 0 | `oauthlib-3.3.1/setup.py` |
| connectivity | 1211 | 119 | 16 | `oauthlib-3.3.1/tests/oauth1/rfc5849/endpoints/test_base.py` |
| io | 2 | 1 | 0 | `oauthlib-3.3.1/setup.py` |
| crypto | 8 | 6 | 0 | `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/signature.py` |
| ipc | 1 | 1 | 0 | `oauthlib-3.3.1/setup.py` |
| time | 22 | 12 | 0 | `oauthlib-3.3.1/tests/oauth2/rfc6749/clients/test_service_application.py` |
| serialization | 91 | 27 | 1 | `oauthlib-3.3.1/tests/oauth2/rfc6749/endpoints/test_error_responses.py` |
| regex | 7 | 3 | 0 | `oauthlib-3.3.1/oauthlib/common.py` |
| events | 103 | 23 | 2 | `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/grant_types/authorization_code.py` |
| tests | 2414 | 58 | 51 | `oauthlib-3.3.1/tests/oauth2/rfc6749/grant_types/test_authorization_code.py` |
| docs | 484 | 103 | 8 | `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/request_validator.py` |
| debt | 43 | 26 | 1 | `oauthlib-3.3.1/oauthlib/openid/connect/core/grant_types/dispatchers.py` |
| mutation | 6151 | 119 | 111 | `oauthlib-3.3.1/tests/oauth2/rfc6749/clients/test_base.py` |
| dead_code | 410 | 54 | 8 | `oauthlib-3.3.1/tests/oauth1/rfc5849/endpoints/test_base.py` |
| credential | 69 | 17 | 1 | `oauthlib-3.3.1/tests/oauth2/rfc6749/test_parameters.py` |
| threat | 1 | 1 | 0 | `oauthlib-3.3.1/tests/oauth1/rfc5849/test_client.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `oauthlib-3.3.1/setup.py` (Hits: 2)
- `oauthlib-3.3.1/MANIFEST.in` (Hits: 0)
- `oauthlib-3.3.1/oauthlib.egg-info/SOURCES.txt` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`oauthlib-3.3.1/tests/unittest/__init__.py`) — 53 inbound connections
2. **common.py** (`oauthlib-3.3.1/oauthlib/common.py`) — 52 inbound connections
3. **errors.py** (`oauthlib-3.3.1/oauthlib/oauth2/rfc6749/errors.py`) — 38 inbound connections
4. **__init__.py** (`oauthlib-3.3.1/oauthlib/oauth2/__init__.py`) — 21 inbound connections
5. **tokens.py** (`oauthlib-3.3.1/oauthlib/oauth2/rfc6749/tokens.py`) — 21 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **base.py** (`oauthlib-3.3.1/oauthlib/oauth1/rfc5849/endpoints/base.py`) — 16 outbound dependencies
2. **signature.py** (`oauthlib-3.3.1/oauthlib/oauth1/rfc5849/signature.py`) — 11 outbound dependencies
3. **common.py** (`oauthlib-3.3.1/oauthlib/common.py`) — 10 outbound dependencies
4. **__init__.py** (`oauthlib-3.3.1/oauthlib/oauth2/__init__.py`) — 10 outbound dependencies
5. **metadata.py** (`oauthlib-3.3.1/oauthlib/oauth2/rfc6749/endpoints/metadata.py`) — 10 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `prepare_mac_header` **(Many-Argument Workhorses)** (@ `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/tokens.py`) -> Impact: **74.5** | LOC: 104
- `prepare_request_body` **(Many-Argument Workhorses)** (@ `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/clients/service_application.py`) -> Impact: **56.8** | LOC: 126
- `sign` **(Many-Argument Workhorses)** (@ `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/__init__.py`) -> Impact: **55.4** | LOC: 103
  * *Intent:* """Sign a request Signs an HTTP request with the specified parts. Returns a 3-tuple of the signed request's URI, headers, and body. Note that http_met...
- `validate_token_request` **(Many-Argument Workhorses)** (@ `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/grant_types/authorization_code.py`) -> Impact: **50.5** | LOC: 109
  * *Intent:* """ :param request: OAuthlib request. :type request: oauthlib.common.Request """
- `validate_metadata` **(Many-Argument Workhorses)** (@ `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/endpoints/metadata.py`) -> Impact: **43.6** | LOC: 24
- `collect_parameters` **(Many-Argument Workhorses)** (@ `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/signature.py`) -> Impact: **38.5** | LOC: 85
- `validate_authorization_request` **(Many-Argument Workhorses)** (@ `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/grant_types/authorization_code.py`) -> Impact: **33.5** | LOC: 115
  * *Intent:* """Check the authorization request for normal and fatal errors. A normal error could be a missing response_type parameter or the client attempting to ...
- `_check_signature` **(Many-Argument Workhorses)** (@ `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/endpoints/base.py`) -> Impact: **33.1** | LOC: 62
  * *Intent:* # ---- RSA Signature verification ---- if request.signature_method in {SIGNATURE_RSA_SHA1, SIGNATURE_RSA_SHA256, SIGNATURE_RSA_SHA512}: # RSA-based si...
- `validate_token_request` **(Many-Argument Workhorses)** (@ `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/grant_types/refresh_token.py`) -> Impact: **31.0** | LOC: 65
  * *Intent:* """ :param request: OAuthlib request. :type request: oauthlib.common.Request """
- `base_string_uri` **(Many-Argument Workhorses)** (@ `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/signature.py`) -> Impact: **30.7** | LOC: 129
  * *Intent:* """ Calculates the _base string URI_. The *base string URI* is one of the components that make up the *signature base string*. The ``host`` is optiona...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `oauthlib-3.3.1/oauthlib/oauth2/rfc6749` | 6 | 1119.64 | 26.09% | 3.04% |
| `oauthlib-3.3.1/oauthlib/oauth1/rfc5849` | 6 | 965.84 | 28.34% | 11.99% |
| `oauthlib-3.3.1/tests/oauth2/rfc6749/endpoints` | 12 | 951.86 | 42.34% | 0.0% |
| `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/grant_types` | 7 | 638.66 | 27.87% | 1.72% |
| `oauthlib-3.3.1/tests/oauth2/rfc6749/grant_types` | 6 | 603.14 | 28.97% | 0.0% |
| `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/clients` | 7 | 573.88 | 18.41% | 1.36% |
| `oauthlib-3.3.1/tests/oauth1/rfc5849/endpoints` | 7 | 517.26 | 7.37% | 0.0% |
| `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/endpoints` | 8 | 514.66 | 29.33% | 9.6% |
| `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/endpoints` | 9 | 495.8 | 24.5% | 6.22% |
| `oauthlib-3.3.1/tests/oauth2/rfc6749` | 6 | 488.02 | 11.88% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `oauthlib-3.3.1/oauthlib/openid/connect/core/grant_types/dispatchers.py` -> **100.0%** Exposure
- `oauthlib-3.3.1/oauthlib/uri_validate.py` -> **58.1805%** Exposure
- `oauthlib-3.3.1/setup.py` -> **56.9001%** Exposure
- `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/endpoints/authorization.py` -> **37.7541%** Exposure
- `oauthlib-3.3.1/oauthlib/openid/connect/core/request_validator.py` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `oauthlib-3.3.1/oauthlib/common.py` -> **100.0%** Exposure
- `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/__init__.py` -> **100.0%** Exposure
- `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/endpoints/authorization.py` -> **100.0%** Exposure
- `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/endpoints/base.py` -> **100.0%** Exposure
- `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/endpoints/request_token.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `oauthlib-3.3.1/tests/oauth1/rfc5849/endpoints/test_base.py` -> **40** Orphaned Functions | **0** Duplicates
- `oauthlib-3.3.1/tests/test_common.py` -> **32** Orphaned Functions | **0** Duplicates
- `oauthlib-3.3.1/tests/oauth1/rfc5849/test_client.py` -> **25** Orphaned Functions | **0** Duplicates
- `oauthlib-3.3.1/tests/oauth2/rfc6749/endpoints/test_error_responses.py` -> **23** Orphaned Functions | **0** Duplicates
- `oauthlib-3.3.1/tests/oauth2/rfc6749/grant_types/test_resource_owner_password.py` -> **14** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/parameters.py` -> **100.0%** Exposure
- `oauthlib-3.3.1/tests/oauth1/rfc5849/test_utils.py` -> **100.0%** Exposure
- `oauthlib-3.3.1/tests/oauth2/rfc6749/clients/test_backend_application.py` -> **100.0%** Exposure
- `oauthlib-3.3.1/tests/oauth2/rfc6749/clients/test_legacy_application.py` -> **100.0%** Exposure
- `oauthlib-3.3.1/tests/oauth2/rfc6749/clients/test_service_application.py` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `481` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/signature.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.745)
- **Top Global Matches:** file_cluster_12: 5.745, file_cluster_15: 7.943, file_cluster_16: 8.842
- **Magnitude:** 376.96 | **LOC:** 853 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 7.926; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 68.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `collect_parameters` **(Many-Argument Workhorses)** (Impact: 38.5)
  * `base_string_uri` **(Many-Argument Workhorses)** (Impact: 30.7)
    * *Intent:* """ Calculates the _base string URI_. The *base string URI* is one of the components that make up th...
  * `_sign_hmac` **(Many-Argument Workhorses)** (Impact: 9.9)
    * *Intent:* # ==== Common functions for HMAC-based signature methods =========
  * `_verify_rsa` **(Many-Argument Workhorses)** (Impact: 7.8)
  * `_sign_rsa` **(Many-Argument Workhorses)** (Impact: 7.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 48 instances
* *State Mutation (weighted view):* 177
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 81`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 16`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.926
  * `Betweenness (structural):` 0.000157 | `Closeness (structural):` 0.075427
  * `Imports (Out-Degree: 2):` .utils, binascii, contextlib, hashlib, hmac, ipaddress, jwt.algorithms, logging...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/tokens.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.787)
- **Top Global Matches:** file_cluster_4: 7.787, file_cluster_12: 7.91, file_cluster_15: 8.402
- **Magnitude:** 358.88 | **LOC:** 351 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **8**; blast radius 17.191; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.2%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (73.1%)
- **Documentation Coverage:** 51.1111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prepare_mac_header` **(Many-Argument Workhorses)** (Impact: 74.5)
  * `create_token` **(Many-Argument Workhorses)** (Impact: 22.0)
    * *Intent:* """ Create a BearerToken, by default without refresh token. :param request: OAuthlib request. :type ...
  * `__init__` **(Encapsulated Accessors)** (Impact: 10.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 10.2)
  * `get_token_from_header` **(Compute Cores)** (Impact: 8.0)
    * *Intent:* """ Helper function to extract a token from the request header. :param request: OAuthlib request. :t...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 52 instances
* *State Mutation (weighted view):* 165
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 61`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 17.191
  * `Betweenness (structural):` 0.001226 | `Closeness (structural):` 0.21632
  * `Imports (Out-Degree: 2):` .utils, binascii, hashlib, hmac, oauthlib, oauthlib.common, urllib.parse, warnings
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `oauthlib-3.3.1/oauthlib/common.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.278)
- **Top Global Matches:** file_cluster_12: 6.278, file_cluster_7: 8.261, file_cluster_5: 9.302
- **Magnitude:** 351.04 | **LOC:** 434 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **52** in-repo importer(s); it depends on **10**; blast radius 148.23; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (97.6%), Guard Balance (formerly Safety Score) (73.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 60.6557% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `to_unicode` **(Defensive Guards)** (Impact: 15.0)
    * *Intent:* """Convert a number of different types of objects to unicode."""
  * `__init__` **(Many-Argument Workhorses)** (Impact: 13.1)
  * `extract_params` **(Defensive Guards)** (Impact: 9.8)
    * *Intent:* """Extract parameters and return them as a list of 2-tuples. Will successfully extract parameters fr...
  * `duplicate_params` **(Compute Cores)** (Impact: 8.8)
  * `urldecode` **(Compute Cores)** (Impact: 7.2)
    * *Intent:* """Decode a query string in x-www-form-urlencoded format into a sequence of two-element tuples. Unli...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 49 instances
* *State Mutation (weighted view):* 165
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 67`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 148.23
  * `Betweenness (structural):` 0.00494 | `Closeness (structural):` 0.457983
  * `Imports (Out-Degree: 1):` .get_debug, collections, datetime, jwt, logging, random, re, secrets...
  * `Imported By (In-Degree: 52):` (Excluded from Brief to save tokens)

### `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/parameters.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 5.88)
- **Top Global Matches:** file_cluster_9: 5.88, file_cluster_15: 12.187, file_cluster_16: 12.434
- **Magnitude:** 343.54 | **LOC:** 529 | **CtrlFlow:** 32.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **9**; blast radius 12.023; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Credential Material (formerly Secrets Risk) (100.0%), Guard Balance (formerly Safety Score) (83.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prepare_grant_uri` **(Many-Argument Workhorses)** (Impact: 28.6)
  * `prepare_token_request` **(Many-Argument Workhorses)** (Impact: 23.5)
    * *Intent:* """Prepare the access token request. The client makes a request to the token endpoint by adding the ...
  * `parse_implicit_response` **(Many-Argument Workhorses)** (Impact: 21.5)
    * *Intent:* """Parse the implicit token response URI into a dict. If the resource owner grants the access reques...
  * `prepare_token_revocation_request` **(Many-Argument Workhorses)** (Impact: 21.3)
  * `parse_expires` **(Defensive Guards)** (Impact: 18.3)
    * *Intent:* """Parse `expires_in`, `expires_at` fields from params Parse following these rules: - `expires_in` m...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 59 instances
* *State Mutation (weighted view):* 180
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 62`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.023
  * `Betweenness (structural):` 0.001779 | `Closeness (structural):` 0.076699
  * `Imports (Out-Degree: 5):` .errors, .tokens, .utils, json, oauthlib.common, oauthlib.signals, os, time...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/clients/base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.091)
- **Top Global Matches:** file_cluster_15: 6.091, file_cluster_16: 6.177, file_cluster_13: 8.132
- **Magnitude:** 337.36 | **LOC:** 598 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **9**; blast radius 11.81; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.5%), Connectivity (formerly Api Exposure) (60.3%)
- **Documentation Coverage:** 44.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_token` **(Many-Argument Workhorses)** (Impact: 28.1)
  * `populate_token_attributes` **(Stateful Encapsulated Methods)** (Impact: 16.8)
    * *Intent:* """Add attributes from a token exchange response to self."""
  * `prepare_token_request` **(Many-Argument Workhorses)** (Impact: 15.8)
  * `prepare_authorization_request` **(Many-Argument Workhorses)** (Impact: 15.1)
  * `_add_bearer_token` **(Stateful Encapsulated Methods)** (Impact: 14.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 142
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 66`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.81
  * `Betweenness (structural):` 0.00148 | `Closeness (structural):` 0.091863
  * `Imports (Out-Degree: 5):` base64, hashlib, oauthlib.common, oauthlib.oauth2.rfc6749, oauthlib.oauth2.rfc6749.errors, oauthlib.oauth2.rfc6749.parameters, oauthlib.oauth2.rfc6749.utils, time...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `oauthlib-3.3.1/tests/oauth2/rfc6749/grant_types/test_authorization_code.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.523)
- **Top Global Matches:** file_cluster_12: 7.523, file_cluster_15: 7.79, file_cluster_13: 8.476
- **Magnitude:** 266.68 | **LOC:** 383 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 3.103; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (86.6%), Connectivity (formerly Api Exposure) (85.1%), Guard Balance (formerly Safety Score) (53.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 97.6744% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_pkce_default_method` **(Annotated & Test Methods)** (Impact: 3.3)
  * `test_pkce_wrong_method` **(Parameter Forwarders)** (Impact: 3.2)
  * `setUp` **(Parameter Forwarders)** (Impact: 2.3)
  * `test_create_token_response_without_refresh_token` **(Annotated & Test Methods)** (Impact: 2.3)
  * `test_create_authorization_response` **(Annotated & Test Methods)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 135
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 127`
* *Architecture:* Public / Exported Surface `api: 45`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 122`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.103
  * `Betweenness (structural):` 0.000504 | `Closeness (structural):` 0.014331
  * `Imports (Out-Degree: 6):` json, oauthlib.common, oauthlib.oauth2.rfc6749, oauthlib.oauth2.rfc6749.grant_types, oauthlib.oauth2.rfc6749.tokens, tests.unittest, unittest
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.394)
- **Top Global Matches:** file_cluster_4: 7.394, file_cluster_6: 7.449, file_cluster_12: 14.43
- **Magnitude:** 264.96 | **LOC:** 367 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **7**; blast radius 14.37; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.1%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 56.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sign` **(Many-Argument Workhorses)** (Impact: 55.4)
    * *Intent:* """Sign a request Signs an HTTP request with the specified parts. Returns a 3-tuple of the signed re...
  * `_render` **(Stateful Encapsulated Methods)** (Impact: 17.5)
    * *Intent:* """Render a signed request according to signature type Returns a 3-tuple containing the request URI,...
  * `get_oauth_params` **(Compute Cores)** (Impact: 17.3)
    * *Intent:* """Get the basic OAuth parameters to be used in generating a signature. """
  * `__init__` **(Many-Argument Workhorses)** (Impact: 10.5)
  * `__repr__` **(Compute Cores)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 133
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 69`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.37
  * `Betweenness (structural):` 0.001905 | `Closeness (structural):` 0.078025
  * `Imports (Out-Degree: 3):` .parameters, .signature, base64, hashlib, logging, oauthlib.common, urllib.parse
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `oauthlib-3.3.1/tests/oauth1/rfc5849/endpoints/test_base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.118)
- **Top Global Matches:** file_cluster_13: 7.118, file_cluster_15: 7.286, file_cluster_12: 7.298
- **Magnitude:** 256.92 | **LOC:** 407 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 2.294; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.8%), Complexity Load (formerly Cognitive Load) (51.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (13.2%)
- **Documentation Coverage:** 82.6087% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validate_timestamp_and_nonce` **(Parameter Forwarders)** (Impact: 5.9)
  * `validate_verifier` **(Parameter Forwarders)** (Impact: 5.1)
  * `validate_access_token` **(Parameter Forwarders)** (Impact: 4.6)
  * `validate_request_token` **(Parameter Forwarders)** (Impact: 4.6)
  * `test_signature_method_validation` **(Annotated & Test Methods)** (Impact: 4.5)
    * *Intent:* """Ensure valid signature method is used."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 96
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 90`, Unreferenced Definitions `unreferenced_by_name: 40`
* *Architecture:* Public / Exported Surface `api: 52`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 8`, Test Assertions `test: 63`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.294
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` oauthlib.common, oauthlib.oauth1, oauthlib.oauth1.rfc5849, oauthlib.oauth1.rfc5849.endpoints, re, tests.unittest, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `oauthlib-3.3.1/tests/oauth2/rfc6749/endpoints/test_error_responses.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.773)
- **Top Global Matches:** file_cluster_15: 6.773, file_cluster_2: 7.944, file_cluster_13: 7.964
- **Magnitude:** 233.48 | **LOC:** 492 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 2.294; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (86.5%), Guard Balance (formerly Safety Score) (50.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (10.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_invalid_request` **(I/O & Config Routines)** (Impact: 7.5)
  * `test_invalid_request_method` **(Defensive Guards)** (Impact: 7.0)
  * `test_invalid_post_request` **(Defensive Guards)** (Impact: 4.0)
  * `test_server_error` **(I/O & Config Routines)** (Impact: 3.4)
  * `test_unauthorized_client` **(I/O & Config Routines)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 132
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 106`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 1`, Test Assertions `test: 103`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.294
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` json, oauthlib.common, oauthlib.oauth2, oauthlib.oauth2.rfc6749, tests.unittest, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/errors.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.885)
- **Top Global Matches:** file_cluster_15: 5.885, file_cluster_13: 7.593, file_cluster_16: 8.06
- **Magnitude:** 208.84 | **LOC:** 400 | **CtrlFlow:** 9.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **38** in-repo importer(s); it depends on **4**; blast radius 57.402; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (79.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 21.2)
  * `headers` **(Compute Cores)** (Impact: 6.5)
  * `twotuples` **(Compute Cores)** (Impact: 6.1)
  * `raise_from_error` **(Compute Cores)** (Impact: 5.7)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 119
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 34`
* *Risk/State:* State Mutation `state_mutation: 71`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 57.402
  * `Betweenness (structural):` 0.001028 | `Closeness (structural):` 0.316887
  * `Imports (Out-Degree: 1):` inspect, json, oauthlib.common, sys
  * `Imported By (In-Degree: 38):` (Excluded from Brief to save tokens)

### `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/endpoints/base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.149)
- **Top Global Matches:** file_cluster_12: 8.149, file_cluster_9: 8.344, file_cluster_16: 8.487
- **Magnitude:** 200.24 | **LOC:** 240 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **16**; blast radius 10.336; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.9%), Complexity Load (formerly Cognitive Load) (69.8%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_check_signature` **(Many-Argument Workhorses)** (Impact: 33.1)
    * *Intent:* # ---- RSA Signature verification ---- if request.signature_method in {SIGNATURE_RSA_SHA1, SIGNATURE...
  * `_create_request` **(Many-Argument Workhorses)** (Impact: 28.8)
    * *Intent:* # Only include body data from x-www-form-urlencoded requests headers = CaseInsensitiveDict(headers o...
  * `_check_mandatory_parameters` **(Many-Argument Workhorses)** (Impact: 20.5)
    * *Intent:* # The server SHOULD return a 400 (Bad Request) status code when # receiving a request with missing p...
  * `_get_signature_type_and_params` **(Stateful Encapsulated Methods)** (Impact: 7.2)
    * *Intent:* """Extracts parameters from query, headers and body. Signature type is set to the source in which pa...
  * `_check_transport_security` **(Encapsulated Accessors)** (Impact: 5.4)
    * *Intent:* # TODO: move into oauthlib.common from oauth2.utils if (self.request_validator.enforce_ssl and not r...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 92
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 44`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.336
  * `Betweenness (structural):` 0.003321 | `Closeness (structural):` 0.08124
  * `Imports (Out-Degree: 5):` ..CONTENT_TYPE_FORM_URLENCODED, ..SIGNATURE_HMAC_SHA1, ..SIGNATURE_HMAC_SHA256, ..SIGNATURE_HMAC_SHA512, ..SIGNATURE_PLAINTEXT, ..SIGNATURE_RSA_SHA1, ..SIGNATURE_RSA_SHA256, ..SIGNATURE_RSA_SHA512...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `oauthlib-3.3.1/tests/oauth2/rfc6749/test_server.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.334)
- **Top Global Matches:** file_cluster_13: 7.334, file_cluster_15: 7.933, file_cluster_10: 7.968
- **Magnitude:** 198.86 | **LOC:** 392 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 2.294; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Credential Material (formerly Secrets Risk) (45.8%), Connectivity (formerly Api Exposure) (12.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setUp` **(I/O & Config Routines)** (Impact: 3.9)
  * `setUp` **(Parameter Forwarders)** (Impact: 3.0)
  * `test_authorization_grant` **(Annotated & Test Methods)** (Impact: 2.9)
  * `test_authorization_grant` **(I/O & Config Routines)** (Impact: 2.9)
  * `setUp` **(I/O & Config Routines)** (Impact: 2.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 108`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 36`, Imports & Includes `import: 10`
* *Defense:* Test Assertions `test: 66`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.294
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` json, oauthlib, oauthlib.oauth2.rfc6749, oauthlib.oauth2.rfc6749.endpoints, oauthlib.oauth2.rfc6749.endpoints.authorization, oauthlib.oauth2.rfc6749.endpoints.resource, oauthlib.oauth2.rfc6749.endpoints.token, oauthlib.oauth2.rfc6749.grant_types...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/grant_types/authorization_code.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.513)
- **Top Global Matches:** file_cluster_8: 8.513, file_cluster_6: 9.867, file_cluster_4: 17.853
- **Magnitude:** 195.0 | **LOC:** 548 | **CtrlFlow:** 24.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **7**; blast radius 6.717; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 11.7647% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validate_token_request` **(Many-Argument Workhorses)** (Impact: 50.5)
    * *Intent:* """ :param request: OAuthlib request. :type request: oauthlib.common.Request """
  * `validate_authorization_request` **(Many-Argument Workhorses)** (Impact: 33.5)
    * *Intent:* """Check the authorization request for normal and fatal errors. A normal error could be a missing re...
  * `create_authorization_response` **(Many-Argument Workhorses)** (Impact: 13.4)
    * *Intent:* """ The client constructs the request URI by adding the following parameters to the query component ...
  * `create_authorization_code` **(Defensive Guards)** (Impact: 5.8)
    * *Intent:* """ Generates an authorization grant represented as a dictionary. :param request: OAuthlib request. ...
  * `create_token_response` **(Many-Argument Workhorses)** (Impact: 5.7)
    * *Intent:* """Validate the authorization code. The client MUST NOT use the authorization code more than once. I...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 29`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.717
  * `Betweenness (structural):` 0.000946 | `Closeness (structural):` 0.133511
  * `Imports (Out-Degree: 3):` ..errors, .base, base64, hashlib, json, logging, oauthlib
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/grant_types/base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.605)
- **Top Global Matches:** file_cluster_12: 6.605, file_cluster_16: 7.781, file_cluster_15: 7.869
- **Magnitude:** 187.66 | **LOC:** 266 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **7**; blast radius 16.681; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.1%), Connectivity (formerly Api Exposure) (62.0%)
- **Documentation Coverage:** 48.4848% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prepare_authorization_response` **(Many-Argument Workhorses)** (Impact: 20.4)
    * *Intent:* """Place token according to response mode. Base classes can define a default response mode for their...
  * `_handle_redirects` **(Stateful Encapsulated Methods)** (Impact: 13.3)
  * `_create_cors_headers` **(Stateful Encapsulated Methods)** (Impact: 9.5)
    * *Intent:* """If CORS is allowed, create the appropriate headers."""
  * `_setup_custom_validators` **(Stateful Encapsulated Methods)** (Impact: 7.6)
  * `validate_scopes` **(Compute Cores)** (Impact: 7.6)
    * *Intent:* """ :param request: OAuthlib request. :type request: oauthlib.common.Request """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 77
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 39`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.681
  * `Betweenness (structural):` 0.004527 | `Closeness (structural):` 0.142349
  * `Imports (Out-Degree: 5):` ..request_validator, ..utils, itertools, logging, oauthlib.common, oauthlib.oauth2.rfc6749, oauthlib.uri_validate
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/request_validator.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.456)
- **Top Global Matches:** file_cluster_13: 7.456, file_cluster_15: 7.887, file_cluster_16: 8.965
- **Magnitude:** 172.54 | **LOC:** 850 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **2**; blast radius 5.905; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (69.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.8%)
- **Documentation Coverage:** 31.3253% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validate_timestamp_and_nonce` **(Many-Argument Workhorses)** (Impact: 5.3)
  * `validate_realms` **(Many-Argument Workhorses)** (Impact: 4.3)
  * `validate_verifier` **(Many-Argument Workhorses)** (Impact: 4.0)
    * *Intent:* """Validates a verification code. :param client_key: The client/consumer key. :param token: A reques...
  * `validate_request_token` **(Many-Argument Workhorses)** (Impact: 3.9)
    * *Intent:* """Validates that supplied request token is registered and valid. :param client_key: The client/cons...
  * `validate_access_token` **(Many-Argument Workhorses)** (Impact: 3.9)
    * *Intent:* """Validates that supplied access token is registered and valid. :param client_key: The client/consu...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 33`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.905
  * `Betweenness (structural):` 0.000473 | `Closeness (structural):` 0.051592
  * `Imports (Out-Degree: 2):` .SIGNATURE_METHODS, .utils
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `oauthlib-3.3.1/tests/oauth2/rfc6749/clients/test_base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.522)
- **Top Global Matches:** file_cluster_15: 6.522, file_cluster_13: 7.795, file_cluster_10: 7.894
- **Magnitude:** 154.94 | **LOC:** 379 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 2.294; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Complexity Load (formerly Cognitive Load) (87.5%), Guard Balance (formerly Safety Score) (51.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 93.1034% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_parse_token_response_expires_at_types` **(Compute Cores)** (Impact: 5.3)
  * `test_add_bearer_token` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test a number of bearer token placements"""
  * `test_add_mac_token` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* # Missing access token client = Client(self.client_id, token_type="MAC") self.assertRaises(ValueErro...
  * `test_revocation_request` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_prepare_refresh_token_request` **(I/O & Config Routines)** (Impact: 2.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 103`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 94`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.294
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` datetime, json, oauthlib, oauthlib.oauth2, oauthlib.oauth2.rfc6749, oauthlib.oauth2.rfc6749.clients, tests.unittest, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `oauthlib-3.3.1/tests/test_common.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.488)
- **Top Global Matches:** file_cluster_12: 7.488, file_cluster_15: 7.978, file_cluster_13: 8.396
- **Magnitude:** 149.6 | **LOC:** 244 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 2.294; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (35.5%), Complexity Load (formerly Cognitive Load) (29.9%), Connectivity (formerly Api Exposure) (13.2%)
- **Documentation Coverage:** 94.0299% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_generate_token` **(Annotated & Test Methods)** (Impact: 3.4)
  * `test_generate_client_id` **(Annotated & Test Methods)** (Impact: 3.4)
  * `test_generate_nonce` **(Parameter Forwarders)** (Impact: 3.1)
    * *Intent:* """Ping me (ib-lundgren) when you discover how to test randomness."""
  * `test_urldecode` **(Annotated & Test Methods)** (Impact: 2.6)
  * `test_non_unicode_params` **(Annotated & Test Methods)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 44`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Test Assertions `test: 115`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.294
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` oauthlib, oauthlib.common, tests.unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `oauthlib-3.3.1/tests/oauth1/rfc5849/test_signatures.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.038)
- **Top Global Matches:** file_cluster_15: 6.038, file_cluster_2: 6.525, file_cluster_11: 7.363
- **Magnitude:** 149.2 | **LOC:** 904 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 2.294; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.9%), Connectivity (formerly Api Exposure) (8.8%)
- **Documentation Coverage:** 17.6471% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_base_string_uri` **(I/O & Config Routines)** (Impact: 6.7)
    * *Intent:* """ Test the ``base_string_uri`` function. """
  * `test_hmac_false_positives` **(I/O & Config Routines)** (Impact: 6.7)
    * *Intent:* """ Test verify_hmac-* functions will correctly detect invalid signatures. """
  * `test_rsa_false_positives` **(I/O & Config Routines)** (Impact: 6.7)
    * *Intent:* """ Test verify_rsa-* functions will correctly detect invalid signatures. """
  * `test_rsa_bad_keys` **(I/O & Config Routines)** (Impact: 6.0)
    * *Intent:* """ Testing RSA sign and verify with bad key values produces errors. This test is useful for coverag...
  * `test_plaintext_false_positives` **(I/O & Config Routines)** (Impact: 4.8)
    * *Intent:* """ Test verify_plaintext function will correctly detect invalid signatures. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 56
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 52`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 18`, Test Assertions `test: 96`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.294
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` jwt, oauthlib.oauth1.rfc5849.signature, tests.unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `oauthlib-3.3.1/oauthlib/openid/connect/core/grant_types/base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.758)
- **Top Global Matches:** file_cluster_12: 6.758, file_cluster_15: 8.917, file_cluster_7: 9.467
- **Magnitude:** 143.6 | **LOC:** 331 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **6**; blast radius 6.87; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.2%), Complexity Load (formerly Cognitive Load) (52.7%)
- **Documentation Coverage:** 55.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `openid_authorization_validator` **(Many-Argument Workhorses)** (Impact: 29.3)
    * *Intent:* """Perform OpenID Connect specific authorization request validation. nonce OPTIONAL. String value us...
  * `add_id_token` **(Many-Argument Workhorses)** (Impact: 25.6)
    * *Intent:* """ Construct an initial version of id_token, and let the request_validator sign or encrypt it. The ...
  * `__setattr__` **(Compute Cores)** (Impact: 6.3)
  * `_inflate_claims` **(Stateful Encapsulated Methods)** (Impact: 5.7)
    * *Intent:* # this may be called multiple times in a single request so make sure we only de-serialize the claims...
  * `id_token_hash` **(Many-Argument Workhorses)** (Impact: 3.2)
    * *Intent:* """ Its value is the base64url encoding of the left-most half of the hash of the octets of the ASCII...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 23`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.87
  * `Betweenness (structural):` 9e-05 | `Closeness (structural):` 0.056178
  * `Imports (Out-Degree: 1):` base64, hashlib, json, logging, oauthlib.oauth2.rfc6749.errors, time
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `oauthlib-3.3.1/tests/oauth2/rfc6749/grant_types/test_refresh_token.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.249)
- **Top Global Matches:** file_cluster_15: 7.249, file_cluster_13: 7.461, file_cluster_2: 7.935
- **Magnitude:** 139.54 | **LOC:** 228 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 2.572; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (64.8%), Guard Balance (formerly Safety Score) (51.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 90.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_custom_auth_validators_unsupported` **(Annotated & Test Methods)** (Impact: 2.1)
  * `test_authentication_required_populate_client_id` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* """ Make sure that request.client_id is populated from request.client.client_id if None. """
  * `setUp` **(Parameter Forwarders)** (Impact: 2.0)
  * `test_create_token_response` **(Annotated & Test Methods)** (Impact: 2.0)
  * `test_create_token_inherit_scope` **(Annotated & Test Methods)** (Impact: 2.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 77`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 2`, Test Assertions `test: 71`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.572
  * `Betweenness (structural):` 0.000218 | `Closeness (structural):` 0.006369
  * `Imports (Out-Degree: 6):` json, oauthlib.common, oauthlib.oauth2.rfc6749, oauthlib.oauth2.rfc6749.grant_types, oauthlib.oauth2.rfc6749.tokens, tests.unittest, unittest
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `oauthlib-3.3.1/tests/oauth1/rfc5849/test_client.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.813)
- **Top Global Matches:** file_cluster_15: 6.813, file_cluster_13: 7.652, file_cluster_10: 7.886
- **Magnitude:** 137.92 | **LOC:** 270 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 2.294; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (68.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.4%), Complexity Load (formerly Cognitive Load) (24.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_decoding` **(Annotated & Test Methods)** (Impact: 3.3)
  * `test_sign_get_with_body` **(Parameter Forwarders)** (Impact: 3.2)
  * `test_rsa_method` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_case_insensitive_headers` **(I/O & Config Routines)** (Impact: 2.5)
  * `test_register_method` **(Callbacks & Closures)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 52`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 71`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.294
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` oauthlib.common, oauthlib.oauth1, oauthlib.oauth1.rfc5849, tests.unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/request_validator.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.89)
- **Top Global Matches:** file_cluster_15: 6.89, file_cluster_2: 7.955, file_cluster_11: 8.0
- **Magnitude:** 133.1 | **LOC:** 681 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **1**; blast radius 14.378; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (68.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.0%)
- **Documentation Coverage:** 3.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `save_bearer_token` **(Many-Argument Workhorses)** (Impact: 4.9)
    * *Intent:* """Persist the Bearer token. The Bearer token should at minimum be associated with: - a client and i...
  * `validate_bearer_token` **(Many-Argument Workhorses)** (Impact: 4.8)
    * *Intent:* """Ensure the Bearer token is valid and authorized access to scopes. :param token: A string of rando...
  * `introspect_token` **(Many-Argument Workhorses)** (Impact: 4.7)
    * *Intent:* """Introspect an access or refresh token. Called once the introspect request is validated. This meth...
  * `validate_code` **(Many-Argument Workhorses)** (Impact: 4.5)
    * *Intent:* """Verify that the authorization_code is valid and assigned to the given client. Before returning tr...
  * `save_authorization_code` **(Many-Argument Workhorses)** (Impact: 4.4)
    * *Intent:* """Persist the authorization_code. The code should at minimum be stored with: - the client_id (``cli...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`, Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 14.378
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.177854
  * `Imports (Out-Degree: 0):` logging
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `oauthlib-3.3.1/tests/oauth2/rfc6749/endpoints/test_scope_handling.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.412)
- **Top Global Matches:** file_cluster_15: 6.412, file_cluster_2: 7.618, file_cluster_11: 7.696
- **Magnitude:** 128.92 | **LOC:** 194 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 2.294; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (94.2%), Guard Balance (formerly Safety Score) (65.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (9.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_scope_preservation` **(I/O & Config Routines)** (Impact: 9.1)
  * `test_scope_extraction` **(I/O & Config Routines)** (Impact: 3.9)
  * `test_scope_changed` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_invalid_scope` **(I/O & Config Routines)** (Impact: 2.9)
  * `set_request_scopes` **(Parameter Forwarders)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 87
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 67`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 34`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.294
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .test_utils, json, oauthlib.oauth2, tests.unittest, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `oauthlib-3.3.1/tests/oauth2/rfc6749/test_parameters.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.669)
- **Top Global Matches:** file_cluster_12: 6.669, file_cluster_7: 8.961, file_cluster_15: 9.019
- **Magnitude:** 127.26 | **LOC:** 332 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 2.294; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Guard Balance (formerly Safety Score) (55.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (20.4%)
- **Documentation Coverage:** 41.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_json_token_response` **(Type Conversions)** (Impact: 4.2)
    * *Intent:* """Verify correct parameter parsing and validation for token responses. """
  * `test_parse_expires` **(I/O & Config Routines)** (Impact: 4.1)
  * `test_url_encoded_token_response` **(Type Conversions)** (Impact: 4.0)
    * *Intent:* """Verify fallback parameter parsing and validation for token responses. """
  * `test_grant_response` **(Annotated & Test Methods)** (Impact: 2.3)
    * *Intent:* """Verify correct parameter parsing and validation for auth code responses."""
  * `record_scope_change` **(Parameter Forwarders)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 79
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 75`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 7`, Test Assertions `test: 54`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.294
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` oauthlib, oauthlib.oauth2.rfc6749.errors, oauthlib.oauth2.rfc6749.parameters, tests.unittest, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `oauthlib-3.3.1/tests/oauth2/rfc6749/endpoints/test_introspect_endpoint.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.779)
- **Top Global Matches:** file_cluster_13: 7.779, file_cluster_15: 7.857, file_cluster_12: 7.963
- **Magnitude:** 118.66 | **LOC:** 169 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 2.294; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (87.3%), Guard Balance (formerly Safety Score) (56.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (10.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_introspect_invalid_request_method` **(Compute Cores)** (Impact: 6.4)
  * `test_introspect_bad_post_request` **(I/O & Config Routines)** (Impact: 3.5)
  * `test_introspect_token_public_client_authentication` **(Compute Cores)** (Impact: 3.4)
  * `test_introspect_token` **(Annotated & Test Methods)** (Impact: 3.3)
  * `setUp` **(I/O & Config Routines)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 48`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 52`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.294
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` json, oauthlib.common, oauthlib.oauth2, tests.unittest, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/clients/service_application.py` (PYTHON) | Magnitude: 104.32 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 51), Variable Declarations (core_var_decl: 21), snake_case Names (design_snake_case: 21), State Mutation (state_mutation: 17)
- `oauthlib-3.3.1/tests/openid/connect/core/test_tokens.py` (PYTHON) | Magnitude: 63.62 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), State Mutation (state_mutation: 30), Variable Declarations (core_var_decl: 30), snake_case Names (design_snake_case: 30)
- `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/endpoints/base.py` (PYTHON) | Magnitude: 98.56 | Delta: **0.127** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 76), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Public / Exported Surface (api: 15), Branches & Conditionals (branch: 14)
- `oauthlib-3.3.1/tests/oauth1/rfc5849/test_utils.py` (PYTHON) | Magnitude: 44.26 | Delta: **0.14** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Test Assertions (test: 32), Variable Declarations (core_var_decl: 14), snake_case Names (design_snake_case: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `oauthlib-3.3.1/tests/oauth2/rfc6749/endpoints/test_introspect_endpoint.py` (PYTHON) | Magnitude: 118.66 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 142), Test Assertions (test: 52), State Mutation (state_mutation: 48), Variable Declarations (core_var_decl: 46)
- `oauthlib-3.3.1/tests/oauth2/rfc6749/grant_types/test_client_credentials.py` (PYTHON) | Magnitude: 42.76 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Test Assertions (test: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 25), State Mutation (state_mutation: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `oauthlib-3.3.1/oauthlib/openid/connect/core/endpoints/pre_configured.py` (PYTHON) | Magnitude: 25.24 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 88), Structural Keywords (return/def/void/export) (structural_boundaries: 20), State Mutation (state_mutation: 14), Variable Declarations (core_var_decl: 13)
- `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/endpoints/signature_only.py` (PYTHON) | Magnitude: 31.64 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 13), State Mutation (state_mutation: 8), Variable Declarations (core_var_decl: 7)
- `oauthlib-3.3.1/oauthlib/oauth2/rfc8628/request_validator.py` (PYTHON) | Magnitude: 5.38 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Public / Exported Surface (api: 2), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1)
- `oauthlib-3.3.1/tests/oauth1/rfc5849/endpoints/test_resource.py` (PYTHON) | Magnitude: 57.3 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Test Assertions (test: 34), State Mutation (state_mutation: 31), Variable Declarations (core_var_decl: 21)
- `oauthlib-3.3.1/tests/oauth1/rfc5849/endpoints/test_authorization.py` (PYTHON) | Magnitude: 33.28 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Test Assertions (test: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 17), State Mutation (state_mutation: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/endpoints/__init__.py` (PYTHON) | Magnitude: 13.64 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Imports & Includes (import: 7)
- `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/endpoints/__init__.py` (PYTHON) | Magnitude: 15.2 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Imports & Includes (import: 7), Space Indentation (indent_spaces: 2), Documentation Blocks (doc: 1)
- `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/clients/__init__.py` (PYTHON) | Magnitude: 13.12 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 6), Documentation Blocks (doc: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/__init__.py` (PYTHON) | Magnitude: 264.96 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 154), State Mutation (state_mutation: 69), Variable Declarations (core_var_decl: 61), snake_case Names (design_snake_case: 46)
- `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/tokens.py` (PYTHON) | Magnitude: 358.88 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 161), State Mutation (state_mutation: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 59), Variable Declarations (core_var_decl: 45)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/parameters.py` (PYTHON) | Magnitude: 51.98 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), State Mutation (state_mutation: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 13)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `oauthlib-3.3.1/oauthlib/openid/connect/core/endpoints/pre_configured.py` -> **Severity: 0.763** (Bridge: 0.008 * Flux: 95.6487%)
- `oauthlib-3.3.1/oauthlib/common.py` -> **Severity: 0.494** (Bridge: 0.0049 * Flux: 100.0%)
- `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/grant_types/base.py` -> **Severity: 0.453** (Bridge: 0.0045 * Flux: 100.0%)
- `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/endpoints/pre_configured.py` -> **Severity: 0.425** (Bridge: 0.0055 * Flux: 77.1539%)
- `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/endpoints/base.py` -> **Severity: 0.332** (Bridge: 0.0033 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `oauthlib-3.3.1/oauthlib/common.py` -> **Severity: 33.547** (Embedded: 0.458 * Error Risk: 73.2502%)
- `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/errors.py` -> **Severity: 25.05** (Embedded: 0.3169 * Error Risk: 79.0494%)
- `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/tokens.py` -> **Severity: 18.212** (Embedded: 0.2163 * Error Risk: 84.189%)
- `oauthlib-3.3.1/tests/unittest/__init__.py` -> **Severity: 17.126** (Embedded: 0.3377 * Error Risk: 50.7142%)
- `oauthlib-3.3.1/oauthlib/__init__.py` -> **Severity: 16.617** (Embedded: 0.3007 * Error Risk: 55.2661%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `oauthlib-3.3.1/oauthlib/common.py` -> **Severity: 8990.994** (Blast Radius: 148.23 * Doc Risk: 60.6557%)
- `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/errors.py` -> **Severity: 5740.2** (Blast Radius: 57.402 * Doc Risk: 100.0%)
- `oauthlib-3.3.1/tests/unittest/__init__.py` -> **Severity: 2716.8** (Blast Radius: 27.168 * Doc Risk: 100.0%)
- `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/errors.py` -> **Severity: 1064.9** (Blast Radius: 10.649 * Doc Risk: 100.0%)
- `oauthlib-3.3.1/oauthlib/oauth1/rfc5849/endpoints/base.py` -> **Severity: 939.636** (Blast Radius: 10.336 * Doc Risk: 90.9091%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 3229 call pairs -- scoped 38.6%, unique 0.0%, ambiguous 9.9%, external 51.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 3229 | 38.6% | 0.0% | 9.9% | 51.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 118 source files by call graph, 0 headers by include count, 40 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `oauthlib-3.3.1/oauthlib/common.py` | 60 (+1 possible) | 169 | 238 |
| `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/tokens.py` | 20 (+8 possible) | 82 | 7 |
| `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/request_validator.py` | 13 (+3 possible) | 21 | 29 |
| `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/grant_types/base.py` | 11 | 16 | 7 |
| `oauthlib-3.3.1/oauthlib/oauth2/rfc6749/utils.py` | 10 | 28 | 26 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| jwt | 5 | 5 | 0 |
| blinker | 1 | 1 | 0 |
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
