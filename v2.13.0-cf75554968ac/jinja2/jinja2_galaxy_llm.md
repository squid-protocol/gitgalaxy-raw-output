# ARCHITECTURAL_BRIEF: jinja2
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
- **Scope:** 65 analyzed artifact(s), 14774 LOC.
- **Load-bearing artifact:** `jinja2-3.1.6/src/jinja2/environment.py` -- 34 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `jinja2-3.1.6/src/jinja2/environment.py` -- pulls in 22 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `jinja2-3.1.6/src/jinja2/compiler.py` at magnitude 1581.8 (structural weight, not risk).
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
| Analyzed Artifacts (Scanned) | 65 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 28 |
| Total LOC | 14774 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 69.9% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2622 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2398 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 32.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.2988 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 51 | 14716 | 78.5% |
| M4 | 5 | 14 | 7.7% |
| HTML | 4 | 9 | 6.2% |
| PLAINTEXT | 2 | 0 | 3.1% |
| MARKDOWN | 1 | 0 | 1.5% |
| MAKEFILE | 1 | 9 | 1.5% |
| BATCH | 1 | 26 | 1.5% |

## 4.1 SOURCE ENCODINGS
All 65 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 31%, Data / Markup / Trivial 25%, Large Core Modules (3) 20%, Declarative / Non-Code 8%, Parameter Forwarders Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 62 | 95.4% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 3 | 4.6% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 28*

**Composition by Extension & Reason:**
- `.rst`: 13x Excluded (Unsupported Extension: '.rst')
- `.txt`: 2x Excluded (Machine-Generated Source Code Signature: 13 LOC), 1x Excluded (Machine-Generated Source Code Signature: 152 LOC), 1x Excluded (Machine-Generated Source Code Signature: 64 LOC)
- `no_extension`: 2x Unsupported Format (.undeterminable)
- `.png`: 2x Excluded (Explicitly Denied Extension: '.png')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.py`: 1x Excluded (Saturation: Line 5 exceeds 500 chars)
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.zip`: 1x Excluded (Explicitly Denied Extension: '.zip')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 87.7 | 22.6 | 19.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 85.7 | 44.6 | 44.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.9 | 3.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 16.2 | 1.1 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 95.1 | 23.7 | 12.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 11.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 35.1 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 7.4 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 60.0 | 75.1 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 293 | 37 | 12 | `jinja2-3.1.6/tests/test_core_tags.py` |
| cleanup | 105 | 26 | 6 | `jinja2-3.1.6/tests/test_api.py` |
| guards | 1543 | 44 | 73 | `jinja2-3.1.6/tests/test_filters.py` |
| danger | 435 | 37 | 31 | `jinja2-3.1.6/src/jinja2/environment.py` |
| concurrency | 213 | 15 | 10 | `jinja2-3.1.6/tests/test_async.py` |
| connectivity | 1621 | 49 | 76 | `jinja2-3.1.6/tests/test_lexnparse.py` |
| io | 175 | 11 | 2 | `jinja2-3.1.6/src/jinja2/compiler.py` |
| crypto | 2 | 2 | 0 | `jinja2-3.1.6/src/jinja2/bccache.py` |
| ipc | 0 | 0 | 0 | - |
| time | 2 | 1 | 0 | `jinja2-3.1.6/tests/test_loader.py` |
| serialization | 17 | 6 | 0 | `jinja2-3.1.6/src/jinja2/bccache.py` |
| regex | 40 | 8 | 1 | `jinja2-3.1.6/src/jinja2/lexer.py` |
| events | 2 | 1 | 0 | `jinja2-3.1.6/src/jinja2/runtime.py` |
| tests | 892 | 25 | 57 | `jinja2-3.1.6/tests/test_lexnparse.py` |
| docs | 624 | 39 | 26 | `jinja2-3.1.6/src/jinja2/nodes.py` |
| debt | 42 | 12 | 2 | `jinja2-3.1.6/src/jinja2/nodes.py` |
| mutation | 6114 | 52 | 287 | `jinja2-3.1.6/src/jinja2/parser.py` |
| dead_code | 675 | 27 | 37 | `jinja2-3.1.6/tests/test_lexnparse.py` |
| credential | 0 | 0 | 0 | - |
| threat | 1 | 1 | 0 | `jinja2-3.1.6/tests/test_loader.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 861 | 26 | 64 | `jinja2-3.1.6/tests/test_filters.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0909**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `jinja2-3.1.6/src/jinja2/compiler.py` (Hits: 137)
- `jinja2-3.1.6/tests/test_compile.py` (Hits: 10)
- `jinja2-3.1.6/src/jinja2/bccache.py` (Hits: 8)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **environment.py** (`jinja2-3.1.6/src/jinja2/environment.py`) — 34 inbound connections
2. **exceptions.py** (`jinja2-3.1.6/src/jinja2/exceptions.py`) — 21 inbound connections
3. **utils.py** (`jinja2-3.1.6/src/jinja2/utils.py`) — 18 inbound connections
4. **__init__.py** (`jinja2-3.1.6/src/jinja2/__init__.py`) — 17 inbound connections
5. **nodes.py** (`jinja2-3.1.6/src/jinja2/nodes.py`) — 16 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **environment.py** (`jinja2-3.1.6/src/jinja2/environment.py`) — 22 outbound dependencies
2. **filters.py** (`jinja2-3.1.6/src/jinja2/filters.py`) — 17 outbound dependencies
3. **utils.py** (`jinja2-3.1.6/src/jinja2/utils.py`) — 17 outbound dependencies
4. **compiler.py** (`jinja2-3.1.6/src/jinja2/compiler.py`) — 16 outbound dependencies
5. **test_loader.py** (`jinja2-3.1.6/tests/test_loader.py`) — 15 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `tokeniter` **(Many-Argument Workhorses)** (@ `jinja2-3.1.6/src/jinja2/lexer.py`) -> Impact: **132.5** | LOC: 200
- `urlize` **(Many-Argument Workhorses)** (@ `jinja2-3.1.6/src/jinja2/utils.py`) -> Impact: **74.6** | LOC: 121
- `visit_For` **(Many-Argument Workhorses)** (@ `jinja2-3.1.6/src/jinja2/compiler.py`) -> Impact: **72.9** | LOC: 138
- `parse` **(Many-Argument Workhorses)** (@ `jinja2-3.1.6/src/jinja2/ext.py`) -> Impact: **56.3** | LOC: 121
  * *Intent:* """Parse a translatable tag."""
- `visit_Template` **(Many-Argument Workhorses)** (@ `jinja2-3.1.6/src/jinja2/compiler.py`) -> Impact: **50.0** | LOC: 121
  * *Intent:* # -- Statement Visitors
- `visit_Output` **(Many-Argument Workhorses)** (@ `jinja2-3.1.6/src/jinja2/compiler.py`) -> Impact: **49.9** | LOC: 78
  * *Intent:* # If an extends is active, don't render outside a block. if frame.require_output_check: # A top-level extends is known to exist at compile time. if se...
- `signature` **(Many-Argument Workhorses)** (@ `jinja2-3.1.6/src/jinja2/compiler.py`) -> Impact: **45.3** | LOC: 56
- `_filter_test_common` **(Many-Argument Workhorses)** (@ `jinja2-3.1.6/src/jinja2/environment.py`) -> Impact: **44.6** | LOC: 53
- `overlay` **(Many-Argument Workhorses)** (@ `jinja2-3.1.6/src/jinja2/environment.py`) -> Impact: **42.7** | LOC: 70
- `_make_node` **(Many-Argument Workhorses)** (@ `jinja2-3.1.6/src/jinja2/ext.py`) -> Impact: **42.0** | LOC: 61

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `jinja2-3.1.6/src/jinja2` | 24 | 10034.52 | 38.72% | 7.3% |
| `jinja2-3.1.6/tests` | 23 | 4640.98 | 15.69% | 0.0% |
| `jinja2-3.1.6/docs/examples` | 2 | 115.2 | 53.59% | 0.0% |
| `jinja2-3.1.6/requirements` | 5 | 57.28 | 0.0% | 0.0% |
| `jinja2-3.1.6/docs` | 3 | 55.92 | 0.0% | 12.58% |
| `jinja2-3.1.6/tests/res/templates` | 4 | 35.16 | 0.64% | 0.0% |
| `jinja2-3.1.6/tests/res` | 1 | 10.52 | 0.0% | 0.0% |
| `jinja2-3.1.6/tests/res/templates/foo` | 1 | 10.52 | 0.0% | 0.0% |
| `jinja2-3.1.6` | 2 | 2.16 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `jinja2-3.1.6/src/jinja2/meta.py` -> **99.9447%** Exposure
- `jinja2-3.1.6/docs/Makefile` -> **37.7541%** Exposure
- `jinja2-3.1.6/src/jinja2/nodes.py` -> **17.587%** Exposure
- `jinja2-3.1.6/src/jinja2/compiler.py` -> **14.5125%** Exposure
- `jinja2-3.1.6/src/jinja2/bccache.py` -> **9.4231%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `jinja2-3.1.6/src/jinja2/debug.py` -> **100.0%** Exposure
- `jinja2-3.1.6/src/jinja2/exceptions.py` -> **100.0%** Exposure
- `jinja2-3.1.6/src/jinja2/ext.py` -> **100.0%** Exposure
- `jinja2-3.1.6/src/jinja2/idtracking.py` -> **100.0%** Exposure
- `jinja2-3.1.6/src/jinja2/lexer.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `jinja2-3.1.6/tests/test_filters.py` -> **100** Orphaned Functions | **0** Duplicates
- `jinja2-3.1.6/tests/test_lexnparse.py` -> **98** Orphaned Functions | **0** Duplicates
- `jinja2-3.1.6/tests/test_async.py` -> **58** Orphaned Functions | **11** Duplicates
- `jinja2-3.1.6/tests/test_core_tags.py` -> **58** Orphaned Functions | **0** Duplicates
- `jinja2-3.1.6/tests/test_regression.py` -> **53** Orphaned Functions | **3** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `254` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `jinja2-3.1.6/src/jinja2/compiler.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.836)
- **Top Global Matches:** file_cluster_4: 7.836, file_cluster_12: 7.836, file_cluster_5: 9.163
- **Magnitude:** 1581.8 | **LOC:** 1999 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **16**; blast radius 35.37; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.6%), Guard Balance (formerly Safety Score) (66.7%)
- **Documentation Coverage:** 69.6035% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_For` **(Many-Argument Workhorses)** (Impact: 72.9)
  * `visit_Template` **(Many-Argument Workhorses)** (Impact: 50.0)
    * *Intent:* # -- Statement Visitors
  * `visit_Output` **(Many-Argument Workhorses)** (Impact: 49.9)
    * *Intent:* # If an extends is active, don't render outside a block. if frame.require_output_check: # A top-leve...
  * `signature` **(Many-Argument Workhorses)** (Impact: 45.3)
  * `pop_assign_tracking` **(Compute Cores)** (Impact: 38.5)
    * *Intent:* """Pops the topmost level for assignment tracking and updates the context variables if necessary. ""...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 140 instances
* *Async & Concurrency (weighted view):* 9
* *State Mutation (weighted view):* 496
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 277`, Structural Keywords (return/def/void/export) `structural_boundaries: 237`, Calls & Signatures With Arguments `args: 118`, Function Declarations `func_start: 118`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 216`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 137`, Public / Exported Surface `api: 110`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 50`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 35.37
  * `Betweenness (structural):` 0.033709 | `Closeness (structural):` 0.347699
  * `Imports (Out-Degree: 8):` .environment, .exceptions, .idtracking, .nodes, .optimizer, .runtime, .utils, .visitor...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `jinja2-3.1.6/src/jinja2/parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.79)
- **Top Global Matches:** file_cluster_5: 6.79, file_cluster_12: 7.261, file_cluster_7: 9.492
- **Magnitude:** 1232.74 | **LOC:** 1050 | **CtrlFlow:** 23.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 14.978; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.2%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (61.5%)
- **Documentation Coverage:** 84.4828% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_tuple` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `subparse` **(Defensive Guards)** (Impact: 26.6)
  * `_fail_ut_eof` **(Many-Argument Workhorses)** (Impact: 26.5)
  * `parse_primary` **(Compute Cores)** (Impact: 26.3)
    * *Intent:* """Parse a name or literal value. If ``with_namespace`` is enabled, also parse namespace attr refs, ...
  * `parse_call_args` **(Compute Cores)** (Impact: 22.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 209 instances
* *State Mutation (weighted view):* 680
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 178`, Structural Keywords (return/def/void/export) `structural_boundaries: 213`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 262`
* *Architecture:* Public / Exported Surface `api: 57`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 17`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.978
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.326192
  * `Imports (Out-Degree: 4):` .environment, .exceptions, .lexer, .nodes, typing, typing_extensions
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `jinja2-3.1.6/src/jinja2/filters.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.719)
- **Top Global Matches:** file_cluster_5: 6.719, file_cluster_12: 8.056, file_cluster_0: 9.88
- **Magnitude:** 1080.74 | **LOC:** 1874 | **CtrlFlow:** 16.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **17**; blast radius 8.256; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (94.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.4%)
- **Documentation Coverage:** 75.1479% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `do_urlize` **(Many-Argument Workhorses)** (Impact: 35.0)
  * `do_filesizeformat` **(Compute Cores)** (Impact: 27.5)
    * *Intent:* """Format the value like a 'human-readable' file size (i.e. 13 kB, 4.1 MB, 102 Bytes, etc). Per defa...
  * `do_indent` **(Many-Argument Workhorses)** (Impact: 24.7)
  * `sync_do_join` **(Many-Argument Workhorses)** (Impact: 22.9)
  * `do_xmlattr` **(Many-Argument Workhorses)** (Impact: 18.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 121 instances
* *Async & Concurrency (weighted view):* 54
* *State Mutation (weighted view):* 367
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 127`, Structural Keywords (return/def/void/export) `structural_boundaries: 258`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 85`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 125`
* *Architecture:* Public / Exported Surface `api: 83`, Async & Concurrency `concurrency: 24`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 53`, Documentation Blocks `doc: 52`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.256
  * `Betweenness (structural):` 0.012492 | `Closeness (structural):` 0.230953
  * `Imports (Out-Degree: 7):` .async_utils, .environment, .exceptions, .nodes, .runtime, .sandbox, .utils, collections...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `jinja2-3.1.6/src/jinja2/environment.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 5.924)
- **Top Global Matches:** file_cluster_5: 5.924, file_cluster_12: 8.653, file_cluster_0: 10.493
- **Magnitude:** 940.6 | **LOC:** 1673 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **34** in-repo importer(s); it depends on **22**; blast radius 137.579; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (95.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.5%)
- **Documentation Coverage:** 70.4225% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_filter_test_common` **(Many-Argument Workhorses)** (Impact: 44.6)
  * `overlay` **(Many-Argument Workhorses)** (Impact: 42.7)
  * `compile_templates` **(Many-Argument Workhorses)** (Impact: 32.3)
  * `dump` **(Many-Argument Workhorses)** (Impact: 26.5)
  * `_load_template` **(Stateful Encapsulated Methods)** (Impact: 17.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 81 instances
* *Async & Concurrency (weighted view):* 61
* *State Mutation (weighted view):* 313
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 299`, Calls & Signatures With Arguments `args: 75`, Function Declarations `func_start: 73`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 36`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 151`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 62`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 61`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 52`, Documentation Blocks `doc: 55`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 137.579
  * `Betweenness (structural):` 0.13848 | `Closeness (structural):` 0.565011
  * `Imports (Out-Degree: 12):` .bccache, .compiler, .debug, .defaults, .exceptions, .ext, .lexer, .loaders...
  * `Imported By (In-Degree: 34):` (Excluded from Brief to save tokens)

### `jinja2-3.1.6/src/jinja2/runtime.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.451)
- **Top Global Matches:** file_cluster_5: 6.451, file_cluster_12: 9.155, file_cluster_7: 10.347
- **Magnitude:** 784.44 | **LOC:** 1063 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **13**; blast radius 126.056; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.3%)
- **Documentation Coverage:** 61.7886% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Many-Argument Workhorses)** (Impact: 35.8)
    * *Intent:* # This requires a bit of explanation, In the past we used to # decide largely based on compile-time ...
  * `new_context` **(Many-Argument Workhorses)** (Impact: 26.8)
  * `call` **(Many-Argument Workhorses)** (Impact: 22.4)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 14.0)
  * `__init__` **(Generic / Templated Code)** (Impact: 8.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 91 instances
* *Async & Concurrency (weighted view):* 79
* *State Mutation (weighted view):* 319
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 77`, Structural Keywords (return/def/void/export) `structural_boundaries: 252`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 82`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, State Mutation `state_mutation: 137`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 44`, Async & Concurrency `concurrency: 19`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 41`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 126.056
  * `Betweenness (structural):` 0.021168 | `Closeness (structural):` 0.410917
  * `Imports (Out-Degree: 5):` .async_utils, .environment, .exceptions, .nodes, .utils, collections, functools, itertools...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `jinja2-3.1.6/src/jinja2/ext.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.847)
- **Top Global Matches:** file_cluster_5: 7.847, file_cluster_12: 9.306, file_cluster_4: 10.176
- **Magnitude:** 709.36 | **LOC:** 871 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **14**; blast radius 16.176; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.0%), Complexity Load (formerly Cognitive Load) (63.0%)
- **Documentation Coverage:** 88.6076% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 56.3)
    * *Intent:* """Parse a translatable tag."""
  * `_make_node` **(Many-Argument Workhorses)** (Impact: 42.0)
  * `extract_from_ast` **(Many-Argument Workhorses)** (Impact: 39.9)
  * `babel_extract` **(Many-Argument Workhorses)** (Impact: 26.9)
  * `_parse_block` **(Many-Argument Workhorses)** (Impact: 26.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 96 instances
* *State Mutation (weighted view):* 322
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 137`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 130`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 31`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 18`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.176
  * `Betweenness (structural):` 0.00711 | `Closeness (structural):` 0.333059
  * `Imports (Out-Degree: 8):` .defaults, .environment, .exceptions, .lexer, .nodes, .parser, .runtime, .utils...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `jinja2-3.1.6/src/jinja2/nodes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.63)
- **Top Global Matches:** file_cluster_5: 6.63, file_cluster_12: 8.692, file_cluster_0: 9.574
- **Magnitude:** 669.96 | **LOC:** 1207 | **CtrlFlow:** 13.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **9**; blast radius 68.797; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (95.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.3%)
- **Documentation Coverage:** 88.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `as_const` **(Compute Cores)** (Impact: 20.8)
  * `__init__` **(Compute Cores)** (Impact: 18.9)
  * `iter_fields` **(Defensive Guards)** (Impact: 17.1)
  * `dump` **(Stateful Encapsulated Methods)** (Impact: 14.1)
  * `_dump` **(Stateful Encapsulated Methods)** (Impact: 13.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 67 instances
* *State Mutation (weighted view):* 275
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 73`, Structural Keywords (return/def/void/export) `structural_boundaries: 214`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 72`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 141`, TODO / Stub Markers `planned_debt: 12`
* *Architecture:* Public / Exported Surface `api: 113`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 82`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 68.797
  * `Betweenness (structural):` 0.022239 | `Closeness (structural):` 0.416324
  * `Imports (Out-Degree: 3):` .compiler, .environment, .utils, collections, inspect, markupsafe, operator, typing...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `jinja2-3.1.6/tests/test_lexnparse.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.45)
- **Top Global Matches:** file_cluster_15: 7.45, file_cluster_13: 8.253, file_cluster_11: 8.578
- **Magnitude:** 644.48 | **LOC:** 1031 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 3.515; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.6%), Complexity Load (formerly Cognitive Load) (23.4%), Connectivity (formerly Api Exposure) (13.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_function_calls` **(Compute Cores)** (Impact: 8.1)
  * `test_lineno_with_strip` **(Defensive Guards)** (Impact: 7.8)
  * `test_name` **(Annotated & Test Methods)** (Impact: 7.1)
  * `test_line_syntax` **(Type Conversions)** (Impact: 6.4)
  * `test_trailing_newline` **(Defensive Guards)** (Impact: 5.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 240
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 275`, Calls & Signatures With Arguments `args: 110`, Function Declarations `func_start: 109`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 196`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 98`
* *Architecture:* Public / Exported Surface `api: 115`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 125`, Documentation Blocks `doc: 24`, Test Assertions `test: 121`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.515
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` jinja2, jinja2.lexer, pprint, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jinja2-3.1.6/src/jinja2/lexer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.541)
- **Top Global Matches:** file_cluster_12: 7.541, file_cluster_4: 8.521, file_cluster_5: 8.68
- **Magnitude:** 585.24 | **LOC:** 869 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **10**; blast radius 45.693; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.4%), Connectivity (formerly Api Exposure) (56.4%)
- **Documentation Coverage:** 44.8276% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tokeniter` **(Many-Argument Workhorses)** (Impact: 132.5)
  * `wrap` **(Many-Argument Workhorses)** (Impact: 34.0)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 9.2)
    * *Intent:* # shortcuts e = re.escape def c(x: str) -> t.Pattern[str]: return re.compile(x, re.M | re.S) # lexin...
  * `compile_rules` **(Compute Cores)** (Impact: 7.6)
    * *Intent:* """Compiles all the rules from the environment into a list of rules."""
  * `expect` **(Compute Cores)** (Impact: 6.3)
    * *Intent:* """Expect a given token type and return it. This accepts the same argument as :meth:`jinja2.lexer.To...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 65 instances
* *State Mutation (weighted view):* 278
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 78`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 148`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 26`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 45.693
  * `Betweenness (structural):` 0.008681 | `Closeness (structural):` 0.359553
  * `Imports (Out-Degree: 4):` ._identifier, .environment, .exceptions, .utils, ast, collections, re, sys...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `jinja2-3.1.6/tests/test_filters.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.633)
- **Top Global Matches:** file_cluster_15: 8.633, file_cluster_13: 9.055, file_cluster_10: 9.328
- **Magnitude:** 566.58 | **LOC:** 884 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 3.515; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.2%), Complexity Load (formerly Cognitive Load) (29.2%), Connectivity (formerly Api Exposure) (13.6%)
- **Documentation Coverage:** 99.0338% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_random` **(Defensive Guards)** (Impact: 6.8)
    * *Intent:* # restore the random state when the test ends state = random.getstate() request.addfinalizer(lambda:...
  * `_test_indent_multiline_template` **(Stateful Encapsulated Methods)** (Impact: 4.1)
  * `test_items` **(Defensive Guards)** (Impact: 3.7)
  * `test_title` **(Defensive Guards)** (Impact: 3.3)
  * `test_groupby_case` **(Defensive Guards)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 216
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 275`, Calls & Signatures With Arguments `args: 111`, Function Declarations `func_start: 107`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 200`, Unreferenced Definitions `unreferenced_by_name: 100`
* *Architecture:* Public / Exported Surface `api: 105`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 131`, Documentation Blocks `doc: 5`, Test Assertions `test: 119`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.515
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` collections, jinja2, jinja2.exceptions, markupsafe, pprint, pytest, random
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jinja2-3.1.6/tests/test_async.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 8.589)
- **Top Global Matches:** file_cluster_11: 8.589, file_cluster_12: 8.869, file_cluster_15: 8.909
- **Magnitude:** 539.92 | **LOC:** 735 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 3.515; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.6%), Complexity Load (formerly Cognitive Load) (33.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_recursive_loop_filter` **(Defensive Guards)** (Impact: 6.4)
  * `test_nonrecursive_loop_filter` **(Defensive Guards)** (Impact: 6.3)
  * `test_include_ignoring_missing` **(Defensive Guards)** (Impact: 3.9)
  * `test_choice_includes` **(Defensive Guards)** (Impact: 3.4)
  * `test_context_imports` **(Defensive Guards)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 20 instances
* *Amplified Cascading Flux:* 15 instances
* *Async & Concurrency (weighted view):* 134
* *State Mutation (weighted view):* 148
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 217`, Calls & Signatures With Arguments `args: 86`, Function Declarations `func_start: 82`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 118`, Duplicated Logic `duplicate_logic: 11`, Unreferenced Definitions `unreferenced_by_name: 58`
* *Architecture:* Public / Exported Surface `api: 80`, Async & Concurrency `concurrency: 34`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 80`, Documentation Blocks `doc: 17`, Test Assertions `test: 70`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.515
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` asyncio, jinja2, jinja2.async_utils, jinja2.exceptions, jinja2.nativetypes, pytest, trio
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jinja2-3.1.6/src/jinja2/utils.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.219)
- **Top Global Matches:** file_cluster_5: 7.219, file_cluster_12: 7.635, file_cluster_0: 10.126
- **Magnitude:** 535.14 | **LOC:** 767 | **CtrlFlow:** 18.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **17**; blast radius 120.053; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.1%), Connectivity (formerly Api Exposure) (70.8%)
- **Documentation Coverage:** 41.4141% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `urlize` **(Many-Argument Workhorses)** (Impact: 74.6)
  * `generate_lorem_ipsum` **(Many-Argument Workhorses)** (Impact: 29.5)
  * `select_autoescape` **(Many-Argument Workhorses)** (Impact: 16.1)
  * `url_quote` **(Defensive Guards)** (Impact: 11.1)
    * *Intent:* """Quote a string for use in a URL using the given charset. :param obj: String or bytes to quote. Ot...
  * `import_string` **(Defensive Guards)** (Impact: 9.8)
    * *Intent:* """Imports an object based on a string. This is useful if you want to use import paths as endpoints ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 63 instances
* *State Mutation (weighted view):* 220
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 159`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 52`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 94`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 46`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 37`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 120.053
  * `Betweenness (structural):` 0.02848 | `Closeness (structural):` 0.439453
  * `Imports (Out-Degree: 4):` .constants, .environment, .lexer, .runtime, collections, enum, json, markupsafe...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `jinja2-3.1.6/src/jinja2/loaders.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.018)
- **Top Global Matches:** file_cluster_5: 6.018, file_cluster_12: 7.891, file_cluster_0: 9.784
- **Magnitude:** 446.46 | **LOC:** 694 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **14**; blast radius 25.593; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.6%), Connectivity (formerly Api Exposure) (58.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 93.1034% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 27.7)
  * `load` **(Many-Argument Workhorses)** (Impact: 15.5)
  * `get_source` **(Defensive Guards)** (Impact: 13.7)
  * `list_templates` **(Compute Cores)** (Impact: 12.8)
  * `split_template_path` **(Compute Cores)** (Impact: 12.1)
    * *Intent:* """Split a path into segments and perform a sanity check. If it detects '..' in the path it will rai...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 65 instances
* *State Mutation (weighted view):* 217
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 87`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 31`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 14`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.593
  * `Betweenness (structural):` 0.001885 | `Closeness (structural):` 0.359553
  * `Imports (Out-Degree: 3):` .environment, .exceptions, .utils, collections, hashlib, importlib, importlib.util, os...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `jinja2-3.1.6/tests/test_ext.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.367)
- **Top Global Matches:** file_cluster_15: 7.367, file_cluster_12: 7.583, file_cluster_11: 8.393
- **Magnitude:** 421.58 | **LOC:** 740 | **CtrlFlow:** 2.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 3.515; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.8%), Complexity Load (formerly Cognitive Load) (31.9%), Connectivity (formerly Api Exposure) (12.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `interpolate` **(Compute Cores)** (Impact: 9.7)
  * `filter_stream` **(Compute Cores)** (Impact: 7.2)
  * `parse` **(Type Conversions)** (Impact: 5.9)
  * `test_basic_scope_behavior` **(Type Conversions)** (Impact: 5.7)
    * *Intent:* # This is what the old with statement compiled down to class ScopeExt(Extension): tags = {"scope"} d...
  * `npgettext` **(Parameter Forwarders)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 179
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 204`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 137`, Unreferenced Definitions `unreferenced_by_name: 45`
* *Architecture:* Public / Exported Surface `api: 76`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 7`, Test Assertions `test: 56`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.515
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` io, jinja2, jinja2.exceptions, jinja2.ext, jinja2.lexer, pytest, re
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jinja2-3.1.6/src/jinja2/idtracking.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.124)
- **Top Global Matches:** file_cluster_5: 7.124, file_cluster_12: 7.147, file_cluster_0: 7.837
- **Magnitude:** 342.98 | **LOC:** 319 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 8.767; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (73.6%), Guard Balance (formerly Safety Score) (73.4%)
- **Documentation Coverage:** 84.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_For` **(Many-Argument Workhorses)** (Impact: 18.8)
  * `visit_Name` **(Compute Cores)** (Impact: 11.7)
  * `branch_update` **(Defensive Guards)** (Impact: 11.5)
  * `__init__` **(Generic / Templated Code)** (Impact: 8.7)
  * `visit_FromImport` **(Defensive Guards)** (Impact: 8.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 50`
* *Architecture:* Public / Exported Surface `api: 38`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.767
  * `Betweenness (structural):` 0.000248 | `Closeness (structural):` 0.239702
  * `Imports (Out-Degree: 2):` .nodes, .visitor, typing, typing_extensions
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `jinja2-3.1.6/tests/test_core_tags.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.74)
- **Top Global Matches:** file_cluster_15: 8.74, file_cluster_12: 9.041, file_cluster_16: 9.642
- **Magnitude:** 324.9 | **LOC:** 604 | **CtrlFlow:** 2.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 3.515; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (33.0%), Connectivity (formerly Api Exposure) (13.1%), Complexity Load (formerly Cognitive Load) (10.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_context_vars` **(Defensive Guards)** (Impact: 17.4)
  * `test_elif_deep` **(Defensive Guards)** (Impact: 5.5)
  * `test_with` **(Defensive Guards)** (Impact: 4.1)
  * `test_recursive_lookaround` **(Type Conversions)** (Impact: 2.6)
  * `test_recursive` **(Type Conversions)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 91
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 171`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 79`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 58`
* *Architecture:* Public / Exported Surface `api: 69`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 88`, Documentation Blocks `doc: 26`, Test Assertions `test: 73`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.515
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` jinja2, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jinja2-3.1.6/tests/test_regression.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.422)
- **Top Global Matches:** file_cluster_13: 8.422, file_cluster_15: 8.475, file_cluster_12: 8.563
- **Magnitude:** 301.6 | **LOC:** 768 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 3.515; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.4%), Connectivity (formerly Api Exposure) (12.5%), Complexity Load (formerly Cognitive Load) (10.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_recursive_loop_filter` **(Defensive Guards)** (Impact: 6.4)
  * `test_call_with_args` **(Many-Argument Workhorses)** (Impact: 5.5)
  * `test_loop_call_loop` **(Defensive Guards)** (Impact: 4.5)
  * `test_closure_scoping` **(Defensive Guards)** (Impact: 3.5)
  * `test_assigned_scoping` **(Defensive Guards)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 93
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 169`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 87`, Commented-Out Code `dead_code: 4`, Duplicated Logic `duplicate_logic: 3`, Unreferenced Definitions `unreferenced_by_name: 53`
* *Architecture:* Public / Exported Surface `api: 62`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Documentation Blocks `doc: 24`, Test Assertions `test: 62`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.515
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` jinja2, jinja2.filters, jinja2.runtime, jinja2.utils, markupsafe, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jinja2-3.1.6/tests/test_loader.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.817)
- **Top Global Matches:** file_cluster_15: 7.817, file_cluster_12: 7.916, file_cluster_13: 8.456
- **Magnitude:** 283.86 | **LOC:** 437 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 3.515; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.3%), Complexity Load (formerly Cognitive Load) (36.8%), Connectivity (formerly Api Exposure) (12.5%)
- **Documentation Coverage:** 95.7447% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compile_down` **(Compute Cores)** (Impact: 6.5)
  * `teardown_method` **(Compute Cores)** (Impact: 6.1)
  * `find_spec` **(Parameter Forwarders)** (Impact: 5.0)
  * `test_pep_451_import_hook` **(Interface Declarations)** (Impact: 3.5)
  * `test_error_includes_paths` **(Type Conversions)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 150`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 102`, Unreferenced Definitions `unreferenced_by_name: 37`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 51`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`, Documentation Blocks `doc: 2`, Test Assertions `test: 57`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.515
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` gc, importlib.abc, importlib.machinery, importlib.util, jinja2, jinja2.exceptions, jinja2.loaders, os...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jinja2-3.1.6/tests/test_api.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.634)
- **Top Global Matches:** file_cluster_12: 7.634, file_cluster_15: 8.643, file_cluster_13: 9.41
- **Magnitude:** 267.44 | **LOC:** 436 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 3.515; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (34.5%), Complexity Load (formerly Cognitive Load) (30.7%), Connectivity (formerly Api Exposure) (13.2%)
- **Documentation Coverage:** 97.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `visit_Const` **(Compute Cores)** (Impact: 6.3)
    * *Intent:* # This method is pure nonsense, but works fine for testing... if node.value == "foo": self.write(rep...
  * `test_autoescape_autoselect` **(Defensive Guards)** (Impact: 6.0)
  * `test_custom_code_generator` **(Defensive Guards)** (Impact: 5.0)
  * `select_autoescape` **(Compute Cores)** (Impact: 4.4)
  * `test_item_and_attribute` **(Defensive Guards)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 98
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 204`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 80`, Unreferenced Definitions `unreferenced_by_name: 37`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 54`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 86`, Documentation Blocks `doc: 1`, Test Assertions `test: 57`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.515
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` jinja2, jinja2.compiler, jinja2.runtime, jinja2.sandbox, jinja2.utils, pathlib, pytest, shutil...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jinja2-3.1.6/tests/test_async_filters.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.177)
- **Top Global Matches:** file_cluster_12: 8.177, file_cluster_10: 9.013, file_cluster_13: 9.245
- **Magnitude:** 249.82 | **LOC:** 322 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 3.515; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.7%), Complexity Load (formerly Cognitive Load) (43.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_custom_async_iteratable_filter` **(Type Conversions)** (Impact: 7.0)
  * `customfilter` **(Type Conversions)** (Impact: 4.6)
  * `closing` **(Defensive Guards)** (Impact: 3.2)
  * `make_aiter` **(Parameter Forwarders)** (Impact: 3.0)
  * `closing_factory` **(Defensive Guards)** (Impact: 2.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 11 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 71
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 41`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 43`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* Public / Exported Surface `api: 40`, Async & Concurrency `concurrency: 16`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 3`, Test Assertions `test: 30`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.515
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` asyncio, collections, contextlib, jinja2, jinja2.async_utils, markupsafe, pytest, trio
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jinja2-3.1.6/src/jinja2/sandbox.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.863)
- **Top Global Matches:** file_cluster_5: 8.863, file_cluster_12: 8.865, file_cluster_4: 8.95
- **Magnitude:** 211.32 | **LOC:** 437 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 5.488; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (58.1%), Guard Balance (formerly Safety Score) (55.0%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `is_internal_attribute` **(Defensive Guards)** (Impact: 31.2)
    * *Intent:* """Test if the attribute given is an internal python attribute. For example this function returns `T...
  * `wrap_str_format` **(Defensive Guards)** (Impact: 17.7)
    * *Intent:* """If the given value is a ``str.format`` or ``str.format_map`` method, return a new function than h...
  * `getitem` **(Defensive Guards)** (Impact: 13.2)
  * `get_field` **(Generic / Templated Code)** (Impact: 9.5)
  * `getattr` **(Defensive Guards)** (Impact: 8.9)
    * *Intent:* """Subscribe an object from sandboxed code and prefer the attribute. The attribute passed *must* be ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 27`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 16`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.488
  * `Betweenness (structural):` 0.000165 | `Closeness (structural):` 0.182894
  * `Imports (Out-Degree: 3):` .environment, .exceptions, .runtime, _string, collections, functools, markupsafe, operator...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `jinja2-3.1.6/src/jinja2/bccache.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.073)
- **Top Global Matches:** file_cluster_12: 7.073, file_cluster_5: 7.229, file_cluster_7: 9.31
- **Magnitude:** 188.12 | **LOC:** 409 | **CtrlFlow:** 10.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **14**; blast radius 17.573; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (60.8%), Connectivity (formerly Api Exposure) (58.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 56.5217% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_default_cache_dir` **(Stateful Encapsulated Methods)** (Impact: 17.9)
  * `dump_bytecode` **(Type Conversions)** (Impact: 7.5)
  * `load_bytecode` **(Defensive Guards)** (Impact: 6.1)
    * *Intent:* """Loads bytecode from a file or file like object."""
  * `load_bytecode` **(Defensive Guards)** (Impact: 5.6)
  * `get_cache_key` **(Generic / Templated Code)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 17 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 35`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 24`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.573
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.322864
  * `Imports (Out-Degree: 1):` .environment, errno, fnmatch, hashlib, io, marshal, os, pickle...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `jinja2-3.1.6/src/jinja2/debug.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 11.566)
- **Top Global Matches:** file_cluster_9: 11.566, file_cluster_5: 12.827, file_cluster_12: 13.046
- **Magnitude:** 165.02 | **LOC:** 192 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 13.757; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (52.4%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fake_traceback` **(Many-Argument Workhorses)** (Impact: 21.5)
  * `rewrite_traceback_stack` **(Compute Cores)** (Impact: 17.1)
    * *Intent:* """Rewrite the current exception to replace any tracebacks from within compiled template code with t...
  * `get_template_locals` **(Defensive Guards)** (Impact: 16.2)
    * *Intent:* """Based on the runtime locals, get the context that would be available at that point in the templat...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 35 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 35`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.757
  * `Betweenness (structural):` 9.9e-05 | `Closeness (structural):` 0.322864
  * `Imports (Out-Degree: 3):` .exceptions, .runtime, .utils, sys, types, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `jinja2-3.1.6/tests/test_inheritance.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.235)
- **Top Global Matches:** file_cluster_15: 7.235, file_cluster_13: 8.352, file_cluster_11: 8.519
- **Magnitude:** 133.8 | **LOC:** 411 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 3.515; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.5%), Complexity Load (formerly Cognitive Load) (12.0%), Connectivity (formerly Api Exposure) (10.8%)
- **Documentation Coverage:** 95.6522% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_dynamic_inheritance` **(Defensive Guards)** (Impact: 4.1)
  * `test_fixed_macro_scoping_bug` **(Many-Argument Workhorses)** (Impact: 3.6)
  * `test_invalid_required` **(Defensive Guards)** (Impact: 3.3)
  * `test_scoped_block_after_inheritance` **(Defensive Guards)** (Impact: 3.0)
  * `test_required_with_scope` **(Type Conversions)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 44`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 1`, Test Assertions `test: 30`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.515
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` jinja2, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `jinja2-3.1.6/tests/test_compile.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.947)
- **Top Global Matches:** file_cluster_15: 7.947, file_cluster_10: 8.071, file_cluster_2: 8.263
- **Magnitude:** 133.22 | **LOC:** 109 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 3.515; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (79.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (31.4%), Connectivity (formerly Api Exposure) (8.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_top_level_set_vars_unpacking_deterministic` **(Defensive Guards)** (Impact: 6.8)
  * `test_filters_deterministic` **(Defensive Guards)** (Impact: 6.2)
  * `test_loop_set_vars_unpacking_deterministic` **(Defensive Guards)** (Impact: 5.0)
  * `test_block_set_vars_unpacking_deterministic` **(Defensive Guards)** (Impact: 5.0)
  * `test_import_as_with_context_deterministic` **(Defensive Guards)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 96
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 36`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 6`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 8`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.515
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` jinja2, jinja2.environment, jinja2.loaders, os, pytest, re
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `jinja2-3.1.6/tests/test_utils.py` (PYTHON) | Magnitude: 128.64 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 134), Structural Keywords (return/def/void/export) (structural_boundaries: 102), Defensive Checks (assert/try/guards) (safety: 50), State Mutation (state_mutation: 41)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `jinja2-3.1.6/tests/test_regression.py` (PYTHON) | Magnitude: 301.6 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 403), Structural Keywords (return/def/void/export) (structural_boundaries: 169), Variable Declarations (core_var_decl: 99), snake_case Names (design_snake_case: 99)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `jinja2-3.1.6/tests/test_pickle.py` (PYTHON) | Magnitude: 3.68 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Space Indentation (indent_spaces: 2), Serialization & Parsing (JSON etc.) (serialization_parsing: 2), Calls & Signatures With Arguments (args: 1)
- `jinja2-3.1.6/tests/test_loader.py` (PYTHON) | Magnitude: 283.86 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 295), Structural Keywords (return/def/void/export) (structural_boundaries: 150), State Mutation (state_mutation: 102), Variable Declarations (core_var_decl: 94)
- `jinja2-3.1.6/tests/test_compile.py` (PYTHON) | Magnitude: 133.22 | Delta: **0.124** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Variable Declarations (core_var_decl: 41), snake_case Names (design_snake_case: 41), State Mutation (state_mutation: 36)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `jinja2-3.1.6/src/jinja2/__init__.py` (PYTHON) | Magnitude: 16.64 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 93), Imports & Includes (import: 31), State Mutation (state_mutation: 1), Documentation Blocks (doc: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `jinja2-3.1.6/src/jinja2/compiler.py` (PYTHON) | Magnitude: 1581.8 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1405), Branches & Conditionals (branch: 277), Structural Keywords (return/def/void/export) (structural_boundaries: 237), State Mutation (state_mutation: 216)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `jinja2-3.1.6/src/jinja2/sandbox.py` (PYTHON) | Magnitude: 211.32 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 215), Structural Keywords (return/def/void/export) (structural_boundaries: 90), Branches & Conditionals (branch: 36), State Mutation (state_mutation: 27)
- `jinja2-3.1.6/src/jinja2/idtracking.py` (PYTHON) | Magnitude: 342.98 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 214), Structural Keywords (return/def/void/export) (structural_boundaries: 71), State Mutation (state_mutation: 50), Branches & Conditionals (branch: 47)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `jinja2-3.1.6/src/jinja2/environment.py` -> **Severity: 13.848** (Bridge: 0.1385 * Flux: 99.9985%)
- `jinja2-3.1.6/src/jinja2/compiler.py` -> **Severity: 3.371** (Bridge: 0.0337 * Flux: 99.9988%)
- `jinja2-3.1.6/src/jinja2/defaults.py` -> **Severity: 3.15** (Bridge: 0.0315 * Flux: 99.9994%)
- `jinja2-3.1.6/src/jinja2/utils.py` -> **Severity: 2.848** (Bridge: 0.0285 * Flux: 100.0%)
- `jinja2-3.1.6/src/jinja2/nodes.py` -> **Severity: 2.224** (Bridge: 0.0222 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `jinja2-3.1.6/src/jinja2/environment.py` -> **Severity: 37.307** (Embedded: 0.565 * Error Risk: 66.0282%)
- `jinja2-3.1.6/src/jinja2/utils.py` -> **Severity: 32.992** (Embedded: 0.4395 * Error Risk: 75.075%)
- `jinja2-3.1.6/src/jinja2/runtime.py` -> **Severity: 31.363** (Embedded: 0.4109 * Error Risk: 76.3233%)
- `jinja2-3.1.6/src/jinja2/exceptions.py` -> **Severity: 30.959** (Embedded: 0.4276 * Error Risk: 72.4063%)
- `jinja2-3.1.6/src/jinja2/nodes.py` -> **Severity: 29.279** (Embedded: 0.4163 * Error Risk: 70.3279%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `jinja2-3.1.6/src/jinja2/environment.py` -> **Severity: 9688.657** (Blast Radius: 137.579 * Doc Risk: 70.4225%)
- `jinja2-3.1.6/src/jinja2/runtime.py` -> **Severity: 7788.824** (Blast Radius: 126.056 * Doc Risk: 61.7886%)
- `jinja2-3.1.6/src/jinja2/exceptions.py` -> **Severity: 7733.2** (Blast Radius: 77.332 * Doc Risk: 100.0%)
- `jinja2-3.1.6/src/jinja2/nodes.py` -> **Severity: 6093.447** (Blast Radius: 68.797 * Doc Risk: 88.5714%)
- `jinja2-3.1.6/src/jinja2/utils.py` -> **Severity: 4971.887** (Blast Radius: 120.053 * Doc Risk: 41.4141%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 136 literal sites + 4 sites through wrappers = 140

- `_unsafe_dir` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `jinja2-3.1.6/src/jinja2/bccache.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 4420 call pairs -- scoped 59.3%, unique 0.0%, ambiguous 5.3%, external 35.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 4420 | 59.3% | 0.0% | 5.3% | 35.4% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 47 source files by call graph, 0 headers by include count, 18 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `jinja2-3.1.6/src/jinja2/environment.py` | 31 (+4 possible) | 612 | 636 |
| `jinja2-3.1.6/src/jinja2/utils.py` | 17 (+1 possible) | 68 | 79 |
| `jinja2-3.1.6/src/jinja2/nodes.py` | 13 (+1 possible) | 27 | 61 |
| `jinja2-3.1.6/src/jinja2/loaders.py` | 12 | 73 | 16 |
| `jinja2-3.1.6/src/jinja2/runtime.py` | 10 (+2 possible) | 20 | 37 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 20 | 20 | 0 |
| markupsafe | 14 | 14 | 0 |
| typing_extensions | 14 | 14 | 0 |
| trio | 2 | 2 | 0 |
| _string | 1 | 1 | 0 |
| pallets_sphinx_themes | 1 | 1 | 0 |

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
