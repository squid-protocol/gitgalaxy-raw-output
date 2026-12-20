# ARCHITECTURAL_BRIEF: pyopenssl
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
- **Scope:** 26 analyzed artifact(s), 6524 LOC.
- **Load-bearing artifact:** `pyopenssl-26.0.0/src/OpenSSL/_util.py` -- 5 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pyopenssl-26.0.0/tests/test_ssl.py` -- pulls in 27 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pyopenssl-26.0.0/tests/test_ssl.py` at magnitude 2072.6 (structural weight, not risk).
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
| Total Artifacts | 52 |
| Analyzed Artifacts (Scanned) | 26 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 26 |
| Total LOC | 6524 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 50.0% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3254 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3474 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.3793 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 3 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 16 | 6271 | 61.5% |
| PLAINTEXT | 6 | 0 | 23.1% |
| MAKEFILE | 1 | 105 | 3.8% |
| MARKDOWN | 1 | 0 | 3.8% |
| XML | 1 | 0 | 3.8% |
| BATCH | 1 | 148 | 3.8% |

## 4.1 SOURCE ENCODINGS
All 26 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 42%, Declarative / Non-Code 15%, Large Core Modules (2) 12%, Large Core Modules (3) 12%, Parameter Forwarders Files 12%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 19 | 73.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 7 | 26.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 26*

**Composition by Extension & Reason:**
- `.rst`: 14x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 3x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 3x Excluded (Explicitly Denied Extension: '.png')
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 256 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 3676 LOC)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 86.7 | 11.5 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 39.8 | 50.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 97.2 | 11.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.4 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 50.7 | 14.5 | 5.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 33.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 17.5 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 31 | 3 | 0 | `pyopenssl-26.0.0/tests/test_ssl.py` |
| cleanup | 136 | 7 | 1 | `pyopenssl-26.0.0/tests/test_ssl.py` |
| guards | 662 | 9 | 3 | `pyopenssl-26.0.0/tests/test_ssl.py` |
| danger | 346 | 9 | 8 | `pyopenssl-26.0.0/src/OpenSSL/SSL.py` |
| concurrency | 4 | 1 | 0 | `pyopenssl-26.0.0/tests/test_ssl.py` |
| connectivity | 596 | 14 | 7 | `pyopenssl-26.0.0/tests/test_ssl.py` |
| io | 61 | 3 | 0 | `pyopenssl-26.0.0/tests/test_ssl.py` |
| crypto | 50 | 11 | 3 | `pyopenssl-26.0.0/src/OpenSSL/crypto.py` |
| ipc | 0 | 0 | 0 | - |
| time | 9 | 2 | 0 | `pyopenssl-26.0.0/tests/test_ssl.py` |
| serialization | 0 | 0 | 0 | - |
| regex | 2 | 1 | 0 | `pyopenssl-26.0.0/setup.py` |
| events | 25 | 2 | 0 | `pyopenssl-26.0.0/tests/test_ssl.py` |
| tests | 385 | 5 | 3 | `pyopenssl-26.0.0/tests/test_ssl.py` |
| docs | 516 | 14 | 6 | `pyopenssl-26.0.0/tests/test_ssl.py` |
| debt | 98 | 5 | 6 | `pyopenssl-26.0.0/doc/Makefile` |
| mutation | 2689 | 14 | 28 | `pyopenssl-26.0.0/tests/test_ssl.py` |
| dead_code | 219 | 6 | 2 | `pyopenssl-26.0.0/tests/test_ssl.py` |
| credential | 0 | 0 | 0 | - |
| threat | 1 | 1 | 0 | `pyopenssl-26.0.0/tests/test_ssl.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pyopenssl-26.0.0/tests/test_ssl.py` (Hits: 57)
- `pyopenssl-26.0.0/setup.py` (Hits: 2)
- `pyopenssl-26.0.0/src/OpenSSL/SSL.py` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **_util.py** (`pyopenssl-26.0.0/src/OpenSSL/_util.py`) — 5 inbound connections
2. **SSL.py** (`pyopenssl-26.0.0/src/OpenSSL/SSL.py`) — 4 inbound connections
3. **crypto.py** (`pyopenssl-26.0.0/src/OpenSSL/crypto.py`) — 3 inbound connections
4. **version.py** (`pyopenssl-26.0.0/src/OpenSSL/version.py`) — 3 inbound connections
5. **debug.py** (`pyopenssl-26.0.0/src/OpenSSL/debug.py`) — 1 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_ssl.py** (`pyopenssl-26.0.0/tests/test_ssl.py`) — 27 outbound dependencies
2. **SSL.py** (`pyopenssl-26.0.0/src/OpenSSL/SSL.py`) — 15 outbound dependencies
3. **crypto.py** (`pyopenssl-26.0.0/src/OpenSSL/crypto.py`) — 15 outbound dependencies
4. **_util.py** (`pyopenssl-26.0.0/src/OpenSSL/_util.py`) — 6 outbound dependencies
5. **debug.py** (`pyopenssl-26.0.0/src/OpenSSL/debug.py`) — 6 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_raise_ssl_error` **(Many-Argument Workhorses)** (@ `pyopenssl-26.0.0/src/OpenSSL/SSL.py`) -> Impact: **46.6** | LOC: 52
- `_test_handshake_and_data` **(Defensive Guards)** (@ `pyopenssl-26.0.0/tests/test_ssl.py`) -> Impact: **38.9** | LOC: 120
- `dump_privatekey` **(Many-Argument Workhorses)** (@ `pyopenssl-26.0.0/src/OpenSSL/crypto.py`) -> Impact: **27.9** | LOC: 67
- `_read_passphrase` **(Stateful Encapsulated Methods)** (@ `pyopenssl-26.0.0/src/OpenSSL/crypto.py`) -> Impact: **25.8** | LOC: 27
- `__init__` **(Many-Argument Workhorses)** (@ `pyopenssl-26.0.0/src/OpenSSL/crypto.py`) -> Impact: **21.9** | LOC: 68
- `__setattr__` **(Many-Argument Workhorses)** (@ `pyopenssl-26.0.0/src/OpenSSL/crypto.py`) -> Impact: **17.9** | LOC: 38
- `generate_key` **(Many-Argument Workhorses)** (@ `pyopenssl-26.0.0/src/OpenSSL/crypto.py`) -> Impact: **16.8** | LOC: 55
  * *Intent:* """ Generate a key pair of the given type, with the given number of bits. This generates a key "into" the this object. :param type: The key type. :typ...
- `recv_into` **(Many-Argument Workhorses)** (@ `pyopenssl-26.0.0/src/OpenSSL/SSL.py`) -> Impact: **15.5** | LOC: 41
- `wrapper` **(Many-Argument Workhorses)** (@ `pyopenssl-26.0.0/src/OpenSSL/SSL.py`) -> Impact: **15.3** | LOC: 42
- `_handle_bio_errors` **(Stateful Encapsulated Methods)** (@ `pyopenssl-26.0.0/src/OpenSSL/SSL.py`) -> Impact: **14.8** | LOC: 17

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pyopenssl-26.0.0/src/OpenSSL` | 7 | 3097.22 | 15.7% | 18.1% |
| `pyopenssl-26.0.0/tests` | 7 | 2119.36 | 2.11% | 0.0% |
| `pyopenssl-26.0.0` | 3 | 91.56 | 31.14% | 32.41% |
| `pyopenssl-26.0.0/doc` | 4 | 62.04 | 0.0% | 0.0% |
| `pyopenssl-26.0.0/doc/images` | 1 | 10.52 | 0.0% | 0.0% |
| `pyopenssl-26.0.0/src/pyOpenSSL.egg-info` | 4 | 4.02 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `pyopenssl-26.0.0/noxfile.py` -> **97.2364%** Exposure
- `pyopenssl-26.0.0/src/OpenSSL/rand.py` -> **81.7574%** Exposure
- `pyopenssl-26.0.0/src/OpenSSL/SSL.py` -> **33.8333%** Exposure
- `pyopenssl-26.0.0/src/OpenSSL/crypto.py` -> **11.0899%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `pyopenssl-26.0.0/noxfile.py` -> **100.0%** Exposure
- `pyopenssl-26.0.0/src/OpenSSL/_util.py` -> **100.0%** Exposure
- `pyopenssl-26.0.0/src/OpenSSL/crypto.py` -> **100.0%** Exposure
- `pyopenssl-26.0.0/src/OpenSSL/SSL.py` -> **99.9999%** Exposure
- `pyopenssl-26.0.0/src/OpenSSL/version.py` -> **99.1837%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pyopenssl-26.0.0/tests/test_ssl.py` -> **208** Orphaned Functions | **10** Duplicates
- `pyopenssl-26.0.0/src/OpenSSL/SSL.py` -> **0** Orphaned Functions | **6** Duplicates
- `pyopenssl-26.0.0/noxfile.py` -> **4** Orphaned Functions | **0** Duplicates
- `pyopenssl-26.0.0/tests/test_rand.py` -> **3** Orphaned Functions | **0** Duplicates
- `pyopenssl-26.0.0/src/OpenSSL/rand.py` -> **2** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `86` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pyopenssl-26.0.0/tests/test_ssl.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.228)
- **Top Global Matches:** file_cluster_12: 9.228, file_cluster_5: 10.435, file_cluster_7: 11.635
- **Magnitude:** 2072.6 | **LOC:** 5238 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **27**; blast radius 25.695; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.7%), Complexity Load (formerly Cognitive Load) (14.8%), Connectivity (formerly Api Exposure) (12.6%)
- **Documentation Coverage:** 34.5201% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_test_handshake_and_data` **(Defensive Guards)** (Impact: 38.9)
  * `get_ssl_error_reason` **(Defensive Guards)** (Impact: 13.8)
    * *Intent:* """ Extracts the reason string from the first error tuple in an SSL.Error. Returns None if the expec...
  * `interact_in_memory` **(Defensive Guards)** (Impact: 12.8)
  * `test_set_tmp_ecdh` **(Compute Cores)** (Impact: 11.9)
    * *Intent:* """ `Context.set_tmp_ecdh` sets the elliptic curve for Diffie-Hellman to the specified curve. """
  * `test_load_verify_directory_capath` **(Many-Argument Workhorses)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 77 instances
* *State Mutation (weighted view):* 774
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 88`, Structural Keywords (return/def/void/export) `structural_boundaries: 954`, Calls & Signatures With Arguments `args: 340`, Function Declarations `func_start: 331`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 90`, State Mutation `state_mutation: 620`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 18`, Duplicated Logic `duplicate_logic: 10`, Unreferenced Definitions `unreferenced_by_name: 208`
* *Architecture:* File & Network I/O `io: 57`, Public / Exported Surface `api: 328`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 377`, Documentation Blocks `doc: 269`, Test Assertions `test: 372`, Resource Cleanup (close/free/dispose) `cleanup: 123`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 25.695
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` .conftest, .test_crypto, .util, OpenSSL, OpenSSL.SSL, OpenSSL._util, OpenSSL.crypto, __future__...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyopenssl-26.0.0/src/OpenSSL/SSL.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.966)
- **Top Global Matches:** file_cluster_5: 7.966, file_cluster_12: 8.107, file_cluster_7: 10.207
- **Magnitude:** 1684.16 | **LOC:** 3287 | **CtrlFlow:** 11.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **15**; blast radius 79.271; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (48.5%)
- **Documentation Coverage:** 36.7003% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_raise_ssl_error` **(Many-Argument Workhorses)** (Impact: 46.6)
  * `recv_into` **(Many-Argument Workhorses)** (Impact: 15.5)
  * `wrapper` **(Many-Argument Workhorses)** (Impact: 15.3)
  * `_handle_bio_errors` **(Stateful Encapsulated Methods)** (Impact: 14.8)
  * `load_verify_locations` **(Many-Argument Workhorses)** (Impact: 13.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 180 instances
* *State Mutation (weighted view):* 734
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 187`, Structural Keywords (return/def/void/export) `structural_boundaries: 379`, Calls & Signatures With Arguments `args: 156`, Function Declarations `func_start: 156`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 73`, State Mutation `state_mutation: 374`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 144`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 56`, Documentation Blocks `doc: 127`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 79.271
  * `Betweenness (structural):` 0.010833 | `Closeness (structural):` 0.166667
  * `Imports (Out-Degree: 2):` OpenSSL._util, OpenSSL.crypto, __future__, collections.abc, cryptography, cryptography.hazmat.primitives.asymmetric, errno, functools...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `pyopenssl-26.0.0/src/OpenSSL/crypto.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.417)
- **Top Global Matches:** file_cluster_12: 6.417, file_cluster_5: 7.544, file_cluster_7: 8.787
- **Magnitude:** 1276.1 | **LOC:** 2453 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **15**; blast radius 69.786; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 25.5924% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dump_privatekey` **(Many-Argument Workhorses)** (Impact: 27.9)
  * `_read_passphrase` **(Stateful Encapsulated Methods)** (Impact: 25.8)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 21.9)
  * `__setattr__` **(Many-Argument Workhorses)** (Impact: 17.9)
  * `generate_key` **(Many-Argument Workhorses)** (Impact: 16.8)
    * *Intent:* """ Generate a key pair of the given type, with the given number of bits. This generates a key "into...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 150 instances
* *State Mutation (weighted view):* 582
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 156`, Structural Keywords (return/def/void/export) `structural_boundaries: 323`, Calls & Signatures With Arguments `args: 116`, Function Declarations `func_start: 114`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 46`, State Mutation `state_mutation: 282`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 95`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 96`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 69.786
  * `Betweenness (structural):` 0.000833 | `Closeness (structural):` 0.144
  * `Imports (Out-Degree: 1):` OpenSSL._util, __future__, base64, calendar, collections.abc, cryptography, cryptography.hazmat.primitives.asymmetric, cryptography.hazmat.primitives.serialization...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pyopenssl-26.0.0/noxfile.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.213)
- **Top Global Matches:** file_cluster_12: 7.213, file_cluster_13: 7.747, file_cluster_15: 8.798
- **Magnitude:** 69.82 | **LOC:** 88 | **CtrlFlow:** 12.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 25.695; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.2%), Complexity Load (formerly Cognitive Load) (86.7%), Guard Balance (formerly Safety Score) (74.0%)
- **Documentation Coverage:** 72.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tests` **(Compute Cores)** (Impact: 14.7)
  * `docs` **(Annotated & Test Methods)** (Impact: 2.0)
  * `lint` **(Annotated & Test Methods)** (Impact: 1.6)
  * `mypy` **(Annotated & Test Methods)** (Impact: 1.6)
  * `check_manifest` **(Annotated & Test Methods)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 16`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 25.695
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` nox
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyopenssl-26.0.0/src/OpenSSL/_util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.902)
- **Top Global Matches:** file_cluster_5: 7.902, file_cluster_7: 9.132, file_cluster_14: 10.188
- **Magnitude:** 67.52 | **LOC:** 130 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **6**; blast radius 184.07; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Connectivity (formerly Api Exposure) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 14.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exception_from_error_queue` **(Compute Cores)** (Impact: 5.4)
    * *Intent:* """ Convert an OpenSSL library failure into a Python exception. When a call to the native OpenSSL li...
  * `path_bytes` **(Defensive Guards)** (Impact: 5.0)
    * *Intent:* """ Convert a Python path to a :py:class:`bytes` for the path which can be passed into an OpenSSL AP...
  * `text_to_bytes_and_warn` **(Defensive Guards)** (Impact: 4.5)
    * *Intent:* """ If ``obj`` is text, emit a warning that it should be bytes instead and try to convert it to byte...
  * `make_assert` **(Generic / Templated Code)** (Impact: 3.5)
    * *Intent:* """ Create an assert function that uses :func:`exception_from_error_queue` to raise an exception wra...
  * `text` **(Parameter Forwarders)** (Impact: 3.4)
    * *Intent:* """ Get a native string type representing of the given CFFI ``char*`` object. :param charp: A C-styl...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 184.07
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.25
  * `Imports (Out-Degree: 0):` __future__, cryptography.hazmat.bindings.openssl.binding, os, sys, typing, warnings
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `pyopenssl-26.0.0/doc/Makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.607)
- **Top Global Matches:** file_cluster_2: 6.607, file_cluster_12: 8.034, file_cluster_17: 8.194
- **Magnitude:** 26.4 | **LOC:** 131 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (4.5%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `help` **(I/O & Config Routines)** (Impact: 1.5)
  * `qthelp` **(I/O & Config Routines)** (Impact: 1.4)
  * `devhelp` **(I/O & Config Routines)** (Impact: 1.4)
  * `latex` **(I/O & Config Routines)** (Impact: 1.3)
  * `html` **(I/O & Config Routines)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Function Declarations `func_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* Public / Exported Surface `api: 2`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 25.695
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyopenssl-26.0.0/src/OpenSSL/version.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.476)
- **Top Global Matches:** file_cluster_2: 2.476, file_cluster_17: 5.187, file_cluster_13: 6.321
- **Magnitude:** 25.36 | **LOC:** 29 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 59.458; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Guard Balance (formerly Safety Score) (56.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (21.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 59.458
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.12
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pyopenssl-26.0.0/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.27)
- **Top Global Matches:** file_cluster_15: 5.27, file_cluster_2: 5.873, file_cluster_11: 6.879
- **Magnitude:** 20.74 | **LOC:** 110 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 25.695; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.9%), Guard Balance (formerly Safety Score) (55.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (6.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_meta` **(Parameter Forwarders)** (Impact: 3.3)
    * *Intent:* """ Extract __*meta*__ from META_FILE. """
  * `read_file` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* """ Build an absolute path from *parts* and return the contents of the resulting file. Assume UTF-8 ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 25.695
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` os, re, setuptools
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyopenssl-26.0.0/doc/make.bat` (BATCH | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.03)
- **Top Global Matches:** file_cluster_2: 2.03, file_cluster_17: 4.924, file_cluster_13: 6.245
- **Magnitude:** 17.96 | **LOC:** 171 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 25.695
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyopenssl-26.0.0/src/OpenSSL/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.918)
- **Top Global Matches:** file_cluster_2: 3.918, file_cluster_17: 5.061, file_cluster_13: 5.853
- **Magnitude:** 17.46 | **LOC:** 32 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 25.695; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (23.3%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 25.695
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` OpenSSL, OpenSSL.version
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyopenssl-26.0.0/doc/ChangeLog_old.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 16.68 | **LOC:** 834 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 25.695
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyopenssl-26.0.0/src/OpenSSL/debug.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.972)
- **Top Global Matches:** file_cluster_2: 4.972, file_cluster_17: 5.681, file_cluster_13: 6.428
- **Magnitude:** 16.5 | **LOC:** 41 | **CtrlFlow:** 4.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 36.616; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Complexity Load (formerly Cognitive Load) (8.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 36.616
  * `Betweenness (structural):` 0.005 | `Closeness (structural):` 0.04
  * `Imports (Out-Degree: 2):` .version, OpenSSL.SSL, cffi, cryptography, ssl, sys
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyopenssl-26.0.0/tests/util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.984)
- **Top Global Matches:** file_cluster_2: 2.984, file_cluster_17: 5.547, file_cluster_13: 6.598
- **Magnitude:** 13.04 | **LOC:** 14 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 28.815; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 28.815
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.04
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyopenssl-26.0.0/doc/images/pyopenssl.svg` (XML | Tier 2)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 153 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 25.695
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyopenssl-26.0.0/tests/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `Unclassified` (Centroid distance: 0.0)
- **Magnitude:** 10.52 | **LOC:** 7 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 28.815; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 28.815
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.04
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyopenssl-26.0.0/src/OpenSSL/rand.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.327)
- **Top Global Matches:** file_cluster_11: 6.327, file_cluster_15: 7.518, file_cluster_2: 8.176
- **Magnitude:** 10.12 | **LOC:** 51 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 47.536; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (81.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (5.6%), Complexity Load (formerly Cognitive Load) (2.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add` **(Defensive Guards)** (Impact: 6.4)
    * *Intent:* """ Mix bytes from *string* into the PRNG state. The *entropy* argument is (the lower bound of) an e...
  * `status` **(Interface Declarations)** (Impact: 1.4)
    * *Intent:* """ Check whether the PRNG has been seeded with enough data. :return: 1 if the PRNG is seeded enough...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 47.536
  * `Betweenness (structural):` 0.001667 | `Closeness (structural):` 0.04
  * `Imports (Out-Degree: 1):` OpenSSL._util, __future__, warnings
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyopenssl-26.0.0/tests/test_rand.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.232)
- **Top Global Matches:** file_cluster_5: 9.232, file_cluster_7: 10.294, file_cluster_12: 11.165
- **Magnitude:** 9.74 | **LOC:** 37 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 25.695; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.9%), Connectivity (formerly Api Exposure) (8.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_add_wrong_args` **(Annotated & Test Methods)** (Impact: 2.1)
    * *Intent:* """ `OpenSSL.rand.add` raises `TypeError` if called with arguments not of type `str` and `int`. """
  * `test_add` **(Parameter Forwarders)** (Impact: 1.7)
    * *Intent:* """ `OpenSSL.rand.add` adds entropy to the PRNG. """
  * `test_status` **(Defensive Guards)** (Impact: 1.7)
    * *Intent:* """ `OpenSSL.rand.status` returns `1` if the PRNG has sufficient entropy, `0` otherwise. """
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 4`, Test Assertions `test: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 25.695
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` OpenSSL, __future__, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyopenssl-26.0.0/tests/conftest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.757)
- **Top Global Matches:** file_cluster_13: 6.757, file_cluster_15: 7.854, file_cluster_11: 8.41
- **Magnitude:** 7.02 | **LOC:** 34 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 28.815; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.4%), Connectivity (formerly Api Exposure) (31.8%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pytest_report_header` **(Parameter Forwarders)** (Impact: 1.9)
  * `tmpfile` **(Annotated & Test Methods)** (Impact: 1.8)
    * *Intent:* """ Return UTF-8-encoded bytes of a path to a tmp file. The file will be cleaned up after the test r...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 28.815
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.04
  * `Imports (Out-Degree: 1):` OpenSSL.SSL, cryptography, pathlib, pytest, tempfile
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyopenssl-26.0.0/tests/test_util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 8.766)
- **Top Global Matches:** file_cluster_11: 8.766, file_cluster_13: 8.777, file_cluster_15: 8.791
- **Magnitude:** 4.06 | **LOC:** 20 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 25.695; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (5.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_exception_from_error_queue_nonexistent_reason` **(Defensive Guards)** (Impact: 1.9)
    * *Intent:* """ :func:`exception_from_error_queue` raises ``ValueError`` when it encounters an OpenSSL error cod...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Test Assertions `test: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 25.695
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` OpenSSL._util, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyopenssl-26.0.0/tests/test_debug.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.456)
- **Top Global Matches:** file_cluster_11: 7.456, file_cluster_13: 9.246, file_cluster_15: 9.271
- **Magnitude:** 2.38 | **LOC:** 11 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 25.695; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_debug_info` **(Interface Declarations)** (Impact: 1.3)
    * *Intent:* """ Debug info contains correct data. """
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 25.695
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` OpenSSL, OpenSSL.debug
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyopenssl-26.0.0/src/pyOpenSSL.egg-info/SOURCES.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.02 | **LOC:** 51 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 25.695
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyopenssl-26.0.0/MANIFEST.in` (PLAINTEXT | Tier 2)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 25.695
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyopenssl-26.0.0/src/pyOpenSSL.egg-info/dependency_links.txt` (PLAINTEXT | Tier 1)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 25.695
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyopenssl-26.0.0/src/pyOpenSSL.egg-info/requires.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 14 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 25.695
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyopenssl-26.0.0/src/pyOpenSSL.egg-info/top_level.txt` (PLAINTEXT | Tier 1)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 25.695
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `pyopenssl-26.0.0/tests/test_util.py` (PYTHON) | Magnitude: 4.06 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 5), Test Assertions (test: 3), Public / Exported Surface (api: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `pyopenssl-26.0.0/src/OpenSSL/SSL.py` (PYTHON) | Magnitude: 1684.16 | Delta: **0.141** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1583), Variable Declarations (core_var_decl: 400), Structural Keywords (return/def/void/export) (structural_boundaries: 379), State Mutation (state_mutation: 374)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pyopenssl-26.0.0/src/OpenSSL/SSL.py` -> **Severity: 1.083** (Bridge: 0.0108 * Flux: 99.9999%)
- `pyopenssl-26.0.0/src/OpenSSL/debug.py` -> **Severity: 0.084** (Bridge: 0.005 * Flux: 16.7982%)
- `pyopenssl-26.0.0/src/OpenSSL/crypto.py` -> **Severity: 0.083** (Bridge: 0.0008 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pyopenssl-26.0.0/src/OpenSSL/_util.py` -> **Severity: 20.0** (Embedded: 0.25 * Error Risk: 80.0%)
- `pyopenssl-26.0.0/src/OpenSSL/SSL.py` -> **Severity: 11.9** (Embedded: 0.1667 * Error Risk: 71.3994%)
- `pyopenssl-26.0.0/src/OpenSSL/crypto.py` -> **Severity: 10.515** (Embedded: 0.144 * Error Risk: 73.0184%)
- `pyopenssl-26.0.0/src/OpenSSL/version.py` -> **Severity: 6.75** (Embedded: 0.12 * Error Risk: 56.2528%)
- `pyopenssl-26.0.0/tests/util.py` -> **Severity: 2.051** (Embedded: 0.04 * Error Risk: 51.2854%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pyopenssl-26.0.0/src/OpenSSL/SSL.py` -> **Severity: 2909.269** (Blast Radius: 79.271 * Doc Risk: 36.7003%)
- `pyopenssl-26.0.0/src/OpenSSL/_util.py` -> **Severity: 2629.569** (Blast Radius: 184.07 * Doc Risk: 14.2857%)
- `pyopenssl-26.0.0/doc/Makefile` -> **Severity: 2569.5** (Blast Radius: 25.695 * Doc Risk: 100.0%)
- `pyopenssl-26.0.0/noxfile.py` -> **Severity: 1856.464** (Blast Radius: 25.695 * Doc Risk: 72.25%)
- `pyopenssl-26.0.0/src/OpenSSL/crypto.py` -> **Severity: 1785.991** (Blast Radius: 69.786 * Doc Risk: 25.5924%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2481 call pairs -- scoped 46.1%, unique 0.0%, ambiguous 0.7%, external 53.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 2481 | 46.1% | 0.0% | 0.7% | 53.2% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 12 source files by call graph, 0 headers by include count, 14 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pyopenssl-26.0.0/src/OpenSSL/_util.py` | 3 | 20 | 72 |
| `pyopenssl-26.0.0/src/OpenSSL/crypto.py` | 2 | 72 | 126 |
| `pyopenssl-26.0.0/src/OpenSSL/SSL.py` | 1 | 212 | 225 |
| `pyopenssl-26.0.0/src/OpenSSL/rand.py` | 1 | 1 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| cryptography | 6 | 13 | 0 |
| pytest | 4 | 4 | 0 |
| cffi | 1 | 1 | 0 |
| nox | 1 | 1 | 0 |
| pretend | 1 | 1 | 0 |
| setuptools | 1 | 1 | 0 |
| typing_extensions | 1 | 1 | 0 |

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
