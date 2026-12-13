# ARCHITECTURAL_BRIEF: zstandard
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
- **Scope:** 85 analyzed artifact(s), 21805 LOC.
- **Load-bearing artifact:** `zstandard-0.25.0/zstandard/__init__.py` -- 29 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `zstandard-0.25.0/rust-ext/src/lib.rs` -- pulls in 24 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `zstandard-0.25.0/zstandard/backend_cffi.py` at magnitude 2752.52 (structural weight, not risk).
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
| Total Artifacts | 104 |
| Analyzed Artifacts (Scanned) | 85 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 19 |
| Total LOC | 21805 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 81.7% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6351 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.618 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 16.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.4588 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 37 | 8214 | 43.5% |
| RUST | 22 | 4780 | 25.9% |
| C | 18 | 6951 | 21.2% |
| PLAINTEXT | 6 | 0 | 7.1% |
| CPP | 1 | 1855 | 1.2% |
| MAKEFILE | 1 | 5 | 1.2% |

## 4.1 SOURCE ENCODINGS
All 85 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 27%, Parameter Forwarders Files 18%, Data / Markup / Trivial 12%, Many-Argument Workhorses Files 12%, Encapsulated Accessors Files 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 79 | 92.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 6 | 7.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 19*

**Composition by Extension & Reason:**
- `no_extension`: 6x Unsupported Format (.undeterminable), 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.h`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 2x Excluded (Unsupported Extension: '.toml')
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')
- `.rst`: 1x Excluded (Unsupported Extension: '.rst')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.c`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 90.2 | 32.0 | 26.9 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 84.8 | 52.5 | 54.8 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 10.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 36.8 | 2.4 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 20.6 | 10.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 39.1 | 4.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 43.3 | 19.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 4.8 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 93.1 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 281 | 45 | 12 | `zstandard-0.25.0/c-ext/decompressor.c` |
| cleanup | 400 | 36 | 13 | `zstandard-0.25.0/tests/test_compressor_stream_writer.py` |
| guards | 665 | 51 | 19 | `zstandard-0.25.0/zstandard/backend_cffi.py` |
| danger | 451 | 43 | 8 | `zstandard-0.25.0/zstandard/backend_cffi.py` |
| concurrency | 53 | 21 | 2 | `zstandard-0.25.0/rust-ext/src/zstd_safe.rs` |
| connectivity | 1111 | 76 | 23 | `zstandard-0.25.0/zstandard/__init__.pyi` |
| io | 306 | 20 | 5 | `zstandard-0.25.0/tests/test_decompressor_stream_reader.py` |
| crypto | 1 | 1 | 0 | `zstandard-0.25.0/tests/test_compressor_stream_writer.py` |
| ipc | 5 | 2 | 0 | `zstandard-0.25.0/make_cffi.py` |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 2 | 1 | 0 | `zstandard-0.25.0/make_cffi.py` |
| events | 0 | 0 | 0 | - |
| tests | 1442 | 29 | 54 | `zstandard-0.25.0/tests/test_compressor_stream_writer.py` |
| docs | 137 | 29 | 3 | `zstandard-0.25.0/zstandard/backend_cffi.py` |
| debt | 236 | 31 | 4 | `zstandard-0.25.0/zstandard/__init__.pyi` |
| mutation | 7005 | 76 | 206 | `zstandard-0.25.0/zstandard/backend_cffi.py` |
| dead_code | 285 | 32 | 13 | `zstandard-0.25.0/tests/test_decompressor_stream_reader.py` |
| credential | 0 | 0 | 0 | - |
| threat | 53 | 13 | 1 | `zstandard-0.25.0/tests/test_compressor_stream_writer.py` |
| ml_ai | 1 | 1 | 0 | `zstandard-0.25.0/rust-ext/src/compression_dict.rs` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.8333**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `zstandard-0.25.0/tests/test_decompressor_stream_reader.py` (Hits: 69)
- `zstandard-0.25.0/tests/test_compressor_stream_writer.py` (Hits: 62)
- `zstandard-0.25.0/tests/test_compressor_stream_reader.py` (Hits: 30)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`zstandard-0.25.0/zstandard/__init__.py`) — 29 inbound connections
2. **backend_cffi.py** (`zstandard-0.25.0/zstandard/backend_cffi.py`) — 28 inbound connections
3. **__init__.pyi** (`zstandard-0.25.0/zstandard/__init__.pyi`) — 26 inbound connections
4. **exceptions.rs** (`zstandard-0.25.0/rust-ext/src/exceptions.rs`) — 18 inbound connections
5. **python-zstandard.h** (`zstandard-0.25.0/c-ext/python-zstandard.h`) — 17 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **lib.rs** (`zstandard-0.25.0/rust-ext/src/lib.rs`) — 24 outbound dependencies
2. **backend_c.c** (`zstandard-0.25.0/c-ext/backend_c.c`) — 20 outbound dependencies
3. **decompressor.rs** (`zstandard-0.25.0/rust-ext/src/decompressor.rs`) — 18 outbound dependencies
4. **compressor.rs** (`zstandard-0.25.0/rust-ext/src/compressor.rs`) — 17 outbound dependencies
5. **compression_dict.rs** (`zstandard-0.25.0/rust-ext/src/compression_dict.rs`) — 15 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `init_module` **(Many-Argument Workhorses)** (@ `zstandard-0.25.0/rust-ext/src/constants.rs`) -> Impact: **102.9** | LOC: 118
- `Decompressor_decompress_content_dict_chain` **(Many-Argument Workhorses)** (@ `zstandard-0.25.0/c-ext/decompressor.c`) -> Impact: **95.5** | LOC: 271
- `decompress_from_framesources` **(Many-Argument Workhorses)** (@ `zstandard-0.25.0/c-ext/decompressor.c`) -> Impact: **95.5** | LOC: 271
- `set_parameters` **(Compute Cores)** (@ `zstandard-0.25.0/rust-ext/src/compression_parameters.rs`) -> Impact: **93.2** | LOC: 131
  * *Intent:* /// Set parameters from a dictionary of options.
- `compress_from_datasources` **(Many-Argument Workhorses)** (@ `zstandard-0.25.0/c-ext/compressor.c`) -> Impact: **92.7** | LOC: 254
- `Decompressor_multi_decompress_to_buffer` **(Many-Argument Workhorses)** (@ `zstandard-0.25.0/c-ext/decompressor.c`) -> Impact: **90.6** | LOC: 252
- `from_level` **(Many-Argument Workhorses)** (@ `zstandard-0.25.0/rust-ext/src/compression_parameters.rs`) -> Impact: **88.2** | LOC: 64
- `ZstdCompressor_init` **(Many-Argument Workhorses)** (@ `zstandard-0.25.0/c-ext/compressor.c`) -> Impact: **86.0** | LOC: 159
- `new` **(Many-Argument Workhorses)** (@ `zstandard-0.25.0/rust-ext/src/compressor.rs`) -> Impact: **83.0** | LOC: 99
- `multi_decompress_to_buffer` **(Many-Argument Workhorses)** (@ `zstandard-0.25.0/rust-ext/src/decompressor_multi.rs`) -> Impact: **76.3** | LOC: 106

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `zstandard-0.25.0/c-ext` | 19 | 6661.62 | 58.31% | 4.96% |
| `zstandard-0.25.0/tests` | 31 | 4119.32 | 22.39% | 0.0% |
| `zstandard-0.25.0/zstandard` | 3 | 3375.3 | 36.13% | 70.52% |
| `zstandard-0.25.0/rust-ext/src` | 22 | 3292.6 | 19.43% | 20.66% |
| `zstandard-0.25.0` | 4 | 461.08 | 48.0% | 5.36% |
| `zstandard-0.25.0/zstandard.egg-info` | 4 | 5.04 | 0.0% | 0.0% |
| `zstandard-0.25.0/debian` | 2 | 5.0 | 0.0% | 18.88% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `zstandard-0.25.0/zstandard/__init__.pyi` -> **100.0%** Exposure
- `zstandard-0.25.0/zstandard/backend_cffi.py` -> **99.9877%** Exposure
- `zstandard-0.25.0/rust-ext/src/buffers.rs` -> **98.59%** Exposure
- `zstandard-0.25.0/rust-ext/src/stream.rs` -> **85.0342%** Exposure
- `zstandard-0.25.0/debian/rules` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `zstandard-0.25.0/c-ext/compressiondict.c` -> **100.0%** Exposure
- `zstandard-0.25.0/c-ext/compressor.c` -> **100.0%** Exposure
- `zstandard-0.25.0/c-ext/compressoriterator.c` -> **100.0%** Exposure
- `zstandard-0.25.0/c-ext/decompressor.c` -> **100.0%** Exposure
- `zstandard-0.25.0/c-ext/decompressoriterator.c` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `zstandard-0.25.0/zstandard/__init__.pyi` -> **0** Orphaned Functions | **90** Duplicates
- `zstandard-0.25.0/zstandard/backend_cffi.py` -> **0** Orphaned Functions | **65** Duplicates
- `zstandard-0.25.0/tests/test_decompressor_stream_reader.py` -> **23** Orphaned Functions | **0** Duplicates
- `zstandard-0.25.0/tests/test_compressor_stream_writer.py` -> **22** Orphaned Functions | **0** Duplicates
- `zstandard-0.25.0/tests/test_compressor_stream_reader.py` -> **19** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `400` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `zstandard-0.25.0/zstandard/backend_cffi.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.264)
- **Top Global Matches:** file_cluster_16: 7.264, file_cluster_15: 7.428, file_cluster_12: 8.151
- **Magnitude:** 2752.52 | **LOC:** 4479 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **28** in-repo importer(s); it depends on **4**; blast radius 88.983; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.8%)
- **Documentation Coverage:** 77.4096% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 64.4)
  * `read_to_iter` **(Many-Argument Workhorses)** (Impact: 50.0)
  * `read_to_iter` **(Many-Argument Workhorses)** (Impact: 48.9)
  * `train_dictionary` **(Many-Argument Workhorses)** (Impact: 46.7)
  * `copy_stream` **(Many-Argument Workhorses)** (Impact: 43.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 382 instances
* *State Mutation (weighted view):* 1370
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 319`, Structural Keywords (return/def/void/export) `structural_boundaries: 394`, Calls & Signatures With Arguments `args: 184`, Function Declarations `func_start: 184`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 606`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 8`, Duplicated Logic `duplicate_logic: 65`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 156`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 68`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 88.983
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.33373
  * `Imports (Out-Degree: 1):` ._cffi, __future__, io, os
  * `Imported By (In-Degree: 28):` (Excluded from Brief to save tokens)

### `zstandard-0.25.0/c-ext/decompressor.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.976)
- **Top Global Matches:** file_cluster_8: 6.976, file_cluster_6: 17.461, file_cluster_3: 19.908
- **Magnitude:** 1333.48 | **LOC:** 1766 | **CtrlFlow:** 17.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 6.303; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.6%)
- **Documentation Coverage:** 97.6744% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Decompressor_decompress_content_dict_chain` **(Many-Argument Workhorses)** (Impact: 95.5)
  * `decompress_from_framesources` **(Many-Argument Workhorses)** (Impact: 95.5)
  * `Decompressor_multi_decompress_to_buffer` **(Many-Argument Workhorses)** (Impact: 90.6)
  * `Decompressor_decompress` **(Many-Argument Workhorses)** (Impact: 56.6)
  * `decompress_worker` **(Many-Argument Workhorses)** (Impact: 51.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 232 instances
* *State Mutation (weighted view):* 741
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 226`, Structural Keywords (return/def/void/export) `structural_boundaries: 98`, Calls & Signatures With Arguments `args: 91`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 277`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.303
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.068594
  * `Imports (Out-Degree: 4):` python-zstandard.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zstandard-0.25.0/c-ext/compressor.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.739)
- **Top Global Matches:** file_cluster_8: 6.739, file_cluster_6: 13.809, file_cluster_4: 22.456
- **Magnitude:** 1167.68 | **LOC:** 1558 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 6.303; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.4%), Complexity Load (formerly Cognitive Load) (75.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compress_from_datasources` **(Many-Argument Workhorses)** (Impact: 92.7)
  * `ZstdCompressor_init` **(Many-Argument Workhorses)** (Impact: 86.0)
  * `ZstdCompressor_multi_compress_to_buffer` **(Many-Argument Workhorses)** (Impact: 60.2)
  * `ZstdCompressor_copy_stream` **(Many-Argument Workhorses)** (Impact: 46.0)
  * `compress_worker` **(Many-Argument Workhorses)** (Impact: 39.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 210 instances
* *State Mutation (weighted view):* 669
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 188`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 249`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.303
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.068594
  * `Imports (Out-Degree: 5):` python-zstandard.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zstandard-0.25.0/c-ext/pythoncapi_compat.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.319)
- **Top Global Matches:** file_cluster_15: 6.319, file_cluster_12: 8.02, file_cluster_16: 8.348
- **Magnitude:** 1091.2 | **LOC:** 2302 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 60.521; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.3%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (66.2%), Guard Balance (formerly Safety Score) (59.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PyConfig_Get` **(Compute Cores)** (Impact: 39.2)
  * `PyObject_Vectorcall` **(Many-Argument Workhorses)** (Impact: 37.0)
  * `PyDict_SetDefaultRef` **(Many-Argument Workhorses)** (Impact: 21.9)
  * `PyTime_PerfCounter` **(Compute Cores)** (Impact: 21.8)
  * `PyDict_Pop` **(Many-Argument Workhorses)** (Impact: 20.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 118 instances
* *State Mutation (weighted view):* 370
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 159`, Structural Keywords (return/def/void/export) `structural_boundaries: 399`, Calls & Signatures With Arguments `args: 259`, Function Declarations `func_start: 120`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 134`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 89`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Immutability (const/readonly/final) `immutability_locks: 55`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 60.521
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.116883
  * `Imports (Out-Degree: 0):` Python.h, frameobject.h, stddef.h, structmember.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `zstandard-0.25.0/tests/test_compressor_fuzzing.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.735)
- **Top Global Matches:** file_cluster_12: 6.735, file_cluster_7: 7.599, file_cluster_5: 9.218
- **Magnitude:** 727.62 | **LOC:** 871 | **CtrlFlow:** 7.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 4.784; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (77.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (28.8%), Connectivity (formerly Api Exposure) (10.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_flush_block` **(Many-Argument Workhorses)** (Impact: 12.8)
  * `test_flush_block` **(Many-Argument Workhorses)** (Impact: 11.9)
  * `test_stream_source_readinto1` **(Many-Argument Workhorses)** (Impact: 11.0)
  * `test_buffer_source_readinto1` **(Many-Argument Workhorses)** (Impact: 11.0)
  * `test_random_input_sizes` **(Many-Argument Workhorses)** (Impact: 11.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 133 instances
* *State Mutation (weighted view):* 462
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 196`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 31`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 71`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.784
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .common, hypothesis, hypothesis.strategies, io, os, unittest, zstandard
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zstandard-0.25.0/tests/test_decompressor_fuzzing.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.198)
- **Top Global Matches:** file_cluster_12: 7.198, file_cluster_7: 9.381, file_cluster_13: 9.533
- **Magnitude:** 637.22 | **LOC:** 690 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 4.784; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (77.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (29.9%), Connectivity (formerly Api Exposure) (9.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_stream_source_read_size` **(Many-Argument Workhorses)** (Impact: 20.0)
  * `test_buffer_source_constant_read_size` **(Many-Argument Workhorses)** (Impact: 20.0)
  * `test_stream_source_read_variance` **(Many-Argument Workhorses)** (Impact: 17.3)
  * `test_stream_source_read1_variance` **(Many-Argument Workhorses)** (Impact: 17.3)
  * `test_buffer_source_read_variance` **(Many-Argument Workhorses)** (Impact: 17.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 122 instances
* *State Mutation (weighted view):* 394
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 150`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 27`, Public / Exported Surface `api: 23`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 52`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.784
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .common, hypothesis, hypothesis.strategies, io, os, unittest, zstandard
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zstandard-0.25.0/c-ext/compressionreader.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.232)
- **Top Global Matches:** file_cluster_6: 5.232, file_cluster_4: 9.945, file_cluster_8: 14.991
- **Magnitude:** 519.3 | **LOC:** 813 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 6.303; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compressionreader_read1` **(Many-Argument Workhorses)** (Impact: 66.5)
  * `compressionreader_read` **(Many-Argument Workhorses)** (Impact: 53.7)
  * `compressionreader_readinto1` **(Many-Argument Workhorses)** (Impact: 50.5)
  * `compressionreader_readinto` **(Many-Argument Workhorses)** (Impact: 46.4)
  * `compress_input` **(Compute Cores)** (Impact: 15.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 64 instances
* *State Mutation (weighted view):* 194
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 66`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.303
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.068594
  * `Imports (Out-Degree: 2):` python-zstandard.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zstandard-0.25.0/zstandard/__init__.pyi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.707)
- **Top Global Matches:** file_cluster_0: 6.707, file_cluster_13: 8.122, file_cluster_15: 8.768
- **Magnitude:** 470.44 | **LOC:** 482 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **26** in-repo importer(s); it depends on **2**; blast radius 84.917; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Connectivity (formerly Api Exposure) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 6.0)
  * `train_dictionary` **(Many-Argument Workhorses)** (Impact: 4.3)
  * `__init__` **(Generic / Templated Code)** (Impact: 3.5)
  * `open` **(Generic / Templated Code)** (Impact: 3.5)
  * `stream_writer` **(Parameter Forwarders)** (Impact: 3.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 189`, Calls & Signatures With Arguments `args: 168`, Function Declarations `func_start: 168`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Duplicated Logic `duplicate_logic: 90`
* *Architecture:* Public / Exported Surface `api: 160`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 84.917
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.315126
  * `Imports (Out-Degree: 0):` os, typing
  * `Imported By (In-Degree: 26):` (Excluded from Brief to save tokens)

### `zstandard-0.25.0/c-ext/decompressionreader.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.317)
- **Top Global Matches:** file_cluster_6: 5.317, file_cluster_4: 9.433, file_cluster_8: 15.576
- **Magnitude:** 462.08 | **LOC:** 781 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 6.303; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.5%), Guard Balance (formerly Safety Score) (62.2%)
- **Documentation Coverage:** 88.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decompressionreader_read` **(Many-Argument Workhorses)** (Impact: 52.9)
  * `decompressionreader_read1` **(Many-Argument Workhorses)** (Impact: 46.5)
  * `decompressionreader_readinto` **(Many-Argument Workhorses)** (Impact: 32.8)
  * `decompressionreader_readinto1` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `decompressionreader_seek` **(Many-Argument Workhorses)** (Impact: 29.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 154
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 52`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.303
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.068594
  * `Imports (Out-Degree: 2):` python-zstandard.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zstandard-0.25.0/rust-ext/src/compression_parameters.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.728)
- **Top Global Matches:** file_cluster_4: 7.728, file_cluster_6: 10.252, file_cluster_0: 12.999
- **Magnitude:** 384.28 | **LOC:** 596 | **CtrlFlow:** 29.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **10**; blast radius 29.04; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (32.2%)
- **Documentation Coverage:** 91.4894% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_parameters` **(Compute Cores)** (Impact: 93.2)
    * *Intent:* /// Set parameters from a dictionary of options.
  * `from_level` **(Many-Argument Workhorses)** (Impact: 88.2)
  * `apply_compression_parameters` **(Many-Argument Workhorses)** (Impact: 50.4)
  * `int_to_strategy` **(Stateful Encapsulated Methods)** (Impact: 28.0)
    * *Intent:* // Surely there is a better way...
  * `new` **(Generic / Templated Code)** (Impact: 13.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 146`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 29.04
  * `Betweenness (structural):` 0.000143 | `Closeness (structural):` 0.112875
  * `Imports (Out-Degree: 1):` crate::ZstdError, libc::c_int, pyo3::exceptions::PyMemoryError, pyo3::exceptions::PyTypeError, pyo3::exceptions::PyValueError, pyo3::prelude::*, pyo3::types::PyDict, pyo3::types::PyTuple...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `zstandard-0.25.0/rust-ext/src/decompression_reader.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.002)
- **Top Global Matches:** file_cluster_0: 8.002, file_cluster_4: 9.007, file_cluster_15: 10.13
- **Magnitude:** 313.92 | **LOC:** 479 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 5.438; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (83.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (55.3%), Guard Balance (formerly Safety Score) (53.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `seek` **(Many-Argument Workhorses)** (Impact: 56.5)
  * `read` **(Many-Argument Workhorses)** (Impact: 25.1)
  * `read1` **(Many-Argument Workhorses)** (Impact: 22.6)
  * `readinto` **(Many-Argument Workhorses)** (Impact: 19.9)
  * `readinto1` **(Compute Cores)** (Impact: 19.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 87`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 13`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* Public / Exported Surface `api: 19`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.438
  * `Betweenness (structural):` 7.2e-05 | `Closeness (structural):` 0.02381
  * `Imports (Out-Degree: 3):` crate::exceptions::ZstdError, crate::stream::InBufferSource, crate::stream::make_in_buffer_source, crate::zstd_safe::DCtx, pyo3::buffer::PyBuffer, pyo3::exceptions::PyOSError, pyo3::exceptions::PyValueError, pyo3::prelude::*...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `zstandard-0.25.0/c-ext/bufferutil.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.424)
- **Top Global Matches:** file_cluster_12: 7.424, file_cluster_7: 8.386, file_cluster_5: 9.509
- **Magnitude:** 299.32 | **LOC:** 579 | **CtrlFlow:** 10.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 8.714; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.6%), Complexity Load (formerly Cognitive Load) (53.6%)
- **Documentation Coverage:** 92.3077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BufferWithSegmentsCollection_init` **(Many-Argument Workhorses)** (Impact: 22.4)
  * `BufferWithSegments_FromMemory` **(Many-Argument Workhorses)** (Impact: 15.5)
    * *Intent:* /** * Construct a BufferWithSegments from existing memory and offsets. * * Ownership of the backing ...
  * `BufferWithSegments_init` **(Stateful Encapsulated Methods)** (Impact: 15.1)
  * `BufferWithSegmentsCollection_item` **(Stateful Encapsulated Methods)** (Impact: 12.0)
  * `BufferWithSegments_dealloc` **(Stateful Encapsulated Methods)** (Impact: 11.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 58`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.714
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.081633
  * `Imports (Out-Degree: 1):` python-zstandard.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `zstandard-0.25.0/tests/test_decompressor_stream_reader.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.192)
- **Top Global Matches:** file_cluster_15: 8.192, file_cluster_12: 8.206, file_cluster_13: 9.357
- **Magnitude:** 295.98 | **LOC:** 593 | **CtrlFlow:** 2.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 4.784; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (40.0%), Connectivity (formerly Api Exposure) (10.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_read_lines` **(I/O & Config Routines)** (Impact: 9.0)
  * `test_read_buffer_small_chunks` **(Compute Cores)** (Impact: 5.1)
  * `test_read_stream_small_chunks` **(Compute Cores)** (Impact: 5.1)
  * `test_partial_read` **(Compute Cores)** (Impact: 5.0)
    * *Intent:* # Inspired by https://github.com/indygreg/python-zstandard/issues/71. buffer = io.BytesIO() cctx = z...
  * `test_close` **(I/O & Config Routines)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 190
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 138`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* File & Network I/O `io: 69`, Public / Exported Surface `api: 24`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 169`, Resource Cleanup (close/free/dispose) `cleanup: 54`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.784
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .common, io, os, unittest, zstandard
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zstandard-0.25.0/rust-ext/src/decompressor.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.047)
- **Top Global Matches:** file_cluster_6: 8.047, file_cluster_4: 10.855, file_cluster_8: 16.906
- **Magnitude:** 275.26 | **LOC:** 526 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **18**; blast radius 4.969; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.9%), Connectivity (formerly Api Exposure) (35.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decompress` **(Many-Argument Workhorses)** (Impact: 54.4)
  * `decompress_content_dict_chain` **(Many-Argument Workhorses)** (Impact: 50.8)
  * `copy_stream` **(Many-Argument Workhorses)** (Impact: 43.3)
  * `read_to_iter` **(Many-Argument Workhorses)** (Impact: 20.3)
  * `setup_dctx` **(Many-Argument Workhorses)** (Impact: 19.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 7`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.969
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.011905
  * `Imports (Out-Degree: 9):` crate::buffers::ZstdBufferWithSegmentsCollection, crate::compression_dict::ZstdCompressionDict, crate::decompression_reader::ZstdDecompressionReader, crate::decompression_writer::ZstdDecompressionWriter, crate::decompressionobj::ZstdDecompressionObj, crate::decompressor_iterator::ZstdDecompressorIterator, crate::decompressor_multi::multi_decompress_to_buffer, crate::exceptions::ZstdError...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zstandard-0.25.0/rust-ext/src/compression_reader.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.485)
- **Top Global Matches:** file_cluster_0: 6.485, file_cluster_15: 8.784, file_cluster_16: 9.488
- **Magnitude:** 272.3 | **LOC:** 498 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 5.321; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (86.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.2%), Connectivity (formerly Api Exposure) (54.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read1` **(Many-Argument Workhorses)** (Impact: 33.9)
  * `read` **(Many-Argument Workhorses)** (Impact: 25.0)
  * `readinto1` **(Many-Argument Workhorses)** (Impact: 22.9)
  * `readinto` **(Many-Argument Workhorses)** (Impact: 20.6)
  * `compress_into_buffer` **(Many-Argument Workhorses)** (Impact: 13.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 13`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.321
  * `Betweenness (structural):` 4.8e-05 | `Closeness (structural):` 0.02381
  * `Imports (Out-Degree: 3):` crate::exceptions::ZstdError, crate::stream::InBufferSource, crate::stream::make_in_buffer_source, crate::zstd_safe::CCtx, pyo3::buffer::PyBuffer, pyo3::exceptions::PyOSError, pyo3::exceptions::PyValueError, pyo3::prelude::*...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `zstandard-0.25.0/c-ext/compressiondict.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.383)
- **Top Global Matches:** file_cluster_4: 6.383, file_cluster_6: 8.37, file_cluster_16: 12.806
- **Magnitude:** 246.3 | **LOC:** 349 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 7.643; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.7%), Complexity Load (formerly Cognitive Load) (71.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `train_dictionary` **(Many-Argument Workhorses)** (Impact: 38.7)
  * `ZstdCompressionDict_precompute_compress` **(Stateful Encapsulated Methods)** (Impact: 26.9)
  * `ZstdCompressionDict_init` **(Stateful Encapsulated Methods)** (Impact: 14.2)
  * `ZstdCompressionDict_dealloc` **(Stateful Encapsulated Methods)** (Impact: 6.6)
  * `ensure_ddict` **(Compute Cores)** (Impact: 5.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *State Mutation (weighted view):* 137
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 51`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.643
  * `Betweenness (structural):` 7.2e-05 | `Closeness (structural):` 0.072024
  * `Imports (Out-Degree: 3):` python-zstandard.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `zstandard-0.25.0/tests/test_compressor_stream_writer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.9)
- **Top Global Matches:** file_cluster_15: 7.9, file_cluster_13: 8.47, file_cluster_2: 8.563
- **Magnitude:** 235.56 | **LOC:** 600 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 4.784; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.6%), Complexity Load (formerly Cognitive Load) (30.1%), Connectivity (formerly Api Exposure) (9.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_io_api` **(I/O & Config Routines)** (Impact: 5.1)
  * `test_dictionary` **(I/O & Config Routines)** (Impact: 4.7)
  * `test_no_dict_id` **(I/O & Config Routines)** (Impact: 4.6)
  * `test_close` **(I/O & Config Routines)** (Impact: 4.0)
  * `test_close_closefd_false` **(I/O & Config Routines)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 137
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 113`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* File & Network I/O `io: 62`, Public / Exported Surface `api: 23`, Imports & Includes `import: 8`
* *Defense:* Test Assertions `test: 194`, Resource Cleanup (close/free/dispose) `cleanup: 65`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.784
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .common, hashlib, io, os, tarfile, tempfile, unittest, zstandard
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zstandard-0.25.0/rust-ext/src/compressor.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.046)
- **Top Global Matches:** file_cluster_6: 9.046, file_cluster_4: 11.103, file_cluster_0: 16.943
- **Magnitude:** 235.06 | **LOC:** 420 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **17**; blast radius 4.969; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.7%), Connectivity (formerly Api Exposure) (37.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new` **(Many-Argument Workhorses)** (Impact: 83.0)
  * `copy_stream` **(Many-Argument Workhorses)** (Impact: 70.9)
  * `stream_writer` **(Many-Argument Workhorses)** (Impact: 10.0)
  * `compressobj` **(Defensive Guards)** (Impact: 7.9)
  * `setup_cctx` **(Stateful Encapsulated Methods)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 4`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.969
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.011905
  * `Imports (Out-Degree: 11):` crate::ZstdError, crate::buffers::ZstdBufferWithSegmentsCollection, crate::compression_chunker::ZstdCompressionChunker, crate::compression_dict::ZstdCompressionDict, crate::compression_parameters::CCtxParams, crate::compression_parameters::ZstdCompressionParameters, crate::compression_reader::ZstdCompressionReader, crate::compression_writer::ZstdCompressionWriter...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zstandard-0.25.0/c-ext/compressionparams.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.823)
- **Top Global Matches:** file_cluster_4: 5.823, file_cluster_6: 8.258, file_cluster_15: 12.591
- **Magnitude:** 225.78 | **LOC:** 502 | **CtrlFlow:** 8.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 9.54; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.5%), Guard Balance (formerly Safety Score) (62.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CompressionParameters_from_level` **(Many-Argument Workhorses)** (Impact: 59.5)
  * `ZstdCompressionParameters_init` **(Many-Argument Workhorses)** (Impact: 19.4)
  * `reset_params` **(Compute Cores)** (Impact: 6.4)
  * `set_parameter` **(Parameter Forwarders)** (Impact: 4.5)
  * `compressionparams_module_init` **(Parameter Forwarders)** (Impact: 3.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 41`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.54
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.075815
  * `Imports (Out-Degree: 2):` python-zstandard.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `zstandard-0.25.0/tests/test_decompressor_stream_writer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.577)
- **Top Global Matches:** file_cluster_12: 7.577, file_cluster_15: 7.741, file_cluster_11: 9.355
- **Magnitude:** 215.2 | **LOC:** 372 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 4.784; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (59.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (39.4%), Connectivity (formerly Api Exposure) (9.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multiple_calls` **(Compute Cores)** (Impact: 8.8)
  * `test_io_api` **(I/O & Config Routines)** (Impact: 5.2)
  * `test_write_size` **(Defensive Guards)** (Impact: 5.0)
  * `test_input_types` **(I/O & Config Routines)** (Impact: 4.4)
  * `test_dictionary` **(I/O & Config Routines)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 145
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 91`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* File & Network I/O `io: 29`, Public / Exported Surface `api: 15`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 94`, Resource Cleanup (close/free/dispose) `cleanup: 45`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.784
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .common, io, os, struct, tempfile, unittest, zstandard
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zstandard-0.25.0/rust-ext/src/compression_writer.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.927)
- **Top Global Matches:** file_cluster_0: 5.927, file_cluster_15: 9.129, file_cluster_13: 9.231
- **Magnitude:** 214.96 | **LOC:** 329 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 5.321; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (92.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (60.7%), Guard Balance (formerly Safety Score) (54.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `flush` **(Many-Argument Workhorses)** (Impact: 28.6)
  * `write` **(Many-Argument Workhorses)** (Impact: 17.9)
  * `close` **(Defensive Guards)** (Impact: 11.4)
  * `new` **(Many-Argument Workhorses)** (Impact: 9.7)
  * `__enter__` **(Generic / Templated Code)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 11`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.321
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.02381
  * `Imports (Out-Degree: 2):` crate::exceptions::ZstdError, crate::zstd_safe::CCtx, pyo3::IntoPyObjectExt, pyo3::buffer::PyBuffer, pyo3::exceptions::PyNotImplementedError, pyo3::exceptions::PyOSError, pyo3::exceptions::PyValueError, pyo3::prelude::*...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `zstandard-0.25.0/tests/test_compressor_compress.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.77)
- **Top Global Matches:** file_cluster_12: 6.77, file_cluster_15: 8.683, file_cluster_7: 8.954
- **Magnitude:** 208.04 | **LOC:** 286 | **CtrlFlow:** 3.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 4.784; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (69.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (26.8%), Connectivity (formerly Api Exposure) (10.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_compress_dict_multiple` **(Compute Cores)** (Impact: 4.9)
  * `test_dict_precompute` **(Compute Cores)** (Impact: 4.9)
  * `test_compression_params_with_other_params` **(I/O & Config Routines)** (Impact: 4.3)
  * `test_compress_large` **(I/O & Config Routines)** (Impact: 3.9)
  * `test_no_dict_id` **(I/O & Config Routines)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 139
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 87`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 54`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.784
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` struct, unittest, zstandard
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `zstandard-0.25.0/setup_zstd.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.033)
- **Top Global Matches:** file_cluster_6: 7.033, file_cluster_8: 12.532, file_cluster_4: 13.39
- **Magnitude:** 205.24 | **LOC:** 196 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 6.818; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (66.9%)
- **Documentation Coverage:** 66.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_c_extension` **(Many-Argument Workhorses)** (Impact: 68.8)
  * `build` **(Many-Argument Workhorses)** (Impact: 9.6)
  * `build_extension` **(Defensive Guards)** (Impact: 5.6)
  * `get_rust_extension` **(Parameter Forwarders)** (Impact: 3.2)
  * `__init__` **(Parameter Forwarders)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 106
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 42`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 7`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.818
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.011905
  * `Imports (Out-Degree: 0):` distutils.ccompiler, distutils.command.build_ext, distutils.extension, distutils.util, glob, os, packaging.tags, shutil...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `zstandard-0.25.0/rust-ext/src/decompression_writer.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.105)
- **Top Global Matches:** file_cluster_0: 6.105, file_cluster_15: 9.065, file_cluster_13: 9.146
- **Magnitude:** 202.0 | **LOC:** 301 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 5.438; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (76.4%), Connectivity (formerly Api Exposure) (64.2%), Guard Balance (formerly Safety Score) (52.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write` **(Many-Argument Workhorses)** (Impact: 17.8)
  * `close` **(Defensive Guards)** (Impact: 11.4)
  * `__enter__` **(Generic / Templated Code)** (Impact: 9.2)
  * `flush` **(Defensive Guards)** (Impact: 7.6)
  * `seek` **(Compute Cores)** (Impact: 7.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 7`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 24`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.438
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.02381
  * `Imports (Out-Degree: 2):` crate::exceptions::ZstdError, crate::zstd_safe::DCtx, pyo3::IntoPyObjectExt, pyo3::buffer::PyBuffer, pyo3::exceptions::PyOSError, pyo3::exceptions::PyValueError, pyo3::prelude::*, pyo3::types::PyBytes...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `zstandard-0.25.0/c-ext/compressionwriter.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.442)
- **Top Global Matches:** file_cluster_12: 6.442, file_cluster_16: 6.931, file_cluster_15: 9.014
- **Magnitude:** 191.6 | **LOC:** 353 | **CtrlFlow:** 11.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 6.303; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.2%), Guard Balance (formerly Safety Score) (66.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ZstdCompressionWriter_flush` **(Many-Argument Workhorses)** (Impact: 34.0)
  * `ZstdCompressionWriter_write` **(Stateful Encapsulated Methods)** (Impact: 21.1)
  * `ZstdCompressionWriter_close` **(Stateful Encapsulated Methods)** (Impact: 8.2)
  * `ZstdCompressionWriter_exit` **(Stateful Encapsulated Methods)** (Impact: 6.2)
  * `ZstdCompressionWriter_enter` **(Stateful Encapsulated Methods)** (Impact: 5.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 85
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 29`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.303
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.068594
  * `Imports (Out-Degree: 2):` python-zstandard.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `zstandard-0.25.0/rust-ext/src/frame_parameters.rs` (RUST) | Magnitude: 59.62 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 89), Branches & Conditionals (branch: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Decorators, Annotations & Attributes (decorators: 10)
- `zstandard-0.25.0/tests/test_module_attributes.py` (PYTHON) | Magnitude: 18.7 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Test Assertions (test: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Public / Exported Surface (api: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `zstandard-0.25.0/tests/test_decompressor_stream_reader.py` (PYTHON) | Magnitude: 295.98 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 417), Test Assertions (test: 169), State Mutation (state_mutation: 138), Variable Declarations (core_var_decl: 137)
- `zstandard-0.25.0/tests/test_compressor_multi_compress_to_buffer.py` (PYTHON) | Magnitude: 99.82 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), State Mutation (state_mutation: 28), Test Assertions (test: 28), Variable Declarations (core_var_decl: 26)
- `zstandard-0.25.0/tests/test_compressor_read_to_iter.py` (PYTHON) | Magnitude: 69.48 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 88), Test Assertions (test: 36), State Mutation (state_mutation: 32), Variable Declarations (core_var_decl: 31)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `zstandard-0.25.0/tests/test_data_structures_fuzzing.py` (PYTHON) | Magnitude: 41.5 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Variable Declarations (core_var_decl: 28), snake_case Names (design_snake_case: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 10)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `zstandard-0.25.0/c-ext/backend_c.c` -> **Severity: 2.359** (Bridge: 0.0236 * Flux: 99.967%)
- `zstandard-0.25.0/zstandard/__init__.py` -> **Severity: 0.072** (Bridge: 0.0007 * Flux: 100.0%)
- `zstandard-0.25.0/rust-ext/src/compressionobj.rs` -> **Severity: 0.013** (Bridge: 0.0001 * Flux: 94.3608%)
- `zstandard-0.25.0/c-ext/compressiondict.c` -> **Severity: 0.007** (Bridge: 0.0001 * Flux: 100.0%)
- `zstandard-0.25.0/rust-ext/src/compression_dict.rs` -> **Severity: 0.006** (Bridge: 0.0001 * Flux: 40.3325%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `zstandard-0.25.0/zstandard/__init__.py` -> **Severity: 29.279** (Embedded: 0.3452 * Error Risk: 84.8088%)
- `zstandard-0.25.0/zstandard/backend_cffi.py` -> **Severity: 25.647** (Embedded: 0.3337 * Error Risk: 76.8492%)
- `zstandard-0.25.0/tests/common.py` -> **Severity: 10.849** (Embedded: 0.1429 * Error Risk: 75.9415%)
- `zstandard-0.25.0/c-ext/backend_c.c` -> **Severity: 8.098** (Embedded: 0.131 * Error Risk: 61.841%)
- `zstandard-0.25.0/c-ext/pythoncapi_compat.h` -> **Severity: 6.98** (Embedded: 0.1169 * Error Risk: 59.7149%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `zstandard-0.25.0/zstandard/__init__.pyi` -> **Severity: 8491.7** (Blast Radius: 84.917 * Doc Risk: 100.0%)
- `zstandard-0.25.0/zstandard/backend_cffi.py` -> **Severity: 6888.138** (Blast Radius: 88.983 * Doc Risk: 77.4096%)
- `zstandard-0.25.0/c-ext/pythoncapi_compat.h` -> **Severity: 6052.1** (Blast Radius: 60.521 * Doc Risk: 100.0%)
- `zstandard-0.25.0/rust-ext/src/exceptions.rs` -> **Severity: 5923.4** (Blast Radius: 59.234 * Doc Risk: 100.0%)
- `zstandard-0.25.0/zstandard/__init__.py` -> **Severity: 3945.396** (Blast Radius: 118.362 * Doc Risk: 33.3333%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 5636 call pairs -- scoped 23.9%, unique 0.7%, ambiguous 7.1%, external 68.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 2951 | 37.1% | 0.0% | 12.3% | 50.5% |
| rust | 1307 | 10.7% | 0.0% | 2.8% | 86.5% |
| c | 989 | 5.7% | 4.1% | 0.0% | 90.2% |
| cpp | 389 | 14.4% | 0.0% | 0.0% | 85.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 75 source files by call graph, 2 headers by include count, 8 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `zstandard-0.25.0/rust-ext/src/zstd_safe.rs` | 12 (+2 possible) | 29 | 24 |
| `zstandard-0.25.0/c-ext/backend_c.c` | 11 | 32 | 4 |
| `zstandard-0.25.0/rust-ext/src/stream.rs` | 5 | 22 | 13 |
| `zstandard-0.25.0/rust-ext/src/compression_dict.rs` | 4 | 6 | 13 |
| `zstandard-0.25.0/c-ext/bufferutil.c` | 3 | 5 | 3 |

| Header | Files that include it |
|---|---|
| `zstandard-0.25.0/c-ext/python-zstandard.h` | 17 |
| `zstandard-0.25.0/c-ext/pythoncapi_compat.h` | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pyo3 | 21 | 105 | 0 |
| zstd | 17 | 185 | 44 |
| hypothesis | 4 | 7 | 0 |
| packaging | 3 | 3 | 0 |
| cffi | 2 | 2 | 0 |
| rayon | 2 | 2 | 0 |
| libc | 1 | 1 | 0 |
| pytest | 1 | 1 | 0 |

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
