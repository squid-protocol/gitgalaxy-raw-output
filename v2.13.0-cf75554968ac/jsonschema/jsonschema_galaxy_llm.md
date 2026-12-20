# ARCHITECTURAL_BRIEF: jsonschema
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
- **Scope:** 599 analyzed artifact(s), 81105 LOC.
- **Load-bearing artifact:** `jsonschema-4.26.0/jsonschema/__init__.py` -- 17 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `jsonschema-4.26.0/jsonschema/validators.py` -- pulls in 21 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `jsonschema-4.26.0/jsonschema/tests/test_validators.py` at magnitude 1044.12 (structural weight, not risk).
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
| Total Artifacts | 632 |
| Analyzed Artifacts (Scanned) | 599 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 33 |
| Total LOC | 81105 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 94.8% |
| Dominant Lang | JSON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2997 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2265 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 1.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.9167 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 5 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JSON | 536 | 71970 | 89.5% |
| PYTHON | 41 | 8490 | 6.8% |
| YAML | 9 | 254 | 1.5% |
| MARKDOWN | 5 | 0 | 0.8% |
| PLAINTEXT | 4 | 0 | 0.7% |
| MAKEFILE | 1 | 192 | 0.2% |
| BATCH | 1 | 166 | 0.2% |
| M4 | 1 | 10 | 0.2% |
| TYPESCRIPT | 1 | 23 | 0.2% |

## 4.1 SOURCE ENCODINGS
All 599 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 93%, Parameter Forwarders Files 2%, Declarative / Non-Code 2%, Large Core Modules (3) 1%, Compute Cores Files 1%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 590 | 98.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 9 | 1.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 33*

**Composition by Extension & Reason:**
- `.rst`: 13x Excluded (Unsupported Extension: '.rst')
- `.json`: 1x Excluded (Static Asset Blob without Intent: 1068 LOC), 1x Excluded (Static Asset Blob without Intent: 1677 LOC), 1x Excluded (Static Asset Blob without Intent: 1091 LOC)
- `no_extension`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.yaml`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.txt`: 1x Excluded (Machine-Generated Source Code Signature: 113 LOC)
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 79.5 | 1.6 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 3.9 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 0.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 1.2 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 57.9 | 1.1 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 76.9 | 0.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 3.8 | 0.0 | 0.0 |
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
| memory | 149 | 19 | 0 | `jsonschema-4.26.0/jsonschema/tests/test_cli.py` |
| cleanup | 160 | 16 | 0 | `jsonschema-4.26.0/jsonschema/tests/test_validators.py` |
| guards | 220 | 20 | 0 | `jsonschema-4.26.0/jsonschema/validators.py` |
| danger | 192 | 25 | 0 | `jsonschema-4.26.0/jsonschema/validators.py` |
| concurrency | 93 | 9 | 0 | `jsonschema-4.26.0/jsonschema/_keywords.py` |
| connectivity | 750 | 34 | 0 | `jsonschema-4.26.0/jsonschema/tests/test_validators.py` |
| io | 53 | 11 | 0 | `jsonschema-4.26.0/json/bin/annotate-specification-links` |
| crypto | 0 | 0 | 0 | - |
| ipc | 13 | 3 | 0 | `jsonschema-4.26.0/jsonschema/tests/test_cli.py` |
| time | 2 | 1 | 0 | `jsonschema-4.26.0/jsonschema/_format.py` |
| serialization | 38 | 9 | 0 | `jsonschema-4.26.0/jsonschema/tests/test_cli.py` |
| regex | 12 | 7 | 0 | `jsonschema-4.26.0/jsonschema/_format.py` |
| events | 6 | 3 | 0 | `jsonschema-4.26.0/.github/dependabot.yml` |
| tests | 1109 | 10 | 0 | `jsonschema-4.26.0/jsonschema/tests/test_validators.py` |
| docs | 198 | 41 | 0 | `jsonschema-4.26.0/jsonschema/tests/test_deprecations.py` |
| debt | 95 | 11 | 0 | `jsonschema-4.26.0/docs/Makefile` |
| mutation | 3431 | 55 | 0 | `jsonschema-4.26.0/jsonschema/tests/test_validators.py` |
| dead_code | 417 | 13 | 0 | `jsonschema-4.26.0/jsonschema/tests/test_validators.py` |
| credential | 5 | 5 | 0 | `jsonschema-4.26.0/json/tests/draft-next/optional/format/idn-hostname.json` |
| threat | 27 | 11 | 0 | `jsonschema-4.26.0/json/tests/draft-next/optional/format/idn-hostname.json` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `jsonschema-4.26.0/json/bin/annotate-specification-links` (Hits: 13)
- `jsonschema-4.26.0/json/bin/jsonschema_suite` (Hits: 9)
- `jsonschema-4.26.0/jsonschema/cli.py` (Hits: 8)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`jsonschema-4.26.0/jsonschema/__init__.py`) — 17 inbound connections
2. **exceptions.py** (`jsonschema-4.26.0/jsonschema/exceptions.py`) — 14 inbound connections
3. **validators.py** (`jsonschema-4.26.0/jsonschema/validators.py`) — 13 inbound connections
4. **protocols.py** (`jsonschema-4.26.0/jsonschema/protocols.py`) — 11 inbound connections
5. **_format.py** (`jsonschema-4.26.0/jsonschema/_format.py`) — 5 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **validators.py** (`jsonschema-4.26.0/jsonschema/validators.py`) — 21 outbound dependencies
2. **_format.py** (`jsonschema-4.26.0/jsonschema/_format.py`) — 19 outbound dependencies
3. **test_validators.py** (`jsonschema-4.26.0/jsonschema/tests/test_validators.py`) — 18 outbound dependencies
4. **_suite.py** (`jsonschema-4.26.0/jsonschema/tests/_suite.py`) — 17 outbound dependencies
5. **jsonschema_suite** (`jsonschema-4.26.0/json/bin/jsonschema_suite`) — 15 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `create` **(Many-Argument Workhorses)** (@ `jsonschema-4.26.0/jsonschema/validators.py`) -> Impact: **160.3** | LOC: 378
- `_checks_drafts` **(Many-Argument Workhorses)** (@ `jsonschema-4.26.0/jsonschema/_format.py`) -> Impact: **56.2** | LOC: 44
- `find_evaluated_property_keys_by_schema` **(Many-Argument Workhorses)** (@ `jsonschema-4.26.0/jsonschema/_legacy_keywords.py`) -> Impact: **56.1** | LOC: 83
- `find_evaluated_property_keys_by_schema` **(Many-Argument Workhorses)** (@ `jsonschema-4.26.0/jsonschema/_utils.py`) -> Impact: **50.5** | LOC: 90
  * *Intent:* """ Get all keys of items that get evaluated under the current schema. Covers all keywords related to unevaluatedProperties: properties, additionalPro...
- `find_evaluated_item_indexes_by_schema` **(Many-Argument Workhorses)** (@ `jsonschema-4.26.0/jsonschema/_legacy_keywords.py`) -> Impact: **41.8** | LOC: 76
  * *Intent:* """ Get all indexes of items that get evaluated under the current schema. Covers all keywords related to unevaluatedItems: items, prefixItems, if, the...
- `find_evaluated_item_indexes_by_schema` **(Many-Argument Workhorses)** (@ `jsonschema-4.26.0/jsonschema/_utils.py`) -> Impact: **39.8** | LOC: 75
  * *Intent:* """ Get all indexes of items that get evaluated under the current schema. Covers all keywords related to unevaluatedItems: items, prefixItems, if, the...
- `descend` **(Many-Argument Workhorses)** (@ `jsonschema-4.26.0/jsonschema/validators.py`) -> Impact: **36.9** | LOC: 51
- `resolve_fragment` **(Defensive Guards)** (@ `jsonschema-4.26.0/jsonschema/validators.py`) -> Impact: **28.7** | LOC: 54
  * *Intent:* """ Resolve a ``fragment`` within the referenced ``document``. Arguments: document: The referent document
- `__init__` **(Stateful Encapsulated Methods)** (@ `jsonschema-4.26.0/jsonschema/validators.py`) -> Impact: **25.9** | LOC: 37
- `additionalProperties` **(Many-Argument Workhorses)** (@ `jsonschema-4.26.0/jsonschema/_keywords.py`) -> Impact: **25.6** | LOC: 21

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `jsonschema-4.26.0/jsonschema` | 12 | 3105.04 | 36.91% | 22.96% |
| `jsonschema-4.26.0/jsonschema/tests` | 11 | 2345.08 | 9.15% | 0.0% |
| `jsonschema-4.26.0/json/tests/draft-next` | 45 | 857.94 | 0.0% | 0.0% |
| `jsonschema-4.26.0/json/tests/draft2020-12` | 44 | 845.7 | 0.0% | 0.0% |
| `jsonschema-4.26.0/json/tests/draft2019-09` | 44 | 835.8 | 0.0% | 0.0% |
| `jsonschema-4.26.0/json/tests/draft6` | 36 | 674.58 | 0.0% | 0.0% |
| `jsonschema-4.26.0/json/tests/draft7` | 36 | 667.34 | 0.0% | 0.0% |
| `jsonschema-4.26.0/json/tests/draft4` | 30 | 549.48 | 0.0% | 0.0% |
| `jsonschema-4.26.0/json/tests/draft3` | 25 | 439.04 | 0.0% | 0.0% |
| `jsonschema-4.26.0/json/bin` | 4 | 386.06 | 16.54% | 14.2% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `jsonschema-4.26.0/jsonschema/_keywords.py` -> **99.9973%** Exposure
- `jsonschema-4.26.0/jsonschema/_legacy_keywords.py` -> **98.2235%** Exposure
- `jsonschema-4.26.0/json/bin/jsonschema_suite` -> **56.782%** Exposure
- `jsonschema-4.26.0/noxfile.py` -> **38.9666%** Exposure
- `jsonschema-4.26.0/jsonschema/_typing.py` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `jsonschema-4.26.0/json/bin/annotate-specification-links` -> **100.0%** Exposure
- `jsonschema-4.26.0/jsonschema/_keywords.py` -> **100.0%** Exposure
- `jsonschema-4.26.0/jsonschema/_legacy_keywords.py` -> **100.0%** Exposure
- `jsonschema-4.26.0/jsonschema/_utils.py` -> **100.0%** Exposure
- `jsonschema-4.26.0/jsonschema/benchmarks/nested_schemas.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `jsonschema-4.26.0/jsonschema/tests/test_validators.py` -> **169** Orphaned Functions | **0** Duplicates
- `jsonschema-4.26.0/jsonschema/tests/test_exceptions.py` -> **61** Orphaned Functions | **0** Duplicates
- `jsonschema-4.26.0/jsonschema/tests/test_cli.py` -> **53** Orphaned Functions | **0** Duplicates
- `jsonschema-4.26.0/jsonschema/_keywords.py` -> **28** Orphaned Functions | **0** Duplicates
- `jsonschema-4.26.0/jsonschema/tests/test_utils.py` -> **24** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `271` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `jsonschema-4.26.0/jsonschema/tests/test_validators.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.29)
- **Top Global Matches:** file_cluster_12: 7.29, file_cluster_15: 8.114, file_cluster_10: 9.249
- **Magnitude:** 1044.12 | **LOC:** 2574 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 1.43; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.0%), Concurrency Surface (formerly Concurrency) (14.5%), Connectivity (formerly Api Exposure) (13.6%)
- **Documentation Coverage:** 91.2371% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_check_redefined_sequence` **(I/O & Config Routines)** (Impact: 7.2)
    * *Intent:* """ Allow array to validate against another defined sequence type """
  * `test_it_validates_formats_if_a_checker_is_provided` **(Annotated & Test Methods)** (Impact: 6.8)
  * `check` **(Compute Cores)** (Impact: 6.0)
  * `test_it_can_validate_with_decimals` **(Defensive Guards)** (Impact: 5.2)
  * `test_enum_allows_empty_arrays` **(Compute Cores)** (Impact: 5.0)
    * *Intent:* """ Technically, all the spec says is they SHOULD have elements, not MUST. (As of Draft 6. Previous ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 367
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 353`, Calls & Signatures With Arguments `args: 206`, Function Declarations `func_start: 194`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 349`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 169`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 215`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 20`, Test Assertions `test: 583`, Resource Cleanup (close/free/dispose) `cleanup: 53`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.43
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` __future__, attrs, collections, contextlib, decimal, io, json, jsonschema...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jsonschema-4.26.0/jsonschema/validators.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.723)
- **Top Global Matches:** file_cluster_12: 6.723, file_cluster_4: 8.737, file_cluster_16: 9.157
- **Magnitude:** 817.8 | **LOC:** 1411 | **CtrlFlow:** 11.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **21**; blast radius 13.945; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.6%), Complexity Load (formerly Cognitive Load) (63.0%)
- **Documentation Coverage:** 69.8795% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create` **(Many-Argument Workhorses)** (Impact: 160.3)
  * `descend` **(Many-Argument Workhorses)** (Impact: 36.9)
  * `resolve_fragment` **(Defensive Guards)** (Impact: 28.7)
    * *Intent:* """ Resolve a ``fragment`` within the referenced ``document``. Arguments: document: The referent doc...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 25.9)
  * `iter_errors` **(Many-Argument Workhorses)** (Impact: 24.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 86 instances
* *State Mutation (weighted view):* 293
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 93`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 121`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 33`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 19`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.945
  * `Betweenness (structural):` 0.000292 | `Closeness (structural):` 0.028986
  * `Imports (Out-Degree: 8):` __future__, attrs, collections, collections.abc, contextlib, functools, json, jsonschema...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `jsonschema-4.26.0/jsonschema/_keywords.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.401)
- **Top Global Matches:** file_cluster_15: 6.401, file_cluster_12: 6.416, file_cluster_16: 8.457
- **Magnitude:** 560.2 | **LOC:** 450 | **CtrlFlow:** 33.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 2.991; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `additionalProperties` **(Many-Argument Workhorses)** (Impact: 25.6)
  * `contains` **(Many-Argument Workhorses)** (Impact: 19.6)
  * `unevaluatedProperties` **(Many-Argument Workhorses)** (Impact: 19.4)
  * `items` **(Many-Argument Workhorses)** (Impact: 19.1)
  * `oneOf` **(Many-Argument Workhorses)** (Impact: 19.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 54 instances
* *State Mutation (weighted view):* 162
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 105`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 54`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* Public / Exported Surface `api: 36`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.991
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.018755
  * `Imports (Out-Degree: 2):` fractions, jsonschema._utils, jsonschema.exceptions, re
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `jsonschema-4.26.0/jsonschema/_legacy_keywords.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.396)
- **Top Global Matches:** file_cluster_4: 7.396, file_cluster_6: 8.609, file_cluster_12: 13.297
- **Magnitude:** 514.14 | **LOC:** 450 | **CtrlFlow:** 31.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 2.748; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.5%)
- **Documentation Coverage:** 88.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_evaluated_property_keys_by_schema` **(Many-Argument Workhorses)** (Impact: 56.1)
  * `find_evaluated_item_indexes_by_schema` **(Many-Argument Workhorses)** (Impact: 41.8)
    * *Intent:* """ Get all indexes of items that get evaluated under the current schema. Covers all keywords relate...
  * `dependencies_draft3` **(Many-Argument Workhorses)** (Impact: 23.4)
  * `unevaluatedProperties_draft2019` **(Many-Argument Workhorses)** (Impact: 19.4)
  * `dependencies_draft4_draft6_draft7` **(Many-Argument Workhorses)** (Impact: 19.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 63 instances
* *State Mutation (weighted view):* 191
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 109`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 65`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.748
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.018471
  * `Imports (Out-Degree: 2):` jsonschema, jsonschema.exceptions, re, referencing.jsonschema
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `jsonschema-4.26.0/jsonschema/tests/test_exceptions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.088)
- **Top Global Matches:** file_cluster_12: 7.088, file_cluster_7: 8.861, file_cluster_15: 9.683
- **Magnitude:** 327.38 | **LOC:** 760 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.43; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (15.0%), Connectivity (formerly Api Exposure) (12.8%)
- **Documentation Coverage:** 76.5625% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_global_errors_are_even_better_matches` **(Type Conversions)** (Impact: 5.0)
  * `test_unset_error` **(Type Conversions)** (Impact: 3.6)
  * `test_it_knows_how_many_total_errors_it_contains` **(Compute Cores)** (Impact: 3.2)
    * *Intent:* # FIXME: #442 errors = [ exceptions.ValidationError("Something", validator=i) for i in range(8) ] tr...
  * `test_uses_pprint` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_nested_context_for_oneOf` **(I/O & Config Routines)** (Impact: 2.8)
    * *Intent:* """ We traverse into nested contexts (a oneOf containing an error in a nested oneOf here). """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 114
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 102`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 61`
* *Architecture:* Public / Exported Surface `api: 70`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 15`, Test Assertions `test: 124`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.43
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` jsonpath_ng, jsonschema, jsonschema.validators, textwrap, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jsonschema-4.26.0/jsonschema/_utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.997)
- **Top Global Matches:** file_cluster_4: 5.997, file_cluster_6: 9.946, file_cluster_12: 10.995
- **Magnitude:** 319.78 | **LOC:** 356 | **CtrlFlow:** 30.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **4**; blast radius 23.546; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.3%), Connectivity (formerly Api Exposure) (56.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 42.1053% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_evaluated_property_keys_by_schema` **(Many-Argument Workhorses)** (Impact: 50.5)
    * *Intent:* """ Get all keys of items that get evaluated under the current schema. Covers all keywords related t...
  * `find_evaluated_item_indexes_by_schema` **(Many-Argument Workhorses)** (Impact: 39.8)
    * *Intent:* """ Get all indexes of items that get evaluated under the current schema. Covers all keywords relate...
  * `equal` **(Defensive Guards)** (Impact: 14.7)
    * *Intent:* """ Check if two things are equal evading some Python type hierarchy semantics. Specifically in JSON...
  * `uniq` **(Defensive Guards)** (Impact: 11.2)
    * *Intent:* """ Check if all of a container's elements are unique. Tries to rely on the container being recursiv...
  * `find_additional_properties` **(Compute Cores)** (Impact: 9.5)
    * *Intent:* """ Return the set of additional properties for the given ``instance``. Weeds out properties that sh...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 42`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 14`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 23.546
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.024609
  * `Imports (Out-Degree: 0):` collections.abc, itertools, re, urllib.parse
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `jsonschema-4.26.0/jsonschema/_format.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.574)
- **Top Global Matches:** file_cluster_12: 7.574, file_cluster_16: 8.938, file_cluster_15: 8.97
- **Magnitude:** 309.48 | **LOC:** 547 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **19**; blast radius 6.255; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Guard Balance (formerly Safety Score) (53.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (49.3%)
- **Documentation Coverage:** 94.0299% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_checks_drafts` **(Many-Argument Workhorses)** (Impact: 56.2)
  * `wrap` **(Compute Cores)** (Impact: 18.2)
  * `is_relative_json_pointer` **(Type Conversions)** (Impact: 13.9)
    * *Intent:* # Definition taken from: # https://tools.ietf.org/html/draft-handrews-relative-json-pointer-01#secti...
  * `check` **(Many-Argument Workhorses)** (Impact: 7.6)
    * *Intent:* """ Check whether the instance conforms to the given format. Arguments: instance (*any primitive typ...
  * `__init__` **(Generic / Templated Code)** (Impact: 5.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 140`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 34`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.255
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.023444
  * `Imports (Out-Degree: 1):` __future__, contextlib, datetime, fqdn, idna, ipaddress, isoduration, jsonpointer...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `jsonschema-4.26.0/jsonschema/tests/test_cli.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.19)
- **Top Global Matches:** file_cluster_15: 7.19, file_cluster_12: 8.175, file_cluster_2: 8.354
- **Magnitude:** 290.28 | **LOC:** 905 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 1.43; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.1%), Connectivity (formerly Api Exposure) (12.0%), Complexity Load (formerly Cognitive Load) (7.3%)
- **Documentation Coverage:** 91.5254% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_cli` **(Many-Argument Workhorses)** (Impact: 6.8)
  * `fake_validator` **(Type Conversions)** (Impact: 3.7)
  * `iter_errors` **(Parameter Forwarders)** (Impact: 3.7)
  * `fake_open` **(Parameter Forwarders)** (Impact: 3.2)
  * `_message_for` **(Encapsulated Accessors)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 118`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 71`, Unreferenced Definitions `unreferenced_by_name: 53`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 62`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 5`, Test Assertions `test: 126`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.43
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` contextlib, importlib, io, json, jsonschema, jsonschema.exceptions, jsonschema.validators, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jsonschema-4.26.0/jsonschema/exceptions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 5.847)
- **Top Global Matches:** file_cluster_5: 5.847, file_cluster_12: 7.554, file_cluster_7: 8.039
- **Magnitude:** 275.66 | **LOC:** 491 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **12**; blast radius 40.473; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 70.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `best_match` **(Compute Cores)** (Impact: 11.2)
    * *Intent:* """ Try to find an error that appears to be the best match among given errors. In general, errors th...
  * `_set` **(Stateful Encapsulated Methods)** (Impact: 10.6)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 9.2)
  * `json_path` **(Defensive Guards)** (Impact: 7.6)
  * `__getitem__` **(Compute Cores)** (Impact: 5.8)
    * *Intent:* """ Retrieve the child tree one level down at the given ``index``. If the index is not in the instan...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 116`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 60`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 18`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 40.473
  * `Betweenness (structural):` 5.1e-05 | `Closeness (structural):` 0.032796
  * `Imports (Out-Degree: 2):` __future__, attrs, collections, collections.abc, heapq, jsonschema, pprint, re...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `jsonschema-4.26.0/json/bin/jsonschema_suite` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.794)
- **Top Global Matches:** file_cluster_15: 5.794, file_cluster_12: 7.578, file_cluster_13: 8.07
- **Magnitude:** 242.24 | **LOC:** 734 | **CtrlFlow:** 7.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 1.43; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.1%), Debt Markers (formerly Tech Debt) (56.8%), Guard Balance (formerly Safety Score) (52.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 30.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_arbitrary_schemas_do_not_use_unknown_keywords` **(I/O & Config Routines)** (Impact: 23.8)
    * *Intent:* """ Test cases do not use unknown keywords. (Unless they specifically are testing the specified beha...
  * `main` **(Defensive Guards)** (Impact: 16.9)
  * `assertUnique` **(Type Conversions)** (Impact: 5.7)
    * *Intent:* """ Assert that the elements of an iterable are unique. """
  * `test_all_schemas_are_valid` **(Defensive Guards)** (Impact: 5.3)
    * *Intent:* """ All schemas are valid under their metaschemas. """
  * `setUpClass` **(Defensive Guards)** (Impact: 5.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 21 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 39`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 26`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 17`, Test Assertions `test: 28`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.43
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` argparse, collections.abc, flask, json, jsonschema.validators, os, pathlib, random...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jsonschema-4.26.0/jsonschema/cli.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.321)
- **Top Global Matches:** file_cluster_12: 5.321, file_cluster_15: 7.334, file_cluster_16: 8.058
- **Magnitude:** 170.02 | **LOC:** 293 | **CtrlFlow:** 7.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 3.101; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (74.4%), Guard Balance (formerly Safety Score) (63.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Many-Argument Workhorses)** (Impact: 18.6)
  * `parse_args` **(Compute Cores)** (Impact: 8.9)
  * `_validate_instance` **(Stateful Encapsulated Methods)** (Impact: 7.2)
  * `from_arguments` **(Compute Cores)** (Impact: 7.0)
  * `parsing_error` **(Parameter Forwarders)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 71
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 29`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 18`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.101
  * `Betweenness (structural):` 2.9e-05 | `Closeness (structural):` 0.005017
  * `Imports (Out-Degree: 3):` argparse, attrs, importlib, json, jsonschema.exceptions, jsonschema.validators, pkgutil, sys...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `jsonschema-4.26.0/jsonschema/tests/_suite.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 5.988)
- **Top Global Matches:** file_cluster_5: 5.988, file_cluster_12: 7.055, file_cluster_7: 8.895
- **Magnitude:** 158.74 | **LOC:** 286 | **CtrlFlow:** 12.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **17**; blast radius 3.86; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (64.1%), Connectivity (formerly Api Exposure) (51.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (15.8%)
- **Documentation Coverage:** 97.3684% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `remotes_in` **(Many-Argument Workhorses)** (Impact: 15.4)
  * `to_unittest_method` **(Compute Cores)** (Impact: 15.2)
  * `to_unittest_testcase` **(Compute Cores)** (Impact: 11.0)
  * `_cases_in` **(Stateful Encapsulated Methods)** (Impact: 5.6)
  * `from_dict` **(Many-Argument Workhorses)** (Impact: 5.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 20`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 19`, Imports & Includes `import: 18`
* *Defense:* Documentation Blocks `doc: 2`, Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.86
  * `Betweenness (structural):` 4.4e-05 | `Closeness (structural):` 0.005017
  * `Imports (Out-Degree: 3):` __future__, attrs, collections.abc, contextlib, functools, json, jsonschema, jsonschema.validators...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `jsonschema-4.26.0/jsonschema/tests/test_deprecations.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.598)
- **Top Global Matches:** file_cluster_12: 7.598, file_cluster_15: 8.864, file_cluster_13: 9.562
- **Magnitude:** 138.86 | **LOC:** 433 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 1.43; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.5%), Connectivity (formerly Api Exposure) (11.0%), Complexity Load (formerly Cognitive Load) (9.5%)
- **Documentation Coverage:** 4.1667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_draftN_format_checker` **(I/O & Config Routines)** (Impact: 4.8)
    * *Intent:* """ As of v4.16.0, accessing jsonschema.draftn_format_checker is deprecated in favor of Validator.FO...
  * `test_automatic_remote_retrieval` **(Annotated & Test Methods)** (Impact: 4.7)
    * *Intent:* """ Automatic retrieval of remote references is deprecated as of v4.18.0. """
  * `test_catching_Unresolvable_via_RefResolutionError` **(Type Conversions)** (Impact: 2.5)
    * *Intent:* """ Until RefResolutionError is removed, it is still possible to catch exceptions from reference res...
  * `test_Validator_subclassing` **(Parameter Forwarders)** (Impact: 2.5)
    * *Intent:* """ As of v4.12.0, subclassing a validator class produces an explicit deprecation warning. This was ...
  * `test_RefResolutionError` **(Annotated & Test Methods)** (Impact: 2.3)
    * *Intent:* """ As of v4.18.0, RefResolutionError is deprecated in favor of directly catching errors from the re...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 148`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 47`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 29`
* *Defense:* Documentation Blocks `doc: 23`, Test Assertions `test: 117`, Resource Cleanup (close/free/dispose) `cleanup: 35`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.43
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` contextlib, importlib.metadata, io, json, jsonschema, jsonschema.cli, jsonschema.exceptions, jsonschema.validators...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jsonschema-4.26.0/noxfile.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.234)
- **Top Global Matches:** file_cluster_12: 7.234, file_cluster_13: 7.44, file_cluster_16: 8.078
- **Magnitude:** 135.2 | **LOC:** 268 | **CtrlFlow:** 9.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.43; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 6.5217% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tests` **(Compute Cores)** (Impact: 17.6)
    * *Intent:* """ Run the test suite with a corresponding Python version. """
  * `requirements` **(Compute Cores)** (Impact: 6.5)
    * *Intent:* """ Update the project's pinned requirements. You should commit the result afterwards. """
  * `docs` **(Compute Cores)** (Impact: 6.2)
    * *Intent:* """ Build the documentation using a specific Sphinx builder. """
  * `session` **(Encapsulated Accessors)** (Impact: 4.3)
  * `_session` **(Encapsulated Accessors)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 28`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 11`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.43
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` nox, os, pathlib, tempfile
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jsonschema-4.26.0/jsonschema/tests/test_utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.472)
- **Top Global Matches:** file_cluster_7: 7.472, file_cluster_12: 7.758, file_cluster_5: 9.621
- **Magnitude:** 120.74 | **LOC:** 139 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 1.43; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (13.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_list_with_none_unequal` **(Parameter Forwarders)** (Impact: 1.8)
  * `test_equal_dictionaries` **(Parameter Forwarders)** (Impact: 1.6)
  * `test_equal_dictionaries_with_nan` **(Parameter Forwarders)** (Impact: 1.6)
  * `test_missing_key` **(Parameter Forwarders)** (Impact: 1.6)
  * `test_additional_key` **(Parameter Forwarders)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 48`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 57`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.43
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` jsonschema._utils, math, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jsonschema-4.26.0/jsonschema/tests/test_types.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.99)
- **Top Global Matches:** file_cluster_15: 5.99, file_cluster_11: 7.857, file_cluster_13: 8.361
- **Magnitude:** 110.98 | **LOC:** 222 | **CtrlFlow:** 2.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.43; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.7%), Connectivity (formerly Api Exposure) (11.9%), Complexity Load (formerly Cognitive Load) (9.6%)
- **Documentation Coverage:** 95.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_object_extensions_can_handle_custom_validators` **(Compute Cores)** (Impact: 4.9)
  * `coerced` **(Parameter Forwarders)** (Impact: 4.7)
  * `test_simple_type_can_be_extended` **(Defensive Guards)** (Impact: 4.1)
  * `int_or_str_int` **(Defensive Guards)** (Impact: 3.9)
  * `is_object_or_named_tuple` **(Parameter Forwarders)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 27`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`, Test Assertions `test: 39`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.43
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` collections, jsonschema, jsonschema._types, jsonschema.exceptions, jsonschema.validators, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jsonschema-4.26.0/json/bin/annotate-specification-links` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.537)
- **Top Global Matches:** file_cluster_12: 7.537, file_cluster_5: 8.227, file_cluster_7: 9.179
- **Magnitude:** 106.7 | **LOC:** 141 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.43; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (75.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (34.0%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 12.0)
    * *Intent:* # Clear annotations which may have been emitted by a previous run. sys.stdout.write("::remove-matche...
  * `annotation` **(Many-Argument Workhorses)** (Impact: 10.8)
  * `extract_kind_and_spec` **(Compute Cores)** (Impact: 6.2)
    * *Intent:* """ Extracts specification number and kind from the defined key """
  * `line_number_of` **(Generic / Templated Code)** (Impact: 5.7)
    * *Intent:* """ Crudely find the line number of a test case. """
  * `urls` **(Generic / Templated Code)** (Impact: 3.1)
    * *Intent:* """ Retrieve the version-specific URLs for specifications. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 62
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 24`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 5`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.43
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, json, pathlib, re, sys, typing, uritemplate
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jsonschema-4.26.0/jsonschema/tests/test_jsonschema_test_suite.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.385)
- **Top Global Matches:** file_cluster_9: 6.385, file_cluster_15: 7.507, file_cluster_16: 9.029
- **Magnitude:** 92.38 | **LOC:** 263 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.43; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (10.1%), Connectivity (formerly Api Exposure) (7.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `leap_second` **(Compute Cores)** (Impact: 16.3)
  * `complex_email_validation` **(Compute Cores)** (Impact: 9.5)
  * `missing_format` **(Compute Cores)** (Impact: 9.2)
  * `missing_format` **(Compute Cores)** (Impact: 9.1)
  * `skip` **(Parameter Forwarders)** (Impact: 5.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.43
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` jsonschema, jsonschema.tests._suite
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jsonschema-4.26.0/jsonschema/_types.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.971)
- **Top Global Matches:** file_cluster_5: 6.971, file_cluster_12: 7.078, file_cluster_7: 7.897
- **Magnitude:** 73.96 | **LOC:** 205 | **CtrlFlow:** 8.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **7**; blast radius 23.185; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (57.9%), Guard Balance (formerly Safety Score) (54.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 70.3704% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `remove` **(Defensive Guards)** (Impact: 4.7)
    * *Intent:* """ Produce a new checker with the given types forgotten. Arguments: types: the names of the types t...
  * `is_integer` **(Defensive Guards)** (Impact: 3.7)
    * *Intent:* # bool inherits from int, so ensure bools aren't reported as ints if isinstance(instance, bool): ret...
  * `is_number` **(Defensive Guards)** (Impact: 3.7)
    * *Intent:* # bool inherits from int, so ensure bools aren't reported as ints if isinstance(instance, bool): ret...
  * `is_type` **(Defensive Guards)** (Impact: 3.4)
    * *Intent:* """ Check if the instance is of the appropriate type. Arguments: instance: The instance to check
  * `__repr__` **(Parameter Forwarders)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 14`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 23.185
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.026784
  * `Imports (Out-Degree: 1):` __future__, attrs, collections.abc, jsonschema.exceptions, numbers, rpds, typing
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `jsonschema-4.26.0/docs/Makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.67)
- **Top Global Matches:** file_cluster_2: 5.67, file_cluster_17: 7.419, file_cluster_15: 7.683
- **Magnitude:** 70.44 | **LOC:** 228 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (12.5%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `help` **(I/O & Config Routines)** (Impact: 1.5)
  * `qthelp` **(I/O & Config Routines)** (Impact: 1.5)
  * `devhelp` **(I/O & Config Routines)** (Impact: 1.5)
  * `htmlhelp` **(I/O & Config Routines)** (Impact: 1.4)
  * `applehelp` **(I/O & Config Routines)** (Impact: 1.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Function Declarations `func_start: 28`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 29`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.43
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jsonschema-4.26.0/docs/conf.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.591)
- **Top Global Matches:** file_cluster_15: 5.591, file_cluster_2: 6.527, file_cluster_16: 6.584
- **Magnitude:** 53.98 | **LOC:** 148 | **CtrlFlow:** 3.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.43; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (65.1%), Complexity Load (formerly Cognitive Load) (52.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_resolve_broken_refs` **(Stateful Encapsulated Methods)** (Impact: 10.0)
  * `setup` **(Parameter Forwarders)** (Impact: 1.5)
  * `entire_domain` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 33`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.43
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` importlib.metadata, pathlib, re, sphinx.ext
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jsonschema-4.26.0/jsonschema/tests/test_format.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.826)
- **Top Global Matches:** file_cluster_10: 7.826, file_cluster_15: 8.065, file_cluster_11: 9.13
- **Magnitude:** 42.88 | **LOC:** 92 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.43; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.4%), Complexity Load (formerly Cognitive Load) (17.1%), Connectivity (formerly Api Exposure) (10.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `boom` **(Parameter Forwarders)** (Impact: 3.0)
  * `test_it_catches_registered_errors` **(Type Conversions)** (Impact: 2.1)
  * `test_it_can_register_cls_checkers` **(Type Conversions)** (Impact: 1.9)
  * `test_format_error_causes_become_validation_error_causes` **(Parameter Forwarders)** (Impact: 1.9)
  * `test_repr` **(Callbacks & Closures)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 10`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 25`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.43
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` jsonschema, jsonschema.exceptions, jsonschema.validators, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jsonschema-4.26.0/json/tests/draft6/ref.json` (JSON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.569)
- **Top Global Matches:** file_cluster_2: 2.569, file_cluster_17: 5.133, file_cluster_13: 6.459
- **Magnitude:** 33.58 | **LOC:** 930 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.43
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jsonschema-4.26.0/jsonschema/benchmarks/useless_keywords.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.926)
- **Top Global Matches:** file_cluster_10: 4.926, file_cluster_2: 6.866, file_cluster_17: 7.633
- **Magnitude:** 33.42 | **LOC:** 33 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.43; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (42.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 4`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.43
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` jsonschema, pyperf
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jsonschema-4.26.0/jsonschema/benchmarks/contains.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.121)
- **Top Global Matches:** file_cluster_10: 4.121, file_cluster_2: 6.648, file_cluster_17: 7.4
- **Magnitude:** 33.38 | **LOC:** 29 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.43; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (39.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 5`
* *Risk/State:* State Mutation `state_mutation: 8`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.43
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` jsonschema, pyperf
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `jsonschema-4.26.0/jsonschema/_keywords.py` (PYTHON) | Magnitude: 560.2 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 299), Branches & Conditionals (branch: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 85), Variable Declarations (core_var_decl: 74)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `jsonschema-4.26.0/jsonschema/_types.py` (PYTHON) | Magnitude: 73.96 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Calls & Signatures With Arguments (args: 15), Variable Declarations (core_var_decl: 15)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `jsonschema-4.26.0/jsonschema/validators.py` -> **Severity: 0.029** (Bridge: 0.0003 * Flux: 99.9983%)
- `jsonschema-4.26.0/jsonschema/__init__.py` -> **Severity: 0.009** (Bridge: 0.0002 * Flux: 39.1928%)
- `jsonschema-4.26.0/jsonschema/exceptions.py` -> **Severity: 0.005** (Bridge: 0.0001 * Flux: 100.0%)
- `jsonschema-4.26.0/jsonschema/cli.py` -> **Severity: 0.003** (Bridge: 0.0 * Flux: 99.9979%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `jsonschema-4.26.0/jsonschema/exceptions.py` -> **Severity: 2.465** (Embedded: 0.0328 * Error Risk: 75.1559%)
- `jsonschema-4.26.0/jsonschema/protocols.py` -> **Severity: 2.206** (Embedded: 0.0276 * Error Risk: 80.0%)
- `jsonschema-4.26.0/jsonschema/validators.py` -> **Severity: 1.93** (Embedded: 0.029 * Error Risk: 66.5681%)
- `jsonschema-4.26.0/jsonschema/_utils.py` -> **Severity: 1.755** (Embedded: 0.0246 * Error Risk: 71.3302%)
- `jsonschema-4.26.0/jsonschema/__init__.py` -> **Severity: 1.546** (Embedded: 0.0297 * Error Risk: 51.9662%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `jsonschema-4.26.0/jsonschema/exceptions.py` -> **Severity: 2833.11** (Blast Radius: 40.473 * Doc Risk: 70.0%)
- `jsonschema-4.26.0/jsonschema/__init__.py` -> **Severity: 1675.0** (Blast Radius: 16.75 * Doc Risk: 100.0%)
- `jsonschema-4.26.0/jsonschema/_types.py` -> **Severity: 1631.538** (Blast Radius: 23.185 * Doc Risk: 70.3704%)
- `jsonschema-4.26.0/jsonschema/_utils.py` -> **Severity: 991.411** (Blast Radius: 23.546 * Doc Risk: 42.1053%)
- `jsonschema-4.26.0/jsonschema/validators.py` -> **Severity: 974.47** (Blast Radius: 13.945 * Doc Risk: 69.8795%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2282 call pairs -- scoped 27.7%, unique 0.0%, ambiguous 9.0%, external 63.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 2275 | 27.8% | 0.0% | 9.0% | 63.2% |
| typescript | 7 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 34 source files by call graph, 0 headers by include count, 565 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `jsonschema-4.26.0/jsonschema/validators.py` | 9 (+2 possible) | 87 | 44 |
| `jsonschema-4.26.0/jsonschema/_utils.py` | 5 | 40 | 48 |
| `jsonschema-4.26.0/jsonschema/exceptions.py` | 5 | 26 | 22 |
| `jsonschema-4.26.0/jsonschema/_format.py` | 3 (+1 possible) | 13 | 2 |
| `jsonschema-4.26.0/jsonschema/_keywords.py` | 2 | 2 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pyperf | 12 | 12 | 0 |
| referencing | 11 | 16 | 0 |
| attrs | 6 | 6 | 0 |
| rpds | 3 | 3 | 0 |
| atheris | 1 | 1 | 0 |
| fqdn | 1 | 1 | 0 |
| hypothesis | 1 | 1 | 0 |
| idna | 1 | 1 | 0 |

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
