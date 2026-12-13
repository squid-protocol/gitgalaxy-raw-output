# ARCHITECTURAL_BRIEF: pytz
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
- **Scope:** 15 analyzed artifact(s), 2660 LOC.
- **Load-bearing artifact:** `pytz-2026.1.post1/pytz/__init__.py` -- 4 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pytz-2026.1.post1/pytz/tests/test_tzinfo.py` -- pulls in 13 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pytz-2026.1.post1/pytz/tests/test_tzinfo.py` at magnitude 385.24 (structural weight, not risk).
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
| Total Artifacts | 624 |
| Analyzed Artifacts (Scanned) | 15 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 609 |
| Total LOC | 2660 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 2.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.1272 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4164 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 17.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.5517 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 10 | 2660 | 66.7% |
| PLAINTEXT | 5 | 0 | 33.3% |

## 4.1 SOURCE ENCODINGS
All 15 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 33%, Parameter Forwarders Files 20%, Declarative / Non-Code 13%, Large Core Modules (2) 13%, Large Core Modules (3) 13%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 10 | 66.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 5 | 33.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 609*

**Composition by Extension & Reason:**
- `no_extension`: 598x Excluded (Binary Format Detected), 2x Unresolved Ambiguity (No Retainable Structure), 1x Unsupported Format (.undeterminable)
- `.tab`: 4x Excluded (Unsupported Extension: '.tab')
- `.rst`: 1x Excluded (Unsupported Extension: '.rst')
- `.zi`: 1x Excluded (Unsupported Extension: '.zi')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 66.8 | 34.4 | 37.3 | 15.9 |
| Guard Balance (formerly Error & Exception Exposure) | 41.5 | 87.0 | 60.3 | 57.3 | 55.8 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 41.4 | 8.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 17.2 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 64.7 | 27.1 | 23.8 | 34.4 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 60.8 | 95.8 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 59.3 | 63.1 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 42 | 6 | 8 | `pytz-2026.1.post1/pytz/tests/test_lazy.py` |
| cleanup | 29 | 5 | 7 | `pytz-2026.1.post1/pytz/tests/test_lazy.py` |
| guards | 103 | 9 | 21 | `pytz-2026.1.post1/pytz/__init__.py` |
| danger | 49 | 5 | 13 | `pytz-2026.1.post1/pytz/__init__.py` |
| concurrency | 16 | 1 | 0 | `pytz-2026.1.post1/pytz/lazy.py` |
| connectivity | 183 | 9 | 43 | `pytz-2026.1.post1/pytz/tests/test_tzinfo.py` |
| io | 12 | 4 | 3 | `pytz-2026.1.post1/pytz/tzfile.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 139 | 4 | 11 | `pytz-2026.1.post1/pytz/tests/test_tzinfo.py` |
| serialization | 13 | 1 | 0 | `pytz-2026.1.post1/pytz/tests/test_tzinfo.py` |
| regex | 0 | 0 | 0 | - |
| events | 0 | 0 | 0 | - |
| tests | 202 | 3 | 89 | `pytz-2026.1.post1/pytz/tests/test_lazy.py` |
| docs | 54 | 9 | 16 | `pytz-2026.1.post1/pytz/tzinfo.py` |
| debt | 24 | 5 | 8 | `pytz-2026.1.post1/pytz/__init__.py` |
| mutation | 782 | 10 | 109 | `pytz-2026.1.post1/pytz/tests/test_tzinfo.py` |
| dead_code | 24 | 2 | 1 | `pytz-2026.1.post1/pytz/tests/test_lazy.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pytz-2026.1.post1/pytz/tzfile.py` (Hits: 4)
- `pytz-2026.1.post1/pytz/__init__.py` (Hits: 3)
- `pytz-2026.1.post1/setup.py` (Hits: 3)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`pytz-2026.1.post1/pytz/__init__.py`) — 4 inbound connections
2. **tzinfo.py** (`pytz-2026.1.post1/pytz/tzinfo.py`) — 3 inbound connections
3. **exceptions.py** (`pytz-2026.1.post1/pytz/exceptions.py`) — 2 inbound connections
4. **lazy.py** (`pytz-2026.1.post1/pytz/lazy.py`) — 2 inbound connections
5. **tzfile.py** (`pytz-2026.1.post1/pytz/tzfile.py`) — 2 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_tzinfo.py** (`pytz-2026.1.post1/pytz/tests/test_tzinfo.py`) — 13 outbound dependencies
2. **__init__.py** (`pytz-2026.1.post1/pytz/__init__.py`) — 11 outbound dependencies
3. **test_lazy.py** (`pytz-2026.1.post1/pytz/tests/test_lazy.py`) — 6 outbound dependencies
4. **tzfile.py** (`pytz-2026.1.post1/pytz/tzfile.py`) — 5 outbound dependencies
5. **tzinfo.py** (`pytz-2026.1.post1/pytz/tzinfo.py`) — 5 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `build_tzinfo` **(Many-Argument Workhorses)** (@ `pytz-2026.1.post1/pytz/tzfile.py`) -> Impact: **41.4** | LOC: 100
- `localize` **(Many-Argument Workhorses)** (@ `pytz-2026.1.post1/pytz/tzinfo.py`) -> Impact: **36.9** | LOC: 137
  * *Intent:* '''Convert naive time to local time. This method should be used to construct localtimes, rather than passing a tzinfo argument to a datetime construct...
- `open_resource` **(Defensive Guards)** (@ `pytz-2026.1.post1/pytz/__init__.py`) -> Impact: **14.8** | LOC: 41
  * *Intent:* """Open a resource from the zoneinfo subdir for reading. Uses the pkg_resources module if available and no standard file found at the calculated locat...
- `unpickler` **(Many-Argument Workhorses)** (@ `pytz-2026.1.post1/pytz/tzinfo.py`) -> Impact: **13.6** | LOC: 49
  * *Intent:* """Factory function for unpickling pytz tzinfo instances. This is shared for both StaticTzInfo and DstTzInfo instances, because database changes could...
- `__new__` **(Stateful Encapsulated Methods)** (@ `pytz-2026.1.post1/pytz/lazy.py`) -> Impact: **11.8** | LOC: 29
- `timezone` **(Defensive Guards)** (@ `pytz-2026.1.post1/pytz/__init__.py`) -> Impact: **11.5** | LOC: 61
- `__init__` **(Stateful Encapsulated Methods)** (@ `pytz-2026.1.post1/pytz/tzinfo.py`) -> Impact: **10.7** | LOC: 13
- `__new__` **(Stateful Encapsulated Methods)** (@ `pytz-2026.1.post1/pytz/lazy.py`) -> Impact: **10.2** | LOC: 30
- `dst` **(Many-Argument Workhorses)** (@ `pytz-2026.1.post1/pytz/tzinfo.py`) -> Impact: **9.9** | LOC: 38
  * *Intent:* '''See datetime.tzinfo.dst The is_dst parameter may be used to remove ambiguity during DST transitions. >>> from pytz import timezone >>> tz = timezon...
- `tzname` **(Many-Argument Workhorses)** (@ `pytz-2026.1.post1/pytz/tzinfo.py`) -> Impact: **9.8** | LOC: 37
  * *Intent:* '''See datetime.tzinfo.tzname The is_dst parameter may be used to remove ambiguity during DST transitions. >>> from pytz import timezone >>> tz = time...

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pytz-2026.1.post1/pytz` | 6 | 1011.2 | 38.86% | 14.66% |
| `pytz-2026.1.post1/pytz/tests` | 3 | 619.66 | 27.89% | 0.0% |
| `pytz-2026.1.post1` | 3 | 39.24 | 9.0% | 0.0% |
| `pytz-2026.1.post1/pytz.egg-info` | 3 | 14.46 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `pytz-2026.1.post1/pytz/__init__.py` -> **41.3721%** Exposure
- `pytz-2026.1.post1/pytz/tzinfo.py` -> **25.7751%** Exposure
- `pytz-2026.1.post1/pytz/reference.py` -> **20.7969%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `pytz-2026.1.post1/pytz/reference.py` -> **100.0%** Exposure
- `pytz-2026.1.post1/pytz/tzfile.py` -> **100.0%** Exposure
- `pytz-2026.1.post1/pytz/tzinfo.py` -> **100.0%** Exposure
- `pytz-2026.1.post1/setup.py` -> **99.9986%** Exposure
- `pytz-2026.1.post1/pytz/lazy.py` -> **99.9895%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pytz-2026.1.post1/pytz/tests/test_lazy.py` -> **23** Orphaned Functions | **8** Duplicates
- `pytz-2026.1.post1/pytz/__init__.py` -> **0** Orphaned Functions | **6** Duplicates
- `pytz-2026.1.post1/pytz/tests/test_tzinfo.py` -> **0** Orphaned Functions | **2** Duplicates
- `pytz-2026.1.post1/pytz/reference.py` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `56` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pytz-2026.1.post1/pytz/tests/test_tzinfo.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.651)
- **Top Global Matches:** file_cluster_15: 7.651, file_cluster_12: 7.797, file_cluster_16: 8.188
- **Magnitude:** 385.24 | **LOC:** 823 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 33.169; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (65.2%), Connectivity (formerly Api Exposure) (64.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (38.8%)
- **Documentation Coverage:** 97.561% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testLocalize` **(I/O & Config Routines)** (Impact: 6.7)
  * `testDatabaseFixes` **(I/O & Config Routines)** (Impact: 6.1)
    * *Intent:* # Hack the pickle to make it refer to a timezone abbreviation # that does not match anything. The un...
  * `prettydt` **(Compute Cores)** (Impact: 4.9)
    * *Intent:* """datetime as a string using a known format. We don't use strftime as it doesn't handle years earli...
  * `test_arithmetic` **(I/O & Config Routines)** (Impact: 3.9)
  * `test_fromutc` **(I/O & Config Routines)** (Impact: 3.8)
    * *Intent:* # naive datetime. dt1 = datetime(2011, 10, 31) # localized datetime, same timezone. dt2 = self.tz.lo...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 209
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 159`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 64`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`, Test Assertions `test: 89`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 33.169
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` cPickle, datetime, doctest, os, os.path, pickle, pytz, pytz.tzfile...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytz-2026.1.post1/pytz/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.947)
- **Top Global Matches:** file_cluster_15: 5.947, file_cluster_16: 6.425, file_cluster_12: 6.557
- **Magnitude:** 315.4 | **LOC:** 1567 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 161.142; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.5%), Guard Balance (formerly Safety Score) (55.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (41.4%)
- **Documentation Coverage:** 59.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `open_resource` **(Defensive Guards)** (Impact: 14.8)
    * *Intent:* """Open a resource from the zoneinfo subdir for reading. Uses the pkg_resources module if available ...
  * `timezone` **(Defensive Guards)** (Impact: 11.5)
  * `FixedOffset` **(Many-Argument Workhorses)** (Impact: 8.4)
    * *Intent:* """return a fixed-offset timezone based off a number of minutes. >>> one = FixedOffset(-330) >>> one...
  * `_fill` **(Stateful Encapsulated Methods)** (Impact: 6.6)
  * `normalize` **(Compute Cores)** (Impact: 6.3)
    * *Intent:* '''Correct the timezone information on the given datetime'''
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 150
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 58`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 22`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 16`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 161.142
  * `Betweenness (structural):` 0.052083 | `Closeness (structural):` 0.260417
  * `Imports (Out-Degree: 4):` datetime, doctest, importlib.resources, os.path, pkg_resources, pytz, pytz.exceptions, pytz.lazy...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `pytz-2026.1.post1/pytz/tzinfo.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.1)
- **Top Global Matches:** file_cluster_12: 6.1, file_cluster_15: 8.582, file_cluster_16: 9.101
- **Magnitude:** 288.06 | **LOC:** 581 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 137.753; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 19.0476% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `localize` **(Many-Argument Workhorses)** (Impact: 36.9)
    * *Intent:* '''Convert naive time to local time. This method should be used to construct localtimes, rather than...
  * `unpickler` **(Many-Argument Workhorses)** (Impact: 13.6)
    * *Intent:* """Factory function for unpickling pytz tzinfo instances. This is shared for both StaticTzInfo and D...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 10.7)
  * `dst` **(Many-Argument Workhorses)** (Impact: 9.9)
    * *Intent:* '''See datetime.tzinfo.dst The is_dst parameter may be used to remove ambiguity during DST transitio...
  * `tzname` **(Many-Argument Workhorses)** (Impact: 9.8)
    * *Intent:* '''See datetime.tzinfo.tzname The is_dst parameter may be used to remove ambiguity during DST transi...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 114
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 54`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 137.753
  * `Betweenness (structural):` 0.014583 | `Closeness (structural):` 0.223214
  * `Imports (Out-Degree: 2):` bisect, datetime, pytz, pytz.exceptions, sets
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pytz-2026.1.post1/pytz/tests/test_lazy.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.592)
- **Top Global Matches:** file_cluster_12: 7.592, file_cluster_15: 9.017, file_cluster_13: 10.021
- **Magnitude:** 221.96 | **LOC:** 316 | **CtrlFlow:** 7.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 33.169; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.5%), Complexity Load (formerly Cognitive Load) (39.9%), Connectivity (formerly Api Exposure) (13.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_setslice` **(Compute Cores)** (Impact: 6.1)
  * `test_getslice` **(Compute Cores)** (Impact: 5.9)
  * `test_binary_ops` **(Defensive Guards)** (Impact: 5.5)
  * `test_unary_ops` **(Defensive Guards)** (Impact: 5.1)
    * *Intent:* # These ops just need to work. unary_ops = [str, repr] try: unary_ops.append(unicode) except NameErr...
  * `test_method_ops` **(Type Conversions)** (Impact: 5.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 80
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 46`, Duplicated Logic `duplicate_logic: 8`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* Public / Exported Surface `api: 43`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Test Assertions `test: 107`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 33.169
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` operator, os.path, pytz.lazy, sys, unittest, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytz-2026.1.post1/pytz/tzfile.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.136)
- **Top Global Matches:** file_cluster_8: 9.136, file_cluster_6: 18.123, file_cluster_3: 21.096
- **Magnitude:** 150.46 | **LOC:** 134 | **CtrlFlow:** 22.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 74.46; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.0%), Complexity Load (formerly Cognitive Load) (53.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_tzinfo` **(Many-Argument Workhorses)** (Impact: 41.4)
  * `_byte_string` **(Encapsulated Accessors)** (Impact: 1.6)
    * *Intent:* """Cast a string or byte string to an ASCII byte string."""
  * `_std_string` **(Encapsulated Accessors)** (Impact: 1.6)
    * *Intent:* """Cast a string or byte string to an ASCII string."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 103
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 41`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 74.46
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.195312
  * `Imports (Out-Degree: 1):` datetime, os.path, pprint, pytz.tzinfo, struct
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pytz-2026.1.post1/pytz/lazy.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.351)
- **Top Global Matches:** file_cluster_16: 7.351, file_cluster_15: 7.865, file_cluster_2: 8.403
- **Magnitude:** 122.06 | **LOC:** 173 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 95.606; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (61.1%), Guard Balance (formerly Safety Score) (53.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__new__` **(Stateful Encapsulated Methods)** (Impact: 11.8)
  * `__new__` **(Stateful Encapsulated Methods)** (Impact: 10.2)
  * `_lazy` **(Stateful Encapsulated Methods)** (Impact: 8.6)
  * `_lazy` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `lazy` **(Stateful Encapsulated Methods)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 13`
* *Architecture:* Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 3`, Locks & Synchronization `sync_locks: 15`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 95.606
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.235577
  * `Imports (Out-Degree: 0):` UserDict, collections, collections.abc, threading
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pytz-2026.1.post1/pytz/reference.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.338)
- **Top Global Matches:** file_cluster_15: 5.338, file_cluster_16: 6.814, file_cluster_11: 7.642
- **Magnitude:** 113.02 | **LOC:** 141 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 40.218; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.4%), Complexity Load (formerly Cognitive Load) (66.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dst` **(Defensive Guards)** (Impact: 9.6)
  * `utcoffset` **(Compute Cores)** (Impact: 5.4)
  * `dst` **(Compute Cores)** (Impact: 5.4)
  * `tzname` **(Compute Cores)** (Impact: 5.4)
  * `first_sunday_on_or_after` **(Parameter Forwarders)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 25`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 40.218
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0625
  * `Imports (Out-Degree: 1):` datetime, pytz, time
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pytz-2026.1.post1/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.075)
- **Top Global Matches:** file_cluster_2: 3.075, file_cluster_17: 4.958, file_cluster_13: 5.698
- **Magnitude:** 37.24 | **LOC:** 72 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 33.169; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (58.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (27.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* File & Network I/O `io: 3`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 33.169
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` distutils.core, os, os.path, pytz, setuptools
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytz-2026.1.post1/pytz/exceptions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.032)
- **Top Global Matches:** file_cluster_2: 4.032, file_cluster_17: 5.088, file_cluster_13: 5.696
- **Magnitude:** 22.2 | **LOC:** 60 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 125.957; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (57.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.9%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 6`
* *Defense:* Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 125.957
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.225
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pytz-2026.1.post1/pytz.egg-info/SOURCES.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 12.46 | **LOC:** 623 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 33.169
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytz-2026.1.post1/pytz/tests/test_docs.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.781)
- **Top Global Matches:** file_cluster_11: 6.781, file_cluster_2: 8.175, file_cluster_15: 8.25
- **Magnitude:** 12.46 | **LOC:** 35 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 33.169; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.4%), Connectivity (formerly Api Exposure) (7.1%), Complexity Load (formerly Cognitive Load) (4.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_readme_encoding` **(Defensive Guards)** (Impact: 1.8)
    * *Intent:* '''Confirm the README.rst is ASCII.'''
  * `test_suite` **(Interface Declarations)** (Impact: 1.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 6`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 33.169
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` doctest, os.path, sys, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytz-2026.1.post1/LICENSE.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 20 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 33.169
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytz-2026.1.post1/MANIFEST.in` (PLAINTEXT | Tier 2)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 6 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 33.169
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytz-2026.1.post1/pytz.egg-info/dependency_links.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 33.169
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pytz-2026.1.post1/pytz.egg-info/top_level.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 33.169
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `pytz-2026.1.post1/pytz/tests/test_tzinfo.py` (PYTHON) | Magnitude: 385.24 | Delta: **0.146** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 500), Variable Declarations (core_var_decl: 160), State Mutation (state_mutation: 159), snake_case Names (design_snake_case: 155)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pytz-2026.1.post1/pytz/__init__.py` -> **Severity: 4.767** (Bridge: 0.0521 * Flux: 91.5357%)
- `pytz-2026.1.post1/pytz/tzinfo.py` -> **Severity: 1.458** (Bridge: 0.0146 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pytz-2026.1.post1/pytz/tzfile.py` -> **Severity: 16.992** (Embedded: 0.1953 * Error Risk: 86.9992%)
- `pytz-2026.1.post1/pytz/tzinfo.py` -> **Severity: 15.885** (Embedded: 0.2232 * Error Risk: 71.167%)
- `pytz-2026.1.post1/pytz/__init__.py` -> **Severity: 14.524** (Embedded: 0.2604 * Error Risk: 55.7703%)
- `pytz-2026.1.post1/pytz/lazy.py` -> **Severity: 12.605** (Embedded: 0.2356 * Error Risk: 53.5077%)
- `pytz-2026.1.post1/pytz/exceptions.py` -> **Severity: 11.218** (Embedded: 0.225 * Error Risk: 49.8571%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pytz-2026.1.post1/pytz/__init__.py` -> **Severity: 9606.545** (Blast Radius: 161.142 * Doc Risk: 59.6154%)
- `pytz-2026.1.post1/pytz/lazy.py` -> **Severity: 9560.6** (Blast Radius: 95.606 * Doc Risk: 100.0%)
- `pytz-2026.1.post1/pytz/tzfile.py` -> **Severity: 4964.002** (Blast Radius: 74.46 * Doc Risk: 66.6667%)
- `pytz-2026.1.post1/pytz/reference.py` -> **Severity: 4021.8** (Blast Radius: 40.218 * Doc Risk: 100.0%)
- `pytz-2026.1.post1/pytz/tests/test_lazy.py` -> **Severity: 3316.9** (Blast Radius: 33.169 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 499 call pairs -- scoped 18.2%, unique 0.0%, ambiguous 5.2%, external 76.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 499 | 18.2% | 0.0% | 5.2% | 76.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 8 source files by call graph, 0 headers by include count, 7 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pytz-2026.1.post1/pytz/__init__.py` | 3 | 20 | 21 |
| `pytz-2026.1.post1/pytz/lazy.py` | 2 | 6 | 6 |
| `pytz-2026.1.post1/pytz/tzfile.py` | 2 | 3 | 16 |
| `pytz-2026.1.post1/pytz/tzinfo.py` | 2 (+1 possible) | 2 | 3 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| UserDict | 1 | 1 | 0 |
| cPickle | 1 | 1 | 0 |
| pkg_resources | 1 | 1 | 0 |
| sets | 1 | 1 | 0 |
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
