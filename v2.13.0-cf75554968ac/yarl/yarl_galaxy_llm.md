# ARCHITECTURAL_BRIEF: yarl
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
- **Scope:** 52 analyzed artifact(s), 7597 LOC.
- **Load-bearing artifact:** `yarl-1.23.0/yarl/__init__.py` -- 13 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `yarl-1.23.0/packaging/pep517_backend/_backend.py` -- pulls in 19 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `yarl-1.23.0/yarl/_url.py` at magnitude 1632.96 (structural weight, not risk).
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
| Total Artifacts | 77 |
| Analyzed Artifacts (Scanned) | 52 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 25 |
| Total LOC | 7597 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 67.5% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4346 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1549 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 11.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.2164 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 6 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 32 | 7121 | 61.5% |
| PLAINTEXT | 16 | 0 | 30.8% |
| YAML | 1 | 39 | 1.9% |
| MAKEFILE | 1 | 194 | 1.9% |
| BATCH | 1 | 243 | 1.9% |
| MARKDOWN | 1 | 0 | 1.9% |

## 4.1 SOURCE ENCODINGS
All 52 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 38%, Large Core Modules (2) 17%, Declarative / Non-Code 10%, Encapsulated Accessors Files 8%, Generic / Templated Code Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 35 | 67.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 17 | 32.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 25*

**Composition by Extension & Reason:**
- `.rst`: 9x Excluded (Unsupported Extension: '.rst'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Unsupported Format (.undeterminable)
- `.toml`: 2x Excluded (Unsupported Extension: '.toml'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 456 LOC)
- `.xcf`: 1x Excluded (Unsupported Extension: '.xcf')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 96.9 | 18.8 | 11.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 87.7 | 47.3 | 47.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 94.8 | 3.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 12.3 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 46.7 | 14.6 | 12.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 36.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 7.2 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 63.9 | 77.8 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 225 | 16 | 10 | `yarl-1.23.0/tests/test_url.py` |
| cleanup | 108 | 18 | 6 | `yarl-1.23.0/tests/test_url.py` |
| guards | 1490 | 26 | 72 | `yarl-1.23.0/tests/test_url.py` |
| danger | 226 | 22 | 12 | `yarl-1.23.0/yarl/_url.py` |
| concurrency | 17 | 4 | 0 | `yarl-1.23.0/packaging/pep517_backend/_backend.py` |
| connectivity | 911 | 28 | 56 | `yarl-1.23.0/tests/test_url.py` |
| io | 2 | 1 | 0 | `yarl-1.23.0/packaging/pep517_backend/_cython_configuration.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 4 | 1 | 0 | `yarl-1.23.0/tests/test_pickle.py` |
| regex | 8 | 4 | 0 | `yarl-1.23.0/yarl/_quoting_py.py` |
| events | 0 | 0 | 0 | - |
| tests | 1009 | 16 | 60 | `yarl-1.23.0/tests/test_url.py` |
| docs | 161 | 23 | 6 | `yarl-1.23.0/yarl/_url.py` |
| debt | 81 | 6 | 1 | `yarl-1.23.0/docs/Makefile` |
| mutation | 2995 | 32 | 128 | `yarl-1.23.0/tests/test_url.py` |
| dead_code | 741 | 17 | 45 | `yarl-1.23.0/tests/test_url.py` |
| credential | 0 | 0 | 0 | - |
| threat | 5 | 3 | 0 | `yarl-1.23.0/tests/test_url.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0714**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `yarl-1.23.0/packaging/pep517_backend/_cython_configuration.py` (Hits: 2)
- `yarl-1.23.0/.github/actions/cache-keys/action.yml` (Hits: 0)
- `yarl-1.23.0/MANIFEST.in` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`yarl-1.23.0/yarl/__init__.py`) — 13 inbound connections
2. **_url.py** (`yarl-1.23.0/yarl/_url.py`) — 13 inbound connections
3. **_quoters.py** (`yarl-1.23.0/yarl/_quoters.py`) — 3 inbound connections
4. **_quoting.py** (`yarl-1.23.0/yarl/_quoting.py`) — 3 inbound connections
5. **_compat.py** (`yarl-1.23.0/packaging/pep517_backend/_compat.py`) — 2 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **_backend.py** (`yarl-1.23.0/packaging/pep517_backend/_backend.py`) — 19 outbound dependencies
2. **_url.py** (`yarl-1.23.0/yarl/_url.py`) — 19 outbound dependencies
3. **_cython_configuration.py** (`yarl-1.23.0/packaging/pep517_backend/_cython_configuration.py`) — 10 outbound dependencies
4. **cli.py** (`yarl-1.23.0/packaging/pep517_backend/cli.py`) — 9 outbound dependencies
5. **_compat.py** (`yarl-1.23.0/packaging/pep517_backend/_compat.py`) — 7 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `build` **(Stateful Encapsulated Methods)** (@ `yarl-1.23.0/yarl/_url.py`) -> Impact: **148.9** | LOC: 93
- `_do_unquote` **(Many-Argument Workhorses)** (@ `yarl-1.23.0/yarl/_quoting_c.pyx`) -> Impact: **51.7** | LOC: 98
- `__call__` **(Many-Argument Workhorses)** (@ `yarl-1.23.0/yarl/_quoting_py.py`) -> Impact: **48.7** | LOC: 73
- `_do_quote` **(Many-Argument Workhorses)** (@ `yarl-1.23.0/yarl/_quoting_c.pyx`) -> Impact: **47.5** | LOC: 50
- `split_url` **(Compute Cores)** (@ `yarl-1.23.0/yarl/_parse.py`) -> Impact: **45.4** | LOC: 59
  * *Intent:* """Split URL into parts."""
- `__call__` **(Many-Argument Workhorses)** (@ `yarl-1.23.0/yarl/_quoting_py.py`) -> Impact: **42.1** | LOC: 79
- `with_suffix` **(Many-Argument Workhorses)** (@ `yarl-1.23.0/yarl/_url.py`) -> Impact: **37.8** | LOC: 40
- `encode_url` **(Stateful Encapsulated Methods)** (@ `yarl-1.23.0/yarl/_url.py`) -> Impact: **37.0** | LOC: 61
  * *Intent:* """Parse unencoded URL."""
- `_make_child` **(Many-Argument Workhorses)** (@ `yarl-1.23.0/yarl/_url.py`) -> Impact: **36.3** | LOC: 46
  * *Intent:* """ add paths to self._path, accounting for absolute vs relative paths, keep existing, but do not create new, empty segments """
- `join` **(Compute Cores)** (@ `yarl-1.23.0/yarl/_url.py`) -> Impact: **35.5** | LOC: 51
  * *Intent:* """Join URLs Construct a full (“absolute”) URL by combining a “base URL” (self) with another URL (url). Informally, this uses components of the base U...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `yarl-1.23.0/tests` | 15 | 3272.9 | 9.22% | 0.0% |
| `yarl-1.23.0/yarl` | 9 | 2856.48 | 46.76% | 11.42% |
| `yarl-1.23.0/packaging/pep517_backend` | 8 | 327.06 | 12.22% | 0.0% |
| `yarl-1.23.0/docs` | 3 | 92.72 | 0.0% | 4.03% |
| `yarl-1.23.0/.github/actions/cache-keys` | 1 | 45.78 | 2.76% | 0.0% |
| `yarl-1.23.0/requirements` | 9 | 9.0 | 0.0% | 0.0% |
| `yarl-1.23.0/yarl.egg-info` | 4 | 4.52 | 0.0% | 0.0% |
| `yarl-1.23.0` | 2 | 2.0 | 0.0% | 0.0% |
| `yarl-1.23.0/packaging` | 1 | 1.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `yarl-1.23.0/yarl/_quoting_py.py` -> **94.8113%** Exposure
- `yarl-1.23.0/docs/Makefile` -> **12.0836%** Exposure
- `yarl-1.23.0/yarl/_url.py` -> **7.9322%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `yarl-1.23.0/packaging/pep517_backend/_transformers.py` -> **100.0%** Exposure
- `yarl-1.23.0/yarl/_quoting_c.pyx` -> **100.0%** Exposure
- `yarl-1.23.0/yarl/_parse.py` -> **100.0%** Exposure
- `yarl-1.23.0/yarl/_quoting_py.py` -> **100.0%** Exposure
- `yarl-1.23.0/yarl/_url.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `yarl-1.23.0/tests/test_url.py` -> **305** Orphaned Functions | **0** Duplicates
- `yarl-1.23.0/tests/test_url_benchmarks.py` -> **90** Orphaned Functions | **7** Duplicates
- `yarl-1.23.0/tests/test_quoting.py` -> **79** Orphaned Functions | **0** Duplicates
- `yarl-1.23.0/tests/test_url_parsing.py` -> **61** Orphaned Functions | **0** Duplicates
- `yarl-1.23.0/tests/test_update_query.py` -> **55** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `126` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `yarl-1.23.0/yarl/_url.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.466)
- **Top Global Matches:** file_cluster_4: 8.466, file_cluster_12: 8.967, file_cluster_5: 9.668
- **Magnitude:** 1632.96 | **LOC:** 1666 | **CtrlFlow:** 29.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **19**; blast radius 91.994; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (78.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.4%)
- **Documentation Coverage:** 42.7807% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build` **(Stateful Encapsulated Methods)** (Impact: 148.9)
  * `with_suffix` **(Many-Argument Workhorses)** (Impact: 37.8)
  * `encode_url` **(Stateful Encapsulated Methods)** (Impact: 37.0)
    * *Intent:* """Parse unencoded URL."""
  * `_make_child` **(Many-Argument Workhorses)** (Impact: 36.3)
    * *Intent:* """ add paths to self._path, accounting for absolute vs relative paths, keep existing, but do not cr...
  * `join` **(Compute Cores)** (Impact: 35.5)
    * *Intent:* """Join URLs Construct a full (“absolute”) URL by combining a “base URL” (self) with another URL (ur...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 215 instances
* *State Mutation (weighted view):* 687
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 230`, Structural Keywords (return/def/void/export) `structural_boundaries: 280`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 94`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 257`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 88`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 64`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 91.994
  * `Betweenness (structural):` 0.032745 | `Closeness (structural):` 0.228336
  * `Imports (Out-Degree: 4):` ._parse, ._path, ._query, ._quoters, collections.abc, enum, functools, idna...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `yarl-1.23.0/tests/test_url.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 12.186)
- **Top Global Matches:** file_cluster_12: 12.186, file_cluster_15: 12.415, file_cluster_13: 12.603
- **Magnitude:** 1118.8 | **LOC:** 2468 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 7.982; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (25.5%), Complexity Load (formerly Cognitive Load) (19.1%), Connectivity (formerly Api Exposure) (14.5%)
- **Documentation Coverage:** 95.4023% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_joinpath_empty_segments` **(Type Conversions)** (Impact: 4.3)
  * `test_joinpath_encoding` **(Generic / Templated Code)** (Impact: 3.5)
  * `test_parsing_populates_cache` **(Defensive Guards)** (Impact: 2.8)
    * *Intent:* # cache """Test that parsing a URL populates the cache."""
  * `test_with_path_keep_query_keep_fragment_flags` **(Type Conversions)** (Impact: 2.5)
  * `test_with_name_keep_query_keep_fragment_flags` **(Type Conversions)** (Impact: 2.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 836`, Calls & Signatures With Arguments `args: 305`, Function Declarations `func_start: 305`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 391`, Unreferenced Definitions `unreferenced_by_name: 305`
* *Architecture:* Public / Exported Surface `api: 306`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 481`, Documentation Blocks `doc: 15`, Test Assertions `test: 408`, Resource Cleanup (close/free/dispose) `cleanup: 30`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.982
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` enum, pytest, urllib.parse, yarl
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `yarl-1.23.0/tests/test_url_benchmarks.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.99)
- **Top Global Matches:** file_cluster_16: 6.99, file_cluster_13: 7.083, file_cluster_11: 8.532
- **Magnitude:** 725.94 | **LOC:** 841 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.982; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (13.4%), Connectivity (formerly Api Exposure) (6.7%)
- **Documentation Coverage:** 92.5926% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_extend_query_subclassed_str` **(Encapsulated Accessors)** (Impact: 4.7)
  * `test_url_origin_with_user_pass` **(Encapsulated Accessors)** (Impact: 4.7)
  * `test_empty_query_string_uncached` **(Encapsulated Accessors)** (Impact: 4.7)
  * `test_url_origin` **(Encapsulated Accessors)** (Impact: 4.6)
  * `test_url_with_path_origin` **(Encapsulated Accessors)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 133
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 186`, Calls & Signatures With Arguments `args: 180`, Function Declarations `func_start: 180`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 49`, Duplicated Logic `duplicate_logic: 7`, Unreferenced Definitions `unreferenced_by_name: 90`
* *Architecture:* Public / Exported Surface `api: 90`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 16`, Test Assertions `test: 93`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.982
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` pytest, pytest_codspeed, yarl
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `yarl-1.23.0/yarl/_quoting_c.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.796)
- **Top Global Matches:** file_cluster_4: 5.796, file_cluster_6: 9.238, file_cluster_12: 11.698
- **Magnitude:** 407.6 | **LOC:** 452 | **CtrlFlow:** 26.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 7.982; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.1%), Guard Balance (formerly Safety Score) (69.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_do_unquote` **(Many-Argument Workhorses)** (Impact: 51.7)
  * `_do_quote` **(Many-Argument Workhorses)** (Impact: 47.5)
  * `_write_utf8` **(Compute Cores)** (Impact: 24.1)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 18.5)
  * `_write_char` **(Many-Argument Workhorses)** (Impact: 13.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 164
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 72`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.982
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` string
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `yarl-1.23.0/tests/test_quoting.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.457)
- **Top Global Matches:** file_cluster_5: 7.457, file_cluster_0: 10.152, file_cluster_12: 10.382
- **Magnitude:** 339.32 | **LOC:** 583 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 7.982; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (31.3%), Complexity Load (formerly Cognitive Load) (27.0%), Connectivity (formerly Api Exposure) (13.8%)
- **Documentation Coverage:** 96.4497% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_quote_unquote_parameter_path_safe` **(Annotated & Test Methods)** (Impact: 4.6)
  * `test_unquoting` **(Defensive Guards)** (Impact: 3.9)
    * *Intent:* # Make sure unquoting of all ASCII values works given = hexescape(chr(num)) expect = chr(num) result...
  * `hexescape` **(Parameter Forwarders)** (Impact: 3.1)
    * *Intent:* """Escape char as RFC 2396 specifies"""
  * `test_quote_unquote_parameter` **(Annotated & Test Methods)** (Impact: 2.5)
  * `test_quote_unquote_parameter_requote` **(Annotated & Test Methods)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 103
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 288`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 84`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 77`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 79`
* *Architecture:* Public / Exported Surface `api: 85`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 95`, Documentation Blocks `doc: 4`, Test Assertions `test: 104`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.982
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` hypothesis, pytest, yarl, yarl._quoting, yarl._quoting_c, yarl._quoting_py
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `yarl-1.23.0/yarl/_quoting_py.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.25)
- **Top Global Matches:** file_cluster_8: 9.25, file_cluster_6: 10.541, file_cluster_4: 18.254
- **Magnitude:** 321.8 | **LOC:** 214 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 56.585; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.9%), Debt Markers (formerly Tech Debt) (94.8%), Guard Balance (formerly Safety Score) (87.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Many-Argument Workhorses)** (Impact: 48.7)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 42.1)
  * `__init__` **(Encapsulated Accessors)** (Impact: 3.1)
  * `__init__` **(Encapsulated Accessors)** (Impact: 3.0)
  * `__call__` **(Annotated & Test Methods)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 65 instances
* *State Mutation (weighted view):* 214
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 84`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 56.585
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.117062
  * `Imports (Out-Degree: 0):` codecs, re, string, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `yarl-1.23.0/yarl/_parse.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.609)
- **Top Global Matches:** file_cluster_6: 6.609, file_cluster_4: 11.409, file_cluster_8: 15.065
- **Magnitude:** 285.78 | **LOC:** 203 | **CtrlFlow:** 45.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 27.532; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (51.4%)
- **Documentation Coverage:** 63.6364% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `split_url` **(Compute Cores)** (Impact: 45.4)
    * *Intent:* """Split URL into parts."""
  * `unsplit_result` **(Compute Cores)** (Impact: 32.5)
  * `make_netloc` **(Many-Argument Workhorses)** (Impact: 30.9)
  * `split_netloc` **(Defensive Guards)** (Impact: 18.5)
  * `_check_netloc` **(Stateful Encapsulated Methods)** (Impact: 6.7)
    * *Intent:* # Adapted from urllib.parse._checknetloc # looking for characters like \u2100 that expand to 'a/c' #...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 139
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 49`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 27.532
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.153879
  * `Imports (Out-Degree: 1):` ._quoters, functools, re, unicodedata, urllib.parse
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `yarl-1.23.0/tests/test_url_parsing.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.078)
- **Top Global Matches:** file_cluster_15: 7.078, file_cluster_13: 7.759, file_cluster_11: 7.847
- **Magnitude:** 266.72 | **LOC:** 626 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.982; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (13.4%), Guard Balance (formerly Safety Score) (6.5%)
- **Documentation Coverage:** 98.4848% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_url_round_trips` **(Type Conversions)** (Impact: 2.5)
  * `test_user_pass` **(Defensive Guards)** (Impact: 1.9)
  * `test_complex_userinfo` **(Defensive Guards)** (Impact: 1.9)
  * `test_no_user` **(Defensive Guards)** (Impact: 1.9)
  * `test_weird_user` **(Defensive Guards)** (Impact: 1.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 454`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 61`, Unreferenced Definitions `unreferenced_by_name: 61`
* *Architecture:* Public / Exported Surface `api: 73`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 370`, Documentation Blocks `doc: 2`, Test Assertions `test: 75`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.982
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` pytest, urllib.parse, yarl
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `yarl-1.23.0/tests/test_update_query.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.273)
- **Top Global Matches:** file_cluster_12: 8.273, file_cluster_5: 8.542, file_cluster_7: 8.811
- **Magnitude:** 218.12 | **LOC:** 474 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 7.982; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (34.5%), Connectivity (formerly Api Exposure) (12.2%)
- **Documentation Coverage:** 98.1481% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_with_query_sequence` **(Generic / Templated Code)** (Impact: 2.0)
  * `test_with_query_invalid_type` **(Annotated & Test Methods)** (Impact: 2.0)
  * `test_with_query_params` **(Generic / Templated Code)** (Impact: 2.0)
  * `test_with_query_valid_type` **(Annotated & Test Methods)** (Impact: 1.9)
  * `test_with_query_list_valid_type` **(Annotated & Test Methods)** (Impact: 1.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 146`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 83`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 55`
* *Architecture:* Public / Exported Surface `api: 56`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`, Documentation Blocks `doc: 4`, Test Assertions `test: 118`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.982
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` enum, multidict, pytest, yarl
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `yarl-1.23.0/tests/test_url_update_netloc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.503)
- **Top Global Matches:** file_cluster_12: 8.503, file_cluster_7: 10.287, file_cluster_5: 10.846
- **Magnitude:** 156.24 | **LOC:** 292 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 7.982; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (28.3%), Complexity Load (formerly Cognitive Load) (27.2%), Connectivity (formerly Api Exposure) (13.2%)
- **Documentation Coverage:** 95.2381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_with_invalid_host` **(Annotated & Test Methods)** (Impact: 3.8)
  * `test_with_scheme_for_relative_url` **(Annotated & Test Methods)** (Impact: 1.9)
    * *Intent:* """Test scheme can be set for relative URL."""
  * `test_with_user_non_ascii` **(Defensive Guards)** (Impact: 1.4)
  * `test_with_user_percent_encoded` **(Defensive Guards)** (Impact: 1.4)
  * `test_with_password_non_ascii` **(Defensive Guards)** (Impact: 1.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 51`, Unreferenced Definitions `unreferenced_by_name: 42`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 58`, Documentation Blocks `doc: 2`, Test Assertions `test: 59`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.982
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` pytest, yarl
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `yarl-1.23.0/tests/test_url_build.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.17)
- **Top Global Matches:** file_cluster_12: 8.17, file_cluster_13: 9.842, file_cluster_15: 9.976
- **Magnitude:** 154.4 | **LOC:** 392 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 7.982; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (27.7%), Connectivity (formerly Api Exposure) (12.8%), Complexity Load (formerly Cognitive Load) (11.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_build_with_invalid_host` **(Annotated & Test Methods)** (Impact: 3.8)
  * `test_build_percent_encoded` **(Defensive Guards)** (Impact: 2.3)
  * `test_build_with_port` **(Annotated & Test Methods)** (Impact: 2.1)
  * `test_build_encode` **(I/O & Config Routines)** (Impact: 1.8)
  * `test_build_path_quoting` **(Type Conversions)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 39`, Unreferenced Definitions `unreferenced_by_name: 45`
* *Architecture:* Public / Exported Surface `api: 45`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Test Assertions `test: 60`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.982
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` pytest, yarl
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `yarl-1.23.0/packaging/pep517_backend/_backend.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.898)
- **Top Global Matches:** file_cluster_5: 7.898, file_cluster_7: 8.058, file_cluster_12: 9.175
- **Magnitude:** 144.4 | **LOC:** 481 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **19**; blast radius 14.767; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.9%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `maybe_prebuild_c_extensions` **(Many-Argument Workhorses)** (Impact: 18.9)
  * `_exclude_dir_path` **(Stateful Encapsulated Methods)** (Impact: 9.1)
  * `_get_setting_value` **(Stateful Encapsulated Methods)** (Impact: 7.7)
  * `get_requires_for_build_wheel` **(Compute Cores)** (Impact: 7.0)
  * `build_editable` **(Many-Argument Workhorses)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 36`, State Mutation `state_mutation: 40`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.767
  * `Betweenness (structural):` 0.001176 | `Closeness (structural):` 0.019608
  * `Imports (Out-Degree: 3):` ._compat, ._cython_configuration, ._transformers, Cython.Build.Cythonize, __future__, collections.abc, contextlib, distutils.command.install...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `yarl-1.23.0/yarl/_query.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.35)
- **Top Global Matches:** file_cluster_5: 10.35, file_cluster_12: 11.587, file_cluster_9: 11.631
- **Magnitude:** 91.92 | **LOC:** 122 | **CtrlFlow:** 31.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 67.44; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_str_query` **(Defensive Guards)** (Impact: 26.4)
    * *Intent:* """Return a query string from supported args."""
  * `query_var` **(Defensive Guards)** (Impact: 12.3)
    * *Intent:* """Convert a query variable to a string."""
  * `get_str_query_from_sequence_iterable` **(Defensive Guards)** (Impact: 9.4)
  * `get_str_query_from_iterable` **(Generic / Templated Code)** (Impact: 5.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 13`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 67.44
  * `Betweenness (structural):` 0.001176 | `Closeness (structural):` 0.176961
  * `Imports (Out-Degree: 1):` ._quoters, collections.abc, math, multidict, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `yarl-1.23.0/tests/test_quoting_benchmarks.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.669)
- **Top Global Matches:** file_cluster_13: 6.669, file_cluster_16: 7.21, file_cluster_11: 8.252
- **Magnitude:** 72.28 | **LOC:** 91 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 7.982; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.7%), Complexity Load (formerly Cognitive Load) (9.4%), Connectivity (formerly Api Exposure) (5.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_quote_query_string` **(Encapsulated Accessors)** (Impact: 3.1)
  * `test_quoter_ascii` **(Encapsulated Accessors)** (Impact: 3.1)
  * `test_quote_long_path` **(Encapsulated Accessors)** (Impact: 3.1)
  * `test_quoter_pct` **(Encapsulated Accessors)** (Impact: 3.1)
  * `test_long_query` **(Encapsulated Accessors)** (Impact: 3.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`
* *Risk/State:* State Mutation `state_mutation: 9`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Test Assertions `test: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.982
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` pytest, pytest_codspeed, yarl._quoting
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `yarl-1.23.0/docs/Makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.649)
- **Top Global Matches:** file_cluster_2: 5.649, file_cluster_17: 7.416, file_cluster_15: 7.665
- **Magnitude:** 71.68 | **LOC:** 231 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (12.5%), Debt Markers (formerly Tech Debt) (12.1%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `help` **(I/O & Config Routines)** (Impact: 1.5)
  * `qthelp` **(I/O & Config Routines)** (Impact: 1.5)
  * `devhelp` **(I/O & Config Routines)** (Impact: 1.5)
  * `htmlhelp` **(I/O & Config Routines)** (Impact: 1.4)
  * `applehelp` **(I/O & Config Routines)** (Impact: 1.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Function Declarations `func_start: 29`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 29`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.982
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `yarl-1.23.0/tests/test_url_query.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.26)
- **Top Global Matches:** file_cluster_12: 7.26, file_cluster_13: 8.289, file_cluster_5: 8.607
- **Magnitude:** 68.1 | **LOC:** 245 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 7.982; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.5%), Connectivity (formerly Api Exposure) (9.2%), Complexity Load (formerly Cognitive Load) (9.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_query_from_empty_update_query` **(Defensive Guards)** (Impact: 4.5)
  * `test_query_separators_from_parsing` **(Defensive Guards)** (Impact: 2.4)
  * `test_query_separators_from_update_query` **(Defensive Guards)** (Impact: 2.4)
  * `test_query_separators_from_with_query` **(Annotated & Test Methods)** (Impact: 2.4)
  * `test_without_query_params` **(Generic / Templated Code)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 21`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Test Assertions `test: 29`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.982
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` collections.abc, multidict, pytest, urllib.parse, yarl
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `yarl-1.23.0/packaging/pep517_backend/_cython_configuration.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.409)
- **Top Global Matches:** file_cluster_5: 6.409, file_cluster_12: 8.59, file_cluster_7: 8.743
- **Magnitude:** 64.46 | **LOC:** 270 | **CtrlFlow:** 5.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 24.719; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (65.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (32.5%)
- **Documentation Coverage:** 55.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `patched_env` **(Many-Argument Workhorses)** (Impact: 15.5)
  * `_configure_cython_line_tracing` **(Stateful Encapsulated Methods)** (Impact: 4.1)
  * `make_cythonize_cli_args_from_config` **(Generic / Templated Code)** (Impact: 2.7)
  * `get_local_cython_config` **(I/O & Config Routines)** (Impact: 2.5)
    * *Intent:* """Grab optional build dependencies from pyproject.toml config. :returns: config section from ``pypr...
  * `get_local_cythonize_config` **(I/O & Config Routines)** (Impact: 2.5)
    * *Intent:* """Grab optional build dependencies from pyproject.toml config. :returns: config section from ``pypr...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 18`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 5`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 24.719
  * `Betweenness (structural):` 0.001569 | `Closeness (structural):` 0.052288
  * `Imports (Out-Degree: 2):` ._compat, ._transformers, __future__, collections.abc, contextlib, expandvars, os, pathlib...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `yarl-1.23.0/packaging/pep517_backend/_transformers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.379)
- **Top Global Matches:** file_cluster_5: 6.379, file_cluster_12: 8.388, file_cluster_7: 9.181
- **Magnitude:** 56.48 | **LOC:** 124 | **CtrlFlow:** 8.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 22.672; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (29.4%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_emit_opt_pairs` **(Stateful Encapsulated Methods)** (Impact: 6.3)
  * `sanitize_rst_roles` **(I/O & Config Routines)** (Impact: 5.3)
    * *Intent:* """Replace RST roles with inline highlighting."""
  * `get_enabled_cli_flags_from_config` **(Generic / Templated Code)** (Impact: 4.6)
  * `get_cli_kwargs_from_config` **(Generic / Templated Code)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 22.672
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.054466
  * `Imports (Out-Degree: 0):` __future__, collections.abc, itertools, re, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `yarl-1.23.0/tests/test_url_cmp_and_hash.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.821)
- **Top Global Matches:** file_cluster_15: 7.821, file_cluster_11: 7.945, file_cluster_13: 8.019
- **Magnitude:** 50.36 | **LOC:** 89 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 7.982; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (34.1%), Connectivity (formerly Api Exposure) (12.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_le_less` **(Defensive Guards)** (Impact: 1.2)
  * `test_le_eq` **(Defensive Guards)** (Impact: 1.2)
  * `test_le_not_implemented` **(Defensive Guards)** (Impact: 1.2)
  * `test_lt` **(Defensive Guards)** (Impact: 1.2)
  * `test_lt_not_implemented` **(Defensive Guards)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`
* *Risk/State:* State Mutation `state_mutation: 19`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Test Assertions `test: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.982
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` yarl
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `yarl-1.23.0/.github/actions/cache-keys/action.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 1.805)
- **Top Global Matches:** file_cluster_2: 1.805, file_cluster_17: 4.69, file_cluster_13: 5.592
- **Magnitude:** 45.78 | **LOC:** 48 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (2.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 1`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 3`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.982
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `yarl-1.23.0/yarl/_path.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.598)
- **Top Global Matches:** file_cluster_5: 8.598, file_cluster_12: 10.63, file_cluster_7: 11.2
- **Magnitude:** 37.8 | **LOC:** 42 | **CtrlFlow:** 35.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 34.318; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (38.2%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `normalize_path_segments` **(Generic / Templated Code)** (Impact: 9.6)
    * *Intent:* """Drop '.' and '..' from a sequence of str segments"""
  * `normalize_path` **(Compute Cores)** (Impact: 4.8)
    * *Intent:* # Drop '.' and '..' from str path prefix = "" if path and path[0] == "/": # preserve the "/" root el...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 34.318
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.16629
  * `Imports (Out-Degree: 0):` collections.abc, contextlib
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `yarl-1.23.0/yarl/_quoters.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 5.954)
- **Top Global Matches:** file_cluster_9: 5.954, file_cluster_15: 12.197, file_cluster_16: 12.461
- **Magnitude:** 35.1 | **LOC:** 33 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 108.266; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (49.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `human_quote` **(Compute Cores)** (Impact: 12.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 108.266
  * `Betweenness (structural):` 0.016471 | `Closeness (structural):` 0.181498
  * `Imports (Out-Degree: 1):` ._quoting, urllib.parse
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `yarl-1.23.0/tests/test_pydantic.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.939)
- **Top Global Matches:** file_cluster_11: 6.939, file_cluster_13: 8.066, file_cluster_15: 8.259
- **Magnitude:** 31.76 | **LOC:** 65 | **CtrlFlow:** 4.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 7.982; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.8%), Complexity Load (formerly Cognitive Load) (21.5%), Connectivity (formerly Api Exposure) (9.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_get_schema` **(Interface Declarations)** (Impact: 1.4)
  * `test_json_roundtrip_json` **(Defensive Guards)** (Impact: 1.4)
  * `test_dump` **(Defensive Guards)** (Impact: 1.3)
  * `test_validate_valid` **(Defensive Guards)** (Impact: 1.3)
  * `test_fake_cover` **(Interface Declarations)** (Impact: 1.3)
    * *Intent:* # The test exists only for getting ocverage for __get_pydantic_core_schema__, # otherwise a call of ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 14`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Test Assertions `test: 9`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.982
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` pydantic, pytest, typing, yarl
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `yarl-1.23.0/tests/test_cache.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.67)
- **Top Global Matches:** file_cluster_11: 5.67, file_cluster_15: 7.63, file_cluster_2: 7.722
- **Magnitude:** 27.46 | **LOC:** 102 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 7.982; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (35.6%), Connectivity (formerly Api Exposure) (9.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_cache_configure_waring` **(I/O & Config Routines)** (Impact: 2.0)
  * `test_cache_configure_None_including_deprecated` **(Defensive Guards)** (Impact: 1.9)
  * `test_cache_configure_None_only_deprecated` **(Interface Declarations)** (Impact: 1.6)
  * `test_cache_info` **(Interface Declarations)** (Impact: 1.4)
  * `test_cache_configure_explicit` **(Defensive Guards)** (Impact: 1.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Test Assertions `test: 13`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.982
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` pytest, yarl
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `yarl-1.23.0/yarl/_quoting.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 5.025)
- **Top Global Matches:** file_cluster_7: 5.025, file_cluster_12: 7.85, file_cluster_5: 8.749
- **Magnitude:** 25.28 | **LOC:** 20 | **CtrlFlow:** 28.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 109.053; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Guard Balance (formerly Safety Score) (55.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (22.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 109.053
  * `Betweenness (structural):` 0.015294 | `Closeness (structural):` 0.147467
  * `Imports (Out-Degree: 2):` ._quoting_c, ._quoting_py, os, sys, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `yarl-1.23.0/tests/test_url.py` (PYTHON) | Magnitude: 1118.8 | Delta: **0.229** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1395), Structural Keywords (return/def/void/export) (structural_boundaries: 836), Defensive Checks (assert/try/guards) (safety: 481), Variable Declarations (core_var_decl: 461)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `yarl-1.23.0/tests/test_pickle.py` (PYTHON) | Magnitude: 25.22 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Defensive Checks (assert/try/guards) (safety: 16), State Mutation (state_mutation: 14)
- `yarl-1.23.0/tests/test_url_cmp_and_hash.py` (PYTHON) | Magnitude: 50.36 | Delta: **0.124** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 30), State Mutation (state_mutation: 19), Variable Declarations (core_var_decl: 19)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `yarl-1.23.0/tests/test_url_benchmarks.py` (PYTHON) | Magnitude: 725.94 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 452), Structural Keywords (return/def/void/export) (structural_boundaries: 186), Calls & Signatures With Arguments (args: 180), Function Declarations (func_start: 180)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `yarl-1.23.0/yarl/_url.py` -> **Severity: 3.275** (Bridge: 0.0327 * Flux: 100.0%)
- `yarl-1.23.0/yarl/_quoters.py` -> **Severity: 1.647** (Bridge: 0.0165 * Flux: 99.9999%)
- `yarl-1.23.0/yarl/_quoting.py` -> **Severity: 1.517** (Bridge: 0.0153 * Flux: 99.1837%)
- `yarl-1.23.0/yarl/__init__.py` -> **Severity: 0.371** (Bridge: 0.012 * Flux: 31.0026%)
- `yarl-1.23.0/packaging/pep517_backend/_cython_configuration.py` -> **Severity: 0.157** (Bridge: 0.0016 * Flux: 99.9835%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `yarl-1.23.0/yarl/_url.py` -> **Severity: 17.985** (Embedded: 0.2283 * Error Risk: 78.7667%)
- `yarl-1.23.0/yarl/_parse.py` -> **Severity: 12.843** (Embedded: 0.1539 * Error Risk: 83.4648%)
- `yarl-1.23.0/yarl/__init__.py` -> **Severity: 12.134** (Embedded: 0.2359 * Error Risk: 51.4282%)
- `yarl-1.23.0/yarl/_quoters.py` -> **Severity: 11.695** (Embedded: 0.1815 * Error Risk: 64.4348%)
- `yarl-1.23.0/yarl/_query.py` -> **Severity: 11.132** (Embedded: 0.177 * Error Risk: 62.9087%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `yarl-1.23.0/yarl/_quoters.py` -> **Severity: 10826.6** (Blast Radius: 108.266 * Doc Risk: 100.0%)
- `yarl-1.23.0/yarl/_quoting_py.py` -> **Severity: 5658.5** (Blast Radius: 56.585 * Doc Risk: 100.0%)
- `yarl-1.23.0/yarl/_url.py` -> **Severity: 3935.568** (Blast Radius: 91.994 * Doc Risk: 42.7807%)
- `yarl-1.23.0/yarl/_query.py` -> **Severity: 3372.0** (Blast Radius: 67.44 * Doc Risk: 50.0%)
- `yarl-1.23.0/yarl/_parse.py` -> **Severity: 1752.037** (Blast Radius: 27.532 * Doc Risk: 63.6364%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2003 call pairs -- scoped 56.2%, unique 0.0%, ambiguous 1.0%, external 42.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 2003 | 56.2% | 0.0% | 1.0% | 42.8% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 28 source files by call graph, 0 headers by include count, 24 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `yarl-1.23.0/yarl/_url.py` | 19 | 632 | 664 |
| `yarl-1.23.0/packaging/pep517_backend/_cython_configuration.py` | 2 | 2 | 4 |
| `yarl-1.23.0/packaging/pep517_backend/_transformers.py` | 2 | 2 | 2 |
| `yarl-1.23.0/yarl/_path.py` | 2 | 6 | 101 |
| `yarl-1.23.0/packaging/pep517_backend/_compat.py` | 1 | 1 | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 13 | 13 | 0 |
| multidict | 4 | 4 | 0 |
| pydantic | 2 | 3 | 0 |
| pytest_codspeed | 2 | 2 | 0 |
| setuptools | 2 | 2 | 0 |
| expandvars | 1 | 1 | 0 |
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
