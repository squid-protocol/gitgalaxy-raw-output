# ARCHITECTURAL_BRIEF: keyring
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
- **Scope:** 56 analyzed artifact(s), 2067 LOC.
- **Load-bearing artifact:** `keyring-25.7.0/keyring/backend.py` -- 12 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `keyring-25.7.0/keyring/backend.py` -- pulls in 16 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `keyring-25.7.0/keyring/backend.py` at magnitude 123.78 (structural weight, not risk).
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
| Total Artifacts | 76 |
| Analyzed Artifacts (Scanned) | 56 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 20 |
| Total LOC | 2067 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 73.7% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.416 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.1731 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.9091 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 7 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 44 | 1934 | 78.6% |
| PLAINTEXT | 5 | 0 | 8.9% |
| YAML | 3 | 116 | 5.4% |
| MARKDOWN | 2 | 0 | 3.6% |
| SHELL | 2 | 17 | 3.6% |

## 4.1 SOURCE ENCODINGS
All 56 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 34%, Parameter Forwarders Files 27%, Large Core Modules (2) 14%, Declarative / Non-Code 9%, Large Core Modules (3) 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 49 | 87.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 7 | 12.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 20*

**Composition by Extension & Reason:**
- `no_extension`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable)
- `.rst`: 4x Excluded (Unsupported Extension: '.rst')
- `.ini`: 3x Excluded (Unsupported Extension: '.ini')
- `.toml`: 3x Excluded (Unsupported Extension: '.toml')
- `.yaml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 78.3 | 12.8 | 6.4 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 74.4 | 44.9 | 51.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.4 | 16.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 7.9 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 86.4 | 18.9 | 8.7 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 99.6 | 2.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 41.0 | 16.8 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 53.9 | 62.5 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 27 | 11 | 2 | `keyring-25.7.0/keyring/backend.py` |
| cleanup | 21 | 11 | 1 | `keyring-25.7.0/keyring/backends/SecretService.py` |
| guards | 175 | 31 | 9 | `keyring-25.7.0/keyring/testing/backend.py` |
| danger | 103 | 25 | 8 | `keyring-25.7.0/keyring/backends/libsecret.py` |
| concurrency | 6 | 4 | 0 | `keyring-25.7.0/tests/test_cli.py` |
| connectivity | 252 | 37 | 11 | `keyring-25.7.0/keyring/backend.py` |
| io | 27 | 10 | 3 | `keyring-25.7.0/tests/test_cli.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 5 | 2 | 0 | `keyring-25.7.0/tests/test_integration.py` |
| time | 0 | 0 | 0 | - |
| serialization | 1 | 1 | 0 | `keyring-25.7.0/keyring/cli.py` |
| regex | 0 | 0 | 0 | - |
| events | 6 | 5 | 0 | `keyring-25.7.0/keyring/backend.py` |
| tests | 84 | 14 | 5 | `keyring-25.7.0/keyring/testing/backend.py` |
| docs | 111 | 33 | 5 | `keyring-25.7.0/keyring/backend.py` |
| debt | 18 | 9 | 1 | `keyring-25.7.0/keyring/cli.py` |
| mutation | 763 | 43 | 45 | `keyring-25.7.0/keyring/backends/macOS/api.py` |
| dead_code | 70 | 23 | 5 | `keyring-25.7.0/keyring/cli.py` |
| credential | 0 | 0 | 0 | - |
| threat | 1 | 1 | 0 | `keyring-25.7.0/tests/backends/test_SecretService.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.5**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `keyring-25.7.0/tests/test_cli.py` (Hits: 5)
- `keyring-25.7.0/keyring/cli.py` (Hits: 4)
- `keyring-25.7.0/keyring/core.py` (Hits: 4)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **backend.py** (`keyring-25.7.0/keyring/backend.py`) — 12 inbound connections
2. **errors.py** (`keyring-25.7.0/keyring/errors.py`) — 10 inbound connections
3. **__init__.py** (`keyring-25.7.0/keyring/compat/__init__.py`) — 9 inbound connections
4. **credentials.py** (`keyring-25.7.0/keyring/credentials.py`) — 8 inbound connections
5. **core.py** (`keyring-25.7.0/keyring/core.py`) — 5 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **backend.py** (`keyring-25.7.0/keyring/backend.py`) — 16 outbound dependencies
2. **cli.py** (`keyring-25.7.0/keyring/cli.py`) — 15 outbound dependencies
3. **Windows.py** (`keyring-25.7.0/keyring/backends/Windows.py`) — 10 outbound dependencies
4. **core.py** (`keyring-25.7.0/keyring/core.py`) — 10 outbound dependencies
5. **SecretService.py** (`keyring-25.7.0/keyring/backends/SecretService.py`) — 9 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `NoNoneDictMutator` **(Compute Cores)** (@ `keyring-25.7.0/keyring/testing/util.py`) -> Impact: **16.6** | LOC: 20
  * *Intent:* """Helper context manager to make and unmake changes to a dict. A None is not a valid value for the destination, and so means that the associated name...
- `raise_for_status` **(Compute Cores)** (@ `keyring-25.7.0/keyring/backends/macOS/api.py`) -> Impact: **11.1** | LOC: 14
- `delete_password` **(Compute Cores)** (@ `keyring-25.7.0/keyring/backends/Windows.py`) -> Impact: **10.5** | LOC: 10
- `_migrate` **(Stateful Encapsulated Methods)** (@ `keyring-25.7.0/keyring/backends/kwallet.py`) -> Impact: **9.9** | LOC: 24
- `set_password` **(Defensive Guards)** (@ `keyring-25.7.0/keyring/backends/libsecret.py`) -> Impact: **9.8** | LOC: 18
  * *Intent:* """Set password for the username of the service"""
- `run` **(Compute Cores)** (@ `keyring-25.7.0/keyring/cli.py`) -> Impact: **9.7** | LOC: 21
- `get_credential` **(Defensive Guards)** (@ `keyring-25.7.0/keyring/backends/libsecret.py`) -> Impact: **9.4** | LOC: 29
  * *Intent:* """Get the first username and password for a service. Return a Credential instance The username can be omitted, but if there is one, it will use get_p...
- `delete_password` **(Defensive Guards)** (@ `keyring-25.7.0/keyring/backends/libsecret.py`) -> Impact: **9.2** | LOC: 24
  * *Intent:* """Delete the stored password (only the first one)"""
- `get_credential` **(Type Conversions)** (@ `keyring-25.7.0/keyring/backends/kwallet.py`) -> Impact: **9.0** | LOC: 20
  * *Intent:* """Gets the first username and password for a service. Returns a Credential instance The username can be omitted, but if there is one, it will forward...
- `get_password` **(Defensive Guards)** (@ `keyring-25.7.0/keyring/backends/libsecret.py`) -> Impact: **9.0** | LOC: 20
  * *Intent:* """Get password of the username for the service"""

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Stateful Encapsulated Methods**: n/a
  * **Type Conversions**: cast- and conversion-heavy function

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `keyring-25.7.0/keyring` | 12 | 508.38 | 18.97% | 26.73% |
| `keyring-25.7.0/keyring/backends` | 8 | 501.28 | 19.99% | 37.7% |
| `keyring-25.7.0/keyring/testing` | 3 | 201.76 | 15.38% | 0.0% |
| `keyring-25.7.0/keyring/backends/macOS` | 2 | 146.52 | 45.99% | 49.72% |
| `keyring-25.7.0/tests/backends` | 6 | 124.26 | 3.91% | 0.0% |
| `keyring-25.7.0/tests` | 6 | 112.24 | 0.0% | 0.0% |
| `keyring-25.7.0/keyring/compat` | 3 | 79.02 | 14.23% | 0.0% |
| `keyring-25.7.0` | 4 | 42.24 | 1.6% | 0.0% |
| `keyring-25.7.0/docs` | 1 | 28.84 | 0.0% | 0.0% |
| `keyring-25.7.0/keyring/util` | 2 | 21.62 | 9.22% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `keyring-25.7.0/keyring/backends/macOS/__init__.py` -> **99.4472%** Exposure
- `keyring-25.7.0/.github/workflows/main.yml` -> **98.7639%** Exposure
- `keyring-25.7.0/keyring/http.py` -> **97.0688%** Exposure
- `keyring-25.7.0/keyring/backends/SecretService.py` -> **95.7628%** Exposure
- `keyring-25.7.0/keyring/cli.py` -> **91.5138%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `keyring-25.7.0/keyring/backends/Windows.py` -> **100.0%** Exposure
- `keyring-25.7.0/keyring/backends/kwallet.py` -> **100.0%** Exposure
- `keyring-25.7.0/keyring/util/platform_.py` -> **100.0%** Exposure
- `keyring-25.7.0/keyring/backends/macOS/api.py` -> **99.9992%** Exposure
- `keyring-25.7.0/keyring/backends/SecretService.py` -> **99.999%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `keyring-25.7.0/keyring/cli.py` -> **8** Orphaned Functions | **0** Duplicates
- `keyring-25.7.0/tests/test_cli.py` -> **7** Orphaned Functions | **0** Duplicates
- `keyring-25.7.0/keyring/backends/SecretService.py` -> **5** Orphaned Functions | **0** Duplicates
- `keyring-25.7.0/keyring/backends/kwallet.py` -> **5** Orphaned Functions | **0** Duplicates
- `keyring-25.7.0/keyring/backends/libsecret.py` -> **5** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `137` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `keyring-25.7.0/keyring/backend.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.248)
- **Top Global Matches:** file_cluster_5: 6.248, file_cluster_12: 7.757, file_cluster_7: 9.337
- **Magnitude:** 123.78 | **LOC:** 301 | **CtrlFlow:** 6.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **16**; blast radius 58.781; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (66.7%), Guard Balance (formerly Safety Score) (60.8%)
- **Documentation Coverage:** 52.1739% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_credential` **(Compute Cores)** (Impact: 6.9)
    * *Intent:* # for backward-compatibility, don't require a backend to implement # get_credential # @abc.abstractm...
  * `_query` **(Stateful Encapsulated Methods)** (Impact: 5.2)
  * `set_properties_from_env` **(Generic / Templated Code)** (Impact: 4.8)
    * *Intent:* """For all KEYRING_PROPERTY_* env var, set that property."""
  * `_register` **(Stateful Encapsulated Methods)** (Impact: 4.5)
  * `_load_plugins` **(Stateful Encapsulated Methods)** (Impact: 4.2)
    * *Intent:* """ Locate all setuptools entry points by the name 'keyring backends' and initialize them. Any third...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 21`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 58.781
  * `Betweenness (structural):` 0.022222 | `Closeness (structural):` 0.282888
  * `Imports (Out-Degree: 5):` .compat, .compat.py312, .credentials, .errors, .util, __future__, abc, copy...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `keyring-25.7.0/keyring/backends/kwallet.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.403)
- **Top Global Matches:** file_cluster_12: 6.403, file_cluster_15: 8.392, file_cluster_16: 8.804
- **Magnitude:** 122.58 | **LOC:** 165 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 14.215; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (86.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.1%)
- **Documentation Coverage:** 47.0588% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_migrate` **(Stateful Encapsulated Methods)** (Impact: 9.9)
  * `get_credential` **(Type Conversions)** (Impact: 9.0)
    * *Intent:* """Gets the first username and password for a service. Returns a Credential instance The username ca...
  * `priority` **(Defensive Guards)** (Impact: 7.9)
  * `connected` **(Defensive Guards)** (Impact: 7.8)
  * `get_password` **(Type Conversions)** (Impact: 6.5)
    * *Intent:* """Get password of the username for the service"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 54
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 24`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 9`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.215
  * `Betweenness (structural):` 0.002189 | `Closeness (structural):` 0.018182
  * `Imports (Out-Degree: 4):` ..backend, ..compat, ..credentials, ..errors, contextlib, dbus, dbus.mainloop.glib, os...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `keyring-25.7.0/keyring/backends/Windows.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.292)
- **Top Global Matches:** file_cluster_12: 6.292, file_cluster_16: 8.535, file_cluster_15: 8.544
- **Magnitude:** 119.16 | **LOC:** 169 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 14.215; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 69.5652% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `delete_password` **(Compute Cores)** (Impact: 10.5)
  * `_resolve_credential` **(Stateful Encapsulated Methods)** (Impact: 8.4)
  * `_read_credential` **(Stateful Encapsulated Methods)** (Impact: 5.7)
  * `_delete_password` **(Stateful Encapsulated Methods)** (Impact: 5.5)
  * `set_password` **(Type Conversions)** (Impact: 5.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 20`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.215
  * `Betweenness (structural):` 0.002189 | `Closeness (structural):` 0.018182
  * `Imports (Out-Degree: 4):` ..backend, ..compat, ..credentials, ..errors, __future__, jaraco.context, logging, pywintypes...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `keyring-25.7.0/keyring/cli.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.646)
- **Top Global Matches:** file_cluster_16: 6.646, file_cluster_15: 6.766, file_cluster_12: 7.332
- **Magnitude:** 114.68 | **LOC:** 221 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **15**; blast radius 22.693; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Debt Markers (formerly Tech Debt) (91.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.8%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Compute Cores)** (Impact: 9.7)
  * `_check_args` **(Stateful Encapsulated Methods)** (Impact: 7.3)
  * `_load_spec_backend` **(Stateful Encapsulated Methods)** (Impact: 5.0)
  * `diagnose` **(Compute Cores)** (Impact: 4.6)
  * `_emit_plain` **(Encapsulated Accessors)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 18`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 11`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 22.693
  * `Betweenness (structural):` 0.007744 | `Closeness (structural):` 0.036364
  * `Imports (Out-Degree: 6):` .backend, .completion, .core, .credentials, .delete_password, .get_credential, .get_password, .set_keyring...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `keyring-25.7.0/keyring/testing/backend.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.033)
- **Top Global Matches:** file_cluster_15: 7.033, file_cluster_12: 7.113, file_cluster_13: 7.927
- **Magnitude:** 109.1 | **LOC:** 201 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **5**; blast radius 26.933; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (86.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.9%), Complexity Load (formerly Cognitive Load) (27.7%)
- **Documentation Coverage:** 95.122% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_credential` **(Defensive Guards)** (Impact: 3.9)
  * `cleanup` **(Parameter Forwarders)** (Impact: 3.0)
  * `is_ascii_printable` **(Parameter Forwarders)** (Impact: 2.9)
  * `check_set_get` **(Defensive Guards)** (Impact: 2.9)
  * `set_password` **(Parameter Forwarders)** (Impact: 2.5)
    * *Intent:* # set the password and save the result so the test runner can clean # up after if necessary. self.ke...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 41`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 3`, Test Assertions `test: 21`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 26.933
  * `Betweenness (structural):` 0.001852 | `Closeness (structural):` 0.090909
  * `Imports (Out-Degree: 2):` .util, keyring, os, pytest, string
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `keyring-25.7.0/keyring/backends/macOS/api.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.816)
- **Top Global Matches:** file_cluster_15: 5.816, file_cluster_13: 7.056, file_cluster_16: 7.685
- **Magnitude:** 99.02 | **LOC:** 185 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 12.696; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (78.3%), Guard Balance (formerly Safety Score) (64.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `raise_for_status` **(Compute Cores)** (Impact: 11.1)
  * `find_generic_password` **(Many-Argument Workhorses)** (Impact: 7.6)
  * `def` **(Annotated & Test Methods)** (Impact: 3.1)
    * *Intent:* # explicit bool and int required for Python 3.10 compatibility
  * `set_generic_password` **(Parameter Forwarders)** (Impact: 2.9)
  * `delete_generic_password` **(Parameter Forwarders)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 42`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 6`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.696
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.024242
  * `Imports (Out-Degree: 0):` __future__, contextlib, ctypes, ctypes.util, functools
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `keyring-25.7.0/keyring/backends/libsecret.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.424)
- **Top Global Matches:** file_cluster_13: 7.424, file_cluster_12: 7.441, file_cluster_15: 7.966
- **Magnitude:** 97.72 | **LOC:** 156 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 12.802; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (81.3%), Guard Balance (formerly Safety Score) (53.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 42.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_password` **(Defensive Guards)** (Impact: 9.8)
    * *Intent:* """Set password for the username of the service"""
  * `get_credential` **(Defensive Guards)** (Impact: 9.4)
    * *Intent:* """Get the first username and password for a service. Return a Credential instance The username can ...
  * `delete_password` **(Defensive Guards)** (Impact: 9.2)
    * *Intent:* """Delete the stored password (only the first one)"""
  * `get_password` **(Defensive Guards)** (Impact: 9.0)
    * *Intent:* """Get password of the username for the service"""
  * `priority` **(Defensive Guards)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 23`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.802
  * `Betweenness (structural):` 0.002189 | `Closeness (structural):` 0.018182
  * `Imports (Out-Degree: 4):` ..backend, ..compat, ..credentials, ..errors, gi, gi.repository, logging
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `keyring-25.7.0/keyring/core.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.201)
- **Top Global Matches:** file_cluster_12: 7.201, file_cluster_5: 7.707, file_cluster_7: 8.414
- **Magnitude:** 85.6 | **LOC:** 203 | **CtrlFlow:** 7.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **10**; blast radius 54.83; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (58.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (41.1%)
- **Documentation Coverage:** 22.5806% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_detect_backend` **(Stateful Encapsulated Methods)** (Impact: 5.2)
    * *Intent:* """ Return a keyring specified in the config file or infer the best available. Limit, if supplied, s...
  * `load_config` **(Defensive Guards)** (Impact: 4.3)
    * *Intent:* """Load a keyring using the config file in the config root."""
  * `set_keyring` **(Defensive Guards)** (Impact: 3.1)
    * *Intent:* """Set current keyring backend."""
  * `disable` **(Defensive Guards)** (Impact: 3.1)
    * *Intent:* """ Configure the null keyring as the default. >>> fs = getfixture('fs') >>> disable() >>> disable()...
  * `_ensure_path` **(Encapsulated Accessors)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 17`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 12`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 14`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 54.83
  * `Betweenness (structural):` 0.015152 | `Closeness (structural):` 0.105785
  * `Imports (Out-Degree: 5):` .backend, .backends, .credentials, .util, __future__, configparser, logging, os...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `keyring-25.7.0/keyring/testing/util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.672)
- **Top Global Matches:** file_cluster_12: 6.672, file_cluster_7: 7.693, file_cluster_5: 9.423
- **Magnitude:** 82.14 | **LOC:** 69 | **CtrlFlow:** 27.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 27.074; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (75.3%), Guard Balance (formerly Safety Score) (74.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (18.5%)
- **Documentation Coverage:** 62.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `NoNoneDictMutator` **(Compute Cores)** (Impact: 16.6)
    * *Intent:* """Helper context manager to make and unmake changes to a dict. A None is not a valid value for the ...
  * `__exit__` **(Compute Cores)** (Impact: 5.4)
  * `find_module` **(Parameter Forwarders)** (Impact: 4.2)
  * `random_string` **(Parameter Forwarders)** (Impact: 3.6)
    * *Intent:* """Generate a random string with length <i>k</i>"""
  * `__enter__` **(Parameter Forwarders)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 27.074
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.072727
  * `Imports (Out-Degree: 0):` contextlib, os, random, string, sys
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `keyring-25.7.0/keyring/backends/SecretService.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.447)
- **Top Global Matches:** file_cluster_12: 6.447, file_cluster_15: 8.57, file_cluster_7: 9.081
- **Magnitude:** 76.98 | **LOC:** 121 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 12.802; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (95.8%), Guard Balance (formerly Safety Score) (58.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 28.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_preferred_collection` **(Defensive Guards)** (Impact: 8.0)
    * *Intent:* """If self.preferred_collection contains a D-Bus path, the collection at that address is returned. O...
  * `priority` **(Defensive Guards)** (Impact: 6.5)
  * `unlock` **(Defensive Guards)** (Impact: 5.4)
  * `get_credential` **(Many-Argument Workhorses)** (Impact: 4.9)
    * *Intent:* """Gets the first username and password for a service. Returns a Credential instance The username ca...
  * `get_password` **(Parameter Forwarders)** (Impact: 4.4)
    * *Intent:* """Get password of the username for the service"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 17`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.802
  * `Betweenness (structural):` 0.002189 | `Closeness (structural):` 0.018182
  * `Imports (Out-Degree: 4):` ..backend, ..compat, ..credentials, ..errors, contextlib, jaraco.context, logging, secretstorage...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `keyring-25.7.0/keyring/backends/chainer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.413)
- **Top Global Matches:** file_cluster_12: 7.413, file_cluster_7: 7.685, file_cluster_5: 8.978
- **Magnitude:** 56.92 | **LOC:** 72 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 14.215; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Connectivity (formerly Api Exposure) (58.3%), Guard Balance (formerly Safety Score) (54.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `backends` **(Defensive Guards)** (Impact: 6.4)
    * *Intent:* """ Discover all keyrings for chaining. """
  * `get_password` **(Compute Cores)** (Impact: 6.2)
  * `get_credential` **(Compute Cores)** (Impact: 6.2)
  * `allow` **(Defensive Guards)** (Impact: 6.0)
  * `set_password` **(Defensive Guards)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.215
  * `Betweenness (structural):` 0.000673 | `Closeness (structural):` 0.018182
  * `Imports (Out-Degree: 3):` ..backend, ..compat, .fail
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `keyring-25.7.0/tests/test_cli.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.549)
- **Top Global Matches:** file_cluster_10: 7.549, file_cluster_13: 8.362, file_cluster_15: 9.116
- **Magnitude:** 49.78 | **LOC:** 97 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 9.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (9.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_get_anonymous` **(Defensive Guards)** (Impact: 2.7)
  * `test_get` **(Defensive Guards)** (Impact: 2.7)
  * `test_set_interactive` **(Callbacks & Closures)** (Impact: 2.1)
  * `test_set_pipe` **(Callbacks & Closures)** (Impact: 2.1)
  * `test_set_pipe_newline` **(Callbacks & Closures)** (Impact: 2.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 23`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 8`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Test Assertions `test: 13`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` getpass, itertools, keyring, pytest, sys, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `keyring-25.7.0/keyring/backends/macOS/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.229)
- **Top Global Matches:** file_cluster_12: 7.229, file_cluster_7: 8.746, file_cluster_5: 9.437
- **Magnitude:** 47.5 | **LOC:** 86 | **CtrlFlow:** 9.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 12.802; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.4%), Mutation Surface (formerly State Flux) (97.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.4%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_password` **(Defensive Guards)** (Impact: 5.0)
  * `priority` **(Annotated & Test Methods)** (Impact: 4.7)
    * *Intent:* """ Preferred for all macOS environments. """
  * `get_password` **(Defensive Guards)** (Impact: 4.6)
  * `delete_password` **(Defensive Guards)** (Impact: 4.4)
  * `wrapper` **(Parameter Forwarders)** (Impact: 4.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.802
  * `Betweenness (structural):` 0.002189 | `Closeness (structural):` 0.018182
  * `Imports (Out-Degree: 4):` ...backend, ...compat, ...errors, .api, functools, os, platform, warnings
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `keyring-25.7.0/keyring/compat/properties.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.078)
- **Top Global Matches:** file_cluster_15: 6.078, file_cluster_16: 7.441, file_cluster_11: 7.918
- **Magnitude:** 47.3 | **LOC:** 170 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 51.665; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (54.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (34.1%)
- **Documentation Coverage:** 92.3077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__set__` **(Compute Cores)** (Impact: 6.3)
  * `__get__` **(Parameter Forwarders)** (Impact: 4.2)
  * `__setattr__` **(Parameter Forwarders)** (Impact: 4.2)
  * `__init__` **(Parameter Forwarders)** (Impact: 4.2)
  * `_ensure_method` **(Encapsulated Accessors)** (Impact: 3.8)
    * *Intent:* """ Ensure fn is a classmethod or staticmethod. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* Public / Exported Surface `api: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 51.665
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.162338
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `keyring-25.7.0/keyring/credentials.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.732)
- **Top Global Matches:** file_cluster_13: 7.732, file_cluster_0: 8.437, file_cluster_16: 8.953
- **Magnitude:** 46.0 | **LOC:** 86 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **3**; blast radius 46.939; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.2%), Guard Balance (formerly Safety Score) (55.1%), Connectivity (formerly Api Exposure) (54.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 95.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_env` **(Encapsulated Accessors)** (Impact: 3.8)
    * *Intent:* """Helper to read an environment variable"""
  * `__init__` **(Encapsulated Accessors)** (Impact: 2.1)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.1)
  * `__init__` **(Encapsulated Accessors)** (Impact: 1.8)
  * `__eq__` **(Parameter Forwarders)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 46.939
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.255432
  * `Imports (Out-Degree: 0):` __future__, abc, os
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `keyring-25.7.0/tests/backends/test_kwallet.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.479)
- **Top Global Matches:** file_cluster_12: 6.479, file_cluster_7: 8.797, file_cluster_15: 8.886
- **Magnitude:** 35.84 | **LOC:** 70 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 9.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (15.9%), Connectivity (formerly Api Exposure) (9.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_password` **(Many-Argument Workhorses)** (Impact: 5.4)
    * *Intent:* # TODO Remove empty folders created during tests # set the password and save the result so the test ...
  * `check_set_get` **(Defensive Guards)** (Impact: 3.4)
  * `cleanup` **(Defensive Guards)** (Impact: 3.2)
  * `init_keyring` **(Parameter Forwarders)** (Impact: 1.5)
  * `init_keyring` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 9`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` keyring.backends, keyring.testing.backend, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `keyring-25.7.0/keyring/errors.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.925)
- **Top Global Matches:** file_cluster_15: 5.925, file_cluster_11: 7.452, file_cluster_2: 7.779
- **Magnitude:** 33.46 | **LOC:** 68 | **CtrlFlow:** 6.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **2**; blast radius 69.182; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Connectivity (formerly Api Exposure) (81.5%), Guard Balance (formerly Safety Score) (54.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__exit__` **(Defensive Guards)** (Impact: 3.7)
  * `__init__` **(Parameter Forwarders)** (Impact: 3.7)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.1)
  * `__bool__` **(Type Conversions)** (Impact: 1.7)
    * *Intent:* """ Return True if an exception occurred """
  * `__enter__` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 69.182
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.265091
  * `Imports (Out-Degree: 0):` sys, warnings
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `keyring-25.7.0/tests/backends/test_chainer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.64)
- **Top Global Matches:** file_cluster_11: 6.64, file_cluster_15: 6.834, file_cluster_13: 7.636
- **Magnitude:** 33.1 | **LOC:** 48 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 9.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.0%), Connectivity (formerly Api Exposure) (12.6%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `two_keyrings` **(Parameter Forwarders)** (Impact: 2.6)
  * `set_password` **(Parameter Forwarders)** (Impact: 2.3)
  * `set_password` **(Parameter Forwarders)** (Impact: 2.3)
  * `test_chainer_defers_to_fail` **(Defensive Guards)** (Impact: 2.2)
    * *Intent:* """ The Chainer backend should defer to the Fail backend when there are no backends to be chained. "...
  * `get_password` **(Parameter Forwarders)** (Impact: 2.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Test Assertions `test: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` keyring, keyring.backends.chainer, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `keyring-25.7.0/keyring/http.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.346)
- **Top Global Matches:** file_cluster_15: 5.346, file_cluster_11: 6.907, file_cluster_2: 7.36
- **Magnitude:** 30.38 | **LOC:** 40 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 9.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.1%), Guard Balance (formerly Safety Score) (59.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_user_password` **(Parameter Forwarders)** (Impact: 4.4)
  * `add_password` **(Parameter Forwarders)** (Impact: 2.4)
  * `get_username` **(Parameter Forwarders)** (Impact: 2.1)
  * `clear_password` **(Parameter Forwarders)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 5`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .delete_password, .get_password, .set_password, getpass
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `keyring-25.7.0/tests/backends/test_Windows.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.414)
- **Top Global Matches:** file_cluster_12: 7.414, file_cluster_7: 8.12, file_cluster_5: 9.334
- **Magnitude:** 29.72 | **LOC:** 72 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 9.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (9.7%), Complexity Load (formerly Cognitive Load) (7.5%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_utf8_password` **(Type Conversions)** (Impact: 3.5)
    * *Intent:* """ Write a UTF-8 encoded password using win32ctypes primitives """
  * `tearDown` **(Defensive Guards)** (Impact: 3.2)
    * *Intent:* # clean up any credentials created for cred in self.credentials_created: try: self.keyring.delete_pa...
  * `test_read_utf8_password` **(Defensive Guards)** (Impact: 1.9)
    * *Intent:* """ Write a UTF-8 encoded credential and make sure it can be read back correctly. """
  * `init_keyring` **(Parameter Forwarders)** (Impact: 1.5)
  * `test_long_password_nice_error` **(Parameter Forwarders)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 9`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 7`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 3`, Test Assertions `test: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ctypes, keyring.backends.Windows, keyring.testing.backend, pytest, sys, win32ctypes.core, win32ctypes.core.ctypes._common
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `keyring-25.7.0/docs/conf.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.307)
- **Top Global Matches:** file_cluster_12: 6.307, file_cluster_7: 7.092, file_cluster_2: 7.583
- **Magnitude:** 28.84 | **LOC:** 59 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 9.975; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 13`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `keyring-25.7.0/keyring/completion.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.632)
- **Top Global Matches:** file_cluster_12: 6.632, file_cluster_15: 8.696, file_cluster_7: 9.05
- **Magnitude:** 23.56 | **LOC:** 56 | **CtrlFlow:** 4.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 11.904; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (69.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.1%), Connectivity (formerly Api Exposure) (42.1%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_action` **(Compute Cores)** (Impact: 5.3)
  * `__call__` **(Parameter Forwarders)** (Impact: 2.6)
  * `install_completion` **(Type Conversions)** (Impact: 2.2)
  * `add_completion_notice` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* """Add completion argument to parser."""
  * `install` **(Defensive Guards)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 5`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.904
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.032727
  * `Imports (Out-Degree: 0):` argparse, importlib.resources, shtab, sys
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `keyring-25.7.0/tests/test_multiprocess.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.044)
- **Top Global Matches:** file_cluster_11: 7.044, file_cluster_13: 7.308, file_cluster_15: 8.68
- **Magnitude:** 18.66 | **LOC:** 41 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 9.975; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.3%), Connectivity (formerly Api Exposure) (8.2%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `workaround_pytest_12178` **(Annotated & Test Methods)** (Impact: 1.8)
    * *Intent:* """ Ensure the current directory is on sys.path so that `tests` is importable. Workaround for #673. ...
  * `test_multiprocess_get` **(Defensive Guards)** (Impact: 1.2)
  * `subprocess_get` **(Interface Declarations)** (Impact: 1.1)
  * `test_multiprocess_get_after_native_get` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Async & Concurrency (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.975
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` keyring, multiprocessing, platform, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `keyring-25.7.0/keyring/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.004)
- **Top Global Matches:** file_cluster_2: 2.004, file_cluster_17: 4.196, file_cluster_13: 5.172
- **Magnitude:** 17.32 | **LOC:** 18 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **1**; blast radius 33.044; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (25.4%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 33.044
  * `Betweenness (structural):` 0.001347 | `Closeness (structural):` 0.081818
  * `Imports (Out-Degree: 1):` .core
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `keyring-25.7.0/keyring/compat/py312.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.293)
- **Top Global Matches:** file_cluster_2: 4.293, file_cluster_17: 5.468, file_cluster_13: 5.92
- **Magnitude:** 17.12 | **LOC:** 10 | **CtrlFlow:** 33.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 32.686; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.1%), Mutation Surface (formerly State Flux) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (22.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 32.686
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.195925
  * `Imports (Out-Degree: 0):` importlib.metadata, importlib_metadata, sys
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `keyring-25.7.0/keyring/backends/libsecret.py` (PYTHON) | Magnitude: 97.72 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 114), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Variable Declarations (core_var_decl: 24), snake_case Names (design_snake_case: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `keyring-25.7.0/keyring/testing/backend.py` (PYTHON) | Magnitude: 109.1 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 130), Structural Keywords (return/def/void/export) (structural_boundaries: 54), State Mutation (state_mutation: 41), Variable Declarations (core_var_decl: 39)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `keyring-25.7.0/keyring/cli.py` (PYTHON) | Magnitude: 114.68 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 151), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Variable Declarations (core_var_decl: 33), snake_case Names (design_snake_case: 33)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `keyring-25.7.0/keyring/backend.py` -> **Severity: 2.214** (Bridge: 0.0222 * Flux: 99.6514%)
- `keyring-25.7.0/keyring/core.py` -> **Severity: 1.515** (Bridge: 0.0152 * Flux: 99.9918%)
- `keyring-25.7.0/keyring/cli.py` -> **Severity: 0.774** (Bridge: 0.0077 * Flux: 99.9362%)
- `keyring-25.7.0/keyring/backends/SecretService.py` -> **Severity: 0.219** (Bridge: 0.0022 * Flux: 99.999%)
- `keyring-25.7.0/keyring/backends/Windows.py` -> **Severity: 0.219** (Bridge: 0.0022 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `keyring-25.7.0/keyring/backend.py` -> **Severity: 17.2** (Embedded: 0.2829 * Error Risk: 60.8027%)
- `keyring-25.7.0/keyring/errors.py` -> **Severity: 14.463** (Embedded: 0.2651 * Error Risk: 54.5587%)
- `keyring-25.7.0/keyring/credentials.py` -> **Severity: 14.081** (Embedded: 0.2554 * Error Risk: 55.1248%)
- `keyring-25.7.0/keyring/compat/__init__.py` -> **Severity: 11.636** (Embedded: 0.2327 * Error Risk: 50.0%)
- `keyring-25.7.0/keyring/compat/py312.py` -> **Severity: 10.216** (Embedded: 0.1959 * Error Risk: 52.1415%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `keyring-25.7.0/keyring/errors.py` -> **Severity: 6053.425** (Blast Radius: 69.182 * Doc Risk: 87.5%)
- `keyring-25.7.0/keyring/compat/properties.py` -> **Severity: 4769.077** (Blast Radius: 51.665 * Doc Risk: 92.3077%)
- `keyring-25.7.0/keyring/credentials.py` -> **Severity: 4498.319** (Blast Radius: 46.939 * Doc Risk: 95.8333%)
- `keyring-25.7.0/keyring/backend.py` -> **Severity: 3066.834** (Blast Radius: 58.781 * Doc Risk: 52.1739%)
- `keyring-25.7.0/keyring/testing/backend.py` -> **Severity: 2561.921** (Blast Radius: 26.933 * Doc Risk: 95.122%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 629 call pairs -- scoped 34.0%, unique 0.0%, ambiguous 3.0%, external 63.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 626 | 34.2% | 0.0% | 3.0% | 62.8% |
| shell | 3 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 38 source files by call graph, 0 headers by include count, 18 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `keyring-25.7.0/keyring/backend.py` | 8 (+2 possible) | 16 | 8 |
| `keyring-25.7.0/keyring/credentials.py` | 7 | 10 | 0 |
| `keyring-25.7.0/keyring/testing/util.py` | 3 | 10 | 0 |
| `keyring-25.7.0/keyring/cli.py` | 2 | 5 | 0 |
| `keyring-25.7.0/keyring/core.py` | 2 (+2 possible) | 7 | 14 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 13 | 13 | 0 |
| jaraco | 5 | 6 | 0 |
| win32ctypes | 2 | 3 | 0 |
| dbus | 1 | 2 | 0 |
| gi | 1 | 2 | 0 |
| importlib_metadata | 1 | 1 | 0 |
| pluggy | 1 | 1 | 0 |
| pywintypes | 1 | 1 | 0 |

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
