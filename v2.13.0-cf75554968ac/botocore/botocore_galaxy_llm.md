# ARCHITECTURAL_BRIEF: botocore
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
- **Scope:** 2691 analyzed artifact(s), 506306 LOC.
- **Load-bearing artifact:** `botocore-1.42.83/tests/__init__.py` -- 149 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `botocore-1.42.83/botocore/compat.py` -- pulls in 28 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `botocore-1.42.83/botocore/utils.py` at magnitude 2842.18 (structural weight, not risk).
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
| Total Artifacts | 3400 |
| Analyzed Artifacts (Scanned) | 2691 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 709 |
| Total LOC | 506306 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 79.1% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3283 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.295 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.9918 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 10 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JSON | 2172 | 426682 | 80.7% |
| PYTHON | 280 | 78503 | 10.4% |
| XML | 214 | 0 | 8.0% |
| PLAINTEXT | 11 | 0 | 0.4% |
| HTML | 8 | 506 | 0.3% |
| CSS | 2 | 144 | 0.1% |
| MAKEFILE | 1 | 126 | 0.0% |
| MARKDOWN | 1 | 0 | 0.0% |
| BATCH | 1 | 166 | 0.0% |
| JAVASCRIPT | 1 | 179 | 0.0% |

## 4.1 SOURCE ENCODINGS
All 2691 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 90%, Parameter Forwarders Files 4%, Encapsulated Accessors Files 1%, Large Core Modules (3) 1%, Large Core Modules (2) 1%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 2679 | 99.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 12 | 0.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 709*

**Composition by Extension & Reason:**
- `.json`: 3x Excluded (Massive Static Asset Blob: 3741 LOC), 2x Excluded (Static Asset Blob without Intent: 2284 LOC), 2x Excluded (Massive Static Asset Blob: 5390 LOC)
- `.feature`: 49x Excluded (Unsupported Extension: '.feature')
- `.authz`: 34x Excluded (Unsupported Extension: '.authz')
- `.creq`: 34x Excluded (Unsupported Extension: '.creq')
- `.req`: 34x Excluded (Unsupported Extension: '.req')
- `.sreq`: 34x Excluded (Unsupported Extension: '.sreq')
- `.sts`: 34x Excluded (Unsupported Extension: '.sts')
- `no_extension`: 18x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Binary Format Detected)
- `.rst`: 18x Excluded (Unsupported Extension: '.rst')
- `.xml`: 1x Excluded (Saturation: Line 6 exceeds 500 chars), 1x Excluded (Massive Static Asset Blob: 7007 LOC), 1x Excluded (Saturation: Line 5 exceeds 500 chars)
- `.txt`: 1x Excluded (Lexical Monotony: High structural repetition detected in 3412 LOC)
- `.pem`: 1x Excluded (Unsupported Extension: '.pem')
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 294 LOC)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 89.5 | 2.2 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 88.1 | 5.6 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 0.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 2.5 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 1.6 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 2.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 23.1 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 9.0 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.7 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 532 | 102 | 0 | `botocore-1.42.83/tests/functional/test_s3.py` |
| cleanup | 1143 | 158 | 0 | `botocore-1.42.83/tests/functional/test_s3.py` |
| guards | 3268 | 189 | 0 | `botocore-1.42.83/botocore/utils.py` |
| danger | 1181 | 150 | 0 | `botocore-1.42.83/botocore/utils.py` |
| concurrency | 314 | 63 | 0 | `botocore-1.42.83/tests/functional/test_s3.py` |
| connectivity | 6488 | 271 | 1 | `botocore-1.42.83/tests/unit/test_utils.py` |
| io | 519 | 76 | 0 | `botocore-1.42.83/docs/source/_templates/page.html` |
| crypto | 9 | 8 | 0 | `botocore-1.42.83/botocore/auth.py` |
| ipc | 13 | 4 | 0 | `botocore-1.42.83/tests/unit/test_credentials.py` |
| time | 333 | 36 | 0 | `botocore-1.42.83/tests/unit/test_credentials.py` |
| serialization | 116 | 38 | 0 | `botocore-1.42.83/tests/unit/test_exceptions.py` |
| regex | 75 | 23 | 0 | `botocore-1.42.83/botocore/utils.py` |
| events | 371 | 54 | 0 | `botocore-1.42.83/tests/unit/test_hooks.py` |
| tests | 9352 | 187 | 0 | `botocore-1.42.83/tests/unit/test_credentials.py` |
| docs | 888 | 121 | 0 | `botocore-1.42.83/botocore/utils.py` |
| debt | 358 | 67 | 0 | `botocore-1.42.83/docs/Makefile` |
| mutation | 34029 | 283 | 2 | `botocore-1.42.83/tests/unit/test_credentials.py` |
| dead_code | 3142 | 191 | 0 | `botocore-1.42.83/tests/unit/test_utils.py` |
| credential | 148 | 58 | 0 | `botocore-1.42.83/tests/unit/login/login-provider-test-cases.json` |
| threat | 78 | 8 | 0 | `botocore-1.42.83/tests/unit/test_eventstream.py` |
| ml_ai | 66 | 3 | 0 | `botocore-1.42.83/docs/source/_templates/partials/icons.html` |
| ui | 44 | 6 | 0 | `botocore-1.42.83/docs/source/_static/css/custom.css` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `botocore-1.42.83/docs/source/_templates/page.html` (Hits: 47)
- `botocore-1.42.83/botocore/docs/bcdoc/style.py` (Hits: 36)
- `botocore-1.42.83/tests/integration/test_s3.py` (Hits: 26)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`botocore-1.42.83/tests/__init__.py`) — 149 inbound connections
2. **exceptions.py** (`botocore-1.42.83/botocore/exceptions.py`) — 102 inbound connections
3. **session.py** (`botocore-1.42.83/botocore/session.py`) — 97 inbound connections
4. **compat.py** (`botocore-1.42.83/botocore/compat.py`) — 52 inbound connections
5. **utils.py** (`botocore-1.42.83/botocore/utils.py`) — 48 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **compat.py** (`botocore-1.42.83/botocore/compat.py`) — 28 outbound dependencies
2. **utils.py** (`botocore-1.42.83/botocore/utils.py`) — 28 outbound dependencies
3. **session.py** (`botocore-1.42.83/botocore/session.py`) — 24 outbound dependencies
4. **credentials.py** (`botocore-1.42.83/botocore/credentials.py`) — 23 outbound dependencies
5. **__init__.py** (`botocore-1.42.83/tests/__init__.py`) — 23 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `create_client` **(Many-Argument Workhorses)** (@ `botocore-1.42.83/botocore/session.py`) -> Impact: **67.7** | LOC: 201
- `_build_endpoint_resolver` **(Many-Argument Workhorses)** (@ `botocore-1.42.83/botocore/args.py`) -> Impact: **51.6** | LOC: 73
- `document_model_driven_method` **(Many-Argument Workhorses)** (@ `botocore-1.42.83/botocore/docs/method.py`) -> Impact: **49.2** | LOC: 190
- `compute_endpoint_resolver_builtin_defaults` **(Many-Argument Workhorses)** (@ `botocore-1.42.83/botocore/args.py`) -> Impact: **47.9** | LOC: 95
- `compute_client_args` **(Many-Argument Workhorses)** (@ `botocore-1.42.83/botocore/args.py`) -> Impact: **45.5** | LOC: 131
- `ruleset_error_to_botocore_exception` **(Many-Argument Workhorses)** (@ `botocore-1.42.83/botocore/regions.py`) -> Impact: **44.7** | LOC: 54
  * *Intent:* """Attempts to translate ruleset errors to pre-existing botocore exception types by string matching exception strings. """
- `resolve_request_checksum_algorithm` **(Many-Argument Workhorses)** (@ `botocore-1.42.83/botocore/httpchecksum.py`) -> Impact: **44.0** | LOC: 76
- `auth_schemes_to_signing_ctx` **(Many-Argument Workhorses)** (@ `botocore-1.42.83/botocore/regions.py`) -> Impact: **43.0** | LOC: 98
  * *Intent:* """Convert an Endpoint's authSchemes property to a signing_context dict :type auth_schemes: list :param auth_schemes: A list of dictionaries taken fro...
- `create_urllib3_context` **(Many-Argument Workhorses)** (@ `botocore-1.42.83/botocore/httpsession.py`) -> Impact: **39.7** | LOC: 78
- `sign` **(Many-Argument Workhorses)** (@ `botocore-1.42.83/botocore/signers.py`) -> Impact: **38.5** | LOC: 91

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `botocore-1.42.83/botocore` | 42 | 22800.64 | 47.29% | 12.24% |
| `botocore-1.42.83/tests/unit` | 49 | 16745.52 | 16.78% | 0.0% |
| `botocore-1.42.83/tests/functional` | 77 | 5913.9 | 9.78% | 0.0% |
| `botocore-1.42.83/tests/unit/response_parsing/xml/responses` | 412 | 5285.58 | 0.0% | 0.0% |
| `botocore-1.42.83/tests/integration` | 19 | 1743.68 | 14.64% | 0.0% |
| `botocore-1.42.83/docs/source/_templates` | 3 | 1743.54 | 7.38% | 0.0% |
| `botocore-1.42.83/botocore/docs` | 13 | 1608.76 | 43.54% | 11.08% |
| `botocore-1.42.83/botocore/docs/bcdoc` | 4 | 942.0 | 43.64% | 2.19% |
| `botocore-1.42.83/tests/unit/auth` | 4 | 885.04 | 16.95% | 0.0% |
| `botocore-1.42.83/tests/unit/docs` | 12 | 848.94 | 2.41% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `botocore-1.42.83/botocore/crt/auth.py` -> **100.0%** Exposure
- `botocore-1.42.83/botocore/httpchecksum.py` -> **99.708%** Exposure
- `botocore-1.42.83/botocore/retries/quota.py` -> **99.593%** Exposure
- `botocore-1.42.83/botocore/retries/throttling.py` -> **99.593%** Exposure
- `botocore-1.42.83/botocore/retries/bucket.py` -> **94.8113%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `botocore-1.42.83/botocore/args.py` -> **100.0%** Exposure
- `botocore-1.42.83/botocore/auth.py` -> **100.0%** Exposure
- `botocore-1.42.83/botocore/awsrequest.py` -> **100.0%** Exposure
- `botocore-1.42.83/botocore/compat.py` -> **100.0%** Exposure
- `botocore-1.42.83/botocore/compress.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `botocore-1.42.83/tests/unit/test_utils.py` -> **292** Orphaned Functions | **4** Duplicates
- `botocore-1.42.83/tests/unit/test_credentials.py` -> **168** Orphaned Functions | **12** Duplicates
- `botocore-1.42.83/tests/unit/test_client.py` -> **157** Orphaned Functions | **2** Duplicates
- `botocore-1.42.83/tests/functional/test_s3.py` -> **147** Orphaned Functions | **9** Duplicates
- `botocore-1.42.83/tests/unit/test_handlers.py` -> **144** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `botocore-1.42.83/botocore/data/sts/2011-06-15/examples-1.json` -> **100.0%** Exposure
- `botocore-1.42.83/tests/unit/login/login-provider-test-cases.json` -> **100.0%** Exposure
- `botocore-1.42.83/tests/unit/response_parsing/xml/responses/iam-list-access-keys.json` -> **100.0%** Exposure
- `botocore-1.42.83/tests/unit/response_parsing/xml/responses/sts-get-session-token.json` -> **100.0%** Exposure
- `botocore-1.42.83/tests/unit/response_parsing/xml/responses/ec2-import-instance.xml` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1550` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `botocore-1.42.83/botocore/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.351)
- **Top Global Matches:** file_cluster_12: 6.351, file_cluster_16: 6.937, file_cluster_15: 7.801
- **Magnitude:** 2842.18 | **LOC:** 3741 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **48** in-repo importer(s); it depends on **28**; blast radius 13.841; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 69.5402% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `redirect_from_error` **(Many-Argument Workhorses)** (Impact: 37.6)
    * *Intent:* """ An S3 request sent to the wrong region will return an error that contains the endpoint the reque...
  * `redirect_from_error` **(Many-Argument Workhorses)** (Impact: 31.8)
    * *Intent:* """ An S3 request sent to the wrong region will return an error that contains the endpoint the reque...
  * `switch_to_virtual_host_style` **(Many-Argument Workhorses)** (Impact: 27.7)
  * `_generate_skeleton` **(Stateful Encapsulated Methods)** (Impact: 25.8)
  * `merge_dicts` **(Defensive Guards)** (Impact: 25.4)
    * *Intent:* """Given two dict, merge the second dict into the first. The dicts can have arbitrary nesting. :para...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 356 instances
* *State Mutation (weighted view):* 1294
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 354`, Structural Keywords (return/def/void/export) `structural_boundaries: 600`, Calls & Signatures With Arguments `args: 247`, Function Declarations `func_start: 239`, Class / Struct Declarations `class_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, State Mutation `state_mutation: 582`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 14`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 131`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 86`, Documentation Blocks `doc: 69`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 13.841
  * `Betweenness (structural):` 6e-05 | `Closeness (structural):` 0.045937
  * `Imports (Out-Degree: 6):` base64, binascii, botocore, botocore.awsrequest, botocore.compat, botocore.exceptions, botocore.httpsession, botocore.plugin...
  * `Imported By (In-Degree: 48):` (Excluded from Brief to save tokens)

### `botocore-1.42.83/tests/unit/test_credentials.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 10.094)
- **Top Global Matches:** file_cluster_12: 10.094, file_cluster_15: 10.925, file_cluster_16: 11.419
- **Magnitude:** 2005.02 | **LOC:** 4564 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 0.313; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (99.2%), Guard Balance (formerly Safety Score) (54.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (28.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_login_credentials` **(Many-Argument Workhorses)** (Impact: 36.6)
  * `_validate_creds` **(Stateful Encapsulated Methods)** (Impact: 9.9)
  * `_validate_refresh_calls` **(Stateful Encapsulated Methods)** (Impact: 7.7)
  * `create_client_creator` **(Defensive Guards)** (Impact: 5.6)
    * *Intent:* # Create a mock sts client that returns a specific response # for assume_role. client = mock.Mock() ...
  * `create_client_creator` **(Defensive Guards)** (Impact: 5.6)
    * *Intent:* # Create a mock sts client that returns a specific response # for assume_role. client = mock.Mock() ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 1024
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 476`, Calls & Signatures With Arguments `args: 256`, Function Declarations `func_start: 254`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 43`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 940`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 12`, Unreferenced Definitions `unreferenced_by_name: 168`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 266`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Test Assertions `test: 708`, Resource Cleanup (close/free/dispose) `cleanup: 85`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.313
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` awscrt.crypto, base64, botocore, botocore.compat, botocore.configprovider, botocore.credentials, botocore.exceptions, botocore.session...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `botocore-1.42.83/botocore/credentials.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.685)
- **Top Global Matches:** file_cluster_16: 5.685, file_cluster_12: 6.611, file_cluster_15: 7.184
- **Magnitude:** 1936.56 | **LOC:** 2782 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **23**; blast radius 2.572; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 71.2919% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `refresh_credentials` **(Compute Cores)** (Impact: 18.3)
    * *Intent:* """Refreshes login credentials, including saving them to the cache."""
  * `_get_role_config` **(Stateful Encapsulated Methods)** (Impact: 16.3)
    * *Intent:* """Retrieves and validates the role configuration for the profile."""
  * `_create_credentials_fetcher` **(Stateful Encapsulated Methods)** (Impact: 15.0)
  * `fetch_credentials` **(Compute Cores)** (Impact: 14.7)
  * `_load_creds_via_assume_role` **(Stateful Encapsulated Methods)** (Impact: 12.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 273 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 1061
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 188`, Structural Keywords (return/def/void/export) `structural_boundaries: 378`, Calls & Signatures With Arguments `args: 159`, Function Declarations `func_start: 153`, Class / Struct Declarations `class_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 515`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 75`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 48`, Locks & Synchronization `sync_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.572
  * `Betweenness (structural):` 4.2e-05 | `Closeness (structural):` 0.034202
  * `Imports (Out-Degree: 8):` base64, botocore, botocore.compat, botocore.config, botocore.configloader, botocore.exceptions, botocore.tokens, botocore.useragent...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `botocore-1.42.83/tests/unit/test_utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.226)
- **Top Global Matches:** file_cluster_12: 8.226, file_cluster_15: 9.185, file_cluster_13: 10.134
- **Magnitude:** 1857.36 | **LOC:** 3760 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **22**; blast radius 0.313; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.7%), Complexity Load (formerly Cognitive Load) (19.3%), Connectivity (formerly Api Exposure) (14.1%)
- **Documentation Coverage:** 99.7147% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_s3_request` **(Many-Argument Workhorses)** (Impact: 10.3)
  * `set_http_responses_to` **(Defensive Guards)** (Impact: 9.4)
  * `get_s3_accesspoint_request` **(Many-Argument Workhorses)** (Impact: 7.5)
  * `_get_datetime` **(Stateful Encapsulated Methods)** (Impact: 7.2)
  * `test_no_temp_files_after_write` **(Compute Cores)** (Impact: 4.7)
    * *Intent:* """Test temporary files cleaned up after writes."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 663
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 526`, Calls & Signatures With Arguments `args: 355`, Function Declarations `func_start: 355`, Class / Struct Declarations `class_start: 46`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 42`, State Mutation `state_mutation: 609`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 292`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 401`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 3`, Test Assertions `test: 745`, Resource Cleanup (close/free/dispose) `cleanup: 37`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.313
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` botocore, botocore.awsrequest, botocore.compat, botocore.config, botocore.endpoint_provider, botocore.exceptions, botocore.model, botocore.regions...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `botocore-1.42.83/botocore/parsers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.106)
- **Top Global Matches:** file_cluster_12: 6.106, file_cluster_16: 7.393, file_cluster_7: 8.738
- **Magnitude:** 1471.0 | **LOC:** 1490 | **CtrlFlow:** 19.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **11**; blast radius 1.62; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.7%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (72.8%)
- **Documentation Coverage:** 95.935% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_handle_structure` **(Stateful Encapsulated Methods)** (Impact: 21.8)
  * `_handle_map` **(Stateful Encapsulated Methods)** (Impact: 21.0)
  * `parse` **(Many-Argument Workhorses)** (Impact: 20.4)
    * *Intent:* """Parse the HTTP response given a shape. :param response: The HTTP response dictionary. This is a d...
  * `_parse_payload` **(Stateful Encapsulated Methods)** (Impact: 18.3)
  * `_parse_non_payload_attrs` **(Stateful Encapsulated Methods)** (Impact: 18.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 227 instances
* *State Mutation (weighted view):* 759
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 177`, Structural Keywords (return/def/void/export) `structural_boundaries: 275`, Calls & Signatures With Arguments `args: 115`, Function Declarations `func_start: 115`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 305`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 9`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 25`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.62
  * `Betweenness (structural):` 2.9e-05 | `Closeness (structural):` 0.030334
  * `Imports (Out-Degree: 3):` base64, botocore.compat, botocore.eventstream, botocore.utils, http.client, io, json, logging...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `botocore-1.42.83/botocore/serialize.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 4.945)
- **Top Global Matches:** file_cluster_16: 4.945, file_cluster_12: 7.565, file_cluster_15: 7.704
- **Magnitude:** 1340.02 | **LOC:** 1278 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **14**; blast radius 0.587; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (59.1%)
- **Documentation Coverage:** 87.8505% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_partition_parameters` **(Many-Argument Workhorses)** (Impact: 31.9)
  * `_convert_header_value` **(Stateful Encapsulated Methods)** (Impact: 27.7)
  * `_serialize_type_structure` **(Many-Argument Workhorses)** (Impact: 23.6)
  * `_serialize_payload` **(Many-Argument Workhorses)** (Impact: 20.1)
  * `_expand_host_prefix` **(Stateful Encapsulated Methods)** (Impact: 19.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 203 instances
* *State Mutation (weighted view):* 696
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 158`, Structural Keywords (return/def/void/export) `structural_boundaries: 185`, Calls & Signatures With Arguments `args: 90`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 290`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 22`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.587
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.020811
  * `Imports (Out-Degree: 5):` base64, botocore, botocore.compat, botocore.exceptions, botocore.useragent, botocore.utils, calendar, datetime...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `botocore-1.42.83/docs/source/_templates/page.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.636)
- **Top Global Matches:** file_cluster_13: 6.636, file_cluster_2: 7.715, file_cluster_17: 8.522
- **Magnitude:** 1328.26 | **LOC:** 278 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.313; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (9.1%), Complexity Load (formerly Cognitive Load) (5.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 47`, Public / Exported Surface `api: 12`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.313
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` awshome_s_code.js, shortbread.css, shortbread.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `botocore-1.42.83/botocore/handlers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.061)
- **Top Global Matches:** file_cluster_12: 6.061, file_cluster_16: 6.969, file_cluster_15: 7.018
- **Magnitude:** 1207.46 | **LOC:** 1766 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **21**; blast radius 1.167; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.7%), Complexity Load (formerly Cognitive Load) (51.2%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_operation_specific_signer` **(Many-Argument Workhorses)** (Impact: 28.6)
    * *Intent:* """Choose the operation-specific signer. Individual operations may have a different auth type than t...
  * `customize_endpoint_resolver_builtins` **(Many-Argument Workhorses)** (Impact: 26.7)
  * `_set_auth_scheme_preference_signer` **(Many-Argument Workhorses)** (Impact: 22.9)
    * *Intent:* """ Determines the appropriate signer to use based on the client configuration, authentication schem...
  * `_decode_list_object` **(Stateful Encapsulated Methods)** (Impact: 18.5)
  * `_decode_policy_types` **(Stateful Encapsulated Methods)** (Impact: 16.6)
    * *Intent:* # IAM consistently uses the policyDocumentType shape to indicate # strings that have policy document...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 159 instances
* *State Mutation (weighted view):* 554
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 143`, Structural Keywords (return/def/void/export) `structural_boundaries: 196`, Calls & Signatures With Arguments `args: 88`, Function Declarations `func_start: 87`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 236`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 63`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 26`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.167
  * `Betweenness (structural):` 0.000112 | `Closeness (structural):` 0.027796
  * `Imports (Out-Degree: 14):` base64, botocore, botocore.args, botocore.auth, botocore.compat, botocore.docs.utils, botocore.endpoint_provider, botocore.exceptions...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `botocore-1.42.83/tests/functional/test_s3.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.301)
- **Top Global Matches:** file_cluster_15: 7.301, file_cluster_16: 8.419, file_cluster_13: 8.716
- **Magnitude:** 1200.2 | **LOC:** 3966 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.313; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (11.7%), Complexity Load (formerly Cognitive Load) (10.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assert_signing_region` **(Compute Cores)** (Impact: 8.6)
  * `_assert_presigned_url` **(Stateful Encapsulated Methods)** (Impact: 5.5)
  * `_verify_expected_exception` **(Many-Argument Workhorses)** (Impact: 4.6)
  * `assert_signing_name` **(Parameter Forwarders)** (Impact: 4.4)
  * `_create_s3_client` **(Many-Argument Workhorses)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 500
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 386`, Calls & Signatures With Arguments `args: 201`, Function Declarations `func_start: 189`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 456`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 9`, Unreferenced Definitions `unreferenced_by_name: 147`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 195`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 1`, Test Assertions `test: 364`, Resource Cleanup (close/free/dispose) `cleanup: 94`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.313
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` botocore, botocore.compat, botocore.config, botocore.exceptions, botocore.session, datetime, dateutil.tz, io...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `botocore-1.42.83/tests/unit/test_client.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.898)
- **Top Global Matches:** file_cluster_15: 8.898, file_cluster_12: 9.518, file_cluster_13: 10.425
- **Magnitude:** 1185.86 | **LOC:** 2391 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 0.313; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (27.4%), Connectivity (formerly Api Exposure) (13.3%)
- **Documentation Coverage:** 97.7337% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_client_creator` **(Many-Argument Workhorses)** (Impact: 32.3)
  * `setUp` **(I/O & Config Routines)** (Impact: 5.8)
  * `test_paginator_help_from_client` **(I/O & Config Routines)** (Impact: 5.8)
  * `test_client_method_help` **(Compute Cores)** (Impact: 3.9)
  * `test_anonymous_client_request` **(I/O & Config Routines)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 557
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 282`, Calls & Signatures With Arguments `args: 175`, Function Declarations `func_start: 175`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 519`, TODO / Stub Markers `planned_debt: 13`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 157`
* *Architecture:* Public / Exported Surface `api: 182`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 16`, Test Assertions `test: 417`, Resource Cleanup (close/free/dispose) `cleanup: 40`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.313
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` botocore, botocore.auth, botocore.client, botocore.config, botocore.configprovider, botocore.credentials, botocore.endpoint, botocore.errorfactory...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `botocore-1.42.83/botocore/auth.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.305)
- **Top Global Matches:** file_cluster_12: 6.305, file_cluster_16: 8.755, file_cluster_7: 8.966
- **Magnitude:** 1168.88 | **LOC:** 1235 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **16**; blast radius 1.827; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.8%), Debt Markers (formerly Tech Debt) (85.5%), Complexity Load (formerly Cognitive Load) (56.9%)
- **Documentation Coverage:** 92.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `canonical_resource` **(Compute Cores)** (Impact: 19.2)
    * *Intent:* # don't include anything after the first ? in the resource... # unless it is one of the QSA of inter...
  * `resolve_auth_scheme_preference` **(Compute Cores)** (Impact: 18.8)
  * `_should_sha256_sign_payload` **(Stateful Encapsulated Methods)** (Impact: 15.9)
    * *Intent:* # S3 allows optional body signing, so to minimize the performance # impact, we opt to not SHA256 sig...
  * `_modify_request_before_signing` **(Many-Argument Workhorses)** (Impact: 15.3)
    * *Intent:* # We automatically set this header, so if it's the auto-set value we # want to get rid of it since i...
  * `_modify_request_before_signing` **(Many-Argument Workhorses)** (Impact: 15.3)
    * *Intent:* # We automatically set this header, so if it's the auto-set value we # want to get rid of it since i...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 196 instances
* *State Mutation (weighted view):* 701
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 131`, Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 309`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 9`
* *Architecture:* Public / Exported Surface `api: 48`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 12`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.827
  * `Betweenness (structural):` 3e-05 | `Closeness (structural):` 0.025047
  * `Imports (Out-Degree: 4):` base64, botocore.compat, botocore.crt.auth, botocore.exceptions, botocore.utils, calendar, collections.abc, datetime...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `botocore-1.42.83/tests/unit/test_handlers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.629)
- **Top Global Matches:** file_cluster_12: 7.629, file_cluster_15: 9.624, file_cluster_7: 10.443
- **Magnitude:** 974.04 | **LOC:** 2227 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 0.313; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (21.4%), Connectivity (formerly Api Exposure) (13.0%)
- **Documentation Coverage:** 99.3569% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_handler_names` **(Defensive Guards)** (Impact: 9.2)
  * `test_set_auth_scheme_preference_signer_with_bearer_token` **(Many-Argument Workhorses)** (Impact: 9.1)
  * `set_md5_available` **(Stateful Encapsulated Methods)** (Impact: 3.9)
  * `test_sse_params` **(I/O & Config Routines)** (Impact: 3.9)
  * `test_remove_bucket_from_url_paths_from_model` **(Many-Argument Workhorses)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 439
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 247`, Calls & Signatures With Arguments `args: 156`, Function Declarations `func_start: 156`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 413`, Unreferenced Definitions `unreferenced_by_name: 144`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 164`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 4`, Test Assertions `test: 368`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.313
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 18):` base64, botocore, botocore.args, botocore.awsrequest, botocore.compat, botocore.config, botocore.credentials, botocore.docs.bcdoc.restdoc...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `botocore-1.42.83/botocore/client.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.932)
- **Top Global Matches:** file_cluster_12: 5.932, file_cluster_16: 7.054, file_cluster_15: 8.45
- **Magnitude:** 946.24 | **LOC:** 1441 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **20**; blast radius 1.216; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.6%), Complexity Load (formerly Cognitive Load) (55.7%)
- **Documentation Coverage:** 84.8485% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_resolve_endpoint_ruleset` **(Many-Argument Workhorses)** (Impact: 22.1)
  * `_register_endpoint_discovery` **(Stateful Encapsulated Methods)** (Impact: 21.6)
  * `_make_api_call` **(Many-Argument Workhorses)** (Impact: 20.3)
  * `create_client` **(Many-Argument Workhorses)** (Impact: 18.1)
  * `_resolve_signature_version` **(Stateful Encapsulated Methods)** (Impact: 17.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 107 instances
* *State Mutation (weighted view):* 426
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 105`, Structural Keywords (return/def/void/export) `structural_boundaries: 209`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 212`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 13`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.216
  * `Betweenness (structural):` 0.000421 | `Closeness (structural):` 0.028974
  * `Imports (Out-Degree: 21):` botocore, botocore.args, botocore.auth, botocore.awsrequest, botocore.compress, botocore.config, botocore.context, botocore.credentials...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `botocore-1.42.83/botocore/args.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.141)
- **Top Global Matches:** file_cluster_16: 5.141, file_cluster_12: 6.599, file_cluster_15: 7.085
- **Magnitude:** 841.4 | **LOC:** 1048 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **12**; blast radius 0.479; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.1%), Complexity Load (formerly Cognitive Load) (62.5%)
- **Documentation Coverage:** 97.9167% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_build_endpoint_resolver` **(Many-Argument Workhorses)** (Impact: 51.6)
  * `compute_endpoint_resolver_builtin_defaults` **(Many-Argument Workhorses)** (Impact: 47.9)
  * `compute_client_args` **(Many-Argument Workhorses)** (Impact: 45.5)
  * `_compute_auth_scheme_preference_config` **(Stateful Encapsulated Methods)** (Impact: 19.7)
  * `get_client_args` **(Many-Argument Workhorses)** (Impact: 13.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 117 instances
* *State Mutation (weighted view):* 406
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 93`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 172`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.479
  * `Betweenness (structural):` 1.4e-05 | `Closeness (structural):` 0.020942
  * `Imports (Out-Degree: 9):` botocore.config, botocore.endpoint, botocore.exceptions, botocore.parsers, botocore.regions, botocore.serialize, botocore.signers, botocore.useragent...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `botocore-1.42.83/tests/integration/test_s3.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.606)
- **Top Global Matches:** file_cluster_15: 6.606, file_cluster_12: 6.641, file_cluster_11: 7.867
- **Magnitude:** 800.42 | **LOC:** 1474 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **19**; blast radius 0.346; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (59.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (37.1%), Concurrency Surface (formerly Concurrency) (17.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_wait_for_key` **(Stateful Encapsulated Methods)** (Impact: 14.1)
  * `clear_out_bucket` **(Defensive Guards)** (Impact: 13.8)
  * `assert_num_uploads_found` **(Many-Argument Workhorses)** (Impact: 11.1)
  * `create_bucket` **(Many-Argument Workhorses)** (Impact: 10.1)
  * `test_result_key_iters` **(Annotated & Test Methods)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 49 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 375
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 190`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 97`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 277`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 51`
* *Architecture:* File & Network I/O `io: 26`, Public / Exported Surface `api: 115`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Test Assertions `test: 154`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.346
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000372
  * `Imports (Out-Degree: 8):` botocore.auth, botocore.compat, botocore.config, botocore.credentials, botocore.exceptions, botocore.session, collections, contextlib...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `botocore-1.42.83/tests/functional/test_credentials.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.387)
- **Top Global Matches:** file_cluster_15: 6.387, file_cluster_16: 7.1, file_cluster_12: 7.73
- **Magnitude:** 784.78 | **LOC:** 1674 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 0.313; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (59.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (30.0%), Concurrency Surface (formerly Concurrency) (16.8%)
- **Documentation Coverage:** 98.7342% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_user_agent_has_assume_role_with_web_identity_feature_ids` **(Many-Argument Workhorses)** (Impact: 11.4)
  * `create_session` **(Many-Argument Workhorses)** (Impact: 10.6)
  * `_run_threads` **(Stateful Encapsulated Methods)** (Impact: 9.3)
  * `_assert_deferred_credential_feature_ids` **(Stateful Encapsulated Methods)** (Impact: 9.1)
  * `test_user_agent_has_file_based_feature_ids` **(Many-Argument Workhorses)** (Impact: 9.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 40 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 395
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 201`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 86`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 315`, TODO / Stub Markers `planned_debt: 8`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 45`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 82`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 4`, Test Assertions `test: 107`, Resource Cleanup (close/free/dispose) `cleanup: 30`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.313
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` botocore, botocore.config, botocore.credentials, botocore.exceptions, botocore.session, botocore.stub, botocore.tokens, botocore.utils...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `botocore-1.42.83/botocore/session.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.224)
- **Top Global Matches:** file_cluster_12: 6.224, file_cluster_16: 7.362, file_cluster_15: 8.105
- **Magnitude:** 740.92 | **LOC:** 1331 | **CtrlFlow:** 10.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **97** in-repo importer(s); it depends on **24**; blast radius 11.851; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.7%), Complexity Load (formerly Cognitive Load) (51.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 73.8462% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_client` **(Many-Argument Workhorses)** (Impact: 67.7)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 17.8)
  * `create_config_chain` **(Many-Argument Workhorses)** (Impact: 12.1)
  * `_get_config_variable_with_custom_methods` **(Stateful Encapsulated Methods)** (Impact: 11.3)
    * *Intent:* # If a custom list of methods was supplied we need to perserve the # behavior with the new system. T...
  * `_register_client_plugins` **(Stateful Encapsulated Methods)** (Impact: 11.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 83 instances
* *State Mutation (weighted view):* 318
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 182`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 152`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 51`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 29`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.851
  * `Betweenness (structural):` 0.001055 | `Closeness (structural):` 0.045274
  * `Imports (Out-Degree: 24):` botocore, botocore.client, botocore.compat, botocore.configloader, botocore.configprovider, botocore.context, botocore.credentials, botocore.errorfactory...
  * `Imported By (In-Degree: 97):` (Excluded from Brief to save tokens)

### `botocore-1.42.83/tests/unit/test_paginate.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.874)
- **Top Global Matches:** file_cluster_15: 6.874, file_cluster_2: 8.339, file_cluster_11: 8.474
- **Magnitude:** 717.28 | **LOC:** 1625 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.313; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (25.0%), Connectivity (formerly Api Exposure) (12.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_paginator` **(Compute Cores)** (Impact: 5.9)
  * `test_page_size` **(I/O & Config Routines)** (Impact: 4.2)
  * `test_with_empty_markers` **(Compute Cores)** (Impact: 3.5)
  * `test_result_key_exposed_on_paginator` **(Parameter Forwarders)** (Impact: 3.1)
  * `test_result_key_exposed_on_page_iterator` **(Parameter Forwarders)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 362
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 127`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 94`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 344`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 67`
* *Architecture:* Public / Exported Surface `api: 111`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Test Assertions `test: 202`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.313
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` botocore, botocore.exceptions, botocore.paginate, tests
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `botocore-1.42.83/tests/unit/auth/test_signers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.437)
- **Top Global Matches:** file_cluster_15: 6.437, file_cluster_2: 7.796, file_cluster_11: 7.887
- **Magnitude:** 704.02 | **LOC:** 1216 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 0.38; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (74.7%), Guard Balance (formerly Safety Score) (54.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (40.2%)
- **Documentation Coverage:** 98.9637% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_bucket_operations` **(I/O & Config Routines)** (Impact: 3.9)
    * *Intent:* # Check that the standard operations on buckets that are # specified as query strings end up in the ...
  * `get_parsed_query_string` **(Parameter Forwarders)** (Impact: 3.9)
  * `test_query_string_params_in_urls` **(Defensive Guards)** (Impact: 3.8)
  * `test_thread_safe_timestamp` **(I/O & Config Routines)** (Impact: 3.5)
  * `test_s3_sigv4_presign` **(I/O & Config Routines)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 379
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 97`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 369`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 109`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Test Assertions `test: 205`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.38
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000372
  * `Imports (Out-Degree: 5):` base64, botocore.auth, botocore.awsrequest, botocore.compat, botocore.credentials, datetime, io, json...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `botocore-1.42.83/botocore/regions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.45)
- **Top Global Matches:** file_cluster_4: 6.45, file_cluster_12: 8.358, file_cluster_16: 8.91
- **Magnitude:** 691.6 | **LOC:** 875 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **12**; blast radius 1.012; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.0%), Complexity Load (formerly Cognitive Load) (50.5%)
- **Documentation Coverage:** 70.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ruleset_error_to_botocore_exception` **(Many-Argument Workhorses)** (Impact: 44.7)
    * *Intent:* """Attempts to translate ruleset errors to pre-existing botocore exception types by string matching ...
  * `auth_schemes_to_signing_ctx` **(Many-Argument Workhorses)** (Impact: 43.0)
    * *Intent:* """Convert an Endpoint's authSchemes property to a signing_context dict :type auth_schemes: list :pa...
  * `_endpoint_for_partition` **(Many-Argument Workhorses)** (Impact: 34.3)
  * `construct_endpoint` **(Many-Argument Workhorses)** (Impact: 34.2)
  * `get_available_endpoints` **(Many-Argument Workhorses)** (Impact: 25.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 79 instances
* *State Mutation (weighted view):* 275
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 120`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 117`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.012
  * `Betweenness (structural):` 4.8e-05 | `Closeness (structural):` 0.028463
  * `Imports (Out-Degree: 7):` botocore, botocore.auth, botocore.crt, botocore.endpoint_provider, botocore.exceptions, botocore.useragent, botocore.utils, copy...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `botocore-1.42.83/botocore/httpchecksum.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.643)
- **Top Global Matches:** file_cluster_16: 5.643, file_cluster_15: 6.473, file_cluster_12: 8.193
- **Magnitude:** 669.9 | **LOC:** 672 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **12**; blast radius 1.899; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.7%), Complexity Load (formerly Cognitive Load) (84.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 98.9011% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolve_request_checksum_algorithm` **(Many-Argument Workhorses)** (Impact: 44.0)
  * `resolve_response_checksum_algorithms` **(Many-Argument Workhorses)** (Impact: 19.0)
  * `read` **(Stateful Encapsulated Methods)** (Impact: 18.5)
    * *Intent:* # Normalize "read all" size values to None if size is not None and size <= 0: size = None # If the u...
  * `handle_checksum_body` **(Many-Argument Workhorses)** (Impact: 17.6)
  * `_apply_request_trailer_checksum` **(Stateful Encapsulated Methods)** (Impact: 15.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 99 instances
* *State Mutation (weighted view):* 347
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 149`, Duplicated Logic `duplicate_logic: 16`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 47`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.899
  * `Betweenness (structural):` 3.5e-05 | `Closeness (structural):` 0.032679
  * `Imports (Out-Degree: 6):` awscrt, base64, binascii, botocore.compat, botocore.exceptions, botocore.model, botocore.response, botocore.useragent...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `botocore-1.42.83/botocore/paginate.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.806)
- **Top Global Matches:** file_cluster_12: 6.806, file_cluster_7: 9.008, file_cluster_5: 9.111
- **Magnitude:** 666.5 | **LOC:** 729 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **10**; blast radius 1.141; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.3%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 65.4545% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__iter__` **(Compute Cores)** (Impact: 27.9)
  * `_handle_first_request` **(Stateful Encapsulated Methods)** (Impact: 21.8)
  * `build_full_result` **(Defensive Guards)** (Impact: 16.5)
  * `_extract_paging_params` **(Stateful Encapsulated Methods)** (Impact: 13.3)
  * `_get_next_token` **(Stateful Encapsulated Methods)** (Impact: 11.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 110 instances
* *State Mutation (weighted view):* 377
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 87`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 157`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 18`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.141
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.028554
  * `Imports (Out-Degree: 4):` base64, botocore.context, botocore.exceptions, botocore.useragent, botocore.utils, functools, itertools, jmespath...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `botocore-1.42.83/tests/unit/test_parsers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.45)
- **Top Global Matches:** file_cluster_15: 7.45, file_cluster_12: 8.631, file_cluster_2: 8.673
- **Magnitude:** 609.46 | **LOC:** 1702 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.313; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (17.7%), Connectivity (formerly Api Exposure) (11.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assert_tagged_union_response_with_unknown_member` **(Many-Argument Workhorses)** (Impact: 8.9)
  * `test_response_metadata_parsed_for_query_service` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_metadata_always_exists_for_query` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* # ResponseMetadata is used for more than just the request id. It # should always get populated, even...
  * `test_response_metadata_parsed_for_ec2` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_metadata_always_exists_for_ec2` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* # ResponseMetadata is used for more than just the request id. It # should always get populated, even...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 296
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 122`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 82`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 294`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 72`
* *Architecture:* Public / Exported Surface `api: 88`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Test Assertions `test: 195`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.313
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` botocore, botocore.compat, datetime, dateutil.tz, itertools, pytest, tests
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `botocore-1.42.83/botocore/model.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.808)
- **Top Global Matches:** file_cluster_12: 6.808, file_cluster_13: 7.849, file_cluster_16: 7.894
- **Magnitude:** 586.58 | **LOC:** 1007 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **26** in-repo importer(s); it depends on **6**; blast radius 2.244; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (79.8%), Guard Balance (formerly Safety Score) (66.0%)
- **Documentation Coverage:** 86.2275% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_build_model` **(Stateful Encapsulated Methods)** (Impact: 14.0)
  * `resolve_shape_ref` **(Defensive Guards)** (Impact: 7.9)
    * *Intent:* # A shape_ref is a dict that has a 'shape' key that # refers to a shape name as well as any addition...
  * `context_parameters` **(Compute Cores)** (Impact: 7.7)
  * `idempotent_members` **(Compute Cores)** (Impact: 7.6)
  * `_get_streaming_body` **(Stateful Encapsulated Methods)** (Impact: 7.4)
    * *Intent:* """Returns the streaming member's shape if any; or None otherwise."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 54 instances
* *State Mutation (weighted view):* 207
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 234`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 94`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 99`
* *Architecture:* Public / Exported Surface `api: 92`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.244
  * `Betweenness (structural):` 2.2e-05 | `Closeness (structural):` 0.03209
  * `Imports (Out-Degree: 4):` botocore.auth, botocore.compat, botocore.exceptions, botocore.utils, collections, typing
  * `Imported By (In-Degree: 26):` (Excluded from Brief to save tokens)

### `botocore-1.42.83/botocore/signers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.144)
- **Top Global Matches:** file_cluster_12: 6.144, file_cluster_16: 7.607, file_cluster_15: 8.032
- **Magnitude:** 571.78 | **LOC:** 997 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 0.464; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.0%), Complexity Load (formerly Cognitive Load) (57.7%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sign` **(Many-Argument Workhorses)** (Impact: 38.5)
  * `get_auth_instance` **(Many-Argument Workhorses)** (Impact: 35.1)
  * `generate_presigned_post` **(Many-Argument Workhorses)** (Impact: 22.9)
  * `generate_presigned_url` **(Many-Argument Workhorses)** (Impact: 22.0)
    * *Intent:* """Creates a signed CloudFront URL based on given parameters. :type url: str :param url: The URL of ...
  * `_choose_signer` **(Many-Argument Workhorses)** (Impact: 18.0)
    * *Intent:* """ Allow setting the signature version via the choose-signer event. A value of `botocore.UNSIGNED` ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 83 instances
* *State Mutation (weighted view):* 295
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 129`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 16`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.464
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.020587
  * `Imports (Out-Degree: 7):` base64, botocore, botocore.auth, botocore.awsrequest, botocore.compat, botocore.exceptions, botocore.tokens, botocore.utils...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `botocore-1.42.83/tests/unit/retries/test_bucket.py` (PYTHON) | Magnitude: 86.08 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), State Mutation (state_mutation: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Test Assertions (test: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `botocore-1.42.83/tests/functional/test_event_alias.py` (PYTHON) | Magnitude: 37.8 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 335), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Calls & Signatures With Arguments (args: 11), Function Declarations (func_start: 8)
- `botocore-1.42.83/tests/unit/test_compat.py` (PYTHON) | Magnitude: 100.98 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 127), Test Assertions (test: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Public / Exported Surface (api: 31)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `botocore-1.42.83/tests/unit/test_errorfactory.py` (PYTHON) | Magnitude: 53.6 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 104), Test Assertions (test: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 24), State Mutation (state_mutation: 18)
- `botocore-1.42.83/tests/unit/test_session_legacy.py` (PYTHON) | Magnitude: 435.66 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 683), Test Assertions (test: 190), Structural Keywords (return/def/void/export) (structural_boundaries: 160), State Mutation (state_mutation: 143)
- `botocore-1.42.83/tests/unit/docs/test_utils.py` (PYTHON) | Magnitude: 141.48 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 173), Test Assertions (test: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 51), Public / Exported Surface (api: 45)
- `botocore-1.42.83/tests/integration/test_s3.py` (PYTHON) | Magnitude: 800.42 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1102), Variable Declarations (core_var_decl: 391), State Mutation (state_mutation: 277), snake_case Names (design_snake_case: 264)
- `botocore-1.42.83/tests/functional/test_six_imports.py` (PYTHON) | Magnitude: 41.56 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 17), State Mutation (state_mutation: 8), Branches & Conditionals (branch: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `botocore-1.42.83/docs/Makefile` (MAKEFILE) | Magnitude: 30.52 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 89), Print / Console Output (debug_prints: 50), Function Declarations (func_start: 21), Variable Declarations (core_var_decl: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `botocore-1.42.83/botocore/docs/method.py` (PYTHON) | Magnitude: 173.42 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 181), Variable Declarations (core_var_decl: 67), snake_case Names (design_snake_case: 66), State Mutation (state_mutation: 32)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `botocore-1.42.83/botocore/session.py` -> **Severity: 0.105** (Bridge: 0.0011 * Flux: 100.0%)
- `botocore-1.42.83/botocore/client.py` -> **Severity: 0.042** (Bridge: 0.0004 * Flux: 99.9998%)
- `botocore-1.42.83/botocore/docs/docstring.py` -> **Severity: 0.021** (Bridge: 0.0002 * Flux: 99.6316%)
- `botocore-1.42.83/botocore/handlers.py` -> **Severity: 0.011** (Bridge: 0.0001 * Flux: 100.0%)
- `botocore-1.42.83/botocore/waiter.py` -> **Severity: 0.011** (Bridge: 0.0001 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `botocore-1.42.83/tests/__init__.py` -> **Severity: 3.782** (Embedded: 0.0557 * Error Risk: 67.8422%)
- `botocore-1.42.83/botocore/compat.py` -> **Severity: 3.708** (Embedded: 0.047 * Error Risk: 78.8754%)
- `botocore-1.42.83/botocore/awsrequest.py` -> **Severity: 3.35** (Embedded: 0.0413 * Error Risk: 81.1541%)
- `botocore-1.42.83/botocore/exceptions.py` -> **Severity: 3.327** (Embedded: 0.0518 * Error Risk: 64.1657%)
- `botocore-1.42.83/botocore/utils.py` -> **Severity: 3.295** (Embedded: 0.0459 * Error Risk: 71.7335%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `botocore-1.42.83/botocore/exceptions.py` -> **Severity: 3325.7** (Blast Radius: 33.257 * Doc Risk: 100.0%)
- `botocore-1.42.83/tests/__init__.py` -> **Severity: 1169.26** (Blast Radius: 14.35 * Doc Risk: 81.4815%)
- `botocore-1.42.83/botocore/utils.py` -> **Severity: 962.506** (Blast Radius: 13.841 * Doc Risk: 69.5402%)
- `botocore-1.42.83/botocore/session.py` -> **Severity: 875.151** (Blast Radius: 11.851 * Doc Risk: 73.8462%)
- `botocore-1.42.83/botocore/compat.py` -> **Severity: 838.554** (Blast Radius: 14.798 * Doc Risk: 56.6667%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 396 literal sites + 4 sites through wrappers = 400

- `_assert_valid_timestamp` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `botocore-1.42.83/tests/functional/docs/test_shared_example_config.py`
- `_validate_jmespath_compiles` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `botocore-1.42.83/tests/functional/test_paginator_config.py`
- `assert_operation_exists` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `botocore-1.42.83/tests/functional/docs/test_shared_example_config.py`
- `parse_key_val_file` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `botocore-1.42.83/botocore/utils.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 21191 call pairs -- scoped 47.1%, unique 0.0%, ambiguous 9.9%, external 43.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 21131 | 47.1% | 0.0% | 10.0% | 42.9% |
| javascript | 60 | 21.7% | 0.0% | 0.0% | 78.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 268 source files by call graph, 0 headers by include count, 2423 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `botocore-1.42.83/botocore/session.py` | 73 (+27 possible) | 219 | 217 |
| `botocore-1.42.83/botocore/paginate.py` | 67 (+2 possible) | 272 | 669 |
| `botocore-1.42.83/botocore/awsrequest.py` | 51 (+4 possible) | 230 | 578 |
| `botocore-1.42.83/botocore/config.py` | 40 | 244 | 297 |
| `botocore-1.42.83/botocore/httpchecksum.py` | 39 (+10 possible) | 124 | 575 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 81 | 81 | 0 |
| dateutil | 18 | 21 | 0 |
| urllib3 | 10 | 18 | 0 |
| awscrt | 6 | 7 | 0 |
| jmespath | 5 | 6 | 0 |
| behave | 1 | 1 | 0 |
| certifi | 1 | 1 | 0 |
| docutils | 1 | 1 | 0 |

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
