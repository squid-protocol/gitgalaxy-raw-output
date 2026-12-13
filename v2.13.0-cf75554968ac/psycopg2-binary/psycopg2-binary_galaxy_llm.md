# ARCHITECTURAL_BRIEF: psycopg2-binary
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
- **Scope:** 138 analyzed artifact(s), 25903 LOC.
- **Load-bearing artifact:** `psycopg2-binary-2.9.11/psycopg/psycopg.h` -- 36 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `psycopg2-binary-2.9.11/tests/__init__.py` -- pulls in 30 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `psycopg2-binary-2.9.11/psycopg/cursor_type.c` at magnitude 1298.62 (structural weight, not risk).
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
| Total Artifacts | 168 |
| Analyzed Artifacts (Scanned) | 138 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 30 |
| Total LOC | 25903 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 82.1% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.448 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3914 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 7.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.0199 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 7 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 77 | 14290 | 55.8% |
| PYTHON | 49 | 11350 | 35.5% |
| PLAINTEXT | 8 | 0 | 5.8% |
| MAKEFILE | 3 | 158 | 2.2% |
| CSS | 1 | 105 | 0.7% |

## 4.1 SOURCE ENCODINGS
All 138 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 28%, Encapsulated Accessors Files 15%, Large Core Modules (3) 14%, Parameter Forwarders Files 12%, Large Core Modules (2) 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 130 | 94.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 8 | 5.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 30*

**Composition by Extension & Reason:**
- `.rst`: 19x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 2x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unresolved Ambiguity (No Retainable Structure)
- `.manifest`: 2x Excluded (Unsupported Extension: '.manifest')
- `.lesser`: 1x Excluded (Unsupported Extension: '.LESSER')
- `.txt`: 1x Excluded (Machine-Generated Source Code Signature: 49 LOC)
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 456 LOC)
- `.h`: 1x Excluded (Machine-Generated Source Code Signature: 339 LOC)
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 95.8 | 29.0 | 25.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 86.1 | 43.7 | 52.5 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 14.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 20.7 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 29.9 | 13.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 3.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 42.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 8.0 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 62.0 | 92.3 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 366 | 53 | 8 | `psycopg2-binary-2.9.11/tests/test_extras_dictcursor.py` |
| cleanup | 277 | 33 | 4 | `psycopg2-binary-2.9.11/tests/dbapi20.py` |
| guards | 1314 | 81 | 27 | `psycopg2-binary-2.9.11/psycopg/conninfo_type.c` |
| danger | 474 | 73 | 9 | `psycopg2-binary-2.9.11/lib/extras.py` |
| concurrency | 104 | 18 | 2 | `psycopg2-binary-2.9.11/psycopg/lobject_int.c` |
| connectivity | 1657 | 110 | 30 | `psycopg2-binary-2.9.11/tests/test_connection.py` |
| io | 424 | 32 | 5 | `psycopg2-binary-2.9.11/tests/test_sql.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 16 | 8 | 0 | `psycopg2-binary-2.9.11/setup.py` |
| time | 156 | 20 | 2 | `psycopg2-binary-2.9.11/tests/test_dates.py` |
| serialization | 29 | 6 | 0 | `psycopg2-binary-2.9.11/tests/test_types_extras.py` |
| regex | 27 | 11 | 0 | `psycopg2-binary-2.9.11/lib/extras.py` |
| events | 1 | 1 | 0 | `psycopg2-binary-2.9.11/psycopg/pqpath.c` |
| tests | 2327 | 30 | 49 | `psycopg2-binary-2.9.11/tests/test_connection.py` |
| docs | 265 | 54 | 4 | `psycopg2-binary-2.9.11/lib/extras.py` |
| debt | 114 | 36 | 3 | `psycopg2-binary-2.9.11/doc/src/Makefile` |
| mutation | 7393 | 94 | 160 | `psycopg2-binary-2.9.11/tests/test_types_extras.py` |
| dead_code | 155 | 32 | 4 | `psycopg2-binary-2.9.11/lib/extras.py` |
| credential | 0 | 0 | 0 | - |
| threat | 4 | 1 | 0 | `psycopg2-binary-2.9.11/tests/test_types_extras.py` |
| ml_ai | 3 | 3 | 0 | `psycopg2-binary-2.9.11/psycopg/adapter_pdecimal.c` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `psycopg2-binary-2.9.11/tests/test_sql.py` (Hits: 173)
- `psycopg2-binary-2.9.11/tests/test_connection.py` (Hits: 40)
- `psycopg2-binary-2.9.11/lib/extras.py` (Hits: 35)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **psycopg.h** (`psycopg2-binary-2.9.11/psycopg/psycopg.h`) — 36 inbound connections
2. **testutils.py** (`psycopg2-binary-2.9.11/tests/testutils.py`) — 24 inbound connections
3. **connection.h** (`psycopg2-binary-2.9.11/psycopg/connection.h`) — 19 inbound connections
4. **cursor.h** (`psycopg2-binary-2.9.11/psycopg/cursor.h`) — 14 inbound connections
5. **microprotocols_proto.h** (`psycopg2-binary-2.9.11/psycopg/microprotocols_proto.h`) — 14 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **__init__.py** (`psycopg2-binary-2.9.11/tests/__init__.py`) — 30 outbound dependencies
2. **psycopgmodule.c** (`psycopg2-binary-2.9.11/psycopg/psycopgmodule.c`) — 29 outbound dependencies
3. **pqpath.c** (`psycopg2-binary-2.9.11/psycopg/pqpath.c`) — 19 outbound dependencies
4. **extras.py** (`psycopg2-binary-2.9.11/lib/extras.py`) — 17 outbound dependencies
5. **test_connection.py** (`psycopg2-binary-2.9.11/tests/test_connection.py`) — 17 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `typecast_parse_time` **(Many-Argument Workhorses)** (@ `psycopg2-binary-2.9.11/psycopg/typecast.c`) -> Impact: **156.8** | LOC: 77
- `typecast_PYINTERVAL_cast` **(Many-Argument Workhorses)** (@ `psycopg2-binary-2.9.11/psycopg/typecast_datetime.c`) -> Impact: **103.0** | LOC: 140
  * *Intent:* /** INTERVAL - parse an interval into a timedelta object **/
- `Bytes_Format` **(Many-Argument Workhorses)** (@ `psycopg2-binary-2.9.11/psycopg/bytes_format.c`) -> Impact: **96.2** | LOC: 192
  * *Intent:* /* fmt%(v1,v2,...) is roughly equivalent to sprintf(fmt, v1, v2, ...) */
- `_mogrify` **(Many-Argument Workhorses)** (@ `psycopg2-binary-2.9.11/psycopg/cursor_type.c`) -> Impact: **80.4** | LOC: 177
  * *Intent:* /* execute method - executes a query */ /* mogrify a query string and build argument array or dict */
- `typecast_array_tokenize` **(Many-Argument Workhorses)** (@ `psycopg2-binary-2.9.11/psycopg/typecast_array.c`) -> Impact: **76.9** | LOC: 109
- `conn_set_session` **(Many-Argument Workhorses)** (@ `psycopg2-binary-2.9.11/psycopg/connection_int.c`) -> Impact: **76.8** | LOC: 115
  * *Intent:* /* Change the state of the session */
- `typecast_array_scan` **(Many-Argument Workhorses)** (@ `psycopg2-binary-2.9.11/psycopg/typecast_array.c`) -> Impact: **72.2** | LOC: 73
- `base_exception_from_sqlstate` **(Compute Cores)** (@ `psycopg2-binary-2.9.11/psycopg/error_type.c`) -> Impact: **60.5** | LOC: 78
- `curs_callproc` **(Many-Argument Workhorses)** (@ `psycopg2-binary-2.9.11/psycopg/cursor_type.c`) -> Impact: **57.3** | LOC: 141
- `typecast_parse_date` **(Many-Argument Workhorses)** (@ `psycopg2-binary-2.9.11/psycopg/typecast.c`) -> Impact: **55.0** | LOC: 42

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `psycopg2-binary-2.9.11/psycopg` | 77 | 11225.0 | 29.92% | 11.75% |
| `psycopg2-binary-2.9.11/tests` | 30 | 6350.76 | 23.19% | 0.0% |
| `psycopg2-binary-2.9.11/lib` | 10 | 2506.82 | 35.0% | 51.67% |
| `psycopg2-binary-2.9.11` | 6 | 417.26 | 10.01% | 22.41% |
| `psycopg2-binary-2.9.11/scripts` | 3 | 315.84 | 61.97% | 5.02% |
| `psycopg2-binary-2.9.11/doc/src` | 2 | 78.88 | 25.81% | 45.26% |
| `psycopg2-binary-2.9.11/doc` | 2 | 31.04 | 0.0% | 40.88% |
| `psycopg2-binary-2.9.11/psycopg2_binary.egg-info` | 3 | 5.54 | 0.0% | 0.0% |
| `psycopg2-binary-2.9.11/doc/src/_static` | 1 | 0.21 | 4.92% | 0.0% |
| `psycopg2-binary-2.9.11/doc/src/tools/lib` | 3 | 0.1 | 18.67% | 52.42% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `psycopg2-binary-2.9.11/lib/tz.py` -> **99.9947%** Exposure
- `psycopg2-binary-2.9.11/Makefile` -> **99.1614%** Exposure
- `psycopg2-binary-2.9.11/lib/_json.py` -> **98.9463%** Exposure
- `psycopg2-binary-2.9.11/lib/_range.py` -> **98.7928%** Exposure
- `psycopg2-binary-2.9.11/psycopg/libpq_support.c` -> **97.0688%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `psycopg2-binary-2.9.11/doc/src/conf.py` -> **100.0%** Exposure
- `psycopg2-binary-2.9.11/doc/src/tools/lib/ticket_role.py` -> **100.0%** Exposure
- `psycopg2-binary-2.9.11/doc/src/tools/make_sqlstate_docs.py` -> **100.0%** Exposure
- `psycopg2-binary-2.9.11/lib/__init__.py` -> **100.0%** Exposure
- `psycopg2-binary-2.9.11/lib/_json.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `psycopg2-binary-2.9.11/lib/extras.py` -> **18** Orphaned Functions | **2** Duplicates
- `psycopg2-binary-2.9.11/lib/_range.py` -> **14** Orphaned Functions | **0** Duplicates
- `psycopg2-binary-2.9.11/psycopg/connection_int.c` -> **12** Orphaned Functions | **0** Duplicates
- `psycopg2-binary-2.9.11/psycopg/pqpath.c` -> **12** Orphaned Functions | **0** Duplicates
- `psycopg2-binary-2.9.11/psycopg/utils.c` -> **10** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `529` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `psycopg2-binary-2.9.11/psycopg/cursor_type.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.449)
- **Top Global Matches:** file_cluster_4: 6.449, file_cluster_6: 9.586, file_cluster_16: 12.232
- **Magnitude:** 1298.62 | **LOC:** 2127 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 3.203; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.8%)
- **Documentation Coverage:** 99.1525% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_mogrify` **(Many-Argument Workhorses)** (Impact: 80.4)
    * *Intent:* /* execute method - executes a query */ /* mogrify a query string and build argument array or dict *...
  * `curs_callproc` **(Many-Argument Workhorses)** (Impact: 57.3)
  * `_psyco_curs_execute` **(Many-Argument Workhorses)** (Impact: 50.7)
  * `curs_fetchmany` **(Many-Argument Workhorses)** (Impact: 42.1)
  * `curs_scroll` **(Stateful Encapsulated Methods)** (Impact: 30.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 188 instances
* *State Mutation (weighted view):* 581
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 238`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 72`, Function Declarations `func_start: 42`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 205`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.203
  * `Betweenness (structural):` 0.000626 | `Closeness (structural):` 0.007246
  * `Imports (Out-Degree: 15):` connection.h, cursor.h, green.h, microprotocols.h, microprotocols_proto.h, pqpath.h, psycopg.h, typecast.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `psycopg2-binary-2.9.11/lib/extras.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.537)
- **Top Global Matches:** file_cluster_12: 6.537, file_cluster_16: 9.167, file_cluster_15: 9.309
- **Magnitude:** 1241.1 | **LOC:** 1341 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **17**; blast radius 4.398; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (96.4%), Guard Balance (formerly Safety Score) (82.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 77.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `start_replication` **(Many-Argument Workhorses)** (Impact: 50.9)
  * `register_hstore` **(Many-Argument Workhorses)** (Impact: 42.1)
  * `_from_db` **(Many-Argument Workhorses)** (Impact: 32.0)
    * *Intent:* """Return a `CompositeCaster` instance for the type *name*. Raise `ProgrammingError` if the type is ...
  * `execute_values` **(Many-Argument Workhorses)** (Impact: 25.4)
    * *Intent:* '''Execute a statement using :sql:`VALUES` with a sequence of parameters. :param cur: the cursor to ...
  * `parse` **(Many-Argument Workhorses)** (Impact: 17.2)
    * *Intent:* """Parse an hstore representation in a Python string. The hstore is represented as something like:: ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 176 instances
* *Api Near Db Sink:* 9 instances
* *State Mutation (weighted view):* 574
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 153`, Structural Keywords (return/def/void/export) `structural_boundaries: 234`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 92`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 222`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* File & Network I/O `io: 35`, Public / Exported Surface `api: 73`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 40`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.398
  * `Betweenness (structural):` 0.000159 | `Closeness (structural):` 0.01087
  * `Imports (Out-Degree: 1):` .extensions, collections, functools, logging, os, psycopg2, psycopg2._ipaddress, psycopg2._json...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `psycopg2-binary-2.9.11/psycopg/pqpath.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 4.836)
- **Top Global Matches:** file_cluster_6: 4.836, file_cluster_8: 11.887, file_cluster_4: 12.333
- **Magnitude:** 1214.24 | **LOC:** 1839 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **19**; blast radius 5.602; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pq_read_replication_message` **(Many-Argument Workhorses)** (Impact: 53.2)
    * *Intent:* */
  * `pq_raise` **(Many-Argument Workhorses)** (Impact: 49.4)
    * *Intent:* So, after calling it curs->pgres will be set to null */
  * `_pq_copy_in_v3` **(Compute Cores)** (Impact: 47.4)
  * `_make_column` **(Many-Argument Workhorses)** (Impact: 42.8)
  * `pq_fetch` **(Many-Argument Workhorses)** (Impact: 40.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 180 instances
* *Async & Concurrency (weighted view):* 27
* *State Mutation (weighted view):* 571
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 221`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 211`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 30`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Locks & Synchronization `sync_locks: 7`, Immutability (const/readonly/final) `immutability_locks: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.602
  * `Betweenness (structural):` 0.011242 | `Closeness (structural):` 0.072464
  * `Imports (Out-Degree: 23):` aix_support.h, libpq-fe.h, column.h, connection.h, cursor.h, error.h, green.h, libpq_support.h...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `psycopg2-binary-2.9.11/psycopg/connection_int.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.611)
- **Top Global Matches:** file_cluster_4: 5.611, file_cluster_16: 8.439, file_cluster_15: 8.462
- **Magnitude:** 1036.04 | **LOC:** 1565 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **8**; blast radius 10.622; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `conn_set_session` **(Many-Argument Workhorses)** (Impact: 76.8)
    * *Intent:* /* Change the state of the session */
  * `conn_poll` **(Compute Cores)** (Impact: 25.9)
    * *Intent:* /* conn_poll - Main polling switch * * The function is called in all the states and connection types...
  * `conn_decode` **(Many-Argument Workhorses)** (Impact: 23.6)
    * *Intent:* /* decode a c string into a Python unicode in the connection encoding * * len can be < 0: in this ca...
  * `_conn_poll_setup_async` **(Compute Cores)** (Impact: 23.2)
    * *Intent:* /* Advance to the next state during an async connection setup * * If the connection is green, this i...
  * `_conn_sync_connect` **(Many-Argument Workhorses)** (Impact: 20.2)
    * *Intent:* /* conn_connect - execute a connection to the database */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 158 instances
* *Async & Concurrency (weighted view):* 21
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 497
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 181`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 181`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 30`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 8`
* *Defense:* Locks & Synchronization `sync_locks: 6`, Immutability (const/readonly/final) `immutability_locks: 25`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.622
  * `Betweenness (structural):` 0.013277 | `Closeness (structural):` 0.10352
  * `Imports (Out-Degree: 11):` connection.h, cursor.h, green.h, notify.h, pqpath.h, psycopg.h, stdlib.h, string.h
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `psycopg2-binary-2.9.11/tests/test_connection.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.566)
- **Top Global Matches:** file_cluster_15: 7.566, file_cluster_13: 7.94, file_cluster_12: 8.234
- **Magnitude:** 997.94 | **LOC:** 1955 | **CtrlFlow:** 5.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **17**; blast radius 3.215; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (75.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.6%), Complexity Load (formerly Cognitive Load) (32.7%)
- **Documentation Coverage:** 97.9239% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_ssl_attribute` **(Annotated & Test Methods)** (Impact: 13.9)
    * *Intent:* # Skip this test even if libpq built == 15, runtime == 16 (see #1619) if ext.libpq_version() >= 1600...
  * `test_notices_deque` **(Annotated & Test Methods)** (Impact: 9.9)
  * `test_setattr_isolation_level_int` **(I/O & Config Routines)** (Impact: 9.4)
  * `test_setattr_isolation_level_str` **(I/O & Config Routines)** (Impact: 9.4)
  * `test_set_isolation_level` **(I/O & Config Routines)** (Impact: 8.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 67 instances
* *Api Near Db Sink:* 34 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 397
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 77`, Structural Keywords (return/def/void/export) `structural_boundaries: 214`, Calls & Signatures With Arguments `args: 144`, Function Declarations `func_start: 142`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 263`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 40`, Public / Exported Surface `api: 154`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 4`, Test Assertions `test: 481`, Resource Cleanup (close/free/dispose) `cleanup: 39`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.215
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.009662
  * `Imports (Out-Degree: 2):` .testconfig, .testutils, collections, ctypes, gc, operator, os, psycopg2...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `psycopg2-binary-2.9.11/tests/test_types_extras.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.301)
- **Top Global Matches:** file_cluster_15: 7.301, file_cluster_13: 7.323, file_cluster_11: 8.638
- **Magnitude:** 840.36 | **LOC:** 1686 | **CtrlFlow:** 2.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 3.215; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (75.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.3%), Complexity Load (formerly Cognitive Load) (22.5%)
- **Documentation Coverage:** 94.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_range_escaping` **(I/O & Config Routines)** (Impact: 8.3)
  * `test_adapt_9` **(I/O & Config Routines)** (Impact: 7.2)
  * `test_adapt_8` **(Compute Cores)** (Impact: 6.8)
  * `_create_type` **(Stateful Encapsulated Methods)** (Impact: 4.8)
  * `skip_if_no_hstore` **(Annotated & Test Methods)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *Api Near Db Sink:* 47 instances
* *State Mutation (weighted view):* 364
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 226`, Calls & Signatures With Arguments `args: 123`, Function Declarations `func_start: 123`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 272`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 137`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 23`, Test Assertions `test: 286`, Resource Cleanup (close/free/dispose) `cleanup: 28`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.215
  * `Betweenness (structural):` 0.000216 | `Closeness (structural):` 0.009662
  * `Imports (Out-Degree: 2):` .testutils, datetime, decimal, functools, json, pickle, psycopg2, psycopg2._json...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `psycopg2-binary-2.9.11/psycopg/typecast.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.902)
- **Top Global Matches:** file_cluster_4: 9.902, file_cluster_6: 10.945, file_cluster_12: 13.855
- **Magnitude:** 730.32 | **LOC:** 621 | **CtrlFlow:** 27.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 6.378; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.5%)
- **Documentation Coverage:** 97.0588% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `typecast_parse_time` **(Many-Argument Workhorses)** (Impact: 156.8)
  * `typecast_parse_date` **(Many-Argument Workhorses)** (Impact: 55.0)
  * `typecast_cmp` **(Stateful Encapsulated Methods)** (Impact: 21.0)
  * `typecast_cast` **(Many-Argument Workhorses)** (Impact: 19.9)
  * `typecast_init` **(Compute Cores)** (Impact: 18.3)
    * *Intent:* /* typecast_init - initialize the dictionary and create default types */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 116 instances
* *State Mutation (weighted view):* 353
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 111`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 121`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.378
  * `Betweenness (structural):` 0.00283 | `Closeness (structural):` 0.023188
  * `Imports (Out-Degree: 9):` cursor.h, psycopg.h, typecast.h, typecast_array.c, typecast_basic.c, typecast_binary.c, typecast_builtins.c, typecast_datetime.c
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `psycopg2-binary-2.9.11/psycopg/connection_type.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.268)
- **Top Global Matches:** file_cluster_16: 5.268, file_cluster_12: 7.504, file_cluster_15: 7.811
- **Magnitude:** 622.04 | **LOC:** 1519 | **CtrlFlow:** 13.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 3.031; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_psyco_conn_tpc_finish` **(Many-Argument Workhorses)** (Impact: 36.7)
    * *Intent:* * Parameters are: * - self, args: passed by Python * - opc_f: the function to call in case of one-ph...
  * `psyco_conn_cursor` **(Many-Argument Workhorses)** (Impact: 35.9)
  * `psyco_conn_set_session` **(Stateful Encapsulated Methods)** (Impact: 24.6)
  * `_psyco_conn_parse_isolevel` **(Compute Cores)** (Impact: 23.9)
    * *Intent:* /* parse a python object into one of the possible isolation level values */
  * `psyco_conn_set_isolation_level` **(Stateful Encapsulated Methods)** (Impact: 23.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 63 instances
* *State Mutation (weighted view):* 197
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 138`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 48`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 71`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.031
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` ctype.h, connection.h, conninfo.h, cursor.h, green.h, lobject.h, pqpath.h, psycopg.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `psycopg2-binary-2.9.11/psycopg/typecast_datetime.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.439)
- **Top Global Matches:** file_cluster_4: 9.439, file_cluster_6: 10.272, file_cluster_12: 13.997
- **Magnitude:** 486.92 | **LOC:** 464 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 3.634; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.1%)
- **Documentation Coverage:** 70.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `typecast_PYINTERVAL_cast` **(Many-Argument Workhorses)** (Impact: 103.0)
    * *Intent:* /** INTERVAL - parse an interval into a timedelta object **/
  * `_parse_noninftz` **(Many-Argument Workhorses)** (Impact: 25.4)
  * `typecast_PYTIME_cast` **(Many-Argument Workhorses)** (Impact: 22.4)
    * *Intent:* /** TIME - parse time into a time object **/
  * `typecast_PYDATE_cast` **(Stateful Encapsulated Methods)** (Impact: 19.8)
    * *Intent:* /** DATE - cast a date into a date python object **/
  * `_parse_inftz` **(Stateful Encapsulated Methods)** (Impact: 16.0)
    * *Intent:* /* convert the strings -infinity and infinity into a datetime with timezone */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 84 instances
* *State Mutation (weighted view):* 264
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 96`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.634
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.018116
  * `Imports (Out-Degree: 0):` datetime.h, math.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `psycopg2-binary-2.9.11/psycopg/psycopgmodule.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.335)
- **Top Global Matches:** file_cluster_6: 7.335, file_cluster_4: 9.954, file_cluster_9: 15.84
- **Magnitude:** 480.52 | **LOC:** 1036 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **29**; blast radius 3.031; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.1%), Guard Balance (formerly Safety Score) (64.5%)
- **Documentation Coverage:** 98.4615% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `encrypt_password` **(Many-Argument Workhorses)** (Impact: 44.6)
  * `adapters_init` **(Compute Cores)** (Impact: 30.4)
    * *Intent:* /* Initialize the default adapters map * * Return 0 on success, else -1 and set an exception. */
  * `register_type` **(Stateful Encapsulated Methods)** (Impact: 25.9)
  * `basic_errors_init` **(Compute Cores)** (Impact: 24.9)
  * `sqlstate_errors_init` **(Compute Cores)** (Impact: 22.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 69 instances
* *State Mutation (weighted view):* 215
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 130`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 77`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.031
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 34):` datetime.h, adapter_asis.h, adapter_binary.h, adapter_datetime.h, adapter_list.h, adapter_pboolean.h, adapter_pdecimal.h, adapter_pfloat.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `psycopg2-binary-2.9.11/lib/_range.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.972)
- **Top Global Matches:** file_cluster_12: 6.972, file_cluster_15: 7.377, file_cluster_16: 8.135
- **Magnitude:** 441.3 | **LOC:** 555 | **CtrlFlow:** 28.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 3.031; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.5%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_from_db` **(Many-Argument Workhorses)** (Impact: 30.6)
    * *Intent:* """Return a `RangeCaster` instance for the type *pgrange*. Raise `ProgrammingError` if the type is n...
  * `__contains__` **(Compute Cores)** (Impact: 21.8)
  * `_create_ranges` **(Defensive Guards)** (Impact: 21.7)
    * *Intent:* """Create Range and RangeAdapter classes if needed."""
  * `parse` **(Many-Argument Workhorses)** (Impact: 19.5)
  * `getquoted` **(Defensive Guards)** (Impact: 14.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 57 instances
* *State Mutation (weighted view):* 181
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 67`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 19`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 3.031
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` psycopg2._psycopg, psycopg2.extensions, psycopg2.extras, re
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `psycopg2-binary-2.9.11/tests/test_extras_dictcursor.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.14)
- **Top Global Matches:** file_cluster_12: 8.14, file_cluster_10: 8.347, file_cluster_13: 8.672
- **Magnitude:** 404.82 | **LOC:** 647 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 3.215; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (68.2%), Guard Balance (formerly Safety Score) (52.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (35.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_max_cache` **(Defensive Guards)** (Impact: 6.8)
  * `_testNamedCursorNotGreedy` **(Stateful Encapsulated Methods)** (Impact: 4.0)
  * `_testIterRowNumber` **(Encapsulated Accessors)** (Impact: 3.8)
    * *Intent:* # Only checking for dataset < itersize: # see CursorTests.test_iter_named_cursor_rownumber curs.iter...
  * `setUp` **(Compute Cores)** (Impact: 3.4)
  * `test_not_greedy` **(Annotated & Test Methods)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *Api Near Db Sink:* 30 instances
* *State Mutation (weighted view):* 167
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 90`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 123`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 70`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 1`, Test Assertions `test: 154`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.215
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.009662
  * `Imports (Out-Degree: 1):` .testutils, copy, datetime, functools, pickle, psycopg2, psycopg2.extras, time...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `psycopg2-binary-2.9.11/psycopg/lobject_int.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.208)
- **Top Global Matches:** file_cluster_4: 5.208, file_cluster_16: 9.639, file_cluster_15: 10.36
- **Magnitude:** 401.02 | **LOC:** 487 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 3.318; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.9%), Complexity Load (formerly Cognitive Load) (95.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lobject_open` **(Many-Argument Workhorses)** (Impact: 46.6)
    * *Intent:* /* lobject_open - create a new/open an existing lo */
  * `_lobject_parse_mode` **(Compute Cores)** (Impact: 20.9)
    * *Intent:* /* Check if the mode passed to the large object is valid. * In case of success return a value >= 0 *...
  * `lobject_close_locked` **(Compute Cores)** (Impact: 14.3)
    * *Intent:* /* lobject_close - close an existing lo */
  * `_lobject_unparse_mode` **(Stateful Encapsulated Methods)** (Impact: 12.9)
    * *Intent:* /* Return a string representing the lobject mode. * * The return value is a new string allocated on ...
  * `lobject_seek` **(Many-Argument Workhorses)** (Impact: 11.6)
    * *Intent:* /* lobject_seek - move the current position in the lo */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 56 instances
* *Async & Concurrency (weighted view):* 54
* *State Mutation (weighted view):* 168
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 56`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 5`
* *Defense:* Locks & Synchronization `sync_locks: 9`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.318
  * `Betweenness (structural):` 0.000287 | `Closeness (structural):` 0.007246
  * `Imports (Out-Degree: 6):` connection.h, lobject.h, pqpath.h, psycopg.h, string.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `psycopg2-binary-2.9.11/tests/testutils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.139)
- **Top Global Matches:** file_cluster_12: 6.139, file_cluster_15: 8.073, file_cluster_16: 8.711
- **Magnitude:** 396.46 | **LOC:** 548 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **17**; blast radius 57.002; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (89.5%), Guard Balance (formerly Safety Score) (58.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (16.9%)
- **Documentation Coverage:** 58.1633% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `skip_if_crdb` **(Many-Argument Workhorses)** (Impact: 13.9)
    * *Intent:* """Skip a test or test class if we are testing against CockroachDB. Can be used as a decorator for t...
  * `decorate_all_tests` **(Defensive Guards)** (Impact: 13.2)
    * *Intent:* """ Apply all the *decorators* to all the tests defined in the TestCase *obj*. The decorator can als...
  * `wait` **(Defensive Guards)** (Impact: 12.8)
    * *Intent:* # for use with async connections only
  * `repl_connect` **(Defensive Guards)** (Impact: 11.8)
    * *Intent:* """Return a connection set up for replication The connection is on "PSYCOPG2_TEST_REPL_DSN" unless o...
  * `crdb_version` **(Type Conversions)** (Impact: 10.0)
    * *Intent:* """ Return the CockroachDB version if that's the db being tested, else None. Return the number as an...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *Api Near Db Sink:* 1 instances
* *State Mutation (weighted view):* 125
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 140`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 63`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 47`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 20`, Test Assertions `test: 24`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 57.002
  * `Betweenness (structural):` 0.000952 | `Closeness (structural):` 0.168916
  * `Imports (Out-Degree: 1):` .testconfig, ctypes, ctypes.util, functools, importlib, io, operator, os...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `psycopg2-binary-2.9.11/psycopg/xid_type.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.378)
- **Top Global Matches:** file_cluster_12: 7.378, file_cluster_16: 8.281, file_cluster_7: 9.646
- **Magnitude:** 368.78 | **LOC:** 666 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 4.024; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `xid_init` **(Stateful Encapsulated Methods)** (Impact: 32.9)
  * `xid_recover` **(Compute Cores)** (Impact: 23.8)
    * *Intent:* /* conn_tpc_recover -- return a list of pending TPC Xid */
  * `_xid_parse_string` **(Stateful Encapsulated Methods)** (Impact: 18.1)
    * *Intent:* /* Try to parse a Xid string representation in a Xid object. * * * Return NULL + exception if parsin...
  * `xid_get_tid` **(Compute Cores)** (Impact: 13.3)
    * *Intent:* /* Return the PostgreSQL transaction_id for this XA xid. * * PostgreSQL wants just a string, while t...
  * `xid_getitem` **(Stateful Encapsulated Methods)** (Impact: 13.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 62 instances
* *State Mutation (weighted view):* 196
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 72`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.024
  * `Betweenness (structural):` 0.000103 | `Closeness (structural):` 0.066576
  * `Imports (Out-Degree: 3):` cursor.h, psycopg.h, xid.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `psycopg2-binary-2.9.11/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.587)
- **Top Global Matches:** file_cluster_12: 5.587, file_cluster_15: 8.443, file_cluster_7: 8.77
- **Magnitude:** 359.44 | **LOC:** 544 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 3.031; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 25.8554% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `finalize_options` **(Defensive Guards)** (Impact: 24.1)
    * *Intent:* """Complete the build system configuration."""
  * `finalize_win32` **(Compute Cores)** (Impact: 13.3)
    * *Intent:* """Finalize build system configuration on win32 platform."""
  * `query` **(Defensive Guards)** (Impact: 8.9)
    * *Intent:* """Spawn the pg_config executable, querying for the given config name, and return the printed value,...
  * `find_on_path` **(Compute Cores)** (Impact: 8.4)
  * `get_compiler_name` **(Defensive Guards)** (Impact: 7.9)
    * *Intent:* """Return the name of the C compiler used to compile extensions. If a compiler was not explicitly se...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 64 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 226
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 98`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 17`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 3.031
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` configparser, distutils.ccompiler, distutils.command.build_ext, distutils.errors, os, setuptools, struct, subprocess...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `psycopg2-binary-2.9.11/tests/dbapi20.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.894)
- **Top Global Matches:** file_cluster_15: 6.894, file_cluster_16: 7.83, file_cluster_12: 8.045
- **Magnitude:** 334.56 | **LOC:** 863 | **CtrlFlow:** 4.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 3.715; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (59.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.6%), Complexity Load (formerly Cognitive Load) (21.0%)
- **Documentation Coverage:** 89.6552% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_paraminsert` **(Stateful Encapsulated Methods)** (Impact: 14.6)
  * `test_executemany` **(I/O & Config Routines)** (Impact: 12.4)
  * `test_fetchmany` **(I/O & Config Routines)** (Impact: 8.7)
  * `test_fetchall` **(I/O & Config Routines)** (Impact: 8.1)
  * `test_mixedfetch` **(I/O & Config Routines)** (Impact: 5.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *Api Near Db Sink:* 3 instances
* *State Mutation (weighted view):* 142
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 102`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 43`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 54`, Documentation Blocks `doc: 7`, Test Assertions `test: 95`, Resource Cleanup (close/free/dispose) `cleanup: 40`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.715
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.01087
  * `Imports (Out-Degree: 0):` sys, time, unittest
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `psycopg2-binary-2.9.11/tests/test_types_basic.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.228)
- **Top Global Matches:** file_cluster_15: 7.228, file_cluster_13: 7.689, file_cluster_12: 8.401
- **Magnitude:** 332.04 | **LOC:** 495 | **CtrlFlow:** 3.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 3.215; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (72.0%), Guard Balance (formerly Safety Score) (59.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (36.3%)
- **Documentation Coverage:** 97.0874% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cast` **(Type Conversions)** (Impact: 7.4)
    * *Intent:* """Cast a buffer from the output format"""
  * `test_full_hex` **(Type Conversions)** (Impact: 5.5)
  * `test_escaped_mixed` **(Type Conversions)** (Impact: 4.7)
  * `caster` **(Type Conversions)** (Impact: 3.7)
  * `testNestedArrays` **(Annotated & Test Methods)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *Api Near Db Sink:* 31 instances
* *State Mutation (weighted view):* 152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 102`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 57`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 4`, Test Assertions `test: 65`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.215
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.009662
  * `Imports (Out-Degree: 1):` .testutils, ctypes, datetime, decimal, enum, platform, psycopg2, psycopg2.extensions...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `psycopg2-binary-2.9.11/psycopg/typecast_array.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.775)
- **Top Global Matches:** file_cluster_3: 6.775, file_cluster_8: 20.924, file_cluster_6: 33.801
- **Magnitude:** 331.72 | **LOC:** 299 | **CtrlFlow:** 32.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 3.634; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.9%), Complexity Load (formerly Cognitive Load) (64.4%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `typecast_array_tokenize` **(Many-Argument Workhorses)** (Impact: 76.9)
  * `typecast_array_scan` **(Many-Argument Workhorses)** (Impact: 72.2)
  * `typecast_GENERIC_ARRAY_cast` **(Stateful Encapsulated Methods)** (Impact: 15.7)
    * *Intent:* /** GENERIC - a generic typecaster that can be used when no special actions have to be taken on the ...
  * `typecast_array_cleanup` **(Stateful Encapsulated Methods)** (Impact: 14.8)
    * *Intent:* /** typecast_array_cleanup - remove the horrible [...]= stuff **/
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 49 instances
* *State Mutation (weighted view):* 147
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 49`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.634
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.014493
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `psycopg2-binary-2.9.11/tests/test_cursor.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.477)
- **Top Global Matches:** file_cluster_15: 7.477, file_cluster_13: 7.559, file_cluster_11: 7.991
- **Magnitude:** 327.4 | **LOC:** 718 | **CtrlFlow:** 5.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 3.215; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (65.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.6%), Complexity Load (formerly Cognitive Load) (26.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_scrollable` **(I/O & Config Routines)** (Impact: 11.8)
  * `test_description_attribs` **(I/O & Config Routines)** (Impact: 7.4)
  * `test_mogrify_unicode` **(I/O & Config Routines)** (Impact: 6.1)
  * `_test_external_close` **(Stateful Encapsulated Methods)** (Impact: 5.8)
    * *Intent:* # The short sleep before using victim_conn the second time makes it # much more likely to lose the r...
  * `test_rowcount_on_executemany_returning` **(Annotated & Test Methods)** (Impact: 5.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *Api Near Db Sink:* 20 instances
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 93`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 49`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Test Assertions `test: 159`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.215
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.009662
  * `Imports (Out-Degree: 1):` .testutils, ctypes, datetime, decimal, gc, pickle, psycopg2, psycopg2.extensions...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `psycopg2-binary-2.9.11/psycopg/utils.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.149)
- **Top Global Matches:** file_cluster_9: 7.149, file_cluster_16: 8.857, file_cluster_12: 9.082
- **Magnitude:** 320.66 | **LOC:** 477 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **7**; blast radius 9.86; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.8%), Guard Balance (formerly Safety Score) (74.0%), Debt Markers (formerly Tech Debt) (71.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `psyco_escape_string` **(Many-Argument Workhorses)** (Impact: 36.6)
    * *Intent:* /* Escape a string for sql inclusion. * * The function must be called holding the GIL. * * Return a ...
  * `psyco_text_from_chars_safe` **(Stateful Encapsulated Methods)** (Impact: 21.6)
    * *Intent:* /* Convert a C string into Python Text using a specified codec. * * The codec is the python function...
  * `psyco_set_error` **(Many-Argument Workhorses)** (Impact: 17.9)
    * *Intent:* /* psyco_set_error * * Create a new error of the given type with extra attributes. */
  * `psyco_dict_from_conninfo_options` **(Compute Cores)** (Impact: 15.3)
    * *Intent:* /* Make a dict out of PQconninfoOption array */
  * `psyco_escape_identifier` **(Many-Argument Workhorses)** (Impact: 15.2)
    * *Intent:* /* Escape a string for inclusion in a query as identifier. * * 'len' is optional: if < 0 it will be ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 50 instances
* *State Mutation (weighted view):* 152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 52`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 7`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.86
  * `Betweenness (structural):` 0.004246 | `Closeness (structural):` 0.107354
  * `Imports (Out-Degree: 6):` connection.h, cursor.h, error.h, pgtypes.h, psycopg.h, stdlib.h, string.h
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `psycopg2-binary-2.9.11/tests/test_dates.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.454)
- **Top Global Matches:** file_cluster_15: 7.454, file_cluster_13: 7.849, file_cluster_11: 8.701
- **Magnitude:** 302.54 | **LOC:** 570 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 3.215; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (73.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.8%), Complexity Load (formerly Cognitive Load) (22.1%)
- **Documentation Coverage:** 98.4733% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_parse_time_timezone` **(I/O & Config Routines)** (Impact: 5.5)
  * `test_parse_datetime_timezone` **(I/O & Config Routines)** (Impact: 5.5)
  * `test_pickle` **(Compute Cores)** (Impact: 5.0)
    * *Intent:* # ticket #135 tz11 = FixedOffsetTimezone(60) tz12 = FixedOffsetTimezone(120) for proto in [-1, 0, 1,...
  * `test_redshift_day` **(I/O & Config Routines)** (Impact: 3.8)
    * *Intent:* # Redshift is reported returning 1 day interval as microsec (bug #558) cur = self.conn.cursor() psyc...
  * `check_datetime_tz` **(Parameter Forwarders)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *Api Near Db Sink:* 15 instances
* *State Mutation (weighted view):* 97
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 85`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 68`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`, Test Assertions `test: 170`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.215
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.009662
  * `Imports (Out-Degree: 1):` .testutils, datetime, math, pickle, psycopg2, psycopg2.tz, sys, unittest
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `psycopg2-binary-2.9.11/tests/test_lobject.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.883)
- **Top Global Matches:** file_cluster_13: 7.883, file_cluster_15: 7.922, file_cluster_12: 8.375
- **Magnitude:** 296.1 | **LOC:** 531 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 3.215; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (73.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.6%), Complexity Load (formerly Cognitive Load) (27.7%)
- **Documentation Coverage:** 99.0991% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tearDown` **(Defensive Guards)** (Impact: 7.9)
  * `skip_if_no_truncate` **(Defensive Guards)** (Impact: 5.0)
  * `skip_if_no_truncate_` **(Defensive Guards)** (Impact: 4.8)
  * `_has_lo64` **(Stateful Encapsulated Methods)** (Impact: 4.7)
    * *Intent:* """Return (bool, msg) about the lo64 support"""
  * `skip_if_no_lo64` **(Annotated & Test Methods)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 102
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 96`
* *Architecture:* File & Network I/O `io: 35`, Public / Exported Surface `api: 61`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`, Test Assertions `test: 115`, Resource Cleanup (close/free/dispose) `cleanup: 36`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.215
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.009662
  * `Imports (Out-Degree: 1):` .testutils, functools, os, psycopg2, psycopg2.extensions, shutil, tempfile, unittest
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `psycopg2-binary-2.9.11/psycopg/adapter_datetime.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.081)
- **Top Global Matches:** file_cluster_12: 6.081, file_cluster_16: 8.642, file_cluster_7: 8.707
- **Magnitude:** 276.18 | **LOC:** 516 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 3.107; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.9%), Complexity Load (formerly Cognitive Load) (57.4%)
- **Documentation Coverage:** 94.7368% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_pydatetime_string_date_time` **(Stateful Encapsulated Methods)** (Impact: 16.2)
    * *Intent:* /* datetime_str, datetime_getquoted - return result of quoting */
  * `_psyco_Timestamp` **(Many-Argument Workhorses)** (Impact: 12.8)
  * `psyco_TimestampFromTicks` **(Many-Argument Workhorses)** (Impact: 10.9)
  * `psyco_Time` **(Type Conversions)** (Impact: 10.3)
  * `psyco_TimeFromTicks` **(Compute Cores)** (Impact: 10.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 128
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 46`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.107
  * `Betweenness (structural):` 3.7e-05 | `Closeness (structural):` 0.007246
  * `Imports (Out-Degree: 4):` datetime.h, adapter_datetime.h, microprotocols_proto.h, psycopg.h, string.h, time.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `psycopg2-binary-2.9.11/psycopg/bytes_format.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 5.69)
- **Top Global Matches:** file_cluster_3: 5.69, file_cluster_8: 20.204, file_cluster_6: 33.174
- **Magnitude:** 272.9 | **LOC:** 310 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 3.213; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.4%), Guard Balance (formerly Safety Score) (81.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Bytes_Format` **(Many-Argument Workhorses)** (Impact: 96.2)
    * *Intent:* /* fmt%(v1,v2,...) is roughly equivalent to sprintf(fmt, v1, v2, ...) */
  * `getnextarg` **(Compute Cores)** (Impact: 6.4)
    * *Intent:* /* Helpers for formatstring */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 54 instances
* *State Mutation (weighted view):* 164
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 56`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.213
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.009662
  * `Imports (Out-Degree: 1):` psycopg.h, pyport.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `psycopg2-binary-2.9.11/psycopg/adapter_pfloat.c` (C) | Magnitude: 77.86 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 110), Pointers & Addressing (pointers: 29), Branches & Conditionals (branch: 15), State Mutation (state_mutation: 11)
- `psycopg2-binary-2.9.11/doc/src/tools/lib/dbapi_extension.py` (PYTHON) | Magnitude: 0.02 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9)
- `psycopg2-binary-2.9.11/psycopg/adapter_pint.c` (C) | Magnitude: 69.82 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 110), Pointers & Addressing (pointers: 31), Branches & Conditionals (branch: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `psycopg2-binary-2.9.11/tests/test_lobject.py` (PYTHON) | Magnitude: 296.1 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 347), Test Assertions (test: 115), Structural Keywords (return/def/void/export) (structural_boundaries: 97), State Mutation (state_mutation: 96)
- `psycopg2-binary-2.9.11/tests/test_sql.py` (PYTHON) | Magnitude: 208.8 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 282), File & Network I/O (io: 173), Test Assertions (test: 141), Structural Keywords (return/def/void/export) (structural_boundaries: 75)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `psycopg2-binary-2.9.11/tests/test_types_extras.py` (PYTHON) | Magnitude: 840.36 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1287), Variable Declarations (core_var_decl: 287), Test Assertions (test: 286), snake_case Names (design_snake_case: 285)
- `psycopg2-binary-2.9.11/tests/test_bugX000.py` (PYTHON) | Magnitude: 12.36 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 8), File & Network I/O (io: 6), State Mutation (state_mutation: 6)
- `psycopg2-binary-2.9.11/tests/test_cursor.py` (PYTHON) | Magnitude: 327.4 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 496), Test Assertions (test: 159), Variable Declarations (core_var_decl: 100), snake_case Names (design_snake_case: 97)
- `psycopg2-binary-2.9.11/tests/test_async.py` (PYTHON) | Magnitude: 225.4 | Delta: **0.122** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 347), Test Assertions (test: 101), Structural Keywords (return/def/void/export) (structural_boundaries: 72), State Mutation (state_mutation: 53)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `psycopg2-binary-2.9.11/lib/_ipaddress.py` (PYTHON) | Magnitude: 38.92 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 16), State Mutation (state_mutation: 9), Variable Declarations (core_var_decl: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `psycopg2-binary-2.9.11/psycopg/connection_int.c` -> **Severity: 1.328** (Bridge: 0.0133 * Flux: 100.0%)
- `psycopg2-binary-2.9.11/psycopg/pqpath.c` -> **Severity: 1.124** (Bridge: 0.0112 * Flux: 100.0%)
- `psycopg2-binary-2.9.11/psycopg/utils.c` -> **Severity: 0.425** (Bridge: 0.0042 * Flux: 100.0%)
- `psycopg2-binary-2.9.11/psycopg/typecast.c` -> **Severity: 0.283** (Bridge: 0.0028 * Flux: 100.0%)
- `psycopg2-binary-2.9.11/psycopg/microprotocols.c` -> **Severity: 0.132** (Bridge: 0.0013 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `psycopg2-binary-2.9.11/tests/testutils.py` -> **Severity: 9.945** (Embedded: 0.1689 * Error Risk: 58.8725%)
- `psycopg2-binary-2.9.11/psycopg/config.h` -> **Severity: 8.929** (Embedded: 0.1742 * Error Risk: 51.242%)
- `psycopg2-binary-2.9.11/tests/testconfig.py` -> **Severity: 8.33** (Embedded: 0.1148 * Error Risk: 72.5404%)
- `psycopg2-binary-2.9.11/psycopg/utils.c` -> **Severity: 7.948** (Embedded: 0.1074 * Error Risk: 74.0376%)
- `psycopg2-binary-2.9.11/psycopg/connection_int.c` -> **Severity: 7.487** (Embedded: 0.1035 * Error Risk: 72.3286%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `psycopg2-binary-2.9.11/psycopg/config.h` -> **Severity: 12030.5** (Blast Radius: 120.305 * Doc Risk: 100.0%)
- `psycopg2-binary-2.9.11/tests/testutils.py` -> **Severity: 3315.424** (Blast Radius: 57.002 * Doc Risk: 58.1633%)
- `psycopg2-binary-2.9.11/psycopg/connection_int.c` -> **Severity: 1062.2** (Blast Radius: 10.622 * Doc Risk: 100.0%)
- `psycopg2-binary-2.9.11/psycopg/utils.c` -> **Severity: 986.0** (Blast Radius: 9.86 * Doc Risk: 100.0%)
- `psycopg2-binary-2.9.11/psycopg/typecast.c` -> **Severity: 619.041** (Blast Radius: 6.378 * Doc Risk: 97.0588%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 90 literal sites + 2 sites through wrappers = 92

- `cols` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `psycopg2-binary-2.9.11/tests/test_copy.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 7505 call pairs -- scoped 13.6%, unique 1.4%, ambiguous 19.2%, external 65.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 5026 | 13.7% | 0.0% | 28.7% | 57.6% |
| c | 2479 | 13.3% | 4.3% | 0.0% | 82.4% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 91 source files by call graph, 36 headers by include count, 11 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `psycopg2-binary-2.9.11/lib/extras.py` | 34 (+1 possible) | 435 | 289 |
| `psycopg2-binary-2.9.11/lib/sql.py` | 21 | 67 | 72 |
| `psycopg2-binary-2.9.11/psycopg/utils.c` | 14 | 42 | 41 |
| `psycopg2-binary-2.9.11/psycopg/connection_int.c` | 13 | 56 | 89 |
| `psycopg2-binary-2.9.11/lib/_range.py` | 9 (+1 possible) | 28 | 7 |

| Header | Files that include it |
|---|---|
| `psycopg2-binary-2.9.11/psycopg/psycopg.h` | 36 |
| `psycopg2-binary-2.9.11/psycopg/connection.h` | 19 |
| `psycopg2-binary-2.9.11/psycopg/cursor.h` | 14 |
| `psycopg2-binary-2.9.11/psycopg/microprotocols_proto.h` | 14 |
| `psycopg2-binary-2.9.11/psycopg/pqpath.h` | 11 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| psycopg2 | 39 | 80 | 0 |
| docutils | 3 | 6 | 0 |
| Range | 1 | 1 | 0 |
| better | 1 | 1 | 0 |
| eventlet | 1 | 1 | 0 |
| setuptools | 1 | 1 | 0 |
| sphinx | 1 | 1 | 0 |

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
