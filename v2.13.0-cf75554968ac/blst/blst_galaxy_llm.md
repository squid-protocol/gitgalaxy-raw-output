# ARCHITECTURAL_BRIEF: blst
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/supranational/blst.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 116 analyzed artifact(s), 39219 LOC.
- **Load-bearing artifact:** `src/vect.h` -- 19 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `bindings/rust/src/lib.rs` -- pulls in 23 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `bindings/go/blst.go` at magnitude 3220.72 (structural weight, not risk).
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
| Total Artifacts | 247 |
| Analyzed Artifacts (Scanned) | 116 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 131 |
| Total LOC | 39219 |
| Volatility Index | 0.009 |
| % Scanned of codebase = | 47.0% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3192 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4289 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.6151 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 10 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 37 | 9166 | 31.9% |
| PERL | 25 | 18828 | 21.6% |
| JSON | 7 | 573 | 6.0% |
| MARKDOWN | 6 | 0 | 5.2% |
| GO | 6 | 3717 | 5.2% |
| RUST | 6 | 3321 | 5.2% |
| PYTHON | 5 | 484 | 4.3% |
| YAML | 4 | 399 | 3.4% |
| CPP | 4 | 1910 | 3.4% |
| SHELL | 3 | 177 | 2.6% |
| ZIG | 3 | 136 | 2.6% |
| JAVASCRIPT | 2 | 49 | 1.7% |
| TYPESCRIPT | 2 | 230 | 1.7% |
| CSHARP | 1 | 60 | 0.9% |
| HTML | 1 | 38 | 0.9% |
| ASSEMBLY | 1 | 0 | 0.9% |
| MAKEFILE | 1 | 19 | 0.9% |
| JAVA | 1 | 50 | 0.9% |
| BATCH | 1 | 62 | 0.9% |

## 4.1 SOURCE ENCODINGS
All 116 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 36%, Data / Markup / Trivial 19%, Large Core Modules (3) 13%, Compute Cores Files 6%, Many-Argument Workhorses Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 110 | 94.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 6 | 5.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 131*

**Composition by Extension & Reason:**
- `.s`: 79x Excluded (ignored directory: build)
- `.asm`: 22x Excluded (ignored directory: build)
- `.me`: 5x Excluded (Unsupported Extension: '.me')
- `.tgo`: 4x Unsupported Format (.tgo)
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yml`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.go`: 1x Excluded (Machine-Generated Source Code Signature: 727 LOC), 1x Excluded (ignored directory: build)
- `.toml`: 2x Excluded (Unsupported Extension: '.toml')
- `.zig`: 1x Excluded (Machine-Generated Source Code Signature: 608 LOC), 1x Excluded (Machine-Generated Source Code Signature: 508 LOC)
- `.swg`: 1x Excluded (Unsupported Extension: '.swg')
- `.csproj`: 1x Excluded (Unsupported Extension: '.csproj')
- `.cs`: 1x Excluded (Machine-Generated Source Code Signature: 1016 LOC)
- `.rs`: 1x Excluded (Machine-Generated Source Code Signature: 1416 LOC)
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')
- `.pl`: 1x Excluded (ignored directory: build)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 95.9 | 26.1 | 13.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 95.3 | 42.9 | 54.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 9.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 18.5 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 85.4 | 8.9 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 15.1 | 0.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 54.4 | 83.2 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 3.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.1 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 5.2 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 48.2 | 50.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 605 | 53 | 10 | `bindings/go/blst.go` |
| cleanup | 95 | 35 | 2 | `src/asm/x86_64-xlate.pl` |
| guards | 2488 | 51 | 63 | `bindings/blst.hpp` |
| danger | 587 | 59 | 13 | `src/asm/sha256-x86_64.pl` |
| concurrency | 122 | 5 | 0 | `bindings/go/blst.go` |
| connectivity | 834 | 54 | 21 | `bindings/go/blst.go` |
| io | 91 | 35 | 2 | `bindings/go/generate.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 40 | 9 | 0 | `src/asm/sha256-portable-x86_64.pl` |
| time | 0 | 0 | 0 | - |
| serialization | 4 | 2 | 0 | `bindings/go/blst_htoc_test.go` |
| regex | 570 | 31 | 6 | `src/asm/x86_64-xlate.pl` |
| events | 1 | 1 | 0 | `bindings/c#/poc.cs` |
| tests | 235 | 11 | 0 | `bindings/go/blst_minpk_test.go` |
| docs | 40 | 7 | 0 | `bindings/go/blst.go` |
| debt | 277 | 47 | 6 | `.github/workflows/ci.yml` |
| mutation | 5749 | 87 | 106 | `src/no_asm.h` |
| dead_code | 1125 | 22 | 2 | `src/recip-addchain.h` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 50 | 12 | 1 | `src/ec_ops.h` |
| ui | 1 | 1 | 0 | `bindings/emscripten/runnable.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `bindings/go/generate.py` (Hits: 13)
- `bindings/emscripten/build.py` (Hits: 9)
- `bindings/zig/generate.py` (Hits: 9)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **vect.h** (`src/vect.h`) — 19 inbound connections
2. **fields.h** (`src/fields.h`) — 12 inbound connections
3. **no_asm.h** (`src/no_asm.h`) — 9 inbound connections
4. **point.h** (`src/point.h`) — 8 inbound connections
5. **vect.c** (`src/vect.c`) — 7 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **lib.rs** (`bindings/rust/src/lib.rs`) — 23 outbound dependencies
2. **server.c** (`src/server.c`) — 20 outbound dependencies
3. **README.md** (`README.md`) — 14 outbound dependencies
4. **client_min_pk.c** (`src/client_min_pk.c`) — 11 outbound dependencies
5. **client_min_sig.c** (`src/client_min_sig.c`) — 11 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `re` **(Many-Argument Workhorses)** (@ `src/asm/x86_64-xlate.pl`) -> Impact: **231.2** | LOC: 225
- `P1AffinesMult` **(Many-Argument Workhorses)** (@ `bindings/go/blst.go`) -> Impact: **185.3** | LOC: 307
  * *Intent:* // // Multi-scalar multiplication //
- `P2AffinesMult` **(Many-Argument Workhorses)** (@ `bindings/go/blst.go`) -> Impact: **185.3** | LOC: 307
  * *Intent:* // // Multi-scalar multiplication //
- `re` **(Many-Argument Workhorses)** (@ `src/asm/x86_64-xlate.pl`) -> Impact: **100.5** | LOC: 139
- `PAIRING_Aggregate_PK_in_G1` **(Many-Argument Workhorses)** (@ `src/aggregate.c`) -> Impact: **91.6** | LOC: 99
- `PAIRING_Aggregate_PK_in_G2` **(Many-Argument Workhorses)** (@ `src/aggregate.c`) -> Impact: **91.3** | LOC: 93
  * *Intent:* /* * Optional |nbits|-wide |scalar| is used to facilitate multiple aggregated * signature verification as discussed at * https://ethresear.ch/t/fast-v...
- `process` **(Compute Cores)** (@ `src/asm/x86_64-xlate.pl`) -> Impact: **88.3** | LOC: 98
- `coreAggregateVerifyPkInG1` **(Many-Argument Workhorses)** (@ `bindings/go/blst.go`) -> Impact: **78.9** | LOC: 108
- `coreAggregateVerifyPkInG2` **(Many-Argument Workhorses)** (@ `bindings/go/blst.go`) -> Impact: **78.9** | LOC: 108
- `mult` **(Many-Argument Workhorses)** (@ `bindings/rust/src/pippenger.rs`) -> Impact: **65.7** | LOC: 193

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src` | 37 | 6652.74 | 31.06% | 7.87% |
| `src/asm` | 25 | 4754.26 | 27.75% | 1.24% |
| `bindings/go` | 10 | 3994.22 | 31.28% | 20.85% |
| `bindings/rust/src` | 4 | 1193.78 | 19.68% | 47.3% |
| `bindings` | 3 | 555.66 | 2.49% | 15.02% |
| `bindings/node.js` | 6 | 307.7 | 16.84% | 22.96% |
| `bindings/emscripten` | 3 | 224.24 | 29.2% | 12.58% |
| `__monolith__` | 7 | 202.18 | 15.65% | 5.39% |
| `bindings/java` | 3 | 161.18 | 55.92% | 32.36% |
| `bindings/vectors/hash_to_curve` | 7 | 102.32 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `bindings/node.js/blst.hpp.ts` -> **100.0%** Exposure
- `src/blst_t.hpp` -> **99.5028%** Exposure
- `bindings/java/runnable.java` -> **97.0688%** Exposure
- `src/e1.c` -> **96.1368%** Exposure
- `src/e2.c` -> **95.4529%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `bindings/emscripten/build.py` -> **100.0%** Exposure
- `bindings/go/generate.py` -> **100.0%** Exposure
- `bindings/node.js/blst_wrap.py` -> **100.0%** Exposure
- `bindings/zig/generate.py` -> **100.0%** Exposure
- `bindings/go/blst.go` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `bindings/node.js/blst.hpp.ts` -> **0** Orphaned Functions | **42** Duplicates
- `bindings/go/blst.go` -> **30** Orphaned Functions | **0** Duplicates
- `bindings/rust/src/lib.rs` -> **26** Orphaned Functions | **4** Duplicates
- `bindings/go/blst_minpk_test.go` -> **21** Orphaned Functions | **0** Duplicates
- `src/blst_t.hpp` -> **0** Orphaned Functions | **18** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `243` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `bindings/go/blst.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.349)
- **Top Global Matches:** file_cluster_4: 7.349, file_cluster_15: 9.711, file_cluster_16: 10.864
- **Magnitude:** 3220.72 | **LOC:** 3631 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 21.735; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.4%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (79.2%)
- **Documentation Coverage:** 43.6258% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `P1AffinesMult` **(Many-Argument Workhorses)** (Impact: 185.3)
    * *Intent:* // // Multi-scalar multiplication //
  * `P2AffinesMult` **(Many-Argument Workhorses)** (Impact: 185.3)
    * *Intent:* // // Multi-scalar multiplication //
  * `coreAggregateVerifyPkInG1` **(Many-Argument Workhorses)** (Impact: 78.9)
  * `coreAggregateVerifyPkInG2` **(Many-Argument Workhorses)** (Impact: 78.9)
  * `coreAggregate` **(Many-Argument Workhorses)** (Impact: 52.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 21 instances
* *Amplified Cascading Flux:* 394 instances
* *Async & Concurrency (weighted view):* 128
* *State Mutation (weighted view):* 1185
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 559`, Structural Keywords (return/def/void/export) `structural_boundaries: 489`, Calls & Signatures With Arguments `args: 172`, Function Declarations `func_start: 172`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 23`, State Mutation `state_mutation: 397`, Commented-Out Code `dead_code: 16`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* Public / Exported Surface `api: 179`, Async & Concurrency `concurrency: 23`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 29`, Locks & Synchronization `sync_locks: 81`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.735
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.026087
  * `Imports (Out-Degree: 0):` C, fmt, bits, runtime, sync, atomic, unsafe
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/asm/x86_64-xlate.pl` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.495)
- **Top Global Matches:** file_cluster_8: 7.495, file_cluster_6: 11.052, file_cluster_4: 19.354
- **Magnitude:** 1989.38 | **LOC:** 1974 | **CtrlFlow:** 35.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 6.123; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.9%), Guard Balance (formerly Safety Score) (85.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `re` **(Many-Argument Workhorses)** (Impact: 231.2)
  * `re` **(Many-Argument Workhorses)** (Impact: 100.5)
  * `process` **(Compute Cores)** (Impact: 88.3)
  * `out` **(Compute Cores)** (Impact: 50.4)
  * `xdata` **(Compute Cores)** (Impact: 44.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 11 instances
* *Amplified Cascading Flux:* 371 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Manual Memory Allocation (weighted view):* 13
* *State Mutation (weighted view):* 1120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 371`, Structural Keywords (return/def/void/export) `structural_boundaries: 332`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 34`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 378`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 34`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 6.123
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` assembler, integer, strict, warnings
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/no_asm.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.46)
- **Top Global Matches:** file_cluster_16: 6.46, file_cluster_15: 7.053, file_cluster_17: 8.256
- **Magnitude:** 1820.7 | **LOC:** 1346 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); blast radius 30.099; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (94.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (59.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mul_mont_n` **(Many-Argument Workhorses)** (Impact: 26.5)
  * `mul_mont_nonred_n` **(Many-Argument Workhorses)** (Impact: 20.5)
    * *Intent:* /* * mul_mont_n without final conditional subtraction, which implies * that modulus is one bit short...
  * `redc_mont_n` **(Many-Argument Workhorses)** (Impact: 19.1)
  * `mul_by_3_mod_n` **(Many-Argument Workhorses)** (Impact: 17.9)
  * `from_mont_n` **(Many-Argument Workhorses)** (Impact: 16.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 423 instances
* *State Mutation (weighted view):* 1444
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 73`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 598`
* *Architecture:* Public / Exported Surface `api: 17`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 119`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 30.099
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.113225
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `bindings/rust/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.943)
- **Top Global Matches:** file_cluster_12: 7.943, file_cluster_5: 8.296, file_cluster_0: 8.299
- **Magnitude:** 883.56 | **LOC:** 2386 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **23**; blast radius 16.531; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (62.0%), Guard Balance (formerly Safety Score) (53.2%), Mutation Surface (formerly State Flux) (25.1%)
- **Documentation Coverage:** 99.0476% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `verify_multiple_aggregate_signatures` **(Many-Argument Workhorses)** (Impact: 51.9)
    * *Intent:* // https://ethresear.ch/t/fast-verification-of-multiple-bls-signatures/5407
  * `aggregate_verify` **(Many-Argument Workhorses)** (Impact: 51.6)
  * `mul_n_aggregate` **(Many-Argument Workhorses)** (Impact: 31.5)
  * `verify_multiple_aggregate_signatures` **(Many-Argument Workhorses)** (Impact: 29.4)
  * `aggregate` **(Many-Argument Workhorses)** (Impact: 28.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 19 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 6
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 197`, Structural Keywords (return/def/void/export) `structural_boundaries: 514`, Calls & Signatures With Arguments `args: 173`, Function Declarations `func_start: 131`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 31`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 9`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 26`
* *Architecture:* Public / Exported Surface `api: 89`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 2`, Test Assertions `test: 53`, Locks & Synchronization `sync_locks: 5`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.531
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.017391
  * `Imports (Out-Degree: 0):` alloc, alloc::boxed::Box, alloc::vec, alloc::vec::Vec, core::any::Any, core::mem::MaybeUninit, core::mem::transmute, core::ptr...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/exports.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.788)
- **Top Global Matches:** file_cluster_15: 6.788, file_cluster_12: 7.463, file_cluster_16: 8.866
- **Magnitude:** 563.16 | **LOC:** 621 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **3**; blast radius 8.168; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.8%), Connectivity (formerly Api Exposure) (82.9%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `blst_uint64_from_fp` **(Type Conversions)** (Impact: 9.6)
  * `blst_uint64_from_fr` **(Type Conversions)** (Impact: 9.6)
  * `blst_sk_inverse` **(Type Conversions)** (Impact: 8.1)
  * `blst_scalar_from_uint64` **(Compute Cores)** (Impact: 8.1)
  * `blst_uint64_from_scalar` **(Type Conversions)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 73 instances
* *State Mutation (weighted view):* 251
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 105`
* *Architecture:* Public / Exported Surface `api: 64`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 100`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.168
  * `Betweenness (structural):` 0.00037 | `Closeness (structural):` 0.03913
  * `Imports (Out-Degree: 4):` bytes.h, fields.h, sha256.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/aggregate.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.515)
- **Top Global Matches:** file_cluster_4: 6.515, file_cluster_6: 9.195, file_cluster_12: 12.909
- **Magnitude:** 526.06 | **LOC:** 674 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 7.222; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.9%), Guard Balance (formerly Safety Score) (63.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PAIRING_Aggregate_PK_in_G1` **(Many-Argument Workhorses)** (Impact: 91.6)
  * `PAIRING_Aggregate_PK_in_G2` **(Many-Argument Workhorses)** (Impact: 91.3)
    * *Intent:* /* * Optional |nbits|-wide |scalar| is used to facilitate multiple aggregated * signature verificati...
  * `blst_pairing_merge` **(Compute Cores)** (Impact: 37.1)
  * `PAIRING_FinalVerify` **(Stateful Encapsulated Methods)** (Impact: 19.4)
  * `blst_aggregate_in_g1` **(Many-Argument Workhorses)** (Impact: 15.4)
    * *Intent:* /* * PAIRING context-free entry points. * * To perform FastAggregateVerify, aggregate all public key...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 122
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 91`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 44`
* *Architecture:* Public / Exported Surface `api: 25`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 88`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.222
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.023188
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `bindings/blst.hpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.691)
- **Top Global Matches:** file_cluster_15: 7.691, file_cluster_11: 8.28, file_cluster_12: 9.283
- **Magnitude:** 516.38 | **LOC:** 959 | **CtrlFlow:** 3.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 8.725; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.2%), Debt Markers (formerly Tech Debt) (45.1%), Connectivity (formerly Api Exposure) (44.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `P1` **(Compute Cores)** (Impact: 9.1)
  * `P2` **(Compute Cores)** (Impact: 9.1)
  * `P1_Affine` **(Compute Cores)** (Impact: 9.0)
  * `P2_Affine` **(Compute Cores)** (Impact: 9.0)
  * `mult` **(Defensive Guards)** (Impact: 6.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 244`, Calls & Signatures With Arguments `args: 143`, Function Declarations `func_start: 227`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 29`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 36`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 368`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 8.725
  * `Betweenness (structural):` 0.001831 | `Closeness (structural):` 0.008696
  * `Imports (Out-Degree: 12):` blst.h, cstring, memory, string, vector
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/blst_t.hpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.643)
- **Top Global Matches:** file_cluster_15: 6.643, file_cluster_11: 7.827, file_cluster_16: 8.674
- **Magnitude:** 484.74 | **LOC:** 673 | **CtrlFlow:** 12.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 6.123; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Debt Markers (formerly Tech Debt) (99.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (68.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `operator^` **(Compute Cores)** (Impact: 18.6)
    * *Intent:* // simplified exponentiation, but mind the ^ operator's precedence!
  * `operator^` **(Compute Cores)** (Impact: 18.6)
    * *Intent:* // simplified exponentiation, but mind the ^ operator's precedence!
  * `from` **(Compute Cores)** (Impact: 17.0)
  * `to` **(Many-Argument Workhorses)** (Impact: 11.6)
  * `vec_left_align` **(Many-Argument Workhorses)** (Impact: 11.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 59 instances
* *State Mutation (weighted view):* 183
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 236`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 65`, Duplicated Logic `duplicate_logic: 18`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 118`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.123
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` bytes.h, cstdint, vect.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bindings/go/blst_minpk_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.929)
- **Top Global Matches:** file_cluster_15: 7.929, file_cluster_10: 8.061, file_cluster_16: 9.001
- **Magnitude:** 403.16 | **LOC:** 723 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 6.123; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (94.3%), Guard Balance (formerly Safety Score) (54.9%), Complexity Load (formerly Cognitive Load) (47.2%)
- **Documentation Coverage:** 48.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestSignMultipleVerifyAggregateMinPk` **(I/O & Config Routines)** (Impact: 19.5)
  * `TestSignVerifyMinPk` **(I/O & Config Routines)** (Impact: 19.3)
  * `TestSignVerifyAggregateMinPk` **(Compute Cores)** (Impact: 18.2)
  * `TestSignVerifyAggregateValidatesInfinitePubkeyMinPk` **(Compute Cores)** (Impact: 12.1)
  * `BenchmarkBatchUncompressMinPk` **(I/O & Config Routines)** (Impact: 11.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Cascading Flux:* 58 instances
* *Manual Memory Allocation (weighted view):* 60
* *State Mutation (weighted view):* 179
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`
* *Risk/State:* State Mutation `state_mutation: 63`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 21`
* *Architecture:* Public / Exported Surface `api: 24`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 2`, Test Assertions `test: 107`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 6.123
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` rand, fmt, runtime, testing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/e1.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.526)
- **Top Global Matches:** file_cluster_16: 6.526, file_cluster_15: 7.146, file_cluster_11: 8.368
- **Magnitude:** 311.9 | **LOC:** 565 | **CtrlFlow:** 10.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 8.168; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (96.1%), Mutation Surface (formerly State Flux) (90.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `blst_p1_mult` **(Many-Argument Workhorses)** (Impact: 23.8)
  * `POINTonE1_Uncompress_Z` **(Stateful Encapsulated Methods)** (Impact: 13.7)
  * `POINTonE1_Deserialize_BE` **(Stateful Encapsulated Methods)** (Impact: 10.2)
  * `POINTonE1_Deserialize_Z` **(Stateful Encapsulated Methods)** (Impact: 9.7)
  * `blst_sign_pk2_in_g2` **(Many-Argument Workhorses)** (Impact: 7.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 82
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 90`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 28`, FIXME / HACK Markers `fragile_debt: 16`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 66`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.168
  * `Betweenness (structural):` 0.001073 | `Closeness (structural):` 0.03913
  * `Imports (Out-Degree: 8):` ec_mult.h, ec_ops.h, errors.h, fields.h, point.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/e2.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.434)
- **Top Global Matches:** file_cluster_16: 6.434, file_cluster_15: 6.966, file_cluster_11: 8.239
- **Magnitude:** 310.74 | **LOC:** 639 | **CtrlFlow:** 9.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 8.168; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (95.5%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (74.9%), Guard Balance (formerly Safety Score) (57.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `blst_p2_mult` **(Many-Argument Workhorses)** (Impact: 23.8)
  * `POINTonE2_Deserialize_BE` **(Stateful Encapsulated Methods)** (Impact: 12.4)
  * `POINTonE2_Uncompress_Z` **(Stateful Encapsulated Methods)** (Impact: 11.8)
  * `POINTonE2_Deserialize_Z` **(Stateful Encapsulated Methods)** (Impact: 9.7)
  * `POINTonE2_Uncompress_BE` **(Stateful Encapsulated Methods)** (Impact: 8.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 90`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 26`, FIXME / HACK Markers `fragile_debt: 18`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 67`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.168
  * `Betweenness (structural):` 0.001073 | `Closeness (structural):` 0.03913
  * `Imports (Out-Degree: 8):` ec_mult.h, ec_ops.h, errors.h, fields.h, point.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/vect.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.891)
- **Top Global Matches:** file_cluster_12: 8.891, file_cluster_16: 9.553, file_cluster_7: 10.301
- **Magnitude:** 301.74 | **LOC:** 432 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **4**; blast radius 83.796; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.8%), Connectivity (formerly Api Exposure) (85.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `vec_select` **(Stateful Encapsulated Methods)** (Impact: 38.2)
  * `vec_is_equal` **(Stateful Encapsulated Methods)** (Impact: 7.0)
  * `vec_is_zero` **(Stateful Encapsulated Methods)** (Impact: 6.1)
  * `vec_cswap` **(Stateful Encapsulated Methods)** (Impact: 5.4)
  * `vec_czero` **(Stateful Encapsulated Methods)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 133
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 23`, Structural Keywords (return/def/void/export) `structural_boundaries: 121`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 45`
* *Architecture:* Public / Exported Surface `api: 80`, Imports & Includes `import: 4`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 168`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 83.796
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.178367
  * `Imports (Out-Degree: 0):` alloca.h, malloc.h, stddef.h, stdlib.h
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `src/asm/sha256-x86_64.pl` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.668)
- **Top Global Matches:** file_cluster_7: 7.668, file_cluster_14: 8.414, file_cluster_12: 10.43
- **Magnitude:** 284.6 | **LOC:** 808 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.0%), Complexity Load (formerly Cognitive Load) (45.4%), Debt Markers (formerly Tech Debt) (8.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SSSE3_256_00_47` **(Many-Argument Workhorses)** (Impact: 16.5)
  * `sha256op38` **(Compute Cores)** (Impact: 6.5)
  * `AUTOLOAD` **(Interface Declarations)** (Impact: 2.3)
  * `body_00_15` **(I/O & Config Routines)** (Impact: 2.0)
  * `Xupdate_256_SSSE3` **(I/O & Config Routines)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 38 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 236
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 105`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 160`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 5`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 6.123
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bindings/rust/src/pippenger.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.261)
- **Top Global Matches:** file_cluster_4: 7.261, file_cluster_12: 9.985, file_cluster_5: 11.475
- **Magnitude:** 267.84 | **LOC:** 549 | **CtrlFlow:** 13.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 6.123; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.4%), Complexity Load (formerly Cognitive Load) (52.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mult` **(Many-Argument Workhorses)** (Impact: 65.7)
  * `validate` **(Compute Cores)** (Impact: 24.2)
  * `breakdown` **(Many-Argument Workhorses)** (Impact: 17.8)
  * `add` **(Compute Cores)** (Impact: 15.5)
  * `from` **(Compute Cores)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 30 instances
* *State Mutation (weighted view):* 96
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 172`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 36`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 2`, Locks & Synchronization `sync_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 6.123
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` core::num::Wrapping, core::ops::Index, core::ops::IndexMut, core::slice::SliceIndex, std::sync::Barrier
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/keygen.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.866)
- **Top Global Matches:** file_cluster_16: 5.866, file_cluster_15: 6.763, file_cluster_12: 8.189
- **Magnitude:** 227.9 | **LOC:** 320 | **CtrlFlow:** 10.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **3**; blast radius 8.168; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `keygen` **(Many-Argument Workhorses)** (Impact: 33.9)
  * `HMAC_init` **(Stateful Encapsulated Methods)** (Impact: 16.0)
  * `parent_SK_to_lamport_PK` **(Many-Argument Workhorses)** (Impact: 13.7)
  * `HKDF_Expand` **(Many-Argument Workhorses)** (Impact: 13.4)
  * `HKDF_Extract` **(Stateful Encapsulated Methods)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 35 instances
* *State Mutation (weighted view):* 110
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 40`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 23`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.168
  * `Betweenness (structural):` 0.000554 | `Closeness (structural):` 0.03913
  * `Imports (Out-Degree: 5):` bytes.h, consts.h, sha256.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/bytes.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.185)
- **Top Global Matches:** file_cluster_16: 5.185, file_cluster_15: 8.227, file_cluster_17: 8.586
- **Magnitude:** 226.96 | **LOC:** 153 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); blast radius 23.542; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (60.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bytes_from_hexascii` **(Stateful Encapsulated Methods)** (Impact: 16.9)
  * `limbs_from_hexascii` **(Stateful Encapsulated Methods)** (Impact: 16.9)
  * `le_bytes_from_limbs` **(Stateful Encapsulated Methods)** (Impact: 15.2)
  * `limbs_from_be_bytes` **(Stateful Encapsulated Methods)** (Impact: 4.8)
  * `limbs_from_le_bytes` **(Stateful Encapsulated Methods)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 46 instances
* *State Mutation (weighted view):* 147
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 55`
* *Architecture:* Public / Exported Surface `api: 7`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 23.542
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.088043
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/asm/sha256-armv8.pl` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.503)
- **Top Global Matches:** file_cluster_7: 7.503, file_cluster_14: 7.958, file_cluster_12: 10.606
- **Magnitude:** 222.52 | **LOC:** 555 | **CtrlFlow:** 6.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 6.123; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.9%), Complexity Load (formerly Cognitive Load) (57.3%), Debt Markers (formerly Tech Debt) (9.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Xupdate` **(I/O & Config Routines)** (Impact: 6.8)
  * `Xpreload` **(Compute Cores)** (Impact: 4.2)
  * `unsha256` **(Parameter Forwarders)** (Impact: 3.9)
  * `Dscalar` **(Compute Cores)** (Impact: 2.9)
  * `Dlo` **(Compute Cores)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 177
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 76`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 109`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 8`, Imports & Includes `import: 2`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 6.123
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` integer
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `bindings/node.js/blst.hpp.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.239)
- **Top Global Matches:** file_cluster_15: 6.239, file_cluster_11: 7.262, file_cluster_2: 7.662
- **Magnitude:** 207.6 | **LOC:** 240 | **CtrlFlow:** 9.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 11.327; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (73.8%), Complexity Load (formerly Cognitive Load) (8.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `core_verify` **(State Mutators)** (Impact: 7.7)
  * `core_verify` **(State Mutators)** (Impact: 7.7)
  * `hash_to` **(Compute Cores)** (Impact: 6.0)
  * `encode_to` **(Compute Cores)** (Impact: 6.0)
  * `hash_to` **(Compute Cores)** (Impact: 6.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Duplicated Logic `duplicate_logic: 42`
* *Architecture:* Public / Exported Surface `api: 34`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.327
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.008696
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/asm/mulq_mont_384-x86_64.pl` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.635)
- **Top Global Matches:** file_cluster_2: 2.635, file_cluster_17: 5.067, file_cluster_13: 5.901
- **Magnitude:** 200.5 | **LOC:** 2755 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.8%), Mutation Surface (formerly State Flux) (46.5%), Complexity Load (formerly Cognitive Load) (7.6%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 26 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 137
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 2`
* *Risk/State:* State Mutation `state_mutation: 85`
* *Architecture:* File & Network I/O `io: 1`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 6.123
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/pairing.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.042)
- **Top Global Matches:** file_cluster_16: 6.042, file_cluster_15: 7.347, file_cluster_12: 8.284
- **Magnitude:** 198.28 | **LOC:** 494 | **CtrlFlow:** 5.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 7.222; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.1%), Complexity Load (formerly Cognitive Load) (39.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `blst_miller_loop_n` **(Many-Argument Workhorses)** (Impact: 20.1)
  * `add_n_dbl_n` **(Stateful Encapsulated Methods)** (Impact: 11.6)
  * `miller_loop_n` **(Many-Argument Workhorses)** (Impact: 11.0)
  * `blst_miller_loop` **(Compute Cores)** (Impact: 6.2)
  * `start_dbl_n` **(Stateful Encapsulated Methods)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 90`, Function Declarations `func_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 25`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 38`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.222
  * `Betweenness (structural):` 0.000115 | `Closeness (structural):` 0.023188
  * `Imports (Out-Degree: 3):` fields.h, point.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `bindings/emscripten/build.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.563)
- **Top Global Matches:** file_cluster_2: 6.563, file_cluster_15: 6.977, file_cluster_17: 8.107
- **Magnitude:** 195.02 | **LOC:** 1203 | **CtrlFlow:** 6.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 6.123; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.0%), Complexity Load (formerly Cognitive Load) (56.6%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `xchg_1vs2` **(Compute Cores)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 15 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 185
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 155`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 6.123
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` os, re, shutil, subprocess, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/multi_scalar.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.844)
- **Top Global Matches:** file_cluster_9: 7.844, file_cluster_16: 11.97, file_cluster_12: 12.881
- **Magnitude:** 194.72 | **LOC:** 475 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 6.604; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.4%), Complexity Load (formerly Cognitive Load) (58.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (24.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pippenger_window_size` **(Stateful Encapsulated Methods)** (Impact: 12.1)
    * *Intent:* /* * Pippenger algorithm implementation, fastest option for larger amount * of points... */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 173
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 167`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 47`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.604
  * `Betweenness (structural):` 3.5e-05 | `Closeness (structural):` 0.011594
  * `Imports (Out-Degree: 2):` fields.h, point.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/asm/ctx_inverse_mod_384-x86_64.pl` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.993)
- **Top Global Matches:** file_cluster_2: 2.993, file_cluster_17: 5.158, file_cluster_13: 5.216
- **Magnitude:** 175.44 | **LOC:** 1070 | **CtrlFlow:** 4.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.7%), Guard Balance (formerly Safety Score) (57.5%), Complexity Load (formerly Cognitive Load) (17.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 44 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 142
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 2`
* *Risk/State:* State Mutation `state_mutation: 54`
* *Architecture:* File & Network I/O `io: 1`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 6.123
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/fp12_tower.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.41)
- **Top Global Matches:** file_cluster_16: 6.41, file_cluster_15: 7.706, file_cluster_11: 8.403
- **Magnitude:** 167.44 | **LOC:** 790 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 7.222; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.5%), Connectivity (formerly Api Exposure) (13.4%), Dead Code Surface (formerly Dead Code) (8.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `blst_bendian_from_fp12` **(Compute Cores)** (Impact: 5.9)
  * `mul_fp6` **(Stateful Encapsulated Methods)** (Impact: 4.0)
  * `mul_fp6x2` **(Stateful Encapsulated Methods)** (Impact: 3.9)
  * `frobenius_map_fp6` **(Stateful Encapsulated Methods)** (Impact: 3.6)
  * `sqr_fp6` **(Stateful Encapsulated Methods)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 52`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 47`
* *Risk/State:* State Mutation `state_mutation: 8`, Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 70`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.222
  * `Betweenness (structural):` 0.000215 | `Closeness (structural):` 0.023188
  * `Imports (Out-Degree: 3):` fields.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/asm/mulx_mont_384-x86_64.pl` (PERL | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.682)
- **Top Global Matches:** file_cluster_2: 2.682, file_cluster_17: 5.082, file_cluster_13: 5.662
- **Magnitude:** 166.12 | **LOC:** 2487 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.4%), Mutation Surface (formerly State Flux) (38.7%), Complexity Load (formerly Cognitive Load) (7.1%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 26 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 2`
* *Risk/State:* State Mutation `state_mutation: 55`
* *Architecture:* File & Network I/O `io: 1`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 6.123
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `bindings/emscripten/runnable.js` (JAVASCRIPT) | Magnitude: 12.16 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Variable Declarations (core_var_decl: 11), snake_case Names (design_snake_case: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `bindings/zig/tests.zig` (ZIG) | Magnitude: 13.54 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Defensive Checks (assert/try/guards) (safety: 30), Variable Declarations (core_var_decl: 27), snake_case Names (design_snake_case: 22)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `bindings/go/blst_minpk_test.go` (GO) | Magnitude: 403.16 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 551), Test Assertions (test: 107), Branches & Conditionals (branch: 86), Manual Memory Allocation (memory_alloc: 67)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `bindings/go/blst.go` -> Churn: **79.25%** | Cog Load: 89.3752% | Debt: 30.4081%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `bindings/go/blst.go` -> **Andy Polyakov** (100.0% isolated ownership) | Magnitude: 3220.72
- `src/keygen.c` -> **Andy Polyakov** (100.0% isolated ownership) | Magnitude: 227.9
- `src/multi_scalar.c` -> **Andy Polyakov** (100.0% isolated ownership) | Magnitude: 194.72
- `src/asm/arm-xlate.pl` -> **Andy Polyakov** (100.0% isolated ownership) | Magnitude: 139.48
- `src/asm/ct_inverse_mod_384-armv8.pl` -> **Andy Polyakov** (100.0% isolated ownership) | Magnitude: 121.36

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/e1.c` -> **Severity: 0.097** (Bridge: 0.0011 * Flux: 90.6079%)
- `src/e2.c` -> **Severity: 0.08** (Bridge: 0.0011 * Flux: 74.8525%)
- `src/vect.c` -> **Severity: 0.075** (Bridge: 0.0008 * Flux: 99.7458%)
- `src/keygen.c` -> **Severity: 0.055** (Bridge: 0.0006 * Flux: 100.0%)
- `src/hash_to_field.c` -> **Severity: 0.044** (Bridge: 0.0004 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/vect.h` -> **Severity: 12.729** (Embedded: 0.1784 * Error Risk: 71.3647%)
- `src/no_asm.h` -> **Severity: 10.642** (Embedded: 0.1132 * Error Risk: 93.994%)
- `src/bytes.h` -> **Severity: 8.0** (Embedded: 0.088 * Error Risk: 90.8618%)
- `src/vect.c` -> **Severity: 6.789** (Embedded: 0.1065 * Error Risk: 63.7322%)
- `src/hash_to_field.c` -> **Severity: 3.123** (Embedded: 0.0391 * Error Risk: 79.8187%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/vect.h` -> **Severity: 8379.6** (Blast Radius: 83.796 * Doc Risk: 100.0%)
- `src/no_asm.h` -> **Severity: 3009.9** (Blast Radius: 30.099 * Doc Risk: 100.0%)
- `src/fields.h` -> **Severity: 2818.5** (Blast Radius: 28.185 * Doc Risk: 100.0%)
- `src/bytes.h` -> **Severity: 2354.2** (Blast Radius: 23.542 * Doc Risk: 100.0%)
- `src/vect.c` -> **Severity: 2252.6** (Blast Radius: 22.526 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 156 literal sites + 5 sites through wrappers = 161
- **`memory_alloc`:** 223 literal sites + 2 sites through wrappers = 225

- `PrintBytes` (function, debug_prints, primitive): 5 call sites in 1 files -- `bindings/go/blst.go`
- `init` (function, memory_alloc, primitive): 2 call sites in 1 files -- `bindings/blst.hpp`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 3877 call pairs -- scoped 31.0%, unique 4.3%, ambiguous 5.0%, external 59.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 1180 | 62.3% | 2.2% | 1.0% | 34.5% |
| go | 941 | 19.4% | 0.0% | 10.1% | 70.5% |
| rust | 863 | 19.6% | 0.0% | 5.8% | 74.6% |
| cpp | 450 | 18.4% | 31.3% | 8.4% | 41.8% |
| perl | 189 | 9.5% | 0.0% | 0.0% | 90.5% |
| python | 94 | 3.2% | 0.0% | 0.0% | 96.8% |
| javascript | 35 | 0.0% | 0.0% | 0.0% | 100.0% |
| csharp | 34 | 5.9% | 0.0% | 0.0% | 94.1% |
| java | 23 | 4.3% | 0.0% | 0.0% | 95.7% |
| html | 21 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 51 source files by call graph, 17 headers by include count, 48 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `bindings/rust/src/lib.rs` | 5 | 17 | 33 |
| `src/vect.c` | 4 | 13 | 46 |
| `bindings/go/blst.go` | 3 | 30 | 65 |
| `bindings/rust/src/pippenger.rs` | 2 | 22 | 25 |
| `src/aggregate.c` | 1 | 21 | 26 |

| Header | Files that include it |
|---|---|
| `src/fields.h` | 12 |
| `src/point.h` | 8 |
| `src/vect.h` | 7 |
| `src/bytes.h` | 4 |
| `src/consts.h` | 4 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| rand | 3 | 6 | 0 |
| rand_chacha | 3 | 3 | 0 |
| cc | 1 | 1 | 0 |
| criterion | 1 | 4 | 0 |
| serde | 1 | 4 | 0 |
| supranational.blst | 1 | 1 | 0 |
| threadpool | 1 | 1 | 0 |
| zeroize | 1 | 1 | 0 |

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
