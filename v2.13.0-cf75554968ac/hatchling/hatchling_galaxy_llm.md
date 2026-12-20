# ARCHITECTURAL_BRIEF: hatchling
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
- **Scope:** 73 analyzed artifact(s), 5244 LOC.
- **Load-bearing artifact:** `hatchling-1.29.0/src/hatchling/builders/plugin/interface.py` -- 9 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `hatchling-1.29.0/src/hatchling/metadata/core.py` -- pulls in 27 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `hatchling-1.29.0/src/hatchling/metadata/core.py` at magnitude 1594.76 (structural weight, not risk).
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
| Total Artifacts | 78 |
| Analyzed Artifacts (Scanned) | 73 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 5 |
| Total LOC | 5244 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 93.6% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.434 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.083 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 26.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.1682 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 5 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 68 | 5229 | 93.2% |
| PLAINTEXT | 2 | 0 | 2.7% |
| JSON | 2 | 15 | 2.7% |
| MARKDOWN | 1 | 0 | 1.4% |

## 4.1 SOURCE ENCODINGS
All 73 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 40%, Declarative / Non-Code 10%, Large Core Modules (3) 10%, Parameter Forwarders Files 10%, Many-Argument Workhorses Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 70 | 95.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 3 | 4.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 5*

**Composition by Extension & Reason:**
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Saturation: Line 44 exceeds 500 chars)
- `.toml`: 2x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 98.1 | 27.3 | 5.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 94.1 | 46.9 | 55.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.6 | 6.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 14.5 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 75.4 | 22.2 | 22.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 51.5 | 53.8 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 48.6 | 43.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 94 | 19 | 4 | `hatchling-1.29.0/src/hatchling/metadata/core.py` |
| cleanup | 57 | 14 | 2 | `hatchling-1.29.0/tests/downstream/integrate.py` |
| guards | 414 | 31 | 9 | `hatchling-1.29.0/src/hatchling/metadata/core.py` |
| danger | 602 | 40 | 19 | `hatchling-1.29.0/src/hatchling/metadata/core.py` |
| concurrency | 22 | 5 | 0 | `hatchling-1.29.0/src/hatchling/builders/plugin/interface.py` |
| connectivity | 404 | 46 | 13 | `hatchling-1.29.0/src/hatchling/metadata/core.py` |
| io | 94 | 15 | 3 | `hatchling-1.29.0/src/hatchling/builders/wheel.py` |
| crypto | 1 | 1 | 0 | `hatchling-1.29.0/src/hatchling/builders/wheel.py` |
| ipc | 15 | 4 | 0 | `hatchling-1.29.0/tests/downstream/integrate.py` |
| time | 2 | 2 | 0 | `hatchling-1.29.0/src/hatchling/builders/sdist.py` |
| serialization | 6 | 4 | 0 | `hatchling-1.29.0/src/hatchling/cli/metadata/__init__.py` |
| regex | 12 | 8 | 1 | `hatchling-1.29.0/src/hatchling/builders/macos.py` |
| events | 0 | 0 | 0 | - |
| tests | 0 | 0 | 0 | - |
| docs | 122 | 19 | 6 | `hatchling-1.29.0/src/hatchling/metadata/core.py` |
| debt | 20 | 6 | 0 | `hatchling-1.29.0/tests/downstream/integrate.py` |
| mutation | 2676 | 42 | 91 | `hatchling-1.29.0/src/hatchling/metadata/core.py` |
| dead_code | 15 | 8 | 1 | `hatchling-1.29.0/src/hatchling/plugin/specs.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `hatchling-1.29.0/src/hatchling/builders/wheel.py` (Hits: 31)
- `hatchling-1.29.0/tests/downstream/integrate.py` (Hits: 23)
- `hatchling-1.29.0/src/hatchling/metadata/core.py` (Hits: 10)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **interface.py** (`hatchling-1.29.0/src/hatchling/builders/plugin/interface.py`) — 9 inbound connections
2. **core.py** (`hatchling-1.29.0/src/hatchling/metadata/core.py`) — 7 inbound connections
3. **constants.py** (`hatchling-1.29.0/src/hatchling/utils/constants.py`) — 6 inbound connections
4. **app.py** (`hatchling-1.29.0/src/hatchling/bridge/app.py`) — 5 inbound connections
5. **config.py** (`hatchling-1.29.0/src/hatchling/builders/config.py`) — 5 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **core.py** (`hatchling-1.29.0/src/hatchling/metadata/core.py`) — 27 outbound dependencies
2. **wheel.py** (`hatchling-1.29.0/src/hatchling/builders/wheel.py`) — 25 outbound dependencies
3. **sdist.py** (`hatchling-1.29.0/src/hatchling/builders/sdist.py`) — 17 outbound dependencies
4. **integrate.py** (`hatchling-1.29.0/tests/downstream/integrate.py`) — 16 outbound dependencies
5. **interface.py** (`hatchling-1.29.0/src/hatchling/builders/plugin/interface.py`) — 14 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `construct_setup_py_file` **(Many-Argument Workhorses)** (@ `hatchling-1.29.0/src/hatchling/builders/sdist.py`) -> Impact: **65.5** | LOC: 111
- `build` **(Many-Argument Workhorses)** (@ `hatchling-1.29.0/src/hatchling/builders/plugin/interface.py`) -> Impact: **63.7** | LOC: 87
- `project_metadata_from_core_metadata` **(Compute Cores)** (@ `hatchling-1.29.0/src/hatchling/metadata/spec.py`) -> Impact: **63.3** | LOC: 135
  * *Intent:* # https://packaging.python.org/en/latest/specifications/core-metadata/ import email from email.headerregistry import HeaderRegistry header_registry = ...
- `construct_metadata_file_2_4` **(Many-Argument Workhorses)** (@ `hatchling-1.29.0/src/hatchling/metadata/spec.py`) -> Impact: **63.3** | LOC: 89
  * *Intent:* """ https://peps.python.org/pep-0639/ """
- `construct_metadata_file_2_2` **(Many-Argument Workhorses)** (@ `hatchling-1.29.0/src/hatchling/metadata/spec.py`) -> Impact: **59.6** | LOC: 84
  * *Intent:* """ https://peps.python.org/pep-0643/ """
- `construct_metadata_file_2_3` **(Many-Argument Workhorses)** (@ `hatchling-1.29.0/src/hatchling/metadata/spec.py`) -> Impact: **59.6** | LOC: 84
  * *Intent:* """ https://peps.python.org/pep-0685/ """
- `dependency_in_sync` **(Many-Argument Workhorses)** (@ `hatchling-1.29.0/src/hatchling/cli/dep/core.py`) -> Impact: **53.9** | LOC: 77
- `construct_metadata_file_2_1` **(Many-Argument Workhorses)** (@ `hatchling-1.29.0/src/hatchling/metadata/spec.py`) -> Impact: **52.2** | LOC: 75
  * *Intent:* """ https://peps.python.org/pep-0566/ """
- `update` **(Many-Argument Workhorses)** (@ `hatchling-1.29.0/src/hatchling/version/scheme/standard.py`) -> Impact: **40.6** | LOC: 51
- `readme` **(Stateful Encapsulated Methods)** (@ `hatchling-1.29.0/src/hatchling/metadata/core.py`) -> Impact: **40.4** | LOC: 100
  * *Intent:* """ https://peps.python.org/pep-0621/#readme """

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `hatchling-1.29.0/src/hatchling/builders` | 10 | 2782.24 | 41.07% | 0.9% |
| `hatchling-1.29.0/src/hatchling/metadata` | 5 | 2646.3 | 46.35% | 1.58% |
| `hatchling-1.29.0/src/hatchling/builders/plugin` | 3 | 385.5 | 18.81% | 12.58% |
| `hatchling-1.29.0/tests/downstream` | 2 | 200.28 | 16.95% | 0.0% |
| `hatchling-1.29.0/src/hatchling/utils` | 4 | 187.4 | 27.35% | 2.79% |
| `hatchling-1.29.0/src/hatchling/cli/dep` | 2 | 184.28 | 60.24% | 26.64% |
| `hatchling-1.29.0/src/hatchling/plugin` | 5 | 175.08 | 36.67% | 19.92% |
| `hatchling-1.29.0/src/hatchling/version/scheme` | 2 | 156.02 | 32.94% | 0.0% |
| `hatchling-1.29.0/src/hatchling/version/source` | 4 | 135.76 | 48.09% | 0.0% |
| `hatchling-1.29.0/src/hatchling` | 5 | 122.58 | 12.92% | 19.41% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `hatchling-1.29.0/src/hatchling/plugin/specs.py` -> **99.593%** Exposure
- `hatchling-1.29.0/src/hatchling/ouroboros.py` -> **97.0688%** Exposure
- `hatchling-1.29.0/src/hatchling/cli/dep/core.py` -> **53.2847%** Exposure
- `hatchling-1.29.0/src/hatchling/builders/hooks/plugin/hooks.py` -> **37.7541%** Exposure
- `hatchling-1.29.0/src/hatchling/builders/plugin/hooks.py` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `hatchling-1.29.0/src/hatchling/builders/binary.py` -> **100.0%** Exposure
- `hatchling-1.29.0/src/hatchling/builders/config.py` -> **100.0%** Exposure
- `hatchling-1.29.0/src/hatchling/builders/custom.py` -> **100.0%** Exposure
- `hatchling-1.29.0/src/hatchling/builders/hooks/version.py` -> **100.0%** Exposure
- `hatchling-1.29.0/src/hatchling/builders/macos.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `hatchling-1.29.0/src/hatchling/plugin/specs.py` -> **4** Orphaned Functions | **0** Duplicates
- `hatchling-1.29.0/src/hatchling/ouroboros.py` -> **3** Orphaned Functions | **0** Duplicates
- `hatchling-1.29.0/tests/downstream/integrate.py` -> **3** Orphaned Functions | **0** Duplicates
- `hatchling-1.29.0/src/hatchling/builders/hooks/plugin/hooks.py` -> **1** Orphaned Functions | **0** Duplicates
- `hatchling-1.29.0/src/hatchling/builders/plugin/hooks.py` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `323` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `hatchling-1.29.0/src/hatchling/metadata/core.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.276)
- **Top Global Matches:** file_cluster_5: 9.276, file_cluster_12: 10.276, file_cluster_4: 10.523
- **Magnitude:** 1594.76 | **LOC:** 1622 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **27**; blast radius 55.495; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (55.6%)
- **Documentation Coverage:** 57.4803% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readme` **(Stateful Encapsulated Methods)** (Impact: 40.4)
    * *Intent:* """ https://peps.python.org/pep-0621/#readme """
  * `optional_dependencies_complex` **(Defensive Guards)** (Impact: 36.2)
    * *Intent:* """ https://peps.python.org/pep-0621/#dependencies-optional-dependencies """
  * `license` **(Stateful Encapsulated Methods)** (Impact: 27.2)
    * *Intent:* """ https://peps.python.org/pep-0621/#license """
  * `classifiers` **(Stateful Encapsulated Methods)** (Impact: 27.2)
    * *Intent:* """ https://peps.python.org/pep-0621/#classifiers """
  * `authors` **(Stateful Encapsulated Methods)** (Impact: 24.1)
    * *Intent:* """ https://peps.python.org/pep-0621/#authors-maintainers """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 279 instances
* *State Mutation (weighted view):* 915
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 280`, Structural Keywords (return/def/void/export) `structural_boundaries: 227`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 51`, State Mutation `state_mutation: 357`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 64`, Imports & Includes `import: 38`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 77`, Documentation Blocks `doc: 29`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 55.495
  * `Betweenness (structural):` 0.055702 | `Closeness (structural):` 0.170213
  * `Imports (Out-Degree: 10):` __future__, bisect, contextlib, copy, email.headerregistry, glob, hatchling.metadata.plugin.interface, hatchling.metadata.spec...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/builders/config.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.516)
- **Top Global Matches:** file_cluster_5: 8.516, file_cluster_12: 8.843, file_cluster_4: 10.375
- **Magnitude:** 1021.2 | **LOC:** 865 | **CtrlFlow:** 27.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **12**; blast radius 27.197; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.7%)
- **Documentation Coverage:** 93.4783% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dependencies` **(Defensive Guards)** (Impact: 38.8)
    * *Intent:* # Used as an ordered set dependencies: dict[str, None] = {} target_dependencies = self.target_config...
  * `sources` **(Defensive Guards)** (Impact: 26.3)
  * `hook_config` **(Defensive Guards)** (Impact: 20.5)
  * `include_path` **(Compute Cores)** (Impact: 16.2)
  * `only_include` **(Defensive Guards)** (Impact: 15.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 189 instances
* *State Mutation (weighted view):* 585
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 169`, Structural Keywords (return/def/void/export) `structural_boundaries: 133`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 207`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 47`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 52`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 27.197
  * `Betweenness (structural):` 0.006243 | `Closeness (structural):` 0.119403
  * `Imports (Out-Degree: 5):` __future__, collections.abc, contextlib, functools, hatchling.builders.constants, hatchling.builders.plugin.interface, hatchling.builders.utils, hatchling.metadata.utils...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/metadata/spec.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 16.039)
- **Top Global Matches:** file_cluster_1: 16.039, file_cluster_3: 34.316, file_cluster_8: 55.913
- **Magnitude:** 974.0 | **LOC:** 601 | **CtrlFlow:** 40.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 15.734; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (94.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.2%)
- **Documentation Coverage:** 14.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `project_metadata_from_core_metadata` **(Compute Cores)** (Impact: 63.3)
    * *Intent:* # https://packaging.python.org/en/latest/specifications/core-metadata/ import email from email.heade...
  * `construct_metadata_file_2_4` **(Many-Argument Workhorses)** (Impact: 63.3)
    * *Intent:* """ https://peps.python.org/pep-0639/ """
  * `construct_metadata_file_2_2` **(Many-Argument Workhorses)** (Impact: 59.6)
    * *Intent:* """ https://peps.python.org/pep-0643/ """
  * `construct_metadata_file_2_3` **(Many-Argument Workhorses)** (Impact: 59.6)
    * *Intent:* """ https://peps.python.org/pep-0685/ """
  * `construct_metadata_file_2_1` **(Many-Argument Workhorses)** (Impact: 52.2)
    * *Intent:* """ https://peps.python.org/pep-0566/ """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 204 instances
* *State Mutation (weighted view):* 619
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 182`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 211`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.734
  * `Betweenness (structural):` 0.001076 | `Closeness (structural):` 0.129032
  * `Imports (Out-Degree: 1):` __future__, collections.abc, email, email.headerregistry, hatchling.metadata.core, packaging.requirements, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/builders/wheel.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.434)
- **Top Global Matches:** file_cluster_5: 6.434, file_cluster_12: 8.131, file_cluster_7: 10.153
- **Magnitude:** 814.98 | **LOC:** 875 | **CtrlFlow:** 19.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **25**; blast radius 11.37; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.2%), Complexity Load (formerly Cognitive Load) (64.0%)
- **Documentation Coverage:** 95.2381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_editable_detection` **(Many-Argument Workhorses)** (Impact: 38.1)
  * `default_file_selection_options` **(Compute Cores)** (Impact: 19.6)
  * `add_shared_scripts` **(Many-Argument Workhorses)** (Impact: 17.2)
  * `get_default_tag` **(Compute Cores)** (Impact: 15.4)
  * `add_sboms` **(Many-Argument Workhorses)** (Impact: 14.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 123 instances
* *State Mutation (weighted view):* 406
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 118`, Structural Keywords (return/def/void/export) `structural_boundaries: 189`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 160`
* *Architecture:* File & Network I/O `io: 31`, Public / Exported Surface `api: 54`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.37
  * `Betweenness (structural):` 0.01218 | `Closeness (structural):` 0.090909
  * `Imports (Out-Degree: 7):` __future__, collections.abc, csv, datetime, editables, functools, glob, hashlib...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/builders/sdist.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.413)
- **Top Global Matches:** file_cluster_5: 8.413, file_cluster_12: 9.106, file_cluster_4: 9.491
- **Magnitude:** 448.54 | **LOC:** 358 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **17**; blast radius 11.37; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.2%), Complexity Load (formerly Cognitive Load) (86.7%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 97.2973% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `construct_setup_py_file` **(Many-Argument Workhorses)** (Impact: 65.5)
  * `build_standard` **(Many-Argument Workhorses)** (Impact: 18.1)
  * `get_default_build_data` **(Compute Cores)** (Impact: 12.5)
  * `create_file` **(Defensive Guards)** (Impact: 10.6)
  * `strict_naming` **(Stateful Encapsulated Methods)** (Impact: 9.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 85 instances
* *State Mutation (weighted view):* 264
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 94`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 19`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.37
  * `Betweenness (structural):` 0.002439 | `Closeness (structural):` 0.090909
  * `Imports (Out-Degree: 5):` __future__, collections.abc, contextlib, copy, gzip, hatchling.builders.config, hatchling.builders.plugin.interface, hatchling.builders.utils...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/builders/plugin/interface.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.876)
- **Top Global Matches:** file_cluster_5: 6.876, file_cluster_12: 10.204, file_cluster_7: 10.62
- **Magnitude:** 372.62 | **LOC:** 444 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **14**; blast radius 34.121; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.8%), Complexity Load (formerly Cognitive Load) (50.8%)
- **Documentation Coverage:** 53.8462% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build` **(Many-Argument Workhorses)** (Impact: 63.7)
  * `recurse_explicit_files` **(Compute Cores)** (Impact: 25.8)
  * `recurse_forced_files` **(Compute Cores)** (Impact: 24.1)
  * `recurse_project_files` **(Compute Cores)** (Impact: 12.4)
  * `get_build_hooks` **(Generic / Templated Code)** (Impact: 5.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 148
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 58`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 27`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 14`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 34.121
  * `Betweenness (structural):` 0.067589 | `Closeness (structural):` 0.148148
  * `Imports (Out-Degree: 8):` __future__, abc, collections.abc, hatchling.bridge.app, hatchling.builders.config, hatchling.builders.constants, hatchling.builders.hooks.plugin.interface, hatchling.builders.utils...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/builders/binary.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 11.41)
- **Top Global Matches:** file_cluster_4: 11.41, file_cluster_5: 12.11, file_cluster_6: 13.215
- **Magnitude:** 238.78 | **LOC:** 203 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 12.878; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_bootstrap` **(Many-Argument Workhorses)** (Impact: 39.9)
  * `python_version` **(Stateful Encapsulated Methods)** (Impact: 12.3)
  * `scripts` **(Stateful Encapsulated Methods)** (Impact: 11.0)
  * `cargo_build` **(Compute Cores)** (Impact: 6.5)
  * `pyapp_version` **(Stateful Encapsulated Methods)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 138
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 48`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 12`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.878
  * `Betweenness (structural):` 0.000704 | `Closeness (structural):` 0.087912
  * `Imports (Out-Degree: 2):` __future__, collections.abc, hatchling.builders.config, hatchling.builders.plugin.interface, os, shutil, subprocess, sys...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/tests/downstream/integrate.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.51)
- **Top Global Matches:** file_cluster_4: 8.51, file_cluster_6: 10.29, file_cluster_12: 13.627
- **Magnitude:** 199.28 | **LOC:** 263 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 7.704; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (84.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (33.9%), Connectivity (formerly Api Exposure) (7.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 30.6)
  * `get_venv_exe_dir` **(Compute Cores)** (Impact: 11.1)
  * `__init__` **(Type Conversions)** (Impact: 8.5)
  * `handle_remove_readonly` **(Compute Cores)** (Impact: 8.3)
    * *Intent:* # PermissionError: [WinError 5] Access is denied: '...\\.git\\...' if func in {os.rmdir, os.remove, ...
  * `python_version_supported` **(Type Conversions)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 116
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 52`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 23`, Public / Exported Surface `api: 7`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.704
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` contextlib, errno, json, os, packaging.requirements, packaging.specifiers, platform, requests...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `hatchling-1.29.0/src/hatchling/cli/dep/core.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 11.746)
- **Top Global Matches:** file_cluster_8: 11.746, file_cluster_6: 12.862, file_cluster_4: 19.989
- **Magnitude:** 158.9 | **LOC:** 133 | **CtrlFlow:** 33.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 24.232; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.3%), Guard Balance (formerly Safety Score) (84.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dependency_in_sync` **(Many-Argument Workhorses)** (Impact: 53.9)
  * `__getitem__` **(Stateful Encapsulated Methods)** (Impact: 11.6)
  * `dependencies_in_sync` **(Generic / Templated Code)** (Impact: 8.5)
  * `__init__` **(Encapsulated Accessors)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 28`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 5`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 24.232
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.031746
  * `Imports (Out-Degree: 0):` __future__, importlib.metadata, json, packaging.markers, packaging.requirements, re, subprocess, sys
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/version/scheme/standard.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 15.517)
- **Top Global Matches:** file_cluster_8: 15.517, file_cluster_6: 16.422, file_cluster_4: 22.564
- **Magnitude:** 145.5 | **LOC:** 112 | **CtrlFlow:** 30.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 10.816; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.9%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(Many-Argument Workhorses)** (Impact: 40.6)
  * `reset_version_parts` **(Defensive Guards)** (Impact: 11.8)
    * *Intent:* """ Update version parts and clear all subsequent parts in the sequence. When __replace__ is availab...
  * `update_release` **(Generic / Templated Code)** (Impact: 3.7)
    * *Intent:* # Retain release length new_release_parts.extend(0 for _ in range(len(original_version.release) - le...
  * `parse_letter_version` **(Generic / Templated Code)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 27`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.816
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.092048
  * `Imports (Out-Degree: 1):` __future__, hatchling.version.scheme.plugin.interface, packaging.version, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/utils/context.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.867)
- **Top Global Matches:** file_cluster_5: 7.867, file_cluster_7: 9.152, file_cluster_14: 10.315
- **Magnitude:** 133.66 | **LOC:** 174 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 12.421; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.0%), Complexity Load (formerly Cognitive Load) (82.8%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 93.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `format_path` **(Compute Cores)** (Impact: 17.2)
  * `__format_env` **(Stateful Encapsulated Methods)** (Impact: 8.7)
  * `parse` **(Compute Cores)** (Impact: 7.2)
  * `get_value` **(Defensive Guards)** (Impact: 5.0)
  * `format_field` **(Parameter Forwarders)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 20`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.421
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.120563
  * `Imports (Out-Degree: 1):` __future__, abc, collections, collections.abc, contextlib, hatchling.utils.fs, os, string...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/plugin/manager.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.412)
- **Top Global Matches:** file_cluster_12: 6.412, file_cluster_15: 6.75, file_cluster_16: 8.925
- **Magnitude:** 96.18 | **LOC:** 115 | **CtrlFlow:** 15.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **10**; blast radius 23.148; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.1%), Connectivity (formerly Api Exposure) (75.4%), Guard Balance (formerly Safety Score) (68.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `collect` **(Defensive Guards)** (Impact: 15.2)
  * `__getattr__` **(Compute Cores)** (Impact: 5.8)
  * `get` **(Compute Cores)** (Impact: 5.5)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.4)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 20`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 23.148
  * `Betweenness (structural):` 0.106808 | `Closeness (structural):` 0.156863
  * `Imports (Out-Degree: 6):` __future__, collections.abc, hatchling.builders.hooks.plugin, hatchling.builders.plugin, hatchling.metadata.plugin, hatchling.plugin, hatchling.version.scheme.plugin, hatchling.version.source.plugin...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/builders/macos.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 11.387)
- **Top Global Matches:** file_cluster_9: 11.387, file_cluster_12: 12.814, file_cluster_7: 13.259
- **Magnitude:** 84.36 | **LOC:** 59 | **CtrlFlow:** 33.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 9.084; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (42.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `normalize_macos_version` **(Compute Cores)** (Impact: 14.8)
    * *Intent:* """ Set minor version to 0 if major is 11+. Enforces 11+ if arm=True. 11+ is converted to 10.16 if c...
  * `process_macos_plat_tag` **(Defensive Guards)** (Impact: 11.9)
    * *Intent:* """ Process the macOS platform tag. This will normalize the macOS version to 10.16 if compat=True. I...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 20`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.084
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.076819
  * `Imports (Out-Degree: 0):` __future__, os, platform, re
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/builders/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.327)
- **Top Global Matches:** file_cluster_12: 7.327, file_cluster_0: 8.179, file_cluster_5: 8.244
- **Magnitude:** 82.74 | **LOC:** 129 | **CtrlFlow:** 11.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **7**; blast radius 19.266; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (71.7%), Guard Balance (formerly Safety Score) (67.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 69.2308% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `normalize_inclusion_map` **(Generic / Templated Code)** (Impact: 6.0)
  * `safe_walk` **(Generic / Templated Code)** (Impact: 4.8)
  * `get_relative_path` **(Parameter Forwarders)** (Impact: 3.9)
  * `normalize_file_permissions` **(Compute Cores)** (Impact: 3.6)
    * *Intent:* """ https://github.com/takluyver/flit/blob/6a2a8c6462e49f584941c667b70a6f48a7b3f9ab/flit_core/flit_c...
  * `normalize_archive_path` **(Parameter Forwarders)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 14`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 13`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 19.266
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.118912
  * `Imports (Out-Degree: 0):` __future__, base64, collections.abc, os, shutil, typing, zipfile
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/bridge/app.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 7.41)
- **Top Global Matches:** file_cluster_14: 7.41, file_cluster_7: 10.83, file_cluster_5: 13.325
- **Magnitude:** 80.74 | **LOC:** 112 | **CtrlFlow:** 19.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **4**; blast radius 25.512; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (90.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (65.7%)
- **Documentation Coverage:** 36.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `display_debug` **(Many-Argument Workhorses)** (Impact: 7.3)
    * *Intent:* """ Meant to be used for messages that are not useful for most user experiences. The `level` option ...
  * `abort` **(Compute Cores)** (Impact: 7.1)
    * *Intent:* """ Terminate the program with the given return code. """
  * `display_info` **(Parameter Forwarders)** (Impact: 4.3)
    * *Intent:* """ Meant to be used for messages conveying basic information. """
  * `display_waiting` **(Parameter Forwarders)** (Impact: 4.3)
    * *Intent:* """ Meant to be used for messages shown before potentially time consuming operations. """
  * `display_success` **(Parameter Forwarders)** (Impact: 4.3)
    * *Intent:* """ Meant to be used for messages indicating some positive outcome. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 12`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 13`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.512
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.147128
  * `Imports (Out-Degree: 0):` __future__, os, sys, typing
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/builders/hooks/version.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.484)
- **Top Global Matches:** file_cluster_5: 7.484, file_cluster_7: 8.197, file_cluster_12: 9.584
- **Magnitude:** 64.86 | **LOC:** 72 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 10.038; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (77.2%), Complexity Load (formerly Cognitive Load) (73.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `initialize` **(Generic / Templated Code)** (Impact: 6.7)
  * `config_path` **(Stateful Encapsulated Methods)** (Impact: 6.4)
  * `config_template` **(Stateful Encapsulated Methods)** (Impact: 4.7)
  * `config_pattern` **(Stateful Encapsulated Methods)** (Impact: 4.7)
  * `__init__` **(Encapsulated Accessors)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 13`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 6`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.038
  * `Betweenness (structural):` 0.002445 | `Closeness (structural):` 0.086957
  * `Imports (Out-Degree: 2):` __future__, hatchling.builders.hooks.plugin.interface, hatchling.version.core, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/build.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 8.955)
- **Top Global Matches:** file_cluster_14: 8.955, file_cluster_5: 10.062, file_cluster_7: 11.409
- **Magnitude:** 64.8 | **LOC:** 145 | **CtrlFlow:** 6.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 10.978; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.3%), Connectivity (formerly Api Exposure) (52.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prepare_metadata_for_build_editable` **(Compute Cores)** (Impact: 8.1)
  * `prepare_metadata_for_build_wheel` **(Generic / Templated Code)** (Impact: 4.4)
  * `build_wheel` **(Generic / Templated Code)** (Impact: 2.6)
  * `build_editable` **(Generic / Templated Code)** (Impact: 2.6)
  * `build_sdist` **(Generic / Templated Code)** (Impact: 2.1)
    * *Intent:* """ https://peps.python.org/pep-0517/#build-sdist """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 15`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 9`, Imports & Includes `import: 13`
* *Defense:* Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.978
  * `Betweenness (structural):` 0.007629 | `Closeness (structural):` 0.013889
  * `Imports (Out-Degree: 4):` __future__, hatchling.builders.constants, hatchling.builders.sdist, hatchling.builders.wheel, os, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/version/source/code.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.245)
- **Top Global Matches:** file_cluster_7: 9.245, file_cluster_12: 9.857, file_cluster_5: 11.12
- **Magnitude:** 63.22 | **LOC:** 65 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 9.571; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.3%), Guard Balance (formerly Safety Score) (77.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_version_data` **(Defensive Guards)** (Impact: 15.2)
  * `set_version` **(Parameter Forwarders)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 11 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 20`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.571
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.092048
  * `Imports (Out-Degree: 1):` __future__, hatchling.version.source.plugin.interface, importlib.util, os, sys
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/version/core.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.693)
- **Top Global Matches:** file_cluster_12: 7.693, file_cluster_16: 9.464, file_cluster_7: 9.946
- **Magnitude:** 62.88 | **LOC:** 59 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 16.037; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (74.8%), Complexity Load (formerly Cognitive Load) (63.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read` **(Stateful Encapsulated Methods)** (Impact: 11.5)
  * `write` **(Compute Cores)** (Impact: 6.5)
  * `__init__` **(Encapsulated Accessors)** (Impact: 2.2)
  * `set_version` **(Parameter Forwarders)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 15`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 5`, Imports & Includes `import: 3`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.037
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.084375
  * `Imports (Out-Degree: 0):` __future__, os, re
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/builders/hooks/plugin/interface.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.409)
- **Top Global Matches:** file_cluster_5: 7.409, file_cluster_7: 10.51, file_cluster_14: 11.778
- **Magnitude:** 50.68 | **LOC:** 149 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **5**; blast radius 24.992; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Guard Balance (formerly Safety Score) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (44.3%)
- **Documentation Coverage:** 16.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Encapsulated Accessors)** (Impact: 3.9)
  * `app` **(Encapsulated Accessors)** (Impact: 3.3)
    * *Intent:* """ An instance of [Application](../utilities.md#hatchling.bridge.app.Application). """
  * `finalize` **(Generic / Templated Code)** (Impact: 2.3)
    * *Intent:* """ This occurs immediately after each build and will not run if the `--hooks-only` flag was passed ...
  * `dependencies` **(Generic / Templated Code)** (Impact: 2.0)
    * *Intent:* """ A list of extra [dependencies](../../config/dependency.md) that must be installed prior to build...
  * `initialize` **(Generic / Templated Code)** (Impact: 2.0)
    * *Intent:* """ This occurs immediately before each build. Any modifications to the build data will be seen by t...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 24.992
  * `Betweenness (structural):` 0.021049 | `Closeness (structural):` 0.140351
  * `Imports (Out-Degree: 3):` __future__, hatchling.bridge.app, hatchling.builders.config, hatchling.metadata.core, typing
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/builders/custom.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.05)
- **Top Global Matches:** file_cluster_5: 9.05, file_cluster_7: 9.475, file_cluster_12: 10.795
- **Magnitude:** 47.8 | **LOC:** 55 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 9.037; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (74.8%), Complexity Load (formerly Cognitive Load) (69.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__new__` **(Many-Argument Workhorses)** (Impact: 15.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.037
  * `Betweenness (structural):` 0.004 | `Closeness (structural):` 0.084211
  * `Imports (Out-Degree: 6):` __future__, hatchling.bridge.app, hatchling.builders.plugin.interface, hatchling.metadata.core, hatchling.plugin.manager, hatchling.plugin.utils, hatchling.utils.constants, os...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/plugin/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 13.107)
- **Top Global Matches:** file_cluster_9: 13.107, file_cluster_5: 13.125, file_cluster_7: 13.734
- **Magnitude:** 45.22 | **LOC:** 49 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 14.893; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.3%), Guard Balance (formerly Safety Score) (69.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load_plugin_from_script` **(Many-Argument Workhorses)** (Impact: 17.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.893
  * `Betweenness (structural):` 0.016986 | `Closeness (structural):` 0.083333
  * `Imports (Out-Degree: 3):` __future__, hatchling.builders.hooks.plugin.interface, hatchling.builders.plugin.interface, hatchling.metadata.plugin.interface, importlib.util, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/cli/version/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.802)
- **Top Global Matches:** file_cluster_7: 6.802, file_cluster_12: 8.144, file_cluster_5: 9.392
- **Magnitude:** 43.34 | **LOC:** 52 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 11.742; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (74.2%), Complexity Load (formerly Cognitive Load) (63.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `version_impl` **(Compute Cores)** (Impact: 10.6)
  * `version_command` **(Parameter Forwarders)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.742
  * `Betweenness (structural):` 0.007629 | `Closeness (structural):` 0.018519
  * `Imports (Out-Degree: 3):` __future__, argparse, hatchling.bridge.app, hatchling.metadata.core, hatchling.plugin.manager, os, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/cli/metadata/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.37)
- **Top Global Matches:** file_cluster_7: 9.37, file_cluster_12: 9.914, file_cluster_5: 10.921
- **Magnitude:** 40.22 | **LOC:** 59 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 11.742; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (70.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `metadata_impl` **(Many-Argument Workhorses)** (Impact: 22.1)
  * `metadata_command` **(Parameter Forwarders)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.742
  * `Betweenness (structural):` 0.00802 | `Closeness (structural):` 0.018519
  * `Imports (Out-Degree: 4):` __future__, argparse, hatchling.bridge.app, hatchling.metadata.core, hatchling.metadata.utils, hatchling.plugin.manager, json, os...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `hatchling-1.29.0/src/hatchling/builders/hooks/custom.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 8.492)
- **Top Global Matches:** file_cluster_14: 8.492, file_cluster_7: 8.703, file_cluster_5: 9.665
- **Magnitude:** 34.8 | **LOC:** 42 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 10.038; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (72.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__new__` **(Many-Argument Workhorses)** (Impact: 11.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.038
  * `Betweenness (structural):` 0.0018 | `Closeness (structural):` 0.086957
  * `Imports (Out-Degree: 3):` __future__, hatchling.builders.hooks.plugin.interface, hatchling.plugin.utils, hatchling.utils.constants, os, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `hatchling-1.29.0/src/hatchling/version/source/plugin/hooks.py` (PYTHON) | Magnitude: 2.32 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 17), Imports & Includes (import: 7), Space Indentation (indent_spaces: 2), Branches & Conditionals (branch: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `hatchling-1.29.0/src/hatchling/utils/fs.py` (PYTHON) | Magnitude: 27.14 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Branches & Conditionals (branch: 5), Variable Declarations (core_var_decl: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `hatchling-1.29.0/src/hatchling/plugin/utils.py` (PYTHON) | Magnitude: 45.22 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 19), State Mutation (state_mutation: 10), Variable Declarations (core_var_decl: 9)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `hatchling-1.29.0/src/hatchling/plugin/manager.py` -> **Severity: 10.681** (Bridge: 0.1068 * Flux: 100.0%)
- `hatchling-1.29.0/src/hatchling/builders/plugin/interface.py` -> **Severity: 6.759** (Bridge: 0.0676 * Flux: 100.0%)
- `hatchling-1.29.0/src/hatchling/metadata/core.py` -> **Severity: 5.57** (Bridge: 0.0557 * Flux: 100.0%)
- `hatchling-1.29.0/src/hatchling/builders/hooks/plugin/interface.py` -> **Severity: 2.098** (Bridge: 0.021 * Flux: 99.6821%)
- `hatchling-1.29.0/src/hatchling/plugin/utils.py` -> **Severity: 1.699** (Bridge: 0.017 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `hatchling-1.29.0/src/hatchling/metadata/core.py` -> **Severity: 13.878** (Embedded: 0.1702 * Error Risk: 81.5357%)
- `hatchling-1.29.0/src/hatchling/bridge/app.py` -> **Severity: 13.296** (Embedded: 0.1471 * Error Risk: 90.3694%)
- `hatchling-1.29.0/src/hatchling/metadata/spec.py` -> **Severity: 12.142** (Embedded: 0.129 * Error Risk: 94.1015%)
- `hatchling-1.29.0/src/hatchling/builders/plugin/interface.py` -> **Severity: 11.82** (Embedded: 0.1481 * Error Risk: 79.786%)
- `hatchling-1.29.0/src/hatchling/builders/hooks/plugin/interface.py` -> **Severity: 11.228** (Embedded: 0.1404 * Error Risk: 80.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `hatchling-1.29.0/src/hatchling/metadata/core.py` -> **Severity: 3189.869** (Blast Radius: 55.495 * Doc Risk: 57.4803%)
- `hatchling-1.29.0/src/hatchling/utils/fs.py` -> **Severity: 2760.2** (Blast Radius: 27.602 * Doc Risk: 100.0%)
- `hatchling-1.29.0/src/hatchling/builders/config.py` -> **Severity: 2542.329** (Blast Radius: 27.197 * Doc Risk: 93.4783%)
- `hatchling-1.29.0/src/hatchling/cli/dep/core.py` -> **Severity: 2423.2** (Blast Radius: 24.232 * Doc Risk: 100.0%)
- `hatchling-1.29.0/src/hatchling/plugin/manager.py` -> **Severity: 2314.8** (Blast Radius: 23.148 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1692 call pairs -- scoped 33.9%, unique 0.0%, ambiguous 7.9%, external 58.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1692 | 33.9% | 0.0% | 7.9% | 58.2% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 43 source files by call graph, 0 headers by include count, 30 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `hatchling-1.29.0/src/hatchling/plugin/manager.py` | 24 | 91 | 134 |
| `hatchling-1.29.0/src/hatchling/bridge/app.py` | 5 | 6 | 6 |
| `hatchling-1.29.0/src/hatchling/version/core.py` | 5 (+1 possible) | 10 | 16 |
| `hatchling-1.29.0/src/hatchling/builders/config.py` | 4 | 20 | 33 |
| `hatchling-1.29.0/src/hatchling/builders/utils.py` | 4 | 29 | 36 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| packaging | 9 | 15 | 0 |
| pluggy | 3 | 3 | 0 |
| tomli | 2 | 2 | 0 |
| editables | 1 | 1 | 0 |
| pathspec | 1 | 1 | 0 |
| requests | 1 | 1 | 0 |
| trove_classifiers | 1 | 1 | 0 |
| virtualenv | 1 | 1 | 0 |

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
