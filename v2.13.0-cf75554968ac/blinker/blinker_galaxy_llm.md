# ARCHITECTURAL_BRIEF: blinker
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
- **Scope:** 14 analyzed artifact(s), 706 LOC.
- **Load-bearing artifact:** `blinker-1.9.0/src/blinker/base.py` -- 3 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `blinker-1.9.0/src/blinker/base.py` -- pulls in 10 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `blinker-1.9.0/src/blinker/base.py` at magnitude 285.54 (structural weight, not risk).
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
| Total Artifacts | 26 |
| Analyzed Artifacts (Scanned) | 14 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 12 |
| Total LOC | 706 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 53.8% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.1939 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.1667 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.3 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 7 | 692 | 50.0% |
| M4 | 5 | 14 | 35.7% |
| PLAINTEXT | 1 | 0 | 7.1% |
| MARKDOWN | 1 | 0 | 7.1% |

## 4.1 SOURCE ENCODINGS
All 14 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 50%, Declarative / Non-Code 14%, Large Core Modules (2) 14%, Parameter Forwarders Files 14%, Large Core Modules (3) 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 12 | 85.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 14.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 12*

**Composition by Extension & Reason:**
- `.txt`: 1x Excluded (Machine-Generated Source Code Signature: 13 LOC), 1x Excluded (Machine-Generated Source Code Signature: 175 LOC), 1x Excluded (Machine-Generated Source Code Signature: 61 LOC)
- `.rst`: 2x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 1x Unsupported Format (.undeterminable)
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 42.6 | 9.9 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 68.1 | 31.4 | 42.8 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 11.4 | 1.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 8.2 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 60.5 | 12.6 | 2.8 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 91.0 | 15.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 26.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 35.9 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 5 | 2 | 1 | `blinker-1.9.0/tests/test_signals.py` |
| cleanup | 21 | 3 | 4 | `blinker-1.9.0/tests/test_signals.py` |
| guards | 112 | 5 | 17 | `blinker-1.9.0/tests/test_signals.py` |
| danger | 30 | 5 | 9 | `blinker-1.9.0/tests/test_signals.py` |
| concurrency | 14 | 2 | 4 | `blinker-1.9.0/src/blinker/base.py` |
| connectivity | 86 | 6 | 22 | `blinker-1.9.0/tests/test_signals.py` |
| io | 0 | 0 | 0 | - |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 2 | 1 | 0 | `blinker-1.9.0/tests/test_symbol.py` |
| regex | 0 | 0 | 0 | - |
| events | 135 | 5 | 38 | `blinker-1.9.0/tests/test_signals.py` |
| tests | 29 | 3 | 6 | `blinker-1.9.0/tests/test_signals.py` |
| docs | 31 | 3 | 4 | `blinker-1.9.0/src/blinker/base.py` |
| debt | 11 | 3 | 3 | `blinker-1.9.0/tests/test_signals.py` |
| mutation | 288 | 7 | 76 | `blinker-1.9.0/tests/test_signals.py` |
| dead_code | 25 | 3 | 3 | `blinker-1.9.0/tests/test_signals.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `blinker-1.9.0/LICENSE.txt` (Hits: 0)
- `blinker-1.9.0/README.md` (Hits: 0)
- `blinker-1.9.0/docs/conf.py` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **base.py** (`blinker-1.9.0/src/blinker/base.py`) — 3 inbound connections
2. **__init__.py** (`blinker-1.9.0/src/blinker/__init__.py`) — 2 inbound connections
3. **_utilities.py** (`blinker-1.9.0/src/blinker/_utilities.py`) — 2 inbound connections
4. **LICENSE.txt** (`blinker-1.9.0/LICENSE.txt`) — 0 inbound connections
5. **README.md** (`blinker-1.9.0/README.md`) — 0 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **base.py** (`blinker-1.9.0/src/blinker/base.py`) — 10 outbound dependencies
2. **test_signals.py** (`blinker-1.9.0/tests/test_signals.py`) — 7 outbound dependencies
3. **_utilities.py** (`blinker-1.9.0/src/blinker/_utilities.py`) — 5 outbound dependencies
4. **test_context.py** (`blinker-1.9.0/tests/test_context.py`) — 4 outbound dependencies
5. **test_symbol.py** (`blinker-1.9.0/tests/test_symbol.py`) — 3 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `connect` **(Many-Argument Workhorses)** (@ `blinker-1.9.0/src/blinker/base.py`) -> Impact: **20.3** | LOC: 49
  * *Intent:* """Connect ``receiver`` to be called when the signal is sent by ``sender``. :param receiver: The callable to call when :meth:`send` is called with the...
- `receivers_for` **(Compute Cores)** (@ `blinker-1.9.0/src/blinker/base.py`) -> Impact: **17.4** | LOC: 37
- `send` **(Many-Argument Workhorses)** (@ `blinker-1.9.0/src/blinker/base.py`) -> Impact: **15.9** | LOC: 50
- `send_async` **(Many-Argument Workhorses)** (@ `blinker-1.9.0/src/blinker/base.py`) -> Impact: **15.9** | LOC: 49
- `disconnect` **(Many-Argument Workhorses)** (@ `blinker-1.9.0/src/blinker/base.py`) -> Impact: **11.2** | LOC: 23
  * *Intent:* """Disconnect ``receiver`` from being called when the signal is sent by ``sender``. :param receiver: A connected receiver callable. :param sender: Dis...
- `_disconnect` **(Stateful Encapsulated Methods)** (@ `blinker-1.9.0/src/blinker/base.py`) -> Impact: **10.5** | LOC: 10
- `has_receivers_for` **(Compute Cores)** (@ `blinker-1.9.0/src/blinker/base.py`) -> Impact: **7.9** | LOC: 20
  * *Intent:* """Check if there is at least one receiver that will be called with the given ``sender``. A receiver connected to :data:`ANY` will always be called, r...
- `_cleanup_bookkeeping` **(Stateful Encapsulated Methods)** (@ `blinker-1.9.0/src/blinker/base.py`) -> Impact: **6.9** | LOC: 25
  * *Intent:* """Prune unused sender/receiver bookkeeping. Not threadsafe. Connecting & disconnecting leaves behind a small amount of bookkeeping data. Typical work...
- `test_empty_bucket_growth` **(Defensive Guards)** (@ `blinker-1.9.0/tests/test_signals.py`) -> Impact: **5.1** | LOC: 41
- `make_id` **(Defensive Guards)** (@ `blinker-1.9.0/src/blinker/_utilities.py`) -> Impact: **5.0** | LOC: 16
  * *Intent:* """Get a stable identifier for a receiver or sender, to be used as a dict key or in a set. """

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `blinker-1.9.0/src/blinker` | 3 | 337.76 | 26.74% | 3.8% |
| `blinker-1.9.0/tests` | 3 | 277.04 | 12.95% | 0.0% |
| `blinker-1.9.0/requirements` | 5 | 57.28 | 0.0% | 0.0% |
| `blinker-1.9.0/docs` | 1 | 33.74 | 0.0% | 0.0% |
| `blinker-1.9.0` | 2 | 2.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `blinker-1.9.0/src/blinker/base.py` -> **11.4098%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `blinker-1.9.0/src/blinker/base.py` -> **100.0%** Exposure
- `blinker-1.9.0/docs/conf.py` -> **99.9994%** Exposure
- `blinker-1.9.0/src/blinker/_utilities.py` -> **99.6316%** Exposure
- `blinker-1.9.0/src/blinker/__init__.py` -> **16.7982%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `blinker-1.9.0/tests/test_signals.py` -> **20** Orphaned Functions | **6** Duplicates
- `blinker-1.9.0/tests/test_context.py` -> **3** Orphaned Functions | **3** Duplicates
- `blinker-1.9.0/tests/test_symbol.py` -> **2** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `30` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `blinker-1.9.0/src/blinker/base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.268)
- **Top Global Matches:** file_cluster_5: 7.268, file_cluster_12: 8.446, file_cluster_0: 9.99
- **Magnitude:** 285.54 | **LOC:** 513 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 162.731; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (90.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.1%)
- **Documentation Coverage:** 52.1739% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `connect` **(Many-Argument Workhorses)** (Impact: 20.3)
    * *Intent:* """Connect ``receiver`` to be called when the signal is sent by ``sender``. :param receiver: The cal...
  * `receivers_for` **(Compute Cores)** (Impact: 17.4)
  * `send` **(Many-Argument Workhorses)** (Impact: 15.9)
  * `send_async` **(Many-Argument Workhorses)** (Impact: 15.9)
  * `disconnect` **(Many-Argument Workhorses)** (Impact: 11.2)
    * *Intent:* """Disconnect ``receiver`` from being called when the signal is sent by ``sender``. :param receiver:...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 28 instances
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 95
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 39`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 25`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 162.731
  * `Betweenness (structural):` 0.019231 | `Closeness (structural):` 0.230769
  * `Imports (Out-Degree: 1):` ._utilities, __future__, collections, collections.abc, contextlib, functools, inspect, sys...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `blinker-1.9.0/tests/test_signals.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.922)
- **Top Global Matches:** file_cluster_12: 7.922, file_cluster_5: 8.028, file_cluster_7: 9.258
- **Magnitude:** 234.64 | **LOC:** 501 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 47.547; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (91.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.3%), Complexity Load (formerly Cognitive Load) (30.7%)
- **Documentation Coverage:** 97.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_empty_bucket_growth` **(Defensive Guards)** (Impact: 5.1)
  * `_test_signal_signals` **(Defensive Guards)** (Impact: 4.9)
  * `values_are_empty_sets_` **(Type Conversions)** (Impact: 3.0)
  * `test_strong_receiver` **(Defensive Guards)** (Impact: 2.9)
  * `test_signal_weak_receiver_vanishes` **(Defensive Guards)** (Impact: 2.8)
    * *Intent:* # non-edge-case path for weak receivers is exercised in the ANY sender # test above. sentinel = Sent...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 79
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 163`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 71`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 46`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 80`, Documentation Blocks `doc: 4`, Test Assertions `test: 21`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 47.547
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, blinker, collections.abc, gc, pytest, sys, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `blinker-1.9.0/src/blinker/_utilities.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.914)
- **Top Global Matches:** file_cluster_5: 6.914, file_cluster_7: 8.993, file_cluster_12: 9.292
- **Magnitude:** 34.92 | **LOC:** 65 | **CtrlFlow:** 12.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 226.283; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Connectivity (formerly Api Exposure) (60.5%), Guard Balance (formerly Safety Score) (59.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 81.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make_id` **(Defensive Guards)** (Impact: 5.0)
    * *Intent:* """Get a stable identifier for a receiver or sender, to be used as a dict key or in a set. """
  * `__new__` **(Parameter Forwarders)** (Impact: 3.8)
  * `make_ref` **(Generic / Templated Code)** (Impact: 3.7)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.8)
  * `__repr__` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 226.283
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.240385
  * `Imports (Out-Degree: 0):` __future__, collections.abc, inspect, typing, weakref
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `blinker-1.9.0/docs/conf.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.154)
- **Top Global Matches:** file_cluster_2: 2.154, file_cluster_17: 4.632, file_cluster_13: 5.511
- **Magnitude:** 33.74 | **LOC:** 41 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 47.547; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`
* *Risk/State:* State Mutation `state_mutation: 18`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 47.547
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` pallets_sphinx_themes
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `blinker-1.9.0/tests/test_context.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.205)
- **Top Global Matches:** file_cluster_7: 9.205, file_cluster_5: 9.363, file_cluster_12: 9.753
- **Magnitude:** 28.16 | **LOC:** 69 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 47.547; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (10.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_temp_connection_failure` **(Annotated & Test Methods)** (Impact: 2.3)
  * `test_temp_connection` **(Defensive Guards)** (Impact: 1.8)
  * `test_temp_connection_for_sender` **(Defensive Guards)** (Impact: 1.7)
  * `receiver` **(Parameter Forwarders)** (Impact: 1.5)
  * `receiver` **(Parameter Forwarders)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 9`, Duplicated Logic `duplicate_logic: 3`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 6`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 47.547
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, blinker, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `blinker-1.9.0/src/blinker/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.135)
- **Top Global Matches:** file_cluster_2: 4.135, file_cluster_17: 5.19, file_cluster_13: 5.685
- **Magnitude:** 17.3 | **LOC:** 18 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 87.963; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (21.5%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 14`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 87.963
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.153846
  * `Imports (Out-Degree: 1):` .base, __future__
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `blinker-1.9.0/tests/test_symbol.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.335)
- **Top Global Matches:** file_cluster_15: 8.335, file_cluster_11: 8.624, file_cluster_2: 8.666
- **Magnitude:** 14.24 | **LOC:** 27 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 47.547; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.3%), Complexity Load (formerly Cognitive Load) (8.1%), Connectivity (formerly Api Exposure) (5.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_pickled_symbols` **(Defensive Guards)** (Impact: 2.3)
  * `test_symbols` **(Defensive Guards)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 2 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 47.547
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, blinker._utilities, pickle
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `blinker-1.9.0/requirements/dev.in` (M4 | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.266)
- **Top Global Matches:** file_cluster_2: 2.266, file_cluster_17: 5.005, file_cluster_13: 6.316
- **Magnitude:** 12.6 | **LOC:** 6 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 47.547
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `blinker-1.9.0/requirements/docs.in` (M4 | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.377)
- **Top Global Matches:** file_cluster_2: 2.377, file_cluster_17: 5.057, file_cluster_13: 6.354
- **Magnitude:** 11.56 | **LOC:** 4 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 47.547
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `blinker-1.9.0/requirements/typing.in` (M4 | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.377)
- **Top Global Matches:** file_cluster_2: 2.377, file_cluster_17: 5.057, file_cluster_13: 6.354
- **Magnitude:** 11.56 | **LOC:** 4 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 47.547
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `blinker-1.9.0/requirements/tests.in` (M4 | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.464)
- **Top Global Matches:** file_cluster_2: 2.464, file_cluster_17: 5.099, file_cluster_13: 6.386
- **Magnitude:** 11.04 | **LOC:** 3 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 47.547
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `blinker-1.9.0/requirements/build.in` (M4 | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 10.52 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 47.547
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `blinker-1.9.0/LICENSE.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 21 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 47.547
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `blinker-1.9.0/README.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 44 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 47.547
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `blinker-1.9.0/tests/test_signals.py` (PYTHON) | Magnitude: 234.64 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 297), Structural Keywords (return/def/void/export) (structural_boundaries: 163), Defensive Checks (assert/try/guards) (safety: 80), Event Channels (emit/subscribe/poll) (events: 76)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `blinker-1.9.0/tests/test_context.py` (PYTHON) | Magnitude: 28.16 | Delta: **0.158** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Event Channels (emit/subscribe/poll) (events: 19), State Mutation (state_mutation: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `blinker-1.9.0/src/blinker/base.py` -> **Severity: 1.923** (Bridge: 0.0192 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `blinker-1.9.0/src/blinker/base.py` -> **Severity: 15.725** (Embedded: 0.2308 * Error Risk: 68.1426%)
- `blinker-1.9.0/src/blinker/_utilities.py` -> **Severity: 14.325** (Embedded: 0.2404 * Error Risk: 59.5939%)
- `blinker-1.9.0/src/blinker/__init__.py` -> **Severity: 7.802** (Embedded: 0.1538 * Error Risk: 50.7142%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `blinker-1.9.0/src/blinker/_utilities.py` -> **Severity: 18385.494** (Blast Radius: 226.283 * Doc Risk: 81.25%)
- `blinker-1.9.0/src/blinker/base.py` -> **Severity: 8490.311** (Blast Radius: 162.731 * Doc Risk: 52.1739%)
- `blinker-1.9.0/tests/test_context.py` -> **Severity: 4754.7** (Blast Radius: 47.547 * Doc Risk: 100.0%)
- `blinker-1.9.0/tests/test_symbol.py` -> **Severity: 4754.7** (Blast Radius: 47.547 * Doc Risk: 100.0%)
- `blinker-1.9.0/tests/test_signals.py` -> **Severity: 4635.832** (Blast Radius: 47.547 * Doc Risk: 97.5%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 202 call pairs -- scoped 60.4%, unique 0.0%, ambiguous 1.5%, external 38.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 202 | 60.4% | 0.0% | 1.5% | 38.1% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 5 source files by call graph, 0 headers by include count, 9 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `blinker-1.9.0/src/blinker/_utilities.py` | 2 | 6 | 19 |
| `blinker-1.9.0/src/blinker/base.py` | 2 | 21 | 27 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 2 | 2 | 0 |
| pallets_sphinx_themes | 1 | 1 | 0 |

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
