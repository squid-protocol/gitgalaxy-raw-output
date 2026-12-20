# ARCHITECTURAL_BRIEF: requests-toolbelt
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
- **Scope:** 80 analyzed artifact(s), 3922 LOC.
- **Load-bearing artifact:** `requests-toolbelt-1.0.0/requests_toolbelt/_compat.py` -- 14 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `requests-toolbelt-1.0.0/requests_toolbelt/_compat.py` -- pulls in 15 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `requests-toolbelt-1.0.0/requests_toolbelt/multipart/encoder.py` at magnitude 393.64 (structural weight, not risk).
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
| Total Artifacts | 104 |
| Analyzed Artifacts (Scanned) | 80 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 24 |
| Total LOC | 3922 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 76.9% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5783 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2127 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.4414 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 14 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 59 | 3553 | 73.8% |
| JSON | 13 | 14 | 16.2% |
| PLAINTEXT | 6 | 0 | 7.5% |
| MAKEFILE | 1 | 143 | 1.2% |
| BATCH | 1 | 212 | 1.2% |

## 4.1 SOURCE ENCODINGS
All 80 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 35%, Large Core Modules (2) 19%, Large Core Modules (3) 15%, Parameter Forwarders Files 12%, Declarative / Non-Code 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 62 | 77.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Minified & Vendor Opaque Mass | 12 | 15.0% |
| Static: Literature & Documentation | 6 | 7.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 24*

**Composition by Extension & Reason:**
- `.rst`: 18x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 2x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 272 LOC)
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 56.7 | 15.0 | 4.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 87.0 | 37.4 | 46.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.3 | 5.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.4 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 76.1 | 12.8 | 7.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 99.9 | 4.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 35.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 10.6 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 41.9 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 48.2 | 52.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 35 | 15 | 2 | `requests-toolbelt-1.0.0/requests_toolbelt/multipart/encoder.py` |
| cleanup | 99 | 28 | 3 | `requests-toolbelt-1.0.0/tests/test_downloadutils.py` |
| guards | 485 | 41 | 16 | `requests-toolbelt-1.0.0/tests/test_dump.py` |
| danger | 58 | 26 | 2 | `requests-toolbelt-1.0.0/requests_toolbelt/adapters/x509.py` |
| concurrency | 19 | 8 | 0 | `requests-toolbelt-1.0.0/requests_toolbelt/threaded/pool.py` |
| connectivity | 396 | 54 | 13 | `requests-toolbelt-1.0.0/tests/test_multipart_encoder.py` |
| io | 134 | 25 | 4 | `requests-toolbelt-1.0.0/tests/test_multipart_encoder.py` |
| crypto | 8 | 2 | 0 | `requests-toolbelt-1.0.0/requests_toolbelt/adapters/x509.py` |
| ipc | 3 | 2 | 0 | `requests-toolbelt-1.0.0/requests_toolbelt/threaded/pool.py` |
| time | 1 | 1 | 0 | `requests-toolbelt-1.0.0/requests_toolbelt/adapters/x509.py` |
| serialization | 0 | 0 | 0 | - |
| regex | 9 | 4 | 0 | `requests-toolbelt-1.0.0/requests_toolbelt/utils/deprecated.py` |
| events | 7 | 4 | 0 | `requests-toolbelt-1.0.0/tests/test_sessions.py` |
| tests | 401 | 23 | 19 | `requests-toolbelt-1.0.0/tests/threaded/test_pool.py` |
| docs | 207 | 42 | 7 | `requests-toolbelt-1.0.0/tests/test_dump.py` |
| debt | 69 | 5 | 0 | `requests-toolbelt-1.0.0/docs/Makefile` |
| mutation | 1861 | 54 | 48 | `requests-toolbelt-1.0.0/tests/test_dump.py` |
| dead_code | 186 | 30 | 6 | `requests-toolbelt-1.0.0/tests/test_multipart_encoder.py` |
| credential | 0 | 0 | 0 | - |
| threat | 4 | 2 | 0 | `requests-toolbelt-1.0.0/tests/test_multipart_encoder.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.75**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `requests-toolbelt-1.0.0/tests/test_multipart_encoder.py` (Hits: 34)
- `requests-toolbelt-1.0.0/tests/test_multipart_decoder.py` (Hits: 20)
- `requests-toolbelt-1.0.0/tests/test_downloadutils.py` (Hits: 16)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **_compat.py** (`requests-toolbelt-1.0.0/requests_toolbelt/_compat.py`) — 14 inbound connections
2. **__init__.py** (`requests-toolbelt-1.0.0/tests/__init__.py`) — 9 inbound connections
3. **encoder.py** (`requests-toolbelt-1.0.0/requests_toolbelt/multipart/encoder.py`) — 7 inbound connections
4. **exceptions.py** (`requests-toolbelt-1.0.0/requests_toolbelt/exceptions.py`) — 4 inbound connections
5. **thread.py** (`requests-toolbelt-1.0.0/requests_toolbelt/threaded/thread.py`) — 3 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **_compat.py** (`requests-toolbelt-1.0.0/requests_toolbelt/_compat.py`) — 15 outbound dependencies
2. **x509.py** (`requests-toolbelt-1.0.0/requests_toolbelt/adapters/x509.py`) — 11 outbound dependencies
3. **test_downloadutils.py** (`requests-toolbelt-1.0.0/tests/test_downloadutils.py`) — 11 outbound dependencies
4. **test_socket_options_adapter.py** (`requests-toolbelt-1.0.0/tests/test_socket_options_adapter.py`) — 10 outbound dependencies
5. **test_x509_adapter.py** (`requests-toolbelt-1.0.0/tests/test_x509_adapter.py`) — 10 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `extend` **(Defensive Guards)** (@ `requests-toolbelt-1.0.0/requests_toolbelt/_compat.py`) -> Impact: **25.2** | LOC: 25
  * *Intent:* """Generic import function for any type of header-like object. Adapted version of MutableMapping.update in order to insert items with self.add instead...
- `handle_407` **(Many-Argument Workhorses)** (@ `requests-toolbelt-1.0.0/requests_toolbelt/auth/http_proxy_digest.py`) -> Impact: **22.2** | LOC: 45
  * *Intent:* """Handle HTTP 407 only once, otherwise give up :param r: current response :returns: responses, along with the new response """
- `__init__` **(Stateful Encapsulated Methods)** (@ `requests-toolbelt-1.0.0/requests_toolbelt/threaded/pool.py`) -> Impact: **19.5** | LOC: 20
- `stream_response_to_file` **(Many-Argument Workhorses)** (@ `requests-toolbelt-1.0.0/requests_toolbelt/downloadutils/stream.py`) -> Impact: **19.4** | LOC: 107
  * *Intent:* """Stream a response body to the specified file. Either use the ``path`` provided or use the name provided in the ``Content-Disposition`` header. .. w...
- `get_download_file_path` **(Compute Cores)** (@ `requests-toolbelt-1.0.0/requests_toolbelt/downloadutils/stream.py`) -> Impact: **15.9** | LOC: 41
  * *Intent:* """ Given a response and a path, return a file path for a download. If a ``path`` parameter is a directory, this function will parse the ``Content-Dis...
- `__init__` **(Defensive Guards)** (@ `requests-toolbelt-1.0.0/requests_toolbelt/adapters/x509.py`) -> Impact: **15.4** | LOC: 28
- `create_ssl_context` **(Many-Argument Workhorses)** (@ `requests-toolbelt-1.0.0/requests_toolbelt/adapters/x509.py`) -> Impact: **15.3** | LOC: 37
- `_load` **(Stateful Encapsulated Methods)** (@ `requests-toolbelt-1.0.0/requests_toolbelt/multipart/encoder.py`) -> Impact: **14.9** | LOC: 20
  * *Intent:* """Load ``amount`` number of bytes into the buffer."""
- `_dump_request_data` **(Stateful Encapsulated Methods)** (@ `requests-toolbelt-1.0.0/requests_toolbelt/utils/dump.py`) -> Impact: **14.9** | LOC: 29
- `urlencode` **(Many-Argument Workhorses)** (@ `requests-toolbelt-1.0.0/requests_toolbelt/utils/formdata.py`) -> Impact: **13.8** | LOC: 77
  * *Intent:* """Handle nested form-data queries and serialize them appropriately. There are times when a website expects a nested form data query to be sent but, t...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `requests-toolbelt-1.0.0/tests` | 21 | 1192.48 | 9.7% | 0.0% |
| `requests-toolbelt-1.0.0/requests_toolbelt/multipart` | 3 | 532.24 | 26.43% | 31.49% |
| `requests-toolbelt-1.0.0/requests_toolbelt` | 5 | 373.3 | 24.25% | 32.32% |
| `requests-toolbelt-1.0.0/requests_toolbelt/utils` | 5 | 354.12 | 35.81% | 11.47% |
| `requests-toolbelt-1.0.0/requests_toolbelt/adapters` | 7 | 281.18 | 18.27% | 9.64% |
| `requests-toolbelt-1.0.0/requests_toolbelt/auth` | 5 | 280.36 | 36.59% | 0.0% |
| `requests-toolbelt-1.0.0/tests/threaded` | 4 | 265.62 | 9.52% | 0.0% |
| `requests-toolbelt-1.0.0/requests_toolbelt/threaded` | 3 | 211.76 | 31.53% | 0.0% |
| `requests-toolbelt-1.0.0/requests_toolbelt/downloadutils` | 3 | 136.52 | 18.42% | 12.58% |
| `requests-toolbelt-1.0.0/docs` | 2 | 53.7 | 1.95% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `requests-toolbelt-1.0.0/requests_toolbelt/sessions.py` -> **99.3307%** Exposure
- `requests-toolbelt-1.0.0/requests_toolbelt/multipart/encoder.py` -> **94.4647%** Exposure
- `requests-toolbelt-1.0.0/requests_toolbelt/streaming_iterator.py` -> **62.2459%** Exposure
- `requests-toolbelt-1.0.0/requests_toolbelt/adapters/host_header_ssl.py` -> **37.7541%** Exposure
- `requests-toolbelt-1.0.0/requests_toolbelt/downloadutils/stream.py` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `requests-toolbelt-1.0.0/requests_toolbelt/_compat.py` -> **100.0%** Exposure
- `requests-toolbelt-1.0.0/requests_toolbelt/adapters/socket_options.py` -> **100.0%** Exposure
- `requests-toolbelt-1.0.0/requests_toolbelt/adapters/x509.py` -> **100.0%** Exposure
- `requests-toolbelt-1.0.0/requests_toolbelt/auth/guess.py` -> **100.0%** Exposure
- `requests-toolbelt-1.0.0/requests_toolbelt/auth/handler.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `requests-toolbelt-1.0.0/tests/test_multipart_encoder.py` -> **29** Orphaned Functions | **0** Duplicates
- `requests-toolbelt-1.0.0/tests/test_dump.py` -> **21** Orphaned Functions | **0** Duplicates
- `requests-toolbelt-1.0.0/tests/threaded/test_pool.py` -> **14** Orphaned Functions | **4** Duplicates
- `requests-toolbelt-1.0.0/tests/test_downloadutils.py` -> **15** Orphaned Functions | **0** Duplicates
- `requests-toolbelt-1.0.0/tests/test_multipart_decoder.py` -> **14** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `193` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `requests-toolbelt-1.0.0/requests_toolbelt/multipart/encoder.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.123)
- **Top Global Matches:** file_cluster_12: 7.123, file_cluster_16: 7.171, file_cluster_15: 7.301
- **Magnitude:** 393.64 | **LOC:** 656 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **6**; blast radius 51.127; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (94.5%), Guard Balance (formerly Safety Score) (74.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 53.6232% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_load` **(Stateful Encapsulated Methods)** (Impact: 14.9)
    * *Intent:* """Load ``amount`` number of bytes into the buffer."""
  * `write_to` **(Many-Argument Workhorses)** (Impact: 13.1)
    * *Intent:* """Write the requested amount of bytes to the buffer provided. The number of bytes written may excee...
  * `_iter_fields` **(Stateful Encapsulated Methods)** (Impact: 12.5)
  * `total_len` **(Defensive Guards)** (Impact: 9.4)
  * `coerce_data` **(Defensive Guards)** (Impact: 9.3)
    * *Intent:* """Ensure that every object's __len__ behaves uniformly."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 48 instances
* *State Mutation (weighted view):* 183
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 87`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 33`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 25`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 51.127
  * `Betweenness (structural):` 0.001217 | `Closeness (structural):` 0.090416
  * `Imports (Out-Degree: 1):` .._compat, contextlib, io, os, requests, uuid
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `requests-toolbelt-1.0.0/tests/test_multipart_encoder.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.915)
- **Top Global Matches:** file_cluster_15: 6.915, file_cluster_12: 8.047, file_cluster_11: 8.239
- **Magnitude:** 240.9 | **LOC:** 324 | **CtrlFlow:** 4.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 7.633; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (31.4%), Connectivity (formerly Api Exposure) (12.5%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read` **(Type Conversions)** (Impact: 7.7)
  * `test_regresion_1` **(Defensive Guards)** (Impact: 6.9)
    * *Intent:* """Ensure issue #31 doesn't ever happen again."""
  * `test_regression_2` **(Defensive Guards)** (Impact: 5.2)
    * *Intent:* """Ensure issue #31 doesn't ever happen again."""
  * `test_streams_its_data` **(Defensive Guards)** (Impact: 5.1)
  * `test_read_file` **(Defensive Guards)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 123
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 73`, Unreferenced Definitions `unreferenced_by_name: 29`
* *Architecture:* File & Network I/O `io: 34`, Public / Exported Surface `api: 36`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 6`, Test Assertions `test: 34`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.633
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .get_betamax, io, pytest, requests, requests_toolbelt._compat, requests_toolbelt.multipart.encoder, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-toolbelt-1.0.0/requests_toolbelt/_compat.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.009)
- **Top Global Matches:** file_cluster_12: 6.009, file_cluster_15: 7.496, file_cluster_16: 8.818
- **Magnitude:** 232.24 | **LOC:** 303 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **15**; blast radius 155.65; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (76.1%), Guard Balance (formerly Safety Score) (62.9%)
- **Documentation Coverage:** 65.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `extend` **(Defensive Guards)** (Impact: 25.2)
    * *Intent:* """Generic import function for any type of header-like object. Adapted version of MutableMapping.upd...
  * `__eq__` **(Defensive Guards)** (Impact: 10.7)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 10.5)
  * `add` **(Many-Argument Workhorses)** (Impact: 9.1)
    * *Intent:* """Adds a (name, value) pair, doesn't overwrite the value if it already exists. >>> headers = HTTPHe...
  * `getlist` **(Defensive Guards)** (Impact: 7.5)
    * *Intent:* """Returns a list of all the values for the named field. Returns an empty list if the key doesn't ex...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 98
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 38`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 155.65
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.237342
  * `Imports (Out-Degree: 0):` Queue, collections, collections.abc, queue, requests, requests.packages.urllib3, requests.packages.urllib3.connection, requests.packages.urllib3.util...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `requests-toolbelt-1.0.0/requests_toolbelt/utils/dump.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.251)
- **Top Global Matches:** file_cluster_12: 6.251, file_cluster_16: 7.8, file_cluster_15: 8.921
- **Magnitude:** 171.84 | **LOC:** 199 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 9.796; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.0%), Complexity Load (formerly Cognitive Load) (56.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_dump_request_data` **(Stateful Encapsulated Methods)** (Impact: 14.9)
  * `dump_response` **(Many-Argument Workhorses)** (Impact: 8.8)
  * `_dump_response_data` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `_coerce_to_bytes` **(Stateful Encapsulated Methods)** (Impact: 5.9)
  * `_build_request_path` **(Stateful Encapsulated Methods)** (Impact: 5.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 109
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 45`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 4`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.796
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.012658
  * `Imports (Out-Degree: 0):` collections, requests
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `requests-toolbelt-1.0.0/tests/threaded/test_pool.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.241)
- **Top Global Matches:** file_cluster_12: 8.241, file_cluster_7: 9.715, file_cluster_5: 10.381
- **Magnitude:** 169.02 | **LOC:** 235 | **CtrlFlow:** 11.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 7.633; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.5%), Complexity Load (formerly Cognitive Load) (15.3%), Connectivity (formerly Api Exposure) (7.5%)
- **Documentation Coverage:** 22.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_from_urls_constructs_get_requests_with_kwargs` **(Defensive Guards)** (Impact: 6.7)
    * *Intent:* """Ensure a Queue is properly populated from an iterable of urls."""
  * `test_from_exceptions_populates_a_queue` **(Defensive Guards)** (Impact: 6.5)
    * *Intent:* """Ensure a Queue is properly populated from exceptions."""
  * `test_lists_are_correctly_returned` **(Stateful Encapsulated Methods)** (Impact: 5.4)
    * *Intent:* """Ensure that exceptions and responses return correct lists."""
  * `test_get_response_returns_thread_response` **(Stateful Encapsulated Methods)** (Impact: 5.1)
    * *Intent:* """Ensure that a ThreadResponse is made when there's data."""
  * `test_get_exception_returns_thread_exception` **(Stateful Encapsulated Methods)** (Impact: 5.1)
    * *Intent:* """Ensure that a ThreadException is made when there's data."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 82
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 88`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 50`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 16`, Test Assertions `test: 36`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.633
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Queue, mock, pytest, queue, requests_toolbelt.threaded, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-toolbelt-1.0.0/tests/test_dump.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.782)
- **Top Global Matches:** file_cluster_15: 6.782, file_cluster_12: 7.012, file_cluster_13: 7.691
- **Magnitude:** 155.2 | **LOC:** 406 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 7.633; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.6%), Connectivity (formerly Api Exposure) (11.3%), Complexity Load (formerly Cognitive Load) (9.3%)
- **Documentation Coverage:** 20.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `configure_response` **(Parameter Forwarders)** (Impact: 5.2)
  * `configure_request` **(Parameter Forwarders)** (Impact: 5.2)
  * `configure_httpresponse` **(Parameter Forwarders)** (Impact: 5.2)
  * `test_dump_response_data` **(Defensive Guards)** (Impact: 2.6)
    * *Intent:* """Build up the response data into a bytearray."""
  * `test_dump_response_data_with_older_http_version` **(Defensive Guards)** (Impact: 2.6)
    * *Intent:* """Build up the response data into a bytearray."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 61`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 29`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 28`, Test Assertions `test: 28`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.633
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .get_betamax, mock, pytest, requests, requests_toolbelt._compat, requests_toolbelt.utils, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-toolbelt-1.0.0/requests_toolbelt/threaded/pool.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.173)
- **Top Global Matches:** file_cluster_15: 6.173, file_cluster_16: 6.266, file_cluster_11: 8.508
- **Magnitude:** 153.5 | **LOC:** 212 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 15.501; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (93.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.9%)
- **Documentation Coverage:** 30.4348% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 19.5)
  * `from_urls` **(Many-Argument Workhorses)** (Impact: 7.9)
    * *Intent:* """Create a :class:`~Pool` from an iterable of URLs. :param urls: Iterable that returns URLs with wh...
  * `__getattr__` **(Compute Cores)** (Impact: 5.6)
    * *Intent:* """Proxy attribute accesses to the proxied object."""
  * `from_exceptions` **(Many-Argument Workhorses)** (Impact: 5.0)
  * `exceptions` **(Compute Cores)** (Impact: 4.7)
    * *Intent:* """Iterate over all the exceptions in the pool. :returns: Generator of :class:`~ThreadException` """
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 18 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 67
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 31`
* *Architecture:* Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 11`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.501
  * `Betweenness (structural):` 0.000406 | `Closeness (structural):` 0.028481
  * `Imports (Out-Degree: 2):` .._compat, .thread, multiprocessing, requests
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `requests-toolbelt-1.0.0/tests/test_downloadutils.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.164)
- **Top Global Matches:** file_cluster_11: 7.164, file_cluster_15: 7.838, file_cluster_12: 7.944
- **Magnitude:** 143.88 | **LOC:** 224 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 7.633; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (25.2%), Connectivity (formerly Api Exposure) (10.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_tee_to_bytearray` **(Defensive Guards)** (Impact: 3.3)
  * `test_tee_to_file` **(Defensive Guards)** (Impact: 3.2)
  * `streamed_response` **(Annotated & Test Methods)** (Impact: 3.1)
  * `test_tee` **(Defensive Guards)** (Impact: 3.1)
  * `test_stream_response_to_existing_file` **(Defensive Guards)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 87
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 67`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 17`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 1`, Test Assertions `test: 19`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.633
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .get_betamax, io, mock, os, os.path, pytest, requests, requests_toolbelt.downloadutils...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-toolbelt-1.0.0/requests_toolbelt/adapters/x509.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.733)
- **Top Global Matches:** file_cluster_15: 6.733, file_cluster_16: 6.822, file_cluster_9: 8.966
- **Magnitude:** 126.84 | **LOC:** 197 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 9.796; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Defensive Guards)** (Impact: 15.4)
  * `create_ssl_context` **(Many-Argument Workhorses)** (Impact: 15.3)
  * `_import_pyopensslcontext` **(Stateful Encapsulated Methods)** (Impact: 4.9)
  * `check_cert_dates` **(Compute Cores)** (Impact: 4.7)
    * *Intent:* """Verify that the supplied client cert is not invalid."""
  * `init_poolmanager` **(Parameter Forwarders)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 67
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 27`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.796
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.012658
  * `Imports (Out-Degree: 1):` ..exceptions, OpenSSL.crypto, PyOpenSSLContext, _ssl, cryptography, cryptography.hazmat.backends, cryptography.hazmat.primitives.serialization, datetime...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `requests-toolbelt-1.0.0/requests_toolbelt/multipart/decoder.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.789)
- **Top Global Matches:** file_cluster_12: 6.789, file_cluster_16: 7.405, file_cluster_15: 7.93
- **Magnitude:** 117.22 | **LOC:** 157 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 14.829; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 86.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parse_body` **(Stateful Encapsulated Methods)** (Impact: 11.1)
  * `__init__` **(Compute Cores)** (Impact: 8.7)
  * `_find_boundary` **(Stateful Encapsulated Methods)** (Impact: 7.8)
  * `test_part` **(Compute Cores)** (Impact: 5.9)
  * `_header_parser` **(Stateful Encapsulated Methods)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 23`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 4`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.829
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.028933
  * `Imports (Out-Degree: 1):` .encoder, email.parser, requests.structures, sys
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `requests-toolbelt-1.0.0/tests/test_multipart_decoder.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.402)
- **Top Global Matches:** file_cluster_15: 6.402, file_cluster_13: 7.654, file_cluster_11: 8.043
- **Magnitude:** 106.3 | **LOC:** 194 | **CtrlFlow:** 3.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 7.633; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.7%), Complexity Load (formerly Cognitive Load) (19.3%), Connectivity (formerly Api Exposure) (11.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bodypart_bytes_from_headers_and_values` **(Compute Cores)** (Impact: 6.6)
  * `u` **(Annotated & Test Methods)** (Impact: 4.5)
  * `test_header_of_parts` **(Defensive Guards)** (Impact: 3.4)
  * `test_content_of_parts` **(Defensive Guards)** (Impact: 3.1)
  * `test_from_response` **(Defensive Guards)** (Impact: 2.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 29`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* File & Network I/O `io: 20`, Public / Exported Surface `api: 21`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Test Assertions `test: 21`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.633
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` io, mock, pytest, requests, requests_toolbelt.multipart.decoder, requests_toolbelt.multipart.encoder, sys, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-toolbelt-1.0.0/requests_toolbelt/auth/guess.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.409)
- **Top Global Matches:** file_cluster_12: 6.409, file_cluster_7: 8.401, file_cluster_15: 9.443
- **Magnitude:** 104.16 | **LOC:** 147 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 12.543; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (59.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (44.4%)
- **Documentation Coverage:** 86.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_handle_basic_auth_401` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `_handle_basic_auth_407` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `_handle_digest_auth_401` **(Stateful Encapsulated Methods)** (Impact: 6.9)
  * `handle_401` **(Compute Cores)** (Impact: 6.5)
    * *Intent:* """Resends a request with auth headers, if needed."""
  * `handle_407` **(Compute Cores)** (Impact: 6.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 29`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.543
  * `Betweenness (structural):` 0.000974 | `Closeness (structural):` 0.028481
  * `Imports (Out-Degree: 2):` ._digest_auth_compat, .http_proxy_digest, requests
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `requests-toolbelt-1.0.0/requests_toolbelt/downloadutils/stream.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.868)
- **Top Global Matches:** file_cluster_9: 6.868, file_cluster_16: 9.11, file_cluster_15: 9.885
- **Magnitude:** 89.86 | **LOC:** 177 | **CtrlFlow:** 31.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 9.255; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (79.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (44.0%)
- **Documentation Coverage:** 14.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `stream_response_to_file` **(Many-Argument Workhorses)** (Impact: 19.4)
    * *Intent:* """Stream a response body to the specified file. Either use the ``path`` provided or use the name pr...
  * `get_download_file_path` **(Compute Cores)** (Impact: 15.9)
    * *Intent:* """ Given a response and a path, return a file path for a download. If a ``path`` parameter is a dir...
  * `_get_filename` **(Encapsulated Accessors)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 17`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.255
  * `Betweenness (structural):` 0.000162 | `Closeness (structural):` 0.012658
  * `Imports (Out-Degree: 1):` ..exceptions, os.path, re
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `requests-toolbelt-1.0.0/requests_toolbelt/auth/http_proxy_digest.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.024)
- **Top Global Matches:** file_cluster_15: 7.024, file_cluster_16: 7.654, file_cluster_13: 7.976
- **Magnitude:** 83.9 | **LOC:** 104 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 19.452; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (45.7%)
- **Documentation Coverage:** 86.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_407` **(Many-Argument Workhorses)** (Impact: 22.2)
    * *Intent:* """Handle HTTP 407 only once, otherwise give up :param r: current response :returns: responses, alon...
  * `stale_rejects` **(Encapsulated Accessors)** (Impact: 5.5)
  * `__call__` **(Parameter Forwarders)** (Impact: 3.9)
  * `stale_rejects` **(Annotated & Test Methods)** (Impact: 3.1)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 15`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 7`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.452
  * `Betweenness (structural):` 0.000162 | `Closeness (structural):` 0.035162
  * `Imports (Out-Degree: 1):` ._digest_auth_compat, re, requests
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `requests-toolbelt-1.0.0/tests/test_streaming_iterator.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.983)
- **Top Global Matches:** file_cluster_13: 6.983, file_cluster_15: 7.662, file_cluster_11: 8.518
- **Magnitude:** 79.1 | **LOC:** 69 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.633; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (65.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (25.5%), Connectivity (formerly Api Exposure) (11.3%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_returns_the_amount_requested` **(Defensive Guards)** (Impact: 4.8)
  * `test_returns_all_of_the_bytes` **(Defensive Guards)** (Impact: 4.7)
  * `setup` **(Annotated & Test Methods)** (Impact: 3.7)
  * `get_iterable` **(Annotated & Test Methods)** (Impact: 3.4)
    * *Intent:* ''' When this fixture is used, the test is run twice -- once with the iterable being a file-like obj...
  * `test_read_returns_empty_string_after_exhausting_the_iterator` **(Defensive Guards)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 16`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 10`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.633
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` io, pytest, requests_toolbelt.streaming_iterator
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-toolbelt-1.0.0/requests_toolbelt/utils/user_agent.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.284)
- **Top Global Matches:** file_cluster_12: 6.284, file_cluster_16: 7.591, file_cluster_15: 7.942
- **Magnitude:** 75.26 | **LOC:** 144 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 15.787; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (46.5%)
- **Documentation Coverage:** 18.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_implementation_tuple` **(I/O & Config Routines)** (Impact: 8.6)
    * *Intent:* """Return the tuple of interpreter name and version. Returns a string that provides both the name an...
  * `include_extras` **(Compute Cores)** (Impact: 5.7)
    * *Intent:* """Include extra portions of the User-Agent. :param list extras: list of tuples of extra-name and ex...
  * `user_agent` **(Many-Argument Workhorses)** (Impact: 5.1)
    * *Intent:* """Return an internet-friendly user_agent string. The majority of this code has been wilfully stolen...
  * `build` **(Parameter Forwarders)** (Impact: 3.3)
    * *Intent:* """Finalize the User-Agent string. :returns: Formatted User-Agent string. :rtype: str """
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 2.5)
    * *Intent:* """Initialize our builder with the name and version of our user agent. :param str name: Name of our ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 17`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 8`, Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 15.787
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.028481
  * `Imports (Out-Degree: 0):` collections, platform, sys
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `requests-toolbelt-1.0.0/tests/threaded/test_thread.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.486)
- **Top Global Matches:** file_cluster_16: 7.486, file_cluster_15: 7.611, file_cluster_11: 8.609
- **Magnitude:** 69.0 | **LOC:** 138 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 7.633; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.1%), Complexity Load (formerly Cognitive Load) (22.8%)
- **Documentation Coverage:** 20.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_initialize_a_session_thread` **(Stateful Encapsulated Methods)** (Impact: 5.2)
  * `test_handle_invalid_request` **(Stateful Encapsulated Methods)** (Impact: 2.8)
    * *Intent:* """Test that exceptions from requests are added to the right queue."""
  * `test_handle_valid_request` **(Defensive Guards)** (Impact: 2.6)
    * *Intent:* """Test that a response is added to the right queue."""
  * `_make_mocks` **(Encapsulated Accessors)** (Impact: 2.1)
  * `test_thread_initialization` **(Defensive Guards)** (Impact: 2.1)
    * *Intent:* """Test the way a SessionThread is initialized. We want to ensure that we creat a thread with a name...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 21`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 8`, Test Assertions `test: 12`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.633
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Queue, mock, queue, requests.exceptions, requests_toolbelt.threaded, threading, unittest, uuid
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-toolbelt-1.0.0/requests_toolbelt/streaming_iterator.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.507)
- **Top Global Matches:** file_cluster_16: 6.507, file_cluster_15: 7.459, file_cluster_11: 8.495
- **Magnitude:** 68.32 | **LOC:** 117 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 15.787; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.7%), Debt Markers (formerly Tech Debt) (62.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 10.1)
    * *Intent:* #: The expected size of the upload self.size = int(size) if self.size < 0: raise ValueError( 'The si...
  * `_load_bytes` **(Stateful Encapsulated Methods)** (Impact: 5.6)
  * `read` **(Type Conversions)** (Impact: 3.8)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 2.5)
    * *Intent:* #: The iterator used to generate the upload data self.iterator = iterator #: Encoding the iterator i...
  * `read` **(Parameter Forwarders)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 15`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.787
  * `Betweenness (structural):` 0.000527 | `Closeness (structural):` 0.028481
  * `Imports (Out-Degree: 1):` .multipart.encoder, requests.utils
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `requests-toolbelt-1.0.0/tests/test_user_agent.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.72)
- **Top Global Matches:** file_cluster_13: 6.72, file_cluster_15: 8.304, file_cluster_11: 8.723
- **Magnitude:** 60.92 | **LOC:** 109 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 7.633; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (33.2%), Connectivity (formerly Api Exposure) (12.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_cpython_implementation` **(Annotated & Test Methods)** (Impact: 2.2)
  * `test_pypy_implementation_final` **(Annotated & Test Methods)** (Impact: 2.2)
  * `test_pypy_implementation_non_final` **(Annotated & Test Methods)** (Impact: 2.2)
  * `test_include_implementation` **(Annotated & Test Methods)** (Impact: 2.0)
  * `test_include_system` **(Annotated & Test Methods)** (Impact: 2.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 21`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 1`, Test Assertions `test: 30`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.633
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` mock, pytest, requests_toolbelt.utils, sys, unittest, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-toolbelt-1.0.0/requests_toolbelt/adapters/socket_options.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.397)
- **Top Global Matches:** file_cluster_12: 6.397, file_cluster_15: 7.142, file_cluster_16: 9.013
- **Magnitude:** 60.82 | **LOC:** 130 | **CtrlFlow:** 13.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 10.877; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (45.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Compute Cores)** (Impact: 10.2)
  * `init_poolmanager` **(Many-Argument Workhorses)** (Impact: 7.4)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 19`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.877
  * `Betweenness (structural):` 0.000162 | `Closeness (structural):` 0.012658
  * `Imports (Out-Degree: 2):` .._compat, ..exceptions, requests, socket, sys, warnings
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `requests-toolbelt-1.0.0/requests_toolbelt/utils/formdata.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.293)
- **Top Global Matches:** file_cluster_12: 7.293, file_cluster_7: 8.583, file_cluster_5: 9.452
- **Magnitude:** 57.88 | **LOC:** 109 | **CtrlFlow:** 34.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 14.122; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (65.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (43.5%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `urlencode` **(Many-Argument Workhorses)** (Impact: 13.8)
    * *Intent:* """Handle nested form-data queries and serialize them appropriately. There are times when a website ...
  * `_expand_query_values` **(Stateful Encapsulated Methods)** (Impact: 7.6)
  * `_to_kv_list` **(Encapsulated Accessors)** (Impact: 3.0)
  * `_is_two_tuple` **(Encapsulated Accessors)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.122
  * `Betweenness (structural):` 0.000162 | `Closeness (structural):` 0.012658
  * `Imports (Out-Degree: 1):` .._compat
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `requests-toolbelt-1.0.0/requests_toolbelt/auth/handler.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.576)
- **Top Global Matches:** file_cluster_12: 6.576, file_cluster_7: 8.645, file_cluster_15: 9.021
- **Magnitude:** 54.08 | **LOC:** 143 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 14.122; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (36.9%)
- **Documentation Coverage:** 62.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_strategy` **(Many-Argument Workhorses)** (Impact: 5.0)
    * *Intent:* """Add a new domain and authentication strategy. :param str domain: The domain you wish to match aga...
  * `remove_strategy` **(Compute Cores)** (Impact: 4.3)
    * *Intent:* """Remove the domain and strategy from the collection of strategies. :param str domain: The domain y...
  * `_make_uniform` **(Encapsulated Accessors)** (Impact: 3.1)
  * `get_strategy_for` **(Parameter Forwarders)** (Impact: 2.6)
    * *Intent:* """Retrieve the authentication strategy for a specified URL. :param str url: The full URL you will b...
  * `__init__` **(Type Conversions)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 14.122
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.012658
  * `Imports (Out-Degree: 0):` requests.auth, requests.compat
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `requests-toolbelt-1.0.0/tests/test_proxy_digest_auth.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.423)
- **Top Global Matches:** file_cluster_15: 6.423, file_cluster_11: 7.62, file_cluster_2: 7.802
- **Magnitude:** 53.62 | **LOC:** 116 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 7.633; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.8%), Complexity Load (formerly Cognitive Load) (12.5%), Connectivity (formerly Api Exposure) (9.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_digest_challenge` **(Defensive Guards)** (Impact: 2.6)
    * *Intent:* """Test a response with a digest auth challenge causes a new request. This ensures that the auth cla...
  * `test_with_existing_nonce` **(Defensive Guards)** (Impact: 2.2)
    * *Intent:* """Test if it will generate Proxy-Auth header when nonce present. Digest authentication's correctnes...
  * `test_ntlm_challenge` **(Defensive Guards)** (Impact: 2.1)
    * *Intent:* """Test a response without a Digest auth challenge is left alone."""
  * `send` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* """Mock out the send method."""
  * `make_response` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* """Make a response for us based on the request."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 28`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 9`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 10`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.633
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` mock, requests, requests_toolbelt.auth, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-toolbelt-1.0.0/tests/test_multipart_monitor.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.307)
- **Top Global Matches:** file_cluster_15: 7.307, file_cluster_11: 8.384, file_cluster_13: 8.791
- **Magnitude:** 51.02 | **LOC:** 66 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.633; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (44.1%), Guard Balance (formerly Safety Score) (36.9%), Connectivity (formerly Api Exposure) (11.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_callback` **(Type Conversions)** (Impact: 3.2)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.9)
  * `__call__` **(Defensive Guards)** (Impact: 1.9)
  * `test_from_fields` **(Defensive Guards)** (Impact: 1.8)
  * `setUp` **(Parameter Forwarders)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 15`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 11`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Test Assertions `test: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.633
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` math, requests_toolbelt.multipart.encoder, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `requests-toolbelt-1.0.0/tests/test_socket_options_adapter.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.259)
- **Top Global Matches:** file_cluster_13: 6.259, file_cluster_15: 8.095, file_cluster_2: 8.387
- **Magnitude:** 47.24 | **LOC:** 130 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 7.633; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.0%), Complexity Load (formerly Cognitive Load) (8.6%), Connectivity (formerly Api Exposure) (8.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_keepidle` **(Compute Cores)** (Impact: 4.8)
    * *Intent:* """A context manager to set TCP_KEEPALIVE on socket always."""
  * `remove_keepidle` **(Annotated & Test Methods)** (Impact: 3.5)
    * *Intent:* """A context manager to remove TCP_KEEPIDLE from socket."""
  * `test_keep_alive_on_newer_requests_with_idle` **(Annotated & Test Methods)** (Impact: 2.5)
    * *Intent:* """Show that options are generated correctly from kwargs with KEEPIDLE."""
  * `test_keep_alive_on_newer_requests_no_idle` **(Annotated & Test Methods)** (Impact: 2.4)
    * *Intent:* """Show that options are generated correctly from kwargs."""
  * `test_options_passing_on_newer_requests` **(Annotated & Test Methods)** (Impact: 2.1)
    * *Intent:* """Show that options are passed for a new enough version of requests."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 12`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 7`, Test Assertions `test: 16`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.633
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` contextlib, mock, platform, pytest, requests, requests_toolbelt._compat, requests_toolbelt.adapters, socket...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `requests-toolbelt-1.0.0/requests_toolbelt/multipart/encoder.py` (PYTHON) | Magnitude: 393.64 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 246), Structural Keywords (return/def/void/export) (structural_boundaries: 104), State Mutation (state_mutation: 87), Variable Declarations (core_var_decl: 58)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `requests-toolbelt-1.0.0/requests_toolbelt/adapters/x509.py` (PYTHON) | Magnitude: 126.84 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 40), State Mutation (state_mutation: 27), Variable Declarations (core_var_decl: 21)
- `requests-toolbelt-1.0.0/requests_toolbelt/threaded/pool.py` (PYTHON) | Magnitude: 153.5 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 85), Structural Keywords (return/def/void/export) (structural_boundaries: 35), State Mutation (state_mutation: 31), Variable Declarations (core_var_decl: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `requests-toolbelt-1.0.0/tests/threaded/test_thread.py` (PYTHON) | Magnitude: 69.0 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Variable Declarations (core_var_decl: 25), State Mutation (state_mutation: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `requests-toolbelt-1.0.0/tests/test_auth_handler.py` (PYTHON) | Magnitude: 28.0 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 21), State Mutation (state_mutation: 15), Variable Declarations (core_var_decl: 14)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `requests-toolbelt-1.0.0/requests_toolbelt/__init__.py` -> **Severity: 0.162** (Bridge: 0.0016 * Flux: 99.9986%)
- `requests-toolbelt-1.0.0/requests_toolbelt/multipart/encoder.py` -> **Severity: 0.122** (Bridge: 0.0012 * Flux: 100.0%)
- `requests-toolbelt-1.0.0/requests_toolbelt/auth/guess.py` -> **Severity: 0.097** (Bridge: 0.001 * Flux: 100.0%)
- `requests-toolbelt-1.0.0/requests_toolbelt/streaming_iterator.py` -> **Severity: 0.053** (Bridge: 0.0005 * Flux: 100.0%)
- `requests-toolbelt-1.0.0/requests_toolbelt/multipart/__init__.py` -> **Severity: 0.044** (Bridge: 0.0005 * Flux: 83.2018%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `requests-toolbelt-1.0.0/requests_toolbelt/_compat.py` -> **Severity: 14.922** (Embedded: 0.2373 * Error Risk: 62.8721%)
- `requests-toolbelt-1.0.0/requests_toolbelt/multipart/encoder.py` -> **Severity: 6.69** (Embedded: 0.0904 * Error Risk: 73.9871%)
- `requests-toolbelt-1.0.0/requests_toolbelt/auth/_digest_auth_compat.py` -> **Severity: 2.486** (Embedded: 0.0414 * Error Risk: 60.006%)
- `requests-toolbelt-1.0.0/requests_toolbelt/auth/http_proxy_digest.py` -> **Severity: 2.261** (Embedded: 0.0352 * Error Risk: 64.296%)
- `requests-toolbelt-1.0.0/requests_toolbelt/multipart/decoder.py` -> **Severity: 2.156** (Embedded: 0.0289 * Error Risk: 74.5218%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `requests-toolbelt-1.0.0/requests_toolbelt/_compat.py` -> **Severity: 10117.25** (Blast Radius: 155.65 * Doc Risk: 65.0%)
- `requests-toolbelt-1.0.0/tests/__init__.py` -> **Severity: 3088.3** (Blast Radius: 30.883 * Doc Risk: 100.0%)
- `requests-toolbelt-1.0.0/requests_toolbelt/auth/_digest_auth_compat.py` -> **Severity: 2950.0** (Blast Radius: 29.5 * Doc Risk: 100.0%)
- `requests-toolbelt-1.0.0/requests_toolbelt/multipart/encoder.py` -> **Severity: 2741.593** (Blast Radius: 51.127 * Doc Risk: 53.6232%)
- `requests-toolbelt-1.0.0/requests_toolbelt/adapters/source.py` -> **Severity: 1807.4** (Blast Radius: 18.074 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1212 call pairs -- scoped 34.8%, unique 0.0%, ambiguous 9.3%, external 55.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1212 | 34.8% | 0.0% | 9.3% | 55.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 50 source files by call graph, 0 headers by include count, 30 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `requests-toolbelt-1.0.0/requests_toolbelt/_compat.py` | 15 | 19 | 43 |
| `requests-toolbelt-1.0.0/requests_toolbelt/multipart/encoder.py` | 13 | 52 | 84 |
| `requests-toolbelt-1.0.0/requests_toolbelt/threaded/thread.py` | 12 | 21 | 55 |
| `requests-toolbelt-1.0.0/requests_toolbelt/sessions.py` | 5 | 12 | 12 |
| `requests-toolbelt-1.0.0/requests_toolbelt/auth/http_proxy_digest.py` | 2 | 3 | 4 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| requests | 36 | 43 | 0 |
| pytest | 15 | 15 | 0 |
| mock | 12 | 12 | 0 |
| Queue | 3 | 3 | 0 |
| OpenSSL | 2 | 2 | 0 |
| betamax | 2 | 2 | 0 |
| cryptography | 2 | 5 | 0 |
| urllib3 | 2 | 4 | 0 |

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
