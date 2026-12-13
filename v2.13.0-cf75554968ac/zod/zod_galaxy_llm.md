# ARCHITECTURAL_BRIEF: zod
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/colinhacks/zod.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 485 analyzed artifact(s), 58387 LOC.
- **Load-bearing artifact:** `packages/zod/src/v3/types.ts` -- 76 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packages/zod/src/v4/locales/index.ts` -- pulls in 50 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `.npmrc` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 567 |
| Analyzed Artifacts (Scanned) | 485 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 82 |
| Total LOC | 58387 |
| Volatility Index | 0.01 |
| % Scanned of codebase = | 85.5% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.7092 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3985 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 15.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.5549 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 28 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 392 | 56707 | 80.8% |
| MARKDOWN | 35 | 0 | 7.2% |
| JSON | 21 | 413 | 4.3% |
| PLAINTEXT | 11 | 1 | 2.3% |
| XML | 9 | 59 | 1.9% |
| YAML | 8 | 255 | 1.6% |
| JAVASCRIPT | 4 | 273 | 0.8% |
| HTML | 2 | 537 | 0.4% |
| CSS | 2 | 134 | 0.4% |
| SHELL | 1 | 8 | 0.2% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 484 |
| unknown | unknown | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 33%, Data / Markup / Trivial 27%, Large Core Modules (2) 14%, Callbacks & Closures Files 7%, Large Core Modules 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 434 | 89.5% |
| Unknown | 1 | 0.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 45 | 9.3% |
| Static: Minified & Vendor Opaque Mass | 5 | 1.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 82*

**Composition by Extension & Reason:**
- `.png`: 27x Excluded (Explicitly Denied Extension: '.png')
- `no_extension`: 17x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.ai`: 8x Excluded (Explicitly Denied Extension: '.ai')
- `.jpg`: 8x Excluded (Explicitly Denied Extension: '.jpg')
- `.pdf`: 8x Excluded (Explicitly Denied Extension: '.pdf')
- `.json`: 3x Excluded (ignored directory: .vscode), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ico`: 2x Excluded (Explicitly Denied Extension: '.ico')
- `.yaml`: 1x Excluded (Massive Static Asset Blob: 3906 LOC), 1x Excluded (Massive Static Asset Blob: 12474 LOC)
- `.js`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yml`: 1x Excluded (Machine-Generated Source Code Signature: 47 LOC)
- `.webmanifest`: 1x Excluded (Unsupported Extension: '.webmanifest')
- `.mdx`: 1x Excluded (Saturation: Line 48 exceeds 500 chars)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 9.3 | 5.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 81.1 | 18.4 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 5.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 3.5 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 7.6 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 17.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 10.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 8.7 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.9 | 0.6 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 6.3 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 44.4 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 101 | 29 | 0 | `packages/zod/src/v3/types.ts` |
| cleanup | 0 | 0 | 0 | - |
| guards | 4928 | 278 | 25 | `packages/zod/src/v4/mini/tests/index.test.ts` |
| danger | 1642 | 153 | 6 | `packages/zod/src/v3/types.ts` |
| concurrency | 1048 | 126 | 5 | `packages/zod/src/v4/core/schemas.ts` |
| connectivity | 2383 | 184 | 4 | `packages/zod/src/v4/core/schemas.ts` |
| io | 43 | 10 | 0 | `packages/docs-v3/blog/index.html` |
| crypto | 2 | 2 | 0 | `packages/zod/src/v4/classic/tests/hash.test.ts` |
| ipc | 0 | 0 | 0 | - |
| time | 126 | 37 | 0 | `packages/zod/src/v3/tests/coerce.test.ts` |
| serialization | 59 | 27 | 0 | `packages/zod/src/v4/core/to-json-schema.ts` |
| regex | 337 | 94 | 2 | `packages/zod/src/v3/types.ts` |
| events | 66 | 19 | 0 | `packages/zod/src/v3/benchmarks/primitives.ts` |
| tests | 6838 | 166 | 43 | `packages/zod/src/v4/classic/tests/string.test.ts` |
| docs | 318 | 42 | 0 | `packages/zod/src/v4/classic/schemas.ts` |
| debt | 425 | 84 | 2 | `packages/zod/src/v4/classic/schemas.ts` |
| mutation | 8155 | 347 | 39 | `packages/zod/src/v3/types.ts` |
| dead_code | 1058 | 133 | 4 | `packages/zod/src/v4/core/api.ts` |
| credential | 11 | 4 | 0 | `packages/zod/src/v4/classic/tests/string.test.ts` |
| threat | 2787 | 6 | 0 | `packages/zod/src/v3/tests/string.test.ts` |
| ml_ai | 114 | 27 | 0 | `packages/tsc/generate.ts` |
| ui | 243 | 30 | 0 | `packages/docs/app/(doc)/[[...slug]]/page.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.8**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `packages/docs-v3/blog/index.html` (Hits: 15)
- `packages/docs-v3/index.html` (Hits: 14)
- `packages/docs/loaders/get-llm-text.ts` (Hits: 4)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **types.ts** (`packages/zod/src/v3/types.ts`) — 76 inbound connections
2. **schemas.ts** (`packages/zod/src/v4/classic/schemas.ts`) — 74 inbound connections
3. **index.ts** (`packages/zod/src/v4/index.ts`) — 72 inbound connections
4. **index.ts** (`packages/zod/src/v3/index.ts`) — 64 inbound connections
5. **util.ts** (`packages/zod/src/v4/core/util.ts`) — 63 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.ts** (`packages/zod/src/v4/locales/index.ts`) — 50 outbound dependencies
2. **index.ts** (`packages/zod/src/v4/core/index.ts`) — 16 outbound dependencies
3. **external.ts** (`packages/zod/src/v4/classic/external.ts`) — 12 outbound dependencies
4. **schemas.ts** (`packages/zod/src/v4/core/schemas.ts`) — 12 outbound dependencies
5. **index.html** (`packages/docs-v3/blog/index.html`) — 11 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `convertBaseSchema` **(Many-Argument Workhorses)** (@ `packages/zod/src/v4/classic/from-json-schema.ts`) -> Impact: **279.5** | LOC: 394
- `_parse` **(Compute Cores)** (@ `packages/zod/src/v3/types.ts`) -> Impact: **137.1** | LOC: 309
- `errorMap` **(Compute Cores)** (@ `packages/zod/src/v3/locales/en.ts`) -> Impact: **116.8** | LOC: 119
- `error` **(Defensive Guards)** (@ `packages/zod/src/v4/locales/he.ts`) -> Impact: **109.8** | LOC: 236
- `finalize` **(Many-Argument Workhorses)** (@ `packages/zod/src/v4/core/to-json-schema.ts`) -> Impact: **108.4** | LOC: 158
- `extractDefs` **(Many-Argument Workhorses)** (@ `packages/zod/src/v4/core/to-json-schema.ts`) -> Impact: **67.7** | LOC: 141
- `parse` **(Many-Argument Workhorses)** (@ `packages/zod/src/v4/core/schemas.ts`) -> Impact: **65.1** | LOC: 124
- `error` **(Defensive Guards)** (@ `packages/zod/src/v4/locales/lt.ts`) -> Impact: **64.6** | LOC: 212
- `isTransforming` **(Compute Cores)** (@ `packages/zod/src/v4/core/to-json-schema.ts`) -> Impact: **60.3** | LOC: 63
- `convertSchema` **(Compute Cores)** (@ `packages/zod/src/v4/classic/from-json-schema.ts`) -> Impact: **54.2** | LOC: 80

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `packages/zod/src/v3/tests` | 61 | 8262.16 | 6.62% | 0.0% |
| `packages/zod/src/v4/classic/tests` | 74 | 7379.11 | 6.45% | 0.0% |
| `packages/zod/src/v4/core` | 19 | 6095.66 | 33.81% | 14.84% |
| `__monolith__` | 16 | 5127.16 | 0.64% | 0.0% |
| `packages/zod/src/v4/classic` | 10 | 2067.13 | 16.9% | 21.24% |
| `packages/zod/src/v4/mini` | 7 | 907.72 | 3.32% | 1.49% |
| `packages/bench` | 36 | 657.16 | 14.34% | 16.56% |
| `packages/zod/src/v4/mini/tests` | 15 | 626.09 | 2.53% | 0.0% |
| `packages/tsc` | 7 | 357.34 | 19.91% | 0.0% |
| `packages/zod/src/v3` | 6 | 324.89 | 13.91% | 11.21% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `packages/bench/safe.ts` -> **100.0%** Exposure
- `packages/zod/src/v4/classic/schemas.ts` -> **99.976%** Exposure
- `packages/docs/app/(doc)/[[...slug]]/page.tsx` -> **99.7504%** Exposure
- `packages/bench/key-iteration.ts` -> **99.593%** Exposure
- `packages/zod/src/v4/core/api.ts` -> **99.4229%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `packages/bench/instanceof.ts` -> **100.0%** Exposure
- `packages/tsc/generate.ts` -> **100.0%** Exposure
- `packages/zod/src/v3/benchmarks/index.ts` -> **100.0%** Exposure
- `packages/zod/src/v3/helpers/parseUtil.ts` -> **100.0%** Exposure
- `packages/zod/src/v3/locales/en.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `packages/zod/src/v4/core/api.ts` -> **104** Orphaned Functions | **2** Duplicates
- `packages/zod/src/v4/classic/schemas.ts` -> **0** Orphaned Functions | **82** Duplicates
- `packages/zod/src/v3/types.ts` -> **32** Orphaned Functions | **22** Duplicates
- `packages/zod/src/v4/core/util.ts` -> **47** Orphaned Functions | **2** Duplicates
- `packages/zod/src/v4/classic/tests/codec.test.ts` -> **0** Orphaned Functions | **28** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `packages/zod/src/v4/mini/tests/string.test.ts` -> **99.9972%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `8` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `626` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `.npmrc` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.627
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/zod/src/v4/core/schemas.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.388)
- **Top Global Matches:** file_cluster_5: 9.388, file_cluster_12: 9.988, file_cluster_4: 10.566
- **Magnitude:** 2292.46 | **LOC:** 4557 | **CtrlFlow:** 16.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **12**; blast radius 58.851; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (99.9%), Concurrency Surface (formerly Concurrency) (99.1%)
- **Documentation Coverage:** 96.2264% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 65.1)
  * `runChecks` **(Defensive Guards)** (Impact: 42.1)
  * `handleIntersectionResults` **(Many-Argument Workhorses)** (Impact: 40.2)
  * `parse` **(Compute Cores)** (Impact: 33.3)
  * `mergeValues` **(Compute Cores)** (Impact: 27.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 40 instances
* *Amplified Cascading Flux:* 248 instances
* *Async & Concurrency (weighted view):* 280
* *State Mutation (weighted view):* 770
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 488`, Structural Keywords (return/def/void/export) `structural_boundaries: 1736`, Calls & Signatures With Arguments `args: 298`, Function Declarations `func_start: 96`, Class / Struct Declarations `class_start: 225`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 76`, State Mutation `state_mutation: 274`, Commented-Out Code `dead_code: 30`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 337`, Async & Concurrency `concurrency: 80`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 92`, Documentation Blocks `doc: 50`, Immutability (const/readonly/final) `immutability_locks: 36`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 58.851
  * `Betweenness (structural):` 0.035744 | `Closeness (structural):` 0.199266
  * `Imports (Out-Degree: 12):` api.js, checks.js, core.js, doc.js, errors.js, json-schema.js, parse.js, regexes.js...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `packages/zod/src/v4/classic/schemas.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.374)
- **Top Global Matches:** file_cluster_5: 9.374, file_cluster_12: 11.826, file_cluster_7: 12.639
- **Magnitude:** 1838.74 | **LOC:** 2410 | **CtrlFlow:** 13.7% | **Authorship Centralization:** 71.4%
- **Blast Radius:** changing it is visible to **74** in-repo importer(s); it depends on **7**; blast radius 21.797; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (99.4%)
- **Documentation Coverage:** 87.0855% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Defensive Guards)** (Impact: 17.1)
  * `_function` **(Defensive Guards)** (Impact: 16.1)
  * `hash` **(Defensive Guards)** (Impact: 11.0)
  * `tuple` **(Compute Cores)** (Impact: 10.8)
  * `addIssue` **(Defensive Guards)** (Impact: 10.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 59 instances
* *Async & Concurrency (weighted view):* 23
* *State Mutation (weighted view):* 362
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 258`, Structural Keywords (return/def/void/export) `structural_boundaries: 1073`, Calls & Signatures With Arguments `args: 553`, Function Declarations `func_start: 475`, Class / Struct Declarations `class_start: 81`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 116`, State Mutation `state_mutation: 244`, Commented-Out Code `dead_code: 28`, Duplicated Logic `duplicate_logic: 82`
* *Architecture:* Public / Exported Surface `api: 262`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 65`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 20`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.797
  * `Betweenness (structural):` 0.019778 | `Closeness (structural):` 0.11429
  * `Imports (Out-Degree: 11):` index.js, json-schema-processors.js, standard-schema.js, to-json-schema.js, checks.js, iso.js, parse.js
  * `Imported By (In-Degree: 74):` (Excluded from Brief to save tokens)

### `packages/zod/src/v3/tests/refine.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.848)
- **Top Global Matches:** file_cluster_10: 4.848, file_cluster_2: 7.357, file_cluster_12: 7.505
- **Magnitude:** 1462.85 | **LOC:** 314 | **CtrlFlow:** 7.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.627; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (72.8%), Guard Balance (formerly Safety Score) (36.2%), Complexity Load (formerly Cognitive Load) (10.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`
* *Architecture:* Async & Concurrency `concurrency: 11`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Test Assertions `test: 38`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.627
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` ZodError.js, util.js, vitest, v3
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/zod/src/v3/tests/object.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.147)
- **Top Global Matches:** file_cluster_0: 8.147, file_cluster_10: 8.269, file_cluster_12: 8.732
- **Magnitude:** 1250.71 | **LOC:** 435 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.627; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (88.5%), Guard Balance (formerly Safety Score) (25.0%), Complexity Load (formerly Cognitive Load) (11.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 84`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 19`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 75`, Test Assertions `test: 69`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.627
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` util.js, vitest, v3
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/zod/src/v4/classic/tests/partial.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.374)
- **Top Global Matches:** file_cluster_10: 4.374, file_cluster_2: 5.911, file_cluster_13: 6.907
- **Magnitude:** 1173.75 | **LOC:** 428 | **CtrlFlow:** 5.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.627; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (24.2%), Guard Balance (formerly Safety Score) (24.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (11.3%), Complexity Load (formerly Cognitive Load) (7.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Async & Concurrency `concurrency: 4`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 77`, Test Assertions `test: 60`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.627
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` vitest, v4
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/zod/src/v3/tests/transformer.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.012)
- **Top Global Matches:** file_cluster_10: 4.012, file_cluster_2: 6.999, file_cluster_13: 7.42
- **Magnitude:** 1060.53 | **LOC:** 234 | **CtrlFlow:** 7.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.627; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (87.5%), Complexity Load (formerly Cognitive Load) (12.8%), Dead Code Surface (formerly Dead Code) (9.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 4`
* *Risk/State:* Commented-Out Code `dead_code: 1`
* *Architecture:* Async & Concurrency `concurrency: 11`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Test Assertions `test: 38`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.627
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` util.js, vitest, v3
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/zod/src/v4/classic/tests/discriminated-unions.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.75)
- **Top Global Matches:** file_cluster_10: 4.75, file_cluster_2: 6.26, file_cluster_13: 7.0
- **Magnitude:** 1039.88 | **LOC:** 662 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.627; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (32.4%), Guard Balance (formerly Safety Score) (28.2%), Dead Code Surface (formerly Dead Code) (8.8%), Complexity Load (formerly Cognitive Load) (6.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 129`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Commented-Out Code `dead_code: 2`
* *Architecture:* Async & Concurrency `concurrency: 9`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 95`, Test Assertions `test: 82`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.627
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` vitest, v4
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/zod/src/v4/classic/tests/transform.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.287)
- **Top Global Matches:** file_cluster_10: 5.287, file_cluster_12: 6.799, file_cluster_2: 7.389
- **Magnitude:** 1025.98 | **LOC:** 362 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.627; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (62.7%), Guard Balance (formerly Safety Score) (42.9%), Complexity Load (formerly Cognitive Load) (9.6%), Dead Code Surface (formerly Dead Code) (8.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 4`, Commented-Out Code `dead_code: 1`
* *Architecture:* Async & Concurrency `concurrency: 11`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Test Assertions `test: 45`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.627
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` vitest, v4
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/zod/src/v3/tests/partials.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.795)
- **Top Global Matches:** file_cluster_10: 4.795, file_cluster_2: 6.552, file_cluster_13: 7.118
- **Magnitude:** 989.56 | **LOC:** 244 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.627; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (35.5%), Complexity Load (formerly Cognitive Load) (9.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 2`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 4`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Test Assertions `test: 45`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.627
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` util.js, vitest, v3
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/zod/src/v4/core/api.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.77)
- **Top Global Matches:** file_cluster_5: 7.77, file_cluster_12: 9.454, file_cluster_0: 10.066
- **Magnitude:** 868.0 | **LOC:** 1799 | **CtrlFlow:** 10.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **6**; blast radius 10.501; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.4%), Mutation Surface (formerly State Flux) (29.5%)
- **Documentation Coverage:** 97.5309% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_stringbool` **(Defensive Guards)** (Impact: 44.7)
    * *Intent:* // @__NO_SIDE_EFFECTS__
  * `_superRefine` **(Defensive Guards)** (Impact: 12.4)
    * *Intent:* // @__NO_SIDE_EFFECTS__
  * `_tuple` **(Many-Argument Workhorses)** (Impact: 12.0)
    * *Intent:* // export function _tuple( // Class: util.SchemaClass<schemas.$ZodTuple>, // items: [], // params?: ...
  * `addIssue` **(Defensive Guards)** (Impact: 12.0)
  * `_stringFormat` **(Generic / Templated Code)** (Impact: 7.8)
    * *Intent:* // @__NO_SIDE_EFFECTS__
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 146`, Structural Keywords (return/def/void/export) `structural_boundaries: 756`, Calls & Signatures With Arguments `args: 139`, Function Declarations `func_start: 124`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 41`, State Mutation `state_mutation: 20`, Commented-Out Code `dead_code: 9`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 104`
* *Architecture:* Public / Exported Surface `api: 250`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 7`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.501
  * `Betweenness (structural):` 0.000551 | `Closeness (structural):` 0.185752
  * `Imports (Out-Degree: 6):` checks.js, core.js, errors.js, registries.js, schemas.js, util.js
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `packages/zod/src/v4/mini/schemas.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.668)
- **Top Global Matches:** file_cluster_5: 7.668, file_cluster_12: 11.05, file_cluster_7: 11.471
- **Magnitude:** 789.18 | **LOC:** 1917 | **CtrlFlow:** 8.7% | **Authorship Centralization:** 76.9%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **3**; blast radius 5.144; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (97.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.0%)
- **Documentation Coverage:** 97.6378% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_function` **(Defensive Guards)** (Impact: 16.1)
    * *Intent:* // @__NO_SIDE_EFFECTS__
  * `hash` **(Defensive Guards)** (Impact: 11.0)
    * *Intent:* // @__NO_SIDE_EFFECTS__
  * `tuple` **(Compute Cores)** (Impact: 10.8)
    * *Intent:* // @__NO_SIDE_EFFECTS__
  * `object` **(Generic / Templated Code)** (Impact: 7.5)
    * *Intent:* // @__NO_SIDE_EFFECTS__
  * `register` **(Generic / Templated Code)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 126`, Structural Keywords (return/def/void/export) `structural_boundaries: 840`, Calls & Signatures With Arguments `args: 221`, Function Declarations `func_start: 147`, Class / Struct Declarations `class_start: 74`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 104`, State Mutation `state_mutation: 19`, Commented-Out Code `dead_code: 3`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 262`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 5`, Immutability (const/readonly/final) `immutability_locks: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.144
  * `Betweenness (structural):` 0.002159 | `Closeness (structural):` 0.035045
  * `Imports (Out-Degree: 6):` index.js, util.js, parse.js
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `packages/zod/src/v4/core/json-schema-processors.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 12.695)
- **Top Global Matches:** file_cluster_5: 12.695, file_cluster_7: 12.731, file_cluster_4: 12.765
- **Magnitude:** 749.38 | **LOC:** 668 | **CtrlFlow:** 26.1% | **Authorship Centralization:** 83.3%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **6**; blast radius 6.274; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `numberProcessor` **(Many-Argument Workhorses)** (Impact: 53.4)
  * `literalProcessor` **(Many-Argument Workhorses)** (Impact: 51.1)
  * `tupleProcessor` **(Many-Argument Workhorses)** (Impact: 42.9)
  * `stringProcessor` **(Many-Argument Workhorses)** (Impact: 37.5)
    * *Intent:* // ==================== SIMPLE TYPE PROCESSORS ====================
  * `recordProcessor` **(Many-Argument Workhorses)** (Impact: 29.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 80 instances
* *State Mutation (weighted view):* 252
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 133`, Structural Keywords (return/def/void/export) `structural_boundaries: 148`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 42`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 54`, State Mutation `state_mutation: 92`
* *Architecture:* Public / Exported Surface `api: 43`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.274
  * `Betweenness (structural):` 0.000594 | `Closeness (structural):` 0.147113
  * `Imports (Out-Degree: 6):` checks.js, json-schema.js, registries.js, schemas.js, to-json-schema.js, util.js
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `packages/zod/src/v4/core/util.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.513)
- **Top Global Matches:** file_cluster_5: 8.513, file_cluster_12: 11.236, file_cluster_7: 11.643
- **Magnitude:** 704.5 | **LOC:** 979 | **CtrlFlow:** 24.5% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **63** in-repo importer(s); it depends on **4**; blast radius 70.29; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (97.7%), Mutation Surface (formerly State Flux) (88.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getParsedType` **(Compute Cores)** (Impact: 39.5)
  * `finalizeIssue` **(Defensive Guards)** (Impact: 33.4)
  * `partial` **(Many-Argument Workhorses)** (Impact: 24.6)
  * `parsedType` **(Compute Cores)** (Impact: 16.7)
  * `required` **(Many-Argument Workhorses)** (Impact: 15.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 31 instances
* *Async & Concurrency (weighted view):* 9
* *State Mutation (weighted view):* 93
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 180`, Structural Keywords (return/def/void/export) `structural_boundaries: 457`, Calls & Signatures With Arguments `args: 102`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 76`, State Mutation `state_mutation: 31`, Commented-Out Code `dead_code: 3`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 47`
* *Architecture:* Public / Exported Surface `api: 131`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 70.29
  * `Betweenness (structural):` 0.005351 | `Closeness (structural):` 0.235743
  * `Imports (Out-Degree: 4):` checks.js, core.js, errors.js, schemas.js
  * `Imported By (In-Degree: 63):` (Excluded from Brief to save tokens)

### `packages/zod/src/v3/tests/discriminated-unions.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.436)
- **Top Global Matches:** file_cluster_12: 6.436, file_cluster_7: 7.399, file_cluster_10: 7.69
- **Magnitude:** 537.27 | **LOC:** 316 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.627; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (52.5%), Guard Balance (formerly Safety Score) (26.5%), Complexity Load (formerly Cognitive Load) (7.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`
* *Architecture:* Async & Concurrency `concurrency: 8`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 69`, Test Assertions `test: 36`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.627
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` vitest, v3
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/zod/src/v4/core/checks.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.192)
- **Top Global Matches:** file_cluster_12: 8.192, file_cluster_5: 8.349, file_cluster_0: 8.56
- **Magnitude:** 497.76 | **LOC:** 1294 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **56** in-repo importer(s); it depends on **5**; blast radius 47.12; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (93.8%), Guard Balance (formerly Safety Score) (65.0%), Complexity Load (formerly Cognitive Load) (54.0%)
- **Documentation Coverage:** 95.2381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check` **(Compute Cores)** (Impact: 15.8)
  * `check` **(Compute Cores)** (Impact: 6.6)
  * `check` **(Callbacks & Closures)** (Impact: 6.4)
  * `check` **(Callbacks & Closures)** (Impact: 6.4)
  * `check` **(Compute Cores)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 93 instances
* *State Mutation (weighted view):* 291
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 388`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 66`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 105`, Commented-Out Code `dead_code: 19`
* *Architecture:* Public / Exported Surface `api: 93`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 47.12
  * `Betweenness (structural):` 0.00514 | `Closeness (structural):` 0.216517
  * `Imports (Out-Degree: 5):` core.js, errors.js, regexes.js, schemas.js, util.js
  * `Imported By (In-Degree: 56):` (Excluded from Brief to save tokens)

### `packages/zod/src/v4/classic/tests/tuple.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.344)
- **Top Global Matches:** file_cluster_7: 6.344, file_cluster_12: 6.871, file_cluster_5: 8.937
- **Magnitude:** 487.56 | **LOC:** 184 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.627; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (83.1%), Guard Balance (formerly Safety Score) (40.3%), Complexity Load (formerly Cognitive Load) (11.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (11.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`
* *Architecture:* Async & Concurrency `concurrency: 8`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Test Assertions `test: 34`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.627
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` vitest, v4
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/zod/src/v3/tests/standard-schema.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.452)
- **Top Global Matches:** file_cluster_10: 5.452, file_cluster_2: 7.763, file_cluster_13: 8.018
- **Magnitude:** 459.58 | **LOC:** 84 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.627; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (99.8%), Complexity Load (formerly Cognitive Load) (35.8%), Dead Code Surface (formerly Dead Code) (17.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 2`
* *Risk/State:* Commented-Out Code `dead_code: 1`
* *Architecture:* Async & Concurrency `concurrency: 10`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Test Assertions `test: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.627
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` util.js, standard-schema.js, vitest, v3
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/zod/src/v3/tests/set.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.425)
- **Top Global Matches:** file_cluster_10: 6.425, file_cluster_12: 6.74, file_cluster_2: 8.369
- **Magnitude:** 445.05 | **LOC:** 143 | **CtrlFlow:** 7.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.627; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (41.7%), Guard Balance (formerly Safety Score) (32.8%), Complexity Load (formerly Cognitive Load) (13.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 6`
* *Architecture:* Async & Concurrency `concurrency: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 50`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.627
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` util.js, vitest, v3
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/zod/src/v4/classic/tests/record.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.669)
- **Top Global Matches:** file_cluster_10: 5.669, file_cluster_0: 6.415, file_cluster_2: 6.798
- **Magnitude:** 346.1 | **LOC:** 633 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.627; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (42.6%), Concurrency Surface (formerly Concurrency) (39.2%), Guard Balance (formerly Safety Score) (36.7%), Complexity Load (formerly Cognitive Load) (6.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`
* *Architecture:* Async & Concurrency `concurrency: 11`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Test Assertions `test: 84`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.627
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` vitest, v4
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/zod/src/v4/classic/tests/map.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 5.991)
- **Top Global Matches:** file_cluster_7: 5.991, file_cluster_12: 6.18, file_cluster_5: 7.95
- **Magnitude:** 324.28 | **LOC:** 331 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.627; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (45.3%), Concurrency Surface (formerly Concurrency) (42.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (11.3%), Dead Code Surface (formerly Dead Code) (11.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, Commented-Out Code `dead_code: 2`
* *Architecture:* Async & Concurrency `concurrency: 7`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Test Assertions `test: 46`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.627
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` vitest, v4
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/zod/src/v4/core/errors.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 13.943)
- **Top Global Matches:** file_cluster_8: 13.943, file_cluster_6: 16.19, file_cluster_4: 22.845
- **Magnitude:** 296.14 | **LOC:** 449 | **CtrlFlow:** 28.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **60** in-repo importer(s); it depends on **5**; blast radius 62.186; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.5%), Connectivity (formerly Api Exposure) (94.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.3%)
- **Documentation Coverage:** 93.1034% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `treeifyError` **(Defensive Guards)** (Impact: 33.5)
  * `processError` **(Defensive Guards)** (Impact: 33.2)
  * `formatError` **(Compute Cores)** (Impact: 29.5)
  * `processError` **(Compute Cores)** (Impact: 24.1)
  * `toDotPath` **(Compute Cores)** (Impact: 14.9)
    * *Intent:* * } * ]; * } * ``` * * to * * ``` * username * ✖ Expected number, received string at "username * fav...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 75
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 159`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 27`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 58`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 62.186
  * `Betweenness (structural):` 0.008888 | `Closeness (structural):` 0.216789
  * `Imports (Out-Degree: 5):` checks.js, core.js, schemas.js, standard-schema.js, util.js
  * `Imported By (In-Degree: 60):` (Excluded from Brief to save tokens)

### `packages/zod/src/v3/tests/preprocess.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.551)
- **Top Global Matches:** file_cluster_10: 6.551, file_cluster_12: 6.876, file_cluster_7: 8.56
- **Magnitude:** 292.84 | **LOC:** 187 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.627; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (84.7%), Guard Balance (formerly Safety Score) (37.3%), Complexity Load (formerly Cognitive Load) (10.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`
* *Architecture:* Async & Concurrency `concurrency: 9`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Test Assertions `test: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.627
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` util.js, vitest, v3
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/zod/src/v4/classic/tests/preprocess.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.122)
- **Top Global Matches:** file_cluster_7: 6.122, file_cluster_12: 6.566, file_cluster_5: 8.288
- **Magnitude:** 292.09 | **LOC:** 283 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.627; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (44.9%), Concurrency Surface (formerly Concurrency) (42.8%), Dead Code Surface (formerly Dead Code) (9.2%), Complexity Load (formerly Cognitive Load) (7.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Commented-Out Code `dead_code: 1`
* *Architecture:* Async & Concurrency `concurrency: 6`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Test Assertions `test: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.627
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` vitest, v4
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/zod/src/v4/classic/tests/union.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.656)
- **Top Global Matches:** file_cluster_10: 5.656, file_cluster_12: 7.132, file_cluster_2: 7.475
- **Magnitude:** 285.33 | **LOC:** 220 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.627; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (37.4%), Concurrency Surface (formerly Concurrency) (36.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (10.7%), Complexity Load (formerly Cognitive Load) (7.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`
* *Architecture:* Async & Concurrency `concurrency: 4`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Test Assertions `test: 32`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.627
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` vitest, v4
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `packages/zod/src/v3/tests/object.test.ts` (TYPESCRIPT) | Magnitude: 1250.71 | Delta: **0.122** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 268), Structural Keywords (return/def/void/export) (structural_boundaries: 84), Variable Declarations (core_var_decl: 77), Defensive Checks (assert/try/guards) (safety: 75)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `packages/resolution/attw.test.ts` (TYPESCRIPT) | Magnitude: 205.0 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 91), Calls & Signatures With Arguments (args: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 7)
- `packages/zod/src/v3/tests/nativeEnum.test.ts` (TYPESCRIPT) | Magnitude: 16.48 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Variable Declarations (core_var_decl: 17), Test Assertions (test: 12)
- `packages/bench/libs.ts` (TYPESCRIPT) | Magnitude: 8.1 | Delta: **0.124** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Defensive Checks (assert/try/guards) (safety: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `packages/docs/app/blog/[slug]/page.tsx` (TYPESCRIPT) | Magnitude: 39.12 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 68), Variable Declarations (core_var_decl: 25), UI Components (ui_framework: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 16)
- `packages/zod/src/v4/classic/tests/prefault.test.ts` (TYPESCRIPT) | Magnitude: 16.2 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 50), Test Assertions (test: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Variable Declarations (core_var_decl: 10)
- `packages/zod/src/v3/tests/Mocker.ts` (TYPESCRIPT) | Magnitude: 30.62 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Calls & Signatures With Arguments (args: 16), Function Declarations (func_start: 16)
- `packages/zod/src/v3/tests/function.test.ts` (TYPESCRIPT) | Magnitude: 55.46 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 171), Structural Keywords (return/def/void/export) (structural_boundaries: 79), Closures & Lambdas (closures: 64), Calls & Signatures With Arguments (args: 51)
- `packages/zod/src/v4/classic/tests/custom.test.ts` (TYPESCRIPT) | Magnitude: 2.16 | Delta: **0.156** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Calls & Signatures With Arguments (args: 10), Closures & Lambdas (closures: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `packages/zod/src/v4/locales/index.ts` (TYPESCRIPT) | Magnitude: 0.07 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Branches & Conditionals (branch: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Public / Exported Surface (api: 50), Imports & Includes (import: 50)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/zod/src/v4/classic/external.ts` (TYPESCRIPT) | Magnitude: 30.82 | Delta: **0.106** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Imports & Includes (import: 17), Public / Exported Surface (api: 15)
- `packages/zod/src/v4/core/index.ts` (TYPESCRIPT) | Magnitude: 31.32 | Delta: **0.188** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Public / Exported Surface (api: 16), Imports & Includes (import: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `packages/bench/safeparse.ts` (TYPESCRIPT) | Magnitude: 6.4 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Defensive Checks (assert/try/guards) (safety: 5), Variable Declarations (core_var_decl: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `packages/zod/src/v4/mini/external.ts` (TYPESCRIPT) | Magnitude: 26.64 | Delta: **0.049** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 11), Imports & Includes (import: 11)
- `packages/zod/src/v4/core/versions.ts` (TYPESCRIPT) | Magnitude: 13.6 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Public / Exported Surface (api: 1), Immutability (const/readonly/final) (immutability_locks: 1)
- `packages/zod/src/v3/external.ts` (TYPESCRIPT) | Magnitude: 19.12 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Public / Exported Surface (api: 6), Imports & Includes (import: 6)
- `packages/bench/object.ts` (TYPESCRIPT) | Magnitude: 9.12 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Math & Scientific Calls (scientific: 6), Variable Declarations (core_var_decl: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `packages/zod/src/v4/core/core.ts` (TYPESCRIPT) | Magnitude: 101.34 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Branches & Conditionals (branch: 26), Generics & Type Parameters (generics: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `packages/zod/src/v4/classic/tests/lazy.test.ts` (TYPESCRIPT) | Magnitude: 11.4 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 164), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Calls & Signatures With Arguments (args: 38), Closures & Lambdas (closures: 33)
- `packages/zod/src/v4/core/json-schema-processors.ts` (TYPESCRIPT) | Magnitude: 749.38 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 468), Structural Keywords (return/def/void/export) (structural_boundaries: 148), Branches & Conditionals (branch: 133), State Mutation (state_mutation: 92)
- `packages/zod/src/v3/tests/record.test.ts` (TYPESCRIPT) | Magnitude: 9.28 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), Test Assertions (test: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Variable Declarations (core_var_decl: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `scripts/fail-on-console.ts` (TYPESCRIPT) | Magnitude: 5.0 | Delta: **0.176** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Calls & Signatures With Arguments (args: 4), Closures & Lambdas (closures: 3)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `packages/zod/src/v4/classic/schemas.ts` -> Churn: **100.0%** | Cog Load: 23.4248% | Debt: 99.976%
- `packages/zod/src/v4/core/schemas.ts` -> Churn: **100.0%** | Cog Load: 59.4989% | Debt: 10.1369%
- `packages/zod/src/v4/core/util.ts` -> Churn: **66.16%** | Cog Load: 40.5685% | Debt: 97.7358%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `packages/zod/src/v4/classic/tests/partial.test.ts` -> **kevinmitch14** (100.0% isolated ownership) | Magnitude: 1173.75
- `packages/zod/src/v4/core/json-schema-processors.ts` -> **Colin McDonnell** (83.3% isolated ownership) | Magnitude: 749.38
- `packages/zod/src/v4/classic/tests/tuple.test.ts` -> **Alexander “weej” Jones** (100.0% isolated ownership) | Magnitude: 487.56
- `packages/zod/src/v4/classic/tests/record.test.ts` -> **Colin McDonnell** (100.0% isolated ownership) | Magnitude: 346.1
- `packages/zod/src/v4/classic/tests/map.test.ts` -> **Christopher Hiller** (100.0% isolated ownership) | Magnitude: 324.28

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packages/zod/src/v4/core/schemas.ts` -> **Severity: 3.57** (Bridge: 0.0357 * Flux: 99.8779%)
- `packages/zod/src/v4/core/to-json-schema.ts` -> **Severity: 3.239** (Bridge: 0.0325 * Flux: 99.5151%)
- `packages/zod/src/v4/classic/schemas.ts` -> **Severity: 1.965** (Bridge: 0.0198 * Flux: 99.358%)
- `packages/zod/src/v3/types.ts` -> **Severity: 1.906** (Bridge: 0.0266 * Flux: 71.5642%)
- `packages/bench/benchUtil.ts` -> **Severity: 0.993** (Bridge: 0.0121 * Flux: 82.2653%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/zod/src/v4/core/util.ts` -> **Severity: 17.865** (Embedded: 0.2357 * Error Risk: 75.7831%)
- `packages/zod/src/v4/core/core.ts` -> **Severity: 17.122** (Embedded: 0.231 * Error Risk: 74.1176%)
- `packages/zod/src/v4/core/errors.ts` -> **Severity: 14.589** (Embedded: 0.2168 * Error Risk: 67.2952%)
- `packages/zod/src/v4/core/checks.ts` -> **Severity: 14.082** (Embedded: 0.2165 * Error Risk: 65.0403%)
- `packages/zod/src/v4/core/parse.ts` -> **Severity: 12.463** (Embedded: 0.2002 * Error Risk: 62.2581%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `packages/zod/src/v4/core/util.ts` -> **Severity: 7029.0** (Blast Radius: 70.29 * Doc Risk: 100.0%)
- `packages/zod/src/v4/core/errors.ts` -> **Severity: 5789.728** (Blast Radius: 62.186 * Doc Risk: 93.1034%)
- `packages/zod/src/v4/core/schemas.ts` -> **Severity: 5663.02** (Blast Radius: 58.851 * Doc Risk: 96.2264%)
- `packages/zod/src/v4/core/checks.ts` -> **Severity: 4487.619** (Blast Radius: 47.12 * Doc Risk: 95.2381%)
- `packages/zod/src/v4/core/core.ts` -> **Severity: 2992.974** (Blast Radius: 52.377 * Doc Risk: 57.1429%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 7548 call pairs -- scoped 37.9%, unique 0.1%, ambiguous 19.8%, external 42.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 7507 | 38.0% | 0.1% | 19.9% | 42.1% |
| html | 27 | 18.5% | 0.0% | 0.0% | 81.5% |
| javascript | 14 | 7.1% | 0.0% | 0.0% | 92.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 203 source files by call graph, 0 headers by include count, 282 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/zod/src/v4/core/util.ts` | 59 | 210 | 187 |
| `packages/zod/src/v3/types.ts` | 49 (+163 possible) | 7 | 9 |
| `packages/zod/src/v4/core/core.ts` | 9 (+2 possible) | 8 | 4 |
| `packages/tsc/generate.ts` | 6 | 0 | 2 |
| `packages/zod/src/v4/core/api.ts` | 6 | 151 | 2 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| vitest | 167 | 167 | 0 |
| react | 15 | 15 | 0 |
| next | 13 | 14 | 0 |
| benchmark | 10 | 10 | 0 |
| execa | 10 | 10 | 0 |
| @/loaders | 9 | 11 | 0 |
| fumadocs-ui | 9 | 12 | 0 |
| zod3 | 9 | 9 | 0 |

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
