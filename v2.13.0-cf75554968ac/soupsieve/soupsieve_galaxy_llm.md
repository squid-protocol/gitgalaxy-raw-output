# ARCHITECTURAL_BRIEF: soupsieve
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
- **Scope:** 109 analyzed artifact(s), 6078 LOC.
- **Load-bearing artifact:** `soupsieve-2.8.3/tests/util.py` -- 84 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `soupsieve-2.8.3/soupsieve/__init__.py` -- pulls in 8 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `soupsieve-2.8.3/soupsieve/css_match.py` at magnitude 2356.16 (structural weight, not risk).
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
| Total Artifacts | 114 |
| Analyzed Artifacts (Scanned) | 109 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 5 |
| Total LOC | 6078 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 95.6% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2961 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.6613 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.4942 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 4 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 101 | 6078 | 92.7% |
| PLAINTEXT | 6 | 0 | 5.5% |
| MARKDOWN | 2 | 0 | 1.8% |

## 4.1 SOURCE ENCODINGS
All 109 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Parameter Forwarders Files 46%, Large Core Modules 28%, Data / Markup / Trivial 17%, Compute Cores Files 3%, Large Core Modules (3) 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 101 | 92.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 8 | 7.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 5*

**Composition by Extension & Reason:**
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 48.6 | 3.9 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 93.2 | 42.7 | 48.0 | 48.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 97.6 | 1.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.3 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 10.6 | 7.1 | 7.1 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 6.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 77.8 | 1.7 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 77 | 8 | 0 | `soupsieve-2.8.3/soupsieve/css_match.py` |
| cleanup | 45 | 7 | 0 | `soupsieve-2.8.3/tests/test_api.py` |
| guards | 117 | 9 | 0 | `soupsieve-2.8.3/soupsieve/css_match.py` |
| danger | 145 | 10 | 0 | `soupsieve-2.8.3/soupsieve/css_match.py` |
| concurrency | 33 | 5 | 0 | `soupsieve-2.8.3/soupsieve/css_match.py` |
| connectivity | 653 | 94 | 12 | `soupsieve-2.8.3/soupsieve/css_match.py` |
| io | 0 | 0 | 0 | - |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 1 | 1 | 0 | `soupsieve-2.8.3/soupsieve/css_match.py` |
| serialization | 2 | 1 | 0 | `soupsieve-2.8.3/tests/test_api.py` |
| regex | 65 | 5 | 0 | `soupsieve-2.8.3/soupsieve/css_parser.py` |
| events | 0 | 0 | 0 | - |
| tests | 626 | 86 | 11 | `soupsieve-2.8.3/tests/test_api.py` |
| docs | 812 | 101 | 13 | `soupsieve-2.8.3/soupsieve/css_match.py` |
| debt | 28 | 4 | 0 | `soupsieve-2.8.3/soupsieve/css_parser.py` |
| mutation | 2699 | 91 | 46 | `soupsieve-2.8.3/soupsieve/css_match.py` |
| dead_code | 394 | 86 | 8 | `soupsieve-2.8.3/tests/test_api.py` |
| credential | 2 | 1 | 0 | `soupsieve-2.8.3/soupsieve/css_parser.py` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `soupsieve-2.8.3/LICENSE.md` (Hits: 0)
- `soupsieve-2.8.3/README.md` (Hits: 0)
- `soupsieve-2.8.3/hatch_build.py` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **util.py** (`soupsieve-2.8.3/tests/util.py`) — 84 inbound connections
2. **__init__.py** (`soupsieve-2.8.3/soupsieve/__init__.py`) — 22 inbound connections
3. **util.py** (`soupsieve-2.8.3/soupsieve/util.py`) — 4 inbound connections
4. **css_match.py** (`soupsieve-2.8.3/soupsieve/css_match.py`) — 3 inbound connections
5. **css_types.py** (`soupsieve-2.8.3/soupsieve/css_types.py`) — 3 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **__init__.py** (`soupsieve-2.8.3/soupsieve/__init__.py`) — 8 outbound dependencies
2. **css_match.py** (`soupsieve-2.8.3/soupsieve/css_match.py`) — 8 outbound dependencies
3. **css_parser.py** (`soupsieve-2.8.3/soupsieve/css_parser.py`) — 8 outbound dependencies
4. **test_api.py** (`soupsieve-2.8.3/tests/test_api.py`) — 6 outbound dependencies
5. **util.py** (`soupsieve-2.8.3/tests/util.py`) — 6 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `parse_selectors` **(Many-Argument Workhorses)** (@ `soupsieve-2.8.3/soupsieve/css_parser.py`) -> Impact: **127.6** | LOC: 182
- `parse_pseudo_class` **(Many-Argument Workhorses)** (@ `soupsieve-2.8.3/soupsieve/css_parser.py`) -> Impact: **102.9** | LOC: 101
- `match_lang` **(Many-Argument Workhorses)** (@ `soupsieve-2.8.3/soupsieve/css_match.py`) -> Impact: **100.2** | LOC: 85
  * *Intent:* """Match languages."""
- `match_nth` **(Many-Argument Workhorses)** (@ `soupsieve-2.8.3/soupsieve/css_match.py`) -> Impact: **87.0** | LOC: 100
  * *Intent:* """Match `nth` elements."""
- `match_selectors` **(Many-Argument Workhorses)** (@ `soupsieve-2.8.3/soupsieve/css_match.py`) -> Impact: **84.2** | LOC: 83
  * *Intent:* """Check if element matches one of the selectors."""
- `match_dir` **(Many-Argument Workhorses)** (@ `soupsieve-2.8.3/soupsieve/css_match.py`) -> Impact: **62.9** | LOC: 58
  * *Intent:* """Check directionality."""
- `parse_pseudo_nth` **(Many-Argument Workhorses)** (@ `soupsieve-2.8.3/soupsieve/css_parser.py`) -> Impact: **59.5** | LOC: 64
- `parse_value` **(Many-Argument Workhorses)** (@ `soupsieve-2.8.3/soupsieve/css_match.py`) -> Impact: **58.6** | LOC: 53
  * *Intent:* """Parse the input value."""
- `parse_attribute_selector` **(Many-Argument Workhorses)** (@ `soupsieve-2.8.3/soupsieve/css_parser.py`) -> Impact: **57.1** | LOC: 69
  * *Intent:* """Create attribute selector from the returned regex match."""
- `__new__` **(Many-Argument Workhorses)** (@ `soupsieve-2.8.3/soupsieve/__meta__.py`) -> Impact: **50.0** | LOC: 39

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `soupsieve-2.8.3/soupsieve` | 7 | 4449.9 | 37.28% | 13.94% |
| `soupsieve-2.8.3/tests/test_level4` | 37 | 631.6 | 0.84% | 0.0% |
| `soupsieve-2.8.3/tests` | 6 | 467.82 | 7.08% | 0.0% |
| `soupsieve-2.8.3/tests/test_level3` | 20 | 414.12 | 1.03% | 0.0% |
| `soupsieve-2.8.3/tests/test_extra` | 5 | 203.58 | 3.14% | 0.0% |
| `soupsieve-2.8.3/tests/test_level2` | 9 | 190.16 | 0.3% | 0.0% |
| `soupsieve-2.8.3/tests/test_level1` | 14 | 133.88 | 0.0% | 0.0% |
| `soupsieve-2.8.3/tests/test_nesting_1` | 2 | 61.58 | 7.72% | 0.0% |
| `soupsieve-2.8.3` | 3 | 14.94 | 0.0% | 12.58% |
| `soupsieve-2.8.3/requirements` | 6 | 6.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `soupsieve-2.8.3/soupsieve/css_types.py` -> **97.5834%** Exposure
- `soupsieve-2.8.3/hatch_build.py` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `soupsieve-2.8.3/soupsieve/__meta__.py` -> **100.0%** Exposure
- `soupsieve-2.8.3/soupsieve/css_match.py` -> **100.0%** Exposure
- `soupsieve-2.8.3/soupsieve/css_parser.py` -> **100.0%** Exposure
- `soupsieve-2.8.3/soupsieve/pretty.py` -> **100.0%** Exposure
- `soupsieve-2.8.3/soupsieve/util.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `soupsieve-2.8.3/tests/test_api.py` -> **45** Orphaned Functions | **0** Duplicates
- `soupsieve-2.8.3/tests/test_level2/test_attribute.py` -> **30** Orphaned Functions | **0** Duplicates
- `soupsieve-2.8.3/tests/test_extra/test_soup_contains.py` -> **20** Orphaned Functions | **0** Duplicates
- `soupsieve-2.8.3/tests/test_level4/test_lang.py` -> **20** Orphaned Functions | **0** Duplicates
- `soupsieve-2.8.3/tests/test_level3/test_namespace.py` -> **14** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `80` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `soupsieve-2.8.3/soupsieve/css_match.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.033)
- **Top Global Matches:** file_cluster_4: 10.033, file_cluster_6: 10.371, file_cluster_12: 14.45
- **Magnitude:** 2356.16 | **LOC:** 1655 | **CtrlFlow:** 45.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 46.583; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (72.4%)
- **Documentation Coverage:** 7.8212% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `match_lang` **(Many-Argument Workhorses)** (Impact: 100.2)
    * *Intent:* """Match languages."""
  * `match_nth` **(Many-Argument Workhorses)** (Impact: 87.0)
    * *Intent:* """Match `nth` elements."""
  * `match_selectors` **(Many-Argument Workhorses)** (Impact: 84.2)
    * *Intent:* """Check if element matches one of the selectors."""
  * `match_dir` **(Many-Argument Workhorses)** (Impact: 62.9)
    * *Intent:* """Check directionality."""
  * `parse_value` **(Many-Argument Workhorses)** (Impact: 58.6)
    * *Intent:* """Parse the input value."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 321 instances
* *State Mutation (weighted view):* 1013
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 344`, Structural Keywords (return/def/void/export) `structural_boundaries: 302`, Calls & Signatures With Arguments `args: 90`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 43`, State Mutation `state_mutation: 371`
* *Architecture:* Public / Exported Surface `api: 89`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 96`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 46.583
  * `Betweenness (structural):` 0.00013 | `Closeness (structural):` 0.299501
  * `Imports (Out-Degree: 2):` .css_types, .util, __future__, bs4, datetime, re, typing, unicodedata
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `soupsieve-2.8.3/soupsieve/css_parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.934)
- **Top Global Matches:** file_cluster_6: 5.934, file_cluster_4: 9.447, file_cluster_8: 16.099
- **Magnitude:** 1472.54 | **LOC:** 1319 | **CtrlFlow:** 24.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 35.631; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.9%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 24.5614% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_selectors` **(Many-Argument Workhorses)** (Impact: 127.6)
  * `parse_pseudo_class` **(Many-Argument Workhorses)** (Impact: 102.9)
  * `parse_pseudo_nth` **(Many-Argument Workhorses)** (Impact: 59.5)
  * `parse_attribute_selector` **(Many-Argument Workhorses)** (Impact: 57.1)
    * *Intent:* """Create attribute selector from the returned regex match."""
  * `parse_combinator` **(Many-Argument Workhorses)** (Impact: 37.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 235 instances
* *State Mutation (weighted view):* 820
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 195`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 350`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 49`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 35.631
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.292656
  * `Imports (Out-Degree: 3):` .css_match, .css_types, .util, __future__, functools, re, typing, warnings
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `soupsieve-2.8.3/tests/test_api.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.21)
- **Top Global Matches:** file_cluster_15: 7.21, file_cluster_13: 8.11, file_cluster_11: 8.223
- **Magnitude:** 261.54 | **LOC:** 646 | **CtrlFlow:** 2.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 3.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.4%), Complexity Load (formerly Cognitive Load) (20.2%), Connectivity (formerly Api Exposure) (12.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_select_limit` **(I/O & Config Routines)** (Impact: 4.1)
    * *Intent:* """Test select limit."""
  * `test_iselect` **(I/O & Config Routines)** (Impact: 4.1)
    * *Intent:* """Test select iterator."""
  * `test_select` **(I/O & Config Routines)** (Impact: 4.0)
    * *Intent:* """Test select."""
  * `test_select_order` **(I/O & Config Routines)** (Impact: 4.0)
    * *Intent:* """Test select order."""
  * `test_iselect_order` **(I/O & Config Routines)** (Impact: 4.0)
    * *Intent:* """Test select iterator order."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 106
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 66`, Unreferenced Definitions `unreferenced_by_name: 45`
* *Architecture:* Public / Exported Surface `api: 48`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 49`, Test Assertions `test: 129`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.028
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .util, copy, pickle, pytest, random, soupsieve
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `soupsieve-2.8.3/soupsieve/css_types.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.915)
- **Top Global Matches:** file_cluster_5: 6.915, file_cluster_7: 10.185, file_cluster_12: 10.385
- **Magnitude:** 177.54 | **LOC:** 408 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 65.524; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.8%), Debt Markers (formerly Tech Debt) (97.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.5%)
- **Documentation Coverage:** 12.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_validate` **(Stateful Encapsulated Methods)** (Impact: 12.5)
    * *Intent:* """Validate arguments."""
  * `_validate` **(Stateful Encapsulated Methods)** (Impact: 9.1)
    * *Intent:* """Validate arguments."""
  * `_validate` **(Stateful Encapsulated Methods)** (Impact: 9.1)
    * *Intent:* """Validate arguments."""
  * `__eq__` **(Defensive Guards)** (Impact: 7.3)
    * *Intent:* """Equal."""
  * `__ne__` **(Defensive Guards)** (Impact: 7.3)
    * *Intent:* """Equal."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 27`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 47`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 65.524
  * `Betweenness (structural):` 0.007615 | `Closeness (structural):` 0.303829
  * `Imports (Out-Degree: 1):` .pretty, __future__, copyreg, typing
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `soupsieve-2.8.3/soupsieve/__meta__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.597)
- **Top Global Matches:** file_cluster_6: 7.597, file_cluster_4: 9.422, file_cluster_16: 15.788
- **Magnitude:** 152.88 | **LOC:** 198 | **CtrlFlow:** 30.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 38.205; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__new__` **(Many-Argument Workhorses)** (Impact: 50.0)
  * `parse_version` **(Type Conversions)** (Impact: 17.2)
    * *Intent:* """Parse version into a comparable Version tuple."""
  * `_get_canonical` **(Stateful Encapsulated Methods)** (Impact: 9.3)
    * *Intent:* """Get the canonical output string."""
  * `_is_pre` **(Encapsulated Accessors)** (Impact: 1.6)
    * *Intent:* """Is prerelease."""
  * `_is_dev` **(Encapsulated Accessors)** (Impact: 1.6)
    * *Intent:* """Is development."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 38.205
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.298227
  * `Imports (Out-Degree: 0):` __future__, collections, re
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `soupsieve-2.8.3/soupsieve/util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.177)
- **Top Global Matches:** file_cluster_5: 8.177, file_cluster_7: 8.871, file_cluster_12: 10.258
- **Magnitude:** 141.86 | **LOC:** 118 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 66.381; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (93.2%), Connectivity (formerly Api Exposure) (57.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 16.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_pattern_context` **(Compute Cores)** (Impact: 17.5)
    * *Intent:* """Get the pattern context."""
  * `__init__` **(Many-Argument Workhorses)** (Impact: 7.4)
    * *Intent:* """Initialize."""
  * `lower` **(Annotated & Test Methods)** (Impact: 4.6)
    * *Intent:* """Lower."""
  * `deprecated` **(Encapsulated Accessors)** (Impact: 2.8)
    * *Intent:* """ Raise a `DeprecationWarning` when wrapped function/method is called. Usage: @deprecated("This me...
  * `_deprecated_func` **(Encapsulated Accessors)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 96
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 34`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 66.381
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.305122
  * `Imports (Out-Degree: 0):` __future__, functools, re, typing, warnings
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `soupsieve-2.8.3/tests/util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.679)
- **Top Global Matches:** file_cluster_12: 6.679, file_cluster_7: 7.704, file_cluster_5: 9.49
- **Magnitude:** 139.7 | **LOC:** 160 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **84** in-repo importer(s); it depends on **6**; blast radius 191.336; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Guard Balance (formerly Safety Score) (72.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (22.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `assert_selector` **(Many-Argument Workhorses)** (Impact: 12.3)
    * *Intent:* """Assert selector."""
  * `available_parsers` **(Compute Cores)** (Impact: 12.3)
    * *Intent:* """ Filter a list of parsers, down to the available ones. If there are none, report the test as skip...
  * `get_parsers` **(Compute Cores)** (Impact: 11.2)
    * *Intent:* """Get parsers."""
  * `skip_if` **(Compute Cores)** (Impact: 6.3)
    * *Intent:* """Skip conditional wrapper."""
  * `skip_no_lxml` **(Parameter Forwarders)** (Impact: 4.7)
    * *Intent:* """Decorator that skips lxml is not available."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 15`, Test Assertions `test: 10`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 191.336
  * `Betweenness (structural):` 0.038162 | `Closeness (structural):` 0.777778
  * `Imports (Out-Degree: 1):` bs4, bs4.builder, pytest, soupsieve, textwrap, unittest
  * `Imported By (In-Degree: 84):` (Excluded from Brief to save tokens)

### `soupsieve-2.8.3/tests/test_level2/test_attribute.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.092)
- **Top Global Matches:** file_cluster_15: 6.092, file_cluster_2: 7.13, file_cluster_11: 7.22
- **Magnitude:** 113.3 | **LOC:** 420 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 3.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.8%), Connectivity (formerly Api Exposure) (11.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_attribute_type_xhtml` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Type is treated as case insensitive in XHTML."""
  * `test_attribute_type_html` **(I/O & Config Routines)** (Impact: 2.7)
    * *Intent:* """Type is treated as case insensitive in HTML."""
  * `test_attribute_type_xml` **(I/O & Config Routines)** (Impact: 2.7)
    * *Intent:* """Type is treated as case sensitive in XML."""
  * `test_multi_attribute` **(I/O & Config Routines)** (Impact: 2.5)
    * *Intent:* """Test multiple attribute."""
  * `test_attribute_start_dash` **(I/O & Config Routines)** (Impact: 2.4)
    * *Intent:* """Test attribute whose dash separated value starts with the specified value."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 19`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 32`, Test Assertions `test: 38`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.028
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ..util, bs4, soupsieve
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `soupsieve-2.8.3/tests/test_extra/test_soup_contains.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.266)
- **Top Global Matches:** file_cluster_15: 5.266, file_cluster_13: 7.019, file_cluster_11: 7.155
- **Magnitude:** 97.86 | **LOC:** 318 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 3.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.7%), Connectivity (formerly Api Exposure) (10.7%), Complexity Load (formerly Cognitive Load) (5.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_contains_warn` **(Compute Cores)** (Impact: 5.4)
    * *Intent:* """Test old alias raises a warning."""
  * `test_contains_iframe` **(I/O & Config Routines)** (Impact: 4.5)
    * *Intent:* """Test contains with `iframe`."""
  * `test_contains_cdata_lxml_html` **(Annotated & Test Methods)** (Impact: 3.7)
    * *Intent:* """Test contains CDATA in `lxml` HTML parser."""
  * `test_contains_iframe_xml` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test contains with `iframe` which shouldn't matter in XML."""
  * `test_contains_escapes` **(I/O & Config Routines)** (Impact: 2.2)
    * *Intent:* """Test contains with escape characters."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 15`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 22`, Test Assertions `test: 22`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.028
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ..util, bs4, lxml, soupsieve, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `soupsieve-2.8.3/soupsieve/pretty.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 10.156)
- **Top Global Matches:** file_cluster_9: 10.156, file_cluster_12: 12.583, file_cluster_7: 13.249
- **Magnitude:** 93.88 | **LOC:** 149 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 58.728; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (45.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pretty` **(Compute Cores)** (Impact: 17.5)
    * *Intent:* """Make the object output string pretty."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 74
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 36`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 58.728
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.22567
  * `Imports (Out-Degree: 0):` __future__, re, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `soupsieve-2.8.3/tests/test_level3/test_root.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.708)
- **Top Global Matches:** file_cluster_15: 5.708, file_cluster_13: 7.122, file_cluster_11: 7.69
- **Magnitude:** 91.52 | **LOC:** 189 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 3.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (60.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (15.1%), Connectivity (formerly Api Exposure) (9.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_no_iframe` **(Compute Cores)** (Impact: 5.0)
    * *Intent:* """Test that we don't count `iframe` as root."""
  * `test_iframe` **(Annotated & Test Methods)** (Impact: 5.0)
    * *Intent:* """ Test that we only count `iframe` as root since the scoped element is the root. Not all the parse...
  * `test_root_whitespace` **(Compute Cores)** (Impact: 3.4)
    * *Intent:* """Test when there is root and white space."""
  * `test_root_preprocess` **(Compute Cores)** (Impact: 3.4)
    * *Intent:* """Test when there is root and pre-processing statement."""
  * `test_root_doctype` **(Compute Cores)** (Impact: 3.4)
    * *Intent:* """Test when there is root and doc type."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 21`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 13`, Test Assertions `test: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.028
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ..util, bs4, pytest, soupsieve
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `soupsieve-2.8.3/tests/test_level4/test_lang.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.902)
- **Top Global Matches:** file_cluster_15: 5.902, file_cluster_2: 6.639, file_cluster_11: 6.946
- **Magnitude:** 78.54 | **LOC:** 404 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 3.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.5%), Connectivity (formerly Api Exposure) (10.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_language_list` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test language list."""
  * `test_xml_style_language` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test XML style language."""
  * `test_language_in_xhtml` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test language in XHTML."""
  * `test_language_in_xhtml_without_html_style_lang` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """ Test language in XHTML. HTML namespace elements must use HTML style language. """
  * `test_language_in_header` **(I/O & Config Routines)** (Impact: 2.7)
    * *Intent:* """Test that we can find language in header."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 10`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 22`, Test Assertions `test: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.028
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` ..util
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `soupsieve-2.8.3/tests/test_level3/test_namespace.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.679)
- **Top Global Matches:** file_cluster_15: 5.679, file_cluster_2: 6.659, file_cluster_11: 7.032
- **Magnitude:** 61.86 | **LOC:** 328 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 3.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.1%), Connectivity (formerly Api Exposure) (9.8%), Complexity Load (formerly Cognitive Load) (1.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wrap_xlink` **(Parameter Forwarders)** (Impact: 4.3)
    * *Intent:* """Wrap with `xlink`."""
  * `test_namespace_inherit` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test for a tag namespace inheritance."""
  * `test_namespace_with_default` **(I/O & Config Routines)** (Impact: 2.8)
    * *Intent:* """Test for a tag with a default namespace."""
  * `test_namespace_case` **(I/O & Config Routines)** (Impact: 2.7)
    * *Intent:* """Test that namespaces are always case sensitive."""
  * `test_namespace_no_default` **(I/O & Config Routines)** (Impact: 2.3)
    * *Intent:* """ Test for a tag with without specifying a default namespace. Because we employ level 4 selectors ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 17`, Test Assertions `test: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.028
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` ..util
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `soupsieve-2.8.3/soupsieve/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.156)
- **Top Global Matches:** file_cluster_5: 7.156, file_cluster_7: 10.198, file_cluster_12: 11.208
- **Magnitude:** 55.04 | **LOC:** 169 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **8**; blast radius 191.82; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Connectivity (formerly Api Exposure) (76.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.6%)
- **Documentation Coverage:** 77.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compile` **(Many-Argument Workhorses)** (Impact: 18.4)
  * `select` **(Generic / Templated Code)** (Impact: 3.5)
  * `iselect` **(Generic / Templated Code)** (Impact: 3.5)
  * `closest` **(Generic / Templated Code)** (Impact: 3.2)
  * `match` **(Generic / Templated Code)** (Impact: 3.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 191.82
  * `Betweenness (structural):` 0.04383 | `Closeness (structural):` 0.452015
  * `Imports (Out-Degree: 5):` .__meta__, .css_match, .css_parser, .css_types, .util, __future__, bs4, typing
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `soupsieve-2.8.3/tests/test_level4/test_dir.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.16)
- **Top Global Matches:** file_cluster_15: 5.16, file_cluster_2: 6.997, file_cluster_11: 7.037
- **Magnitude:** 54.88 | **LOC:** 216 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 3.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.4%), Connectivity (formerly Api Exposure) (9.5%), Complexity Load (formerly Cognitive Load) (4.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_iframe` **(I/O & Config Routines)** (Impact: 4.6)
    * *Intent:* """Test direction in `iframe`."""
  * `test_dir_on_input_root` **(Compute Cores)** (Impact: 3.3)
    * *Intent:* """Test input direction when input is the root."""
  * `test_xml_in_html` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test cases for when we have XML in HTML."""
  * `test_dir_auto_root` **(I/O & Config Routines)** (Impact: 2.3)
    * *Intent:* """Test that the root is assumed left to right if auto used."""
  * `test_dir_bidi_detect` **(I/O & Config Routines)** (Impact: 2.2)
    * *Intent:* """Test bidirectional detection."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 8`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 13`, Test Assertions `test: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.028
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ..util, bs4, soupsieve
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `soupsieve-2.8.3/tests/test_level4/test_scope.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.024)
- **Top Global Matches:** file_cluster_15: 7.024, file_cluster_16: 8.135, file_cluster_2: 8.19
- **Magnitude:** 51.06 | **LOC:** 81 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 3.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (64.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (15.4%), Connectivity (formerly Api Exposure) (7.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_scope_is_select_target` **(Compute Cores)** (Impact: 9.7)
    * *Intent:* """Test that scope is the element which scope is called on."""
  * `test_scope_cannot_select_target` **(Compute Cores)** (Impact: 3.3)
    * *Intent:* """Test that scope, the element which scope is called on, cannot be selected."""
  * `test_scope_is_root` **(I/O & Config Routines)** (Impact: 2.3)
    * *Intent:* """Test scope is the root when the a specific element is not the target of the select call."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 11`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 5`, Test Assertions `test: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.028
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ..util, soupsieve
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `soupsieve-2.8.3/tests/test_nesting_1/test_amp.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.024)
- **Top Global Matches:** file_cluster_15: 7.024, file_cluster_16: 8.135, file_cluster_2: 8.19
- **Magnitude:** 51.06 | **LOC:** 81 | **CtrlFlow:** 15.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 3.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (64.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (15.4%), Connectivity (formerly Api Exposure) (7.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_amp_is_select_target` **(Compute Cores)** (Impact: 9.7)
    * *Intent:* """Test that ampersand is the element which scope is called on."""
  * `test_amp_cannot_select_target` **(Compute Cores)** (Impact: 3.3)
    * *Intent:* """Test that ampersand, the element which scope is called on, cannot be selected."""
  * `test_amp_is_root` **(I/O & Config Routines)** (Impact: 2.3)
    * *Intent:* """Test ampersand is the root when the a specific element is not the target of the select call."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 11`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 5`, Test Assertions `test: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.028
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ..util, soupsieve
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `soupsieve-2.8.3/tests/test_level3/test_nth_child.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.569)
- **Top Global Matches:** file_cluster_15: 5.569, file_cluster_2: 5.895, file_cluster_11: 6.617
- **Magnitude:** 40.88 | **LOC:** 247 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 3.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (7.5%), Complexity Load (formerly Cognitive Load) (3.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_nth_child_no_parent` **(I/O & Config Routines)** (Impact: 4.1)
    * *Intent:* """Test `nth` child with no parent."""
  * `test_nth_child` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test `nth` child."""
  * `test_nth_child_odd` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test `nth` child odd."""
  * `test_nth_child_even` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test `nth` child even."""
  * `test_nth_child_complex` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test `nth` child complex."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 8`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 8`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.028
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ..util, soupsieve
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `soupsieve-2.8.3/tests/test_extra/test_custom.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.633)
- **Top Global Matches:** file_cluster_15: 5.633, file_cluster_2: 6.541, file_cluster_11: 6.783
- **Magnitude:** 40.84 | **LOC:** 144 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 3.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.6%), Connectivity (formerly Api Exposure) (10.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_custom_selectors` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test custom selectors."""
  * `test_custom_dependency` **(I/O & Config Routines)** (Impact: 2.2)
    * *Intent:* """Test custom selector dependency on other custom selectors."""
  * `test_custom_dependency_out_of_order` **(I/O & Config Routines)** (Impact: 2.2)
    * *Intent:* """Test custom selector out of order dependency."""
  * `test_custom_escapes` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* """Test custom selectors with escapes."""
  * `test_custom_selectors_exotic` **(Parameter Forwarders)** (Impact: 2.0)
    * *Intent:* """Test custom selectors."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 8`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 12`, Test Assertions `test: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.028
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ..util, soupsieve
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `soupsieve-2.8.3/tests/test_extra/test_soup_contains_own.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.814)
- **Top Global Matches:** file_cluster_15: 5.814, file_cluster_13: 6.263, file_cluster_11: 7.064
- **Magnitude:** 39.12 | **LOC:** 113 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 3.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (10.7%), Connectivity (formerly Api Exposure) (9.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_contains_own_cdata_lxml_html` **(Annotated & Test Methods)** (Impact: 3.7)
    * *Intent:* """Test contains CDATA in `lxml` HTML."""
  * `test_contains_own_cdata_html5` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* """Test contains CDATA in HTML5."""
  * `test_contains_own_cdata_py_html` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* """Test contains CDATA in Python HTML parser."""
  * `test_contains_own_cdata_xml` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* """Test contains-own CDATA in XML."""
  * `test_contains_own_with_broken_text` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* """Test contains-own to see how it matches a broken text."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 8`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 9`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.028
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` ..util, lxml
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `soupsieve-2.8.3/tests/test_level4/test_has.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.625)
- **Top Global Matches:** file_cluster_15: 5.625, file_cluster_2: 6.716, file_cluster_11: 6.772
- **Magnitude:** 38.96 | **LOC:** 163 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 3.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.3%), Connectivity (formerly Api Exposure) (10.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_has_mixed` **(I/O & Config Routines)** (Impact: 2.2)
    * *Intent:* """Test has mixed."""
  * `test_has_nested_pseudo` **(I/O & Config Routines)** (Impact: 2.2)
    * *Intent:* """Test has with nested pseudo."""
  * `test_has_descendant` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* """Test has descendant."""
  * `test_has_next_sibling` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* """Test has next sibling."""
  * `test_has_subsequent_sibling` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* """Test has subsequent sibling."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 14`, Test Assertions `test: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.028
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ..util, soupsieve
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `soupsieve-2.8.3/tests/test_level4/test_in_range.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.831)
- **Top Global Matches:** file_cluster_2: 5.831, file_cluster_11: 6.674, file_cluster_13: 6.708
- **Magnitude:** 36.46 | **LOC:** 238 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 3.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.2%), Connectivity (formerly Api Exposure) (8.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_in_range_number` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test in range number."""
  * `test_in_range_range` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test in range range."""
  * `test_in_range_month` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test in range month."""
  * `test_in_range_week` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test in range week."""
  * `test_in_range_date` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test in range date."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 9`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.028
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` ..util
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `soupsieve-2.8.3/tests/test_level4/test_out_of_range.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.831)
- **Top Global Matches:** file_cluster_2: 5.831, file_cluster_11: 6.674, file_cluster_13: 6.708
- **Magnitude:** 36.46 | **LOC:** 238 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 3.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.2%), Connectivity (formerly Api Exposure) (8.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_out_of_range_number` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test in range number."""
  * `test_out_of_range_range` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test in range range."""
  * `test_out_of_range_month` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test in range month."""
  * `test_out_of_range_week` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test in range week."""
  * `test_out_of_range_date` **(I/O & Config Routines)** (Impact: 2.9)
    * *Intent:* """Test in range date."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 9`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.028
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` ..util
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `soupsieve-2.8.3/tests/test_level4/test_is.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.638)
- **Top Global Matches:** file_cluster_15: 5.638, file_cluster_2: 6.706, file_cluster_11: 6.776
- **Magnitude:** 35.58 | **LOC:** 132 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 3.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.2%), Connectivity (formerly Api Exposure) (10.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multiple_is` **(I/O & Config Routines)** (Impact: 2.4)
    * *Intent:* """Test `:is()` behavior when paired with `:not()`."""
  * `test_nested_is` **(I/O & Config Routines)** (Impact: 2.2)
    * *Intent:* """Test multiple nested selectors."""
  * `test_is_with_other_pseudo` **(Parameter Forwarders)** (Impact: 2.0)
    * *Intent:* """Test `:is()` behavior when paired with `:not()`."""
  * `test_is` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* """Test multiple selectors with "is"."""
  * `test_is_multi_comma` **(Parameter Forwarders)** (Impact: 1.9)
    * *Intent:* """Test multiple selectors but with an empty slot due to multiple commas."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 13`, Test Assertions `test: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.028
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` ..util, soupsieve
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `soupsieve-2.8.3/tests/test_bs4_cases.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.953)
- **Top Global Matches:** file_cluster_13: 6.953, file_cluster_15: 8.064, file_cluster_11: 8.599
- **Magnitude:** 32.44 | **LOC:** 150 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 3.028; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (27.9%), Connectivity (formerly Api Exposure) (8.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_parent_nth_of_type_preconditions` **(Type Conversions)** (Impact: 2.2)
    * *Intent:* """Test `nth` type preconditions."""
  * `test_parent_nth_of_type` **(Annotated & Test Methods)** (Impact: 1.7)
    * *Intent:* """Test parent of `nth` of type."""
  * `setUp` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* """Setup."""
  * `test_simple_xml` **(Annotated & Test Methods)** (Impact: 1.6)
    * *Intent:* """Test basic XML."""
  * `test_namespace_xml` **(Annotated & Test Methods)** (Impact: 1.6)
    * *Intent:* """Test namespace XML."""
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 14`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 8`, Test Assertions `test: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.028
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .util, bs4, soupsieve, unittest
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

- `soupsieve-2.8.3/soupsieve/css_types.py` -> **Severity: 0.752** (Bridge: 0.0076 * Flux: 98.7591%)
- `soupsieve-2.8.3/soupsieve/__init__.py` -> **Severity: 0.727** (Bridge: 0.0438 * Flux: 16.5801%)
- `soupsieve-2.8.3/soupsieve/css_match.py` -> **Severity: 0.013** (Bridge: 0.0001 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `soupsieve-2.8.3/tests/util.py` -> **Severity: 56.016** (Embedded: 0.7778 * Error Risk: 72.02%)
- `soupsieve-2.8.3/soupsieve/__init__.py` -> **Severity: 36.161** (Embedded: 0.452 * Error Risk: 80.0%)
- `soupsieve-2.8.3/soupsieve/util.py` -> **Severity: 28.432** (Embedded: 0.3051 * Error Risk: 93.1824%)
- `soupsieve-2.8.3/soupsieve/css_match.py` -> **Severity: 25.89** (Embedded: 0.2995 * Error Risk: 86.444%)
- `soupsieve-2.8.3/soupsieve/css_parser.py` -> **Severity: 25.148** (Embedded: 0.2927 * Error Risk: 85.9294%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `soupsieve-2.8.3/soupsieve/__init__.py` -> **Severity: 14919.338** (Blast Radius: 191.82 * Doc Risk: 77.7778%)
- `soupsieve-2.8.3/soupsieve/__meta__.py` -> **Severity: 1273.499** (Blast Radius: 38.205 * Doc Risk: 33.3333%)
- `soupsieve-2.8.3/soupsieve/util.py` -> **Severity: 1106.352** (Blast Radius: 66.381 * Doc Risk: 16.6667%)
- `soupsieve-2.8.3/soupsieve/css_parser.py` -> **Severity: 875.147** (Blast Radius: 35.631 * Doc Risk: 24.5614%)
- `soupsieve-2.8.3/soupsieve/css_types.py` -> **Severity: 819.05** (Blast Radius: 65.524 * Doc Risk: 12.5%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1166 call pairs -- scoped 61.1%, unique 0.0%, ambiguous 2.4%, external 36.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1166 | 61.1% | 0.0% | 2.4% | 36.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 94 source files by call graph, 0 headers by include count, 15 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `soupsieve-2.8.3/soupsieve/__init__.py` | 3 (+7 possible) | 8 | 2 |
| `soupsieve-2.8.3/soupsieve/css_types.py` | 3 | 11 | 22 |
| `soupsieve-2.8.3/soupsieve/util.py` | 3 | 25 | 32 |
| `soupsieve-2.8.3/soupsieve/__meta__.py` | 2 | 5 | 4 |
| `soupsieve-2.8.3/soupsieve/css_match.py` | 1 (+7 possible) | 1 | 49 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| bs4 | 13 | 14 | 0 |
| lxml | 3 | 3 | 0 |
| pytest | 3 | 3 | 0 |
| hatchling | 1 | 1 | 0 |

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
