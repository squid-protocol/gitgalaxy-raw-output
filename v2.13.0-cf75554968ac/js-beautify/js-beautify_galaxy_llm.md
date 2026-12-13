# ARCHITECTURAL_BRIEF: js-beautify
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
- **Scope:** 40 analyzed artifact(s), 9842 LOC.
- **Load-bearing artifact:** `package/js/src/core/pattern.js` -- 4 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `package/js/lib/cli.js` -- pulls in 8 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `package/js/lib/beautifier.js` at magnitude 5938.7 (structural weight, not risk).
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
| Total Artifacts | 46 |
| Analyzed Artifacts (Scanned) | 40 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 6 |
| Total LOC | 9842 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 87.0% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.495 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0262 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.5534 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 4 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 38 | 9842 | 95.0% |
| MARKDOWN | 1 | 0 | 2.5% |
| PLAINTEXT | 1 | 0 | 2.5% |

## 4.1 SOURCE ENCODINGS
All 40 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Parameter Forwarders Files 30%, Large Core Modules (3) 25%, Compute Cores Files 20%, Data / Markup / Trivial 15%, State Mutators Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 38 | 95.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 5.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 6*

**Composition by Extension & Reason:**
- `.js`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 1694 LOC), 1x Excluded (Machine-Generated Source Code Signature: 3243 LOC)
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.6 | 58.5 | 65.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 85.8 | 60.4 | 64.9 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 79.3 | 12.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 27.0 | 2.5 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 60.2 | 23.3 | 21.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 82.7 | 100.0 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 29.0 | 8.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 86.8 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 0 | 0 | 0 | - |
| cleanup | 0 | 0 | 0 | - |
| guards | 52 | 6 | 2 | `package/js/lib/cli.js` |
| danger | 68 | 8 | 4 | `package/js/lib/cli.js` |
| concurrency | 0 | 0 | 0 | - |
| connectivity | 140 | 27 | 7 | `package/js/lib/beautifier.js` |
| io | 14 | 2 | 0 | `package/js/lib/cli.js` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 381 | 24 | 22 | `package/js/lib/beautifier.js` |
| events | 6 | 2 | 0 | `package/js/lib/cli.js` |
| tests | 70 | 6 | 8 | `package/js/lib/unpackers/javascriptobfuscator_unpacker.js` |
| docs | 47 | 2 | 0 | `package/js/lib/beautifier.js` |
| debt | 69 | 7 | 2 | `package/js/lib/cli.js` |
| mutation | 4249 | 37 | 171 | `package/js/lib/beautifier.js` |
| dead_code | 81 | 17 | 4 | `package/js/lib/beautifier.js` |
| credential | 0 | 0 | 0 | - |
| threat | 5 | 2 | 0 | `package/js/lib/beautifier.js` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `package/js/lib/cli.js` (Hits: 7)
- `package/js/src/cli.js` (Hits: 7)
- `package/README.md` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **pattern.js** (`package/js/src/core/pattern.js`) — 4 inbound connections
2. **cli.js** (`package/js/lib/cli.js`) — 3 inbound connections
3. **directives.js** (`package/js/src/core/directives.js`) — 3 inbound connections
4. **inputscanner.js** (`package/js/src/core/inputscanner.js`) — 3 inbound connections
5. **options.js** (`package/js/src/core/options.js`) — 3 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **cli.js** (`package/js/lib/cli.js`) — 8 outbound dependencies
2. **cli.js** (`package/js/src/cli.js`) — 8 outbound dependencies
3. **tokenizer.js** (`package/js/src/javascript/tokenizer.js`) — 6 outbound dependencies
4. **beautifier.js** (`package/js/src/javascript/beautifier.js`) — 5 outbound dependencies
5. **tokenizer.js** (`package/js/src/core/tokenizer.js`) — 4 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `handle_word` **(Compute Cores)** (@ `package/js/lib/beautifier.js`) -> Impact: **232.1** | LOC: 229
- `handle_word` **(Compute Cores)** (@ `package/js/src/javascript/beautifier.js`) -> Impact: **232.1** | LOC: 229
- `beautify` **(I/O & Config Routines)** (@ `package/js/lib/beautifier.js`) -> Impact: **165.2** | LOC: 384
  * *Intent:* /*_____________________--------------------_____________________*/
- `beautify` **(I/O & Config Routines)** (@ `package/js/src/css/beautifier.js`) -> Impact: **165.2** | LOC: 384
  * *Intent:* /*_____________________--------------------_____________________*/
- `handle_operator` **(Compute Cores)** (@ `package/js/lib/beautifier.js`) -> Impact: **120.0** | LOC: 194
- `handle_operator` **(Compute Cores)** (@ `package/js/src/javascript/beautifier.js`) -> Impact: **120.0** | LOC: 194
- `_set_tag_position` **(Many-Argument Workhorses)** (@ `package/js/lib/beautifier.js`) -> Impact: **117.3** | LOC: 93
- `_set_tag_position` **(Many-Argument Workhorses)** (@ `package/js/src/html/beautifier.js`) -> Impact: **117.3** | LOC: 93
- `handle_start_expr` **(Compute Cores)** (@ `package/js/lib/beautifier.js`) -> Impact: **98.2** | LOC: 126
- `handle_start_expr` **(Compute Cores)** (@ `package/js/src/javascript/beautifier.js`) -> Impact: **98.2** | LOC: 126

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `package/js/lib` | 2 | 6363.68 | 76.81% | 16.24% |
| `package/js/src/javascript` | 4 | 2378.3 | 68.87% | 6.12% |
| `package/js/src/html` | 4 | 1627.24 | 66.32% | 2.34% |
| `package/js/src/core` | 10 | 1423.2 | 87.2% | 0.0% |
| `package/js/src/css` | 4 | 504.94 | 43.47% | 2.67% |
| `package/js/src` | 2 | 440.24 | 39.39% | 6.21% |
| `package/js/lib/unpackers` | 4 | 179.98 | 45.36% | 48.69% |
| `package/js/src/unpackers` | 4 | 179.98 | 45.36% | 48.69% |
| `package/js/bin` | 3 | 32.08 | 0.0% | 0.0% |
| `package/js` | 1 | 23.4 | 42.4% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `package/js/lib/unpackers/myobfuscate_unpacker.js` -> **79.35%** Exposure
- `package/js/src/unpackers/myobfuscate_unpacker.js` -> **79.35%** Exposure
- `package/js/lib/unpackers/javascriptobfuscator_unpacker.js` -> **50.0%** Exposure
- `package/js/src/unpackers/javascriptobfuscator_unpacker.js` -> **50.0%** Exposure
- `package/js/lib/unpackers/urlencode_unpacker.js` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `package/js/lib/beautifier.js` -> **100.0%** Exposure
- `package/js/lib/unpackers/javascriptobfuscator_unpacker.js` -> **100.0%** Exposure
- `package/js/src/core/directives.js` -> **100.0%** Exposure
- `package/js/src/core/inputscanner.js` -> **100.0%** Exposure
- `package/js/src/core/options.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `package/js/lib/beautifier.js` -> **0** Orphaned Functions | **10** Duplicates
- `package/js/lib/unpackers/javascriptobfuscator_unpacker.js` -> **2** Orphaned Functions | **0** Duplicates
- `package/js/lib/unpackers/myobfuscate_unpacker.js` -> **2** Orphaned Functions | **0** Duplicates
- `package/js/src/unpackers/javascriptobfuscator_unpacker.js` -> **2** Orphaned Functions | **0** Duplicates
- `package/js/src/unpackers/myobfuscate_unpacker.js` -> **2** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `12` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `package/js/lib/beautifier.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.505)
- **Top Global Matches:** file_cluster_4: 7.505, file_cluster_6: 11.965, file_cluster_15: 12.124
- **Magnitude:** 5938.7 | **LOC:** 6134 | **CtrlFlow:** 38.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_word` **(Compute Cores)** (Impact: 232.1)
  * `beautify` **(I/O & Config Routines)** (Impact: 165.2)
    * *Intent:* /*_____________________--------------------_____________________*/
  * `handle_operator` **(Compute Cores)** (Impact: 120.0)
  * `_set_tag_position` **(Many-Argument Workhorses)** (Impact: 117.3)
  * `handle_start_expr` **(Compute Cores)** (Impact: 98.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 810 instances
* *State Mutation (weighted view):* 2807
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 970`, Structural Keywords (return/def/void/export) `structural_boundaries: 617`, Calls & Signatures With Arguments `args: 278`, Function Declarations `func_start: 251`
* *Risk/State:* State Mutation `state_mutation: 1187`, Commented-Out Code `dead_code: 22`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 7`, Duplicated Logic `duplicate_logic: 10`
* *Architecture:* Public / Exported Surface `api: 48`
* *Defense:* Documentation Blocks `doc: 46`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 13.561
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/js/src/javascript/beautifier.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.161)
- **Top Global Matches:** file_cluster_6: 7.161, file_cluster_4: 10.889, file_cluster_8: 15.821
- **Magnitude:** 1649.72 | **LOC:** 1481 | **CtrlFlow:** 53.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 25.03; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_word` **(Compute Cores)** (Impact: 232.1)
  * `handle_operator` **(Compute Cores)** (Impact: 120.0)
  * `handle_start_expr` **(Compute Cores)** (Impact: 98.2)
  * `handle_start_block` **(Compute Cores)** (Impact: 88.6)
  * `handle_token` **(Compute Cores)** (Impact: 59.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 193 instances
* *State Mutation (weighted view):* 617
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 352`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 43`
* *Risk/State:* State Mutation `state_mutation: 231`, Commented-Out Code `dead_code: 13`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 8`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 25.03
  * `Betweenness (structural):` 0.029577 | `Closeness (structural):` 0.056587
  * `Imports (Out-Degree: 4):` output, token, acorn, options, tokenizer
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/js/src/html/beautifier.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.648)
- **Top Global Matches:** file_cluster_6: 6.648, file_cluster_4: 11.407, file_cluster_8: 14.633
- **Magnitude:** 1140.64 | **LOC:** 921 | **CtrlFlow:** 45.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 25.03; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.2%), Guard Balance (formerly Safety Score) (80.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_set_tag_position` **(Many-Argument Workhorses)** (Impact: 117.3)
  * `_do_optional_end_element` **(Compute Cores)** (Impact: 83.1)
  * `_print_custom_beatifier_text` **(Many-Argument Workhorses)** (Impact: 61.1)
  * `_handle_inside_tag` **(Many-Argument Workhorses)** (Impact: 58.4)
  * `TagOpenParserToken` **(Many-Argument Workhorses)** (Impact: 53.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 135 instances
* *State Mutation (weighted view):* 474
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 171`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`
* *Risk/State:* State Mutation `state_mutation: 204`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 25.03
  * `Betweenness (structural):` 0.024854 | `Closeness (structural):` 0.056587
  * `Imports (Out-Degree: 3):` output, options, tokenizer
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/js/src/javascript/tokenizer.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.909)
- **Top Global Matches:** file_cluster_6: 7.909, file_cluster_8: 11.335, file_cluster_4: 15.002
- **Magnitude:** 645.8 | **LOC:** 587 | **CtrlFlow:** 41.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 18.88; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_read_string_recursive` **(Many-Argument Workhorses)** (Impact: 60.6)
    * *Intent:* // handle string //
  * `_read_non_javascript` **(Compute Cores)** (Impact: 41.3)
  * `unescape_string` **(Compute Cores)** (Impact: 37.3)
  * `_read_xml` **(Compute Cores)** (Impact: 28.0)
  * `_read_singles` **(Compute Cores)** (Impact: 26.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 88 instances
* *State Mutation (weighted view):* 289
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 109`, Structural Keywords (return/def/void/export) `structural_boundaries: 88`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 19`
* *Risk/State:* State Mutation `state_mutation: 113`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 18.88
  * `Betweenness (structural):` 0.021255 | `Closeness (structural):` 0.054656
  * `Imports (Out-Degree: 5):` directives, inputscanner, pattern, templatablepattern, tokenizer, acorn
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/js/src/core/output.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.331)
- **Top Global Matches:** file_cluster_15: 7.331, file_cluster_10: 7.441, file_cluster_11: 7.669
- **Magnitude:** 478.18 | **LOC:** 420 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 31.29; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.3%), Guard Balance (formerly Safety Score) (85.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ensure_empty_line_above` **(Compute Cores)** (Impact: 11.1)
  * `trim` **(Compute Cores)** (Impact: 9.2)
  * `get_code` **(Compute Cores)** (Impact: 8.3)
  * `IndentStringCache` **(State Mutators)** (Impact: 7.8)
  * `add_new_line` **(Compute Cores)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 86 instances
* *State Mutation (weighted view):* 309
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`
* *Risk/State:* State Mutation `state_mutation: 137`
* *Architecture:* Public / Exported Surface `api: 10`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 31.29
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.098485
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/js/src/css/beautifier.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.018)
- **Top Global Matches:** file_cluster_4: 8.018, file_cluster_6: 9.437, file_cluster_9: 13.686
- **Magnitude:** 455.8 | **LOC:** 548 | **CtrlFlow:** 42.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 25.03; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `beautify` **(I/O & Config Routines)** (Impact: 165.2)
    * *Intent:* /*_____________________--------------------_____________________*/
  * `foundNestedPseudoClass` **(Compute Cores)** (Impact: 12.2)
    * *Intent:* // Nested pseudo-class if we are insideRule // and the next special character found opens // a new b...
  * `eatString` **(Compute Cores)** (Impact: 9.2)
  * `eatWhitespace` **(Compute Cores)** (Impact: 9.2)
    * *Intent:* // Skips any white space in the source text from the current position. // When allowAtLeastOneNewLin...
  * `Beautifier` **(State Mutators)** (Impact: 4.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 74 instances
* *State Mutation (weighted view):* 237
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 89`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 25.03
  * `Betweenness (structural):` 0.013045 | `Closeness (structural):` 0.056587
  * `Imports (Out-Degree: 4):` directives, inputscanner, output, options
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/js/src/html/tokenizer.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.378)
- **Top Global Matches:** file_cluster_4: 8.378, file_cluster_9: 9.153, file_cluster_15: 10.801
- **Magnitude:** 447.86 | **LOC:** 390 | **CtrlFlow:** 37.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 20.653; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_read_control_flows` **(Compute Cores)** (Impact: 29.5)
  * `_read_attribute` **(Compute Cores)** (Impact: 27.4)
  * `_get_next_token` **(Compute Cores)** (Impact: 23.7)
  * `_read_close` **(Compute Cores)** (Impact: 21.7)
  * `_read_open_handlebars` **(Compute Cores)** (Impact: 19.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 59 instances
* *State Mutation (weighted view):* 197
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 17`
* *Risk/State:* State Mutation `state_mutation: 79`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 5`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.653
  * `Betweenness (structural):` 0.022605 | `Closeness (structural):` 0.054656
  * `Imports (Out-Degree: 4):` directives, pattern, templatablepattern, tokenizer
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/js/lib/cli.js` (JAVASCRIPT | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.719)
- **Top Global Matches:** file_cluster_4: 5.719, file_cluster_6: 10.462, file_cluster_15: 10.836
- **Magnitude:** 424.98 | **LOC:** 713 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 48.139; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.5%), Guard Balance (formerly Safety Score) (64.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `checkFiles` **(Compute Cores)** (Impact: 35.5)
  * `set_file_editorconfig_opts` **(Many-Argument Workhorses)** (Impact: 31.5)
  * `getOutputType` **(Compute Cores)** (Impact: 18.6)
  * `processInputSync` **(Compute Cores)** (Impact: 18.5)
    * *Intent:* // main iterator, {cfg} passed as thisArg of forEach call
  * `interpret` **(Defensive Guards)** (Impact: 17.5)
    * *Intent:* // var cli = require('js-beautify/cli'); cli.interpret();
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Cascading Flux:* 54 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 200
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 75`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 92`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 2`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 48.139
  * `Betweenness (structural):` 0.048583 | `Closeness (structural):` 0.076923
  * `Imports (Out-Degree: 2):` package.json, index, config-chain, editorconfig, fs, glob, nopt, path
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/js/src/cli.js` (JAVASCRIPT | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.714)
- **Top Global Matches:** file_cluster_4: 5.714, file_cluster_6: 10.46, file_cluster_15: 10.83
- **Magnitude:** 423.98 | **LOC:** 713 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 13.561; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.5%), Guard Balance (formerly Safety Score) (64.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `checkFiles` **(Compute Cores)** (Impact: 35.5)
  * `set_file_editorconfig_opts` **(Many-Argument Workhorses)** (Impact: 31.5)
  * `getOutputType` **(Compute Cores)** (Impact: 18.6)
  * `processInputSync` **(Compute Cores)** (Impact: 18.5)
    * *Intent:* // main iterator, {cfg} passed as thisArg of forEach call
  * `interpret` **(Defensive Guards)** (Impact: 17.5)
    * *Intent:* // var cli = require('js-beautify/cli'); cli.interpret();
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Cascading Flux:* 54 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 200
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 75`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 92`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 1`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.561
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` package.json, index, config-chain, editorconfig, fs, glob, nopt, path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/js/src/core/inputscanner.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.224)
- **Top Global Matches:** file_cluster_15: 7.224, file_cluster_10: 7.819, file_cluster_11: 8.325
- **Magnitude:** 218.0 | **LOC:** 193 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 26.585; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.3%), Guard Balance (formerly Safety Score) (83.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_regexp` **(Compute Cores)** (Impact: 12.9)
  * `read` **(Compute Cores)** (Impact: 12.7)
  * `__match` **(Compute Cores)** (Impact: 9.3)
    * *Intent:* // This is a JavaScript only helper function (not in python) // Javascript doesn't have a match meth...
  * `test` **(Compute Cores)** (Impact: 9.2)
  * `readUntil` **(Compute Cores)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 121
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`
* *Risk/State:* State Mutation `state_mutation: 47`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 10`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 26.585
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.121557
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/js/src/core/templatablepattern.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.947)
- **Top Global Matches:** file_cluster_4: 7.947, file_cluster_6: 9.845, file_cluster_15: 13.322
- **Magnitude:** 189.18 | **LOC:** 217 | **CtrlFlow:** 27.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 21.159; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_read_template` **(Compute Cores)** (Impact: 32.6)
  * `__set_templated_pattern` **(I/O & Config Routines)** (Impact: 9.6)
  * `read` **(I/O & Config Routines)** (Impact: 8.2)
  * `TemplatablePattern` **(Compute Cores)** (Impact: 4.8)
    * *Intent:* // This lets templates appear anywhere we would do a readUntil // The cost is higher but it is pay t...
  * `read_options` **(Parameter Forwarders)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 118
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 48`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.159
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.080247
  * `Imports (Out-Degree: 1):` pattern
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/js/src/core/options.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.927)
- **Top Global Matches:** file_cluster_15: 6.927, file_cluster_10: 7.693, file_cluster_16: 8.69
- **Magnitude:** 163.68 | **LOC:** 194 | **CtrlFlow:** 23.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 92.459; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get_selection_list` **(Compute Cores)** (Impact: 12.9)
  * `_get_array` **(Compute Cores)** (Impact: 12.7)
  * `_mergeOpts` **(Compute Cores)** (Impact: 11.3)
    * *Intent:* // merges child options up with the parent options object // Example: obj = {a: 1, b: {a: 2}} // mer...
  * `Options` **(Many-Argument Workhorses)** (Impact: 9.1)
  * `_get_number` **(Compute Cores)** (Impact: 5.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 83
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 37`
* *Architecture:* Public / Exported Surface `api: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 92.459
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.131282
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/js/src/core/tokenizer.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.874)
- **Top Global Matches:** file_cluster_15: 6.874, file_cluster_10: 7.545, file_cluster_11: 7.575
- **Magnitude:** 95.82 | **LOC:** 141 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 21.159; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.2%), Guard Balance (formerly Safety Score) (75.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tokenize` **(I/O & Config Routines)** (Impact: 10.2)
  * `_get_next_token` **(Compute Cores)** (Impact: 5.6)
  * `Tokenizer` **(State Mutators)** (Impact: 3.9)
  * `_create_token` **(Parameter Forwarders)** (Impact: 2.0)
  * `_is_closing` **(Parameter Forwarders)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 34`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.159
  * `Betweenness (structural):` 0.022267 | `Closeness (structural):` 0.080247
  * `Imports (Out-Degree: 4):` inputscanner, token, tokenstream, whitespacepattern
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/js/src/core/whitespacepattern.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.914)
- **Top Global Matches:** file_cluster_15: 6.914, file_cluster_10: 7.397, file_cluster_11: 7.422
- **Magnitude:** 84.92 | **LOC:** 106 | **CtrlFlow:** 13.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 18.057; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.4%), Guard Balance (formerly Safety Score) (80.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__split` **(Compute Cores)** (Impact: 7.9)
  * `WhitespacePattern` **(State Mutators)** (Impact: 5.7)
  * `read` **(I/O & Config Routines)** (Impact: 4.8)
  * `__set_whitespace_patterns` **(State Mutators)** (Impact: 2.2)
  * `matching` **(Parameter Forwarders)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 57
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.057
  * `Betweenness (structural):` 0.000675 | `Closeness (structural):` 0.073906
  * `Imports (Out-Degree: 1):` pattern
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/js/src/javascript/options.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 5.821)
- **Top Global Matches:** file_cluster_9: 5.821, file_cluster_15: 12.064, file_cluster_16: 12.302
- **Magnitude:** 74.56 | **LOC:** 94 | **CtrlFlow:** 25.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 30.348; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.3%), Guard Balance (formerly Safety Score) (82.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Options` **(Compute Cores)** (Impact: 19.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 25`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 30.348
  * `Betweenness (structural):` 0.002924 | `Closeness (structural):` 0.069231
  * `Imports (Out-Degree: 1):` options
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/js/src/core/tokenstream.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.063)
- **Top Global Matches:** file_cluster_10: 7.063, file_cluster_11: 7.42, file_cluster_15: 8.165
- **Magnitude:** 67.62 | **LOC:** 79 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 18.057; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.3%), Guard Balance (formerly Safety Score) (77.9%), Connectivity (formerly Api Exposure) (50.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `peek` **(Compute Cores)** (Impact: 6.1)
  * `add` **(State Mutators)** (Impact: 3.2)
  * `next` **(Interface Declarations)** (Impact: 2.4)
  * `TokenStream` **(State Mutators)** (Impact: 1.8)
  * `restart` **(State Mutators)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 20`
* *Architecture:* Public / Exported Surface `api: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.057
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.073906
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/js/lib/unpackers/javascriptobfuscator_unpacker.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.102)
- **Top Global Matches:** file_cluster_15: 7.102, file_cluster_10: 7.557, file_cluster_13: 8.763
- **Magnitude:** 67.6 | **LOC:** 133 | **CtrlFlow:** 13.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (63.4%), Guard Balance (formerly Safety Score) (61.8%), Debt Markers (formerly Tech Debt) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_smart_split` **(Compute Cores)** (Impact: 9.7)
  * `unpack` **(Compute Cores)** (Impact: 6.4)
  * `run_tests` **(Annotated & Test Methods)** (Impact: 3.9)
  * `_fix_quotes` **(Parameter Forwarders)** (Impact: 3.2)
  * `_unescape` **(Parameter Forwarders)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 14`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* None
* *Defense:* Test Assertions `test: 14`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 13.561
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/js/src/unpackers/javascriptobfuscator_unpacker.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.102)
- **Top Global Matches:** file_cluster_15: 7.102, file_cluster_10: 7.557, file_cluster_13: 8.763
- **Magnitude:** 67.6 | **LOC:** 133 | **CtrlFlow:** 13.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (63.4%), Guard Balance (formerly Safety Score) (61.8%), Debt Markers (formerly Tech Debt) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_smart_split` **(Compute Cores)** (Impact: 9.7)
  * `unpack` **(Compute Cores)** (Impact: 6.4)
  * `run_tests` **(Annotated & Test Methods)** (Impact: 3.9)
  * `_fix_quotes` **(Parameter Forwarders)** (Impact: 3.2)
  * `_unescape` **(Parameter Forwarders)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 14`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* None
* *Defense:* Test Assertions `test: 14`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 13.561
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/js/src/core/pattern.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.107)
- **Top Global Matches:** file_cluster_10: 7.107, file_cluster_11: 7.261, file_cluster_15: 7.623
- **Magnitude:** 67.0 | **LOC:** 95 | **CtrlFlow:** 5.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); blast radius 54.491; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.6%), Guard Balance (formerly Safety Score) (74.9%), Connectivity (formerly Api Exposure) (60.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Pattern` **(State Mutators)** (Impact: 4.2)
  * `read` **(Interface Declarations)** (Impact: 3.4)
  * `until_after` **(Parameter Forwarders)** (Impact: 1.8)
  * `until` **(Parameter Forwarders)** (Impact: 1.8)
  * `starting_with` **(Parameter Forwarders)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 41
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 54.491
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.113174
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/js/lib/unpackers/myobfuscate_unpacker.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.906)
- **Top Global Matches:** file_cluster_15: 6.906, file_cluster_10: 7.732, file_cluster_16: 9.145
- **Magnitude:** 49.84 | **LOC:** 120 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (79.3%), Guard Balance (formerly Safety Score) (65.5%), Complexity Load (formerly Cognitive Load) (64.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unpack` **(Defensive Guards)** (Impact: 10.2)
  * `eval` **(Compute Cores)** (Impact: 6.6)
  * `detect` **(Compute Cores)** (Impact: 6.1)
  * `run_tests` **(Parameter Forwarders)** (Impact: 3.1)
  * `starts_with` **(Parameter Forwarders)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 6 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 7`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 13.561
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/js/src/unpackers/myobfuscate_unpacker.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.906)
- **Top Global Matches:** file_cluster_15: 6.906, file_cluster_10: 7.732, file_cluster_16: 9.145
- **Magnitude:** 49.84 | **LOC:** 120 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (79.3%), Guard Balance (formerly Safety Score) (65.5%), Complexity Load (formerly Cognitive Load) (64.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unpack` **(Defensive Guards)** (Impact: 10.2)
  * `eval` **(Compute Cores)** (Impact: 6.6)
  * `detect` **(Compute Cores)** (Impact: 6.1)
  * `run_tests` **(Parameter Forwarders)** (Impact: 3.1)
  * `starts_with` **(Parameter Forwarders)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 6 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 7`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 13.561
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/js/lib/unpackers/p_a_c_k_e_r_unpacker.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.174)
- **Top Global Matches:** file_cluster_12: 7.174, file_cluster_10: 8.06, file_cluster_15: 8.374
- **Magnitude:** 39.0 | **LOC:** 120 | **CtrlFlow:** 9.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (59.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (36.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unpack_chunk` **(Defensive Guards)** (Impact: 6.7)
  * `run_tests` **(Parameter Forwarders)** (Impact: 4.5)
  * `unpack` **(Parameter Forwarders)** (Impact: 3.3)
  * `get_chunks` **(Parameter Forwarders)** (Impact: 3.0)
  * `detect` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 5 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 7`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 13.561
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/js/src/unpackers/p_a_c_k_e_r_unpacker.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.174)
- **Top Global Matches:** file_cluster_12: 7.174, file_cluster_10: 8.06, file_cluster_15: 8.374
- **Magnitude:** 39.0 | **LOC:** 120 | **CtrlFlow:** 9.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (59.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (36.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unpack_chunk` **(Defensive Guards)** (Impact: 6.7)
  * `run_tests` **(Parameter Forwarders)** (Impact: 4.5)
  * `unpack` **(Parameter Forwarders)** (Impact: 3.3)
  * `get_chunks` **(Parameter Forwarders)** (Impact: 3.0)
  * `detect` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 5 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 7`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 13.561
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/js/src/core/directives.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.087)
- **Top Global Matches:** file_cluster_15: 7.087, file_cluster_10: 7.636, file_cluster_2: 8.826
- **Magnitude:** 37.7 | **LOC:** 63 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 26.478; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (75.4%), Guard Balance (formerly Safety Score) (65.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Directives` **(State Mutators)** (Impact: 5.6)
  * `get_directives` **(Compute Cores)** (Impact: 5.0)
  * `readIgnored` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 26.478
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.115385
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/js/src/css/options.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.363)
- **Top Global Matches:** file_cluster_15: 6.363, file_cluster_2: 6.802, file_cluster_17: 7.635
- **Magnitude:** 30.4 | **LOC:** 57 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 30.348; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (75.4%), Guard Balance (formerly Safety Score) (64.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Options` **(Compute Cores)** (Impact: 8.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 30.348
  * `Betweenness (structural):` 0.002924 | `Closeness (structural):` 0.069231
  * `Imports (Out-Degree: 1):` options
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `package/js/src/core/output.js` (JAVASCRIPT) | Magnitude: 478.18 | Delta: **0.11** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 244), State Mutation (state_mutation: 137), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Branches & Conditionals (branch: 44)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `package/js/src/index.js` -> **Severity: 7.795** (Bridge: 0.085 * Flux: 91.6827%)
- `package/js/index.js` -> **Severity: 7.422** (Bridge: 0.0742 * Flux: 99.9994%)
- `package/js/lib/cli.js` -> **Severity: 4.858** (Bridge: 0.0486 * Flux: 99.9995%)
- `package/js/src/javascript/beautifier.js` -> **Severity: 2.958** (Bridge: 0.0296 * Flux: 100.0%)
- `package/js/src/html/beautifier.js` -> **Severity: 2.485** (Bridge: 0.0249 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `package/js/src/core/inputscanner.js` -> **Severity: 10.136** (Embedded: 0.1216 * Error Risk: 83.3874%)
- `package/js/src/core/options.js` -> **Severity: 10.076** (Embedded: 0.1313 * Error Risk: 76.7499%)
- `package/js/src/core/pattern.js` -> **Severity: 8.477** (Embedded: 0.1132 * Error Risk: 74.9009%)
- `package/js/src/core/output.js` -> **Severity: 8.447** (Embedded: 0.0985 * Error Risk: 85.7724%)
- `package/js/src/core/directives.js` -> **Severity: 7.525** (Embedded: 0.1154 * Error Risk: 65.2165%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `package/js/src/core/options.js` -> **Severity: 9245.9** (Blast Radius: 92.459 * Doc Risk: 100.0%)
- `package/js/src/core/pattern.js` -> **Severity: 5449.1** (Blast Radius: 54.491 * Doc Risk: 100.0%)
- `package/js/lib/cli.js` -> **Severity: 4813.9** (Blast Radius: 48.139 * Doc Risk: 100.0%)
- `package/js/src/index.js` -> **Severity: 4737.7** (Blast Radius: 47.377 * Doc Risk: 100.0%)
- `package/js/src/html/options.js` -> **Severity: 3212.1** (Blast Radius: 32.121 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1755 call pairs -- scoped 14.5%, unique 0.0%, ambiguous 0.1%, external 85.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 1755 | 14.5% | 0.0% | 0.1% | 85.4% |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| config-chain | 2 | 2 | 0 |
| editorconfig | 2 | 2 | 0 |
| glob | 2 | 2 | 0 |
| nopt | 2 | 2 | 0 |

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
