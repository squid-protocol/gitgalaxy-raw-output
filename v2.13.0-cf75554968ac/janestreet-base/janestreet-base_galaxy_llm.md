# ARCHITECTURAL_BRIEF: janestreet-base
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/janestreet/base.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 287 analyzed artifact(s), 36505 LOC.
- **Load-bearing artifact:** `src/import0.ml` -- 145 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/indexed_container_intf.ml` -- pulls in 23 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/list.ml` at magnitude 1236.52 (structural weight, not risk).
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
| Total Artifacts | 318 |
| Analyzed Artifacts (Scanned) | 287 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 31 |
| Total LOC | 36505 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 90.3% |
| Dominant Lang | OCAML |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4505 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3935 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 6.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.7426 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 32 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| OCAML | 279 | 36454 | 97.2% |
| MARKDOWN | 6 | 0 | 2.1% |
| YAML | 1 | 40 | 0.3% |
| MAKEFILE | 1 | 11 | 0.3% |

## 4.1 SOURCE ENCODINGS
All 287 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 45%, Data / Markup / Trivial 24%, Parameter Forwarders Files 16%, Large Core Modules (3) 7%, Large Core Modules (2) 2%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 281 | 97.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 6 | 2.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 31*

**Composition by Extension & Reason:**
- `.mli`: 15x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `no_extension`: 9x Unsupported Format (.undeterminable), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ml`: 1x Excluded: Neighborhood Micro-Mass Limit Exceeded, 1x Packed Payload Guard (Impossible Density: 4.00 hits/line)
- `.org`: 1x Excluded (Unsupported Extension: '.org')
- `.opam`: 1x Excluded (Unsupported Extension: '.opam')
- `.mld`: 1x Unsupported Format (.mld)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 87.6 | 5.6 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 23.1 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 17.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 11.2 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 71.8 | 3.3 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 28.2 | 0.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 99.9 | 19.4 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 8.7 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 31.8 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 107 | 40 | 1 | `src/string.ml` |
| cleanup | 7 | 5 | 0 | `src/exn.ml` |
| guards | 2517 | 172 | 27 | `src/modes_intf.ml` |
| danger | 415 | 63 | 3 | `src/string.ml` |
| concurrency | 9 | 4 | 0 | `src/info0.ml` |
| connectivity | 253 | 24 | 0 | `src/sequence.ml` |
| io | 2 | 1 | 0 | `shadow-stdlib/gen/gen.ml` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 680 | 126 | 7 | `src/map_intf.ml` |
| regex | 2 | 1 | 0 | `shadow-stdlib/gen/gen.ml` |
| events | 2 | 1 | 0 | `.github/workflows/workflow.yml` |
| tests | 0 | 0 | 0 | - |
| docs | 2222 | 142 | 20 | `src/map_intf.ml` |
| debt | 36 | 27 | 0 | `src/container_intf.ml` |
| mutation | 9729 | 228 | 85 | `src/map.ml` |
| dead_code | 601 | 60 | 6 | `src/list.ml` |
| credential | 0 | 0 | 0 | - |
| threat | 4 | 4 | 0 | `src/base.ml` |
| ml_ai | 3 | 1 | 0 | `src/random.ml` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `shadow-stdlib/gen/gen.ml` (Hits: 2)
- `.github/workflows/workflow.yml` (Hits: 0)
- `CHANGES.md` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **import0.ml** (`src/import0.ml`) — 145 inbound connections
2. **import.ml** (`src/import.ml`) — 53 inbound connections
3. **t.ml** (`src/t.ml`) — 28 inbound connections
4. **comparable.ml** (`src/comparable.ml`) — 24 inbound connections
5. **comparator.ml** (`src/comparator.ml`) — 21 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **indexed_container_intf.ml** (`src/indexed_container_intf.ml`) — 23 outbound dependencies
2. **import0.ml** (`src/import0.ml`) — 20 outbound dependencies
3. **int_intf.ml** (`src/int_intf.ml`) — 19 outbound dependencies
4. **int32.ml** (`src/int32.ml`) — 17 outbound dependencies
5. **int63_emul.ml** (`src/int63_emul.ml`) — 17 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `val_replacement` **(Compute Cores)** (@ `shadow-stdlib/gen/mapper.mll`) -> Impact: **198.7** | LOC: 193
- `dedup_and_sort` **(Compute Cores)** (@ `src/list.ml`) -> Impact: **147.6** | LOC: 112
  * *Intent:* ;;
- `get_utf_8_uchar` **(Compute Cores)** (@ `src/string0.ml`) -> Impact: **81.6** | LOC: 142
- `stable_sort` **(Compute Cores)** (@ `src/list.ml`) -> Impact: **59.2** | LOC: 76
  * *Intent:* ;;
- `range'` **(Many-Argument Workhorses)** (@ `src/list.ml`) -> Impact: **52.2** | LOC: 38
- `unfold_with_and_finish` **(Many-Argument Workhorses)** (@ `src/sequence.ml`) -> Impact: **45.4** | LOC: 26
  * *Intent:* ;;
- `add` **(Many-Argument Workhorses)** (@ `src/avltree.ml`) -> Impact: **38.8** | LOC: 35
- `range` **(Compute Cores)** (@ `src/sequence.ml`) -> Impact: **32.7** | LOC: 18
- `partition3_map` **(Compute Cores)** (@ `src/nonempty_list.ml`) -> Impact: **30.4** | LOC: 20
- `is_valid_utf_8` **(Compute Cores)** (@ `src/string0.ml`) -> Impact: **29.9** | LOC: 61
  * *Intent:* ;;

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src` | 264 | 12791.72 | 5.49% | 17.98% |
| `shadow-stdlib/gen` | 3 | 289.38 | 19.69% | 0.0% |
| `generate` | 3 | 105.72 | 4.93% | 0.0% |
| `lint` | 2 | 70.08 | 9.82% | 0.0% |
| `md5/src` | 2 | 32.62 | 2.93% | 49.97% |
| `ppx/src` | 2 | 28.92 | 8.79% | 0.0% |
| `__monolith__` | 5 | 23.9 | 0.72% | 0.0% |
| `composition_infix/src` | 2 | 22.08 | 0.0% | 0.0% |
| `shadow-stdlib/src` | 1 | 10.52 | 0.0% | 0.0% |
| `.github/workflows` | 1 | 6.1 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/field.ml` -> **100.0%** Exposure
- `src/exn.ml` -> **99.9996%** Exposure
- `src/option_array.ml` -> **99.9974%** Exposure
- `src/char.ml` -> **99.9943%** Exposure
- `src/result.ml` -> **99.9941%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/import0.ml` -> **99.9129%** Exposure
- `src/indexed_container_intf.ml` -> **99.8705%** Exposure
- `src/sexpable.mli` -> **99.714%** Exposure
- `src/replace_polymorphic_compare_intf.ml` -> **99.6316%** Exposure
- `src/sexpable.ml` -> **99.6316%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/list.ml` -> **84** Orphaned Functions | **0** Duplicates
- `src/nonempty_list.ml` -> **55** Orphaned Functions | **0** Duplicates
- `src/float.ml` -> **34** Orphaned Functions | **0** Duplicates
- `src/iarray.ml` -> **29** Orphaned Functions | **0** Duplicates
- `src/queue.ml` -> **28** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `920` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/list.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.745)
- **Top Global Matches:** file_cluster_15: 9.745, file_cluster_4: 10.288, file_cluster_12: 10.608
- **Magnitude:** 1236.52 | **LOC:** 1829 | **CtrlFlow:** 39.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 1.675; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (95.7%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.8%)
- **Documentation Coverage:** 97.8261% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dedup_and_sort` **(Compute Cores)** (Impact: 147.6)
    * *Intent:* ;;
  * `stable_sort` **(Compute Cores)** (Impact: 59.2)
    * *Intent:* ;;
  * `range'` **(Many-Argument Workhorses)** (Impact: 52.2)
  * `remove_consecutive_duplicates` **(Compute Cores)** (Impact: 22.9)
  * `concat_mapi` **(Compute Cores)** (Impact: 21.6)
    * *Intent:* ;;
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 593`, Structural Keywords (return/def/void/export) `structural_boundaries: 953`, Calls & Signatures With Arguments `args: 136`, Function Declarations `func_start: 138`, Class / Struct Declarations `class_start: 36`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 11`, Unreferenced Definitions `unreferenced_by_name: 84`
* *Architecture:* Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.675
  * `Betweenness (structural):` 0.000752 | `Closeness (structural):` 0.017639
  * `Imports (Out-Degree: 6):` Constructors, Container.Derived, Import, Indexed_container.Derived, List0, Monad.S
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/sequence.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.457)
- **Top Global Matches:** file_cluster_9: 8.457, file_cluster_15: 9.52, file_cluster_0: 9.838
- **Magnitude:** 1181.98 | **LOC:** 1231 | **CtrlFlow:** 47.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **7**; blast radius 4.16; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (71.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unfold_with_and_finish` **(Many-Argument Workhorses)** (Impact: 45.4)
    * *Intent:* ;;
  * `range` **(Compute Cores)** (Impact: 32.7)
  * `intersperse` **(Compute Cores)** (Impact: 27.0)
  * `append` **(Compute Cores)** (Impact: 25.2)
    * *Intent:* ;;
  * `length_is_bounded_by` **(Defensive Guards)** (Impact: 24.9)
    * *Intent:* ;;
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 523`, Structural Keywords (return/def/void/export) `structural_boundaries: 578`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 102`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 65`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.16
  * `Betweenness (structural):` 0.002187 | `Closeness (structural):` 0.039599
  * `Imports (Out-Degree: 4):` Container.Export, Import, Merge_with_duplicates_element, Monad.Make, Monad.Make2, Step, T
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/hashtbl.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.923)
- **Top Global Matches:** file_cluster_0: 7.923, file_cluster_15: 8.325, file_cluster_10: 8.461
- **Magnitude:** 645.06 | **LOC:** 1131 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **5**; blast radius 3.304; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (53.2%), Guard Balance (formerly Safety Score) (52.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 99.1304% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_mapped` **(Many-Argument Workhorses)** (Impact: 21.9)
    * *Intent:* ;;
  * `incr_by` **(Defensive Guards)** (Impact: 18.4)
    * *Intent:* ;;
  * `findi_and_call2` **(Many-Argument Workhorses)** (Impact: 17.7)
    * *Intent:* ;;
  * `find_and_call2` **(Compute Cores)** (Impact: 17.3)
    * *Intent:* ;;
  * `merge_into` **(Defensive Guards)** (Impact: 16.6)
    * *Intent:* ;;
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 59
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 169`, Structural Keywords (return/def/void/export) `structural_boundaries: 598`, Calls & Signatures With Arguments `args: 105`, Function Declarations `func_start: 114`, Class / Struct Declarations `class_start: 35`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 27`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.304
  * `Betweenness (structural):` 0.000776 | `Closeness (structural):` 0.017919
  * `Imports (Out-Degree: 4):` Accessors, Creators, Hashtbl_intf.Definitions, Import, Key.S
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/array.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.621)
- **Top Global Matches:** file_cluster_15: 7.621, file_cluster_10: 7.696, file_cluster_13: 8.318
- **Magnitude:** 554.46 | **LOC:** 1102 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 2.423; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (84.3%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (67.4%), Guard Balance (formerly Safety Score) (54.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `merge` **(Many-Argument Workhorses)** (Impact: 21.8)
    * *Intent:* ;;
  * `filter_mapi` **(Defensive Guards)** (Impact: 14.5)
    * *Intent:* ;;
  * `partition_mapi` **(Callbacks & Closures)** (Impact: 12.8)
    * *Intent:* ;;
  * `of_list_map` **(Compute Cores)** (Impact: 12.7)
  * `of_list_mapi` **(Compute Cores)** (Impact: 12.7)
    * *Intent:* ;;
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 89
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 152`, Structural Keywords (return/def/void/export) `structural_boundaries: 503`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 90`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 33`
* *Architecture:* Public / Exported Surface `api: 61`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.423
  * `Betweenness (structural):` 0.000914 | `Closeness (structural):` 0.00784
  * `Imports (Out-Degree: 5):` Array, Array_intf.Definitions, Binary_searchable.Make1, Import, S, Sort
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/string.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.894)
- **Top Global Matches:** file_cluster_12: 5.894, file_cluster_15: 8.016, file_cluster_10: 8.714
- **Magnitude:** 478.32 | **LOC:** 2145 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **15**; blast radius 3.161; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (47.2%)
- **Documentation Coverage:** 99.1453% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `strip` **(Compute Cores)** (Impact: 14.4)
  * `tr_multi` **(Defensive Guards)** (Impact: 12.8)
    * *Intent:* ;;
  * `rfindi_or_null` **(Defensive Guards)** (Impact: 12.4)
    * *Intent:* ;;
  * `edit_distance` **(Compute Cores)** (Impact: 11.8)
  * `split_gen` **(Callbacks & Closures)** (Impact: 11.3)
    * *Intent:* ;;
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 74
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 312`, Structural Keywords (return/def/void/export) `structural_boundaries: 1002`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 42`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, State Mutation `state_mutation: 30`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.161
  * `Betweenness (structural):` 0.002273 | `Closeness (structural):` 0.029036
  * `Imports (Out-Degree: 7):` Comparable.Make, Comparator.Make, Fast_equality, For_common_prefix_and_suffix, Hash, Identifiable.Make, Import, Int_replace_polymorphic_compare...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/float.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.084)
- **Top Global Matches:** file_cluster_15: 7.084, file_cluster_13: 8.252, file_cluster_12: 9.137
- **Magnitude:** 363.3 | **LOC:** 1203 | **CtrlFlow:** 21.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **12**; blast radius 2.802; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (98.9%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `to_padded_compact_string_custom` **(I/O & Config Routines)** (Impact: 25.7)
    * *Intent:* ;;
  * `to_string_hum` **(Compute Cores)** (Impact: 20.2)
    * *Intent:* ;;
  * `round_gen` **(Compute Cores)** (Impact: 19.7)
  * `insert_underscores` **(Defensive Guards)** (Impact: 16.6)
    * *Intent:* ;;
  * `int_pow` **(Compute Cores)** (Impact: 12.0)
    * *Intent:* *)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 26
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 176`, Structural Keywords (return/def/void/export) `structural_boundaries: 439`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 113`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.802
  * `Betweenness (structural):` 0.001997 | `Closeness (structural):` 0.025157
  * `Imports (Out-Degree: 12):` Comparable.With_zero, Comparator.Make, Comparisons.Infix_with_local_opt, Float0, Float_intf.Definitions, Float_replace_polymorphic_compare, Import, Int_replace_polymorphic_compare...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/iarray.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.619)
- **Top Global Matches:** file_cluster_10: 7.619, file_cluster_15: 7.692, file_cluster_0: 7.733
- **Magnitude:** 344.82 | **LOC:** 1243 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 1.212; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (60.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.5%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `filteri` **(Compute Cores)** (Impact: 13.2)
    * *Intent:* ;;
  * `foldi_until` **(Compute Cores)** (Impact: 11.7)
    * *Intent:* ;;
  * `partitioni_tf` **(Compute Cores)** (Impact: 11.3)
  * `fold_result` **(Compute Cores)** (Impact: 10.6)
    * *Intent:* ;;
  * `iteri_until` **(Compute Cores)** (Impact: 10.6)
    * *Intent:* ;;
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 146`, Structural Keywords (return/def/void/export) `structural_boundaries: 577`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 95`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 29`
* *Architecture:* Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 18`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.212
  * `Betweenness (structural):` 5.7e-05 | `Closeness (structural):` 0.003484
  * `Imports (Out-Degree: 5):` Binary_searchable.Make1, Iarray0, Iarray_intf.Definitions, Import, Local0, Modes.Export, O
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/string0.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.826)
- **Top Global Matches:** file_cluster_6: 9.826, file_cluster_4: 14.722, file_cluster_8: 15.254
- **Magnitude:** 323.8 | **LOC:** 689 | **CtrlFlow:** 27.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 1.457; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (84.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_utf_8_uchar` **(Compute Cores)** (Impact: 81.6)
  * `is_valid_utf_8` **(Compute Cores)** (Impact: 29.9)
    * *Intent:* ;;
  * `escaped` **(Compute Cores)** (Impact: 25.2)
  * `get_utf_16be_uchar` **(Compute Cores)** (Impact: 20.2)
  * `get_utf_16le_uchar` **(Compute Cores)** (Impact: 20.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 161`, Structural Keywords (return/def/void/export) `structural_boundaries: 313`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 33`, State Mutation `state_mutation: 22`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.457
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.005226
  * `Imports (Out-Degree: 2):` Import0, String
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/uniform_array.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.995)
- **Top Global Matches:** file_cluster_0: 7.995, file_cluster_12: 9.611, file_cluster_5: 9.829
- **Magnitude:** 272.1 | **LOC:** 473 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.125; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (98.9%), Mutation Surface (formerly State Flux) (98.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `partition_map` **(Compute Cores)** (Impact: 14.9)
  * `t_of_sexp` **(Compute Cores)** (Impact: 14.6)
    * *Intent:* ;;
  * `filter_mapi` **(Defensive Guards)** (Impact: 14.5)
    * *Intent:* ;;
  * `fold_until` **(Compute Cores)** (Impact: 11.7)
    * *Intent:* ;;
  * `compare_internal` **(Compute Cores)** (Impact: 11.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 66
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 261`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 22`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.125
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` Binary_searchable.Make1, Blit.Make1, Import, Trusted
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/nonempty_list.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.118)
- **Top Global Matches:** file_cluster_0: 8.118, file_cluster_15: 8.925, file_cluster_10: 9.628
- **Magnitude:** 268.68 | **LOC:** 562 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 1.221; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `partition3_map` **(Compute Cores)** (Impact: 30.4)
  * `remove_consecutive_duplicates` **(Compute Cores)** (Impact: 16.6)
    * *Intent:* ;;
  * `map2` **(Compute Cores)** (Impact: 8.2)
  * `zip3` **(Compute Cores)** (Impact: 8.2)
  * `hashtbl_add_multi` **(Defensive Guards)** (Impact: 8.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 125`, Structural Keywords (return/def/void/export) `structural_boundaries: 330`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Unreferenced Definitions `unreferenced_by_name: 55`
* *Architecture:* Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.221
  * `Betweenness (structural):` 6.6e-05 | `Closeness (structural):` 0.003484
  * `Imports (Out-Degree: 8):` Comparator.Derived, Either.Export, For_deriving, Globalize, Import, Monad.Make, Ppx_compare_lib.Builtin, Sexpable.Of_sexpable1...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `shadow-stdlib/gen/mapper.mll` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.175)
- **Top Global Matches:** file_cluster_4: 8.175, file_cluster_6: 11.453, file_cluster_15: 12.735
- **Magnitude:** 260.28 | **LOC:** 359 | **CtrlFlow:** 68.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.125; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (45.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `val_replacement` **(Compute Cores)** (Impact: 198.7)
  * `replace` **(Compute Cores)** (Impact: 12.3)
  * `module_replacement` **(I/O & Config Routines)** (Impact: 9.8)
    * *Intent:* ;;
  * `type_replacement` **(Callbacks & Closures)** (Impact: 6.2)
  * `deprecated_msg_with_approx_repl` **(Parameter Forwarders)** (Impact: 4.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 231`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.125
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` Printf, StdLabels
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/avltree.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.038)
- **Top Global Matches:** file_cluster_4: 7.038, file_cluster_12: 9.592, file_cluster_15: 10.908
- **Magnitude:** 247.42 | **LOC:** 522 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 1.125; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add` **(Many-Argument Workhorses)** (Impact: 38.8)
  * `balance` **(Compute Cores)** (Impact: 26.8)
  * `invariant` **(Callbacks & Closures)** (Impact: 15.3)
    * *Intent:* ;;
  * `fold` **(Many-Argument Workhorses)** (Impact: 11.7)
    * *Intent:* ;;
  * `iter` **(Compute Cores)** (Impact: 9.1)
    * *Intent:* ;;
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 80
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 150`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 32`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.125
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` Import0
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/queue.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.834)
- **Top Global Matches:** file_cluster_15: 5.834, file_cluster_10: 6.794, file_cluster_11: 7.788
- **Magnitude:** 243.18 | **LOC:** 536 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 1.923; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (97.7%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (71.0%), Guard Balance (formerly Safety Score) (53.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `blit_transfer` **(I/O & Config Routines)** (Impact: 8.6)
    * *Intent:* ;;
  * `filter_map` **(Defensive Guards)** (Impact: 7.3)
    * *Intent:* ;;
  * `filter_mapi` **(Defensive Guards)** (Impact: 7.3)
    * *Intent:* ;;
  * `create` **(I/O & Config Routines)** (Impact: 7.0)
    * *Intent:* ;;
  * `fold` **(Compute Cores)** (Impact: 6.5)
    * *Intent:* ;;
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 229`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 70`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 21`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.923
  * `Betweenness (structural):` 0.000932 | `Closeness (structural):` 0.006969
  * `Imports (Out-Degree: 3):` Import, Queue_intf.Definitions
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/map.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.723)
- **Top Global Matches:** file_cluster_0: 7.723, file_cluster_15: 8.213, file_cluster_10: 8.759
- **Magnitude:** 191.84 | **LOC:** 4260 | **CtrlFlow:** 24.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 1.125; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.2%), Complexity Load (formerly Cognitive Load) (19.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `like_maybe_no_op` **(Parameter Forwarders)** (Impact: 3.6)
  * `of_list_with_key_fold` **(Parameter Forwarders)** (Impact: 2.5)
    * *Intent:* ;;
  * `globalize0` **(Parameter Forwarders)** (Impact: 2.3)
  * `of_alist_fold` **(Parameter Forwarders)** (Impact: 2.3)
    * *Intent:* ;;
  * `of_sequence_fold` **(Parameter Forwarders)** (Impact: 2.3)
    * *Intent:* ;;
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 871`, Structural Keywords (return/def/void/export) `structural_boundaries: 1781`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 75`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 12`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.125
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` Accessors, Comparator.S, Enum0, Finished_or_unfinished, Import, Map_intf.Definitions, Merge_element, Nonempty_list_type.Nonempty_list...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/list0.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.247)
- **Top Global Matches:** file_cluster_0: 8.247, file_cluster_10: 8.585, file_cluster_15: 8.818
- **Magnitude:** 173.66 | **LOC:** 237 | **CtrlFlow:** 41.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 1.363; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (56.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (22.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `partition_map_unboxed` **(Compute Cores)** (Impact: 29.2)
  * `fold2_ok` **(Compute Cores)** (Impact: 11.4)
    * *Intent:* ;;
  * `iter2_ok` **(Compute Cores)** (Impact: 10.5)
    * *Intent:* ;;
  * `exists2_ok` **(Compute Cores)** (Impact: 10.2)
    * *Intent:* ;;
  * `for_all2_ok` **(Compute Cores)** (Impact: 10.2)
    * *Intent:* ;;
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 121`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.363
  * `Betweenness (structural):` 1.8e-05 | `Closeness (structural):` 0.013401
  * `Imports (Out-Degree: 1):` Constructors, For_fold_right.Wrapper, Import0, Ppx_compare_lib.Builtin
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/option.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.187)
- **Top Global Matches:** file_cluster_15: 7.187, file_cluster_0: 7.642, file_cluster_11: 9.017
- **Magnitude:** 166.74 | **LOC:** 281 | **CtrlFlow:** 47.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 1.697; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.9%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (26.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `equal` **(Defensive Guards)** (Impact: 10.2)
    * *Intent:* ;;
  * `find` **(Defensive Guards)** (Impact: 8.9)
    * *Intent:* ;;
  * `mem` **(Defensive Guards)** (Impact: 8.2)
    * *Intent:* ;;
  * `fold` **(Defensive Guards)** (Impact: 8.2)
    * *Intent:* ;;
  * `merge` **(Defensive Guards)** (Impact: 8.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 166`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.697
  * `Betweenness (structural):` 0.000618 | `Closeness (structural):` 0.014866
  * `Imports (Out-Degree: 3):` Applicative.Make_using_map2, Constructors, Import, Monad.Make
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/or_error.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.053)
- **Top Global Matches:** file_cluster_0: 7.053, file_cluster_15: 8.965, file_cluster_10: 9.445
- **Magnitude:** 153.32 | **LOC:** 366 | **CtrlFlow:** 24.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 3.234; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.7%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find_map_ok` **(Callbacks & Closures)** (Impact: 12.7)
    * *Intent:* ;;
  * `filter_ok_at_least_one` **(Compute Cores)** (Impact: 10.3)
    * *Intent:* ;;
  * `find_ok` **(Defensive Guards)** (Impact: 10.3)
    * *Intent:* ;;
  * `map2` **(Compute Cores)** (Impact: 10.2)
    * *Intent:* ;;
  * `tag_arg` **(Compute Cores)** (Impact: 9.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 209`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.234
  * `Betweenness (structural):` 0.002169 | `Closeness (structural):` 0.049493
  * `Imports (Out-Degree: 3):` Import, Modes, Monad_infix, Portable
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/result.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.16)
- **Top Global Matches:** file_cluster_0: 8.16, file_cluster_10: 8.714, file_cluster_15: 9.072
- **Magnitude:** 145.38 | **LOC:** 174 | **CtrlFlow:** 53.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 2.744; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (26.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `combine` **(Compute Cores)** (Impact: 11.4)
  * `invariant` **(Compute Cores)** (Impact: 8.2)
  * `transpose_opt` **(Defensive Guards)** (Impact: 7.3)
  * `bind` **(Compute Cores)** (Impact: 7.1)
  * `map` **(Compute Cores)** (Impact: 7.1)
    * *Intent:* ;;
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 74`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.744
  * `Betweenness (structural):` 0.001011 | `Closeness (structural):` 0.042492
  * `Imports (Out-Degree: 3):` Import0, Monad.Make2, Result0
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/info0.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.722)
- **Top Global Matches:** file_cluster_15: 6.722, file_cluster_10: 6.742, file_cluster_12: 8.306
- **Magnitude:** 126.08 | **LOC:** 522 | **CtrlFlow:** 28.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 4.224; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (55.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `of_exn` **(Defensive Guards)** (Impact: 18.0)
    * *Intent:* ;;
  * `create` **(Defensive Guards)** (Impact: 10.0)
  * `portabilize` **(Compute Cores)** (Impact: 7.4)
    * *Intent:* ;;
  * `to_exn` **(Compute Cores)** (Impact: 7.4)
    * *Intent:* ;;
  * `to_string_hum` **(Compute Cores)** (Impact: 5.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 113`, Structural Keywords (return/def/void/export) `structural_boundaries: 204`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 14`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.224
  * `Betweenness (structural):` 0.000347 | `Closeness (structural):` 0.015928
  * `Imports (Out-Degree: 3):` Computed, Import, Info_intf.Definitions, Message, Pretty_printer.Register_pp
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/stack.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.895)
- **Top Global Matches:** file_cluster_15: 5.895, file_cluster_12: 6.9, file_cluster_11: 7.043
- **Magnitude:** 125.42 | **LOC:** 214 | **CtrlFlow:** 16.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.125; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (88.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `of_list` **(Compute Cores)** (Impact: 11.1)
  * `invariant` **(Defensive Guards)** (Impact: 9.5)
  * `filter_inplace` **(Callbacks & Closures)** (Impact: 9.5)
    * *Intent:* ;;
  * `filter_map` **(Defensive Guards)** (Impact: 9.1)
    * *Intent:* ;;
  * `filter` **(Compute Cores)** (Impact: 5.5)
    * *Intent:* ;;
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 8`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.125
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Import, Stack_intf.Definitions
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/set.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.643)
- **Top Global Matches:** file_cluster_0: 7.643, file_cluster_12: 7.927, file_cluster_15: 7.973
- **Magnitude:** 99.54 | **LOC:** 1976 | **CtrlFlow:** 32.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 2.228; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (28.3%), Debt Markers (formerly Tech Debt) (13.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `like_maybe_no_op` **(Parameter Forwarders)** (Impact: 3.6)
  * `globalize0` **(Parameter Forwarders)** (Impact: 2.3)
  * `compare` **(Parameter Forwarders)** (Impact: 2.3)
  * `of_increasing_iterator_unchecked` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* ;;
  * `sexp_of_m__t` **(Parameter Forwarders)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 20
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 508`, Structural Keywords (return/def/void/export) `structural_boundaries: 919`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 50`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 8`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.228
  * `Betweenness (structural):` 0.001913 | `Closeness (structural):` 0.012444
  * `Imports (Out-Degree: 8):` Accessors, Comparator.S, Enum0, Import, Named, Set_intf.Definitions, Tree0.Named, Using_comparator.Empty_without_value_restriction
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/map_intf.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.509)
- **Top Global Matches:** file_cluster_0: 8.509, file_cluster_13: 13.225, file_cluster_5: 13.476
- **Magnitude:** 93.4 | **LOC:** 1915 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 1.221; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (39.7%), Complexity Load (formerly Cognitive Load) (3.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 596`, Class / Struct Declarations `class_start: 104`
* *Risk/State:* State Mutation `state_mutation: 56`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 164`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.221
  * `Betweenness (structural):` 1.7e-05 | `Closeness (structural):` 0.003484
  * `Imports (Out-Degree: 2):` Comparator.S, Definitions, For_deriving, Import0
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `generate/generate_pow_overflow_bounds.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.456)
- **Top Global Matches:** file_cluster_9: 7.456, file_cluster_15: 8.519, file_cluster_12: 9.148
- **Magnitude:** 82.6 | **LOC:** 187 | **CtrlFlow:** 31.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 2.265; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (14.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `gen_bounds` **(Compute Cores)** (Impact: 17.3)
    * *Intent:* ;;
  * `gen_array` **(Compute Cores)** (Impact: 11.9)
  * `highest_base` **(Compute Cores)** (Impact: 11.1)
    * *Intent:* ;;
  * `format_entry` **(Compute Cores)** (Impact: 10.7)
    * *Intent:* ;;
  * `bits` **(Callbacks & Closures)** (Impact: 6.2)
    * *Intent:* ;;
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* None
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.265
  * `Betweenness (structural):` 8.5e-05 | `Closeness (structural):` 0.026205
  * `Imports (Out-Degree: 1):` Z
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/linked_queue.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.386)
- **Top Global Matches:** file_cluster_10: 6.386, file_cluster_15: 6.891, file_cluster_11: 8.012
- **Magnitude:** 82.2 | **LOC:** 175 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.125; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `filter_map` **(Defensive Guards)** (Impact: 7.3)
    * *Intent:* ;;
  * `filter_mapi` **(Defensive Guards)** (Impact: 7.3)
    * *Intent:* ;;
  * `to_array` **(Callbacks & Closures)** (Impact: 6.2)
    * *Intent:* ;;
  * `drain` **(Parameter Forwarders)** (Impact: 4.2)
  * `init` **(Parameter Forwarders)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 109`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.125
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` Import, Linked_queue0
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/exn.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.858)
- **Top Global Matches:** file_cluster_12: 6.858, file_cluster_15: 8.21, file_cluster_11: 9.135
- **Magnitude:** 80.1 | **LOC:** 182 | **CtrlFlow:** 25.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.125; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_uncaught_aux` **(Defensive Guards)** (Impact: 18.9)
  * `protectx` **(Compute Cores)** (Impact: 14.6)
  * `does_raise` **(Defensive Guards)** (Impact: 5.5)
  * `handle_uncaught` **(Compute Cores)** (Impact: 5.4)
    * *Intent:* ;;
  * `reraise_uncaught` **(Defensive Guards)** (Impact: 5.4)
    * *Intent:* ;;
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.125
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Import, Pretty_printer.Register_pp
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `src/or_null.ml` (OCAML) | Magnitude: 11.12 | Delta: **0.126** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 146), Space Indentation (indent_spaces: 119), Branches & Conditionals (branch: 84), Variable Declarations (core_var_decl: 49)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `src/iarray.ml` (OCAML) | Magnitude: 344.82 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 796), Structural Keywords (return/def/void/export) (structural_boundaries: 577), Variable Declarations (core_var_decl: 282), snake_case Names (design_snake_case: 266)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `src/error0.ml` (OCAML) | Magnitude: 11.94 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 23), Space Indentation (indent_spaces: 10), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 10)
- `md5/src/md5_lib.mli` (OCAML) | Magnitude: 15.3 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Documentation Blocks (doc: 2), Class / Struct Declarations (class_start: 1), Decorators, Annotations & Attributes (decorators: 1)
- `src/int64.ml` (OCAML) | Magnitude: 43.56 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 210), Space Indentation (indent_spaces: 146), Variable Declarations (core_var_decl: 117), snake_case Names (design_snake_case: 108)
- `src/sexp0.ml` (OCAML) | Magnitude: 2.72 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Serialization & Parsing (JSON etc.) (serialization_parsing: 5), Imports & Includes (import: 4), Variable Declarations (core_var_decl: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/info0.ml` (OCAML) | Magnitude: 126.08 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 324), Structural Keywords (return/def/void/export) (structural_boundaries: 204), Variable Declarations (core_var_decl: 114), Branches & Conditionals (branch: 113)
- `src/ordered_collection_common.ml` (OCAML) | Magnitude: 3.26 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Branches & Conditionals (branch: 2), Class / Struct Declarations (class_start: 2), Imports & Includes (import: 2)
- `src/comparable.ml` (OCAML) | Magnitude: 42.12 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 168), Space Indentation (indent_spaces: 120), Variable Declarations (core_var_decl: 43), snake_case Names (design_snake_case: 34)
- `src/array.ml` (OCAML) | Magnitude: 554.46 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 673), Structural Keywords (return/def/void/export) (structural_boundaries: 503), Variable Declarations (core_var_decl: 223), snake_case Names (design_snake_case: 205)
- `src/int32.ml` (OCAML) | Magnitude: 39.54 | Delta: **0.082** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 220), Space Indentation (indent_spaces: 154), Variable Declarations (core_var_decl: 128), snake_case Names (design_snake_case: 117)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `shadow-stdlib/gen/gen.ml` (OCAML) | Magnitude: 18.58 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Branches & Conditionals (branch: 8), Variable Declarations (core_var_decl: 8)
- `src/source_code_position0.mli` (OCAML) | Magnitude: 16.36 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Class / Struct Declarations (class_start: 1), State Mutation (state_mutation: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `src/sign_or_nan.ml` (OCAML) | Magnitude: 28.0 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 40), Space Indentation (indent_spaces: 39), Branches & Conditionals (branch: 24), Variable Declarations (core_var_decl: 21)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/hashtbl.ml` -> **public-release** (100.0% isolated ownership) | Magnitude: 645.06
- `src/array.ml` -> **public-release** (100.0% isolated ownership) | Magnitude: 554.46
- `src/float.ml` -> **public-release** (100.0% isolated ownership) | Magnitude: 363.3
- `src/iarray.ml` -> **public-release** (100.0% isolated ownership) | Magnitude: 344.82
- `shadow-stdlib/gen/mapper.mll` -> **public-release** (100.0% isolated ownership) | Magnitude: 260.28

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/import0.ml` -> **Severity: 1.637** (Bridge: 0.0164 * Flux: 99.9129%)
- `src/monad.ml` -> **Severity: 0.243** (Bridge: 0.0035 * Flux: 68.6072%)
- `src/int_intf.ml` -> **Severity: 0.139** (Bridge: 0.0017 * Flux: 79.7959%)
- `src/int_string_conversions.ml` -> **Severity: 0.131** (Bridge: 0.0014 * Flux: 95.9675%)
- `src/comparable.ml` -> **Severity: 0.084** (Bridge: 0.003 * Flux: 27.8038%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/import0.ml` -> **Severity: 22.53** (Embedded: 0.5622 * Error Risk: 40.0726%)
- `src/replace_polymorphic_compare.ml` -> **Severity: 18.466** (Embedded: 0.3541 * Error Risk: 52.1415%)
- `src/replace_polymorphic_compare_intf.ml` -> **Severity: 14.661** (Embedded: 0.2477 * Error Risk: 59.1804%)
- `src/obj_intf.ml` -> **Severity: 7.745** (Embedded: 0.2346 * Error Risk: 33.0208%)
- `src/comparator.ml` -> **Severity: 6.798** (Embedded: 0.1351 * Error Risk: 50.3268%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/globalize.ml` -> **Severity: 1462.5** (Blast Radius: 14.625 * Doc Risk: 100.0%)
- `src/comparable.ml` -> **Severity: 1062.4** (Blast Radius: 10.624 * Doc Risk: 100.0%)
- `src/comparator.ml` -> **Severity: 1039.9** (Blast Radius: 10.399 * Doc Risk: 100.0%)
- `src/pretty_printer.ml` -> **Severity: 786.6** (Blast Radius: 7.866 * Doc Risk: 100.0%)
- `src/monad.ml` -> **Severity: 744.3** (Blast Radius: 7.443 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 4662 call pairs -- scoped 19.1%, unique 1.7%, ambiguous 20.4%, external 58.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| ocaml | 4662 | 19.1% | 1.7% | 20.4% | 58.8% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 91 source files by call graph, 0 headers by include count, 196 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/int.ml` | 9 | 8 | 5 |
| `src/int63_emul.ml` | 6 | 5 | 0 |
| `src/random.ml` | 5 | 6 | 5 |
| `src/string.ml` | 5 | 1 | 2 |
| `src/with_return.ml` | 4 | 1 | 0 |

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
