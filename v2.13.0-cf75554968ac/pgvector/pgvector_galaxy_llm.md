# ARCHITECTURAL_BRIEF: pgvector
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/pgvector/pgvector.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 153 analyzed artifact(s), 15467 LOC.
- **Load-bearing artifact:** `sql/vector--0.6.2--0.7.0.sql` -- 10 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/ivfbuild.c` -- pulls in 34 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/hnswutils.c` at magnitude 1233.28 (structural weight, not risk).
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
| Total Artifacts | 161 |
| Analyzed Artifacts (Scanned) | 153 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 8 |
| Total LOC | 15467 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 95.0% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5624 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4019 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.2479 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| POSTGRESQL | 56 | 1714 | 36.6% |
| PERL | 48 | 2895 | 31.4% |
| C | 31 | 10603 | 20.3% |
| PLAINTEXT | 12 | 0 | 7.8% |
| MARKDOWN | 2 | 0 | 1.3% |
| YAML | 1 | 138 | 0.7% |
| DOCKERFILE | 1 | 19 | 0.7% |
| JSON | 1 | 49 | 0.7% |
| MAKEFILE | 1 | 49 | 0.7% |

## 4.1 SOURCE ENCODINGS
All 153 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 34%, Declarative / Non-Code 29%, Many-Argument Workhorses Files 12%, Compute Cores Files 9%, Encapsulated Accessors Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 139 | 90.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 14 | 9.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 8*

**Composition by Extension & Reason:**
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.out`: 1x Excluded (Saturation: Line 31 exceeds 500 chars), 1x Excluded (Embedded Array/Matrix Payload: 2246 commas in 725 LOC)
- `.win`: 1x Excluded (Unsupported Extension: '.win')
- `.sql`: 1x Excluded (Static Asset Blob without Intent: 1218 LOC)
- `.control`: 1x Excluded (Unsupported Extension: '.control')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 91.4 | 12.9 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 31.0 | 43.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.3 | 4.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 13.0 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 98.6 | 5.0 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 16.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 43.2 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 727 | 54 | 6 | `test/sql/cast.sql` |
| cleanup | 63 | 11 | 0 | `test/sql/ivfflat_vector.sql` |
| guards | 398 | 72 | 6 | `src/hnswutils.c` |
| danger | 145 | 28 | 4 | `test/sql/ivfflat_vector.sql` |
| concurrency | 2 | 2 | 0 | `test/t/007_ivfflat_inserts.pl` |
| connectivity | 536 | 60 | 4 | `src/hnsw.h` |
| io | 21 | 4 | 0 | `.github/workflows/build.yml` |
| crypto | 0 | 0 | 0 | - |
| ipc | 11 | 1 | 0 | `Makefile` |
| time | 2 | 2 | 0 | `test/t/007_ivfflat_inserts.pl` |
| serialization | 0 | 0 | 0 | - |
| regex | 109 | 37 | 2 | `test/t/017_hnsw_filtering.pl` |
| events | 0 | 0 | 0 | - |
| tests | 240 | 48 | 5 | `test/t/017_hnsw_filtering.pl` |
| docs | 1 | 1 | 0 | `.github/workflows/build.yml` |
| debt | 22 | 14 | 0 | `src/ivfkmeans.c` |
| mutation | 3829 | 90 | 67 | `src/hnswutils.c` |
| dead_code | 59 | 19 | 1 | `src/hnswutils.c` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 141 | 43 | 3 | `src/halfutils.c` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `.github/workflows/build.yml` (Hits: 6)
- `test/sql/copy.sql` (Hits: 6)
- `Dockerfile` (Hits: 5)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **vector--0.6.2--0.7.0.sql** (`sql/vector--0.6.2--0.7.0.sql`) — 10 inbound connections
2. **vector.h** (`src/vector.h`) — 10 inbound connections
3. **halfvec.h** (`src/halfvec.h`) — 8 inbound connections
4. **ivfflat.h** (`src/ivfflat.h`) — 8 inbound connections
5. **hnsw.h** (`src/hnsw.h`) — 7 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **ivfbuild.c** (`src/ivfbuild.c`) — 34 outbound dependencies
2. **hnsw.c** (`src/hnsw.c`) — 30 outbound dependencies
3. **hnswbuild.c** (`src/hnswbuild.c`) — 30 outbound dependencies
4. **ivfflat.c** (`src/ivfflat.c`) — 26 outbound dependencies
5. **vector.c** (`src/vector.c`) — 24 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `AddElementOnDisk` **(Many-Argument Workhorses)** (@ `src/hnswinsert.c`) -> Impact: **148.0** | LOC: 266
  * *Intent:* /* * Add to element and neighbor pages */
- `HnswSearchLayer` **(Many-Argument Workhorses)** (@ `src/hnswutils.c`) -> Impact: **124.6** | LOC: 172
  * *Intent:* /* * Algorithm 2 from paper */
- `ElkanKmeans` **(Many-Argument Workhorses)** (@ `src/ivfkmeans.c`) -> Impact: **94.0** | LOC: 239
  * *Intent:* /* * Use Elkan for performance. This requires distance function to satisfy triangle inequality. * * We use L2 distance for L2 (not L2 squared like ind...
- `SelectNeighbors` **(Many-Argument Workhorses)** (@ `src/hnswutils.c`) -> Impact: **86.1** | LOC: 102
  * *Intent:* /* * Algorithm 4 from paper */
- `sparsevec_in` **(Compute Cores)** (@ `src/sparsevec.c`) -> Impact: **71.2** | LOC: 208
- `HnswFreeOffset` **(Many-Argument Workhorses)** (@ `src/hnswinsert.c`) -> Impact: **59.8** | LOC: 73
  * *Intent:* /* * Check for a free offset */
- `UpdateNeighborOnDisk` **(Many-Argument Workhorses)** (@ `src/hnswinsert.c`) -> Impact: **48.4** | LOC: 68
  * *Intent:* /* * Update neighbor */
- `ivfflatvalidate` **(Compute Cores)** (@ `src/ivfflat.c`) -> Impact: **47.2** | LOC: 181
  * *Intent:* /* * Validate catalog entries for the specified operator class */
- `array_to_sparsevec` **(Compute Cores)** (@ `src/sparsevec.c`) -> Impact: **45.4** | LOC: 116
- `ivfflatbulkdelete` **(Many-Argument Workhorses)** (@ `src/ivfvacuum.c`) -> Impact: **45.3** | LOC: 145
  * *Intent:* /* * Bulk delete tuples from the index */

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src` | 31 | 9108.16 | 43.83% | 16.99% |
| `test/sql` | 14 | 1193.9 | 1.19% | 0.0% |
| `test/t` | 48 | 1006.3 | 6.93% | 0.0% |
| `sql` | 42 | 649.88 | 0.0% | 0.0% |
| `__monolith__` | 5 | 83.58 | 13.07% | 7.55% |
| `test/expected` | 12 | 59.82 | 0.0% | 0.0% |
| `.github/workflows` | 1 | 54.06 | 22.23% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/vecutils.c` -> **99.2663%** Exposure
- `src/ivfutils.c` -> **72.5126%** Exposure
- `src/sparseutils.c` -> **59.4986%** Exposure
- `Makefile` -> **37.7541%** Exposure
- `src/bitvec.c` -> **37.7541%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/bitutils.c` -> **100.0%** Exposure
- `src/halfutils.c` -> **100.0%** Exposure
- `src/halfutils.h` -> **100.0%** Exposure
- `src/halfvec.c` -> **100.0%** Exposure
- `src/hnswinsert.c` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/hnswutils.c` -> **16** Orphaned Functions | **0** Duplicates
- `src/ivfutils.c` -> **11** Orphaned Functions | **0** Duplicates
- `src/hnswscan.c` -> **4** Orphaned Functions | **0** Duplicates
- `src/ivfscan.c` -> **4** Orphaned Functions | **0** Duplicates
- `src/vecutils.c` -> **4** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `647` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/hnswutils.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.144)
- **Top Global Matches:** file_cluster_16: 7.144, file_cluster_4: 7.426, file_cluster_12: 7.631
- **Magnitude:** 1233.28 | **LOC:** 1703 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **22**; blast radius 14.978; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.7%), Complexity Load (formerly Cognitive Load) (67.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `HnswSearchLayer` **(Many-Argument Workhorses)** (Impact: 124.6)
    * *Intent:* /* * Algorithm 2 from paper */
  * `SelectNeighbors` **(Many-Argument Workhorses)** (Impact: 86.1)
    * *Intent:* /* * Algorithm 4 from paper */
  * `HnswFindElementNeighbors` **(Many-Argument Workhorses)** (Impact: 32.6)
    * *Intent:* /* * Algorithm 1 from paper */
  * `HnswLoadElementImpl` **(Many-Argument Workhorses)** (Impact: 30.3)
    * *Intent:* /* * Load an element and optionally get its distance from q */
  * `HnswUpdateConnection` **(Many-Argument Workhorses)** (Impact: 29.4)
    * *Intent:* /* * Update connections */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 148 instances
* *State Mutation (weighted view):* 474
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 173`, Structural Keywords (return/def/void/export) `structural_boundaries: 177`, Calls & Signatures With Arguments `args: 116`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 178`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* Public / Exported Surface `api: 47`, Imports & Includes `import: 24`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.978
  * `Betweenness (structural):` 0.000298 | `Closeness (structural):` 0.033835
  * `Imports (Out-Degree: 3):` genam.h, generic_xlog.h, hashfn.h, fmgr.h, hnsw.h, pairingheap.h, simplehash.h, math.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/vector.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.793)
- **Top Global Matches:** file_cluster_4: 6.793, file_cluster_16: 8.055, file_cluster_15: 8.11
- **Magnitude:** 816.82 | **LOC:** 1273 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **24**; blast radius 5.136; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.4%), Complexity Load (formerly Cognitive Load) (67.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `vector_in` **(Compute Cores)** (Impact: 33.5)
  * `array_to_vector` **(Compute Cores)** (Impact: 27.5)
  * `vector_combine` **(I/O & Config Routines)** (Impact: 20.7)
  * `vector_accum` **(Compute Cores)** (Impact: 14.1)
  * `subvector` **(Compute Cores)** (Impact: 13.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 144 instances
* *State Mutation (weighted view):* 437
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 112`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 45`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 149`
* *Architecture:* Public / Exported Surface `api: 75`, Imports & Includes `import: 24`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.136
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` bitutils.h, bitvec.h, pg_type.h, shortest_dec.h, fmgr.h, halfutils.h, halfvec.h, hnsw.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/halfvec.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.913)
- **Top Global Matches:** file_cluster_4: 6.913, file_cluster_16: 7.873, file_cluster_15: 8.332
- **Magnitude:** 741.54 | **LOC:** 1230 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 5.136; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.5%), Complexity Load (formerly Cognitive Load) (67.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `halfvec_in` **(Compute Cores)** (Impact: 36.4)
  * `array_to_halfvec` **(Compute Cores)** (Impact: 27.5)
  * `halfvec_accum` **(Compute Cores)** (Impact: 14.1)
  * `halfvec_subvector` **(Compute Cores)** (Impact: 13.4)
  * `halfvec_mul` **(Compute Cores)** (Impact: 11.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 125 instances
* *State Mutation (weighted view):* 380
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 102`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 130`
* *Architecture:* Public / Exported Surface `api: 71`, Imports & Includes `import: 20`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.136
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` bitvec.h, pg_type.h, shortest_dec.h, fmgr.h, halfutils.h, halfvec.h, stringinfo.h, pqformat.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/hnswinsert.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.771)
- **Top Global Matches:** file_cluster_4: 5.771, file_cluster_16: 8.582, file_cluster_15: 9.68
- **Magnitude:** 708.38 | **LOC:** 861 | **CtrlFlow:** 20.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **14**; blast radius 7.683; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.3%), Complexity Load (formerly Cognitive Load) (69.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AddElementOnDisk` **(Many-Argument Workhorses)** (Impact: 148.0)
    * *Intent:* /* * Add to element and neighbor pages */
  * `HnswFreeOffset` **(Many-Argument Workhorses)** (Impact: 59.8)
    * *Intent:* /* * Check for a free offset */
  * `UpdateNeighborOnDisk` **(Many-Argument Workhorses)** (Impact: 48.4)
    * *Intent:* /* * Update neighbor */
  * `AddDuplicateOnDisk` **(Many-Argument Workhorses)** (Impact: 25.0)
    * *Intent:* /* * Add a heap TID to an existing element */
  * `GetUpdateIndex` **(Many-Argument Workhorses)** (Impact: 14.7)
    * *Intent:* /* * Get update index */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 94 instances
* *State Mutation (weighted view):* 297
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 102`, Structural Keywords (return/def/void/export) `structural_boundaries: 80`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 109`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 14`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.683
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.013158
  * `Imports (Out-Degree: 2):` genam.h, generic_xlog.h, htup_details.h, hnsw.h, execnodes.h, postgres.h, bufmgr.h, freespace.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/sparsevec.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.741)
- **Top Global Matches:** file_cluster_4: 5.741, file_cluster_16: 10.367, file_cluster_15: 10.846
- **Magnitude:** 665.72 | **LOC:** 1155 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 5.136; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (91.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sparsevec_in` **(Compute Cores)** (Impact: 71.2)
  * `array_to_sparsevec` **(Compute Cores)** (Impact: 45.4)
  * `sparsevec_cmp_internal` **(Stateful Encapsulated Methods)** (Impact: 29.6)
    * *Intent:* /* * Internal helper to compare sparse vectors */
  * `sparsevec_l2_normalize` **(Compute Cores)** (Impact: 15.7)
  * `CheckIndex` **(Stateful Encapsulated Methods)** (Impact: 13.2)
    * *Intent:* /* * Ensure valid index */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 94 instances
* *State Mutation (weighted view):* 290
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 127`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 83`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 102`
* *Architecture:* Public / Exported Surface `api: 52`, Imports & Includes `import: 20`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.136
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` pg_type.h, shortest_dec.h, fmgr.h, halfutils.h, halfvec.h, stringinfo.h, pqformat.h, limits.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/ivfbuild.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.32)
- **Top Global Matches:** file_cluster_16: 6.32, file_cluster_12: 6.985, file_cluster_15: 7.957
- **Magnitude:** 584.38 | **LOC:** 1125 | **CtrlFlow:** 9.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **34**; blast radius 5.136; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.3%), Complexity Load (formerly Cognitive Load) (59.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `IvfflatBeginParallel` **(Many-Argument Workhorses)** (Impact: 31.8)
    * *Intent:* /* * Begin parallel build */
  * `InitBuildState` **(Many-Argument Workhorses)** (Impact: 17.3)
    * *Intent:* /* * Initialize the build state */
  * `AddSample` **(Stateful Encapsulated Methods)** (Impact: 16.0)
    * *Intent:* /* * Add sample */
  * `PrintKmeansMetrics` **(Stateful Encapsulated Methods)** (Impact: 14.7)
    * *Intent:* /* * Print k-means metrics */
  * `IvfflatParallelScanAndSort` **(Many-Argument Workhorses)** (Impact: 13.7)
    * *Intent:* /* * Perform a worker's portion of a parallel sort */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 82 instances
* *State Mutation (weighted view):* 338
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 81`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 174`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 34`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.136
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` genam.h, generic_xlog.h, itup.h, parallel.h, relscan.h, table.h, tableam.h, tupdesc.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/hnswbuild.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.988)
- **Top Global Matches:** file_cluster_16: 5.988, file_cluster_12: 6.642, file_cluster_15: 7.781
- **Magnitude:** 540.78 | **LOC:** 1232 | **CtrlFlow:** 9.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **30**; blast radius 5.136; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.7%), Complexity Load (formerly Cognitive Load) (57.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `HnswBeginParallel` **(Many-Argument Workhorses)** (Impact: 31.4)
    * *Intent:* /* * Begin parallel build */
  * `CreateGraphPages` **(Compute Cores)** (Impact: 20.5)
    * *Intent:* /* * Create graph pages */
  * `InsertTuple` **(Many-Argument Workhorses)** (Impact: 19.5)
    * *Intent:* /* * Insert tuple */
  * `InitBuildState` **(Many-Argument Workhorses)** (Impact: 15.2)
    * *Intent:* /* * Initialize the build state */
  * `BuildIndex` **(Stateful Encapsulated Methods)** (Impact: 13.2)
    * *Intent:* /* * Build the index */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 66 instances
* *State Mutation (weighted view):* 279
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 32`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 147`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 30`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.136
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` genam.h, parallel.h, relscan.h, table.h, tableam.h, tupdesc.h, xact.h, xloginsert.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/hnswvacuum.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.134)
- **Top Global Matches:** file_cluster_6: 6.134, file_cluster_4: 7.33, file_cluster_16: 14.578
- **Magnitude:** 537.1 | **LOC:** 966 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 5.136; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.4%), Complexity Load (formerly Cognitive Load) (65.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `RemoveHeapTids` **(Compute Cores)** (Impact: 35.2)
    * *Intent:* /* * Remove deleted heap TIDs * * OK to remove for entry point, since always considered for searches...
  * `MarkDeleted` **(Compute Cores)** (Impact: 29.7)
    * *Intent:* /* * Mark items as deleted */
  * `RepairGraph` **(Compute Cores)** (Impact: 25.1)
    * *Intent:* /* * Repair graph for all elements */
  * `RepairGraphEntryPoint` **(Compute Cores)** (Impact: 24.5)
    * *Intent:* /* * Repair graph entry point */
  * `ConfirmRepaired` **(Compute Cores)** (Impact: 19.5)
    * *Intent:* /* * Confirm graph was repaired */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 98 instances
* *State Mutation (weighted view):* 319
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 81`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 123`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 14`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.136
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` genam.h, generic_xlog.h, progress.h, vacuum.h, hnsw.h, pg_list.h, postgres.h, bufmgr.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/ivfkmeans.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.018)
- **Top Global Matches:** file_cluster_4: 6.018, file_cluster_6: 9.122, file_cluster_16: 11.33
- **Magnitude:** 468.8 | **LOC:** 538 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 6.591; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.6%), Complexity Load (formerly Cognitive Load) (67.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ElkanKmeans` **(Many-Argument Workhorses)** (Impact: 94.0)
    * *Intent:* /* * Use Elkan for performance. This requires distance function to satisfy triangle inequality. * * ...
  * `ComputeNewCenters` **(Many-Argument Workhorses)** (Impact: 44.1)
    * *Intent:* /* * Compute new centers */
  * `InitCenters` **(Many-Argument Workhorses)** (Impact: 21.2)
    * *Intent:* /* * Initialize with kmeans++ * * https://theory.stanford.edu/~sergei/papers/kMeansPP-soda.pdf */
  * `CheckElements` **(Stateful Encapsulated Methods)** (Impact: 13.2)
    * *Intent:* /* * Ensure no NaN or infinite values */
  * `RandomCenters` **(Stateful Encapsulated Methods)** (Impact: 10.0)
    * *Intent:* /* * Quick approach if we have no data */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 77 instances
* *State Mutation (weighted view):* 252
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 98`, TODO / Stub Markers `planned_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 11`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.591
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006579
  * `Imports (Out-Degree: 2):` genam.h, float.h, fmgr.h, ivfflat.h, limits.h, math.h, miscadmin.h, postgres.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/ivfscan.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 4.516)
- **Top Global Matches:** file_cluster_16: 4.516, file_cluster_15: 7.284, file_cluster_17: 8.14
- **Magnitude:** 441.1 | **LOC:** 746 | **CtrlFlow:** 12.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 5.136; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.6%), Complexity Load (formerly Cognitive Load) (64.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `AddScanItem` **(Stateful Encapsulated Methods)** (Impact: 22.1)
    * *Intent:* /* * Add scan item */
  * `GetScanItems` **(Many-Argument Workhorses)** (Impact: 21.5)
    * *Intent:* /* * Get items */
  * `ivfflatrescan` **(Many-Argument Workhorses)** (Impact: 18.2)
    * *Intent:* /* * Start or restart an index scan */
  * `GetScanLists` **(Many-Argument Workhorses)** (Impact: 17.7)
    * *Intent:* /* * Get lists and sort by distance */
  * `ivfflatgettuple` **(Compute Cores)** (Impact: 14.6)
    * *Intent:* /* * Fetch the next tuple in the given scan */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 64 instances
* *State Mutation (weighted view):* 238
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 24`
* *Risk/State:* State Mutation `state_mutation: 110`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 20`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.136
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` genam.h, itup.h, relscan.h, tupdesc.h, pg_operator_d.h, pg_type_d.h, float.h, fmgr.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/hnsw.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.809)
- **Top Global Matches:** file_cluster_4: 6.809, file_cluster_6: 7.299, file_cluster_16: 13.579
- **Magnitude:** 301.78 | **LOC:** 601 | **CtrlFlow:** 8.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **30**; blast radius 6.519; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.5%), Complexity Load (formerly Cognitive Load) (58.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `hnswvalidate` **(Compute Cores)** (Impact: 42.7)
    * *Intent:* /* * Validate catalog entries for the specified operator class */
  * `hnswcostestimate` **(Many-Argument Workhorses)** (Impact: 32.4)
    * *Intent:* /* * Estimate the cost of an index scan */
  * `hnswproperty` **(Stateful Encapsulated Methods)** (Impact: 8.4)
    * *Intent:* /* * Check whether access method, index, or column has property */
  * `hnswhandler` **(Compute Cores)** (Impact: 8.1)
  * `hnswbuildphasename` **(Stateful Encapsulated Methods)** (Impact: 7.7)
    * *Intent:* /* * Get the name of index build phase */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 180
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 104`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 30`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.519
  * `Betweenness (structural):` 5.8e-05 | `Closeness (structural):` 0.013158
  * `Imports (Out-Degree: 3):` amapi.h, amvalidate.h, genam.h, htup_details.h, reloptions.h, pg_amop.h, pg_amproc.h, pg_opclass.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/ivfflat.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.824)
- **Top Global Matches:** file_cluster_6: 5.824, file_cluster_4: 8.082, file_cluster_16: 15.457
- **Magnitude:** 288.86 | **LOC:** 523 | **CtrlFlow:** 9.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **26**; blast radius 5.427; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.3%), Complexity Load (formerly Cognitive Load) (59.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ivfflatvalidate` **(Compute Cores)** (Impact: 47.2)
    * *Intent:* /* * Validate catalog entries for the specified operator class */
  * `ivfflatcostestimate` **(Many-Argument Workhorses)** (Impact: 24.6)
    * *Intent:* /* * Estimate the cost of an index scan */
  * `ivfflatbuildphasename` **(Stateful Encapsulated Methods)** (Impact: 10.7)
    * *Intent:* /* * Get the name of index build phase */
  * `ivfflatproperty` **(Stateful Encapsulated Methods)** (Impact: 8.4)
    * *Intent:* /* * Check whether access method, index, or column has property */
  * `ivfflathandler` **(Compute Cores)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 174
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 33`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 102`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 26`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.427
  * `Betweenness (structural):` 4.4e-05 | `Closeness (structural):` 0.006579
  * `Imports (Out-Degree: 3):` amapi.h, amvalidate.h, genam.h, htup_details.h, reloptions.h, pg_amop.h, pg_amproc.h, pg_opclass.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/ivfutils.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.234)
- **Top Global Matches:** file_cluster_12: 6.234, file_cluster_16: 7.595, file_cluster_15: 8.317
- **Magnitude:** 259.24 | **LOC:** 464 | **CtrlFlow:** 8.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **15**; blast radius 17.479; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (72.5%), Guard Balance (formerly Safety Score) (67.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `IvfflatUpdateList` **(Many-Argument Workhorses)** (Impact: 26.0)
    * *Intent:* /* * Update the start or insert page of a list */
  * `IvfflatGetMetaPageInfo` **(Many-Argument Workhorses)** (Impact: 9.2)
    * *Intent:* /* * Get the metapage info */
  * `BitUpdateCenter` **(Stateful Encapsulated Methods)** (Impact: 8.8)
  * `VectorArrayInit` **(Compute Cores)** (Impact: 6.1)
    * *Intent:* /* * Allocate a vector array */
  * `IvfflatNormVectors` **(Many-Argument Workhorses)** (Impact: 5.8)
    * *Intent:* /* * Normalize vectors */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 29 instances
* *State Mutation (weighted view):* 99
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 41`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 15`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.479
  * `Betweenness (structural):` 0.000632 | `Closeness (structural):` 0.040296
  * `Imports (Out-Degree: 4):` genam.h, generic_xlog.h, fmgr.h, halfutils.h, halfvec.h, ivfflat.h, miscadmin.h, postgres.h...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `sql/vector--0.8.6--0.8.7.sql` (POSTGRESQL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.488)
- **Top Global Matches:** file_cluster_2: 3.488, file_cluster_17: 5.07, file_cluster_15: 6.282
- **Magnitude:** 251.16 | **LOC:** 297 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Calls & Signatures With Arguments `args: 114`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 5.136
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sql/vector--0.6.2--0.7.0.sql` (POSTGRESQL | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.097)
- **Top Global Matches:** file_cluster_13: 6.097, file_cluster_15: 8.35, file_cluster_2: 8.414
- **Magnitude:** 239.58 | **LOC:** 570 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); blast radius 46.61; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `subvector` **(Annotated & Test Methods)** (Impact: 2.1)
  * `halfvec_in` **(Annotated & Test Methods)** (Impact: 2.1)
  * `halfvec_recv` **(Annotated & Test Methods)** (Impact: 2.1)
  * `subvector` **(Annotated & Test Methods)** (Impact: 2.1)
  * `halfvec_avg` **(Annotated & Test Methods)** (Impact: 2.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 295`, Calls & Signatures With Arguments `args: 88`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 46.61
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.065789
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/halfutils.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.822)
- **Top Global Matches:** file_cluster_16: 6.822, file_cluster_15: 7.152, file_cluster_2: 7.589
- **Magnitude:** 236.34 | **LOC:** 364 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 5.427; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.2%), Complexity Load (formerly Cognitive Load) (56.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `HalfvecCosineSimilarityF16c` **(Many-Argument Workhorses)** (Impact: 11.8)
  * `HalfvecL2SquaredDistanceF16c` **(Many-Argument Workhorses)** (Impact: 10.9)
  * `HalfvecInnerProductF16c` **(Many-Argument Workhorses)** (Impact: 10.3)
  * `HalfvecL1DistanceF16c` **(Many-Argument Workhorses)** (Impact: 7.5)
    * *Intent:* /* Does not require FMA, but keep logic simple */
  * `SupportsCpuFeature` **(Compute Cores)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 157
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 65`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.427
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006579
  * `Imports (Out-Degree: 2):` cpuid.h, halfutils.h, halfvec.h, immintrin.h, intrin.h, math.h, postgres.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/sql/sparsevec.sql` (POSTGRESQL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.677)
- **Top Global Matches:** file_cluster_2: 6.677, file_cluster_17: 6.938, file_cluster_11: 7.35
- **Magnitude:** 187.04 | **LOC:** 143 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 134`, Calls & Signatures With Arguments `args: 271`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.136
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/hnswscan.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.298)
- **Top Global Matches:** file_cluster_4: 7.298, file_cluster_6: 8.118, file_cluster_16: 13.29
- **Magnitude:** 185.54 | **LOC:** 354 | **CtrlFlow:** 14.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 5.136; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.9%), Complexity Load (formerly Cognitive Load) (63.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `hnswgettuple` **(Many-Argument Workhorses)** (Impact: 38.3)
    * *Intent:* /* * Fetch the next tuple in the given scan */
  * `hnswrescan` **(Many-Argument Workhorses)** (Impact: 13.2)
    * *Intent:* /* * Start or restart an index scan */
  * `GetScanItems` **(Stateful Encapsulated Methods)** (Impact: 10.5)
    * *Intent:* /* * Algorithm 5 from paper */
  * `ResumeScanItems` **(Stateful Encapsulated Methods)** (Impact: 7.0)
    * *Intent:* /* * Resume scan at ground level with discarded candidates */
  * `GetScanValue` **(Stateful Encapsulated Methods)** (Impact: 6.8)
    * *Intent:* /* * Get scan value */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 94
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 40`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 15`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.136
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` genam.h, relscan.h, hnsw.h, pairingheap.h, limits.h, miscadmin.h, pg_list.h, pgstat.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/sql/vector_type.sql` (POSTGRESQL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.952)
- **Top Global Matches:** file_cluster_2: 5.952, file_cluster_17: 6.834, file_cluster_13: 7.321
- **Magnitude:** 184.8 | **LOC:** 188 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 184`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.136
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/halfutils.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.066)
- **Top Global Matches:** file_cluster_16: 5.066, file_cluster_15: 7.453, file_cluster_17: 8.205
- **Magnitude:** 181.68 | **LOC:** 264 | **CtrlFlow:** 12.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **4**; blast radius 12.904; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.4%), Complexity Load (formerly Cognitive Load) (53.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Float4ToHalfUnchecked` **(Compute Cores)** (Impact: 24.5)
    * *Intent:* /* * Convert a float4 to a half */
  * `HalfToFloat4` **(Compute Cores)** (Impact: 18.1)
    * *Intent:* /* * Convert a half to a float4 */
  * `Float4ToHalf` **(Stateful Encapsulated Methods)** (Impact: 5.1)
    * *Intent:* /* * Convert a float4 to a half */
  * `HalfIsNan` **(Encapsulated Accessors)** (Impact: 3.3)
    * *Intent:* /* * Check if half is NaN */
  * `HalfIsInf` **(Encapsulated Accessors)** (Impact: 1.9)
    * *Intent:* /* * Check if half is infinite */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 114
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 38`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 12.904
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.046827
  * `Imports (Out-Degree: 1):` shortest_dec.h, halfvec.h, immintrin.h, math.h
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `test/sql/halfvec.sql` (POSTGRESQL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.939)
- **Top Global Matches:** file_cluster_2: 5.939, file_cluster_17: 6.854, file_cluster_13: 7.345
- **Magnitude:** 165.76 | **LOC:** 170 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 159`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.136
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/sparseutils.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 5.577)
- **Top Global Matches:** file_cluster_9: 5.577, file_cluster_15: 9.573, file_cluster_16: 10.068
- **Magnitude:** 144.18 | **LOC:** 148 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 5.864; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.7%), Complexity Load (formerly Cognitive Load) (72.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SparsevecL2SquaredDistance` **(Compute Cores)** (Impact: 19.5)
  * `SparsevecL1Distance` **(Compute Cores)** (Impact: 19.3)
  * `SparsevecInnerProduct` **(Compute Cores)** (Impact: 12.0)
  * `SparsevecCosineSimilarity` **(Type Conversions)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 27`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.864
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006579
  * `Imports (Out-Degree: 2):` math.h, postgres.h, sparseutils.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/ivfvacuum.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.281)
- **Top Global Matches:** file_cluster_8: 6.281, file_cluster_6: 16.94, file_cluster_3: 20.041
- **Magnitude:** 139.42 | **LOC:** 203 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 5.136; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.6%), Complexity Load (formerly Cognitive Load) (68.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ivfflatbulkdelete` **(Many-Argument Workhorses)** (Impact: 45.3)
    * *Intent:* /* * Bulk delete tuples from the index */
  * `UpdateProgress` **(Stateful Encapsulated Methods)** (Impact: 7.4)
    * *Intent:* /* * Update progress */
  * `ivfflatvacuumcleanup` **(Compute Cores)** (Impact: 6.0)
    * *Intent:* /* * Clean up after a VACUUM operation */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 28`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 10`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.136
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` genam.h, generic_xlog.h, itup.h, progress.h, vacuum.h, ivfflat.h, postgres.h, bufmgr.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/ivfinsert.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.539)
- **Top Global Matches:** file_cluster_15: 6.539, file_cluster_16: 6.62, file_cluster_2: 7.337
- **Magnitude:** 132.68 | **LOC:** 218 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 5.136; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (73.7%), Complexity Load (formerly Cognitive Load) (59.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `InsertTuple` **(Many-Argument Workhorses)** (Impact: 25.8)
    * *Intent:* /* * Insert a tuple into the index */
  * `FindInsertPage` **(Many-Argument Workhorses)** (Impact: 13.6)
    * *Intent:* /* * Find the list that minimizes the distance function */
  * `ivfflatinsert` **(Many-Argument Workhorses)** (Impact: 7.5)
    * *Intent:* /* * Insert a tuple into the index */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 82
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 34`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 12`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.136
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` genam.h, generic_xlog.h, itup.h, float.h, fmgr.h, ivfflat.h, execnodes.h, postgres.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/bitutils.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 6.457)
- **Top Global Matches:** file_cluster_17: 6.457, file_cluster_15: 6.903, file_cluster_2: 7.391
- **Magnitude:** 130.82 | **LOC:** 223 | **CtrlFlow:** 7.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 5.427; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.8%), Complexity Load (formerly Cognitive Load) (68.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `BitJaccardDistanceDefault` **(Many-Argument Workhorses)** (Impact: 14.9)
  * `BitHammingDistanceDefault` **(Many-Argument Workhorses)** (Impact: 8.0)
  * `BitJaccardDistanceAvx512Popcount` **(Many-Argument Workhorses)** (Impact: 6.6)
  * `SupportsAvx512Popcount` **(I/O & Config Routines)** (Impact: 5.6)
  * `BitHammingDistanceAvx512Popcount` **(Many-Argument Workhorses)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 34`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 7`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.427
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006579
  * `Imports (Out-Degree: 2):` bitutils.h, cpuid.h, halfvec.h, immintrin.h, intrin.h, pg_bitutils.h, postgres.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `test/t/001_ivfflat_wal.pl` (PERL) | Magnitude: 13.64 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Imports & Includes (import: 5), Branches & Conditionals (branch: 4)
- `test/t/010_hnsw_wal.pl` (PERL) | Magnitude: 13.64 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Imports & Includes (import: 5), Branches & Conditionals (branch: 4)
- `src/ivfinsert.c` (C) | Magnitude: 132.68 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 112), State Mutation (state_mutation: 34), Pointers & Addressing (pointers: 32), Variable Declarations (core_var_decl: 32)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `src/ivfflat.h` (C) | Magnitude: 85.28 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 138), Pointers & Addressing (pointers: 72), Structural Keywords (return/def/void/export) (structural_boundaries: 71), Public / Exported Surface (api: 57)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/hnswutils.c` -> **Andrew Kane** (100.0% isolated ownership) | Magnitude: 1233.28
- `src/vector.c` -> **Andrew Kane** (100.0% isolated ownership) | Magnitude: 816.82
- `src/halfvec.c` -> **Andrew Kane** (100.0% isolated ownership) | Magnitude: 741.54
- `src/hnswinsert.c` -> **Andrew Kane** (100.0% isolated ownership) | Magnitude: 708.38
- `src/sparsevec.c` -> **Andrew Kane** (100.0% isolated ownership) | Magnitude: 665.72

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/ivfutils.c` -> **Severity: 0.063** (Bridge: 0.0006 * Flux: 99.9931%)
- `src/hnswutils.c` -> **Severity: 0.03** (Bridge: 0.0003 * Flux: 99.9999%)
- `src/hnsw.c` -> **Severity: 0.006** (Bridge: 0.0001 * Flux: 99.9998%)
- `src/ivfflat.c` -> **Severity: 0.004** (Bridge: 0.0 * Flux: 99.9999%)
- `src/bitvec.c` -> **Severity: 0.001** (Bridge: 0.0 * Flux: 31.0026%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/vector.h` -> **Severity: 4.423** (Embedded: 0.0848 * Error Risk: 52.1415%)
- `src/halfutils.h` -> **Severity: 3.483** (Embedded: 0.0468 * Error Risk: 74.3725%)
- `src/halfvec.h` -> **Severity: 3.346** (Embedded: 0.0645 * Error Risk: 51.8978%)
- `src/ivfflat.h` -> **Severity: 2.779** (Embedded: 0.0526 * Error Risk: 52.7994%)
- `src/sparsevec.h` -> **Severity: 2.771** (Embedded: 0.0498 * Error Risk: 55.6895%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `sql/vector--0.6.2--0.7.0.sql` -> **Severity: 4661.0** (Blast Radius: 46.61 * Doc Risk: 100.0%)
- `src/ivfflat.h` -> **Severity: 2148.5** (Blast Radius: 21.485 * Doc Risk: 100.0%)
- `src/sparsevec.h` -> **Severity: 2072.2** (Blast Radius: 20.722 * Doc Risk: 100.0%)
- `src/hnsw.h` -> **Severity: 1951.3** (Blast Radius: 19.513 * Doc Risk: 100.0%)
- `src/ivfutils.c` -> **Severity: 1747.9** (Blast Radius: 17.479 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 3269 call pairs -- scoped 15.0%, unique 12.5%, ambiguous 0.0%, external 72.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 2745 | 16.4% | 4.4% | 0.0% | 79.2% |
| postgresql | 393 | 10.4% | 72.8% | 0.0% | 16.8% |
| perl | 131 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 57 source files by call graph, 10 headers by include count, 86 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `sql/vector--0.6.2--0.7.0.sql` | 10 | 0 | 0 |
| `src/ivfutils.c` | 6 | 18 | 25 |
| `src/hnswutils.c` | 5 | 29 | 42 |
| `src/bitvec.c` | 2 | 2 | 0 |
| `src/hnsw.c` | 2 | 2 | 3 |

| Header | Files that include it |
|---|---|
| `src/vector.h` | 10 |
| `src/halfvec.h` | 8 |
| `src/ivfflat.h` | 8 |
| `src/hnsw.h` | 7 |
| `src/halfutils.h` | 5 |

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
