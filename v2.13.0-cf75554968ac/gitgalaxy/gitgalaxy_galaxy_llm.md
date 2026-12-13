# ARCHITECTURAL_BRIEF: gitgalaxy
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/squid-protocol/gitgalaxy.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 927 analyzed artifact(s), 110426 LOC.
- **Load-bearing artifact:** `docs/wiki/index.md` -- 219 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `docs/wiki/agents/index.md` -- pulls in 118 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `gitgalaxy/core/detector.py` at magnitude 8766.14 (structural weight, not risk).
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
| Total Artifacts | 1748 |
| Analyzed Artifacts (Scanned) | 927 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 821 |
| Total LOC | 110426 |
| Volatility Index | 0.002 |
| % Scanned of codebase = | 53.0% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7133 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3779 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 8.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.3093 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 77 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| MARKDOWN | 435 | 0 | 46.9% |
| PYTHON | 432 | 101374 | 46.6% |
| YAML | 34 | 2000 | 3.7% |
| JAVASCRIPT | 11 | 3056 | 1.2% |
| HTML | 6 | 3465 | 0.6% |
| PLAINTEXT | 4 | 0 | 0.4% |
| SHELL | 2 | 82 | 0.2% |
| CSS | 2 | 449 | 0.2% |
| XML | 1 | 0 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 927 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 53%, Large Core Modules (2) 21%, Declarative / Non-Code 8%, Large Core Modules (3) 6%, Many-Argument Workhorses Files 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 488 | 52.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 439 | 47.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 821*

**Composition by Extension & Reason:**
- `.snap`: 373x Excluded (Unsupported Extension: '.snap'), 218x Unsupported Format (.snap)
- `.png`: 59x Excluded (Explicitly Denied Extension: '.png')
- `.json`: 53x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 34x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 334 LOC), 1x Excluded (Machine-Generated Source Code Signature: 183 LOC)
- `.cpy`: 21x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.gif`: 17x Excluded (Explicitly Denied Extension: '.gif')
- `no_extension`: 12x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cbl`: 10x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 593 LOC), 1x Excluded (Saturation: Line 22 exceeds 500 chars), 1x Excluded (Machine-Generated Source Code Signature: 469 LOC)
- `.pli`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yaml`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.svg`: 1x Excluded (Static Asset Blob without Intent: 1096 LOC), 1x Excluded (Static Asset Blob without Intent: 1368 LOC)
- `.jcl`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.csv`: 1x Excluded (Massive Static Asset Blob: 8357 LOC)
- `.jsonl`: 1x Excluded (Saturation: Line 1 exceeds 500 chars)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 98.6 | 17.3 | 9.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 95.3 | 51.5 | 51.4 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 9.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 5.9 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 59.0 | 8.8 | 7.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.8 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 18.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 7.2 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 88.1 | 4.8 | 0.3 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 79.2 | 11.8 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 34.2 | 23.7 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 1.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1693 | 302 | 5 | `gitgalaxy/recorders/record_keeper.py` |
| cleanup | 503 | 116 | 1 | `tests/core_engine/test_galaxyscope.py` |
| guards | 10284 | 392 | 32 | `tests/core_engine/test_detector.py` |
| danger | 2668 | 384 | 7 | `gitgalaxy/galaxyscope.py` |
| concurrency | 140 | 52 | 0 | `site/tools/poster.js` |
| connectivity | 4332 | 393 | 17 | `tests/core_engine/test_detector.py` |
| io | 1225 | 168 | 4 | `gitgalaxy/security/manifest_parser.py` |
| crypto | 8 | 7 | 0 | `tests/core_engine/test_licensing.py` |
| ipc | 135 | 37 | 0 | `gitgalaxy/galaxyscope.py` |
| time | 168 | 43 | 0 | `gitgalaxy/galaxyscope.py` |
| serialization | 210 | 94 | 1 | `gitgalaxy/recorders/record_keeper.py` |
| regex | 4423 | 194 | 14 | `gitgalaxy/core/detector.py` |
| events | 443 | 48 | 0 | `gitgalaxy/galaxyscope.py` |
| tests | 5200 | 241 | 22 | `tests/core_engine/test_galaxyscope.py` |
| docs | 3347 | 404 | 11 | `tests/core_engine/test_detector.py` |
| debt | 2105 | 248 | 9 | `tests/tools/tree_sitter_accuracy_audit.py` |
| mutation | 43373 | 401 | 121 | `gitgalaxy/core/detector.py` |
| dead_code | 3417 | 246 | 15 | `tests/core_engine/test_detector.py` |
| credential | 190 | 69 | 0 | `gitgalaxy/standards/language_standards/languages/apex.py` |
| threat | 11 | 5 | 0 | `tests/cobol_mainframe/test_cobol_etl_unpacker.py` |
| ml_ai | 72 | 3 | 0 | `docs/wiki/museum-of-code/alphafold_teardown.html` |
| ui | 378 | 13 | 0 | `docs/wiki/museum-of-code/alphafold_teardown.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `gitgalaxy/security/manifest_parser.py` (Hits: 50)
- `tests/security_auditing/test_api_network_map.py` (Hits: 50)
- `tests/tools_recorders/test_sbom_generator.py` (Hits: 49)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.md** (`docs/wiki/index.md`) — 219 inbound connections
2. **__init__.py** (`gitgalaxy/standards/language_standards/__init__.py`) — 162 inbound connections
3. **_strict_harness.py** (`tests/extraction/languages/_strict_harness.py`) — 69 inbound connections
4. **_shared_patterns.py** (`gitgalaxy/standards/language_standards/_shared_patterns.py`) — 64 inbound connections
5. **detector.py** (`gitgalaxy/core/detector.py`) — 55 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.md** (`docs/wiki/agents/index.md`) — 118 outbound dependencies
2. **index.md** (`docs/wiki/index.md`) — 107 outbound dependencies
3. **galaxyscope.py** (`gitgalaxy/galaxyscope.py`) — 58 outbound dependencies
4. **index.md** (`docs/wiki/LLM-reports/index.md`) — 57 outbound dependencies
5. **README.md** (`docs/language_status/README.md`) — 25 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_slice_by_braces` **(Many-Argument Workhorses)** (@ `gitgalaxy/core/detector.py`) -> Impact: **970.6** | LOC: 1315
- `record_mission` **(Many-Argument Workhorses)** (@ `gitgalaxy/recorders/record_keeper.py`) -> Impact: **724.5** | LOC: 1812
- `_build_markdown` **(Many-Argument Workhorses)** (@ `gitgalaxy/recorders/llm_recorder.py`) -> Impact: **613.8** | LOC: 1110
- `splice` **(Many-Argument Workhorses)** (@ `gitgalaxy/core/detector.py`) -> Impact: **406.4** | LOC: 830
- `inspect` **(Many-Argument Workhorses)** (@ `gitgalaxy/standards/language_lens.py`) -> Impact: **364.4** | LOC: 447
- `generate_report` **(Many-Argument Workhorses)** (@ `gitgalaxy/recorders/audit_recorder.py`) -> Impact: **316.6** | LOC: 562
- `_calculate_block_metrics` **(Many-Argument Workhorses)** (@ `gitgalaxy/core/detector.py`) -> Impact: **284.8** | LOC: 431
- `execute_pipeline` **(Many-Argument Workhorses)** (@ `gitgalaxy/galaxyscope.py`) -> Impact: **247.1** | LOC: 647
  * *Intent:* """ Executes the synthesis protocol with a multi-recorder exit strategy. PIPELINE ONBOARDING (Execution Flow): The method enforces a strict chronologi...
- `calculate_risk_vector` **(Many-Argument Workhorses)** (@ `gitgalaxy/metrics/signal_processor.py`) -> Impact: **229.1** | LOC: 647
- `measure` **(Many-Argument Workhorses)** (@ `tests/tools/tree_sitter_accuracy_audit.py`) -> Impact: **217.8** | LOC: 477
  * *Intent:* """Runs the full pinned-corpus scan + tree-sitter diff, returns the metrics dict."""

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `gitgalaxy/core` | 17 | 15987.32 | 38.34% | 8.58% |
| `tests/extraction/languages` | 115 | 11567.26 | 8.55% | 0.0% |
| `tests/core_engine` | 50 | 8343.56 | 13.91% | 0.0% |
| `gitgalaxy/recorders` | 8 | 5687.44 | 52.15% | 2.62% |
| `gitgalaxy/metrics` | 8 | 3437.44 | 39.03% | 9.95% |
| `gitgalaxy` | 6 | 3309.8 | 33.22% | 0.0% |
| `gitgalaxy/standards` | 9 | 2012.36 | 11.0% | 5.45% |
| `tests/security_auditing` | 15 | 1874.62 | 10.56% | 0.0% |
| `site/js/core` | 5 | 1730.48 | 55.55% | 14.74% |
| `site` | 3 | 1618.18 | 59.07% | 26.41% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `gitgalaxy/standards/language_standards/_shared_patterns.py` -> **100.0%** Exposure
- `gitgalaxy/standards/language_standards/languages/groovy.py` -> **100.0%** Exposure
- `gitgalaxy/standards/language_standards/languages/swift.py` -> **100.0%** Exposure
- `gitgalaxy/standards/language_standards/languages/typescript.py` -> **100.0%** Exposure
- `gitgalaxy/standards/language_standards/languages/zig.py` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `gitgalaxy/cobol_refractor_controller.py` -> **100.0%** Exposure
- `gitgalaxy/cobol_to_java_controller.py` -> **100.0%** Exposure
- `gitgalaxy/core/detector.py` -> **100.0%** Exposure
- `gitgalaxy/core/graph_engine.py` -> **100.0%** Exposure
- `gitgalaxy/core/guidestar_lens.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/core_engine/test_detector.py` -> **177** Orphaned Functions | **2** Duplicates
- `tests/core_engine/test_signal_processor.py` -> **81** Orphaned Functions | **0** Duplicates
- `tests/core_engine/test_galaxyscope.py` -> **67** Orphaned Functions | **0** Duplicates
- `tests/core_engine/test_prism.py` -> **52** Orphaned Functions | **0** Duplicates
- `tests/security_auditing/test_network_risk_sensor.py` -> **43** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `tests/core_engine/test_galaxyscope.py` -> **100.0%** Exposure
- `tests/security_auditing/test_pii_leak_hunter.py` -> **100.0%** Exposure
- `tests/security_auditing/test_vault_sentinel.py` -> **99.9257%** Exposure
- `tests/core_engine/test_aperture.py` -> **99.5305%** Exposure
- `tests/extraction/languages/test_solidity_strict.py` -> **99.3723%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `2899` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `gitgalaxy/core/detector.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.34)
- **Top Global Matches:** file_cluster_8: 8.34, file_cluster_6: 16.073, file_cluster_3: 22.879
- **Magnitude:** 8766.14 | **LOC:** 9184 | **CtrlFlow:** 34.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **55** in-repo importer(s); it depends on **15**; blast radius 8.289; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.2%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (79.2%)
- **Documentation Coverage:** 21.2264% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_slice_by_braces` **(Many-Argument Workhorses)** (Impact: 970.6)
  * `splice` **(Many-Argument Workhorses)** (Impact: 406.4)
  * `_calculate_block_metrics` **(Many-Argument Workhorses)** (Impact: 284.8)
  * `_slice_by_keywords` **(Many-Argument Workhorses)** (Impact: 196.0)
  * `_build_brace_safe_stream` **(Many-Argument Workhorses)** (Impact: 148.4)
    * *Intent:* """ Shields string/char literals and (for C-family languages) dead #if/#else macro branches so a bra...
**Contextual Mitigations & Amplifications:**
* *Sec High Risk Execution:* 1 instances
* *Amplified Cascading Flux:* 1401 instances
* *State Mutation (weighted view):* 4450
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1174`, Structural Keywords (return/def/void/export) `structural_boundaries: 528`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 102`, State Mutation `state_mutation: 1648`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 23`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 86`, Immutability (const/readonly/final) `immutability_locks: 38`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 8.289
  * `Betweenness (structural):` 0.000707 | `Closeness (structural):` 0.051678
  * `Imports (Out-Degree: 5):` bisect, collections, functools, gitgalaxy.core.network_risk_sensor, gitgalaxy.core.rule_prefilter, gitgalaxy.core.spatial_correlation, gitgalaxy.standards.analysis_lens, gitgalaxy.standards.language_standards...
  * `Imported By (In-Degree: 55):` (Excluded from Brief to save tokens)

### `gitgalaxy/galaxyscope.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.265)
- **Top Global Matches:** file_cluster_8: 10.265, file_cluster_6: 12.44, file_cluster_4: 20.103
- **Magnitude:** 2613.16 | **LOC:** 3622 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **58**; blast radius 0.956; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.5%), Guard Balance (formerly Safety Score) (83.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 20.7317% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `execute_pipeline` **(Many-Argument Workhorses)** (Impact: 247.1)
    * *Intent:* """ Executes the synthesis protocol with a multi-recorder exit strategy. PIPELINE ONBOARDING (Execut...
  * `_process_file_worker` **(Many-Argument Workhorses)** (Impact: 129.9)
    * *Intent:* """Processes a single file path using the worker's cached hardware modules."""
  * `_resolve_dependency_graph` **(Many-Argument Workhorses)** (Impact: 120.1)
    * *Intent:* """ Pass 1.5: Optimized relational token aggregation & Fuzzy Suffix Matching. Defused O(N^2) Bomb us...
  * `_calculate_risk_exposures` **(Many-Argument Workhorses)** (Impact: 103.8)
    * *Intent:* """ Phase 3: Universal Exposure Framework & Signal Processing. Translates raw Structural Signatures ...
  * `main` **(I/O & Config Routines)** (Impact: 82.9)
    * *Intent:* # ============================================================================== # ORCHESTRATOR CORE...
**Contextual Mitigations & Amplifications:**
* *Sec High Risk Execution:* 1 instances
* *Mitigated Danger:* 6 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 456 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Async & Concurrency (weighted view):* 13
* *State Mutation (weighted view):* 1583
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 377`, Structural Keywords (return/def/void/export) `structural_boundaries: 233`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 107`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 671`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 67`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Documentation Blocks `doc: 21`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.956
  * `Betweenness (structural):` 0.000708 | `Closeness (structural):` 0.007282
  * `Imports (Out-Degree: 34):` argparse, collections, concurrent.futures, copy, datetime, functools, gitgalaxy.core.aperture, gitgalaxy.core.detector...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `gitgalaxy/recorders/llm_recorder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.404)
- **Top Global Matches:** file_cluster_6: 9.404, file_cluster_8: 14.013, file_cluster_4: 15.086
- **Magnitude:** 2449.42 | **LOC:** 1991 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **9**; blast radius 1.029; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.4%), Complexity Load (formerly Cognitive Load) (84.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 33.9286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_build_markdown` **(Many-Argument Workhorses)** (Impact: 613.8)
  * `_mainframe_facts_lines` **(Stateful Encapsulated Methods)** (Impact: 85.7)
    * *Intent:* """The Named System Facts section (#3200/#3201/#3246) -- ABSENT unless a file carries them. These ar...
  * `_executive_summary_lines` **(Stateful Encapsulated Methods)** (Impact: 44.5)
  * `_generate_sqlite_graph` **(Many-Argument Workhorses)** (Impact: 42.2)
  * `_idiom_wrapper_lines` **(Stateful Encapsulated Methods)** (Impact: 36.6)
    * *Intent:* """Project-local idiom wrappers (#3313 step 3) -- ABSENT unless one resolved. A literal rule counts ...
**Contextual Mitigations & Amplifications:**
* *Sec High Risk Execution:* 1 instances
* *Amplified Cascading Flux:* 426 instances
* *State Mutation (weighted view):* 1463
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 278`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 58`, State Mutation `state_mutation: 611`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 3`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 14`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.029
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.007459
  * `Imports (Out-Degree: 1):` collections, gitgalaxy.standards, heapq, json, logging, pathlib, sqlite3, statistics...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `gitgalaxy/metrics/signal_processor.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.775)
- **Top Global Matches:** file_cluster_4: 8.775, file_cluster_6: 10.154, file_cluster_12: 13.545
- **Magnitude:** 2072.26 | **LOC:** 2321 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **11**; blast radius 4.312; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (60.8%)
- **Documentation Coverage:** 29.661% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `calculate_risk_vector` **(Many-Argument Workhorses)** (Impact: 229.1)
  * `summarize_galaxy_metrics` **(Many-Argument Workhorses)** (Impact: 161.6)
    * *Intent:* # ========================================================================== # GLOBAL SYNTHESIS & 2-...
  * `_calc_verification` **(Many-Argument Workhorses)** (Impact: 50.3)
  * `generate_forensic_report` **(Many-Argument Workhorses)** (Impact: 48.6)
    * *Intent:* # -------------------------------------------------------------------------- # REPORTING UTILITIES #...
  * `_compute_snapshot_percentiles` **(Stateful Encapsulated Methods)** (Impact: 39.3)
    * *Intent:* """[TIER 2, gitgalaxy#2994] Snapshot percentiles -- the honest 0-100. Ranks each file's 22 Tier-1 su...
**Contextual Mitigations & Amplifications:**
* *Sec High Risk Execution:* 1 instances
* *List:* 1 instances
* *Amplified Cascading Flux:* 331 instances
* *State Mutation (weighted view):* 1157
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 261`, Structural Keywords (return/def/void/export) `structural_boundaries: 141`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 45`, State Mutation `state_mutation: 495`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 28`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 4.312
  * `Betweenness (structural):` 0.000633 | `Closeness (structural):` 0.07772
  * `Imports (Out-Degree: 3):` collections.abc, gitgalaxy.core.spatial_correlation, gitgalaxy.metrics, gitgalaxy.standards, gitgalaxy.standards.fidelity_table, logging, math, os...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `tests/core_engine/test_detector.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.354)
- **Top Global Matches:** file_cluster_15: 7.354, file_cluster_12: 7.593, file_cluster_11: 7.993
- **Magnitude:** 2021.16 | **LOC:** 5456 | **CtrlFlow:** 6.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.416; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (51.3%), Guard Balance (formerly Safety Score) (49.6%), Complexity Load (formerly Cognitive Load) (14.0%), Connectivity (formerly Api Exposure) (12.2%)
- **Documentation Coverage:** 2.6882% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_spatial_mapper_sectorization_and_monolith` **(Defensive Guards)** (Impact: 15.5)
    * *Intent:* """ Proves the engine correctly groups files into sector constellations by their parent directories,...
  * `test_detector_orphan_census_excludes_synthetic_slicer_names` **(I/O & Config Routines)** (Impact: 13.1)
    * *Intent:* """ Regression test for #2547: languages sliced by Mode D (_slice_by_keywords) or Mode E (_slice_by_...
  * `test_visibility_export_list_rules_capture_a_region_of_names` **(Defensive Guards)** (Impact: 9.0)
    * *Intent:* """#2823: the plural half of the same opt-in contract. A language whose export construct names MANY ...
  * `test_closed_literal_capture_is_generated_not_hand_listed` **(Defensive Guards)** (Impact: 7.8)
    * *Intent:* """#2728: the igniter-keyword bucket set is derived from each language's own `func_start`, so it can...
  * `test_cobol_paragraph_entry_using_is_inside_the_args_window_2863` **(I/O & Config Routines)** (Impact: 7.5)
    * *Intent:* """ #2863: a COBOL paragraph declares its parameters in an `ENTRY 'NAME' USING <item>` statement on ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 208 instances
* *State Mutation (weighted view):* 1142
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 174`, Structural Keywords (return/def/void/export) `structural_boundaries: 947`, Calls & Signatures With Arguments `args: 244`, Function Declarations `func_start: 186`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 726`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 10`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 177`
* *Architecture:* Public / Exported Surface `api: 191`, Imports & Includes `import: 126`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 492`, Documentation Blocks `doc: 184`, Test Assertions `test: 194`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.416
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` gitgalaxy.core.detector, gitgalaxy.core.prism, gitgalaxy.core.spatial_correlation, gitgalaxy.core.spatial_mapper, gitgalaxy.standards.gitgalaxy_config, gitgalaxy.standards.language_standards, logging, math...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `gitgalaxy/core/prism.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.497)
- **Top Global Matches:** file_cluster_6: 8.497, file_cluster_4: 13.248, file_cluster_8: 15.171
- **Magnitude:** 1916.7 | **LOC:** 1960 | **CtrlFlow:** 29.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **4**; blast radius 3.295; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.9%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (43.4%)
- **Documentation Coverage:** 21.1538% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_strip_single_line_comments` **(Many-Argument Workhorses)** (Impact: 98.1)
    * *Intent:* """ Single-line comment stripper for the "line_exclusive" family, driven by each language's own real...
  * `_strip_single_line_comments_positional` **(Many-Argument Workhorses)** (Impact: 94.2)
    * *Intent:* """Positional sibling of `_strip_single_line_comments`: same per-line masking and carry-quote discip...
  * `_mask_perl_line_positional` **(Many-Argument Workhorses)** (Impact: 59.8)
  * `_mask_perl_line` **(Many-Argument Workhorses)** (Impact: 59.8)
  * `_strip_positional_comments` **(Many-Argument Workhorses)** (Impact: 57.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 316 instances
* *State Mutation (weighted view):* 1019
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 233`, Structural Keywords (return/def/void/export) `structural_boundaries: 170`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, State Mutation `state_mutation: 387`, FIXME / HACK Markers `fragile_debt: 6`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 41`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.295
  * `Betweenness (structural):` 2.1e-05 | `Closeness (structural):` 0.023532
  * `Imports (Out-Degree: 1):` gitgalaxy.standards.language_standards, logging, re, typing
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `gitgalaxy/recorders/record_keeper.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.876)
- **Top Global Matches:** file_cluster_8: 7.876, file_cluster_6: 14.906, file_cluster_4: 23.377
- **Magnitude:** 1617.82 | **LOC:** 2249 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **8**; blast radius 3.655; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.7%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `record_mission` **(Many-Argument Workhorses)** (Impact: 724.5)
  * `_classify_file_archetype` **(Many-Argument Workhorses)** (Impact: 44.6)
    * *Intent:* """Nearest-centroid file archetype from the assembled metrics, mirroring the offline apply_file_clus...
  * `_prep_file_brain` **(Stateful Encapsulated Methods)** (Impact: 33.3)
    * *Intent:* """#ENGINE-PARITY: cache the self-describing FILE archetype brain contract. The engine builds the fi...
  * `_insert_per_file_child` **(Many-Argument Workhorses)** (Impact: 20.8)
  * `_file_feature_kind` **(Stateful Encapsulated Methods)** (Impact: 12.0)
    * *Intent:* """Which value source feeds this FEATURE_NAME, or None if the engine has none."""
**Contextual Mitigations & Amplifications:**
* *Sec Db Hooks:* 1 instances
* *Ai Guardrails:* 1 instances
* *Amplified Cascading Flux:* 213 instances
* *State Mutation (weighted view):* 725
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 188`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 299`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 10`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.655
  * `Betweenness (structural):` 8e-06 | `Closeness (structural):` 0.01487
  * `Imports (Out-Degree: 1):` gitgalaxy.standards.analysis_lens, json, logging, math, pathlib, sqlite3, statistics, typing
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `gitgalaxy/standards/language_lens.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.078)
- **Top Global Matches:** file_cluster_8: 9.078, file_cluster_6: 13.72, file_cluster_4: 21.864
- **Magnitude:** 1600.04 | **LOC:** 1496 | **CtrlFlow:** 32.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **9**; blast radius 1.361; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.6%)
- **Documentation Coverage:** 31.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inspect` **(Many-Argument Workhorses)** (Impact: 364.4)
  * `_tier_4_heuristic_discovery` **(Many-Argument Workhorses)** (Impact: 131.5)
    * *Intent:* # ========================================================================= # THE TIER 4 HEURISTIC D...
  * `_evaluate_ecosystem_gravity` **(Many-Argument Workhorses)** (Impact: 85.6)
  * `_tier_3_lexical_scan` **(Many-Argument Workhorses)** (Impact: 58.7)
  * `_find_balanced_end` **(Many-Argument Workhorses)** (Impact: 28.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 228 instances
* *State Mutation (weighted view):* 718
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 229`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, State Mutation `state_mutation: 262`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 6`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 18`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.361
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.01134
  * `Imports (Out-Degree: 2):` contextlib, gitgalaxy.standards.gitgalaxy_config, gitgalaxy.standards.language_standards, logging, math, pathlib, re, time...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `site/index.html` (HTML | Tier 1)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.176)
- **Top Global Matches:** file_cluster_6: 9.176, file_cluster_8: 12.349, file_cluster_4: 15.55
- **Magnitude:** 1444.12 | **LOC:** 1766 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.416; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.3%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `updateHUD` **(Many-Argument Workhorses)** (Impact: 145.0)
  * `copyHUDData` **(I/O & Config Routines)** (Impact: 77.0)
  * `updateLegend` **(Defensive Guards)** (Impact: 60.5)
  * `updateConstellationHUD` **(Many-Argument Workhorses)** (Impact: 48.4)
  * `updateSingularityHUD` **(Compute Cores)** (Impact: 45.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 212 instances
* *Async & Concurrency (weighted view):* 47
* *State Mutation (weighted view):* 726
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 190`, Structural Keywords (return/def/void/export) `structural_boundaries: 230`, Calls & Signatures With Arguments `args: 128`, Function Declarations `func_start: 38`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 19`, State Mutation `state_mutation: 302`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 63`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.416
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` colors.js, poster.js, styles.css, tween.umd.js, 7f9d03714fb4d30ac0cc541eabd2b415.min.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `gitgalaxy/core/mainframe_boundary.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 11.211)
- **Top Global Matches:** file_cluster_6: 11.211, file_cluster_8: 15.197, file_cluster_4: 16.43
- **Magnitude:** 1435.04 | **LOC:** 1300 | **CtrlFlow:** 34.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **3**; blast radius 1.76; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (92.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (54.5%)
- **Documentation Coverage:** 6.4516% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_pli_item_attributes` **(Compute Cores)** (Impact: 62.9)
    * *Intent:* """The record_data fields of one item from its attribute tokens, or None when the declaration is not...
  * `_cobol_calls` **(Stateful Encapsulated Methods)** (Impact: 59.8)
    * *Intent:* """Every COBOL invocation site: `CALL`, and CICS `LINK`/`XCTL PROGRAM(...)`."""
  * `_cobol_records` **(Stateful Encapsulated Methods)** (Impact: 52.6)
    * *Intent:* """The DATA DIVISION item tree and FD record layouts of one COBOL file (#3246). Each entry is a flat...
  * `_pli_items` **(Stateful Encapsulated Methods)** (Impact: 33.6)
    * *Intent:* """Split one DECLARE body into (offset, level, name, dims, attribute tokens) items. A factored decla...
  * `_pli_records` **(Stateful Encapsulated Methods)** (Impact: 27.5)
    * *Intent:* """The DECLAREd data items of one PL/I file as a record tree (#3250). Same flat, source-ordered shap...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 282 instances
* *State Mutation (weighted view):* 899
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 220`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 46`, State Mutation `state_mutation: 335`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 26`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.76
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.026767
  * `Imports (Out-Degree: 0):` bisect, re, typing
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `tests/core_engine/test_galaxyscope.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.042)
- **Top Global Matches:** file_cluster_12: 7.042, file_cluster_7: 8.962, file_cluster_5: 9.653
- **Magnitude:** 1111.82 | **LOC:** 2953 | **CtrlFlow:** 3.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 0.416; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Guard Balance (formerly Safety Score) (58.4%), Complexity Load (formerly Cognitive Load) (23.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.1%)
- **Documentation Coverage:** 9.8684% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_recorder_exception_survivability` **(Many-Argument Workhorses)** (Impact: 16.3)
    * *Intent:* # ============================================================================== # TEST 23: RECORDER...
  * `test_phase_10_manifest_paths_includes_all_supported_ecosystems` **(Many-Argument Workhorses)** (Impact: 13.4)
    * *Intent:* # ============================================================================== # TEST 33: MANIFEST...
  * `test_cicd_policy_enforcement_gates` **(Many-Argument Workhorses)** (Impact: 12.4)
    * *Intent:* # ============================================================================== # TEST 2: THE CI/CD...
  * `test_synthetic_node_generation` **(Many-Argument Workhorses)** (Impact: 11.2)
    * *Intent:* # ============================================================================== # TEST 17: SYNTHETI...
  * `test_contextual_baseline_fix_tier3_external_entry_points` **(I/O & Config Routines)** (Impact: 10.6)
    * *Intent:* # ============================================================================== # TEST 17d: #2904 -...
**Contextual Mitigations & Amplifications:**
* *Sec Hardcoded Secrets:* 1 instances
* *Amplified Cascading Flux:* 71 instances
* *State Mutation (weighted view):* 619
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 282`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 58`, State Mutation `state_mutation: 477`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 67`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 73`, Imports & Includes `import: 82`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 70`, Test Assertions `test: 426`, Resource Cleanup (close/free/dispose) `cleanup: 55`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.416
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` concurrent.futures, gitgalaxy.core.aperture, gitgalaxy.core.detector, gitgalaxy.core.spatial_correlation, gitgalaxy.galaxyscope, gitgalaxy.metrics.signal_processor, gitgalaxy.recorders.record_keeper, gitgalaxy.standards...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `gitgalaxy/core/graph_engine.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.93)
- **Top Global Matches:** file_cluster_4: 9.93, file_cluster_5: 10.067, file_cluster_12: 10.569
- **Magnitude:** 1089.68 | **LOC:** 783 | **CtrlFlow:** 29.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 1.869; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (95.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (38.5%)
- **Documentation Coverage:** 14.4737% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_louvain_level` **(Many-Argument Workhorses)** (Impact: 50.5)
  * `betweenness_centrality` **(Many-Argument Workhorses)** (Impact: 29.7)
    * *Intent:* """ #3038: exact betweenness centrality, one value per node id: the share of shortest import paths b...
  * `pagerank` **(Many-Argument Workhorses)** (Impact: 27.0)
    * *Intent:* """ Weighted PageRank, one value per node id: the only PageRank the engine runs, in both modes (#302...
  * `_louvain` **(Stateful Encapsulated Methods)** (Impact: 23.8)
  * `reach_counts` **(Many-Argument Workhorses)** (Impact: 23.7)
    * *Intent:* """ #3040: for every node, how many other nodes it reaches (its descendants: the files it depends on...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 233 instances
* *State Mutation (weighted view):* 721
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 131`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 255`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 25`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.869
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.031818
  * `Imports (Out-Degree: 0):` collections, collections.abc, math, operator, random, typing
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `gitgalaxy/security/manifest_parser.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.623)
- **Top Global Matches:** file_cluster_6: 7.623, file_cluster_4: 13.341, file_cluster_8: 14.063
- **Magnitude:** 1015.38 | **LOC:** 748 | **CtrlFlow:** 40.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 1.139; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.7%)
- **Documentation Coverage:** 20.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `slice_manifest` **(Compute Cores)** (Impact: 156.4)
  * `locate_physical_package` **(Many-Argument Workhorses)** (Impact: 121.0)
  * `_parse_pyproject_toml` **(Many-Argument Workhorses)** (Impact: 28.2)
    * *Intent:* """ Audits modern Python manifests (PEP 621 `[project] dependencies` arrays and Poetry's `[tool.poet...
  * `_parse_pip_conf` **(Stateful Encapsulated Methods)** (Impact: 23.2)
    * *Intent:* """ Audits Python configuration files (pip.conf, .pypirc) for Dependency Confusion vulnerabilities c...
  * `build_resolution_map` **(Many-Argument Workhorses)** (Impact: 21.2)
    * *Intent:* """ Accepts a list of exact file paths and builds a localized dependency resolution dictionary, name...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 190 instances
* *State Mutation (weighted view):* 577
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 178`, Structural Keywords (return/def/void/export) `structural_boundaries: 120`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 197`
* *Architecture:* File & Network I/O `io: 50`, Public / Exported Surface `api: 6`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 27`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.139
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.007926
  * `Imports (Out-Degree: 0):` json, logging, os, pathlib, re, typing
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `site/js/core/galaxy-engine.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.099)
- **Top Global Matches:** file_cluster_6: 8.099, file_cluster_8: 12.068, file_cluster_4: 14.602
- **Magnitude:** 913.66 | **LOC:** 1292 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.534; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadSector` **(Defensive Guards)** (Impact: 122.1)
  * `pushAttrs` **(Defensive Guards)** (Impact: 58.1)
    * *Intent:* // 2. Push attributes back into standard 4-float vectors
  * `toggleGlobalWeb` **(Many-Argument Workhorses)** (Impact: 35.1)
  * `setupEvents` **(I/O & Config Routines)** (Impact: 33.4)
  * `showHUD` **(Defensive Guards)** (Impact: 32.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 107 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 30
* *State Mutation (weighted view):* 445
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 137`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 231`
* *Architecture:* Public / Exported Surface `api: 7`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.534
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.001079
  * `Imports (Out-Degree: 2):` phase-6-shaders.js, three, BloomNode.js, tsl, webgpu
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/core_engine/test_signal_processor.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.962)
- **Top Global Matches:** file_cluster_12: 6.962, file_cluster_15: 7.15, file_cluster_16: 8.063
- **Magnitude:** 878.0 | **LOC:** 2140 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.416; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.9%), Complexity Load (formerly Cognitive Load) (20.3%), Connectivity (formerly Api Exposure) (11.3%)
- **Documentation Coverage:** 1.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_synthetic_star` **(Many-Argument Workhorses)** (Impact: 13.3)
    * *Intent:* # ============================================================================== # SYNTHETIC GALAXY ...
  * `test_signal_processor_documentation_acceptance_pins` **(Defensive Guards)** (Impact: 10.1)
    * *Intent:* """The #2908 acceptance table, pinned exactly: the rosetta a/b/c shape (3 public units, 0 documented...
  * `test_signal_processor_unknown_language_gets_no_language_term` **(Defensive Guards)** (Impact: 6.4)
    * *Intent:* # ============================================================================== # TEST 47: TIER 3 L...
  * `test_signal_processor_small_file_scores_on_counts` **(Defensive Guards)** (Impact: 5.6)
    * *Intent:* """ #2655: the old flat 5.0 small-file floor (`loc < 15`) is gone. A file below the evidence-mass fl...
  * `test_systemic_bottlenecks_rank_only_computed_metrics` **(Defensive Guards)** (Impact: 5.6)
    * *Intent:* """ #3027: each bottleneck ranking multiplies one centrality metric by a risk. A file whose metric w...
**Contextual Mitigations & Amplifications:**
* *Suppressions:* 1 instances
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 508
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 297`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 87`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 436`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 81`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 85`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 192`, Documentation Blocks `doc: 84`, Test Assertions `test: 86`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.416
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` gitgalaxy.metrics.signal_processor, gitgalaxy.recorders, gitgalaxy.recorders.record_keeper, gitgalaxy.recorders.sarif_recorder, json, logging, os, pytest...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `gitgalaxy/recorders/audit_recorder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.13)
- **Top Global Matches:** file_cluster_6: 7.13, file_cluster_4: 11.525, file_cluster_8: 15.56
- **Magnitude:** 742.26 | **LOC:** 736 | **CtrlFlow:** 23.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 0.793; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.8%), Guard Balance (formerly Safety Score) (80.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 23.0769% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generate_report` **(Many-Argument Workhorses)** (Impact: 316.6)
  * `_mainframe_facts_block` **(Many-Argument Workhorses)** (Impact: 23.9)
    * *Intent:* """The Named System Facts for one file (#3200/#3201/#3246/#3250), or {} if none. The forensic report...
  * `descale` **(Defensive Guards)** (Impact: 14.1)
    * *Intent:* """Dynamically scales integers back to floats using a fixed-string check."""
  * `format_label` **(Compute Cores)** (Impact: 7.6)
    * *Intent:* """Translates raw dictionary keys into descriptive human-readable labels."""
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Sec High Risk Execution:* 1 instances
* *Amplified Cascading Flux:* 111 instances
* *State Mutation (weighted view):* 357
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 99`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 135`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 6`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.793
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.006346
  * `Imports (Out-Degree: 1):` argparse, gitgalaxy.standards, json, logging, os, pathlib, re, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `docs/wiki/museum-of-code/alphafold_teardown.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.098)
- **Top Global Matches:** file_cluster_8: 10.098, file_cluster_6: 13.264, file_cluster_4: 20.799
- **Magnitude:** 610.36 | **LOC:** 1425 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.416; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (93.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.3%), Debt Markers (formerly Tech Debt) (34.1%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createSortableTable` **(Many-Argument Workhorses)** (Impact: 113.4)
    * *Intent:* // --- 4. TABLE RENDERER ---
  * `render` **(Compute Cores)** (Impact: 63.1)
  * `renderMetric` **(Many-Argument Workhorses)** (Impact: 56.1)
  * `calculateHistogramMeta` **(Many-Argument Workhorses)** (Impact: 48.9)
  * `safeCreateChart` **(Defensive Guards)** (Impact: 16.9)
    * *Intent:* // --- 2. CHART.JS INITIALIZATION & DATA GUARDS ---
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 53 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 166
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 678`, Calls & Signatures With Arguments `args: 602`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 64`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 60`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 6`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 28`, Public / Exported Surface `api: 58`, Async & Concurrency `concurrency: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.416
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` chart.js, cdn.tailwindcss.com
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `site/js/main.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.185)
- **Top Global Matches:** file_cluster_4: 8.185, file_cluster_6: 9.896, file_cluster_10: 13.568
- **Magnitude:** 605.5 | **LOC:** 702 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.416; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.2%)
- **Documentation Coverage:** 37.037% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleThemeChange` **(Compute Cores)** (Impact: 45.0)
  * `init` **(Callbacks & Closures)** (Impact: 40.1)
  * `loadGalaxyFromRAM` **(Many-Argument Workhorses)** (Impact: 34.3)
    * *Intent:* /** * LOAD GALAXY (The Core Engine Injector) */
  * `fetchGalaxyData` **(Defensive Guards)** (Impact: 19.6)
    * *Intent:* /** * FETCH GALAXY DATA (Network vs RAM Routing) */
  * `buildMetricDropdown` **(Compute Cores)** (Impact: 14.5)
    * *Intent:* /** * DYNAMIC UI GENERATOR * Reads the JSON schema to populate the Spectral Analysis dropdown * and ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 85 instances
* *Async & Concurrency (weighted view):* 59
* *State Mutation (weighted view):* 286
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 99`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 116`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* File & Network I/O `io: 2`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.416
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` data-parser.js, galaxy-engine.js, phase-6-shaders.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `gitgalaxy/core/network_risk_sensor.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 12.87)
- **Top Global Matches:** file_cluster_4: 12.87, file_cluster_5: 13.016, file_cluster_6: 14.05
- **Magnitude:** 603.42 | **LOC:** 734 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **11**; blast radius 2.924; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.0%), Complexity Load (formerly Cognitive Load) (37.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.1%)
- **Documentation Coverage:** 11.3636% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_resolve_target` **(Many-Argument Workhorses)** (Impact: 88.1)
  * `_narrow_ambiguous` **(Many-Argument Workhorses)** (Impact: 34.4)
  * `extract_test_coverage_mapping` **(Many-Argument Workhorses)** (Impact: 31.2)
    * *Intent:* """ Maps function calls from test files to their imported production targets. Returns a dictionary m...
  * `_network_metrics` **(Many-Argument Workhorses)** (Impact: 31.1)
  * `_resolve_edges` **(Stateful Encapsulated Methods)** (Impact: 19.9)
    * *Intent:* """ #2992: resolves every file's raw_imports into directed file-to-file edges, keyed (importer, impo...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 96 instances
* *State Mutation (weighted view):* 305
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 89`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, State Mutation `state_mutation: 113`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 19`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.924
  * `Betweenness (structural):` 0.000411 | `Closeness (structural):` 0.04005
  * `Imports (Out-Degree: 5):` collections, gitgalaxy.core.graph_engine, gitgalaxy.core.invocation_resolver, gitgalaxy.core.path_proximity, gitgalaxy.standards.analysis_lens, gitgalaxy.standards.language_standards, logging, math...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `tests/security_auditing/test_network_risk_sensor.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.471)
- **Top Global Matches:** file_cluster_13: 7.471, file_cluster_15: 7.511, file_cluster_16: 7.829
- **Magnitude:** 535.8 | **LOC:** 1016 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.416; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (49.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.1%), Complexity Load (formerly Cognitive Load) (15.8%), Connectivity (formerly Api Exposure) (10.4%)
- **Documentation Coverage:** 3.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_network_ecosystem_roles` **(Defensive Guards)** (Impact: 12.7)
    * *Intent:* # ============================================================================== # TEST 3: ECOSYSTEM...
  * `test_every_graph_metric_is_computed` **(Defensive Guards)** (Impact: 11.2)
    * *Intent:* # ============================================================================== # TEST 5: ZERO-DEPE...
  * `test_network_duplicate_filename_ambiguous_import_skipped` **(Defensive Guards)** (Impact: 9.6)
    * *Intent:* # ============================================================================== # TEST 6: DUPLICATE...
  * `test_network_duplicate_filename_path_qualified_import_resolves` **(Defensive Guards)** (Impact: 9.5)
    * *Intent:* # ============================================================================== # TEST 7: DUPLICATE...
  * `test_network_duplicate_filename_fallback_mode` **(Defensive Guards)** (Impact: 9.3)
    * *Intent:* # ============================================================================== # TEST 8: DUPLICATE...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 69 instances
* *State Mutation (weighted view):* 243
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 74`, Structural Keywords (return/def/void/export) `structural_boundaries: 160`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 50`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 105`, Unreferenced Definitions `unreferenced_by_name: 43`
* *Architecture:* Public / Exported Surface `api: 48`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 92`, Documentation Blocks `doc: 46`, Test Assertions `test: 55`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.416
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` copy, gitgalaxy.core.network_risk_sensor, pathlib, pytest, unittest.mock
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `gitgalaxy/metrics/statistical_auditor.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 12.104)
- **Top Global Matches:** file_cluster_6: 12.104, file_cluster_4: 13.312, file_cluster_5: 16.198
- **Magnitude:** 512.82 | **LOC:** 589 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 0.793; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.9%)
- **Documentation Coverage:** 11.1111% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `audit` **(Many-Argument Workhorses)** (Impact: 144.6)
    * *Intent:* """Executes statistical gating to identify data-dumps and structural outliers."""
  * `__init__` **(Many-Argument Workhorses)** (Impact: 10.7)
  * `_is_dead_code` **(Stateful Encapsulated Methods)** (Impact: 8.0)
    * *Intent:* """Determines if an artifact is predominantly dead code or comments."""
  * `_is_threat` **(Stateful Encapsulated Methods)** (Impact: 7.9)
    * *Intent:* """ Determines if an artifact contains active security threat signatures. Used by the Quarantine Gua...
  * `_is_highly_blended` **(Stateful Encapsulated Methods)** (Impact: 7.6)
    * *Intent:* """Determines if a file is a Polyglot where the primary language is < 80% of the mass."""
**Contextual Mitigations & Amplifications:**
* *Sec High Risk Execution:* 1 instances
* *Amplified Cascading Flux:* 96 instances
* *State Mutation (weighted view):* 318
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 126`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.793
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.006346
  * `Imports (Out-Degree: 1):` gitgalaxy.core.spatial_correlation, logging, os, statistics, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `gitgalaxy/core/rule_prefilter.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 12.424)
- **Top Global Matches:** file_cluster_6: 12.424, file_cluster_8: 13.528, file_cluster_4: 18.736
- **Magnitude:** 475.46 | **LOC:** 634 | **CtrlFlow:** 39.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **4**; blast radius 2.368; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.5%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (61.1%)
- **Documentation Coverage:** 7.8947% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_walk_line_local` **(Many-Argument Workhorses)** (Impact: 62.8)
    * *Intent:* """Whitelist walk proving no node of `seq` can consume or anchor past a line boundary. Raises _NotLi...
  * `_walk_seq` **(Stateful Encapsulated Methods)** (Impact: 47.3)
    * *Intent:* """Collect every candidate requirement in a concatenation sequence. A match of the sequence matches ...
  * `derive_literal_gate` **(Many-Argument Workhorses)** (Impact: 39.3)
  * `derive_line_literals` **(Defensive Guards)** (Impact: 17.5)
    * *Intent:* """The per-line analogue of derive_literal_gate: a one-of literal set such that a line containing no...
  * `_in_set_can_match_nl` **(Stateful Encapsulated Methods)** (Impact: 15.2)
    * *Intent:* """Can this IN character set match '\\n'? Unknown items raise."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 75 instances
* *State Mutation (weighted view):* 227
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 89`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, State Mutation `state_mutation: 77`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 15`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.368
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.036166
  * `Imports (Out-Degree: 0):` re, sre_constants, sre_parse, typing
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `gitgalaxy/cobol_refractor_controller.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.007)
- **Top Global Matches:** file_cluster_6: 8.007, file_cluster_4: 11.727, file_cluster_8: 16.159
- **Magnitude:** 433.2 | **LOC:** 578 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **19**; blast radius 1.114; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.8%), Complexity Load (formerly Cognitive Load) (58.0%)
- **Documentation Coverage:** 42.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_payload` **(Many-Argument Workhorses)** (Impact: 54.9)
  * `main` **(I/O & Config Routines)** (Impact: 43.3)
    * *Intent:* # ============================================================================== # galaxyscope:ignor...
  * `calibrate_ir_medium` **(Many-Argument Workhorses)** (Impact: 17.2)
    * *Intent:* # ============================================================================== # galaxyscope:ignor...
  * `record_dead_code` **(Many-Argument Workhorses)** (Impact: 14.4)
  * `_output_keys` **(Stateful Encapsulated Methods)** (Impact: 9.4)
    * *Intent:* """Each program's name in the clean room's flat output directories and in the IR state: its stem whe...
**Contextual Mitigations & Amplifications:**
* *Sec Db Hooks:* 1 instances
* *Amplified Cascading Flux:* 73 instances
* *Api Near Db Sink:* 2 instances
* *State Mutation (weighted view):* 241
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 95`
* *Architecture:* File & Network I/O `io: 46`, Public / Exported Surface `api: 9`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.114
  * `Betweenness (structural):` 4.1e-05 | `Closeness (structural):` 0.003452
  * `Imports (Out-Degree: 10):` argparse, collections, datetime, gitgalaxy.licensing, gitgalaxy.tools.cobol_to_cobol.cobol_agent_task_forge, gitgalaxy.tools.cobol_to_cobol.cobol_dag_architect, gitgalaxy.tools.cobol_to_cobol.cobol_graveyard_finder, gitgalaxy.tools.cobol_to_cobol.cobol_jcl_auditor...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `site/js/core/metavisualizer.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.787)
- **Top Global Matches:** file_cluster_8: 7.787, file_cluster_6: 14.973, file_cluster_4: 23.291
- **Magnitude:** 423.84 | **LOC:** 611 | **CtrlFlow:** 28.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 0.416; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.6%), Complexity Load (formerly Cognitive Load) (59.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processGalaxyData` **(Compute Cores)** (Impact: 117.4)
    * *Intent:* /** * Parallel Array Resolver (Rule 5.A) */
  * `renderMetric` **(Many-Argument Workhorses)** (Impact: 50.3)
    * *Intent:* /** * Spec-Compliant High-Density Renderer (Rule 4 & 6) */
  * `calculateHistogram` **(Many-Argument Workhorses)** (Impact: 49.6)
    * *Intent:* /** * Histogram Engine with Galactic (Log) Support (Rule 3.A) */
  * `findIdx` **(Compute Cores)** (Impact: 14.4)
  * `getStats` **(Callbacks & Closures)** (Impact: 8.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 47 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 141
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 90`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 47`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.416
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` output.css
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `gitgalaxy/recorders/sbom_recorder.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 10.353)
- **Top Global Matches:** file_cluster_6: 10.353, file_cluster_4: 12.061, file_cluster_5: 16.28
- **Magnitude:** 387.86 | **LOC:** 360 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 0.793; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (54.6%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generate_report` **(Many-Argument Workhorses)** (Impact: 65.3)
  * `_audit_with_cache` **(Many-Argument Workhorses)** (Impact: 43.0)
    * *Intent:* """ CACHED mode: every candidate file is hashed; verdicts are reused on hash hits and freshly comput...
  * `_audit_capped_sample` **(Stateful Encapsulated Methods)** (Impact: 17.2)
    * *Intent:* """ LEGACY mode (no cache configured): per-directory capped sampling (#254). Coverage is honestly di...
  * `_iter_candidate_files` **(Stateful Encapsulated Methods)** (Impact: 9.9)
    * *Intent:* """ Yields every auditable code file in the package in RISK-PRIORITY order: entry-point-named files ...
  * `_scan_single_file` **(Stateful Encapsulated Methods)** (Impact: 7.9)
    * *Intent:* """Runs the security lens + language detector on one file. Returns (is_spoof, notes) or None if the ...
**Contextual Mitigations & Amplifications:**
* *Sec High Risk Execution:* 1 instances
* *Amplified Cascading Flux:* 71 instances
* *State Mutation (weighted view):* 229
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 87`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 2`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.793
  * `Betweenness (structural):` 2e-05 | `Closeness (structural):` 0.006895
  * `Imports (Out-Degree: 4):` datetime, gitgalaxy.security.manifest_parser, gitgalaxy.security.security_lens, gitgalaxy.standards.gitgalaxy_config, gitgalaxy.standards.language_lens, gitgalaxy.standards.language_standards, json, logging...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `gitgalaxy/security/dependency_audit_cache.py` (PYTHON) | Magnitude: 51.58 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 57), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Calls & Signatures With Arguments (args: 8), Function Declarations (func_start: 7)
- `tests/core_engine/test_uef_length_invariance.py` (PYTHON) | Magnitude: 120.72 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 180), Structural Keywords (return/def/void/export) (structural_boundaries: 41), Variable Declarations (core_var_decl: 26), State Mutation (state_mutation: 25)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `site/tools/perf_monitor.js` (JAVASCRIPT) | Magnitude: 0.16 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 159), State Mutation (state_mutation: 39), Variable Declarations (core_var_decl: 27), Branches & Conditionals (branch: 25)
- `tests/extraction/languages/test_livecode_strict.py` (PYTHON) | Magnitude: 265.8 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 294), Structural Keywords (return/def/void/export) (structural_boundaries: 143), Defensive Checks (assert/try/guards) (safety: 93), Variable Declarations (core_var_decl: 84)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tests/extraction/languages/test_groovy_strict.py` (PYTHON) | Magnitude: 237.28 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 328), Structural Keywords (return/def/void/export) (structural_boundaries: 154), Variable Declarations (core_var_decl: 129), snake_case Names (design_snake_case: 125)
- `tests/extraction/languages/test_matlab_strict.py` (PYTHON) | Magnitude: 233.7 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 325), Structural Keywords (return/def/void/export) (structural_boundaries: 200), Defensive Checks (assert/try/guards) (safety: 136), Variable Declarations (core_var_decl: 111)
- `tests/extraction/languages/test_cpp_strict.py` (PYTHON) | Magnitude: 180.74 | Delta: **0.142** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 336), Structural Keywords (return/def/void/export) (structural_boundaries: 218), Defensive Checks (assert/try/guards) (safety: 180), Variable Declarations (core_var_decl: 102)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `gitgalaxy/standards/language_standards/languages/tcl.py` (PYTHON) | Magnitude: 17.32 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 111), Regex & String Matching (regex_execution: 38), FIXME / HACK Markers (fragile_debt: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 5)
- `tests/extraction/languages/test_cobol_strict.py` (PYTHON) | Magnitude: 173.7 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 392), Structural Keywords (return/def/void/export) (structural_boundaries: 150), Defensive Checks (assert/try/guards) (safety: 115), Variable Declarations (core_var_decl: 89)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/core_engine/test_naming_convention_signatures.py` (PYTHON) | Magnitude: 101.42 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 52), Variable Declarations (core_var_decl: 42), snake_case Names (design_snake_case: 30)
- `tests/security_auditing/test_dependency_audit_cache.py` (PYTHON) | Magnitude: 166.08 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 175), State Mutation (state_mutation: 74), Variable Declarations (core_var_decl: 64), snake_case Names (design_snake_case: 64)
- `tests/security_auditing/test_network_risk_sensor.py` (PYTHON) | Magnitude: 535.8 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 482), Structural Keywords (return/def/void/export) (structural_boundaries: 160), Variable Declarations (core_var_decl: 121), State Mutation (state_mutation: 105)
- `tests/security_auditing/test_statistical_auditor.py` (PYTHON) | Magnitude: 91.96 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 186), Structural Keywords (return/def/void/export) (structural_boundaries: 54), Defensive Checks (assert/try/guards) (safety: 32), Variable Declarations (core_var_decl: 29)
- `tests/extraction/languages/test_cleanup_contract_2888.py` (PYTHON) | Magnitude: 33.02 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 120), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Calls & Signatures With Arguments (args: 9), Variable Declarations (core_var_decl: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `tests/extraction/languages/test_shared_patterns_strict.py` (PYTHON) | Magnitude: 17.22 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 39), Defensive Checks (assert/try/guards) (safety: 31), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `tests/cobol_mainframe/test_cobol_schema_forge.py` (PYTHON) | Magnitude: 21.54 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Defensive Checks (assert/try/guards) (safety: 19), Variable Declarations (core_var_decl: 9)
- `tests/cobol_mainframe/test_cobol_dag_architect.py` (PYTHON) | Magnitude: 52.44 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 145), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Variable Declarations (core_var_decl: 30), snake_case Names (design_snake_case: 30)
- `tests/core_engine/test_aperture.py` (PYTHON) | Magnitude: 183.78 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 279), Structural Keywords (return/def/void/export) (structural_boundaries: 132), Variable Declarations (core_var_decl: 111), snake_case Names (design_snake_case: 109)
- `tests/extraction/languages/test_structure_contract_2856.py` (PYTHON) | Magnitude: 37.64 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Variable Declarations (core_var_decl: 9), State Mutation (state_mutation: 8)
- `gitgalaxy/tools/cobol_to_java/cobol_to_java_names.py` (PYTHON) | Magnitude: 0.05 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Branches & Conditionals (branch: 7), Variable Declarations (core_var_decl: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `tests/cobol_mainframe/test_refraction_differential.py` (PYTHON) | Magnitude: 168.86 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 156), Structural Keywords (return/def/void/export) (structural_boundaries: 86), Variable Declarations (core_var_decl: 57), snake_case Names (design_snake_case: 53)
- `tests/tools_recorders/test_record_data.py` (PYTHON) | Magnitude: 83.68 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 174), Structural Keywords (return/def/void/export) (structural_boundaries: 31), State Mutation (state_mutation: 25), Variable Declarations (core_var_decl: 23)
- `tests/core_engine/test_per_package_dependencies.py` (PYTHON) | Magnitude: 63.62 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 46), State Mutation (state_mutation: 23), Variable Declarations (core_var_decl: 22)
- `tests/core_engine/test_export_visibility_contract_2904.py` (PYTHON) | Magnitude: 23.6 | Delta: **0.127** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Branches & Conditionals (branch: 5), Calls & Signatures With Arguments (args: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `.github/workflows/codeql.yml` (YAML) | Magnitude: 17.78 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 4), Imports & Includes (import: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/core_engine/test_no_networkx_runtime.py` (PYTHON) | Magnitude: 6.3 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Imports & Includes (import: 4), State Mutation (state_mutation: 3), Variable Declarations (core_var_decl: 3)
- `tests/cobol_mainframe/test_cobol_compiler_forge.py` (PYTHON) | Magnitude: 23.06 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 17), Defensive Checks (assert/try/guards) (safety: 15)
- `tests/extraction/languages/test_state_mutation_contract_2765.py` (PYTHON) | Magnitude: 39.84 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 388), Variable Declarations (core_var_decl: 62), snake_case Names (design_snake_case: 49), Short Names (design_short_vars: 25)
- `tests/cobol_mainframe/test_cobol_jcl_auditor.py` (PYTHON) | Magnitude: 24.5 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Variable Declarations (core_var_decl: 23), Defensive Checks (assert/try/guards) (safety: 19)
- `gitgalaxy/standards/language_standards/languages/solidity.py` (PYTHON) | Magnitude: 17.32 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 111), Regex & String Matching (regex_execution: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 5), FIXME / HACK Markers (fragile_debt: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `gitgalaxy/core/graph_engine.py` (PYTHON) | Magnitude: 1089.68 | Delta: **0.137** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 440), State Mutation (state_mutation: 255), Variable Declarations (core_var_decl: 162), snake_case Names (design_snake_case: 161)
- `gitgalaxy/core/network_risk_sensor.py` (PYTHON) | Magnitude: 603.42 | Delta: **0.146** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 356), State Mutation (state_mutation: 113), Variable Declarations (core_var_decl: 99), snake_case Names (design_snake_case: 95)
- `gitgalaxy/core/state_rehydrator.py` (PYTHON) | Magnitude: 274.68 | Delta: **0.236** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 271), Branches & Conditionals (branch: 46), State Mutation (state_mutation: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 34)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `tests/extraction/languages/test_m4.py` (PYTHON) | Magnitude: 24.58 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 43), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Test Assertions (test: 13), Calls & Signatures With Arguments (args: 6)
- `gitgalaxy/tools/cobol_to_cobol/cobol_agent_task_forge.py` (PYTHON) | Magnitude: 0.1 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), State Mutation (state_mutation: 19), Variable Declarations (core_var_decl: 17), snake_case Names (design_snake_case: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tests/tools/test_html_embedded_ts_funcs.py` (PYTHON) | Magnitude: 0.04 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 27), Space Indentation (indent_spaces: 18), Variable Declarations (core_var_decl: 10), Calls & Signatures With Arguments (args: 9)
- `tests/extraction/languages/test_groovy.py` (PYTHON) | Magnitude: 43.14 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 115), Test Assertions (test: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Calls & Signatures With Arguments (args: 19)
- `site/tools/manifest.py` (PYTHON) | Magnitude: 0.03 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), State Mutation (state_mutation: 11), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 10)
- `tests/extraction/languages/test_c.py` (PYTHON) | Magnitude: 89.58 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 173), Structural Keywords (return/def/void/export) (structural_boundaries: 59), Variable Declarations (core_var_decl: 43), snake_case Names (design_snake_case: 37)
- `tests/extraction/languages/test_matlab.py` (PYTHON) | Magnitude: 42.8 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 118), Test Assertions (test: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Calls & Signatures With Arguments (args: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `tests/test_golden_crucible.py` (PYTHON) | Magnitude: 52.62 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Variable Declarations (core_var_decl: 17), State Mutation (state_mutation: 16)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `gitgalaxy/core/detector.py` -> Churn: **79.25%** | Cog Load: 64.3584% | Debt: 24.2307%
- `gitgalaxy/recorders/record_keeper.py` -> Churn: **70.08%** | Cog Load: 83.0533% | Debt: 0.0%
- `gitgalaxy/core/state_rehydrator.py` -> Churn: **62.06%** | Cog Load: 65.0508% | Debt: 0.0%
- `gitgalaxy/galaxyscope.py` -> Churn: **57.14%** | Cog Load: 83.4753% | Debt: 0.0%
- `gitgalaxy/cobol_refractor_controller.py` -> Churn: **51.33%** | Cog Load: 58.0097% | Debt: 0.0%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `gitgalaxy/core/detector.py` -> **Joe Esquibel** (100.0% isolated ownership) | Magnitude: 8766.14
- `gitgalaxy/galaxyscope.py` -> **Joe Esquibel** (100.0% isolated ownership) | Magnitude: 2613.16
- `gitgalaxy/recorders/llm_recorder.py` -> **Joe Esquibel** (100.0% isolated ownership) | Magnitude: 2449.42
- `tests/core_engine/test_detector.py` -> **Joe Esquibel** (100.0% isolated ownership) | Magnitude: 2021.16
- `gitgalaxy/recorders/record_keeper.py` -> **Joe Esquibel** (100.0% isolated ownership) | Magnitude: 1617.82

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `gitgalaxy/core/detector.py` -> **Severity: 0.071** (Bridge: 0.0007 * Flux: 100.0%)
- `gitgalaxy/galaxyscope.py` -> **Severity: 0.071** (Bridge: 0.0007 * Flux: 100.0%)
- `gitgalaxy/metrics/signal_processor.py` -> **Severity: 0.063** (Bridge: 0.0006 * Flux: 100.0%)
- `gitgalaxy/core/network_risk_sensor.py` -> **Severity: 0.041** (Bridge: 0.0004 * Flux: 100.0%)
- `gitgalaxy/standards/language_standards/__init__.py` -> **Severity: 0.013** (Bridge: 0.0012 * Flux: 10.6415%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `gitgalaxy/standards/language_standards/_shared_patterns.py` -> **Severity: 9.245** (Embedded: 0.1459 * Error Risk: 63.3525%)
- `gitgalaxy/standards/language_standards/__init__.py` -> **Severity: 8.143** (Embedded: 0.1565 * Error Risk: 52.0348%)
- `gitgalaxy/standards/analysis_lens.py` -> **Severity: 7.433** (Embedded: 0.148 * Error Risk: 50.2209%)
- `gitgalaxy/core/spatial_correlation.py` -> **Severity: 7.129** (Embedded: 0.0895 * Error Risk: 79.6298%)
- `gitgalaxy/metrics/signal_processor.py` -> **Severity: 6.614** (Embedded: 0.0777 * Error Risk: 85.1011%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `tests/tools/tri_comparison_reconcile.py` -> **Severity: 179.6** (Blast Radius: 2.245 * Doc Risk: 80.0%)
- `gitgalaxy/core/detector.py` -> **Severity: 175.946** (Blast Radius: 8.289 * Doc Risk: 21.2264%)
- `gitgalaxy/standards/config_resolver.py` -> **Severity: 144.075** (Blast Radius: 3.051 * Doc Risk: 47.2222%)
- `gitgalaxy/metrics/signal_processor.py` -> **Severity: 127.898** (Blast Radius: 4.312 * Doc Risk: 29.661%)
- `gitgalaxy/core/spatial_correlation.py` -> **Severity: 120.35** (Blast Radius: 4.814 * Doc Risk: 25.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1070 literal sites + 4 sites through wrappers = 1074

- `_warn_malformed` (function, debug_prints, primitive): 2 call sites in 1 files -- `tests/tools/tri_comparison_ledger.py`
- `run_blurbs` (function, debug_prints, primitive): 1 call sites in 1 files -- `tests/tools/tree_sitter_accuracy_audit.py`
- `run_chart` (function, debug_prints, primitive): 1 call sites in 1 files -- `tests/tools/tree_sitter_accuracy_audit.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 19011 call pairs -- scoped 28.4%, unique 0.0%, ambiguous 4.7%, external 67.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 17857 | 29.3% | 0.0% | 4.9% | 65.8% |
| javascript | 689 | 17.3% | 0.0% | 1.9% | 80.8% |
| html | 452 | 7.5% | 0.0% | 0.0% | 92.5% |
| shell | 13 | 15.4% | 0.0% | 0.0% | 84.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 396 source files by call graph, 0 headers by include count, 531 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `gitgalaxy/standards/config_resolver.py` | 158 | 572 | 1126 |
| `gitgalaxy/core/detector.py` | 51 | 281 | 361 |
| `gitgalaxy/core/prism.py` | 25 | 124 | 157 |
| `gitgalaxy/recorders/record_keeper.py` | 16 | 31 | 58 |
| `gitgalaxy/metrics/signal_processor.py` | 10 | 113 | 141 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 177 | 177 | 0 |
| tree_sitter_language_pack | 3 | 3 | 0 |
| three | 2 | 5 | 0 |
| dotenv | 1 | 1 | 0 |
| flask | 1 | 1 | 0 |
| networkx | 1 | 1 | 0 |
| numpy | 1 | 1 | 0 |
| requests | 1 | 2 | 0 |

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
