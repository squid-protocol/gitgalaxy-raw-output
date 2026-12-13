# ARCHITECTURAL_BRIEF: prokka
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/tseemann/prokka.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 77 analyzed artifact(s), 13594 LOC.
- **Load-bearing artifact:** `update-dbs/swissknife_1.81/lib/SWISS/TextFunc.pm` -- 43 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `bin/prokka` -- pulls in 30 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `update-dbs/swissknife_1.81/lib/SWISS/CCalt_prod.pm` at magnitude 1063.9 (structural weight, not risk).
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
| Total Artifacts | 104 |
| Analyzed Artifacts (Scanned) | 77 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 27 |
| Total LOC | 13594 |
| Volatility Index | 0.026 |
| % Scanned of codebase = | 74.0% |
| Dominant Lang | PERL |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2482 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4375 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.2119 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 1 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PERL | 61 | 13308 | 79.2% |
| MARKDOWN | 3 | 0 | 3.9% |
| SHELL | 3 | 67 | 3.9% |
| PLAINTEXT | 3 | 0 | 3.9% |
| SQLITE | 3 | 63 | 3.9% |
| YAML | 2 | 61 | 2.6% |
| MAKEFILE | 1 | 47 | 1.3% |
| HTML | 1 | 48 | 1.3% |

## 4.1 SOURCE ENCODINGS
All 77 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 44%, Large Core Modules 13%, Data / Markup / Trivial 12%, Declarative / Non-Code 12%, Parameter Forwarders Files 12%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 71 | 92.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 6 | 7.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 27*

**Composition by Extension & Reason:**
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Binary Format Detected), 1x Excluded (File size exceeds 50MB limit without Intent Lock)
- `.txt`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.fna`: 2x Excluded (Unsupported Extension: '.fna')
- `.cff`: 1x Excluded (Unsupported Extension: '.cff')
- `.gz`: 1x Excluded (Explicitly Denied Extension: '.gz')
- `.hamap`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.pfam`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.prokka`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rfam`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.uniprot`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 88.3 | 38.8 | 39.4 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 75.5 | 54.0 | 60.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 66.6 | 9.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 27.5 | 2.4 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 47.5 | 7.5 | 8.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 79.4 | 99.9 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 45.3 | 2.8 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.6 | 0.4 | 0.6 | 0.6 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 80.6 | 18.3 | 20.8 | 20.8 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 83.4 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 445 | 50 | 14 | `update-dbs/swissknife_1.81/lib/SWISS/Entry.pm` |
| cleanup | 11 | 9 | 1 | `bin/prokka` |
| guards | 89 | 59 | 2 | `update-dbs/swissknife_1.81/lib/SWISS/ListBase.pm` |
| danger | 110 | 20 | 3 | `bin/prokka` |
| concurrency | 3 | 2 | 0 | `bin/prokka-build_kingdom_dbs` |
| connectivity | 607 | 61 | 15 | `update-dbs/swissknife_1.81/lib/SWISS/ListBase.pm` |
| io | 94 | 21 | 2 | `update-dbs/swissknife_1.81/lib/SWISS/Stars/DR.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 29 | 7 | 0 | `bin/prokka` |
| time | 8 | 4 | 0 | `bin/prokka` |
| serialization | 0 | 0 | 0 | - |
| regex | 1125 | 63 | 38 | `bin/prokka` |
| events | 1 | 1 | 0 | `update-dbs/swissknife_1.81/lib/SWISS/ListBase.pm` |
| tests | 3 | 3 | 0 | `update-dbs/swissknife_1.81/lib/SWISS/CCcatalytic_activity.pm` |
| docs | 56 | 50 | 1 | `update-dbs/swissknife_1.81/lib/SWISS/Stars/EV.pm` |
| debt | 163 | 32 | 4 | `bin/prokka` |
| mutation | 1775 | 63 | 52 | `bin/prokka` |
| dead_code | 74 | 37 | 3 | `update-dbs/swissknife_1.81/lib/SWISS/ListBase.pm` |
| credential | 1 | 1 | 0 | `update-dbs/swissknife_1.81/lib/SWISS/FTs.pm` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 9 | 3 | 0 | `bin/prokka` |
| ui | 5 | 1 | 0 | `update-dbs/swissknife_1.81/lib/SWISS/Stars/DR.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `update-dbs/swissknife_1.81/lib/SWISS/Stars/DR.html` (Hits: 22)
- `bin/prokka` (Hits: 17)
- `update-dbs/Makefile` (Hits: 16)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **TextFunc.pm** (`update-dbs/swissknife_1.81/lib/SWISS/TextFunc.pm`) — 43 inbound connections
2. **ListBase.pm** (`update-dbs/swissknife_1.81/lib/SWISS/ListBase.pm`) — 24 inbound connections
3. **BaseClass.pm** (`update-dbs/swissknife_1.81/lib/SWISS/BaseClass.pm`) — 21 inbound connections
4. **CC.pm** (`update-dbs/swissknife_1.81/lib/SWISS/CC.pm`) — 3 inbound connections
5. **KW.pm** (`update-dbs/swissknife_1.81/lib/SWISS/KW.pm`) — 3 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **prokka** (`bin/prokka`) — 30 outbound dependencies
2. **CCs.pm** (`update-dbs/swissknife_1.81/lib/SWISS/CCs.pm`) — 17 outbound dependencies
3. **prokka-genbank_to_fasta_db** (`bin/prokka-genbank_to_fasta_db`) — 8 outbound dependencies
4. **GNs.pm** (`update-dbs/swissknife_1.81/lib/SWISS/GNs.pm`) — 8 outbound dependencies
5. **ListBase.pm** (`update-dbs/swissknife_1.81/lib/SWISS/ListBase.pm`) — 8 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_FTtoText` **(Many-Argument Workhorses)** (@ `update-dbs/swissknife_1.81/lib/SWISS/FTs.pm`) -> Impact: **118.4** | LOC: 81
- `advancedParseNew` **(Many-Argument Workhorses)** (@ `update-dbs/swissknife_1.81/lib/SWISS/DEs.pm`) -> Impact: **98.1** | LOC: 140
- `toStringNew` **(Many-Argument Workhorses)** (@ `update-dbs/swissknife_1.81/lib/SWISS/DEs.pm`) -> Impact: **73.4** | LOC: 92
- `deleteEvidenceTags` **(Many-Argument Workhorses)** (@ `update-dbs/swissknife_1.81/lib/SWISS/CCalt_prod.pm`) -> Impact: **70.8** | LOC: 94
- `toString` **(Compute Cores)** (@ `update-dbs/swissknife_1.81/lib/SWISS/CCalt_prod.pm`) -> Impact: **68.7** | LOC: 328
- `hasEvidenceTag` **(Many-Argument Workhorses)** (@ `update-dbs/swissknife_1.81/lib/SWISS/CCalt_prod.pm`) -> Impact: **67.2** | LOC: 75
- `wrapOn` **(Many-Argument Workhorses)** (@ `update-dbs/swissknife_1.81/lib/SWISS/TextFunc.pm`) -> Impact: **66.4** | LOC: 111
- `addAsNewGeneGroup` **(Many-Argument Workhorses)** (@ `update-dbs/swissknife_1.81/lib/SWISS/GNs.pm`) -> Impact: **65.1** | LOC: 127
- `fromText` **(Many-Argument Workhorses)** (@ `update-dbs/swissknife_1.81/lib/SWISS/CCalt_prod.pm`) -> Impact: **60.0** | LOC: 195
- `getEvidenceTagsString` **(Many-Argument Workhorses)** (@ `update-dbs/swissknife_1.81/lib/SWISS/CCalt_prod.pm`) -> Impact: **58.2** | LOC: 86

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `update-dbs/swissknife_1.81/lib/SWISS` | 45 | 8355.66 | 46.76% | 12.51% |
| `bin` | 12 | 807.3 | 35.25% | 1.59% |
| `update-dbs/swissknife_1.81/lib/SWISS/Stars` | 5 | 249.3 | 22.71% | 17.17% |
| `update-dbs` | 3 | 85.82 | 29.8% | 12.58% |
| `db/cm/__build` | 7 | 50.1 | 3.43% | 0.0% |
| `__monolith__` | 3 | 26.98 | 0.0% | 0.0% |
| `.github/workflows` | 1 | 8.0 | 4.21% | 0.0% |
| `db/cm` | 1 | 1.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `update-dbs/swissknife_1.81/lib/SWISS/CC.pm` -> **66.6298%** Exposure
- `update-dbs/swissknife_1.81/lib/SWISS/Refs.pm` -> **47.7425%** Exposure
- `update-dbs/swissknife_1.81/lib/SWISS/Ref.pm` -> **44.0608%** Exposure
- `update-dbs/swissknife_1.81/lib/SWISS/OSs.pm` -> **40.0808%** Exposure
- `update-dbs/Makefile` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `update-dbs/swissknife_1.81/lib/SWISS/CC.pm` -> **100.0%** Exposure
- `update-dbs/swissknife_1.81/lib/SWISS/CCcatalytic_activity.pm` -> **100.0%** Exposure
- `update-dbs/swissknife_1.81/lib/SWISS/CCdisease.pm` -> **100.0%** Exposure
- `update-dbs/swissknife_1.81/lib/SWISS/CRC64.pm` -> **100.0%** Exposure
- `update-dbs/swissknife_1.81/lib/SWISS/DRs.pm` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `update-dbs/swissknife_1.81/lib/SWISS/ListBase.pm` -> **8** Orphaned Functions | **0** Duplicates
- `update-dbs/swissknife_1.81/lib/SWISS/Entry.pm` -> **3** Orphaned Functions | **0** Duplicates
- `update-dbs/swissknife_1.81/lib/SWISS/GNs.pm` -> **3** Orphaned Functions | **0** Duplicates
- `update-dbs/swissknife_1.81/lib/SWISS/OSs.pm` -> **3** Orphaned Functions | **0** Duplicates
- `update-dbs/swissknife_1.81/lib/SWISS/Ref.pm` -> **3** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `399` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `update-dbs/swissknife_1.81/lib/SWISS/CCalt_prod.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.644)
- **Top Global Matches:** file_cluster_6: 8.644, file_cluster_8: 9.4, file_cluster_4: 16.353
- **Magnitude:** 1063.9 | **LOC:** 1709 | **CtrlFlow:** 25.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 8.19; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.5%), Complexity Load (formerly Cognitive Load) (65.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deleteEvidenceTags` **(Many-Argument Workhorses)** (Impact: 70.8)
  * `toString` **(Compute Cores)** (Impact: 68.7)
  * `hasEvidenceTag` **(Many-Argument Workhorses)** (Impact: 67.2)
  * `fromText` **(Many-Argument Workhorses)** (Impact: 60.0)
  * `getEvidenceTagsString` **(Many-Argument Workhorses)** (Impact: 58.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 107 instances
* *State Mutation (weighted view):* 362
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 269`, Structural Keywords (return/def/void/export) `structural_boundaries: 297`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 34`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 148`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.19
  * `Betweenness (structural):` 1.9e-05 | `Closeness (structural):` 0.013158
  * `Imports (Out-Degree: 2):` Carp, Exporter, SWISS::BaseClass, SWISS::TextFunc, strict, vars
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `update-dbs/swissknife_1.81/lib/SWISS/GNs.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.136)
- **Top Global Matches:** file_cluster_6: 7.136, file_cluster_4: 7.658, file_cluster_15: 14.658
- **Magnitude:** 666.7 | **LOC:** 990 | **CtrlFlow:** 27.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 7.688; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.8%), Guard Balance (formerly Safety Score) (69.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addAsNewGeneGroup` **(Many-Argument Workhorses)** (Impact: 65.1)
  * `addAsNewSynonym` **(Many-Argument Workhorses)** (Impact: 56.6)
  * `delete` **(Many-Argument Workhorses)** (Impact: 41.3)
  * `replaceGeneGroup` **(Many-Argument Workhorses)** (Impact: 26.7)
  * `replace` **(Many-Argument Workhorses)** (Impact: 22.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 87 instances
* *State Mutation (weighted view):* 265
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 164`, Structural Keywords (return/def/void/export) `structural_boundaries: 193`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 91`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.688
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` Carp, Data::Dumper, Exporter, SWISS::GeneGroup, SWISS::ListBase, SWISS::TextFunc, strict, vars
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `update-dbs/swissknife_1.81/lib/SWISS/DEs.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.442)
- **Top Global Matches:** file_cluster_6: 8.442, file_cluster_8: 10.575, file_cluster_4: 15.771
- **Magnitude:** 607.74 | **LOC:** 822 | **CtrlFlow:** 21.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 7.688; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.6%), Guard Balance (formerly Safety Score) (67.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `advancedParseNew` **(Many-Argument Workhorses)** (Impact: 98.1)
  * `toStringNew` **(Many-Argument Workhorses)** (Impact: 73.4)
  * `to_old_format` **(Compute Cores)** (Impact: 33.8)
  * `sort` **(Compute Cores)** (Impact: 32.5)
  * `advancedParse` **(Compute Cores)** (Impact: 17.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 73 instances
* *State Mutation (weighted view):* 234
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 110`, Structural Keywords (return/def/void/export) `structural_boundaries: 208`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 88`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 21`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.688
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` Carp, Exporter, SWISS::DE, SWISS::ListBase, SWISS::TextFunc, strict, vars
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `update-dbs/swissknife_1.81/lib/SWISS/FTs.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.451)
- **Top Global Matches:** file_cluster_8: 6.451, file_cluster_6: 14.34, file_cluster_4: 22.905
- **Magnitude:** 511.8 | **LOC:** 520 | **CtrlFlow:** 28.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 7.688; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.5%), Guard Balance (formerly Safety Score) (74.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_FTtoText` **(Many-Argument Workhorses)** (Impact: 118.4)
  * `fromText` **(Compute Cores)** (Impact: 44.0)
  * `sort` **(Compute Cores)** (Impact: 37.1)
    * *Intent:* #sorting based on annotation rule ANN027, #and additional instructions from Amos. #FTs should be sor...
  * `_cleanDescription` **(Type Conversions)** (Impact: 22.7)
    * *Intent:* # remove wrongly inserted ' ' in description of CONFLICT, VARIANT, VAR_SEQ and VARSPLIC
  * `process_current_ft` **(Many-Argument Workhorses)** (Impact: 17.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 72 instances
* *State Mutation (weighted view):* 219
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 83`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 75`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 8`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.688
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Carp, Exporter, SWISS::ListBase, SWISS::TextFunc, strict, vars
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bin/prokka` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.788)
- **Top Global Matches:** file_cluster_15: 6.788, file_cluster_11: 7.227, file_cluster_2: 8.481
- **Magnitude:** 498.12 | **LOC:** 1834 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 62.5%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **30**; blast radius 7.688; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (80.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `usage` **(Compute Cores)** (Impact: 15.5)
  * `clean_db` **(Compute Cores)** (Impact: 11.8)
    * *Intent:* #----------------------------------------------------------------------
  * `check_tool` **(Compute Cores)** (Impact: 11.2)
  * `setup_db` **(I/O & Config Routines)** (Impact: 10.9)
    * *Intent:* #----------------------------------------------------------------------
  * `setOptions` **(I/O & Config Routines)** (Impact: 10.5)
    * *Intent:* #---------------------------------------------------------------------- # Option setting routines
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 104 instances
* *State Mutation (weighted view):* 324
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 282`, Structural Keywords (return/def/void/export) `structural_boundaries: 313`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 26`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 18`, State Mutation `state_mutation: 116`, Commented-Out Code `dead_code: 4`, FIXME / HACK Markers `fragile_debt: 10`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 22`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.688
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Bio::Root::Version, Bio::SearchIO, Bio::Seq, Bio::SeqFeature::Generic, Bio::SeqIO, Bio::Tools::GFF, Bio::Tools::GuessSeqFormat, Cwd...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `update-dbs/swissknife_1.81/lib/SWISS/TextFunc.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.273)
- **Top Global Matches:** file_cluster_6: 8.273, file_cluster_8: 9.515, file_cluster_4: 16.026
- **Magnitude:** 481.36 | **LOC:** 624 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **43** in-repo importer(s); it depends on **5**; blast radius 156.831; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.9%), Complexity Load (formerly Cognitive Load) (70.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `wrapOn` **(Many-Argument Workhorses)** (Impact: 66.4)
  * `toMixedCase` **(Compute Cores)** (Impact: 42.3)
  * `removeInternalComments` **(Compute Cores)** (Impact: 31.5)
    * *Intent:* # # Functions used to cleanup entries in annotators' jobs # #removes wild ** comments throughout an ...
  * `insertLineGroup` **(Many-Argument Workhorses)** (Impact: 26.6)
  * `joinWith` **(Many-Argument Workhorses)** (Impact: 14.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 70 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 227
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 93`, Structural Keywords (return/def/void/export) `structural_boundaries: 115`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 87`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 156.831
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.568206
  * `Imports (Out-Degree: 0):` Carp, Exporter, need, strict, vars
  * `Imported By (In-Degree: 43):` (Excluded from Brief to save tokens)

### `update-dbs/swissknife_1.81/lib/SWISS/ListBase.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.981)
- **Top Global Matches:** file_cluster_15: 5.981, file_cluster_11: 7.94, file_cluster_12: 8.189
- **Magnitude:** 396.72 | **LOC:** 858 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **8**; blast radius 74.296; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.6%), Complexity Load (formerly Cognitive Load) (54.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addEvidenceTag` **(Many-Argument Workhorses)** (Impact: 25.6)
  * `get` **(Compute Cores)** (Impact: 17.7)
  * `del` **(Compute Cores)** (Impact: 17.3)
  * `cmp` **(Compute Cores)** (Impact: 13.4)
    * *Intent:* # compare self to another list # returns 0 if both lists are equal, # -1 if self is subset of the ar...
  * `union` **(Compute Cores)** (Impact: 13.3)
    * *Intent:* # return the union with another list # usage: @myary = $mylistbase->union(@otherary,...); # or @myar...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 113
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 81`, Structural Keywords (return/def/void/export) `structural_boundaries: 207`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 51`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 74.296
  * `Betweenness (structural):` 0.00309 | `Closeness (structural):` 0.316296
  * `Imports (Out-Degree: 1):` Carp, Data::Dumper, Exporter, SWISS::BaseClass, del, get, strict, vars
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `update-dbs/swissknife_1.81/lib/SWISS/Ref.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.628)
- **Top Global Matches:** file_cluster_6: 6.628, file_cluster_4: 12.0, file_cluster_8: 13.954
- **Magnitude:** 373.26 | **LOC:** 555 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 9.866; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.0%), Guard Balance (formerly Safety Score) (70.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `toText` **(Compute Cores)** (Impact: 52.7)
  * `fromText` **(Many-Argument Workhorses)** (Impact: 52.1)
  * `pubtype` **(Compute Cores)** (Impact: 16.5)
  * `rc_sort` **(Compute Cores)** (Impact: 11.0)
  * `unpackRL` **(Compute Cores)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 57 instances
* *Manual Memory Allocation (weighted view):* 18
* *State Mutation (weighted view):* 180
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 120`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 66`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 14`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.866
  * `Betweenness (structural):` 0.000263 | `Closeness (structural):` 0.013158
  * `Imports (Out-Degree: 4):` Carp, Exporter, SWISS::BaseClass, SWISS::ListBase, SWISS::RCelement, SWISS::TextFunc, strict, vars
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `update-dbs/swissknife_1.81/lib/SWISS/Entry.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.275)
- **Top Global Matches:** file_cluster_4: 7.275, file_cluster_15: 7.29, file_cluster_16: 9.064
- **Magnitude:** 353.76 | **LOC:** 755 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 14.223; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.7%), Complexity Load (formerly Cognitive Load) (39.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `toFasta` **(Compute Cores)** (Impact: 37.3)
  * `AUTOLOAD` **(Compute Cores)** (Impact: 25.1)
  * `isoFormSequence` **(Compute Cores)** (Impact: 21.5)
  * `isoIds` **(Compute Cores)** (Impact: 13.0)
  * `toText` **(Compute Cores)** (Impact: 12.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 9 instances
* *Amplified Cascading Flux:* 32 instances
* *Manual Memory Allocation (weighted view):* 17
* *State Mutation (weighted view):* 103
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 103`, Structural Keywords (return/def/void/export) `structural_boundaries: 209`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 39`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 28`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.223
  * `Betweenness (structural):` 0.000175 | `Closeness (structural):` 0.026316
  * `Imports (Out-Degree: 1):` Carp, Exporter, SWISS::TextFunc, e, strict, vars
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `update-dbs/swissknife_1.81/lib/SWISS/Stars.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.162)
- **Top Global Matches:** file_cluster_8: 6.162, file_cluster_6: 14.084, file_cluster_4: 22.639
- **Magnitude:** 298.88 | **LOC:** 471 | **CtrlFlow:** 26.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 7.688; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.1%), Guard Balance (formerly Safety Score) (66.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cleanUpReferences` **(Compute Cores)** (Impact: 42.3)
  * `translate` **(Many-Argument Workhorses)** (Impact: 38.9)
    * *Intent:* # the curator's comments are in a block # started by $curatedStart and # terminated by $curatedStop...
  * `AUTOLOAD` **(Many-Argument Workhorses)** (Impact: 32.5)
  * `toText` **(Compute Cores)** (Impact: 23.1)
  * `update` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* # Stars is a master object like entry. Therefore it has to update itself # and its subobjects. The t...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 36 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 48`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.688
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` Carp, Exporter, SWISS::Stars::DR, SWISS::Stars::EV, SWISS::Stars::aa, SWISS::Stars::default, strict, vars
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `update-dbs/swissknife_1.81/lib/SWISS/CCs.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.063)
- **Top Global Matches:** file_cluster_15: 6.063, file_cluster_16: 8.017, file_cluster_2: 8.621
- **Magnitude:** 279.84 | **LOC:** 519 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 7.688; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.2%), Complexity Load (formerly Cognitive Load) (66.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_chooseType` **(Compute Cores)** (Impact: 21.0)
  * `_sort_cmp` **(Compute Cores)** (Impact: 20.6)
  * `del` **(Compute Cores)** (Impact: 15.7)
  * `sort` **(Compute Cores)** (Impact: 13.9)
  * `fromText` **(Compute Cores)** (Impact: 10.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 137
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 116`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 47`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 15`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.688
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` Carp, Exporter, SWISS::CC, SWISS::CCalt_prod, SWISS::CCbpc_properties, SWISS::CCcatalytic_activity, SWISS::CCcofactor, SWISS::CCcopyright...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `update-dbs/swissknife_1.81/lib/SWISS/CCcatalytic_activity.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.702)
- **Top Global Matches:** file_cluster_4: 6.702, file_cluster_15: 10.326, file_cluster_9: 11.194
- **Magnitude:** 266.34 | **LOC:** 361 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 8.19; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.4%), Guard Balance (formerly Safety Score) (68.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fromText` **(Compute Cores)** (Impact: 34.4)
  * `_activity_to_text` **(Compute Cores)** (Impact: 16.5)
  * `activity_reaction` **(Compute Cores)** (Impact: 14.9)
  * `activity_rhea` **(Compute Cores)** (Impact: 12.7)
  * `activity_ec` **(Compute Cores)** (Impact: 12.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 112
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 93`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 40`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.19
  * `Betweenness (structural):` 1.9e-05 | `Closeness (structural):` 0.013158
  * `Imports (Out-Degree: 3):` Carp, SWISS::BaseClass, SWISS::CC, SWISS::TextFunc, strict, vars
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `update-dbs/swissknife_1.81/lib/SWISS/DRs.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.645)
- **Top Global Matches:** file_cluster_6: 7.645, file_cluster_8: 12.812, file_cluster_4: 13.689
- **Magnitude:** 256.26 | **LOC:** 416 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 7.688; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sort` **(Compute Cores)** (Impact: 37.3)
    * *Intent:* # EMBL DR lines must never be sorted. The sort order stems from EMBL # join statements and merges be...
  * `toText` **(Compute Cores)** (Impact: 35.5)
  * `fromText` **(Compute Cores)** (Impact: 19.8)
  * `_dbIndex` **(Compute Cores)** (Impact: 6.5)
    * *Intent:* # * Private methods/functions
  * `pids` **(Parameter Forwarders)** (Impact: 4.4)
    * *Intent:* # The EMBL protein identifiers introduced in 1999 are of the form # xxxxx.yy, e.g. CAA33128.1 # If $...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 41 instances
* *State Mutation (weighted view):* 124
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 42`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 12`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.688
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Carp, Data::Dumper, Exporter, SWISS::ListBase, SWISS::TextFunc, strict, vars
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `update-dbs/swissknife_1.81/lib/SWISS/CC.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.118)
- **Top Global Matches:** file_cluster_4: 7.118, file_cluster_6: 8.996, file_cluster_15: 12.815
- **Magnitude:** 239.46 | **LOC:** 283 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 12.832; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.1%), Complexity Load (formerly Cognitive Load) (70.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `toString` **(Many-Argument Workhorses)** (Impact: 41.9)
  * `blocks2String` **(Compute Cores)** (Impact: 21.1)
  * `fromText` **(Compute Cores)** (Impact: 19.8)
  * `parse2Blocks` **(Type Conversions)** (Impact: 7.7)
  * `wrap` **(Parameter Forwarders)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 117
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 41`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.832
  * `Betweenness (structural):` 0.000107 | `Closeness (structural):` 0.039474
  * `Imports (Out-Degree: 2):` Carp, Exporter, SWISS::BaseClass, SWISS::TextFunc, strict, vars
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `update-dbs/swissknife_1.81/lib/SWISS/GeneGroup.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.301)
- **Top Global Matches:** file_cluster_15: 5.301, file_cluster_16: 7.873, file_cluster_11: 7.963
- **Magnitude:** 186.3 | **LOC:** 377 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 9.866; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.1%), Complexity Load (formerly Cognitive Load) (27.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fromText` **(Compute Cores)** (Impact: 15.5)
  * `toText` **(Compute Cores)** (Impact: 9.5)
  * `Synonyms` **(Compute Cores)** (Impact: 7.8)
  * `shift` **(Compute Cores)** (Impact: 7.3)
  * `pop` **(Compute Cores)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 118`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 21`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 26`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.866
  * `Betweenness (structural):` 0.000175 | `Closeness (structural):` 0.013158
  * `Imports (Out-Degree: 3):` Carp, Exporter, SWISS::GN, SWISS::ListBase, SWISS::TextFunc, strict, vars
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `update-dbs/swissknife_1.81/lib/SWISS/BaseClass.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.897)
- **Top Global Matches:** file_cluster_12: 6.897, file_cluster_15: 6.923, file_cluster_16: 9.018
- **Magnitude:** 155.6 | **LOC:** 386 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **21** in-repo importer(s); it depends on **6**; blast radius 145.707; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.3%), Complexity Load (formerly Cognitive Load) (33.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addEvidenceTag` **(Compute Cores)** (Impact: 16.4)
  * `_containsFields` **(Compute Cores)** (Impact: 13.3)
    * *Intent:* # helper function for checkClashes # less said about this the better #
  * `AUTOLOAD` **(Defensive Guards)** (Impact: 11.4)
    * *Intent:* # makes it appear that there are functions # of the same names as the member variables # which get a...
  * `check4Clashes` **(Defensive Guards)** (Impact: 8.0)
    * *Intent:* # checks for name clashes between a class and all of it's base classes. # Supports multiple inherita...
  * `rebless` **(Defensive Guards)** (Impact: 5.7)
    * *Intent:* # reblesses a reference to a base class object into your class # adds the apropreate members with th...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 157`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 21`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 145.707
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.386696
  * `Imports (Out-Degree: 0):` Carp, Data::Dumper, Exporter, strict, the, vars
  * `Imported By (In-Degree: 21):` (Excluded from Brief to save tokens)

### `update-dbs/swissknife_1.81/lib/SWISS/CCinteraction.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.781)
- **Top Global Matches:** file_cluster_6: 7.781, file_cluster_4: 11.638, file_cluster_8: 15.766
- **Magnitude:** 152.44 | **LOC:** 185 | **CtrlFlow:** 31.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 8.19; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.6%), Guard Balance (formerly Safety Score) (66.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sort` **(Compute Cores)** (Impact: 36.9)
  * `fromText` **(Compute Cores)** (Impact: 23.4)
  * `comment` **(Compute Cores)** (Impact: 15.1)
  * `new` **(Type Conversions)** (Impact: 3.2)
  * `toString` **(Parameter Forwarders)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 18 instances
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 25`, Commented-Out Code `dead_code: 3`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.19
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.013158
  * `Imports (Out-Degree: 2):` Carp, SWISS::ListBase, SWISS::TextFunc, strict, vars
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `update-dbs/swissknife_1.81/lib/SWISS/CCdisease.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.32)
- **Top Global Matches:** file_cluster_15: 5.32, file_cluster_11: 6.883, file_cluster_16: 7.984
- **Magnitude:** 150.48 | **LOC:** 266 | **CtrlFlow:** 12.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 8.19; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.8%), Complexity Load (formerly Cognitive Load) (61.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `comment` **(Compute Cores)** (Impact: 12.4)
  * `fromText` **(Compute Cores)** (Impact: 10.6)
  * `disease` **(Compute Cores)** (Impact: 6.5)
  * `mim` **(Parameter Forwarders)** (Impact: 3.9)
  * `description` **(Parameter Forwarders)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 82
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 30`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.19
  * `Betweenness (structural):` 1.9e-05 | `Closeness (structural):` 0.013158
  * `Imports (Out-Degree: 2):` Carp, SWISS::BaseClass, SWISS::TextFunc, strict, vars
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `update-dbs/swissknife_1.81/lib/SWISS/CCcofactor.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.513)
- **Top Global Matches:** file_cluster_15: 7.513, file_cluster_9: 8.302, file_cluster_11: 8.888
- **Magnitude:** 149.62 | **LOC:** 233 | **CtrlFlow:** 23.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 8.19; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.4%), Guard Balance (formerly Safety Score) (67.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fromText` **(Compute Cores)** (Impact: 26.0)
  * `comment` **(Compute Cores)** (Impact: 16.5)
  * `toString` **(Compute Cores)** (Impact: 14.2)
  * `structured_names` **(Compute Cores)** (Impact: 7.8)
  * `new` **(Type Conversions)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 21 instances
* *State Mutation (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 26`, Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.19
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.013158
  * `Imports (Out-Degree: 3):` Carp, SWISS::CC, SWISS::ListBase, SWISS::TextFunc, strict, vars
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `update-dbs/swissknife_1.81/lib/SWISS/CCsubcell_location.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.706)
- **Top Global Matches:** file_cluster_15: 5.706, file_cluster_11: 7.318, file_cluster_16: 8.077
- **Magnitude:** 139.32 | **LOC:** 250 | **CtrlFlow:** 16.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 8.19; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.7%), Complexity Load (formerly Cognitive Load) (61.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `comment` **(Compute Cores)** (Impact: 24.2)
  * `fromText` **(Compute Cores)** (Impact: 15.6)
  * `note` **(Compute Cores)** (Impact: 6.5)
  * `toString` **(Compute Cores)** (Impact: 6.4)
  * `locations` **(Parameter Forwarders)** (Impact: 3.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 23`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.19
  * `Betweenness (structural):` 1.9e-05 | `Closeness (structural):` 0.013158
  * `Imports (Out-Degree: 2):` Carp, SWISS::BaseClass, SWISS::TextFunc, strict, vars
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `update-dbs/swissknife_1.81/lib/SWISS/OSs.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.89)
- **Top Global Matches:** file_cluster_6: 7.89, file_cluster_4: 11.279, file_cluster_8: 16.081
- **Magnitude:** 134.36 | **LOC:** 219 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 7.688; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `scientific2rc` **(Compute Cores)** (Impact: 37.3)
    * *Intent:* # convert scientific name to the abbreviated form as it is used # in the RC SPECIES line # $superreg...
  * `toText` **(Compute Cores)** (Impact: 10.9)
  * `fromText` **(Compute Cores)** (Impact: 4.9)
  * `new` **(Type Conversions)** (Impact: 3.2)
  * `initialize` **(Interface Declarations)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 26`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.688
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` Carp, Exporter, SWISS::ListBase, SWISS::OS, SWISS::TextFunc, input, strict, vars
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `update-dbs/swissknife_1.81/lib/SWISS/IDs.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.673)
- **Top Global Matches:** file_cluster_15: 6.673, file_cluster_11: 7.896, file_cluster_9: 8.315
- **Magnitude:** 132.48 | **LOC:** 196 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 7.688; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (75.5%), Complexity Load (formerly Cognitive Load) (60.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (20.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `toText` **(Compute Cores)** (Impact: 15.6)
  * `fromText` **(Compute Cores)** (Impact: 14.2)
  * `new` **(Type Conversions)** (Impact: 3.2)
  * `initialize` **(Parameter Forwarders)** (Impact: 1.8)
  * `sort` **(Interface Declarations)** (Impact: 1.1)
    * *Intent:* # IDs must never be sorted, overwrite the inherited sort method.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 36`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 7.688
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Carp, Exporter, SWISS::ListBase, SWISS::TextFunc, strict, vars
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `update-dbs/swissknife_1.81/lib/SWISS/CCbpc_properties.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.575)
- **Top Global Matches:** file_cluster_15: 6.575, file_cluster_11: 8.226, file_cluster_16: 8.648
- **Magnitude:** 124.48 | **LOC:** 230 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 8.19; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.9%), Complexity Load (formerly Cognitive Load) (49.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fromText` **(Compute Cores)** (Impact: 19.7)
  * `comment` **(Compute Cores)** (Impact: 12.3)
  * `sort` **(Compute Cores)** (Impact: 12.0)
  * `properties` **(Compute Cores)** (Impact: 6.1)
  * `fields` **(Defensive Guards)** (Impact: 5.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.19
  * `Betweenness (structural):` 1.9e-05 | `Closeness (structural):` 0.013158
  * `Imports (Out-Degree: 2):` Carp, SWISS::BaseClass, SWISS::TextFunc, strict, vars
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `update-dbs/swissknife_1.81/lib/SWISS/Stars/EV.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.122)
- **Top Global Matches:** file_cluster_15: 6.122, file_cluster_13: 8.123, file_cluster_16: 8.365
- **Magnitude:** 111.04 | **LOC:** 262 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 9.321; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.9%), Complexity Load (formerly Cognitive Load) (23.7%)
- **Documentation Coverage:** 20.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_addEvidence` **(Many-Argument Workhorses)** (Impact: 20.2)
    * *Intent:* # if $update is set, the evidence date will be updated if the entry already # exists.
  * `sort` **(Compute Cores)** (Impact: 8.2)
  * `fromText` **(Compute Cores)** (Impact: 6.6)
  * `max` **(Parameter Forwarders)** (Impact: 5.6)
  * `addEvidence` **(Parameter Forwarders)** (Impact: 5.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 18`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.321
  * `Betweenness (structural):` 0.000132 | `Closeness (structural):` 0.013158
  * `Imports (Out-Degree: 2):` Carp, Exporter, SWISS::ListBase, SWISS::TextFunc, strict, vars
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `update-dbs/swissknife_1.81/lib/SWISS/Journal.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.335)
- **Top Global Matches:** file_cluster_9: 7.335, file_cluster_15: 7.493, file_cluster_2: 7.564
- **Magnitude:** 110.54 | **LOC:** 1074 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 7.688; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.8%), Mutation Surface (formerly State Flux) (29.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (20.8%), Debt Markers (formerly Tech Debt) (8.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `name2swiss` **(Compute Cores)** (Impact: 11.0)
  * `_load_ISSN2JOURNAL_STAGE2` **(I/O & Config Routines)** (Impact: 7.8)
  * `_load_JOURNAL2ISSN` **(I/O & Config Routines)** (Impact: 7.7)
  * `issn2name` **(Compute Cores)** (Impact: 6.6)
  * `name2issn` **(Compute Cores)** (Impact: 4.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 14`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 4`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 7.688
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Carp, Exporter, strict, vars
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `update-dbs/swissknife_1.81/lib/SWISS/CCcopyright.pm` (PERL) | Magnitude: 24.04 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 31), Space Indentation (indent_spaces: 24), Public / Exported Surface (api: 8), Imports & Includes (import: 6)
- `update-dbs/swissknife_1.81/lib/SWISS/Refs.pm` (PERL) | Magnitude: 46.56 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 34), Explicit Casts & Conversions (explicit_casts: 11), Public / Exported Surface (api: 8)
- `update-dbs/swissknife_1.81/lib/SWISS/OGs.pm` (PERL) | Magnitude: 97.56 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 39), State Mutation (state_mutation: 23), Branches & Conditionals (branch: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `update-dbs/swissknife_1.81/lib/SWISS/BaseClass.pm` (PERL) | Magnitude: 155.6 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 157), Space Indentation (indent_spaces: 132), Branches & Conditionals (branch: 32), Calls & Signatures With Arguments (args: 27)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `update-dbs/swissknife_1.81/lib/SWISS/Entry.pm` (PERL) | Magnitude: 353.76 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 334), Structural Keywords (return/def/void/export) (structural_boundaries: 209), Branches & Conditionals (branch: 103), State Mutation (state_mutation: 39)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `update-dbs/swissknife_1.81/lib/SWISS/CCalt_prod.pm` -> **Torsten Seemann** (100.0% isolated ownership) | Magnitude: 1063.9
- `update-dbs/swissknife_1.81/lib/SWISS/GNs.pm` -> **Torsten Seemann** (100.0% isolated ownership) | Magnitude: 666.7
- `update-dbs/swissknife_1.81/lib/SWISS/DEs.pm` -> **Torsten Seemann** (100.0% isolated ownership) | Magnitude: 607.74
- `update-dbs/swissknife_1.81/lib/SWISS/FTs.pm` -> **Torsten Seemann** (100.0% isolated ownership) | Magnitude: 511.8
- `update-dbs/swissknife_1.81/lib/SWISS/TextFunc.pm` -> **Torsten Seemann** (100.0% isolated ownership) | Magnitude: 481.36

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `update-dbs/swissknife_1.81/lib/SWISS/ListBase.pm` -> **Severity: 0.308** (Bridge: 0.0031 * Flux: 99.7414%)
- `update-dbs/swissknife_1.81/lib/SWISS/KW.pm` -> **Severity: 0.053** (Bridge: 0.0006 * Flux: 86.8266%)
- `update-dbs/swissknife_1.81/lib/SWISS/Ref.pm` -> **Severity: 0.026** (Bridge: 0.0003 * Flux: 100.0%)
- `update-dbs/swissknife_1.81/lib/SWISS/Entry.pm` -> **Severity: 0.017** (Bridge: 0.0002 * Flux: 99.5517%)
- `update-dbs/swissknife_1.81/lib/SWISS/GeneGroup.pm` -> **Severity: 0.017** (Bridge: 0.0002 * Flux: 99.2503%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `update-dbs/swissknife_1.81/lib/SWISS/TextFunc.pm` -> **Severity: 40.866** (Embedded: 0.5682 * Error Risk: 71.9218%)
- `update-dbs/swissknife_1.81/lib/SWISS/BaseClass.pm` -> **Severity: 22.15** (Embedded: 0.3867 * Error Risk: 57.2812%)
- `update-dbs/swissknife_1.81/lib/SWISS/ListBase.pm` -> **Severity: 18.544** (Embedded: 0.3163 * Error Risk: 58.6293%)
- `update-dbs/swissknife_1.81/lib/SWISS/CC.pm` -> **Severity: 2.964** (Embedded: 0.0395 * Error Risk: 75.098%)
- `update-dbs/swissknife_1.81/lib/SWISS/KW.pm` -> **Severity: 2.072** (Embedded: 0.0395 * Error Risk: 52.4979%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `update-dbs/swissknife_1.81/lib/SWISS/TextFunc.pm` -> **Severity: 15683.1** (Blast Radius: 156.831 * Doc Risk: 100.0%)
- `update-dbs/swissknife_1.81/lib/SWISS/BaseClass.pm` -> **Severity: 14570.7** (Blast Radius: 145.707 * Doc Risk: 100.0%)
- `update-dbs/swissknife_1.81/lib/SWISS/ListBase.pm` -> **Severity: 7429.6** (Blast Radius: 74.296 * Doc Risk: 100.0%)
- `update-dbs/swissknife_1.81/lib/SWISS/KW.pm` -> **Severity: 1640.1** (Blast Radius: 16.401 * Doc Risk: 100.0%)
- `update-dbs/swissknife_1.81/lib/SWISS/Entry.pm` -> **Severity: 1422.3** (Blast Radius: 14.223 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 65 literal sites + 6 sites through wrappers = 71

- `err` (function, panics_and_aborts, primitive): 5 call sites in 1 files -- `bin/prokka`
- `list_db` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `bin/prokka`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1842 call pairs -- scoped 12.6%, unique 0.0%, ambiguous 0.1%, external 87.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| perl | 1816 | 12.8% | 0.0% | 0.1% | 87.1% |
| shell | 26 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 60 source files by call graph, 0 headers by include count, 17 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `update-dbs/swissknife_1.81/lib/SWISS/TextFunc.pm` | 30 (+2 possible) | 50 | 4 |
| `update-dbs/swissknife_1.81/lib/SWISS/CC.pm` | 2 | 4 | 0 |
| `update-dbs/swissknife_1.81/lib/SWISS/CRC64.pm` | 1 | 1 | 0 |
| `update-dbs/swissknife_1.81/lib/SWISS/ListBase.pm` | 1 (+1 possible) | 1 | 0 |
| `update-dbs/swissknife_1.81/lib/SWISS/Stars/EV.pm` | 1 | 1 | 0 |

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
