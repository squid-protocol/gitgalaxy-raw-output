# ARCHITECTURAL_BRIEF: requests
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
- **Scope:** 54 analyzed artifact(s), 6981 LOC.
- **Load-bearing artifact:** `requests-2.33.1/src/requests/compat.py` -- 14 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `requests-2.33.1/tests/test_requests.py` -- pulls in 30 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `requests-2.33.1/tests/test_requests.py` at magnitude 1893.96 (structural weight, not risk).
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
| Total Artifacts | 77 |
| Analyzed Artifacts (Scanned) | 54 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 23 |
| Total LOC | 6981 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 70.1% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2383 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2349 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.6392 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 10 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 34 | 6907 | 63.0% |
| MAKEFILE | 8 | 74 | 14.8% |
| PLAINTEXT | 7 | 0 | 13.0% |
| MARKDOWN | 5 | 0 | 9.3% |

## 4.1 SOURCE ENCODINGS
All 54 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 35%, Large Core Modules (2) 19%, Parameter Forwarders Files 15%, Declarative / Non-Code 11%, Large Core Modules (3) 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 42 | 77.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 12 | 22.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 23*

**Composition by Extension & Reason:**
- `.cnf`: 6x Excluded (Unsupported Extension: '.cnf')
- `no_extension`: 2x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.crt`: 3x Excluded (Unsupported Extension: '.crt')
- `.srl`: 3x Excluded (Unsupported Extension: '.srl')
- `.csr`: 3x Excluded (Unsupported Extension: '.csr')
- `.pem`: 3x Excluded (Unsupported Extension: '.pem')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 57.0 | 17.7 | 5.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 82.1 | 39.4 | 49.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 5.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 8.5 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 90.9 | 20.9 | 9.0 | 7.1 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 13.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 38.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 57.0 | 77.6 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 143 | 16 | 7 | `requests-2.33.1/tests/test_requests.py` |
| cleanup | 171 | 21 | 6 | `requests-2.33.1/tests/test_requests.py` |
| guards | 906 | 27 | 35 | `requests-2.33.1/tests/test_requests.py` |
| danger | 159 | 15 | 13 | `requests-2.33.1/src/requests/models.py` |
| concurrency | 53 | 12 | 4 | `requests-2.33.1/tests/test_lowlevel.py` |
| connectivity | 710 | 35 | 30 | `requests-2.33.1/tests/test_requests.py` |
| io | 350 | 14 | 2 | `requests-2.33.1/tests/test_requests.py` |
| crypto | 9 | 6 | 1 | `requests-2.33.1/src/requests/help.py` |
| ipc | 0 | 0 | 0 | - |
| time | 8 | 4 | 0 | `requests-2.33.1/src/requests/cookies.py` |
| serialization | 17 | 2 | 0 | `requests-2.33.1/tests/test_requests.py` |
| regex | 15 | 4 | 0 | `requests-2.33.1/src/requests/utils.py` |
| events | 43 | 5 | 0 | `requests-2.33.1/tests/test_requests.py` |
| tests | 536 | 13 | 12 | `requests-2.33.1/tests/test_requests.py` |
| docs | 284 | 24 | 18 | `requests-2.33.1/src/requests/utils.py` |
| debt | 42 | 9 | 1 | `requests-2.33.1/tests/test_requests.py` |
| mutation | 3380 | 32 | 196 | `requests-2.33.1/tests/test_requests.py` |
| dead_code | 338 | 10 | 4 | `requests-2.33.1/tests/test_requests.py` |
| credential | 0 | 0 | 0 | - |
| threat | 1 | 1 | 0 | `requests-2.33.1/tests/test_utils.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.3572**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `requests-2.33.1/tests/test_requests.py` (Hits: 282)
- `requests-2.33.1/tests/test_utils.py` (Hits: 20)
- `requests-2.33.1/tests/test_lowlevel.py` (Hits: 13)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **compat.py** (`requests-2.33.1/src/requests/compat.py`) — 14 inbound connections
2. **structures.py** (`requests-2.33.1/src/requests/structures.py`) — 8 inbound connections
3. **cookies.py** (`requests-2.33.1/src/requests/cookies.py`) — 7 inbound connections
4. **utils.py** (`requests-2.33.1/src/requests/utils.py`) — 7 inbound connections
5. **_internal_utils.py** (`requests-2.33.1/src/requests/_internal_utils.py`) — 6 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_requests.py** (`requests-2.33.1/tests/test_requests.py`) — 30 outbound dependencies
2. **utils.py** (`requests-2.33.1/src/requests/utils.py`) — 22 outbound dependencies
3. **__init__.py** (`requests-2.33.1/src/requests/__init__.py`) — 17 outbound dependencies
4. **models.py** (`requests-2.33.1/src/requests/models.py`) — 17 outbound dependencies
5. **adapters.py** (`requests-2.33.1/src/requests/adapters.py`) — 16 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `resolve_redirects` **(Many-Argument Workhorses)** (@ `requests-2.33.1/src/requests/sessions.py`) -> Impact: **59.2** | LOC: 122
- `build_digest_header` **(Many-Argument Workhorses)** (@ `requests-2.33.1/src/requests/auth.py`) -> Impact: **57.5** | LOC: 109
  * *Intent:* """ :rtype: str """
- `send` **(Many-Argument Workhorses)** (@ `requests-2.33.1/src/requests/adapters.py`) -> Impact: **44.9** | LOC: 107
- `_encode_files` **(Defensive Guards)** (@ `requests-2.33.1/src/requests/models.py`) -> Impact: **44.9** | LOC: 67
  * *Intent:* """Build the body for a multipart/form-data request. Will successfully encode files when passed as a dict or a list of tuples. Order is retained if da...
- `cert_verify` **(Many-Argument Workhorses)** (@ `requests-2.33.1/src/requests/adapters.py`) -> Impact: **44.4** | LOC: 55
  * *Intent:* """Verify a SSL certificate. This method should not be called from user code, and is only exposed for use when subclassing the :class:`HTTPAdapter <re...
- `prepare_body` **(Many-Argument Workhorses)** (@ `requests-2.33.1/src/requests/models.py`) -> Impact: **44.1** | LOC: 77
  * *Intent:* """Prepares the given HTTP body data."""
- `prepare_url` **(Many-Argument Workhorses)** (@ `requests-2.33.1/src/requests/models.py`) -> Impact: **37.6** | LOC: 73
  * *Intent:* """Prepares the given HTTP URL."""
- `should_bypass_proxies` **(Compute Cores)** (@ `requests-2.33.1/src/requests/utils.py`) -> Impact: **34.1** | LOC: 59
  * *Intent:* """ Returns whether we should bypass proxies or not. :rtype: bool """
- `iter_lines` **(Many-Argument Workhorses)** (@ `requests-2.33.1/src/requests/models.py`) -> Impact: **26.2** | LOC: 32
- `__init__` **(Many-Argument Workhorses)** (@ `requests-2.33.1/src/requests/models.py`) -> Impact: **25.9** | LOC: 33

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `requests-2.33.1/src/requests` | 18 | 3950.06 | 32.83% | 13.04% |
| `requests-2.33.1/tests` | 13 | 2739.22 | 8.3% | 0.0% |
| `requests-2.33.1/tests/testserver` | 2 | 162.06 | 21.39% | 0.0% |
| `requests-2.33.1` | 6 | 58.74 | 0.6% | 0.0% |
| `requests-2.33.1/tests/certs/expired/server` | 1 | 8.72 | 0.0% | 0.0% |
| `requests-2.33.1/tests/certs/mtls/client` | 1 | 8.72 | 0.0% | 0.0% |
| `requests-2.33.1/tests/certs/valid/server` | 1 | 8.72 | 0.0% | 0.0% |
| `requests-2.33.1/tests/certs/expired` | 2 | 8.58 | 0.0% | 0.0% |
| `requests-2.33.1/tests/certs/expired/ca` | 1 | 6.48 | 0.0% | 0.0% |
| `requests-2.33.1/tests/certs/mtls/client/ca` | 1 | 6.48 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `requests-2.33.1/src/requests/auth.py` -> **99.9699%** Exposure
- `requests-2.33.1/src/requests/help.py` -> **89.0107%** Exposure
- `requests-2.33.1/src/requests/utils.py` -> **18.9559%** Exposure
- `requests-2.33.1/src/requests/hooks.py` -> **18.2426%** Exposure
- `requests-2.33.1/src/requests/adapters.py` -> **8.564%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `requests-2.33.1/src/requests/adapters.py` -> **100.0%** Exposure
- `requests-2.33.1/src/requests/auth.py` -> **100.0%** Exposure
- `requests-2.33.1/src/requests/compat.py` -> **100.0%** Exposure
- `requests-2.33.1/src/requests/help.py` -> **100.0%** Exposure
- `requests-2.33.1/src/requests/models.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `requests-2.33.1/tests/test_requests.py` -> **238** Orphaned Functions | **11** Duplicates
- `requests-2.33.1/tests/test_utils.py` -> **57** Orphaned Functions | **8** Duplicates
- `requests-2.33.1/tests/test_lowlevel.py` -> **13** Orphaned Functions | **0** Duplicates
- `requests-2.33.1/tests/test_testserver.py` -> **11** Orphaned Functions | **0** Duplicates
- `requests-2.33.1/tests/test_structures.py` -> **6** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `168` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `requests-2.33.1/tests/test_requests.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.463)
- **Top Global Matches:** file_cluster_15: 8.463, file_cluster_12: 9.097, file_cluster_13: 9.382
- **Magnitude:** 1893.96 | **LOC:** 3045 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **30**; blast radius 11.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.3%), Complexity Load (formerly Cognitive Load) (35.7%), Concurrency Surface (formerly Concurrency) (23.6%)
- **Documentation Coverage:** 88.0819% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_https_warnings` **(Defensive Guards)** (Impact: 13.3)
    * *Intent:* """warnings are emitted with requests.get"""
  * `test_POSTBIN_SEEKED_OBJECT_WITH_NO_ITER` **(Defensive Guards)** (Impact: 12.4)
  * `test_custom_redirect_mixin` **(Defensive Guards)** (Impact: 9.1)
    * *Intent:* """Tests a custom mixin to overwrite ``get_redirect_target``. Ensures a subclassed ``requests.Sessio...
  * `seek` **(Compute Cores)** (Impact: 8.3)
  * `get_redirect_target` **(Compute Cores)** (Impact: 7.4)
    * *Intent:* # default behavior if resp.is_redirect: return resp.headers["location"] # edge case - check to see i...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 7 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 78 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 25
* *State Mutation (weighted view):* 879
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 896`, Calls & Signatures With Arguments `args: 276`, Function Declarations `func_start: 274`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 723`, Duplicated Logic `duplicate_logic: 11`, Unreferenced Definitions `unreferenced_by_name: 238`
* *Architecture:* File & Network I/O `io: 282`, Public / Exported Surface `api: 273`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 447`, Documentation Blocks `doc: 35`, Test Assertions `test: 331`, Immutability (const/readonly/final) `immutability_locks: 12`, Resource Cleanup (close/free/dispose) `cleanup: 84`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.016
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 16):` .SNIMissingWarning, .compat, .testserver.server, .utils, collections, contextlib, io, json...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-2.33.1/src/requests/models.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.826)
- **Top Global Matches:** file_cluster_4: 6.826, file_cluster_12: 9.122, file_cluster_15: 11.085
- **Magnitude:** 885.2 | **LOC:** 1042 | **CtrlFlow:** 24.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **17**; blast radius 20.923; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (75.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (49.8%)
- **Documentation Coverage:** 33.7209% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_encode_files` **(Defensive Guards)** (Impact: 44.9)
    * *Intent:* """Build the body for a multipart/form-data request. Will successfully encode files when passed as a...
  * `prepare_body` **(Many-Argument Workhorses)** (Impact: 44.1)
    * *Intent:* """Prepares the given HTTP body data."""
  * `prepare_url` **(Many-Argument Workhorses)** (Impact: 37.6)
    * *Intent:* """Prepares the given HTTP URL."""
  * `iter_lines` **(Many-Argument Workhorses)** (Impact: 26.2)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 25.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 134 instances
* *State Mutation (weighted view):* 439
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 122`, Structural Keywords (return/def/void/export) `structural_boundaries: 137`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 171`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 39`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`, Documentation Blocks `doc: 34`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.923
  * `Betweenness (structural):` 0.00531 | `Closeness (structural):` 0.117562
  * `Imports (Out-Degree: 9):` ._internal_utils, .auth, .compat, .cookies, .exceptions, .hooks, .status_codes, .structures...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `requests-2.33.1/src/requests/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.995)
- **Top Global Matches:** file_cluster_12: 5.995, file_cluster_15: 8.743, file_cluster_4: 9.084
- **Magnitude:** 783.56 | **LOC:** 1084 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **22**; blast radius 27.129; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (74.8%), Connectivity (formerly Api Exposure) (68.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 10.4651% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `should_bypass_proxies` **(Compute Cores)** (Impact: 34.1)
    * *Intent:* """ Returns whether we should bypass proxies or not. :rtype: bool """
  * `super_len` **(Defensive Guards)** (Impact: 24.7)
  * `get_netrc_auth` **(Defensive Guards)** (Impact: 21.2)
    * *Intent:* """Returns the Requests tuple auth for a given url from netrc."""
  * `guess_json_utf` **(Compute Cores)** (Impact: 17.1)
    * *Intent:* """ :rtype: str """
  * `_validate_header_part` **(Stateful Encapsulated Methods)** (Impact: 12.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 125 instances
* *State Mutation (weighted view):* 399
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 121`, Structural Keywords (return/def/void/export) `structural_boundaries: 168`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 43`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 149`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 41`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 39`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 27.129
  * `Betweenness (structural):` 0.009543 | `Closeness (structural):` 0.159822
  * `Imports (Out-Degree: 7):` .__version__, ._internal_utils, .certs, .compat, .cookies, .exceptions, .structures, codecs...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `requests-2.33.1/src/requests/sessions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.59)
- **Top Global Matches:** file_cluster_12: 6.59, file_cluster_4: 8.117, file_cluster_15: 8.753
- **Magnitude:** 573.96 | **LOC:** 835 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **16**; blast radius 31.586; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.7%), Connectivity (formerly Api Exposure) (65.2%)
- **Documentation Coverage:** 51.7241% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolve_redirects` **(Many-Argument Workhorses)** (Impact: 59.2)
  * `send` **(Many-Argument Workhorses)** (Impact: 25.8)
    * *Intent:* """Send a given PreparedRequest. :rtype: requests.Response """
  * `merge_environment_settings` **(Many-Argument Workhorses)** (Impact: 22.7)
    * *Intent:* """ Check the environment and merge it with some settings. :rtype: dict """
  * `should_strip_auth` **(Many-Argument Workhorses)** (Impact: 21.6)
    * *Intent:* """Decide whether Authorization header should be removed when redirecting"""
  * `request` **(Many-Argument Workhorses)** (Impact: 21.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 72 instances
* *State Mutation (weighted view):* 252
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 108`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 30`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 18`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 31.586
  * `Betweenness (structural):` 0.010402 | `Closeness (structural):` 0.084906
  * `Imports (Out-Degree: 11):` ._internal_utils, .adapters, .auth, .compat, .cookies, .exceptions, .hooks, .models...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `requests-2.33.1/src/requests/adapters.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.727)
- **Top Global Matches:** file_cluster_4: 7.727, file_cluster_12: 7.824, file_cluster_15: 10.083
- **Magnitude:** 475.98 | **LOC:** 698 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **16**; blast radius 23.405; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 41.4634% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send` **(Many-Argument Workhorses)** (Impact: 44.9)
  * `cert_verify` **(Many-Argument Workhorses)** (Impact: 44.4)
    * *Intent:* """Verify a SSL certificate. This method should not be called from user code, and is only exposed fo...
  * `_urllib3_request_context` **(Stateful Encapsulated Methods)** (Impact: 21.9)
  * `request_url` **(Many-Argument Workhorses)** (Impact: 13.6)
    * *Intent:* """Obtain the url to use when making the final request. If the message is being sent through a HTTP ...
  * `get_connection_with_tls_context` **(Many-Argument Workhorses)** (Impact: 12.2)
    * *Intent:* """Returns a urllib3 connection for the given request and TLS settings. This should not be called fr...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 73 instances
* *State Mutation (weighted view):* 242
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 96`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 23.405
  * `Betweenness (structural):` 0.004354 | `Closeness (structural):` 0.080503
  * `Imports (Out-Degree: 7):` .auth, .compat, .cookies, .exceptions, .models, .structures, .utils, os.path...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `requests-2.33.1/src/requests/cookies.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.849)
- **Top Global Matches:** file_cluster_12: 5.849, file_cluster_15: 8.21, file_cluster_16: 8.794
- **Magnitude:** 421.94 | **LOC:** 562 | **CtrlFlow:** 22.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **7**; blast radius 27.723; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (89.7%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (77.1%)
- **Documentation Coverage:** 35.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_find_no_duplicates` **(Stateful Encapsulated Methods)** (Impact: 21.5)
    * *Intent:* """Both ``__get_item__`` and ``get`` call this function: it's never used elsewhere in Requests. :par...
  * `remove_cookie_by_name` **(Many-Argument Workhorses)** (Impact: 18.7)
    * *Intent:* """Unsets a cookie by name, by default over all domains and paths. Wraps CookieJar.clear(), is O(n)....
  * `_find` **(Stateful Encapsulated Methods)** (Impact: 16.6)
    * *Intent:* """Requests uses this method internally to get cookie values. If there are conflicting cookies, _fin...
  * `cookiejar_from_dict` **(Compute Cores)** (Impact: 14.9)
    * *Intent:* """Returns a CookieJar from a key/value dictionary. :param cookie_dict: Dict of key/values to insert...
  * `get_dict` **(Compute Cores)** (Impact: 12.7)
    * *Intent:* """Takes as an argument an optional domain and path and returns a plain old Python dict of name-valu...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 33 instances
* *Async & Concurrency (weighted view):* 18
* *State Mutation (weighted view):* 116
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 50`
* *Architecture:* Public / Exported Surface `api: 50`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 36`, Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 27.723
  * `Betweenness (structural):` 0.000254 | `Closeness (structural):` 0.151842
  * `Imports (Out-Degree: 2):` ._internal_utils, .compat, calendar, copy, dummy_threading, threading, time
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `requests-2.33.1/tests/test_utils.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.328)
- **Top Global Matches:** file_cluster_15: 7.328, file_cluster_13: 7.342, file_cluster_12: 7.905
- **Magnitude:** 361.62 | **LOC:** 991 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 11.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.7%), Connectivity (formerly Api Exposure) (13.2%), Complexity Load (formerly Cognitive Load) (5.8%)
- **Documentation Coverage:** 75.1553% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_should_bypass_proxies_win_registry` **(Many-Argument Workhorses)** (Impact: 12.9)
    * *Intent:* """Tests for function should_bypass_proxies to check if proxy can be bypassed or not with Windows re...
  * `test_iter_slices` **(Defensive Guards)** (Impact: 9.0)
  * `QueryValueEx` **(Compute Cores)** (Impact: 7.3)
  * `QueryValueEx` **(Compute Cores)** (Impact: 7.3)
  * `QueryValueEx` **(Compute Cores)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 232`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 78`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 48`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 57`
* *Architecture:* File & Network I/O `io: 20`, Public / Exported Surface `api: 94`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 18`, Test Assertions `test: 113`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.016
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` .compat, collections, copy, filecmp, io, os, pytest, requests...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-2.33.1/src/requests/auth.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.021)
- **Top Global Matches:** file_cluster_4: 7.021, file_cluster_12: 8.16, file_cluster_15: 8.589
- **Magnitude:** 334.2 | **LOC:** 315 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 18.86; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (82.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_digest_header` **(Many-Argument Workhorses)** (Impact: 57.5)
    * *Intent:* """ :rtype: str """
  * `handle_401` **(Many-Argument Workhorses)** (Impact: 12.2)
    * *Intent:* """ Takes the given response and tries digest-auth, if needed. :rtype: requests.Response """
  * `_basic_auth_str` **(Stateful Encapsulated Methods)** (Impact: 10.8)
    * *Intent:* """Returns a Basic Auth string."""
  * `__call__` **(Defensive Guards)** (Impact: 4.4)
    * *Intent:* # Initialize per-thread state, if needed self.init_per_thread_state() # If we have a saved nonce, sk...
  * `handle_redirect` **(Parameter Forwarders)** (Impact: 4.2)
    * *Intent:* """Reset num_401_calls counter on redirects."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 55 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 189
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 79`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.86
  * `Betweenness (structural):` 0.000254 | `Closeness (structural):` 0.104822
  * `Imports (Out-Degree: 4):` ._internal_utils, .compat, .cookies, .utils, base64, hashlib, os, re...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `requests-2.33.1/tests/test_lowlevel.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.682)
- **Top Global Matches:** file_cluster_15: 7.682, file_cluster_12: 7.745, file_cluster_11: 8.257
- **Magnitude:** 256.98 | **LOC:** 429 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 11.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (50.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (30.6%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_digestauth_401_count_reset_on_redirect` **(I/O & Config Routines)** (Impact: 4.2)
    * *Intent:* """Ensure we correctly reset num_401_calls after a successful digest auth, followed by a 302 redirec...
  * `test_digestauth_401_only_sent_once` **(I/O & Config Routines)** (Impact: 3.2)
    * *Intent:* """Ensure we correctly respond to a 401 challenge once, and then stop responding if challenged again...
  * `test_fragment_update_on_redirect` **(Defensive Guards)** (Impact: 3.1)
    * *Intent:* """Verify we only append previous fragment if one doesn't exist on new location. If a new fragment i...
  * `test_fragment_not_sent_with_request` **(Defensive Guards)** (Impact: 3.0)
    * *Intent:* """Verify that the fragment portion of a URI isn't sent to the server."""
  * `test_digestauth_only_on_4xx` **(Defensive Guards)** (Impact: 2.8)
    * *Intent:* """Ensure we only send digestauth on 4xx challenges. See https://github.com/psf/requests/issues/3772...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 73
* *State Mutation (weighted view):* 104
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 94`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 11`, Test Assertions `test: 19`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.016
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` .utils, pytest, requests, requests.compat, tests.testserver.server, threading
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-2.33.1/tests/testserver/server.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.558)
- **Top Global Matches:** file_cluster_12: 6.558, file_cluster_16: 7.84, file_cluster_15: 8.074
- **Magnitude:** 151.54 | **LOC:** 177 | **CtrlFlow:** 9.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **4**; blast radius 25.423; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (66.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (42.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__exit__` **(Type Conversions)** (Impact: 9.6)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 8.2)
  * `consume_socket_content` **(Compute Cores)** (Impact: 7.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 6.3)
  * `_handle_requests` **(Stateful Encapsulated Methods)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 30`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.423
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.075472
  * `Imports (Out-Degree: 0):` select, socket, ssl, threading
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `requests-2.33.1/src/requests/help.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.815)
- **Top Global Matches:** file_cluster_11: 6.815, file_cluster_15: 7.506, file_cluster_2: 7.673
- **Magnitude:** 88.36 | **LOC:** 132 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **12**; blast radius 20.379; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (89.0%), Guard Balance (formerly Safety Score) (70.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_implementation` **(I/O & Config Routines)** (Impact: 8.5)
    * *Intent:* """Return a dict with the Python implementation and version. Provide both the name and the version o...
  * `info` **(I/O & Config Routines)** (Impact: 7.8)
    * *Intent:* """Generate information for a bug report."""
  * `main` **(Interface Declarations)** (Impact: 1.1)
    * *Intent:* """Pretty-print the bug information as JSON."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 67
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 27`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 4`, Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.379
  * `Betweenness (structural):` 0.000363 | `Closeness (structural):` 0.018868
  * `Imports (Out-Degree: 1):` .__version__, OpenSSL, chardet, charset_normalizer, cryptography, idna, json, platform...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `requests-2.33.1/tests/test_testserver.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.652)
- **Top Global Matches:** file_cluster_15: 7.652, file_cluster_11: 8.585, file_cluster_13: 8.602
- **Magnitude:** 80.84 | **LOC:** 166 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 11.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (89.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.3%), Complexity Load (formerly Cognitive Load) (20.7%)
- **Documentation Coverage:** 8.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multiple_requests` **(Defensive Guards)** (Impact: 3.6)
    * *Intent:* """multiple requests can be served"""
  * `test_request_recovery` **(Defensive Guards)** (Impact: 2.5)
    * *Intent:* """can check the requests content"""
  * `test_basic` **(Defensive Guards)** (Impact: 2.3)
    * *Intent:* """messages are sent and received properly"""
  * `test_basic_waiting_server` **(Type Conversions)** (Impact: 2.1)
    * *Intent:* """the server waits for the block_server event to be set before closing"""
  * `test_request_recovery_with_bigger_timeout` **(Defensive Guards)** (Impact: 2.1)
    * *Intent:* """a biggest timeout can be specified"""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 29`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 11`, Test Assertions `test: 16`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.016
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` pytest, requests, socket, tests.testserver.server, threading, time
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-2.33.1/src/requests/structures.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.536)
- **Top Global Matches:** file_cluster_12: 6.536, file_cluster_7: 8.508, file_cluster_15: 8.905
- **Magnitude:** 58.1 | **LOC:** 100 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **2**; blast radius 48.492; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (68.0%), Guard Balance (formerly Safety Score) (60.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__eq__` **(Type Conversions)** (Impact: 5.5)
  * `__init__` **(Encapsulated Accessors)** (Impact: 4.2)
  * `lower_items` **(Parameter Forwarders)** (Impact: 3.0)
    * *Intent:* """Like iteritems(), but with all lowercase keys."""
  * `__iter__` **(Parameter Forwarders)** (Impact: 2.9)
  * `__setitem__` **(Parameter Forwarders)** (Impact: 2.2)
    * *Intent:* # Use the lowercased key for lookups, but store the actual # key alongside the value. self._store[ke...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 48.492
  * `Betweenness (structural):` 0.000726 | `Closeness (structural):` 0.176887
  * `Imports (Out-Degree: 1):` .compat, collections
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `requests-2.33.1/src/requests/exceptions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.695)
- **Top Global Matches:** file_cluster_15: 5.695, file_cluster_11: 7.277, file_cluster_2: 7.636
- **Magnitude:** 57.58 | **LOC:** 153 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **2**; blast radius 24.855; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (90.9%), Guard Balance (formerly Safety Score) (57.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Defensive Guards)** (Impact: 8.4)
    * *Intent:* """Initialize RequestException with `request` and `response` objects."""
  * `__init__` **(Parameter Forwarders)** (Impact: 2.5)
    * *Intent:* """ Construct the JSONDecodeError instance first with all args. Then use it's args to construct the ...
  * `__reduce__` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* """ The __reduce__ method called when pickling the object must be the one from the JSONDecodeError (...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 24.855
  * `Betweenness (structural):` 0.000206 | `Closeness (structural):` 0.159434
  * `Imports (Out-Degree: 1):` .compat, urllib3.exceptions
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `requests-2.33.1/src/requests/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.834)
- **Top Global Matches:** file_cluster_12: 8.834, file_cluster_7: 10.56, file_cluster_9: 10.682
- **Magnitude:** 55.16 | **LOC:** 184 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **17**; blast radius 25.423; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.3%), Guard Balance (formerly Safety Score) (49.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_compatibility` **(Type Conversions)** (Impact: 13.7)
  * `_check_cryptography` **(Stateful Encapsulated Methods)** (Impact: 3.4)
    * *Intent:* # cryptography < 1.3.4 try: cryptography_version = list(map(int, cryptography_version.split("."))) e...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 13`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 1`, Test Assertions `test: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 25.423
  * `Betweenness (structural):` 0.012204 | `Closeness (structural):` 0.075472
  * `Imports (Out-Degree: 8):` .__version__, .api, .exceptions, .models, .packages, .sessions, .status_codes, .utils...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `requests-2.33.1/tests/test_structures.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.776)
- **Top Global Matches:** file_cluster_13: 6.776, file_cluster_15: 8.896, file_cluster_11: 8.946
- **Magnitude:** 43.08 | **LOC:** 79 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 11.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (31.1%), Connectivity (formerly Api Exposure) (12.4%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_instance_equality` **(Annotated & Test Methods)** (Impact: 2.1)
  * `test_getitem` **(Annotated & Test Methods)** (Impact: 2.1)
  * `test_get` **(Annotated & Test Methods)** (Impact: 2.1)
  * `test_delitem` **(Annotated & Test Methods)** (Impact: 1.9)
  * `test_getitem` **(Annotated & Test Methods)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 2`, Test Assertions `test: 16`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.016
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` pytest, requests.structures
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-2.33.1/HISTORY.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 41.02 | **LOC:** 2051 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.016
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-2.33.1/src/requests/hooks.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.035)
- **Top Global Matches:** file_cluster_9: 8.035, file_cluster_11: 8.856, file_cluster_15: 9.005
- **Magnitude:** 36.38 | **LOC:** 35 | **CtrlFlow:** 42.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); blast radius 25.381; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (35.7%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dispatch_hook` **(Defensive Guards)** (Impact: 14.0)
    * *Intent:* # TODO: response is the only one """Dispatches a hook dictionary on a given piece of data."""
  * `default_hooks` **(Interface Declarations)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 6`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.381
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.108715
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `requests-2.33.1/tests/conftest.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.924)
- **Top Global Matches:** file_cluster_13: 6.924, file_cluster_15: 7.81, file_cluster_11: 8.532
- **Magnitude:** 35.64 | **LOC:** 59 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 11.016; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (8.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `nosan_server` **(Type Conversions)** (Impact: 2.6)
    * *Intent:* # delay importing until the fixture in order to make it possible # to deselect the test via command-...
  * `prepare_url` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* # Issue #1483: Make sure the URL always has a trailing slash httpbin_url = value.url.rstrip("/") + "...
  * `inner` **(Parameter Forwarders)** (Impact: 1.5)
  * `httpbin` **(Annotated & Test Methods)** (Impact: 1.5)
  * `httpbin_secure` **(Annotated & Test Methods)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 9`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.016
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` BaseHTTPServer, SimpleHTTPServer, http.server, pytest, requests.compat, ssl, threading, trustme
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-2.33.1/src/requests/compat.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.896)
- **Top Global Matches:** file_cluster_12: 6.896, file_cluster_7: 7.489, file_cluster_5: 9.418
- **Magnitude:** 32.7 | **LOC:** 107 | **CtrlFlow:** 6.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **12**; blast radius 154.88; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (37.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_resolve_char_detection` **(Stateful Encapsulated Methods)** (Impact: 3.5)
    * *Intent:* # ------------------- # Character Detection # ------------------- """Find supported character detect...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 16`
* *Architecture:* Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 154.88
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.277358
  * `Imports (Out-Degree: 0):` collections, collections.abc, http, http.cookies, importlib, io, json, simplejson...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `requests-2.33.1/src/requests/api.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.585)
- **Top Global Matches:** file_cluster_15: 5.585, file_cluster_11: 7.091, file_cluster_2: 7.234
- **Magnitude:** 30.32 | **LOC:** 158 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **1**; blast radius 18.761; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (49.4%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `request` **(Many-Argument Workhorses)** (Impact: 4.3)
    * *Intent:* """Constructs and sends a :class:`Request <Request>`. :param method: method for the new :class:`Requ...
  * `post` **(Parameter Forwarders)** (Impact: 2.9)
  * `get` **(Parameter Forwarders)** (Impact: 2.6)
  * `put` **(Parameter Forwarders)** (Impact: 2.6)
  * `patch` **(Parameter Forwarders)** (Impact: 2.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 2`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.761
  * `Betweenness (structural):` 0.000919 | `Closeness (structural):` 0.078616
  * `Imports (Out-Degree: 1):` .sessions
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `requests-2.33.1/src/requests/packages.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.376)
- **Top Global Matches:** file_cluster_2: 6.376, file_cluster_17: 6.989, file_cluster_15: 7.618
- **Magnitude:** 29.3 | **LOC:** 24 | **CtrlFlow:** 53.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 13.717; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (59.9%), Complexity Load (formerly Cognitive Load) (57.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.717
  * `Betweenness (structural):` 0.000206 | `Closeness (structural):` 0.052411
  * `Imports (Out-Degree: 1):` .compat, sys
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `requests-2.33.1/src/requests/status_codes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.62)
- **Top Global Matches:** file_cluster_9: 7.62, file_cluster_15: 7.749, file_cluster_16: 7.825
- **Magnitude:** 26.74 | **LOC:** 129 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 18.134; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.1%), Guard Balance (formerly Safety Score) (55.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (22.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_init` **(Stateful Encapsulated Methods)** (Impact: 7.8)
  * `doc` **(Parameter Forwarders)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.134
  * `Betweenness (structural):` 0.000254 | `Closeness (structural):` 0.104822
  * `Imports (Out-Degree: 1):` .structures
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `requests-2.33.1/src/requests/__version__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.715)
- **Top Global Matches:** file_cluster_2: 2.715, file_cluster_17: 5.403, file_cluster_13: 6.488
- **Magnitude:** 25.2 | **LOC:** 15 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 34.333; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Guard Balance (formerly Safety Score) (57.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* State Mutation `state_mutation: 10`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 34.333
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.146389
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `requests-2.33.1/src/requests/_internal_utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.685)
- **Top Global Matches:** file_cluster_15: 7.685, file_cluster_2: 7.963, file_cluster_16: 8.185
- **Magnitude:** 23.3 | **LOC:** 52 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **2**; blast radius 36.078; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (51.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (15.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `to_native_string` **(Defensive Guards)** (Impact: 5.7)
    * *Intent:* """Given a string object, regardless of type, returns a representation of that string in the native ...
  * `unicode_is_ascii` **(Defensive Guards)** (Impact: 2.1)
    * *Intent:* """Determine if unicode string only contains ASCII characters. :param str u_string: unicode string t...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 36.078
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.147925
  * `Imports (Out-Degree: 1):` .compat, re
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `requests-2.33.1/tests/utils.py` (PYTHON) | Magnitude: 19.6 | Delta: **0.151** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Global State (globals: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), State Mutation (state_mutation: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `requests-2.33.1/tests/test_utils.py` (PYTHON) | Magnitude: 361.62 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 697), Structural Keywords (return/def/void/export) (structural_boundaries: 232), Test Assertions (test: 113), Public / Exported Surface (api: 94)
- `requests-2.33.1/tests/test_adapters.py` (PYTHON) | Magnitude: 4.3 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 3), State Mutation (state_mutation: 2), Variable Declarations (core_var_decl: 2)
- `requests-2.33.1/tests/test_lowlevel.py` (PYTHON) | Magnitude: 256.98 | Delta: **0.063** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 258), Structural Keywords (return/def/void/export) (structural_boundaries: 110), Variable Declarations (core_var_decl: 102), snake_case Names (design_snake_case: 102)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `requests-2.33.1/src/requests/adapters.py` (PYTHON) | Magnitude: 475.98 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 345), Variable Declarations (core_var_decl: 110), snake_case Names (design_snake_case: 106), State Mutation (state_mutation: 96)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `requests-2.33.1/src/requests/status_codes.py` (PYTHON) | Magnitude: 26.74 | Delta: **0.129** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Branches & Conditionals (branch: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 6), State Mutation (state_mutation: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `requests-2.33.1/src/requests/__init__.py` -> **Severity: 1.22** (Bridge: 0.0122 * Flux: 99.9986%)
- `requests-2.33.1/src/requests/sessions.py` -> **Severity: 1.04** (Bridge: 0.0104 * Flux: 100.0%)
- `requests-2.33.1/src/requests/utils.py` -> **Severity: 0.954** (Bridge: 0.0095 * Flux: 100.0%)
- `requests-2.33.1/src/requests/models.py` -> **Severity: 0.531** (Bridge: 0.0053 * Flux: 100.0%)
- `requests-2.33.1/src/requests/adapters.py` -> **Severity: 0.435** (Bridge: 0.0044 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `requests-2.33.1/src/requests/compat.py` -> **Severity: 17.524** (Embedded: 0.2774 * Error Risk: 63.1812%)
- `requests-2.33.1/src/requests/utils.py` -> **Severity: 11.961** (Embedded: 0.1598 * Error Risk: 74.8391%)
- `requests-2.33.1/src/requests/structures.py` -> **Severity: 10.614** (Embedded: 0.1769 * Error Risk: 60.006%)
- `requests-2.33.1/src/requests/cookies.py` -> **Severity: 9.741** (Embedded: 0.1518 * Error Risk: 64.1539%)
- `requests-2.33.1/src/requests/exceptions.py` -> **Severity: 9.125** (Embedded: 0.1594 * Error Risk: 57.2346%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `requests-2.33.1/src/requests/structures.py` -> **Severity: 4445.102** (Blast Radius: 48.492 * Doc Risk: 91.6667%)
- `requests-2.33.1/src/requests/__init__.py` -> **Severity: 2542.3** (Blast Radius: 25.423 * Doc Risk: 100.0%)
- `requests-2.33.1/tests/testserver/server.py` -> **Severity: 2542.3** (Blast Radius: 25.423 * Doc Risk: 100.0%)
- `requests-2.33.1/src/requests/status_codes.py` -> **Severity: 1813.4** (Blast Radius: 18.134 * Doc Risk: 100.0%)
- `requests-2.33.1/src/requests/api.py` -> **Severity: 1641.587** (Blast Radius: 18.761 * Doc Risk: 87.5%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 72 literal sites + 1 sites through wrappers = 73

- `SOCKSProxyManager` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `requests-2.33.1/src/requests/adapters.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2076 call pairs -- scoped 43.2%, unique 0.0%, ambiguous 13.8%, external 43.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 2076 | 43.2% | 0.0% | 13.8% | 43.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 36 source files by call graph, 0 headers by include count, 18 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `requests-2.33.1/src/requests/cookies.py` | 12 (+1 possible) | 76 | 205 |
| `requests-2.33.1/src/requests/structures.py` | 7 | 24 | 15 |
| `requests-2.33.1/src/requests/models.py` | 6 (+1 possible) | 106 | 104 |
| `requests-2.33.1/src/requests/utils.py` | 6 | 90 | 119 |
| `requests-2.33.1/src/requests/_internal_utils.py` | 5 | 9 | 13 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| urllib3 | 9 | 20 | 0 |
| pytest | 7 | 7 | 0 |
| chardet | 2 | 2 | 0 |
| charset_normalizer | 2 | 2 | 0 |
| cryptography | 2 | 2 | 0 |
| idna | 2 | 2 | 0 |
| BaseHTTPServer | 1 | 1 | 0 |
| OpenSSL | 1 | 1 | 0 |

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
