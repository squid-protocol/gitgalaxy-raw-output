# ARCHITECTURAL_BRIEF: referencing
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
- **Scope:** 330 analyzed artifact(s), 10120 LOC.
- **Load-bearing artifact:** `referencing-0.37.0/referencing/__init__.py` -- 8 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `referencing-0.37.0/referencing/_core.py` -- pulls in 12 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `referencing-0.37.0/referencing/tests/test_core.py` at magnitude 583.62 (structural weight, not risk).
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
| Total Artifacts | 353 |
| Analyzed Artifacts (Scanned) | 330 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 23 |
| Total LOC | 10120 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 93.5% |
| Dominant Lang | JSON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.0394 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1614 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 1.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.451 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 0 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JSON | 298 | 7275 | 90.3% |
| PYTHON | 18 | 2671 | 5.5% |
| YAML | 7 | 152 | 2.1% |
| MARKDOWN | 2 | 0 | 0.6% |
| PLAINTEXT | 2 | 0 | 0.6% |
| M4 | 2 | 13 | 0.6% |
| MAKEFILE | 1 | 9 | 0.3% |

## 4.1 SOURCE ENCODINGS
All 330 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 95%, Large Core Modules (2) 2%, Parameter Forwarders Files 1%, Generic / Templated Code Files 1%, Declarative / Non-Code 1%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 326 | 98.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 4 | 1.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 23*

**Composition by Extension & Reason:**
- `.rst`: 8x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.yaml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.txt`: 1x Excluded (Machine-Generated Source Code Signature: 96 LOC), 1x Excluded (Machine-Generated Source Code Signature: 25 LOC)
- `.toml`: 2x Excluded (Unsupported Extension: '.toml')
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.jsonc`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 46.1 | 1.0 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 77.0 | 2.9 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 1.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 0.4 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 64.7 | 1.2 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 2.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 4.6 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 29 | 6 | 0 | `referencing-0.37.0/referencing/tests/test_core.py` |
| cleanup | 39 | 6 | 0 | `referencing-0.37.0/referencing/tests/test_core.py` |
| guards | 240 | 15 | 0 | `referencing-0.37.0/referencing/tests/test_core.py` |
| danger | 91 | 12 | 0 | `referencing-0.37.0/referencing/_core.py` |
| concurrency | 28 | 2 | 0 | `referencing-0.37.0/referencing/jsonschema.py` |
| connectivity | 238 | 20 | 0 | `referencing-0.37.0/referencing/tests/test_core.py` |
| io | 12 | 4 | 0 | `referencing-0.37.0/suite/test_sanity.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 11 | 4 | 0 | `referencing-0.37.0/referencing/tests/test_retrieval.py` |
| regex | 0 | 0 | 0 | - |
| events | 9 | 4 | 0 | `referencing-0.37.0/.github/dependabot.yml` |
| tests | 178 | 6 | 0 | `referencing-0.37.0/referencing/tests/test_core.py` |
| docs | 86 | 13 | 0 | `referencing-0.37.0/referencing/_core.py` |
| debt | 21 | 6 | 0 | `referencing-0.37.0/referencing/exceptions.py` |
| mutation | 1211 | 19 | 0 | `referencing-0.37.0/referencing/tests/test_core.py` |
| dead_code | 126 | 10 | 0 | `referencing-0.37.0/referencing/tests/test_core.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 12 | 1 | 0 | `referencing-0.37.0/referencing/tests/test_core.py` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `referencing-0.37.0/suite/test_sanity.py` (Hits: 5)
- `referencing-0.37.0/referencing/tests/test_referencing_suite.py` (Hits: 3)
- `referencing-0.37.0/.github/workflows/ci.yml` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`referencing-0.37.0/referencing/__init__.py`) — 8 inbound connections
2. **_core.py** (`referencing-0.37.0/referencing/_core.py`) — 8 inbound connections
3. **exceptions.py** (`referencing-0.37.0/referencing/exceptions.py`) — 6 inbound connections
4. **jsonschema.py** (`referencing-0.37.0/referencing/jsonschema.py`) — 5 inbound connections
5. **typing.py** (`referencing-0.37.0/referencing/typing.py`) — 4 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **_core.py** (`referencing-0.37.0/referencing/_core.py`) — 12 outbound dependencies
2. **retrieval.py** (`referencing-0.37.0/referencing/retrieval.py`) — 8 outbound dependencies
3. **test_referencing_suite.py** (`referencing-0.37.0/referencing/tests/test_referencing_suite.py`) — 7 outbound dependencies
4. **jsonschema.py** (`referencing-0.37.0/referencing/jsonschema.py`) — 7 outbound dependencies
5. **test_retrieval.py** (`referencing-0.37.0/referencing/tests/test_retrieval.py`) — 6 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_subresources_of_with_crazy_aP_items_dependencies` **(Stateful Encapsulated Methods)** (@ `referencing-0.37.0/referencing/jsonschema.py`) -> Impact: **30.0** | LOC: 40
- `_subresources_of_with_crazy_items_dependencies` **(Stateful Encapsulated Methods)** (@ `referencing-0.37.0/referencing/jsonschema.py`) -> Impact: **27.9** | LOC: 37
- `_subresources_of_with_crazy_items` **(Stateful Encapsulated Methods)** (@ `referencing-0.37.0/referencing/jsonschema.py`) -> Impact: **23.5** | LOC: 30
- `subresources_of` **(Defensive Guards)** (@ `referencing-0.37.0/referencing/jsonschema.py`) -> Impact: **21.2** | LOC: 29
- `subresources_of` **(Defensive Guards)** (@ `referencing-0.37.0/referencing/jsonschema.py`) -> Impact: **19.7** | LOC: 26
- `_subresources_of` **(Stateful Encapsulated Methods)** (@ `referencing-0.37.0/referencing/jsonschema.py`) -> Impact: **17.3** | LOC: 26
- `subresources_of` **(Defensive Guards)** (@ `referencing-0.37.0/referencing/jsonschema.py`) -> Impact: **16.5** | LOC: 19
- `_maybe_in_subresource_crazy_items` **(Stateful Encapsulated Methods)** (@ `referencing-0.37.0/referencing/jsonschema.py`) -> Impact: **15.3** | LOC: 26
- `_maybe_in_subresource_crazy_items_dependencies` **(Stateful Encapsulated Methods)** (@ `referencing-0.37.0/referencing/jsonschema.py`) -> Impact: **15.3** | LOC: 26
- `maybe_in_subresource` **(Defensive Guards)** (@ `referencing-0.37.0/referencing/jsonschema.py`) -> Impact: **14.8** | LOC: 17

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `referencing-0.37.0/referencing` | 8 | 996.68 | 10.01% | 13.57% |
| `referencing-0.37.0/suite/tests/json-schema-draft-2019-09` | 56 | 867.62 | 0.0% | 0.0% |
| `referencing-0.37.0/suite/tests/json-schema-draft-07` | 55 | 852.08 | 0.0% | 0.0% |
| `referencing-0.37.0/suite/tests/json-schema-draft-2020-12` | 53 | 821.1 | 0.0% | 0.0% |
| `referencing-0.37.0/referencing/tests` | 6 | 815.84 | 17.34% | 0.0% |
| `referencing-0.37.0/suite/tests/json-schema-draft-06` | 51 | 790.42 | 0.0% | 0.0% |
| `referencing-0.37.0/suite/tests/json-schema-draft-04` | 50 | 774.92 | 0.0% | 0.0% |
| `referencing-0.37.0/suite/tests/json-schema-draft-03` | 31 | 477.48 | 0.0% | 0.0% |
| `referencing-0.37.0` | 3 | 115.38 | 13.96% | 14.92% |
| `referencing-0.37.0/docs` | 4 | 68.58 | 11.53% | 14.43% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `referencing-0.37.0/referencing/exceptions.py` -> **100.0%** Exposure
- `referencing-0.37.0/suite/test_sanity.py` -> **81.7574%** Exposure
- `referencing-0.37.0/noxfile.py` -> **44.7711%** Exposure
- `referencing-0.37.0/docs/Makefile` -> **37.7541%** Exposure
- `referencing-0.37.0/suite/noxfile.py` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `referencing-0.37.0/referencing/_core.py` -> **100.0%** Exposure
- `referencing-0.37.0/noxfile.py` -> **99.9995%** Exposure
- `referencing-0.37.0/docs/conf.py` -> **99.9982%** Exposure
- `referencing-0.37.0/suite/noxfile.py` -> **99.8341%** Exposure
- `referencing-0.37.0/suite/test_sanity.py` -> **99.1837%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `referencing-0.37.0/referencing/tests/test_core.py` -> **92** Orphaned Functions | **4** Duplicates
- `referencing-0.37.0/referencing/tests/test_jsonschema.py` -> **18** Orphaned Functions | **0** Duplicates
- `referencing-0.37.0/referencing/exceptions.py` -> **0** Orphaned Functions | **10** Duplicates
- `referencing-0.37.0/referencing/tests/test_retrieval.py` -> **4** Orphaned Functions | **3** Duplicates
- `referencing-0.37.0/noxfile.py` -> **3** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `88` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `referencing-0.37.0/referencing/tests/test_core.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.82)
- **Top Global Matches:** file_cluster_12: 6.82, file_cluster_7: 9.317, file_cluster_15: 9.684
- **Magnitude:** 583.62 | **LOC:** 1058 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 2.551; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.6%), Complexity Load (formerly Cognitive Load) (26.8%), Connectivity (formerly Api Exposure) (13.5%)
- **Documentation Coverage:** 89.4231% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_iter` **(Type Conversions)** (Impact: 4.5)
  * `test_retrieve_arbitrary_exception` **(Defensive Guards)** (Impact: 3.4)
  * `test_retrieve_no_such_resource` **(Defensive Guards)** (Impact: 3.4)
  * `test_combine` **(I/O & Config Routines)** (Impact: 3.3)
  * `test_combine_with_common_retrieve` **(Defensive Guards)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 248
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 268`, Calls & Signatures With Arguments `args: 118`, Function Declarations `func_start: 104`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 232`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 92`
* *Architecture:* Public / Exported Surface `api: 110`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 105`, Documentation Blocks `doc: 11`, Test Assertions `test: 124`, Resource Cleanup (close/free/dispose) `cleanup: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` pytest, referencing, referencing.jsonschema, rpds
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `referencing-0.37.0/referencing/_core.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 5.656)
- **Top Global Matches:** file_cluster_5: 5.656, file_cluster_12: 7.803, file_cluster_7: 9.32
- **Magnitude:** 446.88 | **LOC:** 740 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **12**; blast radius 61.341; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (77.0%), Connectivity (formerly Api Exposure) (55.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 28.7879% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pointer` **(Many-Argument Workhorses)** (Impact: 13.8)
    * *Intent:* """ Resolve the given JSON pointer. Raises: `exceptions.PointerToNowhere` if the pointer points to a...
  * `anchor` **(Many-Argument Workhorses)** (Impact: 13.3)
    * *Intent:* """ Retrieve a given anchor from a resource which must already be crawled. """
  * `lookup` **(Defensive Guards)** (Impact: 11.0)
    * *Intent:* """ Resolve the given reference to the resource it points to. Raises: `exceptions.Unresolvable` or a...
  * `combine` **(Compute Cores)** (Impact: 10.1)
    * *Intent:* """ Combine together one or more other registries, producing a unified one. """
  * `crawl` **(Compute Cores)** (Impact: 9.6)
    * *Intent:* """ Crawl all added resources, discovering subresources. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 70 instances
* *State Mutation (weighted view):* 225
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 85`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 36`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 32`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 61.341
  * `Betweenness (structural):` 0.000115 | `Closeness (structural):` 0.025329
  * `Imports (Out-Degree: 3):` __future__, attrs, collections.abc, enum, referencing, referencing._attrs, referencing.jsonschema, referencing.typing...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `referencing-0.37.0/referencing/jsonschema.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.617)
- **Top Global Matches:** file_cluster_5: 8.617, file_cluster_12: 8.886, file_cluster_9: 10.057
- **Magnitude:** 426.1 | **LOC:** 643 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **7**; blast radius 22.157; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 88.2353% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_subresources_of_with_crazy_aP_items_dependencies` **(Stateful Encapsulated Methods)** (Impact: 30.0)
  * `_subresources_of_with_crazy_items_dependencies` **(Stateful Encapsulated Methods)** (Impact: 27.9)
  * `_subresources_of_with_crazy_items` **(Stateful Encapsulated Methods)** (Impact: 23.5)
  * `subresources_of` **(Defensive Guards)** (Impact: 21.2)
  * `subresources_of` **(Defensive Guards)** (Impact: 19.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 92
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 40`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 10`, Immutability (const/readonly/final) `immutability_locks: 21`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 22.157
  * `Betweenness (structural):` 2.7e-05 | `Closeness (structural):` 0.017879
  * `Imports (Out-Degree: 4):` __future__, collections.abc, referencing, referencing._attrs, referencing._core, referencing.typing, typing
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `referencing-0.37.0/referencing/tests/test_jsonschema.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.715)
- **Top Global Matches:** file_cluster_13: 6.715, file_cluster_11: 7.395, file_cluster_2: 7.646
- **Magnitude:** 102.92 | **LOC:** 383 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 2.551; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.9%), Connectivity (formerly Api Exposure) (9.9%)
- **Documentation Coverage:** 94.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multiple_lookup_trivial_dynamic_ref` **(I/O & Config Routines)** (Impact: 2.5)
  * `test_multiple_lookup_dynamic_ref_to_nondynamic_ref` **(I/O & Config Routines)** (Impact: 2.5)
  * `test_multiple_lookup_recursive_ref_to_bool` **(I/O & Config Routines)** (Impact: 2.5)
  * `test_multiple_lookup_recursive_ref_with_nonrecursive_ref` **(I/O & Config Routines)** (Impact: 2.5)
  * `test_schemas_with_explicit_schema_keywords_are_detected` **(Annotated & Test Methods)** (Impact: 2.1)
    * *Intent:* """ The $schema keyword in JSON Schema is a dialect identifier. """
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 46`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 1`, Test Assertions `test: 31`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` pytest, referencing, referencing.jsonschema
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `referencing-0.37.0/noxfile.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.823)
- **Top Global Matches:** file_cluster_12: 6.823, file_cluster_13: 7.997, file_cluster_16: 8.433
- **Magnitude:** 102.82 | **LOC:** 186 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 2.551; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (44.8%)
- **Documentation Coverage:** 12.7263% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tests` **(Compute Cores)** (Impact: 14.1)
    * *Intent:* """ Run the test suite with a corresponding Python version. """
  * `requirements` **(Compute Cores)** (Impact: 6.5)
    * *Intent:* """ Update the project's pinned requirements. You should commit the result afterwards. """
  * `docs` **(Compute Cores)** (Impact: 6.2)
    * *Intent:* """ Build the documentation using a specific Sphinx builder. """
  * `session` **(Encapsulated Accessors)** (Impact: 4.3)
  * `_session` **(Encapsulated Accessors)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 20`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 9`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` nox, os, pathlib, tempfile
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `referencing-0.37.0/referencing/tests/test_retrieval.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.895)
- **Top Global Matches:** file_cluster_12: 7.895, file_cluster_13: 8.339, file_cluster_10: 9.68
- **Magnitude:** 59.04 | **LOC:** 107 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 2.551; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.9%), Complexity Load (formerly Cognitive Load) (40.0%), Connectivity (formerly Api Exposure) (9.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_custom_cache` **(Defensive Guards)** (Impact: 4.7)
  * `test_it_caches_retrieved_resources` **(Annotated & Test Methods)** (Impact: 2.3)
  * `test_custom_loader` **(Annotated & Test Methods)** (Impact: 2.3)
  * `test_custom_from_contents` **(Annotated & Test Methods)** (Impact: 2.3)
  * `retrieve` **(Annotated & Test Methods)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 29`, Duplicated Logic `duplicate_logic: 3`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Test Assertions `test: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` functools, json, pytest, referencing, referencing.jsonschema, referencing.retrieval
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `referencing-0.37.0/referencing/tests/test_referencing_suite.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.474)
- **Top Global Matches:** file_cluster_15: 8.474, file_cluster_9: 8.505, file_cluster_16: 9.889
- **Magnitude:** 49.5 | **LOC:** 67 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 2.551; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (63.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (33.7%), Connectivity (formerly Api Exposure) (5.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_referencing_suite` **(Defensive Guards)** (Impact: 13.6)
  * `__str__` **(Parameter Forwarders)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 13`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 2`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 6`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` json, os, pathlib, pytest, referencing, referencing.exceptions, referencing.jsonschema
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `referencing-0.37.0/docs/conf.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.789)
- **Top Global Matches:** file_cluster_15: 5.789, file_cluster_16: 6.765, file_cluster_2: 6.81
- **Magnitude:** 48.9 | **LOC:** 130 | **CtrlFlow:** 4.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 2.551; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (46.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_resolve_broken_refs` **(Stateful Encapsulated Methods)** (Impact: 12.1)
  * `setup` **(Parameter Forwarders)** (Impact: 1.5)
  * `entire_domain` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 26`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` importlib.metadata, re, url
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `referencing-0.37.0/referencing/exceptions.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.277)
- **Top Global Matches:** file_cluster_7: 6.277, file_cluster_12: 8.051, file_cluster_5: 9.032
- **Magnitude:** 48.36 | **LOC:** 166 | **CtrlFlow:** 8.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **6**; blast radius 26.861; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (66.1%), Mutation Surface (formerly State Flux) (62.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__eq__` **(Parameter Forwarders)** (Impact: 3.7)
  * `__eq__` **(Parameter Forwarders)** (Impact: 3.7)
  * `__eq__` **(Parameter Forwarders)** (Impact: 3.7)
  * `__eq__` **(Parameter Forwarders)** (Impact: 3.7)
  * `__eq__` **(Parameter Forwarders)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 2`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 26.861
  * `Betweenness (structural):` 2.2e-05 | `Closeness (structural):` 0.020263
  * `Imports (Out-Degree: 2):` __future__, attrs, referencing, referencing._attrs, referencing.typing, typing
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `referencing-0.37.0/suite/noxfile.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.004)
- **Top Global Matches:** file_cluster_7: 7.004, file_cluster_5: 9.317, file_cluster_12: 9.567
- **Magnitude:** 24.6 | **LOC:** 37 | **CtrlFlow:** 5.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 2.551; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Guard Balance (formerly Safety Score) (61.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (37.8%)
- **Documentation Coverage:** 21.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `session` **(Encapsulated Accessors)** (Impact: 3.8)
  * `_session` **(Encapsulated Accessors)** (Impact: 3.0)
  * `tests` **(Annotated & Test Methods)** (Impact: 1.7)
    * *Intent:* """ Run the sanity test suite to check the tests themselves. """
  * `style` **(Annotated & Test Methods)** (Impact: 1.7)
    * *Intent:* """ Check Python code style in the sanity test suite. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` nox, pathlib
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `referencing-0.37.0/referencing/retrieval.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.575)
- **Top Global Matches:** file_cluster_0: 6.575, file_cluster_13: 9.449, file_cluster_15: 10.542
- **Magnitude:** 22.36 | **LOC:** 95 | **CtrlFlow:** 7.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 2.985; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.2%), Guard Balance (formerly Safety Score) (52.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (25.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `to_cached_resource` **(Many-Argument Workhorses)** (Impact: 7.4)
  * `decorator` **(Generic / Templated Code)** (Impact: 1.8)
  * `cached_retrieve` **(Annotated & Test Methods)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.985
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.00304
  * `Imports (Out-Degree: 2):` __future__, collections.abc, functools, json, referencing, referencing.typing, typing, typing_extensions
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `referencing-0.37.0/referencing/typing.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.971)
- **Top Global Matches:** file_cluster_5: 7.971, file_cluster_7: 8.844, file_cluster_12: 10.618
- **Magnitude:** 17.2 | **LOC:** 62 | **CtrlFlow:** 5.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 37.296; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.7%), Connectivity (formerly Api Exposure) (64.7%), Guard Balance (formerly Safety Score) (54.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* """ Retrieve the resource with the given URI. Raise `referencing.exceptions.NoSuchResource` if you w...
  * `resolve` **(Parameter Forwarders)** (Impact: 2.0)
    * *Intent:* """ Return the resource for this anchor. """
  * `name` **(Annotated & Test Methods)** (Impact: 1.7)
    * *Intent:* """ Return the name of this anchor. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 37.296
  * `Betweenness (structural):` 2.3e-05 | `Closeness (structural):` 0.018997
  * `Imports (Out-Degree: 1):` __future__, collections.abc, referencing._core, typing, typing_extensions
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `referencing-0.37.0/suite/tests/json-schema-draft-04/rfc3986-normalization-on-insertion.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.043)
- **Top Global Matches:** file_cluster_2: 2.043, file_cluster_17: 4.898, file_cluster_13: 6.256
- **Magnitude:** 17.06 | **LOC:** 104 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `referencing-0.37.0/suite/tests/json-schema-draft-04/rfc3986-normalization-on-retrieval.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.043)
- **Top Global Matches:** file_cluster_2: 2.043, file_cluster_17: 4.898, file_cluster_13: 6.256
- **Magnitude:** 17.06 | **LOC:** 104 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `referencing-0.37.0/suite/tests/json-schema-draft-06/rfc3986-normalization-on-insertion.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.043)
- **Top Global Matches:** file_cluster_2: 2.043, file_cluster_17: 4.898, file_cluster_13: 6.256
- **Magnitude:** 17.06 | **LOC:** 104 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `referencing-0.37.0/suite/tests/json-schema-draft-06/rfc3986-normalization-on-retrieval.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.043)
- **Top Global Matches:** file_cluster_2: 2.043, file_cluster_17: 4.898, file_cluster_13: 6.256
- **Magnitude:** 17.06 | **LOC:** 104 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `referencing-0.37.0/suite/tests/json-schema-draft-07/rfc3986-normalization-on-insertion.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.043)
- **Top Global Matches:** file_cluster_2: 2.043, file_cluster_17: 4.898, file_cluster_13: 6.256
- **Magnitude:** 17.06 | **LOC:** 104 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `referencing-0.37.0/suite/tests/json-schema-draft-07/rfc3986-normalization-on-retrieval.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.043)
- **Top Global Matches:** file_cluster_2: 2.043, file_cluster_17: 4.898, file_cluster_13: 6.256
- **Magnitude:** 17.06 | **LOC:** 104 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `referencing-0.37.0/suite/tests/json-schema-draft-2019-09/rfc3986-normalization-on-insertion.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.043)
- **Top Global Matches:** file_cluster_2: 2.043, file_cluster_17: 4.898, file_cluster_13: 6.256
- **Magnitude:** 17.06 | **LOC:** 104 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `referencing-0.37.0/suite/tests/json-schema-draft-2019-09/rfc3986-normalization-on-retrieval.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.043)
- **Top Global Matches:** file_cluster_2: 2.043, file_cluster_17: 4.898, file_cluster_13: 6.256
- **Magnitude:** 17.06 | **LOC:** 104 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `referencing-0.37.0/suite/tests/json-schema-draft-2020-12/rfc3986-normalization-on-insertion.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.043)
- **Top Global Matches:** file_cluster_2: 2.043, file_cluster_17: 4.898, file_cluster_13: 6.256
- **Magnitude:** 17.06 | **LOC:** 104 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `referencing-0.37.0/suite/tests/json-schema-draft-2020-12/rfc3986-normalization-on-retrieval.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.043)
- **Top Global Matches:** file_cluster_2: 2.043, file_cluster_17: 4.898, file_cluster_13: 6.256
- **Magnitude:** 17.06 | **LOC:** 104 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `referencing-0.37.0/suite/test-schema.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.024)
- **Top Global Matches:** file_cluster_2: 2.024, file_cluster_17: 4.891, file_cluster_13: 6.249
- **Magnitude:** 16.72 | **LOC:** 89 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `referencing-0.37.0/suite/tests/json-schema-draft-04/tag-uris.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.003)
- **Top Global Matches:** file_cluster_2: 2.003, file_cluster_17: 4.883, file_cluster_13: 6.24
- **Magnitude:** 16.28 | **LOC:** 65 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `referencing-0.37.0/suite/tests/json-schema-draft-06/tag-uris.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.003)
- **Top Global Matches:** file_cluster_2: 2.003, file_cluster_17: 4.883, file_cluster_13: 6.24
- **Magnitude:** 16.28 | **LOC:** 65 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.551
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `referencing-0.37.0/referencing/tests/test_referencing_suite.py` (PYTHON) | Magnitude: 49.5 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 14), State Mutation (state_mutation: 13)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `referencing-0.37.0/referencing/_core.py` -> **Severity: 0.011** (Bridge: 0.0001 * Flux: 100.0%)
- `referencing-0.37.0/referencing/jsonschema.py` -> **Severity: 0.003** (Bridge: 0.0 * Flux: 98.0737%)
- `referencing-0.37.0/referencing/typing.py` -> **Severity: 0.002** (Bridge: 0.0 * Flux: 91.6827%)
- `referencing-0.37.0/referencing/exceptions.py` -> **Severity: 0.001** (Bridge: 0.0 * Flux: 62.0475%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `referencing-0.37.0/referencing/_core.py` -> **Severity: 1.949** (Embedded: 0.0253 * Error Risk: 76.9593%)
- `referencing-0.37.0/referencing/exceptions.py` -> **Severity: 1.34** (Embedded: 0.0203 * Error Risk: 66.1446%)
- `referencing-0.37.0/referencing/__init__.py` -> **Severity: 1.182** (Embedded: 0.0234 * Error Risk: 50.5714%)
- `referencing-0.37.0/referencing/jsonschema.py` -> **Severity: 1.048** (Embedded: 0.0179 * Error Risk: 58.6051%)
- `referencing-0.37.0/referencing/typing.py` -> **Severity: 1.042** (Embedded: 0.019 * Error Risk: 54.8419%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `referencing-0.37.0/referencing/exceptions.py` -> **Severity: 2686.1** (Blast Radius: 26.861 * Doc Risk: 100.0%)
- `referencing-0.37.0/referencing/jsonschema.py` -> **Severity: 1955.03** (Blast Radius: 22.157 * Doc Risk: 88.2353%)
- `referencing-0.37.0/referencing/_core.py` -> **Severity: 1765.879** (Blast Radius: 61.341 * Doc Risk: 28.7879%)
- `referencing-0.37.0/referencing/retrieval.py` -> **Severity: 298.5** (Blast Radius: 2.985 * Doc Risk: 100.0%)
- `referencing-0.37.0/docs/Makefile` -> **Severity: 255.1** (Blast Radius: 2.551 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 768 call pairs -- scoped 60.4%, unique 0.0%, ambiguous 0.3%, external 39.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 768 | 60.4% | 0.0% | 0.3% | 39.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 19 source files by call graph, 0 headers by include count, 311 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `referencing-0.37.0/referencing/_core.py` | 6 | 104 | 96 |
| `referencing-0.37.0/referencing/jsonschema.py` | 3 | 11 | 0 |
| `referencing-0.37.0/referencing/retrieval.py` | 1 | 4 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 6 | 6 | 0 |
| attrs | 3 | 3 | 0 |
| typing_extensions | 3 | 3 | 0 |
| nox | 2 | 2 | 0 |
| rpds | 2 | 2 | 0 |
| attr | 1 | 1 | 0 |
| url | 1 | 1 | 0 |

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
