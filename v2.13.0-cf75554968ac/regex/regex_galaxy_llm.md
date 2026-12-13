# ARCHITECTURAL_BRIEF: regex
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
- **Scope:** 15 analyzed artifact(s), 58656 LOC.
- **Load-bearing artifact:** `regex-2026.4.4/regex/__init__.py` -- 3 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `regex-2026.4.4/tools/build_regex_unicode.py` -- pulls in 10 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `regex-2026.4.4/src/_regex.c` at magnitude 13648.8 (structural weight, not risk).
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
| Total Artifacts | 20 |
| Analyzed Artifacts (Scanned) | 15 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 5 |
| Total LOC | 58656 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 75.0% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.48 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.1581 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 20.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.1429 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 0 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 6 | 8275 | 40.0% |
| PLAINTEXT | 5 | 0 | 33.3% |
| C | 4 | 50381 | 26.7% |

## 4.1 SOURCE ENCODINGS
All 15 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 40%, Declarative / Non-Code 20%, Large Core Modules (3) 20%, Encapsulated Accessors Files 7%, Large Core Modules 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 10 | 66.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 5 | 33.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 5*

**Composition by Extension & Reason:**
- `no_extension`: 2x Unsupported Format (.undeterminable)
- `.rst`: 1x Excluded (Unsupported Extension: '.rst')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 95.9 | 34.2 | 9.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 91.5 | 53.4 | 55.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 93.4 | 12.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 24.7 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 24.4 | 10.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 35.3 | 3.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 53.2 | 58.0 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 6.9 | 1.7 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 59.0 | 94.9 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 559 | 5 | 123 | `regex-2026.4.4/regex/tests/test_regex.py` |
| cleanup | 29 | 4 | 10 | `regex-2026.4.4/tools/build_regex_unicode.py` |
| guards | 665 | 6 | 182 | `regex-2026.4.4/src/_regex_unicode.c` |
| danger | 594 | 7 | 143 | `regex-2026.4.4/src/_regex.c` |
| concurrency | 4 | 2 | 1 | `regex-2026.4.4/tools/build_regex_unicode.py` |
| connectivity | 779 | 8 | 119 | `regex-2026.4.4/regex/_regex_core.py` |
| io | 97 | 1 | 0 | `regex-2026.4.4/tools/build_regex_unicode.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 2 | 1 | 0 | `regex-2026.4.4/src/_regex.c` |
| serialization | 2 | 1 | 0 | `regex-2026.4.4/regex/tests/test_regex.py` |
| regex | 1275 | 3 | 8 | `regex-2026.4.4/regex/tests/test_regex.py` |
| events | 0 | 0 | 0 | - |
| tests | 1647 | 1 | 0 | `regex-2026.4.4/regex/tests/test_regex.py` |
| docs | 18 | 2 | 5 | `regex-2026.4.4/regex/_main.py` |
| debt | 149 | 4 | 34 | `regex-2026.4.4/regex/_regex_core.py` |
| mutation | 11554 | 8 | 1967 | `regex-2026.4.4/src/_regex.c` |
| dead_code | 116 | 5 | 5 | `regex-2026.4.4/regex/tests/test_regex.py` |
| credential | 3 | 1 | 0 | `regex-2026.4.4/regex/tests/test_regex.py` |
| threat | 18 | 1 | 0 | `regex-2026.4.4/regex/tests/test_regex.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `regex-2026.4.4/tools/build_regex_unicode.py` (Hits: 97)
- `regex-2026.4.4/LICENSE.txt` (Hits: 0)
- `regex-2026.4.4/changelog.txt` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`regex-2026.4.4/regex/__init__.py`) — 3 inbound connections
2. **_main.py** (`regex-2026.4.4/regex/_main.py`) — 3 inbound connections
3. **_regex_core.py** (`regex-2026.4.4/regex/_regex_core.py`) — 2 inbound connections
4. **_regex_unicode.h** (`regex-2026.4.4/src/_regex_unicode.h`) — 2 inbound connections
5. **_regex.h** (`regex-2026.4.4/src/_regex.h`) — 1 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **build_regex_unicode.py** (`regex-2026.4.4/tools/build_regex_unicode.py`) — 10 outbound dependencies
2. **test_regex.py** (`regex-2026.4.4/regex/tests/test_regex.py`) — 8 outbound dependencies
3. **_regex.c** (`regex-2026.4.4/src/_regex.c`) — 7 outbound dependencies
4. **_regex_core.py** (`regex-2026.4.4/regex/_regex_core.py`) — 6 outbound dependencies
5. **_main.py** (`regex-2026.4.4/regex/_main.py`) — 5 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `generate_code` **(Many-Argument Workhorses)** (@ `regex-2026.4.4/tools/build_regex_unicode.py`) -> Impact: **158.8** | LOC: 416
- `unicode_at_default_boundary` **(Many-Argument Workhorses)** (@ `regex-2026.4.4/src/_regex.c`) -> Impact: **142.6** | LOC: 219
  * *Intent:* /* Checks whether a position is on a default word boundary. * * The rules are defined here: * https://www.unicode.org/reports/tr29/#Default_Word_Bound...
- `_compile` **(Many-Argument Workhorses)** (@ `regex-2026.4.4/regex/_main.py`) -> Impact: **109.2** | LOC: 224
- `re_compile` **(Many-Argument Workhorses)** (@ `regex-2026.4.4/src/_regex.c`) -> Impact: **94.2** | LOC: 256
  * *Intent:* /* Compiles regular expression code to a PatternObject. * * The regular expression code is provided as a list and is then compiled to * 'nodes'. Vario...
- `unicode_at_grapheme_boundary` **(Many-Argument Workhorses)** (@ `regex-2026.4.4/src/_regex.c`) -> Impact: **87.1** | LOC: 148
  * *Intent:* /* Checks whether a position is on a grapheme boundary. * * The rules are defined here: * https://www.unicode.org/reports/tr29/#Grapheme_Cluster_Bound...
- `parse_escape` **(Many-Argument Workhorses)** (@ `regex-2026.4.4/regex/_regex_core.py`) -> Impact: **66.1** | LOC: 82
- `parse_sequence` **(Many-Argument Workhorses)** (@ `regex-2026.4.4/regex/_regex_core.py`) -> Impact: **64.9** | LOC: 85
- `pattern_findall` **(Many-Argument Workhorses)** (@ `regex-2026.4.4/src/_regex.c`) -> Impact: **64.4** | LOC: 128
  * *Intent:* /* PatternObject's 'findall' method. */
- `fold_case` **(Many-Argument Workhorses)** (@ `regex-2026.4.4/src/_regex.c`) -> Impact: **62.9** | LOC: 149
  * *Intent:* /* Folds the case of a string. */
- `lookup_property` **(Many-Argument Workhorses)** (@ `regex-2026.4.4/regex/_regex_core.py`) -> Impact: **61.7** | LOC: 69

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `regex-2026.4.4/src` | 4 | 15567.32 | 25.46% | 3.82% |
| `regex-2026.4.4/regex` | 3 | 6160.4 | 49.03% | 31.13% |
| `regex-2026.4.4/regex/tests` | 1 | 936.76 | 6.33% | 0.0% |
| `regex-2026.4.4` | 3 | 59.38 | 4.33% | 0.0% |
| `regex-2026.4.4/regex.egg-info` | 3 | 3.0 | 0.0% | 0.0% |
| `regex-2026.4.4/tools` | 1 | 1.94 | 74.14% | 11.56% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `regex-2026.4.4/regex/_regex_core.py` -> **93.3816%** Exposure
- `regex-2026.4.4/tools/build_regex_unicode.py` -> **11.5589%** Exposure
- `regex-2026.4.4/src/_regex_unicode.c` -> **7.6772%** Exposure
- `regex-2026.4.4/src/_regex.c` -> **7.6227%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `regex-2026.4.4/regex/_main.py` -> **100.0%** Exposure
- `regex-2026.4.4/regex/_regex_core.py` -> **100.0%** Exposure
- `regex-2026.4.4/tools/build_regex_unicode.py` -> **100.0%** Exposure
- `regex-2026.4.4/src/_regex.c` -> **100.0%** Exposure
- `regex-2026.4.4/setup.py` -> **99.1837%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `regex-2026.4.4/regex/tests/test_regex.py` -> **101** Orphaned Functions | **0** Duplicates
- `regex-2026.4.4/regex/_regex_core.py` -> **0** Orphaned Functions | **68** Duplicates
- `regex-2026.4.4/tools/build_regex_unicode.py` -> **5** Orphaned Functions | **0** Duplicates
- `regex-2026.4.4/src/_regex_unicode.c` -> **4** Orphaned Functions | **0** Duplicates
- `regex-2026.4.4/src/_regex.c` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `42` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `regex-2026.4.4/src/_regex.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.255)
- **Top Global Matches:** file_cluster_4: 7.255, file_cluster_12: 9.95, file_cluster_16: 10.105
- **Magnitude:** 13648.8 | **LOC:** 26651 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 24.427; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.9%), Guard Balance (formerly Safety Score) (79.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unicode_at_default_boundary` **(Many-Argument Workhorses)** (Impact: 142.6)
    * *Intent:* /* Checks whether a position is on a default word boundary. * * The rules are defined here: * https:...
  * `re_compile` **(Many-Argument Workhorses)** (Impact: 94.2)
    * *Intent:* /* Compiles regular expression code to a PatternObject. * * The regular expression code is provided ...
  * `unicode_at_grapheme_boundary` **(Many-Argument Workhorses)** (Impact: 87.1)
    * *Intent:* /* Checks whether a position is on a grapheme boundary. * * The rules are defined here: * https://ww...
  * `pattern_findall` **(Many-Argument Workhorses)** (Impact: 64.4)
    * *Intent:* /* PatternObject's 'findall' method. */
  * `fold_case` **(Many-Argument Workhorses)** (Impact: 62.9)
    * *Intent:* /* Folds the case of a string. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3751 instances
* *State Mutation (weighted view):* 11851
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4565`, Structural Keywords (return/def/void/export) `structural_boundaries: 2960`, Calls & Signatures With Arguments `args: 1157`, Function Declarations `func_start: 129`, Class / Struct Declarations `class_start: 51`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 370`, State Mutation `state_mutation: 4349`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 48`, Imports & Includes `import: 7`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 24.427
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Python.h, _regex.h, ctype.h, pyport.h, pythread.h, structmember.h, time.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `regex-2026.4.4/regex/_regex_core.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.037)
- **Top Global Matches:** file_cluster_12: 7.037, file_cluster_15: 8.951, file_cluster_16: 9.164
- **Magnitude:** 5575.26 | **LOC:** 4677 | **CtrlFlow:** 24.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 180.659; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (93.4%), Complexity Load (formerly Cognitive Load) (90.9%), Guard Balance (formerly Safety Score) (84.5%)
- **Documentation Coverage:** 98.8728% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_escape` **(Many-Argument Workhorses)** (Impact: 66.1)
  * `parse_sequence` **(Many-Argument Workhorses)** (Impact: 64.9)
  * `lookup_property` **(Many-Argument Workhorses)** (Impact: 61.7)
  * `_compile_replacement` **(Many-Argument Workhorses)** (Impact: 45.5)
  * `parse_paren` **(Many-Argument Workhorses)** (Impact: 37.5)
    * *Intent:* """Parses a parenthesised subpattern or a flag. Returns FLAGS if it's an inline flag. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 826 instances
* *State Mutation (weighted view):* 2822
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 697`, Structural Keywords (return/def/void/export) `structural_boundaries: 911`, Calls & Signatures With Arguments `args: 355`, Function Declarations `func_start: 353`, Class / Struct Declarations `class_start: 61`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 65`, State Mutation `state_mutation: 1170`, Commented-Out Code `dead_code: 3`, Duplicated Logic `duplicate_logic: 68`
* *Architecture:* Public / Exported Surface `api: 322`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 102`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 180.659
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.160714
  * `Imports (Out-Degree: 2):` collections, enum, random, regex, string, unicodedata
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `regex-2026.4.4/src/_regex_unicode.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 7.105)
- **Top Global Matches:** file_cluster_2: 7.105, file_cluster_15: 7.197, file_cluster_16: 8.128
- **Magnitude:** 1759.18 | **LOC:** 31587 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 34.809; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `re_get_logical_order_exception` **(Compute Cores)** (Impact: 19.3)
    * *Intent:* /* Logical_Order_Exception. */
  * `re_get_hex_digit` **(Compute Cores)** (Impact: 19.2)
    * *Intent:* /* Hex_Digit. */
  * `re_get_deprecated` **(Compute Cores)** (Impact: 18.0)
    * *Intent:* /* Deprecated. */
  * `re_get_other_uppercase` **(Compute Cores)** (Impact: 16.3)
    * *Intent:* /* Other_Uppercase. */
  * `re_get_blank` **(Compute Cores)** (Impact: 15.1)
    * *Intent:* /* Blank. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 591
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 202`, Calls & Signatures With Arguments `args: 105`, Function Declarations `func_start: 104`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 555`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 107`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 34.809
  * `Betweenness (structural):` 0.002747 | `Closeness (structural):` 0.071429
  * `Imports (Out-Degree: 1):` _regex_unicode.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `regex-2026.4.4/regex/tests/test_regex.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.325)
- **Top Global Matches:** file_cluster_15: 9.325, file_cluster_10: 9.948, file_cluster_13: 10.494
- **Magnitude:** 936.76 | **LOC:** 4541 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 24.427; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (31.6%), Connectivity (formerly Api Exposure) (11.2%), Complexity Load (formerly Cognitive Load) (6.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_hg_bugs` **(I/O & Config Routines)** (Impact: 46.9)
    * *Intent:* # Hg issue 28: regex.compile("(?>b)") causes "TypeError: 'Character' # object is not subscriptable" ...
  * `test_search_reverse` **(I/O & Config Routines)** (Impact: 28.9)
  * `test_various` **(I/O & Config Routines)** (Impact: 28.3)
  * `test_zerowidth` **(Compute Cores)** (Impact: 26.9)
    * *Intent:* # Issue 3262. if sys.version_info >= (3, 7, 0): self.assertEqual(regex.split(r"\b", "a b"), ['', 'a'...
  * `test_issue_18468` **(I/O & Config Routines)** (Impact: 19.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 257
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 147`, Structural Keywords (return/def/void/export) `structural_boundaries: 151`, Calls & Signatures With Arguments `args: 166`, Function Declarations `func_start: 111`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 169`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 34`, Unreferenced Definitions `unreferenced_by_name: 101`
* *Architecture:* Public / Exported Surface `api: 113`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 1647`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 24.427
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` array, copy, pickle, regex, string, sys, unittest, weakref
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `regex-2026.4.4/regex/_main.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.526)
- **Top Global Matches:** file_cluster_4: 8.526, file_cluster_12: 10.709, file_cluster_7: 12.277
- **Magnitude:** 571.58 | **LOC:** 757 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 263.491; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (56.2%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_compile` **(Many-Argument Workhorses)** (Impact: 109.2)
  * `escape` **(Many-Argument Workhorses)** (Impact: 35.8)
    * *Intent:* """Escape a string for use as a literal in a pattern. If special_only is True, escape only special c...
  * `_compile_replacement_helper` **(Stateful Encapsulated Methods)** (Impact: 26.8)
  * `compile` **(Parameter Forwarders)** (Impact: 5.1)
  * `complain_unused_args` **(Type Conversions)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 87 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 299
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 125`
* *Architecture:* Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 13`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 263.491
  * `Betweenness (structural):` 0.005495 | `Closeness (structural):` 0.214286
  * `Imports (Out-Degree: 2):` copyreg, locale, regex, regex._regex_core, threading
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `regex-2026.4.4/src/_regex_unicode.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 3.533)
- **Top Global Matches:** file_cluster_17: 3.533, file_cluster_2: 5.206, file_cluster_15: 6.889
- **Magnitude:** 140.0 | **LOC:** 319 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 83.604; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 106`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 119`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 83.604
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.160714
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `regex-2026.4.4/changelog.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 30.96 | **LOC:** 1548 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.427
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `regex-2026.4.4/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 3.359)
- **Top Global Matches:** file_cluster_7: 3.359, file_cluster_12: 7.793, file_cluster_5: 8.557
- **Magnitude:** 24.24 | **LOC:** 17 | **CtrlFlow:** 8.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 24.427; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Guard Balance (formerly Safety Score) (58.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (13.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 3`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.427
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` os.path, setuptools, sysconfig
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `regex-2026.4.4/src/_regex.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 4.056)
- **Top Global Matches:** file_cluster_17: 4.056, file_cluster_2: 4.526, file_cluster_15: 7.331
- **Magnitude:** 19.34 | **LOC:** 236 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 34.809; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 34.809
  * `Betweenness (structural):` 0.002747 | `Closeness (structural):` 0.071429
  * `Imports (Out-Degree: 1):` _regex_unicode.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `regex-2026.4.4/regex/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 4.53)
- **Top Global Matches:** file_cluster_14: 4.53, file_cluster_7: 8.279, file_cluster_5: 12.323
- **Magnitude:** 13.56 | **LOC:** 4 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 182.783; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (22.5%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 182.783
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.214286
  * `Imports (Out-Degree: 1):` regex._main
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `regex-2026.4.4/LICENSE.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 4.18 | **LOC:** 209 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.427
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `regex-2026.4.4/tools/build_regex_unicode.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.368)
- **Top Global Matches:** file_cluster_4: 9.368, file_cluster_12: 9.677, file_cluster_7: 11.458
- **Magnitude:** 1.94 | **LOC:** 1786 | **CtrlFlow:** 26.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 24.427; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.5%), Complexity Load (formerly Cognitive Load) (74.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generate_code` **(Many-Argument Workhorses)** (Impact: 158.8)
  * `write_summary` **(Many-Argument Workhorses)** (Impact: 49.4)
  * `generate_all_cases` **(Many-Argument Workhorses)** (Impact: 33.6)
  * `generate_script_extensions_lookup` **(Many-Argument Workhorses)** (Impact: 29.2)
  * `generate_lookup` **(Many-Argument Workhorses)** (Impact: 27.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 370 instances
* *State Mutation (weighted view):* 1179
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 274`, Structural Keywords (return/def/void/export) `structural_boundaries: 158`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 48`, State Mutation `state_mutation: 439`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 97`, Public / Exported Surface `api: 47`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.427
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` codecs, contextlib, io, itertools, os, os.path, re, sys...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `regex-2026.4.4/regex.egg-info/SOURCES.txt` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 20 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.427
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `regex-2026.4.4/regex.egg-info/dependency_links.txt` (PLAINTEXT | Tier 1)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.427
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `regex-2026.4.4/regex.egg-info/top_level.txt` (PLAINTEXT | Tier 1)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 24.427
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `regex-2026.4.4/src/_regex_unicode.c` (C) | Magnitude: 1759.18 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30115), Bitwise Operations (bitwise_ops: 887), State Mutation (state_mutation: 555), Variable Declarations (core_var_decl: 545)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `regex-2026.4.4/regex/_main.py` -> **Severity: 0.549** (Bridge: 0.0055 * Flux: 100.0%)
- `regex-2026.4.4/src/_regex_unicode.c` -> **Severity: 0.045** (Bridge: 0.0027 * Flux: 16.336%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `regex-2026.4.4/regex/_main.py` -> **Severity: 18.123** (Embedded: 0.2143 * Error Risk: 84.5727%)
- `regex-2026.4.4/regex/_regex_core.py` -> **Severity: 13.573** (Embedded: 0.1607 * Error Risk: 84.4546%)
- `regex-2026.4.4/regex/__init__.py` -> **Severity: 11.326** (Embedded: 0.2143 * Error Risk: 52.854%)
- `regex-2026.4.4/src/_regex_unicode.c` -> **Severity: 3.64** (Embedded: 0.0714 * Error Risk: 50.9575%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `regex-2026.4.4/regex/_main.py` -> **Severity: 23953.73** (Blast Radius: 263.491 * Doc Risk: 90.9091%)
- `regex-2026.4.4/regex/_regex_core.py` -> **Severity: 17862.261** (Blast Radius: 180.659 * Doc Risk: 98.8728%)
- `regex-2026.4.4/src/_regex_unicode.c` -> **Severity: 3480.9** (Blast Radius: 34.809 * Doc Risk: 100.0%)
- `regex-2026.4.4/regex/tests/test_regex.py` -> **Severity: 2442.7** (Blast Radius: 24.427 * Doc Risk: 100.0%)
- `regex-2026.4.4/tools/build_regex_unicode.py` -> **Severity: 2442.7** (Blast Radius: 24.427 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 2294 call pairs -- scoped 31.0%, unique 0.0%, ambiguous 8.7%, external 60.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1932 | 35.9% | 0.0% | 10.4% | 53.8% |
| c | 362 | 4.7% | 0.0% | 0.0% | 95.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 6 source files by call graph, 2 headers by include count, 7 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `regex-2026.4.4/regex/_regex_core.py` | 3 | 12 | 106 |
| `regex-2026.4.4/tools/build_regex_unicode.py` | 3 | 9 | 33 |
| `regex-2026.4.4/regex/_main.py` | 1 (+1 possible) | 63 | 0 |
| `regex-2026.4.4/src/_regex_unicode.c` | 1 | 5 | 0 |

| Header | Files that include it |
|---|---|
| `regex-2026.4.4/src/_regex_unicode.h` | 2 |
| `regex-2026.4.4/src/_regex.h` | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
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
