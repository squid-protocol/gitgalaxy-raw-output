# ARCHITECTURAL_BRIEF: secretstorage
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
- **Scope:** 22 analyzed artifact(s), 764 LOC.
- **Load-bearing artifact:** `secretstorage-3.5.0/secretstorage/__init__.py` -- 7 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `secretstorage-3.5.0/secretstorage/util.py` -- pulls in 9 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `secretstorage-3.5.0/secretstorage/collection.py` at magnitude 161.56 (structural weight, not risk).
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
| Total Artifacts | 35 |
| Analyzed Artifacts (Scanned) | 22 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 13 |
| Total LOC | 764 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 62.9% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.0651 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1949 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.4627 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 16 | 764 | 72.7% |
| PLAINTEXT | 6 | 0 | 27.3% |

## 4.1 SOURCE ENCODINGS
All 22 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 36%, Parameter Forwarders Files 27%, Declarative / Non-Code 23%, Large Core Modules (3) 14%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 16 | 72.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 6 | 27.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 13*

**Composition by Extension & Reason:**
- `.rst`: 7x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 2x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 41.2 | 11.1 | 2.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 65.8 | 47.5 | 51.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 18.2 | 1.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 6.0 | 1.1 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 65.5 | 24.0 | 10.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 43.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 23.1 | 1.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 46.5 | 31.9 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 11 | 4 | 2 | `secretstorage-3.5.0/secretstorage/item.py` |
| cleanup | 9 | 7 | 1 | `secretstorage-3.5.0/tests/test_collection.py` |
| guards | 45 | 6 | 11 | `secretstorage-3.5.0/secretstorage/util.py` |
| danger | 33 | 6 | 4 | `secretstorage-3.5.0/secretstorage/util.py` |
| concurrency | 9 | 1 | 0 | `secretstorage-3.5.0/secretstorage/collection.py` |
| connectivity | 101 | 11 | 16 | `secretstorage-3.5.0/secretstorage/collection.py` |
| io | 1 | 1 | 0 | `secretstorage-3.5.0/tests/run_tests.py` |
| crypto | 6 | 3 | 2 | `secretstorage-3.5.0/secretstorage/dhcrypto.py` |
| ipc | 3 | 1 | 0 | `secretstorage-3.5.0/tests/run_tests.py` |
| time | 2 | 1 | 0 | `secretstorage-3.5.0/tests/test_item.py` |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 0 | 0 | 0 | - |
| tests | 86 | 6 | 10 | `secretstorage-3.5.0/tests/test_item.py` |
| docs | 54 | 10 | 7 | `secretstorage-3.5.0/secretstorage/collection.py` |
| debt | 4 | 3 | 1 | `secretstorage-3.5.0/tests/run_tests.py` |
| mutation | 353 | 14 | 40 | `secretstorage-3.5.0/secretstorage/util.py` |
| dead_code | 34 | 6 | 5 | `secretstorage-3.5.0/tests/test_item.py` |
| credential | 0 | 0 | 0 | - |
| threat | 5 | 3 | 1 | `secretstorage-3.5.0/secretstorage/collection.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `secretstorage-3.5.0/tests/run_tests.py` (Hits: 1)
- `secretstorage-3.5.0/MANIFEST.in` (Hits: 0)
- `secretstorage-3.5.0/SecretStorage.egg-info/SOURCES.txt` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`secretstorage-3.5.0/secretstorage/__init__.py`) — 7 inbound connections
2. **collection.py** (`secretstorage-3.5.0/secretstorage/collection.py`) — 7 inbound connections
3. **exceptions.py** (`secretstorage-3.5.0/secretstorage/exceptions.py`) — 7 inbound connections
4. **item.py** (`secretstorage-3.5.0/secretstorage/item.py`) — 6 inbound connections
5. **util.py** (`secretstorage-3.5.0/secretstorage/util.py`) — 5 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **util.py** (`secretstorage-3.5.0/secretstorage/util.py`) — 9 outbound dependencies
2. **collection.py** (`secretstorage-3.5.0/secretstorage/collection.py`) — 7 outbound dependencies
3. **item.py** (`secretstorage-3.5.0/secretstorage/item.py`) — 7 outbound dependencies
4. **__init__.py** (`secretstorage-3.5.0/secretstorage/__init__.py`) — 6 outbound dependencies
5. **run_tests.py** (`secretstorage-3.5.0/tests/run_tests.py`) — 5 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `create_item` **(Many-Argument Workhorses)** (@ `secretstorage-3.5.0/secretstorage/collection.py`) -> Impact: **12.2** | LOC: 32
- `create_collection` **(Many-Argument Workhorses)** (@ `secretstorage-3.5.0/secretstorage/collection.py`) -> Impact: **10.0** | LOC: 22
- `send_and_get_reply` **(Defensive Guards)** (@ `secretstorage-3.5.0/secretstorage/util.py`) -> Impact: **9.7** | LOC: 20
- `format_secret` **(Defensive Guards)** (@ `secretstorage-3.5.0/secretstorage/util.py`) -> Impact: **9.2** | LOC: 25
- `open_session` **(Defensive Guards)** (@ `secretstorage-3.5.0/secretstorage/util.py`) -> Impact: **5.4** | LOC: 24
  * *Intent:* """Returns a new Secret Service session."""
- `get_any_collection` **(Defensive Guards)** (@ `secretstorage-3.5.0/secretstorage/collection.py`) -> Impact: **5.3** | LOC: 21
  * *Intent:* """Returns any collection, in the following order of preference: - The default collection; - The "session" collection (usually temporary); - The first...
- `unlock_objects` **(Many-Argument Workhorses)** (@ `secretstorage-3.5.0/secretstorage/util.py`) -> Impact: **5.2** | LOC: 25
- `get_secret` **(Type Conversions)** (@ `secretstorage-3.5.0/secretstorage/item.py`) -> Impact: **5.0** | LOC: 16
  * *Intent:* """Returns item secret (bytestring)."""
- `test_attributes` **(Compute Cores)** (@ `secretstorage-3.5.0/tests/test_item.py`) -> Impact: **4.7** | LOC: 9
- `delete` **(Compute Cores)** (@ `secretstorage-3.5.0/secretstorage/collection.py`) -> Impact: **4.6** | LOC: 8
  * *Intent:* """Deletes the collection and all items inside it."""

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Type Conversions**: cast- and conversion-heavy function

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `secretstorage-3.5.0/secretstorage` | 7 | 459.06 | 15.4% | 2.61% |
| `secretstorage-3.5.0/tests` | 8 | 224.7 | 8.82% | 0.0% |
| `secretstorage-3.5.0/docs` | 1 | 29.54 | 0.0% | 0.0% |
| `secretstorage-3.5.0` | 2 | 6.08 | 0.0% | 0.0% |
| `secretstorage-3.5.0/SecretStorage.egg-info` | 4 | 4.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `secretstorage-3.5.0/secretstorage/dhcrypto.py` -> **18.2426%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `secretstorage-3.5.0/secretstorage/collection.py` -> **100.0%** Exposure
- `secretstorage-3.5.0/secretstorage/item.py` -> **100.0%** Exposure
- `secretstorage-3.5.0/secretstorage/util.py` -> **99.9995%** Exposure
- `secretstorage-3.5.0/docs/conf.py` -> **99.9849%** Exposure
- `secretstorage-3.5.0/secretstorage/defines.py` -> **99.9254%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `secretstorage-3.5.0/tests/test_item.py` -> **14** Orphaned Functions | **0** Duplicates
- `secretstorage-3.5.0/tests/test_collection.py` -> **10** Orphaned Functions | **0** Duplicates
- `secretstorage-3.5.0/tests/test_exceptions.py` -> **5** Orphaned Functions | **0** Duplicates
- `secretstorage-3.5.0/tests/test_unlocking.py` -> **3** Orphaned Functions | **0** Duplicates
- `secretstorage-3.5.0/tests/test_context_manager.py` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `59` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `secretstorage-3.5.0/secretstorage/collection.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.04)
- **Top Global Matches:** file_cluster_12: 7.04, file_cluster_5: 7.992, file_cluster_0: 8.048
- **Magnitude:** 161.56 | **LOC:** 245 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **7**; blast radius 84.384; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.8%), Connectivity (formerly Api Exposure) (63.1%)
- **Documentation Coverage:** 38.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_item` **(Many-Argument Workhorses)** (Impact: 12.2)
  * `create_collection` **(Many-Argument Workhorses)** (Impact: 10.0)
  * `get_any_collection` **(Defensive Guards)** (Impact: 5.3)
    * *Intent:* """Returns any collection, in the following order of preference: - The default collection; - The "se...
  * `delete` **(Compute Cores)** (Impact: 4.6)
    * *Intent:* """Deletes the collection and all items inside it."""
  * `get_collection_by_alias` **(Parameter Forwarders)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 71
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 31`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 84.384
  * `Betweenness (structural):` 0.027778 | `Closeness (structural):` 0.338624
  * `Imports (Out-Degree: 5):` collections.abc, jeepney.io.blocking, secretstorage.defines, secretstorage.dhcrypto, secretstorage.exceptions, secretstorage.item, secretstorage.util
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `secretstorage-3.5.0/secretstorage/util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.899)
- **Top Global Matches:** file_cluster_12: 6.899, file_cluster_5: 7.783, file_cluster_7: 7.961
- **Magnitude:** 116.68 | **LOC:** 228 | **CtrlFlow:** 6.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **9**; blast radius 85.628; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.8%), Connectivity (formerly Api Exposure) (56.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `send_and_get_reply` **(Defensive Guards)** (Impact: 9.7)
  * `format_secret` **(Defensive Guards)** (Impact: 9.2)
  * `open_session` **(Defensive Guards)** (Impact: 5.4)
    * *Intent:* """Returns a new Secret Service session."""
  * `unlock_objects` **(Many-Argument Workhorses)** (Impact: 5.2)
  * `exec_prompt` **(Many-Argument Workhorses)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 36`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 85.628
  * `Betweenness (structural):` 0.007143 | `Closeness (structural):` 0.31746
  * `Imports (Out-Degree: 3):` cryptography.hazmat.backends, cryptography.hazmat.primitives.ciphers, jeepney, jeepney.io.blocking, os, secretstorage.defines, secretstorage.dhcrypto, secretstorage.exceptions...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `secretstorage-3.5.0/secretstorage/item.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.792)
- **Top Global Matches:** file_cluster_15: 6.792, file_cluster_0: 7.975, file_cluster_16: 8.393
- **Magnitude:** 101.08 | **LOC:** 160 | **CtrlFlow:** 7.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **7**; blast radius 82.511; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (65.5%), Guard Balance (formerly Safety Score) (57.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_secret` **(Type Conversions)** (Impact: 5.0)
    * *Intent:* """Returns item secret (bytestring)."""
  * `delete` **(Compute Cores)** (Impact: 4.6)
    * *Intent:* """Deletes the item."""
  * `set_secret` **(Parameter Forwarders)** (Impact: 4.5)
  * `get_secret_content_type` **(Type Conversions)** (Impact: 3.2)
    * *Intent:* """Returns content type of item secret (string)."""
  * `ensure_not_locked` **(Parameter Forwarders)** (Impact: 3.1)
    * *Intent:* """If collection is locked, raises :exc:`~secretstorage.exceptions.LockedException`."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 23`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 82.511
  * `Betweenness (structural):` 0.015873 | `Closeness (structural):` 0.321429
  * `Imports (Out-Degree: 4):` cryptography.hazmat.backends, cryptography.hazmat.primitives.ciphers, jeepney.io.blocking, secretstorage.defines, secretstorage.dhcrypto, secretstorage.exceptions, secretstorage.util
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `secretstorage-3.5.0/tests/test_item.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.232)
- **Top Global Matches:** file_cluster_12: 7.232, file_cluster_7: 8.997, file_cluster_15: 9.519
- **Magnitude:** 60.58 | **LOC:** 106 | **CtrlFlow:** 2.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 25.44; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.6%), Complexity Load (formerly Cognitive Load) (21.7%), Connectivity (formerly Api Exposure) (11.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_attributes` **(Compute Cores)** (Impact: 4.7)
  * `setUp` **(Parameter Forwarders)** (Impact: 1.9)
  * `test_secret_wrong_type` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* # string passwords are encoded as bytes self.item.set_secret('test тест') # type: ignore self.assert...
  * `test_searchable` **(Annotated & Test Methods)** (Impact: 1.7)
  * `test_secret` **(Annotated & Test Methods)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 14`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 34`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 25.44
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` secretstorage, time, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `secretstorage-3.5.0/tests/test_collection.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.862)
- **Top Global Matches:** file_cluster_15: 6.862, file_cluster_13: 7.506, file_cluster_11: 8.137
- **Magnitude:** 56.78 | **LOC:** 101 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 25.44; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.0%), Complexity Load (formerly Cognitive Load) (15.9%), Connectivity (formerly Api Exposure) (12.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_all_items` **(Parameter Forwarders)** (Impact: 3.0)
  * `test_deleting_prompt` **(Defensive Guards)** (Impact: 1.8)
  * `test_deleting_item_prompt` **(Defensive Guards)** (Impact: 1.8)
  * `test_label` **(Annotated & Test Methods)** (Impact: 1.7)
  * `test_repr` **(Parameter Forwarders)** (Impact: 1.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 15`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Test Assertions `test: 20`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 25.44
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` secretstorage, secretstorage.exceptions, secretstorage.util, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `secretstorage-3.5.0/tests/run_tests.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.686)
- **Top Global Matches:** file_cluster_7: 7.686, file_cluster_12: 8.208, file_cluster_5: 10.226
- **Magnitude:** 41.54 | **LOC:** 32 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 25.44; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (65.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (29.0%), Dead Code Surface (formerly Dead Code) (23.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 8 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 10`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 1`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 25.44
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` os.path, secretstorage, subprocess, sys, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `secretstorage-3.5.0/docs/conf.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.52)
- **Top Global Matches:** file_cluster_2: 2.52, file_cluster_17: 4.784, file_cluster_13: 5.726
- **Magnitude:** 29.54 | **LOC:** 71 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 25.44; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (59.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* State Mutation `state_mutation: 14`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 25.44
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` os, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `secretstorage-3.5.0/secretstorage/defines.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.692)
- **Top Global Matches:** file_cluster_2: 2.692, file_cluster_17: 5.391, file_cluster_13: 6.479
- **Magnitude:** 27.24 | **LOC:** 22 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 81.579; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (58.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* State Mutation `state_mutation: 12`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 81.579
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.288095
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `secretstorage-3.5.0/secretstorage/dhcrypto.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.78)
- **Top Global Matches:** file_cluster_15: 5.78, file_cluster_2: 6.403, file_cluster_11: 7.028
- **Magnitude:** 18.62 | **LOC:** 51 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 81.579; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Guard Balance (formerly Safety Score) (57.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (44.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_server_public_key` **(Parameter Forwarders)** (Impact: 2.2)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 11`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 81.579
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.288095
  * `Imports (Out-Degree: 0):` hashlib, hmac, os
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `secretstorage-3.5.0/tests/cleanup_test_items.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.11)
- **Top Global Matches:** file_cluster_2: 5.11, file_cluster_17: 6.005, file_cluster_13: 6.496
- **Magnitude:** 18.2 | **LOC:** 15 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 25.44; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (4.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 25.44
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` contextlib, secretstorage
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `secretstorage-3.5.0/secretstorage/exceptions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.734)
- **Top Global Matches:** file_cluster_2: 4.734, file_cluster_17: 5.434, file_cluster_13: 6.013
- **Magnitude:** 17.6 | **LOC:** 51 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); blast radius 115.295; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (64.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 5`
* *Defense:* Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 115.295
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.384127
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `secretstorage-3.5.0/tests/test_exceptions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.815)
- **Top Global Matches:** file_cluster_15: 6.815, file_cluster_11: 7.757, file_cluster_13: 8.051
- **Magnitude:** 17.58 | **LOC:** 41 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 25.44; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.3%), Connectivity (formerly Api Exposure) (9.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_double_deleting` **(Parameter Forwarders)** (Impact: 1.7)
  * `test_non_existing_collection` **(Parameter Forwarders)** (Impact: 1.7)
  * `setUp` **(Parameter Forwarders)** (Impact: 1.6)
  * `test_non_existing_item` **(Parameter Forwarders)** (Impact: 1.6)
  * `tearDown` **(Parameter Forwarders)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 8`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 25.44
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` secretstorage, secretstorage.exceptions, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `secretstorage-3.5.0/secretstorage/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.5)
- **Top Global Matches:** file_cluster_12: 6.5, file_cluster_15: 8.019, file_cluster_7: 8.859
- **Magnitude:** 16.28 | **LOC:** 104 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **6**; blast radius 87.429; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (88.5%), Guard Balance (formerly Safety Score) (51.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (42.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_service_availability` **(Parameter Forwarders)** (Impact: 3.3)
    * *Intent:* """Returns True if the Secret Service daemon is either running or available for activation via D-Bus...
  * `dbus_init` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Returns a new connection to the session bus, instance of jeepney's :class:`DBusConnection` class....
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 87.429
  * `Betweenness (structural):` 0.023016 | `Closeness (structural):` 0.333333
  * `Imports (Out-Degree: 4):` jeepney.bus_messages, jeepney.io.blocking, secretstorage.collection, secretstorage.exceptions, secretstorage.item, secretstorage.util
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `secretstorage-3.5.0/tests/test_unlocking.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.132)
- **Top Global Matches:** file_cluster_13: 7.132, file_cluster_15: 7.89, file_cluster_11: 8.526
- **Magnitude:** 13.46 | **LOC:** 33 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 25.44; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.7%), Connectivity (formerly Api Exposure) (8.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_lock_unlock` **(Annotated & Test Methods)** (Impact: 1.9)
  * `setUp` **(Parameter Forwarders)** (Impact: 1.6)
  * `tearDown` **(Parameter Forwarders)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 10`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 25.44
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` secretstorage, secretstorage.exceptions, secretstorage.util, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `secretstorage-3.5.0/tests/__init__.py` (PYTHON | Tier 1.5)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 25.44
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `secretstorage-3.5.0/tests/test_context_manager.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.275)
- **Top Global Matches:** file_cluster_13: 7.275, file_cluster_2: 8.178, file_cluster_11: 8.311
- **Magnitude:** 6.04 | **LOC:** 26 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 25.44; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.0%), Connectivity (formerly Api Exposure) (5.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_closing_context_manager` **(Annotated & Test Methods)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 25.44
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` contextlib, secretstorage, secretstorage.collection, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `secretstorage-3.5.0/changelog` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 5.08 | **LOC:** 254 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 25.44
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `secretstorage-3.5.0/MANIFEST.in` (PLAINTEXT | Tier 2)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 7 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 25.44
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `secretstorage-3.5.0/SecretStorage.egg-info/SOURCES.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 33 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 25.44
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `secretstorage-3.5.0/SecretStorage.egg-info/dependency_links.txt` (PLAINTEXT | Tier 1)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 25.44
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `secretstorage-3.5.0/SecretStorage.egg-info/requires.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 3 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 25.44
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `secretstorage-3.5.0/SecretStorage.egg-info/top_level.txt` (PLAINTEXT | Tier 1)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 25.44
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

- `secretstorage-3.5.0/secretstorage/collection.py` -> **Severity: 2.778** (Bridge: 0.0278 * Flux: 100.0%)
- `secretstorage-3.5.0/secretstorage/__init__.py` -> **Severity: 2.038** (Bridge: 0.023 * Flux: 88.5385%)
- `secretstorage-3.5.0/secretstorage/item.py` -> **Severity: 1.587** (Bridge: 0.0159 * Flux: 100.0%)
- `secretstorage-3.5.0/secretstorage/util.py` -> **Severity: 0.714** (Bridge: 0.0071 * Flux: 99.9995%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `secretstorage-3.5.0/secretstorage/collection.py` -> **Severity: 22.288** (Embedded: 0.3386 * Error Risk: 65.8185%)
- `secretstorage-3.5.0/secretstorage/util.py` -> **Severity: 20.57** (Embedded: 0.3175 * Error Risk: 64.7954%)
- `secretstorage-3.5.0/secretstorage/item.py` -> **Severity: 18.414** (Embedded: 0.3214 * Error Risk: 57.2872%)
- `secretstorage-3.5.0/secretstorage/__init__.py` -> **Severity: 17.207** (Embedded: 0.3333 * Error Risk: 51.6211%)
- `secretstorage-3.5.0/secretstorage/defines.py` -> **Severity: 16.85** (Embedded: 0.2881 * Error Risk: 58.4884%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `secretstorage-3.5.0/secretstorage/dhcrypto.py` -> **Severity: 8157.9** (Blast Radius: 81.579 * Doc Risk: 100.0%)
- `secretstorage-3.5.0/secretstorage/util.py` -> **Severity: 6850.24** (Blast Radius: 85.628 * Doc Risk: 80.0%)
- `secretstorage-3.5.0/secretstorage/collection.py` -> **Severity: 3281.601** (Blast Radius: 84.384 * Doc Risk: 38.8889%)
- `secretstorage-3.5.0/tests/test_collection.py` -> **Severity: 2544.0** (Blast Radius: 25.44 * Doc Risk: 100.0%)
- `secretstorage-3.5.0/tests/test_context_manager.py` -> **Severity: 2544.0** (Blast Radius: 25.44 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 285 call pairs -- scoped 55.1%, unique 0.0%, ambiguous 0.0%, external 44.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 285 | 55.1% | 0.0% | 0.0% | 44.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 10 source files by call graph, 0 headers by include count, 12 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `secretstorage-3.5.0/secretstorage/__init__.py` | 6 | 6 | 0 |
| `secretstorage-3.5.0/secretstorage/collection.py` | 6 | 16 | 9 |
| `secretstorage-3.5.0/secretstorage/item.py` | 3 (+2 possible) | 11 | 7 |
| `secretstorage-3.5.0/secretstorage/util.py` | 3 | 28 | 57 |
| `secretstorage-3.5.0/secretstorage/dhcrypto.py` | 1 | 1 | 5 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| jeepney | 4 | 6 | 0 |
| cryptography | 2 | 4 | 0 |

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
