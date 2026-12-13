# ARCHITECTURAL_BRIEF: charset-normalizer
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
- **Scope:** 61 analyzed artifact(s), 5806 LOC.
- **Load-bearing artifact:** `charset_normalizer-3.4.7/src/charset_normalizer/models.py` -- 11 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `charset_normalizer-3.4.7/src/charset_normalizer/cli/__main__.py` -- pulls in 12 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `charset_normalizer-3.4.7/src/charset_normalizer/md.py` at magnitude 900.16 (structural weight, not risk).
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
| Total Artifacts | 82 |
| Analyzed Artifacts (Scanned) | 61 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 21 |
| Total LOC | 5806 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 74.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2798 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0657 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.7162 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 5 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 30 | 5769 | 49.2% |
| PLAINTEXT | 25 | 0 | 41.0% |
| MARKDOWN | 4 | 0 | 6.6% |
| MAKEFILE | 1 | 10 | 1.6% |
| BATCH | 1 | 27 | 1.6% |

## 4.1 SOURCE ENCODINGS
> 10 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 50 |
| cp1252 | cp1252-fallback | 9 |
| latin-1 | latin-1-fallback | 1 |
| utf-8 | bom | 1 |

> 1 guessed file(s) read as double-byte text that decodes strictly as euc_jp / gbk / euc_kr: if that is the estate's code page, rescan with `--source-encoding euc_jp` (or the right one of those). E.g. `charset_normalizer-3.4.7/data/sample-korean.txt`.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 56%, Large Core Modules (2) 15%, Declarative / Non-Code 10%, Large Core Modules (3) 5%, Large Core Modules 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 32 | 52.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 29 | 47.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 21*

**Composition by Extension & Reason:**
- `.rst`: 13x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 2x Excluded (Saturation: Line 99 exceeds 500 chars), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.txt`: 1x Excluded (Machine-Generated Source Code Signature: 356 LOC)
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 171 LOC)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 68.3 | 16.6 | 4.8 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 78.3 | 44.0 | 49.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 91.0 | 5.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 15.9 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 72.4 | 13.0 | 6.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 3.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 31.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 56.5 | 65.7 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 58 | 11 | 3 | `charset_normalizer-3.4.7/src/charset_normalizer/api.py` |
| cleanup | 33 | 7 | 1 | `charset_normalizer-3.4.7/tests/test_detect_legacy.py` |
| guards | 307 | 22 | 9 | `charset_normalizer-3.4.7/src/charset_normalizer/md.py` |
| danger | 67 | 10 | 4 | `charset_normalizer-3.4.7/src/charset_normalizer/api.py` |
| concurrency | 9 | 3 | 0 | `charset_normalizer-3.4.7/src/charset_normalizer/utils.py` |
| connectivity | 210 | 25 | 11 | `charset_normalizer-3.4.7/src/charset_normalizer/md.py` |
| io | 23 | 3 | 0 | `charset_normalizer-3.4.7/src/charset_normalizer/cli/__main__.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 3 | 3 | 0 | `charset_normalizer-3.4.7/src/charset_normalizer/constant.py` |
| events | 45 | 3 | 0 | `charset_normalizer-3.4.7/src/charset_normalizer/api.py` |
| tests | 127 | 14 | 5 | `charset_normalizer-3.4.7/tests/test_cli.py` |
| docs | 71 | 16 | 3 | `charset_normalizer-3.4.7/src/charset_normalizer/md.py` |
| debt | 12 | 3 | 0 | `charset_normalizer-3.4.7/src/charset_normalizer/cli/__main__.py` |
| mutation | 1182 | 29 | 37 | `charset_normalizer-3.4.7/src/charset_normalizer/md.py` |
| dead_code | 65 | 16 | 3 | `charset_normalizer-3.4.7/tests/test_cli.py` |
| credential | 5 | 3 | 0 | `charset_normalizer-3.4.7/src/charset_normalizer/constant.py` |
| threat | 11 | 4 | 0 | `charset_normalizer-3.4.7/src/charset_normalizer/constant.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `charset_normalizer-3.4.7/src/charset_normalizer/cli/__main__.py` (Hits: 14)
- `charset_normalizer-3.4.7/tests/test_cli.py` (Hits: 7)
- `charset_normalizer-3.4.7/src/charset_normalizer/api.py` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **models.py** (`charset_normalizer-3.4.7/src/charset_normalizer/models.py`) — 11 inbound connections
2. **api.py** (`charset_normalizer-3.4.7/src/charset_normalizer/api.py`) — 10 inbound connections
3. **constant.py** (`charset_normalizer-3.4.7/src/charset_normalizer/constant.py`) — 8 inbound connections
4. **utils.py** (`charset_normalizer-3.4.7/src/charset_normalizer/utils.py`) — 8 inbound connections
5. **__init__.py** (`charset_normalizer-3.4.7/src/charset_normalizer/__init__.py`) — 5 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **__main__.py** (`charset_normalizer-3.4.7/src/charset_normalizer/cli/__main__.py`) — 12 outbound dependencies
2. **utils.py** (`charset_normalizer-3.4.7/src/charset_normalizer/utils.py`) — 12 outbound dependencies
3. **cd.py** (`charset_normalizer-3.4.7/src/charset_normalizer/cd.py`) — 10 outbound dependencies
4. **api.py** (`charset_normalizer-3.4.7/src/charset_normalizer/api.py`) — 9 outbound dependencies
5. **md.py** (`charset_normalizer-3.4.7/src/charset_normalizer/md.py`) — 8 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `from_bytes` **(Many-Argument Workhorses)** (@ `charset_normalizer-3.4.7/src/charset_normalizer/api.py`) -> Impact: **561.0** | LOC: 805
- `cli_detect` **(Compute Cores)** (@ `charset_normalizer-3.4.7/src/charset_normalizer/cli/__main__.py`) -> Impact: **75.6** | LOC: 268
  * *Intent:* """ CLI assistant using ARGV and ArgumentParser :param argv: :return: 0 if everything is fine, anything else equal trouble """
- `is_suspiciously_successive_range` **(Compute Cores)** (@ `charset_normalizer-3.4.7/src/charset_normalizer/md.py`) -> Impact: **67.6** | LOC: 71
- `cut_sequence_chunks` **(Many-Argument Workhorses)** (@ `charset_normalizer-3.4.7/src/charset_normalizer/utils.py`) -> Impact: **62.8** | LOC: 54
- `feed_info` **(Stateful Encapsulated Methods)** (@ `charset_normalizer-3.4.7/src/charset_normalizer/md.py`) -> Impact: **57.7** | LOC: 74
  * *Intent:* """Optimized feed using pre-computed character info."""
- `characters_popularity_compare` **(Many-Argument Workhorses)** (@ `charset_normalizer-3.4.7/src/charset_normalizer/cd.py`) -> Impact: **50.0** | LOC: 99
- `detect` **(Many-Argument Workhorses)** (@ `charset_normalizer-3.4.7/src/charset_normalizer/legacy.py`) -> Impact: **39.1** | LOC: 62
- `mess_ratio` **(Many-Argument Workhorses)** (@ `charset_normalizer-3.4.7/src/charset_normalizer/md.py`) -> Impact: **38.3** | LOC: 126
- `feed_info` **(Stateful Encapsulated Methods)** (@ `charset_normalizer-3.4.7/src/charset_normalizer/md.py`) -> Impact: **36.2** | LOC: 44
  * *Intent:* """Optimized feed using pre-computed character info."""
- `update` **(Many-Argument Workhorses)** (@ `charset_normalizer-3.4.7/src/charset_normalizer/md.py`) -> Impact: **31.3** | LOC: 107
  * *Intent:* """Update all properties for *character* (called once per character)."""

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `charset_normalizer-3.4.7/src/charset_normalizer` | 10 | 2703.78 | 33.53% | 2.03% |
| `charset_normalizer-3.4.7/tests` | 14 | 328.62 | 4.21% | 0.0% |
| `charset_normalizer-3.4.7/src/charset_normalizer/cli` | 2 | 194.98 | 16.68% | 0.0% |
| `charset_normalizer-3.4.7` | 6 | 124.46 | 8.58% | 15.17% |
| `charset_normalizer-3.4.7/_mypyc_hook` | 2 | 52.66 | 25.46% | 18.88% |
| `charset_normalizer-3.4.7/data` | 19 | 22.5 | 0.0% | 0.0% |
| `charset_normalizer-3.4.7/docs` | 3 | 20.04 | 0.0% | 12.58% |
| `charset_normalizer-3.4.7/src/charset_normalizer.egg-info` | 5 | 5.6 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `charset_normalizer-3.4.7/noxfile.py` -> **91.0461%** Exposure
- `charset_normalizer-3.4.7/_mypyc_hook/backend.py` -> **37.7541%** Exposure
- `charset_normalizer-3.4.7/docs/Makefile` -> **37.7541%** Exposure
- `charset_normalizer-3.4.7/src/charset_normalizer/utils.py` -> **12.1994%** Exposure
- `charset_normalizer-3.4.7/src/charset_normalizer/md.py` -> **8.096%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `charset_normalizer-3.4.7/_mypyc_hook/backend.py` -> **100.0%** Exposure
- `charset_normalizer-3.4.7/src/charset_normalizer/legacy.py` -> **100.0%** Exposure
- `charset_normalizer-3.4.7/src/charset_normalizer/md.py` -> **100.0%** Exposure
- `charset_normalizer-3.4.7/src/charset_normalizer/cd.py` -> **99.9999%** Exposure
- `charset_normalizer-3.4.7/setup.py` -> **99.9994%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `charset_normalizer-3.4.7/tests/test_cli.py` -> **15** Orphaned Functions | **0** Duplicates
- `charset_normalizer-3.4.7/tests/test_base_detection.py` -> **12** Orphaned Functions | **0** Duplicates
- `charset_normalizer-3.4.7/noxfile.py` -> **8** Orphaned Functions | **0** Duplicates
- `charset_normalizer-3.4.7/tests/test_detect_legacy.py` -> **5** Orphaned Functions | **0** Duplicates
- `charset_normalizer-3.4.7/tests/test_logging.py` -> **5** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `127` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `charset_normalizer-3.4.7/src/charset_normalizer/md.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.166)
- **Top Global Matches:** file_cluster_4: 6.166, file_cluster_6: 10.652, file_cluster_16: 10.767
- **Magnitude:** 900.16 | **LOC:** 937 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 40.311; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.3%), Complexity Load (formerly Cognitive Load) (68.3%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `is_suspiciously_successive_range` **(Compute Cores)** (Impact: 67.6)
  * `feed_info` **(Stateful Encapsulated Methods)** (Impact: 57.7)
    * *Intent:* """Optimized feed using pre-computed character info."""
  * `mess_ratio` **(Many-Argument Workhorses)** (Impact: 38.3)
  * `feed_info` **(Stateful Encapsulated Methods)** (Impact: 36.2)
    * *Intent:* """Optimized feed using pre-computed character info."""
  * `update` **(Many-Argument Workhorses)** (Impact: 31.3)
    * *Intent:* """Update all properties for *character* (called once per character)."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 125 instances
* *State Mutation (weighted view):* 469
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 219`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 45`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 40.311
  * `Betweenness (structural):` 0.001224 | `Closeness (structural):` 0.175439
  * `Imports (Out-Degree: 2):` .constant, .utils, __future__, functools, logging, sys, typing, typing_extensions
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `charset_normalizer-3.4.7/src/charset_normalizer/api.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.852)
- **Top Global Matches:** file_cluster_8: 9.852, file_cluster_6: 11.189, file_cluster_4: 18.839
- **Magnitude:** 794.62 | **LOC:** 989 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **9**; blast radius 48.745; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.0%), Guard Balance (formerly Safety Score) (63.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_bytes` **(Many-Argument Workhorses)** (Impact: 561.0)
  * `is_binary` **(Many-Argument Workhorses)** (Impact: 16.5)
  * `from_path` **(Many-Argument Workhorses)** (Impact: 4.8)
  * `from_fp` **(Many-Argument Workhorses)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 59 instances
* *State Mutation (weighted view):* 188
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 105`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 70`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 4`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 48.745
  * `Betweenness (structural):` 0.008263 | `Closeness (structural):` 0.1875
  * `Imports (Out-Degree: 5):` .cd, .constant, .md, .models, .utils, __future__, logging, os...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `charset_normalizer-3.4.7/src/charset_normalizer/cd.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.463)
- **Top Global Matches:** file_cluster_6: 9.463, file_cluster_4: 14.404, file_cluster_8: 15.233
- **Magnitude:** 326.9 | **LOC:** 455 | **CtrlFlow:** 32.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 43.285; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.6%), Connectivity (formerly Api Exposure) (51.8%)
- **Documentation Coverage:** 27.2727% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `characters_popularity_compare` **(Many-Argument Workhorses)** (Impact: 50.0)
  * `alpha_unicode_split` **(Compute Cores)** (Impact: 29.1)
    * *Intent:* """ Given a decoded text sequence, return a list of str. Unicode range / alphabet separation. Ex. a ...
  * `coherence_ratio` **(Many-Argument Workhorses)** (Impact: 24.4)
  * `alphabet_languages` **(Generic / Templated Code)** (Impact: 17.2)
  * `encoding_unicode_range` **(Compute Cores)** (Impact: 14.6)
    * *Intent:* """ Return associated unicode ranges in a single byte code page. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 121
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 43`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 11`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 43.285
  * `Betweenness (structural):` 0.001554 | `Closeness (structural):` 0.145946
  * `Imports (Out-Degree: 4):` .constant, .md, .models, .utils, __future__, codecs, collections, functools...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `charset_normalizer-3.4.7/src/charset_normalizer/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.088)
- **Top Global Matches:** file_cluster_15: 8.088, file_cluster_4: 8.405, file_cluster_13: 8.763
- **Magnitude:** 295.9 | **LOC:** 423 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **12**; blast radius 79.379; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (72.4%), Guard Balance (formerly Safety Score) (60.7%)
- **Documentation Coverage:** 80.7018% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cut_sequence_chunks` **(Many-Argument Workhorses)** (Impact: 62.8)
  * `_character_flags` **(Stateful Encapsulated Methods)** (Impact: 17.2)
    * *Intent:* """Compute all name-based classification flags with a single unicodedata.name() call."""
  * `any_specified_encoding` **(Compute Cores)** (Impact: 13.7)
  * `cp_similarity` **(Compute Cores)** (Impact: 9.6)
  * `identify_sig_or_bom` **(Defensive Guards)** (Impact: 7.9)
    * *Intent:* """ Identify and extract SIG/BOM in given sequence. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 27`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 79.379
  * `Betweenness (structural):` 0.000494 | `Closeness (structural):` 0.201667
  * `Imports (Out-Degree: 1):` .constant, __future__, _multibytecodec, bisect, codecs, encodings.aliases, functools, importlib...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `charset_normalizer-3.4.7/src/charset_normalizer/models.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.179)
- **Top Global Matches:** file_cluster_5: 6.179, file_cluster_12: 7.838, file_cluster_0: 9.646
- **Magnitude:** 215.98 | **LOC:** 370 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **8**; blast radius 62.239; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.1%), Connectivity (formerly Api Exposure) (52.4%)
- **Documentation Coverage:** 64.7059% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__lt__` **(Defensive Guards)** (Impact: 13.2)
    * *Intent:* """ Implemented to make sorted available upon CharsetMatches items. """
  * `append` **(Stateful Encapsulated Methods)** (Impact: 11.3)
    * *Intent:* """ Insert a single match. Will be inserted accordingly to preserve sort. Can be inserted as a subma...
  * `output` **(Stateful Encapsulated Methods)** (Impact: 10.1)
    * *Intent:* """ Method to get re-encoded bytes payload using given target encoding. Default to UTF-8. Any errors...
  * `language` **(Compute Cores)** (Impact: 9.8)
    * *Intent:* """ Most probable language found in decoded sequence. If none were detected or inferred, the propert...
  * `__getitem__` **(Defensive Guards)** (Impact: 9.3)
    * *Intent:* """ Retrieve a single item either by its position or encoding name (alias may be used here). Raise K...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 62.239
  * `Betweenness (structural):` 0.004449 | `Closeness (structural):` 0.216
  * `Imports (Out-Degree: 3):` .constant, .utils, __future__, charset_normalizer.cd, encodings.aliases, json, re, typing
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `charset_normalizer-3.4.7/src/charset_normalizer/cli/__main__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.006)
- **Top Global Matches:** file_cluster_6: 7.006, file_cluster_8: 12.133, file_cluster_4: 13.82
- **Magnitude:** 179.86 | **LOC:** 363 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 32.127; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 53.8462% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cli_detect` **(Compute Cores)** (Impact: 75.6)
    * *Intent:* """ CLI assistant using ARGV and ArgumentParser :param argv: :return: 0 if everything is fine, anyth...
  * `__call__` **(Defensive Guards)** (Impact: 14.7)
    * *Intent:* # the special argument "-" means sys.std{in,out} if string == "-": if "r" in self._mode: return sys....
  * `query_yes_no` **(Compute Cores)** (Impact: 11.0)
    * *Intent:* """Ask a yes/no question via input() and return the answer as a bool."""
  * `__repr__` **(Compute Cores)** (Impact: 7.5)
  * `__init__` **(Encapsulated Accessors)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 56
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 24`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 6`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 32.127
  * `Betweenness (structural):` 0.007627 | `Closeness (structural):` 0.05
  * `Imports (Out-Degree: 5):` __future__, argparse, charset_normalizer, charset_normalizer.md, charset_normalizer.models, charset_normalizer.version, json, os.path...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `charset_normalizer-3.4.7/noxfile.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.829)
- **Top Global Matches:** file_cluster_13: 5.829, file_cluster_15: 6.978, file_cluster_2: 7.099
- **Magnitude:** 73.92 | **LOC:** 233 | **CtrlFlow:** 8.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 9.387; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (91.0%), Guard Balance (formerly Safety Score) (52.0%), Mutation Surface (formerly State Flux) (50.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 41.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_impl` **(Many-Argument Workhorses)** (Impact: 9.1)
  * `git_clone` **(Compute Cores)** (Impact: 7.7)
    * *Intent:* """We either clone the target repository or if already exist simply reset the state and pull. """
  * `downstream_niquests` **(I/O & Config Routines)** (Impact: 5.7)
  * `downstream_requests` **(I/O & Config Routines)** (Impact: 5.7)
  * `coverage` **(I/O & Config Routines)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 2`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.387
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, nox, os, shutil
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `charset_normalizer-3.4.7/src/charset_normalizer/legacy.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 10.028)
- **Top Global Matches:** file_cluster_1: 10.028, file_cluster_3: 48.922, file_cluster_8: 70.52
- **Magnitude:** 66.08 | **LOC:** 80 | **CtrlFlow:** 36.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 21.811; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.5%), Complexity Load (formerly Cognitive Load) (64.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `detect` **(Many-Argument Workhorses)** (Impact: 39.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 8`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.811
  * `Betweenness (structural):` 0.001766 | `Closeness (structural):` 0.079365
  * `Imports (Out-Degree: 3):` .api, .constant, __future__, typing, warnings
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `charset_normalizer-3.4.7/tests/test_cli.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.864)
- **Top Global Matches:** file_cluster_12: 6.864, file_cluster_15: 9.012, file_cluster_13: 9.273
- **Magnitude:** 61.88 | **LOC:** 190 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 9.387; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.5%), Connectivity (formerly Api Exposure) (10.8%), Complexity Load (formerly Cognitive Load) (5.0%)
- **Documentation Coverage:** 86.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multiple_file_normalize` **(Defensive Guards)** (Impact: 4.9)
    * *Intent:* """Ensure --normalize with multiple files writes each output to the correct path and sets unicode_pa...
  * `test_multiple_file_normalize_with_alternatives` **(Defensive Guards)** (Impact: 4.3)
    * *Intent:* """Same as above but with --with-alternative, ensuring that alternative entries appended between fil...
  * `test_with_minimal_and_alt` **(Parameter Forwarders)** (Impact: 2.1)
  * `test_single_file_normalize` **(Defensive Guards)** (Impact: 2.0)
  * `test_multiple_file` **(Parameter Forwarders)** (Impact: 2.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 11`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 16`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 2`, Test Assertions `test: 45`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.387
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, charset_normalizer.cli, os, os.path, unittest, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `charset_normalizer-3.4.7/src/charset_normalizer/constant.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.905)
- **Top Global Matches:** file_cluster_2: 2.905, file_cluster_17: 5.07, file_cluster_13: 6.25
- **Magnitude:** 61.1 | **LOC:** 2051 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **4**; blast radius 139.942; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (8.5%), Complexity Load (formerly Cognitive Load) (4.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 1`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 139.942
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.215041
  * `Imports (Out-Degree: 0):` __future__, codecs, encodings.aliases, re
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `charset_normalizer-3.4.7/tests/test_base_detection.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.633)
- **Top Global Matches:** file_cluster_13: 6.633, file_cluster_2: 7.789, file_cluster_15: 7.81
- **Magnitude:** 52.2 | **LOC:** 213 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 9.387; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (30.7%), Connectivity (formerly Api Exposure) (9.6%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_empty_but_with_bom_or_sig` **(Defensive Guards)** (Impact: 2.3)
  * `test_md_triggered_but_with_bom_or_sig` **(Defensive Guards)** (Impact: 2.3)
  * `test_content_with_bom_or_sig` **(Defensive Guards)** (Impact: 2.1)
  * `test_utf7_sig_content_is_stripped` **(Defensive Guards)** (Impact: 2.0)
    * *Intent:* """UTF-7 BOM is encoded in modified Base64 whose byte boundary can overlap with the next character. ...
  * `test_obviously_ascii_content` **(Annotated & Test Methods)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 16`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 1`, Test Assertions `test: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.387
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, charset_normalizer.api, charset_normalizer.models, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `charset_normalizer-3.4.7/tests/test_thread_safety.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.798)
- **Top Global Matches:** file_cluster_0: 7.798, file_cluster_15: 7.906, file_cluster_16: 8.592
- **Magnitude:** 47.06 | **LOC:** 55 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 9.387; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (57.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (28.7%)
- **Documentation Coverage:** 20.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_detect` **(Stateful Encapsulated Methods)** (Impact: 6.2)
  * `test_concurrent_detection` **(Defensive Guards)** (Impact: 5.0)
    * *Intent:* """Three files detected concurrently must each return the correct encoding and language, proving no ...
  * `test_concurrent_detection_repeated` **(Parameter Forwarders)** (Impact: 3.1)
    * *Intent:* """Run the same three-file detection five times to surface any intermittent race conditions."""
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 5 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.387
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, charset_normalizer.api, concurrent.futures, os
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `charset_normalizer-3.4.7/_mypyc_hook/backend.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.183)
- **Top Global Matches:** file_cluster_7: 9.183, file_cluster_14: 9.448, file_cluster_5: 9.46
- **Magnitude:** 42.14 | **LOC:** 38 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 9.387; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (75.2%), Complexity Load (formerly Cognitive Load) (50.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_requires_for_build_wheel` **(Type Conversions)** (Impact: 7.6)
    * *Intent:* # Override the build requirements function to conditionally add Cython
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 13`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.387
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, os, setuptools, sys, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `charset_normalizer-3.4.7/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 4.902)
- **Top Global Matches:** file_cluster_7: 4.902, file_cluster_12: 5.832, file_cluster_5: 8.464
- **Magnitude:** 33.56 | **LOC:** 38 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 9.387; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (42.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 6`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.387
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, mypyc.build, os, setuptools, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `charset_normalizer-3.4.7/tests/test_logging.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.588)
- **Top Global Matches:** file_cluster_15: 6.588, file_cluster_11: 7.858, file_cluster_13: 8.219
- **Magnitude:** 29.08 | **LOC:** 54 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 9.387; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (37.4%), Connectivity (formerly Api Exposure) (9.7%), Complexity Load (formerly Cognitive Load) (6.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_explain_false_handler_set_behavior` **(Defensive Guards)** (Impact: 5.7)
  * `test_explain_true_behavior` **(Defensive Guards)** (Impact: 3.8)
  * `test_set_stream_handler` **(Defensive Guards)** (Impact: 3.8)
  * `test_set_stream_handler_format` **(Defensive Guards)** (Impact: 2.2)
  * `setup_method` **(Parameter Forwarders)** (Impact: 1.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.387
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, charset_normalizer.api, charset_normalizer.constant, charset_normalizer.utils, logging, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `charset_normalizer-3.4.7/tests/test_detect_legacy.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.035)
- **Top Global Matches:** file_cluster_15: 7.035, file_cluster_11: 7.909, file_cluster_2: 8.165
- **Magnitude:** 23.36 | **LOC:** 61 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 9.387; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.2%), Connectivity (formerly Api Exposure) (9.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_small_payload_confidence_altered` **(Parameter Forwarders)** (Impact: 2.2)
  * `test_detect_dict_keys` **(Parameter Forwarders)** (Impact: 2.0)
  * `test_detect_dict_value_type` **(Parameter Forwarders)** (Impact: 2.0)
  * `test_detect_dict_value` **(Parameter Forwarders)** (Impact: 1.7)
  * `test_utf8_sig_not_striped` **(Parameter Forwarders)** (Impact: 1.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 18`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.387
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, charset_normalizer.legacy, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `charset_normalizer-3.4.7/tests/test_preemptive_detection.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.028)
- **Top Global Matches:** file_cluster_13: 6.028, file_cluster_2: 6.996, file_cluster_15: 7.261
- **Magnitude:** 21.14 | **LOC:** 93 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 9.387; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (6.1%), Connectivity (formerly Api Exposure) (4.8%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_preemptive_mark_replacement` **(Defensive Guards)** (Impact: 4.6)
    * *Intent:* """ When generating (to Unicode converted) bytes, we want to change any potential declarative charse...
  * `test_detect_most_common_body_encoding` **(Annotated & Test Methods)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.387
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, charset_normalizer, charset_normalizer.utils, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `charset_normalizer-3.4.7/tests/test_coherence_detection.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.085)
- **Top Global Matches:** file_cluster_13: 6.085, file_cluster_2: 6.945, file_cluster_15: 7.224
- **Magnitude:** 19.74 | **LOC:** 109 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 9.387; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.7%), Connectivity (formerly Api Exposure) (5.9%), Complexity Load (formerly Cognitive Load) (3.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_infer_language_from_cp` **(Defensive Guards)** (Impact: 5.7)
  * `test_target_features` **(Defensive Guards)** (Impact: 2.2)
  * `test_filter_alt_coherence_matches` **(Annotated & Test Methods)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 5
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.387
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, charset_normalizer.cd, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `charset_normalizer-3.4.7/tests/test_edge_case.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.869)
- **Top Global Matches:** file_cluster_13: 6.869, file_cluster_15: 8.151, file_cluster_11: 8.265
- **Magnitude:** 18.64 | **LOC:** 60 | **CtrlFlow:** 2.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 9.387; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.7%), Connectivity (formerly Api Exposure) (7.8%), Complexity Load (formerly Cognitive Load) (4.1%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_issue_gh520` **(Defensive Guards)** (Impact: 1.5)
    * *Intent:* """Verify that minorities does not strip basic latin characters!"""
  * `test_issue_gh509` **(Defensive Guards)** (Impact: 1.5)
    * *Intent:* """Two common ASCII punctuations should render as-is."""
  * `test_issue_gh498` **(Defensive Guards)** (Impact: 1.5)
    * *Intent:* """This case was mistaken for utf-16-le, this should never happen again."""
  * `test_unicode_edge_case` **(Annotated & Test Methods)** (Impact: 1.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 8`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 3`, Test Assertions `test: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.387
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, charset_normalizer, platform, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `charset_normalizer-3.4.7/src/charset_normalizer/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.299)
- **Top Global Matches:** file_cluster_2: 5.299, file_cluster_17: 5.762, file_cluster_13: 6.267
- **Magnitude:** 17.4 | **LOC:** 49 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **7**; blast radius 26.152; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (23.9%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 13`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 26.152
  * `Betweenness (structural):` 0.004567 | `Closeness (structural):` 0.09697
  * `Imports (Out-Degree: 5):` .api, .legacy, .models, .utils, .version, __future__, logging
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `charset_normalizer-3.4.7/tests/test_large_payload.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.821)
- **Top Global Matches:** file_cluster_15: 7.821, file_cluster_2: 8.03, file_cluster_11: 8.104
- **Magnitude:** 16.06 | **LOC:** 56 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 9.387; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (31.6%), Connectivity (formerly Api Exposure) (6.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_large_payload_u8_sig_basic_entry` **(Defensive Guards)** (Impact: 1.8)
  * `test_large_payload_ascii_basic_entry` **(Defensive Guards)** (Impact: 1.8)
  * `test_misleading_large_sequence` **(Defensive Guards)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Test Assertions `test: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.387
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, charset_normalizer, charset_normalizer.constant, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `charset_normalizer-3.4.7/docs/make.bat` (BATCH | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 1.993)
- **Top Global Matches:** file_cluster_2: 1.993, file_cluster_17: 4.943, file_cluster_13: 6.217
- **Magnitude:** 15.54 | **LOC:** 37 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.387
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `charset_normalizer-3.4.7/src/charset_normalizer/cli/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.577)
- **Top Global Matches:** file_cluster_2: 3.577, file_cluster_17: 4.825, file_cluster_13: 5.374
- **Magnitude:** 15.12 | **LOC:** 9 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 17.366; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (21.5%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.366
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.033333
  * `Imports (Out-Degree: 1):` .__main__, __future__
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `charset_normalizer-3.4.7/src/charset_normalizer/version.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.728)
- **Top Global Matches:** file_cluster_2: 3.728, file_cluster_17: 5.245, file_cluster_13: 5.731
- **Magnitude:** 13.56 | **LOC:** 9 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 19.293; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (31.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 19.293
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.084375
  * `Imports (Out-Degree: 0):` __future__
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `charset_normalizer-3.4.7/src/charset_normalizer/__main__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.369)
- **Top Global Matches:** file_cluster_2: 4.369, file_cluster_17: 5.237, file_cluster_13: 5.804
- **Magnitude:** 12.08 | **LOC:** 7 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 9.387; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (5.1%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.387
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .cli, __future__
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `charset_normalizer-3.4.7/tests/test_thread_safety.py` (PYTHON) | Magnitude: 47.06 | Delta: **0.108** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 17), State Mutation (state_mutation: 7), Variable Declarations (core_var_decl: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `charset_normalizer-3.4.7/tests/test_full_detection.py` (PYTHON) | Magnitude: 6.66 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 4), Defensive Checks (assert/try/guards) (safety: 3)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `charset_normalizer-3.4.7/src/charset_normalizer/api.py` -> **Severity: 0.826** (Bridge: 0.0083 * Flux: 99.9275%)
- `charset_normalizer-3.4.7/src/charset_normalizer/cli/__main__.py` -> **Severity: 0.758** (Bridge: 0.0076 * Flux: 99.3259%)
- `charset_normalizer-3.4.7/src/charset_normalizer/models.py` -> **Severity: 0.425** (Bridge: 0.0044 * Flux: 95.5291%)
- `charset_normalizer-3.4.7/src/charset_normalizer/legacy.py` -> **Severity: 0.177** (Bridge: 0.0018 * Flux: 100.0%)
- `charset_normalizer-3.4.7/src/charset_normalizer/cd.py` -> **Severity: 0.155** (Bridge: 0.0016 * Flux: 99.9999%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `charset_normalizer-3.4.7/src/charset_normalizer/md.py` -> **Severity: 13.739** (Embedded: 0.1754 * Error Risk: 78.3141%)
- `charset_normalizer-3.4.7/src/charset_normalizer/models.py` -> **Severity: 12.331** (Embedded: 0.216 * Error Risk: 57.0895%)
- `charset_normalizer-3.4.7/src/charset_normalizer/utils.py` -> **Severity: 12.251** (Embedded: 0.2017 * Error Risk: 60.7478%)
- `charset_normalizer-3.4.7/src/charset_normalizer/api.py` -> **Severity: 11.878** (Embedded: 0.1875 * Error Risk: 63.3513%)
- `charset_normalizer-3.4.7/src/charset_normalizer/constant.py` -> **Severity: 10.784** (Embedded: 0.215 * Error Risk: 50.1481%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `charset_normalizer-3.4.7/src/charset_normalizer/utils.py` -> **Severity: 6406.028** (Blast Radius: 79.379 * Doc Risk: 80.7018%)
- `charset_normalizer-3.4.7/src/charset_normalizer/api.py` -> **Severity: 4874.5** (Blast Radius: 48.745 * Doc Risk: 100.0%)
- `charset_normalizer-3.4.7/src/charset_normalizer/models.py` -> **Severity: 4027.231** (Blast Radius: 62.239 * Doc Risk: 64.7059%)
- `charset_normalizer-3.4.7/src/charset_normalizer/md.py` -> **Severity: 2687.401** (Blast Radius: 40.311 * Doc Risk: 66.6667%)
- `charset_normalizer-3.4.7/src/charset_normalizer/legacy.py` -> **Severity: 2181.1** (Blast Radius: 21.811 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 608 call pairs -- scoped 31.1%, unique 0.0%, ambiguous 2.3%, external 66.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 608 | 31.1% | 0.0% | 2.3% | 66.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 23 source files by call graph, 0 headers by include count, 38 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `charset_normalizer-3.4.7/src/charset_normalizer/models.py` | 12 | 32 | 57 |
| `charset_normalizer-3.4.7/src/charset_normalizer/api.py` | 9 | 26 | 24 |
| `charset_normalizer-3.4.7/src/charset_normalizer/utils.py` | 8 | 24 | 36 |
| `charset_normalizer-3.4.7/src/charset_normalizer/cd.py` | 3 | 5 | 28 |
| `charset_normalizer-3.4.7/src/charset_normalizer/md.py` | 3 | 3 | 27 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 10 | 10 | 0 |
| setuptools | 2 | 2 | 0 |
| _multibytecodec | 1 | 1 | 0 |
| mypyc | 1 | 1 | 0 |
| nox | 1 | 1 | 0 |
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
