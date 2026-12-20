# ARCHITECTURAL_BRIEF: urllib3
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
- **Scope:** 91 analyzed artifact(s), 23045 LOC.
- **Load-bearing artifact:** `urllib3-2.6.3/src/urllib3/exceptions.py` -- 38 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `urllib3-2.6.3/test/with_dummyserver/test_socketlevel.py` -- pulls in 36 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `urllib3-2.6.3/test/with_dummyserver/test_socketlevel.py` at magnitude 1797.14 (structural weight, not risk).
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
| Total Artifacts | 125 |
| Analyzed Artifacts (Scanned) | 91 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 34 |
| Total LOC | 23045 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 72.8% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2568 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1323 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 23.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.2978 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 6 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 81 | 22449 | 89.0% |
| XML | 4 | 4 | 4.4% |
| PLAINTEXT | 1 | 0 | 1.1% |
| MARKDOWN | 1 | 0 | 1.1% |
| MAKEFILE | 1 | 105 | 1.1% |
| BATCH | 1 | 148 | 1.1% |
| JAVASCRIPT | 1 | 92 | 1.1% |
| HTML | 1 | 247 | 1.1% |

## 4.1 SOURCE ENCODINGS
All 91 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 38%, Large Core Modules (3) 24%, Data / Markup / Trivial 13%, Parameter Forwarders Files 7%, Declarative / Non-Code 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 87 | 95.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 2.2% |
| Static: Minified & Vendor Opaque Mass | 2 | 2.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 34*

**Composition by Extension & Reason:**
- `.rst`: 22x Excluded (Unsupported Extension: '.rst')
- `.png`: 4x Excluded (Explicitly Denied Extension: '.png')
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.pem`: 2x Excluded (Unsupported Extension: '.pem')
- `.crt`: 1x Excluded (Unsupported Extension: '.crt')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 29.8 | 24.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.5 | 50.7 | 54.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 97.6 | 5.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 10.0 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 97.3 | 27.9 | 22.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 11.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 42.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 9.8 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 48.9 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 67.8 | 85.7 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 332 | 45 | 8 | `urllib3-2.6.3/test/with_dummyserver/test_socketlevel.py` |
| cleanup | 1162 | 55 | 33 | `urllib3-2.6.3/test/with_dummyserver/test_socketlevel.py` |
| guards | 2641 | 69 | 84 | `urllib3-2.6.3/test/test_response.py` |
| danger | 915 | 68 | 25 | `urllib3-2.6.3/test/contrib/emscripten/test_emscripten.py` |
| concurrency | 344 | 33 | 9 | `urllib3-2.6.3/dummyserver/app.py` |
| connectivity | 1765 | 77 | 49 | `urllib3-2.6.3/test/with_dummyserver/test_socketlevel.py` |
| io | 222 | 37 | 6 | `urllib3-2.6.3/test/test_response.py` |
| crypto | 41 | 24 | 1 | `urllib3-2.6.3/src/urllib3/contrib/pyopenssl.py` |
| ipc | 14 | 13 | 1 | `urllib3-2.6.3/docs/conf.py` |
| time | 38 | 12 | 1 | `urllib3-2.6.3/test/with_dummyserver/test_connectionpool.py` |
| serialization | 5 | 4 | 0 | `urllib3-2.6.3/test/test_exceptions.py` |
| regex | 37 | 7 | 0 | `urllib3-2.6.3/src/urllib3/util/url.py` |
| events | 129 | 20 | 2 | `urllib3-2.6.3/test/with_dummyserver/test_socketlevel.py` |
| tests | 1910 | 35 | 65 | `urllib3-2.6.3/test/test_response.py` |
| docs | 416 | 58 | 12 | `urllib3-2.6.3/src/urllib3/exceptions.py` |
| debt | 138 | 29 | 3 | `urllib3-2.6.3/docs/Makefile` |
| mutation | 10046 | 79 | 291 | `urllib3-2.6.3/test/test_response.py` |
| dead_code | 494 | 27 | 20 | `urllib3-2.6.3/test/with_dummyserver/test_connectionpool.py` |
| credential | 2 | 1 | 0 | `urllib3-2.6.3/src/urllib3/util/url.py` |
| threat | 17 | 3 | 0 | `urllib3-2.6.3/test/with_dummyserver/test_chunked_transfer.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 1 | 1 | 0 | `urllib3-2.6.3/test/contrib/emscripten/templates/pyodide-console.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.2**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.75**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `urllib3-2.6.3/test/test_response.py` (Hits: 60)
- `urllib3-2.6.3/test/with_dummyserver/test_socketlevel.py` (Hits: 19)
- `urllib3-2.6.3/test/test_ssltransport.py` (Hits: 16)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **exceptions.py** (`urllib3-2.6.3/src/urllib3/exceptions.py`) — 38 inbound connections
2. **connectionpool.py** (`urllib3-2.6.3/src/urllib3/connectionpool.py`) — 23 inbound connections
3. **connection.py** (`urllib3-2.6.3/src/urllib3/connection.py`) — 22 inbound connections
4. **response.py** (`urllib3-2.6.3/src/urllib3/response.py`) — 22 inbound connections
5. **retry.py** (`urllib3-2.6.3/src/urllib3/util/retry.py`) — 16 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_socketlevel.py** (`urllib3-2.6.3/test/with_dummyserver/test_socketlevel.py`) — 36 outbound dependencies
2. **test_https.py** (`urllib3-2.6.3/test/with_dummyserver/test_https.py`) — 29 outbound dependencies
3. **connection.py** (`urllib3-2.6.3/src/urllib3/connection.py`) — 28 outbound dependencies
4. **test_util.py** (`urllib3-2.6.3/test/test_util.py`) — 28 outbound dependencies
5. **test_connectionpool.py** (`urllib3-2.6.3/test/with_dummyserver/test_connectionpool.py`) — 27 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `urlopen` **(Many-Argument Workhorses)** (@ `urllib3-2.6.3/src/urllib3/connectionpool.py`) -> Impact: **138.0** | LOC: 369
- `_ssl_wrap_socket_and_match_hostname` **(Many-Argument Workhorses)** (@ `urllib3-2.6.3/src/urllib3/connection.py`) -> Impact: **109.2** | LOC: 123
- `increment` **(Many-Argument Workhorses)** (@ `urllib3-2.6.3/src/urllib3/util/retry.py`) -> Impact: **78.3** | LOC: 96
- `request` **(Many-Argument Workhorses)** (@ `urllib3-2.6.3/src/urllib3/connection.py`) -> Impact: **74.4** | LOC: 96
  * *Intent:* # `request` method's signature intentionally violates LSP. # urllib3's API is different from `http.client.HTTPConnection` and the subclassing is only ...
- `create_urllib3_context` **(Many-Argument Workhorses)** (@ `urllib3-2.6.3/src/urllib3/util/ssl_.py`) -> Impact: **66.9** | LOC: 150
- `ssl_wrap_socket` **(Many-Argument Workhorses)** (@ `urllib3-2.6.3/src/urllib3/util/ssl_.py`) -> Impact: **52.2** | LOC: 72
- `read` **(Many-Argument Workhorses)** (@ `urllib3-2.6.3/src/urllib3/response.py`) -> Impact: **51.7** | LOC: 95
- `_make_request` **(Many-Argument Workhorses)** (@ `urllib3-2.6.3/src/urllib3/connectionpool.py`) -> Impact: **46.4** | LOC: 180
- `match_hostname` **(Many-Argument Workhorses)** (@ `urllib3-2.6.3/src/urllib3/util/ssl_match_hostname.py`) -> Impact: **45.2** | LOC: 65
- `read_chunked` **(Many-Argument Workhorses)** (@ `urllib3-2.6.3/src/urllib3/response.py`) -> Impact: **44.1** | LOC: 83

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `urllib3-2.6.3/test` | 22 | 4074.36 | 14.44% | 0.0% |
| `urllib3-2.6.3/src/urllib3` | 12 | 4000.6 | 38.87% | 14.56% |
| `urllib3-2.6.3/test/with_dummyserver` | 9 | 3975.14 | 16.21% | 0.0% |
| `urllib3-2.6.3/src/urllib3/util` | 13 | 2083.24 | 37.54% | 7.02% |
| `urllib3-2.6.3/dummyserver` | 6 | 1492.88 | 68.29% | 7.4% |
| `urllib3-2.6.3/src/urllib3/http2` | 3 | 403.76 | 57.16% | 12.03% |
| `urllib3-2.6.3/docs` | 3 | 90.82 | 17.58% | 0.0% |
| `urllib3-2.6.3/docs/_static` | 3 | 12.52 | 0.0% | 0.0% |
| `urllib3-2.6.3/docs/images` | 1 | 10.52 | 0.0% | 0.0% |
| `urllib3-2.6.3/src/urllib3/contrib/emscripten` | 6 | 9.67 | 53.25% | 16.26% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `urllib3-2.6.3/src/urllib3/contrib/emscripten/fetch.py` -> **97.5834%** Exposure
- `urllib3-2.6.3/src/urllib3/exceptions.py` -> **96.0443%** Exposure
- `urllib3-2.6.3/src/urllib3/util/response.py` -> **62.2459%** Exposure
- `urllib3-2.6.3/src/urllib3/response.py` -> **37.8992%** Exposure
- `urllib3-2.6.3/dummyserver/testcase.py` -> **33.0066%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `urllib3-2.6.3/dummyserver/app.py` -> **100.0%** Exposure
- `urllib3-2.6.3/dummyserver/hypercornserver.py` -> **100.0%** Exposure
- `urllib3-2.6.3/dummyserver/socketserver.py` -> **100.0%** Exposure
- `urllib3-2.6.3/src/urllib3/_collections.py` -> **100.0%** Exposure
- `urllib3-2.6.3/src/urllib3/contrib/emscripten/fetch.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `urllib3-2.6.3/test/with_dummyserver/test_connectionpool.py` -> **86** Orphaned Functions | **0** Duplicates
- `urllib3-2.6.3/test/test_collections.py` -> **50** Orphaned Functions | **0** Duplicates
- `urllib3-2.6.3/test/contrib/emscripten/test_emscripten.py` -> **41** Orphaned Functions | **3** Duplicates
- `urllib3-2.6.3/test/with_dummyserver/test_proxy_poolmanager.py` -> **43** Orphaned Functions | **0** Duplicates
- `urllib3-2.6.3/test/with_dummyserver/test_poolmanager.py` -> **40** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `725` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `urllib3-2.6.3/test/with_dummyserver/test_socketlevel.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.026)
- **Top Global Matches:** file_cluster_12: 7.026, file_cluster_15: 7.81, file_cluster_16: 8.761
- **Magnitude:** 1797.14 | **LOC:** 2762 | **CtrlFlow:** 5.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **36**; blast radius 3.826; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (69.8%), Guard Balance (formerly Safety Score) (58.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (30.3%)
- **Documentation Coverage:** 93.871% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `original_ssl_wrap_socket` **(Many-Argument Workhorses)** (Impact: 28.0)
  * `test_chunked_not_specified` **(Defensive Guards)** (Impact: 25.6)
  * `test_chunked_specified` **(Defensive Guards)** (Impact: 23.3)
  * `_test_broken_header_parsing` **(Stateful Encapsulated Methods)** (Impact: 15.4)
  * `test_multipart_assert_header_parsing_no_defects` **(Defensive Guards)** (Impact: 15.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 200 instances
* *Async & Concurrency (weighted view):* 32
* *State Mutation (weighted view):* 807
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 118`, Structural Keywords (return/def/void/export) `structural_boundaries: 624`, Calls & Signatures With Arguments `args: 162`, Function Declarations `func_start: 160`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 407`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 22`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 170`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 172`, Documentation Blocks `doc: 13`, Test Assertions `test: 140`, Resource Cleanup (close/free/dispose) `cleanup: 208`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.826
  * `Betweenness (structural):` 0.001484 | `Closeness (structural):` 0.011111
  * `Imports (Out-Degree: 16):` ..LogRecorder, __future__, _typeshed, collections, contextlib, dummyserver.socketserver, dummyserver.testcase, errno...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `urllib3-2.6.3/test/test_response.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.12)
- **Top Global Matches:** file_cluster_12: 7.12, file_cluster_5: 8.292, file_cluster_7: 9.091
- **Magnitude:** 1326.68 | **LOC:** 1996 | **CtrlFlow:** 5.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **20**; blast radius 3.523; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (70.1%), Guard Balance (formerly Safety Score) (54.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.1%)
- **Documentation Coverage:** 98.8848% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pop_current_chunk` **(Defensive Guards)** (Impact: 19.4)
  * `test_memory_usage_decode_with_max_length` **(Many-Argument Workhorses)** (Impact: 15.1)
    * *Intent:* # We set the 10 MB limit to ensure that the whole decompressed data # is not stored unnecessarily. #...
  * `test_deflate_streaming_tell_intermediate_point` **(Defensive Guards)** (Impact: 13.5)
    * *Intent:* # Ensure that ``tell()`` returns the correct number of bytes when # part-way through streaming compr...
  * `test_read_chunked_with_all_data_already_in_decompressor` **(Defensive Guards)** (Impact: 12.9)
  * `test_io_not_closed_until_all_data_is_read` **(Defensive Guards)** (Impact: 11.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 120 instances
* *State Mutation (weighted view):* 737
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 552`, Calls & Signatures With Arguments `args: 140`, Function Declarations `func_start: 135`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 55`, State Mutation `state_mutation: 497`, Commented-Out Code `dead_code: 2`
* *Architecture:* File & Network I/O `io: 60`, Public / Exported Surface `api: 136`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 282`, Documentation Blocks `doc: 5`, Test Assertions `test: 206`, Resource Cleanup (close/free/dispose) `cleanup: 72`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.523
  * `Betweenness (structural):` 6.7e-05 | `Closeness (structural):` 0.011111
  * `Imports (Out-Degree: 5):` __future__, backports, base64, compression, contextlib, gzip, http.client, io...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `urllib3-2.6.3/src/urllib3/response.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.187)
- **Top Global Matches:** file_cluster_12: 8.187, file_cluster_4: 8.328, file_cluster_5: 9.28
- **Magnitude:** 1289.54 | **LOC:** 1481 | **CtrlFlow:** 26.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **24**; blast radius 64.668; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (74.2%), Guard Balance (formerly Safety Score) (73.7%), Connectivity (formerly Api Exposure) (52.5%)
- **Documentation Coverage:** 89.2617% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read` **(Many-Argument Workhorses)** (Impact: 51.7)
  * `read_chunked` **(Many-Argument Workhorses)** (Impact: 44.1)
  * `read1` **(Many-Argument Workhorses)** (Impact: 43.5)
  * `_fp_read` **(Many-Argument Workhorses)** (Impact: 38.8)
  * `_raw_read` **(Many-Argument Workhorses)** (Impact: 32.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 165 instances
* *State Mutation (weighted view):* 528
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 194`, Structural Keywords (return/def/void/export) `structural_boundaries: 264`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 82`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 198`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 5`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 73`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 20`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 64.668
  * `Betweenness (structural):` 0.021765 | `Closeness (structural):` 0.380952
  * `Imports (Out-Degree: 8):` ._base_connection, ._collections, .connection, .connectionpool, .exceptions, .util, .util.response, .util.retry...
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `urllib3-2.6.3/dummyserver/app.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.47)
- **Top Global Matches:** file_cluster_13: 7.47, file_cluster_0: 8.718, file_cluster_15: 8.914
- **Magnitude:** 757.14 | **LOC:** 484 | **CtrlFlow:** 11.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **15**; blast radius 7.706; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (89.2%), Complexity Load (formerly Cognitive Load) (88.8%)
- **Documentation Coverage:** 89.4737% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pyodide_upload` **(Compute Cores)** (Impact: 10.0)
  * `encodingrequest` **(I/O & Config Routines)** (Impact: 6.0)
  * `_get_pyodide_template` **(Stateful Encapsulated Methods)** (Impact: 5.6)
    * *Intent:* # serve code to run pyodide in a webworker, or html template # these are included in pytest_pyodide,...
  * `upload` **(Type Conversions)** (Impact: 5.4)
  * `successful_retry` **(Annotated & Test Methods)** (Impact: 4.8)
    * *Intent:* """First return an error and then success It's not currently very flexible as the number of retries ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 56 instances
* *Amplified Cascading Flux:* 59 instances
* *Async & Concurrency (weighted view):* 368
* *State Mutation (weighted view):* 205
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 175`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 41`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 87`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 72`, Async & Concurrency `concurrency: 88`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.706
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.098084
  * `Imports (Out-Degree: 0):` __future__, collections, collections.abc, contextlib, datetime, email.utils, gzip, io...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `urllib3-2.6.3/src/urllib3/connection.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.183)
- **Top Global Matches:** file_cluster_4: 9.183, file_cluster_12: 11.702, file_cluster_6: 11.87
- **Magnitude:** 729.4 | **LOC:** 1100 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **28**; blast radius 54.318; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.5%), Complexity Load (formerly Cognitive Load) (69.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 77.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_ssl_wrap_socket_and_match_hostname` **(Many-Argument Workhorses)** (Impact: 109.2)
  * `request` **(Many-Argument Workhorses)** (Impact: 74.4)
    * *Intent:* # `request` method's signature intentionally violates LSP. # urllib3's API is different from `http.c...
  * `connect` **(I/O & Config Routines)** (Impact: 33.7)
    * *Intent:* # Today we don't need to be doing this step before the /actual/ socket # connection, however in the ...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 32.4)
  * `set_cert` **(Many-Argument Workhorses)** (Impact: 21.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 78 instances
* *State Mutation (weighted view):* 299
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 84`, Structural Keywords (return/def/void/export) `structural_boundaries: 140`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 143`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 24`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 37`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 17`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 54.318
  * `Betweenness (structural):` 0.053592 | `Closeness (structural):` 0.366972
  * `Imports (Out-Degree: 18):` ._base_connection, ._collections, ._version, .exceptions, .http2, .response, .util, .util.request...
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `urllib3-2.6.3/test/with_dummyserver/test_connectionpool.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.508)
- **Top Global Matches:** file_cluster_12: 7.508, file_cluster_15: 7.823, file_cluster_13: 8.628
- **Magnitude:** 628.5 | **LOC:** 1477 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **27**; blast radius 3.27; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.6%), Complexity Load (formerly Cognitive Load) (18.5%), Concurrency Surface (formerly Concurrency) (12.7%)
- **Documentation Coverage:** 79.3103% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_headers_not_modified_by_request` **(Many-Argument Workhorses)** (Impact: 12.9)
  * `test_source_address_error` **(Annotated & Test Methods)** (Impact: 6.7)
  * `test_user_agent_header_not_sent_twice` **(Defensive Guards)** (Impact: 6.6)
  * `test_timeout` **(Type Conversions)** (Impact: 6.2)
    * *Intent:* # Requests should time out when expected block_event = Event() ready_event = self.start_basic_handle...
  * `test_http2_test_error` **(Defensive Guards)** (Impact: 5.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 269
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 532`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 87`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 237`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 86`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 96`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 163`, Documentation Blocks `doc: 21`, Test Assertions `test: 140`, Resource Cleanup (close/free/dispose) `cleanup: 159`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.27
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 17):` ..INVALID_SOURCE_ADDRESSES, ..TARPIT_HOST, ..VALID_SOURCE_ADDRESSES, ..port_helpers, __future__, dummyserver.socketserver, dummyserver.testcase, io...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `urllib3-2.6.3/src/urllib3/connectionpool.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.7)
- **Top Global Matches:** file_cluster_12: 7.7, file_cluster_5: 8.409, file_cluster_4: 9.302
- **Magnitude:** 609.98 | **LOC:** 1179 | **CtrlFlow:** 13.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **26**; blast radius 60.32; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (42.1%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `urlopen` **(Many-Argument Workhorses)** (Impact: 138.0)
  * `_make_request` **(Many-Argument Workhorses)** (Impact: 46.4)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 24.6)
  * `is_same_host` **(Compute Cores)** (Impact: 14.9)
    * *Intent:* """ Check if the given ``url`` is a member of the same host as this connection pool. """
  * `_get_conn` **(Stateful Encapsulated Methods)** (Impact: 12.2)
    * *Intent:* """ Get a connection. Will return a pooled connection if one is available. If no connections are ava...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 66 instances
* *State Mutation (weighted view):* 237
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 105`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 21`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 60.32
  * `Betweenness (structural):` 0.041474 | `Closeness (structural):` 0.373832
  * `Imports (Out-Degree: 14):` ._base_connection, ._collections, ._request_methods, .connection, .exceptions, .response, .util.connection, .util.proxy...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `urllib3-2.6.3/test/with_dummyserver/test_https.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.457)
- **Top Global Matches:** file_cluster_12: 6.457, file_cluster_15: 8.585, file_cluster_16: 9.514
- **Magnitude:** 564.38 | **LOC:** 1353 | **CtrlFlow:** 6.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **29**; blast radius 3.826; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (67.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.0%), Concurrency Surface (formerly Concurrency) (17.0%)
- **Documentation Coverage:** 90.0709% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ssl_version` **(Compute Cores)** (Impact: 16.3)
  * `test_sslkeylogfile` **(Many-Argument Workhorses)** (Impact: 15.2)
  * `test_hostname_checks_common_name_respected` **(Defensive Guards)** (Impact: 13.9)
  * `test_ssl_version_with_protocol_tls_or_client_not_deprecated` **(Defensive Guards)** (Impact: 9.6)
  * `connect_callback` **(Defensive Guards)** (Impact: 9.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 167
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 468`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 71`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 121`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 77`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 126`, Documentation Blocks `doc: 10`, Test Assertions `test: 132`, Resource Cleanup (close/free/dispose) `cleanup: 123`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.826
  * `Betweenness (structural):` 0.001889 | `Closeness (structural):` 0.011111
  * `Imports (Out-Degree: 17):` __future__, concurrent.futures, contextlib, datetime, dummyserver.socketserver, dummyserver.testcase, os.path, pathlib...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `urllib3-2.6.3/test/with_dummyserver/test_proxy_poolmanager.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.839)
- **Top Global Matches:** file_cluster_13: 7.839, file_cluster_12: 8.317, file_cluster_15: 8.414
- **Magnitude:** 416.3 | **LOC:** 891 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **27**; blast radius 3.27; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.2%), Complexity Load (formerly Cognitive Load) (25.3%), Connectivity (formerly Api Exposure) (11.1%)
- **Documentation Coverage:** 95.7895% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_proxy_https_target_tls_error` **(Defensive Guards)** (Impact: 9.0)
  * `test_proxy_pooling` **(Defensive Guards)** (Impact: 8.0)
  * `test_https_proxy_no_san` **(Defensive Guards)** (Impact: 7.1)
  * `test_proxy_conn_fail_from_dns` **(Defensive Guards)** (Impact: 6.9)
  * `test_https_proxy_hostname_verification` **(Defensive Guards)** (Impact: 6.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 197
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 339`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 153`, Unreferenced Definitions `unreferenced_by_name: 43`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 49`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 142`, Documentation Blocks `doc: 2`, Test Assertions `test: 76`, Resource Cleanup (close/free/dispose) `cleanup: 69`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.27
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` ..TARPIT_HOST, ..requires_network, __future__, binascii, contextlib, dummyserver.socketserver, dummyserver.testcase, hashlib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `urllib3-2.6.3/src/urllib3/poolmanager.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.433)
- **Top Global Matches:** file_cluster_5: 6.433, file_cluster_12: 8.0, file_cluster_7: 9.32
- **Magnitude:** 411.2 | **LOC:** 652 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **20**; blast radius 6.328; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (43.3%)
- **Documentation Coverage:** 89.6552% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `urlopen` **(Many-Argument Workhorses)** (Impact: 38.3)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 21.9)
  * `_default_key_normalizer` **(Many-Argument Workhorses)** (Impact: 18.2)
  * `_new_pool` **(Many-Argument Workhorses)** (Impact: 16.5)
  * `connection_from_host` **(Many-Argument Workhorses)** (Impact: 11.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 67 instances
* *State Mutation (weighted view):* 221
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 82`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 87`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 14`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.328
  * `Betweenness (structural):` 0.004149 | `Closeness (structural):` 0.138889
  * `Imports (Out-Degree: 11):` ._collections, ._request_methods, .connection, .connectionpool, .exceptions, .response, .util.connection, .util.proxy...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `urllib3-2.6.3/src/urllib3/util/retry.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.746)
- **Top Global Matches:** file_cluster_4: 5.746, file_cluster_12: 9.11, file_cluster_16: 9.596
- **Magnitude:** 382.94 | **LOC:** 550 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **14**; blast radius 48.432; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.6%), Connectivity (formerly Api Exposure) (51.4%)
- **Documentation Coverage:** 60.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `increment` **(Many-Argument Workhorses)** (Impact: 78.3)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 28.5)
  * `is_retry` **(Many-Argument Workhorses)** (Impact: 16.7)
  * `from_int` **(Many-Argument Workhorses)** (Impact: 12.0)
  * `parse_retry_after` **(Compute Cores)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 172
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 70`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 11`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 48.432
  * `Betweenness (structural):` 0.004913 | `Closeness (structural):` 0.357143
  * `Imports (Out-Degree: 4):` ..connectionpool, ..exceptions, ..response, .util, __future__, email, itertools, logging...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `urllib3-2.6.3/src/urllib3/util/url.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.745)
- **Top Global Matches:** file_cluster_4: 7.745, file_cluster_12: 9.553, file_cluster_16: 10.436
- **Magnitude:** 379.56 | **LOC:** 470 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **6**; blast radius 36.596; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.3%), Complexity Load (formerly Cognitive Load) (53.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_url` **(Compute Cores)** (Impact: 39.1)
    * *Intent:* """ Given a url, return a parsed :class:`.Url` namedtuple. Best-effort is performed to parse incompl...
  * `_normalize_host` **(Stateful Encapsulated Methods)** (Impact: 20.4)
  * `_remove_path_dot_segments` **(Stateful Encapsulated Methods)** (Impact: 14.1)
    * *Intent:* # See http://tools.ietf.org/html/rfc3986#section-5.2.4 for pseudo-code segments = path.split("/") # ...
  * `_encode_invalid_chars` **(Stateful Encapsulated Methods)** (Impact: 13.8)
  * `url` **(Compute Cores)** (Impact: 13.6)
    * *Intent:* """ Convert self into a url This function should more or less round-trip with :func:`.parse_url`. Th...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 63 instances
* *State Mutation (weighted view):* 215
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 89`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 36.596
  * `Betweenness (structural):` 0.004694 | `Closeness (structural):` 0.34188
  * `Imports (Out-Degree: 2):` ..exceptions, .util, __future__, idna, re, typing
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `urllib3-2.6.3/src/urllib3/_collections.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.894)
- **Top Global Matches:** file_cluster_5: 6.894, file_cluster_12: 7.765, file_cluster_0: 9.973
- **Magnitude:** 376.22 | **LOC:** 488 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **6**; blast radius 24.87; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.4%), Connectivity (formerly Api Exposure) (56.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 84.127% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `extend` **(Defensive Guards)** (Impact: 27.6)
    * *Intent:* """Generic import function for any type of header-like object. Adapted version of MutableMapping.upd...
  * `add` **(Many-Argument Workhorses)** (Impact: 12.9)
    * *Intent:* """Adds a (name, value) pair, doesn't overwrite the value if it already exists. If this is called wi...
  * `ensure_can_construct_http_header_dict` **(Defensive Guards)** (Impact: 10.8)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 10.5)
  * `__setitem__` **(Defensive Guards)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 153
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 109`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 65`
* *Architecture:* Public / Exported Surface `api: 26`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 9`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 24.87
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.314052
  * `Imports (Out-Degree: 0):` __future__, collections, enum, threading, typing, typing_extensions
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `urllib3-2.6.3/src/urllib3/util/ssl_.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.611)
- **Top Global Matches:** file_cluster_4: 9.611, file_cluster_12: 11.104, file_cluster_5: 11.458
- **Magnitude:** 359.1 | **LOC:** 528 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **13**; blast radius 33.977; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (75.2%), Complexity Load (formerly Cognitive Load) (61.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 48.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_urllib3_context` **(Many-Argument Workhorses)** (Impact: 66.9)
  * `ssl_wrap_socket` **(Many-Argument Workhorses)** (Impact: 52.2)
  * `_is_bpo_43522_fixed` **(Stateful Encapsulated Methods)** (Impact: 13.2)
  * `assert_fingerprint` **(Compute Cores)** (Impact: 10.3)
    * *Intent:* """ Checks if given fingerprint matches the supplied certificate. :param cert: Certificate as bytes ...
  * `_is_has_never_check_common_name_reliable` **(Stateful Encapsulated Methods)** (Impact: 8.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 155
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 63`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 8`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 33.977
  * `Betweenness (structural):` 0.007796 | `Closeness (structural):` 0.30303
  * `Imports (Out-Degree: 3):` ..exceptions, .ssltransport, .url, __future__, binascii, hashlib, hmac, os...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `urllib3-2.6.3/test/test_util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.509)
- **Top Global Matches:** file_cluster_12: 7.509, file_cluster_5: 9.195, file_cluster_13: 9.59
- **Magnitude:** 342.46 | **LOC:** 1127 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **28**; blast radius 3.826; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (69.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.6%), Complexity Load (formerly Cognitive Load) (6.5%)
- **Documentation Coverage:** 95.8904% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_url_vulnerabilities` **(Generic / Templated Code)** (Impact: 6.4)
  * `test_scheme_host_port` **(Defensive Guards)** (Impact: 4.5)
  * `test_is_has_never_check_common_name_reliable` **(Many-Argument Workhorses)** (Impact: 3.8)
  * `test_timeout` **(Defensive Guards)** (Impact: 3.7)
  * `test_create_connection_with_scoped_ipv6` **(Annotated & Test Methods)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 234`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 87`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 80`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`, Documentation Blocks `doc: 7`, Test Assertions `test: 157`, Resource Cleanup (close/free/dispose) `cleanup: 33`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.826
  * `Betweenness (structural):` 0.001484 | `Closeness (structural):` 0.011111
  * `Imports (Out-Degree: 14):` .clear_warnings, __future__, http, io, itertools, logging, pytest, socket...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `urllib3-2.6.3/src/urllib3/http2/connection.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.348)
- **Top Global Matches:** file_cluster_5: 7.348, file_cluster_12: 7.865, file_cluster_7: 8.997
- **Magnitude:** 300.64 | **LOC:** 357 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **14**; blast radius 8.397; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.3%), Complexity Load (formerly Cognitive Load) (71.6%)
- **Documentation Coverage:** 88.2353% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `request` **(Many-Argument Workhorses)** (Impact: 36.7)
  * `send` **(Defensive Guards)** (Impact: 26.4)
    * *Intent:* """Send data to the server. `data` can be: `str`, `bytes`, an iterable, or file-like objects that su...
  * `putrequest` **(Stateful Encapsulated Methods)** (Impact: 19.4)
  * `getresponse` **(Defensive Guards)** (Impact: 17.6)
  * `putheader` **(Defensive Guards)** (Impact: 12.6)
    * *Intent:* # TODO SKIPPABLE_HEADERS from urllib3 are ignored. header = header.encode() if isinstance(header, st...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 33 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 115
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 49`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 6`, Locks & Synchronization `sync_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.397
  * `Betweenness (structural):` 0.000333 | `Closeness (structural):` 0.242424
  * `Imports (Out-Degree: 5):` .._base_connection, .._collections, ..connection, ..exceptions, ..response, __future__, h2.config, h2.connection...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `urllib3-2.6.3/test/test_collections.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.87)
- **Top Global Matches:** file_cluster_5: 7.87, file_cluster_12: 8.499, file_cluster_7: 9.175
- **Magnitude:** 298.26 | **LOC:** 473 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 3.27; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (35.4%), Guard Balance (formerly Safety Score) (34.2%), Connectivity (formerly Api Exposure) (12.7%)
- **Documentation Coverage:** 98.0583% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_maxsize` **(Defensive Guards)** (Impact: 5.0)
  * `test_expire` **(Type Conversions)** (Impact: 4.9)
  * `test_access_ordering` **(Type Conversions)** (Impact: 4.9)
  * `test_disposal` **(Type Conversions)** (Impact: 3.9)
  * `test_get` **(Defensive Guards)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 117
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 201`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 81`, Unreferenced Definitions `unreferenced_by_name: 50`
* *Architecture:* Public / Exported Surface `api: 53`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 117`, Documentation Blocks `doc: 1`, Test Assertions `test: 62`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.27
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, pytest, typing, urllib3._collections
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `urllib3-2.6.3/dummyserver/testcase.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.628)
- **Top Global Matches:** file_cluster_5: 6.628, file_cluster_12: 8.686, file_cluster_0: 9.872
- **Magnitude:** 295.78 | **LOC:** 354 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **14**; blast radius 7.234; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.7%), Connectivity (formerly Api Exposure) (72.9%)
- **Documentation Coverage:** 86.1111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `start_response_handler` **(Many-Argument Workhorses)** (Impact: 19.7)
  * `assert_header_received` **(Defensive Guards)** (Impact: 14.3)
  * `socket_handler` **(Defensive Guards)** (Impact: 12.6)
  * `consume_socket` **(Defensive Guards)** (Impact: 10.9)
  * `consume_request` **(Compute Cores)** (Impact: 8.7)
    * *Intent:* """ Consume a socket until after the HTTP request is sent. """
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 23 instances
* *Async & Concurrency (weighted view):* 58
* *State Mutation (weighted view):* 99
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 53`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 24`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 4`, Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.234
  * `Betweenness (structural):` 0.008395 | `Closeness (structural):` 0.123077
  * `Imports (Out-Degree: 7):` __future__, contextlib, dummyserver.app, dummyserver.asgi_proxy, dummyserver.hypercornserver, dummyserver.socketserver, pytest, socket...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `urllib3-2.6.3/test/test_ssltransport.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.747)
- **Top Global Matches:** file_cluster_12: 7.747, file_cluster_13: 9.238, file_cluster_5: 9.271
- **Magnitude:** 289.0 | **LOC:** 574 | **CtrlFlow:** 4.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 3.27; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (33.2%), Complexity Load (formerly Cognitive Load) (20.9%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_read_write_loop` **(Many-Argument Workhorses)** (Impact: 19.9)
  * `start_dummy_server` **(Defensive Guards)** (Impact: 7.2)
  * `test_ssl_object_attributes` **(Defensive Guards)** (Impact: 5.6)
    * *Intent:* """Ensures common ssl attributes are exposed"""
  * `test_tls_in_tls_makefile_rw_text` **(Annotated & Test Methods)** (Impact: 4.4)
    * *Intent:* """ Creates a separate buffer for reading and writing using text mode and utf-8 encoding. """
  * `server_client_ssl_contexts` **(Defensive Guards)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 16 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 116
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 153`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 84`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 42`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 16`, Test Assertions `test: 47`, Resource Cleanup (close/free/dispose) `cleanup: 36`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.27
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, dummyserver.socketserver, dummyserver.testcase, platform, pytest, select, socket, ssl...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `urllib3-2.6.3/test/test_poolmanager.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.494)
- **Top Global Matches:** file_cluster_12: 6.494, file_cluster_13: 8.465, file_cluster_15: 8.827
- **Magnitude:** 272.36 | **LOC:** 499 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 3.27; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.6%), Complexity Load (formerly Cognitive Load) (19.9%), Connectivity (formerly Api Exposure) (11.3%)
- **Documentation Coverage:** 35.4839% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_https_pool_key_fields` **(Defensive Guards)** (Impact: 11.7)
    * *Intent:* """Assert the HTTPSPoolKey fields are honored when selecting a pool."""
  * `test_http_pool_key_fields` **(Defensive Guards)** (Impact: 9.8)
    * *Intent:* """Assert the HTTPPoolKey fields are honored when selecting a pool."""
  * `test_pools_keyed_with_from_host` **(Defensive Guards)** (Impact: 8.2)
    * *Intent:* """Assert pools are still keyed correctly with connection_from_host."""
  * `test_many_urls` **(Defensive Guards)** (Impact: 3.9)
  * `test_https_connection_from_context_case_insensitive` **(Defensive Guards)** (Impact: 3.4)
    * *Intent:* """Assert scheme case is ignored when getting the https key class."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 137`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 108`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 84`, Documentation Blocks `doc: 22`, Test Assertions `test: 46`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.27
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` __future__, gc, pytest, socket, test, unittest, unittest.mock, urllib3...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `urllib3-2.6.3/src/urllib3/util/ssltransport.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.436)
- **Top Global Matches:** file_cluster_5: 6.436, file_cluster_12: 7.755, file_cluster_7: 9.101
- **Magnitude:** 269.06 | **LOC:** 272 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 17.036; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.1%), Complexity Load (formerly Cognitive Load) (71.0%)
- **Documentation Coverage:** 96.2264% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `makefile` **(Many-Argument Workhorses)** (Impact: 42.2)
  * `_ssl_io_loop` **(Stateful Encapsulated Methods)** (Impact: 26.4)
  * `_wrap_ssl_read` **(Stateful Encapsulated Methods)** (Impact: 8.4)
  * `recv_into` **(Many-Argument Workhorses)** (Impact: 7.3)
  * `sendall` **(Type Conversions)** (Impact: 6.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 38`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 25`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.036
  * `Betweenness (structural):` 0.000387 | `Closeness (structural):` 0.273973
  * `Imports (Out-Degree: 2):` ..exceptions, .ssl_, __future__, io, socket, ssl, typing, typing_extensions
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `urllib3-2.6.3/test/with_dummyserver/test_poolmanager.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.267)
- **Top Global Matches:** file_cluster_12: 7.267, file_cluster_15: 8.244, file_cluster_13: 8.678
- **Magnitude:** 264.76 | **LOC:** 811 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 3.27; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.4%), Complexity Load (formerly Cognitive Load) (12.7%), Connectivity (formerly Api Exposure) (11.4%)
- **Documentation Coverage:** 97.5904% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_redirect_cross_host_set_removed_headers` **(Defensive Guards)** (Impact: 4.2)
  * `test_request_with_json` **(Defensive Guards)** (Impact: 4.2)
  * `test_too_many_redirects` **(Defensive Guards)** (Impact: 3.8)
  * `test_redirect_cross_host_remove_headers` **(Defensive Guards)** (Impact: 3.5)
  * `test_headers_http_multi_header_multipart` **(Defensive Guards)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 109
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 257`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 103`, Unreferenced Definitions `unreferenced_by_name: 40`
* *Architecture:* Public / Exported Surface `api: 44`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 113`, Documentation Blocks `doc: 3`, Test Assertions `test: 64`, Resource Cleanup (close/free/dispose) `cleanup: 46`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.27
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` __future__, dummyserver.socketserver, dummyserver.testcase, gzip, pytest, test, typing, unittest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `urllib3-2.6.3/test/with_dummyserver/test_chunked_transfer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.955)
- **Top Global Matches:** file_cluster_12: 6.955, file_cluster_15: 7.906, file_cluster_0: 8.433
- **Magnitude:** 238.04 | **LOC:** 334 | **CtrlFlow:** 8.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 3.27; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (37.0%), Connectivity (formerly Api Exposure) (10.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_test_body` **(Stateful Encapsulated Methods)** (Impact: 13.7)
  * `test_preserve_chunked_on_redirect` **(Compute Cores)** (Impact: 10.1)
  * `test_preserve_chunked_on_broken_connection` **(Defensive Guards)** (Impact: 10.0)
  * `test_chunks` **(Defensive Guards)** (Impact: 9.4)
  * `socket_handler` **(Compute Cores)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 90
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 42`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Test Assertions `test: 26`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.27
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` __future__, dummyserver.testcase, io, pytest, socket, typing, urllib3, urllib3.util...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `urllib3-2.6.3/test/test_retry.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.466)
- **Top Global Matches:** file_cluster_15: 7.466, file_cluster_13: 8.141, file_cluster_12: 8.552
- **Magnitude:** 231.58 | **LOC:** 441 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 3.27; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.9%), Complexity Load (formerly Cognitive Load) (25.6%), Connectivity (formerly Api Exposure) (11.3%)
- **Documentation Coverage:** 58.6207% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_respect_retry_after_header_sleep` **(Many-Argument Workhorses)** (Impact: 10.4)
  * `test_backoff` **(Defensive Guards)** (Impact: 4.1)
    * *Intent:* """Backoff is computed correctly"""
  * `test_string` **(Type Conversions)** (Impact: 3.5)
    * *Intent:* """Retry string representation looks the way we expect"""
  * `test_backoff_jitter` **(Defensive Guards)** (Impact: 2.8)
    * *Intent:* """Backoff with jitter is computed correctly"""
  * `test_error_message` **(Type Conversions)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 124
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 118`, Unreferenced Definitions `unreferenced_by_name: 29`
* *Architecture:* Public / Exported Surface `api: 30`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 76`, Documentation Blocks `doc: 12`, Test Assertions `test: 55`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.27
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, datetime, pytest, test, unittest, urllib3.exceptions, urllib3.response, urllib3.util.retry
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `urllib3-2.6.3/test/conftest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.828)
- **Top Global Matches:** file_cluster_5: 6.828, file_cluster_12: 8.065, file_cluster_0: 9.73
- **Magnitude:** 222.4 | **LOC:** 399 | **CtrlFlow:** 7.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **19**; blast radius 3.625; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (69.3%), Guard Balance (formerly Safety Score) (59.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (22.1%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pytest_collection_modifyitems` **(Type Conversions)** (Impact: 11.1)
  * `supported_tls_versions` **(I/O & Config Routines)** (Impact: 5.8)
    * *Intent:* # We have to create an actual TLS connection # to test if the TLS version is not disabled by # OpenS...
  * `http_version` **(Annotated & Test Methods)** (Impact: 5.2)
  * `requires_tlsv1_3` **(Annotated & Test Methods)** (Impact: 4.6)
    * *Intent:* """Test requires TLSv1.3 available"""
  * `loopback_host` **(Annotated & Test Methods)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 99
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 93`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 63`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 28`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 5`, Test Assertions `test: 46`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.625
  * `Betweenness (structural):` 0.001061 | `Closeness (structural):` 0.025
  * `Imports (Out-Degree: 11):` .tz_stub, __future__, contextlib, dummyserver.app, dummyserver.asgi_proxy, dummyserver.hypercornserver, dummyserver.socketserver, dummyserver.testcase...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `urllib3-2.6.3/test/tz_stub.py` (PYTHON) | Magnitude: 17.74 | Delta: **0.152** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 8), Branches & Conditionals (branch: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `urllib3-2.6.3/src/urllib3/response.py` (PYTHON) | Magnitude: 1289.54 | Delta: **0.141** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 932), Structural Keywords (return/def/void/export) (structural_boundaries: 264), State Mutation (state_mutation: 198), Branches & Conditionals (branch: 194)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `urllib3-2.6.3/test/with_dummyserver/test_no_ssl.py` (PYTHON) | Magnitude: 8.98 | Delta: **0.148** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 22), Space Indentation (indent_spaces: 15), Imports & Includes (import: 6), Defensive Checks (assert/try/guards) (safety: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `urllib3-2.6.3/src/urllib3/util/__init__.py` (PYTHON) | Magnitude: 17.78 | Delta: **0.137** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Imports & Includes (import: 9), Public / Exported Surface (api: 1)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `urllib3-2.6.3/src/urllib3/connection.py` -> **Severity: 5.359** (Bridge: 0.0536 * Flux: 99.9999%)
- `urllib3-2.6.3/src/urllib3/exceptions.py` -> **Severity: 4.265** (Bridge: 0.0427 * Flux: 99.9294%)
- `urllib3-2.6.3/src/urllib3/connectionpool.py` -> **Severity: 4.147** (Bridge: 0.0415 * Flux: 99.9996%)
- `urllib3-2.6.3/src/urllib3/response.py` -> **Severity: 2.176** (Bridge: 0.0218 * Flux: 100.0%)
- `urllib3-2.6.3/src/urllib3/__init__.py` -> **Severity: 1.289** (Bridge: 0.0223 * Flux: 57.8946%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `urllib3-2.6.3/src/urllib3/exceptions.py` -> **Severity: 28.564** (Embedded: 0.4762 * Error Risk: 59.9852%)
- `urllib3-2.6.3/src/urllib3/response.py` -> **Severity: 28.09** (Embedded: 0.381 * Error Risk: 73.7353%)
- `urllib3-2.6.3/src/urllib3/util/url.py` -> **Severity: 27.446** (Embedded: 0.3419 * Error Risk: 80.2801%)
- `urllib3-2.6.3/src/urllib3/util/retry.py` -> **Severity: 27.002** (Embedded: 0.3571 * Error Risk: 75.6047%)
- `urllib3-2.6.3/src/urllib3/connection.py` -> **Severity: 26.242** (Embedded: 0.367 * Error Risk: 71.5095%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `urllib3-2.6.3/src/urllib3/exceptions.py` -> **Severity: 12618.8** (Blast Radius: 126.188 * Doc Risk: 100.0%)
- `urllib3-2.6.3/src/urllib3/response.py` -> **Severity: 5772.376** (Blast Radius: 64.668 * Doc Risk: 89.2617%)
- `urllib3-2.6.3/src/urllib3/connection.py` -> **Severity: 4224.735** (Blast Radius: 54.318 * Doc Risk: 77.7778%)
- `urllib3-2.6.3/src/urllib3/util/util.py` -> **Severity: 4117.0** (Blast Radius: 41.17 * Doc Risk: 100.0%)
- `urllib3-2.6.3/src/urllib3/connectionpool.py` -> **Severity: 3016.0** (Blast Radius: 60.32 * Doc Risk: 50.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 6400 call pairs -- scoped 42.3%, unique 0.0%, ambiguous 9.4%, external 48.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 6321 | 42.7% | 0.0% | 9.5% | 47.8% |
| html | 59 | 13.6% | 0.0% | 0.0% | 86.4% |
| javascript | 20 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 75 source files by call graph, 0 headers by include count, 16 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `urllib3-2.6.3/src/urllib3/_collections.py` | 25 | 93 | 316 |
| `urllib3-2.6.3/src/urllib3/response.py` | 23 (+8 possible) | 170 | 376 |
| `urllib3-2.6.3/src/urllib3/connectionpool.py` | 16 (+1 possible) | 258 | 32 |
| `urllib3-2.6.3/src/urllib3/util/retry.py` | 14 | 72 | 98 |
| `urllib3-2.6.3/src/urllib3/exceptions.py` | 11 | 17 | 81 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 35 | 35 | 0 |
| typing_extensions | 7 | 7 | 0 |
| trustme | 5 | 5 | 0 |
| backports | 4 | 4 | 0 |
| brotli | 3 | 3 | 0 |
| brotlicffi | 3 | 3 | 0 |
| cryptography | 3 | 6 | 0 |
| trio | 3 | 3 | 0 |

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
