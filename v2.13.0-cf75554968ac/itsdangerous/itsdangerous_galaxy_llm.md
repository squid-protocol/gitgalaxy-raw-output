# ARCHITECTURAL_BRIEF: itsdangerous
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
- **Scope:** 24 analyzed artifact(s), 1105 LOC.
- **Load-bearing artifact:** `itsdangerous-2.2.0/src/itsdangerous/exc.py` -- 10 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `itsdangerous-2.2.0/src/itsdangerous/__init__.py` -- pulls in 10 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `itsdangerous-2.2.0/src/itsdangerous/serializer.py` at magnitude 197.32 (structural weight, not risk).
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
| Total Artifacts | 46 |
| Analyzed Artifacts (Scanned) | 24 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 22 |
| Total LOC | 1105 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 52.2% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.12 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3326 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.2653 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 15 | 1056 | 62.5% |
| M4 | 5 | 14 | 20.8% |
| PLAINTEXT | 1 | 0 | 4.2% |
| MARKDOWN | 1 | 0 | 4.2% |
| MAKEFILE | 1 | 9 | 4.2% |
| BATCH | 1 | 26 | 4.2% |

## 4.1 SOURCE ENCODINGS
All 24 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 33%, Declarative / Non-Code 21%, Large Core Modules (2) 12%, Parameter Forwarders Files 12%, Compute Cores Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 22 | 91.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 8.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 22*

**Composition by Extension & Reason:**
- `.rst`: 11x Excluded (Unsupported Extension: '.rst')
- `.txt`: 1x Excluded (Machine-Generated Source Code Signature: 13 LOC), 1x Excluded (Machine-Generated Source Code Signature: 179 LOC), 1x Excluded (Machine-Generated Source Code Signature: 58 LOC)
- `.png`: 2x Excluded (Explicitly Denied Extension: '.png')
- `no_extension`: 1x Unsupported Format (.undeterminable)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 44.0 | 9.8 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 27.9 | 14.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 37.8 | 4.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.2 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 74.2 | 25.9 | 8.7 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 28.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 54.9 | 60.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 15 | 7 | 2 | `itsdangerous-2.2.0/src/itsdangerous/timed.py` |
| cleanup | 20 | 4 | 4 | `itsdangerous-2.2.0/tests/test_itsdangerous/test_timed.py` |
| guards | 108 | 10 | 17 | `itsdangerous-2.2.0/tests/test_itsdangerous/test_serializer.py` |
| danger | 59 | 7 | 10 | `itsdangerous-2.2.0/tests/test_itsdangerous/test_serializer.py` |
| concurrency | 5 | 3 | 1 | `itsdangerous-2.2.0/src/itsdangerous/serializer.py` |
| connectivity | 126 | 13 | 15 | `itsdangerous-2.2.0/tests/test_itsdangerous/test_serializer.py` |
| io | 3 | 1 | 0 | `itsdangerous-2.2.0/src/itsdangerous/serializer.py` |
| crypto | 4 | 3 | 1 | `itsdangerous-2.2.0/src/itsdangerous/signer.py` |
| ipc | 0 | 0 | 0 | - |
| time | 5 | 2 | 0 | `itsdangerous-2.2.0/tests/test_itsdangerous/test_timed.py` |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 0 | 0 | 0 | - |
| tests | 80 | 5 | 21 | `itsdangerous-2.2.0/tests/test_itsdangerous/test_serializer.py` |
| docs | 48 | 7 | 8 | `itsdangerous-2.2.0/src/itsdangerous/serializer.py` |
| debt | 3 | 3 | 1 | `itsdangerous-2.2.0/src/itsdangerous/serializer.py` |
| mutation | 459 | 15 | 61 | `itsdangerous-2.2.0/src/itsdangerous/serializer.py` |
| dead_code | 7 | 4 | 1 | `itsdangerous-2.2.0/tests/test_itsdangerous/test_encoding.py` |
| credential | 0 | 0 | 0 | - |
| threat | 23 | 6 | 4 | `itsdangerous-2.2.0/tests/test_itsdangerous/test_encoding.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `itsdangerous-2.2.0/src/itsdangerous/serializer.py` (Hits: 3)
- `itsdangerous-2.2.0/LICENSE.txt` (Hits: 0)
- `itsdangerous-2.2.0/README.md` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **exc.py** (`itsdangerous-2.2.0/src/itsdangerous/exc.py`) — 10 inbound connections
2. **encoding.py** (`itsdangerous-2.2.0/src/itsdangerous/encoding.py`) — 6 inbound connections
3. **signer.py** (`itsdangerous-2.2.0/src/itsdangerous/signer.py`) — 6 inbound connections
4. **serializer.py** (`itsdangerous-2.2.0/src/itsdangerous/serializer.py`) — 4 inbound connections
5. **timed.py** (`itsdangerous-2.2.0/src/itsdangerous/timed.py`) — 3 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **__init__.py** (`itsdangerous-2.2.0/src/itsdangerous/__init__.py`) — 10 outbound dependencies
2. **timed.py** (`itsdangerous-2.2.0/src/itsdangerous/timed.py`) — 9 outbound dependencies
3. **test_serializer.py** (`itsdangerous-2.2.0/tests/test_itsdangerous/test_serializer.py`) — 9 outbound dependencies
4. **test_timed.py** (`itsdangerous-2.2.0/tests/test_itsdangerous/test_timed.py`) — 9 outbound dependencies
5. **serializer.py** (`itsdangerous-2.2.0/src/itsdangerous/serializer.py`) — 8 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `unsign` **(Many-Argument Workhorses)** (@ `itsdangerous-2.2.0/src/itsdangerous/timed.py`) -> Impact: **28.9** | LOC: 87
- `__init__` **(Many-Argument Workhorses)** (@ `itsdangerous-2.2.0/src/itsdangerous/serializer.py`) -> Impact: **23.2** | LOC: 45
- `__init__` **(Many-Argument Workhorses)** (@ `itsdangerous-2.2.0/src/itsdangerous/signer.py`) -> Impact: **22.0** | LOC: 45
- `derive_key` **(Compute Cores)** (@ `itsdangerous-2.2.0/src/itsdangerous/signer.py`) -> Impact: **15.5** | LOC: 32
  * *Intent:* """This method is called to derive the key. The default key derivation choices can be overridden here. Key derivation is not intended to be used as a ...
- `iter_unsigners` **(Defensive Guards)** (@ `itsdangerous-2.2.0/src/itsdangerous/serializer.py`) -> Impact: **13.2** | LOC: 21
  * *Intent:* """Iterates over all signers to be tried for unsigning. Starts with the configured signer, then constructs each signer specified in ``fallback_signers...
- `_loads_unsafe_impl` **(Stateful Encapsulated Methods)** (@ `itsdangerous-2.2.0/src/itsdangerous/serializer.py`) -> Impact: **11.2** | LOC: 29
- `load_payload` **(Many-Argument Workhorses)** (@ `itsdangerous-2.2.0/src/itsdangerous/serializer.py`) -> Impact: **9.3** | LOC: 27
- `loads` **(Many-Argument Workhorses)** (@ `itsdangerous-2.2.0/src/itsdangerous/timed.py`) -> Impact: **9.1** | LOC: 36
  * *Intent:* # TODO: Signature is incompatible because parameters were added # before salt.
- `load_payload` **(Many-Argument Workhorses)** (@ `itsdangerous-2.2.0/src/itsdangerous/url_safe.py`) -> Impact: **8.9** | LOC: 31
- `verify_signature` **(Defensive Guards)** (@ `itsdangerous-2.2.0/src/itsdangerous/signer.py`) -> Impact: **6.8** | LOC: 16
  * *Intent:* """Verifies the signature for the given value."""

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `itsdangerous-2.2.0/src/itsdangerous` | 8 | 570.7 | 21.4% | 8.57% |
| `itsdangerous-2.2.0/tests/test_itsdangerous` | 6 | 269.12 | 7.45% | 0.0% |
| `itsdangerous-2.2.0/requirements` | 5 | 57.28 | 0.0% | 0.0% |
| `itsdangerous-2.2.0/docs` | 3 | 56.92 | 0.0% | 12.58% |
| `itsdangerous-2.2.0` | 2 | 2.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `itsdangerous-2.2.0/docs/Makefile` -> **37.7541%** Exposure
- `itsdangerous-2.2.0/src/itsdangerous/__init__.py` -> **37.7541%** Exposure
- `itsdangerous-2.2.0/src/itsdangerous/signer.py` -> **10.9411%** Exposure
- `itsdangerous-2.2.0/src/itsdangerous/timed.py` -> **10.5992%** Exposure
- `itsdangerous-2.2.0/src/itsdangerous/serializer.py` -> **9.2897%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `itsdangerous-2.2.0/docs/conf.py` -> **100.0%** Exposure
- `itsdangerous-2.2.0/src/itsdangerous/signer.py` -> **100.0%** Exposure
- `itsdangerous-2.2.0/src/itsdangerous/url_safe.py` -> **100.0%** Exposure
- `itsdangerous-2.2.0/src/itsdangerous/serializer.py` -> **99.9954%** Exposure
- `itsdangerous-2.2.0/src/itsdangerous/timed.py` -> **99.9846%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `itsdangerous-2.2.0/tests/test_itsdangerous/test_encoding.py` -> **4** Orphaned Functions | **0** Duplicates
- `itsdangerous-2.2.0/docs/Makefile` -> **1** Orphaned Functions | **0** Duplicates
- `itsdangerous-2.2.0/src/itsdangerous/__init__.py` -> **1** Orphaned Functions | **0** Duplicates
- `itsdangerous-2.2.0/tests/test_itsdangerous/test_url_safe.py` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `65` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `itsdangerous-2.2.0/src/itsdangerous/serializer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.562)
- **Top Global Matches:** file_cluster_5: 6.562, file_cluster_12: 9.914, file_cluster_0: 9.964
- **Magnitude:** 197.32 | **LOC:** 407 | **CtrlFlow:** 10.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 52.902; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (64.1%), Connectivity (formerly Api Exposure) (53.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 23.2)
  * `iter_unsigners` **(Defensive Guards)** (Impact: 13.2)
    * *Intent:* """Iterates over all signers to be tried for unsigning. Starts with the configured signer, then cons...
  * `_loads_unsafe_impl` **(Stateful Encapsulated Methods)** (Impact: 11.2)
  * `load_payload` **(Many-Argument Workhorses)** (Impact: 9.3)
  * `loads` **(Defensive Guards)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 24`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 15`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 52.902
  * `Betweenness (structural):` 0.001976 | `Closeness (structural):` 0.195652
  * `Imports (Out-Degree: 3):` .encoding, .exc, .signer, __future__, collections.abc, json, typing, typing_extensions
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `itsdangerous-2.2.0/src/itsdangerous/signer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.669)
- **Top Global Matches:** file_cluster_12: 6.669, file_cluster_5: 8.136, file_cluster_15: 8.355
- **Magnitude:** 147.18 | **LOC:** 267 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **7**; blast radius 80.038; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.1%), Connectivity (formerly Api Exposure) (60.8%)
- **Documentation Coverage:** 26.9231% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 22.0)
  * `derive_key` **(Compute Cores)** (Impact: 15.5)
    * *Intent:* """This method is called to derive the key. The default key derivation choices can be overridden her...
  * `verify_signature` **(Defensive Guards)** (Impact: 6.8)
    * *Intent:* """Verifies the signature for the given value."""
  * `unsign` **(Compute Cores)** (Impact: 5.8)
    * *Intent:* """Unsigns the given string."""
  * `_make_keys_list` **(Encapsulated Accessors)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 21`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 80.038
  * `Betweenness (structural):` 0.003953 | `Closeness (structural):` 0.278261
  * `Imports (Out-Degree: 2):` .encoding, .exc, __future__, collections.abc, hashlib, hmac, typing
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `itsdangerous-2.2.0/tests/test_itsdangerous/test_serializer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.323)
- **Top Global Matches:** file_cluster_7: 8.323, file_cluster_5: 8.802, file_cluster_14: 10.105
- **Magnitude:** 110.72 | **LOC:** 198 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 36.949; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Connectivity (formerly Api Exposure) (74.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (20.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_iter_unsigners` **(Defensive Guards)** (Impact: 4.9)
  * `test_file` **(Defensive Guards)** (Impact: 4.5)
  * `coerce_str` **(Generic / Templated Code)** (Impact: 3.7)
  * `test_loads_unsafe` **(Defensive Guards)** (Impact: 3.0)
  * `test_changed_value` **(Annotated & Test Methods)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Test Assertions `test: 23`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 36.949
  * `Betweenness (structural):` 0.003623 | `Closeness (structural):` 0.086957
  * `Imports (Out-Degree: 3):` functools, hashlib, io, itsdangerous.exc, itsdangerous.serializer, itsdangerous.signer, pickle, pytest...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `itsdangerous-2.2.0/src/itsdangerous/timed.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.63)
- **Top Global Matches:** file_cluster_5: 6.63, file_cluster_12: 7.578, file_cluster_7: 9.405
- **Magnitude:** 108.62 | **LOC:** 229 | **CtrlFlow:** 8.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 39.424; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (60.2%), Guard Balance (formerly Safety Score) (59.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unsign` **(Many-Argument Workhorses)** (Impact: 28.9)
  * `loads` **(Many-Argument Workhorses)** (Impact: 9.1)
    * *Intent:* # TODO: Signature is incompatible because parameters were added # before salt.
  * `loads_unsafe` **(Generic / Templated Code)** (Impact: 2.6)
  * `unsign` **(Generic / Templated Code)** (Impact: 2.5)
    * *Intent:* # Ignore overlapping signatures check, return_timestamp is the only # parameter that affects the ret...
  * `unsign` **(Generic / Templated Code)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 18`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 39.424
  * `Betweenness (structural):` 0.002964 | `Closeness (structural):` 0.13913
  * `Imports (Out-Degree: 4):` .encoding, .exc, .serializer, .signer, __future__, collections.abc, datetime, time...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `itsdangerous-2.2.0/tests/test_itsdangerous/test_signer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.788)
- **Top Global Matches:** file_cluster_13: 7.788, file_cluster_15: 7.964, file_cluster_11: 8.058
- **Magnitude:** 65.82 | **LOC:** 110 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 29.977; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (62.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (32.9%), Complexity Load (formerly Cognitive Load) (24.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_algorithm` **(Defensive Guards)** (Impact: 4.3)
  * `test_broken_signature` **(Defensive Guards)** (Impact: 2.2)
  * `get_signature` **(Parameter Forwarders)** (Impact: 2.1)
  * `test_no_separator` **(Defensive Guards)** (Impact: 2.1)
  * `test_changed_value` **(Defensive Guards)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Test Assertions `test: 22`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 29.977
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.057971
  * `Imports (Out-Degree: 2):` functools, hashlib, itsdangerous.exc, itsdangerous.signer, pytest
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `itsdangerous-2.2.0/src/itsdangerous/url_safe.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.582)
- **Top Global Matches:** file_cluster_12: 7.582, file_cluster_7: 8.378, file_cluster_5: 9.723
- **Magnitude:** 56.84 | **LOC:** 84 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 35.066; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (73.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (49.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load_payload` **(Many-Argument Workhorses)** (Impact: 8.9)
  * `dump_payload` **(Compute Cores)** (Impact: 5.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 35.066
  * `Betweenness (structural):` 0.008564 | `Closeness (structural):` 0.086957
  * `Imports (Out-Degree: 5):` ._json, .encoding, .exc, .serializer, .timed, __future__, typing, zlib
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `itsdangerous-2.2.0/tests/test_itsdangerous/test_timed.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.449)
- **Top Global Matches:** file_cluster_13: 7.449, file_cluster_15: 8.942, file_cluster_11: 9.09
- **Magnitude:** 55.96 | **LOC:** 116 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 31.58; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (67.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (29.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_max_age` **(Defensive Guards)** (Impact: 3.0)
  * `test_max_age` **(Defensive Guards)** (Impact: 2.7)
  * `test_return_payload` **(Defensive Guards)** (Impact: 2.4)
  * `test_timestamp_missing` **(Defensive Guards)** (Impact: 2.2)
  * `test_malformed_timestamp` **(Defensive Guards)** (Impact: 2.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Test Assertions `test: 21`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 31.58
  * `Betweenness (structural):` 0.004611 | `Closeness (structural):` 0.043478
  * `Imports (Out-Degree: 5):` datetime, freezegun, functools, itsdangerous.exc, itsdangerous.signer, itsdangerous.timed, pytest, test_itsdangerous.test_serializer...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `itsdangerous-2.2.0/docs/conf.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.055)
- **Top Global Matches:** file_cluster_2: 2.055, file_cluster_17: 4.627, file_cluster_13: 5.542
- **Magnitude:** 37.92 | **LOC:** 56 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 24.608; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (65.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`
* *Risk/State:* State Mutation `state_mutation: 22`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.608
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` pallets_sphinx_themes
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `itsdangerous-2.2.0/src/itsdangerous/encoding.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.535)
- **Top Global Matches:** file_cluster_12: 6.535, file_cluster_7: 8.067, file_cluster_5: 9.381
- **Magnitude:** 26.6 | **LOC:** 55 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **6**; blast radius 101.897; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Guard Balance (formerly Safety Score) (54.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (34.4%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `want_bytes` **(Defensive Guards)** (Impact: 4.3)
  * `base64_decode` **(Defensive Guards)** (Impact: 2.0)
    * *Intent:* """Base64 decode a URL-safe string of bytes or text. The result is bytes. """
  * `base64_encode` **(Parameter Forwarders)** (Impact: 1.7)
    * *Intent:* """Base64 encode a string of bytes or text. The resulting bytes are safe to use in URLs. """
  * `int_to_bytes` **(Parameter Forwarders)** (Impact: 1.5)
  * `bytes_to_int` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 8`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 101.897
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.310559
  * `Imports (Out-Degree: 1):` .exc, __future__, base64, string, struct, typing
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `itsdangerous-2.2.0/src/itsdangerous/exc.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.593)
- **Top Global Matches:** file_cluster_15: 5.593, file_cluster_2: 6.963, file_cluster_11: 7.128
- **Magnitude:** 24.26 | **LOC:** 107 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **3**; blast radius 217.087; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (65.7%), Guard Balance (formerly Safety Score) (50.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (31.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.2)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 3.1)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.5)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.3)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 217.087
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.438406
  * `Imports (Out-Degree: 0):` __future__, datetime, typing
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `itsdangerous-2.2.0/tests/test_itsdangerous/test_encoding.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.327)
- **Top Global Matches:** file_cluster_13: 6.327, file_cluster_11: 8.757, file_cluster_2: 8.849
- **Magnitude:** 15.96 | **LOC:** 38 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 24.608; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (37.4%), Connectivity (formerly Api Exposure) (8.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_int_bytes` **(Annotated & Test Methods)** (Impact: 2.0)
  * `test_base64` **(Annotated & Test Methods)** (Impact: 1.7)
  * `test_want_bytes` **(Annotated & Test Methods)** (Impact: 1.6)
  * `test_base64_bad` **(Annotated & Test Methods)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 9`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 24.608
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` itsdangerous.encoding, itsdangerous.exc, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `itsdangerous-2.2.0/docs/make.bat` (BATCH | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 1.979)
- **Top Global Matches:** file_cluster_2: 1.979, file_cluster_17: 4.933, file_cluster_13: 6.213
- **Magnitude:** 15.52 | **LOC:** 36 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.608
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `itsdangerous-2.2.0/requirements/dev.in` (M4 | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.266)
- **Top Global Matches:** file_cluster_2: 2.266, file_cluster_17: 5.005, file_cluster_13: 6.316
- **Magnitude:** 12.6 | **LOC:** 6 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.608
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `itsdangerous-2.2.0/requirements/docs.in` (M4 | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.377)
- **Top Global Matches:** file_cluster_2: 2.377, file_cluster_17: 5.057, file_cluster_13: 6.354
- **Magnitude:** 11.56 | **LOC:** 4 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.608
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `itsdangerous-2.2.0/requirements/typing.in` (M4 | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.377)
- **Top Global Matches:** file_cluster_2: 2.377, file_cluster_17: 5.057, file_cluster_13: 6.354
- **Magnitude:** 11.56 | **LOC:** 4 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.608
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `itsdangerous-2.2.0/requirements/tests.in` (M4 | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.464)
- **Top Global Matches:** file_cluster_2: 2.464, file_cluster_17: 5.099, file_cluster_13: 6.386
- **Magnitude:** 11.04 | **LOC:** 3 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.608
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `itsdangerous-2.2.0/tests/test_itsdangerous/__init__.py` (PYTHON | Tier 1.5)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.608
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `itsdangerous-2.2.0/requirements/build.in` (M4 | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 10.52 | **LOC:** 2 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.608
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `itsdangerous-2.2.0/tests/test_itsdangerous/test_url_safe.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.771)
- **Top Global Matches:** file_cluster_13: 5.771, file_cluster_11: 8.67, file_cluster_2: 8.902
- **Magnitude:** 10.14 | **LOC:** 25 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 24.608; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (9.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `value` **(Annotated & Test Methods)** (Impact: 1.8)
  * `serializer_factory` **(Annotated & Test Methods)** (Impact: 1.5)
  * `serializer_factory` **(Annotated & Test Methods)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 24.608
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` functools, itsdangerous.url_safe, pytest, test_itsdangerous.test_serializer, test_itsdangerous.test_timed
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `itsdangerous-2.2.0/src/itsdangerous/_json.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.332)
- **Top Global Matches:** file_cluster_13: 5.332, file_cluster_2: 7.955, file_cluster_11: 8.17
- **Magnitude:** 5.64 | **LOC:** 19 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 30.569; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (21.2%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dumps` **(Annotated & Test Methods)** (Impact: 1.9)
  * `loads` **(Annotated & Test Methods)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 30.569
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.078261
  * `Imports (Out-Degree: 0):` __future__, json, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `itsdangerous-2.2.0/src/itsdangerous/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.768)
- **Top Global Matches:** file_cluster_15: 7.768, file_cluster_2: 8.615, file_cluster_11: 8.685
- **Magnitude:** 4.24 | **LOC:** 39 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 24.608; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (37.8%), Complexity Load (formerly Cognitive Load) (7.4%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__getattr__` **(Compute Cores)** (Impact: 3.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Imports & Includes `import: 21`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 24.608
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` .encoding, .exc, .serializer, .signer, .timed, .url_safe, __future__, importlib.metadata...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `itsdangerous-2.2.0/docs/Makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.273)
- **Top Global Matches:** file_cluster_2: 5.273, file_cluster_11: 6.763, file_cluster_13: 6.856
- **Magnitude:** 3.48 | **LOC:** 20 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (37.8%), Connectivity (formerly Api Exposure) (3.5%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `help` **(I/O & Config Routines)** (Impact: 1.2)
    * *Intent:* # Put it first so that "make" without argument is like "make help".
  * `%` **(I/O & Config Routines)** (Impact: 1.1)
    * *Intent:* # Catch-all target: route all unknown targets to Sphinx using the new # "make mode" option. $(O) is ...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Function Declarations `func_start: 2`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.608
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `itsdangerous-2.2.0/LICENSE.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 29 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.608
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `itsdangerous-2.2.0/README.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 41 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.608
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

- `itsdangerous-2.2.0/src/itsdangerous/url_safe.py` -> **Severity: 0.856** (Bridge: 0.0086 * Flux: 100.0%)
- `itsdangerous-2.2.0/src/itsdangerous/signer.py` -> **Severity: 0.395** (Bridge: 0.004 * Flux: 100.0%)
- `itsdangerous-2.2.0/src/itsdangerous/timed.py` -> **Severity: 0.296** (Bridge: 0.003 * Flux: 99.9846%)
- `itsdangerous-2.2.0/src/itsdangerous/serializer.py` -> **Severity: 0.198** (Bridge: 0.002 * Flux: 99.9954%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `itsdangerous-2.2.0/src/itsdangerous/exc.py` -> **Severity: 22.171** (Embedded: 0.4384 * Error Risk: 50.5714%)
- `itsdangerous-2.2.0/src/itsdangerous/signer.py` -> **Severity: 18.404** (Embedded: 0.2783 * Error Risk: 66.1379%)
- `itsdangerous-2.2.0/src/itsdangerous/encoding.py` -> **Severity: 16.988** (Embedded: 0.3106 * Error Risk: 54.7004%)
- `itsdangerous-2.2.0/src/itsdangerous/serializer.py` -> **Severity: 12.537** (Embedded: 0.1957 * Error Risk: 64.0805%)
- `itsdangerous-2.2.0/src/itsdangerous/timed.py` -> **Severity: 8.338** (Embedded: 0.1391 * Error Risk: 59.9304%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `itsdangerous-2.2.0/src/itsdangerous/exc.py` -> **Severity: 21708.7** (Blast Radius: 217.087 * Doc Risk: 100.0%)
- `itsdangerous-2.2.0/src/itsdangerous/encoding.py` -> **Severity: 6113.82** (Blast Radius: 101.897 * Doc Risk: 60.0%)
- `itsdangerous-2.2.0/tests/test_itsdangerous/test_serializer.py` -> **Severity: 3694.9** (Blast Radius: 36.949 * Doc Risk: 100.0%)
- `itsdangerous-2.2.0/src/itsdangerous/url_safe.py` -> **Severity: 3506.6** (Blast Radius: 35.066 * Doc Risk: 100.0%)
- `itsdangerous-2.2.0/src/itsdangerous/serializer.py` -> **Severity: 3174.12** (Blast Radius: 52.902 * Doc Risk: 60.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 316 call pairs -- scoped 52.5%, unique 0.0%, ambiguous 3.5%, external 44.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 316 | 52.5% | 0.0% | 3.5% | 44.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 14 source files by call graph, 0 headers by include count, 10 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `itsdangerous-2.2.0/src/itsdangerous/encoding.py` | 5 | 20 | 16 |
| `itsdangerous-2.2.0/src/itsdangerous/exc.py` | 5 | 5 | 5 |
| `itsdangerous-2.2.0/src/itsdangerous/signer.py` | 3 (+2 possible) | 6 | 5 |
| `itsdangerous-2.2.0/src/itsdangerous/serializer.py` | 2 (+1 possible) | 4 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 5 | 5 | 0 |
| freezegun | 1 | 1 | 0 |
| pallets_sphinx_themes | 1 | 1 | 0 |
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
