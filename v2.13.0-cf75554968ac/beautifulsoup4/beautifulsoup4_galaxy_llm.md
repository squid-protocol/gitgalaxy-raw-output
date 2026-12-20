# ARCHITECTURAL_BRIEF: beautifulsoup4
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
- **Scope:** 45 analyzed artifact(s), 11164 LOC.
- **Load-bearing artifact:** `beautifulsoup4-4.14.3/bs4/element.py` -- 23 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `beautifulsoup4-4.14.3/bs4/__init__.py` -- pulls in 16 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `beautifulsoup4-4.14.3/bs4/element.py` at magnitude 2133.58 (structural weight, not risk).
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
| Total Artifacts | 85 |
| Analyzed Artifacts (Scanned) | 45 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 40 |
| Total LOC | 11164 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 52.9% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.183 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3511 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 24.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.8195 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 35 | 10294 | 77.8% |
| MAKEFILE | 5 | 429 | 11.1% |
| PLAINTEXT | 3 | 0 | 6.7% |
| MARKDOWN | 1 | 0 | 2.2% |
| CSS | 1 | 441 | 2.2% |

## 4.1 SOURCE ENCODINGS
All 45 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 38%, Large Core Modules (3) 16%, Large Core Modules 13%, Data / Markup / Trivial 9%, Declarative / Non-Code 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 41 | 91.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 4 | 8.9% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 40*

**Composition by Extension & Reason:**
- `.testcase`: 16x Excluded (Unsupported Extension: '.testcase')
- `.jpg`: 6x Excluded (Explicitly Denied Extension: '.jpg')
- `.rst`: 6x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Unsupported Format (.undeterminable)
- `.py`: 3x Excluded (Machine-Generated Source Code Signature: 256 LOC)
- `.html`: 1x Excluded (Lexical Monotony: High structural repetition detected in 2823 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 2477 LOC)
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 64.8 | 17.6 | 13.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 82.9 | 49.4 | 51.2 | 51.2 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.5 | 7.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 14.4 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 84.5 | 21.6 | 11.2 | 4.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 33.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 90.0 | 4.9 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 76.5 | 94.9 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 240 | 25 | 13 | `beautifulsoup4-4.14.3/bs4/tests/test_filter.py` |
| cleanup | 90 | 25 | 6 | `beautifulsoup4-4.14.3/bs4/tests/test_tree.py` |
| guards | 1281 | 33 | 73 | `beautifulsoup4-4.14.3/bs4/tests/test_tree.py` |
| danger | 293 | 35 | 16 | `beautifulsoup4-4.14.3/bs4/element.py` |
| concurrency | 89 | 11 | 3 | `beautifulsoup4-4.14.3/bs4/element.py` |
| connectivity | 964 | 38 | 61 | `beautifulsoup4-4.14.3/bs4/tests/test_tree.py` |
| io | 13 | 6 | 2 | `beautifulsoup4-4.14.3/bs4/diagnose.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 6 | 1 | 0 | `beautifulsoup4-4.14.3/bs4/diagnose.py` |
| serialization | 14 | 4 | 0 | `beautifulsoup4-4.14.3/bs4/tests/__init__.py` |
| regex | 45 | 7 | 4 | `beautifulsoup4-4.14.3/bs4/dammit.py` |
| events | 1 | 1 | 0 | `beautifulsoup4-4.14.3/bs4/dammit.py` |
| tests | 589 | 20 | 47 | `beautifulsoup4-4.14.3/bs4/tests/test_tree.py` |
| docs | 381 | 31 | 22 | `beautifulsoup4-4.14.3/bs4/element.py` |
| debt | 238 | 21 | 22 | `beautifulsoup4-4.14.3/doc.es/Makefile` |
| mutation | 4052 | 40 | 229 | `beautifulsoup4-4.14.3/bs4/element.py` |
| dead_code | 498 | 25 | 38 | `beautifulsoup4-4.14.3/bs4/tests/test_tree.py` |
| credential | 1 | 1 | 0 | `beautifulsoup4-4.14.3/bs4/tests/__init__.py` |
| threat | 17 | 4 | 0 | `beautifulsoup4-4.14.3/bs4/tests/test_dammit.py` |
| ml_ai | 1 | 1 | 0 | `beautifulsoup4-4.14.3/bs4/tests/test_pageelement.py` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.4667**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0909**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `beautifulsoup4-4.14.3/bs4/diagnose.py` (Hits: 3)
- `beautifulsoup4-4.14.3/scripts/demonstrate_parser_differences.py` (Hits: 3)
- `beautifulsoup4-4.14.3/bs4/__init__.py` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **element.py** (`beautifulsoup4-4.14.3/bs4/element.py`) — 23 inbound connections
2. **__init__.py** (`beautifulsoup4-4.14.3/bs4/__init__.py`) — 22 inbound connections
3. **_typing.py** (`beautifulsoup4-4.14.3/bs4/_typing.py`) — 13 inbound connections
4. **__init__.py** (`beautifulsoup4-4.14.3/bs4/builder/__init__.py`) — 12 inbound connections
5. **__init__.py** (`beautifulsoup4-4.14.3/bs4/tests/__init__.py`) — 12 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **__init__.py** (`beautifulsoup4-4.14.3/bs4/__init__.py`) — 16 outbound dependencies
2. **__init__.py** (`beautifulsoup4-4.14.3/bs4/builder/__init__.py`) — 15 outbound dependencies
3. **diagnose.py** (`beautifulsoup4-4.14.3/bs4/diagnose.py`) — 15 outbound dependencies
4. **__init__.py** (`beautifulsoup4-4.14.3/bs4/tests/__init__.py`) — 14 outbound dependencies
5. **test_soup.py** (`beautifulsoup4-4.14.3/bs4/tests/test_soup.py`) — 14 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `__init__` **(Many-Argument Workhorses)** (@ `beautifulsoup4-4.14.3/bs4/__init__.py`) -> Impact: **172.3** | LOC: 283
- `__init__` **(Many-Argument Workhorses)** (@ `beautifulsoup4-4.14.3/bs4/element.py`) -> Impact: **120.6** | LOC: 120
- `_find_all` **(Many-Argument Workhorses)** (@ `beautifulsoup4-4.14.3/bs4/element.py`) -> Impact: **72.2** | LOC: 65
- `decode` **(Many-Argument Workhorses)** (@ `beautifulsoup4-4.14.3/bs4/element.py`) -> Impact: **56.8** | LOC: 108
- `_insert` **(Many-Argument Workhorses)** (@ `beautifulsoup4-4.14.3/bs4/element.py`) -> Impact: **50.3** | LOC: 86
- `linkage_validator` **(Many-Argument Workhorses)** (@ `beautifulsoup4-4.14.3/bs4/tests/__init__.py`) -> Impact: **46.5** | LOC: 130
- `decode` **(Many-Argument Workhorses)** (@ `beautifulsoup4-4.14.3/bs4/__init__.py`) -> Impact: **43.3** | LOC: 72
- `__init__` **(Many-Argument Workhorses)** (@ `beautifulsoup4-4.14.3/bs4/filter.py`) -> Impact: **42.2** | LOC: 60
- `_format_tag` **(Many-Argument Workhorses)** (@ `beautifulsoup4-4.14.3/bs4/element.py`) -> Impact: **38.8** | LOC: 61
- `matches_tag` **(Compute Cores)** (@ `beautifulsoup4-4.14.3/bs4/filter.py`) -> Impact: **38.5** | LOC: 77
  * *Intent:* """Do the rules of this `SoupStrainer` trigger a match against the given `Tag`? If the `SoupStrainer` has any `TagNameMatchRule`, at least one must ma...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `beautifulsoup4-4.14.3/bs4` | 11 | 4552.98 | 21.66% | 11.39% |
| `beautifulsoup4-4.14.3/bs4/tests` | 17 | 3008.02 | 13.94% | 0.0% |
| `beautifulsoup4-4.14.3/bs4/builder` | 4 | 1292.76 | 45.94% | 29.19% |
| `beautifulsoup4-4.14.3` | 4 | 101.42 | 0.0% | 0.0% |
| `beautifulsoup4-4.14.3/scripts` | 1 | 80.52 | 57.21% | 27.19% |
| `beautifulsoup4-4.14.3/doc.es` | 2 | 54.7 | 0.0% | 0.0% |
| `beautifulsoup4-4.14.3/doc` | 2 | 31.78 | 0.0% | 18.88% |
| `beautifulsoup4-4.14.3/doc.ptbr` | 1 | 26.4 | 0.0% | 0.0% |
| `beautifulsoup4-4.14.3/doc.ru` | 1 | 26.4 | 0.0% | 0.0% |
| `beautifulsoup4-4.14.3/doc.zh` | 1 | 26.4 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `beautifulsoup4-4.14.3/bs4/diagnose.py` -> **99.4956%** Exposure
- `beautifulsoup4-4.14.3/bs4/builder/__init__.py` -> **46.955%** Exposure
- `beautifulsoup4-4.14.3/doc/Makefile` -> **37.7541%** Exposure
- `beautifulsoup4-4.14.3/bs4/builder/_htmlparser.py` -> **32.6904%** Exposure
- `beautifulsoup4-4.14.3/scripts/demonstrate_parser_differences.py` -> **27.1931%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `beautifulsoup4-4.14.3/bs4/__init__.py` -> **100.0%** Exposure
- `beautifulsoup4-4.14.3/bs4/builder/_html5lib.py` -> **100.0%** Exposure
- `beautifulsoup4-4.14.3/bs4/builder/_htmlparser.py` -> **100.0%** Exposure
- `beautifulsoup4-4.14.3/bs4/diagnose.py` -> **100.0%** Exposure
- `beautifulsoup4-4.14.3/bs4/element.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `beautifulsoup4-4.14.3/bs4/tests/test_tree.py` -> **125** Orphaned Functions | **0** Duplicates
- `beautifulsoup4-4.14.3/bs4/tests/test_css.py` -> **61** Orphaned Functions | **0** Duplicates
- `beautifulsoup4-4.14.3/bs4/tests/__init__.py` -> **55** Orphaned Functions | **0** Duplicates
- `beautifulsoup4-4.14.3/bs4/tests/test_soup.py` -> **41** Orphaned Functions | **0** Duplicates
- `beautifulsoup4-4.14.3/bs4/tests/test_dammit.py` -> **38** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `227` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `beautifulsoup4-4.14.3/bs4/element.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.177)
- **Top Global Matches:** file_cluster_5: 7.177, file_cluster_12: 9.031, file_cluster_0: 10.906
- **Magnitude:** 2133.58 | **LOC:** 3212 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **13**; blast radius 192.868; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (84.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.7%)
- **Documentation Coverage:** 55.4007% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 120.6)
  * `_find_all` **(Many-Argument Workhorses)** (Impact: 72.2)
  * `decode` **(Many-Argument Workhorses)** (Impact: 56.8)
  * `_insert` **(Many-Argument Workhorses)** (Impact: 50.3)
  * `_format_tag` **(Many-Argument Workhorses)** (Impact: 38.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 266 instances
* *State Mutation (weighted view):* 850
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 244`, Structural Keywords (return/def/void/export) `structural_boundaries: 361`, Calls & Signatures With Arguments `args: 150`, Function Declarations `func_start: 150`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 61`, State Mutation `state_mutation: 318`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 139`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 126`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 192.868
  * `Betweenness (structural):` 0.060025 | `Closeness (structural):` 0.546104
  * `Imports (Out-Degree: 9):` __future__, bs4, bs4._deprecation, bs4._typing, bs4._warnings, bs4.builder, bs4.css, bs4.filter...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `beautifulsoup4-4.14.3/bs4/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.574)
- **Top Global Matches:** file_cluster_5: 8.574, file_cluster_12: 9.254, file_cluster_4: 9.849
- **Magnitude:** 881.28 | **LOC:** 1175 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **16**; blast radius 72.436; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 172.3)
  * `decode` **(Many-Argument Workhorses)** (Impact: 43.3)
  * `_markup_resembles_filename` **(Many-Argument Workhorses)** (Impact: 24.0)
    * *Intent:* """Error-handling method to issue a warning if incoming markup resembles a filename. :param markup: ...
  * `handle_starttag` **(Many-Argument Workhorses)** (Impact: 21.2)
  * `endData` **(Compute Cores)** (Impact: 21.1)
    * *Intent:* """Method called by the TreeBuilder when the end of a data segment occurs. :param containerClass: Th...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 122 instances
* *State Mutation (weighted view):* 402
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 158`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 22`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 25`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 72.436
  * `Betweenness (structural):` 0.054343 | `Closeness (structural):` 0.516585
  * `Imports (Out-Degree: 11):` ._deprecation, .builder, .builder._htmlparser, .css, .dammit, .element, .filter, .formatter...
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `beautifulsoup4-4.14.3/bs4/tests/test_tree.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.453)
- **Top Global Matches:** file_cluster_15: 7.453, file_cluster_12: 8.36, file_cluster_11: 8.807
- **Magnitude:** 719.64 | **LOC:** 1460 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 6.853; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (34.3%), Complexity Load (formerly Cognitive Load) (28.0%), Connectivity (formerly Api Exposure) (13.8%)
- **Documentation Coverage:** 95.5882% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_parent_generator` **(Defensive Guards)** (Impact: 6.0)
  * `test_self_and_parent_generator` **(Defensive Guards)** (Impact: 6.0)
  * `test_next_generators` **(Defensive Guards)** (Impact: 4.8)
  * `test_insert_beautifulsoup_object_inserts_children` **(Defensive Guards)** (Impact: 3.8)
    * *Intent:* """Inserting one BeautifulSoup object into another actually inserts all of its children -- you'll ne...
  * `test_index` **(Defensive Guards)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 286
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 420`, Calls & Signatures With Arguments `args: 146`, Function Declarations `func_start: 140`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 264`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 125`
* *Architecture:* Public / Exported Surface `api: 151`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 233`, Documentation Blocks `doc: 14`, Test Assertions `test: 146`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.853
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` .SoupTest, bs4, bs4.builder, bs4.element, bs4.filter, pytest, re, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `beautifulsoup4-4.14.3/bs4/dammit.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.933)
- **Top Global Matches:** file_cluster_4: 7.933, file_cluster_12: 8.765, file_cluster_16: 9.556
- **Magnitude:** 680.7 | **LOC:** 1517 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **13**; blast radius 48.821; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_populate_class_variables` **(I/O & Config Routines)** (Impact: 36.2)
    * *Intent:* """Initialize variables used by this class to manage the plethora of HTML5 named entities. This func...
  * `detwingle` **(Many-Argument Workhorses)** (Impact: 34.8)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 33.5)
  * `find_declared_encoding` **(Many-Argument Workhorses)** (Impact: 24.8)
  * `encodings` **(Compute Cores)** (Impact: 23.7)
    * *Intent:* """Yield a number of encodings that might work for this markup. :yield: A sequence of strings. Each ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 96 instances
* *State Mutation (weighted view):* 319
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 127`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 48.821
  * `Betweenness (structural):` 0.000352 | `Closeness (structural):` 0.36757
  * `Imports (Out-Degree: 1):` bs4._typing, cchardet, chardet, charset_normalizer, codecs, collections, html.entities, logging...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `beautifulsoup4-4.14.3/bs4/filter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.301)
- **Top Global Matches:** file_cluster_5: 9.301, file_cluster_4: 9.575, file_cluster_12: 10.591
- **Magnitude:** 495.84 | **LOC:** 765 | **CtrlFlow:** 31.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **8**; blast radius 42.895; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.9%), Connectivity (formerly Api Exposure) (62.8%)
- **Documentation Coverage:** 43.3962% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 42.2)
  * `matches_tag` **(Compute Cores)** (Impact: 38.5)
    * *Intent:* """Do the rules of this `SoupStrainer` trigger a match against the given `Tag`? If the `SoupStrainer...
  * `allow_tag_creation` **(Many-Argument Workhorses)** (Impact: 28.8)
  * `_make_match_rules` **(Many-Argument Workhorses)** (Impact: 28.3)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 25.5)
    * *Intent:* # TODO-TYPING: All MatchRule objects also have an attribute # ``function``, but the type of the func...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 130
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 121`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 48`, Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 26`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 42.895
  * `Betweenness (structural):` 0.002246 | `Closeness (structural):` 0.374777
  * `Imports (Out-Degree: 3):` __future__, bs4._deprecation, bs4._typing, bs4.element, collections, re, typing, warnings
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `beautifulsoup4-4.14.3/bs4/tests/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.561)
- **Top Global Matches:** file_cluster_12: 7.561, file_cluster_15: 8.753, file_cluster_13: 9.785
- **Magnitude:** 487.18 | **LOC:** 1349 | **CtrlFlow:** 5.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **14**; blast radius 29.439; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.1%), Complexity Load (formerly Cognitive Load) (23.1%), Connectivity (formerly Api Exposure) (11.7%)
- **Documentation Coverage:** 77.4436% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `linkage_validator` **(Many-Argument Workhorses)** (Impact: 46.5)
  * `assert_soup` **(Defensive Guards)** (Impact: 9.2)
  * `test_python_specific_encodings_not_used_in_charset` **(Defensive Guards)** (Impact: 6.9)
    * *Intent:* # You can encode an HTML document using a Python-specific # encoding, but that encoding won't be men...
  * `assertConnectedness` **(Defensive Guards)** (Impact: 5.7)
    * *Intent:* """Ensure that next_element and previous_element are properly set for all descendants of the given e...
  * `test_python_specific_encodings_not_used_in_xml_declaration` **(Defensive Guards)** (Impact: 5.3)
    * *Intent:* # You can encode an XML document using a Python-specific # encoding, but that encoding won't be ment...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 24 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 197
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 216`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 149`, Unreferenced Definitions `unreferenced_by_name: 55`
* *Architecture:* Public / Exported Surface `api: 71`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 116`, Documentation Blocks `doc: 22`, Test Assertions `test: 66`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 29.439
  * `Betweenness (structural):` 0.010447 | `Closeness (structural):` 0.272727
  * `Imports (Out-Degree: 6):` bs4, bs4._typing, bs4.builder, bs4.builder._htmlparser, bs4.element, bs4.filter, copy, importlib...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `beautifulsoup4-4.14.3/bs4/builder/_html5lib.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.089)
- **Top Global Matches:** file_cluster_5: 7.089, file_cluster_12: 8.181, file_cluster_7: 10.128
- **Magnitude:** 423.9 | **LOC:** 612 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 14.761; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.9%), Connectivity (formerly Api Exposure) (70.6%), Complexity Load (formerly Cognitive Load) (64.8%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `appendChild` **(Many-Argument Workhorses)** (Impact: 30.3)
  * `reparentChildren` **(Many-Argument Workhorses)** (Impact: 23.0)
    * *Intent:* """Move all of this tag's children into another tag."""
  * `__setitem__` **(Defensive Guards)** (Impact: 12.8)
    * *Intent:* # If this attribute is a multi-valued attribute for this element, # turn its value into a list. list...
  * `feed` **(Defensive Guards)** (Impact: 12.2)
    * *Intent:* # These methods are defined by Beautiful Soup. """Run some incoming markup through some parsing proc...
  * `setAttributes` **(Type Conversions)** (Impact: 12.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 186
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 37`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 84`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 10`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.761
  * `Betweenness (structural):` 0.000705 | `Closeness (structural):` 0.265467
  * `Imports (Out-Degree: 4):` bs4, bs4._typing, bs4.builder, bs4.element, html5lib, html5lib.constants, html5lib.treebuilders, typing...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `beautifulsoup4-4.14.3/bs4/builder/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.258)
- **Top Global Matches:** file_cluster_5: 6.258, file_cluster_12: 7.644, file_cluster_0: 10.084
- **Magnitude:** 343.1 | **LOC:** 849 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **15**; blast radius 54.365; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.7%), Connectivity (formerly Api Exposure) (63.7%)
- **Documentation Coverage:** 51.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 22.6)
  * `lookup` **(Compute Cores)** (Impact: 21.3)
    * *Intent:* """Look up a TreeBuilder subclass with the desired features. :param features: A list of features to ...
  * `_replace_cdata_list_attribute_values` **(Many-Argument Workhorses)** (Impact: 20.8)
  * `warn_if_markup_looks_like_xml` **(Many-Argument Workhorses)** (Impact: 15.7)
  * `set_up_substitutions` **(Many-Argument Workhorses)** (Impact: 13.0)
    * *Intent:* """Replace the declared encoding in a <meta> tag with a placeholder, to be substituted when the tag ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 133
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 57`, TODO / Stub Markers `planned_debt: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 22`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 54.365
  * `Betweenness (structural):` 0.042627 | `Closeness (structural):` 0.406673
  * `Imports (Out-Degree: 9):` ._html5lib, ._htmlparser, ._lxml, __future__, bs4, bs4._typing, bs4._warnings, bs4.element...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `beautifulsoup4-4.14.3/bs4/builder/_lxml.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.369)
- **Top Global Matches:** file_cluster_5: 6.369, file_cluster_12: 8.507, file_cluster_7: 10.278
- **Magnitude:** 287.86 | **LOC:** 502 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 15.489; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (65.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (46.6%)
- **Documentation Coverage:** 71.0526% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `start` **(Many-Argument Workhorses)** (Impact: 26.8)
  * `prepare_markup` **(Many-Argument Workhorses)** (Impact: 26.1)
  * `end` **(Defensive Guards)** (Impact: 13.2)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 11.0)
  * `feed` **(Defensive Guards)** (Impact: 9.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 121
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 49`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 20`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 8`, Test Assertions `test: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.489
  * `Betweenness (structural):` 0.002643 | `Closeness (structural):` 0.273052
  * `Imports (Out-Degree: 6):` __future__, bs4, bs4._typing, bs4.builder, bs4.dammit, bs4.element, bs4.exceptions, io...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `beautifulsoup4-4.14.3/bs4/tests/test_filter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.885)
- **Top Global Matches:** file_cluster_12: 7.885, file_cluster_15: 8.34, file_cluster_13: 8.48
- **Magnitude:** 281.42 | **LOC:** 702 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 6.853; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (33.5%), Complexity Load (formerly Cognitive Load) (17.8%), Connectivity (formerly Api Exposure) (11.3%)
- **Documentation Coverage:** 97.5904% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `allow_tag_creation` **(Generic / Templated Code)** (Impact: 9.5)
  * `tag_matches` **(Generic / Templated Code)** (Impact: 8.8)
  * `test_allow_tag_creation` **(Defensive Guards)** (Impact: 7.9)
    * *Intent:* # By default, ElementFilter.allow_tag_creation allows everything. filter = ElementFilter() f = filte...
  * `test_match` **(Defensive Guards)** (Impact: 5.2)
  * `test_documentation_examples` **(Defensive Guards)** (Impact: 4.7)
    * *Intent:* """Medium-weight real-world tests based on the Beautiful Soup documentation. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 202`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 90`, Unreferenced Definitions `unreferenced_by_name: 31`
* *Architecture:* Public / Exported Surface `api: 46`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 120`, Documentation Blocks `doc: 1`, Test Assertions `test: 42`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.853
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` .SoupTest, bs4._typing, bs4.element, bs4.filter, pytest, re, typing, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `beautifulsoup4-4.14.3/bs4/tests/test_soup.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.318)
- **Top Global Matches:** file_cluster_12: 7.318, file_cluster_15: 8.121, file_cluster_13: 8.673
- **Magnitude:** 268.0 | **LOC:** 603 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 6.853; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (36.7%), Complexity Load (formerly Cognitive Load) (17.9%), Connectivity (formerly Api Exposure) (12.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_assert_warning` **(Stateful Encapsulated Methods)** (Impact: 6.4)
    * *Intent:* # Note that some of the tests in this class create BeautifulSoup # objects directly rather than usin...
  * `test_custom_builder_class` **(Defensive Guards)** (Impact: 4.6)
    * *Intent:* # Verify that you can pass in a custom Builder class and # it'll be instantiated with the appropriat...
  * `test_alternate_string_containers` **(Defensive Guards)** (Impact: 4.4)
    * *Intent:* # Test the ability to customize the string containers for # different types of tags. class PString(N...
  * `test_cdata_list_attributes` **(Defensive Guards)** (Impact: 4.3)
    * *Intent:* # Most attribute values are represented as scalars, but the # HTML standard says that some attribute...
  * `test_replacement_classes` **(Defensive Guards)** (Impact: 4.1)
    * *Intent:* # Test the ability to pass in replacements for element classes # which will be used when building th...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 89
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 203`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 87`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 41`
* *Architecture:* Public / Exported Surface `api: 61`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 85`, Documentation Blocks `doc: 3`, Test Assertions `test: 52`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.853
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` .LXML_PRESENT, .SoupTest, .default_builder, bs4, bs4._warnings, bs4.builder, bs4.element, bs4.exceptions...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `beautifulsoup4-4.14.3/bs4/tests/test_css.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.79)
- **Top Global Matches:** file_cluster_15: 6.79, file_cluster_12: 6.944, file_cluster_11: 8.287
- **Magnitude:** 267.46 | **LOC:** 537 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 6.853; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (37.7%), Complexity Load (formerly Cognitive Load) (15.7%), Connectivity (formerly Api Exposure) (13.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assert_css_selects` **(Defensive Guards)** (Impact: 5.1)
  * `assert_css_select_multiple` **(Generic / Templated Code)** (Impact: 3.6)
  * `test_select_duplicate_elements` **(Defensive Guards)** (Impact: 3.5)
    * *Intent:* # When markup contains duplicate elements, a multiple select # will find all of them. markup = '<div...
  * `test_multi_class_support` **(Compute Cores)** (Impact: 3.4)
  * `test_precompiled` **(Defensive Guards)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 134`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 43`, Unreferenced Definitions `unreferenced_by_name: 61`
* *Architecture:* Public / Exported Surface `api: 64`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 1`, Test Assertions `test: 68`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.853
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .SOUP_SIEVE_PRESENT, .SoupTest, bs4, packaging.version, pytest, soupsieve, types, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `beautifulsoup4-4.14.3/bs4/builder/_htmlparser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.696)
- **Top Global Matches:** file_cluster_5: 6.696, file_cluster_12: 8.472, file_cluster_7: 9.559
- **Magnitude:** 237.9 | **LOC:** 463 | **CtrlFlow:** 15.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **9**; blast radius 23.752; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (73.4%), Connectivity (formerly Api Exposure) (59.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 35.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_starttag` **(Many-Argument Workhorses)** (Impact: 34.4)
  * `prepare_markup` **(Many-Argument Workhorses)** (Impact: 18.2)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 12.6)
  * `handle_charref` **(Type Conversions)** (Impact: 9.8)
    * *Intent:* """Handle a numeric character reference by converting it to the corresponding Unicode character and ...
  * `handle_endtag` **(Compute Cores)** (Impact: 8.8)
    * *Intent:* """Handle a closing tag, e.g. '</tag>' :param tag: A tag name. :param check_already_closed: True if ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 101
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 45`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 23.752
  * `Betweenness (structural):` 0.001912 | `Closeness (structural):` 0.32396
  * `Imports (Out-Degree: 6):` __future__, bs4, bs4._typing, bs4.builder, bs4.dammit, bs4.element, bs4.exceptions, html.parser...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `beautifulsoup4-4.14.3/bs4/tests/test_dammit.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.159)
- **Top Global Matches:** file_cluster_13: 7.159, file_cluster_15: 7.27, file_cluster_11: 8.172
- **Magnitude:** 212.12 | **LOC:** 513 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 6.853; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (34.1%), Complexity Load (formerly Cognitive Load) (18.9%), Connectivity (formerly Api Exposure) (12.1%)
- **Documentation Coverage:** 94.8718% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_known_definite_versus_user_encodings` **(Defensive Guards)** (Impact: 5.8)
    * *Intent:* # The known_definite_encodings are used before sniffing the # byte-order mark; the user_encodings ar...
  * `test_html5_entity` **(Defensive Guards)** (Impact: 4.1)
  * `test_deprecated_override_encodings` **(Defensive Guards)** (Impact: 3.9)
    * *Intent:* # override_encodings is a deprecated alias for # known_definite_encodings. hebrew = b"\xed\xe5\xec\x...
  * `test_detwingle_ignores_multibyte_characters` **(Defensive Guards)** (Impact: 3.5)
    * *Intent:* # Each of these characters has a UTF-8 representation ending # in \x93. \x93 is a smart quote if int...
  * `test_find_declared_encoding` **(Defensive Guards)** (Impact: 3.4)
    * *Intent:* # Test our ability to find a declared encoding inside an # XML or HTML document. # # Even if the doc...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 126`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 67`, Unreferenced Definitions `unreferenced_by_name: 38`
* *Architecture:* Public / Exported Surface `api: 43`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 73`, Documentation Blocks `doc: 4`, Test Assertions `test: 47`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.853
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` bs4, bs4.dammit, logging, pytest, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `beautifulsoup4-4.14.3/bs4/diagnose.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.424)
- **Top Global Matches:** file_cluster_12: 6.424, file_cluster_5: 8.401, file_cluster_7: 8.508
- **Magnitude:** 186.04 | **LOC:** 269 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 6.853; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.4%)
- **Documentation Coverage:** 54.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `diagnose` **(Defensive Guards)** (Impact: 16.8)
    * *Intent:* """Diagnostic suite for isolating common problems. :param data: Some markup that needs to be explain...
  * `lxml_trace` **(Defensive Guards)** (Impact: 9.1)
    * *Intent:* """Print out the lxml events that occur during parsing. This lets you see how lxml parses a document...
  * `rdoc` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* """Randomly generate an invalid HTML document. :meta private: """
  * `rword` **(Compute Cores)** (Impact: 6.3)
    * *Intent:* """Generate a random word-like string. :meta private: """
  * `benchmark_parsers` **(Compute Cores)** (Impact: 5.9)
    * *Intent:* """Very basic head-to-head performance benchmark."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 92
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 40`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 18`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.853
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` bs4, bs4._typing, bs4.builder, cProfile, html.parser, html5lib, io, lxml...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `beautifulsoup4-4.14.3/bs4/tests/test_tag.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.376)
- **Top Global Matches:** file_cluster_15: 7.376, file_cluster_11: 8.08, file_cluster_13: 8.338
- **Magnitude:** 110.92 | **LOC:** 242 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 6.853; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (21.2%), Connectivity (formerly Api Exposure) (12.0%)
- **Documentation Coverage:** 79.1667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_string_methods_inside_special_string_container_tags` **(Defensive Guards)** (Impact: 3.0)
    * *Intent:* # Strings inside tags like <script> are generally ignored by # methods like get_text, because they'r...
  * `test__should_pretty_print` **(Defensive Guards)** (Impact: 2.3)
    * *Intent:* # Test the rules about when a tag should be pretty-printed. tag = self.soup("").new_tag("a_tag") # N...
  * `test_len` **(Defensive Guards)** (Impact: 2.1)
    * *Intent:* """The length of a Tag is its number of children."""
  * `test_tag_with_multiple_children_has_no_string` **(Defensive Guards)** (Impact: 2.1)
    * *Intent:* # A Tag with no children has no .string. soup = self.soup("<a>foo<b></b><b></b></b>") assert soup.b....
  * `test_customization` **(Defensive Guards)** (Impact: 2.0)
    * *Intent:* # It's possible to change which attributes of which tags # are treated as multi-valued attributes. #...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 38`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Documentation Blocks `doc: 7`, Test Assertions `test: 25`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.853
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .SoupTest, bs4.element, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `beautifulsoup4-4.14.3/bs4/tests/test_pageelement.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.492)
- **Top Global Matches:** file_cluster_15: 6.492, file_cluster_10: 7.278, file_cluster_12: 7.55
- **Magnitude:** 105.26 | **LOC:** 438 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 6.853; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.5%), Complexity Load (formerly Cognitive Load) (13.1%), Connectivity (formerly Api Exposure) (9.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_deprecated_renderContents` **(Defensive Guards)** (Impact: 4.8)
  * `test_formatter_is_run_on_attribute_values` **(Defensive Guards)** (Impact: 2.2)
  * `test_encode_deeply_nested_document` **(Defensive Guards)** (Impact: 1.9)
    * *Intent:* # This test verifies that encoding a string doesn't involve # any recursive function calls. If it di...
  * `test_formatter_html` **(Defensive Guards)** (Impact: 1.9)
  * `test_formatter_html5` **(Defensive Guards)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 46`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 4`, Test Assertions `test: 19`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.853
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .SoupTest, bs4, bs4.element, bs4.filter, copy, pickle, pytest, sys...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `beautifulsoup4-4.14.3/bs4/tests/test_element.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.515)
- **Top Global Matches:** file_cluster_12: 7.515, file_cluster_15: 8.122, file_cluster_11: 8.421
- **Magnitude:** 84.02 | **LOC:** 179 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 6.853; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (28.4%), Connectivity (formerly Api Exposure) (11.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_html_attribute_value_handling` **(Defensive Guards)** (Impact: 2.5)
    * *Intent:* # Verify that attribute values are processed according to the # HTML spec's rules. d = HTMLAttribute...
  * `test_xml_attribute_value_handling` **(Defensive Guards)** (Impact: 2.4)
    * *Intent:* # Verify that attribute values are processed according to the # XML spec's rules. d = XMLAttributeDi...
  * `test_attributes_are_equivalent_if_prefix_and_name_identical` **(Defensive Guards)** (Impact: 2.2)
  * `test_equality` **(Defensive Guards)** (Impact: 2.2)
    * *Intent:* # A ResultSet is equal to a list if its result sequence is equal to that list. l = [1, 2, 3] rs1 = R...
  * `test_charset_meta_attribute_value` **(Defensive Guards)** (Impact: 2.0)
    * *Intent:* # The value of a CharsetMetaAttributeValue is whatever # encoding the string is in. value = CharsetM...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 37`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 3`, Test Assertions `test: 16`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.853
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` bs4.element, bs4.filter, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `beautifulsoup4-4.14.3/bs4/tests/test_htmlparser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.587)
- **Top Global Matches:** file_cluster_12: 6.587, file_cluster_7: 8.508, file_cluster_15: 9.418
- **Magnitude:** 80.56 | **LOC:** 165 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 6.853; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.2%), Complexity Load (formerly Cognitive Load) (22.6%), Connectivity (formerly Api Exposure) (11.1%)
- **Documentation Coverage:** 92.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_on_duplicate_attribute` **(Defensive Guards)** (Impact: 4.7)
    * *Intent:* # The html.parser tree builder has a variety of ways of # handling a tag that contains the same attr...
  * `test_html5_attributes` **(Defensive Guards)** (Impact: 4.4)
    * *Intent:* # The html.parser TreeBuilder can convert any entity named in # the HTML5 spec to a sequence of Unic...
  * `accumulate` **(Defensive Guards)** (Impact: 4.2)
    * *Intent:* # And you can pass in a callable that does whatever you want.
  * `assert_attribute` **(Defensive Guards)** (Impact: 2.2)
    * *Intent:* # You can also get this behavior explicitly.
  * `test_feed_raises_correct_exception_on_rejected_input` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* # Mock BeautifulSoupHTMLParser so it raises an AssertionError and verify that this is # turned into ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 2 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 25`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 2`, Test Assertions `test: 15`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.853
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` .HTMLTreeBuilderSmokeTest, bs4, bs4.builder._htmlparser, bs4.exceptions, pickle, pytest, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `beautifulsoup4-4.14.3/scripts/demonstrate_parser_differences.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.102)
- **Top Global Matches:** file_cluster_7: 8.102, file_cluster_12: 9.027, file_cluster_5: 10.234
- **Magnitude:** 80.52 | **LOC:** 128 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 6.853; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.9%), Complexity Load (formerly Cognitive Load) (57.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_against` **(Defensive Guards)** (Impact: 11.3)
  * `dump` **(Parameter Forwarders)** (Impact: 3.0)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 24`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 3`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.853
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` bs4, bs4.builder, io, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `beautifulsoup4-4.14.3/bs4/tests/test_formatter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.029)
- **Top Global Matches:** file_cluster_12: 7.029, file_cluster_13: 7.42, file_cluster_15: 7.524
- **Magnitude:** 78.8 | **LOC:** 171 | **CtrlFlow:** 4.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 6.853; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.9%), Complexity Load (formerly Cognitive Load) (18.1%), Connectivity (formerly Api Exposure) (9.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_empty_attributes_are_booleans` **(Defensive Guards)** (Impact: 7.1)
    * *Intent:* # Test the behavior of empty_attributes_are_booleans as well # as which Formatters have it enabled. ...
  * `attributes` **(Compute Cores)** (Impact: 5.5)
  * `test_sort_attributes` **(Defensive Guards)** (Impact: 5.2)
    * *Intent:* # Test the ability to override Formatter.attributes() to, # e.g., disable the normal sorting of attr...
  * `test_entity_round_trip` **(Defensive Guards)** (Impact: 2.7)
    * *Intent:* # This is more an explanatory test and a way to avoid regressions than a test of functionality. mark...
  * `test_indent` **(Defensive Guards)** (Impact: 2.5)
    * *Intent:* # Pretty-print a tree with a Formatter set to # indent in a certain way and verify the results. soup...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 24`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Test Assertions `test: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.853
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .SoupTest, bs4.element, bs4.formatter, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `beautifulsoup4-4.14.3/bs4/css.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.561)
- **Top Global Matches:** file_cluster_5: 6.561, file_cluster_7: 9.129, file_cluster_12: 9.568
- **Magnitude:** 75.38 | **LOC:** 340 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **8**; blast radius 40.849; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (78.9%), Guard Balance (formerly Safety Score) (68.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 85.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `select` **(Many-Argument Workhorses)** (Impact: 7.1)
  * `__init__` **(Generic / Templated Code)** (Impact: 6.5)
  * `_ns` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `iselect` **(Many-Argument Workhorses)** (Impact: 4.3)
  * `match` **(Many-Argument Workhorses)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 40.849
  * `Betweenness (structural):` 0.000396 | `Closeness (structural):` 0.36757
  * `Imports (Out-Degree: 3):` __future__, bs4, bs4._typing, bs4.element, soupsieve, types, typing, warnings
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `beautifulsoup4-4.14.3/bs4/tests/test_html5lib.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.866)
- **Top Global Matches:** file_cluster_15: 6.866, file_cluster_13: 7.201, file_cluster_12: 7.501
- **Magnitude:** 68.08 | **LOC:** 265 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 6.853; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.9%), Connectivity (formerly Api Exposure) (9.5%), Complexity Load (formerly Cognitive Load) (4.1%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_correctly_nested_tables` **(I/O & Config Routines)** (Impact: 2.6)
    * *Intent:* """html5lib inserts <tbody> tags where other parsers don't."""
  * `test_reparented_markup_containing_children` **(Defensive Guards)** (Impact: 2.3)
  * `test_soupstrainer` **(Defensive Guards)** (Impact: 2.1)
    * *Intent:* # The html5lib tree builder does not support parse_only. strainer = SoupStrainer("b") markup = "<p>A...
  * `test_xml_declaration_followed_by_doctype` **(Defensive Guards)** (Impact: 2.1)
  * `test_reparented_markup_containing_identical_whitespace_nodes` **(Defensive Guards)** (Impact: 1.9)
    * *Intent:* """Verify that we keep the two whitespace nodes in this document distinct when reparenting the adjac...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 28`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 8`, Test Assertions `test: 13`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.853
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .HTML5LIB_PRESENT, .HTML5TreeBuilderSmokeTest, bs4, bs4.builder, bs4.filter, pytest, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `beautifulsoup4-4.14.3/bs4/tests/test_navigablestring.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.256)
- **Top Global Matches:** file_cluster_12: 7.256, file_cluster_15: 7.748, file_cluster_11: 8.762
- **Magnitude:** 66.74 | **LOC:** 156 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 6.853; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (27.1%), Guard Balance (formerly Safety Score) (25.3%), Connectivity (formerly Api Exposure) (10.1%)
- **Documentation Coverage:** 90.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_default_string_containers` **(Defensive Guards)** (Impact: 5.8)
    * *Intent:* # In some cases, we use different NavigableString subclasses for # the same text in different tags. ...
  * `test_text_acquisition_methods` **(Defensive Guards)** (Impact: 3.0)
    * *Intent:* # These methods are intended for use against Tag, but they # work on NavigableString as well, s = Na...
  * `test_cdata_is_never_formatted` **(Defensive Guards)** (Impact: 2.3)
    * *Intent:* """Text inside a CData object is passed into the formatter. But the return value is ignored. """
  * `test_string_detects_attribute_access_attempt` **(Defensive Guards)** (Impact: 2.0)
  * `test_ruby_strings` **(Defensive Guards)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 25`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 1`, Test Assertions `test: 12`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.853
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` .SoupTest, bs4.element, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `beautifulsoup4-4.14.3/bs4/tests/test_lxml.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.425)
- **Top Global Matches:** file_cluster_13: 7.425, file_cluster_12: 7.851, file_cluster_15: 7.982
- **Magnitude:** 59.52 | **LOC:** 230 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 6.853; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (33.3%), Connectivity (formerly Api Exposure) (10.0%), Dead Code Surface (formerly Dead Code) (6.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_namespace_indexing` **(Defensive Guards)** (Impact: 4.0)
  * `test_namespace_interaction_with_select_and_find` **(Defensive Guards)** (Impact: 3.4)
    * *Intent:* # Demonstrate how namespaces interact with select* and # find* methods. soup = self.soup( '<?xml ver...
  * `test_huge_tree` **(Defensive Guards)** (Impact: 2.8)
    * *Intent:* # Verify that a tree with very large text nodes can be completely parsed # if huge_tree=True. def do...
  * `doc` **(Parameter Forwarders)** (Impact: 2.3)
    * *Intent:* # Verify that a tree with very large text nodes can be completely parsed # if huge_tree=True.
  * `test_out_of_range_entity` **(Annotated & Test Methods)** (Impact: 2.1)
    * *Intent:* # Prior to libxml2 2.14.3, out-of-range entities are discarded. # As of 2.14.3 they are converted to...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 16`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 3`, Test Assertions `test: 15`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.853
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .HTMLTreeBuilderSmokeTest, .LXML_PRESENT, .LXML_VERSION, .SOUP_SIEVE_PRESENT, .XMLTreeBuilderSmokeTest, bs4, bs4.builder._lxml, pickle...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `beautifulsoup4-4.14.3/bs4/tests/test_dammit.py` (PYTHON) | Magnitude: 212.12 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 320), Structural Keywords (return/def/void/export) (structural_boundaries: 126), Variable Declarations (core_var_decl: 78), snake_case Names (design_snake_case: 78)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `beautifulsoup4-4.14.3/bs4/element.py` -> **Severity: 6.003** (Bridge: 0.06 * Flux: 100.0%)
- `beautifulsoup4-4.14.3/bs4/__init__.py` -> **Severity: 5.434** (Bridge: 0.0543 * Flux: 100.0%)
- `beautifulsoup4-4.14.3/bs4/builder/__init__.py` -> **Severity: 4.263** (Bridge: 0.0426 * Flux: 99.9974%)
- `beautifulsoup4-4.14.3/bs4/builder/_lxml.py` -> **Severity: 0.264** (Bridge: 0.0026 * Flux: 99.9999%)
- `beautifulsoup4-4.14.3/bs4/filter.py` -> **Severity: 0.225** (Bridge: 0.0022 * Flux: 99.9981%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `beautifulsoup4-4.14.3/bs4/element.py` -> **Severity: 40.273** (Embedded: 0.5461 * Error Risk: 73.7466%)
- `beautifulsoup4-4.14.3/bs4/__init__.py` -> **Severity: 39.3** (Embedded: 0.5166 * Error Risk: 76.0762%)
- `beautifulsoup4-4.14.3/bs4/_deprecation.py` -> **Severity: 27.735** (Embedded: 0.3467 * Error Risk: 80.0%)
- `beautifulsoup4-4.14.3/bs4/builder/__init__.py` -> **Severity: 27.136** (Embedded: 0.4067 * Error Risk: 66.7259%)
- `beautifulsoup4-4.14.3/bs4/css.py` -> **Severity: 25.274** (Embedded: 0.3676 * Error Risk: 68.7597%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `beautifulsoup4-4.14.3/bs4/_typing.py` -> **Severity: 12252.4** (Blast Radius: 122.524 * Doc Risk: 100.0%)
- `beautifulsoup4-4.14.3/bs4/element.py` -> **Severity: 10685.022** (Blast Radius: 192.868 * Doc Risk: 55.4007%)
- `beautifulsoup4-4.14.3/bs4/__init__.py` -> **Severity: 3621.8** (Blast Radius: 72.436 * Doc Risk: 50.0%)
- `beautifulsoup4-4.14.3/bs4/_deprecation.py` -> **Severity: 3503.374** (Blast Radius: 42.819 * Doc Risk: 81.8182%)
- `beautifulsoup4-4.14.3/bs4/css.py` -> **Severity: 3472.165** (Blast Radius: 40.849 * Doc Risk: 85.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2253 call pairs -- scoped 50.6%, unique 0.0%, ambiguous 12.8%, external 36.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 2253 | 50.6% | 0.0% | 12.8% | 36.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 38 source files by call graph, 0 headers by include count, 7 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `beautifulsoup4-4.14.3/bs4/element.py` | 27 (+1 possible) | 194 | 254 |
| `beautifulsoup4-4.14.3/bs4/__init__.py` | 17 (+2 possible) | 58 | 293 |
| `beautifulsoup4-4.14.3/bs4/builder/__init__.py` | 9 (+3 possible) | 23 | 49 |
| `beautifulsoup4-4.14.3/bs4/builder/_html5lib.py` | 7 | 12 | 44 |
| `beautifulsoup4-4.14.3/bs4/css.py` | 7 (+1 possible) | 20 | 26 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 16 | 16 | 0 |
| typing_extensions | 6 | 6 | 0 |
| soupsieve | 4 | 4 | 0 |
| lxml | 3 | 3 | 0 |
| html5lib | 2 | 4 | 0 |
| cchardet | 1 | 1 | 0 |
| chardet | 1 | 1 | 0 |
| charset_normalizer | 1 | 1 | 0 |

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
