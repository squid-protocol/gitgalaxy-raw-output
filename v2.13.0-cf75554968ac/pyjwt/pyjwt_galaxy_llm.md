# ARCHITECTURAL_BRIEF: pyjwt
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
- **Scope:** 53 analyzed artifact(s), 5587 LOC.
- **Load-bearing artifact:** `pyjwt-2.12.1/jwt/exceptions.py` -- 12 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pyjwt-2.12.1/jwt/algorithms.py` -- pulls in 22 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pyjwt-2.12.1/tests/test_algorithms.py` at magnitude 805.62 (structural weight, not risk).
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
| Total Artifacts | 84 |
| Analyzed Artifacts (Scanned) | 53 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 31 |
| Total LOC | 5587 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 63.1% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.1901 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1216 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.5809 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 3 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 25 | 5334 | 47.2% |
| JSON | 18 | 118 | 34.0% |
| PLAINTEXT | 6 | 0 | 11.3% |
| MARKDOWN | 2 | 0 | 3.8% |
| MAKEFILE | 1 | 124 | 1.9% |
| CSS | 1 | 11 | 1.9% |

## 4.1 SOURCE ENCODINGS
All 53 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 55%, Large Core Modules (3) 9%, Large Core Modules 8%, Declarative / Non-Code 6%, Large Core Modules (2) 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 44 | 83.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 8 | 15.1% |
| Static: Minified & Vendor Opaque Mass | 1 | 1.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 31*

**Composition by Extension & Reason:**
- `.rst`: 10x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 4x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.pem`: 3x Excluded (Unsupported Extension: '.pem')
- `.priv`: 3x Excluded (Unsupported Extension: '.priv')
- `.yaml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 2x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.pub`: 1x Excluded (Unsupported Extension: '.pub')
- `.cer`: 1x Excluded (Unsupported Extension: '.cer')
- `.py`: 1x Excluded (Saturation: Line 31 exceeds 500 chars)
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 60.6 | 11.2 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 78.1 | 29.8 | 40.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 97.1 | 3.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.2 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 98.6 | 16.3 | 3.7 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 23.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 81.8 | 1.8 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 48.9 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 39.4 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 4.4 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 120 | 10 | 6 | `pyjwt-2.12.1/tests/test_algorithms.py` |
| cleanup | 305 | 11 | 3 | `pyjwt-2.12.1/tests/test_algorithms.py` |
| guards | 518 | 16 | 42 | `pyjwt-2.12.1/tests/test_api_jws.py` |
| danger | 274 | 16 | 12 | `pyjwt-2.12.1/jwt/algorithms.py` |
| concurrency | 3 | 2 | 0 | `pyjwt-2.12.1/jwt/api_jwk.py` |
| connectivity | 460 | 25 | 21 | `pyjwt-2.12.1/tests/test_algorithms.py` |
| io | 238 | 7 | 2 | `pyjwt-2.12.1/tests/test_algorithms.py` |
| crypto | 40 | 7 | 1 | `pyjwt-2.12.1/tests/test_algorithms.py` |
| ipc | 0 | 0 | 0 | - |
| time | 20 | 5 | 0 | `pyjwt-2.12.1/tests/test_api_jwt.py` |
| serialization | 72 | 12 | 2 | `pyjwt-2.12.1/tests/test_api_jwk.py` |
| regex | 3 | 2 | 0 | `pyjwt-2.12.1/jwt/utils.py` |
| events | 0 | 0 | 0 | - |
| tests | 493 | 10 | 4 | `pyjwt-2.12.1/tests/test_algorithms.py` |
| docs | 113 | 14 | 7 | `pyjwt-2.12.1/tests/test_algorithms.py` |
| debt | 60 | 4 | 0 | `pyjwt-2.12.1/docs/Makefile` |
| mutation | 2618 | 24 | 139 | `pyjwt-2.12.1/tests/test_algorithms.py` |
| dead_code | 300 | 9 | 4 | `pyjwt-2.12.1/tests/test_algorithms.py` |
| credential | 76 | 13 | 3 | `pyjwt-2.12.1/tests/test_algorithms.py` |
| threat | 8 | 3 | 0 | `pyjwt-2.12.1/tests/test_api_jws.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pyjwt-2.12.1/tests/test_algorithms.py` (Hits: 162)
- `pyjwt-2.12.1/tests/test_api_jwk.py` (Hits: 40)
- `pyjwt-2.12.1/tests/test_api_jws.py` (Hits: 24)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **exceptions.py** (`pyjwt-2.12.1/jwt/exceptions.py`) — 12 inbound connections
2. **algorithms.py** (`pyjwt-2.12.1/jwt/algorithms.py`) — 9 inbound connections
3. **api_jwk.py** (`pyjwt-2.12.1/jwt/api_jwk.py`) — 8 inbound connections
4. **utils.py** (`pyjwt-2.12.1/jwt/utils.py`) — 7 inbound connections
5. **api_jws.py** (`pyjwt-2.12.1/jwt/api_jws.py`) — 6 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **algorithms.py** (`pyjwt-2.12.1/jwt/algorithms.py`) — 22 outbound dependencies
2. **test_algorithms.py** (`pyjwt-2.12.1/tests/test_algorithms.py`) — 17 outbound dependencies
3. **api_jwt.py** (`pyjwt-2.12.1/jwt/api_jwt.py`) — 16 outbound dependencies
4. **test_api_jws.py** (`pyjwt-2.12.1/tests/test_api_jws.py`) — 13 outbound dependencies
5. **test_api_jwt.py** (`pyjwt-2.12.1/tests/test_api_jwt.py`) — 13 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `encode` **(Many-Argument Workhorses)** (@ `pyjwt-2.12.1/jwt/api_jws.py`) -> Impact: **70.5** | LOC: 89
- `__init__` **(Many-Argument Workhorses)** (@ `pyjwt-2.12.1/jwt/api_jwk.py`) -> Impact: **45.1** | LOC: 63
  * *Intent:* """A class that represents a `JSON Web Key <https://www.rfc-editor.org/rfc/rfc7517>`_. :param jwk_data: The decoded JWK data. :type jwk_data: dict[str...
- `_validate_claims` **(Many-Argument Workhorses)** (@ `pyjwt-2.12.1/jwt/api_jwt.py`) -> Impact: **41.6** | LOC: 41
- `_validate_aud` **(Many-Argument Workhorses)** (@ `pyjwt-2.12.1/jwt/api_jwt.py`) -> Impact: **40.5** | LOC: 49
- `from_jwk` **(Defensive Guards)** (@ `pyjwt-2.12.1/jwt/algorithms.py`) -> Impact: **34.7** | LOC: 72
- `_verify_signature` **(Many-Argument Workhorses)** (@ `pyjwt-2.12.1/jwt/api_jws.py`) -> Impact: **33.6** | LOC: 37
- `decode_complete` **(Many-Argument Workhorses)** (@ `pyjwt-2.12.1/jwt/api_jws.py`) -> Impact: **30.8** | LOC: 50
- `from_jwk` **(Defensive Guards)** (@ `pyjwt-2.12.1/jwt/algorithms.py`) -> Impact: **27.5** | LOC: 70
- `decode_complete` **(Many-Argument Workhorses)** (@ `pyjwt-2.12.1/jwt/api_jwt.py`) -> Impact: **27.1** | LOC: 109
- `to_jwk` **(Defensive Guards)** (@ `pyjwt-2.12.1/jwt/algorithms.py`) -> Impact: **22.9** | LOC: 42

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pyjwt-2.12.1/tests` | 11 | 2100.78 | 10.78% | 0.0% |
| `pyjwt-2.12.1/jwt` | 12 | 1821.12 | 28.2% | 8.09% |
| `pyjwt-2.12.1/tests/keys` | 19 | 248.58 | 0.3% | 0.0% |
| `pyjwt-2.12.1/docs` | 3 | 69.74 | 11.3% | 24.03% |
| `pyjwt-2.12.1/PyJWT.egg-info` | 4 | 4.72 | 0.0% | 0.0% |
| `pyjwt-2.12.1` | 3 | 3.0 | 0.0% | 0.0% |
| `pyjwt-2.12.1/docs/_static` | 1 | 0.14 | 5.12% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `pyjwt-2.12.1/jwt/help.py` -> **97.0688%** Exposure
- `pyjwt-2.12.1/docs/conf.py` -> **72.0768%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `pyjwt-2.12.1/docs/conf.py` -> **100.0%** Exposure
- `pyjwt-2.12.1/jwt/api_jws.py` -> **100.0%** Exposure
- `pyjwt-2.12.1/jwt/help.py` -> **100.0%** Exposure
- `pyjwt-2.12.1/jwt/jwks_client.py` -> **100.0%** Exposure
- `pyjwt-2.12.1/jwt/utils.py` -> **99.9999%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pyjwt-2.12.1/tests/test_algorithms.py` -> **103** Orphaned Functions | **0** Duplicates
- `pyjwt-2.12.1/tests/test_api_jwt.py` -> **81** Orphaned Functions | **0** Duplicates
- `pyjwt-2.12.1/tests/test_api_jws.py` -> **79** Orphaned Functions | **0** Duplicates
- `pyjwt-2.12.1/tests/test_api_jwk.py` -> **22** Orphaned Functions | **0** Duplicates
- `pyjwt-2.12.1/tests/test_utils.py` -> **4** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `pyjwt-2.12.1/tests/test_advisory.py` -> **100.0%** Exposure
- `pyjwt-2.12.1/tests/test_api_jwt.py` -> **99.9871%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `131` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pyjwt-2.12.1/tests/test_algorithms.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.539)
- **Top Global Matches:** file_cluster_12: 8.539, file_cluster_7: 9.67, file_cluster_5: 10.14
- **Magnitude:** 805.62 | **LOC:** 1624 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 12.326; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (32.4%), Connectivity (formerly Api Exposure) (12.7%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_ec_to_jwk_with_valid_curves` **(Defensive Guards)** (Impact: 11.7)
  * `test_rsa_to_jwk_returns_correct_values_for_private_key` **(Many-Argument Workhorses)** (Impact: 8.2)
  * `test_ec_jwk_fails_on_invalid_json` **(I/O & Config Routines)** (Impact: 7.2)
  * `test_rsa_to_jwk_returns_correct_values_for_public_key` **(Defensive Guards)** (Impact: 6.5)
  * `test_okp_ed25519_to_jwk_works_with_from_jwk` **(Type Conversions)** (Impact: 6.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 416
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 521`, Calls & Signatures With Arguments `args: 103`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 47`, State Mutation `state_mutation: 334`, Unreferenced Definitions `unreferenced_by_name: 103`
* *Architecture:* File & Network I/O `io: 162`, Public / Exported Surface `api: 108`, Imports & Includes `import: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 109`, Documentation Blocks `doc: 22`, Test Assertions `test: 180`, Resource Cleanup (close/free/dispose) `cleanup: 151`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.326
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` .keys, .utils, base64, cryptography.hazmat.primitives.asymmetric, cryptography.hazmat.primitives.asymmetric.ec, cryptography.hazmat.primitives.asymmetric.ed25519, cryptography.hazmat.primitives.asymmetric.ed448, cryptography.hazmat.primitives.asymmetric.rsa...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyjwt-2.12.1/jwt/algorithms.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.649)
- **Top Global Matches:** file_cluster_5: 7.649, file_cluster_12: 8.724, file_cluster_7: 10.299
- **Magnitude:** 620.6 | **LOC:** 999 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **22**; blast radius 68.341; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (83.6%), Guard Balance (formerly Safety Score) (62.6%), Complexity Load (formerly Cognitive Load) (60.6%)
- **Documentation Coverage:** 80.3922% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_jwk` **(Defensive Guards)** (Impact: 34.7)
  * `from_jwk` **(Defensive Guards)** (Impact: 27.5)
  * `to_jwk` **(Defensive Guards)** (Impact: 22.9)
  * `to_jwk` **(Defensive Guards)** (Impact: 17.8)
  * `from_jwk` **(Defensive Guards)** (Impact: 17.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 73 instances
* *State Mutation (weighted view):* 238
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 111`, Structural Keywords (return/def/void/export) `structural_boundaries: 190`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, State Mutation `state_mutation: 92`
* *Architecture:* Public / Exported Surface `api: 55`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 65`, Documentation Blocks `doc: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 68.341
  * `Betweenness (structural):` 0.004274 | `Closeness (structural):` 0.196923
  * `Imports (Out-Degree: 3):` .exceptions, .types, .utils, __future__, abc, cryptography.exceptions, cryptography.hazmat.backends, cryptography.hazmat.primitives...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `pyjwt-2.12.1/tests/test_api_jwt.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.66)
- **Top Global Matches:** file_cluster_15: 7.66, file_cluster_0: 8.142, file_cluster_12: 8.606
- **Magnitude:** 542.8 | **LOC:** 1103 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 12.326; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Guard Balance (formerly Safety Score) (50.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (24.5%)
- **Documentation Coverage:** 91.5663% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_decode_with_expiration_with_leeway` **(Defensive Guards)** (Impact: 6.9)
  * `test_decode_warns_on_unsupported_kwarg` **(Defensive Guards)** (Impact: 6.7)
  * `test_decode_complete_warns_on_unsupported_kwarg` **(Defensive Guards)** (Impact: 6.7)
  * `test_validate_iss_with_container_of_str` **(Compute Cores)** (Impact: 4.1)
    * *Intent:* """Check _validate_iss works with Container[str]."""
  * `test_encode_bad_type` **(Type Conversions)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 229
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 227`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 213`, Unreferenced Definitions `unreferenced_by_name: 81`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 85`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 49`, Documentation Blocks `doc: 8`, Test Assertions `test: 131`, Resource Cleanup (close/free/dispose) `cleanup: 49`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.326
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` .utils, calendar, datetime, decimal, json, jwt.api_jwk, jwt.api_jwt, jwt.exceptions...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyjwt-2.12.1/tests/test_api_jws.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.309)
- **Top Global Matches:** file_cluster_12: 7.309, file_cluster_15: 8.588, file_cluster_13: 9.376
- **Magnitude:** 519.22 | **LOC:** 1119 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 12.326; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.6%), Complexity Load (formerly Cognitive Load) (22.4%), Connectivity (formerly Api Exposure) (12.6%)
- **Documentation Coverage:** 98.7654% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_decode_warns_on_unsupported_kwarg` **(Defensive Guards)** (Impact: 7.0)
  * `test_decode_complete_warns_on_unuspported_kwarg` **(Defensive Guards)** (Impact: 7.0)
  * `test_rsa_related_algorithms` **(Defensive Guards)** (Impact: 6.1)
  * `test_ecdsa_related_algorithms` **(Defensive Guards)** (Impact: 5.9)
  * `test_encode_decode_ecdsa_related_algorithms` **(Defensive Guards)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 203
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 299`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 81`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 191`, Unreferenced Definitions `unreferenced_by_name: 79`
* *Architecture:* File & Network I/O `io: 24`, Public / Exported Surface `api: 83`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 113`, Documentation Blocks `doc: 2`, Test Assertions `test: 126`, Resource Cleanup (close/free/dispose) `cleanup: 52`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.326
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` .utils, cryptography.hazmat.primitives.asymmetric.ec, cryptography.hazmat.primitives.asymmetric.rsa, cryptography.hazmat.primitives.serialization, decimal, json, jwt.algorithms, jwt.api_jwk...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyjwt-2.12.1/jwt/api_jws.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.804)
- **Top Global Matches:** file_cluster_5: 9.804, file_cluster_12: 11.059, file_cluster_4: 11.169
- **Magnitude:** 380.3 | **LOC:** 408 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **12**; blast radius 29.904; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.4%), Complexity Load (formerly Cognitive Load) (58.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 58.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `encode` **(Many-Argument Workhorses)** (Impact: 70.5)
  * `_verify_signature` **(Many-Argument Workhorses)** (Impact: 33.6)
  * `decode_complete` **(Many-Argument Workhorses)** (Impact: 30.8)
  * `_validate_crit` **(Stateful Encapsulated Methods)** (Impact: 12.8)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 10.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 156
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 62`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 29.904
  * `Betweenness (structural):` 0.004965 | `Closeness (structural):` 0.137363
  * `Imports (Out-Degree: 6):` .algorithms, .api_jwk, .exceptions, .types, .utils, .warnings, __future__, binascii...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `pyjwt-2.12.1/jwt/api_jwt.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.218)
- **Top Global Matches:** file_cluster_5: 9.218, file_cluster_12: 10.794, file_cluster_7: 11.339
- **Magnitude:** 295.26 | **LOC:** 591 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **16**; blast radius 24.652; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Guard Balance (formerly Safety Score) (62.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (24.3%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_validate_claims` **(Many-Argument Workhorses)** (Impact: 41.6)
  * `_validate_aud` **(Many-Argument Workhorses)** (Impact: 40.5)
  * `decode_complete` **(Many-Argument Workhorses)** (Impact: 27.1)
  * `encode` **(Many-Argument Workhorses)** (Impact: 20.2)
  * `_validate_iss` **(Stateful Encapsulated Methods)** (Impact: 17.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 34`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 24.652
  * `Betweenness (structural):` 0.003017 | `Closeness (structural):` 0.102564
  * `Imports (Out-Degree: 6):` .algorithms, .api_jwk, .api_jws, .exceptions, .types, .warnings, __future__, calendar...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `pyjwt-2.12.1/tests/test_api_jwk.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.661)
- **Top Global Matches:** file_cluster_13: 8.661, file_cluster_12: 9.155, file_cluster_15: 9.996
- **Magnitude:** 163.3 | **LOC:** 342 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 12.326; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (39.2%), Guard Balance (formerly Safety Score) (37.1%), Connectivity (formerly Api Exposure) (11.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_from_dict_should_throw_exception_if_arg_is_invalid` **(Annotated & Test Methods)** (Impact: 3.5)
  * `test_keyset_iterator` **(Annotated & Test Methods)** (Impact: 3.4)
  * `test_keyset_should_index_by_kid` **(Annotated & Test Methods)** (Impact: 2.5)
  * `test_should_load_key_from_jwk_data_dict` **(Defensive Guards)** (Impact: 2.4)
  * `test_should_load_key_from_jwk_data_json_string` **(Defensive Guards)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 88
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 150`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 84`, TODO / Stub Markers `planned_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* File & Network I/O `io: 40`, Public / Exported Surface `api: 24`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 64`, Test Assertions `test: 36`, Resource Cleanup (close/free/dispose) `cleanup: 36`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.326
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .utils, json, jwt.algorithms, jwt.api_jwk, jwt.exceptions, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyjwt-2.12.1/jwt/api_jwk.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.086)
- **Top Global Matches:** file_cluster_4: 9.086, file_cluster_12: 10.005, file_cluster_5: 10.109
- **Magnitude:** 141.54 | **LOC:** 189 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **8**; blast radius 48.92; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (69.3%), Guard Balance (formerly Safety Score) (63.5%)
- **Documentation Coverage:** 56.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 45.1)
    * *Intent:* """A class that represents a `JSON Web Key <https://www.rfc-editor.org/rfc/rfc7517>`_. :param jwk_da...
  * `__init__` **(Defensive Guards)** (Impact: 11.5)
  * `__getitem__` **(Compute Cores)** (Impact: 5.4)
  * `from_json` **(Parameter Forwarders)** (Impact: 2.3)
    * *Intent:* """Create a :class:`PyJWK` object from a JSON string. Implicitly calls :meth:`PyJWK.from_dict()`. :p...
  * `from_dict` **(Parameter Forwarders)** (Impact: 2.2)
    * *Intent:* """Creates a :class:`PyJWK` object from a JSON-like dictionary. :param obj: The JWK data, as a dicti...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 20`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 48.92
  * `Betweenness (structural):` 0.003205 | `Closeness (structural):` 0.180556
  * `Imports (Out-Degree: 3):` .algorithms, .exceptions, .types, __future__, collections.abc, json, time, typing
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `pyjwt-2.12.1/jwt/jwks_client.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.333)
- **Top Global Matches:** file_cluster_5: 7.333, file_cluster_12: 8.109, file_cluster_7: 8.384
- **Magnitude:** 140.64 | **LOC:** 234 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 18.017; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 14.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 22.8)
  * `get_signing_keys` **(Compute Cores)** (Impact: 9.9)
    * *Intent:* """Return all signing keys from the JWK Set. Filters the JWK Set to keys whose ``use`` is ``"sig"`` ...
  * `get_jwk_set` **(Defensive Guards)** (Impact: 9.8)
    * *Intent:* """Return the JWK Set, using the cache when available. :param refresh: Force a fresh fetch from the ...
  * `fetch_data` **(Defensive Guards)** (Impact: 7.1)
    * *Intent:* """Fetch the JWK Set from the JWKS endpoint. Makes an HTTP request to the configured ``uri`` and ret...
  * `get_signing_key` **(Compute Cores)** (Impact: 6.5)
    * *Intent:* """Return the signing key matching the given ``kid``. If no match is found in the current JWK Set, t...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 24`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 8`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.017
  * `Betweenness (structural):` 0.002262 | `Closeness (structural):` 0.062937
  * `Imports (Out-Degree: 4):` .api_jwk, .api_jwt, .exceptions, .jwk_set_cache, __future__, functools, json, ssl...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyjwt-2.12.1/jwt/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.549)
- **Top Global Matches:** file_cluster_0: 7.549, file_cluster_12: 7.857, file_cluster_15: 8.453
- **Magnitude:** 89.34 | **LOC:** 143 | **CtrlFlow:** 8.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **6**; blast radius 56.501; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.9%), Connectivity (formerly Api Exposure) (63.1%), Complexity Load (formerly Cognitive Load) (58.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `force_bytes` **(Defensive Guards)** (Impact: 6.0)
  * `to_base64url_uint` **(Generic / Templated Code)** (Impact: 5.7)
  * `raw_to_der_signature` **(Type Conversions)** (Impact: 4.0)
  * `bytes_from_int` **(Generic / Templated Code)** (Impact: 3.8)
  * `base64url_decode` **(Generic / Templated Code)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 19`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 56.501
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.188811
  * `Imports (Out-Degree: 0):` base64, binascii, cryptography.hazmat.primitives.asymmetric.ec, cryptography.hazmat.primitives.asymmetric.utils, re, typing
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `pyjwt-2.12.1/docs/conf.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.456)
- **Top Global Matches:** file_cluster_15: 5.456, file_cluster_2: 6.837, file_cluster_11: 7.586
- **Magnitude:** 38.26 | **LOC:** 142 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 12.326; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (72.1%), Guard Balance (formerly Safety Score) (68.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_version` **(Compute Cores)** (Impact: 3.3)
    * *Intent:* """ Build a path from *file_paths* and search for a ``__version__`` string inside. """
  * `read` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* """ Build an absolute path from *parts* and and return the contents of the resulting file. Assume UT...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 24`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.326
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` os, re
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyjwt-2.12.1/jwt/help.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.651)
- **Top Global Matches:** file_cluster_12: 6.651, file_cluster_11: 8.405, file_cluster_7: 8.756
- **Magnitude:** 35.28 | **LOC:** 67 | **CtrlFlow:** 10.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 12.326; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.1%), Guard Balance (formerly Safety Score) (63.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `info` **(I/O & Config Routines)** (Impact: 7.2)
    * *Intent:* """ Generate information for a bug report. Based on the requests package help utility module. """
  * `main` **(Interface Declarations)** (Impact: 1.1)
    * *Intent:* """Pretty-print the bug information as JSON."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`, Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.326
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` .__version__, cryptography, json, platform, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyjwt-2.12.1/docs/Makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.419)
- **Top Global Matches:** file_cluster_2: 6.419, file_cluster_17: 8.028, file_cluster_12: 8.18
- **Magnitude:** 30.48 | **LOC:** 154 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (4.4%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `help` **(I/O & Config Routines)** (Impact: 1.5)
  * `qthelp` **(I/O & Config Routines)** (Impact: 1.4)
  * `devhelp` **(I/O & Config Routines)** (Impact: 1.4)
  * `latex` **(I/O & Config Routines)** (Impact: 1.3)
  * `texinfo` **(I/O & Config Routines)** (Impact: 1.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Function Declarations `func_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* Public / Exported Surface `api: 2`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.326
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyjwt-2.12.1/jwt/jwk_set_cache.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.228)
- **Top Global Matches:** file_cluster_0: 6.228, file_cluster_15: 7.957, file_cluster_11: 9.396
- **Magnitude:** 28.96 | **LOC:** 32 | **CtrlFlow:** 26.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 16.155; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.1%), Guard Balance (formerly Safety Score) (55.0%), Connectivity (formerly Api Exposure) (51.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `put` **(Compute Cores)** (Impact: 5.5)
  * `is_expired` **(Parameter Forwarders)** (Impact: 4.6)
  * `get` **(Generic / Templated Code)** (Impact: 4.5)
  * `__init__` **(Generic / Templated Code)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.155
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.05235
  * `Imports (Out-Degree: 1):` .api_jwk, time, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyjwt-2.12.1/jwt/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.185)
- **Top Global Matches:** file_cluster_2: 4.185, file_cluster_17: 5.182, file_cluster_13: 5.929
- **Magnitude:** 28.4 | **LOC:** 79 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **6**; blast radius 40.178; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.0%), Guard Balance (formerly Safety Score) (56.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (20.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 12`
* *Risk/State:* State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 40.178
  * `Betweenness (structural):` 0.011752 | `Closeness (structural):` 0.096154
  * `Imports (Out-Degree: 6):` .api_jwk, .api_jws, .api_jwt, .exceptions, .jwks_client, .warnings
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `pyjwt-2.12.1/jwt/exceptions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.933)
- **Top Global Matches:** file_cluster_15: 5.933, file_cluster_2: 6.689, file_cluster_11: 6.935
- **Magnitude:** 26.12 | **LOC:** 114 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); blast radius 82.294; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (98.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.6%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Parameter Forwarders)** (Impact: 1.8)
  * `__str__` **(Parameter Forwarders)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 21`
* *Defense:* Documentation Blocks `doc: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 82.294
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.259615
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `pyjwt-2.12.1/jwt/types.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.909)
- **Top Global Matches:** file_cluster_5: 6.909, file_cluster_7: 7.299, file_cluster_14: 9.814
- **Magnitude:** 20.6 | **LOC:** 70 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **1**; blast radius 54.776; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (60.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (44.2%), Mutation Surface (formerly State Flux) (31.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 54.776
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.17928
  * `Imports (Out-Degree: 0):` typing
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `pyjwt-2.12.1/tests/keys/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.949)
- **Top Global Matches:** file_cluster_12: 7.949, file_cluster_5: 8.211, file_cluster_7: 9.083
- **Magnitude:** 18.24 | **LOC:** 53 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 13.636; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (55.5%), Guard Balance (formerly Safety Score) (55.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (5.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decode_value` **(Generic / Templated Code)** (Impact: 1.6)
  * `load_ec_pub_key_p_521` **(Interface Declarations)** (Impact: 1.4)
  * `load_hmac_key` **(Interface Declarations)** (Impact: 1.2)
  * `load_rsa_pub_key` **(Interface Declarations)** (Impact: 1.1)
  * `load_rsa_pub_key` **(Interface Declarations)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 4`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 6`, Imports & Includes `import: 10`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.636
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.019231
  * `Imports (Out-Degree: 2):` cryptography.hazmat.primitives.asymmetric, json, jwt.algorithms, jwt.utils, os, sys, typing, typing_extensions
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyjwt-2.12.1/tests/test_advisory.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.695)
- **Top Global Matches:** file_cluster_13: 7.695, file_cluster_2: 7.926, file_cluster_15: 8.341
- **Magnitude:** 16.74 | **LOC:** 120 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 12.326; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Dead Code Surface (formerly Dead Code) (81.8%), Guard Balance (formerly Safety Score) (54.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_ghsa_ffqj_6fqr_9h24` **(I/O & Config Routines)** (Impact: 3.9)
    * *Intent:* # Generate ed25519 private key # private_key = ed25519.Ed25519PrivateKey.generate() # Get private ke...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 10`, Commented-Out Code `dead_code: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 12.326
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` .utils, jwt, jwt.algorithms, jwt.exceptions, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyjwt-2.12.1/tests/keys/jwk_rsa_key.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.089)
- **Top Global Matches:** file_cluster_2: 2.089, file_cluster_17: 4.924, file_cluster_13: 6.259
- **Magnitude:** 15.26 | **LOC:** 14 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.326
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyjwt-2.12.1/tests/keys/jwk_okp_key_Ed448.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.149)
- **Top Global Matches:** file_cluster_2: 2.149, file_cluster_17: 4.951, file_cluster_13: 6.278
- **Magnitude:** 14.68 | **LOC:** 10 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.326
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyjwt-2.12.1/tests/keys/jwk_ec_key_P-256.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.171)
- **Top Global Matches:** file_cluster_2: 2.171, file_cluster_17: 4.961, file_cluster_13: 6.285
- **Magnitude:** 14.16 | **LOC:** 9 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.326
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyjwt-2.12.1/tests/keys/jwk_ec_key_P-384.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.171)
- **Top Global Matches:** file_cluster_2: 2.171, file_cluster_17: 4.961, file_cluster_13: 6.285
- **Magnitude:** 14.16 | **LOC:** 9 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.326
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyjwt-2.12.1/tests/keys/jwk_ec_key_P-521.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.171)
- **Top Global Matches:** file_cluster_2: 2.171, file_cluster_17: 4.961, file_cluster_13: 6.285
- **Magnitude:** 14.16 | **LOC:** 9 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.326
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyjwt-2.12.1/tests/keys/jwk_ec_key_secp256k1.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.171)
- **Top Global Matches:** file_cluster_2: 2.171, file_cluster_17: 4.961, file_cluster_13: 6.285
- **Magnitude:** 14.16 | **LOC:** 9 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 12.326
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `pyjwt-2.12.1/tests/test_exceptions.py` (PYTHON) | Magnitude: 3.28 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pyjwt-2.12.1/jwt/__init__.py` -> **Severity: 1.152** (Bridge: 0.0118 * Flux: 97.988%)
- `pyjwt-2.12.1/jwt/api_jws.py` -> **Severity: 0.496** (Bridge: 0.005 * Flux: 100.0%)
- `pyjwt-2.12.1/jwt/algorithms.py` -> **Severity: 0.427** (Bridge: 0.0043 * Flux: 99.9963%)
- `pyjwt-2.12.1/jwt/api_jwk.py` -> **Severity: 0.32** (Bridge: 0.0032 * Flux: 99.9997%)
- `pyjwt-2.12.1/jwt/api_jwt.py` -> **Severity: 0.299** (Bridge: 0.003 * Flux: 99.1623%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pyjwt-2.12.1/jwt/exceptions.py` -> **Severity: 12.61** (Embedded: 0.2596 * Error Risk: 48.5718%)
- `pyjwt-2.12.1/jwt/algorithms.py` -> **Severity: 12.335** (Embedded: 0.1969 * Error Risk: 62.6363%)
- `pyjwt-2.12.1/jwt/utils.py` -> **Severity: 12.257** (Embedded: 0.1888 * Error Risk: 64.9168%)
- `pyjwt-2.12.1/jwt/api_jwk.py` -> **Severity: 11.457** (Embedded: 0.1806 * Error Risk: 63.4559%)
- `pyjwt-2.12.1/jwt/types.py` -> **Severity: 10.757** (Embedded: 0.1793 * Error Risk: 60.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pyjwt-2.12.1/jwt/exceptions.py` -> **Severity: 8229.4** (Blast Radius: 82.294 * Doc Risk: 100.0%)
- `pyjwt-2.12.1/jwt/utils.py` -> **Severity: 5650.1** (Blast Radius: 56.501 * Doc Risk: 100.0%)
- `pyjwt-2.12.1/jwt/algorithms.py` -> **Severity: 5494.083** (Blast Radius: 68.341 * Doc Risk: 80.3922%)
- `pyjwt-2.12.1/jwt/api_jwk.py` -> **Severity: 2739.52** (Blast Radius: 48.92 * Doc Risk: 56.0%)
- `pyjwt-2.12.1/tests/utils.py` -> **Severity: 2483.6** (Blast Radius: 24.836 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1675 call pairs -- scoped 50.5%, unique 0.0%, ambiguous 2.9%, external 46.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1675 | 50.5% | 0.0% | 2.9% | 46.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 23 source files by call graph, 0 headers by include count, 30 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pyjwt-2.12.1/jwt/algorithms.py` | 7 | 108 | 74 |
| `pyjwt-2.12.1/jwt/jwk_set_cache.py` | 7 | 26 | 82 |
| `pyjwt-2.12.1/jwt/utils.py` | 7 | 34 | 113 |
| `pyjwt-2.12.1/jwt/api_jwk.py` | 5 | 31 | 26 |
| `pyjwt-2.12.1/jwt/api_jws.py` | 3 (+3 possible) | 17 | 11 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 7 | 7 | 0 |
| cryptography | 6 | 23 | 0 |
| typing_extensions | 3 | 3 | 0 |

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
