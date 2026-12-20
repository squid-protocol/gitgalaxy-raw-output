# ARCHITECTURAL_BRIEF: packaging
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
- **Scope:** 35 analyzed artifact(s), 11270 LOC.
- **Load-bearing artifact:** `packaging-26.0/src/packaging/specifiers.py` -- 9 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packaging-26.0/tests/test_tags.py` -- pulls in 19 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `packaging-26.0/tests/test_tags.py` at magnitude 751.92 (structural weight, not risk).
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
| Analyzed Artifacts (Scanned) | 35 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 41 |
| Total LOC | 11270 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 46.1% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4055 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.2788 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.1605 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 9 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 32 | 11111 | 91.4% |
| MAKEFILE | 1 | 124 | 2.9% |
| PLAINTEXT | 1 | 0 | 2.9% |
| SHELL | 1 | 35 | 2.9% |

## 4.1 SOURCE ENCODINGS
All 35 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 26%, Large Core Modules (3) 20%, Declarative / Non-Code 11%, Encapsulated Accessors Files 11%, Data / Markup / Trivial 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 34 | 97.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1 | 2.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 41*

**Composition by Extension & Reason:**
- `.rst`: 19x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 14x Excluded (Binary Format Detected), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unresolved Ambiguity (No Retainable Structure)
- `.toml`: 2x Excluded (Unsupported Extension: '.toml')
- `.apache`: 1x Excluded (Unsupported Extension: '.APACHE')
- `.bsd`: 1x Excluded (Unsupported Extension: '.BSD')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.metadata`: 1x Excluded (Unsupported Extension: '.metadata')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 68.0 | 22.4 | 22.3 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 82.6 | 50.6 | 53.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 8.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 10.2 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 69.2 | 20.2 | 11.8 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 99.6 | 2.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 49.2 | 38.9 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 7.4 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 71.6 | 95.1 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 289 | 22 | 17 | `packaging-26.0/tests/test_tags.py` |
| cleanup | 121 | 18 | 19 | `packaging-26.0/tests/test_requirements.py` |
| guards | 1100 | 30 | 80 | `packaging-26.0/tests/test_tags.py` |
| danger | 294 | 25 | 22 | `packaging-26.0/src/packaging/pylock.py` |
| concurrency | 88 | 11 | 8 | `packaging-26.0/src/packaging/tags.py` |
| connectivity | 688 | 31 | 56 | `packaging-26.0/tests/test_tags.py` |
| io | 45 | 14 | 4 | `packaging-26.0/src/packaging/_parser.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 12 | 4 | 3 | `packaging-26.0/src/packaging/_musllinux.py` |
| time | 1 | 1 | 0 | `packaging-26.0/tests/test_pylock.py` |
| serialization | 3 | 2 | 0 | `packaging-26.0/tests/test_tags.py` |
| regex | 44 | 9 | 4 | `packaging-26.0/src/packaging/_tokenizer.py` |
| events | 2 | 2 | 0 | `packaging-26.0/src/packaging/pylock.py` |
| tests | 842 | 14 | 95 | `packaging-26.0/tests/test_tags.py` |
| docs | 226 | 21 | 17 | `packaging-26.0/src/packaging/metadata.py` |
| debt | 75 | 12 | 3 | `packaging-26.0/docs/Makefile` |
| mutation | 2772 | 31 | 191 | `packaging-26.0/tests/test_tags.py` |
| dead_code | 347 | 13 | 34 | `packaging-26.0/tests/test_tags.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **2.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0444**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `packaging-26.0/src/packaging/_parser.py` (Hits: 12)
- `packaging-26.0/tests/manylinux/build.sh` (Hits: 8)
- `packaging-26.0/tests/test_elffile.py` (Hits: 5)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **specifiers.py** (`packaging-26.0/src/packaging/specifiers.py`) — 9 inbound connections
2. **version.py** (`packaging-26.0/src/packaging/version.py`) — 9 inbound connections
3. **utils.py** (`packaging-26.0/src/packaging/utils.py`) — 8 inbound connections
4. **markers.py** (`packaging-26.0/src/packaging/markers.py`) — 5 inbound connections
5. **_elffile.py** (`packaging-26.0/src/packaging/_elffile.py`) — 3 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_tags.py** (`packaging-26.0/tests/test_tags.py`) — 19 outbound dependencies
2. **metadata.py** (`packaging-26.0/src/packaging/metadata.py`) — 15 outbound dependencies
3. **test_manylinux.py** (`packaging-26.0/tests/test_manylinux.py`) — 14 outbound dependencies
4. **test_pylock.py** (`packaging-26.0/tests/test_pylock.py`) — 14 outbound dependencies
5. **pylock.py** (`packaging-26.0/src/packaging/pylock.py`) — 13 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_cmpkey` **(Many-Argument Workhorses)** (@ `packaging-26.0/src/packaging/version.py`) -> Impact: **47.9** | LOC: 59
- `parse_email` **(Many-Argument Workhorses)** (@ `packaging-26.0/src/packaging/metadata.py`) -> Impact: **45.7** | LOC: 179
  * *Intent:* """Parse a distribution's metadata stored as email headers (e.g. from ``METADATA``). This function returns a two-item tuple of dicts. The first dict i...
- `canonicalize_license_expression` **(Compute Cores)** (@ `packaging-26.0/src/packaging/licenses/__init__.py`) -> Impact: **41.2** | LOC: 88
- `filter` **(Many-Argument Workhorses)** (@ `packaging-26.0/src/packaging/specifiers.py`) -> Impact: **40.6** | LOC: 92
- `cpython_tags` **(Many-Argument Workhorses)** (@ `packaging-26.0/src/packaging/tags.py`) -> Impact: **34.0** | LOC: 54
- `mac_platforms` **(Many-Argument Workhorses)** (@ `packaging-26.0/src/packaging/tags.py`) -> Impact: **31.4** | LOC: 74
- `filter` **(Many-Argument Workhorses)** (@ `packaging-26.0/src/packaging/specifiers.py`) -> Impact: **31.1** | LOC: 61
- `_cpython_abis` **(Stateful Encapsulated Methods)** (@ `packaging-26.0/src/packaging/tags.py`) -> Impact: **27.5** | LOC: 31
- `_write_metadata` **(Stateful Encapsulated Methods)** (@ `packaging-26.0/src/packaging/metadata.py`) -> Impact: **25.5** | LOC: 25
  * *Intent:* """ Return an RFC822 message with the metadata. """
- `__replace__` **(Compute Cores)** (@ `packaging-26.0/src/packaging/version.py`) -> Impact: **24.1** | LOC: 32

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `packaging-26.0/src/packaging` | 15 | 3333.04 | 31.86% | 18.2% |
| `packaging-26.0/tests` | 14 | 2604.46 | 13.96% | 0.0% |
| `packaging-26.0/src/packaging/licenses` | 2 | 152.62 | 34.01% | 0.0% |
| `packaging-26.0/docs` | 3 | 65.4 | 0.0% | 0.0% |
| `packaging-26.0/tests/manylinux` | 1 | 26.6 | 20.55% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `packaging-26.0/src/packaging/_structures.py` -> **100.0%** Exposure
- `packaging-26.0/src/packaging/specifiers.py` -> **42.2707%** Exposure
- `packaging-26.0/src/packaging/_parser.py` -> **41.6904%** Exposure
- `packaging-26.0/src/packaging/requirements.py` -> **36.837%** Exposure
- `packaging-26.0/src/packaging/pylock.py` -> **17.9237%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `packaging-26.0/src/packaging/licenses/__init__.py` -> **100.0%** Exposure
- `packaging-26.0/src/packaging/markers.py` -> **100.0%** Exposure
- `packaging-26.0/src/packaging/metadata.py` -> **100.0%** Exposure
- `packaging-26.0/src/packaging/specifiers.py` -> **100.0%** Exposure
- `packaging-26.0/src/packaging/tags.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `packaging-26.0/tests/test_tags.py` -> **97** Orphaned Functions | **0** Duplicates
- `packaging-26.0/tests/test_metadata.py` -> **70** Orphaned Functions | **0** Duplicates
- `packaging-26.0/tests/test_requirements.py` -> **37** Orphaned Functions | **0** Duplicates
- `packaging-26.0/tests/test_specifiers.py` -> **34** Orphaned Functions | **0** Duplicates
- `packaging-26.0/tests/test_markers.py` -> **31** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `205` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `packaging-26.0/tests/test_tags.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.602)
- **Top Global Matches:** file_cluster_12: 7.602, file_cluster_5: 9.163, file_cluster_10: 9.976
- **Magnitude:** 751.92 | **LOC:** 1691 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 11.654; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.9%), Complexity Load (formerly Cognitive Load) (38.3%), Connectivity (formerly Api Exposure) (13.0%)
- **Documentation Coverage:** 97.5936% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_linux_platforms_musllinux` **(Many-Argument Workhorses)** (Impact: 14.9)
  * `test_linux_use_manylinux_compatible` **(Many-Argument Workhorses)** (Impact: 12.8)
  * `test_version_detection` **(Defensive Guards)** (Impact: 9.6)
  * `test_linux_platforms_manylinux2014_armhf_abi` **(Many-Argument Workhorses)** (Impact: 8.0)
  * `test_debug` **(Many-Argument Workhorses)** (Impact: 8.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 27 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 212
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 350`, Calls & Signatures With Arguments `args: 213`, Function Declarations `func_start: 123`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 158`, Unreferenced Definitions `unreferenced_by_name: 97`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 136`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 171`, Documentation Blocks `doc: 4`, Test Assertions `test: 212`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.654
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, collections.abc, ctypes, importlib, os, packaging, packaging._manylinux, packaging._musllinux...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packaging-26.0/src/packaging/tags.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.364)
- **Top Global Matches:** file_cluster_12: 8.364, file_cluster_5: 8.644, file_cluster_4: 9.662
- **Magnitude:** 615.88 | **LOC:** 652 | **CtrlFlow:** 32.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 45.557; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.6%), Guard Balance (formerly Safety Score) (81.2%), Complexity Load (formerly Cognitive Load) (53.6%)
- **Documentation Coverage:** 73.5849% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cpython_tags` **(Many-Argument Workhorses)** (Impact: 34.0)
  * `mac_platforms` **(Many-Argument Workhorses)** (Impact: 31.4)
  * `_cpython_abis` **(Stateful Encapsulated Methods)** (Impact: 27.5)
  * `_mac_binary_formats` **(Stateful Encapsulated Methods)** (Impact: 22.3)
  * `generic_tags` **(Many-Argument Workhorses)** (Impact: 17.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 84 instances
* *Async & Concurrency (weighted view):* 38
* *State Mutation (weighted view):* 267
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 101`, Structural Keywords (return/def/void/export) `structural_boundaries: 93`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 99`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 16`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 45.557
  * `Betweenness (structural):` 0.035294 | `Closeness (structural):` 0.194805
  * `Imports (Out-Degree: 2):` ._manylinux, ._musllinux, __future__, importlib.machinery, logging, platform, re, struct...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packaging-26.0/src/packaging/metadata.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.501)
- **Top Global Matches:** file_cluster_5: 7.501, file_cluster_12: 9.053, file_cluster_7: 11.018
- **Magnitude:** 523.82 | **LOC:** 979 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **15**; blast radius 14.955; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (34.9%)
- **Documentation Coverage:** 67.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_email` **(Many-Argument Workhorses)** (Impact: 45.7)
    * *Intent:* """Parse a distribution's metadata stored as email headers (e.g. from ``METADATA``). This function r...
  * `_write_metadata` **(Stateful Encapsulated Methods)** (Impact: 25.5)
    * *Intent:* """ Return an RFC822 message with the metadata. """
  * `from_raw` **(Many-Argument Workhorses)** (Impact: 14.8)
    * *Intent:* """Create an instance from :class:`RawMetadata`. If *validate* is true, all metadata will be validat...
  * `_process_license_files` **(Stateful Encapsulated Methods)** (Impact: 13.4)
  * `from_email` **(Defensive Guards)** (Impact: 13.3)
    * *Intent:* """Parse metadata from email headers. If *validate* is true, the metadata will be validated. All exc...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 78 instances
* *State Mutation (weighted view):* 262
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 106`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 26`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 50`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 14.955
  * `Betweenness (structural):` 0.001681 | `Closeness (structural):` 0.028571
  * `Imports (Out-Degree: 5):` .licenses, .requirements, .specifiers, .utils, .version, __future__, email.feedparser, email.header...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packaging-26.0/src/packaging/specifiers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.781)
- **Top Global Matches:** file_cluster_12: 7.781, file_cluster_5: 7.953, file_cluster_16: 9.256
- **Magnitude:** 513.64 | **LOC:** 1069 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **7**; blast radius 72.933; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 53.9474% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `filter` **(Many-Argument Workhorses)** (Impact: 40.6)
  * `filter` **(Many-Argument Workhorses)** (Impact: 31.1)
  * `__and__` **(Defensive Guards)** (Impact: 17.1)
    * *Intent:* """Return a SpecifierSet which is a combination of the two sets. :param other: The other object to c...
  * `_compare_greater_than` **(Stateful Encapsulated Methods)** (Impact: 15.7)
    * *Intent:* # Convert our spec to a Version instance, since we'll want to work with # it as a version. spec = se...
  * `contains` **(Many-Argument Workhorses)** (Impact: 13.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 54 instances
* *State Mutation (weighted view):* 190
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 133`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 82`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 35`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 72.933
  * `Betweenness (structural):` 0.021569 | `Closeness (structural):` 0.265934
  * `Imports (Out-Degree: 2):` .utils, .version, __future__, abc, itertools, re, typing
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `packaging-26.0/src/packaging/version.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.333)
- **Top Global Matches:** file_cluster_0: 8.333, file_cluster_16: 8.919, file_cluster_12: 9.231
- **Magnitude:** 466.14 | **LOC:** 793 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **8**; blast radius 98.335; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 48.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_cmpkey` **(Many-Argument Workhorses)** (Impact: 47.9)
  * `__replace__` **(Compute Cores)** (Impact: 24.1)
  * `_validate_pre` **(Stateful Encapsulated Methods)** (Impact: 10.5)
  * `_validate_release` **(Stateful Encapsulated Methods)** (Impact: 10.4)
  * `__str__` **(Compute Cores)** (Impact: 10.0)
    * *Intent:* """A string representation of the version that can be round-tripped. >>> str(Version("1.0a5")) '1.0a...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 49 instances
* *State Mutation (weighted view):* 182
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 127`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 84`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 98.335
  * `Betweenness (structural):` 0.012605 | `Closeness (structural):` 0.279503
  * `Imports (Out-Degree: 1):` ._structures, __future__, functools, re, sys, typing, typing_extensions, warnings
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `packaging-26.0/tests/test_metadata.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.958)
- **Top Global Matches:** file_cluster_12: 6.958, file_cluster_5: 9.383, file_cluster_7: 9.602
- **Magnitude:** 416.48 | **LOC:** 1197 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 11.654; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.9%), Complexity Load (formerly Cognitive Load) (14.3%), Connectivity (formerly Api Exposure) (11.9%)
- **Documentation Coverage:** 98.7013% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_invalid_with_cause` **(Stateful Encapsulated Methods)** (Impact: 10.7)
  * `test_headers` **(Defensive Guards)** (Impact: 10.7)
  * `test_complete` **(Defensive Guards)** (Impact: 5.1)
    * *Intent:* """Test all fields (except `Obsoletes-Dist`). `Obsoletes-Dist` was sacrificed to provide a value for...
  * `test_large` **(I/O & Config Routines)** (Impact: 3.9)
  * `test_body` **(Defensive Guards)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 261`, Calls & Signatures With Arguments `args: 73`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 140`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 70`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 76`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 147`, Documentation Blocks `doc: 3`, Test Assertions `test: 131`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.654
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` __future__, email.message, inspect, packaging, packaging.metadata, pathlib, pytest, textwrap
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packaging-26.0/tests/test_specifiers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.249)
- **Top Global Matches:** file_cluster_15: 7.249, file_cluster_13: 7.35, file_cluster_2: 8.24
- **Magnitude:** 399.74 | **LOC:** 1967 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 11.654; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.6%), Connectivity (formerly Api Exposure) (10.5%), Complexity Load (formerly Cognitive Load) (6.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_specifier_filter` **(Many-Argument Workhorses)** (Impact: 11.4)
  * `test_specifier_filter` **(Many-Argument Workhorses)** (Impact: 11.4)
  * `test_specifier_contains_installed_prereleases` **(Many-Argument Workhorses)** (Impact: 9.6)
  * `test_specifiers` **(Defensive Guards)** (Impact: 7.7)
  * `test_specifiers_normalized` **(Compute Cores)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 145
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 190`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 77`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* Public / Exported Surface `api: 53`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 118`, Documentation Blocks `doc: 11`, Test Assertions `test: 95`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.654
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .test_version, __future__, collections.abc, itertools, operator, packaging.specifiers, packaging.version, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packaging-26.0/tests/test_version.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.784)
- **Top Global Matches:** file_cluster_12: 7.784, file_cluster_15: 8.92, file_cluster_13: 9.476
- **Magnitude:** 281.8 | **LOC:** 1034 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 14.955; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (69.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.6%), Complexity Load (formerly Cognitive Load) (7.3%)
- **Documentation Coverage:** 95.5224% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `reset_version_parts` **(Compute Cores)** (Impact: 9.5)
    * *Intent:* # Taken from hatchling 1.28 # https://github.com/pypa/packaging/blob/20.9/packaging/version.py#L301-...
  * `test_comparison_true` **(Generic / Templated Code)** (Impact: 2.4)
  * `test_comparison_false` **(Generic / Templated Code)** (Impact: 2.4)
  * `test_compare_other` **(Annotated & Test Methods)** (Impact: 2.2)
  * `test_normalized_versions` **(Type Conversions)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 184`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 57`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 67`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 80`, Documentation Blocks `doc: 3`, Test Assertions `test: 103`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.955
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.028571
  * `Imports (Out-Degree: 1):` __future__, collections.abc, copy, itertools, operator, packaging.version, pretend, pytest...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packaging-26.0/src/packaging/pylock.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.451)
- **Top Global Matches:** file_cluster_5: 7.451, file_cluster_7: 10.197, file_cluster_12: 11.103
- **Magnitude:** 279.22 | **LOC:** 636 | **CtrlFlow:** 8.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 13.635; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.4%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 88.172% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_from_dict` **(Stateful Encapsulated Methods)** (Impact: 15.8)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 12.8)
  * `_get_sequence` **(Stateful Encapsulated Methods)** (Impact: 11.0)
  * `_toml_value` **(Stateful Encapsulated Methods)** (Impact: 9.0)
  * `_get_sequence_as` **(Stateful Encapsulated Methods)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 77
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 135`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 59`, State Mutation `state_mutation: 33`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.635
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.028571
  * `Imports (Out-Degree: 4):` .markers, .specifiers, .utils, .version, __future__, collections.abc, dataclasses, datetime...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packaging-26.0/tests/test_requirements.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.447)
- **Top Global Matches:** file_cluster_13: 7.447, file_cluster_15: 7.913, file_cluster_11: 8.614
- **Magnitude:** 231.22 | **LOC:** 708 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 11.654; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (36.9%), Complexity Load (formerly Cognitive Load) (13.3%), Connectivity (formerly Api Exposure) (11.2%)
- **Documentation Coverage:** 94.5946% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_basic_valid_requirement_parsing` **(Many-Argument Workhorses)** (Impact: 23.0)
  * `test_str_and_repr` **(Annotated & Test Methods)** (Impact: 2.8)
  * `test_error_when_local_version_label_is_used_incorrectly` **(Annotated & Test Methods)** (Impact: 2.6)
  * `test_equivalent_reqs_equal_hashes_unequal_strings` **(Type Conversions)** (Impact: 2.5)
  * `test_equal_reqs_equal_hashes` **(Defensive Guards)** (Impact: 2.4)
    * *Intent:* """Requirement objects created from equal strings should be equal."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 153`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 57`, Unreferenced Definitions `unreferenced_by_name: 37`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 70`, Documentation Blocks `doc: 3`, Test Assertions `test: 76`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.654
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, packaging.markers, packaging.requirements, packaging.specifiers, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packaging-26.0/src/packaging/markers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.484)
- **Top Global Matches:** file_cluster_12: 7.484, file_cluster_5: 8.064, file_cluster_16: 9.877
- **Magnitude:** 221.98 | **LOC:** 389 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **10**; blast radius 28.042; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (36.0%)
- **Documentation Coverage:** 95.6522% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_format_marker` **(Stateful Encapsulated Methods)** (Impact: 20.4)
  * `_evaluate_markers` **(Stateful Encapsulated Methods)** (Impact: 18.9)
  * `evaluate` **(Many-Argument Workhorses)** (Impact: 13.9)
  * `_normalize` **(Stateful Encapsulated Methods)** (Impact: 12.9)
  * `_eval_op` **(Stateful Encapsulated Methods)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 96
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 38`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 17`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 28.042
  * `Betweenness (structural):` 0.012745 | `Closeness (structural):` 0.155556
  * `Imports (Out-Degree: 4):` ._parser, ._tokenizer, .specifiers, .utils, __future__, operator, os, platform...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `packaging-26.0/src/packaging/_parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.441)
- **Top Global Matches:** file_cluster_12: 7.441, file_cluster_16: 7.576, file_cluster_15: 7.825
- **Magnitude:** 192.32 | **LOC:** 366 | **CtrlFlow:** 12.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 25.82; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parse_requirement_details` **(Stateful Encapsulated Methods)** (Impact: 12.4)
  * `_parse_version_many` **(Stateful Encapsulated Methods)** (Impact: 8.4)
    * *Intent:* """ version_many = (SPECIFIER (WS? COMMA WS? SPECIFIER)*)? """
  * `_parse_extras_list` **(Stateful Encapsulated Methods)** (Impact: 8.3)
    * *Intent:* """ extras_list = identifier (wsp* ',' wsp* identifier)* """
  * `_parse_marker_op` **(Stateful Encapsulated Methods)** (Impact: 8.0)
    * *Intent:* """ marker_op = IN | NOT IN | OP """
  * `_parse_marker_var` **(Stateful Encapsulated Methods)** (Impact: 6.3)
    * *Intent:* """ marker_var = VARIABLE | QUOTED_STRING """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 83
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 43`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 16`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 13`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 25.82
  * `Betweenness (structural):` 0.00042 | `Closeness (structural):` 0.140659
  * `Imports (Out-Degree: 1):` ._tokenizer, __future__, ast, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packaging-26.0/tests/test_markers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.53)
- **Top Global Matches:** file_cluster_12: 7.53, file_cluster_13: 8.315, file_cluster_15: 8.69
- **Magnitude:** 145.36 | **LOC:** 482 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 11.654; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.9%), Connectivity (formerly Api Exposure) (11.6%), Complexity Load (formerly Cognitive Load) (8.0%)
- **Documentation Coverage:** 96.9231% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_evaluates` **(Generic / Templated Code)** (Impact: 4.7)
  * `test_evaluate_pep345_markers` **(Generic / Templated Code)** (Impact: 4.7)
  * `test_matches_expected` **(I/O & Config Routines)** (Impact: 4.2)
  * `test_version_like_equality` **(Generic / Templated Code)** (Impact: 2.7)
  * `test_str_repr_eq_hash` **(Defensive Guards)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 30`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 2`, Test Assertions `test: 62`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.654
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, collections, itertools, os, packaging._parser, packaging.markers, platform, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packaging-26.0/src/packaging/_manylinux.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.285)
- **Top Global Matches:** file_cluster_12: 7.285, file_cluster_5: 7.94, file_cluster_16: 9.223
- **Magnitude:** 133.56 | **LOC:** 263 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 44.223; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (58.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (45.9%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_is_compatible` **(Stateful Encapsulated Methods)** (Impact: 18.6)
    * *Intent:* # From PEP 513, PEP 600
  * `platform_tags` **(Compute Cores)** (Impact: 17.8)
    * *Intent:* """Generate manylinux tags compatible to the current platform. :param archs: Sequence of compatible ...
  * `_is_linux_armhf` **(Stateful Encapsulated Methods)** (Impact: 9.1)
    * *Intent:* # hard-float ABI can be detected from the ELF header of the running # process # https://static.docs....
  * `_have_compatible_abi` **(Encapsulated Accessors)** (Impact: 7.2)
  * `_is_linux_i686` **(Encapsulated Accessors)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 23`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 44.223
  * `Betweenness (structural):` 0.007563 | `Closeness (structural):` 0.168513
  * `Imports (Out-Degree: 1):` ._elffile, __future__, _manylinux, collections, contextlib, ctypes, functools, os...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packaging-26.0/tests/test_pylock.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.758)
- **Top Global Matches:** file_cluster_13: 7.758, file_cluster_11: 7.826, file_cluster_12: 7.957
- **Magnitude:** 130.42 | **LOC:** 581 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 11.654; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.1%), Connectivity (formerly Api Exposure) (10.8%), Complexity Load (formerly Cognitive Load) (4.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_validate` **(I/O & Config Routines)** (Impact: 3.0)
  * `test_pylock_packages_with_archive_directory_and_vcs` **(I/O & Config Routines)** (Impact: 2.5)
  * `test_hash_validation` **(Type Conversions)** (Impact: 2.4)
  * `test_pylock_packages_with_dist_and_archive` **(I/O & Config Routines)** (Impact: 2.3)
  * `test_pylock_basic_package` **(Defensive Guards)** (Impact: 2.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 132`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 35`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 30`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Test Assertions `test: 57`, Resource Cleanup (close/free/dispose) `cleanup: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.654
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` __future__, datetime, packaging.markers, packaging.pylock, packaging.specifiers, packaging.utils, packaging.version, pathlib...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packaging-26.0/src/packaging/licenses/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 8.708)
- **Top Global Matches:** file_cluster_1: 8.708, file_cluster_3: 48.636, file_cluster_8: 70.318
- **Magnitude:** 118.8 | **LOC:** 148 | **CtrlFlow:** 31.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 14.196; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.6%), Complexity Load (formerly Cognitive Load) (68.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `canonicalize_license_expression` **(Compute Cores)** (Impact: 41.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.196
  * `Betweenness (structural):` 0.001681 | `Closeness (structural):` 0.038095
  * `Imports (Out-Degree: 1):` ._spdx, __future__, re, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packaging-26.0/src/packaging/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.42)
- **Top Global Matches:** file_cluster_12: 7.42, file_cluster_5: 8.563, file_cluster_15: 9.877
- **Magnitude:** 107.16 | **LOC:** 159 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **5**; blast radius 64.236; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (44.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_wheel_filename` **(Defensive Guards)** (Impact: 13.4)
  * `parse_sdist_filename` **(Defensive Guards)** (Impact: 8.4)
  * `canonicalize_name` **(Type Conversions)** (Impact: 7.5)
  * `canonicalize_version` **(Defensive Guards)** (Impact: 6.6)
  * `is_normalized_name` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 64.236
  * `Betweenness (structural):` 0.042857 | `Closeness (structural):` 0.254135
  * `Imports (Out-Degree: 2):` .tags, .version, __future__, re, typing
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `packaging-26.0/tests/test_manylinux.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.452)
- **Top Global Matches:** file_cluster_12: 8.452, file_cluster_5: 9.029, file_cluster_10: 9.887
- **Magnitude:** 88.78 | **LOC:** 208 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 11.654; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (37.7%), Guard Balance (formerly Safety Score) (37.4%), Connectivity (formerly Api Exposure) (11.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_parse_elf_bad_executable` **(Annotated & Test Methods)** (Impact: 4.7)
  * `test_glibc_version_string` **(Annotated & Test Methods)** (Impact: 3.1)
  * `test_module_declaration` **(Annotated & Test Methods)** (Impact: 3.0)
  * `test_module_declaration_missing_attribute` **(Generic / Templated Code)** (Impact: 2.7)
  * `test_is_manylinux_compatible_glibc_support` **(Annotated & Test Methods)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 16`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 20`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Test Assertions `test: 43`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.654
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, collections.abc, ctypes, os, packaging, packaging._manylinux, pathlib, platform...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packaging-26.0/src/packaging/_tokenizer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.233)
- **Top Global Matches:** file_cluster_15: 7.233, file_cluster_0: 7.283, file_cluster_13: 8.67
- **Magnitude:** 84.28 | **LOC:** 194 | **CtrlFlow:** 7.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 42.814; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Connectivity (formerly Api Exposure) (58.1%), Guard Balance (formerly Safety Score) (56.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `enclosing_tokens` **(Many-Argument Workhorses)** (Impact: 12.2)
  * `raise_syntax_error` **(Many-Argument Workhorses)** (Impact: 7.6)
  * `check` **(Defensive Guards)** (Impact: 7.0)
    * *Intent:* """Check whether the next token has the provided name. By default, if the check succeeds, the token ...
  * `expect` **(Parameter Forwarders)** (Impact: 4.4)
    * *Intent:* """Expect a certain token name next, failing with a syntax error otherwise. The token is *not* read....
  * `consume` **(Parameter Forwarders)** (Impact: 3.7)
    * *Intent:* """Move beyond provided token name, if at current position."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 16`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 10`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 42.814
  * `Betweenness (structural):` 0.006723 | `Closeness (structural):` 0.154286
  * `Imports (Out-Degree: 1):` .specifiers, __future__, contextlib, dataclasses, re, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packaging-26.0/src/packaging/requirements.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.681)
- **Top Global Matches:** file_cluster_15: 8.681, file_cluster_16: 9.428, file_cluster_0: 9.488
- **Magnitude:** 52.22 | **LOC:** 87 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 19.149; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Guard Balance (formerly Safety Score) (52.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (49.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_iter_parts` **(Stateful Encapsulated Methods)** (Impact: 11.2)
  * `__eq__` **(Defensive Guards)** (Impact: 10.9)
  * `__init__` **(Defensive Guards)** (Impact: 7.6)
    * *Intent:* # TODO: Can we test whether something is contained within a requirement? # If so how do we do that? ...
  * `__str__` **(Parameter Forwarders)** (Impact: 1.5)
  * `__repr__` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 4`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.149
  * `Betweenness (structural):` 0.007283 | `Closeness (structural):` 0.085714
  * `Imports (Out-Degree: 5):` ._parser, ._tokenizer, .markers, .specifiers, .utils, __future__, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packaging-26.0/src/packaging/_elffile.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.574)
- **Top Global Matches:** file_cluster_16: 6.574, file_cluster_13: 7.989, file_cluster_15: 8.075
- **Magnitude:** 44.94 | **LOC:** 109 | **CtrlFlow:** 4.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 96.741; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (54.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (39.6%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 5.7)
  * `interpreter` **(Defensive Guards)** (Impact: 5.0)
    * *Intent:* """ The path recorded in the ``PT_INTERP`` section header. """
  * `_read` **(Encapsulated Accessors)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 16`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 7`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 96.741
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.177465
  * `Imports (Out-Degree: 0):` __future__, enum, os, struct, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packaging-26.0/tests/test_elffile.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.153)
- **Top Global Matches:** file_cluster_13: 7.153, file_cluster_11: 7.179, file_cluster_15: 8.036
- **Magnitude:** 44.82 | **LOC:** 105 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 11.654; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.3%), Complexity Load (formerly Cognitive Load) (24.0%), Connectivity (formerly Api Exposure) (8.3%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_elffile_musl` **(Defensive Guards)** (Impact: 2.9)
  * `test_elffile_glibc` **(Defensive Guards)** (Impact: 2.7)
  * `test_elffle_no_interpreter_section` **(Defensive Guards)** (Impact: 2.6)
  * `test_elffile_bad_ident` **(Annotated & Test Methods)** (Impact: 1.6)
  * `test_elffile_no_section` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* """Enough for magic, but not the section definitions."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 15`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 6`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 2`, Test Assertions `test: 12`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.654
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` io, packaging._elffile, pathlib, pytest, struct
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packaging-26.0/tests/test_musllinux.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.5)
- **Top Global Matches:** file_cluster_5: 7.5, file_cluster_12: 7.547, file_cluster_7: 9.037
- **Magnitude:** 42.92 | **LOC:** 94 | **CtrlFlow:** 3.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 11.654; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (58.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (37.1%), Connectivity (formerly Api Exposure) (7.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_get_musl_version` **(Many-Argument Workhorses)** (Impact: 8.7)
  * `test_parse_musl_version` **(Annotated & Test Methods)** (Impact: 1.8)
  * `mock_run` **(Generic / Templated Code)** (Impact: 1.8)
  * `clear_lru_cache` **(Annotated & Test Methods)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 16`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 4`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 11.654
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, collections, collections.abc, packaging, packaging._musllinux, pathlib, pretend, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packaging-26.0/src/packaging/_musllinux.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.728)
- **Top Global Matches:** file_cluster_5: 8.728, file_cluster_12: 8.957, file_cluster_0: 10.407
- **Magnitude:** 41.9 | **LOC:** 86 | **CtrlFlow:** 28.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 44.223; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (60.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (35.8%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parse_musl_version` **(Stateful Encapsulated Methods)** (Impact: 10.3)
  * `platform_tags` **(Generic / Templated Code)** (Impact: 6.5)
    * *Intent:* """Generate musllinux tags compatible to the current platform. :param archs: Sequence of compatible ...
  * `_get_musl_version` **(Stateful Encapsulated Methods)** (Impact: 5.2)
    * *Intent:* """Detect currently-running musl runtime version. This is done by checking the specified executable'...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 6 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 6`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 44.223
  * `Betweenness (structural):` 0.007563 | `Closeness (structural):` 0.168513
  * `Imports (Out-Degree: 1):` ._elffile, __future__, functools, re, subprocess, sys, sysconfig, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packaging-26.0/docs/conf.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.951)
- **Top Global Matches:** file_cluster_12: 5.951, file_cluster_2: 6.71, file_cluster_7: 6.71
- **Magnitude:** 33.92 | **LOC:** 101 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 11.654; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 18`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 1`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 11.654
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` os
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `packaging-26.0/src/packaging/_parser.py` (PYTHON) | Magnitude: 192.32 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 198), Structural Keywords (return/def/void/export) (structural_boundaries: 73), Variable Declarations (core_var_decl: 68), snake_case Names (design_snake_case: 62)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `packaging-26.0/tests/test_elffile.py` (PYTHON) | Magnitude: 44.82 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Variable Declarations (core_var_decl: 16), State Mutation (state_mutation: 15)
- `packaging-26.0/tests/test_pylock.py` (PYTHON) | Magnitude: 130.42 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 460), Structural Keywords (return/def/void/export) (structural_boundaries: 132), Variable Declarations (core_var_decl: 68), snake_case Names (design_snake_case: 68)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `packaging-26.0/src/packaging/_tokenizer.py` (PYTHON) | Magnitude: 84.28 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 115), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Regex & String Matching (regex_execution: 20), State Mutation (state_mutation: 16)
- `packaging-26.0/tests/test_specifiers.py` (PYTHON) | Magnitude: 399.74 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1630), Structural Keywords (return/def/void/export) (structural_boundaries: 190), Defensive Checks (assert/try/guards) (safety: 118), Test Assertions (test: 95)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `packaging-26.0/tests/test_musllinux.py` (PYTHON) | Magnitude: 42.92 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Variable Declarations (core_var_decl: 21), State Mutation (state_mutation: 16)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packaging-26.0/src/packaging/utils.py` -> **Severity: 4.286** (Bridge: 0.0429 * Flux: 100.0%)
- `packaging-26.0/src/packaging/tags.py` -> **Severity: 3.529** (Bridge: 0.0353 * Flux: 100.0%)
- `packaging-26.0/src/packaging/specifiers.py` -> **Severity: 2.157** (Bridge: 0.0216 * Flux: 100.0%)
- `packaging-26.0/src/packaging/markers.py` -> **Severity: 1.274** (Bridge: 0.0127 * Flux: 100.0%)
- `packaging-26.0/src/packaging/version.py` -> **Severity: 1.26** (Bridge: 0.0126 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packaging-26.0/src/packaging/version.py` -> **Severity: 18.935** (Embedded: 0.2795 * Error Risk: 67.7436%)
- `packaging-26.0/src/packaging/specifiers.py` -> **Severity: 18.806** (Embedded: 0.2659 * Error Risk: 70.7156%)
- `packaging-26.0/src/packaging/utils.py` -> **Severity: 18.317** (Embedded: 0.2541 * Error Risk: 72.0743%)
- `packaging-26.0/src/packaging/tags.py` -> **Severity: 15.817** (Embedded: 0.1948 * Error Risk: 81.1939%)
- `packaging-26.0/src/packaging/_structures.py` -> **Severity: 10.321** (Embedded: 0.2064 * Error Risk: 50.0%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `packaging-26.0/src/packaging/_structures.py` -> **Severity: 10514.3** (Blast Radius: 105.143 * Doc Risk: 100.0%)
- `packaging-26.0/src/packaging/utils.py` -> **Severity: 6423.6** (Blast Radius: 64.236 * Doc Risk: 100.0%)
- `packaging-26.0/src/packaging/_elffile.py` -> **Severity: 5804.46** (Blast Radius: 96.741 * Doc Risk: 60.0%)
- `packaging-26.0/src/packaging/version.py` -> **Severity: 4720.08** (Blast Radius: 98.335 * Doc Risk: 48.0%)
- `packaging-26.0/src/packaging/specifiers.py` -> **Severity: 3934.546** (Blast Radius: 72.933 * Doc Risk: 53.9474%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2057 call pairs -- scoped 46.6%, unique 0.0%, ambiguous 0.6%, external 52.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 2045 | 46.8% | 0.0% | 0.6% | 52.5% |
| shell | 12 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 29 source files by call graph, 0 headers by include count, 6 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packaging-26.0/src/packaging/version.py` | 11 | 82 | 97 |
| `packaging-26.0/src/packaging/specifiers.py` | 7 | 57 | 77 |
| `packaging-26.0/src/packaging/utils.py` | 6 | 19 | 24 |
| `packaging-26.0/src/packaging/_tokenizer.py` | 4 | 18 | 21 |
| `packaging-26.0/src/packaging/markers.py` | 4 | 30 | 67 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 12 | 12 | 0 |
| pretend | 4 | 4 | 0 |
| typing_extensions | 3 | 3 | 0 |
| tomli | 1 | 1 | 0 |
| tomli_w | 1 | 1 | 0 |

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
