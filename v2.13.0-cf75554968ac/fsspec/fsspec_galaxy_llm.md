# ARCHITECTURAL_BRIEF: fsspec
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
- **Scope:** 71 analyzed artifact(s), 14332 LOC.
- **Load-bearing artifact:** `fsspec-2026.3.0/fsspec/spec.py` -- 32 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `fsspec-2026.3.0/fsspec/spec.py` -- pulls in 25 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `fsspec-2026.3.0/fsspec/spec.py` at magnitude 2083.06 (structural weight, not risk).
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
| Total Artifacts | 93 |
| Analyzed Artifacts (Scanned) | 71 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 22 |
| Total LOC | 14332 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 76.3% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2807 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3528 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 21.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.0144 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 4 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 56 | 13923 | 78.9% |
| YAML | 8 | 225 | 11.3% |
| MARKDOWN | 2 | 0 | 2.8% |
| MAKEFILE | 1 | 10 | 1.4% |
| BATCH | 1 | 27 | 1.4% |
| CSS | 1 | 5 | 1.4% |
| EMBEDDED_PYTHON | 1 | 137 | 1.4% |
| SHELL | 1 | 5 | 1.4% |

## 4.1 SOURCE ENCODINGS
All 71 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 34%, Data / Markup / Trivial 21%, Parameter Forwarders Files 15%, Many-Argument Workhorses Files 13%, Large Core Modules (2) 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 69 | 97.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 2.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 22*

**Composition by Extension & Reason:**
- `.rst`: 10x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.txt`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 194 LOC)
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 93.1 | 36.2 | 41.3 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 86.1 | 54.2 | 64.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 24.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 40.4 | 3.0 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 78.0 | 24.8 | 9.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 12.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 66.9 | 100.0 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 5.2 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 57.1 | 72.7 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 163 | 37 | 6 | `fsspec-2026.3.0/fsspec/implementations/reference.py` |
| cleanup | 167 | 37 | 5 | `fsspec-2026.3.0/fsspec/implementations/cached.py` |
| guards | 1240 | 51 | 43 | `fsspec-2026.3.0/fsspec/tests/abstract/put.py` |
| danger | 629 | 49 | 24 | `fsspec-2026.3.0/fsspec/spec.py` |
| concurrency | 367 | 21 | 7 | `fsspec-2026.3.0/fsspec/asyn.py` |
| connectivity | 896 | 57 | 31 | `fsspec-2026.3.0/fsspec/spec.py` |
| io | 251 | 40 | 11 | `fsspec-2026.3.0/fsspec/spec.py` |
| crypto | 8 | 8 | 1 | `fsspec-2026.3.0/fsspec/implementations/cache_mapper.py` |
| ipc | 2 | 1 | 0 | `fsspec-2026.3.0/fsspec/conftest.py` |
| time | 22 | 8 | 2 | `fsspec-2026.3.0/fsspec/implementations/cached.py` |
| serialization | 21 | 6 | 0 | `fsspec-2026.3.0/fsspec/implementations/reference.py` |
| regex | 40 | 10 | 1 | `fsspec-2026.3.0/fsspec/implementations/http_sync.py` |
| events | 100 | 16 | 6 | `fsspec-2026.3.0/fsspec/caching.py` |
| tests | 104 | 13 | 5 | `fsspec-2026.3.0/fsspec/tests/abstract/__init__.py` |
| docs | 483 | 54 | 17 | `fsspec-2026.3.0/fsspec/spec.py` |
| debt | 42 | 18 | 2 | `fsspec-2026.3.0/fsspec/asyn.py` |
| mutation | 6817 | 62 | 240 | `fsspec-2026.3.0/fsspec/spec.py` |
| dead_code | 184 | 23 | 11 | `fsspec-2026.3.0/fsspec/implementations/webhdfs.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 4 | 1 | 0 | `fsspec-2026.3.0/fsspec/implementations/reference.py` |
| ui | 15 | 1 | 0 | `fsspec-2026.3.0/fsspec/implementations/reference.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.25**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `fsspec-2026.3.0/fsspec/spec.py` (Hits: 33)
- `fsspec-2026.3.0/fsspec/implementations/cached.py` (Hits: 24)
- `fsspec-2026.3.0/fsspec/implementations/http.py` (Hits: 17)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **spec.py** (`fsspec-2026.3.0/fsspec/spec.py`) — 32 inbound connections
2. **utils.py** (`fsspec-2026.3.0/fsspec/utils.py`) — 23 inbound connections
3. **__init__.py** (`fsspec-2026.3.0/fsspec/__init__.py`) — 22 inbound connections
4. **core.py** (`fsspec-2026.3.0/fsspec/core.py`) — 15 inbound connections
5. **registry.py** (`fsspec-2026.3.0/fsspec/registry.py`) — 12 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **spec.py** (`fsspec-2026.3.0/fsspec/spec.py`) — 25 outbound dependencies
2. **cached.py** (`fsspec-2026.3.0/fsspec/implementations/cached.py`) — 22 outbound dependencies
3. **reference.py** (`fsspec-2026.3.0/fsspec/implementations/reference.py`) — 22 outbound dependencies
4. **asyn.py** (`fsspec-2026.3.0/fsspec/asyn.py`) — 21 outbound dependencies
5. **utils.py** (`fsspec-2026.3.0/fsspec/utils.py`) — 18 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Many-Argument Workhorses)** (@ `fsspec-2026.3.0/fsspec/implementations/reference.py`) -> Impact: **148.1** | LOC: 162
- `tree` **(Many-Argument Workhorses)** (@ `fsspec-2026.3.0/fsspec/spec.py`) -> Impact: **117.4** | LOC: 134
- `cat` **(Many-Argument Workhorses)** (@ `fsspec-2026.3.0/fsspec/implementations/reference.py`) -> Impact: **105.3** | LOC: 97
- `merge_offset_ranges` **(Many-Argument Workhorses)** (@ `fsspec-2026.3.0/fsspec/utils.py`) -> Impact: **91.2** | LOC: 78
- `rsync` **(Many-Argument Workhorses)** (@ `fsspec-2026.3.0/fsspec/generic.py`) -> Impact: **90.6** | LOC: 104
- `_put` **(Many-Argument Workhorses)** (@ `fsspec-2026.3.0/fsspec/asyn.py`) -> Impact: **84.7** | LOC: 73
- `_parquet_byte_ranges` **(Many-Argument Workhorses)** (@ `fsspec-2026.3.0/fsspec/parquet.py`) -> Impact: **83.1** | LOC: 79
- `_copy` **(Many-Argument Workhorses)** (@ `fsspec-2026.3.0/fsspec/asyn.py`) -> Impact: **81.0** | LOC: 59
- `get_fs_token_paths` **(Many-Argument Workhorses)** (@ `fsspec-2026.3.0/fsspec/core.py`) -> Impact: **80.2** | LOC: 76
- `request` **(Many-Argument Workhorses)** (@ `fsspec-2026.3.0/fsspec/implementations/http_sync.py`) -> Impact: **78.9** | LOC: 51

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `fsspec-2026.3.0/fsspec/implementations` | 27 | 10462.12 | 50.24% | 50.56% |
| `fsspec-2026.3.0/fsspec` | 22 | 9175.24 | 47.2% | 12.2% |
| `fsspec-2026.3.0/fsspec/tests/abstract` | 8 | 1205.46 | 13.23% | 0.0% |
| `fsspec-2026.3.0/ci` | 4 | 58.12 | 0.0% | 0.0% |
| `fsspec-2026.3.0/docs` | 4 | 32.64 | 0.0% | 9.44% |
| `fsspec-2026.3.0/.github/workflows` | 2 | 20.26 | 0.0% | 0.0% |
| `fsspec-2026.3.0` | 3 | 19.16 | 0.0% | 0.0% |
| `fsspec-2026.3.0/docs/source/_static` | 1 | 0.63 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `fsspec-2026.3.0/fsspec/implementations/smb.py` -> **99.956%** Exposure
- `fsspec-2026.3.0/fsspec/implementations/tar.py` -> **99.7368%** Exposure
- `fsspec-2026.3.0/fsspec/implementations/webhdfs.py` -> **99.2399%** Exposure
- `fsspec-2026.3.0/fsspec/implementations/jupyter.py` -> **99.2373%** Exposure
- `fsspec-2026.3.0/fsspec/implementations/git.py` -> **98.4733%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `fsspec-2026.3.0/fsspec/archive.py` -> **100.0%** Exposure
- `fsspec-2026.3.0/fsspec/asyn.py` -> **100.0%** Exposure
- `fsspec-2026.3.0/fsspec/caching.py` -> **100.0%** Exposure
- `fsspec-2026.3.0/fsspec/config.py` -> **100.0%** Exposure
- `fsspec-2026.3.0/fsspec/conftest.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `fsspec-2026.3.0/fsspec/implementations/webhdfs.py` -> **23** Orphaned Functions | **0** Duplicates
- `fsspec-2026.3.0/fsspec/implementations/reference.py` -> **20** Orphaned Functions | **0** Duplicates
- `fsspec-2026.3.0/fsspec/implementations/smb.py` -> **16** Orphaned Functions | **0** Duplicates
- `fsspec-2026.3.0/fsspec/implementations/arrow.py` -> **15** Orphaned Functions | **0** Duplicates
- `fsspec-2026.3.0/fsspec/implementations/http_sync.py` -> **15** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `408` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `fsspec-2026.3.0/fsspec/spec.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.303)
- **Top Global Matches:** file_cluster_4: 7.303, file_cluster_12: 8.403, file_cluster_15: 10.636
- **Magnitude:** 2083.06 | **LOC:** 2285 | **CtrlFlow:** 27.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **32** in-repo importer(s); it depends on **25**; blast radius 100.939; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (78.0%), Guard Balance (formerly Safety Score) (77.2%)
- **Documentation Coverage:** 28.0851% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tree` **(Many-Argument Workhorses)** (Impact: 117.4)
  * `glob` **(Many-Argument Workhorses)** (Impact: 68.1)
    * *Intent:* """Find files by glob-matching. Pattern matching capabilities for finding files that match the given...
  * `copy` **(Many-Argument Workhorses)** (Impact: 67.8)
  * `put` **(Many-Argument Workhorses)** (Impact: 65.6)
  * `get` **(Many-Argument Workhorses)** (Impact: 59.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 247 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 781
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 261`, Structural Keywords (return/def/void/export) `structural_boundaries: 350`, Calls & Signatures With Arguments `args: 124`, Function Declarations `func_start: 123`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 287`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* File & Network I/O `io: 33`, Public / Exported Surface `api: 107`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 100`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 100.939
  * `Betweenness (structural):` 0.06912 | `Closeness (structural):` 0.475472
  * `Imports (Out-Degree: 11):` .asyn, .callbacks, .config, .core, .dircache, .implementations.local, .json, .mapping...
  * `Imported By (In-Degree: 32):` (Excluded from Brief to save tokens)

### `fsspec-2026.3.0/fsspec/asyn.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.675)
- **Top Global Matches:** file_cluster_4: 7.675, file_cluster_6: 9.581, file_cluster_12: 12.987
- **Magnitude:** 1887.98 | **LOC:** 1104 | **CtrlFlow:** 34.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **21**; blast radius 20.312; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.7%)
- **Documentation Coverage:** 65.2632% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_put` **(Many-Argument Workhorses)** (Impact: 84.7)
  * `_copy` **(Many-Argument Workhorses)** (Impact: 81.0)
  * `_glob` **(Many-Argument Workhorses)** (Impact: 66.1)
  * `_get` **(Many-Argument Workhorses)** (Impact: 63.0)
  * `_walk` **(Many-Argument Workhorses)** (Impact: 46.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 68 instances
* *Amplified Cascading Flux:* 186 instances
* *Async & Concurrency (weighted view):* 456
* *State Mutation (weighted view):* 586
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 196`, Structural Keywords (return/def/void/export) `structural_boundaries: 223`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 214`, TODO / Stub Markers `planned_debt: 6`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 31`, Async & Concurrency `concurrency: 116`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 16`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.312
  * `Betweenness (structural):` 0.006487 | `Closeness (structural):` 0.293023
  * `Imports (Out-Degree: 7):` .callbacks, .exceptions, .implementations.local, .spec, .utils, asyncio, asyncio.events, collections.abc...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `fsspec-2026.3.0/fsspec/implementations/reference.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.842)
- **Top Global Matches:** file_cluster_4: 6.842, file_cluster_12: 9.883, file_cluster_16: 11.479
- **Magnitude:** 1755.0 | **LOC:** 1317 | **CtrlFlow:** 30.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **22**; blast radius 5.84; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.8%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (72.8%)
- **Documentation Coverage:** 78.125% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 148.1)
  * `cat` **(Many-Argument Workhorses)** (Impact: 105.3)
  * `ls` **(Many-Argument Workhorses)** (Impact: 51.2)
    * *Intent:* """Shortcut file listings"""
  * `write` **(Many-Argument Workhorses)** (Impact: 50.7)
    * *Intent:* # extra requirements if writing import kerchunk.df import numpy as np import pandas as pd partition ...
  * `_cat_common` **(Many-Argument Workhorses)** (Impact: 37.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 246 instances
* *Async & Concurrency (weighted view):* 34
* *State Mutation (weighted view):* 784
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 255`, Structural Keywords (return/def/void/export) `structural_boundaries: 226`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 292`, TODO / Stub Markers `planned_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 31`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`, Documentation Blocks `doc: 18`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.84
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` base64, collections, fsspec.asyn, fsspec.callbacks, fsspec.core, fsspec.implementations.asyn_wrapper, fsspec.spec, fsspec.utils...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fsspec-2026.3.0/fsspec/implementations/http.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.846)
- **Top Global Matches:** file_cluster_4: 7.846, file_cluster_12: 8.045, file_cluster_16: 9.953
- **Magnitude:** 1331.8 | **LOC:** 898 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **15**; blast radius 8.046; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 76.7123% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_glob` **(Many-Argument Workhorses)** (Impact: 61.7)
    * *Intent:* """ Find files by glob-matching. This implementation is idntical to the one in AbstractFileSystem, b...
  * `_ls_real` **(Many-Argument Workhorses)** (Impact: 58.9)
    * *Intent:* # ignoring URL-encoded arguments kw = self.kwargs.copy() kw.update(kwargs) logger.debug(url) session...
  * `_open` **(Many-Argument Workhorses)** (Impact: 37.6)
  * `_file_info` **(Many-Argument Workhorses)** (Impact: 29.3)
    * *Intent:* """Call HEAD on the server to get details about the file (size/checksum etc.) Default operation is t...
  * `_put_file` **(Many-Argument Workhorses)** (Impact: 26.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 64 instances
* *Amplified Cascading Flux:* 127 instances
* *Async & Concurrency (weighted view):* 396
* *State Mutation (weighted view):* 448
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 179`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 194`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 31`, Async & Concurrency `concurrency: 76`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.046
  * `Betweenness (structural):` 0.001139 | `Closeness (structural):` 0.028571
  * `Imports (Out-Degree: 7):` ..caching, aiohttp, asyncio, copy, fsspec.asyn, fsspec.callbacks, fsspec.exceptions, fsspec.spec...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `fsspec-2026.3.0/fsspec/implementations/cached.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.319)
- **Top Global Matches:** file_cluster_12: 7.319, file_cluster_4: 7.573, file_cluster_16: 8.909
- **Magnitude:** 1083.86 | **LOC:** 1022 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **22**; blast radius 8.542; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.4%), Complexity Load (formerly Cognitive Load) (63.6%)
- **Documentation Coverage:** 80.8511% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 66.9)
  * `_open` **(Many-Argument Workhorses)** (Impact: 45.3)
  * `open_many` **(Many-Argument Workhorses)** (Impact: 38.6)
  * `cat` **(Many-Argument Workhorses)** (Impact: 33.9)
  * `ls` **(Many-Argument Workhorses)** (Impact: 32.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 149 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 472
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 151`, Structural Keywords (return/def/void/export) `structural_boundaries: 173`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 174`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 24`, Public / Exported Surface `api: 36`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.542
  * `Betweenness (structural):` 0.002795 | `Closeness (structural):` 0.014286
  * `Imports (Out-Degree: 14):` __future__, collections.abc, fsspec, fsspec.callbacks, fsspec.compression, fsspec.core, fsspec.exceptions, fsspec.implementations.cache_mapper...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `fsspec-2026.3.0/fsspec/implementations/http_sync.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.678)
- **Top Global Matches:** file_cluster_4: 6.678, file_cluster_12: 8.061, file_cluster_15: 9.744
- **Magnitude:** 1022.62 | **LOC:** 938 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **16**; blast radius 6.816; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (82.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.0%)
- **Documentation Coverage:** 84.6939% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `request` **(Many-Argument Workhorses)** (Impact: 78.9)
  * `_ls_real` **(Many-Argument Workhorses)** (Impact: 49.2)
    * *Intent:* # ignoring URL-encoded arguments kw = self.kwargs.copy() kw.update(kwargs) logger.debug(url) r = sel...
  * `glob` **(Many-Argument Workhorses)** (Impact: 48.7)
    * *Intent:* """ Find files by glob-matching. This implementation is idntical to the one in AbstractFileSystem, b...
  * `_process_limits` **(Stateful Encapsulated Methods)** (Impact: 32.6)
    * *Intent:* """Helper for "Range"-based _cat_file"""
  * `_open` **(Many-Argument Workhorses)** (Impact: 31.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 127 instances
* *State Mutation (weighted view):* 444
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 121`, Structural Keywords (return/def/void/export) `structural_boundaries: 156`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 190`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 47`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 17`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.816
  * `Betweenness (structural):` 0.000104 | `Closeness (structural):` 0.019048
  * `Imports (Out-Degree: 6):` ..caching, copy, fsspec.callbacks, fsspec.implementations.http, fsspec.registry, fsspec.spec, fsspec.utils, io...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `fsspec-2026.3.0/fsspec/caching.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.418)
- **Top Global Matches:** file_cluster_12: 8.418, file_cluster_4: 8.48, file_cluster_5: 8.959
- **Magnitude:** 988.26 | **LOC:** 1005 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **15**; blast radius 25.204; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.1%), Concurrency Surface (formerly Concurrency) (81.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 82.0896% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_fetch` **(Many-Argument Workhorses)** (Impact: 61.6)
    * *Intent:* # TODO: only set start/end after fetch, in case it fails? # is this where retry logic might go? if s...
  * `_fetch` **(Many-Argument Workhorses)** (Impact: 34.2)
  * `_fetch` **(Many-Argument Workhorses)** (Impact: 33.0)
  * `_fetch` **(Stateful Encapsulated Methods)** (Impact: 31.8)
  * `_fetch` **(Stateful Encapsulated Methods)** (Impact: 21.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 160 instances
* *Async & Concurrency (weighted view):* 32
* *State Mutation (weighted view):* 548
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 100`, Structural Keywords (return/def/void/export) `structural_boundaries: 151`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 228`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 26`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 19`, Locks & Synchronization `sync_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.204
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.290267
  * `Imports (Out-Degree: 0):` __future__, collections, collections.abc, concurrent.futures, functools, itertools, logging, math...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `fsspec-2026.3.0/fsspec/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 11.282)
- **Top Global Matches:** file_cluster_4: 11.282, file_cluster_5: 12.551, file_cluster_6: 12.948
- **Magnitude:** 752.18 | **LOC:** 749 | **CtrlFlow:** 32.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **18**; blast radius 73.973; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.2%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (77.6%)
- **Documentation Coverage:** 70.3125% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `merge_offset_ranges` **(Many-Argument Workhorses)** (Impact: 91.2)
  * `_translate` **(Many-Argument Workhorses)** (Impact: 65.6)
    * *Intent:* # Copied from: https://github.com/python/cpython/pull/106703. res: list[str] = [] add = res.append i...
  * `infer_storage_options` **(Many-Argument Workhorses)** (Impact: 35.3)
  * `other_paths` **(Many-Argument Workhorses)** (Impact: 31.2)
  * `read_block` **(Many-Argument Workhorses)** (Impact: 20.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 111 instances
* *State Mutation (weighted view):* 346
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 120`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 124`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 28`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 73.973
  * `Betweenness (structural):` 0.01285 | `Closeness (structural):` 0.406452
  * `Imports (Out-Degree: 4):` __future__, collections.abc, contextlib, fsspec, fsspec.spec, functools, hashlib, importlib...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `fsspec-2026.3.0/fsspec/implementations/local.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.903)
- **Top Global Matches:** file_cluster_15: 6.903, file_cluster_12: 6.996, file_cluster_16: 7.388
- **Magnitude:** 625.62 | **LOC:** 519 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **13**; blast radius 27.598; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.2%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (77.9%)
- **Documentation Coverage:** 92.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make_path_posix` **(Defensive Guards)** (Impact: 33.6)
    * *Intent:* """Make path generic and absolute for current OS"""
  * `info` **(Many-Argument Workhorses)** (Impact: 28.5)
  * `_strip_protocol` **(Stateful Encapsulated Methods)** (Impact: 27.8)
  * `rm` **(Defensive Guards)** (Impact: 16.4)
  * `ls` **(Defensive Guards)** (Impact: 14.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 80 instances
* *State Mutation (weighted view):* 268
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 87`, Structural Keywords (return/def/void/export) `structural_boundaries: 135`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 108`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 52`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 27.598
  * `Betweenness (structural):` 0.011801 | `Closeness (structural):` 0.307317
  * `Imports (Out-Degree: 5):` datetime, fsspec, fsspec.compression, fsspec.core, fsspec.utils, functools, io, logging...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `fsspec-2026.3.0/fsspec/core.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.419)
- **Top Global Matches:** file_cluster_4: 6.419, file_cluster_12: 9.795, file_cluster_15: 11.435
- **Magnitude:** 611.36 | **LOC:** 761 | **CtrlFlow:** 25.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **13**; blast radius 68.785; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.7%), Connectivity (formerly Api Exposure) (56.8%)
- **Documentation Coverage:** 70.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_fs_token_paths` **(Many-Argument Workhorses)** (Impact: 80.2)
  * `expand_paths_if_needed` **(Many-Argument Workhorses)** (Impact: 34.1)
    * *Intent:* """Expand paths if they have a ``*`` in them (write mode) or any of ``*?[]`` in them (read mode). :p...
  * `_un_chain` **(Many-Argument Workhorses)** (Impact: 33.8)
    * *Intent:* # Avoid a circular import from fsspec.implementations.chained import ChainedFileSystem if "::" in pa...
  * `open_files` **(Many-Argument Workhorses)** (Impact: 30.9)
  * `_expand_paths` **(Stateful Encapsulated Methods)** (Impact: 19.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 80 instances
* *State Mutation (weighted view):* 268
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 90`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 108`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 16`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 13`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 68.785
  * `Betweenness (structural):` 0.018468 | `Closeness (structural):` 0.365217
  * `Imports (Out-Degree: 6):` __future__, fsspec.caching, fsspec.compression, fsspec.config, fsspec.implementations.chained, fsspec.registry, fsspec.utils, glob...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `fsspec-2026.3.0/fsspec/generic.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.371)
- **Top Global Matches:** file_cluster_4: 6.371, file_cluster_16: 8.309, file_cluster_12: 9.108
- **Magnitude:** 593.98 | **LOC:** 397 | **CtrlFlow:** 28.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 5.84; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 76.9231% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rsync` **(Many-Argument Workhorses)** (Impact: 90.6)
  * `_copy` **(Many-Argument Workhorses)** (Impact: 23.6)
  * `copy_file_op` **(Many-Argument Workhorses)** (Impact: 21.2)
  * `_ls` **(Stateful Encapsulated Methods)** (Impact: 18.8)
  * `_resolve_fs` **(Stateful Encapsulated Methods)** (Impact: 18.7)
    * *Intent:* """Pick instance of backend FS"""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 20 instances
* *Amplified Cascading Flux:* 56 instances
* *Async & Concurrency (weighted view):* 129
* *State Mutation (weighted view):* 179
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 72`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 67`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 29`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.84
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .asyn, .callbacks, .core, __future__, inspect, logging, os, shutil...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fsspec-2026.3.0/fsspec/parquet.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.684)
- **Top Global Matches:** file_cluster_6: 8.684, file_cluster_8: 9.99, file_cluster_4: 16.41
- **Magnitude:** 564.54 | **LOC:** 573 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 5.84; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.3%), Complexity Load (formerly Cognitive Load) (66.0%)
- **Documentation Coverage:** 86.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parquet_byte_ranges` **(Many-Argument Workhorses)** (Impact: 83.1)
  * `_get_parquet_byte_ranges` **(Many-Argument Workhorses)** (Impact: 65.6)
  * `_parquet_byte_ranges` **(Many-Argument Workhorses)** (Impact: 63.1)
  * `open_parquet_files` **(Many-Argument Workhorses)** (Impact: 60.8)
  * `_set_engine` **(Stateful Encapsulated Methods)** (Impact: 13.0)
    * *Intent:* # Define a list of parquet engines to try if engine_str == "auto": try_engines = ("fastparquet", "py...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 73 instances
* *State Mutation (weighted view):* 232
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 86`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 5`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.84
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .core, .spec, .utils, fastparquet, fastparquet.api, fsspec, io, json...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fsspec-2026.3.0/fsspec/implementations/dirfs.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.742)
- **Top Global Matches:** file_cluster_16: 6.742, file_cluster_15: 7.223, file_cluster_12: 7.454
- **Magnitude:** 518.78 | **LOC:** 390 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 14.403; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 24.3)
  * `_relpath` **(Stateful Encapsulated Methods)** (Impact: 16.4)
  * `_join` **(Stateful Encapsulated Methods)** (Impact: 12.6)
  * `_cat` **(Stateful Encapsulated Methods)** (Impact: 7.3)
  * `cat` **(Defensive Guards)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 29 instances
* *Async & Concurrency (weighted view):* 114
* *State Mutation (weighted view):* 95
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 37`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 63`, Async & Concurrency `concurrency: 54`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.403
  * `Betweenness (structural):` 0.002277 | `Closeness (structural):` 0.193846
  * `Imports (Out-Degree: 5):` ..asyn, ..filesystem, .chained
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `fsspec-2026.3.0/fsspec/implementations/webhdfs.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.16)
- **Top Global Matches:** file_cluster_12: 6.16, file_cluster_15: 7.139, file_cluster_16: 7.354
- **Magnitude:** 480.04 | **LOC:** 504 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 5.84; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.5%)
- **Documentation Coverage:** 57.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 63.1)
  * `_call` **(Many-Argument Workhorses)** (Impact: 24.2)
  * `ls` **(Compute Cores)** (Impact: 11.7)
  * `_fetch_range` **(Stateful Encapsulated Methods)** (Impact: 10.8)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 67 instances
* *State Mutation (weighted view):* 222
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 88`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 24`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.84
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ..spec, ..utils, contextlib, datetime, logging, os, requests, requests.auth...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fsspec-2026.3.0/fsspec/implementations/ftp.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.094)
- **Top Global Matches:** file_cluster_12: 6.094, file_cluster_16: 9.051, file_cluster_7: 9.162
- **Magnitude:** 421.48 | **LOC:** 438 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 5.84; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (94.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.7%)
- **Documentation Coverage:** 87.234% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 35.7)
  * `ls` **(Defensive Guards)** (Impact: 33.1)
  * `get_file` **(Many-Argument Workhorses)** (Impact: 14.4)
  * `_fetch_range` **(Stateful Encapsulated Methods)** (Impact: 14.0)
    * *Intent:* """Get bytes between given byte limits Implemented by raising an exception in the fetch callback whe...
  * `_connect` **(Stateful Encapsulated Methods)** (Impact: 10.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 177
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 71`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 21`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.84
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ..spec, ..utils, ftplib, os, ssl, typing, uuid
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fsspec-2026.3.0/fsspec/tests/abstract/put.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.217)
- **Top Global Matches:** file_cluster_12: 7.217, file_cluster_15: 8.301, file_cluster_16: 8.859
- **Magnitude:** 371.0 | **LOC:** 592 | **CtrlFlow:** 10.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 6.667; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (49.4%), Guard Balance (formerly Safety Score) (39.5%), Complexity Load (formerly Cognitive Load) (24.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_put_directory_to_existing_directory` **(Many-Argument Workhorses)** (Impact: 36.0)
  * `test_put_glob_edge_cases` **(Many-Argument Workhorses)** (Impact: 29.8)
  * `test_put_glob_to_existing_directory` **(Many-Argument Workhorses)** (Impact: 26.9)
  * `test_put_directory_to_new_directory` **(Many-Argument Workhorses)** (Impact: 18.5)
  * `test_put_list_of_files_to_existing_directory` **(Many-Argument Workhorses)** (Impact: 16.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 146
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 145`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 58`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 15`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 123`, Test Assertions `test: 17`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.667
  * `Betweenness (structural):` 6.9e-05 | `Closeness (structural):` 0.014286
  * `Imports (Out-Degree: 1):` fsspec.tests.abstract.common, hashlib, itertools, pytest
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `fsspec-2026.3.0/fsspec/implementations/memory.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.746)
- **Top Global Matches:** file_cluster_4: 6.746, file_cluster_6: 10.109, file_cluster_12: 11.433
- **Magnitude:** 369.76 | **LOC:** 312 | **CtrlFlow:** 28.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **10**; blast radius 12.044; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.7%)
- **Documentation Coverage:** 95.2381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_open` **(Many-Argument Workhorses)** (Impact: 47.3)
  * `ls` **(Many-Argument Workhorses)** (Impact: 45.6)
  * `mkdir` **(Defensive Guards)** (Impact: 20.8)
  * `rm` **(Many-Argument Workhorses)** (Impact: 18.7)
  * `info` **(Many-Argument Workhorses)** (Impact: 13.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 40 instances
* *State Mutation (weighted view):* 129
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 49`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 22`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.044
  * `Betweenness (structural):` 0.001756 | `Closeness (structural):` 0.057143
  * `Imports (Out-Degree: 4):` __future__, datetime, errno, fsspec, fsspec.implementations.local, fsspec.utils, io, logging...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `fsspec-2026.3.0/fsspec/tests/abstract/copy.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.132)
- **Top Global Matches:** file_cluster_12: 7.132, file_cluster_15: 8.375, file_cluster_16: 8.936
- **Magnitude:** 348.92 | **LOC:** 558 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 6.667; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (56.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.3%), Complexity Load (formerly Cognitive Load) (26.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_copy_directory_to_existing_directory` **(Many-Argument Workhorses)** (Impact: 36.0)
  * `test_copy_glob_edge_cases` **(Many-Argument Workhorses)** (Impact: 28.5)
  * `test_copy_glob_to_existing_directory` **(Many-Argument Workhorses)** (Impact: 25.2)
  * `test_copy_directory_to_new_directory` **(Many-Argument Workhorses)** (Impact: 18.5)
  * `test_copy_list_of_files_to_existing_directory` **(Many-Argument Workhorses)** (Impact: 15.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 145
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 138`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 57`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 15`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 116`, Test Assertions `test: 17`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.667
  * `Betweenness (structural):` 6.9e-05 | `Closeness (structural):` 0.014286
  * `Imports (Out-Degree: 1):` fsspec.tests.abstract.common, hashlib, itertools, pytest
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `fsspec-2026.3.0/fsspec/implementations/github.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.613)
- **Top Global Matches:** file_cluster_4: 6.613, file_cluster_16: 9.848, file_cluster_15: 10.309
- **Magnitude:** 316.18 | **LOC:** 334 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 5.84; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 47.8261% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ls` **(Many-Argument Workhorses)** (Impact: 66.7)
    * *Intent:* """List files at given path Parameters ---------- path: str Location to list, relative to repo root ...
  * `_open` **(Many-Argument Workhorses)** (Impact: 22.3)
  * `rm_file` **(Many-Argument Workhorses)** (Impact: 18.3)
    * *Intent:* """ Remove a file from a specified branch using a given commit message. Since Github DELETE operatio...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 13.4)
  * `_get_sha_from_cache` **(Stateful Encapsulated Methods)** (Impact: 10.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 139
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 55`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 10`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.84
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` ..spec, ..utils, .http, .memory, base64, re, requests
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fsspec-2026.3.0/fsspec/tests/abstract/get.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.342)
- **Top Global Matches:** file_cluster_12: 6.342, file_cluster_7: 8.114, file_cluster_5: 9.517
- **Magnitude:** 303.6 | **LOC:** 588 | **CtrlFlow:** 6.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 6.667; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (49.5%), Guard Balance (formerly Safety Score) (40.4%), Complexity Load (formerly Cognitive Load) (17.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_get_glob_edge_cases` **(Many-Argument Workhorses)** (Impact: 29.8)
  * `test_get_directory_to_existing_directory` **(Many-Argument Workhorses)** (Impact: 26.5)
  * `test_get_directory_recursive` **(Defensive Guards)** (Impact: 15.9)
  * `test_get_glob_to_existing_directory` **(Many-Argument Workhorses)** (Impact: 14.9)
  * `test_get_glob_to_new_directory` **(Many-Argument Workhorses)** (Impact: 14.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 119
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 55`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 15`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 119`, Test Assertions `test: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.667
  * `Betweenness (structural):` 6.9e-05 | `Closeness (structural):` 0.014286
  * `Imports (Out-Degree: 2):` fsspec.implementations.local, fsspec.tests.abstract.common, hashlib, itertools, pytest
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `fsspec-2026.3.0/fsspec/gui.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.646)
- **Top Global Matches:** file_cluster_12: 6.646, file_cluster_5: 7.829, file_cluster_7: 8.075
- **Magnitude:** 295.02 | **LOC:** 418 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 5.84; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 62.7451% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `go_clicked` **(Stateful Encapsulated Methods)** (Impact: 25.9)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 18.5)
    * *Intent:* """ Parameters ---------- url : str (optional) Initial value of the URL to populate the dialog; shou...
  * `_register` **(Many-Argument Workhorses)** (Impact: 18.0)
    * *Intent:* # no signals to set up in the base class
  * `_emit` **(Stateful Encapsulated Methods)** (Impact: 11.2)
    * *Intent:* """An event happened, call its callbacks This method can be used in tests to simulate message passin...
  * `_signal` **(Stateful Encapsulated Methods)** (Impact: 7.5)
    * *Intent:* """This is called by a an action on a widget Within an self.ignore_events context, nothing happens. ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 122
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 66`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 16`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.84
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .core, .registry, ast, collections.abc, contextlib, logging, os, panel...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fsspec-2026.3.0/fsspec/implementations/smb.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.886)
- **Top Global Matches:** file_cluster_12: 5.886, file_cluster_16: 7.69, file_cluster_15: 8.122
- **Magnitude:** 294.54 | **LOC:** 417 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 5.84; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.3%)
- **Documentation Coverage:** 75.6098% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_open` **(Many-Argument Workhorses)** (Impact: 21.6)
    * *Intent:* # pylint: disable=too-many-arguments
  * `__init__` **(Many-Argument Workhorses)** (Impact: 15.6)
    * *Intent:* # pylint: disable=too-many-arguments
  * `_connect` **(Stateful Encapsulated Methods)** (Impact: 12.9)
  * `info` **(Compute Cores)** (Impact: 10.9)
  * `ls` **(Compute Cores)** (Impact: 9.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 139
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 71`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 13`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.84
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` ..AbstractFileSystem, ..utils, datetime, re, smbclient, smbprotocol.exceptions, stat, time...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fsspec-2026.3.0/fsspec/implementations/arrow.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.235)
- **Top Global Matches:** file_cluster_12: 6.235, file_cluster_15: 8.192, file_cluster_16: 8.652
- **Magnitude:** 275.42 | **LOC:** 313 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 5.84; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_open` **(Stateful Encapsulated Methods)** (Impact: 27.5)
  * `ls` **(Defensive Guards)** (Impact: 11.9)
  * `rm` **(Compute Cores)** (Impact: 11.6)
  * `_make_entry` **(Stateful Encapsulated Methods)** (Impact: 9.6)
  * `wrapper` **(Defensive Guards)** (Impact: 9.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 108
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 52`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 21`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.84
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` contextlib, errno, fsspec.spec, fsspec.utils, functools, io, os, pyarrow.fs...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fsspec-2026.3.0/fsspec/fuse.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.647)
- **Top Global Matches:** file_cluster_12: 5.647, file_cluster_15: 8.004, file_cluster_7: 9.043
- **Magnitude:** 273.96 | **LOC:** 325 | **CtrlFlow:** 13.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 5.84; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.4%)
- **Documentation Coverage:** 93.9394% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Compute Cores)** (Impact: 22.7)
    * *Intent:* """Mount filesystem from chained URL to MOUNT_POINT. Examples: python3 -m fsspec.fuse memory /usr/sh...
  * `getattr` **(Defensive Guards)** (Impact: 17.4)
  * `run` **(Many-Argument Workhorses)** (Impact: 11.5)
  * `read` **(Many-Argument Workhorses)** (Impact: 7.8)
  * `open` **(Compute Cores)** (Impact: 6.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 41 instances
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 144
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 62`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.84
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` argparse, errno, fsspec, fsspec.core, fuse, logging, os, stat...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `fsspec-2026.3.0/fsspec/implementations/gist.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.344)
- **Top Global Matches:** file_cluster_12: 8.344, file_cluster_9: 9.032, file_cluster_16: 10.126
- **Magnitude:** 257.54 | **LOC:** 242 | **CtrlFlow:** 32.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 5.84; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.8%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (71.1%)
- **Documentation Coverage:** 8.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ls` **(Many-Argument Workhorses)** (Impact: 23.7)
    * *Intent:* """ List files in the gist. Gists are single-level, so any 'path' is basically the filename, or empt...
  * `_get_kwargs_from_urls` **(Stateful Encapsulated Methods)** (Impact: 18.3)
    * *Intent:* """ Parse 'gist://' style URLs into GistFileSystem constructor kwargs. For example: gist://:TOKEN@<g...
  * `_open` **(Stateful Encapsulated Methods)** (Impact: 18.3)
    * *Intent:* """ Read a single file from the gist. """
  * `cat` **(Defensive Guards)** (Impact: 18.2)
    * *Intent:* """ Return {path: contents} for the given file or files. If 'recursive' is True, and path is empty, ...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 13.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 47`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 4`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.84
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` ..spec, ..utils, .memory, requests
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `fsspec-2026.3.0/fsspec/caching.py` (PYTHON) | Magnitude: 988.26 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 579), State Mutation (state_mutation: 228), Structural Keywords (return/def/void/export) (structural_boundaries: 151), Variable Declarations (core_var_decl: 124)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `fsspec-2026.3.0/fsspec/implementations/local.py` (PYTHON) | Magnitude: 625.62 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 361), Structural Keywords (return/def/void/export) (structural_boundaries: 135), State Mutation (state_mutation: 108), Variable Declarations (core_var_decl: 102)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `fsspec-2026.3.0/fsspec/implementations/sftp.py` (PYTHON) | Magnitude: 197.24 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 119), Structural Keywords (return/def/void/export) (structural_boundaries: 38), State Mutation (state_mutation: 38), Variable Declarations (core_var_decl: 32)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `fsspec-2026.3.0/fsspec/tests/abstract/open.py` (PYTHON) | Magnitude: 4.58 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Space Indentation (indent_spaces: 7), File & Network I/O (io: 5), Test Assertions (test: 3)
- `fsspec-2026.3.0/fsspec/tests/abstract/pipe.py` (PYTHON) | Magnitude: 4.58 | Delta: **0.137** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Test Assertions (test: 3), Defensive Checks (assert/try/guards) (safety: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `fsspec-2026.3.0/fsspec/json.py` (PYTHON) | Magnitude: 84.94 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Branches & Conditionals (branch: 20), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `fsspec-2026.3.0/fsspec/config.py` (PYTHON) | Magnitude: 114.76 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), State Mutation (state_mutation: 22), Branches & Conditionals (branch: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 18)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `fsspec-2026.3.0/fsspec/spec.py` -> **Severity: 6.912** (Bridge: 0.0691 * Flux: 100.0%)
- `fsspec-2026.3.0/fsspec/__init__.py` -> **Severity: 3.593** (Bridge: 0.0359 * Flux: 99.9991%)
- `fsspec-2026.3.0/fsspec/core.py` -> **Severity: 1.847** (Bridge: 0.0185 * Flux: 100.0%)
- `fsspec-2026.3.0/fsspec/utils.py` -> **Severity: 1.285** (Bridge: 0.0129 * Flux: 100.0%)
- `fsspec-2026.3.0/fsspec/implementations/local.py` -> **Severity: 1.18** (Bridge: 0.0118 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `fsspec-2026.3.0/fsspec/spec.py` -> **Severity: 36.693** (Embedded: 0.4755 * Error Risk: 77.1715%)
- `fsspec-2026.3.0/fsspec/utils.py` -> **Severity: 34.204** (Embedded: 0.4065 * Error Risk: 84.1523%)
- `fsspec-2026.3.0/fsspec/core.py` -> **Severity: 27.643** (Embedded: 0.3652 * Error Risk: 75.6892%)
- `fsspec-2026.3.0/fsspec/caching.py` -> **Severity: 24.992** (Embedded: 0.2903 * Error Risk: 86.1009%)
- `fsspec-2026.3.0/fsspec/config.py` -> **Severity: 24.78** (Embedded: 0.3002 * Error Risk: 82.5569%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `fsspec-2026.3.0/fsspec/__init__.py` -> **Severity: 7578.5** (Blast Radius: 75.785 * Doc Risk: 100.0%)
- `fsspec-2026.3.0/fsspec/utils.py` -> **Severity: 5201.227** (Blast Radius: 73.973 * Doc Risk: 70.3125%)
- `fsspec-2026.3.0/fsspec/core.py` -> **Severity: 4814.95** (Blast Radius: 68.785 * Doc Risk: 70.0%)
- `fsspec-2026.3.0/fsspec/spec.py` -> **Severity: 2834.882** (Blast Radius: 100.939 * Doc Risk: 28.0851%)
- `fsspec-2026.3.0/fsspec/compression.py` -> **Severity: 2613.092** (Blast Radius: 35.93 * Doc Risk: 72.7273%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 4199 call pairs -- scoped 34.3%, unique 0.0%, ambiguous 19.2%, external 46.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 4144 | 34.5% | 0.0% | 19.0% | 46.5% |
| embedded_python | 50 | 22.0% | 0.0% | 36.0% | 42.0% |
| shell | 5 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 55 source files by call graph, 0 headers by include count, 16 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `fsspec-2026.3.0/fsspec/transaction.py` | 25 | 51 | 29 |
| `fsspec-2026.3.0/fsspec/utils.py` | 21 | 63 | 56 |
| `fsspec-2026.3.0/fsspec/mapping.py` | 20 (+2 possible) | 56 | 25 |
| `fsspec-2026.3.0/fsspec/implementations/reference.py` | 19 | 42 | 113 |
| `fsspec-2026.3.0/fsspec/spec.py` | 16 (+30 possible) | 40 | 17 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 8 | 8 | 0 |
| requests | 6 | 8 | 0 |
| distributed | 2 | 3 | 0 |
| pyarrow | 2 | 2 | 0 |
| typing_extensions | 2 | 2 | 0 |
| yarl | 2 | 2 | 0 |
| aiohttp | 1 | 1 | 0 |
| backports | 1 | 1 | 0 |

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
