# ARCHITECTURAL_BRIEF: zap
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/zigzap/zap.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 167 analyzed artifact(s), 44888 LOC.
- **Load-bearing artifact:** `src/zap.zig` -- 42 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `facil.io/tests/slowloris.c` -- pulls in 28 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/deps/cimport.zig` at magnitude 6262.16 (structural weight, not risk).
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
| Total Artifacts | 185 |
| Analyzed Artifacts (Scanned) | 167 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 18 |
| Total LOC | 44888 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 90.3% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5037 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4455 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 19.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.1232 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 8 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 72 | 30823 | 43.1% |
| ZIG | 55 | 12615 | 32.9% |
| MARKDOWN | 15 | 0 | 9.0% |
| HTML | 7 | 504 | 4.2% |
| YAML | 6 | 184 | 3.6% |
| PLAINTEXT | 4 | 0 | 2.4% |
| SHELL | 4 | 43 | 2.4% |
| NIX | 2 | 132 | 1.2% |
| JAVASCRIPT | 1 | 59 | 0.6% |
| MAKEFILE | 1 | 528 | 0.6% |

## 4.1 SOURCE ENCODINGS
All 167 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 23%, Large Core Modules (2) 22%, Encapsulated Accessors Files 13%, Declarative / Non-Code 12%, Large Core Modules (3) 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 148 | 88.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 19 | 11.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 18*

**Composition by Extension & Reason:**
- `no_extension`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 2385 LOC)
- `.png`: 3x Excluded (Explicitly Denied Extension: '.png')
- `.bin`: 2x Excluded (Unsupported Extension: '.bin')
- `.lock`: 2x Excluded (Unsupported Extension: '.lock')
- `.js`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.patch`: 1x Unsupported Format (.patch)
- `.exe`: 1x Excluded (Explicitly Denied Extension: '.exe')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 80.4 | 14.1 | 5.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 84.2 | 36.8 | 45.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 9.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 18.0 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 23.0 | 7.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 64.1 | 2.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 21.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 41.1 | 2.6 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 56.7 | 66.3 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 2.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 6296 | 83 | 33 | `src/deps/cimport.zig` |
| cleanup | 238 | 48 | 4 | `facil.io/lib/facil/fio.c` |
| guards | 2615 | 114 | 43 | `facil.io/lib/facil/fio.c` |
| danger | 1896 | 85 | 16 | `src/deps/cimport.zig` |
| concurrency | 95 | 22 | 1 | `examples/endpoint/users.zig` |
| connectivity | 5932 | 132 | 22 | `src/deps/cimport.zig` |
| io | 200 | 28 | 2 | `facil.io/makefile` |
| crypto | 0 | 0 | 0 | - |
| ipc | 39 | 14 | 0 | `facil.io/lib/facil/fio.c` |
| time | 79 | 11 | 0 | `facil.io/lib/facil/fio.c` |
| serialization | 7 | 2 | 0 | `examples/endpoint/html/index.html` |
| regex | 3 | 2 | 0 | `facil.io/scripts/new/app` |
| events | 162 | 18 | 1 | `facil.io/lib/facil/fio.c` |
| tests | 79 | 8 | 0 | `src/tests/test_auth.zig` |
| docs | 2352 | 101 | 24 | `facil.io/lib/facil/fio.h` |
| debt | 730 | 88 | 10 | `facil.io/lib/facil/fio.c` |
| mutation | 11229 | 119 | 105 | `src/deps/cimport.zig` |
| dead_code | 1341 | 60 | 7 | `src/deps/cimport.zig` |
| credential | 114 | 5 | 0 | `examples/middleware/middleware.zig` |
| threat | 18 | 4 | 0 | `facil.io/lib/facil/fio.c` |
| ml_ai | 63 | 15 | 0 | `src/deps/cimport.zig` |
| ui | 27 | 4 | 0 | `examples/endpoint/html/index.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.75**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `facil.io/makefile` (Hits: 102)
- `facil.io/lib/facil/fiobj/fiobj_data.c` (Hits: 15)
- `facil.io/lib/facil/fio.c` (Hits: 13)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **zap.zig** (`src/zap.zig`) — 42 inbound connections
2. **fio.h** (`facil.io/lib/facil/fio.h`) — 39 inbound connections
3. **fio.c** (`facil.io/lib/facil/fio.c`) — 33 inbound connections
4. **fiobject.h** (`facil.io/lib/facil/fiobj/fiobject.h`) — 28 inbound connections
5. **fio_cli.h** (`facil.io/lib/facil/cli/fio_cli.h`) — 15 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **slowloris.c** (`facil.io/tests/slowloris.c`) — 28 outbound dependencies
2. **README.md** (`README.md`) — 27 outbound dependencies
3. **fio.c** (`facil.io/lib/facil/fio.c`) — 24 outbound dependencies
4. **fio.h** (`facil.io/lib/facil/fio.h`) — 16 outbound dependencies
5. **zap.zig** (`src/zap.zig`) — 14 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `http_mime_parse` **(Many-Argument Workhorses)** (@ `facil.io/lib/facil/http/parsers/http_mime_parser.h`) -> Impact: **180.6** | LOC: 212
  * *Intent:* /** * Consumes data from a streaming buffer. * * The data might be partially consumed, in which case the unconsumed data * should be resent to the par...
- `http_sendfile2` **(Many-Argument Workhorses)** (@ `facil.io/lib/facil/http/http.c`) -> Impact: **168.2** | LOC: 228
  * *Intent:* /** * Sends the response headers and the specified file (the response's body). * * Returns -1 eton error and 0 on success. * * AFTER THIS FUNCTION IS ...
- `fio_cli_set_arg` **(Many-Argument Workhorses)** (@ `facil.io/lib/facil/cli/fio_cli.c`) -> Impact: **167.9** | LOC: 182
- `http1_consume_header_transfer_encoding` **(Many-Argument Workhorses)** (@ `facil.io/lib/facil/http/parsers/http1_parser.h`) -> Impact: **155.0** | LOC: 111
- `fio_url_parse` **(Many-Argument Workhorses)** (@ `facil.io/lib/facil/fio.c`) -> Impact: **132.1** | LOC: 217
  * *Intent:* * i.e.: /index.html?page=1#list * * * `host:port/complete_path?query#target` * * i.e.: * example.com/index.html * example.com:8080/index.html * * * `s...
- `Create` **(Defensive Guards)** (@ `src/App.zig`) -> Impact: **107.8** | LOC: 459
  * *Intent:* /// creates an App with custom app context /// /// About App Contexts: /// /// ```zig /// const MyContext = struct { /// // You may (optionally) defin...
- `http_add2hash2` **(Many-Argument Workhorses)** (@ `facil.io/lib/facil/http/http.c`) -> Impact: **104.2** | LOC: 174
  * *Intent:* * * i.e.: * * * "name[]" references a nested Array (nested in the Hash). * * "name[key]" references a nested Hash. * * "name[][key]" references a nest...
- `resp_parse` **(Many-Argument Workhorses)** (@ `facil.io/lib/facil/redis/resp_parser.h`) -> Impact: **94.7** | LOC: 134
  * *Intent:* ***************************************************************************** */ /** * Returns the number of bytes to be resent. i.e., for a return va...
- `FIO_IGNORE_MACRO` **(Many-Argument Workhorses)** (@ `facil.io/lib/facil/http/http.c`) -> Impact: **86.4** | LOC: 128
  * *Intent:* /** * Connects to an HTTP server as a client. * * Upon a successful connection, the `on_response` callback is called with an * empty `http_s*` handler...
- `fio_ltoa` **(Many-Argument Workhorses)** (@ `facil.io/lib/facil/fio.c`) -> Impact: **83.7** | LOC: 153
  * *Intent:* /** * A helper function that writes a signed int64_t to a string. * * No overflow guard is provided, make sure there's at least 68 bytes * available (...

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `facil.io/lib/facil` | 3 | 7863.06 | 34.81% | 40.22% |
| `src/deps` | 1 | 6262.16 | 17.76% | 100.0% |
| `facil.io/lib/facil/fiobj` | 24 | 3734.44 | 17.66% | 19.24% |
| `facil.io/lib/facil/http` | 9 | 3439.54 | 15.93% | 14.2% |
| `src` | 15 | 2668.58 | 10.25% | 12.6% |
| `facil.io/lib/facil/http/parsers` | 4 | 2272.42 | 34.98% | 4.35% |
| `facil.io/tests` | 9 | 1874.82 | 22.88% | 0.0% |
| `facil.io/lib/facil/tls` | 3 | 730.76 | 17.27% | 31.46% |
| `facil.io/lib/facil/redis` | 3 | 693.58 | 18.84% | 20.33% |
| `facil.io/lib/facil/legacy` | 2 | 562.76 | 34.29% | 2.98% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/deps/cimport.zig` -> **100.0%** Exposure
- `facil.io/lib/facil/fio_zig.c` -> **99.9998%** Exposure
- `facil.io/lib/facil/fiobj/fiobj_hash.c` -> **88.9273%** Exposure
- `facil.io/lib/facil/fiobj/fiobj_str.c` -> **75.1487%** Exposure
- `facil.io/lib/facil/fiobj/fiobj_numbers.c` -> **71.3948%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `facil.io/lib/facil/fiobj/fio_siphash.c` -> **100.0%** Exposure
- `facil.io/lib/facil/fiobj/fiobject.c` -> **100.0%** Exposure
- `facil.io/lib/facil/http/http.c` -> **100.0%** Exposure
- `facil.io/lib/facil/http/parsers/http1_parser.h` -> **100.0%** Exposure
- `facil.io/lib/facil/http/parsers/http_mime_parser.h` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/deps/cimport.zig` -> **963** Orphaned Functions | **0** Duplicates
- `facil.io/lib/facil/http/http.c` -> **34** Orphaned Functions | **0** Duplicates
- `facil.io/lib/facil/fio.c` -> **26** Orphaned Functions | **0** Duplicates
- `facil.io/lib/facil/fiobj/fiobj_json.c` -> **13** Orphaned Functions | **0** Duplicates
- `facil.io/lib/facil/redis/redis_engine.c` -> **13** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `examples/middleware/middleware.zig` -> **100.0%** Exposure
- `examples/middleware_with_endpoint/middleware_with_endpoint.zig` -> **100.0%** Exposure
- `src/tests/test_auth.zig` -> **99.9958%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `542` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/deps/cimport.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 15.052)
- **Top Global Matches:** file_cluster_5: 15.052, file_cluster_7: 15.725, file_cluster_14: 16.35
- **Magnitude:** 6262.16 | **LOC:** 5497 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 1.943; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (29.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fio_risky_hash` **(Type Conversions)** (Impact: 76.5)
  * `fiobj_type_is` **(Type Conversions)** (Impact: 42.7)
  * `fiobj_iseq` **(Type Conversions)** (Impact: 24.7)
  * `__glibc_safe_or_unknown_len` **(Compute Cores)** (Impact: 18.1)
  * `fiobj_obj2cstr` **(Type Conversions)** (Impact: 12.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 209
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 378`, Calls & Signatures With Arguments `args: 1113`, Function Declarations `func_start: 1052`, Class / Struct Declarations `class_start: 127`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 795`, State Mutation `state_mutation: 187`, TODO / Stub Markers `planned_debt: 11`, Unreferenced Definitions `unreferenced_by_name: 963`
* *Architecture:* Public / Exported Surface `api: 3857`, Imports & Includes `import: 348`
* *Defense:* Locks & Synchronization `sync_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.943
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `facil.io/lib/facil/fio.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.15)
- **Top Global Matches:** file_cluster_4: 8.15, file_cluster_12: 9.764, file_cluster_16: 10.437
- **Magnitude:** 6258.6 | **LOC:** 11040 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **33** in-repo importer(s); it depends on **24**; blast radius 124.643; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.0%), Complexity Load (formerly Cognitive Load) (61.3%)
- **Documentation Coverage:** 60.8558% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fio_url_parse` **(Many-Argument Workhorses)** (Impact: 132.1)
    * *Intent:* * i.e.: /index.html?page=1#list * * * `host:port/complete_path?query#target` * * i.e.: * example.com...
  * `fio_ltoa` **(Many-Argument Workhorses)** (Impact: 83.7)
    * *Intent:* /** * A helper function that writes a signed int64_t to a string. * * No overflow guard is provided,...
  * `fio_base64_decode` **(Many-Argument Workhorses)** (Impact: 61.0)
    * *Intent:* */
  * `fio_expected_concurrency` **(Many-Argument Workhorses)** (Impact: 53.6)
    * *Intent:* /** * Returns the number of expected threads / processes to be used by facil.io. * * The pointers sh...
  * `fio_flush` **(Compute Cores)** (Impact: 43.2)
    * *Intent:* /** * `fio_flush` attempts to write any remaining data in the internal buffer to * the underlying fi...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 6 instances
* *Amplified Cascading Flux:* 919 instances
* *Manual Memory Allocation (weighted view):* 15
* *State Mutation (weighted view):* 3115
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1069`, Structural Keywords (return/def/void/export) `structural_boundaries: 1343`, Calls & Signatures With Arguments `args: 527`, Function Declarations `func_start: 355`, Class / Struct Declarations `class_start: 79`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 151`, Process Exit, Eval & Shell Execution `high_risk_execution: 16`, State Mutation `state_mutation: 1277`, Commented-Out Code `dead_code: 43`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 212`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 136`, Immutability (const/readonly/final) `immutability_locks: 62`, Resource Cleanup (close/free/dispose) `cleanup: 38`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 124.643
  * `Betweenness (structural):` 0.004471 | `Closeness (structural):` 0.246326
  * `Imports (Out-Degree: 2):` inet.h, ctype.h, errno.h, fio.h, limits.h, netdb.h, in.h, tcp.h...
  * `Imported By (In-Degree: 33):` (Excluded from Brief to save tokens)

### `facil.io/lib/facil/http/http.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.349)
- **Top Global Matches:** file_cluster_4: 5.349, file_cluster_12: 10.533, file_cluster_16: 10.58
- **Magnitude:** 2202.82 | **LOC:** 2714 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **11**; blast radius 7.206; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.8%), Complexity Load (formerly Cognitive Load) (68.4%)
- **Documentation Coverage:** 26.3354% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `http_sendfile2` **(Many-Argument Workhorses)** (Impact: 168.2)
    * *Intent:* /** * Sends the response headers and the specified file (the response's body). * * Returns -1 eton e...
  * `http_add2hash2` **(Many-Argument Workhorses)** (Impact: 104.2)
    * *Intent:* * * i.e.: * * * "name[]" references a nested Array (nested in the Hash). * * "name[key]" references ...
  * `FIO_IGNORE_MACRO` **(Many-Argument Workhorses)** (Impact: 86.4)
    * *Intent:* /** * Connects to an HTTP server as a client. * * Upon a successful connection, the `on_response` ca...
  * `http_set_cookie` **(Many-Argument Workhorses)** (Impact: 71.3)
  * `hex2byte` **(Stateful Encapsulated Methods)** (Impact: 30.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 294 instances
* *State Mutation (weighted view):* 1009
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 347`, Structural Keywords (return/def/void/export) `structural_boundaries: 285`, Calls & Signatures With Arguments `args: 119`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 421`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 59`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 57`, Immutability (const/readonly/final) `immutability_locks: 43`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.206
  * `Betweenness (structural):` 0.009571 | `Closeness (structural):` 0.080321
  * `Imports (Out-Degree: 16):` ctype.h, fcntl.h, fio.h, http1.h, http_internal.h, http_mime_parser.h, signal.h, string.h...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `facil.io/lib/facil/fio.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.653)
- **Top Global Matches:** file_cluster_4: 6.653, file_cluster_15: 8.574, file_cluster_16: 9.481
- **Magnitude:** 1563.34 | **LOC:** 6338 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **39** in-repo importer(s); it depends on **16**; blast radius 85.817; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.7%)
- **Documentation Coverage:** 3.6765% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fio_str_utf8_select` **(Many-Argument Workhorses)** (Impact: 70.5)
    * *Intent:* /** * Takes a UTF-8 character selection information (UTF-8 position and length) and * updates the sa...
  * `fio_str_readfile` **(Many-Argument Workhorses)** (Impact: 46.1)
    * *Intent:* /** * Opens the file `filename` and pastes it's contents (or a slice ot it) at the * end of the Stri...
  * `fio_risky_hash` **(Many-Argument Workhorses)** (Impact: 42.7)
    * *Intent:* /* Computes a facil.io Risky Hash. */
  * `fio_str_replace` **(Many-Argument Workhorses)** (Impact: 36.4)
    * *Intent:* /** * Replaces the data in the String - replacing `old_len` bytes starting at * `start_pos`, with th...
  * `fio_str_capa_assert` **(Many-Argument Workhorses)** (Impact: 24.0)
    * *Intent:* /** * Requires the String to have at least `needed` capacity. Returns the current * state of the Str...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 224 instances
* *State Mutation (weighted view):* 711
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 247`, Structural Keywords (return/def/void/export) `structural_boundaries: 502`, Calls & Signatures With Arguments `args: 267`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 49`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 263`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 320`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 480`, Immutability (const/readonly/final) `immutability_locks: 110`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 85.817
  * `Betweenness (structural):` 0.000864 | `Closeness (structural):` 0.266853
  * `Imports (Out-Degree: 1):` errno.h, fcntl.h, limits.h, in.h, signal.h, stdarg.h, stdint.h, stdio.h...
  * `Imported By (In-Degree: 39):` (Excluded from Brief to save tokens)

### `facil.io/lib/facil/http/parsers/http1_parser.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.658)
- **Top Global Matches:** file_cluster_8: 8.658, file_cluster_6: 16.467, file_cluster_3: 22.775
- **Magnitude:** 925.78 | **LOC:** 874 | **CtrlFlow:** 37.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 2.705; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.7%), Complexity Load (formerly Cognitive Load) (51.5%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `http1_consume_header_transfer_encoding` **(Many-Argument Workhorses)** (Impact: 155.0)
  * `http1_parse` **(Many-Argument Workhorses)** (Impact: 78.5)
    * *Intent:* * Returns the amount of data actually consumed by the parser. * * The value 0 indicates there wasn't...
  * `http1_consume_request_line` **(Many-Argument Workhorses)** (Impact: 65.0)
  * `http1_consume_body_chunked` **(Many-Argument Workhorses)** (Impact: 52.9)
  * `http1_atol16` **(Stateful Encapsulated Methods)** (Impact: 37.9)
    * *Intent:* /** Converts a String to a number using base 16, overflow limited to 113bytes */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 108 instances
* *State Mutation (weighted view):* 328
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 142`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 112`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 20`, Immutability (const/readonly/final) `immutability_locks: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.705
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.046185
  * `Imports (Out-Degree: 0):` assert.h, stddef.h, stdint.h, stdio.h, stdlib.h, string.h, types.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `facil.io/lib/facil/fiobj/fiobj_data.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.717)
- **Top Global Matches:** file_cluster_4: 6.717, file_cluster_12: 9.075, file_cluster_16: 9.088
- **Magnitude:** 764.6 | **LOC:** 1184 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 2.808; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.5%), Complexity Load (formerly Cognitive Load) (43.5%)
- **Documentation Coverage:** 35.4917% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fiobj_data_test` **(I/O & Config Routines)** (Impact: 35.9)
  * `fiobj_data_seek` **(Compute Cores)** (Impact: 33.8)
    * *Intent:* /** * Moves the reading position to the requested position. */
  * `fiobj_data_puts` **(Many-Argument Workhorses)** (Impact: 23.8)
    * *Intent:* /** * Writes `length` bytes at the end of the IO stream, ignoring the reading * position, adding an ...
  * `fiobj_data_read2ch_file` **(Many-Argument Workhorses)** (Impact: 23.3)
  * `swallow_ch` **(Many-Argument Workhorses)** (Impact: 22.5)
    * *Intent:* /** * This seems to be faster on some systems, especially for smaller distances. * * On newer system...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 85 instances
* *State Mutation (weighted view):* 259
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 174`, Structural Keywords (return/def/void/export) `structural_boundaries: 161`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 13`, State Mutation `state_mutation: 89`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 24`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 24`, Immutability (const/readonly/final) `immutability_locks: 25`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.808
  * `Betweenness (structural):` 0.001276 | `Closeness (structural):` 0.070212
  * `Imports (Out-Degree: 7):` assert.h, errno.h, fcntl.h, fio.h, fio_tmpfile.h, fiobj_data.h, fiobj_str.h, string.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `facil.io/lib/facil/http/parsers/hpack.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.141)
- **Top Global Matches:** file_cluster_6: 6.141, file_cluster_4: 10.869, file_cluster_8: 15.025
- **Magnitude:** 727.62 | **LOC:** 1924 | **CtrlFlow:** 8.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.943; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.1%), Complexity Load (formerly Cognitive Load) (29.7%)
- **Documentation Coverage:** 96.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `hpack_test` **(I/O & Config Routines)** (Impact: 73.3)
  * `huffman__print_tree` **(I/O & Config Routines)** (Impact: 37.4)
  * `hpack_huffman_pack` **(Many-Argument Workhorses)** (Impact: 35.1)
  * `hpack_huffman_unpack` **(Many-Argument Workhorses)** (Impact: 24.0)
    * *Intent:* ***************************************************************************** */
  * `hpack_int_pack` **(Many-Argument Workhorses)** (Impact: 22.5)
    * *Intent:* ***************************************************************************** */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 137 instances
* *State Mutation (weighted view):* 422
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 127`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 27`, State Mutation `state_mutation: 148`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 15`, Immutability (const/readonly/final) `immutability_locks: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.943
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` fio.h, inttypes.h, stdint.h, stdio.h, stdlib.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `facil.io/lib/facil/fiobj/mustache_parser.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.894)
- **Top Global Matches:** file_cluster_4: 5.894, file_cluster_16: 8.894, file_cluster_15: 10.373
- **Magnitude:** 693.42 | **LOC:** 1543 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 4.594; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.3%), Complexity Load (formerly Cognitive Load) (44.8%)
- **Documentation Coverage:** 65.9733% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mustache__load_file` **(Many-Argument Workhorses)** (Impact: 66.9)
  * `mustache__write_escaped` **(Many-Argument Workhorses)** (Impact: 29.1)
    * *Intent:* /** * used internally to write escaped text rather than clear text. */
  * `mustache_write_text` **(Stateful Encapsulated Methods)** (Impact: 21.5)
    * *Intent:* /** * This helper function should be used to write text to the output * stream (often used within th...
  * `mustache__load_data` **(Many-Argument Workhorses)** (Impact: 20.1)
  * `mustache__push_text_instruction` **(Many-Argument Workhorses)** (Impact: 14.2)
    * *Intent:* /* pushes text and padding instruction to the instruction array */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 132 instances
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 449
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 155`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 185`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 15`, Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 40`, Immutability (const/readonly/final) `immutability_locks: 25`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.594
  * `Betweenness (structural):` 0.000168 | `Closeness (structural):` 0.054217
  * `Imports (Out-Degree: 1):` ctype.h, errno.h, fcntl.h, stdint.h, stdio.h, stdlib.h, string.h, strings.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/fio.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 10.887)
- **Top Global Matches:** file_cluster_14: 10.887, file_cluster_7: 12.094, file_cluster_5: 12.254
- **Magnitude:** 551.54 | **LOC:** 592 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **1**; blast radius 31.705; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (80.8%), Test Surface (formerly Verification) (80.0%), Dead Code Surface (formerly Dead Code) (15.5%)
- **Documentation Coverage:** 85.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fiobj_type_is` **(Type Conversions)** (Impact: 42.7)
  * `fiobj_obj2cstr` **(Type Conversions)** (Impact: 12.4)
  * `fiobj_type` **(Type Conversions)** (Impact: 11.8)
  * `fiobj_obj2num` **(Type Conversions)** (Impact: 11.7)
  * `fiobj_each1` **(Type Conversions)** (Impact: 11.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 163`, Function Declarations `func_start: 137`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 125`, Commented-Out Code `dead_code: 6`
* *Architecture:* Public / Exported Surface `api: 210`, Imports & Includes `import: 13`
* *Defense:* Documentation Blocks `doc: 33`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 31.705
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.146517
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `facil.io/tests/collisions.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.284)
- **Top Global Matches:** file_cluster_4: 7.284, file_cluster_16: 7.399, file_cluster_12: 7.999
- **Magnitude:** 547.04 | **LOC:** 894 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.943; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (72.7%), Complexity Load (formerly Cognitive Load) (33.5%), Dead Code Surface (formerly Dead Code) (10.0%), Connectivity (formerly Api Exposure) (2.2%)
- **Documentation Coverage:** 84.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fio_risky_hash2` **(Many-Argument Workhorses)** (Impact: 42.5)
    * *Intent:* /* Computes a facil.io Risky Hash. */
  * `fio_risky_hash_old` **(Many-Argument Workhorses)** (Impact: 33.2)
  * `counter` **(Stateful Encapsulated Methods)** (Impact: 26.9)
  * `add_bad4xxhash` **(I/O & Config Routines)** (Impact: 14.3)
    * *Intent:* * U64 v4 = seed - PRIME64_1; * * do { * v1 += XXH_get64bits(p) * PRIME64_2; * p += 8; * v1 = XXH_rot...
  * `load_words` **(I/O & Config Routines)** (Impact: 13.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 73 instances
* *State Mutation (weighted view):* 303
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 157`, Commented-Out Code `dead_code: 8`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.943
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` fio.h, fio_cli.h, xxhash.c, xxhash.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `facil.io/lib/facil/legacy/fio_mem.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.509)
- **Top Global Matches:** file_cluster_16: 7.509, file_cluster_12: 7.698, file_cluster_4: 8.14
- **Magnitude:** 538.82 | **LOC:** 807 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 55.135; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.8%), Complexity Load (formerly Cognitive Load) (68.6%)
- **Documentation Coverage:** 84.7458% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fio_memcpy` **(Many-Argument Workhorses)** (Impact: 39.6)
    * *Intent:* ***************************************************************************** */
  * `sys_realloc` **(Stateful Encapsulated Methods)** (Impact: 15.5)
  * `fio_realloc2` **(Many-Argument Workhorses)** (Impact: 15.3)
    * *Intent:* /** * Re-allocates memory. An attept to avoid copying the data is made only for big * memory allocat...
  * `arena_lock` **(Stateful Encapsulated Methods)** (Impact: 15.0)
    * *Intent:* ***************************************************************************** */ /* returned a locke...
  * `fio_malloc_test` **(I/O & Config Routines)** (Impact: 14.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 97 instances
* *Manual Memory Allocation (weighted view):* 8
* *State Mutation (weighted view):* 313
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 143`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 119`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 22`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 16`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 55.135
  * `Betweenness (structural):` 0.002227 | `Closeness (structural):` 0.150441
  * `Imports (Out-Degree: 2):` fio_mem.h, pthread.h, mman.h, time.h, unistd.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `facil.io/lib/facil/tls/fio_tls_openssl.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.423)
- **Top Global Matches:** file_cluster_12: 8.423, file_cluster_4: 8.867, file_cluster_7: 10.419
- **Magnitude:** 481.3 | **LOC:** 1017 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.943; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.9%), Debt Markers (formerly Tech Debt) (54.3%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fio_tls_handshake` **(Many-Argument Workhorses)** (Impact: 56.5)
  * `fio_tls_build_context` **(Compute Cores)** (Impact: 37.6)
    * *Intent:* /** Called when the library specific data for the context should be built */
  * `fio_tls_read` **(Stateful Encapsulated Methods)** (Impact: 30.4)
    * *Intent:* /* TODO: this is an example implementation - fix for specific library. */ /** * Implement reading fr...
  * `fio_tls_write` **(Stateful Encapsulated Methods)** (Impact: 30.4)
    * *Intent:* /** * Implement writing to a file descriptor. Should behave like the file system * `write` call. * *...
  * `fio_tls_cert_add` **(Many-Argument Workhorses)** (Impact: 21.0)
    * *Intent:* /** * Adds a certificate a new SSL/TLS context / settings object. */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 38 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 126
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 103`, Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 50`, Commented-Out Code `dead_code: 12`, TODO / Stub Markers `planned_debt: 12`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 22`, Immutability (const/readonly/final) `immutability_locks: 23`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.943
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` fio.h, fio_tls.h, bio.h, err.h, ssl.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `facil.io/lib/facil/http/http1.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.995)
- **Top Global Matches:** file_cluster_12: 6.995, file_cluster_16: 7.079, file_cluster_4: 9.126
- **Magnitude:** 460.46 | **LOC:** 910 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 2.56; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.9%), Complexity Load (formerly Cognitive Load) (34.8%)
- **Documentation Coverage:** 41.6978% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `headers2str` **(Stateful Encapsulated Methods)** (Impact: 57.5)
  * `http1_consume_data` **(Stateful Encapsulated Methods)** (Impact: 26.3)
    * *Intent:* ***************************************************************************** */
  * `http1_http2websocket_server` **(Stateful Encapsulated Methods)** (Impact: 17.9)
  * `http1_new` **(Many-Argument Workhorses)** (Impact: 17.2)
    * *Intent:* ***************************************************************************** */ /** Creates an HTTP...
  * `http1_on_body_chunk` **(Stateful Encapsulated Methods)** (Impact: 15.0)
    * *Intent:* /** called when a body chunk is parsed. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 132
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 56`, Commented-Out Code `dead_code: 4`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 7`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 26`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.56
  * `Betweenness (structural):` 0.002356 | `Closeness (structural):` 0.050201
  * `Imports (Out-Degree: 14):` assert.h, fio.h, fiobj.h, http1.h, http1_parser.h, http_internal.h, stddef.h, websockets.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `facil.io/lib/facil/http/parsers/http_mime_parser.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.198)
- **Top Global Matches:** file_cluster_3: 7.198, file_cluster_8: 21.076, file_cluster_6: 33.901
- **Magnitude:** 439.44 | **LOC:** 351 | **CtrlFlow:** 35.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 2.532; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (48.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `http_mime_parse` **(Many-Argument Workhorses)** (Impact: 180.6)
    * *Intent:* /** * Consumes data from a streaming buffer. * * The data might be partially consumed, in which case...
  * `http_mime_parser_init` **(Stateful Encapsulated Methods)** (Impact: 21.6)
    * *Intent:* ***************************************************************************** */ /** takes the HTTP ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 75 instances
* *State Mutation (weighted view):* 231
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 81`, Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 10`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.532
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.05607
  * `Imports (Out-Degree: 0):` stdint.h, stdlib.h, string.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `facil.io/tests/random.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.518)
- **Top Global Matches:** file_cluster_16: 5.518, file_cluster_15: 8.287, file_cluster_17: 8.728
- **Magnitude:** 438.56 | **LOC:** 735 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 1.943; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (78.0%), Complexity Load (formerly Cognitive Load) (35.1%), Connectivity (formerly Api Exposure) (0.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Compute Cores)** (Impact: 23.1)
  * `scan_batch` **(Many-Argument Workhorses)** (Impact: 22.3)
  * `run_test` **(Stateful Encapsulated Methods)** (Impact: 21.5)
  * `compute_pvalue` **(Compute Cores)** (Impact: 18.8)
  * `scan_batch` **(Stateful Encapsulated Methods)** (Impact: 13.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 83 instances
* *State Mutation (weighted view):* 263
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 19`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 97`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.943
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` assert.h, fcntl.h, fio.h, float.h, inttypes.h, math.h, stdbool.h, stdio.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `facil.io/lib/facil/redis/redis_engine.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.196)
- **Top Global Matches:** file_cluster_12: 7.196, file_cluster_16: 7.781, file_cluster_7: 9.371
- **Magnitude:** 433.26 | **LOC:** 955 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 2.583; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.6%), Debt Markers (formerly Tech Debt) (61.0%)
- **Documentation Coverage:** 56.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fiobj2resp___internal` **(Compute Cores)** (Impact: 23.0)
    * *Intent:* ***************************************************************************** */
  * `FIO_IGNORE_MACRO` **(Compute Cores)** (Impact: 23.0)
  * `resp_on_sub_message` **(Stateful Encapsulated Methods)** (Impact: 18.9)
    * *Intent:* ***************************************************************************** */ /** a local static ...
  * `redis_on_close` **(C Struct Operations)** (Impact: 15.6)
    * *Intent:* /** Called when the connection was closed, but will not run concurrently */
  * `redis_on_connect` **(C Struct Operations)** (Impact: 14.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 159
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 146`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 81`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 25`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.583
  * `Betweenness (structural):` 0.001565 | `Closeness (structural):` 0.019277
  * `Imports (Out-Degree: 12):` fio.h, fiobj.h, redis_engine.h, resp_parser.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `facil.io/lib/facil/http/websockets.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.224)
- **Top Global Matches:** file_cluster_12: 7.224, file_cluster_7: 8.67, file_cluster_5: 9.41
- **Magnitude:** 424.26 | **LOC:** 732 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **12**; blast radius 2.817; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.4%), Debt Markers (formerly Tech Debt) (38.8%)
- **Documentation Coverage:** 60.8093% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `websocket_on_pubsub_message_direct_internal` **(Stateful Encapsulated Methods)** (Impact: 23.1)
  * `websocket_write_impl` **(Stateful Encapsulated Methods)** (Impact: 20.9)
  * `websocket_attach` **(Many-Argument Workhorses)** (Impact: 19.4)
  * `websocket_optimize4broadcasts` **(Stateful Encapsulated Methods)** (Impact: 18.9)
    * *Intent:* * consumption (minimize duplication or WebSocket network data). * * This function allows enablement ...
  * `websocket_on_unwrapped` **(Stateful Encapsulated Methods)** (Impact: 18.1)
    * *Intent:* ***************************************************************************** */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 148
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 139`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 58`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 13`
* *Defense:* Documentation Blocks `doc: 24`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.817
  * `Betweenness (structural):` 0.001825 | `Closeness (structural):` 0.043812
  * `Imports (Out-Degree: 8):` inet.h, endian.h, errno.h, fio.h, fiobj.h, http.h, http_internal.h, stdio.h...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/request.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.751)
- **Top Global Matches:** file_cluster_12: 7.751, file_cluster_4: 9.16, file_cluster_15: 10.18
- **Magnitude:** 423.06 | **LOC:** 947 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 8.838; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (68.6%), Mutation Surface (formerly State Flux) (56.8%), Guard Balance (formerly Safety Score) (45.3%)
- **Documentation Coverage:** 18.2796% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseBinfilesFrom` **(Many-Argument Workhorses)** (Impact: 53.0)
  * `setCookie` **(Type Conversions)** (Impact: 30.6)
    * *Intent:* /// Set a response cookie
  * `parseAcceptHeaders` **(Defensive Guards)** (Impact: 28.2)
    * *Intent:* /// Parses `Accept:` http header into `list`, ordered from highest q factor to lowest
  * `getParamSlice` **(Defensive Guards)** (Impact: 11.2)
    * *Intent:* /// similar to getParamStr, except it will return the part of the querystring /// after the equals s...
  * `format` **(Defensive Guards)** (Impact: 9.2)
    * *Intent:* /// format function for printing file upload data
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 6 instances
* *Amplified Cascading Flux:* 11 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 22`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 61`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 65`, Documentation Blocks `doc: 157`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.838
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.131041
  * `Imports (Out-Degree: 4):` fio.zig, http.zig, std, util.zig, zap.zig
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `facil.io/lib/facil/cli/fio_cli.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.519)
- **Top Global Matches:** file_cluster_8: 7.519, file_cluster_6: 11.725, file_cluster_4: 20.032
- **Magnitude:** 418.82 | **LOC:** 432 | **CtrlFlow:** 33.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **7**; blast radius 6.892; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.7%), Guard Balance (formerly Safety Score) (67.1%)
- **Documentation Coverage:** 61.5385% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fio_cli_set_arg` **(Many-Argument Workhorses)** (Impact: 167.9)
  * `AVOID_MACRO` **(Many-Argument Workhorses)** (Impact: 61.7)
  * `fio_cli_get_line_type` **(Stateful Encapsulated Methods)** (Impact: 29.4)
  * `fio_cli_map_line2alias` **(Stateful Encapsulated Methods)** (Impact: 13.9)
    * *Intent:* ***************************************************************************** */
  * `fio_cli_unnamed` **(Compute Cores)** (Impact: 4.6)
    * *Intent:* /** Returns the unrecognized argument using a 0 based `index`. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 113
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 88`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 39`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.892
  * `Betweenness (structural):` 0.000265 | `Closeness (structural):` 0.084714
  * `Imports (Out-Degree: 3):` fio.h, fio_cli.h, stdint.h, stdio.h, stdlib.h, string.h, strings.h
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `facil.io/lib/facil/fiobj/fiobj_json.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.575)
- **Top Global Matches:** file_cluster_4: 7.575, file_cluster_6: 10.482, file_cluster_12: 11.74
- **Magnitude:** 412.96 | **LOC:** 623 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 3.019; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.2%), Complexity Load (formerly Cognitive Load) (59.3%)
- **Documentation Coverage:** 24.7124% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fiobj_obj2json_task` **(Many-Argument Workhorses)** (Impact: 53.3)
  * `write_safe_str` **(Many-Argument Workhorses)** (Impact: 46.2)
    * *Intent:* ***************************************************************************** */ /** Writes a JSON f...
  * `fiobj_obj2json2` **(Many-Argument Workhorses)** (Impact: 13.1)
    * *Intent:* /** * Formats an object into a JSON string, appending the JSON string to an * existing String. Remem...
  * `fiobj_json_add2parser` **(Stateful Encapsulated Methods)** (Impact: 13.0)
    * *Intent:* ***************************************************************************** */
  * `fiobj_json2obj` **(Compute Cores)** (Impact: 6.6)
    * *Intent:* ***************************************************************************** */ /** * Parses JSON, ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 65 instances
* *State Mutation (weighted view):* 219
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 89`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 17`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.019
  * `Betweenness (structural):` 0.001329 | `Closeness (structural):` 0.074042
  * `Imports (Out-Degree: 10):` assert.h, ctype.h, fio.h, fio_json_parser.h, fiobj_json.h, math.h, stdlib.h, string.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `facil.io/lib/facil/fiobj/fiobject.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.086)
- **Top Global Matches:** file_cluster_16: 6.086, file_cluster_15: 6.855, file_cluster_12: 8.02
- **Magnitude:** 354.52 | **LOC:** 621 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **10**; blast radius 12.293; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.6%), Complexity Load (formerly Cognitive Load) (57.5%)
- **Documentation Coverage:** 66.7556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fiobj_each2` **(Many-Argument Workhorses)** (Impact: 24.0)
    * *Intent:* * (unlike `fiobj_each2`). * * The callback task function must accept an object and an opaque user po...
  * `fiobj_iseq____internal_complex__` **(Compute Cores)** (Impact: 17.5)
    * *Intent:* /** used internally for complext nested tests (Array / Hash types) */
  * `fiobj_iseq_simple` **(Stateful Encapsulated Methods)** (Impact: 14.5)
  * `fiobj_dealloc_task` **(Stateful Encapsulated Methods)** (Impact: 11.2)
    * *Intent:* ***************************************************************************** */
  * `fiobj_task_wrapper` **(C Struct Operations)** (Impact: 7.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 70 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 215
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 75`, Commented-Out Code `dead_code: 5`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.293
  * `Betweenness (structural):` 0.00249 | `Closeness (structural):` 0.125019
  * `Imports (Out-Degree: 9):` fio.h, fiobj_ary.h, fiobj_hash.h, fiobj_numbers.h, fiobject.h, stdarg.h, stdint.h, stdio.h...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/App.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.592)
- **Top Global Matches:** file_cluster_12: 8.592, file_cluster_4: 9.059, file_cluster_5: 9.883
- **Magnitude:** 350.02 | **LOC:** 501 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 10.424; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (61.0%), Guard Balance (formerly Safety Score) (44.7%), Mutation Surface (formerly State Flux) (36.9%), Complexity Load (formerly Cognitive Load) (19.6%)
- **Documentation Coverage:** 49.3671% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Create` **(Defensive Guards)** (Impact: 107.8)
    * *Intent:* /// creates an App with custom app context /// /// About App Contexts: /// /// ```zig /// const MyCo...
  * `checkEndpointType` **(I/O & Config Routines)** (Impact: 25.2)
  * `onRequest` **(Defensive Guards)** (Impact: 21.4)
  * `onRequest` **(Defensive Guards)** (Impact: 20.2)
  * `Authenticating` **(Defensive Guards)** (Impact: 18.1)
    * *Intent:* /// Wrap an endpoint with an Authenticator
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 5 instances
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 8`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 27`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 55`, Locks & Synchronization `sync_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.424
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.135612
  * `Imports (Out-Degree: 1):` std, zap.zig
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/http_auth.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.983)
- **Top Global Matches:** file_cluster_4: 6.983, file_cluster_6: 10.177, file_cluster_15: 12.223
- **Magnitude:** 342.98 | **LOC:** 615 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 15.276; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (68.3%), Guard Balance (formerly Safety Score) (35.0%), Debt Markers (formerly Tech Debt) (13.3%), Complexity Load (formerly Cognitive Load) (4.8%)
- **Documentation Coverage:** 14.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `UserPassSession` **(Defensive Guards)** (Impact: 65.5)
    * *Intent:* /// /// Comptime Parameters: /// /// - `Lookup` must implement .get([]const u8) -> []const u8 for us...
  * `_internal_authenticateRequest` **(Defensive Guards)** (Impact: 42.6)
  * `Basic` **(Defensive Guards)** (Impact: 39.4)
    * *Intent:* /// HTTP Basic Authentication RFC 7617. /// "Authorization: Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==" /// ...
  * `authenticateUserPass` **(Defensive Guards)** (Impact: 20.3)
    * *Intent:* /// Use this to decode the auth_header into user:pass, lookup pass in lookup. /// Note: usually, you...
  * `logout` **(Defensive Guards)** (Impact: 13.8)
    * *Intent:* /// Check for session token cookie, remove the token from the valid tokens
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 17 instances
* *Manual Memory Allocation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* Public / Exported Surface `api: 30`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 56`, Documentation Blocks `doc: 132`, Locks & Synchronization `sync_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.276
  * `Betweenness (structural):` 0.000134 | `Closeness (structural):` 0.135612
  * `Imports (Out-Degree: 1):` std, zap.zig
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `facil.io/tests/slowloris.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.883)
- **Top Global Matches:** file_cluster_8: 6.883, file_cluster_6: 17.22, file_cluster_3: 20.116
- **Magnitude:** 315.26 | **LOC:** 548 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **28**; blast radius 1.943; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (64.3%), Concurrency Surface (formerly Concurrency) (53.6%), Complexity Load (formerly Cognitive Load) (29.8%), Dead Code Surface (formerly Dead Code) (8.8%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Many-Argument Workhorses)** (Impact: 50.1)
    * *Intent:* ***************************************************************************** */
  * `test_server` **(Compute Cores)** (Impact: 28.4)
    * *Intent:* ***************************************************************************** */
  * `attack_server` **(Compute Cores)** (Impact: 25.4)
    * *Intent:* ***************************************************************************** */
  * `wait__internal` **(C Struct Operations)** (Impact: 18.6)
    * *Intent:* ***************************************************************************** */ /** Waits for socke...
  * `test_server_task` **(Stateful Encapsulated Methods)** (Impact: 15.5)
    * *Intent:* /* a single tester thread */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 44 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 78`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 46`, Commented-Out Code `dead_code: 4`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 9`, Test Assertions `test: 8`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.943
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` inet.h, ctype.h, errno.h, fcntl.h, limits.h, netdb.h, in.h, tcp.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `facil.io/lib/facil/fiobj/fio_json_parser.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.346)
- **Top Global Matches:** file_cluster_8: 7.346, file_cluster_6: 17.552, file_cluster_3: 20.131
- **Magnitude:** 303.04 | **LOC:** 688 | **CtrlFlow:** 29.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 2.406; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.3%), Complexity Load (formerly Cognitive Load) (47.4%)
- **Documentation Coverage:** 45.8945% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `seek2marker` **(Many-Argument Workhorses)** (Impact: 31.3)
    * *Intent:* ***************************************************************************** */ /** * finds the fir...
  * `utf8_from_u32` **(Stateful Encapsulated Methods)** (Impact: 11.4)
    * *Intent:* /* converts a uint32_t to UTF-8 and returns the number of bytes written */
  * `seek2eos` **(Stateful Encapsulated Methods)** (Impact: 7.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 78 instances
* *State Mutation (weighted view):* 239
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 132`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 83`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 22`, Immutability (const/readonly/final) `immutability_locks: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.406
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.056902
  * `Imports (Out-Degree: 0):` ctype.h, math.h, stdint.h, stdio.h, stdlib.h, string.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `facil.io/lib/facil/http/http1.c` (C) | Magnitude: 460.46 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 606), Pointers & Addressing (pointers: 387), Structural Keywords (return/def/void/export) (structural_boundaries: 99), Branches & Conditionals (branch: 83)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `examples/endpoint_auth/endpoint_auth.zig` (ZIG) | Magnitude: 12.22 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Variable Declarations (core_var_decl: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 8), snake_case Names (design_snake_case: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `facil.io/lib/facil/http/http_internal.c` (C) | Magnitude: 132.84 | Delta: **0.104** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1181), Calls & Signatures With Arguments (args: 72), Variable Declarations (core_var_decl: 43), State Mutation (state_mutation: 36)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `facil.io/tests/parse_url.c` (C) | Magnitude: 5.92 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Explicit Casts & Conversions (explicit_casts: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Branches & Conditionals (branch: 1)
- `examples/app/auth.zig` (ZIG) | Magnitude: 17.74 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 9)
- `facil.io/makefile` (MAKEFILE) | Magnitude: 110.26 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 203), Structural Keywords (return/def/void/export) (structural_boundaries: 131), File & Network I/O (io: 102), Variable Declarations (core_var_decl: 62)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `facil.io/tests/collisions.c` (C) | Magnitude: 547.04 | Delta: **0.115** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 552), State Mutation (state_mutation: 157), Bitwise Operations (bitwise_ops: 140), Pointers & Addressing (pointers: 123)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/zap.zig` -> **Severity: 1.405** (Bridge: 0.0198 * Flux: 70.9739%)
- `facil.io/lib/facil/http/http.c` -> **Severity: 0.957** (Bridge: 0.0096 * Flux: 100.0%)
- `facil.io/lib/facil/fio.c` -> **Severity: 0.447** (Bridge: 0.0045 * Flux: 99.9997%)
- `facil.io/lib/facil/fiobj/fiobject.c` -> **Severity: 0.249** (Bridge: 0.0025 * Flux: 100.0%)
- `facil.io/lib/facil/http/http1.c` -> **Severity: 0.234** (Bridge: 0.0024 * Flux: 99.1774%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `facil.io/lib/facil/fio.c` -> **Severity: 17.479** (Embedded: 0.2463 * Error Risk: 70.9608%)
- `facil.io/lib/facil/fio.h` -> **Severity: 16.735** (Embedded: 0.2669 * Error Risk: 62.7108%)
- `src/fio.zig` -> **Severity: 11.843** (Embedded: 0.1465 * Error Risk: 80.8309%)
- `src/zap.zig` -> **Severity: 11.363** (Embedded: 0.2535 * Error Risk: 44.8187%)
- `facil.io/lib/facil/legacy/fio_mem.c` -> **Severity: 11.253** (Embedded: 0.1504 * Error Risk: 74.799%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `facil.io/lib/facil/fio.c` -> **Severity: 7585.249** (Blast Radius: 124.643 * Doc Risk: 60.8558%)
- `facil.io/lib/facil/legacy/fio_mem.c` -> **Severity: 4672.46** (Blast Radius: 55.135 * Doc Risk: 84.7458%)
- `src/fio.zig` -> **Severity: 2694.925** (Blast Radius: 31.705 * Doc Risk: 85.0%)
- `facil.io/lib/facil/fiobj/fiobject.h` -> **Severity: 962.974** (Blast Radius: 29.725 * Doc Risk: 32.3961%)
- `facil.io/lib/facil/fiobj/fiobject.c` -> **Severity: 820.627** (Blast Radius: 12.293 * Doc Risk: 66.7556%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 619 literal sites + 1 sites through wrappers = 620
- **`memory_alloc`:** 176 literal sites + 19 sites through wrappers = 195
- **`panics_and_aborts`:** 138 literal sites + 8 sites through wrappers = 146

- `FIO_MALLOC` (macro, memory_alloc, primitive): 7 call sites in 1 files -- `facil.io/lib/facil/fio.h`
- `fio_ls_push` (function, memory_alloc, via FIO_MALLOC): 4 call sites in 4 files -- `facil.io/lib/facil/fio.h`
- `fio_str_new2` (function, memory_alloc, via FIO_MALLOC): 4 call sites in 3 files -- `facil.io/lib/facil/fio.h`
- `fio_tls_accept` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `facil.io/lib/facil/fio.c`
- `fio_tls_connect` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `facil.io/lib/facil/fio.c`
- `fio_tls_destroy` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `facil.io/lib/facil/fio.c`
- `fio_tls_dup` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `facil.io/lib/facil/fio.c`
- `resize_ws_buffer` (function, memory_alloc, primitive): 2 call sites in 1 files -- `facil.io/lib/facil/http/websockets.c`
- `FIO_REALLOC` (macro, memory_alloc, primitive): 1 call sites in 1 files -- `facil.io/lib/facil/fio.h`
- `create_ws_buffer` (function, memory_alloc, primitive): 1 call sites in 1 files -- `facil.io/lib/facil/http/websockets.c`
- `http_tests` (function, debug_prints, primitive): 1 call sites in 1 files -- `facil.io/lib/facil/http/http.c`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 7205 call pairs -- scoped 41.9%, unique 0.9%, ambiguous 3.2%, external 54.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 5259 | 47.8% | 1.3% | 2.1% | 48.8% |
| zig | 1856 | 26.3% | 0.0% | 6.6% | 67.1% |
| html | 49 | 28.6% | 0.0% | 0.0% | 71.4% |
| javascript | 28 | 7.1% | 0.0% | 0.0% | 92.9% |
| shell | 13 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 102 source files by call graph, 32 headers by include count, 33 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/zap.zig` | 34 (+2 possible) | 50 | 2 |
| `facil.io/lib/facil/fio.c` | 27 (+6 possible) | 139 | 335 |
| `facil.io/lib/facil/fiobj/fiobj_str.c` | 15 | 66 | 58 |
| `facil.io/lib/facil/cli/fio_cli.c` | 14 | 26 | 15 |
| `facil.io/lib/facil/http/http.c` | 11 | 34 | 63 |

| Header | Files that include it |
|---|---|
| `facil.io/lib/facil/fio.h` | 39 |
| `facil.io/lib/facil/cli/fio_cli.h` | 15 |
| `facil.io/lib/facil/fiobj/fiobject.h` | 14 |
| `facil.io/lib/facil/http/http.h` | 12 |
| `facil.io/lib/facil/fiobj/fiobj.h` | 7 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| openssl | 2 | 63 | 57 |
| xxhash.c | 1 | 1 | 0 |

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
