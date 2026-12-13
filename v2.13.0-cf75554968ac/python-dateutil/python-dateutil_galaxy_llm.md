# ARCHITECTURAL_BRIEF: python-dateutil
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
- **Scope:** 31 analyzed artifact(s), 10597 LOC.
- **Load-bearing artifact:** `python-dateutil-2.6.1/dateutil/parser.py` -- 5 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `python-dateutil-2.6.1/dateutil/rrule.py` -- pulls in 12 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `python-dateutil-2.6.1/dateutil/rrule.py` at magnitude 2453.3 (structural weight, not risk).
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
| Total Artifacts | 38 |
| Analyzed Artifacts (Scanned) | 31 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 7 |
| Total LOC | 10597 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 81.6% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2586 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0686 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 16.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.1855 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 5 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 24 | 10572 | 77.4% |
| PLAINTEXT | 6 | 0 | 19.4% |
| JSON | 1 | 25 | 3.2% |

## 4.1 SOURCE ENCODINGS
All 31 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 39%, Large Core Modules (3) 26%, Parameter Forwarders Files 16%, Many-Argument Workhorses Files 6%, Compute Cores Files 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 25 | 80.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 6 | 19.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 7*

**Composition by Extension & Reason:**
- `no_extension`: 3x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rst`: 1x Excluded (Unsupported Extension: '.rst')
- `.gz`: 1x Excluded (Explicitly Denied Extension: '.gz')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 90.5 | 27.7 | 21.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 88.7 | 52.5 | 53.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 82.5 | 12.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 20.2 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 65.6 | 19.4 | 14.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 47.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 11.7 | 0.7 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 52.6 | 58.6 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 460 | 11 | 17 | `python-dateutil-2.6.1/dateutil/test/test_rrule.py` |
| cleanup | 98 | 14 | 7 | `python-dateutil-2.6.1/dateutil/test/test_tz.py` |
| guards | 402 | 15 | 28 | `python-dateutil-2.6.1/dateutil/rrule.py` |
| danger | 153 | 13 | 10 | `python-dateutil-2.6.1/dateutil/tz/tz.py` |
| concurrency | 7 | 1 | 0 | `python-dateutil-2.6.1/dateutil/rrule.py` |
| connectivity | 1261 | 19 | 67 | `python-dateutil-2.6.1/dateutil/test/test_rrule.py` |
| io | 24 | 8 | 2 | `python-dateutil-2.6.1/dateutil/tz/tz.py` |
| crypto | 1 | 1 | 0 | `python-dateutil-2.6.1/updatezinfo.py` |
| ipc | 5 | 2 | 0 | `python-dateutil-2.6.1/dateutil/test/_common.py` |
| time | 2281 | 12 | 162 | `python-dateutil-2.6.1/dateutil/test/test_rrule.py` |
| serialization | 7 | 4 | 1 | `python-dateutil-2.6.1/dateutil/test/_common.py` |
| regex | 1 | 1 | 0 | `python-dateutil-2.6.1/dateutil/parser.py` |
| events | 1 | 1 | 0 | `python-dateutil-2.6.1/dateutil/zoneinfo/rebuild.py` |
| tests | 1007 | 7 | 120 | `python-dateutil-2.6.1/dateutil/test/test_rrule.py` |
| docs | 115 | 15 | 11 | `python-dateutil-2.6.1/dateutil/tz/tz.py` |
| debt | 39 | 11 | 4 | `python-dateutil-2.6.1/dateutil/tz/tz.py` |
| mutation | 5511 | 21 | 473 | `python-dateutil-2.6.1/dateutil/test/test_rrule.py` |
| dead_code | 986 | 8 | 65 | `python-dateutil-2.6.1/dateutil/test/test_rrule.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `python-dateutil-2.6.1/dateutil/tz/tz.py` (Hits: 12)
- `python-dateutil-2.6.1/updatezinfo.py` (Hits: 3)
- `python-dateutil-2.6.1/dateutil/parser.py` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **parser.py** (`python-dateutil-2.6.1/dateutil/parser.py`) — 5 inbound connections
2. **relativedelta.py** (`python-dateutil-2.6.1/dateutil/relativedelta.py`) — 5 inbound connections
3. **__init__.py** (`python-dateutil-2.6.1/dateutil/tz/__init__.py`) — 5 inbound connections
4. **_common.py** (`python-dateutil-2.6.1/dateutil/test/_common.py`) — 4 inbound connections
5. **tz.py** (`python-dateutil-2.6.1/dateutil/tz/tz.py`) — 4 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **rrule.py** (`python-dateutil-2.6.1/dateutil/rrule.py`) — 12 outbound dependencies
2. **parser.py** (`python-dateutil-2.6.1/dateutil/parser.py`) — 11 outbound dependencies
3. **test_imports.py** (`python-dateutil-2.6.1/dateutil/test/test_imports.py`) — 11 outbound dependencies
4. **test_tz.py** (`python-dateutil-2.6.1/dateutil/test/test_tz.py`) — 11 outbound dependencies
5. **tz.py** (`python-dateutil-2.6.1/dateutil/tz/tz.py`) — 11 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Stateful Encapsulated Methods)** (@ `python-dateutil-2.6.1/dateutil/rrule.py`) -> Impact: **431.2** | LOC: 254
- `_parse` **(Many-Argument Workhorses)** (@ `python-dateutil-2.6.1/dateutil/parser.py`) -> Impact: **376.8** | LOC: 446
- `_parse_rfc` **(Many-Argument Workhorses)** (@ `python-dateutil-2.6.1/dateutil/rrule.py`) -> Impact: **166.8** | LOC: 111
- `_iter` **(Stateful Encapsulated Methods)** (@ `python-dateutil-2.6.1/dateutil/rrule.py`) -> Impact: **159.8** | LOC: 255
- `__init__` **(Many-Argument Workhorses)** (@ `python-dateutil-2.6.1/dateutil/relativedelta.py`) -> Impact: **145.3** | LOC: 125
- `parse` **(Many-Argument Workhorses)** (@ `python-dateutil-2.6.1/dateutil/parser.py`) -> Impact: **113.3** | LOC: 152
- `rebuild` **(Many-Argument Workhorses)** (@ `python-dateutil-2.6.1/dateutil/rrule.py`) -> Impact: **94.5** | LOC: 129
  * *Intent:* # Every mask is 7 days longer to handle cross-year weekly periods. rr = self.rrule if year != self.lastyear: self.yearlen = 365 + calendar.isleap(year...
- `resolve_ymd` **(Many-Argument Workhorses)** (@ `python-dateutil-2.6.1/dateutil/parser.py`) -> Impact: **90.9** | LOC: 73
- `parse` **(Many-Argument Workhorses)** (@ `python-dateutil-2.6.1/dateutil/parser.py`) -> Impact: **83.1** | LOC: 127
  * *Intent:* """ Parse the date/time string into a :class:`datetime.datetime` object. :param timestr: Any date/time string using the supported formats. :param defa...
- `_read_tzfile` **(Many-Argument Workhorses)** (@ `python-dateutil-2.6.1/dateutil/tz/tz.py`) -> Impact: **82.0** | LOC: 219

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `python-dateutil-2.6.1/dateutil` | 8 | 5085.96 | 39.85% | 3.17% |
| `python-dateutil-2.6.1/dateutil/test` | 8 | 4053.24 | 9.67% | 0.0% |
| `python-dateutil-2.6.1/dateutil/tz` | 4 | 1819.52 | 39.64% | 22.93% |
| `python-dateutil-2.6.1/dateutil/zoneinfo` | 2 | 135.9 | 37.17% | 60.15% |
| `python-dateutil-2.6.1` | 5 | 71.14 | 12.69% | 12.45% |
| `python-dateutil-2.6.1/python_dateutil.egg-info` | 4 | 4.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `python-dateutil-2.6.1/dateutil/zoneinfo/__init__.py` -> **82.5498%** Exposure
- `python-dateutil-2.6.1/dateutil/tz/tz.py` -> **81.6473%** Exposure
- `python-dateutil-2.6.1/setup.py` -> **62.2459%** Exposure
- `python-dateutil-2.6.1/dateutil/zoneinfo/rebuild.py` -> **37.7541%** Exposure
- `python-dateutil-2.6.1/dateutil/tz/_common.py` -> **10.0529%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `python-dateutil-2.6.1/dateutil/easter.py` -> **100.0%** Exposure
- `python-dateutil-2.6.1/dateutil/parser.py` -> **100.0%** Exposure
- `python-dateutil-2.6.1/dateutil/relativedelta.py` -> **100.0%** Exposure
- `python-dateutil-2.6.1/dateutil/rrule.py` -> **100.0%** Exposure
- `python-dateutil-2.6.1/dateutil/tz/_common.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `python-dateutil-2.6.1/dateutil/test/test_rrule.py` -> **543** Orphaned Functions | **0** Duplicates
- `python-dateutil-2.6.1/dateutil/test/test_parser.py` -> **184** Orphaned Functions | **0** Duplicates
- `python-dateutil-2.6.1/dateutil/test/test_tz.py` -> **163** Orphaned Functions | **6** Duplicates
- `python-dateutil-2.6.1/dateutil/test/test_relativedelta.py` -> **65** Orphaned Functions | **0** Duplicates
- `python-dateutil-2.6.1/dateutil/test/test_imports.py` -> **23** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `119` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `python-dateutil-2.6.1/dateutil/rrule.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.15)
- **Top Global Matches:** file_cluster_4: 7.15, file_cluster_6: 10.064, file_cluster_12: 12.294
- **Magnitude:** 2453.3 | **LOC:** 1611 | **CtrlFlow:** 36.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 38.282; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.5%), Complexity Load (formerly Cognitive Load) (80.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 69.0476% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 431.2)
  * `_parse_rfc` **(Many-Argument Workhorses)** (Impact: 166.8)
  * `_iter` **(Stateful Encapsulated Methods)** (Impact: 159.8)
  * `rebuild` **(Many-Argument Workhorses)** (Impact: 94.5)
    * *Intent:* # Every mask is 7 days longer to handle cross-year weekly periods. rr = self.rrule if year != self.l...
  * `between` **(Many-Argument Workhorses)** (Impact: 38.3)
    * *Intent:* """ Returns all the occurrences of the rrule between after and before. The inc keyword defines what ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 372 instances
* *State Mutation (weighted view):* 1180
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 348`, Structural Keywords (return/def/void/export) `structural_boundaries: 154`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 436`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 36`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 19`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 38.282
  * `Betweenness (structural):` 0.023372 | `Closeness (structural):` 0.144928
  * `Imports (Out-Degree: 3):` ._common, calendar, datetime, dateutil, fractions, heapq, itertools, math...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `python-dateutil-2.6.1/dateutil/parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.251)
- **Top Global Matches:** file_cluster_4: 7.251, file_cluster_6: 8.274, file_cluster_12: 14.035
- **Magnitude:** 1832.8 | **LOC:** 1375 | **CtrlFlow:** 42.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **11**; blast radius 47.325; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.7%), Complexity Load (formerly Cognitive Load) (84.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 78.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parse` **(Many-Argument Workhorses)** (Impact: 376.8)
  * `parse` **(Many-Argument Workhorses)** (Impact: 113.3)
  * `resolve_ymd` **(Many-Argument Workhorses)** (Impact: 90.9)
  * `parse` **(Many-Argument Workhorses)** (Impact: 83.1)
    * *Intent:* """ Parse the date/time string into a :class:`datetime.datetime` object. :param timestr: Any date/ti...
  * `get_token` **(Compute Cores)** (Impact: 64.8)
    * *Intent:* """ This function breaks the time string into lexical units (tokens), which can be parsed by the par...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 291 instances
* *State Mutation (weighted view):* 905
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 254`, Structural Keywords (return/def/void/export) `structural_boundaries: 151`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 323`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 29`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 47.325
  * `Betweenness (structural):` 0.016284 | `Closeness (structural):` 0.15873
  * `Imports (Out-Degree: 3):` .relativedelta, .tz, __future__, calendar, collections, datetime, io, re...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `python-dateutil-2.6.1/dateutil/test/test_rrule.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.779)
- **Top Global Matches:** file_cluster_15: 7.779, file_cluster_11: 9.112, file_cluster_2: 9.18
- **Magnitude:** 1710.12 | **LOC:** 4705 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 15.285; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.5%), Connectivity (formerly Api Exposure) (14.9%), Complexity Load (formerly Cognitive Load) (2.9%)
- **Documentation Coverage:** 98.8128% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testLongIntegers` **(Type Conversions)** (Impact: 3.8)
  * `testCachePost` **(Type Conversions)** (Impact: 3.8)
  * `testCachePostInternal` **(Compute Cores)** (Impact: 3.8)
  * `testSetRRuleCount` **(I/O & Config Routines)** (Impact: 3.8)
    * *Intent:* # Test that the count is updated when an rrule is added rrset = rruleset(cache=False) for cache in (...
  * `testSetRDateCount` **(I/O & Config Routines)** (Impact: 3.8)
    * *Intent:* # Test that the count is updated when an rdate is added rrset = rruleset(cache=False) for cache in (...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 71
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 576`, Calls & Signatures With Arguments `args: 549`, Function Declarations `func_start: 549`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 43`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 543`
* *Architecture:* Public / Exported Surface `api: 551`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 7`, Test Assertions `test: 344`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.285
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ._common, __future__, datetime, dateutil.rrule, six
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python-dateutil-2.6.1/dateutil/tz/tz.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.608)
- **Top Global Matches:** file_cluster_12: 7.608, file_cluster_4: 9.165, file_cluster_7: 10.138
- **Magnitude:** 1352.48 | **LOC:** 1512 | **CtrlFlow:** 30.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 105.016; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.3%), Debt Markers (formerly Tech Debt) (81.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 78.0488% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_read_tzfile` **(Many-Argument Workhorses)** (Impact: 82.0)
  * `_parse_rfc` **(Many-Argument Workhorses)** (Impact: 80.3)
  * `gettz` **(Defensive Guards)** (Impact: 44.6)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 39.1)
  * `_delta` **(Stateful Encapsulated Methods)** (Impact: 30.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 204 instances
* *State Mutation (weighted view):* 666
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 204`, Structural Keywords (return/def/void/export) `structural_boundaries: 244`, Calls & Signatures With Arguments `args: 79`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 258`, Duplicated Logic `duplicate_logic: 13`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 40`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 23`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 105.016
  * `Betweenness (structural):` 0.05613 | `Closeness (structural):` 0.166667
  * `Imports (Out-Degree: 6):` ._common, .win, bisect, datetime, dateutil, dateutil.zoneinfo, os, six...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `python-dateutil-2.6.1/dateutil/test/test_tz.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.344)
- **Top Global Matches:** file_cluster_15: 8.344, file_cluster_16: 9.164, file_cluster_13: 9.68
- **Magnitude:** 1207.74 | **LOC:** 2162 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 15.285; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (37.8%), Connectivity (formerly Api Exposure) (13.2%)
- **Documentation Coverage:** 99.7748% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_no_support_tzinfo_class` **(C Struct Operations)** (Impact: 16.8)
    * *Intent:* # Generates a class of tzinfo with no support for is_ambiguous # where dates between dt_start and dt...
  * `_test_us_zone` **(Stateful Encapsulated Methods)** (Impact: 13.0)
    * *Intent:* # Test performance
  * `get_utc_transitions` **(Many-Argument Workhorses)** (Impact: 7.6)
  * `utcoffset` **(Compute Cores)** (Impact: 7.3)
  * `dst` **(Compute Cores)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 469
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 361`, Calls & Signatures With Arguments `args: 231`, Function Declarations `func_start: 231`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 403`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 163`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 231`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 4`, Test Assertions `test: 315`, Resource Cleanup (close/free/dispose) `cleanup: 43`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.285
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` ._common, __future__, base64, copy, datetime, dateutil, dateutil.parser, dateutil.relativedelta...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python-dateutil-2.6.1/dateutil/relativedelta.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.351)
- **Top Global Matches:** file_cluster_6: 7.351, file_cluster_8: 10.177, file_cluster_4: 15.004
- **Magnitude:** 668.6 | **LOC:** 550 | **CtrlFlow:** 32.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **7**; blast radius 53.135; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.2%)
- **Documentation Coverage:** 93.1034% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 145.3)
  * `__add__` **(Many-Argument Workhorses)** (Impact: 56.3)
  * `__eq__` **(Compute Cores)** (Impact: 46.3)
  * `__bool__` **(Compute Cores)** (Impact: 23.5)
  * `_fix` **(Stateful Encapsulated Methods)** (Impact: 22.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 88 instances
* *State Mutation (weighted view):* 302
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 73`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 126`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 53.135
  * `Betweenness (structural):` 0.007663 | `Closeness (structural):` 0.184615
  * `Imports (Out-Degree: 1):` ._common, calendar, datetime, math, operator, six, warnings
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `python-dateutil-2.6.1/dateutil/test/test_parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.283)
- **Top Global Matches:** file_cluster_15: 7.283, file_cluster_11: 8.545, file_cluster_13: 8.759
- **Magnitude:** 560.68 | **LOC:** 898 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 15.285; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.7%), Connectivity (formerly Api Exposure) (15.4%), Complexity Load (formerly Cognitive Load) (5.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testIncreasingCTime` **(Compute Cores)** (Impact: 3.3)
    * *Intent:* # This test will check 200 different years, every month, every day, # every hour, every minute, ever...
  * `testMicrosecondPrecisionErrorReturns` **(Parameter Forwarders)** (Impact: 3.3)
    * *Intent:* # One more precision issue, discovered by Eric Brown. This should # be the last one, as we're no lon...
  * `testDateCommandFormatWithLong` **(Parameter Forwarders)** (Impact: 3.1)
  * `testIncreasingISOFormat` **(Parameter Forwarders)** (Impact: 3.1)
  * `testParseUnicodeWords` **(Parameter Forwarders)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 218`, Calls & Signatures With Arguments `args: 184`, Function Declarations `func_start: 184`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 41`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 184`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 188`, Imports & Includes `import: 10`
* *Defense:* Test Assertions `test: 195`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.285
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` ._common, __future__, datetime, dateutil.parser, dateutil.tz, six, six.moves
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python-dateutil-2.6.1/dateutil/tz/_common.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.304)
- **Top Global Matches:** file_cluster_16: 6.304, file_cluster_15: 6.466, file_cluster_13: 7.92
- **Magnitude:** 257.64 | **LOC:** 395 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 71.732; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 57.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fromutc` **(Many-Argument Workhorses)** (Impact: 13.7)
    * *Intent:* """ Given a datetime in UTC, return local time """
  * `_isdst` **(Stateful Encapsulated Methods)** (Impact: 13.1)
  * `_fromutc` **(Stateful Encapsulated Methods)** (Impact: 8.7)
    * *Intent:* """ Given a timezone-aware datetime in a given timezone, calculates a timezone-aware datetime in a n...
  * `enfold` **(Compute Cores)** (Impact: 8.3)
    * *Intent:* """ Provides a unified interface for assigning the ``fold`` attribute to datetimes both before and a...
  * `utcoffset` **(Compute Cores)** (Impact: 7.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 112
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 46`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 71.732
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.170707
  * `Imports (Out-Degree: 0):` datetime, functools, six
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `python-dateutil-2.6.1/dateutil/test/test_relativedelta.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.19)
- **Top Global Matches:** file_cluster_15: 7.19, file_cluster_13: 7.914, file_cluster_2: 8.106
- **Magnitude:** 246.78 | **LOC:** 578 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 15.285; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.6%), Connectivity (formerly Api Exposure) (13.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testAddTimedeltaToPopulatedRelativeDelta` **(I/O & Config Routines)** (Impact: 2.9)
  * `testRelativeDeltaFractionalNegativeOverflow` **(I/O & Config Routines)** (Impact: 2.8)
    * *Intent:* # Equivalent to (days=-1) rd1 = relativedelta(days=-0.5, hours=-12) self.assertEqual(rd1.normalized(...
  * `testInheritance` **(Parameter Forwarders)** (Impact: 2.7)
    * *Intent:* # Ensure that relativedelta is inheritance-friendly. class rdChildClass(relativedelta): pass ccRD = ...
  * `testRelativeDeltaFractionalAbsolutes` **(Annotated & Test Methods)** (Impact: 2.6)
    * *Intent:* # Fractional absolute values will soon be unsupported, # check for the deprecation warning. with sel...
  * `testAddTimedeltaToUnpopulatedRelativedelta` **(I/O & Config Routines)** (Impact: 2.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 54`, Unreferenced Definitions `unreferenced_by_name: 65`
* *Architecture:* Public / Exported Surface `api: 67`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 120`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.285
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ._common, __future__, calendar, datetime, dateutil.relativedelta
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python-dateutil-2.6.1/dateutil/test/_common.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.95)
- **Top Global Matches:** file_cluster_16: 6.95, file_cluster_15: 6.962, file_cluster_12: 7.407
- **Magnitude:** 203.46 | **LOC:** 293 | **CtrlFlow:** 11.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **10**; blast radius 32.969; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (75.7%), Connectivity (formerly Api Exposure) (51.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (21.6%)
- **Documentation Coverage:** 85.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assertPicklable` **(Many-Argument Workhorses)** (Impact: 10.5)
  * `__enter__` **(Compute Cores)** (Impact: 8.8)
  * `assertWarns` **(Many-Argument Workhorses)** (Impact: 7.7)
  * `set_current_tz` **(Compute Cores)** (Impact: 7.3)
  * `__exit__` **(Defensive Guards)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 85
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 53`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 11`, Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 32.969
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.133333
  * `Imports (Out-Degree: 0):` __future__, datetime, os, pickle, subprocess, tempfile, time, unittest...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `python-dateutil-2.6.1/dateutil/tz/win.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.622)
- **Top Global Matches:** file_cluster_12: 6.622, file_cluster_16: 7.209, file_cluster_15: 7.413
- **Magnitude:** 196.32 | **LOC:** 333 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 47.205; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.6%), Complexity Load (formerly Cognitive Load) (50.2%)
- **Documentation Coverage:** 58.6207% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__eq__` **(Defensive Guards)** (Impact: 23.4)
    * *Intent:* # Compare on all relevant dimensions, including name. if not isinstance(other, tzwinbase): return No...
  * `valuestodict` **(Compute Cores)** (Impact: 12.5)
    * *Intent:* """Convert a registry key's values to a dictionary."""
  * `picknthweekday` **(Many-Argument Workhorses)** (Impact: 5.9)
    * *Intent:* """ dayofweek == 0 means Sunday, whichweek 5 means last instance """
  * `transitions` **(Compute Cores)** (Impact: 5.0)
    * *Intent:* """ For a given year, get the DST on and off transition times, expressed always on the standard time...
  * `name_from_string` **(Defensive Guards)** (Impact: 4.9)
    * *Intent:* """ Parse strings as returned from the Windows registry into the time zone name as defined in the re...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 97
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 67`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 47.205
  * `Betweenness (structural):` 0.001533 | `Closeness (structural):` 0.16
  * `Imports (Out-Degree: 1):` ._common, ctypes, datetime, six, six.moves, struct
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `python-dateutil-2.6.1/dateutil/zoneinfo/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.873)
- **Top Global Matches:** file_cluster_15: 5.873, file_cluster_16: 8.149, file_cluster_11: 8.215
- **Magnitude:** 103.58 | **LOC:** 184 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **7**; blast radius 57.956; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (82.5%), Guard Balance (formerly Safety Score) (70.6%), Connectivity (formerly Api Exposure) (57.7%)
- **Documentation Coverage:** 47.0588% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Defensive Guards)** (Impact: 17.1)
  * `get_zonefile_instance` **(Compute Cores)** (Impact: 7.0)
    * *Intent:* """ This is a convenience function which provides a :class:`ZoneInfoFile` instance using the data pr...
  * `gettz` **(I/O & Config Routines)** (Impact: 4.6)
    * *Intent:* """ This retrieves a time zone from the local zoneinfo tarball that is packaged with dateutil. :para...
  * `gettz_db_metadata` **(I/O & Config Routines)** (Impact: 3.0)
    * *Intent:* """ Get the zonefile metadata See `zonefile_metadata`_ :returns: A dictionary with the database meta...
  * `get` **(Parameter Forwarders)** (Impact: 2.8)
    * *Intent:* """ Wrapper for :func:`ZoneInfoFile.zones.get`. This is a convenience method for retrieving zones fr...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 20`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 11`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 57.956
  * `Betweenness (structural):` 0.021264 | `Closeness (structural):` 0.175439
  * `Imports (Out-Degree: 1):` contextlib, dateutil.tz, io, json, pkgutil, tarfile, warnings
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `python-dateutil-2.6.1/dateutil/test/test_imports.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.964)
- **Top Global Matches:** file_cluster_15: 5.964, file_cluster_11: 7.724, file_cluster_13: 7.809
- **Magnitude:** 93.84 | **LOC:** 167 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 15.285; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.4%), Connectivity (formerly Api Exposure) (13.5%), Complexity Load (formerly Cognitive Load) (5.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testTzAll` **(Compute Cores)** (Impact: 5.2)
  * `testRRuleAll` **(Parameter Forwarders)** (Impact: 3.8)
  * `testParserAll` **(Parameter Forwarders)** (Impact: 3.3)
    * *Intent:* # All interface from dateutil.parser import parse from dateutil.parser import parserinfo # Other pub...
  * `testRelativeDeltaAll` **(Parameter Forwarders)** (Impact: 3.3)
  * `testZoneinfoStar` **(Parameter Forwarders)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 48`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 7`, Test Assertions `test: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.285
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` dateutil, dateutil.easter, dateutil.parser, dateutil.relativedelta, dateutil.rrule, dateutil.tz, dateutil.tzwin, dateutil.zoneinfo...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python-dateutil-2.6.1/dateutil/easter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.614)
- **Top Global Matches:** file_cluster_9: 6.614, file_cluster_15: 12.492, file_cluster_16: 12.499
- **Magnitude:** 60.64 | **LOC:** 90 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 40.748; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (77.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (35.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `easter` **(Many-Argument Workhorses)** (Impact: 14.1)
    * *Intent:* """ This method was ported from the work done by GM Arts, on top of the algorithm by Claus Tondering...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 40.748
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.141176
  * `Imports (Out-Degree: 0):` datetime
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `python-dateutil-2.6.1/dateutil/zoneinfo/rebuild.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.643)
- **Top Global Matches:** file_cluster_12: 7.643, file_cluster_7: 9.13, file_cluster_16: 10.2
- **Magnitude:** 32.32 | **LOC:** 53 | **CtrlFlow:** 11.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 29.089; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (58.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rebuild` **(Many-Argument Workhorses)** (Impact: 11.2)
    * *Intent:* """Rebuild the internal timezone info in dateutil/zoneinfo/zoneinfo*tar* filename is the timezone ta...
  * `_print_on_nosuchfile` **(Stateful Encapsulated Methods)** (Impact: 3.4)
    * *Intent:* """Print helpful troubleshooting message e is an exception raised by subprocess.check_call() """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 29.089
  * `Betweenness (structural):` 0.011494 | `Closeness (structural):` 0.066667
  * `Imports (Out-Degree: 1):` dateutil.zoneinfo, json, logging, os, shutil, subprocess, tempfile
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `python-dateutil-2.6.1/dateutil/_common.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.51)
- **Top Global Matches:** file_cluster_15: 5.51, file_cluster_11: 7.776, file_cluster_2: 7.907
- **Magnitude:** 31.98 | **LOC:** 35 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 71.298; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Connectivity (formerly Api Exposure) (65.6%), Guard Balance (formerly Safety Score) (53.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__eq__` **(Defensive Guards)** (Impact: 5.5)
  * `__call__` **(Compute Cores)** (Impact: 5.4)
  * `__repr__` **(Compute Cores)** (Impact: 4.5)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 71.298
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.160952
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `python-dateutil-2.6.1/updatezinfo.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.968)
- **Top Global Matches:** file_cluster_2: 6.968, file_cluster_15: 7.552, file_cluster_11: 7.906
- **Magnitude:** 29.62 | **LOC:** 56 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 15.285; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (60.6%), Complexity Load (formerly Cognitive Load) (59.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 6.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.285
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` dateutil.zoneinfo, hashlib, io, json, os, six.moves.urllib
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python-dateutil-2.6.1/dateutil/test/test_easter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.315)
- **Top Global Matches:** file_cluster_15: 7.315, file_cluster_2: 8.242, file_cluster_11: 8.443
- **Magnitude:** 20.1 | **LOC:** 100 | **CtrlFlow:** 4.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 15.285; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.8%), Connectivity (formerly Api Exposure) (7.8%), Complexity Load (formerly Cognitive Load) (3.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testEasterWestern` **(Parameter Forwarders)** (Impact: 3.0)
  * `testEasterOrthodox` **(Parameter Forwarders)** (Impact: 3.0)
  * `testEasterJulian` **(Parameter Forwarders)** (Impact: 3.0)
  * `testEasterBadMethod` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* # Invalid methods raise ValueError with self.assertRaises(ValueError): easter(1975, 4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.285
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` datetime, dateutil.easter, unittest, unittest2
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python-dateutil-2.6.1/dateutil/_version.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.123)
- **Top Global Matches:** file_cluster_2: 4.123, file_cluster_17: 6.25, file_cluster_13: 7.171
- **Magnitude:** 17.6 | **LOC:** 11 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 41.96; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.2%), Guard Balance (formerly Safety Score) (53.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 41.96
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.075
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `python-dateutil-2.6.1/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.097)
- **Top Global Matches:** file_cluster_2: 3.097, file_cluster_17: 4.822, file_cluster_13: 5.553
- **Magnitude:** 15.82 | **LOC:** 48 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 15.285; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (62.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (3.6%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`
* *Risk/State:* FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 6`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.285
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` codecs, dateutil._version, os, os.path, re, setuptools
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python-dateutil-2.6.1/zonefile_metadata.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.015)
- **Top Global Matches:** file_cluster_2: 2.015, file_cluster_17: 4.891, file_cluster_13: 6.239
- **Magnitude:** 15.5 | **LOC:** 25 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 15.285
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python-dateutil-2.6.1/dateutil/tz/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 4.791)
- **Top Global Matches:** file_cluster_14: 4.791, file_cluster_7: 6.837, file_cluster_5: 11.196
- **Magnitude:** 13.08 | **LOC:** 6 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **1**; blast radius 84.274; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (22.5%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 84.274
  * `Betweenness (structural):` 0.028544 | `Closeness (structural):` 0.196078
  * `Imports (Out-Degree: 1):` .tz
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `python-dateutil-2.6.1/dateutil/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.887)
- **Top Global Matches:** file_cluster_2: 4.887, file_cluster_17: 5.617, file_cluster_13: 5.993
- **Magnitude:** 10.52 | **LOC:** 3 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 16.097; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.097
  * `Betweenness (structural):` 0.001149 | `Closeness (structural):` 0.033333
  * `Imports (Out-Degree: 1):` ._version
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `python-dateutil-2.6.1/dateutil/test/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 15.285
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `python-dateutil-2.6.1/dateutil/tzwin.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 6.522)
- **Top Global Matches:** file_cluster_14: 6.522, file_cluster_7: 13.634, file_cluster_5: 17.036
- **Magnitude:** 10.52 | **LOC:** 3 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 18.353; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.353
  * `Betweenness (structural):` 0.001533 | `Closeness (structural):` 0.066667
  * `Imports (Out-Degree: 1):` .tz.win
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `python-dateutil-2.6.1/dateutil/test/_common.py` (PYTHON) | Magnitude: 203.46 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 140), Structural Keywords (return/def/void/export) (structural_boundaries: 72), State Mutation (state_mutation: 53), Variable Declarations (core_var_decl: 46)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `python-dateutil-2.6.1/dateutil/tz/tz.py` -> **Severity: 5.613** (Bridge: 0.0561 * Flux: 100.0%)
- `python-dateutil-2.6.1/dateutil/rrule.py` -> **Severity: 2.337** (Bridge: 0.0234 * Flux: 100.0%)
- `python-dateutil-2.6.1/dateutil/zoneinfo/__init__.py` -> **Severity: 2.126** (Bridge: 0.0213 * Flux: 100.0%)
- `python-dateutil-2.6.1/dateutil/parser.py` -> **Severity: 1.628** (Bridge: 0.0163 * Flux: 100.0%)
- `python-dateutil-2.6.1/dateutil/zoneinfo/rebuild.py` -> **Severity: 1.149** (Bridge: 0.0115 * Flux: 99.997%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `python-dateutil-2.6.1/dateutil/relativedelta.py` -> **Severity: 14.442** (Embedded: 0.1846 * Error Risk: 78.2288%)
- `python-dateutil-2.6.1/dateutil/parser.py` -> **Severity: 14.078** (Embedded: 0.1587 * Error Risk: 88.693%)
- `python-dateutil-2.6.1/dateutil/tz/tz.py` -> **Severity: 13.89** (Embedded: 0.1667 * Error Risk: 83.3421%)
- `python-dateutil-2.6.1/dateutil/tz/_common.py` -> **Severity: 12.922** (Embedded: 0.1707 * Error Risk: 75.6993%)
- `python-dateutil-2.6.1/dateutil/rrule.py` -> **Severity: 12.82** (Embedded: 0.1449 * Error Risk: 88.4566%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `python-dateutil-2.6.1/dateutil/tz/tz.py` -> **Severity: 8196.373** (Blast Radius: 105.016 * Doc Risk: 78.0488%)
- `python-dateutil-2.6.1/dateutil/_common.py` -> **Severity: 7129.8** (Blast Radius: 71.298 * Doc Risk: 100.0%)
- `python-dateutil-2.6.1/dateutil/relativedelta.py` -> **Severity: 4947.049** (Blast Radius: 53.135 * Doc Risk: 93.1034%)
- `python-dateutil-2.6.1/dateutil/tz/_common.py` -> **Severity: 4098.975** (Blast Radius: 71.732 * Doc Risk: 57.1429%)
- `python-dateutil-2.6.1/dateutil/parser.py` -> **Severity: 3722.902** (Blast Radius: 47.325 * Doc Risk: 78.6667%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 4429 call pairs -- scoped 35.8%, unique 0.0%, ambiguous 3.1%, external 61.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 4429 | 35.8% | 0.0% | 3.1% | 61.1% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 18 source files by call graph, 0 headers by include count, 13 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `python-dateutil-2.6.1/dateutil/parser.py` | 8 | 209 | 740 |
| `python-dateutil-2.6.1/dateutil/rrule.py` | 7 | 545 | 582 |
| `python-dateutil-2.6.1/dateutil/relativedelta.py` | 4 | 71 | 84 |
| `python-dateutil-2.6.1/dateutil/zoneinfo/__init__.py` | 3 | 7 | 9 |
| `python-dateutil-2.6.1/dateutil/easter.py` | 2 | 5 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| six | 10 | 13 | 0 |
| unittest2 | 3 | 3 | 0 |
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
