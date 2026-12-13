# ARCHITECTURAL_BRIEF: prompt-toolkit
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
- **Scope:** 299 analyzed artifact(s), 31606 LOC.
- **Load-bearing artifact:** `prompt_toolkit-3.0.52/src/prompt_toolkit/shortcuts/prompt.py` -- 69 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `prompt_toolkit-3.0.52/src/prompt_toolkit/application/application.py` -- pulls in 47 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `prompt_toolkit-3.0.52/src/prompt_toolkit/layout/containers.py` at magnitude 2278.16 (structural weight, not risk).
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
| Total Artifacts | 310 |
| Analyzed Artifacts (Scanned) | 299 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 11 |
| Total LOC | 31606 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 96.5% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3939 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1717 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 32.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.242 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 11 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 293 | 31606 | 98.0% |
| PLAINTEXT | 6 | 0 | 2.0% |

## 4.1 SOURCE ENCODINGS
All 299 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Interface Declarations Files 20%, Large Core Modules (3) 15%, Parameter Forwarders Files 13%, Declarative / Non-Code 12%, Large Core Modules (2) 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 293 | 98.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 6 | 2.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 11*

**Composition by Extension & Reason:**
- `.rst`: 3x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 2x Unsupported Format (.undeterminable), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.py`: 1x Excluded (Saturation: Line 55 exceeds 500 chars), 1x Excluded (Saturation: Line 16 exceeds 500 chars)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 86.4 | 20.2 | 9.9 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 92.9 | 54.5 | 53.4 | 51.3 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 4.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 15.3 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 24.7 | 10.2 | 3.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 11.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 37.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 12.0 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 65.6 | 81.8 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 242 | 67 | 3 | `prompt_toolkit-3.0.52/tests/test_completion.py` |
| cleanup | 200 | 66 | 1 | `prompt_toolkit-3.0.52/src/prompt_toolkit/application/application.py` |
| guards | 2032 | 128 | 21 | `prompt_toolkit-3.0.52/tests/test_cli.py` |
| danger | 491 | 121 | 5 | `prompt_toolkit-3.0.52/src/prompt_toolkit/application/application.py` |
| concurrency | 581 | 89 | 6 | `prompt_toolkit-3.0.52/src/prompt_toolkit/application/application.py` |
| connectivity | 2506 | 272 | 25 | `prompt_toolkit-3.0.52/src/prompt_toolkit/key_binding/bindings/vi.py` |
| io | 86 | 25 | 0 | `prompt_toolkit-3.0.52/tests/test_completion.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 3 | 2 | 0 | `prompt_toolkit-3.0.52/src/prompt_toolkit/buffer.py` |
| time | 21 | 10 | 0 | `prompt_toolkit-3.0.52/src/prompt_toolkit/shortcuts/progress_bar/base.py` |
| serialization | 1 | 1 | 0 | `prompt_toolkit-3.0.52/src/prompt_toolkit/formatted_text/html.py` |
| regex | 44 | 13 | 0 | `prompt_toolkit-3.0.52/src/prompt_toolkit/document.py` |
| events | 53 | 11 | 0 | `prompt_toolkit-3.0.52/src/prompt_toolkit/contrib/telnet/server.py` |
| tests | 187 | 21 | 0 | `prompt_toolkit-3.0.52/tests/test_cli.py` |
| docs | 1438 | 247 | 11 | `prompt_toolkit-3.0.52/src/prompt_toolkit/key_binding/bindings/vi.py` |
| debt | 309 | 113 | 3 | `prompt_toolkit-3.0.52/examples/print-text/html.py` |
| mutation | 12989 | 286 | 105 | `prompt_toolkit-3.0.52/src/prompt_toolkit/layout/containers.py` |
| dead_code | 180 | 32 | 1 | `prompt_toolkit-3.0.52/tests/test_cli.py` |
| credential | 0 | 0 | 0 | - |
| threat | 1 | 1 | 0 | `prompt_toolkit-3.0.52/tests/test_cli.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 6 | 3 | 0 | `prompt_toolkit-3.0.52/src/prompt_toolkit/shortcuts/utils.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `prompt_toolkit-3.0.52/tests/test_completion.py` (Hits: 8)
- `prompt_toolkit-3.0.52/src/prompt_toolkit/buffer.py` (Hits: 7)
- `prompt_toolkit-3.0.52/src/prompt_toolkit/output/win32.py` (Hits: 7)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **prompt.py** (`prompt_toolkit-3.0.52/src/prompt_toolkit/shortcuts/prompt.py`) — 69 inbound connections
2. **key_bindings.py** (`prompt_toolkit-3.0.52/src/prompt_toolkit/key_binding/key_bindings.py`) — 61 inbound connections
3. **__init__.py** (`prompt_toolkit-3.0.52/src/prompt_toolkit/formatted_text/__init__.py`) — 58 inbound connections
4. **__init__.py** (`prompt_toolkit-3.0.52/src/prompt_toolkit/__init__.py`) — 56 inbound connections
5. **__init__.py** (`prompt_toolkit-3.0.52/src/prompt_toolkit/shortcuts/__init__.py`) — 55 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **application.py** (`prompt_toolkit-3.0.52/src/prompt_toolkit/application/application.py`) — 47 outbound dependencies
2. **prompt.py** (`prompt_toolkit-3.0.52/src/prompt_toolkit/shortcuts/prompt.py`) — 42 outbound dependencies
3. **buffer.py** (`prompt_toolkit-3.0.52/src/prompt_toolkit/buffer.py`) — 27 outbound dependencies
4. **base.py** (`prompt_toolkit-3.0.52/src/prompt_toolkit/widgets/base.py`) — 25 outbound dependencies
5. **base.py** (`prompt_toolkit-3.0.52/src/prompt_toolkit/shortcuts/progress_bar/base.py`) — 23 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `prompt` **(Many-Argument Workhorses)** (@ `prompt_toolkit-3.0.52/src/prompt_toolkit/shortcuts/prompt.py`) -> Impact: **297.4** | LOC: 190
- `prompt_async` **(Many-Argument Workhorses)** (@ `prompt_toolkit-3.0.52/src/prompt_toolkit/shortcuts/prompt.py`) -> Impact: **288.9** | LOC: 144
- `load_vi_bindings` **(Stateful Encapsulated Methods)** (@ `prompt_toolkit-3.0.52/src/prompt_toolkit/key_binding/bindings/vi.py`) -> Impact: **222.4** | LOC: 1787
  * *Intent:* """ Vi extensions. # Overview of Readline Vi commands: # http://www.catonmat.net/download/bash-vi-editing-mode-cheat-sheet.pdf """
- `_copy_body` **(Many-Argument Workhorses)** (@ `prompt_toolkit-3.0.52/src/prompt_toolkit/layout/containers.py`) -> Impact: **176.1** | LOC: 241
- `_output_screen_diff` **(Many-Argument Workhorses)** (@ `prompt_toolkit-3.0.52/src/prompt_toolkit/renderer.py`) -> Impact: **138.5** | LOC: 225
- `_draw_float` **(Many-Argument Workhorses)** (@ `prompt_toolkit-3.0.52/src/prompt_toolkit/layout/containers.py`) -> Impact: **124.2** | LOC: 143
- `_transform_prefix` **(Many-Argument Workhorses)** (@ `prompt_toolkit-3.0.52/src/prompt_toolkit/contrib/regular_languages/compiler.py`) -> Impact: **89.9** | LOC: 158
- `copy_line` **(Many-Argument Workhorses)** (@ `prompt_toolkit-3.0.52/src/prompt_toolkit/layout/containers.py`) -> Impact: **79.6** | LOC: 123
- `__init__` **(Stateful Encapsulated Methods)** (@ `prompt_toolkit-3.0.52/src/prompt_toolkit/widgets/base.py`) -> Impact: **76.7** | LOC: 132
- `async_completer` **(Many-Argument Workhorses)** (@ `prompt_toolkit-3.0.52/src/prompt_toolkit/buffer.py`) -> Impact: **65.1** | LOC: 139

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `prompt_toolkit-3.0.52/src/prompt_toolkit/layout` | 13 | 5580.94 | 34.02% | 21.38% |
| `prompt_toolkit-3.0.52/src/prompt_toolkit` | 20 | 4867.98 | 28.04% | 8.27% |
| `prompt_toolkit-3.0.52/src/prompt_toolkit/key_binding/bindings` | 14 | 3182.26 | 21.37% | 4.1% |
| `prompt_toolkit-3.0.52/src/prompt_toolkit/shortcuts` | 5 | 1616.44 | 28.17% | 0.0% |
| `prompt_toolkit-3.0.52/src/prompt_toolkit/output` | 10 | 1500.2 | 25.84% | 2.07% |
| `prompt_toolkit-3.0.52/src/prompt_toolkit/widgets` | 5 | 1433.5 | 50.89% | 39.76% |
| `prompt_toolkit-3.0.52/tests` | 21 | 1430.34 | 8.67% | 0.0% |
| `prompt_toolkit-3.0.52/src/prompt_toolkit/input` | 11 | 1217.14 | 21.91% | 1.57% |
| `prompt_toolkit-3.0.52/src/prompt_toolkit/application` | 5 | 1176.0 | 26.07% | 1.78% |
| `prompt_toolkit-3.0.52/src/prompt_toolkit/key_binding` | 7 | 960.1 | 19.46% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `prompt_toolkit-3.0.52/src/prompt_toolkit/contrib/regular_languages/regex_parser.py` -> **99.9915%** Exposure
- `prompt_toolkit-3.0.52/src/prompt_toolkit/filters/base.py` -> **99.6425%** Exposure
- `prompt_toolkit-3.0.52/src/prompt_toolkit/validation.py` -> **97.334%** Exposure
- `prompt_toolkit-3.0.52/src/prompt_toolkit/widgets/base.py` -> **92.8656%** Exposure
- `prompt_toolkit-3.0.52/src/prompt_toolkit/styles/base.py` -> **91.3281%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `prompt_toolkit-3.0.52/src/prompt_toolkit/buffer.py` -> **100.0%** Exposure
- `prompt_toolkit-3.0.52/src/prompt_toolkit/completion/filesystem.py` -> **100.0%** Exposure
- `prompt_toolkit-3.0.52/src/prompt_toolkit/completion/fuzzy_completer.py` -> **100.0%** Exposure
- `prompt_toolkit-3.0.52/src/prompt_toolkit/completion/nested.py` -> **100.0%** Exposure
- `prompt_toolkit-3.0.52/src/prompt_toolkit/completion/word_completer.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `prompt_toolkit-3.0.52/tests/test_cli.py` -> **34** Orphaned Functions | **0** Duplicates
- `prompt_toolkit-3.0.52/tests/test_completion.py` -> **18** Orphaned Functions | **0** Duplicates
- `prompt_toolkit-3.0.52/tests/test_formatted_text.py` -> **15** Orphaned Functions | **0** Duplicates
- `prompt_toolkit-3.0.52/src/prompt_toolkit/layout/containers.py` -> **0** Orphaned Functions | **12** Duplicates
- `prompt_toolkit-3.0.52/tests/test_inputstream.py` -> **12** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1472` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `prompt_toolkit-3.0.52/src/prompt_toolkit/layout/containers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.243)
- **Top Global Matches:** file_cluster_15: 8.243, file_cluster_16: 8.405, file_cluster_12: 8.437
- **Magnitude:** 2278.16 | **LOC:** 2767 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **42** in-repo importer(s); it depends on **22**; blast radius 9.734; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.8%), Connectivity (formerly Api Exposure) (70.0%)
- **Documentation Coverage:** 66.9856% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_copy_body` **(Many-Argument Workhorses)** (Impact: 176.1)
  * `_draw_float` **(Many-Argument Workhorses)** (Impact: 124.2)
  * `copy_line` **(Many-Argument Workhorses)** (Impact: 79.6)
  * `_write_to_screen_at_index` **(Many-Argument Workhorses)** (Impact: 48.8)
  * `_scroll_when_linewrapping` **(Many-Argument Workhorses)** (Impact: 37.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 272 instances
* *State Mutation (weighted view):* 955
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 249`, Structural Keywords (return/def/void/export) `structural_boundaries: 328`, Calls & Signatures With Arguments `args: 126`, Function Declarations `func_start: 126`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 411`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 12`
* *Architecture:* Public / Exported Surface `api: 99`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 21`, Documentation Blocks `doc: 69`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.734
  * `Betweenness (structural):` 0.016042 | `Closeness (structural):` 0.352512
  * `Imports (Out-Degree: 18):` .controls, .dimension, .margins, .mouse_handlers, .screen, .utils, __future__, abc...
  * `Imported By (In-Degree: 42):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/key_binding/bindings/vi.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 8.792)
- **Top Global Matches:** file_cluster_16: 8.792, file_cluster_12: 9.743, file_cluster_13: 10.368
- **Magnitude:** 1798.98 | **LOC:** 2234 | **CtrlFlow:** 12.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **22**; blast radius 2.646; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 19.6923% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load_vi_bindings` **(Stateful Encapsulated Methods)** (Impact: 222.4)
    * *Intent:* """ Vi extensions. # Overview of Readline Vi commands: # http://www.catonmat.net/download/bash-vi-ed...
  * `text_object_decorator` **(Many-Argument Workhorses)** (Impact: 34.7)
  * `create_text_object_decorator` **(Stateful Encapsulated Methods)** (Impact: 22.8)
  * `create_ci_ca_handles` **(Many-Argument Workhorses)** (Impact: 22.0)
  * `decorator` **(Stateful Encapsulated Methods)** (Impact: 21.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 184 instances
* *State Mutation (weighted view):* 701
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 134`, Structural Keywords (return/def/void/export) `structural_boundaries: 332`, Calls & Signatures With Arguments `args: 174`, Function Declarations `func_start: 164`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 333`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 164`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 139`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.646
  * `Betweenness (structural):` 0.010743 | `Closeness (structural):` 0.2238
  * `Imports (Out-Degree: 18):` ..key_bindings, .named_commands, .search, __future__, codecs, enum, itertools, prompt_toolkit.application.current...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/buffer.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.401)
- **Top Global Matches:** file_cluster_12: 6.401, file_cluster_5: 8.388, file_cluster_15: 8.93
- **Magnitude:** 1682.0 | **LOC:** 2030 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **27**; blast radius 11.39; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.6%)
- **Documentation Coverage:** 41.4773% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `async_completer` **(Many-Argument Workhorses)** (Impact: 65.1)
  * `_create_completer_coroutine` **(Compute Cores)** (Impact: 44.8)
    * *Intent:* """ Create function for asynchronous autocompletion. (This consumes the asynchronous completer gener...
  * `_search` **(Many-Argument Workhorses)** (Impact: 35.7)
  * `insert_text` **(Many-Argument Workhorses)** (Impact: 27.0)
  * `yank_nth_arg` **(Many-Argument Workhorses)** (Impact: 26.5)
    * *Intent:* """ Pick nth word from previous history entry (depending on current `yank_nth_arg_state`) and insert...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 18 instances
* *Amplified Cascading Flux:* 207 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Async & Concurrency (weighted view):* 116
* *State Mutation (weighted view):* 733
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 184`, Structural Keywords (return/def/void/export) `structural_boundaries: 253`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 319`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 83`, Async & Concurrency `concurrency: 26`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 32`, Documentation Blocks `doc: 76`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.39
  * `Betweenness (structural):` 0.03335 | `Closeness (structural):` 0.34857
  * `Imports (Out-Degree: 18):` .application.current, .application.run_in_terminal, .auto_suggest, .cache, .clipboard, .completion, .document, .eventloop...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/shortcuts/prompt.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.874)
- **Top Global Matches:** file_cluster_4: 7.874, file_cluster_16: 8.291, file_cluster_12: 8.78
- **Magnitude:** 1260.76 | **LOC:** 1539 | **CtrlFlow:** 11.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **69** in-repo importer(s); it depends on **42**; blast radius 19.266; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.6%), Guard Balance (formerly Safety Score) (67.2%)
- **Documentation Coverage:** 82.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `prompt` **(Many-Argument Workhorses)** (Impact: 297.4)
  * `prompt_async` **(Many-Argument Workhorses)** (Impact: 288.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 32.4)
  * `_split_multiline_prompt` **(Stateful Encapsulated Methods)** (Impact: 14.6)
  * `_create_layout` **(I/O & Config Routines)** (Impact: 14.6)
    * *Intent:* """ Create `Layout` for this prompt. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 103 instances
* *State Mutation (weighted view):* 391
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 187`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 185`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 33`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 21`, Locks & Synchronization `sync_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.266
  * `Betweenness (structural):` 0.094462 | `Closeness (structural):` 0.326654
  * `Imports (Out-Degree: 49):` __future__, asyncio, contextlib, enum, functools, prompt_toolkit.application, prompt_toolkit.application.current, prompt_toolkit.auto_suggest...
  * `Imported By (In-Degree: 69):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/document.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.745)
- **Top Global Matches:** file_cluster_12: 6.745, file_cluster_5: 8.401, file_cluster_15: 8.401
- **Magnitude:** 1028.1 | **LOC:** 1183 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **9**; blast radius 12.518; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.3%), Connectivity (formerly Api Exposure) (76.2%)
- **Documentation Coverage:** 45.9259% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `paste_clipboard_data` **(Many-Argument Workhorses)** (Impact: 32.3)
  * `find` **(Many-Argument Workhorses)** (Impact: 31.1)
  * `find_next_word_ending` **(Many-Argument Workhorses)** (Impact: 21.7)
  * `find_enclosing_bracket_right` **(Many-Argument Workhorses)** (Impact: 19.5)
  * `find_enclosing_bracket_left` **(Many-Argument Workhorses)** (Impact: 19.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 142 instances
* *State Mutation (weighted view):* 471
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 133`, Structural Keywords (return/def/void/export) `structural_boundaries: 213`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 71`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 187`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 66`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 59`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.518
  * `Betweenness (structural):` 0.014528 | `Closeness (structural):` 0.325679
  * `Imports (Out-Degree: 5):` .clipboard, .filters, .selection, __future__, bisect, re, string, typing...
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/application/application.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.219)
- **Top Global Matches:** file_cluster_12: 7.219, file_cluster_5: 7.374, file_cluster_16: 9.607
- **Magnitude:** 1001.38 | **LOC:** 1631 | **CtrlFlow:** 13.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **49** in-repo importer(s); it depends on **47**; blast radius 15.507; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.8%)
- **Documentation Coverage:** 70.229% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run_async` **(Many-Argument Workhorses)** (Impact: 58.0)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 44.0)
  * `run` **(Many-Argument Workhorses)** (Impact: 26.3)
  * `_run_async` **(Stateful Encapsulated Methods)** (Impact: 23.3)
  * `_create_key_bindings` **(Many-Argument Workhorses)** (Impact: 22.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 24 instances
* *Amplified Cascading Flux:* 65 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *Async & Concurrency (weighted view):* 169
* *State Mutation (weighted view):* 287
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 95`, Structural Keywords (return/def/void/export) `structural_boundaries: 244`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 157`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 57`, Async & Concurrency `concurrency: 49`, Imports & Includes `import: 48`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 37`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.507
  * `Betweenness (structural):` 0.111647 | `Closeness (structural):` 0.376215
  * `Imports (Out-Degree: 43):` .current, .run_in_terminal, __future__, asyncio, contextlib, contextvars, ctypes, os...
  * `Imported By (In-Degree: 49):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/layout/processors.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.853)
- **Top Global Matches:** file_cluster_15: 6.853, file_cluster_12: 6.952, file_cluster_16: 7.6
- **Magnitude:** 762.26 | **LOC:** 1017 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **15**; blast radius 2.061; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.5%), Connectivity (formerly Api Exposure) (64.9%)
- **Documentation Coverage:** 88.1579% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_content` **(Many-Argument Workhorses)** (Impact: 26.8)
  * `apply_transformation` **(Compute Cores)** (Impact: 25.2)
  * `apply_transformation` **(Compute Cores)** (Impact: 17.5)
  * `_get_positions_to_highlight` **(Stateful Encapsulated Methods)** (Impact: 17.5)
    * *Intent:* """ Return a list of (row, col) tuples that need to be highlighted. """
  * `apply_transformation` **(Many-Argument Workhorses)** (Impact: 15.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 108 instances
* *State Mutation (weighted view):* 377
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 166`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 161`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 47`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 29`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.061
  * `Betweenness (structural):` 0.000494 | `Closeness (structural):` 0.276559
  * `Imports (Out-Degree: 13):` .controls, .utils, __future__, abc, prompt_toolkit.application.current, prompt_toolkit.cache, prompt_toolkit.document, prompt_toolkit.filters...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/renderer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.827)
- **Top Global Matches:** file_cluster_4: 5.827, file_cluster_12: 10.271, file_cluster_16: 10.898
- **Magnitude:** 689.22 | **LOC:** 821 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **16**; blast radius 1.705; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (97.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.7%)
- **Documentation Coverage:** 52.1739% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_output_screen_diff` **(Many-Argument Workhorses)** (Impact: 138.5)
  * `render` **(Stateful Encapsulated Methods)** (Impact: 60.8)
  * `print_formatted_text` **(Many-Argument Workhorses)** (Impact: 24.5)
  * `reset` **(Stateful Encapsulated Methods)** (Impact: 14.4)
    * *Intent:* # Reset position self._cursor_pos = Point(x=0, y=0) # Remember the last screen instance between rend...
  * `request_absolute_cursor_position` **(Stateful Encapsulated Methods)** (Impact: 12.9)
    * *Intent:* """ Get current cursor position. We do this to calculate the minimum available height that we can co...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 74 instances
* *Async & Concurrency (weighted view):* 34
* *State Mutation (weighted view):* 273
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 125`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 24`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.705
  * `Betweenness (structural):` 0.001781 | `Closeness (structural):` 0.266754
  * `Imports (Out-Degree: 17):` __future__, asyncio, collections, enum, prompt_toolkit.application, prompt_toolkit.application.current, prompt_toolkit.cursor_shapes, prompt_toolkit.data_structures...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/widgets/base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.037)
- **Top Global Matches:** file_cluster_12: 7.037, file_cluster_16: 7.691, file_cluster_15: 8.044
- **Magnitude:** 678.2 | **LOC:** 1081 | **CtrlFlow:** 7.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **25**; blast radius 3.975; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (92.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.5%)
- **Documentation Coverage:** 90.1235% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 76.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 64.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 21.7)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 19.9)
  * `_get_text_fragments` **(Stateful Encapsulated Methods)** (Impact: 19.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 70 instances
* *State Mutation (weighted view):* 269
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 129`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 17`, Locks & Synchronization `sync_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.975
  * `Betweenness (structural):` 0.007234 | `Closeness (structural):` 0.254912
  * `Imports (Out-Degree: 28):` .toolbars, __future__, functools, prompt_toolkit.application.current, prompt_toolkit.auto_suggest, prompt_toolkit.buffer, prompt_toolkit.completion, prompt_toolkit.document...
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/layout/controls.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.113)
- **Top Global Matches:** file_cluster_15: 7.113, file_cluster_0: 7.461, file_cluster_16: 7.563
- **Magnitude:** 578.4 | **LOC:** 957 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **34** in-repo importer(s); it depends on **19**; blast radius 9.339; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (77.5%), Connectivity (formerly Api Exposure) (77.1%)
- **Documentation Coverage:** 68.6869% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mouse_handler` **(Many-Argument Workhorses)** (Impact: 35.1)
    * *Intent:* """ Mouse handler for this control. """
  * `create_content` **(Many-Argument Workhorses)** (Impact: 34.3)
  * `get_height_for_line` **(Many-Argument Workhorses)** (Impact: 25.6)
  * `create_content` **(Stateful Encapsulated Methods)** (Impact: 16.4)
    * *Intent:* # Get fragments fragments_with_mouse_handlers = self._get_formatted_text_cached() fragment_lines_wit...
  * `mouse_handler` **(Many-Argument Workhorses)** (Impact: 14.0)
    * *Intent:* """ Handle mouse events. (When the fragment list contained mouse handlers and the user clicked on on...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 61 instances
* *State Mutation (weighted view):* 233
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 160`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 111`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 52`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 28`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.339
  * `Betweenness (structural):` 0.014187 | `Closeness (structural):` 0.349128
  * `Imports (Out-Degree: 18):` .processors, __future__, abc, prompt_toolkit.application.current, prompt_toolkit.buffer, prompt_toolkit.cache, prompt_toolkit.data_structures, prompt_toolkit.document...
  * `Imported By (In-Degree: 34):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/input/win32.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.542)
- **Top Global Matches:** file_cluster_12: 7.542, file_cluster_5: 8.094, file_cluster_0: 8.622
- **Magnitude:** 573.92 | **LOC:** 905 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **20**; blast radius 1.968; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.1%), Complexity Load (formerly Cognitive Load) (51.8%)
- **Documentation Coverage:** 71.4286% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_event_to_key_presses` **(Many-Argument Workhorses)** (Impact: 56.8)
    * *Intent:* """ For this `KEY_EVENT_RECORD`, return a list of `KeyPress` instances. """
  * `_handle_mouse` **(Stateful Encapsulated Methods)** (Impact: 21.4)
    * *Intent:* """ Handle mouse events. Return a list of KeyPress instances. """
  * `read` **(Defensive Guards)** (Impact: 20.0)
    * *Intent:* """ Return a list of `KeyPress` instances. It won't return anything when there was nothing to read. ...
  * `_merge_paired_surrogates` **(Stateful Encapsulated Methods)** (Impact: 15.7)
    * *Intent:* """ Combines consecutive KeyPresses with high and low surrogates into single characters """
  * `_get_keys` **(Stateful Encapsulated Methods)** (Impact: 13.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 77 instances
* *State Mutation (weighted view):* 274
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 75`, Structural Keywords (return/def/void/export) `structural_boundaries: 123`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 120`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 32`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 23`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.968
  * `Betweenness (structural):` 0.006564 | `Closeness (structural):` 0.207814
  * `Imports (Out-Degree: 11):` ..utils, .ansi_escape_sequences, .base, .vt100_parser, __future__, abc, asyncio, contextlib...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/output/vt100.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.343)
- **Top Global Matches:** file_cluster_12: 6.343, file_cluster_5: 7.723, file_cluster_15: 8.307
- **Magnitude:** 569.2 | **LOC:** 761 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **12**; blast radius 7.387; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.8%), Connectivity (formerly Api Exposure) (56.0%)
- **Documentation Coverage:** 69.6629% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_colors_to_code` **(Many-Argument Workhorses)** (Impact: 32.8)
    * *Intent:* """ Return a tuple with the vt100 values that represent this color. """
  * `get` **(Compute Cores)** (Impact: 28.0)
  * `__missing__` **(Compute Cores)** (Impact: 24.6)
  * `from_pty` **(Many-Argument Workhorses)** (Impact: 19.7)
  * `_get_closest_ansi_color` **(Stateful Encapsulated Methods)** (Impact: 15.0)
    * *Intent:* """ Find closest ANSI color. Return it by name. :param r: Red (Between 0 and 255.) :param g: Green (...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 71 instances
* *State Mutation (weighted view):* 247
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 105`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 41`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 22`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.387
  * `Betweenness (structural):` 0.009161 | `Closeness (structural):` 0.269722
  * `Imports (Out-Degree: 7):` .color_depth, .flush_stdout, __future__, io, os, prompt_toolkit.cursor_shapes, prompt_toolkit.data_structures, prompt_toolkit.output...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/layout/menus.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.477)
- **Top Global Matches:** file_cluster_12: 6.477, file_cluster_16: 8.286, file_cluster_4: 8.453
- **Magnitude:** 558.26 | **LOC:** 749 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **20**; blast radius 2.03; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 74.6269% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_content` **(Stateful Encapsulated Methods)** (Impact: 43.8)
    * *Intent:* """ Create a UIContent object for this menu. """
  * `mouse_handler` **(Compute Cores)** (Impact: 19.5)
    * *Intent:* """ Handle scroll and click events. """
  * `get_key_bindings` **(Stateful Encapsulated Methods)** (Impact: 15.2)
    * *Intent:* """ Expose key bindings that handle the left/right arrow keys when the menu is displayed. """
  * `_trim_formatted_text` **(Stateful Encapsulated Methods)** (Impact: 11.8)
  * `_get_menu_meta_width` **(Stateful Encapsulated Methods)** (Impact: 11.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 70 instances
* *State Mutation (weighted view):* 255
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 115`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.03
  * `Betweenness (structural):` 0.00127 | `Closeness (structural):` 0.265456
  * `Imports (Out-Degree: 18):` .containers, .controls, .dimension, .margins, __future__, itertools, math, prompt_toolkit.application.current...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/key_binding/key_processor.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.59)
- **Top Global Matches:** file_cluster_12: 7.59, file_cluster_5: 7.721, file_cluster_4: 10.06
- **Magnitude:** 429.84 | **LOC:** 527 | **CtrlFlow:** 28.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **13**; blast radius 20.418; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 48.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_process` **(Compute Cores)** (Impact: 29.8)
    * *Intent:* """ Coroutine implementing the key match algorithm. Key strokes are sent into this generator, and it...
  * `process_keys` **(Compute Cores)** (Impact: 24.1)
    * *Intent:* """ Process all the keys in the `input_queue`. (To be called after `feed`.) Note: because of the `fe...
  * `_call_handler` **(Stateful Encapsulated Methods)** (Impact: 22.5)
  * `__init__` **(Defensive Guards)** (Impact: 10.6)
  * `append_to_arg_count` **(Defensive Guards)** (Impact: 9.6)
    * *Intent:* """ Add digit to the input argument. :param data: the typed digit as string """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 59 instances
* *State Mutation (weighted view):* 196
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 78`
* *Architecture:* Public / Exported Surface `api: 23`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 21`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.418
  * `Betweenness (structural):` 0.035139 | `Closeness (structural):` 0.364891
  * `Imports (Out-Degree: 9):` .key_bindings, __future__, asyncio, collections, prompt_toolkit.application, prompt_toolkit.application.current, prompt_toolkit.buffer, prompt_toolkit.enums...
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/output/win32.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.449)
- **Top Global Matches:** file_cluster_15: 6.449, file_cluster_16: 6.612, file_cluster_12: 6.767
- **Magnitude:** 426.58 | **LOC:** 685 | **CtrlFlow:** 7.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **14**; blast radius 4.493; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.3%), Connectivity (formerly Api Exposure) (54.3%)
- **Documentation Coverage:** 68.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_winapi` **(Stateful Encapsulated Methods)** (Impact: 12.4)
    * *Intent:* """ Flush and call win API function. """
  * `set_attributes` **(Stateful Encapsulated Methods)** (Impact: 11.9)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 7.9)
  * `_closest_color` **(Stateful Encapsulated Methods)** (Impact: 7.6)
  * `flush` **(Stateful Encapsulated Methods)** (Impact: 7.1)
    * *Intent:* """ Write to output stream and flush. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 50 instances
* *State Mutation (weighted view):* 223
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 123`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 41`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.493
  * `Betweenness (structural):` 0.002461 | `Closeness (structural):` 0.225651
  * `Imports (Out-Degree: 7):` ..utils, .base, .color_depth, __future__, ctypes, ctypes.wintypes, os, prompt_toolkit.cursor_shapes...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/tests/test_completion.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.796)
- **Top Global Matches:** file_cluster_12: 7.796, file_cluster_15: 7.948, file_cluster_11: 8.594
- **Magnitude:** 422.7 | **LOC:** 470 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.93; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (75.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (29.9%), Connectivity (formerly Api Exposure) (10.2%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_fuzzy_completer` **(Defensive Guards)** (Impact: 11.6)
  * `test_nested_completer` **(Defensive Guards)** (Impact: 10.1)
  * `test_pathcompleter_respects_completions_under_min_input_len` **(I/O & Config Routines)** (Impact: 8.0)
    * *Intent:* # setup: create a test dir with 10 files test_dir = tempfile.mkdtemp() write_test_files(test_dir) # ...
  * `test_word_completer_static_word_list` **(Defensive Guards)** (Impact: 7.0)
  * `write_test_files` **(Type Conversions)** (Impact: 5.5)
    * *Intent:* """Write test files in test_dir using the names list."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 81 instances
* *State Mutation (weighted view):* 302
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 140`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 22`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 2`, Test Assertions `test: 18`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.93
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` __future__, contextlib, os, prompt_toolkit.completion, prompt_toolkit.document, re, shutil, tempfile
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/key_binding/bindings/named_commands.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.322)
- **Top Global Matches:** file_cluster_13: 6.322, file_cluster_12: 7.207, file_cluster_15: 7.358
- **Magnitude:** 422.34 | **LOC:** 692 | **CtrlFlow:** 13.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **12**; blast radius 1.676; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (78.8%), Guard Balance (formerly Safety Score) (75.2%)
- **Documentation Coverage:** 10.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unix_word_rubout` **(Compute Cores)** (Impact: 10.0)
    * *Intent:* """ Kill the word behind point, using whitespace as a word boundary. Usually bound to ControlW. """
  * `kill_line` **(Compute Cores)** (Impact: 8.0)
    * *Intent:* # # Killing and yanking. # """ Kill the text from the cursor to the end of the line. If we are at th...
  * `transpose_chars` **(Compute Cores)** (Impact: 7.9)
    * *Intent:* """ Emulate Emacs transpose-char behavior: at the beginning of the buffer, do nothing. At the end of...
  * `insert_comment` **(Compute Cores)** (Impact: 6.9)
    * *Intent:* """ Without numeric argument, comment all lines. With numeric argument, uncomment all lines. In any ...
  * `backward_delete_char` **(Compute Cores)** (Impact: 6.3)
    * *Intent:* """ Delete the character behind the cursor. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 54 instances
* *State Mutation (weighted view):* 191
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 56`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 83`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 57`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 51`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.676
  * `Betweenness (structural):` 0.001655 | `Closeness (structural):` 0.207222
  * `Imports (Out-Degree: 10):` .completion, __future__, prompt_toolkit.application.run_in_terminal, prompt_toolkit.document, prompt_toolkit.enums, prompt_toolkit.key_binding.key_bindings, prompt_toolkit.key_binding.key_processor, prompt_toolkit.keys...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/layout/scrollable_pane.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.137)
- **Top Global Matches:** file_cluster_15: 6.137, file_cluster_12: 7.022, file_cluster_16: 7.07
- **Magnitude:** 414.56 | **LOC:** 495 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 1.553; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write_to_screen` **(Many-Argument Workhorses)** (Impact: 34.2)
  * `_draw_scrollbar` **(Many-Argument Workhorses)** (Impact: 30.4)
  * `_make_window_visible` **(Many-Argument Workhorses)** (Impact: 25.3)
  * `_copy_over_mouse_handlers` **(Many-Argument Workhorses)** (Impact: 17.2)
  * `_copy_over_screen` **(Stateful Encapsulated Methods)** (Impact: 11.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 62 instances
* *State Mutation (weighted view):* 224
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 100`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.553
  * `Betweenness (structural):` 0.00034 | `Closeness (structural):` 0.228009
  * `Imports (Out-Degree: 11):` .containers, .dimension, .mouse_handlers, .screen, __future__, prompt_toolkit.application, prompt_toolkit.data_structures, prompt_toolkit.filters...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/formatted_text/ansi.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.58)
- **Top Global Matches:** file_cluster_6: 8.58, file_cluster_8: 13.689, file_cluster_4: 14.302
- **Magnitude:** 414.12 | **LOC:** 303 | **CtrlFlow:** 35.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **5**; blast radius 4.794; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (92.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (61.4%)
- **Documentation Coverage:** 47.0588% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_select_graphic_rendition` **(Stateful Encapsulated Methods)** (Impact: 63.2)
    * *Intent:* """ Taken a list of graphics attributes and apply changes. """
  * `_parse_corot` **(Compute Cores)** (Impact: 33.9)
    * *Intent:* """ Coroutine that parses the ANSI escape sequences. """
  * `_create_style_string` **(Stateful Encapsulated Methods)** (Impact: 16.9)
    * *Intent:* """ Turn current style flags into a string for usage in a formatted text. """
  * `__mod__` **(Defensive Guards)** (Impact: 5.6)
    * *Intent:* """ ANSI('<b>%s</b>') % value """
  * `__init__` **(Encapsulated Accessors)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 85 instances
* *State Mutation (weighted view):* 267
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 97`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.794
  * `Betweenness (structural):` 0.003319 | `Closeness (structural):` 0.262581
  * `Imports (Out-Degree: 3):` .base, __future__, prompt_toolkit.output.vt100, string, typing
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/widgets/menus.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.666)
- **Top Global Matches:** file_cluster_4: 7.666, file_cluster_6: 8.506, file_cluster_16: 14.051
- **Magnitude:** 410.56 | **LOC:** 375 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **14**; blast radius 1.662; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.7%), Complexity Load (formerly Cognitive Load) (64.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 50.2)
  * `_submenu` **(Many-Argument Workhorses)** (Impact: 33.3)
  * `one_item` **(Compute Cores)** (Impact: 26.8)
  * `get_text_fragments` **(I/O & Config Routines)** (Impact: 20.7)
  * `_get_menu_fragments` **(Stateful Encapsulated Methods)** (Impact: 20.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 61`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.662
  * `Betweenness (structural):` 0.000306 | `Closeness (structural):` 0.195699
  * `Imports (Out-Degree: 14):` .base, __future__, prompt_toolkit.application.current, prompt_toolkit.filters, prompt_toolkit.formatted_text.base, prompt_toolkit.key_binding.key_bindings, prompt_toolkit.key_binding.key_processor, prompt_toolkit.keys...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/key_binding/key_bindings.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 5.688)
- **Top Global Matches:** file_cluster_5: 5.688, file_cluster_12: 7.877, file_cluster_7: 10.079
- **Magnitude:** 390.22 | **LOC:** 673 | **CtrlFlow:** 13.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **61** in-repo importer(s); it depends on **8**; blast radius 28.332; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.8%), Concurrency Surface (formerly Concurrency) (67.6%)
- **Documentation Coverage:** 67.7966% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add` **(Many-Argument Workhorses)** (Impact: 20.5)
  * `remove` **(Many-Argument Workhorses)** (Impact: 19.5)
    * *Intent:* """ Remove a key binding. This expects either a function that was given to `add` method as parameter...
  * `get_bindings_for_keys` **(Generic / Templated Code)** (Impact: 17.3)
    * *Intent:* """ Return a list of key bindings that can handle this key. (This return also inactive bindings, so ...
  * `get_bindings_starting_with_keys` **(Generic / Templated Code)** (Impact: 13.3)
    * *Intent:* """ Return a list of key bindings that handle a key sequence starting with `keys`. (It does only ret...
  * `get` **(I/O & Config Routines)** (Impact: 10.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 42 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 161
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 77`
* *Architecture:* Public / Exported Surface `api: 28`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 23`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 28.332
  * `Betweenness (structural):` 0.011213 | `Closeness (structural):` 0.398912
  * `Imports (Out-Degree: 5):` .key_processor, __future__, abc, inspect, prompt_toolkit.cache, prompt_toolkit.filters, prompt_toolkit.keys, typing
  * `Imported By (In-Degree: 61):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/styles/style.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.247)
- **Top Global Matches:** file_cluster_4: 8.247, file_cluster_5: 8.972, file_cluster_12: 8.996
- **Magnitude:** 302.02 | **LOC:** 408 | **CtrlFlow:** 31.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **36** in-repo importer(s); it depends on **8**; blast radius 11.571; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 75.8621% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_parse_style_str` **(Compute Cores)** (Impact: 43.1)
    * *Intent:* """ Take a style string, e.g. 'bg:red #88ff00 class:title' and return a `Attrs` instance. """
  * `get_attrs_for_style_str` **(Many-Argument Workhorses)** (Impact: 26.4)
  * `_merge_attrs` **(Stateful Encapsulated Methods)** (Impact: 19.7)
    * *Intent:* """ Take a list of :class:`.Attrs` instances and merge them into one. Every `Attr` in the list can o...
  * `parse_color` **(Defensive Guards)** (Impact: 14.9)
    * *Intent:* """ Parse/validate color format. Like in Pygments, but also support the ANSI color names. (These wil...
  * `from_dict` **(Generic / Templated Code)** (Impact: 8.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 135
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 51`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 11`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.571
  * `Betweenness (structural):` 0.001258 | `Closeness (structural):` 0.312842
  * `Imports (Out-Degree: 3):` .base, .named_colors, __future__, enum, itertools, prompt_toolkit.cache, re, typing
  * `Imported By (In-Degree: 36):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/tests/test_cli.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.325)
- **Top Global Matches:** file_cluster_11: 7.325, file_cluster_15: 7.488, file_cluster_16: 8.163
- **Magnitude:** 299.66 | **LOC:** 943 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.93; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (33.5%), Complexity Load (formerly Cognitive Load) (28.9%), Connectivity (formerly Api Exposure) (9.8%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_feed_cli_with_input` **(Many-Argument Workhorses)** (Impact: 7.3)
  * `test_emacs_cursor_movements` **(Defensive Guards)** (Impact: 6.8)
    * *Intent:* """ Test cursor movements with Emacs key bindings. """
  * `test_emacs_arguments_for_all_commands` **(Defensive Guards)** (Impact: 4.0)
    * *Intent:* """ Test all Emacs commands with Meta-[0-9] arguments (both positive and negative). No one should cr...
  * `test_vi_cursor_movements` **(Defensive Guards)** (Impact: 3.2)
    * *Intent:* """ Test cursor movements with Vi key bindings. """
  * `test_emacs_other_bindings` **(Defensive Guards)** (Impact: 2.9)
    * *Intent:* # Transpose characters. result, cli = _feed_cli_with_input("abcde\x14X\r") # Ctrl-T assert result.te...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 170
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 227`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`
* *Risk/State:* State Mutation `state_mutation: 166`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 159`, Documentation Blocks `doc: 9`, Test Assertions `test: 38`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.93
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 14):` __future__, functools, prompt_toolkit.clipboard, prompt_toolkit.enums, prompt_toolkit.filters, prompt_toolkit.history, prompt_toolkit.input.defaults, prompt_toolkit.input.vt100_parser...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/shortcuts/progress_bar/formatters.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.296)
- **Top Global Matches:** file_cluster_15: 5.296, file_cluster_16: 6.46, file_cluster_12: 7.267
- **Magnitude:** 291.22 | **LOC:** 432 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **11**; blast radius 9.279; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.7%), Connectivity (formerly Api Exposure) (66.3%)
- **Documentation Coverage:** 92.4528% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `format` **(Many-Argument Workhorses)** (Impact: 17.4)
  * `get_width` **(Compute Cores)** (Impact: 10.9)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 9.4)
  * `format` **(Many-Argument Workhorses)** (Impact: 7.4)
  * `get_width` **(Compute Cores)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 124
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 62`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.279
  * `Betweenness (structural):` 0.0048 | `Closeness (structural):` 0.240844
  * `Imports (Out-Degree: 8):` .base, __future__, abc, datetime, prompt_toolkit.formatted_text, prompt_toolkit.formatted_text.utils, prompt_toolkit.layout.dimension, prompt_toolkit.layout.utils...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `prompt_toolkit-3.0.52/src/prompt_toolkit/layout/layout.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.718)
- **Top Global Matches:** file_cluster_5: 7.718, file_cluster_12: 8.272, file_cluster_0: 10.515
- **Magnitude:** 280.38 | **LOC:** 413 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **35** in-repo importer(s); it depends on **5**; blast radius 6.878; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (84.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.0%)
- **Documentation Coverage:** 28.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `focus` **(Defensive Guards)** (Impact: 42.0)
    * *Intent:* """ Focus the given UI element. `value` can be either: - a :class:`.UIControl` - a :class:`.Buffer` ...
  * `has_focus` **(Defensive Guards)** (Impact: 18.5)
    * *Intent:* """ Check whether the given control has the focus. :param value: :class:`.UIControl` or :class:`.Win...
  * `walk` **(Defensive Guards)** (Impact: 9.5)
    * *Intent:* """ Walk through layout, starting at this container. """
  * `get_buffer_by_name` **(Defensive Guards)** (Impact: 9.2)
    * *Intent:* """ Look in the layout for a buffer with the given name. Return `None` when nothing was found. """
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 7.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 84
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 32`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.878
  * `Betweenness (structural):` 0.001078 | `Closeness (structural):` 0.346907
  * `Imports (Out-Degree: 3):` .containers, .controls, __future__, prompt_toolkit.buffer, typing
  * `Imported By (In-Degree: 35):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `prompt_toolkit-3.0.52/src/prompt_toolkit/validation.py` (PYTHON) | Magnitude: 98.74 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Calls & Signatures With Arguments (args: 18), Function Declarations (func_start: 18)
- `prompt_toolkit-3.0.52/src/prompt_toolkit/layout/mouse_handlers.py` (PYTHON) | Magnitude: 28.2 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Calls & Signatures With Arguments (args: 5), Public / Exported Surface (api: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `prompt_toolkit-3.0.52/examples/ssh/asyncssh-server.py` (PYTHON) | Magnitude: 64.74 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Async & Concurrency (concurrency: 16), Imports & Includes (import: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `prompt_toolkit-3.0.52/examples/full-screen/hello-world.py` (PYTHON) | Magnitude: 10.2 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Variable Declarations (core_var_decl: 7), snake_case Names (design_snake_case: 7)
- `prompt_toolkit-3.0.52/examples/full-screen/simple-demos/cursorcolumn-cursorline.py` (PYTHON) | Magnitude: 12.22 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 8), State Mutation (state_mutation: 6), Imports & Includes (import: 6)
- `prompt_toolkit-3.0.52/examples/full-screen/simple-demos/horizontal-split.py` (PYTHON) | Magnitude: 11.2 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Space Indentation (indent_spaces: 9), State Mutation (state_mutation: 5), Imports & Includes (import: 5)
- `prompt_toolkit-3.0.52/examples/full-screen/simple-demos/vertical-split.py` (PYTHON) | Magnitude: 11.2 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Space Indentation (indent_spaces: 9), State Mutation (state_mutation: 5), Imports & Includes (import: 5)
- `prompt_toolkit-3.0.52/examples/full-screen/simple-demos/colorcolumn.py` (PYTHON) | Magnitude: 13.32 | Delta: **0.103** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 11), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `prompt_toolkit-3.0.52/src/prompt_toolkit/key_binding/key_processor.py` (PYTHON) | Magnitude: 429.84 | Delta: **0.131** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 254), Structural Keywords (return/def/void/export) (structural_boundaries: 89), State Mutation (state_mutation: 78), Branches & Conditionals (branch: 64)
- `prompt_toolkit-3.0.52/tests/test_completion.py` (PYTHON) | Magnitude: 422.7 | Delta: **0.152** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 295), Variable Declarations (core_var_decl: 141), snake_case Names (design_snake_case: 141), State Mutation (state_mutation: 140)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `prompt_toolkit-3.0.52/examples/full-screen/simple-demos/margins.py` (PYTHON) | Magnitude: 12.38 | Delta: **0.143** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Space Indentation (indent_spaces: 13), Variable Declarations (core_var_decl: 8), Imports & Includes (import: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `prompt_toolkit-3.0.52/src/prompt_toolkit/layout/processors.py` (PYTHON) | Magnitude: 762.26 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 577), Structural Keywords (return/def/void/export) (structural_boundaries: 166), State Mutation (state_mutation: 161), Variable Declarations (core_var_decl: 137)
- `prompt_toolkit-3.0.52/src/prompt_toolkit/layout/containers.py` (PYTHON) | Magnitude: 2278.16 | Delta: **0.162** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1623), Variable Declarations (core_var_decl: 436), State Mutation (state_mutation: 411), snake_case Names (design_snake_case: 369)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `prompt_toolkit-3.0.52/src/prompt_toolkit/shortcuts/choice_input.py` (PYTHON) | Magnitude: 85.8 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 181), Variable Declarations (core_var_decl: 82), snake_case Names (design_snake_case: 66), Structural Keywords (return/def/void/export) (structural_boundaries: 50)
- `prompt_toolkit-3.0.52/tests/test_widgets.py` (PYTHON) | Magnitude: 9.06 | Delta: **0.154** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 6), Imports & Includes (import: 4), Calls & Signatures With Arguments (args: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `prompt_toolkit-3.0.52/tests/test_vt100_output.py` (PYTHON) | Magnitude: 3.02 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Defensive Checks (assert/try/guards) (safety: 8), Space Indentation (indent_spaces: 8), Imports & Includes (import: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `prompt_toolkit-3.0.52/src/prompt_toolkit/formatted_text/utils.py` (PYTHON) | Magnitude: 49.98 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Branches & Conditionals (branch: 9), State Mutation (state_mutation: 8)
- `prompt_toolkit-3.0.52/src/prompt_toolkit/utils.py` (PYTHON) | Magnitude: 199.04 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 129), Structural Keywords (return/def/void/export) (structural_boundaries: 66), State Mutation (state_mutation: 34), Variable Declarations (core_var_decl: 26)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `prompt_toolkit-3.0.52/examples/print-text/true-color-demo.py` (PYTHON) | Magnitude: 14.5 | Delta: **0.15** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Print / Console Output (debug_prints: 5), Variable Declarations (core_var_decl: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `prompt_toolkit-3.0.52/src/prompt_toolkit/application/application.py` -> **Severity: 11.165** (Bridge: 0.1116 * Flux: 99.9985%)
- `prompt_toolkit-3.0.52/src/prompt_toolkit/shortcuts/prompt.py` -> **Severity: 9.446** (Bridge: 0.0945 * Flux: 99.9994%)
- `prompt_toolkit-3.0.52/src/prompt_toolkit/application/current.py` -> **Severity: 4.853** (Bridge: 0.0485 * Flux: 99.9996%)
- `prompt_toolkit-3.0.52/src/prompt_toolkit/key_binding/key_processor.py` -> **Severity: 3.514** (Bridge: 0.0351 * Flux: 100.0%)
- `prompt_toolkit-3.0.52/src/prompt_toolkit/buffer.py` -> **Severity: 3.335** (Bridge: 0.0333 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `prompt_toolkit-3.0.52/src/prompt_toolkit/key_binding/key_bindings.py` -> **Severity: 29.045** (Embedded: 0.3989 * Error Risk: 72.8093%)
- `prompt_toolkit-3.0.52/src/prompt_toolkit/utils.py` -> **Severity: 28.954** (Embedded: 0.4048 * Error Risk: 71.5221%)
- `prompt_toolkit-3.0.52/src/prompt_toolkit/key_binding/key_processor.py` -> **Severity: 28.883** (Embedded: 0.3649 * Error Risk: 79.1542%)
- `prompt_toolkit-3.0.52/src/prompt_toolkit/keys.py` -> **Severity: 28.065** (Embedded: 0.3343 * Error Risk: 83.9504%)
- `prompt_toolkit-3.0.52/src/prompt_toolkit/buffer.py` -> **Severity: 27.414** (Embedded: 0.3486 * Error Risk: 78.6464%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `prompt_toolkit-3.0.52/src/prompt_toolkit/key_binding/key_bindings.py` -> **Severity: 1920.813** (Blast Radius: 28.332 * Doc Risk: 67.7966%)
- `prompt_toolkit-3.0.52/src/prompt_toolkit/formatted_text/base.py` -> **Severity: 1911.994** (Blast Radius: 25.003 * Doc Risk: 76.4706%)
- `prompt_toolkit-3.0.52/src/prompt_toolkit/shortcuts/prompt.py` -> **Severity: 1589.445** (Blast Radius: 19.266 * Doc Risk: 82.5%)
- `prompt_toolkit-3.0.52/src/prompt_toolkit/filters/base.py` -> **Severity: 1564.195** (Blast Radius: 21.787 * Doc Risk: 71.7949%)
- `prompt_toolkit-3.0.52/src/prompt_toolkit/mouse_events.py` -> **Severity: 1383.5** (Blast Radius: 13.835 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 209 literal sites + 11 sites through wrappers = 220
- **`panics_and_aborts`:** 120 literal sites + 63 sites through wrappers = 183

- `get_by_name` (function, panics_and_aborts, primitive): 63 call sites in 4 files -- `prompt_toolkit-3.0.52/src/prompt_toolkit/key_binding/bindings/named_commands.py`
- `title` (function, debug_prints, primitive): 5 call sites in 1 files -- `prompt_toolkit-3.0.52/examples/print-text/html.py`
- `title` (function, debug_prints, primitive): 4 call sites in 1 files -- `prompt_toolkit-3.0.52/examples/print-text/ansi.py`
- `run` (function, debug_prints, primitive): 1 call sites in 1 files -- `prompt_toolkit-3.0.52/examples/full-screen/full-screen-demo.py`
- `run` (function, debug_prints, primitive): 1 call sites in 1 files -- `prompt_toolkit-3.0.52/src/prompt_toolkit/shortcuts/progress_bar/base.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 6566 call pairs -- scoped 56.6%, unique 0.0%, ambiguous 10.5%, external 32.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 6566 | 56.6% | 0.0% | 10.5% | 32.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 243 source files by call graph, 0 headers by include count, 56 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `prompt_toolkit-3.0.52/src/prompt_toolkit/key_binding/key_bindings.py` | 61 (+1 possible) | 61 | 62 |
| `prompt_toolkit-3.0.52/src/prompt_toolkit/layout/utils.py` | 61 | 137 | 243 |
| `prompt_toolkit-3.0.52/src/prompt_toolkit/layout/containers.py` | 41 | 52 | 117 |
| `prompt_toolkit-3.0.52/src/prompt_toolkit/formatted_text/html.py` | 39 | 38 | 45 |
| `prompt_toolkit-3.0.52/src/prompt_toolkit/application/application.py` | 38 (+15 possible) | 24 | 93 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 12 | 12 | 0 |
| typing_extensions | 5 | 5 | 0 |
| asyncssh | 2 | 2 | 0 |
| _typeshed | 1 | 1 | 0 |
| gevent | 1 | 1 | 0 |
| gobject | 1 | 1 | 0 |
| gtk | 1 | 1 | 0 |
| wcwidth | 1 | 1 | 0 |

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
