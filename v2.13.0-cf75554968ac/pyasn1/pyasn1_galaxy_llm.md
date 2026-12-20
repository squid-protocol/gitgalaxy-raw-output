# ARCHITECTURAL_BRIEF: pyasn1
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
- **Scope:** 72 analyzed artifact(s), 13428 LOC.
- **Load-bearing artifact:** `pyasn1-0.6.3/pyasn1/error.py` -- 31 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pyasn1-0.6.3/tests/codec/ber/test_decoder.py` -- pulls in 12 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pyasn1-0.6.3/pyasn1/codec/ber/decoder.py` at magnitude 2561.86 (structural weight, not risk).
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
| Total Artifacts | 154 |
| Analyzed Artifacts (Scanned) | 72 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 82 |
| Total LOC | 13428 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 46.8% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.214 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2181 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.7954 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 65 | 13272 | 90.3% |
| PLAINTEXT | 4 | 0 | 5.6% |
| MARKDOWN | 2 | 0 | 2.8% |
| MAKEFILE | 1 | 156 | 1.4% |

## 4.1 SOURCE ENCODINGS
All 72 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 39%, Large Core Modules (2) 18%, Parameter Forwarders Files 18%, Large Core Modules (3) 6%, Many-Argument Workhorses Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 66 | 91.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 6 | 8.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 82*

**Composition by Extension & Reason:**
- `.rst`: 76x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 3x Unsupported Format (.undeterminable)
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 337 LOC)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 96.6 | 24.0 | 9.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 85.1 | 40.6 | 48.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 23.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 17.6 | 1.1 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 60.3 | 8.5 | 7.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 34.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 5.7 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 59.9 | 87.1 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 938 | 24 | 32 | `pyasn1-0.6.3/tests/codec/ber/test_decoder.py` |
| cleanup | 30 | 4 | 0 | `pyasn1-0.6.3/tests/codec/ber/test_decoder.py` |
| guards | 2428 | 39 | 82 | `pyasn1-0.6.3/tests/type/test_univ.py` |
| danger | 404 | 34 | 12 | `pyasn1-0.6.3/pyasn1/type/univ.py` |
| concurrency | 108 | 6 | 0 | `pyasn1-0.6.3/pyasn1/codec/ber/decoder.py` |
| connectivity | 1987 | 44 | 61 | `pyasn1-0.6.3/tests/type/test_univ.py` |
| io | 40 | 5 | 0 | `pyasn1-0.6.3/tests/codec/ber/test_decoder.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 1 | 1 | 0 | `pyasn1-0.6.3/docs/Makefile` |
| time | 29 | 2 | 0 | `pyasn1-0.6.3/tests/type/test_useful.py` |
| serialization | 64 | 3 | 0 | `pyasn1-0.6.3/tests/type/test_univ.py` |
| regex | 0 | 0 | 0 | - |
| events | 0 | 0 | 0 | - |
| tests | 99 | 26 | 3 | `pyasn1-0.6.3/tests/type/test_univ.py` |
| docs | 171 | 19 | 7 | `pyasn1-0.6.3/pyasn1/type/univ.py` |
| debt | 253 | 22 | 10 | `pyasn1-0.6.3/docs/Makefile` |
| mutation | 4876 | 52 | 223 | `pyasn1-0.6.3/pyasn1/codec/ber/decoder.py` |
| dead_code | 538 | 37 | 19 | `pyasn1-0.6.3/tests/codec/ber/test_decoder.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.6**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pyasn1-0.6.3/tests/codec/ber/test_decoder.py` (Hits: 21)
- `pyasn1-0.6.3/tests/codec/test_streaming.py` (Hits: 9)
- `pyasn1-0.6.3/pyasn1/codec/streaming.py` (Hits: 7)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **error.py** (`pyasn1-0.6.3/pyasn1/error.py`) — 31 inbound connections
2. **univ.py** (`pyasn1-0.6.3/pyasn1/type/univ.py`) — 23 inbound connections
3. **tag.py** (`pyasn1-0.6.3/pyasn1/type/tag.py`) — 19 inbound connections
4. **base.py** (`pyasn1-0.6.3/tests/base.py`) — 18 inbound connections
5. **namedtype.py** (`pyasn1-0.6.3/pyasn1/type/namedtype.py`) — 12 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_decoder.py** (`pyasn1-0.6.3/tests/codec/ber/test_decoder.py`) — 12 outbound dependencies
2. **decoder.py** (`pyasn1-0.6.3/pyasn1/codec/ber/decoder.py`) — 10 outbound dependencies
3. **test_univ.py** (`pyasn1-0.6.3/tests/type/test_univ.py`) — 8 outbound dependencies
4. **encoder.py** (`pyasn1-0.6.3/pyasn1/codec/ber/encoder.py`) — 7 outbound dependencies
5. **test_useful.py** (`pyasn1-0.6.3/tests/type/test_useful.py`) — 7 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__call__` **(Many-Argument Workhorses)** (@ `pyasn1-0.6.3/pyasn1/codec/ber/decoder.py`) -> Impact: **365.7** | LOC: 357
- `indefLenValueDecoder` **(Many-Argument Workhorses)** (@ `pyasn1-0.6.3/pyasn1/codec/ber/decoder.py`) -> Impact: **226.7** | LOC: 234
- `valueDecoder` **(Many-Argument Workhorses)** (@ `pyasn1-0.6.3/pyasn1/codec/ber/decoder.py`) -> Impact: **219.7** | LOC: 220
- `valueDecoder` **(Many-Argument Workhorses)** (@ `pyasn1-0.6.3/pyasn1/codec/ber/decoder.py`) -> Impact: **103.3** | LOC: 105
- `encodeValue` **(Many-Argument Workhorses)** (@ `pyasn1-0.6.3/pyasn1/codec/ber/encoder.py`) -> Impact: **101.3** | LOC: 116
  * *Intent:* # TODO: handling three flavors of input is too much -- split over codecs
- `encodeValue` **(Many-Argument Workhorses)** (@ `pyasn1-0.6.3/pyasn1/codec/ber/encoder.py`) -> Impact: **93.2** | LOC: 100
- `setComponentByPosition` **(Many-Argument Workhorses)** (@ `pyasn1-0.6.3/pyasn1/type/univ.py`) -> Impact: **87.3** | LOC: 106
- `setComponentByPosition` **(Many-Argument Workhorses)** (@ `pyasn1-0.6.3/pyasn1/type/univ.py`) -> Impact: **76.9** | LOC: 110
- `indefLenValueDecoder` **(Many-Argument Workhorses)** (@ `pyasn1-0.6.3/pyasn1/codec/ber/decoder.py`) -> Impact: **70.1** | LOC: 74
- `valueDecoder` **(Many-Argument Workhorses)** (@ `pyasn1-0.6.3/pyasn1/codec/ber/decoder.py`) -> Impact: **64.0** | LOC: 79

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pyasn1-0.6.3/pyasn1/codec/ber` | 4 | 3785.46 | 50.22% | 24.41% |
| `pyasn1-0.6.3/pyasn1/type` | 12 | 3607.78 | 42.36% | 80.52% |
| `pyasn1-0.6.3/tests/codec/ber` | 4 | 2038.4 | 5.07% | 0.0% |
| `pyasn1-0.6.3/tests/type` | 10 | 1953.02 | 13.3% | 0.0% |
| `pyasn1-0.6.3/tests/codec/cer` | 4 | 725.1 | 8.94% | 0.0% |
| `pyasn1-0.6.3/tests/codec/der` | 4 | 572.38 | 9.03% | 0.0% |
| `pyasn1-0.6.3/pyasn1/codec/cer` | 3 | 390.4 | 49.09% | 39.5% |
| `pyasn1-0.6.3/pyasn1/codec/native` | 3 | 291.82 | 53.38% | 37.98% |
| `pyasn1-0.6.3/tests/codec/native` | 4 | 176.8 | 6.85% | 0.0% |
| `pyasn1-0.6.3/pyasn1` | 3 | 171.16 | 33.37% | 31.46% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `pyasn1-0.6.3/pyasn1/type/constraint.py` -> **100.0%** Exposure
- `pyasn1-0.6.3/pyasn1/type/namedval.py` -> **100.0%** Exposure
- `pyasn1-0.6.3/pyasn1/type/tagmap.py` -> **99.9999%** Exposure
- `pyasn1-0.6.3/pyasn1/type/opentype.py` -> **99.999%** Exposure
- `pyasn1-0.6.3/pyasn1/type/univ.py` -> **99.9953%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `pyasn1-0.6.3/pyasn1/codec/ber/decoder.py` -> **100.0%** Exposure
- `pyasn1-0.6.3/pyasn1/codec/ber/encoder.py` -> **100.0%** Exposure
- `pyasn1-0.6.3/pyasn1/codec/cer/decoder.py` -> **100.0%** Exposure
- `pyasn1-0.6.3/pyasn1/codec/cer/encoder.py` -> **100.0%** Exposure
- `pyasn1-0.6.3/pyasn1/codec/der/decoder.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pyasn1-0.6.3/tests/codec/ber/test_decoder.py` -> **106** Orphaned Functions | **32** Duplicates
- `pyasn1-0.6.3/tests/type/test_univ.py` -> **83** Orphaned Functions | **10** Duplicates
- `pyasn1-0.6.3/pyasn1/type/univ.py` -> **27** Orphaned Functions | **36** Duplicates
- `pyasn1-0.6.3/tests/codec/ber/test_encoder.py` -> **37** Orphaned Functions | **10** Duplicates
- `pyasn1-0.6.3/tests/codec/cer/test_encoder.py` -> **15** Orphaned Functions | **23** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `189` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pyasn1-0.6.3/pyasn1/codec/ber/decoder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.757)
- **Top Global Matches:** file_cluster_6: 7.757, file_cluster_8: 9.246, file_cluster_4: 15.831
- **Magnitude:** 2561.86 | **LOC:** 2226 | **CtrlFlow:** 33.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 10.187; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.6%), Guard Balance (formerly Safety Score) (74.3%)
- **Documentation Coverage:** 90.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Many-Argument Workhorses)** (Impact: 365.7)
  * `indefLenValueDecoder` **(Many-Argument Workhorses)** (Impact: 226.7)
  * `valueDecoder` **(Many-Argument Workhorses)** (Impact: 219.7)
  * `valueDecoder` **(Many-Argument Workhorses)** (Impact: 103.3)
  * `indefLenValueDecoder` **(Many-Argument Workhorses)** (Impact: 70.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 275 instances
* *State Mutation (weighted view):* 887
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 393`, Structural Keywords (return/def/void/export) `structural_boundaries: 168`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 38`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 337`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 61`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 76`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 10.187
  * `Betweenness (structural):` 0.004158 | `Closeness (structural):` 0.039124
  * `Imports (Out-Degree: 11):` io, os, pyasn1, pyasn1.codec.ber, pyasn1.codec.streaming, pyasn1.compat, pyasn1.error, pyasn1.type...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pyasn1-0.6.3/pyasn1/type/univ.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.266)
- **Top Global Matches:** file_cluster_12: 7.266, file_cluster_15: 8.697, file_cluster_16: 9.53
- **Magnitude:** 1949.14 | **LOC:** 3328 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **6**; blast radius 46.517; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.8%)
- **Documentation Coverage:** 81.7647% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setComponentByPosition` **(Many-Argument Workhorses)** (Impact: 87.3)
  * `setComponentByPosition` **(Many-Argument Workhorses)** (Impact: 76.9)
  * `prettyIn` **(Defensive Guards)** (Impact: 42.7)
  * `prettyIn` **(Defensive Guards)** (Impact: 36.6)
  * `getComponentByPosition` **(Many-Argument Workhorses)** (Impact: 29.2)
    * *Intent:* """Returns |ASN.1| type component by index. Equivalent to Python sequence subscription operation (e....
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 177 instances
* *State Mutation (weighted view):* 622
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 284`, Structural Keywords (return/def/void/export) `structural_boundaries: 618`, Calls & Signatures With Arguments `args: 245`, Function Declarations `func_start: 245`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 268`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 36`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* Public / Exported Surface `api: 115`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 118`, Documentation Blocks `doc: 51`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 46.517
  * `Betweenness (structural):` 0.032696 | `Closeness (structural):` 0.32603
  * `Imports (Out-Degree: 9):` math, pyasn1, pyasn1.codec.ber, pyasn1.compat, pyasn1.type, sys
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `pyasn1-0.6.3/tests/type/test_univ.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.958)
- **Top Global Matches:** file_cluster_12: 6.958, file_cluster_15: 9.11, file_cluster_7: 9.642
- **Magnitude:** 1289.62 | **LOC:** 2207 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 7.19; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (28.6%), Complexity Load (formerly Cognitive Load) (18.7%), Connectivity (formerly Api Exposure) (15.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testGetItem` **(Defensive Guards)** (Impact: 5.4)
  * `testSetItem` **(Defensive Guards)** (Impact: 5.4)
  * `testComponentConstraintsMatching` **(Defensive Guards)** (Impact: 5.1)
  * `testComponentConstraintsMatching` **(Defensive Guards)** (Impact: 5.1)
  * `testBooleanEvaluation` **(Defensive Guards)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 26 instances
* *Amplified Cascading Flux:* 16 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 332
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 954`, Calls & Signatures With Arguments `args: 298`, Function Declarations `func_start: 298`, Class / Struct Declarations `class_start: 67`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, Process Exit, Eval & Shell Execution `high_risk_execution: 26`, State Mutation `state_mutation: 300`, Duplicated Logic `duplicate_logic: 10`, Unreferenced Definitions `unreferenced_by_name: 83`
* *Architecture:* Public / Exported Surface `api: 365`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 583`, Test Assertions `test: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.19
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` math, pickle, platform, pyasn1.error, pyasn1.type, sys, tests.base, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyasn1-0.6.3/pyasn1/codec/ber/encoder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.686)
- **Top Global Matches:** file_cluster_4: 6.686, file_cluster_6: 7.169, file_cluster_9: 13.77
- **Magnitude:** 1194.6 | **LOC:** 955 | **CtrlFlow:** 32.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 10.13; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.1%), Complexity Load (formerly Cognitive Load) (80.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `encodeValue` **(Many-Argument Workhorses)** (Impact: 101.3)
    * *Intent:* # TODO: handling three flavors of input is too much -- split over codecs
  * `encodeValue` **(Many-Argument Workhorses)** (Impact: 93.2)
  * `encode` **(Many-Argument Workhorses)** (Impact: 60.1)
  * `encodeValue` **(Many-Argument Workhorses)** (Impact: 39.6)
  * `encodeValue` **(Many-Argument Workhorses)** (Impact: 37.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 188 instances
* *State Mutation (weighted view):* 580
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 165`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 204`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 10.13
  * `Betweenness (structural):` 0.002985 | `Closeness (structural):` 0.039124
  * `Imports (Out-Degree: 9):` pyasn1, pyasn1.codec.ber, pyasn1.compat, pyasn1.compat.integer, pyasn1.type, sys, warnings
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pyasn1-0.6.3/tests/codec/ber/test_decoder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.514)
- **Top Global Matches:** file_cluster_12: 7.514, file_cluster_7: 9.8, file_cluster_5: 10.355
- **Magnitude:** 1188.48 | **LOC:** 2339 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 7.19; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (32.9%), Connectivity (formerly Api Exposure) (14.6%), Complexity Load (formerly Cognitive Load) (8.1%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testDefiniteLenNesting` **(Defensive Guards)** (Impact: 8.0)
    * *Intent:* """Deeply nested definite-length SEQUENCEs must raise PyAsn1Error."""
  * `testPartialReadingFromNonBlockingStream` **(Defensive Guards)** (Impact: 6.6)
  * `testNestingUnderLimitWorks` **(Type Conversions)** (Impact: 6.4)
    * *Intent:* """Nesting within the limit must decode successfully."""
  * `testMixedNesting` **(Defensive Guards)** (Impact: 6.3)
    * *Intent:* """Mixed SEQUENCE and SET nesting must be caught."""
  * `testExpectedEoo` **(Defensive Guards)** (Impact: 4.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 226
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 836`, Calls & Signatures With Arguments `args: 316`, Function Declarations `func_start: 290`, Class / Struct Declarations `class_start: 48`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 49`, State Mutation `state_mutation: 190`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 32`, Unreferenced Definitions `unreferenced_by_name: 106`
* *Architecture:* File & Network I/O `io: 21`, Public / Exported Surface `api: 330`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 517`, Documentation Blocks `doc: 29`, Test Assertions `test: 3`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.19
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` gzip, io, os, pyasn1, pyasn1.codec, pyasn1.codec.ber, pyasn1.type, sys...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyasn1-0.6.3/tests/codec/ber/test_encoder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.506)
- **Top Global Matches:** file_cluster_15: 7.506, file_cluster_12: 7.707, file_cluster_16: 8.426
- **Magnitude:** 822.76 | **LOC:** 1528 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 7.19; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.3%), Connectivity (formerly Api Exposure) (14.7%), Complexity Load (formerly Cognitive Load) (8.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testEmpty` **(Defensive Guards)** (Impact: 3.3)
  * `testEmpty` **(Defensive Guards)** (Impact: 3.3)
  * `testImpossible1` **(Defensive Guards)** (Impact: 3.2)
  * `testImpossible2` **(Defensive Guards)** (Impact: 3.2)
  * `testImpossible3` **(Defensive Guards)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 131
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 506`, Calls & Signatures With Arguments `args: 231`, Function Declarations `func_start: 231`, Class / Struct Declarations `class_start: 49`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 127`, Duplicated Logic `duplicate_logic: 10`, Unreferenced Definitions `unreferenced_by_name: 37`
* *Architecture:* Public / Exported Surface `api: 270`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 219`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.19
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` pyasn1.codec.ber, pyasn1.error, pyasn1.type, sys, tests.base, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyasn1-0.6.3/tests/codec/cer/test_encoder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.475)
- **Top Global Matches:** file_cluster_12: 7.475, file_cluster_15: 7.771, file_cluster_16: 8.136
- **Magnitude:** 535.96 | **LOC:** 956 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 7.19; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.9%), Complexity Load (formerly Cognitive Load) (23.6%), Connectivity (formerly Api Exposure) (12.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testLocalTimezone` **(Defensive Guards)** (Impact: 3.3)
    * *Intent:* # def testExtraZeroInSeconds(self): # try: # assert encoder.encode( # useful.GeneralizedTime('201505...
  * `testMissingTimezone` **(Defensive Guards)** (Impact: 3.3)
  * `testDecimalCommaPoint` **(Defensive Guards)** (Impact: 3.3)
  * `testFractionOfSecond` **(Defensive Guards)** (Impact: 3.3)
  * `testMissingTimezone` **(Defensive Guards)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 176
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 279`, Calls & Signatures With Arguments `args: 122`, Function Declarations `func_start: 122`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 174`, Commented-Out Code `dead_code: 2`, Duplicated Logic `duplicate_logic: 23`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 125`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 111`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.19
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` pyasn1.codec.cer, pyasn1.error, pyasn1.type, sys, tests.base, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyasn1-0.6.3/pyasn1/type/base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.466)
- **Top Global Matches:** file_cluster_15: 5.466, file_cluster_16: 7.015, file_cluster_13: 7.524
- **Magnitude:** 426.54 | **LOC:** 700 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **3**; blast radius 22.682; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.0%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `subtype` **(Many-Argument Workhorses)** (Impact: 15.3)
    * *Intent:* """Create a specialization of |ASN.1| schema or value object. The subtype relationship between ASN.1...
  * `__new__` **(Compute Cores)** (Impact: 13.8)
  * `isSameTypeWith` **(Many-Argument Workhorses)** (Impact: 12.3)
    * *Intent:* """Examine |ASN.1| type for equality with other ASN.1 type. ASN.1 tags (:py:mod:`~pyasn1.type.tag`) ...
  * `__repr__` **(Compute Cores)** (Impact: 12.0)
  * `subtype` **(Many-Argument Workhorses)** (Impact: 11.8)
    * *Intent:* """Create a specialization of |ASN.1| schema object. The `subtype()` method accepts the same set arg...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 49 instances
* *State Mutation (weighted view):* 171
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 73`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 22.682
  * `Betweenness (structural):` 0.002381 | `Closeness (structural):` 0.213908
  * `Imports (Out-Degree: 4):` pyasn1, pyasn1.type, sys
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `pyasn1-0.6.3/tests/codec/der/test_encoder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.952)
- **Top Global Matches:** file_cluster_15: 6.952, file_cluster_16: 7.557, file_cluster_11: 7.794
- **Magnitude:** 346.98 | **LOC:** 666 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 7.19; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (16.4%), Connectivity (formerly Api Exposure) (11.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setUp` **(I/O & Config Routines)** (Impact: 2.6)
  * `setUp` **(I/O & Config Routines)** (Impact: 2.6)
  * `testWithUntaggedChoice` **(Type Conversions)** (Impact: 2.4)
  * `testWithTaggedChoice` **(Type Conversions)** (Impact: 2.4)
  * `setUp` **(I/O & Config Routines)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 142
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 160`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* State Mutation `state_mutation: 140`, Duplicated Logic `duplicate_logic: 11`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* Public / Exported Surface `api: 71`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Test Assertions `test: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.19
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` pyasn1.codec.der, pyasn1.error, pyasn1.type, sys, tests.base, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyasn1-0.6.3/pyasn1/type/namedtype.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.605)
- **Top Global Matches:** file_cluster_12: 6.605, file_cluster_15: 9.166, file_cluster_16: 9.225
- **Magnitude:** 318.78 | **LOC:** 551 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **3**; blast radius 21.956; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.3%)
- **Documentation Coverage:** 76.3158% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 29.0)
  * `__computeTagMaps` **(Stateful Encapsulated Methods)** (Impact: 14.9)
  * `__computeAmbiguousTypes` **(Stateful Encapsulated Methods)** (Impact: 10.5)
  * `__computeTagToPosMap` **(Stateful Encapsulated Methods)** (Impact: 9.2)
  * `__computeMinTagSet` **(Stateful Encapsulated Methods)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 115
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 126`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 51`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 11`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.956
  * `Betweenness (structural):` 0.001274 | `Closeness (structural):` 0.226693
  * `Imports (Out-Degree: 3):` pyasn1, pyasn1.type, sys
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `pyasn1-0.6.3/pyasn1/codec/cer/encoder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.866)
- **Top Global Matches:** file_cluster_4: 6.866, file_cluster_6: 6.948, file_cluster_12: 14.276
- **Magnitude:** 303.12 | **LOC:** 332 | **CtrlFlow:** 26.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 10.239; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.2%)
- **Documentation Coverage:** 92.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `encodeValue` **(Many-Argument Workhorses)** (Impact: 57.3)
  * `encodeValue` **(Many-Argument Workhorses)** (Impact: 34.6)
    * *Intent:* # CER encoding constraints: # - minutes are mandatory, seconds are optional # - sub-seconds must NOT...
  * `_componentSortKey` **(Stateful Encapsulated Methods)** (Impact: 10.7)
    * *Intent:* """Sort SET components by tag Sort regardless of the Choice value (static sort) """
  * `encodeValue` **(Many-Argument Workhorses)** (Impact: 10.6)
  * `encodeValue` **(Many-Argument Workhorses)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 149
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 65`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.239
  * `Betweenness (structural):` 0.002414 | `Closeness (structural):` 0.03169
  * `Imports (Out-Degree: 4):` pyasn1, pyasn1.codec.ber, pyasn1.type, warnings
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pyasn1-0.6.3/pyasn1/type/constraint.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.922)
- **Top Global Matches:** file_cluster_16: 6.922, file_cluster_12: 7.143, file_cluster_15: 7.516
- **Magnitude:** 227.9 | **LOC:** 752 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **2**; blast radius 20.342; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_testValue` **(Stateful Encapsulated Methods)** (Impact: 10.5)
  * `_testValue` **(Stateful Encapsulated Methods)** (Impact: 8.3)
  * `_setValues` **(Encapsulated Accessors)** (Impact: 7.4)
  * `isSuperTypeOf` **(Compute Cores)** (Impact: 7.2)
    * *Intent:* # TODO: fix possible comparison of set vs scalars here return (otherConstraint is self or not self._...
  * `isSubTypeOf` **(Compute Cores)** (Impact: 7.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 19`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 20.342
  * `Betweenness (structural):` 0.005433 | `Closeness (structural):` 0.219353
  * `Imports (Out-Degree: 1):` pyasn1.type, sys
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `pyasn1-0.6.3/tests/type/test_constraint.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.684)
- **Top Global Matches:** file_cluster_12: 6.684, file_cluster_7: 7.535, file_cluster_5: 9.228
- **Magnitude:** 213.36 | **LOC:** 421 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 7.19; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (30.5%), Connectivity (formerly Api Exposure) (13.8%), Complexity Load (formerly Cognitive Load) (8.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testConst2` **(Defensive Guards)** (Impact: 5.3)
  * `testContains` **(Defensive Guards)** (Impact: 4.6)
  * `testBadVal` **(Defensive Guards)** (Impact: 3.5)
  * `testBadValExtraFields` **(Defensive Guards)** (Impact: 3.5)
  * `testConst1` **(Defensive Guards)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 137`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 32`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 11`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 63`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 106`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.19
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` pyasn1.type, sys, tests.base, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyasn1-0.6.3/tests/codec/der/test_decoder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.333)
- **Top Global Matches:** file_cluster_12: 6.333, file_cluster_15: 8.893, file_cluster_7: 8.945
- **Magnitude:** 198.24 | **LOC:** 410 | **CtrlFlow:** 4.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 7.19; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.5%), Complexity Load (formerly Cognitive Load) (15.7%), Connectivity (formerly Api Exposure) (12.6%)
- **Documentation Coverage:** 94.1176% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testDefiniteLenNesting` **(Defensive Guards)** (Impact: 8.0)
    * *Intent:* """Deeply nested definite-length SEQUENCEs must raise PyAsn1Error."""
  * `testNoRecursionError` **(Defensive Guards)** (Impact: 6.6)
    * *Intent:* """Must raise PyAsn1Error, not RecursionError."""
  * `testDecodeOpenTypesUnknownType` **(Defensive Guards)** (Impact: 3.4)
  * `testDecodeOpenTypesUnknownType` **(Defensive Guards)** (Impact: 3.4)
  * `testIndefMode` **(Defensive Guards)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 65
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 136`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 43`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 43`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 82`, Documentation Blocks `doc: 3`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.19
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` pyasn1.codec.der, pyasn1.error, pyasn1.type, sys, tests.base, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyasn1-0.6.3/pyasn1/type/useful.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.987)
- **Top Global Matches:** file_cluster_6: 6.987, file_cluster_4: 10.783, file_cluster_8: 15.597
- **Magnitude:** 173.68 | **LOC:** 191 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **3**; blast radius 15.633; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (89.0%), Guard Balance (formerly Safety Score) (80.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 63.6364% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `asDateTime` **(Defensive Guards)** (Impact: 33.0)
    * *Intent:* """Create :py:class:`datetime.datetime` object from a |ASN.1| object. Returns ------- : new instance...
  * `fromDateTime` **(Compute Cores)** (Impact: 17.0)
    * *Intent:* """Create |ASN.1| object from a :py:class:`datetime.datetime` object. Parameters ---------- dt: :py:...
  * `__init__` **(Encapsulated Accessors)** (Impact: 2.1)
    * *Intent:* # defaulted arguments required # https: // docs.python.org / 2.3 / lib / datetime - tzinfo.html
  * `utcoffset` **(Parameter Forwarders)** (Impact: 1.8)
  * `tzname` **(Parameter Forwarders)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 103
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 51`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.633
  * `Betweenness (structural):` 0.001979 | `Closeness (structural):` 0.127201
  * `Imports (Out-Degree: 4):` datetime, pyasn1, pyasn1.type
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `pyasn1-0.6.3/tests/codec/cer/test_decoder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.634)
- **Top Global Matches:** file_cluster_12: 6.634, file_cluster_15: 8.566, file_cluster_7: 9.488
- **Magnitude:** 161.98 | **LOC:** 394 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 7.19; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (35.8%), Connectivity (formerly Api Exposure) (12.9%), Complexity Load (formerly Cognitive Load) (8.1%)
- **Documentation Coverage:** 94.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testDecodeOpenTypesUnknownType` **(Defensive Guards)** (Impact: 3.4)
  * `testDecodeOpenTypesUnknownType` **(Defensive Guards)** (Impact: 3.4)
  * `testIndefLenNesting` **(Defensive Guards)** (Impact: 3.3)
    * *Intent:* """Deeply nested indefinite-length SEQUENCEs must raise PyAsn1Error."""
  * `setUp` **(I/O & Config Routines)** (Impact: 2.3)
  * `setUp` **(I/O & Config Routines)** (Impact: 2.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 136`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 35`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 46`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 77`, Documentation Blocks `doc: 3`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.19
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` pyasn1.codec.cer, pyasn1.error, pyasn1.type, sys, tests.base, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyasn1-0.6.3/pyasn1/codec/native/encoder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.917)
- **Top Global Matches:** file_cluster_15: 5.917, file_cluster_16: 7.303, file_cluster_11: 8.071
- **Magnitude:** 160.0 | **LOC:** 286 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 8.413; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `encode` **(Compute Cores)** (Impact: 14.1)
  * `__call__` **(Defensive Guards)** (Impact: 11.9)
  * `encode` **(Compute Cores)** (Impact: 7.0)
  * `__init__` **(Encapsulated Accessors)** (Impact: 6.9)
  * `__getattr__` **(Parameter Forwarders)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* State Mutation `state_mutation: 25`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.413
  * `Betweenness (structural):` 0.000973 | `Closeness (structural):` 0.014085
  * `Imports (Out-Degree: 8):` collections, pyasn1, pyasn1.compat, pyasn1.type, warnings
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyasn1-0.6.3/pyasn1/type/tag.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.909)
- **Top Global Matches:** file_cluster_15: 5.909, file_cluster_13: 6.95, file_cluster_16: 7.307
- **Magnitude:** 159.26 | **LOC:** 336 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **1**; blast radius 49.422; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.4%)
- **Documentation Coverage:** 65.2174% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__getitem__` **(Compute Cores)** (Impact: 9.1)
  * `tagExplicitly` **(Compute Cores)** (Impact: 6.3)
    * *Intent:* """Return explicitly tagged *TagSet* Create a new *TagSet* representing callee *TagSet* explicitly t...
  * `__repr__` **(Compute Cores)** (Impact: 6.1)
  * `__getitem__` **(Compute Cores)** (Impact: 5.4)
  * `__init__` **(Encapsulated Accessors)** (Impact: 4.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 25`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 49.422
  * `Betweenness (structural):` 0.000302 | `Closeness (structural):` 0.301811
  * `Imports (Out-Degree: 1):` pyasn1
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `pyasn1-0.6.3/pyasn1/debug.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.86)
- **Top Global Matches:** file_cluster_12: 5.86, file_cluster_15: 7.954, file_cluster_16: 7.991
- **Magnitude:** 139.88 | **LOC:** 147 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **3**; blast radius 42.203; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.6%), Debt Markers (formerly Tech Debt) (94.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 23.6)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 9.8)
    * *Intent:* # noinspection PyShadowingNames
  * `setLogger` **(Compute Cores)** (Impact: 9.0)
  * `hexdump` **(Compute Cores)** (Impact: 5.9)
  * `registerLoggee` **(Parameter Forwarders)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 62
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 28`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 42.203
  * `Betweenness (structural):` 0.005634 | `Closeness (structural):` 0.209543
  * `Imports (Out-Degree: 2):` logging, pyasn1, sys
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `pyasn1-0.6.3/pyasn1/type/namedval.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.743)
- **Top Global Matches:** file_cluster_12: 6.743, file_cluster_7: 8.893, file_cluster_15: 9.697
- **Magnitude:** 132.86 | **LOC:** 193 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 15.319; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 30.5)
  * `__repr__` **(Compute Cores)** (Impact: 4.6)
  * `getValues` **(Defensive Guards)** (Impact: 3.9)
  * `__contains__` **(Parameter Forwarders)** (Impact: 3.6)
  * `getName` **(Parameter Forwarders)** (Impact: 3.6)
    * *Intent:* # legacy protocol
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 17`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.319
  * `Betweenness (structural):` 0.000201 | `Closeness (structural):` 0.193728
  * `Imports (Out-Degree: 1):` pyasn1
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pyasn1-0.6.3/pyasn1/codec/streaming.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.638)
- **Top Global Matches:** file_cluster_15: 6.638, file_cluster_16: 7.368, file_cluster_13: 8.367
- **Magnitude:** 122.8 | **LOC:** 235 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **4**; blast radius 13.965; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 58.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readFromStream` **(Many-Argument Workhorses)** (Impact: 16.4)
    * *Intent:* """Read from the stream. Parameters ---------- substrate: :py:class:`IOBase` Stream to read from. Ke...
  * `peekIntoStream` **(Defensive Guards)** (Impact: 12.1)
    * *Intent:* """Peek into stream. Parameters ---------- substrate: :py:class:`IOBase` Stream to read from. size: ...
  * `asSeekableStream` **(Defensive Guards)** (Impact: 10.2)
    * *Intent:* """Convert object to seekable byte-stream. Parameters ---------- substrate: :py:class:`bytes` or :py...
  * `isEndOfStream` **(I/O & Config Routines)** (Impact: 8.6)
    * *Intent:* """Check whether we have reached the end of a stream. Although it is more effective to read and catc...
  * `read` **(Compute Cores)** (Impact: 5.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 16`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 13`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.965
  * `Betweenness (structural):` 0.002213 | `Closeness (structural):` 0.06274
  * `Imports (Out-Degree: 2):` io, os, pyasn1, pyasn1.type
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `pyasn1-0.6.3/pyasn1/codec/native/decoder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.925)
- **Top Global Matches:** file_cluster_15: 5.925, file_cluster_16: 6.466, file_cluster_11: 7.862
- **Magnitude:** 121.3 | **LOC:** 245 | **CtrlFlow:** 9.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 8.413; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Many-Argument Workhorses)** (Impact: 15.4)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 7.9)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 7.8)
  * `__init__` **(Encapsulated Accessors)** (Impact: 6.9)
  * `__call__` **(Parameter Forwarders)** (Impact: 5.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 25`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.413
  * `Betweenness (structural):` 0.000973 | `Closeness (structural):` 0.014085
  * `Imports (Out-Degree: 8):` pyasn1, pyasn1.compat, pyasn1.type, warnings
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyasn1-0.6.3/tests/type/test_useful.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.807)
- **Top Global Matches:** file_cluster_15: 7.807, file_cluster_11: 8.46, file_cluster_13: 8.737
- **Magnitude:** 112.3 | **LOC:** 167 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 7.19; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (30.3%), Connectivity (formerly Api Exposure) (13.5%), Complexity Load (formerly Cognitive Load) (5.7%)
- **Documentation Coverage:** 84.127% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Encapsulated Accessors)** (Impact: 2.1)
  * `utcoffset` **(Parameter Forwarders)** (Impact: 1.8)
  * `tzname` **(Parameter Forwarders)** (Impact: 1.8)
  * `dst` **(Parameter Forwarders)** (Impact: 1.8)
  * `testSchemaPickling` **(Defensive Guards)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 20`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 5`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.19
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` copy, datetime, pickle, pyasn1.type, sys, tests.base, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyasn1-0.6.3/pyasn1/type/char.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.455)
- **Top Global Matches:** file_cluster_15: 6.455, file_cluster_12: 6.94, file_cluster_11: 8.234
- **Magnitude:** 101.06 | **LOC:** 289 | **CtrlFlow:** 4.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **3**; blast radius 16.52; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (77.9%), Complexity Load (formerly Cognitive Load) (75.7%), Guard Balance (formerly Safety Score) (62.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prettyIn` **(Defensive Guards)** (Impact: 11.3)
  * `prettyPrint` **(Parameter Forwarders)** (Impact: 3.9)
    * *Intent:* # first see if subclass has its own .prettyOut() value = self.prettyOut(self._value) if value is not...
  * `__bytes__` **(Defensive Guards)** (Impact: 1.8)
  * `asOctets` **(Type Conversions)** (Impact: 1.8)
  * `asNumbers` **(Type Conversions)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 51`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.52
  * `Betweenness (structural):` 0.000101 | `Closeness (structural):` 0.137419
  * `Imports (Out-Degree: 3):` pyasn1, pyasn1.type, sys
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `pyasn1-0.6.3/tests/type/test_char.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.189)
- **Top Global Matches:** file_cluster_12: 7.189, file_cluster_15: 9.387, file_cluster_7: 9.712
- **Magnitude:** 96.94 | **LOC:** 159 | **CtrlFlow:** 2.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 7.19; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (37.3%), Complexity Load (formerly Cognitive Load) (35.0%), Connectivity (formerly Api Exposure) (13.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testSizeConstraint` **(Defensive Guards)** (Impact: 3.5)
  * `testEmpty` **(Defensive Guards)** (Impact: 3.2)
  * `testSchemaPickling` **(Defensive Guards)** (Impact: 1.8)
  * `setUp` **(Type Conversions)** (Impact: 1.7)
  * `testInit` **(Defensive Guards)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 3 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 28`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.19
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` pickle, pyasn1.error, pyasn1.type, sys, tests.base, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `pyasn1-0.6.3/pyasn1/codec/cer/encoder.py` (PYTHON) | Magnitude: 303.12 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 151), State Mutation (state_mutation: 65), Variable Declarations (core_var_decl: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 47)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pyasn1-0.6.3/pyasn1/type/univ.py` -> **Severity: 3.27** (Bridge: 0.0327 * Flux: 100.0%)
- `pyasn1-0.6.3/pyasn1/debug.py` -> **Severity: 0.563** (Bridge: 0.0056 * Flux: 100.0%)
- `pyasn1-0.6.3/pyasn1/type/constraint.py` -> **Severity: 0.542** (Bridge: 0.0054 * Flux: 99.7975%)
- `pyasn1-0.6.3/pyasn1/codec/ber/decoder.py` -> **Severity: 0.416** (Bridge: 0.0042 * Flux: 100.0%)
- `pyasn1-0.6.3/pyasn1/codec/cer/decoder.py` -> **Severity: 0.352** (Bridge: 0.0035 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pyasn1-0.6.3/pyasn1/error.py` -> **Severity: 22.404** (Embedded: 0.4599 * Error Risk: 48.7146%)
- `pyasn1-0.6.3/pyasn1/type/univ.py` -> **Severity: 21.129** (Embedded: 0.326 * Error Risk: 64.8071%)
- `pyasn1-0.6.3/pyasn1/type/tag.py` -> **Severity: 19.452** (Embedded: 0.3018 * Error Risk: 64.4497%)
- `pyasn1-0.6.3/pyasn1/type/base.py` -> **Severity: 15.825** (Embedded: 0.2139 * Error Risk: 73.9804%)
- `pyasn1-0.6.3/pyasn1/debug.py` -> **Severity: 15.81** (Embedded: 0.2095 * Error Risk: 75.4509%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pyasn1-0.6.3/pyasn1/error.py` -> **Severity: 8860.9** (Blast Radius: 177.218 * Doc Risk: 50.0%)
- `pyasn1-0.6.3/pyasn1/debug.py` -> **Severity: 4220.3** (Blast Radius: 42.203 * Doc Risk: 100.0%)
- `pyasn1-0.6.3/pyasn1/type/univ.py` -> **Severity: 3803.449** (Blast Radius: 46.517 * Doc Risk: 81.7647%)
- `pyasn1-0.6.3/tests/base.py` -> **Severity: 3406.3** (Blast Radius: 34.063 * Doc Risk: 100.0%)
- `pyasn1-0.6.3/pyasn1/type/tag.py` -> **Severity: 3223.174** (Blast Radius: 49.422 * Doc Risk: 65.2174%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 199 literal sites + 2 sites through wrappers = 201

- `getPlug` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `pyasn1-0.6.3/pyasn1/type/base.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 5303 call pairs -- scoped 50.6%, unique 0.0%, ambiguous 12.2%, external 37.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 5303 | 50.6% | 0.0% | 12.2% | 37.2% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 43 source files by call graph, 0 headers by include count, 29 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pyasn1-0.6.3/pyasn1/type/tag.py` | 19 | 87 | 65 |
| `pyasn1-0.6.3/pyasn1/type/univ.py` | 18 (+8 possible) | 209 | 32 |
| `pyasn1-0.6.3/pyasn1/error.py` | 15 | 72 | 135 |
| `pyasn1-0.6.3/pyasn1/type/base.py` | 15 (+3 possible) | 88 | 59 |
| `pyasn1-0.6.3/pyasn1/type/namedtype.py` | 13 | 119 | 125 |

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
