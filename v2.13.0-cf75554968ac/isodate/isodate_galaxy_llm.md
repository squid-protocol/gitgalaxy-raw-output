# ARCHITECTURAL_BRIEF: isodate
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
- **Scope:** 24 analyzed artifact(s), 1570 LOC.
- **Load-bearing artifact:** `isodate-0.7.2/src/isodate/__init__.py` -- 6 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `isodate-0.7.2/src/isodate/__init__.py` -- pulls in 10 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `isodate-0.7.2/src/isodate/duration.py` at magnitude 234.28 (structural weight, not risk).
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
| Total Artifacts | 33 |
| Analyzed Artifacts (Scanned) | 24 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 9 |
| Total LOC | 1570 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 72.7% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.1532 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3375 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.6168 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 17 | 1525 | 70.8% |
| PLAINTEXT | 5 | 0 | 20.8% |
| YAML | 2 | 45 | 8.3% |

## 4.1 SOURCE ENCODINGS
All 24 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 33%, Large Core Modules (2) 25%, Parameter Forwarders Files 12%, Compute Cores Files 8%, Declarative / Non-Code 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 19 | 79.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 5 | 20.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 9*

**Composition by Extension & Reason:**
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable)
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rst`: 1x Excluded (Unsupported Extension: '.rst')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 50.3 | 18.6 | 13.2 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 74.5 | 51.4 | 55.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.6 | 10.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 18.0 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 65.0 | 20.8 | 20.7 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 46.3 | 16.8 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 11.9 | 1.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 18.4 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 54 | 8 | 8 | `isodate-0.7.2/src/isodate/isotime.py` |
| cleanup | 20 | 5 | 2 | `isodate-0.7.2/tests/test_duration.py` |
| guards | 91 | 11 | 4 | `isodate-0.7.2/tests/test_duration.py` |
| danger | 23 | 8 | 3 | `isodate-0.7.2/tests/test_pickle.py` |
| concurrency | 0 | 0 | 0 | - |
| connectivity | 83 | 16 | 15 | `isodate-0.7.2/tests/test_duration.py` |
| io | 1 | 1 | 0 | `isodate-0.7.2/.github/workflows/test.yml` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 201 | 12 | 25 | `isodate-0.7.2/tests/test_duration.py` |
| serialization | 6 | 1 | 0 | `isodate-0.7.2/tests/test_pickle.py` |
| regex | 10 | 5 | 2 | `isodate-0.7.2/src/isodate/isodates.py` |
| events | 0 | 0 | 0 | - |
| tests | 70 | 6 | 7 | `isodate-0.7.2/tests/test_duration.py` |
| docs | 96 | 18 | 16 | `isodate-0.7.2/src/isodate/tzinfo.py` |
| debt | 9 | 5 | 2 | `isodate-0.7.2/src/isodate/isoduration.py` |
| mutation | 497 | 17 | 59 | `isodate-0.7.2/src/isodate/duration.py` |
| dead_code | 31 | 7 | 2 | `isodate-0.7.2/tests/test_duration.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `isodate-0.7.2/.github/workflows/test.yml` (Hits: 1)
- `isodate-0.7.2/.github/workflows/lint.yml` (Hits: 0)
- `isodate-0.7.2/CHANGES.txt` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`isodate-0.7.2/src/isodate/__init__.py`) — 6 inbound connections
2. **isoerror.py** (`isodate-0.7.2/src/isodate/isoerror.py`) — 6 inbound connections
3. **isostrf.py** (`isodate-0.7.2/src/isodate/isostrf.py`) — 6 inbound connections
4. **duration.py** (`isodate-0.7.2/src/isodate/duration.py`) — 5 inbound connections
5. **tzinfo.py** (`isodate-0.7.2/src/isodate/tzinfo.py`) — 5 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **__init__.py** (`isodate-0.7.2/src/isodate/__init__.py`) — 10 outbound dependencies
2. **isoduration.py** (`isodate-0.7.2/src/isodate/isoduration.py`) — 7 outbound dependencies
3. **isotime.py** (`isodate-0.7.2/src/isodate/isotime.py`) — 6 outbound dependencies
4. **isodatetime.py** (`isodate-0.7.2/src/isodate/isodatetime.py`) — 5 outbound dependencies
5. **isodates.py** (`isodate-0.7.2/src/isodate/isodates.py`) — 4 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `parse_date` **(Many-Argument Workhorses)** (@ `isodate-0.7.2/src/isodate/isodates.py`) -> Impact: **52.7** | LOC: 75
  * *Intent:* """ Parse an ISO 8601 date string into a datetime.date object. As the datetime.date implementation is limited to dates starting from 0001-01-01, negat...
- `_strfduration` **(Many-Argument Workhorses)** (@ `isodate-0.7.2/src/isodate/isostrf.py`) -> Impact: **42.4** | LOC: 48
  * *Intent:* """ this is the work method for timedelta and Duration instances. see strftime for more details. """
- `parse_duration` **(Many-Argument Workhorses)** (@ `isodate-0.7.2/src/isodate/isoduration.py`) -> Impact: **37.6** | LOC: 93
  * *Intent:* # regular expression to parse ISO duration strings. """ Parses an ISO 8601 durations into datetime.timedelta or Duration objects. If the ISO date stri...
- `repl` **(Compute Cores)** (@ `isodate-0.7.2/src/isodate/isostrf.py`) -> Impact: **30.2** | LOC: 39
  * *Intent:* """ lookup format command and return corresponding replacement. """
- `tz_isoformat` **(Compute Cores)** (@ `isodate-0.7.2/src/isodate/isotzinfo.py`) -> Impact: **20.7** | LOC: 33
  * *Intent:* """ return time zone offset ISO 8601 formatted. The various ISO formats can be chosen with the format parameter. if tzinfo is None returns '' if tzinf...
- `parse_time` **(Type Conversions)** (@ `isodate-0.7.2/src/isodate/isotime.py`) -> Impact: **17.8** | LOC: 73
  * *Intent:* """ Parses ISO 8601 times into datetime.time objects. Following ISO 8601 formats are supported: (as decimal separator a ',' or a '.' is allowed) hhmms...
- `duration_isoformat` **(Defensive Guards)** (@ `isodate-0.7.2/src/isodate/isoduration.py`) -> Impact: **15.0** | LOC: 22
  * *Intent:* """ Format duration strings. This method is just a wrapper around isodate.isostrf.strftime and uses P%P (D_DEFAULT) as default format. """
- `build_tzinfo` **(Compute Cores)** (@ `isodate-0.7.2/src/isodate/isotzinfo.py`) -> Impact: **14.2** | LOC: 15
  * *Intent:* """ create a tzinfo instance according to given parameters. tzname: 'Z' ... return UTC '' | None ... return None other ... return FixedOffset """...
- `build_date_regexps` **(Many-Argument Workhorses)** (@ `isodate-0.7.2/src/isodate/isodates.py`) -> Impact: **13.4** | LOC: 94
  * *Intent:* # A dictionary to cache pre-compiled regular expressions. # A set of regular expressions is identified, by number of year digits allowed # and whether...
- `__add__` **(Defensive Guards)** (@ `isodate-0.7.2/src/isodate/duration.py`) -> Impact: **12.7** | LOC: 46
  * *Intent:* """ Durations can be added with Duration, timedelta, date and datetime objects. """

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Type Conversions**: cast- and conversion-heavy function

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `isodate-0.7.2/src/isodate` | 11 | 920.78 | 28.34% | 17.52% |
| `isodate-0.7.2/tests` | 6 | 235.02 | 6.95% | 0.0% |
| `isodate-0.7.2/.github/workflows` | 2 | 19.1 | 0.0% | 0.0% |
| `isodate-0.7.2` | 2 | 3.58 | 0.0% | 0.0% |
| `isodate-0.7.2/src/isodate.egg-info` | 3 | 3.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `isodate-0.7.2/src/isodate/tzinfo.py` -> **99.6183%** Exposure
- `isodate-0.7.2/src/isodate/isoduration.py` -> **56.15%** Exposure
- `isodate-0.7.2/src/isodate/isodates.py` -> **27.1931%** Exposure
- `isodate-0.7.2/src/isodate/duration.py` -> **9.791%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `isodate-0.7.2/src/isodate/duration.py` -> **100.0%** Exposure
- `isodate-0.7.2/src/isodate/isodates.py` -> **100.0%** Exposure
- `isodate-0.7.2/src/isodate/isoduration.py` -> **100.0%** Exposure
- `isodate-0.7.2/src/isodate/isostrf.py` -> **100.0%** Exposure
- `isodate-0.7.2/src/isodate/isotime.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `isodate-0.7.2/tests/test_duration.py` -> **18** Orphaned Functions | **0** Duplicates
- `isodate-0.7.2/tests/test_pickle.py` -> **3** Orphaned Functions | **0** Duplicates
- `isodate-0.7.2/src/isodate/tzinfo.py` -> **0** Orphaned Functions | **2** Duplicates
- `isodate-0.7.2/tests/test_date.py` -> **2** Orphaned Functions | **0** Duplicates
- `isodate-0.7.2/tests/test_datetime.py` -> **2** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `69` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `isodate-0.7.2/src/isodate/duration.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.705)
- **Top Global Matches:** file_cluster_15: 6.705, file_cluster_12: 7.832, file_cluster_9: 8.408
- **Magnitude:** 234.28 | **LOC:** 317 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **2**; blast radius 84.432; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.3%), Connectivity (formerly Api Exposure) (65.0%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__add__` **(Defensive Guards)** (Impact: 12.7)
    * *Intent:* """ Durations can be added with Duration, timedelta, date and datetime objects. """
  * `totimedelta` **(Compute Cores)** (Impact: 12.7)
    * *Intent:* """ Convert this duration into a timedelta object. This method requires a start datetime or end date...
  * `__rsub__` **(Type Conversions)** (Impact: 12.4)
    * *Intent:* """ It is possible to subtract Duration objects from date, datetime and timedelta objects. TODO: the...
  * `__eq__` **(Defensive Guards)** (Impact: 11.2)
    * *Intent:* """ If the years, month part and the timedelta part are both equal, then the two Durations are consi...
  * `__ne__` **(Defensive Guards)** (Impact: 11.2)
    * *Intent:* """ If the years, month part or the timedelta part is not equal, then the two Durations are consider...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 104
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 46`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 84.432
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.329519
  * `Imports (Out-Degree: 0):` datetime, decimal
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `isodate-0.7.2/src/isodate/isostrf.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.952)
- **Top Global Matches:** file_cluster_8: 11.952, file_cluster_3: 14.614, file_cluster_6: 23.773
- **Magnitude:** 166.22 | **LOC:** 190 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **4**; blast radius 85.149; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_strfduration` **(Many-Argument Workhorses)** (Impact: 42.4)
    * *Intent:* """ this is the work method for timedelta and Duration instances. see strftime for more details. """
  * `repl` **(Compute Cores)** (Impact: 30.2)
    * *Intent:* """ lookup format command and return corresponding replacement. """
  * `strftime` **(Many-Argument Workhorses)** (Impact: 5.3)
    * *Intent:* """Directive Meaning Notes %d Day of the month as a decimal number [01,31]. %f Microsecond as a deci...
  * `_strfdt` **(Stateful Encapsulated Methods)** (Impact: 4.8)
    * *Intent:* """ this is the work method for time and date instances. see strftime for more details. """
  * `repl` **(Parameter Forwarders)** (Impact: 3.2)
    * *Intent:* """ lookup format command and return corresponding replacement. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 49`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 85.149
  * `Betweenness (structural):` 0.017787 | `Closeness (structural):` 0.328804
  * `Imports (Out-Degree: 2):` datetime, isodate.duration, isodate.isotzinfo, re
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `isodate-0.7.2/src/isodate/isodates.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.485)
- **Top Global Matches:** file_cluster_8: 9.485, file_cluster_6: 10.709, file_cluster_4: 18.405
- **Magnitude:** 125.98 | **LOC:** 204 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 47.959; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_date` **(Many-Argument Workhorses)** (Impact: 52.7)
    * *Intent:* """ Parse an ISO 8601 date string into a datetime.date object. As the datetime.date implementation i...
  * `build_date_regexps` **(Many-Argument Workhorses)** (Impact: 13.4)
    * *Intent:* # A dictionary to cache pre-compiled regular expressions. # A set of regular expressions is identifi...
  * `date_isoformat` **(Parameter Forwarders)** (Impact: 2.4)
    * *Intent:* """ Format date strings. This method is just a wrapper around isodate.isostrf.strftime and uses Date...
  * `add_re` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 18`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 47.959
  * `Betweenness (structural):` 0.001976 | `Closeness (structural):` 0.234783
  * `Imports (Out-Degree: 2):` datetime, isodate.isoerror, isodate.isostrf, re
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `isodate-0.7.2/tests/test_duration.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.816)
- **Top Global Matches:** file_cluster_13: 7.816, file_cluster_11: 8.035, file_cluster_15: 8.53
- **Magnitude:** 107.9 | **LOC:** 437 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 22.626; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (33.8%), Connectivity (formerly Api Exposure) (10.0%), Dead Code Surface (formerly Dead Code) (7.0%)
- **Documentation Coverage:** 15.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_ge` **(Defensive Guards)** (Impact: 8.4)
    * *Intent:* """Test operator > and <."""
  * `test_format_parse` **(Defensive Guards)** (Impact: 7.3)
    * *Intent:* """Take duration/timedelta object and create ISO string from it. This is the reverse test to test_pa...
  * `test_calc_date` **(Defensive Guards)** (Impact: 6.3)
    * *Intent:* """Test operator +."""
  * `test_sub` **(Defensive Guards)** (Impact: 2.8)
    * *Intent:* """ Test operator - (__sub__, __rsub__) """
  * `test_add` **(Annotated & Test Methods)** (Impact: 2.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`
* *Risk/State:* State Mutation `state_mutation: 29`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 18`, Test Assertions `test: 41`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 22.626
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` datetime, isodate, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `isodate-0.7.2/src/isodate/isoduration.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.481)
- **Top Global Matches:** file_cluster_3: 7.481, file_cluster_8: 21.264, file_cluster_6: 34.069
- **Magnitude:** 102.42 | **LOC:** 148 | **CtrlFlow:** 27.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 34.502; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.0%), Debt Markers (formerly Tech Debt) (56.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_duration` **(Many-Argument Workhorses)** (Impact: 37.6)
    * *Intent:* # regular expression to parse ISO duration strings. """ Parses an ISO 8601 durations into datetime.t...
  * `duration_isoformat` **(Defensive Guards)** (Impact: 15.0)
    * *Intent:* """ Format duration strings. This method is just a wrapper around isodate.isostrf.strftime and uses ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 16`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 34.502
  * `Betweenness (structural):` 0.002964 | `Closeness (structural):` 0.177536
  * `Imports (Out-Degree: 4):` datetime, decimal, isodate.duration, isodate.isodatetime, isodate.isoerror, isodate.isostrf, re
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `isodate-0.7.2/src/isodate/isotzinfo.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.621)
- **Top Global Matches:** file_cluster_9: 6.621, file_cluster_15: 9.582, file_cluster_16: 10.263
- **Magnitude:** 77.52 | **LOC:** 92 | **CtrlFlow:** 39.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 76.96; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (70.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (40.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tz_isoformat` **(Compute Cores)** (Impact: 20.7)
    * *Intent:* """ return time zone offset ISO 8601 formatted. The various ISO formats can be chosen with the forma...
  * `build_tzinfo` **(Compute Cores)** (Impact: 14.2)
    * *Intent:* """ create a tzinfo instance according to given parameters. tzname: 'Z' ... return UTC '' | None ......
  * `parse_tzinfo` **(Type Conversions)** (Impact: 6.7)
    * *Intent:* """ Parses ISO 8601 time zone designators to tzinfo objects. A time zone designator can be in the fo...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 76.96
  * `Betweenness (structural):` 0.011858 | `Closeness (structural):` 0.298137
  * `Imports (Out-Degree: 2):` isodate.isoerror, isodate.tzinfo, re
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `isodate-0.7.2/src/isodate/isotime.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.354)
- **Top Global Matches:** file_cluster_12: 7.354, file_cluster_15: 7.778, file_cluster_2: 9.276
- **Magnitude:** 74.56 | **LOC:** 156 | **CtrlFlow:** 12.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 44.754; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (70.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (38.8%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_time` **(Type Conversions)** (Impact: 17.8)
    * *Intent:* """ Parses ISO 8601 times into datetime.time objects. Following ISO 8601 formats are supported: (as ...
  * `build_time_regexps` **(I/O & Config Routines)** (Impact: 4.5)
    * *Intent:* # used to cache regular expressions to parse ISO time strings. """ Build regular expressions to pars...
  * `time_isoformat` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* """ Format time strings. This method is just a wrapper around isodate.isostrf.strftime and uses Time...
  * `add_re` **(Parameter Forwarders)** (Impact: 1.5)
    * *Intent:* # fraction separators. # The letter 'T' is allowed as time designator in front of a time # expressio...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 17`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 44.754
  * `Betweenness (structural):` 0.004941 | `Closeness (structural):` 0.234783
  * `Imports (Out-Degree: 3):` datetime, decimal, isodate.isoerror, isodate.isostrf, isodate.isotzinfo, re
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `isodate-0.7.2/src/isodate/tzinfo.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.1)
- **Top Global Matches:** file_cluster_15: 6.1, file_cluster_16: 6.476, file_cluster_11: 7.879
- **Magnitude:** 71.24 | **LOC:** 167 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **2**; blast radius 80.03; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.6%), Guard Balance (formerly Safety Score) (59.9%), Connectivity (formerly Api Exposure) (52.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `utcoffset` **(Compute Cores)** (Impact: 5.6)
    * *Intent:* """ Return offset from UTC in minutes of UTC. """
  * `dst` **(Compute Cores)** (Impact: 5.6)
    * *Intent:* """ Return daylight saving offset. """
  * `__init__` **(Encapsulated Accessors)** (Impact: 2.6)
    * *Intent:* """ Initialise an instance with time offset and name. The time offset should be positive for time zo...
  * `_isdst` **(Stateful Encapsulated Methods)** (Impact: 2.6)
    * *Intent:* """ Returns true if DST is active for given datetime object dt. """
  * `utcoffset` **(Parameter Forwarders)** (Impact: 2.0)
    * *Intent:* """ Return offset from UTC in minutes east of UTC, which is ZERO for UTC. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 12`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 80.03
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.306159
  * `Imports (Out-Degree: 0):` datetime, time
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `isodate-0.7.2/tests/test_strf.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.214)
- **Top Global Matches:** file_cluster_15: 7.214, file_cluster_13: 7.729, file_cluster_2: 8.112
- **Magnitude:** 38.66 | **LOC:** 84 | **CtrlFlow:** 6.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 22.626; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (17.6%), Connectivity (formerly Api Exposure) (6.2%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_format` **(Defensive Guards)** (Impact: 7.2)
    * *Intent:* """Take date object and create ISO string from it. This is the reverse test to test_parse. """
  * `tz_patch` **(Compute Cores)** (Impact: 5.9)
    * *Intent:* # local time zone mock function localtime_orig = time.localtime def localtime_mock(secs): """Mock ti...
  * `localtime_mock` **(Compute Cores)** (Impact: 5.4)
    * *Intent:* """Mock time to fixed date. Mock time.localtime so that it always returns a time_struct with tm_dst=...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 3`, Test Assertions `test: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 22.626
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` datetime, isodate, pytest, time
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `isodate-0.7.2/tests/test_pickle.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.748)
- **Top Global Matches:** file_cluster_7: 8.748, file_cluster_12: 10.234, file_cluster_5: 10.806
- **Magnitude:** 28.52 | **LOC:** 33 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 22.626; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (58.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (13.2%), Connectivity (formerly Api Exposure) (7.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_pickle_duration` **(Defensive Guards)** (Impact: 3.7)
    * *Intent:* """Pickle / unpickle duration objects."""
  * `test_pickle_datetime` **(Defensive Guards)** (Impact: 2.3)
    * *Intent:* """Parse an ISO datetime string and compare it to the expected value."""
  * `test_pickle_utc` **(Defensive Guards)** (Impact: 1.1)
    * *Intent:* """isodate.UTC objects remain the same after pickling."""
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 6 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 3`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 22.626
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` isodate, isodate.duration, pickle
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `isodate-0.7.2/src/isodate/version.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.161)
- **Top Global Matches:** file_cluster_0: 5.161, file_cluster_2: 6.021, file_cluster_17: 7.236
- **Magnitude:** 28.24 | **LOC:** 17 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 28.091; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (59.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (31.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 28.091
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.16388
  * `Imports (Out-Degree: 0):` typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `isodate-0.7.2/tests/test_date.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.777)
- **Top Global Matches:** file_cluster_13: 7.777, file_cluster_2: 7.944, file_cluster_15: 7.947
- **Magnitude:** 21.54 | **LOC:** 84 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 22.626; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.5%), Connectivity (formerly Api Exposure) (4.9%), Complexity Load (formerly Cognitive Load) (3.3%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_format` **(Defensive Guards)** (Impact: 7.2)
    * *Intent:* """ Take date object and create ISO string from it. This is the reverse test to test_parse. """
  * `test_parse` **(Defensive Guards)** (Impact: 7.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`, Test Assertions `test: 7`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 22.626
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` datetime, isodate, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `isodate-0.7.2/tests/test_datetime.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.607)
- **Top Global Matches:** file_cluster_2: 6.607, file_cluster_15: 7.09, file_cluster_13: 7.293
- **Magnitude:** 20.26 | **LOC:** 165 | **CtrlFlow:** 2.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 22.626; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.8%), Connectivity (formerly Api Exposure) (4.3%), Complexity Load (formerly Cognitive Load) (2.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_parse` **(Defensive Guards)** (Impact: 7.2)
    * *Intent:* """ Parse an ISO datetime string and compare it to the expected value. """
  * `test_format` **(Defensive Guards)** (Impact: 7.2)
    * *Intent:* """ Take datetime object and create ISO string from it. This is the reverse test to test_parse. """
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`, Test Assertions `test: 7`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 22.626
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` datetime, isodate, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `isodate-0.7.2/src/isodate/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.959)
- **Top Global Matches:** file_cluster_2: 4.959, file_cluster_17: 5.603, file_cluster_13: 6.337
- **Magnitude:** 18.9 | **LOC:** 104 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **10**; blast radius 64.296; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (20.7%), Mutation Surface (formerly State Flux) (12.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 21`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 64.296
  * `Betweenness (structural):` 0.079051 | `Closeness (structural):` 0.26087
  * `Imports (Out-Degree: 10):` isodate.duration, isodate.isodates, isodate.isodatetime, isodate.isoduration, isodate.isoerror, isodate.isostrf, isodate.isotime, isodate.isotzinfo...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `isodate-0.7.2/tests/test_time.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 7.206)
- **Top Global Matches:** file_cluster_2: 7.206, file_cluster_15: 7.519, file_cluster_13: 7.571
- **Magnitude:** 18.14 | **LOC:** 130 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 22.626; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.8%), Connectivity (formerly Api Exposure) (4.5%), Complexity Load (formerly Cognitive Load) (2.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_parse` **(Defensive Guards)** (Impact: 6.5)
    * *Intent:* """ Parse an ISO time string and compare it to the expected value. """
  * `test_format` **(Defensive Guards)** (Impact: 6.5)
    * *Intent:* """ Take time object and create ISO string from it. This is the reverse test to test_parse. """
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`, Test Assertions `test: 7`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 22.626
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` datetime, isodate, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `isodate-0.7.2/.github/workflows/lint.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.967)
- **Top Global Matches:** file_cluster_2: 2.967, file_cluster_17: 4.203, file_cluster_13: 5.14
- **Magnitude:** 15.22 | **LOC:** 15 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 22.626; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 22.626
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` checkout@v4, setup-python@v5, action@v3.0.1
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `isodate-0.7.2/src/isodate/isoerror.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.901)
- **Top Global Matches:** file_cluster_2: 4.901, file_cluster_17: 5.583, file_cluster_13: 6.139
- **Magnitude:** 11.52 | **LOC:** 8 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); blast radius 111.445; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (24.5%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 111.445
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.367391
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `isodate-0.7.2/src/isodate/isodatetime.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.819)
- **Top Global Matches:** file_cluster_15: 6.819, file_cluster_11: 8.054, file_cluster_2: 8.276
- **Magnitude:** 9.9 | **LOC:** 46 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 48.244; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.9%), Connectivity (formerly Api Exposure) (34.1%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_datetime` **(Defensive Guards)** (Impact: 2.3)
    * *Intent:* """ Parses ISO 8601 date-times into datetime.datetime objects. This function uses parse_date and par...
  * `datetime_isoformat` **(Parameter Forwarders)** (Impact: 2.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 48.244
  * `Betweenness (structural):` 0.011858 | `Closeness (structural):` 0.231884
  * `Imports (Out-Degree: 4):` datetime, isodate.isodates, isodate.isoerror, isodate.isostrf, isodate.isotime
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `isodate-0.7.2/.github/workflows/test.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.792)
- **Top Global Matches:** file_cluster_2: 4.792, file_cluster_17: 6.295, file_cluster_11: 6.514
- **Magnitude:** 3.88 | **LOC:** 44 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 22.626; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Install dependencies` **(I/O & Config Routines)** (Impact: 1.1)
  * `Tox tests` **(I/O & Config Routines)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 22.626
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` checkout@v4, setup-python@v5, codecov-action@v4
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `isodate-0.7.2/CHANGES.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 2.58 | **LOC:** 129 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 22.626
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `isodate-0.7.2/TODO.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 40 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 22.626
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `isodate-0.7.2/src/isodate.egg-info/SOURCES.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 31 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 22.626
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `isodate-0.7.2/src/isodate.egg-info/dependency_links.txt` (PLAINTEXT | Tier 1)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 22.626
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `isodate-0.7.2/src/isodate.egg-info/top_level.txt` (PLAINTEXT | Tier 1)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 22.626
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

*No file sits within 2% of a second archetype -- no mixed-responsibility candidates.*

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `isodate-0.7.2/src/isodate/isostrf.py` -> **Severity: 1.779** (Bridge: 0.0178 * Flux: 100.0%)
- `isodate-0.7.2/src/isodate/isotzinfo.py` -> **Severity: 1.186** (Bridge: 0.0119 * Flux: 100.0%)
- `isodate-0.7.2/src/isodate/__init__.py` -> **Severity: 0.96** (Bridge: 0.0791 * Flux: 12.1431%)
- `isodate-0.7.2/src/isodate/isodatetime.py` -> **Severity: 0.593** (Bridge: 0.0119 * Flux: 50.0%)
- `isodate-0.7.2/src/isodate/isotime.py` -> **Severity: 0.494** (Bridge: 0.0049 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `isodate-0.7.2/src/isodate/isostrf.py` -> **Severity: 24.486** (Embedded: 0.3288 * Error Risk: 74.4709%)
- `isodate-0.7.2/src/isodate/duration.py` -> **Severity: 22.175** (Embedded: 0.3295 * Error Risk: 67.2961%)
- `isodate-0.7.2/src/isodate/isotzinfo.py` -> **Severity: 21.143** (Embedded: 0.2981 * Error Risk: 70.9185%)
- `isodate-0.7.2/src/isodate/tzinfo.py` -> **Severity: 18.329** (Embedded: 0.3062 * Error Risk: 59.8688%)
- `isodate-0.7.2/src/isodate/isodates.py` -> **Severity: 16.825** (Embedded: 0.2348 * Error Risk: 71.6615%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `isodate-0.7.2/src/isodate/isodatetime.py` -> **Severity: 2412.2** (Blast Radius: 48.244 * Doc Risk: 50.0%)
- `isodate-0.7.2/src/isodate/duration.py` -> **Severity: 2110.8** (Blast Radius: 84.432 * Doc Risk: 25.0%)
- `isodate-0.7.2/tests/test_strf.py` -> **Severity: 1357.56** (Blast Radius: 22.626 * Doc Risk: 60.0%)
- `isodate-0.7.2/src/isodate/isodates.py` -> **Severity: 1198.975** (Blast Radius: 47.959 * Doc Risk: 25.0%)
- `isodate-0.7.2/tests/test_date.py` -> **Severity: 1131.3** (Blast Radius: 22.626 * Doc Risk: 50.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 219 call pairs -- scoped 32.4%, unique 0.0%, ambiguous 0.0%, external 67.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 219 | 32.4% | 0.0% | 0.0% | 67.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 15 source files by call graph, 0 headers by include count, 9 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `isodate-0.7.2/src/isodate/isostrf.py` | 5 | 5 | 10 |
| `isodate-0.7.2/src/isodate/duration.py` | 3 | 10 | 6 |
| `isodate-0.7.2/src/isodate/isodatetime.py` | 3 | 4 | 6 |
| `isodate-0.7.2/src/isodate/tzinfo.py` | 3 | 2 | 3 |
| `isodate-0.7.2/src/isodate/isodates.py` | 2 | 3 | 5 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 5 | 5 | 0 |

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
