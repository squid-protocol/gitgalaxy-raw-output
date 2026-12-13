# ARCHITECTURAL_BRIEF: jeepney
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
- **Scope:** 53 analyzed artifact(s), 3057 LOC.
- **Load-bearing artifact:** `jeepney-0.9.0/jeepney/wrappers.py` -- 33 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `jeepney-0.9.0/jeepney/io/blocking.py` -- pulls in 17 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `jeepney-0.9.0/jeepney/low_level.py` at magnitude 651.76 (structural weight, not risk).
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
| Total Artifacts | 79 |
| Analyzed Artifacts (Scanned) | 53 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 26 |
| Total LOC | 3057 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 67.1% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2324 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1781 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.6129 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 6 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 50 | 2864 | 94.3% |
| MAKEFILE | 1 | 193 | 1.9% |
| PLAINTEXT | 1 | 0 | 1.9% |
| XML | 1 | 0 | 1.9% |

## 4.1 SOURCE ENCODINGS
All 53 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Parameter Forwarders Files 19%, Declarative / Non-Code 17%, Large Core Modules (2) 17%, Data / Markup / Trivial 13%, Large Core Modules (3) 13%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 52 | 98.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1 | 1.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 26*

**Composition by Extension & Reason:**
- `.rst`: 18x Excluded (Unsupported Extension: '.rst')
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 355 LOC), 1x Excluded (Machine-Generated Source Code Signature: 171 LOC), 1x Excluded (Machine-Generated Source Code Signature: 239 LOC)
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 31.5 | 30.9 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 79.7 | 50.9 | 54.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 77.4 | 2.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 9.6 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 79.5 | 15.1 | 5.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 38.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 19.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 67.6 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 26 | 12 | 2 | `jeepney-0.9.0/jeepney/low_level.py` |
| cleanup | 159 | 40 | 8 | `jeepney-0.9.0/jeepney/io/trio.py` |
| guards | 226 | 25 | 13 | `jeepney-0.9.0/jeepney/io/trio.py` |
| danger | 88 | 17 | 4 | `jeepney-0.9.0/jeepney/low_level.py` |
| concurrency | 275 | 28 | 9 | `jeepney-0.9.0/jeepney/io/trio.py` |
| connectivity | 345 | 39 | 23 | `jeepney-0.9.0/jeepney/low_level.py` |
| io | 34 | 18 | 2 | `jeepney-0.9.0/jeepney/tests/test_fds.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 5 | 4 | 0 | `jeepney-0.9.0/jeepney/io/blocking.py` |
| serialization | 0 | 0 | 0 | - |
| regex | 7 | 2 | 0 | `jeepney-0.9.0/jeepney/wrappers.py` |
| events | 25 | 10 | 2 | `jeepney-0.9.0/jeepney/io/trio.py` |
| tests | 106 | 12 | 9 | `jeepney-0.9.0/jeepney/tests/test_wrappers.py` |
| docs | 123 | 29 | 13 | `jeepney-0.9.0/jeepney/io/trio.py` |
| debt | 132 | 29 | 4 | `jeepney-0.9.0/docs/Makefile` |
| mutation | 1400 | 48 | 51 | `jeepney-0.9.0/jeepney/low_level.py` |
| dead_code | 71 | 15 | 5 | `jeepney-0.9.0/jeepney/tests/test_low_level.py` |
| credential | 0 | 0 | 0 | - |
| threat | 9 | 1 | 0 | `jeepney-0.9.0/jeepney/tests/test_low_level.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **1.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `jeepney-0.9.0/jeepney/tests/test_fds.py` (Hits: 6)
- `jeepney-0.9.0/jeepney/io/asyncio.py` (Hits: 5)
- `jeepney-0.9.0/jeepney/fds.py` (Hits: 3)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **wrappers.py** (`jeepney-0.9.0/jeepney/wrappers.py`) — 33 inbound connections
2. **__init__.py** (`jeepney-0.9.0/jeepney/__init__.py`) — 31 inbound connections
3. **blocking.py** (`jeepney-0.9.0/jeepney/io/blocking.py`) — 12 inbound connections
4. **fds.py** (`jeepney-0.9.0/jeepney/fds.py`) — 11 inbound connections
5. **low_level.py** (`jeepney-0.9.0/jeepney/low_level.py`) — 7 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **blocking.py** (`jeepney-0.9.0/jeepney/io/blocking.py`) — 17 outbound dependencies
2. **trio.py** (`jeepney-0.9.0/jeepney/io/trio.py`) — 17 outbound dependencies
3. **threading.py** (`jeepney-0.9.0/jeepney/io/threading.py`) — 15 outbound dependencies
4. **asyncio.py** (`jeepney-0.9.0/jeepney/io/asyncio.py`) — 10 outbound dependencies
5. **test_asyncio.py** (`jeepney-0.9.0/jeepney/io/tests/test_asyncio.py`) — 9 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `serialise` **(Many-Argument Workhorses)** (@ `jeepney-0.9.0/jeepney/low_level.py`) -> Impact: **31.2** | LOC: 37
- `serve` **(Defensive Guards)** (@ `jeepney-0.9.0/examples/threading_server.py`) -> Impact: **15.6** | LOC: 35
- `serialise` **(Defensive Guards)** (@ `jeepney-0.9.0/jeepney/low_level.py`) -> Impact: **15.4** | LOC: 15
- `parse_signature` **(Compute Cores)** (@ `jeepney-0.9.0/jeepney/low_level.py`) -> Impact: **14.0** | LOC: 25
  * *Intent:* """Parse a symbolic signature into objects. """
- `process_line` **(Compute Cores)** (@ `jeepney-0.9.0/jeepney/auth.py`) -> Impact: **13.2** | LOC: 21
- `check_data` **(Compute Cores)** (@ `jeepney-0.9.0/jeepney/low_level.py`) -> Impact: **12.8** | LOC: 13
- `_read_some_data` **(Stateful Encapsulated Methods)** (@ `jeepney-0.9.0/jeepney/io/threading.py`) -> Impact: **11.0** | LOC: 12
  * *Intent:* # Wait for data or a signal on the stop pipe for key, ev in self.selector.select(timeout): if key == self.select_key: if self.enable_fds: return self....
- `_send_data` **(Stateful Encapsulated Methods)** (@ `jeepney-0.9.0/jeepney/io/trio.py`) -> Impact: **10.9** | LOC: 18
  * *Intent:* # _send_data is copied & modified from trio's SocketStream.send_all() . # See above for the MIT license.
- `get_connectable_addresses` **(Compute Cores)** (@ `jeepney-0.9.0/jeepney/bus.py`) -> Impact: **10.8** | LOC: 18
- `parse_data` **(Many-Argument Workhorses)** (@ `jeepney-0.9.0/jeepney/low_level.py`) -> Impact: **10.6** | LOC: 17
  * *Intent:* # print('Array start', pos) length, pos = self.length_type.parse_data(buf, pos, endianness) pos += padding(pos, self.elt_type.alignment) end = pos + l...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `jeepney-0.9.0/jeepney/io` | 6 | 1276.2 | 31.42% | 15.43% |
| `jeepney-0.9.0/jeepney` | 6 | 1165.74 | 41.7% | 6.48% |
| `jeepney-0.9.0/examples` | 23 | 936.96 | 45.56% | 0.0% |
| `jeepney-0.9.0/jeepney/io/tests` | 7 | 538.18 | 14.16% | 0.0% |
| `jeepney-0.9.0/jeepney/tests` | 9 | 177.56 | 5.51% | 0.0% |
| `jeepney-0.9.0/docs` | 2 | 73.66 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `jeepney-0.9.0/jeepney/io/asyncio.py` -> **77.4054%** Exposure
- `jeepney-0.9.0/jeepney/low_level.py` -> **20.6645%** Exposure
- `jeepney-0.9.0/jeepney/bus.py` -> **18.2426%** Exposure
- `jeepney-0.9.0/jeepney/io/blocking.py` -> **15.1511%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `jeepney-0.9.0/jeepney/auth.py` -> **100.0%** Exposure
- `jeepney-0.9.0/jeepney/bus.py` -> **100.0%** Exposure
- `jeepney-0.9.0/jeepney/fds.py` -> **100.0%** Exposure
- `jeepney-0.9.0/jeepney/io/blocking.py` -> **100.0%** Exposure
- `jeepney-0.9.0/jeepney/io/trio.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `jeepney-0.9.0/jeepney/tests/test_low_level.py` -> **11** Orphaned Functions | **0** Duplicates
- `jeepney-0.9.0/jeepney/io/tests/test_trio.py` -> **8** Orphaned Functions | **0** Duplicates
- `jeepney-0.9.0/jeepney/io/tests/test_blocking.py` -> **6** Orphaned Functions | **0** Duplicates
- `jeepney-0.9.0/jeepney/io/tests/test_threading.py` -> **6** Orphaned Functions | **0** Duplicates
- `jeepney-0.9.0/examples/blocking_pick_colour.py` -> **5** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `206` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `jeepney-0.9.0/jeepney/low_level.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.788)
- **Top Global Matches:** file_cluster_12: 5.788, file_cluster_15: 7.225, file_cluster_16: 8.807
- **Magnitude:** 651.76 | **LOC:** 609 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **5**; blast radius 146.856; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.7%), Connectivity (formerly Api Exposure) (79.5%)
- **Documentation Coverage:** 83.6735% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `serialise` **(Many-Argument Workhorses)** (Impact: 31.2)
  * `serialise` **(Defensive Guards)** (Impact: 15.4)
  * `parse_signature` **(Compute Cores)** (Impact: 14.0)
    * *Intent:* """Parse a symbolic signature into objects. """
  * `check_data` **(Compute Cores)** (Impact: 12.8)
  * `parse_data` **(Many-Argument Workhorses)** (Impact: 10.6)
    * *Intent:* # print('Array start', pos) length, pos = self.length_type.parse_data(buf, pos, endianness) pos += p...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 84 instances
* *State Mutation (weighted view):* 323
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 160`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 155`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 52`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 146.856
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.438984
  * `Imports (Out-Degree: 0):` collections, enum, string, struct, typing
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `jeepney-0.9.0/jeepney/io/trio.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.189)
- **Top Global Matches:** file_cluster_16: 7.189, file_cluster_15: 7.674, file_cluster_12: 8.263
- **Magnitude:** 497.98 | **LOC:** 425 | **CtrlFlow:** 11.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **17**; blast radius 17.112; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.9%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_send_data` **(Stateful Encapsulated Methods)** (Impact: 10.9)
    * *Intent:* # _send_data is copied & modified from trio's SocketStream.send_all() . # See above for the MIT lice...
  * `open_dbus_connection` **(Compute Cores)** (Impact: 8.5)
    * *Intent:* """Open a plain D-Bus connection :return: :class:`DBusConnection` """
  * `filter` **(Many-Argument Workhorses)** (Impact: 8.0)
    * *Intent:* """Create a filter for incoming messages Usage:: async with router.filter(rule) as receive_channel: ...
  * `_read_data` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `send` **(Compute Cores)** (Impact: 6.4)
    * *Intent:* """Serialise and send a :class:`~.Message` object"""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 38 instances
* *Amplified Cascading Flux:* 24 instances
* *Async & Concurrency (weighted view):* 245
* *State Mutation (weighted view):* 102
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 137`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 54`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 27`, Async & Concurrency `concurrency: 55`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 16`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.112
  * `Betweenness (structural):` 0.004965 | `Closeness (structural):` 0.096154
  * `Imports (Out-Degree: 6):` .common, array, contextlib, errno, itertools, jeepney.auth, jeepney.bus, jeepney.bus_messages...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `jeepney-0.9.0/jeepney/io/asyncio.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.826)
- **Top Global Matches:** file_cluster_12: 7.826, file_cluster_15: 7.841, file_cluster_16: 8.119
- **Magnitude:** 326.78 | **LOC:** 234 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **10**; blast radius 28.838; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (77.4%)
- **Documentation Coverage:** 52.9412% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__aexit__` **(Parameter Forwarders)** (Impact: 7.1)
  * `receive` **(Compute Cores)** (Impact: 6.2)
    * *Intent:* """Return the next available message from the connection"""
  * `open_dbus_connection` **(Compute Cores)** (Impact: 5.8)
    * *Intent:* """Open a plain D-Bus connection :return: :class:`DBusConnection` """
  * `_dispatch` **(Stateful Encapsulated Methods)** (Impact: 5.7)
    * *Intent:* # Code to run in receiver task ------------------------------------ """Handle one received message""...
  * `filter` **(Generic / Templated Code)** (Impact: 5.1)
    * *Intent:* """Create a filter for incoming messages Usage:: with router.filter(rule) as queue: matching_msg = a...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 28 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 188
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 33`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 15`, Async & Concurrency `concurrency: 48`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 13`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 28.838
  * `Betweenness (structural):` 0.008798 | `Closeness (structural):` 0.115385
  * `Imports (Out-Degree: 6):` .common, asyncio, contextlib, itertools, jeepney, jeepney.auth, jeepney.bus, jeepney.bus_messages...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `jeepney-0.9.0/jeepney/io/blocking.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.439)
- **Top Global Matches:** file_cluster_16: 6.439, file_cluster_15: 6.615, file_cluster_12: 7.218
- **Magnitude:** 235.86 | **LOC:** 338 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **17**; blast radius 35.499; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.8%), Connectivity (formerly Api Exposure) (57.1%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prep_socket` **(Defensive Guards)** (Impact: 9.7)
    * *Intent:* """Create a socket and authenticate ready to send D-Bus messages"""
  * `_read_some_data` **(Stateful Encapsulated Methods)** (Impact: 9.1)
  * `send_and_get_reply` **(Many-Argument Workhorses)** (Impact: 9.0)
    * *Intent:* """Send a message, wait for the reply and return it Filters are applied to other messages received b...
  * `_serialise` **(Stateful Encapsulated Methods)** (Impact: 6.3)
  * `send` **(Compute Cores)** (Impact: 6.3)
    * *Intent:* """Serialise and send a :class:`~.Message` object"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 92
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 48`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 26`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 13`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 35.499
  * `Betweenness (structural):` 0.013889 | `Closeness (structural):` 0.259615
  * `Imports (Out-Degree: 7):` .common, array, collections, errno, functools, itertools, jeepney, jeepney.auth...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `jeepney-0.9.0/jeepney/wrappers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.597)
- **Top Global Matches:** file_cluster_12: 6.597, file_cluster_15: 7.116, file_cluster_16: 8.288
- **Magnitude:** 219.94 | **LOC:** 266 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **33** in-repo importer(s); it depends on **4**; blast radius 108.159; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (76.5%), Guard Balance (formerly Safety Score) (76.4%)
- **Documentation Coverage:** 58.1395% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new_method_call` **(Many-Argument Workhorses)** (Impact: 10.2)
    * *Intent:* """Construct a new method call message This is a relatively low-level method. In many cases, this wi...
  * `new_error` **(Many-Argument Workhorses)** (Impact: 7.6)
    * *Intent:* """Construct a new error response message :param Message parent_msg: The method call this is a reply...
  * `new_signal` **(Many-Argument Workhorses)** (Impact: 7.6)
    * *Intent:* """Construct a new signal message :param DBusAddress emitter: The object sending the signal :param s...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 7.3)
  * `new_method_return` **(Compute Cores)** (Impact: 6.8)
    * *Intent:* """Construct a new response message :param Message parent_msg: The method call this is a reply to :p...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 101
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 41`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 108.159
  * `Betweenness (structural):` 0.004462 | `Closeness (structural):` 0.627943
  * `Imports (Out-Degree: 1):` .low_level, re, typing, warnings
  * `Imported By (In-Degree: 33):` (Excluded from Brief to save tokens)

### `jeepney-0.9.0/jeepney/io/tests/test_trio.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.548)
- **Top Global Matches:** file_cluster_11: 7.548, file_cluster_15: 8.812, file_cluster_13: 9.185
- **Magnitude:** 212.58 | **LOC:** 115 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 7.665; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.3%), Connectivity (formerly Api Exposure) (9.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_filter` **(Interface Declarations)** (Impact: 2.2)
  * `test_send_fd` **(Defensive Guards)** (Impact: 2.2)
  * `test_recv_fd` **(Defensive Guards)** (Impact: 1.9)
  * `test_send_and_get_reply` **(Defensive Guards)** (Impact: 1.4)
  * `test_send_and_get_reply_error` **(Interface Declarations)** (Impact: 1.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 28 instances
* *Async & Concurrency (weighted view):* 168
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 22`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 28`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Test Assertions `test: 12`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.665
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` .utils, jeepney, jeepney.bus_messages, jeepney.io.trio, pytest, trio
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jeepney-0.9.0/jeepney/io/tests/test_asyncio.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.908)
- **Top Global Matches:** file_cluster_13: 7.908, file_cluster_11: 8.049, file_cluster_15: 8.948
- **Magnitude:** 145.76 | **LOC:** 96 | **CtrlFlow:** 2.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 7.665; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_filter` **(Defensive Guards)** (Impact: 2.5)
  * `test_proxy` **(Defensive Guards)** (Impact: 1.8)
  * `test_send_and_get_reply` **(Defensive Guards)** (Impact: 1.7)
  * `test_recv_after_connect` **(Interface Declarations)** (Impact: 1.6)
    * *Intent:* # Can't use here: # 1. 'connection' fixture # 2. asyncio.wait_for() # If (1) and/or (2) is used, the...
  * `test_connect` **(Defensive Guards)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 17 instances
* *Async & Concurrency (weighted view):* 112
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 14`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 27`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 11`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.665
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .utils, async_timeout, asyncio, jeepney, jeepney.bus_messages, jeepney.io.asyncio, pytest, pytest_asyncio...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jeepney-0.9.0/jeepney/io/threading.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.675)
- **Top Global Matches:** file_cluster_12: 6.675, file_cluster_16: 7.994, file_cluster_15: 8.147
- **Magnitude:** 139.24 | **LOC:** 274 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **15**; blast radius 18.74; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (60.3%), Guard Balance (formerly Safety Score) (57.8%)
- **Documentation Coverage:** 46.3415% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_read_some_data` **(Stateful Encapsulated Methods)** (Impact: 11.0)
    * *Intent:* # Wait for data or a signal on the stop pipe for key, ev in self.selector.select(timeout): if key ==...
  * `send` **(Compute Cores)** (Impact: 6.4)
    * *Intent:* """Serialise and send a :class:`~.Message` object"""
  * `receive` **(Defensive Guards)** (Impact: 6.1)
    * *Intent:* """Return the next available message from the connection If the data is ready, this will return imme...
  * `_dispatch` **(Stateful Encapsulated Methods)** (Impact: 5.6)
    * *Intent:* # Code to run in receiver thread ------------------------------------
  * `filter` **(Generic / Templated Code)** (Impact: 5.1)
    * *Intent:* """Create a filter for incoming messages Usage:: with router.filter(rule) as queue: matching_msg = q...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 25`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 14`, Locks & Synchronization `sync_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.74
  * `Betweenness (structural):` 0.005656 | `Closeness (structural):` 0.115385
  * `Imports (Out-Degree: 5):` .blocking, .common, concurrent.futures, contextlib, functools, jeepney, jeepney.bus, jeepney.bus_messages...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `jeepney-0.9.0/jeepney/fds.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.329)
- **Top Global Matches:** file_cluster_15: 6.329, file_cluster_16: 6.382, file_cluster_11: 7.217
- **Magnitude:** 107.26 | **LOC:** 159 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **4**; blast radius 51.484; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.2%), Connectivity (formerly Api Exposure) (50.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 53.8462% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_ancdata` **(Compute Cores)** (Impact: 9.2)
    * *Intent:* """Make a list of FileDescriptor from received file descriptors ancdata is a list of ancillary data ...
  * `close` **(Compute Cores)** (Impact: 6.5)
    * *Intent:* """Close the file descriptor This can safely be called multiple times, but will raise RuntimeError i...
  * `__repr__` **(Compute Cores)** (Impact: 4.6)
  * `_check` **(Encapsulated Accessors)** (Impact: 4.4)
  * `to_file` **(Stateful Encapsulated Methods)** (Impact: 3.5)
    * *Intent:* """Convert to a Python file object:: with fd.to_file('w') as f: f.write('xyz') The arguments are the...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 20`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 14`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 51.484
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.411972
  * `Imports (Out-Degree: 0):` array, os, socket, warnings
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `jeepney-0.9.0/jeepney/auth.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.375)
- **Top Global Matches:** file_cluster_15: 6.375, file_cluster_11: 7.352, file_cluster_16: 7.615
- **Magnitude:** 103.58 | **LOC:** 145 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **5**; blast radius 48.403; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.1%), Connectivity (formerly Api Exposure) (58.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 57.8947% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_line` **(Compute Cores)** (Impact: 13.2)
  * `feed` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* """Process received data Raises AuthenticationError if the incoming data is not as expected for succ...
  * `__init__` **(Encapsulated Accessors)** (Impact: 6.5)
  * `data_to_send` **(Generic / Templated Code)** (Impact: 4.9)
    * *Intent:* """Get a line of data to send to the server The data returned should be sent before waiting to recei...
  * `__init__` **(Parameter Forwarders)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 48.403
  * `Betweenness (structural):` 0.002074 | `Closeness (structural):` 0.385684
  * `Imports (Out-Degree: 1):` .__version__, binascii, enum, os, typing
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `jeepney-0.9.0/examples/aio_subscribe.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.64)
- **Top Global Matches:** file_cluster_11: 7.64, file_cluster_2: 8.744, file_cluster_15: 8.895
- **Magnitude:** 88.74 | **LOC:** 65 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.665; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (80.0%), Guard Balance (formerly Safety Score) (54.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `watcher` **(Type Conversions)** (Impact: 2.5)
    * *Intent:* # Create a "signal-selection" match rule match_rule = MatchRule( type="signal", sender=message_bus.b...
  * `main` **(Interface Declarations)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Async & Concurrency (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.665
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` asyncio, jeepney.bus_messages, jeepney.io.asyncio
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jeepney-0.9.0/examples/trio_recv_fd.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.906)
- **Top Global Matches:** file_cluster_11: 7.906, file_cluster_15: 8.247, file_cluster_2: 9.293
- **Magnitude:** 82.22 | **LOC:** 58 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 7.665; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (80.0%), Guard Balance (formerly Safety Score) (65.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `serve` **(Compute Cores)** (Impact: 9.8)
  * `main` **(Interface Declarations)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 43
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.665
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` datetime, jeepney, jeepney.bus_messages, jeepney.io.trio, trio
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jeepney-0.9.0/jeepney/io/tests/conftest.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.466)
- **Top Global Matches:** file_cluster_13: 7.466, file_cluster_16: 8.265, file_cluster_15: 8.785
- **Magnitude:** 73.7 | **LOC:** 82 | **CtrlFlow:** 12.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 7.665; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (59.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `respond_with_fd` **(Stateful Encapsulated Methods)** (Impact: 6.4)
  * `read_from_fd` **(Stateful Encapsulated Methods)** (Impact: 6.3)
  * `_reply_once` **(Stateful Encapsulated Methods)** (Impact: 5.7)
  * `_reply_once` **(Stateful Encapsulated Methods)** (Impact: 5.6)
  * `temp_file_and_contents` **(Annotated & Test Methods)** (Impact: 1.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 13`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.665
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` jeepney, jeepney.io.threading, pytest, tempfile, threading
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jeepney-0.9.0/docs/Makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.646)
- **Top Global Matches:** file_cluster_2: 5.646, file_cluster_17: 7.407, file_cluster_15: 7.686
- **Magnitude:** 72.66 | **LOC:** 230 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (12.6%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `help` **(I/O & Config Routines)** (Impact: 1.5)
  * `qthelp` **(I/O & Config Routines)** (Impact: 1.5)
  * `devhelp` **(I/O & Config Routines)** (Impact: 1.5)
  * `htmlhelp` **(I/O & Config Routines)** (Impact: 1.4)
  * `applehelp` **(I/O & Config Routines)** (Impact: 1.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Function Declarations `func_start: 29`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 30`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.665
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jeepney-0.9.0/examples/threading_server.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.835)
- **Top Global Matches:** file_cluster_12: 6.835, file_cluster_15: 8.171, file_cluster_16: 9.786
- **Magnitude:** 69.68 | **LOC:** 89 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 7.665; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.1%), Complexity Load (formerly Cognitive Load) (81.7%), Guard Balance (formerly Safety Score) (66.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `serve` **(Defensive Guards)** (Impact: 15.6)
  * `divide` **(Parameter Forwarders)** (Impact: 1.8)
  * `slow_double` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* # Simulate something slow which releases the GIL so other threads can run time.sleep(5) return n * 2...
  * `double` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 13`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.665
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` jeepney, jeepney.bus_messages, jeepney.io.threading, signal, threading, time
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jeepney-0.9.0/jeepney/bus.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.741)
- **Top Global Matches:** file_cluster_12: 6.741, file_cluster_15: 8.961, file_cluster_11: 9.037
- **Magnitude:** 67.0 | **LOC:** 63 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **2**; blast radius 51.589; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (73.9%), Guard Balance (formerly Safety Score) (72.5%), Connectivity (formerly Api Exposure) (59.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_connectable_addresses` **(Compute Cores)** (Impact: 10.8)
  * `get_bus` **(Compute Cores)** (Impact: 6.0)
  * `parse_addresses` **(Compute Cores)** (Impact: 4.6)
  * `find_system_bus` **(Interface Declarations)** (Impact: 2.2)
    * *Intent:* # TODO: fallbacks to X, filesystem
  * `unescape` **(Type Conversions)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 13`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 51.589
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.404858
  * `Imports (Out-Degree: 0):` os, re
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `jeepney-0.9.0/jeepney/io/common.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.542)
- **Top Global Matches:** file_cluster_12: 6.542, file_cluster_7: 8.211, file_cluster_5: 9.112
- **Magnitude:** 65.82 | **LOC:** 89 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **3**; blast radius 28.186; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.5%), Connectivity (formerly Api Exposure) (58.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 57.8947% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dispatch` **(Compute Cores)** (Impact: 5.7)
    * *Intent:* """Dispatch an incoming message which may be a reply Returns True if a task was waiting for it, othe...
  * `drop_all` **(Stateful Encapsulated Methods)** (Impact: 5.5)
    * *Intent:* """Throw an error in any task still waiting for a reply"""
  * `matches` **(Compute Cores)** (Impact: 5.4)
  * `check_replyable` **(Compute Cores)** (Impact: 4.6)
    * *Intent:* """Raise an error if we wouldn't expect a reply for msg"""
  * `__init__` **(Encapsulated Accessors)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 28.186
  * `Betweenness (structural):` 0.002451 | `Closeness (structural):` 0.343317
  * `Imports (Out-Degree: 1):` contextlib, itertools, jeepney
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `jeepney-0.9.0/jeepney/tests/test_low_level.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.807)
- **Top Global Matches:** file_cluster_12: 6.807, file_cluster_7: 9.265, file_cluster_15: 9.644
- **Magnitude:** 63.44 | **LOC:** 102 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 7.665; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (38.7%), Connectivity (formerly Api Exposure) (9.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `chunks` **(Parameter Forwarders)** (Impact: 3.8)
  * `test_parser_chunks` **(Type Conversions)** (Impact: 2.4)
  * `test_multiple` **(Defensive Guards)** (Impact: 2.2)
  * `__init__` **(Encapsulated Accessors)** (Impact: 1.9)
  * `test_serialise_dict` **(I/O & Config Routines)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 16`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 14`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.665
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` jeepney.low_level, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jeepney-0.9.0/examples/trio_choose_file.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.152)
- **Top Global Matches:** file_cluster_11: 6.152, file_cluster_2: 7.642, file_cluster_15: 7.83
- **Magnitude:** 53.78 | **LOC:** 41 | **CtrlFlow:** 6.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 7.665; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (100.0%), Guard Balance (formerly Safety Score) (59.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `choose_file` **(Interface Declarations)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 2 instances
* *Async & Concurrency (weighted view):* 36
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 4`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.665
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` jeepney, jeepney.bus_messages, jeepney.io.trio, trio
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jeepney-0.9.0/examples/aio_secretstorage.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.55)
- **Top Global Matches:** file_cluster_11: 6.55, file_cluster_2: 7.959, file_cluster_15: 8.311
- **Magnitude:** 50.8 | **LOC:** 34 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.665; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (54.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `query_secrets` **(Interface Declarations)** (Impact: 1.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Async & Concurrency (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.665
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` asyncio, jeepney, jeepney.io.asyncio
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jeepney-0.9.0/examples/aio_notify.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.266)
- **Top Global Matches:** file_cluster_11: 6.266, file_cluster_15: 6.423, file_cluster_2: 8.186
- **Magnitude:** 47.54 | **LOC:** 50 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.665; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (78.2%), Guard Balance (formerly Safety Score) (52.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Notify` **(Parameter Forwarders)** (Impact: 3.3)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.1)
  * `CloseNotification` **(Parameter Forwarders)** (Impact: 1.9)
  * `send_notification` **(Interface Declarations)** (Impact: 1.6)
    * *Intent:* # ---- End auto generated code ----
  * `GetCapabilities` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Async & Concurrency (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.665
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` asyncio, jeepney, jeepney.io.asyncio
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jeepney-0.9.0/examples/evil_client.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.425)
- **Top Global Matches:** file_cluster_12: 7.425, file_cluster_7: 8.187, file_cluster_11: 9.798
- **Magnitude:** 47.44 | **LOC:** 53 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 7.665; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (76.3%), Guard Balance (formerly Safety Score) (68.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sender` **(I/O & Config Routines)** (Impact: 2.6)
  * `receiver` **(Interface Declarations)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.665
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` jeepney, jeepney.io.blocking, threading, time
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jeepney-0.9.0/jeepney/io/tests/test_threading.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.48)
- **Top Global Matches:** file_cluster_13: 7.48, file_cluster_15: 8.337, file_cluster_11: 8.552
- **Magnitude:** 44.74 | **LOC:** 84 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 7.665; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (97.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.1%), Connectivity (formerly Api Exposure) (9.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_filter` **(Defensive Guards)** (Impact: 2.5)
  * `test_send_fd` **(Defensive Guards)** (Impact: 2.1)
  * `test_proxy` **(Defensive Guards)** (Impact: 1.8)
  * `test_recv_fd` **(Defensive Guards)** (Impact: 1.8)
  * `test_send_and_get_reply` **(Defensive Guards)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Async & Concurrency (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 18`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Test Assertions `test: 9`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.665
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` .utils, jeepney, jeepney.bus_messages, jeepney.io.threading, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jeepney-0.9.0/examples/aio_notify_noproxy.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.198)
- **Top Global Matches:** file_cluster_11: 6.198, file_cluster_2: 7.626, file_cluster_15: 8.026
- **Magnitude:** 43.12 | **LOC:** 31 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.665; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (52.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send_notification` **(Interface Declarations)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Async & Concurrency (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.665
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` asyncio, jeepney, jeepney.io.asyncio
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jeepney-0.9.0/examples/threading_recv_fd.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.742)
- **Top Global Matches:** file_cluster_12: 7.742, file_cluster_7: 9.437, file_cluster_15: 10.25
- **Magnitude:** 42.74 | **LOC:** 65 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 7.665; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.6%), Complexity Load (formerly Cognitive Load) (72.8%), Guard Balance (formerly Safety Score) (63.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `serve` **(Defensive Guards)** (Impact: 9.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 8`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.665
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` datetime, jeepney, jeepney.bus_messages, jeepney.io.threading, signal, threading
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `jeepney-0.9.0/jeepney/io/asyncio.py` (PYTHON) | Magnitude: 326.78 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 118), Structural Keywords (return/def/void/export) (structural_boundaries: 85), Async & Concurrency (concurrency: 48), State Mutation (state_mutation: 33)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `jeepney-0.9.0/jeepney/io/tests/test_asyncio.py` (PYTHON) | Magnitude: 145.76 | Delta: **0.141** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Async & Concurrency (concurrency: 27), Variable Declarations (core_var_decl: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `jeepney-0.9.0/jeepney/fds.py` (PYTHON) | Magnitude: 107.26 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 70), Structural Keywords (return/def/void/export) (structural_boundaries: 33), State Mutation (state_mutation: 20), Variable Declarations (core_var_decl: 20)
- `jeepney-0.9.0/jeepney/tests/test_auth.py` (PYTHON) | Magnitude: 13.08 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Space Indentation (indent_spaces: 13), Test Assertions (test: 6), Defensive Checks (assert/try/guards) (safety: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `jeepney-0.9.0/jeepney/io/blocking.py` -> **Severity: 1.389** (Bridge: 0.0139 * Flux: 100.0%)
- `jeepney-0.9.0/jeepney/io/asyncio.py` -> **Severity: 0.88** (Bridge: 0.0088 * Flux: 99.9997%)
- `jeepney-0.9.0/jeepney/io/threading.py` -> **Severity: 0.565** (Bridge: 0.0057 * Flux: 99.9195%)
- `jeepney-0.9.0/jeepney/io/trio.py` -> **Severity: 0.496** (Bridge: 0.005 * Flux: 100.0%)
- `jeepney-0.9.0/jeepney/__init__.py` -> **Severity: 0.493** (Bridge: 0.0293 * Flux: 16.7982%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `jeepney-0.9.0/jeepney/wrappers.py` -> **Severity: 48.005** (Embedded: 0.6279 * Error Risk: 76.448%)
- `jeepney-0.9.0/jeepney/low_level.py` -> **Severity: 34.975** (Embedded: 0.439 * Error Risk: 79.6734%)
- `jeepney-0.9.0/jeepney/__init__.py` -> **Severity: 33.843** (Embedded: 0.6171 * Error Risk: 54.8419%)
- `jeepney-0.9.0/jeepney/bus.py` -> **Severity: 29.369** (Embedded: 0.4049 * Error Risk: 72.5404%)
- `jeepney-0.9.0/jeepney/fds.py` -> **Severity: 29.341** (Embedded: 0.412 * Error Risk: 71.2206%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `jeepney-0.9.0/jeepney/low_level.py` -> **Severity: 12287.956** (Blast Radius: 146.856 * Doc Risk: 83.6735%)
- `jeepney-0.9.0/jeepney/wrappers.py` -> **Severity: 6288.31** (Blast Radius: 108.159 * Doc Risk: 58.1395%)
- `jeepney-0.9.0/jeepney/bus.py` -> **Severity: 5158.9** (Blast Radius: 51.589 * Doc Risk: 100.0%)
- `jeepney-0.9.0/jeepney/auth.py` -> **Severity: 2802.277** (Blast Radius: 48.403 * Doc Risk: 57.8947%)
- `jeepney-0.9.0/jeepney/fds.py` -> **Severity: 2772.218** (Blast Radius: 51.484 * Doc Risk: 53.8462%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1168 call pairs -- scoped 47.1%, unique 0.0%, ambiguous 7.9%, external 45.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1168 | 47.1% | 0.0% | 7.9% | 45.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 39 source files by call graph, 0 headers by include count, 14 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `jeepney-0.9.0/jeepney/wrappers.py` | 33 (+3 possible) | 54 | 60 |
| `jeepney-0.9.0/jeepney/low_level.py` | 19 | 42 | 105 |
| `jeepney-0.9.0/jeepney/fds.py` | 11 | 13 | 14 |
| `jeepney-0.9.0/jeepney/io/trio.py` | 7 (+6 possible) | 4 | 3 |
| `jeepney-0.9.0/jeepney/bus.py` | 5 | 6 | 10 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 10 | 10 | 0 |
| async_timeout | 1 | 1 | 0 |
| outcome | 1 | 1 | 0 |
| pytest_asyncio | 1 | 1 | 0 |
| testpath | 1 | 1 | 0 |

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
