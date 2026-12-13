# ARCHITECTURAL_BRIEF: zls
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/zigtools/zls.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 130 analyzed artifact(s), 58116 LOC.
- **Load-bearing artifact:** `src/zls.zig` -- 24 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/zls.zig` -- pulls in 35 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/analysis.zig` at magnitude 4178.78 (structural weight, not risk).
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
| Total Artifacts | 134 |
| Analyzed Artifacts (Scanned) | 130 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 4 |
| Total LOC | 58116 |
| Volatility Index | 0.046 |
| % Scanned of codebase = | 97.0% |
| Dominant Lang | ZIG |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3938 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.5278 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 20.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.3084 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 4 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| ZIG | 106 | 49527 | 81.5% |
| JSON | 10 | 451 | 7.7% |
| YAML | 6 | 246 | 4.6% |
| MARKDOWN | 3 | 0 | 2.3% |
| XML | 2 | 0 | 1.5% |
| NIX | 2 | 103 | 1.5% |
| HTML | 1 | 7789 | 0.8% |

## 4.1 SOURCE ENCODINGS
All 130 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 42%, Data / Markup / Trivial 23%, Declarative / Non-Code 14%, State Mutators Files 7%, Many-Argument Workhorses Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 127 | 97.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 3 | 2.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 4*

**Composition by Extension & Reason:**
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 38.5 | 5.7 | 3.2 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 91.2 | 26.4 | 32.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 2.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.6 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 19.7 | 3.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 46.9 | 1.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 16.7 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 9.5 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 14.2 | 1.8 | 0.6 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 23.9 | 15.9 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 60.5 | 83.3 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 818 | 70 | 17 | `src/analyser/InternPool.zig` |
| cleanup | 692 | 56 | 11 | `src/DocumentStore.zig` |
| guards | 8550 | 80 | 148 | `src/analysis.zig` |
| danger | 1230 | 76 | 27 | `src/analyser/InternPool.zig` |
| concurrency | 199 | 15 | 2 | `src/analyser/InternPool.zig` |
| connectivity | 988 | 78 | 17 | `src/analysis.zig` |
| io | 86 | 4 | 0 | `src/tools/langref.html.in` |
| crypto | 0 | 0 | 0 | - |
| ipc | 4 | 3 | 0 | `src/build_runner/shared.zig` |
| time | 0 | 0 | 0 | - |
| serialization | 4 | 3 | 0 | `src/DocumentStore.zig` |
| regex | 0 | 0 | 0 | - |
| events | 34 | 15 | 1 | `tests/analysis_check.zig` |
| tests | 802 | 35 | 18 | `tests/lsp_features/completion.zig` |
| docs | 1222 | 66 | 28 | `src/analyser/InternPool.zig` |
| debt | 251 | 50 | 7 | `src/analyser/InternPool.zig` |
| mutation | 9876 | 109 | 171 | `src/analysis.zig` |
| dead_code | 75 | 29 | 1 | `tests/analysis/capture.zig` |
| credential | 7 | 3 | 0 | `build.zig.zon` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 237 | 30 | 3 | `src/analyser/InternPool.zig` |
| ui | 50 | 1 | 0 | `src/tools/langref.html.in` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **2.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `src/tools/langref.html.in` (Hits: 78)
- `.github/workflows/artifacts.yml` (Hits: 5)
- `src/build_runner/shared.zig` (Hits: 2)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **zls.zig** (`src/zls.zig`) — 24 inbound connections
2. **offsets.zig** (`src/offsets.zig`) — 22 inbound connections
3. **ast.zig** (`src/ast.zig`) — 17 inbound connections
4. **tracy.zig** (`src/tracy.zig`) — 17 inbound connections
5. **DocumentStore.zig** (`src/DocumentStore.zig`) — 15 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **zls.zig** (`src/zls.zig`) — 35 outbound dependencies
2. **Server.zig** (`src/Server.zig`) — 28 outbound dependencies
3. **tests.zig** (`tests/tests.zig`) — 19 outbound dependencies
4. **DocumentStore.zig** (`src/DocumentStore.zig`) — 14 outbound dependencies
5. **completions.zig** (`src/features/completions.zig`) — 13 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `resolveTypeOfNodeUncached` **(Many-Argument Workhorses)** (@ `src/analysis.zig`) -> Impact: **449.5** | LOC: 1092
- `resolvePeerTypes` **(Many-Argument Workhorses)** (@ `src/analyser/InternPool.zig`) -> Impact: **290.8** | LOC: 495
- `main` **(Defensive Guards)** (@ `src/build_runner/build_runner.zig`) -> Impact: **275.0** | LOC: 437
- `getPositionContext` **(Many-Argument Workhorses)** (@ `src/analysis.zig`) -> Impact: **233.7** | LOC: 291
  * *Intent:* /// Given a byte index in a document (typically cursor offset), classify what kind of entity is at that index. /// /// Classification is based on the ...
- `resolveExpressionTypeFromAncestors` **(Many-Argument Workhorses)** (@ `src/analysis.zig`) -> Impact: **213.5** | LOC: 424
- `writeNodeTokens` **(Many-Argument Workhorses)** (@ `src/features/semantic_tokens.zig`) -> Impact: **198.3** | LOC: 675
- `getFieldAccessType` **(Many-Argument Workhorses)** (@ `src/analysis.zig`) -> Impact: **171.7** | LOC: 215
- `initializeHandler` **(Many-Argument Workhorses)** (@ `src/Server.zig`) -> Impact: **164.2** | LOC: 244
- `getSignatureInfo` **(Many-Argument Workhorses)** (@ `src/features/signature_help.zig`) -> Impact: **142.4** | LOC: 252
- `testCompletionWithOptions` **(Many-Argument Workhorses)** (@ `tests/lsp_features/completion.zig`) -> Impact: **131.4** | LOC: 229

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src` | 20 | 10466.44 | 10.93% | 4.03% |
| `src/features` | 13 | 4509.42 | 14.09% | 4.93% |
| `src/analyser` | 8 | 2463.9 | 8.2% | 3.94% |
| `src/build_runner` | 3 | 1104.18 | 18.55% | 2.73% |
| `tests/lsp_features` | 13 | 903.66 | 2.72% | 0.0% |
| `tests` | 9 | 596.08 | 4.32% | 0.0% |
| `tests/analysis` | 25 | 429.52 | 2.46% | 0.0% |
| `tests/utility` | 3 | 305.22 | 2.57% | 0.0% |
| `__monolith__` | 7 | 232.88 | 1.21% | 0.0% |
| `tests/build_runner_cases` | 16 | 148.76 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `.github/ISSUE_TEMPLATE/bug.yml` -> **99.9978%** Exposure
- `.github/workflows/prepare_release_payload.zig` -> **23.1244%** Exposure
- `src/features/diagnostics.zig` -> **18.8978%** Exposure
- `src/DocumentScope.zig` -> **16.5889%** Exposure
- `src/analyser/segmented_list.zig` -> **12.2798%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/analyser/segmented_list.zig` -> **99.9892%** Exposure
- `src/tools/config_gen.zig` -> **98.5157%** Exposure
- `src/ast.zig` -> **98.3683%** Exposure
- `src/build_runner/build_runner.zig` -> **98.2542%** Exposure
- `src/features/signature_help.zig` -> **95.5794%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/analysis/capture.zig` -> **12** Orphaned Functions | **0** Duplicates
- `tests/analysis/assign_destructure.zig` -> **7** Orphaned Functions | **0** Duplicates
- `tests/analysis/optional.zig` -> **7** Orphaned Functions | **0** Duplicates
- `tests/analysis/either.zig` -> **3** Orphaned Functions | **2** Duplicates
- `tests/analysis/generics.zig` -> **5** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `3` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `324` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/analysis.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.58)
- **Top Global Matches:** file_cluster_4: 7.58, file_cluster_6: 10.817, file_cluster_12: 13.285
- **Magnitude:** 4178.78 | **LOC:** 7016 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 46.9%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **12**; blast radius 13.787; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Connectivity (formerly Api Exposure) (88.5%), Mutation Surface (formerly State Flux) (65.4%), Guard Balance (formerly Safety Score) (32.2%)
- **Documentation Coverage:** 84.0841% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolveTypeOfNodeUncached` **(Many-Argument Workhorses)** (Impact: 449.5)
  * `getPositionContext` **(Many-Argument Workhorses)** (Impact: 233.7)
    * *Intent:* /// Given a byte index in a document (typically cursor offset), classify what kind of entity is at t...
  * `resolveExpressionTypeFromAncestors` **(Many-Argument Workhorses)** (Impact: 213.5)
  * `getFieldAccessType` **(Many-Argument Workhorses)** (Impact: 171.7)
  * `rawStringify` **(Many-Argument Workhorses)** (Impact: 125.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 150 instances
* *Manual Memory Allocation (weighted view):* 19
* *State Mutation (weighted view):* 463
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1356`, Structural Keywords (return/def/void/export) `structural_boundaries: 1369`, Calls & Signatures With Arguments `args: 197`, Function Declarations `func_start: 197`, Class / Struct Declarations `class_start: 37`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 54`, State Mutation `state_mutation: 163`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 15`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 168`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1439`, Documentation Blocks `doc: 111`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.787
  * `Betweenness (structural):` 0.011298 | `Closeness (structural):` 0.191111
  * `Imports (Out-Degree: 9):` DocumentScope.zig, DocumentStore.zig, Uri.zig, InternPool.zig, error_msg.zig, ast.zig, builtin, references.zig...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `src/analyser/InternPool.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.639)
- **Top Global Matches:** file_cluster_4: 8.639, file_cluster_12: 9.898, file_cluster_15: 11.852
- **Magnitude:** 1837.9 | **LOC:** 5361 | **CtrlFlow:** 11.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **5**; blast radius 18.599; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (77.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (69.2%), Guard Balance (formerly Safety Score) (31.6%), Mutation Surface (formerly State Flux) (26.8%)
- **Documentation Coverage:** 76.2273% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolvePeerTypes` **(Many-Argument Workhorses)** (Impact: 290.8)
  * `printInternal` **(Many-Argument Workhorses)** (Impact: 114.4)
  * `coerce` **(Many-Argument Workhorses)** (Impact: 112.9)
    * *Intent:* // --------------------------------------------- // UTILITY // -------------------------------------...
  * `coerceInMemoryAllowed` **(Many-Argument Workhorses)** (Impact: 96.6)
    * *Intent:* /// If types have the same representation in runtime memory /// * int/float: same number of bits ///...
  * `eqlCustom` **(Many-Argument Workhorses)** (Impact: 94.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 47 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 153
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 455`, Structural Keywords (return/def/void/export) `structural_boundaries: 572`, Calls & Signatures With Arguments `args: 134`, Function Declarations `func_start: 113`, Class / Struct Declarations `class_start: 68`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 107`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 59`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 25`
* *Architecture:* Public / Exported Surface `api: 130`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1050`, Documentation Blocks `doc: 166`, Test Assertions `test: 48`, Locks & Synchronization `sync_locks: 80`, Resource Cleanup (close/free/dispose) `cleanup: 63`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.599
  * `Betweenness (structural):` 0.003886 | `Closeness (structural):` 0.141406
  * `Imports (Out-Degree: 3):` builtin, error_msg.zig, segmented_list.zig, std, string_pool.zig
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/features/completions.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.532)
- **Top Global Matches:** file_cluster_6: 7.532, file_cluster_8: 9.451, file_cluster_4: 15.589
- **Magnitude:** 1316.48 | **LOC:** 1872 | **CtrlFlow:** 29.2% | **Authorship Centralization:** 67.6%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **13**; blast radius 6.705; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (94.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (90.9%), Connectivity (formerly Api Exposure) (38.5%), Guard Balance (formerly Safety Score) (38.4%)
- **Documentation Coverage:** 91.3043% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getSwitchOrStructInitContext` **(Many-Argument Workhorses)** (Impact: 130.7)
    * *Intent:* /// Looks for an identifier that can be passed to `collectContainerNodes()` /// Returns the token in...
  * `completeFileSystemStringLiteral` **(Defensive Guards)** (Impact: 126.7)
    * *Intent:* /// Asserts that `pos_context` is one of the following: /// - `.import_string_literal` /// - `.cincl...
  * `collectContainerFields` **(Many-Argument Workhorses)** (Impact: 119.0)
    * *Intent:* /// Given a Type that is a container, adds it's `.container_field*`s to completions
  * `declToCompletion` **(Defensive Guards)** (Impact: 115.2)
  * `getEnumLiteralContext` **(Many-Argument Workhorses)** (Impact: 47.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 67 instances
* *State Mutation (weighted view):* 213
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 419`, Structural Keywords (return/def/void/export) `structural_boundaries: 263`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 79`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 309`, Documentation Blocks `doc: 22`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.705
  * `Betweenness (structural):` 0.005959 | `Closeness (structural):` 0.140523
  * `Imports (Out-Degree: 10):` DocumentScope.zig, DocumentStore.zig, Server.zig, Uri.zig, completions.zig, analysis.zig, ast.zig, offsets.zig...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/Server.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.209)
- **Top Global Matches:** file_cluster_4: 6.209, file_cluster_15: 10.421, file_cluster_12: 10.911
- **Magnitude:** 1131.0 | **LOC:** 2030 | **CtrlFlow:** 23.8% | **Authorship Centralization:** 77.3%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **28**; blast radius 7.463; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (80.2%), Mutation Surface (formerly State Flux) (65.5%), Connectivity (formerly Api Exposure) (52.7%), Guard Balance (formerly Safety Score) (35.1%)
- **Documentation Coverage:** 82.9787% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `initializeHandler` **(Many-Argument Workhorses)** (Impact: 164.2)
  * `resolveConfiguration` **(Compute Cores)** (Impact: 89.9)
  * `refreshBuildOnSave` **(Defensive Guards)** (Impact: 37.7)
  * `handleResponse` **(Defensive Guards)** (Impact: 33.4)
  * `validateMessage` **(Defensive Guards)** (Impact: 29.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 35 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 39 instances
* *Async & Concurrency (weighted view):* 6
* *Manual Memory Allocation (weighted view):* 31
* *State Mutation (weighted view):* 127
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 365`, Structural Keywords (return/def/void/export) `structural_boundaries: 294`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 71`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 49`, TODO / Stub Markers `planned_debt: 11`
* *Architecture:* Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 330`, Documentation Blocks `doc: 56`, Resource Cleanup (close/free/dispose) `cleanup: 47`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.463
  * `Betweenness (structural):` 0.016567 | `Closeness (structural):` 0.159259
  * `Imports (Out-Degree: 24):` Config.zig, DiagnosticsCollection.zig, DocumentStore.zig, Uri.zig, analyser.zig, analysis.zig, build_options, shared.zig...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/build_runner/build_runner.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.103)
- **Top Global Matches:** file_cluster_4: 7.103, file_cluster_6: 10.101, file_cluster_12: 12.141
- **Magnitude:** 1007.86 | **LOC:** 1503 | **CtrlFlow:** 29.3% | **Authorship Centralization:** 72.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 2.929; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (83.3%), Guard Balance (formerly Safety Score) (40.7%), Complexity Load (formerly Cognitive Load) (38.5%)
- **Documentation Coverage:** 84.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Defensive Guards)** (Impact: 275.0)
  * `extractBuildInformation` **(Many-Argument Workhorses)** (Impact: 115.4)
  * `runPkgConfig` **(Defensive Guards)** (Impact: 70.5)
    * *Intent:* /// Run pkg-config for the given library name and parse the output, returning the arguments /// that...
  * `makeStep` **(Many-Argument Workhorses)** (Impact: 44.6)
    * *Intent:* /// Runs the "make" function of the single step `s`, updates its state, and then spawns newly-ready ...
  * `processModule` **(Many-Argument Workhorses)** (Impact: 28.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 8 instances
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 63 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 195
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 348`, Structural Keywords (return/def/void/export) `structural_boundaries: 162`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 69`, Commented-Out Code `dead_code: 6`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 247`, Documentation Blocks `doc: 49`, Locks & Synchronization `sync_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.929
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` @build, @dependencies, builtin, shared.zig, std
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/ast.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.916)
- **Top Global Matches:** file_cluster_4: 6.916, file_cluster_12: 10.823, file_cluster_6: 10.985
- **Magnitude:** 965.92 | **LOC:** 1847 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 71.4%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **2**; blast radius 169.441; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.4%), Connectivity (formerly Api Exposure) (83.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.6%)
- **Documentation Coverage:** 84.9057% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lastToken` **(Many-Argument Workhorses)** (Impact: 126.2)
    * *Intent:* /// Similar to `std.zig.Ast.lastToken` but also handles ASTs with syntax errors.
  * `indexOfBreakTarget` **(Defensive Guards)** (Impact: 45.8)
  * `fullPtrTypeComponents` **(Compute Cores)** (Impact: 38.8)
  * `next` **(Defensive Guards)** (Impact: 32.1)
  * `next` **(Compute Cores)** (Impact: 30.2)
    * *Intent:* /// Iterates over FnProto Params w/ added bounds check to support incomplete ast nodes
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 6 instances
* *Amplified Cascading Flux:* 83 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 265
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 226`, Structural Keywords (return/def/void/export) `structural_boundaries: 219`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 99`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 52`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 120`, Documentation Blocks `doc: 34`, Test Assertions `test: 9`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 169.441
  * `Betweenness (structural):` 3e-05 | `Closeness (structural):` 0.232903
  * `Imports (Out-Degree: 1):` offsets.zig, std
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `src/DocumentStore.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.711)
- **Top Global Matches:** file_cluster_4: 7.711, file_cluster_12: 9.719, file_cluster_15: 11.636
- **Magnitude:** 907.08 | **LOC:** 2059 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 88.9%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **14**; blast radius 15.86; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (92.3%), Connectivity (formerly Api Exposure) (78.0%), Mutation Surface (formerly State Flux) (50.5%), Guard Balance (formerly Safety Score) (36.3%)
- **Documentation Coverage:** 56.1798% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `uriFromImportStr` **(Defensive Guards)** (Impact: 55.5)
    * *Intent:* /// takes the string inside a @import() node (without the quotation marks) /// and returns it's uri ...
  * `createAndStoreDocument` **(Many-Argument Workhorses)** (Impact: 54.5)
    * *Intent:* /// **Thread safe** takes an exclusive lock
  * `resolveCImport` **(Defensive Guards)** (Impact: 51.3)
    * *Intent:* /// returns the document behind `@cImport()` where `node` is the `cImport` node /// if a cImport can...
  * `invalidateBuildFileWorker` **(Many-Argument Workhorses)** (Impact: 30.7)
  * `loadTrigramStores` **(Defensive Guards)** (Impact: 30.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 52 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 24 instances
* *Async & Concurrency (weighted view):* 19
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 97
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 267`, Structural Keywords (return/def/void/export) `structural_boundaries: 372`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 49`, TODO / Stub Markers `planned_debt: 12`
* *Architecture:* Public / Exported Surface `api: 45`, Async & Concurrency `concurrency: 14`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 323`, Documentation Blocks `doc: 101`, Locks & Synchronization `sync_locks: 33`, Resource Cleanup (close/free/dispose) `cleanup: 100`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.86
  * `Betweenness (structural):` 0.017865 | `Closeness (structural):` 0.196347
  * `Imports (Out-Degree: 12):` BuildAssociatedConfig.zig, DiagnosticsCollection.zig, DocumentScope.zig, TrigramStore.zig, Uri.zig, analysis.zig, shared.zig, builtin...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `src/features/code_actions.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.407)
- **Top Global Matches:** file_cluster_4: 6.407, file_cluster_9: 10.83, file_cluster_6: 10.987
- **Magnitude:** 621.4 | **LOC:** 1230 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 5.288; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (60.4%), Mutation Surface (formerly State Flux) (48.5%), Guard Balance (formerly Safety Score) (39.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.5%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleUnusedCapture` **(Many-Argument Workhorses)** (Impact: 46.8)
  * `getImportsDecls` **(Many-Argument Workhorses)** (Impact: 38.1)
  * `getDiscardLoc` **(Defensive Guards)** (Impact: 31.4)
    * *Intent:* /// takes the location of an identifier which is part of a discard `_ = location_here;` /// and retu...
  * `handleUnusedFunctionParameter` **(Defensive Guards)** (Impact: 25.7)
  * `collectAutoDiscardDiagnostics` **(Many-Argument Workhorses)** (Impact: 25.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 18 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 208`, Structural Keywords (return/def/void/export) `structural_boundaries: 209`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 19`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 142`, Documentation Blocks `doc: 21`, Test Assertions `test: 9`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.288
  * `Betweenness (structural):` 0.000135 | `Closeness (structural):` 0.149306
  * `Imports (Out-Degree: 6):` DocumentScope.zig, DocumentStore.zig, analysis.zig, ast.zig, offsets.zig, lsp, std, tracy
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/features/semantic_tokens.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.863)
- **Top Global Matches:** file_cluster_6: 7.863, file_cluster_8: 12.388, file_cluster_4: 14.562
- **Magnitude:** 545.12 | **LOC:** 1200 | **CtrlFlow:** 19.2% | **Authorship Centralization:** 71.4%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 4.786; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (45.6%), Connectivity (formerly Api Exposure) (27.7%), Mutation Surface (formerly State Flux) (26.5%), Guard Balance (formerly Safety Score) (26.2%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `writeNodeTokens` **(Many-Argument Workhorses)** (Impact: 198.3)
  * `colorIdentifierBasedOnType` **(Many-Argument Workhorses)** (Impact: 63.4)
  * `handleComments` **(Many-Argument Workhorses)** (Impact: 50.2)
    * *Intent:* /// Highlight normal comments and doc comments.
  * `writeIdentifier` **(Defensive Guards)** (Impact: 26.6)
  * `writeFieldAccess` **(Defensive Guards)** (Impact: 25.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 180`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 15`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 323`, Documentation Blocks `doc: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.786
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.137821
  * `Imports (Out-Degree: 4):` DocumentStore.zig, analysis.zig, ast.zig, offsets.zig, lsp, std
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/DocumentScope.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.988)
- **Top Global Matches:** file_cluster_12: 6.988, file_cluster_7: 8.803, file_cluster_5: 9.812
- **Magnitude:** 455.5 | **LOC:** 1346 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **5**; blast radius 15.536; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (72.1%), Guard Balance (formerly Safety Score) (42.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.5%), Mutation Surface (formerly State Flux) (19.1%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `walkWhileNode` **(Defensive Guards)** (Impact: 45.8)
    * *Intent:* /// label_token: inline_token while (cond_expr) |payload_token| : (cont_expr) then_expr else |error_...
  * `walkSwitchNode` **(Defensive Guards)** (Impact: 24.8)
  * `walkContainerDecl` **(Defensive Guards)** (Impact: 23.2)
  * `walkForNode` **(Defensive Guards)** (Impact: 20.6)
    * *Intent:* /// label_token: inline_token for (inputs) |capture_tokens| then_expr else else_expr
  * `pushDeclaration` **(Many-Argument Workhorses)** (Impact: 20.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 8 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 109`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 45`, State Mutation `state_mutation: 11`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 41`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 165`, Documentation Blocks `doc: 38`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.536
  * `Betweenness (structural):` 0.000529 | `Closeness (structural):` 0.190267
  * `Imports (Out-Degree: 3):` ast.zig, builtin, offsets.zig, std, tracy
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/configuration.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.212)
- **Top Global Matches:** file_cluster_8: 8.212, file_cluster_6: 10.083, file_cluster_4: 18.34
- **Magnitude:** 417.3 | **LOC:** 778 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 69.2%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 4.786; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (76.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (67.5%), Connectivity (formerly Api Exposure) (53.0%), Guard Balance (formerly Safety Score) (40.6%)
- **Documentation Coverage:** 60.6061% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolveConfiguration` **(Defensive Guards)** (Impact: 109.7)
  * `validateConfiguration` **(Many-Argument Workhorses)** (Impact: 60.1)
  * `findZig` **(Defensive Guards)** (Impact: 35.0)
  * `getZigEnv` **(Many-Argument Workhorses)** (Impact: 32.8)
  * `eql` **(Compute Cores)** (Impact: 23.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 25 instances
* *Amplified Cascading Flux:* 18 instances
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 149`, Structural Keywords (return/def/void/export) `structural_boundaries: 134`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 24`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 106`, Documentation Blocks `doc: 19`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.786
  * `Betweenness (structural):` 0.000545 | `Closeness (structural):` 0.138961
  * `Imports (Out-Degree: 2):` Config.zig, check.zig, builtin, std
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/features/references.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.475)
- **Top Global Matches:** file_cluster_6: 7.475, file_cluster_8: 10.767, file_cluster_4: 14.956
- **Magnitude:** 412.24 | **LOC:** 794 | **CtrlFlow:** 22.0% | **Authorship Centralization:** 83.3%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 6.088; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (65.6%), Guard Balance (formerly Safety Score) (31.6%), Connectivity (formerly Api Exposure) (30.8%), Mutation Surface (formerly State Flux) (18.2%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `controlFlowReferences` **(Many-Argument Workhorses)** (Impact: 90.2)
  * `referenceNode` **(Many-Argument Workhorses)** (Impact: 83.2)
  * `referencesHandler` **(Defensive Guards)** (Impact: 49.5)
  * `symbolReferences` **(Many-Argument Workhorses)** (Impact: 38.3)
  * `gatherWorkspaceReferenceCandidates` **(Defensive Guards)** (Impact: 32.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 5 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 140`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 5`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 148`, Documentation Blocks `doc: 10`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.088
  * `Betweenness (structural):` 0.003995 | `Closeness (structural):` 0.161049
  * `Imports (Out-Degree: 7):` DocumentStore.zig, Server.zig, Uri.zig, analysis.zig, ast.zig, offsets.zig, lsp, std...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/offsets.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.198)
- **Top Global Matches:** file_cluster_15: 7.198, file_cluster_12: 7.662, file_cluster_4: 8.968
- **Magnitude:** 349.14 | **LOC:** 806 | **CtrlFlow:** 11.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **3**; blast radius 172.269; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (39.6%), Guard Balance (formerly Safety Score) (27.6%)
- **Documentation Coverage:** 71.9512% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sourceIndexToTokenIndex` **(Many-Argument Workhorses)** (Impact: 32.3)
  * `identifierIndexToLoc` **(Compute Cores)** (Impact: 27.2)
    * *Intent:* /// The source index must be at the start of the valid identifier. /// /// Supported formats: /// - ...
  * `tokenToLoc` **(Compute Cores)** (Impact: 21.0)
  * `multilineLocAtIndex` **(Compute Cores)** (Impact: 15.3)
    * *Intent:* /// return the source location /// that starts `n` lines before the line at which `index` is located...
  * `pickTokenTag` **(Defensive Guards)** (Impact: 12.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 6 instances
* *Amplified Cascading Flux:* 10 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 70`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 141`, Documentation Blocks `doc: 42`, Test Assertions `test: 68`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 172.269
  * `Betweenness (structural):` 0.000186 | `Closeness (structural):` 0.246603
  * `Imports (Out-Degree: 1):` ast.zig, lsp, std
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `src/analyser/segmented_list.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.642)
- **Top Global Matches:** file_cluster_5: 8.642, file_cluster_12: 8.87, file_cluster_7: 9.911
- **Magnitude:** 343.32 | **LOC:** 444 | **CtrlFlow:** 13.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 8.199; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.3%), Connectivity (formerly Api Exposure) (61.5%)
- **Documentation Coverage:** 67.725% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SegmentedList` **(Many-Argument Workhorses)** (Impact: 82.4)
    * *Intent:* /// This is a stack data structure where pointers to indexes have the same lifetime as the data stru...
  * `BaseIterator` **(Compute Cores)** (Impact: 24.1)
  * `shrinkCapacity` **(Type Conversions)** (Impact: 11.6)
    * *Intent:* /// Only shrinks capacity or retains current capacity. /// It may fail to reduce the capacity in whi...
  * `writeToSlice` **(Many-Argument Workhorses)** (Impact: 11.2)
  * `growCapacity` **(Defensive Guards)** (Impact: 11.1)
    * *Intent:* /// Only grows capacity, or retains current capacity.
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 11 instances
* *Amplified Cascading Flux:* 23 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 35`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 25`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 8.199
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.105055
  * `Imports (Out-Degree: 0):` std
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/lsp_features/completion.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.377)
- **Top Global Matches:** file_cluster_4: 8.377, file_cluster_6: 9.965, file_cluster_12: 12.78
- **Magnitude:** 342.64 | **LOC:** 5074 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 52.6%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 3.06; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (66.0%), Connectivity (formerly Api Exposure) (52.5%), Guard Balance (formerly Safety Score) (41.5%), Complexity Load (formerly Cognitive Load) (2.9%)
- **Documentation Coverage:** 91.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testCompletionWithOptions` **(Many-Argument Workhorses)** (Impact: 131.4)
  * `extractCompletionLabels` **(Defensive Guards)** (Impact: 12.3)
  * `testCompletionTextEdit` **(Defensive Guards)** (Impact: 9.5)
    * *Intent:* /// TODO this function should allow asserting where the cursor is placed after the text edit
  * `searchCompletionItemWithLabel` **(Defensive Guards)** (Impact: 7.9)
  * `printLabels` **(Defensive Guards)** (Impact: 6.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 7 instances
* *Manual Memory Allocation (weighted view):* 1
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 147`, Structural Keywords (return/def/void/export) `structural_boundaries: 146`, Calls & Signatures With Arguments `args: 292`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 112`, State Mutation `state_mutation: 15`, TODO / Stub Markers `planned_debt: 15`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 50`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 501`, Documentation Blocks `doc: 9`, Test Assertions `test: 165`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.06
  * `Betweenness (structural):` 0.000143 | `Closeness (structural):` 0.007752
  * `Imports (Out-Degree: 3):` ErrorBuilder.zig, context.zig, builtin, std, zls
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/main.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 9.716)
- **Top Global Matches:** file_cluster_8: 9.716, file_cluster_6: 11.255, file_cluster_4: 19.008
- **Magnitude:** 335.02 | **LOC:** 605 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 91.7%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 2.929; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (72.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (65.6%), Guard Balance (formerly Safety Score) (34.5%), Complexity Load (formerly Cognitive Load) (12.0%)
- **Documentation Coverage:** 73.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseArgs` **(Many-Argument Workhorses)** (Impact: 75.1)
  * `main` **(Defensive Guards)** (Impact: 44.0)
  * `logFn` **(Defensive Guards)** (Impact: 43.8)
  * `@"zls env"` **(Defensive Guards)** (Impact: 28.9)
  * `loadConfiguration` **(Many-Argument Workhorses)** (Impact: 22.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 8 instances
* *Mitigated Memory Allocs:* 39 instances
* *Amplified Cascading Flux:* 13 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 113`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 16`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 121`, Documentation Blocks `doc: 21`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 38`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.929
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` builtin, exe_options, known-folders, std, tracy, zls
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/TrigramStore.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.294)
- **Top Global Matches:** file_cluster_12: 8.294, file_cluster_4: 9.639, file_cluster_7: 10.096
- **Magnitude:** 303.14 | **LOC:** 695 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 6.097; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (87.5%), Connectivity (formerly Api Exposure) (61.2%), Guard Balance (formerly Safety Score) (47.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (14.2%)
- **Documentation Coverage:** 89.1892% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init` **(Defensive Guards)** (Impact: 46.1)
  * `appendDeclaration` **(Many-Argument Workhorses)** (Impact: 26.5)
  * `declarationsForQuery` **(Many-Argument Workhorses)** (Impact: 20.1)
    * *Intent:* /// Asserts `query.len >= 1`. Asserts declaration_buffer.items.len == 0.
  * `mergeIntersection` **(Many-Argument Workhorses)** (Impact: 15.5)
    * *Intent:* /// Asserts `@min(a.len, b.len) <= out.len`.
  * `append` **(Type Conversions)** (Impact: 15.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 19 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 22`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 76`, Documentation Blocks `doc: 17`, Test Assertions `test: 4`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.097
  * `Betweenness (structural):` 0.001706 | `Closeness (structural):` 0.166753
  * `Imports (Out-Degree: 3):` ast.zig, offsets.zig, std, testing.zig
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/features/diagnostics.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.973)
- **Top Global Matches:** file_cluster_6: 9.973, file_cluster_4: 14.594, file_cluster_8: 15.522
- **Magnitude:** 289.26 | **LOC:** 750 | **CtrlFlow:** 14.4% | **Authorship Centralization:** 90.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **13**; blast radius 5.909; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (61.3%), Connectivity (formerly Api Exposure) (42.4%), Guard Balance (formerly Safety Score) (38.7%), Mutation Surface (formerly State Flux) (19.2%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loop` **(Many-Argument Workhorses)** (Impact: 54.0)
  * `getErrorBundleFromStderr` **(Many-Argument Workhorses)** (Impact: 43.9)
  * `collectWarnStyleDiagnostics` **(Many-Argument Workhorses)** (Impact: 42.0)
  * `getAstCheckDiagnostics` **(Defensive Guards)** (Impact: 21.6)
    * *Intent:* /// caller owns the returned ErrorBundle
  * `generateDiagnostics` **(Defensive Guards)** (Impact: 20.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 11 instances
* *Amplified Cascading Flux:* 3 instances
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 81`, Structural Keywords (return/def/void/export) `structural_boundaries: 128`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, State Mutation `state_mutation: 9`, TODO / Stub Markers `planned_debt: 13`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 129`, Documentation Blocks `doc: 3`, Locks & Synchronization `sync_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.909
  * `Betweenness (structural):` 0.004006 | `Closeness (structural):` 0.162879
  * `Imports (Out-Degree: 10):` DiagnosticsCollection.zig, DocumentStore.zig, Server.zig, Uri.zig, analysis.zig, ast.zig, shared.zig, offsets.zig...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tests/utility/position_context.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.558)
- **Top Global Matches:** file_cluster_2: 2.558, file_cluster_17: 4.775, file_cluster_13: 6.005
- **Magnitude:** 284.88 | **LOC:** 768 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 71.4%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 3.06; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (53.2%), Complexity Load (formerly Cognitive Load) (2.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 6`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.06
  * `Betweenness (structural):` 0.000138 | `Closeness (structural):` 0.007752
  * `Imports (Out-Degree: 3):` ErrorBuilder.zig, helper.zig, std, zls
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/Uri.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.107)
- **Top Global Matches:** file_cluster_4: 7.107, file_cluster_12: 10.451, file_cluster_15: 11.376
- **Magnitude:** 276.0 | **LOC:** 579 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 55.6%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **2**; blast radius 13.17; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (86.1%), Connectivity (formerly Api Exposure) (63.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (58.9%), Guard Balance (formerly Safety Score) (30.7%)
- **Documentation Coverage:** 51.3514% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseWithOs` **(Many-Argument Workhorses)** (Impact: 41.8)
  * `fromPathWithOs` **(Defensive Guards)** (Impact: 36.4)
  * `toFsPathWithOs` **(Defensive Guards)** (Impact: 26.1)
  * `resolveImport` **(Defensive Guards)** (Impact: 20.0)
  * `normalizePercentEncoded` **(Many-Argument Workhorses)** (Impact: 17.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 9 instances
* *Amplified Cascading Flux:* 15 instances
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 95`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 17`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 114`, Documentation Blocks `doc: 44`, Test Assertions `test: 21`, Resource Cleanup (close/free/dispose) `cleanup: 44`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 13.17
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.193798
  * `Imports (Out-Degree: 0):` builtin, std
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `src/features/hover.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 5.747)
- **Top Global Matches:** file_cluster_9: 5.747, file_cluster_15: 9.465, file_cluster_16: 9.507
- **Magnitude:** 261.54 | **LOC:** 537 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 4.786; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (45.2%), Guard Balance (formerly Safety Score) (31.2%), Mutation Surface (formerly State Flux) (15.1%), Connectivity (formerly Api Exposure) (13.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `hoverSymbolResolved` **(Many-Argument Workhorses)** (Impact: 44.8)
  * `hoverDefinitionBuiltin` **(Many-Argument Workhorses)** (Impact: 29.4)
  * `hoverNumberLiteral` **(Many-Argument Workhorses)** (Impact: 27.1)
  * `hoverDefinitionFieldAccess` **(Many-Argument Workhorses)** (Impact: 24.6)
  * `hoverSymbol` **(Many-Argument Workhorses)** (Impact: 21.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 8
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 105`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.786
  * `Betweenness (structural):` 9.9e-05 | `Closeness (structural):` 0.137821
  * `Imports (Out-Degree: 5):` DocumentStore.zig, analysis.zig, ast.zig, offsets.zig, lsp, std, tracy, version_data
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/features/inlay_hints.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.005)
- **Top Global Matches:** file_cluster_6: 6.005, file_cluster_4: 9.402, file_cluster_8: 16.115
- **Magnitude:** 254.64 | **LOC:** 576 | **CtrlFlow:** 18.4% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 4.786; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (43.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (42.4%), Guard Balance (formerly Safety Score) (37.6%), Connectivity (formerly Api Exposure) (26.6%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `writeNodeInlayHint` **(Defensive Guards)** (Impact: 76.7)
  * `writeCallHint` **(Defensive Guards)** (Impact: 34.0)
    * *Intent:* /// writes parameter hints into `builder.hints`
  * `appendParameterHint` **(Many-Argument Workhorses)** (Impact: 27.2)
  * `writeBuiltinHint` **(Defensive Guards)** (Impact: 19.9)
    * *Intent:* /// takes parameter nodes from the ast and function parameter names from `Builtin.parameters` and wr...
  * `writeCallNodeHint` **(Defensive Guards)** (Impact: 11.2)
    * *Intent:* /// takes a Ast.full.Call (a function call), analysis its function expression, finds its declaration...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 79`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.786
  * `Betweenness (structural):` 9.9e-05 | `Closeness (structural):` 0.137821
  * `Imports (Out-Degree: 6):` Config.zig, DocumentStore.zig, analysis.zig, ast.zig, offsets.zig, lsp, std, tracy...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/tracy.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.415)
- **Top Global Matches:** file_cluster_12: 6.415, file_cluster_7: 8.76, file_cluster_5: 8.877
- **Magnitude:** 253.34 | **LOC:** 344 | **CtrlFlow:** 19.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **3**; blast radius 23.101; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (91.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (13.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TracyAllocator` **(Defensive Guards)** (Impact: 23.7)
  * `resizeFn` **(Type Conversions)** (Impact: 12.9)
  * `remapFn` **(Defensive Guards)** (Impact: 12.9)
  * `allocFn` **(Defensive Guards)** (Impact: 9.6)
  * `allocNamed` **(Compute Cores)** (Impact: 8.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Manual Memory Allocation (weighted view):* 2
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 23.101
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.178432
  * `Imports (Out-Degree: 0):` builtin, options, std
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `src/DiagnosticsCollection.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.37)
- **Top Global Matches:** file_cluster_4: 7.37, file_cluster_12: 11.085, file_cluster_6: 11.337
- **Magnitude:** 239.34 | **LOC:** 648 | **CtrlFlow:** 13.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 6.411; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (51.9%), Connectivity (formerly Api Exposure) (44.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (41.1%), Guard Balance (formerly Safety Score) (32.4%)
- **Documentation Coverage:** 88.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `convertErrorBundleToLSPDiangostics` **(Many-Argument Workhorses)** (Impact: 54.5)
  * `pushErrorBundle` **(Many-Argument Workhorses)** (Impact: 40.4)
  * `pushSingleDocumentDiagnostics` **(Many-Argument Workhorses)** (Impact: 18.3)
  * `collectUrisFromErrorBundle` **(Defensive Guards)** (Impact: 14.4)
  * `collectLspDiagnosticsForDocument` **(Many-Argument Workhorses)** (Impact: 9.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 14 instances
* *Amplified Cascading Flux:* 10 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 12`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 113`, Documentation Blocks `doc: 21`, Test Assertions `test: 20`, Locks & Synchronization `sync_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 41`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.411
  * `Betweenness (structural):` 9.5e-05 | `Closeness (structural):` 0.168626
  * `Imports (Out-Degree: 3):` Uri.zig, builtin, lsp, offsets.zig, std, tracy
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/features/signature_help.zig` (ZIG | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.477)
- **Top Global Matches:** file_cluster_8: 5.477, file_cluster_6: 17.022, file_cluster_3: 19.361
- **Magnitude:** 222.1 | **LOC:** 323 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 4.786; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.6%), Guard Balance (formerly Safety Score) (43.8%), Complexity Load (formerly Cognitive Load) (25.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (22.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getSignatureInfo` **(Many-Argument Workhorses)** (Impact: 142.4)
  * `fnProtoToSignatureInfo` **(Many-Argument Workhorses)** (Impact: 29.2)
  * `from` **(Compute Cores)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 13`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.786
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.137821
  * `Imports (Out-Degree: 4):` DocumentStore.zig, analysis.zig, ast.zig, offsets.zig, lsp, std, version_data
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `tests/lsp_features/semantic_tokens.zig` (ZIG) | Magnitude: 97.02 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1932), Defensive Checks (assert/try/guards) (safety: 187), Variable Declarations (core_var_decl: 171), Generics & Type Parameters (generics: 143)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/testing.zig` (ZIG) | Magnitude: 132.62 | Delta: **0.109** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 210), Branches & Conditionals (branch: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Defensive Checks (assert/try/guards) (safety: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/features/workspace_symbols.zig` (ZIG) | Magnitude: 24.56 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Variable Declarations (core_var_decl: 23), snake_case Names (design_snake_case: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 10)
- `tests/lsp_features/code_actions.zig` (ZIG) | Magnitude: 53.48 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 873), Variable Declarations (core_var_decl: 270), snake_case Names (design_snake_case: 198), Defensive Checks (assert/try/guards) (safety: 121)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `tests/tests.zig` (ZIG) | Magnitude: 15.42 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Imports & Includes (import: 19), Space Indentation (indent_spaces: 19), Variable Declarations (core_var_decl: 19), Short Names (design_short_vars: 19)
- `src/zls.zig` (ZIG) | Magnitude: 47.76 | Delta: **0.256** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Imports & Includes (import: 35), Variable Declarations (core_var_decl: 33), Public / Exported Surface (api: 32), Global State (globals: 32)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/BuildAssociatedConfig.zig` (ZIG) | Magnitude: 14.82 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Documentation Blocks (doc: 11), Defensive Checks (assert/try/guards) (safety: 7), Variable Declarations (core_var_decl: 6)
- `tests/lsp_features/selection_range.zig` (ZIG) | Magnitude: 9.28 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Variable Declarations (core_var_decl: 19), snake_case Names (design_snake_case: 17), Defensive Checks (assert/try/guards) (safety: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `tests/analysis/error_union.zig` (ZIG) | Magnitude: 13.64 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Global State (globals: 7), Variable Declarations (core_var_decl: 7), PascalCase Names (design_pascal_case: 6), Class / Struct Declarations (class_start: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `src/tools/config_gen.zig` (ZIG) | Magnitude: 0.68 | Delta: **0.158** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 885), Branches & Conditionals (branch: 179), Defensive Checks (assert/try/guards) (safety: 172), Variable Declarations (core_var_decl: 164)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tests/analysis/decl_literal.zig` (ZIG) | Magnitude: 2.82 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Variable Declarations (core_var_decl: 14), PascalCase Names (design_pascal_case: 13), Global State (globals: 10)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/DocumentStore.zig` -> **Techatrix** (88.9% isolated ownership) | Magnitude: 907.08
- `src/features/code_actions.zig` -> **Techatrix** (100.0% isolated ownership) | Magnitude: 621.4
- `src/features/references.zig` -> **Techatrix** (83.3% isolated ownership) | Magnitude: 412.24
- `src/offsets.zig` -> **Techatrix** (100.0% isolated ownership) | Magnitude: 349.14
- `src/main.zig` -> **Techatrix** (91.7% isolated ownership) | Magnitude: 335.02

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/Server.zig` -> **Severity: 1.085** (Bridge: 0.0166 * Flux: 65.5186%)
- `src/DocumentStore.zig` -> **Severity: 0.902** (Bridge: 0.0179 * Flux: 50.4738%)
- `src/analysis.zig` -> **Severity: 0.739** (Bridge: 0.0113 * Flux: 65.3976%)
- `src/features/completions.zig` -> **Severity: 0.565** (Bridge: 0.006 * Flux: 94.8423%)
- `tests/context.zig` -> **Severity: 0.208** (Bridge: 0.0054 * Flux: 38.3027%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/ast.zig` -> **Severity: 12.491** (Embedded: 0.2329 * Error Risk: 53.6338%)
- `src/tracy.zig` -> **Severity: 9.04** (Embedded: 0.1784 * Error Risk: 50.662%)
- `src/DocumentScope.zig` -> **Severity: 8.072** (Embedded: 0.1903 * Error Risk: 42.424%)
- `src/TrigramStore.zig` -> **Severity: 7.895** (Embedded: 0.1668 * Error Risk: 47.3452%)
- `src/testing.zig` -> **Severity: 7.703** (Embedded: 0.1505 * Error Risk: 51.1864%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/ast.zig` -> **Severity: 14386.507** (Blast Radius: 169.441 * Doc Risk: 84.9057%)
- `src/offsets.zig` -> **Severity: 12394.961** (Blast Radius: 172.269 * Doc Risk: 71.9512%)
- `src/tracy.zig` -> **Severity: 2310.1** (Blast Radius: 23.101 * Doc Risk: 100.0%)
- `tests/context.zig` -> **Severity: 1792.5** (Blast Radius: 17.925 * Doc Risk: 100.0%)
- `src/testing.zig` -> **Severity: 1539.18** (Blast Radius: 17.102 * Doc Risk: 90.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 58 literal sites + 10 sites through wrappers = 68
- **`panics_and_aborts`:** 218 literal sites + 5 sites through wrappers = 223

- `fatalWithHint` (function, debug_prints, primitive): 10 call sites in 1 files -- `src/build_runner/build_runner.zig`
- `formatRawAssumeCapacity` (function, panics_and_aborts, primitive): 4 call sites in 1 files -- `src/Uri.zig`
- `deinit` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `tests/context.zig`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 6986 call pairs -- scoped 26.4%, unique 0.0%, ambiguous 10.3%, external 63.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| zig | 6986 | 26.4% | 0.0% | 10.3% | 63.2% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 92 source files by call graph, 0 headers by include count, 38 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/offsets.zig` | 29 | 116 | 189 |
| `src/analysis.zig` | 26 (+4 possible) | 69 | 137 |
| `src/tracy.zig` | 23 | 124 | 167 |
| `src/ast.zig` | 16 (+1 possible) | 49 | 110 |
| `src/features/completions.zig` | 9 (+18 possible) | 11 | 45 |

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
