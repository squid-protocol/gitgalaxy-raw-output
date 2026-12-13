# ARCHITECTURAL_BRIEF: markdown-it-py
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
- **Scope:** 80 analyzed artifact(s), 4667 LOC.
- **Load-bearing artifact:** `markdown_it_py-4.0.0/markdown_it/common/utils.py` -- 19 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `markdown_it_py-4.0.0/markdown_it/main.py` -- pulls in 15 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `markdown_it_py-4.0.0/markdown_it/rules_block/list.py` at magnitude 410.28 (structural weight, not risk).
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
| Total Artifacts | 89 |
| Analyzed Artifacts (Scanned) | 80 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 9 |
| Total LOC | 4667 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 89.9% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.512 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.6108 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 57.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.4261 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 4 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 68 | 4323 | 85.0% |
| YAML | 9 | 344 | 11.2% |
| MARKDOWN | 3 | 0 | 3.8% |

## 4.1 SOURCE ENCODINGS
All 80 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 24%, Many-Argument Workhorses Files 20%, Compute Cores Files 19%, Large Core Modules (3) 10%, Declarative / Non-Code 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 77 | 96.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 3 | 3.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 9*

**Composition by Extension & Reason:**
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.markdown-it`: 1x Excluded (Unsupported Extension: '.markdown-it')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.ini`: 1x Excluded (Unsupported Extension: '.ini')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 84.3 | 35.3 | 38.8 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 93.2 | 58.9 | 69.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 5.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 19.5 | 2.5 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 96.0 | 22.0 | 19.7 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 19.0 | 0.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 71.5 | 100.0 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 23.1 | 0.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 54.2 | 60.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 27 | 13 | 2 | `markdown_it_py-4.0.0/markdown_it/common/utils.py` |
| cleanup | 5 | 4 | 0 | `markdown_it_py-4.0.0/markdown_it/common/normalize_url.py` |
| guards | 90 | 27 | 4 | `markdown_it_py-4.0.0/markdown_it/main.py` |
| danger | 132 | 27 | 6 | `markdown_it_py-4.0.0/markdown_it/main.py` |
| concurrency | 8 | 3 | 0 | `markdown_it_py-4.0.0/markdown_it/tree.py` |
| connectivity | 260 | 64 | 7 | `markdown_it_py-4.0.0/markdown_it/utils.py` |
| io | 19 | 6 | 0 | `markdown_it_py-4.0.0/.github/workflows/tests.yml` |
| crypto | 0 | 0 | 0 | - |
| ipc | 3 | 1 | 0 | `markdown_it_py-4.0.0/scripts/build_fuzzers.py` |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 74 | 16 | 3 | `markdown_it_py-4.0.0/markdown_it/rules_block/html_block.py` |
| events | 14 | 12 | 1 | `markdown_it_py-4.0.0/.github/dependabot.yml` |
| tests | 4 | 1 | 0 | `markdown_it_py-4.0.0/.github/workflows/tests.yml` |
| docs | 218 | 50 | 7 | `markdown_it_py-4.0.0/markdown_it/tree.py` |
| debt | 24 | 10 | 1 | `markdown_it_py-4.0.0/.github/ISSUE_TEMPLATE/bug_report.yml` |
| mutation | 2377 | 64 | 76 | `markdown_it_py-4.0.0/markdown_it/rules_block/list.py` |
| dead_code | 23 | 6 | 0 | `markdown_it_py-4.0.0/markdown_it/tree.py` |
| credential | 0 | 0 | 0 | - |
| threat | 4 | 4 | 0 | `markdown_it_py-4.0.0/markdown_it/_punycode.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 8 | 4 | 0 | `markdown_it_py-4.0.0/markdown_it/main.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `markdown_it_py-4.0.0/.github/workflows/tests.yml` (Hits: 9)
- `markdown_it_py-4.0.0/markdown_it/cli/parse.py` (Hits: 5)
- `markdown_it_py-4.0.0/.github/workflows/benchmark.yml` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **utils.py** (`markdown_it_py-4.0.0/markdown_it/common/utils.py`) — 19 inbound connections
2. **state_inline.py** (`markdown_it_py-4.0.0/markdown_it/rules_inline/state_inline.py`) — 16 inbound connections
3. **token.py** (`markdown_it_py-4.0.0/markdown_it/token.py`) — 14 inbound connections
4. **state_block.py** (`markdown_it_py-4.0.0/markdown_it/rules_block/state_block.py`) — 13 inbound connections
5. **utils.py** (`markdown_it_py-4.0.0/markdown_it/utils.py`) — 12 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **main.py** (`markdown_it_py-4.0.0/markdown_it/main.py`) — 15 outbound dependencies
2. **__init__.py** (`markdown_it_py-4.0.0/markdown_it/rules_inline/__init__.py`) — 15 outbound dependencies
3. **__init__.py** (`markdown_it_py-4.0.0/markdown_it/rules_block/__init__.py`) — 12 outbound dependencies
4. **parser_block.py** (`markdown_it_py-4.0.0/markdown_it/parser_block.py`) — 10 outbound dependencies
5. **parser_inline.py** (`markdown_it_py-4.0.0/markdown_it/parser_inline.py`) — 9 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `table` **(Many-Argument Workhorses)** (@ `markdown_it_py-4.0.0/markdown_it/rules_block/table.py`) -> Impact: **125.9** | LOC: 192
- `list_block` **(Many-Argument Workhorses)** (@ `markdown_it_py-4.0.0/markdown_it/rules_block/list.py`) -> Impact: **119.6** | LOC: 245
- `reference` **(Many-Argument Workhorses)** (@ `markdown_it_py-4.0.0/markdown_it/rules_block/reference.py`) -> Impact: **116.5** | LOC: 184
- `process_inlines` **(Many-Argument Workhorses)** (@ `markdown_it_py-4.0.0/markdown_it/rules_core/smartquotes.py`) -> Impact: **105.4** | LOC: 168
- `blockquote` **(Many-Argument Workhorses)** (@ `markdown_it_py-4.0.0/markdown_it/rules_block/blockquote.py`) -> Impact: **99.4** | LOC: 288
- `image` **(Many-Argument Workhorses)** (@ `markdown_it_py-4.0.0/markdown_it/rules_inline/image.py`) -> Impact: **76.3** | LOC: 140
- `link` **(Many-Argument Workhorses)** (@ `markdown_it_py-4.0.0/markdown_it/rules_inline/link.py`) -> Impact: **69.5** | LOC: 143
- `processDelimiters` **(Many-Argument Workhorses)** (@ `markdown_it_py-4.0.0/markdown_it/rules_inline/balance_pairs.py`) -> Impact: **49.2** | LOC: 117
  * *Intent:* """For each opening emphasis-like marker find a matching closing one."""
- `linkify` **(Compute Cores)** (@ `markdown_it_py-4.0.0/markdown_it/rules_core/linkify.py`) -> Impact: **48.8** | LOC: 127
  * *Intent:* """Rule for identifying plain-text links."""
- `parseLinkDestination` **(Many-Argument Workhorses)** (@ `markdown_it_py-4.0.0/markdown_it/helpers/parse_link_destination.py`) -> Impact: **47.4** | LOC: 67

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `markdown_it_py-4.0.0/markdown_it/rules_block` | 13 | 2360.3 | 58.94% | 1.22% |
| `markdown_it_py-4.0.0/markdown_it/rules_inline` | 16 | 1657.6 | 58.98% | 0.0% |
| `markdown_it_py-4.0.0/markdown_it` | 13 | 1578.86 | 31.05% | 9.79% |
| `markdown_it_py-4.0.0/markdown_it/rules_core` | 9 | 602.76 | 32.7% | 1.77% |
| `markdown_it_py-4.0.0/markdown_it/helpers` | 4 | 280.54 | 40.67% | 0.0% |
| `markdown_it_py-4.0.0/markdown_it/common` | 6 | 249.64 | 13.05% | 19.24% |
| `markdown_it_py-4.0.0/markdown_it/cli` | 2 | 60.54 | 14.93% | 0.0% |
| `markdown_it_py-4.0.0/.github/ISSUE_TEMPLATE` | 3 | 43.86 | 3.26% | 45.92% |
| `markdown_it_py-4.0.0/.github/workflows` | 3 | 39.58 | 2.84% | 0.0% |
| `markdown_it_py-4.0.0/scripts` | 2 | 35.0 | 10.37% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `markdown_it_py-4.0.0/.github/ISSUE_TEMPLATE/bug_report.yml` -> **99.9999%** Exposure
- `markdown_it_py-4.0.0/markdown_it/tree.py` -> **99.6395%** Exposure
- `markdown_it_py-4.0.0/markdown_it/common/normalize_url.py` -> **97.0688%** Exposure
- `markdown_it_py-4.0.0/.github/ISSUE_TEMPLATE/enhancement.yml` -> **37.7541%** Exposure
- `markdown_it_py-4.0.0/markdown_it/common/utils.py` -> **18.3429%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `markdown_it_py-4.0.0/markdown_it/common/html_re.py` -> **100.0%** Exposure
- `markdown_it_py-4.0.0/markdown_it/common/normalize_url.py` -> **100.0%** Exposure
- `markdown_it_py-4.0.0/markdown_it/common/utils.py` -> **100.0%** Exposure
- `markdown_it_py-4.0.0/markdown_it/helpers/parse_link_destination.py` -> **100.0%** Exposure
- `markdown_it_py-4.0.0/markdown_it/helpers/parse_link_label.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `markdown_it_py-4.0.0/markdown_it/tree.py` -> **16** Orphaned Functions | **0** Duplicates
- `markdown_it_py-4.0.0/markdown_it/common/normalize_url.py` -> **3** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `128` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `markdown_it_py-4.0.0/markdown_it/rules_block/list.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.473)
- **Top Global Matches:** file_cluster_8: 7.473, file_cluster_6: 9.533, file_cluster_4: 17.953
- **Magnitude:** 410.28 | **LOC:** 346 | **CtrlFlow:** 32.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 5.679; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `list_block` **(Many-Argument Workhorses)** (Impact: 119.6)
  * `skipOrderedListMarker` **(Compute Cores)** (Impact: 23.2)
    * *Intent:* # Search `\d+[.)][\n ]`, returns next pos after marker on success # or -1 on fail.
  * `skipBulletListMarker` **(Defensive Guards)** (Impact: 8.0)
    * *Intent:* # Search `[-+*][\n ]`, returns next pos after marker on success # or -1 on fail.
  * `markTightParagraphs` **(Compute Cores)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 76 instances
* *State Mutation (weighted view):* 244
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 92`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.679
  * `Betweenness (structural):` 4.6e-05 | `Closeness (structural):` 0.111402
  * `Imports (Out-Degree: 2):` ..common.utils, .state_block, logging
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/rules_block/table.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.637)
- **Top Global Matches:** file_cluster_8: 7.637, file_cluster_6: 17.444, file_cluster_3: 20.488
- **Magnitude:** 372.74 | **LOC:** 251 | **CtrlFlow:** 32.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 5.679; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (92.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `table` **(Many-Argument Workhorses)** (Impact: 125.9)
  * `escapedSplit` **(Compute Cores)** (Impact: 8.5)
  * `getLine` **(Parameter Forwarders)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 71 instances
* *State Mutation (weighted view):* 230
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 88`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.679
  * `Betweenness (structural):` 4.6e-05 | `Closeness (structural):` 0.111402
  * `Imports (Out-Degree: 2):` ..common.utils, .state_block, __future__, re
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/rules_block/reference.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.158)
- **Top Global Matches:** file_cluster_3: 6.158, file_cluster_8: 20.828, file_cluster_6: 33.773
- **Magnitude:** 371.5 | **LOC:** 236 | **CtrlFlow:** 32.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 5.679; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (92.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `reference` **(Many-Argument Workhorses)** (Impact: 116.5)
  * `getNextLine` **(Compute Cores)** (Impact: 17.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 77 instances
* *State Mutation (weighted view):* 232
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 78`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.679
  * `Betweenness (structural):` 4.6e-05 | `Closeness (structural):` 0.111402
  * `Imports (Out-Degree: 2):` ..common.utils, .state_block, logging
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/rules_block/blockquote.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 4.983)
- **Top Global Matches:** file_cluster_1: 4.983, file_cluster_3: 48.168, file_cluster_8: 70.018
- **Magnitude:** 347.88 | **LOC:** 300 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 5.679; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `blockquote` **(Many-Argument Workhorses)** (Impact: 99.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 73 instances
* *State Mutation (weighted view):* 244
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 98`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.679
  * `Betweenness (structural):` 4.6e-05 | `Closeness (structural):` 0.111402
  * `Imports (Out-Degree: 2):` ..common.utils, .state_block, __future__, logging
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/rules_block/state_block.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.687)
- **Top Global Matches:** file_cluster_12: 6.687, file_cluster_5: 7.296, file_cluster_7: 9.22
- **Magnitude:** 297.6 | **LOC:** 262 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **7**; blast radius 42.417; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (69.3%)
- **Documentation Coverage:** 15.3846% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getLines` **(Many-Argument Workhorses)** (Impact: 36.4)
    * *Intent:* """Cut lines range from source."""
  * `__init__` **(Many-Argument Workhorses)** (Impact: 29.3)
  * `skipCharsBack` **(Compute Cores)** (Impact: 9.4)
    * *Intent:* """Skip character code reverse from given position - 1."""
  * `skipCharsStrBack` **(Compute Cores)** (Impact: 9.4)
    * *Intent:* """Skip character string reverse from given position - 1."""
  * `skipSpacesBack` **(Compute Cores)** (Impact: 8.4)
    * *Intent:* """Skip spaces from given position in reverse."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 40 instances
* *State Mutation (weighted view):* 148
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 68`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 42.417
  * `Betweenness (structural):` 0.115756 | `Closeness (structural):` 0.16163
  * `Imports (Out-Degree: 5):` ..common.utils, ..ruler, ..token, ..utils, __future__, markdown_it.main, typing
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/renderer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.24)
- **Top Global Matches:** file_cluster_4: 8.24, file_cluster_5: 9.967, file_cluster_12: 10.106
- **Magnitude:** 296.2 | **LOC:** 337 | **CtrlFlow:** 24.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 9.472; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.9%), Connectivity (formerly Api Exposure) (57.6%)
- **Documentation Coverage:** 94.1176% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `renderToken` **(Many-Argument Workhorses)** (Impact: 44.7)
  * `fence` **(Many-Argument Workhorses)** (Impact: 24.6)
  * `renderInlineAsText` **(Many-Argument Workhorses)** (Impact: 17.0)
  * `render` **(Many-Argument Workhorses)** (Impact: 14.5)
  * `renderInline` **(Many-Argument Workhorses)** (Impact: 9.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 116
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 40`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.472
  * `Betweenness (structural):` 0.00357 | `Closeness (structural):` 0.174638
  * `Imports (Out-Degree: 3):` .common.utils, .token, .utils, __future__, collections.abc, inspect, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/main.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.944)
- **Top Global Matches:** file_cluster_5: 6.944, file_cluster_7: 9.854, file_cluster_12: 10.467
- **Magnitude:** 257.28 | **LOC:** 351 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **15**; blast radius 55.101; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (62.0%)
- **Documentation Coverage:** 47.619% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `configure` **(Many-Argument Workhorses)** (Impact: 23.9)
  * `enable` **(Many-Argument Workhorses)** (Impact: 15.6)
  * `disable` **(Many-Argument Workhorses)** (Impact: 15.1)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 10.6)
  * `parse` **(Defensive Guards)** (Impact: 9.1)
    * *Intent:* """Parse the source string to a token stream :param src: source string :param env: environment sandb...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 102
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 38`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 55.101
  * `Betweenness (structural):` 0.392892 | `Closeness (structural):` 0.234975
  * `Imports (Out-Degree: 11):` .common, .helpers, .parser_block, .parser_core, .parser_inline, .presets, .renderer, .rules_core.state_core...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/rules_core/smartquotes.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.2)
- **Top Global Matches:** file_cluster_8: 9.2, file_cluster_6: 18.454, file_cluster_3: 20.781
- **Magnitude:** 252.3 | **LOC:** 203 | **CtrlFlow:** 42.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 6.053; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_inlines` **(Many-Argument Workhorses)** (Impact: 105.4)
  * `smartquotes` **(Compute Cores)** (Impact: 8.9)
  * `replaceAt` **(Defensive Guards)** (Impact: 2.2)
    * *Intent:* # When the index is negative, the behavior is different from the js version. # But basically, the in...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 130
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 48`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.053
  * `Betweenness (structural):` 0.000352 | `Closeness (structural):` 0.11275
  * `Imports (Out-Degree: 3):` ..common.utils, ..token, .state_core, __future__, re, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/tree.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 5.719)
- **Top Global Matches:** file_cluster_5: 5.719, file_cluster_12: 8.576, file_cluster_7: 9.792
- **Magnitude:** 243.94 | **LOC:** 334 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 5.214; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.7%)
- **Documentation Coverage:** 34.4828% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pretty` **(Many-Argument Workhorses)** (Impact: 21.2)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 16.1)
  * `_set_children_from_tokens` **(Stateful Encapsulated Methods)** (Impact: 13.3)
    * *Intent:* """Convert the token stream to a tree structure and set the resulting nodes as children of `self`.""...
  * `recursive_collect_tokens` **(Defensive Guards)** (Impact: 11.0)
  * `to_tokens` **(Generic / Templated Code)** (Impact: 9.4)
    * *Intent:* """Recover the linear token stream."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 30`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 26`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.214
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` .token, __future__, collections.abc, textwrap, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `markdown_it_py-4.0.0/markdown_it/ruler.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.209)
- **Top Global Matches:** file_cluster_5: 6.209, file_cluster_12: 8.114, file_cluster_0: 9.765
- **Magnitude:** 219.8 | **LOC:** 276 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **7**; blast radius 35.402; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.6%), Connectivity (formerly Api Exposure) (60.7%)
- **Documentation Coverage:** 73.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `enable` **(Generic / Templated Code)** (Impact: 15.2)
  * `disable` **(Many-Argument Workhorses)** (Impact: 15.2)
  * `__compile__` **(Compute Cores)** (Impact: 13.6)
    * *Intent:* """Build rules lookup cache"""
  * `before` **(Many-Argument Workhorses)** (Impact: 8.5)
  * `after` **(Many-Argument Workhorses)** (Impact: 8.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 88
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 38`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 35.402
  * `Betweenness (structural):` 0.006005 | `Closeness (structural):` 0.297468
  * `Imports (Out-Degree: 2):` .utils, __future__, collections.abc, dataclasses, markdown_it, typing, warnings
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/rules_inline/link.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 4.848)
- **Top Global Matches:** file_cluster_1: 4.848, file_cluster_3: 48.156, file_cluster_8: 70.012
- **Magnitude:** 217.32 | **LOC:** 150 | **CtrlFlow:** 38.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 5.966; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (93.2%), Complexity Load (formerly Cognitive Load) (82.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `link` **(Many-Argument Workhorses)** (Impact: 69.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 145
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 51`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.966
  * `Betweenness (structural):` 4.6e-05 | `Closeness (structural):` 0.116996
  * `Imports (Out-Degree: 2):` ..common.utils, .state_inline
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/rules_inline/image.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.144)
- **Top Global Matches:** file_cluster_1: 5.144, file_cluster_3: 48.175, file_cluster_8: 70.021
- **Magnitude:** 215.16 | **LOC:** 149 | **CtrlFlow:** 41.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 5.966; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (92.1%), Complexity Load (formerly Cognitive Load) (84.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `image` **(Many-Argument Workhorses)** (Impact: 76.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 136
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 46`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.966
  * `Betweenness (structural):` 0.00029 | `Closeness (structural):` 0.116996
  * `Imports (Out-Degree: 3):` ..common.utils, ..token, .state_inline, __future__
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/rules_inline/strikethrough.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.377)
- **Top Global Matches:** file_cluster_9: 7.377, file_cluster_12: 8.742, file_cluster_15: 10.86
- **Magnitude:** 169.48 | **LOC:** 128 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 5.966; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.1%), Complexity Load (formerly Cognitive Load) (53.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 20.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_postProcess` **(Many-Argument Workhorses)** (Impact: 20.3)
  * `tokenize` **(Compute Cores)** (Impact: 12.5)
    * *Intent:* """Insert each marker as a separate text token, and add it to delimiter list"""
  * `postProcess` **(Defensive Guards)** (Impact: 7.9)
    * *Intent:* """Walk through delimiter list and replace text tokens with tags."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 125
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 47`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.966
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.116996
  * `Imports (Out-Degree: 1):` .state_inline, __future__
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/rules_core/linkify.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.943)
- **Top Global Matches:** file_cluster_1: 5.943, file_cluster_3: 48.222, file_cluster_8: 70.038
- **Magnitude:** 164.98 | **LOC:** 150 | **CtrlFlow:** 26.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 6.053; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.6%), Complexity Load (formerly Cognitive Load) (67.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `linkify` **(Compute Cores)** (Impact: 48.8)
    * *Intent:* """Rule for identifying plain-text links."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 113
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 51`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.053
  * `Betweenness (structural):` 0.000352 | `Closeness (structural):` 0.11275
  * `Imports (Out-Degree: 3):` ..common.utils, ..token, .state_core, __future__, re, typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/rules_inline/balance_pairs.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 7.758)
- **Top Global Matches:** file_cluster_3: 7.758, file_cluster_8: 20.872, file_cluster_6: 33.565
- **Magnitude:** 155.96 | **LOC:** 139 | **CtrlFlow:** 37.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 5.966; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (59.1%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `processDelimiters` **(Many-Argument Workhorses)** (Impact: 49.2)
    * *Intent:* """For each opening emphasis-like marker find a matching closing one."""
  * `link_pairs` **(Compute Cores)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 97
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 35`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.966
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.116996
  * `Imports (Out-Degree: 1):` .state_inline, __future__
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/rules_inline/state_inline.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 11.878)
- **Top Global Matches:** file_cluster_6: 11.878, file_cluster_8: 15.934, file_cluster_4: 16.581
- **Magnitude:** 150.16 | **LOC:** 166 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **16** in-repo importer(s); it depends on **9**; blast radius 60.555; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.6%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `scanDelims` **(Many-Argument Workhorses)** (Impact: 40.4)
    * *Intent:* """ Scan a sequence of emphasis-like markers, and determine whether it can start an emphasis sequenc...
  * `push` **(Many-Argument Workhorses)** (Impact: 10.3)
    * *Intent:* """Push new token to "stream". If pending text exists - flush it as text token """
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 4.0)
  * `pushPending` **(Parameter Forwarders)** (Impact: 1.8)
  * `__repr__` **(Parameter Forwarders)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 83
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 45`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 60.555
  * `Betweenness (structural):` 0.154217 | `Closeness (structural):` 0.199729
  * `Imports (Out-Degree: 5):` ..common.utils, ..ruler, ..token, ..utils, __future__, collections, dataclasses, markdown_it...
  * `Imported By (In-Degree: 16):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/common/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.099)
- **Top Global Matches:** file_cluster_15: 6.099, file_cluster_0: 8.135, file_cluster_16: 8.52
- **Magnitude:** 136.08 | **LOC:** 314 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **5**; blast radius 69.418; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (83.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.9%)
- **Documentation Coverage:** 42.1053% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `isValidEntityCode` **(Compute Cores)** (Impact: 20.8)
    * *Intent:* # broken sequence if c >= 0xD800 and c <= 0xDFFF: return False # never used if c >= 0xFDD0 and c <= ...
  * `replaceEntityPattern` **(Type Conversions)** (Impact: 11.2)
    * *Intent:* """Convert HTML entity patterns, see https://spec.commonmark.org/0.30/#entity-references """
  * `unescapeAll` **(Compute Cores)** (Impact: 6.2)
  * `isWhiteSpace` **(Compute Cores)** (Impact: 4.5)
  * `normalizeReference` **(I/O & Config Routines)** (Impact: 3.4)
    * *Intent:* """Helper to unify [reference labels]."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`
* *Risk/State:* State Mutation `state_mutation: 23`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 69.418
  * `Betweenness (structural):` 0.007709 | `Closeness (structural):` 0.307701
  * `Imports (Out-Degree: 1):` .entities, __future__, re, typing, unicodedata
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.349)
- **Top Global Matches:** file_cluster_5: 7.349, file_cluster_7: 9.122, file_cluster_12: 10.473
- **Magnitude:** 135.84 | **LOC:** 187 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **5**; blast radius 75.149; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (96.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read_fixture_file` **(Compute Cores)** (Impact: 9.5)
  * `__setitem__` **(Parameter Forwarders)** (Impact: 2.1)
  * `__init__` **(Encapsulated Accessors)** (Impact: 1.8)
    * *Intent:* # Note: ideally we would probably just remove attribute access entirely, # but we keep it for backwa...
  * `__getitem__` **(Parameter Forwarders)** (Impact: 1.8)
  * `__delitem__` **(Parameter Forwarders)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 24`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 30`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 25`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 75.149
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.366567
  * `Imports (Out-Degree: 0):` __future__, collections.abc, pathlib, typing, typing_extensions
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/rules_inline/emphasis.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.325)
- **Top Global Matches:** file_cluster_8: 6.325, file_cluster_6: 17.025, file_cluster_3: 19.96
- **Magnitude:** 124.12 | **LOC:** 103 | **CtrlFlow:** 31.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 5.966; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.3%), Complexity Load (formerly Cognitive Load) (54.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 20.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_postProcess` **(Many-Argument Workhorses)** (Impact: 30.4)
  * `tokenize` **(Compute Cores)** (Impact: 8.4)
    * *Intent:* """Insert each marker as a separate text token, and add it to delimiter list"""
  * `postProcess` **(Compute Cores)** (Impact: 6.0)
    * *Intent:* """Walk through delimiter list and replace text tokens with tags."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 28`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.966
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.116996
  * `Imports (Out-Degree: 1):` .state_inline, __future__
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/token.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.595)
- **Top Global Matches:** file_cluster_5: 8.595, file_cluster_7: 10.333, file_cluster_14: 10.554
- **Magnitude:** 119.9 | **LOC:** 179 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **5**; blast radius 56.93; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (76.1%)
- **Documentation Coverage:** 30.4348% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `as_dict` **(Many-Argument Workhorses)** (Impact: 39.3)
  * `attrJoin` **(Defensive Guards)** (Impact: 8.7)
    * *Intent:* """Join value to existing attribute via space. Or create new attribute if not exists. Useful to oper...
  * `from_dict` **(Generic / Templated Code)** (Impact: 5.5)
    * *Intent:* """Convert a dict to a Token."""
  * `convert_attrs` **(Type Conversions)** (Impact: 4.7)
    * *Intent:* """Convert Token.attrs set as ``None`` or ``[[key, value], ...]`` to a dict. This improves compatibi...
  * `attrIndex` **(Type Conversions)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 13`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 56.93
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.351617
  * `Imports (Out-Degree: 0):` __future__, collections.abc, dataclasses, typing, warnings
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/parser_inline.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.926)
- **Top Global Matches:** file_cluster_9: 7.926, file_cluster_0: 8.389, file_cluster_15: 9.299
- **Magnitude:** 115.38 | **LOC:** 149 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 9.472; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (77.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (34.1%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tokenize` **(Compute Cores)** (Impact: 15.4)
    * *Intent:* """Generate tokens for input range."""
  * `skipToken` **(Compute Cores)** (Impact: 14.2)
    * *Intent:* """Skip single token by running all rules in validation mode; returns `True` if any rule reported su...
  * `parse` **(Generic / Templated Code)** (Impact: 5.4)
  * `__init__` **(Compute Cores)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 25`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 9`
* *Defense:* Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.472
  * `Betweenness (structural):` 0.113004 | `Closeness (structural):` 0.1705
  * `Imports (Out-Degree: 6):` .ruler, .rules_inline, .rules_inline.state_inline, .token, .utils, __future__, collections.abc, markdown_it...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/rules_block/fence.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.019)
- **Top Global Matches:** file_cluster_1: 5.019, file_cluster_3: 48.166, file_cluster_8: 70.014
- **Magnitude:** 110.86 | **LOC:** 102 | **CtrlFlow:** 27.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 5.679; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.1%), Complexity Load (formerly Cognitive Load) (75.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fence` **(Many-Argument Workhorses)** (Impact: 42.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.679
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.111402
  * `Imports (Out-Degree: 1):` .state_block, logging
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/helpers/parse_link_destination.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.579)
- **Top Global Matches:** file_cluster_3: 6.579, file_cluster_8: 20.445, file_cluster_6: 33.327
- **Magnitude:** 110.14 | **LOC:** 84 | **CtrlFlow:** 36.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 7.898; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.8%), Complexity Load (formerly Cognitive Load) (70.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseLinkDestination` **(Many-Argument Workhorses)** (Impact: 47.4)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 22`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.898
  * `Betweenness (structural):` 0.000162 | `Closeness (structural):` 0.139543
  * `Imports (Out-Degree: 1):` ..common.utils
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/rules_block/lheading.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.488)
- **Top Global Matches:** file_cluster_9: 7.488, file_cluster_12: 12.119, file_cluster_16: 13.331
- **Magnitude:** 107.48 | **LOC:** 87 | **CtrlFlow:** 25.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 5.679; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.2%), Complexity Load (formerly Cognitive Load) (73.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lheading` **(Many-Argument Workhorses)** (Impact: 37.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 30`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.679
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.111402
  * `Imports (Out-Degree: 1):` .state_block, logging
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `markdown_it_py-4.0.0/markdown_it/rules_inline/backticks.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 4.936)
- **Top Global Matches:** file_cluster_1: 4.936, file_cluster_3: 48.158, file_cluster_8: 70.01
- **Magnitude:** 100.86 | **LOC:** 73 | **CtrlFlow:** 31.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 5.966; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.2%), Complexity Load (formerly Cognitive Load) (76.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `backtick` **(Many-Argument Workhorses)** (Impact: 30.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 24`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.966
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.116996
  * `Imports (Out-Degree: 1):` .state_inline, re
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `markdown_it_py-4.0.0/markdown_it/_punycode.py` (PYTHON) | Magnitude: 48.7 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 20), Space Indentation (indent_spaces: 20), Variable Declarations (core_var_decl: 10), State Mutation (state_mutation: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `markdown_it_py-4.0.0/markdown_it/rules_block/code.py` (PYTHON) | Magnitude: 34.94 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 9), State Mutation (state_mutation: 9), Branches & Conditionals (branch: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `markdown_it_py-4.0.0/markdown_it/rules_block/__init__.py` (PYTHON) | Magnitude: 17.52 | Delta: **0.193** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 24), Imports & Includes (import: 12), Space Indentation (indent_spaces: 12), Public / Exported Surface (api: 1)
- `markdown_it_py-4.0.0/markdown_it/rules_inline/__init__.py` (PYTHON) | Magnitude: 17.62 | Delta: **0.207** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 28), Space Indentation (indent_spaces: 15), Imports & Includes (import: 14), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `markdown_it_py-4.0.0/markdown_it/rules_core/__init__.py` (PYTHON) | Magnitude: 17.36 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Imports & Includes (import: 8), Space Indentation (indent_spaces: 8), Public / Exported Surface (api: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `markdown_it_py-4.0.0/markdown_it/rules_inline/html_inline.py` (PYTHON) | Magnitude: 52.46 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 14), State Mutation (state_mutation: 10), Branches & Conditionals (branch: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `markdown_it_py-4.0.0/markdown_it/main.py` -> **Severity: 39.289** (Bridge: 0.3929 * Flux: 100.0%)
- `markdown_it_py-4.0.0/markdown_it/rules_inline/state_inline.py` -> **Severity: 15.422** (Bridge: 0.1542 * Flux: 100.0%)
- `markdown_it_py-4.0.0/markdown_it/rules_block/state_block.py` -> **Severity: 11.576** (Bridge: 0.1158 * Flux: 100.0%)
- `markdown_it_py-4.0.0/markdown_it/parser_inline.py` -> **Severity: 11.3** (Bridge: 0.113 * Flux: 100.0%)
- `markdown_it_py-4.0.0/markdown_it/parser_block.py` -> **Severity: 10.408** (Bridge: 0.1041 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `markdown_it_py-4.0.0/markdown_it/utils.py` -> **Severity: 29.325** (Embedded: 0.3666 * Error Risk: 80.0%)
- `markdown_it_py-4.0.0/markdown_it/token.py` -> **Severity: 28.129** (Embedded: 0.3516 * Error Risk: 80.0%)
- `markdown_it_py-4.0.0/markdown_it/ruler.py` -> **Severity: 21.889** (Embedded: 0.2975 * Error Risk: 73.5837%)
- `markdown_it_py-4.0.0/markdown_it/main.py` -> **Severity: 18.798** (Embedded: 0.235 * Error Risk: 80.0%)
- `markdown_it_py-4.0.0/markdown_it/common/utils.py` -> **Severity: 18.123** (Embedded: 0.3077 * Error Risk: 58.8983%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `markdown_it_py-4.0.0/markdown_it/utils.py` -> **Severity: 5009.936** (Blast Radius: 75.149 * Doc Risk: 66.6667%)
- `markdown_it_py-4.0.0/markdown_it/rules_inline/state_inline.py` -> **Severity: 3633.3** (Blast Radius: 60.555 * Doc Risk: 60.0%)
- `markdown_it_py-4.0.0/markdown_it/rules_core/state_core.py` -> **Severity: 3443.4** (Blast Radius: 34.434 * Doc Risk: 100.0%)
- `markdown_it_py-4.0.0/markdown_it/common/utils.py` -> **Severity: 2922.866** (Blast Radius: 69.418 * Doc Risk: 42.1053%)
- `markdown_it_py-4.0.0/markdown_it/main.py` -> **Severity: 2623.855** (Blast Radius: 55.101 * Doc Risk: 47.619%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 11 literal sites + 1 sites through wrappers = 12

- `print_heading` (function, debug_prints, primitive): 1 call sites in 1 files -- `markdown_it_py-4.0.0/markdown_it/cli/parse.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 648 call pairs -- scoped 37.8%, unique 0.0%, ambiguous 5.2%, external 56.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 648 | 37.8% | 0.0% | 5.2% | 56.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 58 source files by call graph, 0 headers by include count, 22 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `markdown_it_py-4.0.0/markdown_it/common/utils.py` | 19 | 28 | 17 |
| `markdown_it_py-4.0.0/markdown_it/ruler.py` | 12 | 23 | 23 |
| `markdown_it_py-4.0.0/markdown_it/rules_block/state_block.py` | 12 | 14 | 1 |
| `markdown_it_py-4.0.0/markdown_it/rules_inline/state_inline.py` | 3 (+9 possible) | 4 | 0 |
| `markdown_it_py-4.0.0/markdown_it/token.py` | 3 (+1 possible) | 5 | 4 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| linkify_it | 1 | 1 | 0 |
| mdurl | 1 | 1 | 0 |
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
