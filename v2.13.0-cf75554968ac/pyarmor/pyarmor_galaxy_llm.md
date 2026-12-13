# ARCHITECTURAL_BRIEF: pyarmor
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/dashingsoft/pyarmor.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 93 analyzed artifact(s), 8428 LOC.
- **Load-bearing artifact:** `tests/test-header.sh` -- 9 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `tests/test-pyarmor.py` -- pulls in 13 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/product.key` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 263 |
| Analyzed Artifacts (Scanned) | 93 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 170 |
| Total LOC | 8428 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 35.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.8163 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.6318 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.0625 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 7 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 55 | 3284 | 59.1% |
| SHELL | 16 | 4568 | 17.2% |
| PLAINTEXT | 11 | 3 | 11.8% |
| MARKDOWN | 6 | 0 | 6.5% |
| MAKEFILE | 4 | 513 | 4.3% |
| C | 1 | 60 | 1.1% |

## 4.1 SOURCE ENCODINGS
> 1 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 86 |
| unknown | unknown | 3 |
| utf-8 | bom | 3 |
| cp1252 | cp1252-fallback | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 40%, Parameter Forwarders Files 24%, Declarative / Non-Code 14%, Large Core Modules 6%, Large Core Modules (3) 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 76 | 81.7% |
| Unknown | 3 | 3.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 14 | 15.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 170*

**Composition by Extension & Reason:**
- `.py`: 83x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 287 LOC), 1x Excluded (Saturation: Line 2 exceeds 500 chars)
- `.rst`: 32x Excluded (Unsupported Extension: '.rst'), 21x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.bat`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.sh`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.txt`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.pt`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.02`: 1x Excluded (Unsupported Extension: '.02')
- `.cfg`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.tri`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.zip`: 1x Excluded (Explicitly Denied Extension: '.zip')
- `.lic`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 81.3 | 18.2 | 11.8 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 98.5 | 47.8 | 54.2 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 10.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.0 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 52.8 | 9.2 | 5.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 5.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 28.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 91.7 | 2.7 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 3.0 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 63.4 | 1.8 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 55.1 | 65.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 68.3 | 1.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 18 | 5 | 0 | `plugins/extra_hdinfo.c` |
| cleanup | 146 | 33 | 4 | `tests/test-sppmode.py` |
| guards | 164 | 30 | 3 | `tests/test-sppmode.py` |
| danger | 1768 | 38 | 23 | `tests/function-test.sh` |
| concurrency | 91 | 22 | 3 | `tests/function-test.sh` |
| connectivity | 400 | 48 | 13 | `tests/test-sppmode.py` |
| io | 1090 | 32 | 13 | `tests/function-test.sh` |
| crypto | 1 | 1 | 0 | `plugins/check_multi_mac.py` |
| ipc | 25 | 14 | 1 | `tests.8/Makefile` |
| time | 21 | 7 | 0 | `plugins/check_ntp_time.py` |
| serialization | 3 | 2 | 0 | `tests.8/Makefile` |
| regex | 50 | 9 | 0 | `tests/integration-test.sh` |
| events | 19 | 4 | 0 | `tests/Makefile` |
| tests | 399 | 14 | 1 | `tests/test-sppmode.py` |
| docs | 60 | 8 | 0 | `plugins/check_ntp_time.py` |
| debt | 473 | 42 | 12 | `tests/function-test.sh` |
| mutation | 2327 | 60 | 64 | `tests/test-sppmode.py` |
| dead_code | 213 | 23 | 8 | `tests/test-sppmode.py` |
| credential | 2 | 2 | 0 | `tests/function-test.sh` |
| threat | 1 | 1 | 0 | `plugins/check_multi_mac.py` |
| ml_ai | 9 | 2 | 0 | `tests/test-header.sh` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/function-test.sh` (Hits: 463)
- `tests/integration-test.sh` (Hits: 152)
- `tests/accept-test.sh` (Hits: 120)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **test-header.sh** (`tests/test-header.sh`) — 9 inbound connections
2. **script_factory.py** (`tests.9/script_factory.py`) — 2 inbound connections
3. **pub_foo.py** (`tests/data/pub_foo.py`) — 2 inbound connections
4. **ReleasePlan.md** (`docs/ReleasePlan.md`) — 1 inbound connections
5. **LICENSE.7** (`LICENSE.7`) — 1 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test-pyarmor.py** (`tests/test-pyarmor.py`) — 13 outbound dependencies
2. **test-trial-pyarmor.py** (`tests/test-trial-pyarmor.py`) — 12 outbound dependencies
3. **test-sppmode.py** (`tests/test-sppmode.py`) — 8 outbound dependencies
4. **gh.py** (`gh.py`) — 7 outbound dependencies
5. **accept_test.py** (`tests.8/accept_test.py`) — 7 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `test_list_comp` **(Compute Cores)** (@ `tests/test-sppmode.py`) -> Impact: **21.9** | LOC: 14
- `test_set_comp` **(Compute Cores)** (@ `tests/test-sppmode.py`) -> Impact: **21.9** | LOC: 14
- `do_ud` **(Compute Cores)** (@ `gh.py`) -> Impact: **21.0** | LOC: 39
- `test_boolop` **(Compute Cores)** (@ `tests/test-sppmode.py`) -> Impact: **19.1** | LOC: 14
- `test_dict_comp` **(Compute Cores)** (@ `tests/test-sppmode.py`) -> Impact: **19.0** | LOC: 12
- `query_interface_mac_address` **(Stateful Encapsulated Methods)** (@ `plugins/extra_hdinfo.c`) -> Impact: **13.9** | LOC: 38
- `test_with_statement` **(Compute Cores)** (@ `tests/test-sppmode.py`) -> Impact: **12.6** | LOC: 83
- `test_raise_in_while` **(Defensive Guards)** (@ `tests/test-sppmode.py`) -> Impact: **12.0** | LOC: 43
- `do_vd` **(Compute Cores)** (@ `gh.py`) -> Impact: **11.8** | LOC: 28
- `ref_id_to_text` **(Compute Cores)** (@ `plugins/check_ntp_time.py`) -> Impact: **11.7** | LOC: 27
  * *Intent:* """Convert a reference clock identifier to text according to its stratum. Parameters: ref_id -- reference clock indentifier stratum -- NTP stratum Ret...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src` | 3 | 15000.0 | 0.0% | 0.0% |
| `tests` | 18 | 2714.0 | 21.03% | 0.0% |
| `tests.8` | 5 | 492.64 | 39.91% | 66.69% |
| `plugins` | 9 | 343.94 | 28.1% | 8.39% |
| `__monolith__` | 7 | 335.06 | 9.54% | 13.56% |
| `tests.9` | 5 | 283.98 | 28.65% | 43.55% |
| `docs` | 7 | 76.12 | 1.27% | 0.0% |
| `tests.8/samples` | 5 | 72.82 | 18.47% | 0.0% |
| `tests.8/samples/pyfeatures` | 4 | 46.66 | 7.65% | 20.44% |
| `tests.8/samples/joker` | 3 | 41.8 | 17.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `tests.8/test_pack.py` -> **99.9859%** Exposure
- `tests.9/accept_test.py` -> **99.9797%** Exposure
- `tests.8/accept_test.py` -> **99.9776%** Exposure
- `tests.9/accept_test_nogil.py` -> **99.972%** Exposure
- `tests.8/test_pyfeatures.py` -> **99.9166%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `gh.py` -> **100.0%** Exposure
- `plugins/check_multi_mac.py` -> **100.0%** Exposure
- `tests.8/test_pyfeatures.py` -> **100.0%** Exposure
- `tests.8/accept_test.py` -> **99.9999%** Exposure
- `tests.8/samples/joker/fibo.py` -> **99.9994%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/test-sppmode.py` -> **48** Orphaned Functions | **4** Duplicates
- `tests.8/accept_test.py` -> **35** Orphaned Functions | **0** Duplicates
- `tests/test-pyarmor.py` -> **24** Orphaned Functions | **0** Duplicates
- `gh.py` -> **14** Orphaned Functions | **0** Duplicates
- `tests.9/accept_test.py` -> **11** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `tests/system-test.sh` -> **68.2759%** Exposure
- `tests/function-test.sh` -> **13.8027%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `152` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/product.key` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/public.key` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/pyshield.key` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test-sppmode.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.526)
- **Top Global Matches:** file_cluster_12: 6.526, file_cluster_15: 8.628, file_cluster_11: 9.357
- **Magnitude:** 661.2 | **LOC:** 741 | **CtrlFlow:** 15.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 8.092; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.1%), Complexity Load (formerly Cognitive Load) (44.2%), Connectivity (formerly Api Exposure) (13.1%)
- **Documentation Coverage:** 98.7805% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_list_comp` **(Compute Cores)** (Impact: 21.9)
  * `test_set_comp` **(Compute Cores)** (Impact: 21.9)
  * `test_boolop` **(Compute Cores)** (Impact: 19.1)
  * `test_dict_comp` **(Compute Cores)** (Impact: 19.0)
  * `test_with_statement` **(Compute Cores)** (Impact: 12.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 58 instances
* *State Mutation (weighted view):* 252
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 216`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 136`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 48`
* *Architecture:* Public / Exported Surface `api: 80`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 1`, Test Assertions `test: 180`, Resource Cleanup (close/free/dispose) `cleanup: 29`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` decimal, gc, os, os.path, sys, tempfile, unittest, weakref
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/integration-test.sh` (SHELL | Tier 0)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.716)
- **Top Global Matches:** file_cluster_7: 7.716, file_cluster_12: 9.193, file_cluster_14: 9.529
- **Magnitude:** 394.34 | **LOC:** 1109 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Complexity Load (formerly Cognitive Load) (20.7%), Dead Code Surface (formerly Dead Code) (14.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `csih_stacktrace` **(I/O & Config Routines)** (Impact: 7.1)
    * *Intent:* # ====================================================================== # Routine: csih_stacktrace ...
  * `next_month` **(I/O & Config Routines)** (Impact: 5.8)
    * *Intent:* # ====================================================================== # Routine: next_month # Pri...
  * `csih_error_multi` **(Defensive Guards)** (Impact: 5.0)
    * *Intent:* # ====================================================================== # Routine: csih_error_multi...
  * `csih_error` **(Defensive Guards)** (Impact: 3.4)
    * *Intent:* # ====================================================================== # Routine: csih_error # Pri...
  * `csih_error_recoverable` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* # ====================================================================== # Routine: csih_error_recov...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 106
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 318`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 81`, State Mutation `state_mutation: 54`, Commented-Out Code `dead_code: 15`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 152`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 24`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/function-test.sh` (SHELL | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 4.47)
- **Top Global Matches:** file_cluster_14: 4.47, file_cluster_7: 11.024, file_cluster_5: 14.702
- **Magnitude:** 382.04 | **LOC:** 2161 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 8.092; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (96.6%), Credential Material (formerly Secrets Risk) (13.8%), Complexity Load (formerly Cognitive Load) (4.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 125
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 289`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 895`, State Mutation `state_mutation: 95`
* *Architecture:* File & Network I/O `io: 463`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 1`
* *Defense:* Locks & Synchronization `sync_locks: 22`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` test-header.sh
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests.8/accept_test.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.609)
- **Top Global Matches:** file_cluster_15: 6.609, file_cluster_13: 6.856, file_cluster_11: 7.623
- **Magnitude:** 309.82 | **LOC:** 398 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 8.092; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Complexity Load (formerly Cognitive Load) (81.3%), Guard Balance (formerly Safety Score) (60.1%)
- **Documentation Coverage:** 96.583% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `verify_dist_foo_fail` **(Compute Cores)** (Impact: 6.3)
  * `test_mp` **(Compute Cores)** (Impact: 4.8)
  * `test_mp_with_bcc` **(Annotated & Test Methods)** (Impact: 4.8)
  * `test_thread` **(Compute Cores)** (Impact: 4.7)
  * `test_thread_with_bcc` **(Annotated & Test Methods)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 135
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 85`, Unreferenced Definitions `unreferenced_by_name: 35`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 50`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 63`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` logging, os, shutil, struct, test.support, time, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `gh.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.112)
- **Top Global Matches:** file_cluster_12: 6.112, file_cluster_15: 8.602, file_cluster_7: 8.708
- **Magnitude:** 291.16 | **LOC:** 512 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 8.092; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (94.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.4%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_ud` **(Compute Cores)** (Impact: 21.0)
  * `do_vd` **(Compute Cores)** (Impact: 11.8)
  * `do_cii` **(Compute Cores)** (Impact: 11.1)
  * `_find_discussion` **(Stateful Encapsulated Methods)** (Impact: 9.1)
  * `do_ld` **(Type Conversions)** (Impact: 7.9)
    * *Intent:* '''List discussions'''
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 159
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 81`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 20`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` cmd, configparser, datetime, json, shlex, string, subprocess
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test-header.sh` (SHELL | Tier 0)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.613)
- **Top Global Matches:** file_cluster_7: 7.613, file_cluster_12: 8.029, file_cluster_5: 9.808
- **Magnitude:** 256.76 | **LOC:** 433 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); blast radius 70.0; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (78.6%), Connectivity (formerly Api Exposure) (52.8%), Complexity Load (formerly Cognitive Load) (31.0%), Dead Code Surface (formerly Dead Code) (7.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_file_content` **(Compute Cores)** (Impact: 10.3)
    * *Intent:* # ====================================================================== # Routine: check_file_conte...
  * `csih_stacktrace` **(I/O & Config Routines)** (Impact: 7.1)
    * *Intent:* # ====================================================================== # Routine: csih_stacktrace ...
  * `next_month` **(I/O & Config Routines)** (Impact: 5.8)
    * *Intent:* # ====================================================================== # Routine: next_month # Pri...
  * `csih_error_multi` **(Defensive Guards)** (Impact: 5.0)
    * *Intent:* # ====================================================================== # Routine: csih_error_multi...
  * `update_pytransform_hash256` **(Compute Cores)** (Impact: 4.5)
    * *Intent:* # ====================================================================== # Routine: update_pytransfo...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 151
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 119`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 69`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Immutability (const/readonly/final) `immutability_locks: 26`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 70.0
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.097826
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `tests/test-pyarmor.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.297)
- **Top Global Matches:** file_cluster_15: 6.297, file_cluster_11: 7.197, file_cluster_2: 7.919
- **Magnitude:** 232.98 | **LOC:** 455 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 8.092; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.9%), Complexity Load (formerly Cognitive Load) (37.9%), Connectivity (formerly Api Exposure) (11.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_encrypt_files` **(Compute Cores)** (Impact: 4.6)
  * `setupModuleTest` **(I/O & Config Routines)** (Impact: 3.9)
  * `test_do_encrypt_main` **(I/O & Config Routines)** (Impact: 3.0)
  * `test_do_license` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_parse_file_args` **(I/O & Config Routines)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 128
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 106`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* File & Network I/O `io: 21`, Public / Exported Surface `api: 32`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 82`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` StringIO, io, logging, os, py_compile, shutil, sys, tarfile...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `plugins/check_ntp_time.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.681)
- **Top Global Matches:** file_cluster_15: 6.681, file_cluster_16: 7.124, file_cluster_12: 7.565
- **Magnitude:** 171.44 | **LOC:** 483 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 9.468; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.3%), Connectivity (formerly Api Exposure) (48.9%)
- **Documentation Coverage:** 3.6585% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ref_id_to_text` **(Compute Cores)** (Impact: 11.7)
    * *Intent:* """Convert a reference clock identifier to text according to its stratum. Parameters: ref_id -- refe...
  * `stratum_to_text` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* """Convert a stratum value to text. Parameters: stratum -- NTP stratum Returns: corresponding messag...
  * `request` **(Many-Argument Workhorses)** (Impact: 7.2)
    * *Intent:* """Query a NTP server. Parameters: host -- server name/address version -- NTP version to use port --...
  * `leap_to_text` **(Compute Cores)** (Impact: 5.0)
    * *Intent:* """Convert a leap indicator to text. Parameters: leap -- leap indicator value Returns: corresponding...
  * `mode_to_text` **(Compute Cores)** (Impact: 5.0)
    * *Intent:* """Convert a NTP mode value to text. Parameters: mode -- NTP mode Returns: corresponding message Rai...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 54`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 22`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 49`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.468
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.01087
  * `Imports (Out-Degree: 0):` ctypes, datetime, pytransform, socket, struct, time
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/test-trial-pyarmor.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.055)
- **Top Global Matches:** file_cluster_12: 7.055, file_cluster_15: 7.195, file_cluster_11: 7.803
- **Magnitude:** 102.48 | **LOC:** 129 | **CtrlFlow:** 7.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 8.092; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (69.4%), Complexity Load (formerly Cognitive Load) (41.5%), Connectivity (formerly Api Exposure) (10.8%)
- **Documentation Coverage:** 91.3043% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_encrypt_files` **(Compute Cores)** (Impact: 4.7)
  * `setupModuleTest` **(I/O & Config Routines)** (Impact: 3.9)
  * `test_make_capsule` **(I/O & Config Routines)** (Impact: 2.1)
    * *Intent:* '''Check all capsules generated are same.'''
  * `test_usage` **(Parameter Forwarders)** (Impact: 1.8)
  * `test_make_license` **(Parameter Forwarders)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 36`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 13`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Test Assertions `test: 18`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` StringIO, io, os, shutil, subprocess, sys, tarfile, tempfile...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/accept-test.sh` (SHELL | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 4.174)
- **Top Global Matches:** file_cluster_14: 4.174, file_cluster_7: 10.582, file_cluster_5: 14.353
- **Magnitude:** 97.96 | **LOC:** 579 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 8.092; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (95.2%), Complexity Load (formerly Cognitive Load) (4.1%), Connectivity (formerly Api Exposure) (2.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 227`, State Mutation `state_mutation: 22`
* *Architecture:* File & Network I/O `io: 120`, Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Locks & Synchronization `sync_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` test-header.sh
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests.8/test_pyfeatures.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.102)
- **Top Global Matches:** file_cluster_15: 6.102, file_cluster_11: 7.317, file_cluster_16: 7.445
- **Magnitude:** 92.16 | **LOC:** 99 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 8.092; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Guard Balance (formerly Safety Score) (69.4%), Complexity Load (formerly Cognitive Load) (56.8%)
- **Documentation Coverage:** 96.583% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `verify_script_pass` **(Parameter Forwarders)** (Impact: 4.2)
  * `verify_script_fail` **(Parameter Forwarders)** (Impact: 4.2)
  * `test_simple_issues` **(Parameter Forwarders)** (Impact: 3.3)
  * `test_rft_issues` **(Parameter Forwarders)** (Impact: 3.3)
  * `assert_python_ok` **(Parameter Forwarders)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 24`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 13`, Imports & Includes `import: 6`
* *Defense:* Test Assertions `test: 10`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` glob, logging, os, shutil, test.support, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests.9/accept_test_nogil.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.382)
- **Top Global Matches:** file_cluster_15: 5.382, file_cluster_13: 7.089, file_cluster_11: 7.401
- **Magnitude:** 91.86 | **LOC:** 136 | **CtrlFlow:** 7.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 8.092; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (58.4%), Guard Balance (formerly Safety Score) (54.9%)
- **Documentation Coverage:** 96.583% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `iter_scripts` **(Compute Cores)** (Impact: 7.2)
  * `iter_samples` **(Compute Cores)** (Impact: 6.0)
  * `_test_target` **(Encapsulated Accessors)** (Impact: 4.3)
  * `build_v9_script` **(Parameter Forwarders)** (Impact: 2.5)
  * `verify_script_nogil_pass` **(Defensive Guards)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 16`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 19`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 12`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` logging, os, script_factory, shutil, subprocess, test.support, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests.9/accept_test.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.425)
- **Top Global Matches:** file_cluster_15: 5.425, file_cluster_13: 6.951, file_cluster_11: 7.315
- **Magnitude:** 90.7 | **LOC:** 133 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 8.092; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (58.0%), Guard Balance (formerly Safety Score) (55.4%)
- **Documentation Coverage:** 96.583% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `iter_scripts` **(Compute Cores)** (Impact: 7.2)
  * `iter_samples` **(Compute Cores)** (Impact: 6.0)
  * `_test_target` **(Encapsulated Accessors)** (Impact: 4.3)
  * `build_v9_script` **(Parameter Forwarders)** (Impact: 2.5)
  * `verify_script_pass` **(Parameter Forwarders)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 15`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 19`, Imports & Includes `import: 6`
* *Defense:* Test Assertions `test: 12`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` logging, os, script_factory, shutil, test.support, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/test-merge.sh` (SHELL | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 5.455)
- **Top Global Matches:** file_cluster_14: 5.455, file_cluster_7: 6.803, file_cluster_5: 11.07
- **Magnitude:** 83.66 | **LOC:** 169 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 8.092; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (82.1%), Complexity Load (formerly Cognitive Load) (30.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 14`
* *Architecture:* File & Network I/O `io: 23`, Imports & Includes `import: 1`
* *Defense:* Locks & Synchronization `sync_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` test-header.sh
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/system-test.sh` (SHELL | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 4.384)
- **Top Global Matches:** file_cluster_14: 4.384, file_cluster_7: 9.015, file_cluster_5: 12.964
- **Magnitude:** 82.82 | **LOC:** 704 | **CtrlFlow:** 4.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 8.092; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (87.9%), Credential Material (formerly Secrets Risk) (68.3%), Complexity Load (formerly Cognitive Load) (3.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 161`, State Mutation `state_mutation: 11`
* *Architecture:* File & Network I/O `io: 117`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` test-header.sh
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests.9/script_factory.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.696)
- **Top Global Matches:** file_cluster_9: 6.696, file_cluster_12: 12.359, file_cluster_15: 12.571
- **Magnitude:** 80.16 | **LOC:** 922 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 21.849; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.1%), Guard Balance (formerly Safety Score) (58.3%), Complexity Load (formerly Cognitive Load) (13.8%), Connectivity (formerly Api Exposure) (12.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `script_generator` **(Compute Cores)** (Impact: 9.9)
    * *Intent:* """生成用于测试各种 Python 功能的脚本 参数: catalog (str): tpl_catalog 或者 script_catalog 中的分类名称 生成: (name, source) ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 51`, Commented-Out Code `dead_code: 3`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.849
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.021739
  * `Imports (Out-Degree: 0):` itertools, string, sys, textwrap
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tests.8/test_pack.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.504)
- **Top Global Matches:** file_cluster_15: 5.504, file_cluster_11: 6.727, file_cluster_2: 6.746
- **Magnitude:** 70.36 | **LOC:** 118 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 8.092; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Guard Balance (formerly Safety Score) (56.9%), Complexity Load (formerly Cognitive Load) (37.8%)
- **Documentation Coverage:** 96.583% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `verify_bundle` **(Parameter Forwarders)** (Impact: 2.2)
  * `assert_python_ok` **(Parameter Forwarders)** (Impact: 2.0)
  * `assert_python_failure` **(Parameter Forwarders)** (Impact: 2.0)
  * `setUp` **(Parameter Forwarders)** (Impact: 1.9)
  * `pyarmor_cmd` **(Parameter Forwarders)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 23`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 6`
* *Defense:* Test Assertions `test: 12`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` logging, os, shutil, subprocess, test.support, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `docs/Makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.69)
- **Top Global Matches:** file_cluster_2: 5.69, file_cluster_17: 7.385, file_cluster_15: 7.669
- **Magnitude:** 65.62 | **LOC:** 217 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (12.4%), Complexity Load (formerly Cognitive Load) (3.8%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `help` **(I/O & Config Routines)** (Impact: 1.5)
  * `qthelp` **(I/O & Config Routines)** (Impact: 1.5)
  * `devhelp` **(I/O & Config Routines)** (Impact: 1.5)
  * `htmlhelp` **(I/O & Config Routines)** (Impact: 1.4)
  * `applehelp` **(I/O & Config Routines)** (Impact: 1.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Function Declarations `func_start: 26`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 27`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/vm-test.sh` (SHELL | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 5.494)
- **Top Global Matches:** file_cluster_14: 5.494, file_cluster_7: 12.802, file_cluster_5: 16.303
- **Magnitude:** 64.82 | **LOC:** 59 | **CtrlFlow:** 26.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (98.5%), Complexity Load (formerly Cognitive Load) (36.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 35`, State Mutation `state_mutation: 15`
* *Architecture:* File & Network I/O `io: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Locks & Synchronization `sync_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/packer-test.sh` (SHELL | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 4.096)
- **Top Global Matches:** file_cluster_14: 4.096, file_cluster_7: 10.147, file_cluster_5: 13.955
- **Magnitude:** 61.4 | **LOC:** 310 | **CtrlFlow:** 7.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 8.092; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (93.3%), Complexity Load (formerly Cognitive Load) (7.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 89`, State Mutation `state_mutation: 15`
* *Architecture:* File & Network I/O `io: 61`, Imports & Includes `import: 1`
* *Defense:* Locks & Synchronization `sync_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` test-header.sh
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/Makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.77)
- **Top Global Matches:** file_cluster_9: 7.77, file_cluster_15: 11.496, file_cluster_16: 11.887
- **Magnitude:** 59.98 | **LOC:** 153 | **CtrlFlow:** 49.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Dead Code Surface (formerly Dead Code) (34.4%), Complexity Load (formerly Cognitive Load) (23.5%), Connectivity (formerly Api Exposure) (6.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unit` **(I/O & Config Routines)** (Impact: 7.4)
  * `trial` **(I/O & Config Routines)** (Impact: 7.4)
  * `test` **(I/O & Config Routines)** (Impact: 7.3)
  * `stest` **(I/O & Config Routines)** (Impact: 7.3)
  * `ftest` **(I/O & Config Routines)** (Impact: 7.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Function Declarations `func_start: 9`
* *Risk/State:* Commented-Out Code `dead_code: 4`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 4`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/cross-test.sh` (SHELL | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 5.925)
- **Top Global Matches:** file_cluster_14: 5.925, file_cluster_7: 9.412, file_cluster_5: 12.895
- **Magnitude:** 54.7 | **LOC:** 266 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 8.092; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (83.5%), Complexity Load (formerly Cognitive Load) (6.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_cross_runtime` **(I/O & Config Routines)** (Impact: 4.6)
    * *Intent:* # ====================================================================== # # Generate runtime packag...
  * `bootstrap` **(I/O & Config Routines)** (Impact: 3.8)
    * *Intent:* # ====================================================================== # # Bootstrap: help and ver...
  * `test_cross_publish` **(I/O & Config Routines)** (Impact: 2.4)
    * *Intent:* # ====================================================================== # # Cross Publish # # =====...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 48`, State Mutation `state_mutation: 6`
* *Architecture:* File & Network I/O `io: 22`, Imports & Includes `import: 1`
* *Defense:* Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.092
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` test-header.sh
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `tests/test-trial-pyarmor.py` (PYTHON) | Magnitude: 102.48 | Delta: **0.14** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 77), State Mutation (state_mutation: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Variable Declarations (core_var_decl: 28)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `tests.8/accept_test.py` -> **Jondy Zhao** (100.0% isolated ownership) | Magnitude: 309.82

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `tests/test-header.sh` -> **Severity: 7.685** (Embedded: 0.0978 * Error Risk: 78.5616%)
- `tests.9/script_factory.py` -> **Severity: 1.268** (Embedded: 0.0217 * Error Risk: 58.3057%)
- `tests/data/mfoo.py` -> **Severity: 0.835** (Embedded: 0.0145 * Error Risk: 57.6188%)
- `plugins/check_multi_mac.py` -> **Severity: 0.716** (Embedded: 0.0109 * Error Risk: 65.8618%)
- `tests.8/samples/benchmark.py` -> **Severity: 0.709** (Embedded: 0.0109 * Error Risk: 65.2165%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `tests/data/pub_foo.py` -> **Severity: 7864.6** (Blast Radius: 78.646 * Doc Risk: 100.0%)
- `tests/test-header.sh` -> **Severity: 7000.0** (Blast Radius: 70.0 * Doc Risk: 100.0%)
- `tests/data/mfoo.py` -> **Severity: 4150.0** (Blast Radius: 41.5 * Doc Risk: 100.0%)
- `tests/data/tfoo.py` -> **Severity: 4150.0** (Blast Radius: 41.5 * Doc Risk: 100.0%)
- `tests.8/samples/benchmark.py` -> **Severity: 1497.1** (Blast Radius: 14.971 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 460 literal sites + 5 sites through wrappers = 465

- `say_after` (function, debug_prints, primitive): 2 call sites in 1 files -- `tests/data/t_async.py`
- `hello` (function, debug_prints, primitive): 1 call sites in 1 files -- `tests.8/samples/foo.py`
- `info` (function, debug_prints, primitive): 1 call sites in 1 files -- `tests.8/samples/mp.py`
- `info` (function, debug_prints, primitive): 1 call sites in 1 files -- `tests.8/samples/td.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1368 call pairs -- scoped 33.3%, unique 0.0%, ambiguous 0.2%, external 66.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 977 | 29.1% | 0.0% | 0.3% | 70.6% |
| shell | 381 | 44.4% | 0.0% | 0.0% | 55.6% |
| c | 10 | 20.0% | 0.0% | 0.0% | 80.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 49 source files by call graph, 0 headers by include count, 44 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `tests.9/script_factory.py` | 2 | 2 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| test | 7 | 9 | 0 |
| pytransform | 6 | 6 | 0 |
| StringIO | 2 | 2 | 0 |
| benchmark2 | 1 | 1 | 0 |
| pyarmor | 1 | 1 | 0 |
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
